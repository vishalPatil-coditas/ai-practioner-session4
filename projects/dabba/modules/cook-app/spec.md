# Spec: cook-app

- Module ID: MOD-cook-app
- Status: Draft
- Covers: REQ-022, REQ-023, REQ-025, REQ-027, REQ-029, REQ-048, NFR-011 (supports REQ-024, REQ-026, REQ-038, REQ-045)

## 1. Summary
The cook mobile app (React Native + Expo, TypeScript; English and one local language). A registered cook signs in by phone OTP, maintains dishes with allergen/diet tags and prices, publishes the weekly menu, declares daily capacity, views the daily order book (including skips and substitutions), marks meals ready, reports "cannot cook", and views earnings and payouts. All rules (capacity cap, substitution, tag safety, commission) are enforced by the backend; the app displays results. Backend request/response shapes are cited from the owning module's spec.

## 2. Public interface
Screens and the backend interfaces they call (paths under `/api/v1`; state-changing POSTs send `Idempotency-Key`).

### C-01 Sign-in and approval gate
- Type: screen. Calls: `POST /auth/otp/request`, `/auth/otp/verify`, `/auth/refresh`, `/auth/logout`, `GET/PATCH /users/me`.
- Outputs: session; if `roles` lacks `cook` -> blocked screen. Errors: `IDN_*` per identity spec.
- Covers: NFR-006 (and REQ-057 consumer: registration is by ops).

### C-02 Language
- Type: setting. Calls: `PATCH /users/me` `preferredLanguage`. Outputs: UI switches immediately; fallback `en`.
- Covers: NFR-011.

### C-03 Dish library
- Type: screens (list, edit). Calls: `GET /catalog/cook/dishes`, `GET /catalog/cook/dishes/{dishId}`, `PUT /catalog/cook/dishes/{dishId}` (catalog 2.3; fields `name`, `description?`, `pricePaise`, `priceEffectiveFrom?`, `allergenTags`, `dietTags`, `noOnion`, `noGarlic`; `If-Match` on update), `DELETE /catalog/cook/dishes/{dishId}` (archive).
- Outputs: saved dish with `currentPricePaise`, `upcomingPrices`.
- Errors: `CAT_TAGS_INCONSISTENT`, `CAT_PRICE_OUT_OF_RANGE`, `CAT_PRICE_EFFECTIVE_DATE_INVALID`, `CAT_DISH_IN_USE` (shows `params.dates`), `CAT_DISH_ARCHIVED`, 412 stale version, 428.
- Covers: REQ-048, REQ-025, REQ-058 (price display).

### C-04 Weekly menu
- Type: screen. Calls: `GET/PUT /catalog/cook/menu/{weekStart}` (catalog 2.6-2.7; `{days:[{date, dishIds[]}], publish}`; `If-Match`).
- Outputs: `MenuResponse` with `status`, `publishDeadline`, `days[].locked`, `missingDates`.
- Errors: `CAT_MENU_INCOMPLETE` (`params.missingDates`), `CAT_MENU_DAY_LOCKED`, `CAT_MENU_TOO_MANY_DISHES`, `CAT_MENU_DATE_NOT_WORKING_DAY`, `CAT_DISH_ARCHIVED`, `CAT_WEEK_OUT_OF_RANGE`, `CAT_MENU_UNPUBLISH_NOT_ALLOWED`.
- Covers: REQ-022.

### C-05 Capacity
- Type: screen. Calls: `GET /catalog/cook/capacity?from&to`, `PUT /catalog/cook/capacity` (weekday defaults 1-5), `PUT/DELETE /catalog/cook/capacity/{date}`.
- Outputs: effective capacity per day with `source`; `decreased` flag message.
- Errors: `CAT_CAPACITY_OUT_OF_RANGE`, `CAT_CAPACITY_DATE_INVALID`, `CAT_COOK_INACTIVE`.
- Covers: REQ-023 (supports REQ-024).

### C-06 Order book
- Type: screen. Calls: `GET /orders/cook/book?date&limit&cursor` (orders 2.1).
- Outputs: `CookBook`: counts per dish, per-meal status, capacity (declared/assigned/spare), skipped and substituted rows. `generated=false` -> "no orders for this day yet".
- Errors: `PLT_VALIDATION_FAILED` (date out of range).
- Covers: REQ-029 (view), REQ-024 (visibility), REQ-040 (cook-side view).

### C-07 Mark ready
- Type: action. Calls: `POST /orders/cook/meals/{mealId}/ready`, `POST /orders/cook/meals/ready` (batch).
- Errors: `ORD_MEAL_NOT_FOUND`, `ORD_INVALID_STATE`, `ORD_READY_DATE_INVALID`.
- Covers: supports REQ-038.

### C-08 I cannot cook
- Type: action. Calls: `POST /orders/cook/unavailable` `{date, reason: illness|gas_cylinder_finished|festival|other, note?}` (orders 2.2).
- Outputs: `{reportId, affectedMeals, status, alreadyReported}`.
- Errors: `ORD_REPORT_DATE_INVALID`, `ORD_REPORT_CUTOFF_PASSED` (`params.cutOffAt`), `PLT_IDEMPOTENCY_KEY_REQUIRED`.
- Covers: REQ-027, REQ-028 (triggers), REQ-039 (triggers the ops alert).

### C-09 Earnings and payouts
- Type: screens. Calls: `GET /billing/cook/earnings?from&to`, `GET /billing/cook/payouts`, `GET /billing/cook/bank-account`.
- Outputs: payable balance, in transit, paid total, next payout date, commission rate shown per line (gross, commission, net), payouts with state, bank last 4.
- Covers: REQ-026, REQ-043 (view), REQ-045 (view).

### C-10 Notifications
- Type: background. Calls: `POST /notifications/devices`, `DELETE /notifications/devices/{deviceId}`, `GET/POST /notifications/whatsapp/opt-in`. Receives push; tap opens C-06 for the change's `businessDate`.
- Covers: REQ-029.

## 3. Behaviour rules
- BR-1: A user whose `GET /users/me` roles do not include `cook` must see only the blocked screen and the sign-out action.
- BR-2: All user-visible strings must come from i18n keys in English and the local language; the app must fall back to `en` for any missing key (NFR-011).
- BR-3: The language choice must apply without restart and persist across launches and be sent as `preferredLanguage`.
- BR-4: A dish must not be saved unless the cook has confirmed the tag section; "no allergens" must be an explicit selection and sent as `allergenTags: []`, never omitted (A-09).
- BR-5: Prices are entered in rupees, converted to integer paise without floating point, and displayed from paise; the app must show the commission is deducted from payouts only in the earnings view, never alter the listed price (D4, A-11).
- BR-6: Dish edits of an existing dish must send the `If-Match` version; on 412 the app reloads the dish and tells the cook before re-applying.
- BR-7: `dishId` is generated once per new dish on the device and reused on retry.
- BR-8: Menu days not editable (`locked: true`) must be read-only.
- BR-9: Publish must be disabled until every working day in the week has at least one dish (or the server's `missingDates` is shown after `CAT_MENU_INCOMPLETE`).
- BR-10: A published menu cannot be unpublished from the app.
- BR-11: Capacity inputs must be integers within `0..maxDailyCapacity` (from `GET /client-config`); a decrease below `assigned` (from the order book) must show a warning but not be blocked in the app.
- BR-12: The order book must never display customer name, address or phone (none is returned; the app must not request it).
- BR-13: The order book must visually distinguish meal states: `scheduled`, `skipped`/`paused`, `substituted_in`, `substituted_out`, `ready`, `picked_up`, `delivered`, `unassigned`.
- BR-14: "Mark ready" is available only for meals dated today and in a state that allows it; "mark all ready" sends the batch endpoint with only eligible meal ids.
- BR-15: The "cannot cook" action requires a confirmation step showing the date and number of affected meals before it is sent (the report cannot be undone from the app).
- BR-16: After a "cannot cook" report the app must show the result and must not offer a second report for the same date (the server returns `alreadyReported: true` for a retry).
- BR-17: When `ORD_REPORT_CUTOFF_PASSED` is returned the app must show the cut-off time (IST) and the operations contact number from configuration.
- BR-18: Earnings screens must show money exactly from paise and must label gross, commission and net for each earning line as returned by billing.
- BR-19: The bank account is shown as `accountLast4` and `ifsc` only; the app must not allow editing it (not specified; ops-owned, OQ-131).
- BR-20: A push notification tap must open the order book for the notice's date; if the notice is stale the app must refresh before display.
- BR-21: Tokens in secure storage; sign-out deregisters the device token (best effort) and clears caches; no PII in logs or crash reports.
- BR-22: Every state-changing POST uses one `Idempotency-Key` per user intent, reused on retry.
- BR-23: On network failure the app shows cached data labelled "last updated <time>" and disables actions; it never queues cook actions locally.
- BR-24: Dates are shown in IST and treated as `BusinessDate` strings, never converted through the device time zone.

## 4. Data contracts
No data owned. Types from `@dabba/contracts`: `DishResponse`, `MenuResponse`, capacity responses, `CookBook`, `CookReportResult`, earnings/payout/bank-account views, `Principal` fields from `/users/me`. Client-only: unsaved drafts (dish, menu), `{accessToken, refreshToken, deviceId, language}`.

## 5. Dependencies
| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|
| identity | `/auth/*`, `/users/me` | 401 -> sign-in; non-cook -> blocked screen |
| catalog | cook dishes, menu, capacity endpoints | per-code messages; 412 reload |
| orders | cook book, ready, unavailable | cached book + disabled actions on failure; cut-off error message |
| billing | cook earnings, payouts, bank account (read) | "unavailable" state |
| notifications | devices, WhatsApp opt-in; inbound push | best effort |
| platform | `/client-config` (`maxDailyCapacity`, ops contact), i18n, error envelope | defaults if config unavailable |

## 6. Non-functional targets
Proposed targets (to confirm).
| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-011 | 100% of strings keyed; English + local language complete for all screens before M1 exit; language switch without restart | i18n lint, screenshot review with a native speaker |
| NFR-006 | No customer PII in app; tokens in secure storage; bank number never shown in full | Review, tests BR-12/19/21 |
| NFR-001 | Order book renders 200 rows in <= 1 s on a low-end Android (proposed); screens work on 3G-class bandwidth | Device test |
| NFR-009 | Crash-free sessions >= 99.5% (proposed) | EAS monitoring |
| NFR-003 | App never offers an action that bypasses the capacity cap (all capacity changes go through catalog/orders) | Contract and E2E tests |
| NFR-005 | Cooks can mark meals ready before the 12:30 window (stage time quality) | Pilot dry run (M6) |

## 7. Configuration
| Name | Purpose | Default |
|------|---------|---------|
| `API_BASE_URL` | Backend URL per build profile | per profile |
| `ops.contactPhone` | Shown when a cut-off error says "call operations" (from `/client-config`) | unset (OQ-131) |
| `catalog.maxDailyCapacity` | Capacity input upper bound (from `/client-config`) | server value |
| `ui.bookRefreshSeconds` | Auto-refresh of order book while visible | 60 (proposed) |

## 8. Out of scope
Cook self-registration and onboarding (ops-led, A-22); capacity/substitution logic; payout calculation; editing bank details; viewing customer details; ratings display to cook (R2, not required); offline cook actions; audio/voice UI.

## 9. Open questions
- OQ-130 (cook-app): Which local language (OQ-19) and who translates and reviews? Needed before M1 exit.
- OQ-131 (cook-app): Operations contact number for "call operations", and who sets or edits the cook's bank account (billing OQ-104: ops-owned?). Not a cook-app screen unless a REQ says so.
- OQ-132 (cook-app): Cooks' phone types, OS versions and digital literacy (pilot facts, OQ-21); decides whether voice prompts or a WhatsApp-first fallback are needed.
- OQ-133 (cook-app): Menu publish deadline and what customers see when no menu is published (catalog OQ-61): affects C-04 copy.
- OQ-134 (cook-app): Does the cook see cumulative late-skip charges or credits to customers? REQ-029 is notices only; OQ-04 (is the cook paid for late-skipped meals?) changes C-09 content.
- OQ-135 (cook-app): Notice timing (orders OQ-80, notifications OQ-111) affects what the cook expects when a skip arrives after shopping.
- Carried: OQ-03 (capacity values), OQ-11 (commission rate, price change effect), OQ-34 (payout rules).
