# Spec: customer-app

- Module ID: MOD-customer-app
- Status: Draft
- Covers: REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-010, REQ-012, REQ-013, REQ-015, REQ-049 (customer-facing view of REQ-008, REQ-009, REQ-011, REQ-014, REQ-046, REQ-058)

## 1. Summary
The customer mobile app (React Native + Expo, TypeScript, Android and iOS). A customer signs in with a phone OTP, finds nearby diet-safe cooks, starts the free trial or subscribes and pays monthly in advance through Razorpay, manages the delivery calendar (skip, pause, redirect, undo), records dietary restrictions, and sees credits, payments and steel-box deposits. Release 2 adds ratings and shared subscriptions behind feature flags. The app makes no business decisions: every rule is evaluated by the backend and the app displays the result. All backend interfaces below are cited from the owning module's spec; request/response shapes are not redefined here.

## 2. Public interface
"Interface" for a client app = screens (each a user-facing function) and the backend interfaces each one calls. HTTP paths are under `/api/v1`. Every state-changing POST sends an `Idempotency-Key` header (platform 2.x).

### S-01 Sign-in
- Type: screen. Purpose: phone OTP login (supports REQ-014 by one account per verified phone).
- Inputs: phone (Indian mobile; normalised server-side), OTP (digits, length per identity).
- Calls: `POST /auth/otp/request`, `POST /auth/otp/verify`, `POST /auth/refresh`, `POST /auth/logout`, `GET /users/me`, `PATCH /users/me` (display name, preferred language).
- Outputs: stored session; navigates to S-02. Errors: `IDN_*` codes (invalid phone, wrong/expired OTP, rate limited with retry time, account suspended) -> inline messages; 401 on refresh failure -> back to S-01.
- Covers: REQ-014, NFR-006.

### S-02 Find a cook
- Type: screen. Purpose: nearby search with optional dietary filter.
- Inputs: location (device GPS with permission, or typed address geocoded via `POST /catalog/geocode`), filters `allergens`, `diet`, `noOnion`, `noGarlic`, `match`.
- Calls: `GET /catalog/cooks?lat&lng&...` (catalog 2.11).
- Outputs: list of `{cookId, displayName, areaServed, travelMinutes, isNew?, rating?, menu.datesWithSafeDish?}`; empty-state when none in range. `isNew` badge and `rating` shown only when present (R2 flags).
- Errors: `PLT_VALIDATION_FAILED` (bad coordinates), network error -> retry state.
- Covers: REQ-001, REQ-011, REQ-016 (R2 display), REQ-059 (R2 display).

### S-03 Cook detail and menu
- Type: screen. Calls: `GET /catalog/cooks/{cookId}?lat&lng&<dietary>` (catalog 2.12).
- Outputs: this week's and next week's menu per day with dish name, price (`pricePaise` shown as rupees), tags, and `safe`/`conflicts` markers; `withinDeliveryRange` false disables Subscribe/Trial with a message.
- Errors: `CAT_COOK_NOT_FOUND` -> "cook no longer available".
- Covers: REQ-001, REQ-022 (viewing), REQ-011, REQ-058.

### S-04 Free trial
- Type: screen/action. Calls: `POST /subscriptions/trial` (subscriptions 2.1) with `cookId`, `planDishId`, `deliveryAddress`.
- Outputs: active trial subscription; shows trial days and first delivery date.
- Errors: `SUB_TRIAL_ALREADY_USED` and `SUB_NOT_A_NEW_CUSTOMER` -> message + offer paid subscription; `SUB_TRIAL_NOT_AVAILABLE` -> hide trial button; `SUB_DISH_NOT_SAFE` (shows `params.conflicts`); `SUB_ADDRESS_NOT_SERVICEABLE`/`NOT_GEOCODABLE`; `SUB_COOK_NOT_AVAILABLE`.
- Covers: REQ-013, REQ-014, REQ-002.

### S-05 Subscribe and pay
- Type: screen/flow. Calls: `POST /subscriptions` (2.2), Razorpay checkout SDK, `GET /billing/me/payments/{paymentOrderId}`, `POST /subscriptions/{id}/payment-orders` (2.7), `GET /subscriptions/{id}`, `POST /subscriptions/{id}/cancel` (unpaid only, 2.8), `POST /subscriptions/{id}/renewals` (2.9).
- Inputs: `cookId`, `planDishId`, `periodMonth` (only months in `SUB_PERIOD_NOT_OPEN.params.allowedMonths`), `deliveryAddress`, `applyCredits` (default true; shows credit applied from `paymentOrder.creditAppliedPaise`).
- Outputs: payment sheet showing gross, credit applied, amount due (`PaymentOrderView`); on `captured` the subscription shows `active`.
- Errors: `SUB_PERIOD_ALREADY_SUBSCRIBED` -> open the existing subscription; `SUB_PAYMENT_WINDOW_CLOSED` -> "payment for this month closed" (shows `params.paymentDeadline`); `SUB_PAYMENT_ORDER_UNAVAILABLE` (retryable) -> Retry button using the same subscription; checkout failure/expiry -> Resume.
- Covers: REQ-002, REQ-003, REQ-008 (credit application display), REQ-058 (price shown is the cook's price).

### S-06 My subscriptions and calendar
- Type: screen. Calls: `GET /subscriptions`, `GET /subscriptions/{id}`, `GET /subscriptions/{id}/calendar?from&to` (2.6).
- Outputs: per day: state (`scheduled`, `skipped`, `paused`, `redirected`, `void`, delivered/undelivered if returned), `canModify`, `cutOffAt`, charge/credit indicator. Header shows `modifiableFrom`.
- Covers: REQ-004, REQ-005, REQ-006, REQ-007, REQ-008, REQ-046.

### S-07 Skip a day
- Type: action. Calls: `POST /subscriptions/{id}/skips` (2.10) `{date, acceptLateCharge}`; undo `DELETE .../skips/{adjustmentId}`.
- Outputs: `{onTime, cutOffAt, chargePaise}`: on-time shows "No charge; amount credited next month"; late shows the charge.
- Errors: `SUB_LATE_CHARGE_NOT_ACCEPTED` -> confirmation dialog then retry with `acceptLateCharge: true`; `SUB_CUTOFF_PASSED` -> "skips after the cut-off are not accepted"; `SUB_DAY_ALREADY_ADJUSTED`; `SUB_DATE_PASSED`; `SUB_DATE_NOT_IN_SUBSCRIPTION`.
- Covers: REQ-004, REQ-007, REQ-008, REQ-046.

### S-08 Pause deliveries
- Type: action. Calls: `POST /subscriptions/{id}/pauses` (2.12) `{fromDate, toDate, acceptLateCharge}`; undo `DELETE .../pauses/{adjustmentId}`.
- Outputs: lists `datesOnTime` (credited), `datesLate` (charged, with `latePaiseTotal`), `ignoredDates` with reasons.
- Errors: as S-07 plus `PLT_VALIDATION_FAILED` (from after to).
- Covers: REQ-005, REQ-007, REQ-008, REQ-046.

### S-09 Redirect a day
- Type: action. Calls: `POST /catalog/geocode`, `POST /subscriptions/{id}/redirects` (2.14) `{date, address}`; undo `DELETE .../redirects/{adjustmentId}`.
- Errors: `SUB_ADDRESS_NOT_SERVICEABLE` (shows `travelMinutes`/`maxMinutes`), `SUB_CUTOFF_PASSED` (late redirects rejected by default), `SUB_DAY_ALREADY_ADJUSTED`.
- Covers: REQ-006, REQ-007.

### S-10 Choose dish for a day (optional)
- Type: action. Calls: `PUT/DELETE /subscriptions/{id}/dish-selections/{date}` (2.16-2.17).
- Errors: `SUB_DISH_NOT_ON_MENU`, `SUB_DISH_NOT_SAFE`, `SUB_CUTOFF_PASSED`.
- Covers: REQ-011, REQ-010. Needs confirmation that per-day choice exists in R1 (OQ-70, OQ-123).

### S-11 Dietary profile
- Type: screen. Calls: `GET/PUT /subscriptions/me/dietary` (2.18-2.19). Inputs: `allergens[]`, `diet`, `noOnion`, `noGarlic`.
- Outputs: saved; shows `effectiveFrom` and any `clearedSelections` ("these dish choices were removed").
- Covers: REQ-010, REQ-011.

### S-12 Credits and payments
- Type: screen. Calls: `GET /billing/me/credits`, `GET /billing/me/payments`, `GET /billing/me/payments/{id}`.
- Outputs: balance, lots (with expiry when `creditExpiryDays` non-null), payment history.
- Covers: REQ-008, REQ-009, REQ-042 (customer view), REQ-041 (customer view).

### S-13 Steel box deposit
- Type: screen. Calls: `GET /billing/me/deposits`, `POST /billing/me/deposits/{depositId}/payment-order` then Razorpay checkout.
- Outputs: deposits by state (requested, paid, released/refunded) with amount; pay button for `requested`.
- Errors: `BIL_DEPOSIT_NOT_FOUND`, `BIL_DEPOSIT_STATE_INVALID`.
- Covers: REQ-049.

### S-14 Notifications setup
- Type: background + settings. Calls: `POST /notifications/devices`, `DELETE /notifications/devices/{deviceId}` (on logout), `GET/POST /notifications/whatsapp/opt-in`.
- Covers: no REQ. Device registration and opt-in only make push/WhatsApp delivery possible if a customer message is later required; no customer notification is specified by a REQ in release 1 (OQ-124). Kept minimal; drop if not wanted.

### S-15 Rate a cook (Release 2, flag `flag.release2.ratings`)
- Type: screen. Calls: `GET /catalog/ratings/rateable`, `POST /catalog/ratings`.
- Covers: REQ-015.

### S-16 Shared subscription (Release 2, flag `flag.release2.sharedSubscriptions`)
- Type: screen. Calls: `POST /subscriptions/shared` (2.3) with `mealsPerDay`.
- Errors: `SUB_SHARED_NOT_CONFIGURED`, `PLT_FEATURE_DISABLED`.
- Covers: REQ-012.

## 3. Behaviour rules
- BR-1: The app must never compute on-time versus late; it uses `canModify`, `cutOffAt`, `onTime` and `chargePaise` returned by the server.
- BR-2: Every state-changing POST must carry an `Idempotency-Key` generated per user intent and reused on any retry of that intent until a definitive response (2xx or 4xx other than 408/429/5xx) is received.
- BR-3: After a request times out or fails with a retryable error, the app must re-read the server state (calendar or subscription) before enabling the same action again.
- BR-4: A skip, pause or pause date that the server classifies as late must not be submitted with `acceptLateCharge: true` unless the customer has confirmed a dialog that shows the exact `chargePaise` (or `latePaiseTotal`) and the `cutOffAt` time in IST.
- BR-5: Money is displayed from integer paise formatted as rupees with two decimals (`Rs 90.00`); the app must not do floating-point arithmetic on money.
- BR-6: The cook search must send `lat` and `lng`; it must never send `addressId` (rejected with `CAT_ADDRESS_ID_UNSUPPORTED`).
- BR-7: Location permission is requested only when the customer taps "use my location"; if denied, the typed-address path (geocode) must remain fully usable.
- BR-8: When a dietary filter is active, dishes with `safe: false` must be visibly marked and must not be selectable as the plan dish or a day selection.
- BR-9: Subscribe and trial buttons are disabled with an explanation when `withinDeliveryRange` is false.
- BR-10: A subscription must be shown as active only when the server returns `status: 'active'`; a Razorpay success callback alone never marks it active.
- BR-11: After checkout returns, the app polls `GET /billing/me/payments/{id}` at 2-second intervals for at most 60 seconds (proposed); on `captured` shows success, on `failed` shows retry, on timeout shows "payment is being confirmed" and keeps the subscription in `pending_payment` with a refresh action (never a second charge without an explicit action).
- BR-12: If the customer abandons or fails checkout, the pending subscription remains resumable via `POST /subscriptions/{id}/payment-orders` and an unpaid subscription can be cancelled via `POST .../cancel`.
- BR-13: The month selector offers only `allowedMonths` from the server; the app does not compute the subscribe window.
- BR-14: Pause results must display on-time dates as "credited next month" and late dates as "charged", matching `datesOnTime`/`datesLate`.
- BR-15: After a dietary change the app must show every entry of `clearedSelections` to the customer.
- BR-16: Undo (DELETE of a skip/pause/redirect) is offered only for days with `canModify: true`; the result's `keptDates` must be shown with their `reason`.
- BR-17: Tokens are stored only in OS secure storage; on refresh failure the session is cleared and S-01 shown.
- BR-18: On sign-out the app must call `DELETE /notifications/devices/{deviceId}` (best effort), clear secure storage and clear the query cache.
- BR-19: The app must not log or send to crash reporting any phone number, address, dietary data, token or payment identifier.
- BR-20: Without network the app must show cached read-only data where present, disable all actions, and show "no connection"; it must not queue customer actions.
- BR-21: Error messages are chosen by `error.code`; for unknown codes the app shows a generic message with the envelope `traceId`.
- BR-22: Release 2 screens (S-15, S-16) and the `isNew`/`rating` display are shown only when the matching flag is on in `GET /client-config`.
- BR-23: The deposit payment flow is offered only for deposits in state `requested`.
- BR-24: Credit lots display their expiry only when `creditExpiryDays` is non-null.
- BR-25: Dates are displayed in IST; `BusinessDate` strings are never converted through the device time zone.

## 4. Data contracts
No data owned. Types come from `@dabba/contracts` (generated from each module's OpenAPI): `SubscriptionView`, `CalendarDay`, `PaymentOrderView`, `Address`, `GeoPoint`, `DietaryRestrictions`, `CancelResult`, `CookSearchItem`, `MenuView`, `CreditLotView`, `PaymentView`, `DepositView`.
- Client-only: `DraftSubscription { cookId, planDishId, periodMonth, deliveryAddress, applyCredits, idempotencyKey }`, persisted until the create call succeeds.
- Session: `{ accessToken, refreshToken, expiresAt, deviceId }` in secure storage.

## 5. Dependencies
| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|
| identity | `/auth/*`, `/users/me` | 401 -> S-01; rate limit shown with retry time |
| catalog | `GET /catalog/cooks`, `/cooks/{id}`, `POST /catalog/geocode`, ratings (R2) | Retry state; geocode failure -> ask for a more precise address |
| subscriptions | trial, create, calendar, skips, pauses, redirects, dish selections, dietary, payment-orders, cancel, renewals, shared (R2) | Per-code messages (see S-04..S-11); retryable 503 -> retry with same key |
| billing | `/billing/me/credits`, `/payments`, `/deposits`, deposit payment-order | Read views degrade to "unavailable, try again" |
| notifications | `/notifications/devices`, `/whatsapp/opt-in` | Best effort; failure never blocks the user |
| Razorpay checkout SDK | open checkout with order id and key id | Failure/cancel -> Resume path (BR-12) |
| platform | `/client-config`, error envelope, idempotency, i18n | Config fetch failure -> flags default off |

## 6. Non-functional targets
Proposed targets (to confirm with Aniruddha), sized for 2,000 subscribers.
| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-001 | App supports the launch audience: no client-side limit; typical screens render from one or two API calls | Load test through the API (platform) plus profiling |
| NFR-006 | No payment data held; tokens in secure storage; no PII in logs/crash reports; location used per request only | Code review, static checks, test BR-17/18/19 |
| NFR-004 | Money displayed exactly from paise, no float math | Unit tests on formatter; snapshot tests |
| NFR-009 | Crash-free sessions >= 99.5% (proposed); cold start to interactive <= 3 s on a mid-range Android (proposed); search results visible <= 2 s at p95 on 4G after API p95 300 ms | EAS release monitoring, device lab run |
| NFR-011 | Strings externalised; customer-app languages TBD (OQ-122) | Lint for hard-coded strings |
| NFR-005 | Cut-off information shown to customers is the server's `cutOffAt` | Contract tests |

## 7. Configuration
| Name | Purpose | Default |
|------|---------|---------|
| `API_BASE_URL` | Backend base URL per environment | set per build profile |
| `RAZORPAY_KEY_ID` | Provided per payment order by the server (`razorpayKeyId`), not stored in the app | n/a |
| `payment.pollIntervalMs` / `payment.pollTimeoutMs` | BR-11 polling | 2000 / 60000 (proposed) |
| `search.defaultMatch` | Dietary match mode sent to search | `all` (catalog default) |
| `flag.release2.ratings`, `flag.release2.sharedSubscriptions` | From `GET /client-config` | off |

## 8. Out of scope
- Any pricing, cut-off, charging, capacity or diet-safety decision (backend).
- Customer notifications beyond device registration (no REQ in release 1; OQ-124).
- Saved addresses, customer self-service cancellation of active subscriptions (not in R1, subscriptions OQ-73), referral rewards (X2).
- Web version of the customer app.

## 9. Open questions
- OQ-120 (customer-app): Razorpay checkout in Expo needs a native module (development build, not Expo Go). Confirm the SDK and that UPI intent apps work on target devices.
- OQ-121 (customer-app): No module stores saved addresses (catalog OQ-65). Is an address book needed for redirects and repeat subscriptions? Needs a REQ.
- OQ-122 (customer-app): Which languages for the customer app (OQ-19)?
- OQ-123 (customer-app): Is per-day dish selection (S-10) a release 1 feature? It traces only to REQ-011/REQ-010 and subscriptions OQ-70; otherwise remove S-10.
- OQ-124 (customer-app): Which customer messages (payment receipts, skip confirmations, OTP) go over WhatsApp/push? No REQ; notifications OQ-115.
- OQ-125 (customer-app): Accessibility standard and minimum OS versions (Android/iOS) to support.
- OQ-126 (customer-app): Does the customer see their delivery status ("out for delivery", late) in release 1? Delivery events exist but no REQ asks for a customer-facing tracking screen (not specified; gold-plating if added).
- OQ-127 (customer-app): Box deposit amount, count and refund rule (OQ-14) control S-13 copy.
- Carried: OQ-11 (price change effect on prepaid), OQ-12 (trial length/content), OQ-33 (renewal), OQ-10 (shared limits).
