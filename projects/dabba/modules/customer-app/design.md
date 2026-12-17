# Design: customer-app

- Module ID: MOD-customer-app
- Status: Draft
- Covers: REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, REQ-010, REQ-012, REQ-013, REQ-015, REQ-049 (and supports REQ-008, REQ-009, REQ-011, REQ-014, REQ-046, REQ-058 as the customer-facing view). Release 2 items (REQ-012, REQ-015) are behind flags.

## 1. Purpose and boundaries
**Owns:** the customer mobile app (React Native + Expo, TypeScript): sign-in, finding a nearby diet-safe cook, free trial, subscribing and paying, managing the calendar (skip, pause, redirect, undo), dietary needs, credits and deposit views, and Release 2 ratings and shared subscriptions.

**Does not own:** any business rule. The cut-off decision, charging, capacity, diet-safety, credit amounts and the trial-once rule all live in the backend modules; the app only displays what the server returns (`canModify`, `cutOffAt`, `chargePaise`) and never decides on-time versus late itself (BR-4). It holds no payment details: card and UPI data go to Razorpay's checkout, not to the app or Dabba (NFR-006, A-23). It does not store customer addresses server-side (no backend module owns saved addresses, OQ-121).

## 2. Context
Customer role only (`@Roles('customer')`). Talks to the backend over REST + OpenAPI, using generated typed clients from `@dabba/contracts`.

```mermaid
flowchart LR
  CA[customer-app]
  CA --> ID[identity<br/>OTP login, /users/me]
  CA --> CAT[catalog<br/>search, cook detail, geocode, ratings R2]
  CA --> SUB[subscriptions<br/>trial, subscribe, calendar, skip/pause/redirect, dietary]
  CA --> BIL[billing<br/>credits, payments, deposits]
  CA --> NOT[notifications<br/>device token, WhatsApp opt-in]
  CA --> RZP[Razorpay checkout SDK]
  CA --> OS[device: location permission, secure storage]
```

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| Auth module | Phone OTP request/verify, secure token storage, silent refresh, logout (identity 2.1-2.4) |
| API client | Generated typed client; attaches bearer token; generates `Idempotency-Key` (ULID) per user action and reuses it on retry; maps the platform error envelope to messages by `error.code` |
| Cook discovery | Location (GPS or typed address via `POST /catalog/geocode`), dietary filter, search list, cook detail with menu |
| Subscribe and pay | Plan dish and month choice, subscription create, Razorpay checkout hand-off, payment status polling, resume of a `pending_payment` subscription |
| Calendar | Month view from `GET /subscriptions/{id}/calendar`; day sheet with Skip, Pause, Redirect, Undo; late-charge confirmation |
| Dietary profile | Edit and view restrictions; shows `clearedSelections` warnings |
| Money views | Credit balance and lots, payment history, box deposit list and pay-deposit |
| Notifications setup | Register FCM token, WhatsApp opt-in prompt |
| i18n | English for R1; customer-app language set is OQ-122; keys via platform i18n framework, fallback `en` |
| Ratings (R2) | Rate a cook after a delivered meal (flag `flag.release2.ratings`) |
| Shared subscription (R2) | Create a subscription with `mealsPerDay` (flag `flag.release2.sharedSubscriptions`) |

## 4. Data model
Client state only; the server is the source of truth.
- **Secure store:** access token, refresh token, device id.
- **Query cache (in memory, short TTL):** search results, cook detail, subscription views, calendar days, credits. Never persisted across sign-out.
- **Draft state:** subscribe wizard (`cookId`, `planDishId`, `periodMonth`, address, `applyCredits`) and the pending `Idempotency-Key`s, kept in memory and in app storage only until the request succeeds, so a retry after a crash reuses the same key.
- **No local copy of money, addresses beyond the wizard draft, or dietary data after sign-out.** Search coordinates are sent per request and not stored on the device beyond the session (catalog does not store them either).

## 5. Key flows
1. **Sign-in:** enter phone -> `POST /auth/otp/request` -> enter OTP -> `POST /auth/otp/verify` -> tokens stored. Errors per `IDN_*` codes (rate limit, wrong code, locked) shown with the retry time from `params`.
2. **Find a cook (REQ-001, REQ-011):** choose location (GPS or typed address -> geocode), optional dietary filter (pre-filled from saved restrictions) -> `GET /catalog/cooks?lat&lng&...` -> list with `travelMinutes`, `isNew`/`rating` when present -> tap -> `GET /catalog/cooks/{cookId}` (menus, per-dish `safe`/`conflicts`). Empty list state explains nothing is within delivery range.
3. **Free trial (REQ-013, REQ-014):** from cook detail -> `POST /subscriptions/trial`. Errors `SUB_TRIAL_ALREADY_USED`, `SUB_TRIAL_NOT_AVAILABLE` (trial not configured, OQ-12) show a clear message and offer the paid path.
4. **Subscribe and pay (REQ-002, REQ-003):** pick plan dish and month -> `POST /subscriptions` -> `paymentOrder` -> open Razorpay checkout with `razorpayOrderId` and `razorpayKeyId` -> on return poll `GET /billing/me/payments/{paymentOrderId}` until `captured`/`failed`/timeout; the subscription becomes `active` only when billing confirms (server-side event). If `paymentOrder` is null (credits covered everything) show active directly. If checkout is abandoned: Resume uses `POST /subscriptions/{id}/payment-orders`.
5. **Skip / pause / redirect (REQ-004..007, REQ-046):** open day -> server-evaluated `canModify` from the calendar. On submit send `acceptLateCharge: false`. If the server answers `SUB_LATE_CHARGE_NOT_ACCEPTED` with `params.cutOffAt` and `params.chargePaise`, show "This is after the cut-off; you will still be charged Rs X" and re-submit with `acceptLateCharge: true` only if the customer confirms. Pauses list `datesOnTime` and `datesLate` from the response. Redirect geocodes the new address first.
6. **Undo:** `DELETE .../skips|pauses|redirects/{adjustmentId}` before cut-off; `CancelResult.keptDates` explains days that could not be reverted.
7. **Dietary (REQ-010):** `PUT /subscriptions/me/dietary`; show `clearedSelections` and the `today_meal_unaffected` warning.
8. **Credits and deposits (REQ-008, REQ-009, REQ-049):** `GET /billing/me/credits`, `/me/payments`, `/me/deposits`; pay a requested deposit via `POST /billing/me/deposits/{depositId}/payment-order` -> Razorpay.
9. **Error and offline path:** the app requires network. With no network it shows cached read-only data where available and disables every action with a clear message. A request that timed out is retried with the same `Idempotency-Key`; the UI shows "checking" and re-reads the server state before allowing another attempt (no double skip, no double payment order).

## 6. Design decisions
| Decision | Options considered | Choice | Rationale |
|----------|--------------------|--------|-----------|
| Who decides on-time vs late | Client computes from device clock; server decides | Server only; app shows `canModify`/`cutOffAt` as display | Device clocks are wrong; the cut-off is one platform rule (REQ-007) |
| Late-charge consent | Silent charge; explicit confirm | Explicit second submit with `acceptLateCharge: true` | Matches subscriptions BR; REQ-046 says late days are charged, customer must know |
| Payment | In-app card form; Razorpay hosted checkout SDK | Razorpay checkout SDK | Payment details stay with the provider (NFR-006). Requires an Expo dev client/native module (OQ-120) |
| Activation signal | Trust checkout success callback; trust server | Poll the server payment status | The webhook is the source of truth (billing); avoids false "active" |
| Retry safety | Regenerate key per tap; keep per intent | One `Idempotency-Key` per user intent, persisted until success | Prevents double skip/payment order (platform idempotency) |
| Offline support | Offline-first like rider-app; online-only | Online-only with read cache | Customer actions are cut-off sensitive and need server decisions; no requirement for customer offline |
| Saved addresses | Server-side address book; per-request only | Per-request / wizard draft only | No backend module owns addresses (catalog OQ-65); not in requirements |

## 7. Cross-cutting concerns
- **Security/privacy (NFR-006):** tokens in OS secure storage; no payment data; location permission requested only when searching, "while in use"; no PII in logs or crash reports (scrubbed by platform logging rules); screen-capture not blocked (no requirement).
- **i18n (NFR-011 applies to cook and rider apps only):** all strings keyed; the customer-app language set is open (OQ-122).
- **Accessibility:** minimum touch target 44 pt and text scaling supported; contrast per platform design tokens. Proposed default; no explicit requirement (open question OQ-125).
- **Observability:** platform Sentry/OpenTelemetry client config; `traceId` from the error envelope shown on the "Something went wrong" screen for support.
- **Performance targets:** see spec section 6.
- **Feature flags:** `GET /client-config` (platform) supplies Release 2 flags; screens for ratings and shared subscriptions are hidden when off.

## 8. Risks and open questions
- Razorpay checkout needs a native module: Expo managed workflow insufficient, use a development build (OQ-120, plan risk "native modules").
- No saved address service: repeat typing of addresses for redirects (OQ-121).
- Language set unknown (OQ-122); accessibility targets unspecified (OQ-125).
- See spec section 9 for the full list.
