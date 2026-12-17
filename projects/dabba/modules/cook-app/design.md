# Design: cook-app

- Module ID: MOD-cook-app
- Status: Draft
- Covers: REQ-022, REQ-023, REQ-025, REQ-027, REQ-029, REQ-048, NFR-011 (supports REQ-024, REQ-026, REQ-038, REQ-045 as the cook-facing view)

## 1. Purpose and boundaries
**Owns:** the cook mobile app (React Native + Expo, TypeScript, English plus one local language, OQ-19): dish library with allergen/diet tags and prices, weekly menu, daily capacity (weekday defaults and per-date overrides), the daily order book (what to cook, skips, substitutions in/out), "I cannot cook" report, marking meals ready, and the read-only earnings, payout and bank-account view.

**Does not own:** capacity enforcement (orders, one transaction, NFR-003), substitute selection (orders), tag-safety matching (catalog), payout calculation and commission (billing), cook registration and onboarding (ops-led, identity, A-22: a cook cannot self-register), customer data (the order book never contains customer name or address, orders 2.1). The app never decides that a cook is "full" or "safe": it shows the server's results.

## 2. Context
Cook role only (`@Roles('cook')`, only an approved cook has the role). Cooks are older users on low-end phones with possibly weak network: screens are simple, large and few; the app is online-first but tolerates slow networks (no requirement for offline cook flows; offline is rider-app only).

```mermaid
flowchart LR
  KA[cook-app]
  KA --> ID[identity<br/>OTP login, /users/me]
  KA --> CAT[catalog<br/>dishes, menu, capacity]
  KA --> ORD[orders<br/>book, unavailable, ready]
  KA --> BIL[billing<br/>earnings, payouts, bank account view]
  KA --> NOT[notifications<br/>device token, WhatsApp opt-in]
  NOT -. push/WhatsApp order-change notices .-> KA
```

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| Auth module | Phone OTP login; if the account has no `cook` role (pending or suspended cook) show "your kitchen is not approved yet; contact the operations team" |
| Language switcher | English / local language, stored per device and in `PATCH /users/me` `preferredLanguage`; all strings keyed (NFR-011) |
| Dish library | CRUD of dishes: name, price, allergen tags, diet tags, no-onion, no-garlic, with `If-Match` versioning; explicit "no allergens" confirmation (A-09) |
| Menu editor | Weekly menu for Mon-Fri working days with dishes in preference order; save draft vs publish; shows `publishDeadline`, locked days, `missingDates` |
| Capacity screen | Weekday defaults (1-5) and per-date overrides; shows effective capacity for the next days |
| Order book | Day view: dish counts, status per meal, skips, substitutions in/out; "Mark ready" per meal or all |
| Cannot-cook | Reason picker, confirmation, result view |
| Earnings view | Net earnings per line (gross, commission, net), payable balance, next payout date, payouts, bank-account last 4 |
| Notification setup | FCM token registration, WhatsApp opt-in prompt |
| Push handler | Opens the relevant day in the order book when an order-change push arrives |

## 4. Data model
Client state only.
- Secure store: tokens, device id, language.
- Cache: dish list, menu per week (with ETag/version), capacity view, order book per date; refreshed on focus and on push. Cleared at sign-out.
- Drafts: unsaved dish/menu edits are kept in memory/app storage so an accidental back press does not lose them; discarded after a successful save.

## 5. Key flows
1. **Login and approval gate:** OTP login; `GET /users/me` roles; no `cook` role -> blocked screen.
2. **Dishes (REQ-025, REQ-048):** create/edit dish with `PUT /catalog/cook/dishes/{dishId}` (`dishId` generated on the device `dsh_`+ULID so a retry cannot duplicate). The tag section requires the cook to confirm the tags explicitly, including "contains none of the listed allergens" before save, because the cook is responsible (A-09). Price entered in rupees, sent as `pricePaise`; optional "applies from" date (`priceEffectiveFrom`). Conflict `412` (stale version) -> reload and re-apply.
3. **Menu (REQ-022):** pick dishes per working day, reorder, Save draft or Publish (`PUT /catalog/cook/menu/{weekStart}` with `publish`). Errors `CAT_MENU_INCOMPLETE` (shows `missingDates`), `CAT_MENU_DAY_LOCKED`. Cannot unpublish.
4. **Capacity (REQ-023):** weekday defaults via `PUT /catalog/cook/capacity`, per-date override via `PUT /catalog/cook/capacity/{date}`; a decrease shows "you have N meals already assigned; operations will be told" when `decreased: true` (orders flags).
5. **Order book (REQ-029 view):** `GET /orders/cook/book?date` with states; deleted/skipped rows greyed; "substituted in" rows labelled; change since last view highlighted. Pull-to-refresh and refresh on push.
6. **Mark ready (supports REQ-038):** `POST /orders/cook/meals/{mealId}/ready` (single) or `/meals/ready` (batch). Only for today's meals.
7. **Cannot cook (REQ-027):** `POST /orders/cook/unavailable {date, reason, note?}`. Shows `affectedMeals`; after confirm the cook sees "operations has been told; we will try to find another cook". Errors: `ORD_REPORT_CUTOFF_PASSED` -> "too late to report here; call operations" with the ops phone from config (OQ-131).
8. **Earnings:** `GET /billing/cook/earnings`, `/payouts`, `/bank-account`.
9. **Push/WhatsApp notice (REQ-029):** notice content is produced by notifications (`notifyCookOrderChange`); the app only displays push and deep-links to the order book.

## 6. Design decisions
| Decision | Options considered | Choice | Rationale |
|----------|--------------------|--------|-----------|
| Language handling | English only first; both from day one | English + one local language from first release | NFR-011, A-19, plan M1 exit criterion (OQ-19 must close by M1) |
| Tag entry | Free text; fixed tag lists from catalog | Fixed lists (`AllergenTag`, `DietTag`) with explicit confirmation | Matching is by tag (REQ-011); catalog rejects inconsistent tags |
| Dish id | Server-generated; client-generated | Client-generated `dsh_`+ULID | Safe retries on weak networks (catalog 2.3) |
| Offline | Offline-first; online-only | Online-only with cache read | No cook offline requirement; keeps the app small |
| Ready marking | Separate rider/kitchen pickup flow; cook marks ready | Cook marks ready in app | Stage time for REQ-038 comes from `orders.meal.ready` |
| Earnings view | Hide payouts (ops tells cooks); show | Read-only view | Cooks lost in pilot; N14 weekly payout; plan risk "show cooks their net payout clearly" |
| Onboarding | Self-registration; ops-led | Ops-led only (A-22); app has no sign-up | Requirement |

## 7. Cross-cutting concerns
- **Security/privacy (NFR-006):** secure token storage; the order book contains no customer PII by contract; bank account shown as last 4 digits only; no PII in logs.
- **Usability for the audience:** large text, high contrast, icon plus label, minimal typing (numeric steppers for capacity and price), voice/audio not in scope.
- **Performance:** cache-first screens; order book payload bounded (limit 100-200).
- **Observability:** platform Sentry/OpenTelemetry client config; `traceId` on error screens.
- **Feature flags:** none needed for release 1 in this module.

## 8. Risks and open questions
- Local language not chosen (OQ-19 / OQ-130); translations need review by native speakers.
- Cooks' digital comfort unknown; pilot feedback needed (OQ-132).
- Capacity numbers (about 133 meals per cook per day at launch, A-03) make steppers and the book list long; see OQ-03.
- See spec section 9.
