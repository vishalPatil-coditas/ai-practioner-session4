# Spec: catalog

- Module ID: MOD-catalog
- Status: Draft
- Covers: REQ-001, REQ-011, REQ-015, REQ-016, REQ-022, REQ-023, REQ-025, REQ-048, REQ-058, REQ-059

## 1. Summary
`catalog` holds what a customer can choose and what a cook declares: the cook profile with a geocoded kitchen location, dishes with allergen, diet, no-onion and no-garlic tags (REQ-048) and cook-set prices with effective dates (REQ-025, REQ-058), the weekly menu a cook publishes (REQ-022), declared meal capacity with weekday defaults and per-date overrides (REQ-023), nearby-cook search within `catalog.maxDeliveryMinutes` using Google Maps travel time with caching and a straight-line pre-filter (REQ-001), diet filtering and the dish safety check (REQ-011), the substitute-candidate query used by `orders`, and, in Release 2 (M7) behind flags, ratings, rating-based ordering and a new-cook boost (REQ-015, REQ-016, REQ-059). It owns the shared types `GeoPoint`, `Address`, `DietTag`, `AllergenTag`, `DietaryRestrictions`. It does not assign meals or check remaining capacity (orders), store customer restrictions (subscriptions) or compute commission or payouts (billing). It also supports REQ-024/NFR-003 (declared capacity source), REQ-010 and REQ-028 (types, safety check, substitutes).

Conventions: `Paise`, `Instant`, `BusinessDate`, `Id<'x'>`, error envelope, `@Roles`, `@Idempotent()`, `Page`, events, `ConfigService`, `FeatureFlags` are the platform contracts (modules/platform/spec.md sections 2.1 to 2.20). All HTTP is under `/api/v1`. ID prefixes used: `usr` (cook id, identity), `dsh` dish, `mnu` menu, and a new `rtg` (rating, to be added to the platform registry by pull request). Interfaces listed in the contracts catalogue keep their exact names and fields; additions are marked "(added)". Proposed values are "Proposed default, to confirm".

## 2. Public interface

### 2.1 Shared types and error catalogue (`@dabba/contracts/catalog`)
- Type: other - Contract (owned by catalog, importable by every module and app)
- Purpose: one definition of location, tag and restriction types.
- Types:
```ts
type GeoPoint = { lat: number; lng: number };            // lat -90..90, lng -180..180
type Address = { line1: string; line2?: string; landmark?: string; area: string; city: string; pincode: string; geo?: GeoPoint };
type DietTag = 'veg' | 'non_veg' | 'jain' | 'egg';       // proposed set, OQ-62
type AllergenTag = 'peanut' | 'tree_nut' | 'gluten' | 'dairy' | 'egg' | 'soy' | 'fish' | 'shellfish' | 'sesame'; // proposed set, OQ-62
type DietaryRestrictions = { allergens: AllergenTag[]; diet?: DietTag; noOnion?: boolean; noGarlic?: boolean };
type Dish = { dishId: Id<'dsh'>; name: string; pricePaise: Paise; allergenTags: AllergenTag[]; dietTags: DietTag[];
              noOnion: boolean; noGarlic: boolean; description?: string; archived?: boolean };
```
- Field limits: `line1` 1-120 chars, `line2` max 120, `landmark` max 80, `area` 1-60, `city` 1-60, `pincode` `^[1-9][0-9]{5}$`; `lat`, `lng` with at most 6 decimals. `Dish.noOnion = true` means the cook declares the dish contains no onion; same for `noGarlic`.
- Error codes (declared with `defineErrors('CAT', ...)`; status, retryable): `CAT_COOK_NOT_FOUND` 404 no; `CAT_COOK_INACTIVE` 422 no; `CAT_DISH_NOT_FOUND` 404 no; `CAT_MENU_NOT_FOUND` 404 no; `CAT_INVALID_WEEK_START` 422 no; `CAT_WEEK_OUT_OF_RANGE` 422 no; `CAT_MENU_DATE_NOT_WORKING_DAY` 422 no; `CAT_MENU_TOO_MANY_DISHES` 422 no; `CAT_MENU_INCOMPLETE` 422 no; `CAT_MENU_DAY_LOCKED` 422 no; `CAT_MENU_UNPUBLISH_NOT_ALLOWED` 422 no; `CAT_DISH_ARCHIVED` 422 no; `CAT_DISH_IN_USE` 422 no; `CAT_TAGS_INCONSISTENT` 422 no; `CAT_PRICE_OUT_OF_RANGE` 422 no; `CAT_PRICE_EFFECTIVE_DATE_INVALID` 422 no; `CAT_CAPACITY_OUT_OF_RANGE` 422 no; `CAT_CAPACITY_DATE_INVALID` 422 no; `CAT_GEOCODE_FAILED` 422 no; `CAT_GEOCODE_LOW_CONFIDENCE` 422 no; `CAT_MAPS_UNAVAILABLE` 503 yes; `CAT_ADDRESS_ID_UNSUPPORTED` 400 no; `CAT_RATING_NOT_ELIGIBLE` 404 no; `CAT_RATING_WINDOW_CLOSED` 422 no; `CAT_RATING_ALREADY_SUBMITTED` 409 no. Platform codes also used: `PLT_VALIDATION_FAILED`, `PLT_PRECONDITION_REQUIRED` (428), `PLT_PRECONDITION_FAILED` (412), `PLT_FEATURE_DISABLED`, `PLT_FORBIDDEN`.
- Covers: REQ-011, REQ-048 (types); supports REQ-010.

### 2.2 GET /catalog/cook/profile
- Type: HTTP, `@Roles('cook')`
- Purpose: the cook sees their own profile and why they are or are not listed.
- Inputs: none (cook id = `Principal.userId`).
- Outputs: 200 `{ cookId, displayName, areaServed, status: 'active'|'inactive', inactiveReason?: 'location_pending'|'location_failed'|'suspended'|'user_deactivated', geocodeStatus: 'pending'|'ok'|'failed'|'manual', kitchenAddress: Address|null, rating?: { average: number, count: number } }` (`rating` only with `flag.release2.ratings`, and only when count >= `catalog.ratings.minCountToShow`).
- Errors: no profile yet (identity has not approved, or the approval event is not yet processed) -> 404 `CAT_COOK_NOT_FOUND`.
- Idempotency / side effects: read-only.
- Covers: REQ-022, REQ-023 (precondition view); supports REQ-057.

### 2.3 PUT /catalog/cook/dishes/{dishId}
- Type: HTTP, `@Roles('cook')`, naturally idempotent (no `Idempotency-Key`)
- Purpose: create or update a dish with tags and price. `dishId` is client-generated (`dsh_` + ULID) so a retry cannot create twice.
- Inputs: path `dishId`; header `If-Match: "<version>"` required when the dish exists; body (all required unless marked optional):
```json
{ "name": "Dal rice thali", "description": "optional, max 300",
  "pricePaise": 9000, "priceEffectiveFrom": "2026-12-21 (optional BusinessDate)",
  "allergenTags": [], "dietTags": ["veg"], "noOnion": false, "noGarlic": false }
```
  `allergenTags` and `dietTags` must be present even when empty or minimal, so "no allergens" is an explicit statement by the cook (A-09).
- Outputs: 200 (updated) or 201 (created) `{ dishId, name, description?, allergenTags, dietTags, noOnion, noGarlic, currentPricePaise, upcomingPrices: [{ effectiveFrom, pricePaise }], archived: false, version }` with `ETag: "<version>"`.
- Errors: 400 `PLT_VALIDATION_FAILED` (missing field, unknown field, name or description length, duplicate or unknown tag); 404 `CAT_DISH_NOT_FOUND` when `dishId` exists but belongs to another cook; 404 `CAT_COOK_NOT_FOUND`; 422 `CAT_COOK_INACTIVE`; 422 `CAT_TAGS_INCONSISTENT`; 422 `CAT_PRICE_OUT_OF_RANGE`; 422 `CAT_PRICE_EFFECTIVE_DATE_INVALID`; 422 `CAT_DISH_ARCHIVED` (updating an archived dish); 428 `PLT_PRECONDITION_REQUIRED`; 412 `PLT_PRECONDITION_FAILED`.
- Preconditions / postconditions: rules BR-9 to BR-13 (tags), BR-21 to BR-28 (price). A tag change takes effect for every later evaluation immediately.
- Idempotency / side effects: a request that changes nothing returns 200 with the same `version`, no audit row, no event. Otherwise one transaction: update dish, insert/replace price row if the price changed, audit entries (`catalog.dish.created|updated|tags_changed|price_set`), events `catalog.dish.updated` (tags or name changed) and `catalog.dish.price_changed` (price row added or replaced).
- Covers: REQ-048, REQ-025, REQ-058, REQ-011.

### 2.4 GET /catalog/cook/dishes and GET /catalog/cook/dishes/{dishId}
- Type: HTTP, `@Roles('cook')`
- Purpose: the cook's dish library for the menu editor.
- Inputs: list: `includeArchived` boolean (default false). Plain bounded list (at most 200 dishes per cook; platform 2.8).
- Outputs: 200 `{ items: DishResponse[] }` or one `DishResponse` (shape of 2.3) with `ETag`. Ordered by `name`, then `dishId`.
- Errors: other cook's or unknown dish -> 404 `CAT_DISH_NOT_FOUND`.
- Idempotency / side effects: read-only.
- Covers: REQ-048, REQ-025.

### 2.5 DELETE /catalog/cook/dishes/{dishId}
- Type: HTTP, `@Roles('cook')`
- Purpose: archive a dish (soft delete; history and old orders keep resolving it).
- Inputs: path `dishId`.
- Outputs: 204. Repeating the call on an archived dish is 204.
- Errors: 404 `CAT_DISH_NOT_FOUND`; 422 `CAT_DISH_IN_USE` with `params.dates` when the dish is in a menu day that is still modifiable (BR-33).
- Idempotency / side effects: sets `archived_at`; audit `catalog.dish.archived`; event `catalog.dish.updated` with `changedFields: ['archived']`.
- Covers: REQ-048, REQ-022.

### 2.6 PUT /catalog/cook/menu/{weekStart}
- Type: HTTP, `@Roles('cook')`, naturally idempotent
- Purpose: save or publish the cook's menu for one week (REQ-022). A "week" is the ISO week Monday to Sunday keyed by its Monday `weekStart`; menu days are the working days of that week (Mon-Fri not holiday, platform `BusinessCalendar`).
- Inputs: path `weekStart` (BusinessDate, must be a Monday); header `If-Match: "<version>"` required when a menu already exists for that week; body:
```json
{ "days": [ { "date": "2026-12-21", "dishIds": ["dsh_...", "dsh_..."] } ], "publish": true }
```
  `days` is the complete state: a working day not listed has no dishes. `dishIds` order is the cook's preference order (position 1 first).
- Outputs: 200 (201 when first created) `MenuResponse`:
```json
{ "menuId": "mnu_...", "weekStart": "2026-12-21", "status": "published", "version": 3,
  "publishDeadline": "2026-12-18T12:30:00.000Z",
  "days": [ { "date": "2026-12-21", "locked": false, "dishes": [ DishView ] } ],
  "missingDates": [] }
```
  with `ETag: "<version>"`. `DishView` = `Dish` fields with `pricePaise` effective on that date.
- Errors: 422 `CAT_INVALID_WEEK_START`; 422 `CAT_WEEK_OUT_OF_RANGE`; 422 `CAT_MENU_DATE_NOT_WORKING_DAY` (`details[].field` = `/days/n/date`); 422 `CAT_MENU_TOO_MANY_DISHES`; 404 `CAT_DISH_NOT_FOUND` (dish of another cook or unknown); 422 `CAT_DISH_ARCHIVED`; 422 `CAT_MENU_INCOMPLETE` (publish, `params.missingDates`); 422 `CAT_MENU_DAY_LOCKED` (`params.date`); 422 `CAT_MENU_UNPUBLISH_NOT_ALLOWED`; 422 `CAT_COOK_INACTIVE`; 428/412 for `If-Match`.
- Preconditions / postconditions: BR-29 to BR-39. When `publish` is true and the save succeeds the menu is `published` and visible to customers and other modules.
- Idempotency / side effects: identical content returns 200, same `version`, no event. Otherwise `version` increases by 1; audit `catalog.menu.published` or `catalog.menu.updated`; for `publish: true` event `catalog.menu.published` (2.29).
- Covers: REQ-022, REQ-048 (dish tags shown), REQ-058 (price on dishes).

### 2.7 GET /catalog/cook/menu/{weekStart}
- Type: HTTP, `@Roles('cook')`
- Purpose: cook-app loads the menu editor (draft or published).
- Inputs: path `weekStart`.
- Outputs: 200 `MenuResponse` (2.6) with `ETag`; when no menu exists for the week: 200 `{ menuId: null, weekStart, status: 'none', version: 0, publishDeadline, days: [], missingDates: [<modifiable working days>] }`.
- Errors: 422 `CAT_INVALID_WEEK_START`. Weeks outside the range of BR-30 are allowed for reading.
- Idempotency / side effects: read-only.
- Covers: REQ-022.

### 2.8 PUT /catalog/cook/capacity
- Type: HTTP, `@Roles('cook')`, naturally idempotent
- Purpose: set the default meals per weekday (REQ-023).
- Inputs: body `{ "weekdays": [ { "weekday": 1, "capacity": 40 }, ... ] }`: 1 to 5 entries, `weekday` 1 (Monday) to 5 (Friday) (the working weekdays in `schedule.workingWeekdays`), no duplicate weekdays, `capacity` integer 0 to `catalog.maxDailyCapacity`. Weekdays not listed keep their value.
- Outputs: 200 `{ weekdayDefaults: [ { weekday, capacity, effectiveFrom, origin: 'cook'|'platform_default'|'none' } ], decreased: boolean, effectiveFrom: BusinessDate }` (one `effectiveFrom` per weekday in `weekdayDefaults`; the top-level `effectiveFrom` is the earliest).
- Errors: 400 `PLT_VALIDATION_FAILED`; 422 `CAT_CAPACITY_OUT_OF_RANGE`; 422 `CAT_COOK_INACTIVE`.
- Preconditions / postconditions: BR-43 to BR-52. A weekday never declared before takes effect today (IST); a changed weekday takes effect tomorrow, so today's and past capacity are not rewritten. A decrease is accepted even if meals are already assigned: the response says `decreased: true`; orders compares and flags (it owns assignment).
- Idempotency / side effects: unchanged weekdays create no row and no event. Otherwise rows inserted, audit `catalog.capacity.default_set`, event `catalog.capacity.changed` (2.32).
- Covers: REQ-023; supports REQ-024.

### 2.9 PUT /catalog/cook/capacity/{date} and DELETE /catalog/cook/capacity/{date}
- Type: HTTP, `@Roles('cook')`
- Purpose: override the declared capacity of one date (illness, a festival day with fewer meals) or remove that override.
- Inputs: path `date` (BusinessDate); PUT body `{ "capacity": 25 }` (integer 0 to `catalog.maxDailyCapacity`).
- Outputs: 200 `{ date, capacity, source: 'override', previousCapacity, decreased }` (PUT); 204 (DELETE; the effective capacity reverts to the default).
- Errors: 422 `CAT_CAPACITY_DATE_INVALID` (before today IST, not a working day, or beyond `catalog.capacityMaxDaysAhead` days from today); 422 `CAT_CAPACITY_OUT_OF_RANGE`; 422 `CAT_COOK_INACTIVE`; DELETE without an override -> 204.
- Preconditions / postconditions: no cut-off applies: a cook may lower capacity on the day itself (BR-48); orders flags any excess. This endpoint is not the "cannot cook" report (orders `POST /orders/cook/unavailable`); capacity 0 only declares zero meals.
- Idempotency / side effects: same value as the current effective capacity -> 200, no row change, no event. Otherwise audit `catalog.capacity.overridden` or `catalog.capacity.override_removed`, event `catalog.capacity.changed`.
- Covers: REQ-023; supports REQ-024, NFR-003.

### 2.10 GET /catalog/cook/capacity
- Type: HTTP, `@Roles('cook')`
- Purpose: cook-app shows defaults and the next days.
- Inputs: `from`, `to` BusinessDate (default today to today+27; range at most 62 days).
- Outputs: 200 `{ weekdayDefaults: [...] as in 2.8, days: [ { date, capacity, source: 'override'|'weekday_default'|'none' } ] }` listing working days only.
- Errors: 400 `PLT_VALIDATION_FAILED` (range).
- Idempotency / side effects: read-only.
- Covers: REQ-023.

### 2.11 GET /catalog/cooks (nearby search)
- Type: HTTP, `@Roles('customer')`
- Purpose: find cooks whose kitchen is within `catalog.maxDeliveryMinutes` of the customer, optionally diet-safe (REQ-001, REQ-011); Release 2 adds rating order and new-cook boost (REQ-016, REQ-059).
- Inputs (query): `lat`, `lng` (required; decimal degrees); `addressId` (reserved, not supported in Release 1: any value -> 400 `CAT_ADDRESS_ID_UNSUPPORTED`, OQ-65); `allergens` (comma list of `AllergenTag`), `diet` (`DietTag`), `noOnion`, `noGarlic` (boolean); `match` = `all` (default) or `any`.
- Outputs: 200 plain list (at most `catalog.search.maxResults` = 50; platform 2.8 bounded list):
```json
{ "items": [ { "cookId": "usr_...", "displayName": "Sunita Auntie", "areaServed": "Baner",
   "travelMinutes": 18, "travelMinutesSource": "maps",
   "menu": { "weekStart": "2026-12-21", "source": "published", "datesEvaluated": 4, "datesWithMenu": 4, "datesWithSafeDish": 4 },
   "isNew": false, "rating": { "average": 4.4, "count": 20 } } ],
  "searchedAt": "2026-12-17T10:00:00.000Z" }
```
  `travelMinutesSource` is `cache`, `maps` or `estimate`. `isNew` and `rating` are present only with their flags on (`rating` is null below `catalog.ratings.minCountToShow` ratings). `menu.datesWithSafeDish` is present only when a dietary filter is given. No address, street, coordinates or exact distance is returned.
- Errors: 400 `PLT_VALIDATION_FAILED` (missing/out-of-range `lat`/`lng`, unknown tag); 400 `CAT_ADDRESS_ID_UNSUPPORTED`.
- Preconditions / postconditions: BR-53 to BR-61, BR-78 to BR-81. Empty list when nothing qualifies (200). Customer coordinates are used for the request only: not stored, not logged.
- Idempotency / side effects: read-only apart from cache rows (travel time cache keyed by rounded coordinates, no user ID).
- Covers: REQ-001, REQ-011, REQ-016, REQ-059.

### 2.12 GET /catalog/cooks/{cookId}
- Type: HTTP, `@Roles('customer')`
- Purpose: cook detail with this week's menu.
- Inputs: path `cookId`; query optional `lat`, `lng` (adds travel time) and the same dietary params as 2.11 (marks each dish).
- Outputs: 200
```json
{ "cookId": "usr_...", "displayName": "...", "areaServed": "Baner", "travelMinutes": 18, "travelMinutesSource": "maps",
  "isNew": false, "rating": null,
  "menus": { "thisWeek": MenuView, "nextWeek": MenuView },
  "withinDeliveryRange": true }
```
  `MenuView` = `{ weekStart, source: 'published'|'carried_forward', days: [ { date, dishes: [ { dishId, name, description?, pricePaise, allergenTags, dietTags, noOnion, noGarlic, safe?, conflicts? } ] } ] }` or `null`. `thisWeek` is the ISO week of today (IST) when today is Monday-Friday, otherwise the next week. `nextWeek` is the following week and is non-null only if the cook has actually published it (never carried forward). `withinDeliveryRange` only when `lat`/`lng` given. `safe`/`conflicts` only when a dietary filter is given. Prices are the cook's price effective on each date (REQ-058). Draft menus are never returned.
- Errors: 404 `CAT_COOK_NOT_FOUND` (unknown or inactive cook); 400 `PLT_VALIDATION_FAILED`.
- Idempotency / side effects: read-only.
- Covers: REQ-022 (customer sees the published menu), REQ-011, REQ-058, REQ-001.

### 2.13 POST /catalog/geocode (added)
- Type: HTTP, `@Roles('customer','cook','ops')`
- Purpose: turn a typed address into coordinates so a customer can search without GPS (REQ-001).
- Inputs: body `{ "address": Address }` (without `geo`).
- Outputs: 200 `{ "geo": GeoPoint, "precision": "rooftop"|"range_interpolated"|"geometric_center"|"approximate", "partialMatch": boolean }`. The address text is not stored; only its hash and the result are cached for `catalog.maps.geocodeCacheTtlDays`.
- Errors: 422 `CAT_GEOCODE_FAILED` (no result); 503 `CAT_MAPS_UNAVAILABLE`; 400 `PLT_VALIDATION_FAILED`.
- Idempotency / side effects: no business state; not `@Idempotent()` (does not create a resource). Subject to the platform rate limit.
- Covers: REQ-001.

### 2.14 POST /catalog/ratings (Release 2)
- Type: HTTP, `@Roles('customer')`, `@RequiresFlag('release2.ratings')`, `@Idempotent()`
- Purpose: rate the cook of a delivered meal 1 to 5 (REQ-015). Proposed default for how ratings are collected (OQ-11, OQ-67), to confirm.
- Inputs: body `{ "mealId": "mel_...", "stars": 4 }` (integer 1 to 5; no free text).
- Outputs: 201 `{ ratingId, mealId, cookId, stars, createdAt }`.
- Errors: 404 `CAT_RATING_NOT_ELIGIBLE` (meal unknown, not delivered, or not the caller's); 422 `CAT_RATING_WINDOW_CLOSED`; 409 `CAT_RATING_ALREADY_SUBMITTED`; 400 `PLT_VALIDATION_FAILED`; 404 `PLT_FEATURE_DISABLED` when the flag is off.
- Preconditions / postconditions: BR-75 to BR-77. A rating is final (no edit or delete by the customer).
- Idempotency / side effects: insert rating, set `rateable_meal.rated_at`, update `cook_rating_summary`, audit `catalog.rating.submitted`, in one transaction.
- Covers: REQ-015, REQ-059.

### 2.15 GET /catalog/ratings/rateable (Release 2)
- Type: HTTP, `@Roles('customer')`, `@RequiresFlag('release2.ratings')`
- Purpose: customer-app lists meals it may still rate.
- Inputs: none.
- Outputs: 200 `{ items: [ { mealId, cookId, cookDisplayName, mealDate, rateUntil: Instant } ] }` newest first, at most 20.
- Errors: 404 `PLT_FEATURE_DISABLED`.
- Idempotency / side effects: read-only.
- Covers: REQ-015.

### 2.16 PUT /catalog/ops/cooks/{cookId}/location
- Type: HTTP, `@Roles('ops')`, naturally idempotent
- Purpose: set or correct a cook's kitchen address and coordinates, geocoding it (or accepting an ops-placed pin).
- Inputs: body `{ "address": Address (without geo), "geo": GeoPoint (optional manual pin), "areaServed": "optional, 1-60", "reason": "string 5..300" }`.
- Outputs: 200 `{ cookId, status, inactiveReason?, geocodeStatus: 'ok'|'manual', geocodePrecision?, kitchenAddress: Address (with geo) }`.
- Errors: 404 `CAT_COOK_NOT_FOUND`; 422 `CAT_GEOCODE_FAILED`; 422 `CAT_GEOCODE_LOW_CONFIDENCE` (precision below `range_interpolated` or partial match, and no `geo` supplied; `params.precision`); 503 `CAT_MAPS_UNAVAILABLE`; 400 `PLT_VALIDATION_FAILED`.
- Preconditions / postconditions: BR-3 to BR-6. The Maps call happens before the transaction opens.
- Idempotency / side effects: audit `catalog.cook.location_set` (before/after address, reason); event `catalog.cook.location_updated`; may activate the cook (event `catalog.cook.activated`).
- Covers: REQ-001 (location data for search), REQ-057 (kitchen check data completes onboarding).

### 2.17 GET /catalog/ops/cooks and GET /catalog/ops/cooks/{cookId}
- Type: HTTP, `@Roles('ops')`
- Purpose: ops sees every cook's listing status, location status and menu publication status for a week (REQ-022 operation; REQ-023 configured or not), and one cook's full profile.
- Inputs: list: `weekStart` (default: Monday of the next week if today is Friday-Sunday, otherwise this week), `status` filter optional. Plain bounded list (at most 100 cooks).
- Outputs: list 200 `{ items: [ { cookId, displayName, status, inactiveReason?, geocodeStatus, areaServed, menu: { weekStart, status: 'none'|'draft'|'published', publishDeadline: Instant, overdue: boolean }, capacityConfigured: boolean } ] }`; detail 200 as 2.2 plus `kitchenAddress` with `geo`, `firstActivatedAt`, `ratingSummary?`.
- Errors: 404 `CAT_COOK_NOT_FOUND`; 422 `CAT_INVALID_WEEK_START`.
- Preconditions / postconditions: `overdue` = menu not `published` and `now > publishDeadline` (BR-39). `capacityConfigured` = the cook has at least one weekday default row.
- Idempotency / side effects: read-only.
- Covers: REQ-022, REQ-023, REQ-057 (operations support).

### 2.18 GET /catalog/ops/cooks/{cookId}/ratings (Release 2)
- Type: HTTP, `@Roles('ops')`, `@RequiresFlag('release2.ratings')`
- Purpose: ops reviews a cook's ratings.
- Inputs: platform `limit`, `cursor`.
- Outputs: 200 `Page<{ ratingId, stars, mealDate, createdAt }>` newest first, plus `summary: { count, average }` on the first page. No customer identity.
- Errors: 404 `CAT_COOK_NOT_FOUND`; 404 `PLT_FEATURE_DISABLED`.
- Idempotency / side effects: read-only.
- Covers: REQ-015, REQ-059.

### Function conventions (2.20 to 2.28)
- Type: function (`CatalogService`, exported from `modules/catalog/index.ts`; the only code other modules may import). Functions are in-process, async, and may be called inside the caller's `UnitOfWork` (they open no transaction of their own and make no write). Errors are `AppError` with the `CAT_*` code. Callers must not cache results across a change event they consume.

### 2.20 `CatalogService.getCookProfile(cookId)`
- Type: function (contracts catalogue)
- Purpose: cook facts for subscriptions (does this cook exist and is it active) and delivery (where is the kitchen).
- Inputs: `cookId: string`.
- Outputs: `{ cookId, displayName, kitchenAddress: Address, status: 'active'|'inactive', areaServed }`. `kitchenAddress.geo` is set whenever `geocodeStatus` is `ok` or `manual`. (CONTRACT-CHANGE: `kitchenAddress` may be `null` while `status = inactive` and `inactiveReason = location_pending`, OQ-60.) Inactive cooks are still returned (delivery needs their kitchen for meals already scheduled).
- Errors: `CAT_COOK_NOT_FOUND`.
- Preconditions / postconditions: read-only; the result reflects committed state at call time.
- Idempotency / side effects: none.
- Covers: REQ-001; supports REQ-002, REQ-055.

### 2.21 `CatalogService.getMenuForDate(cookId, date)`
- Type: function (contracts catalogue)
- Purpose: the dishes a cook offers on a delivery date, with the price effective on that date.
- Inputs: `cookId: string`, `date: BusinessDate`.
- Outputs: `{ dishes: Dish[], source?: 'published'|'carried_forward'|'none', menuVersion?: number }` ordered by position. `Dish.pricePaise` is the price effective on `date` (BR-24). Added optional fields: `source`, `menuVersion`. Archived dishes that are in a published menu for `date` are returned with `archived: true`. A non-working day, a past date without menu, or a day without dishes returns `{ dishes: [], source: 'none' }` (no error).
- Errors: `CAT_COOK_NOT_FOUND`.
- Preconditions / postconditions: resolution order in BR-40; `catalog.menuFallback = none` disables carry-forward. Draft menus are never used.
- Idempotency / side effects: none.
- Covers: REQ-022, REQ-058; supports REQ-002, REQ-011.

### 2.22 `CatalogService.getDish(dishId, asOf?)`
- Type: function (contracts catalogue; optional second argument added)
- Purpose: one dish with its tags and price.
- Inputs: `dishId: string`, `asOf?: BusinessDate` (default today IST).
- Outputs: `Dish & { cookId: string }`; `pricePaise` is the price effective on `asOf` (earliest price if `asOf` precedes all rows). Archived dishes are returned with `archived: true`.
- Errors: `CAT_DISH_NOT_FOUND`.
- Idempotency / side effects: none.
- Covers: REQ-025, REQ-048, REQ-058; supports REQ-011.

### 2.23 `CatalogService.getDeclaredCapacity(cookId, date)`
- Type: function (contracts catalogue)
- Purpose: declared meals for a cook on a date; orders enforces assignment against it (REQ-024).
- Inputs: `cookId: string`, `date: BusinessDate`.
- Outputs: `{ capacity: number, source: 'override'|'weekday_default'|'none', origin?: 'cook'|'platform_default' }`. `source: 'none'` returns `capacity: 0`. A Saturday, Sunday or holiday returns `{ capacity: 0, source: 'none' }`. `origin` (added) distinguishes the cook's own default from `catalog.defaultWeekdayCapacity`.
- Errors: `CAT_COOK_NOT_FOUND`.
- Preconditions / postconditions: resolution order in BR-43; deterministic for a given date and committed state; callable inside the caller's transaction so orders reads it consistently with its row lock.
- Idempotency / side effects: none.
- Covers: REQ-023; supports REQ-024, NFR-003.

### 2.24 `CatalogService.isDishSafeFor(dish, restrictions)`
- Type: function (contracts catalogue)
- Purpose: decide whether a dish is allowed for a customer (REQ-011).
- Inputs: `dish: string | Dish` (a `dishId`, or a `Dish`/tags object already in hand), `restrictions: DietaryRestrictions`.
- Outputs: `{ safe: boolean, conflicts: string[] }`. Conflict codes: `allergen:<tag>`, `diet:<restrictionDiet>`, `no_onion`, `no_garlic`, `unknown_allergen:<tag>`. `safe` is true iff `conflicts` is empty.
- Errors: `CAT_DISH_NOT_FOUND` when a `dishId` is unknown.
- Preconditions / postconditions: pure matching BR-14 to BR-20; with a `dishId` the dish is read at call time, archived dishes included. No I/O when a `Dish` object is passed.
- Idempotency / side effects: none.
- Covers: REQ-011, REQ-048.

### 2.25 `CatalogService.findSubstituteCandidates(input)` and `findSubstituteCandidatesBatch(items, opts)` (batch added)
- Type: function
- Purpose: nearest other cooks that could cook a substitute meal (REQ-028 via orders, REQ-011).
- Inputs: `{ customerGeo: GeoPoint, date: BusinessDate, restrictions: DietaryRestrictions, excludeCookIds: string[], limit: number }` (`limit` 1 to `catalog.substitute.maxLimit` = 50). Batch (added): `items: Array<{ ref: string, customerGeo, restrictions }>` (at most 200), `opts: { date, excludeCookIds, limit }`.
- Outputs: `Array<{ cookId, travelMinutes: number, dishId, pricePaise: Paise }>` ordered nearest first; added optional `travelMinutesSource`, `menuSource`. Batch returns `Record<ref, same array>`.
- Errors: `CAT_MAPS_UNAVAILABLE` only when `catalog.maps.fallbackEstimate` is false and Maps is down; `PLT_VALIDATION_FAILED` for `limit` or coordinates out of range.
- Preconditions / postconditions: BR-65 to BR-69. Remaining capacity is not checked; orders checks it under its own lock.
- Idempotency / side effects: none except travel-time cache rows.
- Covers: REQ-011, REQ-023 (declared capacity excludes zero-capacity cooks); supports REQ-028, REQ-024.

### 2.26 `CatalogService.getTravelMinutes(from, to)` and `getTravelMinutesDetailed(from, to)` (detailed added)
- Type: function
- Purpose: Google Maps travel time wrapper for catalog, orders and delivery, cached.
- Inputs: `from: GeoPoint`, `to: GeoPoint`.
- Outputs: `number` whole minutes = `ceil(seconds / 60)`; detailed returns `{ minutes: number, source: 'cache'|'maps'|'estimate' }`.
- Errors: `CAT_MAPS_UNAVAILABLE` only when the estimate fallback is disabled and Maps is down; an unroutable pair: detailed form returns `{ minutes: null, source }`, plain form throws `PLT_VALIDATION_FAILED` with detail code `no_route` (BR-64).
- Preconditions / postconditions: BR-58 to BR-61.
- Idempotency / side effects: cache rows only.
- Covers: REQ-001; supports REQ-055, REQ-028.

### 2.27 `CatalogService.geocode(address)`
- Type: function (contracts catalogue)
- Purpose: coordinates for an address.
- Inputs: `address: Address`.
- Outputs: `GeoPoint`; the detailed form `geocodeDetailed(address)` (added) returns `{ geo, precision, partialMatch }`.
- Errors: `CAT_GEOCODE_FAILED`, `CAT_MAPS_UNAVAILABLE`.
- Preconditions / postconditions: BR-62.
- Idempotency / side effects: geocode cache row.
- Covers: REQ-001.

### 2.28 `CatalogService.isWithinDeliveryRange(cookId, customerGeo)` (added)
- Type: function
- Purpose: let subscriptions refuse a subscription to a cook outside the delivery-time limit (REQ-001); whether subscriptions must enforce it is OQ-65.
- Inputs: `cookId: string`, `customerGeo: GeoPoint`.
- Outputs: `{ within: boolean, travelMinutes: number, source: 'cache'|'maps'|'estimate' }`.
- Errors: `CAT_COOK_NOT_FOUND`; inactive cook -> `within: false`.
- Preconditions / postconditions: same inclusion rule as search (BR-54).
- Idempotency / side effects: cache rows only.
- Covers: REQ-001.

### 2.29 Event `catalog.menu.published`
- Type: event, aggregate `menu` / `mnu_` id, `schemaVersion` 1 (contracts catalogue)
- Payload: `{ cookId: string, menuId: string, weekStart: BusinessDate, version: number, changedDates: BusinessDate[] }`.
- Published when: a menu is saved with `publish: true` and its content changed (first publication: every date with dishes). Same transaction as the save. Not published for drafts or no-op saves.
- Consumers (expected): subscriptions, orders (refresh a day's dish); none required by the catalogue.
- Covers: REQ-022.

### 2.30 Event `catalog.dish.price_changed`
- Type: event, aggregate `dish` / `dsh_` id, `schemaVersion` 1 (contracts catalogue)
- Payload: `{ dishId, cookId, previousPricePaise: Paise|null, newPricePaise: Paise, effectiveFrom: BusinessDate, recordedAt: Instant }`. `previousPricePaise` is the price effective on `effectiveFrom - 1 day`, `null` for a dish's first price.
- Published when: a price row is inserted or a future row is replaced, at write time (not at the effective date). The effect on prepaid subscribers is OQ-11: catalog only records the effective date and emits this event; subscriptions decides.
- Covers: REQ-025, REQ-058.

### 2.31 Event `catalog.dish.updated` (added)
- Type: event, aggregate `dish`, `schemaVersion` 1
- Payload: `{ dishId, cookId, changedFields: Array<'name'|'description'|'allergenTags'|'dietTags'|'noOnion'|'noGarlic'|'archived'> }` (no tag values; consumers call `getDish`).
- Purpose: tell subscriptions and orders to re-check assignments after a tag change (REQ-011). No consumer is required by the catalogue (OQ-62).
- Covers: REQ-011, REQ-048.

### 2.32 Event `catalog.capacity.changed`
- Type: event, aggregate `cook_capacity` / `cookId`, `schemaVersion` 1 (contracts catalogue)
- Payload: `{ cookId, scope: 'date'|'weekday_default', weekday?: number, changes: Array<{ date: BusinessDate, previousCapacity: number, newCapacity: number }>, decrease: boolean, changedAt: Instant }`. `changes` lists every affected working date from the effective date through `catalog.capacityEventHorizonDays` days ahead whose effective capacity actually changed (for a weekday default, dates with an override are excluded). `decrease` = any `newCapacity < previousCapacity`.
- Published when: any default or override changes the effective capacity of at least one date. Orders consumes it (per the catalogue) and flags assigned meals above the new capacity.
- Covers: REQ-023; supports REQ-024.

### 2.33 Events `catalog.cook.activated`, `catalog.cook.deactivated`, `catalog.cook.location_updated` (location_updated added)
- Type: event, aggregate `cook` / `cookId`, `schemaVersion` 1
- Payloads: `activated { cookId }`; `deactivated { cookId, reason: 'suspended'|'user_deactivated'|'location_failed' }`; `location_updated { cookId, geocodeStatus }` (no address or coordinates; consumers call `getCookProfile`).
- Published when: status changes between `inactive` and `active` (once per transition, BR-72) or the location changes. Orders consumes `catalog.cook.deactivated`.
- Covers: REQ-001, REQ-057 (supports).

### 2.34 Consumed event: `identity.cook.approved`, `identity.cook.suspended`, `identity.user.deactivated`
- Type: event consumer, consumer id `catalog.cook_lifecycle`
- Purpose: keep the cook profile and status in line with identity.
- Inputs: the event's `aggregateId` as the user/cook id; no other payload field is read. The handler then reads the truth with `IdentityService.getCook(cookId)` and `getUser(cookId)` (per contracts catalogue).
- Behaviour: BR-1, BR-2, BR-4, BR-5, BR-73. Failure of `IdentityService` calls -> handler throws, platform retries (platform 2.14).
- Covers: REQ-057 (supports), REQ-001.

### 2.35 Consumed event: `delivery.meal.delivered` (Release 2)
- Type: event consumer, consumer id `catalog.rateable_meals`, active only when `flag.release2.ratings` is on
- Inputs (required payload fields, CONTRACT-CHANGE request OQ-67): `{ mealId, cookId, customerId, date: BusinessDate, deliveredAt: Instant }`. A payload missing any field -> `PermanentError` (dead letter, visible to ops).
- Behaviour: BR-75.
- Covers: REQ-015.

### 2.36 Internal jobs
- `catalog.geocode_cook` (JobQueue worker, payload `{ cookId }`, max attempts 5, backoff platform default): geocodes the kitchen (flow A). Idempotent: if the profile is already `ok` or `manual` it exits.
- `catalog.cache_purge` (JobRunner, cron `0 3 * * *` IST): deletes expired `travel_time_cache` and `geocode_cache` rows; R2: deletes `rateable_meal` rows 7 days past `expires_at`. Idempotent. Registered with platform retention (2.24).
- Covers: REQ-001, NFR-006 (retention).

## 3. Behaviour rules
Numbered, testable. Values in `code` are exact. Dates assume IST, platform defaults for the calendar (`schedule.cutOffHours` 6, window end 12:30). Example date: Thursday 2026-12-17.

Cook profile and location
- BR-1: On `identity.cook.approved` the handler creates the profile only if `IdentityService.getCook(cookId).registrationStatus = 'approved'` at handling time; otherwise it does nothing. Handling the same event twice creates one profile.
- BR-2: A new profile starts `status = inactive`, `inactive_reason = location_pending`, `geocode_status = pending` and a `catalog.geocode_cook` job is enqueued in the same transaction; no Maps call happens inside the transaction.
- BR-3: The kitchen geocode is accepted automatically only if Google precision is `ROOFTOP` or `RANGE_INTERPOLATED` and `partial_match` is false; then `geocode_status = ok`. Otherwise `CAT_GEOCODE_LOW_CONFIDENCE` (ops path) or, in the job after 5 failed attempts, `geocode_status = failed` and `inactive_reason = location_failed`.
- BR-4: A cook is `active` if and only if identity says `approved` and `geocode_status` is `ok` or `manual`. Becoming active sets `first_activated_at` once (never changed afterwards), writes audit `catalog.cook.activated` and publishes `catalog.cook.activated`.
- BR-5: On `identity.cook.suspended` or `identity.user.deactivated` the cook becomes `inactive` with reason `suspended` or `user_deactivated` and `catalog.cook.deactivated` is published; cook write endpoints then return 422 `CAT_COOK_INACTIVE`. Cooks inactive for `location_pending` or `location_failed` may still use cook endpoints (they prepare the first menu while onboarding, A-22).
- BR-6: `PUT /catalog/ops/cooks/{cookId}/location` without `geo` geocodes the address; with `geo` it stores that pin as `geocode_status = manual` and skips the precision check. `pincode` must match `^[1-9][0-9]{5}$`. Every change writes an audit row with before and after and the `reason`, and publishes `catalog.cook.location_updated`.
- BR-7: No customer-facing response (2.11, 2.12, 2.13 aside from the customer's own geocode result) contains `line1`, `line2`, `landmark`, `pincode`, `kitchenAddress`, kitchen `lat`/`lng` or a distance in metres. `getCookProfile` (function) returns them to other modules.
- BR-8: `areaServed` defaults to `kitchenAddress.area` and is overwritten only by an ops value.

Tags and the safety check (REQ-048, REQ-011)
- BR-9: `dietTags` must contain exactly one of `veg`, `non_veg`, `egg`; `jain` is allowed only together with `veg`. Anything else -> `CAT_TAGS_INCONSISTENT` (e.g. `["jain"]`, `["veg","non_veg"]`, `[]`).
- BR-10: A dish tagged `jain` must have `noOnion = true` and `noGarlic = true`, else `CAT_TAGS_INCONSISTENT`.
- BR-11: `allergenTags` is required (may be `[]`), contains only values of `AllergenTag`, has no duplicates; stored sorted. A tag outside the set -> 400 `PLT_VALIDATION_FAILED`.
- BR-12: `name` (1-80 chars after trimming), `allergenTags`, `dietTags`, `noOnion`, `noGarlic`, `pricePaise` are required on every `PUT` of a dish; a missing one -> 400.
- BR-13: `description`, if present, is at most 300 chars.
- BR-14: `isDishSafeFor` reports `allergen:<tag>` for each tag in both `restrictions.allergens` and `dish.allergenTags`.
- BR-15: Diet ladder. No `restrictions.diet`: no diet check. `diet = 'veg'` accepts a dish whose `dietTags` contain `veg`. `diet = 'jain'` accepts `jain`. `diet = 'egg'` accepts `veg` or `egg`. `diet = 'non_veg'` accepts any dish. A rejected dish reports `diet:<restrictions.diet>` (e.g. `diet:veg`).
- BR-16: `restrictions.noOnion = true` with `dish.noOnion = false` reports `no_onion`; `restrictions.noGarlic = true` with `dish.noGarlic = false` reports `no_garlic`. A `false` or absent restriction never conflicts.
- BR-17: `conflicts` is ordered: allergens alphabetically, then diet, then `no_onion`, then `no_garlic`. `safe = (conflicts.length = 0)`.
- BR-18: A restriction allergen not in `AllergenTag` yields `unknown_allergen:<tag>` and `safe = false` (fail safe: the dish cannot be tagged for it).
- BR-19: `isDishSafeFor(x, { allergens: [] })` is safe for every valid dish.
- BR-20: Changing any tag (`allergenTags`, `dietTags`, `noOnion`, `noGarlic`) writes an audit row `catalog.dish.tags_changed` with before and after, publishes `catalog.dish.updated` with `changedFields`, and applies to the next evaluation without delay. Example: dish tagged `[]` allergens, then changed to `["peanut"]`: `isDishSafeFor(dishId, {allergens:["peanut"]})` returns `{ safe: false, conflicts: ["allergen:peanut"] }` immediately after commit.

Prices (REQ-025, REQ-058)
- BR-21: A new dish takes its first price with `effective_from = priceEffectiveFrom` if given and not before today (IST), otherwise today.
- BR-22: Changing the price of an existing dish requires `priceEffectiveFrom >= today + catalog.priceChangeMinLeadDays` days (default 1, so tomorrow); default when omitted is tomorrow. An earlier date -> `CAT_PRICE_EFFECTIVE_DATE_INVALID`. On 2026-12-17 a change with `priceEffectiveFrom = 2026-12-17` is rejected and `2026-12-18` is accepted.
- BR-23: A price row whose `effective_from` is in the future may be replaced by the same cook (same `effective_from` overwrites it; a different date adds another row); a row with `effective_from <= today` is never changed or deleted.
- BR-24: The price of a dish on date D is the row with the greatest `effective_from <= D`; if D precedes all rows, the earliest row. With rows (2026-12-01, 9000) and (2026-12-18, 9500): D = 2026-12-17 gives 9000, D = 2026-12-18 gives 9500.
- BR-25: `pricePaise` must be an integer with `catalog.dishPriceMinPaise <= p <= catalog.dishPriceMaxPaise` (defaults 1 and 100000); else `CAT_PRICE_OUT_OF_RANGE`. The bounds are typo guards, not price control (platform control of cook prices is out of scope, X1).
- BR-26: A request whose price equals the price effective on its `effective_from` adds no row and publishes no event.
- BR-27: `catalog.dish.price_changed` is published in the same transaction as the write, with `effectiveFrom`, `previousPricePaise` and `newPricePaise`; it is not published again when the effective date arrives. Catalog does not alter any subscription or order.
- BR-28: Every price returned to customers or other modules (`getMenuForDate`, `getDish`, search, detail) equals the cook's stored price for that date exactly: no commission, fee or markup field or adjustment exists in catalog (REQ-058, REQ-045 is billing's).

Menu (REQ-022)
- BR-29: `weekStart` must be a Monday (`dayOfWeek = 1`); else `CAT_INVALID_WEEK_START`. A "week" is Monday to Sunday; menu days are its working days. 2026-12-21 is a valid `weekStart`, 2026-12-22 is not.
- BR-30: A save is allowed only for `weekStart >= Monday of the current week (IST)` and `<= that Monday + 7 * catalog.menuMaxWeeksAhead` days (default 2 weeks); else `CAT_WEEK_OUT_OF_RANGE`. On 2026-12-17 the current Monday is 2026-12-14; 2026-12-07 is rejected; 2026-12-28 and 2027-01-04 are accepted, 2027-01-11 is rejected.
- BR-31: Each `days[].date` must lie in `weekStart..weekStart+6` and be a working day (`BusinessCalendar.isWorkingDay`); a weekend or holiday -> `CAT_MENU_DATE_NOT_WORKING_DAY`. A holiday added after publication makes that day's entries inert (not returned, not required).
- BR-32: A day may hold 0 to `catalog.maxDishesPerDay` dishes (default 4; more -> `CAT_MENU_TOO_MANY_DISHES`); the same dish may not appear twice on a date. To publish, every modifiable working day of the week (BR-35) must hold at least one dish; else `CAT_MENU_INCOMPLETE` with `params.missingDates`. A draft may be incomplete.
- BR-33: Every dish must belong to the cook (else 404 `CAT_DISH_NOT_FOUND`) and not be archived (else `CAT_DISH_ARCHIVED`). Archiving a dish that appears on a modifiable day -> `CAT_DISH_IN_USE`.
- BR-34: Position of a dish is its 1-based index in `dishIds`.
- BR-35: A date is modifiable iff it is a working day and `now <= DeliveryCalendar.cutOffAt(date)`. A save whose dish list for a non-modifiable date differs from the stored list is rejected with `CAT_MENU_DAY_LOCKED` (`params.date`); an identical list for that date is accepted. For 2026-12-18 the last modifiable instant is `2026-12-18T01:00:00.000Z`; one millisecond later the day is locked.
- BR-36: `publish: false` on an already published menu -> `CAT_MENU_UNPUBLISH_NOT_ALLOWED`. A draft can become published; a published menu stays published.
- BR-37: `version` starts at 1 on first save and increases by 1 on each save that changes content. `If-Match` is required when the menu exists (missing -> 428 `PLT_PRECONDITION_REQUIRED`, stale -> 412 `PLT_PRECONDITION_FAILED`); a dish `PUT` follows the same rule on dishes.
- BR-38: `catalog.menu.published` has `changedDates` = dates whose dish list (as ordered list of dish ids) differs from the previous stored state; for a first publication, all dates with dishes. A save with no difference changes nothing and publishes nothing.
- BR-39: The publication deadline of week W is `atLocalTime(weekStart(W) - 7 days + (catalog.menuPublishDeadlineWeekday - 1) days, catalog.menuPublishDeadlineTime)`; defaults weekday 5, time `18:00`. For W = 2026-12-28: `2026-12-25T12:30:00.000Z`. The deadline is advisory: nothing is blocked after it; ops lists `overdue` (`published` missing and now later than the deadline). What it must be (and a reminder to the cook) is OQ-61.
- BR-40: `getMenuForDate(cook, date)` resolves: (1) the published menu of the date's week with at least one dish on `date` -> `source = published`; (2) else if `catalog.menuFallback = repeat_last_published`, the same ISO weekday's dishes from the most recent published menu (looking back at most `catalog.menuCarryForwardMaxWeeks` weeks, default 4) that has dishes on that weekday, skipping archived dishes -> `source = carried_forward`; (3) else `{ dishes: [], source: 'none' }`. Resolution never uses a draft and never returns more than `catalog.maxDishesPerDay` dishes.
- BR-41: Prices in a resolved menu are those effective on the requested date (BR-24), including for carried-forward dishes.
- BR-42: Customers see only `published` menus and (in `getMenuForDate` only) carried-forward ones; the customer detail `nextWeek` is non-null only for an actually published menu.

Capacity (REQ-023)
- BR-43: `getDeclaredCapacity(cook, date)` resolves in this order: (1) `capacity_override` for the date -> `source = override`; (2) the cook's weekday default row with greatest `effective_from <= date` for that weekday -> `source = weekday_default`, `origin = cook`; (3) `catalog.defaultWeekdayCapacity` if set -> `source = weekday_default`, `origin = platform_default`; (4) otherwise `capacity 0`, `source = none`. A non-working day returns `capacity 0`, `source = none`.
- BR-44: Defaults exist for ISO weekdays 1 to 5 only. An override date must be a working day, not before today (IST) and at most `catalog.capacityMaxDaysAhead` days ahead (default 90); else `CAT_CAPACITY_DATE_INVALID`.
- BR-45: Capacity is an integer 0 to `catalog.maxDailyCapacity` (default 500); else `CAT_CAPACITY_OUT_OF_RANGE`.
- BR-46: A weekday default for a weekday with no earlier row takes `effective_from = today`; a change to an existing weekday takes `effective_from = tomorrow`. Setting a default twice on the same day for the same weekday replaces the not-yet-effective row (effective tomorrow); a row with `effective_from <= today` is never altered. Example: on Thursday 2026-12-17 with a Monday default of 40 declared earlier, setting Monday to 35 inserts a row effective 2026-12-18; every Monday before 2026-12-18 still resolves to 40 and Monday 2026-12-21 resolves to 35.
- BR-47: Changing a default never changes the resolved capacity of today or earlier dates, and never of a date that has an override.
- BR-48: A decrease is always accepted, on any day including today and when the cook has meals assigned; catalog returns `decreased: true` and publishes the event; it does not read or change orders. Orders flags or resolves meals above the new capacity (CONTRACT note, OQ-64).
- BR-49: `catalog.capacity.changed.changes` lists each working date from the first affected date up to `today + catalog.capacityEventHorizonDays` (default 28) whose resolved capacity changed, with previous and new values; a date with an override is excluded from a weekday-default change.
- BR-50: Setting an override or default equal to the currently resolved value creates no row change and no event.
- BR-51: `DELETE /catalog/cook/capacity/{date}` removes the override and publishes the event with the resolved default as `newCapacity`; deleting a missing override returns 204 and changes nothing.
- BR-52: Every default or override change writes an audit row (`catalog.capacity.default_set`, `catalog.capacity.overridden`, `catalog.capacity.override_removed`) with before and after values and the requesting cook.

Search and geo (REQ-001, REQ-011)
- BR-53: Pre-filter radius in km = `catalog.maxDeliveryMinutes * catalog.search.prefilterSpeedKmh / 60` (defaults: limit L from config, speed 50 km/h; for L = 30 the radius is 25.0 km). Straight-line distance uses the haversine formula with Earth radius 6371.0088 km. A cook beyond the radius is never sent to Maps and never returned. Any speed value must be at least the fastest plausible road speed or valid cooks would be dropped.
- BR-54: A cook is in range iff `travelMinutes <= catalog.maxDeliveryMinutes`, where `travelMinutes = ceil(seconds / 60)`: 1800 s is 30 and included, 1801 s is 31 and excluded when the limit is 30.
- BR-55: Only cooks with `status = active` and coordinates are candidates.
- BR-56: Dietary filter. Evaluation dates E = working days from `nextWorkingDay(today)` to the Friday of that week. For each date in E the cook's resolved menu (BR-40) is read; a date with no dishes is "without menu". A date has a safe dish if at least one dish passes `isDishSafeFor`. With `match = all` (default) a cook qualifies when every date that has a menu has a safe dish and at least one date has a menu; with `match = any`, when at least one date has a safe dish. A cook with no menu on any date in E is excluded when a dietary filter is given (cannot be verified) and included when none is given. The filter runs before any Maps call.
- BR-57: Release 1 order (flags off): `travelMinutes` ascending, ties by `cookId` ascending. Sorting is never by name.
- BR-58: Travel time cache. Key = (origin, destination, mode) where each point is `lat,lng` rounded to `catalog.maps.cacheRoundDecimals` (default 3) decimals. A row is served while `now < expires_at` (TTL `catalog.maps.cacheTtlHours`, default 24, to confirm against Google's terms, OQ-63; 0 disables caching). An unroutable pair is cached with `status = no_route`, and such a cook is treated as out of range (BR-64).
- BR-59: One search issues at most one Maps matrix request, with at most `catalog.maps.maxMatrixCooks` destinations (default 25, the nearest by straight line); concurrent requests for the same missing pair share one call. Each Maps call has timeout `catalog.maps.timeoutMs` (2000) and one retry.
- BR-60: After `catalog.maps.breakerFailures` (5) consecutive failures the breaker opens for `catalog.maps.breakerOpenSeconds` (30); while open no Maps call is made. When Maps is unavailable and `catalog.maps.fallbackEstimate` is true, `travelMinutes = ceil(straightLineKm * catalog.maps.fallbackMinutesPerKm)` (default 3, i.e. 20 km/h), `source = estimate`, never cached. If the estimate is disabled, search and detail return 503 `CAT_MAPS_UNAVAILABLE`.
- BR-61: Cache lookup for all candidates is one query; hit/miss/stale counted in `dabba_catalog_travel_cache_total`.
- BR-62: `geocode(address)` returns coordinates from the geocode cache (key = SHA-256 of the lower-cased, whitespace-normalised `line1|line2|area|city|pincode`; TTL `catalog.maps.geocodeCacheTtlDays`, default 30) or Google; no result -> `CAT_GEOCODE_FAILED`; provider failure -> `CAT_MAPS_UNAVAILABLE`. The address text is never stored in the cache or logged.
- BR-63: `lat` must be in [-90, 90] and `lng` in [-180, 180]; otherwise 400. Search coordinates and typed addresses are not written to logs, events, audit entries or any table keyed by user.
- BR-64: `getTravelMinutes(a, a)` (identical points) returns 0 without calling Maps. For a `no_route` pair, `getTravelMinutesDetailed` returns `{ minutes: null, source }` and `getTravelMinutes` throws `PLT_VALIDATION_FAILED` with detail code `no_route`.

Substitute candidates (REQ-028 support)
- BR-65: A candidate must be `active`, not in `excludeCookIds`, within the substitute limit `catalog.substitute.maxTravelMinutes` (default: `catalog.maxDeliveryMinutes`; same pre-filter and inclusion rule as BR-53/BR-54), have `getDeclaredCapacity(date).capacity > 0`, and have a non-empty resolved menu for `date` containing at least one dish with `isDishSafeFor(dish, restrictions).safe`.
- BR-66: The returned `dishId` is the safe dish with the lowest position on that cook's resolved menu; `pricePaise` is its price effective on `date`.
- BR-67: Order: `travelMinutes` ascending, then straight-line metres ascending, then `cookId` ascending; at most `limit` entries (1 to 50; `limit` is required). Fewer or zero results is normal, not an error.
- BR-68: Remaining capacity is not checked. A date that is not a working day returns `[]`.
- BR-69: `findSubstituteCandidatesBatch` returns for each `ref` exactly what the single call would return; cheap filters (BR-65 except travel time) are evaluated once for all items; Maps matrix requests are chunked so each request has at most `catalog.maps.maxMatrixCooks` destinations.
- BR-70: `isWithinDeliveryRange` applies BR-54 with the cook's coordinates; an inactive cook or one without coordinates returns `within: false`.

Events and consumers
- BR-71: Every event is published inside the transaction of the change (platform `EventBus`), carries no address, coordinates, phone, name or tag values, and is not published for a no-op.
- BR-72: `catalog.cook.activated` and `catalog.cook.deactivated` are published only when `status` actually changes; replaying `identity.cook.approved` for an active cook publishes nothing.
- BR-73: The lifecycle handler decides from `IdentityService.getCook` / `getUser` state at handling time, not from event order or payload: an `identity.cook.suspended` event processed after a later approval leaves the cook active.

Ratings, ranking and boost (Release 2, M7)
- BR-74: With `flag.release2.ratings` off, 2.14, 2.15, 2.18 return 404 `PLT_FEATURE_DISABLED`, the consumer 2.35 does nothing, and search/detail omit `rating`. With `flag.release2.newCookBoost` off, `isNew` is omitted and no boost applies.
- BR-75: On `delivery.meal.delivered` a `rateable_meal` row is created (idempotent by `meal_id`) with `expires_at = deliveredAt + catalog.ratings.windowDays` days (default 3). The cook is the `cookId` in the event (the cook who actually delivered, including a substitute).
- BR-76: `POST /catalog/ratings` succeeds only if the `rateable_meal` exists, `customer_id` equals the caller, `now <= expires_at` and it is not yet rated; otherwise `CAT_RATING_NOT_ELIGIBLE` (also used when the meal belongs to another customer, to avoid enumeration), `CAT_RATING_WINDOW_CLOSED`, `CAT_RATING_ALREADY_SUBMITTED`. `stars` is an integer 1 to 5. The same request replayed with the same `Idempotency-Key` returns the stored response.
- BR-77: `cook_rating_summary.rating_count` and `rating_sum` are updated in the same transaction as the insert; `average = rating_sum / rating_count` rounded half up to 1 decimal; the average and count are shown to others only when `rating_count >= catalog.ratings.minCountToShow` (default 3), otherwise `null`.
- BR-78: Ranking score `score = (priorWeight * priorMean + rating_sum) / (priorWeight + rating_count)` with `priorMean = catalog.ratings.priorMean` (4.0) and `priorWeight = catalog.ratings.priorWeight` (5). Examples: 0 ratings: 4.0; 2 ratings summing 10: 30/7 = 4.2857; 20 ratings summing 90: 110/25 = 4.4.
- BR-79: With ratings on, order is `score` descending (plus boost, BR-80), ties by `travelMinutes` ascending, then `cookId`. Search results are still limited to cooks in range; rating never admits a cook outside the delivery-time limit.
- BR-80: A cook is "new" while `now < first_activated_at + catalog.newCook.windowDays` days (default 30) and the flag `release2.newCookBoost` is on. A new cook shows `isNew = true`. With ratings on, a new cook's score gets `+ catalog.newCook.scoreBoost` (default 0.5): a new cook with no ratings scores 4.5 and ranks above the 4.4 cook of BR-78.
- BR-81: With the boost on and ratings off, order is `isNew` first (true before false), then `travelMinutes`, then `cookId`.
- BR-82: Ops can list ratings but no response shows customer identity; a rating cannot be edited or deleted through the API.
- BR-83: Cook-facing and ops write endpoints identify the cook from the authenticated principal (cook endpoints) or path (ops endpoints); a cook can never read or write another cook's dishes, menus or capacity (other cook's dish id -> 404 `CAT_DISH_NOT_FOUND`).
- BR-84: The state-changing `POST /catalog/ratings` is `@Idempotent()`; `PUT`/`DELETE` endpoints are naturally idempotent; `POST /catalog/geocode` is not `@Idempotent()` because it creates nothing.

## 4. Data contracts

### 4.1 Request and response schemas
Defined in `@dabba/contracts/catalog` with zod; unknown fields rejected (platform 2.10). Types as in 2.1 plus:
```ts
type DishPutBody = { name: string; description?: string; pricePaise: Paise; priceEffectiveFrom?: BusinessDate;
                     allergenTags: AllergenTag[]; dietTags: DietTag[]; noOnion: boolean; noGarlic: boolean };
type DishResponse = { dishId; name; description?; allergenTags; dietTags; noOnion; noGarlic;
                      currentPricePaise: Paise; upcomingPrices: { effectiveFrom: BusinessDate; pricePaise: Paise }[];
                      archived: boolean; version: number };
type MenuPutBody = { days: { date: BusinessDate; dishIds: Id<'dsh'>[] }[]; publish: boolean };   // dishIds 0..4 per date
type MenuResponse = { menuId: Id<'mnu'> | null; weekStart: BusinessDate; status: 'none'|'draft'|'published'; version: number;
                      publishDeadline: Instant; days: { date: BusinessDate; locked: boolean; dishes: Dish[] }[]; missingDates: BusinessDate[] };
type CapacityPutBody = { weekdays: { weekday: 1|2|3|4|5; capacity: number }[] };
type CookSearchItem = { cookId; displayName; areaServed; travelMinutes: number; travelMinutesSource: 'cache'|'maps'|'estimate';
                        menu: { weekStart: BusinessDate; source: 'published'|'carried_forward'|'none'; datesEvaluated: number;
                                datesWithMenu: number; datesWithSafeDish?: number };
                        isNew?: boolean; rating?: { average: number; count: number } | null };
type RatingBody = { mealId: Id<'mel'>; stars: 1|2|3|4|5 };
```

### 4.2 Event payloads
Registered as JSON Schema in `@dabba/contracts/events/catalog.ts` (producer-owned); shapes in 2.29 to 2.33.
```ts
type MenuPublished   = { cookId: string; menuId: string; weekStart: BusinessDate; version: number; changedDates: BusinessDate[] };
type DishPriceChanged = { dishId: string; cookId: string; previousPricePaise: Paise | null; newPricePaise: Paise; effectiveFrom: BusinessDate; recordedAt: Instant };
type DishUpdated     = { dishId: string; cookId: string; changedFields: string[] };
type CapacityChanged = { cookId: string; scope: 'date' | 'weekday_default'; weekday?: number;
                         changes: { date: BusinessDate; previousCapacity: number; newCapacity: number }[]; decrease: boolean; changedAt: Instant };
type CookActivated   = { cookId: string };
type CookDeactivated = { cookId: string; reason: 'suspended' | 'user_deactivated' | 'location_failed' };
type CookLocationUpdated = { cookId: string; geocodeStatus: 'ok' | 'manual' };
```

### 4.3 Persisted data
Columns, keys and retention are in design.md section 4 (schema `catalog`). Constraints that tests rely on: `cook_profile` active requires coordinates; `dish_price.price_paise > 0` and PK `(dish_id, effective_from)`; `menu` unique `(cook_id, week_start)` and Monday check; `menu_day_dish` unique `(menu_id, date, position)`; `capacity_*` capacity between 0 and `catalog.maxDailyCapacity`; `rating.meal_id` unique and `stars` 1 to 5. Personal-data registration (platform 2.24, BR-56): `cook_profile.kitchen_address`, `kitchen_lat`, `kitchen_lng`, `display_name` (class `location`/`contact`); `rating.customer_id`, `rateable_meal.customer_id` (class `other`); `travel_time_cache` and `geocode_cache` hold coordinates with no user link (registered as non-personal with that justification, location-class data kept at most TTL).

### 4.4 Example: weekday default and override
Cook sets Monday 40 on 2026-12-14 (first time, effective 2026-12-14). On Thursday 2026-12-17 she sets Monday 35: row (Mon, 2026-12-18, 35). `getDeclaredCapacity(c, 2026-12-21)` = `{35, weekday_default, cook}`; `(c, 2026-12-14)` = `{40, ...}`. An override of 25 on 2026-12-21 gives `{25, override}` for that date only; a later default change does not alter it.

## 5. Dependencies
| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|
| identity | `IdentityService.getCook`, `getUser` (per contracts catalogue); events `identity.cook.approved`, `identity.cook.suspended`, `identity.user.deactivated` | Handler throws and platform retries with backoff; no profile is created from a failed read; profile data already stored keeps serving reads |
| Google Maps Platform (Geocoding, route matrix) | `MapsGateway` (HTTP, API key from `SecretsProvider`) | 2 s timeout, one retry, breaker; search and substitutes degrade to the estimate (BR-60); kitchen geocode retried by queue, then ops pin; `CAT_MAPS_UNAVAILABLE` when estimate disabled |
| platform `UnitOfWork`, `EventBus`, `AuditLog`, `JobQueue`, `JobRunner`, `ConfigService`, `FeatureFlags`, `BusinessCalendar`, `DeliveryCalendar`, `Clock`, PII/retention registries | per platform spec | DB down: readiness fails, requests 503; calendar year unconfirmed logs WARN but answers |
| PostgreSQL schema `catalog` | Kysely repositories | Serialization/deadlock retried by `UnitOfWork`, else 409 |
| delivery (event only, Release 2) | `delivery.meal.delivered` | Missing fields -> `PermanentError` (dead letter); flag off -> ignored |
| `SecretsProvider` | secret `maps.apiKey` | Start fails in staging/production if missing; local uses fake Maps |

Consumers of catalog (for reconciliation): subscriptions (`getCookProfile`, `getMenuForDate`, `isDishSafeFor`, `getDish`, optional `isWithinDeliveryRange`), orders (`getDeclaredCapacity`, `findSubstituteCandidates[Batch]`, `getDish`, events `catalog.capacity.changed`, `catalog.cook.deactivated`), delivery (`getCookProfile`, `getTravelMinutes`), cook-app, customer-app, ops-web.

## 6. Non-functional targets
Proposed target (to confirm with Aniruddha/Rahul); sized for 15 cooks / 2,000 subscribers at launch and 50 cooks later; project targets PT-xx from platform section 6.

| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-001 | Search (`GET /catalog/cooks`) with 50 active cooks: p95 <= 800 ms with warm travel cache, p95 <= 3 s cold (PT-04), at 100 requests/s burst (PT-03). `getDeclaredCapacity` p95 <= 20 ms, `isDishSafeFor` with a dish object < 1 ms. `findSubstituteCandidates` p95 <= 1.5 s warm / 3 s cold; batch of 150 customers p95 <= 15 s. At most 1 matrix request per search | M6 load test; component benchmarks; Maps fake with latency |
| NFR-001 (cost) | Travel-time cache hit ratio >= 60% over a week of real use (measured, tune TTL/rounding); Maps elements per search <= 25 | Metric `dabba_catalog_travel_cache_total`, `dabba_catalog_maps_elements_total` |
| NFR-003 (support) | `catalog.capacity.changed` reaches orders within PT-10 (p95 2 s); `getDeclaredCapacity` is deterministic for a date and consistent inside the caller's transaction | Integration test with real relay |
| NFR-005 (support) | Menu day lock uses `DeliveryCalendar.cutOffAt` to the millisecond (BR-35) | Time-travel test with `FakeClock` |
| NFR-006 | No customer-facing address or coordinates (BR-7); search coordinates never logged (BR-63); PII registry complete; cook data only through role-guarded endpoints | Automated PII-in-logs test (platform BR-51), contract tests on response schemas |
| NFR-008 | 100% of dish tag changes, price rows, capacity changes, location changes and cook activation have an audit row | Integration tests `expectAudit` |
| NFR-009 | Search stays available when Maps is down (estimate path), success rate unaffected; breaker opens after 5 failures and recovers; no 5xx from Maps errors with fallback on | Fault-injection test with Maps fake |
| NFR-011 | Every `CAT_*` code has an i18n key `errors.CAT_*` in `en` (and the local language once OQ-19 closes) for cook and customer namespaces; dish names and descriptions are cook-entered free text and are not translated | i18n CI check (platform 2.21) |

## 7. Configuration
All keys use `defineConfig` (platform 2.19), owner catalog. "R" = runtime editable, "C" = client visible. Every default below that is not stated as coming from a requirement is a Proposed default, to confirm.

| Name | Purpose | Default |
|------|---------|---------|
| `catalog.maxDeliveryMinutes` (R, C) | Delivery-time limit for search, integer 5..120 (REQ-001, A-20, OQ-20) | unset; required in staging and production; `config/local.json` and `test.json` set 30 |
| `catalog.defaultWeekdayCapacity` (R) | Meals per weekday when a cook declares none (REQ-023, OQ-25) | unset (then capacity 0, `source none`) |
| `catalog.maxDailyCapacity` | Upper bound for any declared capacity | 500 |
| `catalog.capacityMaxDaysAhead` | How far ahead an override may be set | 90 |
| `catalog.capacityEventHorizonDays` | Dates listed in `catalog.capacity.changed` | 28 |
| `catalog.maxDishesPerDay` | Dishes per menu day | 4 |
| `catalog.menuMaxWeeksAhead` | Weeks ahead a menu may be saved | 2 |
| `catalog.menuPublishDeadlineWeekday` / `catalog.menuPublishDeadlineTime` (R) | Advisory deadline for next week's menu: ISO weekday of the previous week and local time | 5 (Friday) / `"18:00"` |
| `catalog.menuFallback` (R) | `repeat_last_published` or `none` when no menu is published (OQ-61) | `repeat_last_published` |
| `catalog.menuCarryForwardMaxWeeks` | Look-back for carry-forward | 4 |
| `catalog.priceChangeMinLeadDays` | Minimum days ahead for a price change on an existing dish | 1 |
| `catalog.dishPriceMinPaise` / `catalog.dishPriceMaxPaise` | Typo guards for dish price | 1 / 100000 |
| `catalog.search.prefilterSpeedKmh` | Speed bound for the straight-line pre-filter | 50 |
| `catalog.search.maxResults` | Maximum cooks in a search response | 50 |
| `catalog.substitute.maxTravelMinutes` | Substitute travel limit | unset = `catalog.maxDeliveryMinutes` |
| `catalog.substitute.maxLimit` | Maximum `limit` of a substitute query | 50 |
| `catalog.maps.travelMode` | `two_wheeler` or `drive` (OQ-63) | `two_wheeler` |
| `catalog.maps.referenceDepartureTime` | Local time on the next working day used for the typical-traffic estimate | `"11:00"` |
| `catalog.maps.cacheTtlHours` | Travel-time cache TTL; 0 disables (OQ-63) | 24 |
| `catalog.maps.geocodeCacheTtlDays` | Geocode cache TTL | 30 |
| `catalog.maps.cacheRoundDecimals` | Coordinate rounding for cache keys (3 = about 110 m) | 3 |
| `catalog.maps.maxMatrixCooks` | Destinations per matrix request | 25 |
| `catalog.maps.timeoutMs` / `catalog.maps.breakerFailures` / `catalog.maps.breakerOpenSeconds` | Maps resilience | 2000 / 5 / 30 |
| `catalog.maps.fallbackEstimate` (R) | Use straight-line estimate when Maps fails | true |
| `catalog.maps.fallbackMinutesPerKm` | Estimate factor | 3 |
| `catalog.ratings.windowDays` / `catalog.ratings.minCountToShow` / `catalog.ratings.priorMean` / `catalog.ratings.priorWeight` (R2) | Rating collection and score (OQ-67) | 3 / 3 / 4.0 / 5 |
| `catalog.newCook.windowDays` / `catalog.newCook.scoreBoost` (R2) | New-cook definition and ranking uplift (OQ-69) | 30 / 0.5 |
| `flag.release2.ratings`, `flag.release2.newCookBoost` | Release 2 switches (platform 2.20) | false in staging and production, true in local and test |
| Secret `maps.apiKey` | Google Maps API key (`SecretsProvider`, not config) | none |

## 8. Out of scope
- Assigning meals, remaining-capacity checks, "cannot cook" reports, substitution choice and its price difference (orders, OQ-06).
- Customer dietary restriction storage and "no conflicting dish assigned" at subscription time (subscriptions; catalog supplies `isDishSafeFor`); customer address book and saved addresses (OQ-65).
- Applying a price change to prepaid subscribers (OQ-11; subscriptions); commission and net payout (billing); platform price control (X1).
- Ops alerts and push/WhatsApp messages about menus, capacity or deactivation (notifications); a reminder to cooks to publish their menu needs a REQ (OQ-61).
- Cook registration, ID documents, kitchen check (identity); route proposals (delivery).
- Photos of dishes, cuisines, free-text reviews, customer-chosen dish per day, favourites: no requirement.
- Subscriber-count-based "cook is full" status (OQ-65).
- Release 2 compensation and fault decision (billing, delivery).

## 9. Open questions
Existing: OQ-11 (price change effect on prepaid subscribers; how ratings are collected; commission), OQ-19 (local language for cook-app strings), OQ-20 (city and delivery-time limit: `catalog.maxDeliveryMinutes` unset), OQ-22 (kitchen check data at onboarding), OQ-25 (capacity values per cook; "per day" already answered, A-25), OQ-31 (dietary placed in Release 1 by plan.md), OQ-09 (food-safety duties for cook-declared tags), OQ-23 (data protection review of coordinates and ratings), OQ-28 (maps selected; travel mode not).

| # | Question | Owner | Needed by |
|---|----------|-------|-----------|
| OQ-60 (catalog) | CONTRACT-CHANGE: platform's ID registry reserves `cok` for the cook profile, the contracts catalogue says `cookId` is the identity `usr_` id. This spec uses the `usr_` id and leaves `cok` unused. Also: `getCookProfile.kitchenAddress` may be `null` while the cook is `inactive`/`location_pending` (identity's `getCook` may lack the address at approval). Identity must expose the raw kitchen address in `getCook` and publish `identity.cook.approved`; catalog owns geocoding it | Platform and identity authors | Before M1 |
| OQ-61 (catalog) | Menu publication: (a) deadline for next week's menu (proposed: Friday 18:00 IST of the preceding week, advisory only); (b) a menu day locks at the 6:30 IST cut-off (proposed); (c) if no menu is published, what subscribers see (proposed default: carry forward the last published menu's same weekday, flagged; alternative: no dishes); (d) a customer sees several dishes per day: who picks one, and is the choice per day? (Orders' `dishId` is single.) (e) does a missing menu need a cook reminder or ops alert (needs a REQ, notifications types are fixed)? | Rahul, Aniruddha | Before M1 exit |
| OQ-62 (catalog) | Tag sets and semantics: confirm `DietTag` (`veg`, `non_veg`, `jain`, `egg`) and the 9 allergen tags; the diet ladder (egg eaters accept veg; Jain dishes must be no-onion/no-garlic); customer allergies outside the list (free text); filter default `match=all` over the remaining working days of the week; who re-checks an already assigned meal after a cook changes tags (proposed: subscriptions and orders consume the added event `catalog.dish.updated`) | Aniruddha, Rahul (with OQ-09) | Before M2 |
| OQ-63 (catalog) | Google Maps: (a) travel mode (two-wheeler assumed) and reference departure time (11:00 IST assumed) for "delivery time" (A-20); (b) whether Google Maps Platform terms allow caching route and geocode results (terms normally restrict caching; proposed 24 h for travel times, 30 days for geocodes, to verify; cache can be disabled with TTL 0 at higher cost); (c) Maps budget and quota (OQ-02) | Aniruddha, Shatakshi, legal | Before M2 |
| OQ-64 (catalog) | Substitution inputs: (a) is the substitute travel limit the same as the customer search limit (proposed yes, separate key available); (b) CONTRACT-CHANGE: orders must flag meals above the new capacity when it consumes `catalog.capacity.changed` (`changes[]` carries previous and new per date; catalogue lists the event without payload); (c) cooks with declared capacity 0 are skipped by catalog (declared, not remaining; proposed); (d) orders may use the added batch function for mass substitution | Orders author, Rahul | Before M3 |
| OQ-65 (catalog) | Needs a REQ: (a) should search/subscribe hide or block a cook who is already full (subscriber count vs declared capacity lives in subscriptions; plan.md risk 1); (b) must subscriptions enforce the delivery-time limit at subscribe time (`isWithinDeliveryRange` added); (c) CONTRACT-CHANGE: catalogue search accepts `addressId`; no module owns customer addresses, so only `lat`/`lng` is supported and `addressId` returns 400 | Aniruddha, subscriptions author | Before M2 |
| OQ-66 (catalog) | Privacy: platform log redaction list needs `lat`, `lng`, `latitude`, `longitude` added (CONTRACT-CHANGE to platform 2.22); retention and erasure for a cook's kitchen address and coordinates after the cook leaves; retention of ratings and rateable-meal records (proposed 7 days after window for rateable records, ratings kept with customer id anonymised on erasure) | Legal (with OQ-23, OQ-41 (platform)) | Before M6 |
| OQ-67 (catalog) | Ratings (REQ-015, OQ-11): proposed default to confirm: 1 to 5 stars only, one per delivered meal, within 3 days of delivery, no free text, final; minimum 3 ratings before showing an average. CONTRACT-CHANGE: `delivery.meal.delivered` payload must include `mealId, cookId, customerId, date, deliveredAt` (catalogue lists the event without fields). Should a substitute meal rate the substitute cook (proposed yes) | Aniruddha, delivery author | Before M7 |
| OQ-68 (catalog) | Price changes (REQ-025, OQ-11): catalog records `effectiveFrom` and emits `catalog.dish.price_changed`; proposed minimum notice 1 day. Should price changes be limited to month starts so prepaid subscribers are not affected mid-month? Is a price sanity cap of 1,000 rupees per meal acceptable (typo guard only)? | Aniruddha, Shatakshi | Before M2 |
| OQ-69 (catalog) | New-cook boost and ranking (REQ-016, REQ-059): proposed "new" = first 30 days after activation, shown as a badge plus a +0.5 ranking uplift (or listed first when ratings are off); score = Bayesian average with prior 4.0 and weight 5. Confirm the form of the boost, the window and whether rating-based order may place a farther cook before a nearer one | Aniruddha | Before M7 |
