# Design: subscriptions

- Module ID: MOD-subscriptions
- Status: Draft
- Covers: REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-010, REQ-011, REQ-012, REQ-013, REQ-014, REQ-046

Conventions: `Instant`, `BusinessDate`, `Paise`, ID formats, error envelope, `@Idempotent()`, `UnitOfWork`, `EventBus`, `JobRunner`, `AuditLog`, `ConfigService` and `FeatureFlags` are the platform contracts (modules/platform/spec.md); they are used, not redefined. "Proposed default, to confirm" = a configuration value or labelled assumption, not a silent decision.

## 1. Purpose and boundaries
`subscriptions` owns the customer's standing arrangement with one cook for one calendar month, and everything the customer changes about it:

- Subscription lifecycle: `pending_payment -> active -> expired`, plus `cancelled`. One customer, one cook, one monthly period (`periodStart`/`periodEnd`, calendar month), one meal per working day per subscribed unit (several meals per day for shared subscriptions, Release 2), one default delivery address (REQ-002, REQ-003, REQ-012).
- Prepayment: creating a subscription asks billing for a payment order (credits applied) and activates the subscription when billing reports the payment captured (REQ-003, REQ-008).
- Free trial, once per phone number, race-safe (REQ-013, REQ-014).
- Dietary restrictions per customer and the diet-safety checks at subscribe time and at dish selection (REQ-010, REQ-011).
- Skip, pause and redirect with the exact 6-hour cut-off, decided only through platform `DeliveryCalendar.isWithinCutOff`; undo before the cut-off; late skips accepted but charged (REQ-004 to REQ-007, REQ-046).
- Telling billing the outcome of every skipped, paused or late-skipped day via `BillingService.recordMealOutcome` (REQ-008, REQ-046).
- Supplying the day's scheduled meals to orders (`SubscriptionsService.listScheduledMeals`) and publishing the events orders needs.

It does NOT own: money, credits, ledger, refunds (billing); cook discovery, menus, dishes, prices, allergen tags, geocoding, travel time (catalog); accounts, phone verification, "one account per phone" (identity); the daily order book, capacity, substitution, cook "cannot cook" (orders; REQ-006's capacity effect and REQ-009's credit for undelivered meals live there); delivery, stage times, boxes (delivery); notifications to customer or cook (notifications); holidays and the cut-off arithmetic (platform). It never reads another module's tables and never computes a cut-off itself.

## 2. Context
Upstream callers: customer-app (HTTP, role `customer`), orders (functions, events), billing (events). Downstream: identity (`getUser`), catalog (`getCookProfile`, `getMenuForDate`, `getDish`, `isDishSafeFor`, `geocode`, `getTravelMinutes`), billing (`createPaymentOrder`, `recordMealOutcome`), platform.

```mermaid
flowchart LR
  CA[customer-app] -->|HTTP /subscriptions| SUB
  subgraph SUB[MOD-subscriptions]
    CTL[Controllers] --> LIFE[LifecycleService]
    CTL --> ADJ[AdjustmentService]
    CTL --> DIET[DietaryService]
    CTL --> SEL[DishSelectionService]
    LIFE --> TRIAL[TrialClaimService]
    LIFE --> PRICE[PricingService]
    LIFE --> RENEW[RenewalStrategy port<br/>ManualRenewalStrategy]
    ADJ --> CUT[CutOffPolicy]
    SEL --> CUT
    DIET --> GUARD[DietSafetyGuard]
    LIFE --> GUARD
    SEL --> GUARD
    QRY[ScheduleQuery<br/>listScheduledMeals]
    FIN[OutcomeFinalizer job]
    SWEEP[LifecycleSweep job]
    RMD[RenewalReminder job]
    EH[Event handlers:<br/>payment captured/failed,<br/>holiday added]
  end
  ORD[orders] -->|listScheduledMeals, getSubscription,<br/>getDietaryRestrictions| QRY
  SUB -. events: activated, skipped, paused,<br/>resumed, redirected, expired ... .-> ORD
  LIFE -->|createPaymentOrder| BIL[billing]
  FIN -->|recordMealOutcome| BIL
  BIL -. billing.payment.captured/failed .-> EH
  PLT[platform] -. holiday_added .-> EH
  LIFE --> ID[identity getUser]
  GUARD --> CAT[catalog isDishSafeFor, getMenuForDate, getDish]
  LIFE --> CAT
  ADJ --> CAT
  CUT --> PLT
  SUB --> PLT
```

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| Controllers (customer HTTP) | Validation (zod DTOs), `@Roles('customer')`, ownership check (another customer's subscription is 404), `@Idempotent()` on state-changing POSTs, capture `requestedAt = Clock.now()` once per request |
| LifecycleService | Create/resume paid subscription, create trial, activate on payment, cancel pending, retry payment order, expire, renew (via port). Owns the state machine (design 4.3) |
| PricingService | `grossAmount = mealPricePaise x mealsPerDay x pricedDates.length`; chooses `pricedDates` (working days of the period at creation); freezes the per-meal price (design decision D-3) |
| TrialClaimService | HMAC-SHA256 of the E.164 phone with a secret key; claims slot `1..subscriptions.freeTrialPerPhone` by `INSERT ... ON CONFLICT DO NOTHING`; first successful insert wins |
| RenewalStrategy (port) | `ManualRenewalStrategy` (R1 default): customer pays each month through `POST /subscriptions/{id}/renewals`, reminder event only. `AutoRenewalStrategy` is a named, unimplemented slot for UPI Autopay/mandates (OQ-33); selecting it fails start |
| CutOffPolicy | The only caller of `DeliveryCalendar`: classifies a date as `on_time`/`late`/`passed` for a given `requestedAt`; never does time arithmetic itself |
| AdjustmentService | Skip, pause, redirect and their undo; per-day state transitions; frozen decision per day (`on_time`, `decided_cut_off_at`); serialises concurrent changes on the day rows; publishes events; writes audit |
| DietaryService, DietSafetyGuard | Store restrictions; wrap `CatalogService.isDishSafeFor`; clear unsafe future selections when restrictions change |
| DishSelectionService | Optional per-day dish choice (checked against the cook's menu and diet) |
| ScheduleQuery | Read model for `listScheduledMeals(date)`, `getSubscription`, calendar view |
| OutcomeFinalizer (job, 60 s) | After a day's cut-off, reports the final outcome of skipped/paused/late/void days to billing exactly once |
| LifecycleSweep (job, 5 min) | `pending_payment` past deadline -> `expired`; `active` past `periodEnd` -> `expired` |
| RenewalReminder (job, daily) | Publishes `subscriptions.subscription.renewal_due` once per eligible subscription |
| Event handlers | `billing.payment.captured` (activate), `billing.payment.failed` (record), `platform.calendar.holiday_added` (void the day, credit) |

## 4. Data model
Schema `subscriptions` (PD-10: PostgreSQL, Kysely, migrations in `modules/subscriptions/migrations`). IDs are application-generated (`sub_`, `adj_`; payment orders carry billing's `pay_` id). Money `bigint *_paise`; times `timestamptz`; dates `date` (IST business date).

### 4.1 Tables
| Table | Key columns and notes |
|-------|-----------------------|
| `subscription` | **subscription_id** (`sub_`), customer_id, cook_id, status (`pending_payment`,`active`,`expired`,`cancelled`), is_trial bool, period_month (`YYYY-MM`), period_start date, period_end date, meals_per_day int (1 unless shared), plan_dish_id, meal_price_paise bigint (per meal, frozen), priced_dates date[] (the working days that were priced), gross_amount_paise bigint (0 for trial), delivery_address jsonb (`Address` incl. `geo`; personal data), payment_deadline timestamptz null (trial: null), renewal_of_subscription_id null, renewal_due_published_at null, expiry_reason null (`period_ended`,`payment_overdue`), cancel_reason null, activated_at, expired_at, cancelled_at, version int (optimistic), created_at, updated_at. Unique partial index `(customer_id, period_month) WHERE status IN ('pending_payment','active') AND NOT is_trial`. Unique partial index `(customer_id) WHERE is_trial AND status = 'active'`. Index `(status, payment_deadline)`, `(status, period_end)`, `(customer_id, created_at)` |
| `subscription_payment` | **payment_order_id** (billing `pay_`), subscription_id, razorpay_order_id, gross_amount_paise, amount_due_paise, credit_applied_paise, expires_at, status (`open`,`captured`,`failed`,`superseded`), failure_count, created_at, captured_at. Several rows per subscription are possible (retries). At most one `open` per subscription |
| `subscription_day` | **(subscription_id, date)**, state (`scheduled`,`skipped`,`paused`,`redirected`,`void`), on_time bool null (set when a skip/pause is accepted), decided_cut_off_at timestamptz null (the cut-off instant used for the decision), adjustment_id null, redirect_address jsonb null (personal data), redirect_geo in the address, selected_dish_id null, outcome text null (`skipped_on_time`,`paused`,`skipped_late`,`not_delivered`,`none`), outcome_reported_at null, updated_at. One row per priced working day, created at activation. Index `(date, state)`; partial index `(date) WHERE outcome_reported_at IS NULL AND state IN ('skipped','paused','void')` |
| `adjustment` | **adjustment_id** (`adj_`), subscription_id, type (`skip`,`pause`,`redirect`), from_date, to_date (= from_date for skip and redirect), status (`active`,`cancelled`,`superseded`), requested_at timestamptz (server clock), requested_by (customer user id), accepted_late_charge bool, redirect_address jsonb null, idempotency note via platform record, cancelled_at null. Index `(subscription_id, status)` |
| `dietary_profile` | **customer_id**, allergens text[] (default `{}`), diet text null, no_onion bool, no_garlic bool, version int, updated_at. Personal data (health class) |
| `trial_claim` | **(phone_hash bytea, slot smallint)**, customer_id null (null after erasure), subscription_id null, key_id text (HMAC key identifier), claimed_at. Never updated except anonymising customer_id/subscription_id; never deleted by the retention sweep (deterrent record, design decision D-6) |

Relationships: `subscription_day.subscription_id -> subscription`, `adjustment.subscription_id -> subscription`, `subscription_day.adjustment_id -> adjustment` (nullable). No foreign key to another module's table (customer_id, cook_id, dish_id are opaque IDs).

### 4.2 Volume and retention
About 2,000 subscriptions x about 22 days = about 44,000 `subscription_day` rows per month at launch; about 150,000 at 7,000 subscribers. Rows are kept 8 years with the financial trail (OQ-41 (platform), Proposed, to confirm) with personal fields anonymised on a schedule registered with `registerRetention`: `redirect_address` 90 days after the delivery date; `delivery_address` 24 months after `period_end` (Proposed, to confirm). `dietary_profile` is deleted by data-subject erasure (`registerPersonalData.erase`). `trial_claim` keeps only a keyed hash.

### 4.3 State machine
```
              create (paid)                payment captured, now < paymentDeadline
   (none) -------------------> pending_payment --------------------------------> active
                                   |   |  \                                        |
              customer cancel      |   |   deadline passed (sweep)                 | periodEnd < today (sweep)
                                   v   v                                           v
                               cancelled  expired(payment_overdue)             expired(period_ended)

   trial: (none) --create--> active --periodEnd < today--> expired        (never pending_payment)
```
Allowed transitions only: `pending_payment -> active|cancelled|expired`, `active -> expired`. `expired` and `cancelled` are terminal. An `active` subscription cannot be cancelled in Release 1 (OQ-73). Late capture on an `expired`/`cancelled` subscription does not reactivate it (OQ-72).

Per-day state (`subscription_day.state`):
```
scheduled --skip--> skipped      scheduled --pause--> paused      scheduled --redirect--> redirected
redirected --skip/pause--> skipped/paused (the redirect becomes superseded)
redirected --redirect--> redirected (new address replaces the old)
skipped/paused --undo (before cut-off, on-time only)--> scheduled
redirected --undo (before cut-off)--> scheduled
scheduled|redirected|(unreported skipped/paused) --holiday added--> void
```
A day that is `skipped` or `paused` cannot be redirected (409). Once a day's outcome has been reported to billing it is immutable.

## 5. Key flows
### 5.1 Subscribe and pay (REQ-002, REQ-003, REQ-008)
1. Client `POST /subscriptions {cookId, planDishId, periodMonth, deliveryAddress, applyCredits?}` with `Idempotency-Key`.
2. Outside any transaction: `IdentityService.getUser` (status must be `active`), `CatalogService.getCookProfile` (cook `active`), `getDish` (belongs to cook), restrictions from `dietary_profile`, `isDishSafeFor(planDishId, restrictions)` (REQ-011), geocode if `address.geo` missing, serviceability check (`getTravelMinutes(cook.kitchenAddress.geo, address.geo)` against `catalog.maxDeliveryMinutes`).
3. Transaction 1: validate period window and payment lead time, compute `pricedDates` and `grossAmountPaise`, insert `subscription` (`pending_payment`) (or, if an identical pending subscription exists for the same customer and period, load it), audit, commit.
4. Outside a transaction: `BillingService.createPaymentOrder({customerId, purpose:'subscription', referenceId: subscriptionId, grossAmountPaise, applyCredits})`. Failure here leaves the pending subscription and returns `SUB_PAYMENT_ORDER_UNAVAILABLE` (503, `params.subscriptionId`); the client retries with `POST /subscriptions/{id}/payment-orders` (or repeats step 1, which resumes the same subscription).
5. Transaction 2: insert `subscription_payment` (`open`). If `amountDuePaise = 0` (credits cover everything) activate in this transaction (design 5.2 steps 2-3). Return 201 with subscription and payment order. The client opens Razorpay checkout with `razorpayOrderId`.

### 5.2 Activation on payment (REQ-003)
1. billing publishes `billing.payment.captured {paymentOrderId, referenceId, purpose:'subscription', amountPaise}`. Handler `subscriptions.on_payment_captured` (receipt-guarded, platform 2.15) loads the subscription by `referenceId`.
2. If `pending_payment` and capture time (`payload.capturedAt ?? event.occurredAt`) is before `payment_deadline` and `amountPaise` equals the open order's `amount_due_paise`: set `active`, create the `subscription_day` rows from `priced_dates` (any priced date that has meanwhile become a holiday is created `void`), mark the payment `captured`, audit, publish `subscriptions.subscription.activated`.
3. If already `active` (zero-due path or duplicate): no-op. If `expired`/`cancelled` (late payment): publish `subscriptions.subscription.payment_orphaned` and raise ERROR log + metric for finance follow-up; no reactivation (OQ-72). If the amount differs: `PermanentError` (dead letter, visible to ops).

### 5.3 Free trial (REQ-013, REQ-014)
1. `POST /subscriptions/trial {cookId, planDishId, deliveryAddress}`. If `subscriptions.freeTrialDays` is unset: 422 `SUB_TRIAL_NOT_AVAILABLE` (feature dark until OQ-12 is answered).
2. Outside a transaction: `getUser` -> `phoneE164` (re-normalised with `normalisePhone`), cook, dish, diet, geocode and serviceability as in 5.1.
3. One transaction: check "new customer" rule; compute dates (first working day after today, up to `freeTrialDays` working days, never past the month end); insert subscription (`active`, `is_trial`); `INSERT INTO trial_claim (hash, slot) ... ON CONFLICT DO NOTHING RETURNING slot` for slot 1..`freeTrialPerPhone`; if no slot is returned throw `SUB_TRIAL_ALREADY_USED` (whole transaction rolls back); create day rows; audit; publish `subscriptions.trial.started` and `subscriptions.subscription.activated`.
4. Race safety: two concurrent requests for one phone both reach the insert; the second blocks on the unique index until the first commits, then its `DO NOTHING` returns no row and it fails. The primary key is the only arbiter, no read-then-write.

### 5.4 Skip, pause, redirect, undo (REQ-004 to REQ-007, REQ-046)
1. Controller reads `requestedAt = Clock.now()` once. Service locks the affected `subscription_day` rows `FOR UPDATE` (ordered by date).
2. For each date: must exist as a day row (a working day inside the subscription) and `now <= deliveryWindowEnd(date)`; classification `on_time = DeliveryCalendar.isWithinCutOff(date, requestedAt)`; the result and the `cutOffAt` instant used are stored on the row and never recomputed.
3. Skip/pause with any late date and no `acceptLateCharge: true` -> 422 `SUB_LATE_CHARGE_NOT_ACCEPTED` (nothing is written). With acceptance, late days are stored `skipped`/`paused` with `on_time = false`.
4. Redirect: late dates are rejected (`SUB_CUTOFF_PASSED`) unless `subscriptions.acceptLateRedirects` is true (default false, OQ-74). Address validated (geocode, serviceability) before the transaction.
5. Publish one event per request (`skipped`, `paused` or `redirected`), audit one entry per request.
6. Undo (`DELETE .../{adjustmentId}`): lock the rows, revert each day whose `isWithinCutOff(date, now)` still holds and whose outcome is unreported; days past the cut-off keep their state (a pause is shortened). Publish `subscriptions.delivery.resumed`. If nothing can be reverted -> 422 `SUB_CUTOFF_PASSED`.

### 5.5 Reporting outcomes to billing (REQ-008, REQ-046)
`OutcomeFinalizer` runs every 60 s. A skipped or paused day is final once `now > DeliveryCalendar.cutOffAt(date)` (late days are therefore final at the next tick). For each final day: `BillingService.recordMealOutcome` with `skipped_on_time` / `paused` (on time) or `skipped_late` (late skip, or a late-paused day); for `void` days `not_delivered`. `idempotencyKey = <subscriptionId>:<date>`. Trial subscriptions never reach billing (`outcome = 'none'`). Reporting at the cut-off, not at request time, is what makes undo possible without a reversal interface in billing (D-5).

### 5.6 Order generation pull (orders)
`listScheduledMeals(date)` returns one `ScheduledMeal` per subscribed meal (`mealSeq` 1..`mealsPerDay`) from active subscriptions (and expired ones for past dates). Skipped/paused/redirected days are included with their state. The cut-off instant in each item is `DeliveryCalendar.cutOffAt(date)` at call time. Non-working dates return an empty array.

### 5.7 Error paths
- Billing unavailable at create: subscription stays `pending_payment`, 503, safe retry (5.1 step 4).
- Billing unavailable in the finalizer: the day stays unreported, metric `dabba_subscriptions_outcome_report_failures_total`, retried each minute; alarm if any day stays unreported more than 15 minutes after cut-off.
- Catalog unavailable: write endpoints return `PLT_UNAVAILABLE` (503) before any state change; read endpoints that do not need catalog keep working.
- Duplicate or replayed events are harmless (receipt table plus state checks).

## 6. Design decisions
| ID | Decision | Options considered | Choice | Rationale |
|----|----------|--------------------|--------|-----------|
| D-1 | Cut-off decision | Compute in this module; call platform | Only `DeliveryCalendar.isWithinCutOff`/`cutOffAt`/`deliveryWindowEnd`; decision stored per day | One definition (platform BR-11 to BR-16); frozen decision survives config change and audit |
| D-2 | Request time | Client time; server time at handler entry; server time at commit | `Clock.now()` read once at controller entry | Client clocks are not trusted; a request that arrives on time is not made late by DB waits; one instant for all days of a pause |
| D-3 | Monthly price basis | Sum of actual daily dish prices; one frozen per-meal price from a reference ("plan") dish; cook-level flat price | Frozen per-meal price from `planDishId` at creation (Proposed default, to confirm, OQ-70) | Weekly menus are not published for next month, so daily prices are unknown at payment time; freezing also answers "price change after prepayment" without credits or surcharges (OQ-11) |
| D-4 | Period | Rolling 30 days; calendar month | Calendar month, subscribe for a future month only (`subscriptions.maxAdvanceMonths` = 1) | Catalogue says calendar month; REQ-003 needs payment before the month; mid-month join is OQ-71 |
| D-5 | When to tell billing | At request time; at cut-off | At the cut-off by job | Undo before cut-off then needs no reversal; billing's idempotency is per (subscription, date) so a reversal is impossible |
| D-6 | Trial claim | `UNIQUE(phone)` on a column holding the phone; unique HMAC hash; ask identity | Unique keyed hash plus slot number | No raw phone stored here; low-entropy phone cannot be brute-forced from a dump; slot allows `freeTrialPerPhone` > 1 without a schema change |
| D-7 | Payment order creation | Inside the create transaction; after commit | After commit, then a second small transaction | Never hold a transaction across an external call (platform 2.12); pending subscription is safe to resume |
| D-8 | Renewal | Auto-debit now; manual with port | Manual with `RenewalStrategy` port (OQ-33) | Auto renewal needs Razorpay mandates and billing support not in the catalogue |
| D-9 | Late request | Reject; accept uncharged; accept charged with confirmation | Accept and charge with explicit `acceptLateCharge` for skip/pause; reject late redirect (default) | REQ-046 charges late skips; explicit confirmation prevents surprise charges; late redirect has no charge semantics and cannot be routed (OQ-74) |
| D-10 | Per-day rows | Compute days from period on the fly; materialise rows at activation | Materialise | Holiday changes after payment, frozen decisions, outcome idempotency and the orders pull query are simple joins |
| D-11 | Concurrency | Optimistic version only; row locks | `SELECT ... FOR UPDATE` on affected day rows in date order, plus `serializable` retry from `UnitOfWork` for create | No deadlocks between two requests touching overlapping ranges; two taps on skip are idempotent |
| D-12 | Shared subscription | Separate entity; `mealsPerDay` on the same entity | `mealsPerDay` column, dedicated flagged endpoint | Same lifecycle and price rule; flag keeps Release 2 dark |

## 7. Cross-cutting concerns
- Security: every customer endpoint requires role `customer` and filters by `customer_id = principal.userId` (other users' resources return 404). Redirect address and dietary data are personal data (platform BR-56): registered with the PII registry (`location`, `health`); never logged; audit `before/after` redacted by the registry. The trial hash key is a secret (`SecretsProvider`), never config. Events carry IDs; the single exception is the address in `subscriptions.delivery.redirected`, marked `pii: true` in its schema (catalogue shape, platform review requested, OQ-79).
- Observability: structured logs with `subscriptionId`, `adjustmentId` (opaque), no PII. Metrics (low cardinality): `dabba_subscriptions_requests_total{kind=skip|pause|redirect|undo,on_time}`, `dabba_subscriptions_trial_claim_conflicts_total`, `dabba_subscriptions_outcomes_reported_total{outcome}`, `dabba_subscriptions_outcome_report_failures_total`, `dabba_subscriptions_unreported_days` (gauge, past cut-off), `dabba_subscriptions_payment_orphaned_total`, `dabba_subscriptions_pending_overdue_total`, `dabba_subscriptions_list_scheduled_meals_duration_seconds`.
- Error handling: errors use the platform envelope with `SUB_` codes declared in `errors.ts` (spec 4.8). Dependency failures are mapped to `PLT_UNAVAILABLE`/`SUB_PAYMENT_ORDER_UNAVAILABLE` (retryable) before state is changed.
- Performance: day-row queries are index driven (`(date,state)`); `listScheduledMeals` is one SQL statement joining subscription, day and dietary profile; no catalog call inside it. Skip/pause locks at most 31 rows.
- Configuration: all in spec section 7 (`subscriptions.*`); `schedule.*` is read only through `DeliveryCalendar`.
- Audit (platform BR mandatory list): subscription created/activated/expired/cancelled, trial claimed, adjustment created/cancelled, dietary profile changed, every outcome reported (with `causeEventId` when event-driven).
- i18n: server returns codes and `params`; texts are client-side (`errors.SUB_*`, platform 2.21).

## 8. Risks and open questions
Risks: (1) the frozen per-meal price (D-3) may not match how cooks price dishes; (2) a customer who undoes a skip after taking a screenshot of "credit shown" - credits appear only after the cut-off (D-5), UX must say so; (3) trial identified only by phone (A-12): a second SIM defeats it; identity phone-change rules matter; (4) orders may generate the book before the cut-off, so it must learn about changes through events (OQ-76); (5) late-skipped meals are charged but the cook payout is undecided (OQ-04, OQ-34); (6) HMAC key loss or rotation invalidates trial claims (OQ-79).

Open questions (details in spec section 9): OQ-70 pricing basis and dish selection; OQ-71 subscribe window and mid-month join; OQ-72 payment after the deadline, zero-due payment, orphaned payments; OQ-73 cancelling an active subscription and refunds; OQ-74 late pause/redirect and undo of late requests (extends OQ-04); OQ-75 trial details; OQ-76 CONTRACT-CHANGE orders consuming more events; OQ-77 shared subscription details (extends OQ-10); OQ-78 holiday changes after payment; OQ-79 privacy, retention and key rotation. Existing: OQ-04, OQ-05, OQ-10, OQ-11, OQ-12, OQ-33, OQ-34.
