# Design: orders

- Module ID: MOD-orders
- Status: Draft
- Covers: REQ-006, REQ-009, REQ-024, REQ-027, REQ-028, REQ-029, REQ-039, REQ-040, REQ-047, NFR-003 (also supports REQ-011 substitution diet safety, REQ-038 ready stage time, REQ-046 late-skip record; those are owned by catalog, delivery and subscriptions/billing)

All platform conventions (IDs, `Paise`, `Instant`, `BusinessDate`, error envelope, `@Idempotent`, `UnitOfWork`, `EventBus`, `JobRunner`, `JobQueue`, `AuditLog`, `ConfigService`) are used exactly as defined in `modules/platform/spec.md` and are not redefined here. Cross-module names follow the coordinator contracts catalogue. Numeric values and defaults marked "Proposed default, to confirm" are configuration, not facts.

## 1. Purpose and boundaries
`orders` is the single place that knows which meal is cooked by which cook on which working day, and the only place that may increase the number of meals assigned to a cook.

Owns:
- The daily order book per (cook, `BusinessDate`): one `Meal` per customer meal, generated at `orders.generationTime` from `SubscriptionsService.listScheduledMeals` and kept in step with subscription events.
- The Meal state machine (section 5.1) including substitution states.
- The capacity cap (REQ-024, NFR-003): one `capacity_day` row per (cook, date) is the only writer of "assigned meals"; every assignment, from any caller, goes through one component (`CapacityGuard`) in a PostgreSQL transaction with row locks.
- Cook "cannot cook" reports (cook or ops, REQ-027) and automatic substitution (REQ-028), including the no-substitute path (credit via billing REQ-009, ops alerts REQ-047 and REQ-039).
- Cook-facing order book and "ready" marking (stage time for REQ-038), cook order-change notices (REQ-029 trigger), and the ops per-meal status board (REQ-040) fed by delivery events.

Does not own:
- Skip/pause/redirect rules, the 6-hour cut-off decision and telling billing about skip credits (subscriptions). Orders only mirrors their outcome on meals.
- Declared capacity values, menus, dish tags, prices, candidate search and travel times (catalog). Orders reads them.
- Routes, rider tasks, stage times other than "ready", box custody, delivered/failed marking and the billing call for delivered or failed meals (delivery).
- Ledger, credits, payouts (billing); alert delivery and cook message delivery (notifications).
- Whether a customer may subscribe to a cook whose capacity is already fully committed (admission control: not in any contract, OQ-83 (orders)).

## 2. Context
Upstream (orders calls): catalog, subscriptions, billing, notifications, platform. Downstream (call orders or consume its events): delivery (`listMealsForDate`, `getMeal`, `orders.meal.*` events), cook-app and ops-web (HTTP). Orders consumes events from subscriptions, catalog and delivery; no dependency cycle because those modules never call orders synchronously except delivery (delivery depends on orders; orders only consumes delivery events).

```mermaid
flowchart LR
  SUB[subscriptions] -- listScheduledMeals / getDietaryRestrictions --> ORD
  SUB -. skipped, paused, resumed, redirected, activated .-> ORD
  CAT[catalog] -- getDeclaredCapacity / findSubstituteCandidates / getDish / isDishSafeFor / geocode --> ORD
  CAT -. capacity.changed, cook.deactivated .-> ORD
  DEL[delivery] -. meal.picked_up, delivered, failed .-> ORD
  subgraph ORD[orders]
    GEN[BookGenerator<br/>job + refresh]
    ADJ[AdjustmentHandlers<br/>subscription events]
    CG[CapacityGuard<br/>row lock, single enforcement point]
    SM[MealStateMachine<br/>+ history]
    REP[CookReportService]
    SUBST[SubstitutionService<br/>worker]
    BOARD[BookQueries<br/>cook book, ops board]
    SFX[SideEffectWorker<br/>billing, alerts, notices]
  end
  GEN --> CG
  ADJ --> CG
  REP --> SM
  SUBST --> CG
  CG --> SM
  SM --> SFX
  ORD --> BIL[billing.recordMealOutcome]
  SFX --> NOT[notifications<br/>raiseOpsAlert, notifyCookOrderChange, sendMessage]
  SFX --> BIL
  ORD -. orders.meal.* events .-> DEL
  CA[cook-app] --> BOARD
  CA --> REP
  OW[ops-web] --> BOARD
  OW --> REP
  OW --> SUBST
  ORD --> PLT[platform: UnitOfWork, EventBus, JobRunner, JobQueue, AuditLog, Config]
```

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| `BookGenerator` | Platform job `orders.generate_book` (at `orders.generationTime`) and queue job `orders.refresh_book`. Reads `listScheduledMeals(date)` outside any transaction, then writes the whole date in one transaction under a per-date advisory lock and the capacity row locks. Idempotent upsert. Also runs reconcile (add missing, update address, remove absent within a guard) for open books. |
| `AdjustmentHandlers` | Idempotent consumers of `subscriptions.delivery.skipped`, `paused`, `resumed`, `redirected` and `subscriptions.subscription.activated`. Applies changes to the live meal; logs changes that arrive before the book exists (`book_adjustment_log`) so generation replays them. |
| `CapacityGuard` | The only code that writes `capacity_day.assigned`. API: `lockAndLoad(tx, keys)`, `reserve(tx, row, n)`, `release(tx, row, n)`. Locks rows in ascending (date, cookId) order, reads `CatalogService.getDeclaredCapacity` AFTER the lock, refuses on shortage. Backed by a DB trigger that rejects any increase past `declared`. |
| `MealStateMachine` | Holds the transition table (section 5.1); the only writer of `meal.state`; calls `CapacityGuard` for transitions that change "occupies capacity"; appends `meal_state_history`; publishes events in the same transaction. |
| `CookReportService` | Cook/ops/system "cannot cook" reports: validation, report cut-off, idempotency per (cook, date), moves affected meals to `unassigned`, creates `substitution_request` rows, enqueues `orders.process_report`, publishes `orders.cook.unavailable_reported`, enqueues the `cook_unable` alert. Also entry for `catalog.cook.deactivated` and capacity shedding. |
| `SubstitutionService` | Worker `orders.process_report`: per request unit, finds candidates, verifies diet safety, assigns under capacity lock, or runs the no-substitute path. Also serves `POST /orders/ops/substitutions` (manual, same guard). |
| `DeliveryEventConsumer` | Maps `delivery.meal.picked_up|delivered|failed` to state changes (monotonic, order-tolerant). |
| `CapacityEventConsumer` | `catalog.capacity.changed` and `catalog.cook.deactivated`: refresh declared, flag over-assignment, shed per policy. |
| `BookQueries` | Read models: cook book, ops board (summary counts plus paged meals), meal detail with history, `OrdersService` functions. |
| `SideEffectWorker` | JobQueue worker `orders.side_effect`: performs calls to billing and notifications outside the business transaction, with idempotency/dedupe keys, retried by the queue. Jobs are enqueued inside the business transaction (no lost or phantom effects). |
| `CapacityAudit` | Jobs `orders.capacity_audit` (counter vs real count, violations metric) and `orders.sweep_requests` (re-enqueue stuck requests). |

## 4. Data model
Schema `orders` (module-owned, PD-10; Kysely; forward-only migrations in `modules/orders/migrations`). IDs from platform; new prefixes proposed here for the registry (platform 4.1 allows owner additions): `sbr` substitution request, `rpt` cook unavailability report. `mel` (meal) is already registered. `cookId` and `customerId` values are the `usr_` IDs issued by identity (contract: `cookId = usr_ id of the cook role`); orders treats them as opaque strings and never parses the prefix.

### 4.1 `meal` (one row per customer meal per hop)
A customer meal (subscription, date, `meal_seq`) can have a chain of rows: the original on cook A and, after substitution, a successor on cook B. Exactly one row of a chain is "live".

| Column | Type | Notes |
|--------|------|-------|
| **meal_id** | text PK | `mel_...` |
| subscription_id, customer_id | text not null | from `ScheduledMeal` |
| cook_id | text not null | cook who is to cook this row |
| original_cook_id | text not null | cook of the subscription (equals `cook_id` unless `substituted_in`) |
| date | date not null | `BusinessDate` |
| meal_seq | int not null | 1 for single subscriptions; 1..n for shared (Release 2, flag) |
| dish_id | text null | null until resolved (OQ-88) |
| state | text not null | check in the state list (5.1) |
| state_reason | text null | e.g. `no_substitute`, `delivery_failed`, `cook_unavailable`, `capacity_overflow` |
| is_live | boolean not null | false for `substituted_out` and reconcile-`cancelled` rows |
| occupies_capacity | boolean not null | true while counted in `capacity_day.assigned` (maintained only by `CapacityGuard` callers) |
| late_adjustment | boolean not null default false | skip or pause made after cut-off (charged day) |
| redirected | boolean not null default false | address changed for this date |
| delivery_address | jsonb not null | catalog `Address` (PII class `location`) |
| delivery_geo | jsonb null | `GeoPoint`, from address or `CatalogService.geocode` |
| restrictions | jsonb not null | `DietaryRestrictions` snapshot (PII class `health`) |
| is_trial | boolean not null | |
| substituted_from_cook_id, substituted_from_meal_id | text null | set on `substituted_in` rows |
| successor_meal_id | text null | set on `substituted_out` rows |
| original_price_paise | bigint null | price of the dish the subscription meal was for (`getDish.pricePaise` at generation) |
| cook_price_paise | bigint null | price of the dish actually cooked by `cook_id` (equals original unless substituted) |
| meal_price_paise | bigint null | amount handed to billing for this meal, chosen by `orders.substitutionBilledPrice` (OQ-06) |
| ready_at | timestamptz null | cook "ready" mark (server time) |
| last_adjustment_at | timestamptz not null | `occurredAt` of the last subscription event applied (stale-event guard) |
| status_changed_at, created_at, updated_at | timestamptz | |
| version | int not null | optimistic version, incremented on every change |
| origin | text not null | `generation | refresh | activation | resume | substitution` |

Constraints and indexes: unique partial `(subscription_id, date, meal_seq) WHERE is_live`; index `(cook_id, date, state)`; index `(date, state)`; index `(customer_id, date)`; check `state <> 'substituted_in' OR substituted_from_cook_id IS NOT NULL`; check `occupies_capacity = false` when state in (`skipped`,`paused`,`cancelled`,`substituted_out`,`unassigned`) except late adjustments when `orders.lateSkipFreesCapacity = false`; check `meal_price_paise >= 0`. Retention: see 4.9.

### 4.2 `capacity_day` (the lock row)
| Column | Type | Notes |
|--------|------|-------|
| **(cook_id, date)** | PK | row created lazily by `INSERT ... ON CONFLICT DO NOTHING` |
| declared | int not null | last value read from `CatalogService.getDeclaredCapacity` under lock (display and audit; the decision always uses a fresh read) |
| declared_source | text | `override | weekday_default | none` |
| assigned | int not null default 0 | number of `meal` rows with `occupies_capacity = true` for the key; only `CapacityGuard` writes it |
| unavailable | boolean not null default false | cook reported "cannot cook": spare is 0, no assignment allowed |
| overbooked_since | timestamptz null | set when `assigned > declared` after declared was lowered |
| updated_at | timestamptz | |

DB guard: `CHECK (assigned >= 0)` and trigger `orders.capacity_day_guard` (BEFORE UPDATE): raises SQLSTATE `ORD01` when `NEW.assigned > OLD.assigned AND NEW.assigned > NEW.declared`. `declared` is updated to the fresh value in the same statement as the increment, so the trigger compares against the value read after the lock. The trigger is defence in depth: code never relies on it.

### 4.3 `book`
`date` PK, `generated_at`, `generation_run_id`, `scheduled_count`, `unassigned_count`, `skipped_count`, `paused_count`, `last_refresh_at`, `status` (`generated`). One row marks that the date's book exists.

### 4.4 `book_adjustment_log`
`event_id` (unique), `subscription_id`, `date`, `kind` (`skipped|paused|resumed|redirected`), `payload` jsonb (PII: address in redirects, marked), `occurred_at`, `applied_at null`. Written by every subscription adjustment handler; replayed by generation for the date; purged by retention 7 days after `date`.

### 4.5 `cook_report` (`rpt_`)
`report_id` PK, `cook_id`, `date`, `reason` (`illness | gas_cylinder_finished | festival | other | cook_deactivated | capacity_reduced`), `note` text null (max 500, not PII-registered: free text, warned in UI not to enter personal data), `source` (`cook | ops | system`), `reported_by` jsonb (Actor), `reported_at`, `after_cook_cutoff` boolean, `affected_meal_count` int, unique `(cook_id, date)`.

### 4.6 `substitution_request` (`sbr_`)
`request_id` PK, `meal_id` (the `unassigned` meal), `group_key` (`<subscription_id>|<date>`), `batch_key` (`report:<reportId>`, `overflow:<date>:<cookId>`, `shed:<date>:<cookId>`, `resume:<date>:<cookId>`; one `orders.process_report` job per batch), `rank` int (processing order, 5.4), `trigger` (`cook_unavailable | capacity_overflow | capacity_reduced | capacity_restored | cook_deactivated`), `report_id null`, `exclude_cook_ids` text[], `status` (`pending | assigned | no_substitute | cancelled | manual`), `attempts` int, `last_error`, `created_at`, `resolved_at`, `resolved_meal_id null`. Index `(status, created_at)`, `(report_id, rank)`.

### 4.7 `meal_state_history`
Append-only: `id`, `meal_id`, `from_state null`, `to_state`, `reason`, `actor` jsonb, `event_id null`, `at`. Index `(meal_id, at)`.

### 4.8 Other
- `cook_notice_pending(cook_id, date, change, delta int)`, PK `(cook_id, date, change)`: counters aggregated by the debounced notice job (spec BR-50).
- Jobs (platform tables): `orders.generate_book`, `orders.refresh_books`, `orders.capacity_audit`, `orders.sweep_requests` (JobRunner); `orders.refresh_book`, `orders.process_report`, `orders.side_effect` (JobQueue).
- Audit (platform `audit_log`): `orders.book.generated`, `orders.cook.unavailable_reported`, `orders.meal.substituted`, `orders.meal.not_delivered`, `orders.capacity.reduced`, `orders.meal.substituted_manual`.

### 4.9 Retention and personal data
Registered with the platform PII registry (BR-56 there): `meal.delivery_address`, `meal.delivery_geo` (class `location`), `meal.restrictions` (class `health`), `book_adjustment_log.payload` (class `location`). Proposed default, to confirm (OQ-41 (platform)): meal rows kept 8 years (traceability, NFR-008) but `delivery_address`, `delivery_geo`, `restrictions` are anonymised (set to `{}`/null) `orders.pii.retentionDays` = 90 days after `date` by a `registerRetention` sweep; `book_adjustment_log` deleted 7 days after `date`; `meal_state_history` kept with the meal. `erase(userId)` anonymises the same fields on that customer's meals and reports the rows as `retained` (identifiers only).

## 5. Key flows

### 5.1 Meal state machine
States (names are orders'; `unassigned` is an added, transient state): `scheduled`, `ready`, `picked_up`, `delivered`, `skipped`, `paused`, `cancelled`, `not_delivered`, `substituted_out`, `substituted_in`, `unassigned`. "Pre-dispatch" = `scheduled` or `substituted_in` (they behave identically). Occupies = counted in `capacity_day.assigned`.

| # | From | To | Trigger / actor | Guard | Capacity effect |
|---|------|----|-----------------|-------|-----------------|
| T1 | (none) | `scheduled` | generation, refresh, activation, resume | `reserve(1)` succeeds | +1 |
| T2 | (none) | `skipped` / `paused` | generation (list state) | none | 0 (late: +1 unless `orders.lateSkipFreesCapacity`) |
| T3 | (none) | `unassigned` | generation overflow | `reserve` found no spare | 0 |
| T4 | (none) | `substituted_in` | substitution success (successor row on cook B) | `reserve(1)` on B | +1 on B |
| T5 | `scheduled`, `substituted_in` | `ready` | cook marks ready | caller is the row's cook; date = today | 0 |
| T6 | `scheduled`, `substituted_in`, `ready` | `picked_up` | `delivery.meal.picked_up` | none (skip-ahead allowed) | 0 |
| T7 | `scheduled`, `substituted_in`, `ready`, `picked_up` | `delivered` | `delivery.meal.delivered` | none | 0 |
| T8 | `scheduled`, `substituted_in`, `ready`, `picked_up` | `not_delivered` (`delivery_failed`) | `delivery.meal.failed` | none | 0 (the meal was cooked) |
| T9 | `not_delivered` with reason `delivery_failed` | `delivered` | late `delivery.meal.delivered` | only this reason | 0 |
| T10 | `scheduled`, `substituted_in` | `skipped` / `paused` | `subscriptions.delivery.skipped` / `paused` | meal not yet `ready`; on time or late | on time: -1; late: 0 unless `orders.lateSkipFreesCapacity` |
| T11 | `skipped`, `paused` (not late) | `scheduled` | `subscriptions.delivery.resumed` | `reserve(1)` and cook not `unavailable` | +1 |
| T12 | `skipped`, `paused` (not late) | `unassigned` | resume without spare capacity, or cook unavailable | | 0 |
| T13 | `scheduled`, `substituted_in` | `unassigned` | cook unavailable report, capacity shedding, cook deactivated | meal not `ready` | -1 |
| T14 | `unassigned` | `substituted_out` | substitution found (successor created, T4) | | 0 |
| T15 | `unassigned` | `not_delivered` (`no_substitute`) | no candidate with capacity, deadline passed, or geocode failed after retries | | 0 |
| T16 | `unassigned` | `skipped` / `paused` | customer skips while substitution is in flight | | 0 |
| T17 | `scheduled`, `substituted_in`, `unassigned`, `skipped`, `paused` | `cancelled` | reconcile: subscription removed or cook changed | | -1 if occupying |

Wherever a row above says `scheduled` as a source, `substituted_in` behaves identically (pre-dispatch). Terminal: `delivered`, `substituted_out`, `cancelled`, `not_delivered` (except T9), `skipped`/`paused` unless resumed (T11) while on time. Any transition not in this table is rejected with `ORD_INVALID_STATE` (409) for API callers, or ignored with an INFO log `orders.transition_ignored` for event consumers. Delivery progression is monotonic (rank `scheduled/substituted_in` 0 < `ready` 1 < `picked_up` 2 < `delivered` 3): an event that would move backwards is ignored.

### 5.2 Order-book generation
1. Job `orders.generate_book` fires daily at `orders.generationTime` (default 18:00 IST, Proposed default, to confirm, OQ-80). Dates to generate: `nextWorkingDay(today)` and, if `today` is a working day with no book yet and `now <= deliveryWindowEnd(today)`, also `today` (recovery after a missed run).
2. For each date: `listScheduledMeals(date)` (outside any transaction, may hit a few thousand rows). Group by `cookId`; read `getDish` (cached per run) for prices; resolve missing `dishId` (OQ-88).
3. One transaction per date: take advisory lock `orders.book:<date>` (exclusive; subscription event handlers take it shared, so no adjustment is lost between the list read and the insert), `lockAndLoad` all involved cooks' capacity rows in ascending order, insert meals per cook in order (subscriptionId, mealSeq, mealId) using `INSERT ... ON CONFLICT DO NOTHING` on the live-chain unique index; `scheduled` meals reserve capacity until spare is 0, the remainder become `unassigned` with a `capacity_overflow` request; skipped/paused/redirected map per BR-5; replay `book_adjustment_log` for the date; insert `book` row; publish `orders.meal.scheduled` per scheduled meal and `orders.book.generated`.
4. Jobs for requests (one `orders.process_report` per `overflow:<date>:<cookId>` batch) and side-effect jobs are enqueued inside the transaction (visible only after commit). Overflow is therefore handled by the same substitution path as "cannot cook".
Lock order in every transaction: book advisory lock, then capacity rows ascending `(date, cookId)`, then meal rows ascending `mealId`.
Subscriptions activated or changed after generation: section 5.3.

### 5.3 Maintaining the book after generation
- `subscriptions.subscription.activated`: record dirty dates and enqueue `orders.refresh_book` per open date with `dedupeKey = refresh:<date>` and `runAt = now + 60 s`, so 2,000 activations on the 1st of a month cause one refresh per date, not 2,000 list calls.
- Every 15 minutes `orders.refresh_books` refreshes all open books (dates with a book where `now <= cutOffAt(date)`); this also covers subscription changes for which no event exists (OQ-89). Refresh adds missing meals under the capacity rule, updates delivery address/restrictions of `scheduled` meals if the list differs, and cancels `scheduled` meals absent from the list only if the absent share is at most `orders.reconcileMaxRemovalPercent` (10%) of the cook's meals for the date, otherwise it stops and logs ERROR `orders.reconcile_guard_tripped`.
- Skip/pause/resume/redirect events apply directly to the live meal (T10, T11, redirect) with cook notices; an event for a date with no meal yet is only logged and replayed at generation.
- After the cut-off (`cutOffAt(date)`), no meals are added by refresh or activation; late subscribers start on the next date.

### 5.4 Cook "cannot cook" and automatic substitution
```mermaid
flowchart TD
  A[Cook or ops: POST unavailable date, reason] --> B{valid date, working day,<br/>before report cut-off or ops?}
  B -- no --> E1[422 ORD_REPORT_CUTOFF_PASSED / ORD_REPORT_DATE_INVALID]
  B -- yes --> C[TX: lock capacity row; set unavailable;<br/>affected meals scheduled / substituted_in -> unassigned;<br/>create requests ranked; audit; publish unavailable_reported;<br/>enqueue cook_unable alert + cook notice + process_report]
  C --> D[Worker per report, requests in rank order]
  D --> F[fresh restrictions; geo; findSubstituteCandidates nearest first, excluding tried cooks]
  F --> G{candidate left?}
  G -- yes --> H[verify isDishSafeFor + getDish]
  H -- unsafe --> G
  H -- safe --> I[TX: lock A,B ascending; read declared B; spare >= unit size?]
  I -- no --> G
  I -- yes --> J[successor row substituted_in on B; original -> substituted_out;<br/>audit with both prices; events; notices]
  G -- no, rounds exhausted --> K[TX: meal -> not_delivered no_substitute;<br/>enqueue billing not_delivered + no_substitute alert;<br/>events not_found + not_delivered]
```
Ranking rule (deterministic, Proposed default, to confirm, OQ-82): requests are ranked and processed by `(subscriptionId ascending, mealSeq ascending, mealId ascending)`, i.e. oldest subscription first (ULIDs are creation ordered). Each unit (all meals of one subscription on the date) is assigned independently ("partial per-unit"): a unit that finds a cook gets it even if later units find none. All-or-nothing was rejected (section 6).

### 5.5 Lowered capacity below assigned meals
`catalog.capacity.changed` -> for each open (cook, date) row: lock, re-read declared. If `assigned > declared`: set `overbooked_since`, compute `excess`. Default policy `auto_before_cutoff`: if `now <= cutOffAt(date)` shed `excess` occupying meals still in `scheduled`/`substituted_in` (never `ready`+), ordered `substituted_in` first, then newest subscription first (`subscriptionId` descending, `mealSeq` descending); they go `unassigned` with `capacity_reduced` requests (cook excluded). After the cut-off, or policy `alert_only`, nothing is moved; the cook is raised as `cook_unable` alert (params `reason=capacity_reduced`, `excess`). In every case spare is 0 until `assigned <= declared` and `overbooked_since` is cleared when it holds.

### 5.6 Delivery status feed (REQ-040)
`delivery.meal.picked_up|delivered|failed` -> state change (T6-T9), history row, no further event. The ops board reads `meal` directly; freshness is bounded by event relay lag (PT-10 p95 2 s).

## 6. Design decisions
| Decision | Options considered | Choice | Rationale |
|----------|--------------------|--------|-----------|
| Capacity serialisation | (a) SERIALIZABLE transactions with retry; (b) per-(cook,date) row lock `SELECT ... FOR UPDATE` on `capacity_day`; (c) atomic `UPDATE ... SET assigned = assigned + 1 WHERE assigned < declared` without explicit lock; (d) advisory locks; (e) optimistic version check | (b) READ COMMITTED + row lock, `declared` read after the lock, counter on the same row, DB trigger as backstop | One hot row per (cook, date); lock hold is milliseconds; no abort storms under bursts (133 meals per cook); multi-row operations (substitution A to B) need ordered locks, which (c) cannot give; (a) retries heavily under contention; (d) gives no counter on the row. (c) is equivalent for a single increment and is used inside `reserve` as an extra safety (`WHERE assigned + n <= declared`). |
| Where `declared` comes from | Cached value refreshed by `catalog.capacity.changed`; live call inside the transaction after the lock | Live `getDeclaredCapacity` after the lock (in-process, one indexed read, timeout `orders.catalogCallTimeoutMs`); fail closed on error | A cached value can be stale for the event delay and break "never exceed `getDeclaredCapacity`"; the call is in-process and short so it is allowed inside the UoW (platform forbids only external-service calls inside a transaction). |
| Substituted meal representation | One row mutated to a new cook; two rows (`substituted_out` on A, `substituted_in` on B) | Two linked rows | Keeps A's book and capacity history truthful, keeps the contract states `substituted_out`/`substituted_in` meaningful, allows chained substitution (B also fails). |
| Extra state `unassigned` | Reuse `scheduled` while waiting; go straight to `substituted_out` | Add transient `unassigned` | Between "cook cannot cook" and "found a cook" the meal has no cook; counting it against A is wrong; showing it as `scheduled` on ops board hides the problem. |
| Overflow at generation | Reject meals silently; create meals above capacity; route overflow through substitution | Overflow becomes `unassigned` and uses the substitution path | Preserves the cap (REQ-024) and the customer promise (REQ-028) with one mechanism. Prevention belongs in admission control (OQ-83). |
| Partial vs all-or-nothing substitution | All-or-nothing (all affected meals or none); partial per unit | Partial per unit (a unit = all meals of one subscription on the date) | Customers are independent; all-or-nothing would credit customers that could be served. |
| Ordering when spare is short | FIFO by subscription age; most-constrained-first (fewest safe candidates); trial last; random | FIFO by `subscriptionId` | Deterministic, explainable to ops and customers, testable; most-constrained-first serves more meals but is harder to explain and needs candidate counts for every unit (OQ-82). |
| External calls | Inside the business transaction; after commit with in-memory callbacks; JobQueue job enqueued in the transaction | Enqueue `orders.side_effect` job in the transaction; worker performs call with idempotency or dedupe key | No lost credit or alert if the process dies after commit; no external call inside a transaction (platform rule). |
| Event handlers vs generation race | Optimistic retry; per-subscription locks; per-date advisory lock (shared for handlers, exclusive for generation) | Per-date advisory lock plus adjustment log | Handlers are asynchronous and may wait seconds; generation runs once a day; correctness is simple. |
| Generation unit of work | One transaction per cook; one per date | One per date | Needed so the adjustment replay and `book` row are atomic with the inserts; about 2,000 inserts fit in a few seconds (target in spec 6). Chunking is a later optimisation. |
| Price difference (OQ-06) | Decide a payer; record only | Record `originalPricePaise`, `cookPricePaise` and a `mealPricePaise` chosen by config `orders.substitutionBilledPrice` (default `original`) | Does not decide who pays; gives delivery/billing one number to use while the question is open. |
| Customer told of substitution (OQ-06) | Always; never; config | Event always; `NotificationsService.sendMessage` only if `orders.notifyCustomerOnSubstitution` (default false) | The question is open; the switch is configuration. |

## 7. Cross-cutting concerns
- Security: cook endpoints return only the caller's own meals (other cook's meal -> 404). The cook book shows dish counts, restriction summary (allergens, diet, no onion/garlic) and meal status, never customer name or address (data minimisation, NFR-006; riders carry the food). Ops endpoints return addresses (ops need them). Events carry IDs and facts, not addresses (the redirect event consumed from subscriptions carries an address; orders stores it only in `meal.delivery_address` and never re-publishes it). Logs: no address, restrictions, names (platform redaction). No endpoint can exceed capacity, including ops.
- Observability: metrics `dabba_orders_book_generation_duration_seconds`, `dabba_orders_book_meals_total{state}`, `dabba_orders_capacity_lock_wait_seconds`, `dabba_orders_capacity_rejections_total{op}`, `dabba_orders_capacity_violations_total` (must be 0; alarm on any), `dabba_orders_capacity_counter_drift` (must be 0; alarm), `dabba_orders_substitution_total{result,trigger}`, `dabba_orders_substitution_duration_seconds`, `dabba_orders_unassigned_open`, `dabba_orders_side_effect_failures_total{kind}`, `dabba_orders_event_ignored_total{reason}`, `dabba_orders_meals_without_dish`. Structured logs carry `mealId`, `cookId` (opaque), `date`, `requestId`.
- Error handling: capacity shortage is a business outcome (`ORD_CAPACITY_EXCEEDED` 422 for API callers, "try next candidate" for the worker), never a 500. Catalog read failure while locking -> `ORD_CAPACITY_UNAVAILABLE` 503 retryable; the lock transaction is rolled back, nothing assigned. Lock timeout (`orders.lockTimeoutMs` 5,000) or deadlock -> retried by `UnitOfWork` (3 times) then `PLT_CONFLICT`.
- Performance: hot path is `lockAndLoad` + one insert; per-(cook,date) throughput target 200 assignments/s; board summary is an aggregate query over `(date, state)` indexes (about 2,000 rows).
- Configuration: all `orders.*` keys in spec section 7; none is secret; time-dependent keys honour `Clock` (no `Date.now()`).
- Idempotency: all HTTP `POST`s are `@Idempotent()`; event handlers rely on platform `consumer_receipt` plus state-based no-ops and `last_adjustment_at` stale guard; jobs are idempotent per `scheduledFor`/`jobId`; billing call idempotency key `orders:not_delivered:<mealId>`; alert dedupe keys are fixed strings (spec 2.18).

## 8. Risks and open questions
Risks:
- Launch ratio is about 133 meals per cook per day (A-03): when a cook cannot cook, spare capacity elsewhere is rare, so most substitutions will end as credits. The module makes that path first-class (alert, credit, event) and exposes spare capacity to ops.
- Oversubscription: nothing stops more subscribers than declared capacity (no admission check in the catalogue, OQ-83); generation turns the excess into unassigned meals on day one. Recommend a REQ and a catalog/subscriptions check.
- Hot-row contention on a cook's capacity row during a mass event (cook reports, 133 meals move): serialised by design; measured in the M3 concurrency and load test.
- Event payload gaps in the catalogue (resume, activation, delivery events, `substituted` meal ID semantics): handled defensively, listed in OQ-89 (orders) for reconciliation.
- Billing has no reversal for a `not_delivered` credit already recorded; if ops later finds a cook, the credit stands (OQ-87).
- Reliance on `listScheduledMeals` returning the effective address for redirected meals and `dishId` (OQ-88, OQ-89).

Open questions (details and owners in spec section 9): OQ-80 generation time and horizon; OQ-81 cook report cut-off and withdrawal; OQ-82 ranking rule; OQ-83 admission control; OQ-84 late adjustments and capacity; OQ-85 lowered capacity policy; OQ-86 resume versus substitutes; OQ-87 credit timing and ops rescue; OQ-88 dish for the day; OQ-89 contract gaps. Existing: OQ-03, OQ-04, OQ-06, OQ-17, OQ-34, OQ-41 (platform).
