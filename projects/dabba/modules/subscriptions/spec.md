# Spec: subscriptions

- Module ID: MOD-subscriptions
- Status: Draft
- Covers: REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-010, REQ-011, REQ-012, REQ-013, REQ-014, REQ-046

## 1. Summary
`subscriptions` manages the customer's monthly prepaid subscription to one cook: creation and payment (via billing), activation, expiry, manual renewal; the once-per-phone free trial; dietary restrictions and diet-safety checks; skip, pause and redirect of individual delivery days with the 6-hour cut-off decided by platform `DeliveryCalendar`; undo before the cut-off; charging of late skips; reporting each day's final outcome to billing; shared subscriptions (Release 2, flag `flag.release2.sharedSubscriptions`). It supplies orders with the day's scheduled meals and publishes the events orders consumes. Conventions (`Instant`, `BusinessDate`, `Paise`, ID prefixes `sub_`/`adj_`, error envelope, `@Idempotent()`, events envelope, pagination) are platform's (modules/platform/spec.md); cross-module function and event shapes follow the contracts catalogue. Base path `/api/v1/subscriptions`. All HTTP endpoints below require `@Roles('customer')` unless stated, and act only on the caller's own data (another customer's subscription returns 404 `SUB_NOT_FOUND`).

Release tag: everything is Release 1 except 2.3 (shared subscriptions, "Release 2 (M7), behind a feature flag"). Terms: "on time" = requested at or before `DeliveryCalendar.cutOffAt(date)`; "late" = after it; "decided" = stored on the day row; "final" = its outcome can no longer change (section 3, BR-57).

## 2. Public interface

### 2.1 POST /subscriptions/trial
- Type: HTTP, `@Idempotent()`. Release 1.
- Purpose: start the free trial, once per phone number (REQ-013, REQ-014).
- Inputs (body): `cookId` (required, `cok_`/usr id of an active cook), `planDishId` (required, dish of that cook, used for the diet-safety check), `deliveryAddress` (`Address`, required). Header `Idempotency-Key`.
- Outputs: 201 `{ subscription: SubscriptionView }` (status `active`, `isTrial: true`, `grossAmountPaise: 0`, `payment: null`). Publishes `subscriptions.trial.started` and `subscriptions.subscription.activated`.
- Errors: `SUB_TRIAL_NOT_AVAILABLE` 422 (`subscriptions.freeTrialDays` unset); `SUB_TRIAL_ALREADY_USED` 409; `SUB_NOT_A_NEW_CUSTOMER` 422; `SUB_COOK_NOT_AVAILABLE` 422; `SUB_DISH_NOT_FOUND` 422; `SUB_DISH_NOT_SAFE` 422 (`params.conflicts`); `SUB_ADDRESS_NOT_GEOCODABLE` 422; `SUB_ADDRESS_NOT_SERVICEABLE` 422; `SUB_NO_DELIVERY_DAYS` 422 (zero working days remain in the trial window); `PLT_FORBIDDEN` 403 (user not `active`); `PLT_UNAVAILABLE` 503.
- Preconditions / postconditions: phone comes from `IdentityService.getUser(principal.userId).phoneE164` (never from the body). Postcondition: exactly one `trial_claim` row exists for the phone hash, one active trial subscription with day rows, no billing call.
- Idempotency / side effects: key replay returns the stored 201. A second call with a new key after a success returns `SUB_TRIAL_ALREADY_USED`. Audit `subscriptions.trial.claimed`.
- Covers: REQ-013, REQ-014, REQ-010, REQ-011, REQ-002.

### 2.2 POST /subscriptions
- Type: HTTP, `@Idempotent()`. Release 1.
- Purpose: create a paid monthly subscription and return the billing payment order (REQ-002, REQ-003, REQ-008).
- Inputs (body): `cookId` (required), `planDishId` (required), `periodMonth` (`YYYY-MM`, required), `deliveryAddress` (`Address`, required), `applyCredits` (boolean, default `true`). Unknown fields rejected (so `mealsPerDay` is rejected here, see 2.3).
- Outputs: 201 `{ subscription: SubscriptionView, paymentOrder: PaymentOrderView | null }`. `paymentOrder` is `null` only when `amountDuePaise` was 0 and the subscription is already `active`.
- Errors: `SUB_PERIOD_NOT_OPEN` 422 (`params.allowedMonths`); `SUB_PAYMENT_WINDOW_CLOSED` 422 (`params.paymentDeadline`); `SUB_PERIOD_ALREADY_SUBSCRIBED` 409 (`params.subscriptionId`); `SUB_COOK_NOT_AVAILABLE`, `SUB_DISH_NOT_FOUND`, `SUB_DISH_NOT_SAFE`, `SUB_ADDRESS_NOT_GEOCODABLE`, `SUB_ADDRESS_NOT_SERVICEABLE` 422; `SUB_NO_DELIVERY_DAYS` 422; `SUB_PAYMENT_ORDER_UNAVAILABLE` 503 retryable (`params.subscriptionId`; the pending subscription exists); `PLT_FORBIDDEN` 403; `PLT_UNAVAILABLE` 503.
- Preconditions / postconditions: sequence in design 5.1. The billing call happens after the creating transaction commits and never inside a transaction. Postcondition on success: subscription `pending_payment` with one `open` `subscription_payment`, or `active` if nothing is due.
- Idempotency / side effects: key replay returns the stored response. If the customer already has a `pending_payment` subscription for the same period with identical `cookId`, `planDishId`, `deliveryAddress` and `mealsPerDay`, it is resumed (same `subscriptionId`, billing asked for a payment order only if no unexpired `open` one exists). Audit `subscriptions.subscription.created`.
- Covers: REQ-002, REQ-003, REQ-008, REQ-010, REQ-011.

### 2.3 POST /subscriptions/shared
- Type: HTTP, `@Idempotent()`, `@RequiresFlag('release2.sharedSubscriptions')`. Release 2 (M7), behind a feature flag.
- Purpose: subscription shared by several people under one account and one payer, several meals per day, one address (REQ-012, A-10).
- Inputs: as 2.2 plus `mealsPerDay` (integer, required, 2..`subscriptions.shared.maxMealsPerDay`).
- Outputs, errors: as 2.2 plus `SUB_SHARED_NOT_CONFIGURED` 422 (`subscriptions.shared.maxMealsPerDay` unset, OQ-10/OQ-77) and `PLT_FEATURE_DISABLED` 404 (flag off).
- Preconditions / postconditions: price per day = `mealPricePaise x mealsPerDay` (BR-69). A single dietary restriction set applies to all meals (OQ-77).
- Idempotency / side effects: as 2.2. `ScheduledMeal` rows: one per `mealSeq` 1..`mealsPerDay`.
- Covers: REQ-012.

### 2.4 GET /subscriptions
- Type: HTTP. Purpose: list the caller's subscriptions. Query: `status` (optional, one of the four states), `limit`, `cursor` (platform 2.8). Order: `createdAt` descending, `subscriptionId` tie-break.
- Outputs: 200 `Page<SubscriptionView>`. Errors: `PLT_VALIDATION_FAILED`, `PLT_INVALID_CURSOR`.
- Covers: REQ-002.

### 2.5 GET /subscriptions/{subscriptionId}
- Type: HTTP. Purpose: one subscription with payment summary and `modifiableFrom` (= `DeliveryCalendar.firstModifiableDeliveryDate(now)`, `null` if not `active`). Outputs: 200 `SubscriptionView` with header `ETag: "<version>"`. Errors: `SUB_NOT_FOUND` 404.
- Covers: REQ-002, REQ-003, REQ-007.

### 2.6 GET /subscriptions/{subscriptionId}/calendar
- Type: HTTP. Purpose: the customer's day list with state, so the app can show what can still be changed and what is charged.
- Inputs (query): `from`, `to` (`BusinessDate`, default the subscription period, range at most 62 days).
- Outputs: 200 `{ items: CalendarDay[] }` (bounded list, no cursor), ascending by date, one item per day row (`void` days included with `state: 'void'`). `canModify` is `now <= DeliveryCalendar.cutOffAt(date)` evaluated now (display aid; the server re-decides on every change).
- Errors: `SUB_NOT_FOUND`; `PLT_VALIDATION_FAILED`.
- Covers: REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-046.

### 2.7 POST /subscriptions/{subscriptionId}/payment-orders
- Type: HTTP, `@Idempotent()`. Purpose: (re)obtain a payment order for a `pending_payment` subscription (after failure, expiry or `SUB_PAYMENT_ORDER_UNAVAILABLE`).
- Inputs (body): `applyCredits` (boolean, default `true`).
- Outputs: 201 `{ paymentOrder: PaymentOrderView }`; 200 with the existing order if an unexpired `open` one exists (no billing call). Older `open` orders that expired are marked `superseded`.
- Errors: `SUB_NOT_FOUND`; `SUB_INVALID_STATE` 409 (not `pending_payment`); `SUB_PAYMENT_WINDOW_CLOSED` 422 (`now > paymentDeadline - minPaymentLeadMinutes`); `SUB_PAYMENT_ORDER_UNAVAILABLE` 503.
- Covers: REQ-003, REQ-008.

### 2.8 POST /subscriptions/{subscriptionId}/cancel
- Type: HTTP, `@Idempotent()`. Purpose: cancel a subscription that has not been paid. Body `{}` (optional `reason` string up to 200 chars).
- Outputs: 200 `SubscriptionView` with `status: 'cancelled'`; publishes `subscriptions.subscription.cancelled`; any `open` payment is marked `superseded`.
- Errors: `SUB_NOT_FOUND`; `SUB_INVALID_STATE` 409 (for `active`, `params.reason = 'active_cancellation_not_supported'`, OQ-73; for `expired`).
- Covers: REQ-003. (Cancelling an active subscription is not in Release 1.)

### 2.9 POST /subscriptions/{subscriptionId}/renewals
- Type: HTTP, `@Idempotent()`. Purpose: manual renewal: create the next month's subscription from an existing one (OQ-33 proposed default).
- Inputs (body): `applyCredits` (default `true`), optional overrides `planDishId`, `deliveryAddress`.
- Outputs: 201 as 2.2 for `periodMonth = nextMonth(source.periodMonth)`, same `cookId`, `planDishId` (re-priced from catalog now, BR-4), `deliveryAddress` unless overridden. Trial sources renew to the month after the trial's month.
- Errors: as 2.2; `SUB_INVALID_STATE` 409 (source `pending_payment` or `cancelled`).
- Covers: REQ-002, REQ-003.

### 2.10 POST /subscriptions/{subscriptionId}/skips
- Type: HTTP, `@Idempotent()`. Purpose: skip one delivery day (REQ-004, REQ-007, REQ-046).
- Inputs (body): `date` (`BusinessDate`, required), `acceptLateCharge` (boolean, default `false`).
- Outputs: 201 `{ adjustmentId, subscriptionId, type: 'skip', date, onTime: boolean, cutOffAt: Instant, chargePaise: Paise }` where `chargePaise` is `0` if on time and `mealPricePaise x mealsPerDay` if late (informational; billing owns the money). Publishes `subscriptions.delivery.skipped`.
- Errors: `SUB_NOT_FOUND`; `SUB_INVALID_STATE` 409; `SUB_DATE_NOT_IN_SUBSCRIPTION` 422; `SUB_DATE_PASSED` 422; `SUB_LATE_CHARGE_NOT_ACCEPTED` 422 (`params.cutOffAt`, `params.chargePaise`); `SUB_CUTOFF_PASSED` 422 (when `subscriptions.acceptLateSkips` is false); `SUB_DAY_ALREADY_ADJUSTED` 409.
- Preconditions / postconditions: rules BR-36 to BR-43. Postcondition: day row `skipped`, `on_time`, `decided_cut_off_at` set; billing is told at the cut-off (2.26 job), not now.
- Idempotency / side effects: key replay safe; a second skip of the same day with a new key -> 409. Audit `subscriptions.adjustment.skipped`.
- Covers: REQ-004, REQ-007, REQ-008, REQ-046.

### 2.11 DELETE /subscriptions/{subscriptionId}/skips/{adjustmentId}
- Type: HTTP (naturally idempotent). Purpose: undo an on-time skip before the cut-off (allowed by Proposed default, to confirm, OQ-74).
- Outputs: 200 `CancelResult { adjustmentId, type, status: 'cancelled'|'active', resumedDates: BusinessDate[], keptDates: { date, reason: 'cutoff_passed'|'late_request' }[], alreadyCancelled: boolean }`. Publishes `subscriptions.delivery.resumed` when `resumedDates` is non-empty.
- Errors: `SUB_ADJUSTMENT_NOT_FOUND` 404 (unknown id, other type, or other customer); `SUB_CUTOFF_PASSED` 422 (nothing can be reverted and the adjustment was not already cancelled).
- Preconditions / postconditions: BR-50 to BR-54. Repeating a successful DELETE returns 200 with `alreadyCancelled: true` and no event.
- Covers: REQ-004, REQ-007, REQ-008.

### 2.12 POST /subscriptions/{subscriptionId}/pauses
- Type: HTTP, `@Idempotent()`. Purpose: pause deliveries for a date range (REQ-005, REQ-007).
- Inputs (body): `fromDate`, `toDate` (`BusinessDate`, required, `fromDate <= toDate`, both inside `periodStart..periodEnd`), `acceptLateCharge` (boolean, default `false`).
- Outputs: 201 `{ adjustmentId, subscriptionId, type: 'pause', fromDate, toDate, datesOnTime: BusinessDate[], datesLate: BusinessDate[], ignoredDates: { date, reason: 'already_skipped'|'already_paused'|'window_closed' }[], latePaiseTotal: Paise, cutOffs: { date, cutOffAt }[] }` (dates ascending; only delivery days appear: weekends and holidays are not listed). Publishes `subscriptions.delivery.paused`.
- Errors: `SUB_NOT_FOUND`; `SUB_INVALID_STATE` 409; `PLT_VALIDATION_FAILED` 400 (`fromDate > toDate`); `SUB_DATE_PASSED` 422 (`fromDate` before today IST); `SUB_DATE_NOT_IN_SUBSCRIPTION` 422 (range outside the period, or the range contains no delivery day); `SUB_LATE_CHARGE_NOT_ACCEPTED` 422 (at least one late date and `acceptLateCharge` not `true`); `SUB_CUTOFF_PASSED` 422 (late dates and `acceptLateSkips` false); `SUB_DAY_ALREADY_ADJUSTED` 409 (every delivery day in the range already skipped or paused).
- Preconditions / postconditions: BR-44 to BR-47. Each date is classified independently against the same `requestedAt`.
- Idempotency / side effects: key replay safe. Audit `subscriptions.adjustment.paused`.
- Covers: REQ-005, REQ-007, REQ-008, REQ-046.

### 2.13 DELETE /subscriptions/{subscriptionId}/pauses/{adjustmentId}
- Type: HTTP. Purpose: end a pause early or undo it: dates still before their cut-off return to `scheduled`; dates past their cut-off stay paused (OQ-74).
- Outputs / errors: as 2.11 (`CancelResult`; `status: 'active'` when some dates were kept). Publishes `subscriptions.delivery.resumed` with the reverted dates.
- Covers: REQ-005, REQ-007, REQ-008.

### 2.14 POST /subscriptions/{subscriptionId}/redirects
- Type: HTTP, `@Idempotent()`. Purpose: deliver one day's meal to another address (REQ-006, REQ-007).
- Inputs (body): `date` (required), `address` (`Address`, required).
- Outputs: 201 `{ adjustmentId, subscriptionId, type: 'redirect', date, address: Address (with geo), onTime: boolean, cutOffAt }`. Publishes `subscriptions.delivery.redirected`.
- Errors: `SUB_NOT_FOUND`; `SUB_INVALID_STATE`; `SUB_DATE_NOT_IN_SUBSCRIPTION`; `SUB_DATE_PASSED`; `SUB_CUTOFF_PASSED` 422 (late, and `subscriptions.acceptLateRedirects` false); `SUB_DAY_ALREADY_ADJUSTED` 409 (day `skipped` or `paused`); `SUB_ADDRESS_NOT_GEOCODABLE`; `SUB_ADDRESS_NOT_SERVICEABLE` 422 (`params.travelMinutes`, `params.maxMinutes`).
- Preconditions / postconditions: BR-48, BR-49. Serviceability = `CatalogService.getTravelMinutes(cook kitchen geo, address geo) <= catalog.maxDeliveryMinutes`; if that key is unset the check is skipped and WARN `serviceability.unconfigured` is logged. A second redirect for the same day replaces the first (first becomes `superseded`).
- Idempotency / side effects: key replay safe. Audit `subscriptions.adjustment.redirected` (address redacted by the PII registry).
- Covers: REQ-006, REQ-007.

### 2.15 DELETE /subscriptions/{subscriptionId}/redirects/{adjustmentId}
- Type: HTTP. Purpose: undo a redirect before the cut-off; the day returns to the default address. Outputs / errors as 2.11. Publishes `subscriptions.delivery.resumed` (`kind: 'redirect'`).
- Covers: REQ-006, REQ-007.

### 2.16 PUT /subscriptions/{subscriptionId}/dish-selections/{date}
- Type: HTTP (naturally idempotent). Purpose: optionally choose the dish for one day from the cook's menu; diet-checked (REQ-011).
- Inputs (body): `dishId` (required).
- Outputs: 200 `{ subscriptionId, date, dishId }`. Publishes `subscriptions.dish_selection.changed`.
- Errors: `SUB_NOT_FOUND`; `SUB_INVALID_STATE`; `SUB_DATE_NOT_IN_SUBSCRIPTION`; `SUB_DAY_ALREADY_ADJUSTED` 409 (day `skipped`/`paused`/`void`); `SUB_CUTOFF_PASSED` 422 (now after cut-off); `SUB_DISH_NOT_ON_MENU` 422 (not in `CatalogService.getMenuForDate(cookId, date)`; `params.menuPublished` false when no menu exists); `SUB_DISH_NOT_SAFE` 422 (`params.conflicts`).
- Covers: REQ-011, REQ-010.

### 2.17 DELETE /subscriptions/{subscriptionId}/dish-selections/{date}
- Type: HTTP. Purpose: clear the selection (before the cut-off); 204 (also if none existed). Publishes `subscriptions.dish_selection.changed` with `dishId: null` when something was cleared. Errors: `SUB_NOT_FOUND`; `SUB_CUTOFF_PASSED`.
- Covers: REQ-011.

### 2.18 PUT /subscriptions/me/dietary
- Type: HTTP (naturally idempotent). Purpose: record dietary restrictions (REQ-010).
- Inputs (body, full replacement): `allergens` (array of catalog `AllergenTag`, unique, at most 20, required, may be empty), `diet` (catalog `DietTag` or `null`, optional), `noOnion` (boolean, default `false`), `noGarlic` (boolean, default `false`).
- Outputs: 200 `{ restrictions: DietaryRestrictions, version: number, effectiveFrom: BusinessDate, clearedSelections: { subscriptionId, date, dishId, conflicts: string[] }[], warnings: ('today_meal_unaffected')[] }`. `effectiveFrom` = `DeliveryCalendar.firstModifiableDeliveryDate(now)`. Publishes `subscriptions.dietary.updated`.
- Errors: `PLT_VALIDATION_FAILED` 400 (unknown tag, duplicate, too many).
- Preconditions / postconditions: BR-32, BR-33. Selections on days from `effectiveFrom` on that are unsafe under the new restrictions are cleared (and `subscriptions.dish_selection.changed` published per cleared day). Existing `planDishId` is not changed.
- Idempotency / side effects: same body twice -> `version` increments only if content changed. Audit `subscriptions.dietary.updated` (values redacted by the PII registry).
- Covers: REQ-010, REQ-011.

### 2.19 GET /subscriptions/me/dietary
- Type: HTTP. Outputs: 200 `{ restrictions: DietaryRestrictions, version: number }`; a customer with no record gets `{ restrictions: { allergens: [] }, version: 0 }`.
- Covers: REQ-010.

### 2.20 SubscriptionsService.listScheduledMeals
- Type: function (per contracts catalogue). Signature `listScheduledMeals(date: BusinessDate): Promise<ScheduledMeal[]>`.
- Purpose: orders pulls the day's meals at order-generation time.
- Outputs: array of `ScheduledMeal` exactly as in 4.3 (shape fixed by the catalogue). Skipped, paused and redirected days are included with their state. Sorted by `cookId`, `subscriptionId`, `mealSeq`. A `date` that is not a working day returns `[]`.
- Errors: invalid date string -> `PLT_VALIDATION_FAILED`. No other errors; never calls catalog or billing.
- Preconditions / postconditions: read-only, consistent snapshot (single statement, `read_committed`). Rules BR-64 to BR-68.
- Idempotency / side effects: none.
- Covers: REQ-004, REQ-005, REQ-006, REQ-007, REQ-010, REQ-011, REQ-012, REQ-013.

### 2.21 SubscriptionsService.getSubscription
- Type: function (per contracts catalogue). `getSubscription(subscriptionId: string): Promise<SubscriptionView>` (4.2). Used by orders and delivery (notably `mealPricePaise` for `BillingService.recordMealOutcome`). Throws `SUB_NOT_FOUND`. No ownership check (internal). Covers: REQ-002, REQ-008.

### 2.22 SubscriptionsService.getDietaryRestrictions
- Type: function (per contracts catalogue). `getDietaryRestrictions(customerId: string): Promise<DietaryRestrictions>`. Returns `{ allergens: [] }` if none recorded; never throws for an unknown customer. Covers: REQ-010, REQ-011.

### 2.23 RenewalStrategy (internal port)
- Type: other (TypeScript interface, DI token `SUBSCRIPTION_RENEWAL_STRATEGY`). Purpose: keep the renewal decision (OQ-33) behind one interface.
- Shape: `interface RenewalStrategy { readonly mode: 'manual' | 'auto'; planRenewal(source: SubscriptionView, now: Instant): RenewalPlan; onRenewalDue(source: SubscriptionView): Promise<void>; }` with `RenewalPlan { periodMonth, cookId, planDishId, deliveryAddress }`.
- Behaviour: `ManualRenewalStrategy` (the only implementation in Release 1, `mode = 'manual'`): `planRenewal` per 2.9; `onRenewalDue` publishes `subscriptions.subscription.renewal_due`. An `AutoRenewalStrategy` (mandate charge) is out of scope; `subscriptions.renewalMode = 'auto'` makes the application fail to start with a message citing OQ-33.
- Covers: REQ-002, REQ-003.

### 2.24 Events published
All published through `EventBus` inside the originating transaction; `aggregateType` `subscription`, `aggregateId` the `subscriptionId`; `schemaVersion` 1. Field lists are in 4.5. Shapes marked (catalogue) are fixed; extra fields are additive optional fields.

| Event | When | Consumers expected |
|-------|------|--------------------|
| `subscriptions.subscription.activated` | pending->active, or trial created | orders (OQ-76), notifications |
| `subscriptions.subscription.expired` | sweep, BR-18 | orders, billing (optional) |
| `subscriptions.subscription.cancelled` | 2.8 | none required |
| `subscriptions.subscription.payment_orphaned` | late payment, BR-14 | billing/finance (OQ-72) |
| `subscriptions.subscription.renewal_due` | reminder job | notifications (OQ-72 note) |
| `subscriptions.trial.started` (catalogue) | trial created | notifications |
| `subscriptions.delivery.skipped` (catalogue) `{subscriptionId, date, onTime}` | 2.10 | orders |
| `subscriptions.delivery.paused` (catalogue) `{subscriptionId, fromDate, toDate, datesOnTime[], datesLate[]}` | 2.12 | orders |
| `subscriptions.delivery.resumed` (catalogue name) | 2.11, 2.13, 2.15 | orders |
| `subscriptions.delivery.redirected` (catalogue) `{subscriptionId, date, address, onTime}` | 2.14 | orders |
| `subscriptions.dish_selection.changed` | 2.16, 2.17, 2.18 | orders (OQ-76) |
| `subscriptions.dietary.updated` | 2.18 | orders (OQ-76) |

- Covers: REQ-004 to REQ-008, REQ-012, REQ-013, REQ-046.

### 2.25 Events consumed
Handlers use `@OnEvent('<consumerId>', [...])`; each runs in a UoW with a `consumer_receipt` (platform 2.15).

| Event | Consumer id | Effect |
|-------|-------------|--------|
| `billing.payment.captured {paymentOrderId, referenceId, purpose, amountPaise}` | `subscriptions.on_payment_captured` | Ignore unless `purpose = 'subscription'`; activate per BR-12 to BR-15 |
| `billing.payment.failed` (payload assumed `{paymentOrderId, referenceId, purpose, reason?}`) | `subscriptions.on_payment_failed` | BR-16 |
| `platform.calendar.holiday_added {date, name}` | `subscriptions.on_holiday_added` | BR-63 |

`platform.calendar.holiday_removed` is deliberately not consumed (BR-63). Covers: REQ-003, REQ-008.

### 2.26 Jobs
Registered with `JobRunner` (platform 2.16); handlers are idempotent per tick.

| Job name | Schedule | Purpose |
|----------|----------|---------|
| `subscriptions.finalize_outcomes` | `everySeconds: 60`, `catchUp: 'latest'` | BR-57 to BR-62 (report outcomes to billing) |
| `subscriptions.lifecycle_sweep` | `everySeconds: 300`, `catchUp: 'latest'` | BR-18 (expire) |
| `subscriptions.renewal_reminders` | cron `0 9 * * *` Asia/Kolkata, `catchUp: 'latest'` | BR-22 |

Covers: REQ-008, REQ-046, REQ-003, REQ-002.

## 3. Behaviour rules
Numbered, testable. Examples assume today = Thursday 2026-12-17, defaults for `schedule.*` (cut-off 06:30 IST = 01:00Z on the delivery date; platform BR-11), and no holidays unless stated.

Subscribe, pay, activate (REQ-002, REQ-003, REQ-008)
- BR-1: Create is allowed only for `periodMonth` in the `subscriptions.maxAdvanceMonths` (default 1) months after the current IST month; otherwise 422 `SUB_PERIOD_NOT_OPEN`. On 2026-12-17: `2027-01` allowed; `2026-12` and `2027-02` rejected. `periodStart`/`periodEnd` are the first and last calendar day of the month.
- BR-2: `paymentDeadline = atLocalTime(periodStart, '00:00') + subscriptions.paymentGraceMinutes` (default 0); for `2027-01` that is `2026-12-31T18:30:00.000Z`. Create (and 2.7) is refused with `SUB_PAYMENT_WINDOW_CLOSED` when `now > paymentDeadline - subscriptions.minPaymentLeadMinutes` (default 30): at `2026-12-31T18:00:00.000Z` allowed, at `2026-12-31T18:00:00.001Z` refused.
- BR-3: `pricedDates = BusinessCalendar.workingDaysInMonth(periodMonth)` at creation; `grossAmountPaise = mulInt(mealPricePaise, mealsPerDay x pricedDates.length)`. `2027-01` with holiday `2027-01-26` entered: 20 dates; `mealPricePaise` 12000 gives `240000`; without the holiday 21 dates gives `252000`. Zero dates -> `SUB_NO_DELIVERY_DAYS`.
- BR-4: `mealPricePaise = CatalogService.getDish(planDishId).pricePaise` read at creation (and at renewal). The dish must belong to `cookId` else `SUB_DISH_NOT_FOUND`. A later catalog price change never alters an existing subscription's price (Proposed default, to confirm, OQ-70, OQ-11).
- BR-5: If `CatalogService.isDishSafeFor(planDishId, restrictions).safe` is false -> 422 `SUB_DISH_NOT_SAFE` with `params.conflicts`; no row is written (REQ-011). `restrictions` are the customer's stored profile.
- BR-6: A cook whose `getCookProfile().status` is not `active` -> `SUB_COOK_NOT_AVAILABLE`. A customer whose `IdentityService.getUser().status` is not `active` -> 403 `PLT_FORBIDDEN`.
- BR-7: Address: if `address.geo` is absent it is set from `CatalogService.geocode`; unresolvable -> `SUB_ADDRESS_NOT_GEOCODABLE`. `CatalogService.getTravelMinutes(cookKitchenGeo, address.geo) > catalog.maxDeliveryMinutes` -> `SUB_ADDRESS_NOT_SERVICEABLE` (check skipped with WARN when the key is unset). Applies to create, trial, renewal override and redirect.
- BR-8: At most one `pending_payment` or `active` non-trial subscription per (customer, `periodMonth`). A second create with different parameters -> 409 `SUB_PERIOD_ALREADY_SUBSCRIBED`; with identical parameters while `pending_payment` it resumes the existing one (same `subscriptionId`).
- BR-9: `BillingService.createPaymentOrder` is called with `{ customerId, purpose: 'subscription', referenceId: subscriptionId, grossAmountPaise, applyCredits }` only after the creating transaction has committed, never inside a transaction, and its result is stored in `subscription_payment`. This module never computes or applies credits; the response carries `amountDuePaise` and `creditAppliedPaise` exactly as billing returned them (credits from skipped days go to the next month, REQ-008).
- BR-10: If billing throws or times out, the subscription stays `pending_payment` without an `open` payment and the response is 503 `SUB_PAYMENT_ORDER_UNAVAILABLE` with `params.subscriptionId`; no second subscription is created by a retry.
- BR-11: If billing returns `amountDuePaise = 0` the subscription is activated in the same request (BR-12 effects) and `paymentOrder` is `null`; a later `billing.payment.captured` for that order is a no-op.
- BR-12: On `billing.payment.captured` with `purpose = 'subscription'` for a `pending_payment` subscription whose capture time (`payload.capturedAt` if present, else the event's `occurredAt`) is strictly before `paymentDeadline`, and `amountPaise` equal to the open payment's `amount_due_paise`: status becomes `active`, `activatedAt` set, one `subscription_day` row (`scheduled`) is created per priced date that is still a working day, and each priced date that is no longer a working day is created `void` and credited by the finalizer (BR-63). One `subscriptions.subscription.activated` event is published.
- BR-13: Capture time at or after `paymentDeadline` -> not activated: treated as BR-14.
- BR-14: A capture for an `expired` or `cancelled` subscription changes no state, publishes `subscriptions.subscription.payment_orphaned {subscriptionId, paymentOrderId, amountPaise, subscriptionStatus}` once per `paymentOrderId`, logs ERROR `subscription.payment_orphaned`, increments `dabba_subscriptions_payment_orphaned_total` (OQ-72).
- BR-15: A capture whose `amountPaise` differs from the open order's `amount_due_paise` changes no state and fails with `PermanentError` (dead letter, visible to ops through platform 2.29).
- BR-16: `billing.payment.failed` marks the matching `open` payment `failed`, increments `failure_count`, leaves the subscription `pending_payment`; the customer may call 2.7.
- BR-17: 2.7 returns the existing `open` order when `expires_at > now` without calling billing; otherwise marks it `superseded` and calls billing again.
- BR-18: Sweep: `pending_payment` with `now >= paymentDeadline` -> `expired` (`expiryReason = 'payment_overdue'`); `active` with `periodEnd < today (IST)` -> `expired` (`'period_ended'`). A subscription with `periodEnd = 2027-01-31` is still `active` at `2027-01-31T18:29:59.999Z` and expires at the first sweep tick after `2027-01-31T18:30:00.000Z`. One `subscriptions.subscription.expired` event each; open payments become `superseded`.
- BR-19: `expired` and `cancelled` are terminal; every state-changing endpoint on them returns 409 `SUB_INVALID_STATE`. Customer cancel is allowed only from `pending_payment` (2.8).
- BR-20: Every state change writes an audit entry (actor, before/after state, `causeEventId` when event-driven) in the same transaction.
- BR-21: Renewal (2.9) uses the same checks as create for `nextMonth(source.periodMonth)` (BR-1 to BR-8); a renewal for a month outside BR-1 returns `SUB_PERIOD_NOT_OPEN`. `renewalOfSubscriptionId` is recorded.
- BR-22: `subscriptions.renewal_reminders` publishes `subscriptions.subscription.renewal_due {subscriptionId, customerId, cookId, nextPeriodMonth, paymentDeadline}` once (sets `renewal_due_published_at`) for an `active` non-trial subscription when `today >= addDays(addDays(periodEnd, 1), -subscriptions.renewalReminderDays)` (default 7; `addDays(periodEnd, 1)` is the next period's first day) and the customer has no `pending_payment`/`active` subscription for the next month.

Free trial (REQ-013, REQ-014)
- BR-23: With `subscriptions.freeTrialDays` unset, 2.1 returns 422 `SUB_TRIAL_NOT_AVAILABLE` and no claim is made. `freeTrialDays` is an integer 1..31 counted in delivery (working) days (OQ-75).
- BR-24: Trial dates: `start = BusinessCalendar.nextWorkingDay(today)` (strictly after today); dates are the first `freeTrialDays` working days from `start`, never beyond the last day of `start`'s month. `periodMonth = monthOf(start)`, `periodStart = start`, `periodEnd =` last trial date. Example, `freeTrialDays = 3`, request on 2026-12-17: `2026-12-18, 2026-12-21, 2026-12-22`. `freeTrialDays = 5`, request on 2026-12-27 (Sunday): start `2026-12-28`, dates `28, 29, 30, 31` (4 days, clipped at month end).
- BR-25: The trial claim key is `phone_hash = HMAC-SHA256(secret 'subscriptions/trial-phone-hmac-key', normalisePhone(phoneE164))` (32 bytes). A claim slot is taken by `INSERT INTO trial_claim (phone_hash, slot, ...) ON CONFLICT DO NOTHING RETURNING slot` for slot `1..subscriptions.freeTrialPerPhone`. No slot returned -> 409 `SUB_TRIAL_ALREADY_USED`, whole transaction rolled back. The raw phone number is never stored by this module.
- BR-26: Once claimed the slot stays consumed: a second trial for the same phone is refused when the first is active, expired, or its subscription was never used, regardless of account, `Idempotency-Key` or timing.
- BR-27: Race safety: 50 concurrent `POST /subscriptions/trial` for one phone (different `Idempotency-Key`s) produce exactly one 201 and 49 `SUB_TRIAL_ALREADY_USED`; exactly one `trial_claim` row and one trial subscription exist. A failure after the claim insert (any later error in the transaction) leaves no claim row.
- BR-28: With `freeTrialPerPhone = 2` a second trial for the same phone succeeds (slot 2) and a third is refused.
- BR-29: Trial is for new customers: a customer who has any non-trial subscription in `active` or `expired` status gets 422 `SUB_NOT_A_NEW_CUSTOMER` (Proposed default, to confirm, OQ-75). At most one `active` trial per customer.
- BR-30: A trial subscription is `active` immediately, has `grossAmountPaise = 0`, causes no `createPaymentOrder` and no `recordMealOutcome` call (its finalized days get `outcome = 'none'`), and its `ScheduledMeal`s have `isTrial: true`. Skip, pause, redirect and dish selection work on trial days with the same cut-off rules and are never charged.

Dietary restrictions and diet safety (REQ-010, REQ-011)
- BR-31: `getDietaryRestrictions` returns the stored profile or `{ allergens: [] }`; `listScheduledMeals` returns the profile as of the call.
- BR-32: `PUT /me/dietary` replaces the whole profile; `allergens` must be unique members of catalog `AllergenTag`, `diet` a `DietTag` or null; invalid -> 400 `PLT_VALIDATION_FAILED`. `version` increments by 1 on each content change.
- BR-33: On update, for every future `subscription_day` of the customer's `active` subscriptions with `date >= effectiveFrom`, state `scheduled`/`redirected` and a `selected_dish_id`, `CatalogService.isDishSafeFor` is re-evaluated; unsafe selections are cleared and listed in `clearedSelections`. A scheduled meal today whose cut-off has passed is not changed and the response carries warning `today_meal_unaffected`.
- BR-34: Dish selection (2.16) requires: subscription `active`; day `scheduled` or `redirected`; `now <= cutOffAt(date)` (via `isWithinCutOff`); dish in `getMenuForDate(cookId, date).dishes`; `isDishSafeFor(dishId, restrictions).safe`. First failing check decides the error in the order: state, date, cut-off, menu, safety.
- BR-35: Subscribe-time diet check is BR-5; a restrictions change does not cancel or reprice a subscription.

Cut-off, skip, pause, redirect, undo (REQ-004 to REQ-007, REQ-046)
- BR-36: `requestedAt = Clock.now()` is read once at controller entry and used for every date of the request. The only cut-off logic is `DeliveryCalendar.isWithinCutOff(date, requestedAt)`, `cutOffAt(date)`, `deliveryWindowEnd(date)` and `firstModifiableDeliveryDate`. This module contains no literal `6`, `06:30` or hour arithmetic for cut-offs (checked by a code-search test). Client-supplied times are ignored.
- BR-37: Exact boundary: a skip of `2026-12-18` with `requestedAt = 2026-12-18T01:00:00.000Z` is on time (`onTime: true`); with `2026-12-18T01:00:00.001Z` it is late. A skip at `2026-12-17T10:00:00.000Z` is on time.
- BR-38: On-time skip: the day becomes `skipped`, `on_time = true`, `decided_cut_off_at` stored; response `chargePaise = 0`; event `subscriptions.delivery.skipped {onTime: true}`; billing later receives `skipped_on_time` (BR-58).
- BR-39: Late skip (`requestedAt > cutOffAt(date)`, `requestedAt <= deliveryWindowEnd(date)`): without `acceptLateCharge: true` -> 422 `SUB_LATE_CHARGE_NOT_ACCEPTED` and nothing is written; with it the day becomes `skipped`, `on_time = false`, response `chargePaise = mealPricePaise x mealsPerDay`, event `{onTime: false}`, billing later receives `skipped_late` (no credit). If `subscriptions.acceptLateSkips` is false a late skip -> 422 `SUB_CUTOFF_PASSED`.
- BR-40: A date before today (IST) -> 422 `SUB_DATE_PASSED`; a date today with `requestedAt > deliveryWindowEnd(date)` (12:30:00.000 IST) -> `SUB_DATE_PASSED`. Skip at `2026-12-18T07:00:00.000Z` for `2026-12-18` is a late skip; at `2026-12-18T07:00:00.001Z` it is `SUB_DATE_PASSED`.
- BR-41: A date that has no `subscription_day` row (weekend, holiday, outside the period, `void`) -> 422 `SUB_DATE_NOT_IN_SUBSCRIPTION`; `DeliveryCalendar` is not called for it (so `PLT_NOT_A_WORKING_DAY` never surfaces from these endpoints).
- BR-42: Skip of a `skipped`/`paused` day -> 409 `SUB_DAY_ALREADY_ADJUSTED`. Skip of a `redirected` day is accepted; the redirect adjustment becomes `superseded`.
- BR-43: Adjustments require the subscription `active`; otherwise 409 `SUB_INVALID_STATE`.
- BR-44: Pause: delivery days = day rows in `fromDate..toDate`. Each date is classified on/late independently with the shared `requestedAt`. `datesOnTime` and `datesLate` are ascending and exclude ignored dates. Example: Monday `2026-12-21` to Wednesday `2026-12-23`, `requestedAt = 2026-12-21T02:00:00.000Z` (07:30 IST Monday): `datesLate = [2026-12-21]`, `datesOnTime = [2026-12-22, 2026-12-23]`; event `subscriptions.delivery.paused` carries exactly these lists.
- BR-45: A pause with any late date requires `acceptLateCharge: true` (else 422 `SUB_LATE_CHARGE_NOT_ACCEPTED`, nothing written, `params.lateDates`); `latePaiseTotal = number of late dates x mealPricePaise x mealsPerDay`.
- BR-46: Day states after a pause: on-time dates `paused` (`on_time = true`), late dates `paused` (`on_time = false`). Billing outcome: on-time -> `paused`; late -> `skipped_late` (the outcome catalogue has no late-pause value; late pause days are charged like late skips, OQ-74).
- BR-47: Pause dates already `skipped`/`paused` are listed in `ignoredDates` and unchanged; today's date after the window end is ignored with `window_closed`; `redirected` days are paused (redirect superseded). All delivery days ignored -> 409 `SUB_DAY_ALREADY_ADJUSTED`; no delivery day in range -> 422 `SUB_DATE_NOT_IN_SUBSCRIPTION`. `fromDate` must be within `periodStart..periodEnd` and `toDate` too, else `SUB_DATE_NOT_IN_SUBSCRIPTION`.
- BR-48: Redirect: address validated (BR-7) before the transaction. Late redirect -> 422 `SUB_CUTOFF_PASSED` when `subscriptions.acceptLateRedirects` is false (default); when true it is accepted with `onTime: false`, never charged, no billing call. Redirect of a `skipped`/`paused` day -> 409 `SUB_DAY_ALREADY_ADJUSTED`. A redirect of a `redirected` day replaces it.
- BR-49: A redirected day has state `redirected` and `ScheduledMeal.deliveryAddress` is the redirect address; other days use the subscription's default address. A redirect never changes the default address.
- BR-50: Undo (2.11, 2.13, 2.15) reverts a day to `scheduled` only if its `on_time = true` (redirects: always on time) AND `DeliveryCalendar.isWithinCutOff(date, now)` AND its outcome is unreported. Example: skip of `2026-12-18` made on `2026-12-17`: DELETE at `2026-12-18T01:00:00.000Z` succeeds; at `2026-12-18T01:00:00.001Z` -> 422 `SUB_CUTOFF_PASSED`.
- BR-51: Late days (`on_time = false`) are never reverted: they are `keptDates` with reason `late_request`; days past cut-off are kept with `cutoff_passed`.
- BR-52: Undoing a pause that spans past and future days reverts only dates still before their cut-off; the adjustment's status is `cancelled` if all its days reverted, else `active`. Example: pause `2026-12-22..2026-12-24` undone at `2026-12-23T00:00:00.000Z`: `2026-12-22` kept (`cutoff_passed`), `2026-12-23` and `2026-12-24` resumed.
- BR-53: DELETE is idempotent: on an adjustment already `cancelled` -> 200 `alreadyCancelled: true`, no event, no state change. A DELETE where nothing can be reverted and the adjustment is not `cancelled` -> 422 `SUB_CUTOFF_PASSED`.
- BR-54: Each effective undo publishes one `subscriptions.delivery.resumed` listing the reverted dates and, for an undone redirect, `kind: 'redirect'`.
- BR-55: The decision is frozen: `on_time` and `decided_cut_off_at` on a day row are never recomputed, even if `schedule.cutOffHours` is changed afterwards.
- BR-56: Concurrent requests touching the same day are serialised by row locks taken in ascending date order; two simultaneous skips of one day produce one 201 and one 409 `SUB_DAY_ALREADY_ADJUSTED` (or the same replayed response when they carry the same `Idempotency-Key`); overlapping pauses never deadlock.

Outcome reporting to billing (REQ-008, REQ-046)
- BR-57: A `skipped` or `paused` day is final when `now > DeliveryCalendar.cutOffAt(date)` (strictly after; at exactly the cut-off instant undo is still possible); a `void` day is final immediately. `subscriptions.finalize_outcomes` reports each final, unreported day exactly once with `BillingService.recordMealOutcome({ mealRef: { subscriptionId, customerId, cookId, date }, outcome, mealPricePaise: mealPricePaise x mealsPerDay, idempotencyKey: '<subscriptionId>:<date>' })`, then sets `outcome` and `outcome_reported_at` in the same transaction.
- BR-58: Outcome mapping: `skipped`+on time -> `skipped_on_time`; `paused`+on time -> `paused`; `skipped` or `paused` + late -> `skipped_late`; `void` -> `not_delivered`. Credits for the first, second and fourth are billing's (REQ-008, REQ-009); `skipped_late` yields no credit (REQ-046); who pays the cook for `skipped_late` is billing/OQ-04/OQ-34.
- BR-59: Days of trial subscriptions are finalized with `outcome = 'none'` and no billing call.
- BR-60: If billing throws, the day stays unreported (transaction rolled back), metric `dabba_subscriptions_outcome_report_failures_total` increments, the next tick retries; because billing is idempotent per (subscription, date) and the row is updated in the same transaction, no double credit or double charge can result.
- BR-61: Undone days are never reported (they are not final when undone); a day reported to billing is immutable (further skip/pause/undo -> `SUB_CUTOFF_PASSED`).
- BR-62: Reporting delay target: every final day reported within 5 minutes of becoming final (NFR table); the job reads `date <= today + 2 days` candidates only.

Holiday changes (REQ-003, REQ-008)
- BR-63: On `platform.calendar.holiday_added {date}`: every `subscription_day` for `date` with `outcome_reported_at IS NULL` and state `scheduled`, `redirected`, `skipped` or `paused` (active subscriptions) becomes `void` (finalized immediately with outcome `not_delivered`, so the prepaid meal is credited). Days already reported are untouched. `pending_payment` subscriptions are handled at activation (BR-12). `holiday_removed` is ignored: priced dates are fixed at payment, a day that becomes a working day later is not added (no delivery, no charge) (OQ-78).

Scheduled meals read model (orders)
- BR-64: `listScheduledMeals(date)` includes day rows of subscriptions with status `active` (and `expired` for dates inside their period) whose state is not `void`; `pending_payment` and `cancelled` subscriptions are never included. A non-working date returns `[]`.
- BR-65: One `ScheduledMeal` per `mealSeq` 1..`mealsPerDay` per day row; `mealSeq` starts at 1.
- BR-66: `state` = the day state (`scheduled`, `skipped`, `paused`, `redirected`); `skipOnTime` is set only for `skipped`/`paused`; `deliveryAddress` is the redirect address for `redirected`, else the subscription default; `dishId` is the stored selection or absent; `restrictions` = current profile; `cutOffAt = DeliveryCalendar.cutOffAt(date)` at call time; `isTrial` from the subscription.
- BR-67: Order is deterministic: `cookId`, `subscriptionId`, `mealSeq` ascending.
- BR-68: `listScheduledMeals` performs one read query and no calls to catalog, billing or identity.

Shared subscriptions (REQ-012, Release 2)
- BR-69: With `flag.release2.sharedSubscriptions` false, 2.3 returns 404 `PLT_FEATURE_DISABLED` and `listScheduledMeals` never yields `mealSeq > 1`. With the flag on and `subscriptions.shared.maxMealsPerDay` unset -> 422 `SUB_SHARED_NOT_CONFIGURED`. `mealsPerDay` outside `2..max` -> 400. Price per priced date is `mealPricePaise x mealsPerDay` (BR-3); skip, pause, redirect and undo apply to all meals of the day (no partial skip, OQ-77); the billing outcome price is `mealPricePaise x mealsPerDay`; one delivery address and one dietary profile (the payer's).

Security, privacy, idempotency
- BR-70: Every customer endpoint filters by `customer_id = principal.userId`; a foreign `subscriptionId` or `adjustmentId` returns 404. No ops endpoint exists in this module.
- BR-71: Logs, metrics and audit contain no phone, address, name or dietary value; events contain none except the address in `subscriptions.delivery.redirected` (`pii: true`, OQ-79). Personal fields are registered with the PII registry (4.7).
- BR-72: Every `POST` marked `@Idempotent()` without `Idempotency-Key` -> 400 `PLT_IDEMPOTENCY_KEY_REQUIRED`; the same key and body replays the stored response with `Idempotent-Replayed: true`.
- BR-73: Every outcome report (BR-57) and every adjustment write an audit entry in the same transaction (`subscriptions.meal_outcome.reported`, `subscriptions.adjustment.*`).

## 4. Data contracts

### 4.1 Shared types
`Address`, `GeoPoint`, `DietaryRestrictions`, `DietTag`, `AllergenTag` are catalog's types (contracts catalogue). `Paise`, `Instant`, `BusinessDate` are platform's.
```ts
type SubscriptionStatus = 'pending_payment' | 'active' | 'expired' | 'cancelled';
type DayState = 'scheduled' | 'skipped' | 'paused' | 'redirected' | 'void';
type OutcomeKind = 'skipped_on_time' | 'paused' | 'skipped_late' | 'not_delivered' | 'none';
```

### 4.2 SubscriptionView and PaymentOrderView
```ts
interface PaymentOrderView {            // all required
  paymentOrderId: string;               // billing 'pay_...'
  razorpayOrderId: string;
  grossAmountPaise: Paise;
  amountDuePaise: Paise;                // after credits
  creditAppliedPaise: Paise;
  expiresAt: Instant;
  status: 'open' | 'captured' | 'failed' | 'superseded';
}
interface SubscriptionView {
  subscriptionId: string;               // 'sub_...'
  customerId: string; cookId: string;
  status: SubscriptionStatus;
  isTrial: boolean;
  periodMonth: string;                  // 'YYYY-MM'
  periodStart: BusinessDate; periodEnd: BusinessDate;
  mealsPerDay: number;                  // 1 unless shared (Release 2)
  planDishId: string;
  mealPricePaise: Paise;                // per meal, frozen at creation (BR-4)
  grossAmountPaise: Paise;              // 0 for a trial
  deliveryAddress: Address;
  paymentDeadline: Instant | null;      // null for a trial
  payment: PaymentOrderView | null;     // latest
  firstDeliveryDate: BusinessDate | null;
  modifiableFrom: BusinessDate | null;  // HTTP only, active subscriptions
  expiryReason: 'period_ended' | 'payment_overdue' | null;
  cancelReason: string | null;
  renewalOfSubscriptionId: string | null;
  activatedAt: Instant | null; expiredAt: Instant | null; cancelledAt: Instant | null;
  createdAt: Instant; version: number;
}
```

### 4.3 ScheduledMeal (fixed by the contracts catalogue)
```ts
interface ScheduledMeal {
  subscriptionId: string;               // required
  customerId: string;                   // required
  cookId: string;                       // required
  mealSeq: number;                      // required, >= 1
  dishId?: string;                      // only if the customer selected one for the date
  deliveryAddress: Address;             // required
  restrictions: DietaryRestrictions;    // required
  state: 'scheduled' | 'skipped' | 'paused' | 'redirected';  // required
  skipOnTime?: boolean;                 // only for skipped / paused
  cutOffAt: Instant;                    // required
  isTrial: boolean;                     // required
}
```

### 4.4 Request and response DTOs
```ts
interface CreateSubscriptionRequest { cookId: string; planDishId: string; periodMonth: string; deliveryAddress: Address; applyCredits?: boolean /* default true */ }
interface CreateSharedRequest extends CreateSubscriptionRequest { mealsPerDay: number /* 2..max */ }
interface CreateTrialRequest { cookId: string; planDishId: string; deliveryAddress: Address }
interface SkipRequest { date: BusinessDate; acceptLateCharge?: boolean }
interface PauseRequest { fromDate: BusinessDate; toDate: BusinessDate; acceptLateCharge?: boolean }
interface RedirectRequest { date: BusinessDate; address: Address }
interface DishSelectionRequest { dishId: string }
interface DietaryRequest { allergens: AllergenTag[]; diet?: DietTag | null; noOnion?: boolean; noGarlic?: boolean }
interface CalendarDay { date: BusinessDate; state: DayState; onTime: boolean | null; cutOffAt: Instant | null; canModify: boolean;
  selectedDishId: string | null; redirectAddress: Address | null;
  billing: 'none' | 'credit' | 'charged' | 'not_applicable'; /* credit: on-time skip/pause or void; charged: late; not_applicable: trial */ 
  mealPricePaise: Paise }
interface CancelResult { adjustmentId: string; type: 'skip' | 'pause' | 'redirect'; status: 'cancelled' | 'active';
  resumedDates: BusinessDate[]; keptDates: { date: BusinessDate; reason: 'cutoff_passed' | 'late_request' }[]; alreadyCancelled: boolean }
```
Validation: dates match `^\d{4}-\d{2}-\d{2}$` and are real calendar dates; `periodMonth` matches `^\d{4}-(0[1-9]|1[0-2])$`; `Address` per catalog (`line1`, `area`, `city`, `pincode` required); unknown fields rejected.

### 4.5 Event payloads (schema version 1; registered JSON Schemas in `@dabba/contracts/events/subscriptions.ts`)
| Event | Payload (required unless `?`) |
|-------|-------------------------------|
| `subscriptions.subscription.activated` | `subscriptionId, customerId, cookId, periodStart, periodEnd, firstDeliveryDate, isTrial, mealsPerDay` |
| `subscriptions.subscription.expired` | `subscriptionId, customerId, cookId, reason ('period_ended'|'payment_overdue')` |
| `subscriptions.subscription.cancelled` | `subscriptionId, customerId, reason?` |
| `subscriptions.subscription.payment_orphaned` | `subscriptionId, paymentOrderId, amountPaise, subscriptionStatus` |
| `subscriptions.subscription.renewal_due` | `subscriptionId, customerId, cookId, nextPeriodMonth, paymentDeadline` |
| `subscriptions.trial.started` | `subscriptionId, customerId, cookId, startDate, endDate, days` |
| `subscriptions.delivery.skipped` | `subscriptionId, date, onTime` + `adjustmentId, customerId, cookId, mealsPerDay` |
| `subscriptions.delivery.paused` | `subscriptionId, fromDate, toDate, datesOnTime[], datesLate[]` + `adjustmentId, customerId, cookId, mealsPerDay` |
| `subscriptions.delivery.resumed` | `subscriptionId, adjustmentId, kind ('skip'|'pause'|'redirect'), fromDate, toDate, dates[], customerId, cookId, mealsPerDay` |
| `subscriptions.delivery.redirected` | `subscriptionId, date, address (pii: true), onTime` + `adjustmentId, customerId, cookId, mealsPerDay` |
| `subscriptions.dish_selection.changed` | `subscriptionId, date, dishId (string or null), cookId` |
| `subscriptions.dietary.updated` | `customerId, effectiveFrom` |

### 4.6 Persisted data
Tables and constraints are specified in design.md section 4.1. Constraints to implement exactly: unique `(customer_id, period_month)` partial on non-trial pending/active; unique `(customer_id)` partial on active trial; primary key `(phone_hash, slot)` on `trial_claim` with `slot` check `1..5`; `subscription_day` primary key `(subscription_id, date)`; `state` and `status` check constraints; `meal_price_paise >= 0`, `gross_amount_paise >= 0`; `period_start <= period_end`; `adjustment.status` check. Migrations are forward-only (platform BR-62).

### 4.7 Personal-data registration (platform 2.24)
`registerPersonalData`: `subscription.delivery_address` (location), `subscription_day.redirect_address` (location), `adjustment.redirect_address` (location), `dietary_profile.allergens|diet|no_onion|no_garlic` (health), `trial_claim.phone_hash` (contact, keyed hash). `erase(userId)`: deletes `dietary_profile`; replaces addresses with `{"redacted": true}`; nulls `trial_claim.customer_id`/`subscription_id` but keeps the row (`retained: [{ reason: 'trial abuse prevention; no phone stored' }]`); subscriptions and days are retained (financial trail). `registerRetention`: `subscriptions.redirect_addresses` (`P90D` after the delivery date, anonymise), `subscriptions.delivery_addresses` (`P24M` after `period_end`, anonymise). Proposed, to confirm (OQ-41 (platform), OQ-79).

### 4.8 Error codes (`errors.ts`, `defineErrors('SUB', ...)`)
| Code | HTTP | retryable | Meaning |
|------|------|-----------|---------|
| `SUB_NOT_FOUND` | 404 | no | subscription missing or not the caller's |
| `SUB_ADJUSTMENT_NOT_FOUND` | 404 | no | adjustment missing, wrong type or not the caller's |
| `SUB_INVALID_STATE` | 409 | no | action not allowed in the current subscription state |
| `SUB_PERIOD_ALREADY_SUBSCRIBED` | 409 | no | BR-8 |
| `SUB_TRIAL_ALREADY_USED` | 409 | no | BR-25 |
| `SUB_DAY_ALREADY_ADJUSTED` | 409 | no | BR-42, BR-47, BR-48 |
| `SUB_TRIAL_NOT_AVAILABLE` | 422 | no | `freeTrialDays` unset |
| `SUB_NOT_A_NEW_CUSTOMER` | 422 | no | BR-29 |
| `SUB_PERIOD_NOT_OPEN` | 422 | no | BR-1 |
| `SUB_PAYMENT_WINDOW_CLOSED` | 422 | no | BR-2 |
| `SUB_NO_DELIVERY_DAYS` | 422 | no | no working day to price or schedule |
| `SUB_COOK_NOT_AVAILABLE` | 422 | no | cook inactive or unknown |
| `SUB_DISH_NOT_FOUND` | 422 | no | dish unknown or not that cook's |
| `SUB_DISH_NOT_ON_MENU` | 422 | no | not on the cook's menu for the date |
| `SUB_DISH_NOT_SAFE` | 422 | no | diet conflict, `params.conflicts` |
| `SUB_ADDRESS_NOT_GEOCODABLE` | 422 | no | BR-7 |
| `SUB_ADDRESS_NOT_SERVICEABLE` | 422 | no | BR-7 |
| `SUB_DATE_NOT_IN_SUBSCRIPTION` | 422 | no | BR-41, BR-47 |
| `SUB_DATE_PASSED` | 422 | no | BR-40 |
| `SUB_CUTOFF_PASSED` | 422 | no | cut-off has passed for the action; `params.cutOffAt` |
| `SUB_LATE_CHARGE_NOT_ACCEPTED` | 422 | no | BR-39, BR-45 |
| `SUB_SHARED_NOT_CONFIGURED` | 422 | no | BR-69 |
| `SUB_PAYMENT_ORDER_UNAVAILABLE` | 503 | yes | BR-10 |

Client text keys `errors.<CODE>` (platform 2.7, 2.21); `params` always carry the machine values named above.

## 5. Dependencies
Calls and consumers use the interfaces "per contracts catalogue" unless stated.

| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|
| platform | `DeliveryCalendar` (`isWithinCutOff`, `cutOffAt`, `deliveryWindowEnd`, `firstModifiableDeliveryDate`), `BusinessCalendar` (`workingDaysInMonth`, `nextWorkingDay`, `isWorkingDay`), `normalisePhone`, `Clock`, `UnitOfWork`, `EventBus`, `JobRunner`, `AuditLog`, `ConfigService`, `FeatureFlags`, `SecretsProvider`, PII registry, idempotency | Platform errors propagate; `PLT_NOT_A_WORKING_DAY` is avoided by BR-41. Missing HMAC secret -> trial endpoint 503 `PLT_UNAVAILABLE` and start fails in staging/production |
| identity | `IdentityService.getUser(userId)` (`phoneE164`, `status`) | Unavailable -> 503 `PLT_UNAVAILABLE`, nothing written; user not `active` -> 403 |
| catalog | `getCookProfile`, `getMenuForDate`, `getDish`, `isDishSafeFor`, `geocode`, `getTravelMinutes` | Unavailable (incl. Maps) -> 503 before any state change; geocode returns nothing -> `SUB_ADDRESS_NOT_GEOCODABLE`. `listScheduledMeals` and the finalizer need no catalog |
| billing | `BillingService.createPaymentOrder`, `BillingService.recordMealOutcome` | `createPaymentOrder` failure -> BR-10 (resume safe). `recordMealOutcome` failure -> BR-60 (retry every minute, alarm after 15 min) |
| billing (events) | `billing.payment.captured`, `billing.payment.failed` | Platform outbox retries up to 8 times, then dead letter (ops-visible); handlers idempotent |
| platform (events) | `platform.calendar.holiday_added` | As above |
| orders (consumer of our events and functions) | `listScheduledMeals`, `getSubscription`, `getDietaryRestrictions`; events 2.24 | n/a (orders is downstream; no code dependency from here to orders) |
| PostgreSQL (schema `subscriptions`) | via `UnitOfWork` | Readiness fails; 503 |

## 6. Non-functional targets
All "Proposed target (to confirm with Aniruddha/Rahul)"; project-wide PT values are platform's (PT-01 to PT-18).

| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-005 | The cut-off decision is exact to the millisecond (BR-37, BR-40, BR-50); 100% of accepted skips/pauses/redirects carry a stored `on_time` and `decided_cut_off_at`; no cut-off arithmetic outside `DeliveryCalendar` (code-search test) | Unit tests with `FakeClock` at -1 ms, 0, +1 ms; static check |
| NFR-001 | `listScheduledMeals` for 2,000 subscribers: p95 <= 1.5 s, p99 <= 3 s; 7,000 subscribers: p95 <= 4 s. Skip/pause/redirect/undo: PT-04 writes (p95 <= 600 ms, p99 <= 1,500 ms) with 400 users acting in the 30 minutes before the cut-off (PT-03) and no deadlock or serialization error surfaced to clients. `GET /subscriptions*` reads: PT-04 reads | M6 load test (k6) with seeded data; query plans reviewed |
| NFR-004 | Every final skipped/paused/late/void day is reported to billing exactly once: 0 duplicates, 0 omissions; p99 reporting delay <= 120 s after the cut-off (alarm at 15 min); all amounts integer paise via `mulInt` | Integration tests with a recording billing fake; replay tests; metric `dabba_subscriptions_unreported_days` |
| NFR-006 | Personal data fields registered with the PII registry; no PII in logs/events except the declared redirect address; trial phone never stored raw | Platform BR-51/BR-56 contract tests; code review |
| NFR-008 | 100% of state changes, adjustments, trial claims and outcome reports have an audit row | Contract tests (`expectAudit`) |
| NFR-009 | Customer endpoints inherit PT-05 availability; jobs start within PT-11 (<= 5 s p99) | Platform dashboards |
| REQ-014 (trial) | 0 duplicate trials per phone: 50-way concurrent test yields exactly 1 success | Concurrency test against a real PostgreSQL container |

## 7. Configuration
Keys are defined with `defineConfig` (platform 2.19); owner `subscriptions`. R = runtime editable, C = client visible. Changes to keys that affect money or eligibility require `reason` in the override (platform 2.19).

| Name | Purpose | Default |
|------|---------|---------|
| `subscriptions.freeTrialDays` | Trial length in delivery (working) days, 1..31 (REQ-013, OQ-12). R, C | unset (trial feature returns `SUB_TRIAL_NOT_AVAILABLE`; must be set before launch) |
| `subscriptions.freeTrialPerPhone` | Trials allowed per phone number, 1..5 (REQ-014, A-12) | `1` |
| `subscriptions.maxAdvanceMonths` | How many months ahead a customer may subscribe, 1..3 (BR-1, OQ-71) | `1` (Proposed, to confirm) |
| `subscriptions.minPaymentLeadMinutes` | Minimum time before `paymentDeadline` to create/retry an order (BR-2) | `30` |
| `subscriptions.paymentGraceMinutes` | Added to the period start to form `paymentDeadline` (OQ-72) | `0` |
| `subscriptions.acceptLateSkips` | Accept (and charge) skips/pauses after the cut-off (REQ-046, OQ-74). R, C | `true` |
| `subscriptions.acceptLateRedirects` | Accept redirects after the cut-off (OQ-74). R, C | `false` |
| `subscriptions.renewalMode` | `manual` only; `auto` blocks start (OQ-33) | `manual` |
| `subscriptions.renewalReminderDays` | Days before the next period starts to publish `renewal_due` | `7` |
| `subscriptions.shared.maxMealsPerDay` | Upper bound for shared subscriptions (REQ-012, OQ-10). Release 2 | unset |
| `subscriptions.finalizerBatchSize` | Days processed per finalizer tick | `200` |
| `subscriptions.redirectAddressRetentionDays` | Anonymise redirect addresses after this many days (OQ-41 (platform)) | `90` |
| `subscriptions.addressRetentionMonths` | Anonymise default addresses after `period_end` plus this many months | `24` |
| Read, not owned | `schedule.cutOffHours`, `schedule.deliveryWindowEnd` (only through `DeliveryCalendar`), `catalog.maxDeliveryMinutes`, `flag.release2.sharedSubscriptions` | per owners |
| Secret (not config) | `subscriptions/trial-phone-hmac-key` in `SecretsProvider` (random 32 bytes) | none; required in staging/production |

## 8. Out of scope
- Prices, credits, ledger, refunds, payment capture, cook payout rules for late-skipped meals (billing: OQ-04, OQ-34, OQ-05).
- Cook search, menus, dish and allergen tagging, geocoding implementation (catalog); cook "cannot cook", substitutes, capacity (orders); notifications to customers or cooks (notifications; this module only publishes events).
- Cancelling an active subscription and refunding unused days; changing the default delivery address after subscribing; changing cook mid-month; mid-month joining; automatic renewal (UPI Autopay/mandates); referral rewards; ops-side endpoints to view or edit subscriptions; ratings (Release 2, catalog).
- Per-meal partial skip and per-member dietary restrictions in shared subscriptions (OQ-77).

## 9. Open questions
Existing, relevant: OQ-04 (cut-off exceptions, late pause/redirect, cook payment for late skips), OQ-05 (credit expiry and handling at subscription end), OQ-10 (shared limits and price), OQ-11 (price change for prepaid subscribers), OQ-12 (trial length and content), OQ-33 (auto vs manual renewal: manual proposed), OQ-34 (cook payment for late skips), OQ-41 (platform) (retention).

New (subscriptions):
| # | Question | Owner | Needed by |
|---|----------|-------|-----------|
| OQ-70 (subscriptions) | Pricing basis. Proposed default (D-3, BR-4): monthly price = per-meal price of a "plan dish" chosen at subscribe, frozen for the period, x working days x meals per day; later price changes do not touch prepaid periods. Is that how cooks price (one price per meal vs per dish vs per day)? Is per-day dish selection (2.16) wanted at all, and if a selected dish costs more or less than the plan dish, who bears the difference? (links OQ-11, OQ-06) | Aniruddha, Shatakshi | Before M2 |
| OQ-71 (subscriptions) | Subscribe window. Proposed default: only the next calendar month (`maxAdvanceMonths = 1`), paid before the month starts; no mid-month start or proration. What does a customer who joins on the 20th do (trial only, wait, or prorated start)? Is a customer allowed two subscriptions in a month (different cooks)? | Aniruddha | Before M2 |
| OQ-72 (subscriptions) | Payment after the deadline (REQ-003). Proposed default: capture before period start (deadline = 00:00 IST on `periodStart` + grace) activates; later capture does not activate and raises `subscriptions.subscription.payment_orphaned` for finance. CONTRACT-CHANGE (billing): needs a refund/credit action for orphaned payments, `createPaymentOrder` idempotent per (`purpose`,`referenceId`), `billing.payment.captured` to carry `capturedAt`, and (when `amountDuePaise = 0`) either an immediate `captured` event or the zero-due contract assumed in BR-11. Should a late payment instead activate with a partial month? | Shatakshi, Aniruddha | Before M2 |
| OQ-73 (subscriptions) | Can an active, prepaid subscription be cancelled (by customer or ops) and are unused days refunded or credited? What happens to a customer's or cook's subscriptions when the customer account or the cook is deactivated permanently? Release 1 proposed default: not supported (409), customers use pause. CONTRACT-CHANGE (billing) if refunds are wanted. | Aniruddha, Shatakshi | Before M3 |
| OQ-74 (subscriptions) | Late requests (extends OQ-04). Proposed defaults, all configuration: late skip and late pause days accepted and charged after explicit customer acceptance (`acceptLateSkips = true`); late redirect rejected (`acceptLateRedirects = false`); late days cannot be undone; undo of on-time requests allowed until the cut-off; billing outcome for a late-paused day is `skipped_late`; the late-skipped meal is not delivered. Confirm each, and whether the cook is paid (billing, OQ-34). | Rahul, Aniruddha | Before M3 |
| OQ-75 (subscriptions) | Free trial details (extends OQ-12). Proposed defaults: length counted in working days; trial starts the next working day and never crosses a month end; the customer picks the cook and gets the normal daily meal; only customers with no paid subscription qualify; the claim is consumed even if the trial is unused; one active trial at a time. Who bears the cost of trial meals (cook paid? platform?) CONTRACT-CHANGE (billing): `recordMealOutcome` needs an `isTrial` flag (or a trial policy) so a delivered trial meal is not charged to a customer and the cook payout is decided; this module never reports trial days. Does a phone change in identity allow a second trial? | Aniruddha, Shatakshi, identity | Before M2 |
| OQ-76 (subscriptions) | CONTRACT-CHANGE (orders): orders pulls `listScheduledMeals` at `orders.generationTime`, which may be before the cut-off, so it must also consume `subscriptions.subscription.activated`, `subscriptions.dish_selection.changed` and `subscriptions.dietary.updated` (added here) in addition to skipped/paused/resumed/redirected, and use `subscriptions.subscription.expired` if needed. Is the generation time before or after the cut-off? | orders owner | Before M3 |
| OQ-77 (subscriptions) | Shared subscriptions (REQ-012, extends OQ-10): maximum people/meals per day and price (flat per-meal assumed); partial skip of one of several meals; per-person dietary restrictions (a single set is assumed); the maximum number of delivery boxes. | Aniruddha | Before M7 |
| OQ-78 (subscriptions) | Holiday changes after payment. Proposed default: a holiday added later voids the day and credits the meal (`not_delivered`); a holiday removed later is ignored (no extra delivery, no charge). Confirm, including who declares last-minute closures (links OQ-40 (platform)). | Rahul, Shatakshi | Before M3 |
| OQ-79 (subscriptions) | Privacy: retention of addresses and dietary data (proposed 24 months / 90 days), whether the trial hash claim may be kept after erasure (proposed yes, keyed hash only), rotation of the HMAC key (rotation invalidates old claims; not supported in Release 1), and platform review of the personal `address` field in the catalogue-defined `subscriptions.delivery.redirected` event (orders could read the address through `listScheduledMeals` instead). | Aniruddha, legal (OQ-23) | Before M6 |
