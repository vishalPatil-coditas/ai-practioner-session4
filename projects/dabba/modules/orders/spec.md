# Spec: orders

- Module ID: MOD-orders
- Status: Draft
- Covers: REQ-006, REQ-009, REQ-024, REQ-027, REQ-028, REQ-029, REQ-039, REQ-040, REQ-047, NFR-003 (supports REQ-011, REQ-038, REQ-046, NFR-005)

## 1. Summary
`orders` generates the daily order book (one `Meal` per customer meal, per cook, per working day) from subscriptions at `orders.generationTime`, keeps it in step with skip/pause/resume/redirect/activation events and delivery events, and enforces the cook capacity cap at one point: a per-(cook, date) row lock inside a PostgreSQL transaction, so generation, skips, resumes, ops assignments, shedding and automatic substitutions can never push assigned meals above `CatalogService.getDeclaredCapacity` (REQ-024, NFR-003). A cook, or ops on the cook's behalf, can report "cannot cook" (REQ-027); the module moves the cook's affected meals to `unassigned`, finds for each customer the nearest diet-safe cook with spare capacity (REQ-028) or, when none exists, records a credit with billing (REQ-009), alerts ops (REQ-047, REQ-039) and emits events. It notifies cooks of order changes (REQ-029), lets cooks mark meals ready (stage time for REQ-038) and gives ops a per-meal status board fed by delivery events (REQ-040).

Conventions: platform types and rules apply (`Instant`, `BusinessDate`, `Paise`, `Id`, error envelope, `@Idempotent()`, pagination `Page<T>`, `@Roles`). All HTTP paths are under `/api/v1`. `cookId` and `customerId` are `usr_` IDs from identity. "Pre-dispatch" states = `scheduled`, `substituted_in`. "Occupying" = counted in `capacity_day.assigned`. "Open date" = a date that has a book and `now <= DeliveryCalendar.cutOffAt(date)`.

## 2. Public interface

### 2.1 GET /orders/cook/book
- Type: HTTP, `@Roles('cook')`.
- Purpose: the cook's order book for a date: counts per dish, per-meal status, capacity (REQ-029 context, REQ-024 visibility).
- Inputs: query `date` BusinessDate required, from today to today + `orders.cookBookMaxDaysAhead` (7); `limit`, `cursor` (default 100, max 200).
- Outputs: 200 `CookBook` (section 4.3). `generated=false` with empty `items` if the date has no book. Items ordered by `mealId`. Includes every row of the cook for the date in any state (so the cook sees skips, substitutions out and in). Never contains customer name or address.
- Errors: `date` malformed/out of range -> `PLT_VALIDATION_FAILED`; role -> 403.
- Preconditions / postconditions: read-only; `cookId` is taken from the principal, never from input.
- Idempotency / side effects: GET, none.
- Covers: REQ-029, REQ-024, REQ-040 (cook-side view).

### 2.2 POST /orders/cook/unavailable
- Type: HTTP, `@Roles('cook')`, `@Idempotent()`.
- Purpose: cook reports they cannot cook on a date (illness, gas cylinder finished, festival).
- Inputs: body `{ date: BusinessDate, reason: 'illness'|'gas_cylinder_finished'|'festival'|'other', note?: string (max 500) }`.
- Outputs: 201 `CookReportResult` `{ reportId, cookId, date, reason, status: 'processing', affectedMeals: number, alreadyReported: false }`. If an active report already exists for (cook, date) (retry with a new key, or ops reported first): 200 with the existing report and `alreadyReported: true`; nothing else happens.
- Errors: `date` before today or not a working day (`BusinessCalendar.isWorkingDay`) -> `ORD_REPORT_DATE_INVALID` 422; cook's report cut-off passed (BR-28) -> `ORD_REPORT_CUTOFF_PASSED` 422 with `params.cutOffAt`; missing `Idempotency-Key` -> `PLT_IDEMPOTENCY_KEY_REQUIRED`.
- Preconditions / postconditions: in one transaction (BR-30): capacity row of (cook, date) locked, `unavailable = true`; every meal of the cook for the date in `scheduled` or `substituted_in` becomes `unassigned` (T13) with one `substitution_request` each (BR-36); report row, audit entry, event `orders.cook.unavailable_reported`, side-effect jobs (`cook_unable` alert, cook notice) and the `orders.process_report` job are written atomically. Meals already `ready`, `picked_up`, `delivered` are untouched.
- Idempotency / side effects: unique `(cook_id, date)`; see 2.18 for outbound calls.
- Covers: REQ-027, REQ-028, REQ-039.

### 2.3 POST /orders/cook/meals/{mealId}/ready
- Type: HTTP, `@Roles('cook')`, `@Idempotent()`.
- Purpose: cook marks one meal ready at the kitchen; the time is the "ready at kitchen" stage (REQ-038).
- Inputs: path `mealId` (`mel_`), no body.
- Outputs: 200 `{ mealId, state: 'ready', readyAt: Instant }`; `readyAt` is `Clock.now()` at first success. Calling again returns 200 with the original `readyAt` (no second event); if the meal is already `picked_up` or `delivered` returns 200 `{ state, readyAt }` unchanged.
- Errors: meal not found or belongs to another cook -> `ORD_MEAL_NOT_FOUND` 404; state not pre-dispatch/ready/picked_up/delivered (e.g. `skipped`, `unassigned`, `substituted_out`) -> `ORD_INVALID_STATE` 409; meal `date` is not today (IST) -> `ORD_READY_DATE_INVALID` 422.
- Preconditions / postconditions: T5; publishes `orders.meal.ready` in the same transaction.
- Idempotency / side effects: state based; no capacity effect.
- Covers: REQ-038 (supports), REQ-040.

### 2.4 POST /orders/cook/meals/ready (batch)
- Type: HTTP, `@Roles('cook')`, `@Idempotent()`. Added interface (a cook cannot realistically tap 133 meals one by one; REQ-038 usability).
- Inputs: body `{ mealIds: string[] }` 1..`orders.maxBatchReady` (200).
- Outputs: 200 `{ results: [{ mealId, status: 'ready'|'already_ready'|'rejected', readyAt?: Instant, error?: 'ORD_MEAL_NOT_FOUND'|'ORD_INVALID_STATE'|'ORD_READY_DATE_INVALID' }] }` in input order. Each meal is its own transaction; one rejection does not affect others.
- Errors: empty or too many ids, duplicates -> `PLT_VALIDATION_FAILED`.
- Covers: REQ-038 (supports).

### 2.5 GET /orders/ops/board
- Type: HTTP, `@Roles('ops')`.
- Purpose: per-meal status for the day (REQ-040) with per-cook capacity and open substitution work.
- Inputs: query `date` required; `cookId` optional; `state` optional, repeatable, any `MealState`; `includeHistorical` boolean (default false: excludes `substituted_out` and `cancelled`); `limit`, `cursor` (default 100, max 500). Order: `(cookId, mealId)`.
- Outputs: 200 `OpsBoard` (section 4.3): `summary` (whole date, independent of paging and filters other than `date`), `items: OpsMealRow[]`, `page`.
- Errors: validation -> `PLT_VALIDATION_FAILED`.
- Preconditions / postconditions: read-only; status reflects delivery events within event relay lag (PT-10).
- Covers: REQ-040, REQ-039, REQ-047 (open requests, no-substitute meals visible), REQ-024 (spare per cook).

### 2.6 GET /orders/ops/meals/{mealId}
- Type: HTTP, `@Roles('ops')`.
- Outputs: 200 `{ meal: Meal, history: MealHistoryEntry[] (ascending), chain: Meal[] (all rows of the same subscription/date/meal_seq), substitutionRequest?: SubstitutionRequestView }`.
- Errors: unknown -> `ORD_MEAL_NOT_FOUND` 404.
- Covers: REQ-040, REQ-028 (traceability, NFR-008).

### 2.7 POST /orders/ops/substitutions
- Type: HTTP, `@Roles('ops')`, `@Idempotent()`.
- Purpose: ops manually assigns a meal to a chosen cook. Subject to exactly the same capacity cap and diet safety as automatic substitution.
- Inputs: body `{ mealId: string, toCookId: string, dishId: string, reason: string (5..500) }`.
- Outputs: 201 `{ originalMealId, meal: Meal }` where `meal` is the new `substituted_in` row on `toCookId`. If the meal is `unassigned`, its pending request becomes `manual`.
- Errors: unknown meal -> `ORD_MEAL_NOT_FOUND` 404; meal not live or state not in (`scheduled`, `substituted_in`, `unassigned`) -> `ORD_INVALID_STATE` 409; `toCookId` equals the meal's `cookId` -> `PLT_VALIDATION_FAILED`; target cook reported unavailable for the date -> `ORD_COOK_UNAVAILABLE` 422; dish not of `toCookId` or not on its menu for the date -> `ORD_DISH_NOT_AVAILABLE` 422; dish conflicts with the customer's current restrictions (`CatalogService.isDishSafeFor`) -> `ORD_DISH_NOT_SAFE` 422 with `params.conflicts` (no override exists); `now > deliveryWindowEnd(date)` -> `ORD_REPORT_DATE_INVALID` 422; no spare capacity -> `ORD_CAPACITY_EXCEEDED` 422 with `params { declared, assigned }`; catalog unreadable -> `ORD_CAPACITY_UNAVAILABLE` 503.
- Preconditions / postconditions: transaction per BR-18 (locks cook A and cook B rows ascending, re-reads declared, checks spare, creates successor, marks original `substituted_out`); audit `orders.meal.substituted_manual` with `reason`, both prices; events `orders.meal.substituted`; cook notices.
- Idempotency / side effects: key based; 2.18.
- Covers: REQ-028, REQ-024, REQ-011 (supports), NFR-003.

### 2.8 POST /orders/ops/cooks/{cookId}/unavailable
- Type: HTTP, `@Roles('ops')`, `@Idempotent()`. Same body, response and behaviour as 2.2, on behalf of the cook; `source = 'ops'`, `reportedBy` = the ops user. The report cut-off does not apply before `deliveryWindowEnd(date)`; a report after the cook cut-off is stored with `after_cook_cutoff = true`.
- Errors: as 2.2 except no `ORD_REPORT_CUTOFF_PASSED`; `now > deliveryWindowEnd(date)` on today -> `ORD_REPORT_DATE_INVALID`; unknown cook -> `ORD_COOK_NOT_FOUND` 404 (validated through `CatalogService.getCookProfile`).
- Covers: REQ-027, REQ-028, REQ-039.

### 2.9 POST /orders/ops/books/{date}/generate
- Type: HTTP, `@Roles('ops')`, `@Idempotent()`. Added interface (recovery when the job failed or a late book is needed, NFR-005).
- Outputs: 202 `{ date, queued: true }`; enqueues `orders.generate_now` (`dedupeKey generate:<date>`) which runs BR-1..BR-9 for the date. Safe to repeat.
- Errors: not a working day -> `PLT_NOT_A_WORKING_DAY`; date before today -> `ORD_REPORT_DATE_INVALID`.
- Covers: REQ-024 (book creation under the cap), NFR-005.

### 2.10 fn OrdersService.listMealsForDate
- Type: function (`@dabba/orders` public API), per contracts catalogue.
- Signature: `listMealsForDate(date: BusinessDate, filter?: { cookId?: string; states?: MealState[] }): Promise<Meal[]>`.
- Behaviour: default (no `states`) returns live rows excluding `substituted_out` and `cancelled`; with `states` returns exactly those states (any `is_live`). Ordered by `(cookId, mealId)`. No pagination (bounded by one day, at most a few thousand rows). Reads committed data.
- Errors: none thrown for an empty or unknown date (returns `[]`).
- Covers: REQ-040; consumer: delivery.

### 2.11 fn OrdersService.getMeal
- Signature: `getMeal(mealId: string): Promise<Meal>`; throws `AppError(ORD_MEAL_NOT_FOUND)`. Returns the row in any state, including `substituted_out`.
- Covers: REQ-040; consumer: delivery.

### 2.12 fn OrdersService.getCapacityUsage
- Signature: `getCapacityUsage(cookId: string, date: BusinessDate): Promise<{ declared: number; assigned: number; spare: number; unavailable: boolean; overbooked: boolean; source: 'override'|'weekday_default'|'none' }>` (catalogue fields `declared`, `assigned`, `spare`; the rest added).
- Behaviour: `declared` = live `CatalogService.getDeclaredCapacity(cookId, date).capacity`; `assigned` = `capacity_day.assigned` (0 if no row); `spare = unavailable ? 0 : max(0, declared - assigned)`; `overbooked = assigned > declared`. Read-only, takes no lock, may be momentarily stale versus a concurrent assignment: it is information, never a reservation (callers cannot reserve; only orders assigns).
- Errors: catalog unreadable -> `ORD_CAPACITY_UNAVAILABLE`.
- Covers: REQ-024, NFR-003.

### 2.13 Events published (all via platform `EventBus`, inside the business transaction)
| Event | Aggregate | Payload (required first, then added optional) | Published when |
|-------|-----------|-----------------------------------------------|----------------|
| `orders.book.generated` | `book` / date | `{ date, cookCount, mealCount, scheduledCount, unassignedCount, skippedCount, pausedCount, warnings: string[] }` | first creation of a date's book (once per date) |
| `orders.meal.scheduled` | `meal` / mealId | `{ mealId, subscriptionId, cookId, date, mealSeq, origin }` | T1 (generation, refresh, activation, resume) |
| `orders.meal.cancelled` | `meal` | `{ mealId, cookId, date, reason: 'skipped'\|'paused'\|'unassigned'\|'cancelled' }` | a pre-dispatch meal leaves the cook's work: T10 (reason `skipped`/`paused`), T13 (`unassigned`), T17 (`cancelled`) |
| `orders.meal.ready` | `meal` | `{ mealId, cookId, date, readyAt }` | T5 |
| `orders.meal.substituted` | `meal` | `{ mealId, fromCookId, toCookId, date, originalMealId, dishId, originalPricePaise, cookPricePaise, mealPricePaise, trigger }`; `mealId` is the NEW live `substituted_in` meal | T4 + T14 |
| `orders.cook.unavailable_reported` | `cook_report` / reportId | `{ reportId, cookId, date, reason, source: 'cook'\|'ops'\|'system', affectedMealCount }` | report accepted |
| `orders.substitution.not_found` | `meal` | `{ mealId, cookId, date, reason: 'no_candidate'\|'deadline_passed'\|'geocode_failed'\|'catalog_error' }` | T15 |
| `orders.meal.not_delivered` | `meal` | `{ mealId, reason: 'no_substitute'\|'delivery_failed', cookId, date }` | T15 (`no_substitute`) and T8 (`delivery_failed`) |
| `orders.meal.address_changed` (added) | `meal` | `{ mealId, date }` | on-time redirect applied; consumer reads `getMeal` |
All payloads are IDs and facts, no addresses or restrictions. `schemaVersion` 1. Event JSON Schemas live in `@dabba/contracts/events/orders.ts` (orders owns).

### 2.14 Events consumed from subscriptions
Consumer IDs `orders.on_subscription_*`; handlers are idempotent (BR-26). Payload shapes marked (assumed) are not in the catalogue (OQ-89).
- `subscriptions.delivery.skipped { subscriptionId, date, onTime }`: BR-21.
- `subscriptions.delivery.paused { subscriptionId, fromDate, toDate, datesOnTime[], datesLate[] }`: BR-22.
- `subscriptions.delivery.resumed { subscriptionId, dates: BusinessDate[] }` (assumed; `fromDate`/`toDate` accepted as range): BR-23.
- `subscriptions.delivery.redirected { subscriptionId, date, address, onTime }`: BR-24.
- `subscriptions.subscription.activated { subscriptionId, ... }` (assumed: only `subscriptionId` is used): BR-12.
Covers: REQ-006, REQ-024, REQ-029, REQ-046 (record only).

### 2.15 Events consumed from catalog
- `catalog.capacity.changed` (assumed `{ cookId, date?: BusinessDate }`; payload is advisory, handler re-reads every open date of the cook): BR-44..BR-47.
- `catalog.cook.deactivated { cookId }`: BR-35.
Covers: REQ-024, REQ-027, REQ-028.

### 2.15a Events consumed from delivery
- `delivery.meal.picked_up { mealId }`, `delivery.meal.delivered { mealId }`, `delivery.meal.failed { mealId, reason? }` (payloads assumed, only `mealId` and the envelope `occurredAt` used): BR-52..BR-55.
Covers: REQ-040.

### 2.16 Scheduled and queued jobs
| Job | Kind | Schedule / trigger | Behaviour |
|-----|------|--------------------|-----------|
| `orders.generate_book` | JobRunner | cron `<mm> <hh> * * *` Asia/Kolkata from `orders.generationTime`; `catchUp: 'latest'`; `timeoutSeconds` 600 | BR-1..BR-9 |
| `orders.generate_now` | JobQueue worker | from 2.9 | same handler for one date |
| `orders.refresh_books` | JobRunner | `everySeconds` = `orders.refreshIntervalMinutes` x 60 (900) | BR-10..BR-13 for every open date |
| `orders.refresh_book` | JobQueue | enqueued by activation (`dedupeKey refresh:<date>`, `runAt` now + 60 s) | refresh one date |
| `orders.process_report` | JobQueue | enqueued with each batch of requests; payload `{ batchKey }` where `batchKey` is `report:<reportId>`, `overflow:<date>:<cookId>`, `shed:<date>:<cookId>` or `resume:<date>:<cookId>`; `dedupeKey process:<batchKey>` (a new job is created once the previous one finished) | BR-36..BR-43 |
| `orders.side_effect` | JobQueue | enqueued in business transactions | performs outbound calls, 2.18 |
| `orders.flush_cook_notice` | JobQueue | `dedupeKey notice:<cookId>:<date>`, `runAt` now + `orders.cookNoticeDebounceSeconds` | BR-50 |
| `orders.capacity_audit` | JobRunner | every `orders.capacityAuditIntervalSeconds` (300) | BR-48 |
| `orders.sweep_requests` | JobRunner | every 60 s | re-enqueues `pending` requests older than 120 s whose report job is not queued; finalises requests for dates past `deliveryWindowEnd` as T15 |
Covers: NFR-003, NFR-005, REQ-028.

### 2.17 Internal contract: CapacityGuard (not exported; tested directly)
- `lockAndLoad(tx, keys: {cookId, date}[]): Promise<CapacityRow[]>`: BR-14.
- `reserve(tx, row, n): Promise<void>` throws `CapacityShortage` when `spare < n`.
- `release(tx, row, n): Promise<void>`.
- `markUnavailable(tx, row, reportId)`, `setDeclaredAndFlag(tx, row)`.
Only these functions write `capacity_day.assigned`; a lint/architecture test fails the build if any other file contains a write to that column or an `UPDATE orders.capacity_day`. Every transition in 5.1 that changes `occupies_capacity` is implemented in `MealStateMachine`, which is the only caller.
- Covers: REQ-024, NFR-003.

### 2.18 Outbound calls (via `orders.side_effect` jobs, enqueued in the business transaction)
| Cause | Call | Arguments | Idempotency |
|-------|------|-----------|-------------|
| T15 and meal not a trial and price known | `BillingService.recordMealOutcome` | `{ mealRef: { subscriptionId, customerId, cookId (the meal's cook), date, mealId }, outcome: 'not_delivered', mealPricePaise: meal.mealPricePaise, idempotencyKey: 'orders:not_delivered:' + mealId }` | key above; billing is idempotent per (subscriptionId, date) |
| T15 | `NotificationsService.raiseOpsAlert` | `{ type: 'no_substitute', severity: 'critical', subjectRef: { kind: 'meal', id: mealId }, businessDate: date, params: { cookId, reason, priceMissing?: 1, trial?: 1 }, dedupeKey: 'no_substitute:' + mealId }` | dedupeKey |
| report accepted (cook, ops, system) | `raiseOpsAlert` | `{ type: 'cook_unable', severity: date == today ? 'critical' : 'warning', subjectRef: { kind: 'cook', id: cookId }, businessDate: date, params: { reason, affectedMeals, source }, dedupeKey: 'cook_unable:' + cookId + ':' + date }` | dedupeKey |
| capacity lowered below assigned | `raiseOpsAlert` | `{ type: 'cook_unable', severity: 'warning', subjectRef: { kind: 'cook', id }, businessDate, params: { reason: 'capacity_reduced', excess, shed }, dedupeKey: 'cook_capacity:' + cookId + ':' + date }` | dedupeKey |
| skip, pause, redirect, substitution in/out changing a cook's day | `NotificationsService.notifyCookOrderChange` | `{ cookId, businessDate, change, mealCountDelta, params: { count } }` aggregated per (cook, date, change) by `orders.flush_cook_notice` | none in catalogue; at-least-once (OQ-89) |
| substitution assigned and `orders.notifyCustomerOnSubstitution` | `NotificationsService.sendMessage` | `{ recipientUserId: customerId, template: 'orders.meal_substituted', params: { date } }` | job id; duplicates possible (OQ-06, OQ-89) |
Job retry follows platform JobQueue defaults (5 attempts, backoff 10, 60, 300, 900 s); final failure: ERROR, metric `dabba_orders_side_effect_failures_total{kind}`, and the dead job shows in ops admin. Covers: REQ-009, REQ-029, REQ-039, REQ-047.

## 3. Behaviour rules
Numbered, testable. Values in `code` are exact. Times are IST via platform `Clock`/`DeliveryCalendar`.

Order-book generation
- BR-1: The job `orders.generate_book` runs every calendar day at `orders.generationTime` (default `18:00` IST). Target dates: `BusinessCalendar.nextWorkingDay(today)`; plus `today` if `today` is a working day, has no `book` row and `now <= deliveryWindowEnd(today)`. A tick at 18:00 on Friday 2026-12-18 generates Monday 2026-12-21; at 18:00 on Saturday it generates Monday again and adds nothing (BR-3).
- BR-2: For each date the book is written in ONE transaction after `listScheduledMeals(date)` was read outside any transaction. The transaction first takes `pg_advisory_xact_lock(hashtext('orders.book:' || date))` exclusive; every subscription event handler takes the same lock shared before touching meals of that date.
- BR-3: Generation is idempotent: the unique live-chain index `(subscription_id, date, meal_seq) WHERE is_live` plus `ON CONFLICT DO NOTHING` means running it N times creates the same rows once; a rerun creates only meals missing from the book and never changes or deletes existing rows, never touches states of existing meals, never emits a second `orders.book.generated`.
- BR-4: Within a cook, meals are inserted in ascending `(subscriptionId, mealSeq)`; each `scheduled` list state reserves one unit of capacity via `CapacityGuard.reserve`; when spare reaches 0 the remaining ones are inserted as `unassigned` (T3, `state_reason = capacity_overflow`) with a `substitution_request` each, rank by that order. Result: `count(scheduled-occupying) <= declared` always. If the cook's `capacity_day.unavailable` is true (a report exists for the date) every meal of the cook is inserted `unassigned` (`state_reason = cook_unavailable`).
- BR-5: List state mapping: `scheduled` -> `scheduled`; `redirected` -> `scheduled` with `redirected = true` and `delivery_address` as supplied (assumed already the effective address, OQ-89); `skipped` -> `skipped`, `paused` -> `paused`, both with `late_adjustment = (skipOnTime === false)`; `isTrial` copied. Skipped/paused rows do not reserve capacity, except late ones when `orders.lateSkipFreesCapacity = false` (default), which reserve like scheduled ones and can therefore also overflow (OQ-84).
- BR-6: Dish and prices: `dishId` from `ScheduledMeal.dishId`, else the only dish of `CatalogService.getMenuForDate(cookId, date)` if exactly one, else `null` (OQ-88). `originalPricePaise = cookPricePaise = CatalogService.getDish(dishId).pricePaise` read at generation and frozen; `mealPricePaise = originalPricePaise`. Rows with `dishId = null` have null prices and are counted in `dabba_orders_meals_without_dish`; each refresh (BR-10) tries to resolve them.
- BR-7: After the insert, `book_adjustment_log` rows for the date with `applied_at IS NULL` are replayed in ascending `occurred_at` through the same handlers as live events (BR-21..BR-24) inside the same transaction, then marked applied.
- BR-8: Generation publishes `orders.meal.scheduled` for each `scheduled` meal inserted (inserts as `skipped`, `paused` or `unassigned` publish nothing), one `orders.book.generated`, and writes one audit entry `orders.book.generated` with the counts. Cooks with no meals in the list get no `capacity_day` row. Overflow requests created here are batched per `(date, cook)` with `batch_key = overflow:<date>:<cookId>` and one `orders.process_report` job each.
- BR-9: Generation never creates a meal for a date that is not a working day (`PLT_NOT_A_WORKING_DAY` for the manual endpoint; the job skips with INFO). A holiday added later (`platform.calendar.holiday_added`) for a date with a book: not handled in R1; ops cancels via subscriptions (OQ-89, noted).

Maintaining the book (subscriptions activated or changed after generation)
- BR-10: `orders.refresh_books` runs every 15 minutes (`orders.refreshIntervalMinutes`) and for each open date calls `listScheduledMeals(date)` and reconciles: (a) meals in the list with no live row are inserted under the capacity rule (BR-4) and publish `orders.meal.scheduled` with `origin = 'refresh'`; (b) for live `scheduled` rows whose list `deliveryAddress` or `restrictions` differ, the stored snapshot is updated (and `orders.meal.address_changed` published if the address changed) as long as the meal is not yet `ready`; (c) `dishId = null` rows are re-resolved.
- BR-11: Removal: a live row in `scheduled`, `substituted_in` (by chain key), `unassigned`, `skipped` or `paused` whose chain key is absent from a non-empty list becomes `cancelled` (T17, `is_live = false`, capacity released, `orders.meal.cancelled` reason `cancelled`), provided the number of such rows is at most `orders.reconcileMaxRemovalPercent` (10) percent of that date's live rows; otherwise none is removed, ERROR `orders.reconcile_guard_tripped` is logged and metric incremented. An empty list never removes anything. A changed `cookId` for a live `scheduled` chain is a removal plus an insertion under the new cook.
- BR-12: `subscriptions.subscription.activated` records the dirty dates (open dates) and enqueues `orders.refresh_book` per date with `dedupeKey refresh:<date>` and `runAt = now + 60 s`; 2,000 activations within 60 s cause one job per date. Within 2 minutes of the event the new subscription's meals exist for every open date (p95, spec 6).
- BR-13: No meal is added by refresh, activation or resume for a date whose cut-off has passed (`now > cutOffAt(date)`); such a subscriber starts on the next date.

Capacity enforcement (the single point)
- BR-14: `lockAndLoad` procedure (exact): (1) de-duplicate keys and sort ascending by `(date, cookId)` bytewise; (2) for each key in order run `INSERT INTO orders.capacity_day (cook_id, date, declared, assigned) VALUES ($1,$2,0,0) ON CONFLICT DO NOTHING` then `SELECT ... FROM orders.capacity_day WHERE cook_id=$1 AND date=$2 FOR UPDATE` with `SET LOCAL lock_timeout = orders.lockTimeoutMs`; (3) only after all rows are locked, call `CatalogService.getDeclaredCapacity(cookId, date)` for each (timeout `orders.catalogCallTimeoutMs`, on the ambient transaction connection) and store `declared`, `declared_source`; (4) every later decision in the transaction uses only these locked rows. Isolation level is READ COMMITTED.
- BR-15: Spare: `spare = unavailable ? 0 : max(0, declared - assigned)`. `reserve(n)` succeeds only if `spare >= n`, by `UPDATE capacity_day SET assigned = assigned + n, declared = $declared WHERE cook_id=$1 AND date=$2 AND NOT unavailable AND assigned + n <= $declared` affecting exactly one row; otherwise it throws `CapacityShortage` and the caller's transaction rolls back or tries another candidate. `release(n)` requires `assigned >= n`, else throws an invariant error (500 `PLT_INTERNAL`, ERROR, drift metric).
- BR-16: Every code path that changes `meal.occupies_capacity` (generation T1/T3/T4, resume T11, substitution T4/T14, skip/pause T10, shedding T13, report T13, cancel T17, late-skip rules) does so through `MealStateMachine` and therefore through `CapacityGuard` in the same transaction as the meal row change; `capacity_day.assigned` and the count of occupying rows change together or not at all.
- BR-17: Global lock order, in every transaction: (1) per-date book advisory lock (only generation, exclusive; adjustment handlers, shared), (2) capacity rows ascending `(date, cookId)`, (3) meal rows ascending `mealId` (`SELECT ... FOR UPDATE`), so no lock cycle exists; callers that must discover the cook before locking read the meal without lock, lock the capacity rows, then lock and re-validate the meal (state, `cook_id`, `version`); a mismatch rolls back and retries once from the start (then `PLT_CONFLICT`). Deadlock or lock timeout: `UnitOfWork` retries up to 3 times.
- BR-18: Substitution transaction (automatic and manual): lock {cook A of the meal, target cook B} for the date per BR-14; check B not `unavailable`, `spare(B) >= unit size`; lock meals; insert successor rows on B (`substituted_in`, `reserve(B, n)`); set original rows `substituted_out`, `is_live = false`, `release(A, n)` for those that occupied; write history, audit, events, side-effect jobs. All or nothing for the unit.
- BR-19: DB backstop: trigger `orders.capacity_day_guard` rejects (SQLSTATE `ORD01`, mapped to `PLT_INTERNAL` with ERROR log) any update where `NEW.assigned > OLD.assigned AND NEW.assigned > NEW.declared`. Updates that only lower `declared` are allowed (BR-44).
- BR-20: No endpoint, event handler or job can assign beyond capacity: there is no override, force flag or ops exception. If `CatalogService.getDeclaredCapacity` throws or times out, the operation fails closed with `ORD_CAPACITY_UNAVAILABLE` (503, retryable) and assigns nothing; handlers retry through the platform. `declared_source = 'none'` yields `capacity = 0` as returned; a WARN `orders.capacity_none` is logged and the book warning list of `orders.book.generated` names the cook (OQ-83).

Subscription events (idempotent consumers)
- BR-21: `skipped { subscriptionId, date, onTime }`: take shared book lock; log to `book_adjustment_log` (unique by `event.id`); find the live rows for `(subscriptionId, date)`. None exist: stop (replayed at generation, BR-7). For each live row in pre-dispatch or `unassigned`: set `skipped` (T10/T16), `late_adjustment = !onTime`, release capacity if `onTime` or `orders.lateSkipFreesCapacity` (if the row was occupying), cancel a pending substitution request (`cancelled`), publish `orders.meal.cancelled` (reason `skipped`) if it was pre-dispatch and enqueue a cook notice `change 'skip'`, `mealCountDelta = -1` only when capacity was released. Rows in `ready`, `picked_up`, `delivered`, `not_delivered`, `skipped`, `paused`: ignore with INFO `orders.transition_ignored`. Orders does not tell billing: subscriptions does (REQ-008, REQ-046).
- BR-22: `paused { datesOnTime, datesLate }`: as BR-21 per date, `paused` state; dates in `datesOnTime` have `late_adjustment = false`, in `datesLate` `true`; notice `change 'pause'` with the summed delta per date.
- BR-23: `resumed`: for each affected date with a live row in `skipped` or `paused` with `late_adjustment = false` and the date still open: under the BR-14 lock of the row's `cook_id`, if the cook is not `unavailable` and `spare >= 1` -> `scheduled` (T11: `reserve(1)`, publish `orders.meal.scheduled` with `origin = 'resume'`, cook notice `change = 'skip'` with `mealCountDelta = +1`, or `'pause'` if the row was `paused`); otherwise -> `unassigned` (T12, `state_reason = capacity_restored`) with a request (`trigger = capacity_restored`) and the standard substitution path. A restored meal is never given a slot by displacing a `substituted_in` meal (no preemption, OQ-86). Late-flagged rows are not restored (ignored).
- BR-24: `redirected { date, address, onTime }`: if `onTime` and the live row is pre-dispatch or `unassigned`: update `delivery_address` to `address`, clear `delivery_geo` (re-geocoded lazily, BR-38), `redirected = true`, publish `orders.meal.address_changed`, cook notice `change 'redirect'`, delta 0. If `onTime = false` or row beyond `ready`: not applied, INFO `orders.late_redirect_ignored` (OQ-84). No capacity effect. A substituted meal keeps its substitute cook (not re-run).
- BR-25: Stale-event guard: each applied adjustment sets `meal.last_adjustment_at = event.occurredAt`; an event whose `occurredAt` is earlier than the row's `last_adjustment_at` is ignored (INFO, metric `dabba_orders_event_ignored_total{reason="stale"}`). Redelivery of the same event is a no-op by platform receipt (BR-33 of platform) and by state.
- BR-26: Idempotency of the subscription handlers: applying any of BR-21..BR-24 twice for the same event, or two events for the same state in a row, yields the same final state, one history row per real change, one event per real change, and exactly one capacity movement.

Cook "cannot cook"
- BR-27: A report is valid only for `date >= today (IST)` and `BusinessCalendar.isWorkingDay(date)`; else `ORD_REPORT_DATE_INVALID`.
- BR-28: Cook cut-off (Proposed default, to confirm, OQ-81): for `date == today` a cook report is accepted until `deliveryWindowEnd(date) - orders.cookUnableCutOffMinutesBeforeWindowEnd` minutes (default 240, so `08:30:00.000` IST inclusive); one millisecond later -> `ORD_REPORT_CUTOFF_PASSED`. For a future date it is accepted at any time. Ops reports are accepted until `deliveryWindowEnd(date)` (12:30 IST).
- BR-29: One active report per `(cook_id, date)`; a second request returns the existing report (`alreadyReported = true`) without changing anything, whichever actor made the first.
- BR-30: Acceptance transaction (BR-14 lock on the cook's row): set `unavailable = true`; for every live meal of the cook and date in `scheduled` or `substituted_in`: T13 to `unassigned` with `state_reason = cook_unavailable`, `release`, create requests; meals in `ready`, `picked_up`, `delivered` stay. Publish `orders.cook.unavailable_reported`; audit `orders.cook.unavailable_reported` (actor, reason, affected count); enqueue the `cook_unable` alert (2.18), enqueue `orders.process_report`, publish `orders.meal.cancelled` (reason `unassigned`) for each moved meal. `affectedMeals` in the response equals the number moved.
- BR-31: When the report date has no book yet, the report is stored and `unavailable = true` is set on the capacity row; generation then applies BR-4.
- BR-32: After a report, no assignment of any kind to that (cook, date) can succeed: `spare = 0` (BR-15) so manual substitution, resume and refresh cannot add meals to the cook (`ORD_COOK_UNAVAILABLE` for the manual endpoint).
- BR-33: There is no withdrawal of a report in Release 1 (OQ-81).
- BR-34: The meal-level rule for a cook that is itself a substitute target: if cook B (holding `substituted_in` meals) reports unavailable, those meals go `unassigned` and are substituted again with `exclude_cook_ids` = {B, the meal's original cook, every cook that reported unavailable for the date}.
- BR-35: `catalog.cook.deactivated { cookId }`: for each date with a book where `now <= deliveryWindowEnd(date)` and the cook has live pre-dispatch meals, create a system report (`source = 'system'`, `reason = 'cook_deactivated'`) per BR-30. Idempotent per (cook, date) by BR-29.

Automatic substitution
- BR-36: Worker `orders.process_report` handles one report (or one overflow batch) and processes its `pending` requests strictly in ascending `rank`, one unit at a time. Rank (set when the requests are created) is the position in the order `(subscriptionId ascending, mealSeq ascending, mealId ascending)`. This is the deterministic rule for which meals are substituted first when spare capacity is short (Proposed default, to confirm, OQ-82).
- BR-37: One unit = all live `unassigned` meals of one subscription on the date (1 meal in Release 1; several for shared subscriptions, Release 2 flag). A unit is assigned to a single substitute cook that must have `spare >= unit size`. Units are independent (partial assignment across units): a unit with no candidate becomes `not_delivered` (BR-41) without affecting later units.
- BR-38: Inputs per unit (read outside any transaction): fresh `restrictions = SubscriptionsService.getDietaryRestrictions(customerId)` (if it fails, the job is retried; the snapshot is NOT used); `customerGeo` = `delivery_geo`, else `deliveryAddress.geo`, else `CatalogService.geocode(deliveryAddress)` (stored on the meal); if geocode fails 3 attempts (queue retry), the unit follows BR-41 with reason `geocode_failed`.
- BR-39: Candidate retrieval: `CatalogService.findSubstituteCandidates({ customerGeo, date, restrictions, excludeCookIds, limit: orders.substituteCandidateLimit })`, result in the order returned (nearest first, ascending `travelMinutes`; ties keep catalog's order). `excludeCookIds` = request's `exclude_cook_ids` (the meal's current cook, original cook, cooks that reported unavailable, and cooks already found without spare in this run). Candidates with `travelMinutes > orders.substituteMaxTravelMinutes` (when set) are dropped. If no candidate in a round has spare, the cooks tried are added to the exclusion and another round is requested, up to `orders.substituteMaxRounds` (3) rounds.
- BR-40: For each candidate, in order: (1) defence in depth: `CatalogService.isDishSafeFor(candidate.dishId, restrictions).safe` must be true and `CatalogService.getDish(candidate.dishId).cookId == candidate.cookId`, else the candidate is rejected (WARN `orders.candidate_rejected`, metric); (2) run the BR-18 transaction; if `spare < unit size` (or the cook is `unavailable`) the transaction ends without change and the next candidate is tried; the first candidate that commits wins. `cookPricePaise = candidate.pricePaise` (re-read from `getDish`), `originalPricePaise` is kept from the original row, `mealPricePaise` = `originalPricePaise` when `orders.substitutionBilledPrice = 'original'` (default) else `cookPricePaise` (OQ-06); both prices are stored and included in the event and audit entry; orders does not decide who pays the difference.
- BR-41: No-substitute path (T15), one transaction: meal `unassigned` -> `not_delivered`, `state_reason` in (`no_candidate`, `deadline_passed`, `geocode_failed`, `catalog_error`), request `no_substitute`; publish `orders.substitution.not_found` and `orders.meal.not_delivered { reason: 'no_substitute' }`; audit `orders.meal.not_delivered`; enqueue (a) `BillingService.recordMealOutcome` with outcome `not_delivered` (REQ-009) unless `isTrial` (trial meals carry no payment, no credit) or price unknown, and (b) the `no_substitute` alert (REQ-047) with params `trial`/`priceMissing` when applicable; the cook's `cook_unable` alert already exists (REQ-039). A meal with unknown price is alerted so ops can credit manually through billing adjustments.
- BR-42: Deadline: a request whose date is today and `now > deliveryWindowEnd(date)`, or whose date is in the past, is resolved by BR-41 with reason `deadline_passed` without calling catalog; `orders.sweep_requests` enforces this for stuck requests.
- BR-43: Successful substitution side effects (same transaction): successor row `substituted_in` (`substituted_from_cook_id`, `substituted_from_meal_id`, `origin = 'substitution'`, copies address, geo, restrictions, `isTrial`, `mealSeq`), original row `substituted_out` with `successor_meal_id`; request `assigned` with `resolved_meal_id`; event `orders.meal.substituted` (only this event, no `orders.meal.scheduled` for the successor); audit `orders.meal.substituted` including both prices, `trigger`, candidate `travelMinutes`; cook notices `substitution_in` +1 for B and, when the trigger is not `cook_unavailable`, `substitution_out` -1 for A; optional customer message (2.18).

Capacity lowered
- BR-44: `catalog.capacity.changed`: for each (cook, date) row of the cook with `date >= today` and an open or in-progress date (a row exists), take the BR-14 lock (which re-reads `declared`) and store the new `declared`. Raising capacity only increases spare.
- BR-45: If `assigned > declared` after the update: set `overbooked_since = now` if null, audit `orders.capacity.reduced` (before/after declared, assigned), raise the capacity alert (2.18), and apply the policy `orders.shedOnCapacityDrop`: `auto_before_cutoff` (default; sheds only if `now <= cutOffAt(date)`), `auto_always`, `alert_only`. Shedding moves exactly `excess = assigned - declared` occupying meals (or as many as exist in pre-dispatch states) to `unassigned` (T13, `capacity_reduced`) choosing: first all `substituted_in` rows, newest first (`created_at` descending, then `mealId` descending), then own meals by `subscriptionId` descending, `mealSeq` descending, `mealId` descending. Meals in `ready` or later are never shed. Each shed meal gets a request (cook excluded) and goes through BR-36..BR-43 (OQ-85).
- BR-46: While `assigned > declared` spare is 0 (BR-15): nothing can be added. Skips and cancellations lower `assigned`; when `assigned <= declared` `overbooked_since` is cleared.
- BR-47: Lowered declared capacity never deletes or changes meals that are not shed; no state transitions except those in BR-45.

Audit and consistency
- BR-48: Job `orders.capacity_audit` every 300 s for dates today and next working day: recomputes `count(*) FILTER (WHERE occupies_capacity)` per (cook, date) and compares with `assigned`: mismatch -> ERROR `orders.capacity_drift`, metric `dabba_orders_capacity_counter_drift` set to the count of mismatching rows (alarm if > 0), no automatic repair. It also counts rows with `assigned > declared AND overbooked_since IS NULL` into `dabba_orders_capacity_violations_total` (alarm on any increment).
- BR-49: Every state change writes one `meal_state_history` row in the same transaction (from, to, reason, actor, causing `event_id` when event driven). Audit entries (platform `AuditLog`) are written for: book generation, cook report, substitution (automatic and manual, with both prices and reason), no-substitute decision, capacity reduction. Actor is `{type:'system', component:'orders.substitution'}` for automatic work, the user for HTTP, `{type:'job'}` for jobs.

Cook notices
- BR-50: Order changes that alter a cook's meal count (skip, pause, resume, substitution in/out) increment `cook_notice_pending(cook_id, date, change)` inside the transaction and enqueue `orders.flush_cook_notice` (`dedupeKey notice:<cookId>:<date>`, delayed `orders.cookNoticeDebounceSeconds` = 30 s). The flush job reads and zeroes the counters in one transaction and calls `NotificationsService.notifyCookOrderChange({ cookId, businessDate, change, mealCountDelta, params: { count } })` once per non-zero change; redirects (delta 0) send `change 'redirect'`, `mealCountDelta = 0`. Timing relative to the cook's market trip is open (REQ-029, OQ-80).
- BR-51: Notices are not sent for changes to dates whose books do not exist, nor for late skips that keep capacity (delta 0 and no change in cook's work).

Delivery status and ready
- BR-52: `delivery.meal.picked_up`: rows in `scheduled`, `substituted_in`, `ready` -> `picked_up` (T6; `readyAt` stays null if the cook never marked); any other state: ignore. `delivery.meal.delivered`: pre-dispatch, `ready`, `picked_up` -> `delivered` (T7); `not_delivered` with `state_reason = delivery_failed` -> `delivered` (T9); else ignore. `delivery.meal.failed`: pre-dispatch, `ready`, `picked_up` -> `not_delivered` with `state_reason = delivery_failed` (T8) and publishes `orders.meal.not_delivered { reason: 'delivery_failed' }`; it does NOT call billing (delivery does, REQ-009).
- BR-53: Delivery progress is monotonic: an event for a lower rank than the current state is ignored; `delivered` never reverts except via T9 as above.
- BR-54: `orders.meal.ready` is published at most once per meal. Only the meal's own cook (principal `userId == cook_id`) can mark ready; ops cannot (ops see status only).
- BR-55: Meals already `ready` or later when the cook reports unavailable are untouched (BR-30) and keep progressing with delivery events; `unassigned` rows cannot be marked ready (`ORD_INVALID_STATE`).

Board and queries
- BR-56: `OpsBoard.summary.totalsByState` counts live rows by state; per cook `declared`, `assigned`, `spare`, `unavailable`, `overbooked`, `byState`; `openSubstitutionRequests` = requests with status `pending`. A meal in `unassigned` or `not_delivered` with reason `no_substitute` is flagged `attention = true` in `OpsMealRow`.
- BR-57: Cook book `summary.byDish` counts rows in pre-dispatch, `ready`, `picked_up`, `delivered` (what the cook cooks or cooked) per `dishId` (`null` dish grouped as `unknown`); `toCook` = pre-dispatch count.

Privacy
- BR-58: The cook book and its events never contain customer name or address; `restrictions` are shown to the cook as `{ allergens, diet, noOnion, noGarlic }` per meal (needed for food safety, REQ-011). Redaction and retention per design 4.9; logs contain no `deliveryAddress` or `restrictions`.

## 4. Data contracts

### 4.1 Types
```ts
type MealState = 'scheduled' | 'ready' | 'picked_up' | 'delivered' | 'skipped' | 'paused' | 'cancelled'
               | 'not_delivered' | 'substituted_out' | 'substituted_in' | 'unassigned';
interface Meal {
  mealId: string;                       // 'mel_' + ULID
  subscriptionId: string; customerId: string; cookId: string; originalCookId: string;
  date: BusinessDate; mealSeq: number;  // >= 1
  dishId: string | null;
  state: MealState; stateReason: string | null;
  isLive: boolean; occupiesCapacity: boolean;
  lateAdjustment: boolean; redirected: boolean; isTrial: boolean;
  deliveryAddress: Address;             // catalog type
  deliveryGeo: GeoPoint | null;
  restrictions: DietaryRestrictions;    // catalog type
  substitutedFromCookId?: string; substitutedFromMealId?: string; successorMealId?: string;
  originalPricePaise: Paise | null; cookPricePaise: Paise | null; mealPricePaise: Paise | null;
  priceDifferencePaise: Paise | null;   // cookPricePaise - originalPricePaise, null if either null
  readyAt: Instant | null; statusChangedAt: Instant; createdAt: Instant; version: number;
}
```
`Meal` is the catalogue's `Meal { mealId, subscriptionId, customerId, cookId, date, dishId, state, deliveryAddress, substitutedFromCookId? ... }` plus added fields (names listed in the catalogue are unchanged).

### 4.2 Request bodies
```ts
interface CookUnavailableRequest { date: BusinessDate; reason: 'illness'|'gas_cylinder_finished'|'festival'|'other'; note?: string /* <= 500 */ }
interface CookReportResult { reportId: string; cookId: string; date: BusinessDate; reason: string; status: 'processing'; affectedMeals: number; alreadyReported: boolean }
interface OpsSubstitutionRequest { mealId: string; toCookId: string; dishId: string; reason: string /* 5..500 */ }
interface BatchReadyRequest { mealIds: string[] /* 1..200, unique */ }
```
Unknown fields rejected (platform).

### 4.3 Responses
```ts
interface CapacityView { declared: number; assigned: number; spare: number; unavailable: boolean; overbooked: boolean }
interface CookMealView { mealId; mealSeq: number; dishId: string | null; state: MealState; stateReason: string | null;
  isSubstituteIn: boolean; lateAdjustment: boolean; readyAt: Instant | null;
  restrictions: { allergens: AllergenTag[]; diet?: DietTag; noOnion?: boolean; noGarlic?: boolean } }
interface CookBook { date: BusinessDate; cookId: string; generated: boolean; capacity: CapacityView;
  summary: { byState: Record<MealState, number>; byDish: { dishId: string | 'unknown'; count: number }[]; toCook: number };
  items: CookMealView[]; page: { limit: number; nextCursor: string | null } }
interface OpsMealRow { mealId; subscriptionId; customerId; cookId; originalCookId; mealSeq: number; dishId: string | null;
  state: MealState; stateReason: string | null; attention: boolean; lateAdjustment: boolean; redirected: boolean;
  deliveryAddress: Address; readyAt: Instant | null; statusChangedAt: Instant; substitutedFromCookId?: string; priceDifferencePaise: Paise | null }
interface OpsBoard { date: BusinessDate; generated: boolean; generatedAt: Instant | null;
  summary: { totalsByState: Record<MealState, number>; openSubstitutionRequests: number;
    cooks: ({ cookId: string; byState: Record<MealState, number> } & CapacityView)[] };
  items: OpsMealRow[]; page: { limit: number; nextCursor: string | null } }
interface MealHistoryEntry { from: MealState | null; to: MealState; reason: string | null; actor: Actor; eventId: string | null; at: Instant }
interface SubstitutionRequestView { requestId: string; trigger: string; status: 'pending'|'assigned'|'no_substitute'|'cancelled'|'manual'; rank: number; attempts: number; resolvedMealId: string | null }
```

### 4.4 Persisted data
See design.md section 4 for all tables (`meal`, `capacity_day`, `book`, `book_adjustment_log`, `cook_report`, `substitution_request`, `meal_state_history`, `cook_notice_pending`). `cook_notice_pending(cook_id, date, change, delta)`, PK `(cook_id, date, change)`.

### 4.5 Event payload TypeScript
Exactly the payload columns in 2.13; `readyAt` is `Instant`; money fields are `Paise`. `orders.meal.ready` payload is exactly `{ mealId, cookId, date, readyAt }` as in the catalogue.

### 4.6 Error codes (`defineErrors('ORD', ...)`)
| Code | HTTP | retryable |
|------|------|-----------|
| `ORD_MEAL_NOT_FOUND` | 404 | no |
| `ORD_COOK_NOT_FOUND` | 404 | no |
| `ORD_INVALID_STATE` | 409 | no |
| `ORD_CAPACITY_EXCEEDED` | 422 | no |
| `ORD_CAPACITY_UNAVAILABLE` | 503 | yes |
| `ORD_COOK_UNAVAILABLE` | 422 | no |
| `ORD_REPORT_DATE_INVALID` | 422 | no |
| `ORD_REPORT_CUTOFF_PASSED` | 422 | no |
| `ORD_READY_DATE_INVALID` | 422 | no |
| `ORD_DISH_NOT_AVAILABLE` | 422 | no |
| `ORD_DISH_NOT_SAFE` | 422 | no |
i18n keys `errors.ORD_*` are added for the cook and ops namespaces.

## 5. Dependencies
| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|
| catalog (per contracts catalogue) | `getDeclaredCapacity`, `findSubstituteCandidates`, `getDish`, `getMenuForDate`, `isDishSafeFor`, `geocode`, `getCookProfile`; events `catalog.capacity.changed`, `catalog.cook.deactivated` | `getDeclaredCapacity` failure: fail closed, `ORD_CAPACITY_UNAVAILABLE`, nothing assigned (BR-20). Candidate search failure: request stays `pending`, job retried; after 3 attempts or deadline: T15 `catalog_error`. `geocode` failure: BR-38. `getDish`/`isDishSafeFor` failure: candidate skipped, retried by job |
| subscriptions (per contracts catalogue) | `listScheduledMeals`, `getDietaryRestrictions`; events `skipped|paused|resumed|redirected`, `subscription.activated` | List failure: generation job retries (3 attempts), ops can use 2.9; refresh job retries next tick. `getDietaryRestrictions` failure: job retry, never fall back to the snapshot for substitution (allergy safety) |
| billing (per contracts catalogue) | `BillingService.recordMealOutcome` (outcome `not_delivered`) | Via `orders.side_effect` with key `orders:not_delivered:<mealId>`; retried 5 times; final failure: ERROR, metric, ops-visible dead job; billing is idempotent per (subscriptionId, date) |
| notifications (per contracts catalogue) | `raiseOpsAlert` (`cook_unable`, `no_substitute`), `notifyCookOrderChange`, `sendMessage` | Via `orders.side_effect`/flush job; retried; alert dedupe keys prevent duplicates; notices at-least-once |
| delivery (events only) | `delivery.meal.picked_up`, `delivered`, `failed` | Order-tolerant, monotonic handling (BR-52, BR-53); dead letters via platform |
| platform | `UnitOfWork`, `EventBus`, `JobRunner`, `JobQueue`, `AuditLog`, `ConfigService`, `BusinessCalendar`, `DeliveryCalendar`, `Clock`, `@Idempotent`, `@Roles`, PII registry | Standard platform behaviour; database down -> `PLT_UNAVAILABLE` |
| PostgreSQL (schema `orders`) | row locks, advisory locks, trigger | Lock timeout/deadlock retry (BR-17) |

## 6. Non-functional targets
All numbers are "Proposed target (to confirm with Aniruddha/Rahul)", sized for 15 cooks / 2,000 subscribers at launch, 50 cooks later, and consistent with platform PT-01..PT-12.

| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-003 | 0 capacity violations. Invariants at every committed state: I1 `assigned <= declared` for every (cook, date) unless `overbooked_since` is set because declared was lowered after assignment; I2 `assigned == count(occupying meals)`; I3 each (subscription, date, meal_seq) has exactly one live row; I4 no committed update increases `assigned` beyond `declared` (trigger never fires in correct code) | Concurrency test CT-CAP below (CI on every PR, 1,000 iterations nightly); `orders.capacity_audit` in production (alarm on any violation or drift) |
| NFR-003 | Lock hold per assignment transaction p95 <= 50 ms, p99 <= 200 ms with 50 concurrent writers on one (cook, date); assignment transaction p95 <= 100 ms | k6/Testcontainers benchmark task (T-orders-032); metric `dabba_orders_capacity_lock_wait_seconds` |
| NFR-001 / NFR-005 | Generation of 2,000 meals for 15 cooks: p95 <= 60 s; 7,000 meals for 50 cooks: <= 180 s. Book for the next working day exists within 10 minutes of `orders.generationTime` (about 12 hours before the 06:30 cut-off). Refresh of one date p95 <= 20 s | Load test with seed data (M6); job metric |
| REQ-028 | After a cook report: first assignment within 10 s, all 133 units of a cook resolved (assigned or credited) within 120 s p95; unit processing is sequential per report, reports in parallel (`orders.substitutionConcurrency` = 4 workers) | Integration test with fake catalog latency 50 ms; production metric `dabba_orders_substitution_duration_seconds` |
| REQ-040 | Board `GET` p95 <= 300 ms (PT-04 read) for a date with 2,000 meals (summary aggregate plus 100-row page); status visible on the board within 5 s p95 after the delivery event is published | Load test; event lag metric |
| REQ-029 | Cook notice sent within 30 s (debounce) plus relay lag of the order change | Integration test with `FakeClock` |
| NFR-006 | 0 customer name/address in cook endpoints and logs | Contract test with PII fixtures (platform BR-51) |
| NFR-008 | Every substitution and no-substitute decision has a `meal_state_history` row and an audit row with `causeEventId` when event driven | Contract tests |

### Concurrency test CT-CAP (the proof of 0 violations)
Run with Testcontainers PostgreSQL, real `UnitOfWork`, `FakeCatalog` (programmable declared capacity and candidate lists) and `FakeClock`; no mocks of the lock. Setup: cooks A, B, C each declared 20 (B and C start with 10 own meals, A with 60 meals so 40 overflow), 300 customers. Worker pool of 16 connections running these operations concurrently and repeatedly (randomised order, seeded):
1. `generate(date)` called 3 times simultaneously.
2. Cook A reports unavailable (cook and ops simultaneously, same date) triggering automatic substitution into B and C.
3. 40 manual `POST /orders/ops/substitutions` from A's meals into B.
4. 50 skip + resume pairs on B's own meals (resume needs a free slot).
5. `catalog.capacity.changed` events flipping B between 20 and 12 (FakeCatalog changes, then handler), including values below `assigned`.
6. Refresh job runs every 100 ms.
A test hook `RaceWindowHook` (compiled only in the test build) sleeps 0-20 ms between reading a candidate/row and writing, to widen race windows. A sampler reads `capacity_day` and `count(occupying)` every 10 ms. Pass criteria after each iteration and at every sample: I1..I4 hold; the number of `ORD_CAPACITY_EXCEEDED`/`CapacityShortage` outcomes may be > 0 (expected) but the number of committed over-assignments is exactly 0; every chain has one live row; totals reconcile (meals assigned + unassigned + not_delivered + skipped + paused = customer meals). Negative control: with `test.disableCapacityLock = true` (lock replaced by no-op) the same suite must report at least one I1 or I4 violation within 100 iterations, proving the test can detect a broken implementation. Additional deterministic cases: two simultaneous `reserve` on the last free slot (exactly one succeeds); substitution A->B racing a skip on the same meal (final state consistent, capacity counters equal real counts); lowering declared below assigned (overbooked, shedding order BR-45, no negative spare).

## 7. Configuration
Keys follow platform `defineConfig` (owner `orders`). R = runtime editable by ops.

| Name | Purpose | Default | R |
|------|---------|---------|---|
| `orders.generationTime` | Local time (HH:mm, IST) the job generates the next working day's book | `"18:00"` (Proposed default, to confirm, OQ-80); change needs restart (cron registered at boot) | no |
| `orders.refreshIntervalMinutes` | Period of open-book reconcile | `15` | no |
| `orders.reconcileMaxRemovalPercent` | Guard on removals in one reconcile | `10` | yes |
| `orders.cookUnableCutOffMinutesBeforeWindowEnd` | Cook report deadline on the day (minutes before `schedule.deliveryWindowEnd`) | `240` (08:30 IST; Proposed default, to confirm, OQ-81) | yes |
| `orders.substituteCandidateLimit` | `limit` passed to `findSubstituteCandidates` | `10` | yes |
| `orders.substituteMaxRounds` | Candidate rounds per unit | `3` | yes |
| `orders.substituteMaxTravelMinutes` | Extra cap on candidate `travelMinutes` | unset (no extra cap; catalog limits apply) | yes |
| `orders.substitutionConcurrency` | Parallel `orders.process_report` workers | `4` | no |
| `orders.lateSkipFreesCapacity` | Late (after cut-off) skip/pause releases the slot | `false` (cook still prepares; OQ-84, OQ-04, OQ-34) | yes |
| `orders.shedOnCapacityDrop` | Policy when declared < assigned: `auto_before_cutoff`, `auto_always`, `alert_only` | `auto_before_cutoff` (OQ-85) | yes |
| `orders.substitutionBilledPrice` | `mealPricePaise` of a substituted meal: `original` or `substitute` | `original` (OQ-06) | yes |
| `orders.notifyCustomerOnSubstitution` | Send customer message on substitution | `false` (OQ-06) | yes |
| `orders.cookNoticeDebounceSeconds` | Aggregation delay of cook order-change notices | `30` | yes |
| `orders.cookBookMaxDaysAhead` | Cook book date horizon | `7` | no |
| `orders.maxBatchReady` | Batch ready size | `200` | no |
| `orders.lockTimeoutMs` | `lock_timeout` for capacity/meal locks | `5000` | no |
| `orders.catalogCallTimeoutMs` | Timeout of `getDeclaredCapacity` under lock | `2000` | no |
| `orders.capacityAuditIntervalSeconds` | Audit job period | `300` | no |
| `orders.pii.retentionDays` | Anonymise meal address/geo/restrictions after the delivery date | `90` (Proposed, OQ-41 (platform)) | no |
Existing platform keys used: `schedule.cutOffHours`, `schedule.deliveryWindowEnd`, `flag.release2.sharedSubscriptions` (meal_seq > 1 only when on), `catalog.defaultWeekdayCapacity` (read by catalog).

## 8. Out of scope
- Admission control: refusing a subscription because the cook is full (OQ-83).
- Skip/pause/redirect decisions, cut-off checks, customer credits for skips (subscriptions, billing).
- Declared capacity entry, menus, prices, search (catalog); routes, rider tasks, stage times other than `ready`, box custody, billing calls for delivered/failed meals (delivery).
- Ledger, price-difference settlement and cook payout for substituted meals (billing; OQ-06, OQ-34).
- Withdrawing a "cannot cook" report; ops cancelling a meal (PT-08 mentions "cancelled by ops with a recorded reason": needs a REQ, OQ-87); rescuing a meal after a no-substitute credit (OQ-87).
- Reacting to holiday changes after a book exists (BR-9); re-picking a substitute when a customer redirects after substitution (BR-24).
- Shared-subscription behaviour beyond `meal_seq` and the unit rule (Release 2, M7, behind `flag.release2.sharedSubscriptions`).
- Ratings-based candidate order (Release 2; candidate order is catalog's nearest-first).
- Any UI.

## 9. Open questions
Existing and relevant: OQ-03 (real capacity per cook; decides how often overflow and no-substitute occur), OQ-04 (cook pay for late-skipped meals), OQ-06 (price difference payer; customer told of substitution), OQ-17 (ops user count), OQ-25 (capacity per day, answered), OQ-31, OQ-34 (cook pay for substituted and late-skipped meals), OQ-41 (platform) (retention).

| # | Question | Owner | Needed by |
|---|----------|-------|-----------|
| OQ-80 (orders) | When must the book be generated and how far ahead (`orders.generationTime`)? Proposed default 18:00 IST for the next working day. Do cooks need earlier or weekly previews for their market trip (REQ-029 timing is TBD)? How early before the cook's trip must a change notice arrive? | Rahul, Aniruddha | Before M3 |
| OQ-81 (orders) | Until when can a cook report "cannot cook" for the same day (proposed 08:30 IST, 240 minutes before 12:30) and can ops report until 12:30? Can a report be withdrawn? Should deactivating a cook (`catalog.cook.deactivated`) automatically trigger the same substitution (needs a REQ if not intended)? | Rahul | Before M3 |
| OQ-82 (orders) | Which meals are substituted first when spare capacity is short? Proposed: oldest subscription first (FIFO). Alternatives: paying subscribers before free-trial meals, or fewest-safe-candidates first. Also assignment is partial per unit (not all-or-nothing): confirm. | Rahul, Aniruddha | Before M3 |
| OQ-83 (orders) | Who prevents more subscribers than a cook's declared capacity? Not in any contract: orders can only turn the excess into unassigned meals at generation. Needs a REQ and an interface (catalog or subscriptions check at subscribe time; note orders -> subscriptions already exists so the check cannot live behind an `OrdersService` call without a cycle). Also: should a cook with `declared_source = 'none'` (no capacity) receive any meals? | Aniruddha, Rahul | Before M3 |
| OQ-84 (orders) | A skip, pause or redirect made after the cut-off: is the meal still cooked and does it keep the cook's slot (default `orders.lateSkipFreesCapacity = false`)? Is a late redirect applied (default: not applied) or charged? Depends on OQ-04, OQ-34. | Rahul, Aniruddha | Before M3 |
| OQ-85 (orders) | When a cook lowers declared capacity below already-assigned meals: shed the excess automatically before the cut-off (default, newest substitutes first, then newest subscriptions) or only alert ops? After the cut-off? | Rahul | Before M3 |
| OQ-86 (orders) | A customer un-skips or resumes and the freed slot was taken by a substitute: default is no preemption, so the resumed meal is itself substituted or credited. Should own subscribers outrank substitutes? | Rahul, Aniruddha | Before M3 |
| OQ-87 (orders) | The no-substitute credit is recorded immediately (REQ-009). Billing has no reversal, so ops cannot rescue the meal afterwards. Should credit be delayed (for example until 10:30) to allow a manual rescue, or should billing offer a reversal? Also PT-08 mentions meals "cancelled by ops with a recorded reason": which requirement defines that action and its billing effect? | Aniruddha, Shatakshi | Before M3 |
| OQ-88 (orders) | How is the dish for a day determined when the cook's menu has several dishes and `ScheduledMeal.dishId` is absent (customer choice, cook rotation)? What happens to a meal with no dish or price at cut-off (alert, block)? Trial meals: confirm no credit is owed (proposed: none). | Aniruddha | Before M3 |
| OQ-89 (orders) | CONTRACT-CHANGE (reconcile with sibling specs): (a) `subscriptions.delivery.resumed` payload and whether it also reverses an on-time skip (assumed `{subscriptionId, dates[]}`); (b) `subscriptions.subscription.activated` payload (only `subscriptionId` used) and missing events `subscriptions.subscription.cancelled` / changed (cook or default address change; orders compensates with the 15-minute refresh, BR-10/BR-11); (c) `ScheduledMeal.deliveryAddress` must be the effective (redirected) address for `redirected` meals and `dishId`/price availability; (d) `orders.meal.substituted.mealId` is the NEW meal, `originalMealId` added; delivery should cancel tasks of the original; (e) `NotificationsService.notifyCookOrderChange` needs an optional `dedupeKey` (orders retries at-least-once); template `orders.meal_substituted` must exist for `sendMessage`; (f) `catalog.capacity.changed` payload (assumed `{cookId, date?}`); (g) delivery event payloads (only `mealId` used); (h) `platform.calendar.holiday_added` for a date with a book is unhandled. | Coordinator | Reconciliation pass |
