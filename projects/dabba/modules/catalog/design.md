# Design: catalog

- Module ID: MOD-catalog
- Status: Draft
- Covers: REQ-001, REQ-011, REQ-015, REQ-016, REQ-022, REQ-023, REQ-025, REQ-048, REQ-058, REQ-059

Supports (does not own): REQ-024 and NFR-003 (supplies the declared capacity that orders enforces), REQ-010 and REQ-028 (supplies the tag types, safety check and substitute query), NFR-006, NFR-008, NFR-009. Conventions (`Paise`, `BusinessDate`, `Instant`, error envelope, `@Roles`, events, config, flags) come from `modules/platform/spec.md` and are not redefined here. Numbers marked "Proposed" are configuration defaults to confirm.

## 1. Purpose and boundaries
**Owns**
- Cook profile as customers and other modules see it: display name, area served, geocoded kitchen location, active/inactive status. Owns the shared types `GeoPoint`, `Address`, `DietTag`, `AllergenTag`, `DietaryRestrictions` (published in `@dabba/contracts/catalog`, so identity and the apps use the types without importing catalog code).
- Dishes with allergen tags, diet tags, no-onion and no-garlic flags (REQ-048), cook-set prices with effective dates (REQ-025, REQ-058), the dish safety check against a customer's restrictions (REQ-011).
- Weekly menu: which dishes a cook offers on each working day of an ISO week, draft and published states (REQ-022).
- Declared meal capacity per cook: per-weekday defaults and per-date overrides (REQ-023). Catalog states what the cook declared; `orders` decides what is assigned (REQ-024).
- Geographic services for the whole backend: geocoding, travel-time lookup (Google Maps, cached, with a straight-line pre-filter), nearby-cook search (REQ-001), substitute-candidate query for `orders`.
- Release 2 (M7, flags `flag.release2.ratings`, `flag.release2.newCookBoost`): minimal 1-5 rating after a delivered meal, rating summary, rating-based listing order, new-cook badge and boost (REQ-015, REQ-016, REQ-059).

**Does not own**
- Cook accounts, registration, ID documents, kitchen check, approval/suspension (identity). Catalog creates a profile only after identity approves a cook.
- Assignment of meals, remaining capacity, "cannot cook" reports, substitution decisions (orders). Catalog does not check remaining capacity.
- Subscriptions, customer dietary restrictions storage (subscriptions; catalog only defines the type and does the matching), customer address book, prepaid price protection (OQ-11, subscriptions decides).
- Commission, payouts, the cook's net earnings (billing). The customer-visible price is the cook's price exactly (REQ-058); catalog never adds or subtracts commission.
- Notifications and ops alerts (notifications). Catalog publishes events; it raises no alerts.
- Route proposals (delivery; uses `getTravelMinutes`).

## 2. Context
Dependency direction (plan.md section 2): catalog depends on platform and identity; subscriptions, orders and delivery depend on catalog. Catalog consumes identity events and, in Release 2, a delivery event (event only, no code dependency, so no cycle). Cook-facing endpoints are called by cook-app, search and detail by customer-app, location and status by ops-web.

```mermaid
flowchart LR
  KA[cook-app] -->|menu, dishes, capacity| CAT
  CA[customer-app] -->|search, cook detail, geocode, rate| CAT
  OW[ops-web] -->|location, cook status| CAT
  subgraph CAT["catalog"]
    API[HTTP controllers]
    SVC[CatalogService fns]
    PROF[CookProfileService]
    MENU[MenuService]
    DISH[DishService + SafetyMatcher]
    CAP[CapacityService]
    GEO[GeoService: SearchService, MapsGateway, caches]
    RATE[RatingService R2]
    EVT[Event handlers + jobs]
  end
  SUB[subscriptions] -->|getCookProfile, getMenuForDate, isDishSafeFor, getDish| SVC
  ORD[orders] -->|getDeclaredCapacity, findSubstituteCandidates, getDish| SVC
  DEL[delivery] -->|getCookProfile, getTravelMinutes| SVC
  ID[identity] -->|getCook, getUser; events cook.approved, cook.suspended| EVT
  CAT -. events .-> SUB & ORD & DEL
  DEL -. delivery.meal.delivered R2 .-> EVT
  GEO --> GMP[Google Maps: Geocoding + route matrix]
  CAT --> PLT[platform: UoW, EventBus, JobQueue, JobRunner, AuditLog, Config, Flags, DeliveryCalendar]
  CAT --> DB[(PostgreSQL schema catalog)]
```

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| `CatalogService` (public `index.ts`) | The only importable surface for other modules: the functions in spec 2.20 to 2.28. No other module imports anything else from catalog (platform BR-61) |
| `CookProfileService` | Profile create/update from identity events, status rules (active iff identity-approved and geocoded), ops location set, `getCookProfile` |
| `DishService` | Dish create/update/archive, tag validation, price history rows, audit of tag and price changes, publishes `catalog.dish.updated` and `catalog.dish.price_changed` |
| `SafetyMatcher` (pure) | `isDishSafeFor`: allergen intersection, diet ladder, no-onion/no-garlic; returns stable conflict codes; unit and property tested; no I/O |
| `MenuService` | Weekly menu draft/publish, completeness and lock rules, version counter, menu resolution for a date including carry-forward fallback |
| `CapacityService` | Weekday defaults with effective dates, per-date overrides, `getDeclaredCapacity` resolution order, change events with per-date previous/new values |
| `SearchService` | Nearby search: active cooks, straight-line pre-filter, cheap filters first, travel time, diet filter over the evaluation dates, ordering (R1 travel time; R2 score), result building |
| `MapsGateway` | Only class that talks to Google: geocode, route matrix. Timeout, one retry, circuit breaker, request coalescing, metrics. Secret via `SecretsProvider('maps.apiKey')` |
| `TravelTimeService` | Cache-first lookup in `travel_time_cache`, batches misses into one matrix call (up to `catalog.maps.maxMatrixCooks` destinations), fallback estimate when Maps is unavailable |
| `GeocodeService` | `geocode(address)`, geocode cache, precision classification, kitchen geocode job |
| `RatingService` (R2) | Rateable-meal records from `delivery.meal.delivered`, rating submission, per-cook summary, score calculation, ops listing |
| Event handlers | `catalog.cook_lifecycle` (identity events), `catalog.rateable_meals` (R2) |
| Jobs | Queue worker `catalog.geocode_cook`; scheduled `catalog.cache_purge` (daily 03:00 IST), `catalog.rateable_purge` (R2, in the same job) |

## 4. Data model
Schema `catalog` (PostgreSQL, forward-only migrations in `modules/catalog/migrations`). IDs are application-generated (platform 2.1). `cook_id` is the identity `usr_` id of the cook (contracts catalogue: "cookId = usr_ id of cook role"). All timestamps `timestamptz`; dates are `date` interpreted as IST business dates. Money `*_paise bigint`.

| Table | Columns (PK in bold) | Constraints and notes |
|-------|---------------------|-----------------------|
| `cook_profile` | **cook_id** text; display_name text; kitchen_address jsonb (`Address` without `geo`, may be null until identity supplies it); kitchen_lat numeric(9,6) null; kitchen_lng numeric(9,6) null; geocode_status text (`pending`,`ok`,`failed`,`manual`); geocode_precision text null; geocoded_at timestamptz null; area_served text; status text (`active`,`inactive`); inactive_reason text null (`location_pending`,`location_failed`,`suspended`,`user_deactivated`); first_activated_at timestamptz null; created_at; updated_at; version int | check: status `active` requires geocode_status in (`ok`,`manual`) and lat/lng not null; lat in [-90,90], lng in [-180,180]. Index (status). Personal data class `location` (home kitchen) |
| `dish` | **dish_id** text (`dsh_`); cook_id text FK; name text (1-80); description text null (max 300); allergen_tags text[]; diet_tags text[]; no_onion boolean; no_garlic boolean; archived_at timestamptz null; created_at; updated_at; version int | Index (cook_id, archived_at). Tag arrays validated in code (spec BR-9..BR-13) and by check constraints `allergen_tags <@ allowed`, `diet_tags <@ allowed` |
| `dish_price` | **(dish_id, effective_from date)**; price_paise bigint; set_at timestamptz; set_by text | check price_paise > 0. Append-only except that a row whose `effective_from` is still in the future may be replaced by the same cook (BR-23). Price at date D = row with greatest `effective_from <= D`; if none, the earliest row |
| `menu` | **menu_id** text (`mnu_`); cook_id text; week_start date (a Monday); status text (`draft`,`published`); version int; first_published_at timestamptz null; published_at timestamptz null; created_at; updated_at | UNIQUE (cook_id, week_start); check `extract(isodow from week_start) = 1` |
| `menu_day_dish` | **(menu_id, date, dish_id)**; position smallint | UNIQUE (menu_id, date, position); date within week_start..week_start+4 (check); FK dish. Position 1 is the cook's first choice (used by substitute selection) |
| `capacity_weekday_default` | **(cook_id, weekday smallint, effective_from date)**; capacity int; set_at | weekday 1..5; capacity 0..`catalog.maxDailyCapacity`. Value for date D = row with greatest `effective_from <= D` for D's weekday |
| `capacity_override` | **(cook_id, date)**; capacity int; set_at; set_by text | capacity 0..max. A date row overrides defaults |
| `travel_time_cache` | **(origin_key, dest_key, mode)** text; seconds int null; status text (`ok`,`no_route`); fetched_at; expires_at | key = `lat,lng` rounded to `catalog.maps.cacheRoundDecimals` (3 = about 110 m). Index (expires_at). Holds location data without any user ID |
| `geocode_cache` | **address_hash** text (SHA-256 of normalised address text); lat; lng; precision text; partial_match boolean; fetched_at; expires_at | No address text stored. Index (expires_at) |
| `rateable_meal` (R2) | **meal_id** text; customer_id text; cook_id text; meal_date date; delivered_at timestamptz; expires_at timestamptz; rated_at timestamptz null | Written by the delivery event consumer. Personal data: `customer_id` |
| `rating` (R2) | **rating_id** text (`rtg_`); meal_id text UNIQUE; cook_id text; customer_id text; stars smallint; created_at | check stars between 1 and 5. Index (cook_id) |
| `cook_rating_summary` (R2) | **cook_id**; rating_count int; rating_sum int; updated_at | Maintained in the same transaction as each rating insert |

Ownership: every table above is read and written only by catalog. Other modules use `CatalogService` functions or events. Retention (registered with platform 2.24): `travel_time_cache` and `geocode_cache` rows purged after `expires_at` by `catalog.cache_purge`; `rateable_meal` purged 7 days after `expires_at`; `rating` kept while the cook profile exists, `customer_id` anonymised on erasure (OQ-66); audit rows follow platform retention. Cook profile address and coordinates are personal data of a person who cooks at home (class `location`); they are never in events, logs, or customer-facing responses.

## 5. Key flows
**A. Cook becomes visible.**
1. Ops registers and approves the cook in identity (REQ-057). Identity publishes `identity.cook.approved`.
2. Handler `catalog.cook_lifecycle` calls `IdentityService.getCook` (state, not payload, is the truth, so replays and reordering are harmless) and `getUser` for the display name; upserts `cook_profile` with `status = inactive, inactive_reason = location_pending`; enqueues job `catalog.geocode_cook` in the same transaction.
3. The job calls `MapsGateway.geocode` outside any transaction (platform 2.12). Precision `ROOFTOP` or `RANGE_INTERPOLATED` without partial match: stores lat/lng, `geocode_status = ok`, sets `status = active`, writes audit `catalog.cook.activated`, publishes `catalog.cook.activated` and `catalog.cook.location_updated`. Otherwise (zero results, low precision) after the queue's retries: `geocode_status = failed`, `inactive_reason = location_failed`, WARN log and metric; ops completes the location with `PUT /catalog/ops/cooks/{cookId}/location` (optionally with a manual pin, `geocode_status = manual`).
4. `identity.cook.suspended` or `identity.user.deactivated`: status `inactive` with reason `suspended` / `user_deactivated`, event `catalog.cook.deactivated`. Cook writes are then refused (`CAT_COOK_INACTIVE`). Re-approval re-runs step 2 and reactivates without geocoding again if coordinates exist.

**B. Weekly menu.** Cook creates dishes (`PUT /catalog/cook/dishes/{dishId}`, client-generated id, tags and price required), then `PUT /catalog/cook/menu/{weekStart}` with the dishes per working day. `publish: false` saves a draft (no event). `publish: true` validates completeness (every still-modifiable working day has 1 to `catalog.maxDishesPerDay` dishes), sets `published`, increments `version`, writes audit and publishes `catalog.menu.published` with `changedDates`. A published menu can be edited in place until each day's lock (cut-off of that date, platform `DeliveryCalendar.cutOffAt`); each edit republishes with the dates that actually changed. Error paths: week not a Monday, past week, too far ahead, a dish of another cook, archived dish, a locked day, a stale `If-Match`.

**C. Menu seen by others (`getMenuForDate`).** Resolution order for (cook, date): (1) published menu of the date's week with dishes for that date; (2) if `catalog.menuFallback = repeat_last_published`, the dishes of the same ISO weekday from the most recent published menu within `catalog.menuCarryForwardMaxWeeks`, dropping archived dishes, flagged `source = carried_forward`; (3) none: empty list, `source = none`. Prices are resolved for the requested date, never copied from an older week. Open: OQ-61.

**D. Nearby search (REQ-001, REQ-011).** Input `lat,lng` (+ optional dietary filter). Steps: (1) load active cooks with coordinates (at most 50 rows, in memory); (2) straight-line (haversine) pre-filter with radius `catalog.maxDeliveryMinutes * catalog.search.prefilterSpeedKmh / 60` km, so cooks that cannot possibly be reachable in time never cost a Maps call; (3) if a dietary filter is present, evaluate each survivor's menu for the evaluation dates and drop non-matching cooks (cheap, DB only), before any Maps call; (4) travel time for the remaining cooks: one batched cache lookup, then one matrix request for the misses (at most `catalog.maps.maxMatrixCooks` nearest by straight line), results cached; (5) keep cooks with `travelMinutes <= catalog.maxDeliveryMinutes`; (6) order (R1: travel minutes, then cook id; R2: score) and return. If Maps is down or the breaker is open, missing times are estimated from straight-line distance (`catalog.maps.fallbackMinutesPerKm`) and the item says `travelMinutesSource = estimate`; the estimate (3 minutes per km by default, about 20 km/h) is deliberately pessimistic, so it errs toward hiding a borderline cook rather than showing one that is out of range.

**E. Capacity.** `PUT /catalog/cook/capacity` upserts weekday defaults (new `effective_from`: today for a weekday never declared before, otherwise tomorrow). `PUT /catalog/cook/capacity/{date}` writes an override (any working day from today up to `catalog.capacityMaxDaysAhead`). Both publish `catalog.capacity.changed` with `changes[] = {date, previousCapacity, newCapacity}` for every affected working date inside `catalog.capacityEventHorizonDays`. A decrease is always accepted. Orders compares `newCapacity` with the meals it has assigned and flags/handles the excess; catalog cannot know assignments (dependency direction) and the response only says `decreased: true`.

**F. Price change (REQ-025).** Dish `PUT` with a different `pricePaise` inserts a `dish_price` row with `effective_from = priceEffectiveFrom` (default tomorrow; must be at least `catalog.priceChangeMinLeadDays` days ahead for an existing dish; today for the first price of a new dish). Writes audit, publishes `catalog.dish.price_changed` at write time (not at the effective date) carrying `effectiveFrom`. Whether prepaid subscribers keep the old price is OQ-11; subscriptions decides using the event and `getDish(dishId, asOf)`.

**G. Substitute candidates.** Called by orders per meal (or batched). Same machinery as D with the customer's coordinates and restrictions: exclude `excludeCookIds`, require active, within the substitute travel limit, declared capacity for the date greater than 0, and at least one safe dish on the resolved menu for that date; choose that dish (first safe by position); order by travel minutes, then straight-line metres, then cook id; cut at `limit`. Remaining capacity is not checked (orders does, under its row lock).

**H. Rating (R2, flag `flag.release2.ratings`).** `delivery.meal.delivered` creates a `rateable_meal` (expires `catalog.ratings.windowDays` after delivery). The customer app lists rateable meals, then `POST /catalog/ratings {mealId, stars}`; the insert, `rated_at` and summary update are one transaction. Ranking uses the summary (spec BR-75 to BR-81).

## 6. Design decisions
| Decision | Options considered | Choice | Rationale |
|----------|--------------------|--------|-----------|
| Cook identifier | New `cok_` id; reuse identity `usr_` id | `cookId` = identity `usr_` id | Contracts catalogue fixes it; avoids a mapping table. Platform's registry row `cok` stays unused (OQ-60) |
| Menu shape | One dish list per week; dish list per working day; fixed weekly rotation | Dish list per working day, ISO week keyed by its Monday | Matches `getMenuForDate(cookId, date)` and the cook's weekly publication (REQ-022); easy to lock per day |
| Unpublished menu | Show nothing; carry forward last published | Carry forward by default (`catalog.menuFallback`), flagged `carried_forward`; `none` selectable | Keeps the daily-lunch promise (G-2) and keeps diet checks possible, because carried dishes already carry the cook's confirmed tags. To confirm (OQ-61) |
| Menu edit lock | Free edits; lock at cut-off; lock at order generation | Lock a day at `DeliveryCalendar.cutOffAt(date)` | One definition of the day boundary, already tested in platform; orders generation time is not known to catalog (`orders.generationTime` unset) |
| Prices | Overwrite in place; append-only with effective date | Append-only `dish_price` with `effective_from`; future row replaceable | Required by REQ-025/OQ-11 (record effective dates, let subscriptions decide); history for disputes; REQ-058 customer pays cook price |
| Capacity defaults | Single current value; effective-dated rows | Effective-dated rows like prices | A default change must not rewrite today's or past capacity that orders already used |
| Capacity decrease | Reject below assigned; accept and flag | Accept, emit event with previous/new; orders flags | Brief and REQ-024: orders owns assignment; catalog cannot read orders (cycle) |
| Geo search engine | PostGIS; external-only; in-memory pre-filter | In-memory haversine pre-filter, then Google time | At most 50 cooks, no extra extension to operate; pre-filter has no false negatives given the speed bound |
| Travel time source | Distance only; Google Maps matrix with cache | Google matrix (time, per A-20), cache, estimate fallback | A-20 limit is a time. Cache and pre-filter control cost (plan.md risk "Google Maps cost"). Caching legality is OQ-63 |
| Maps failure | Fail search (503); degrade to estimate | Degrade, flag `estimate`; breaker after 5 failures | Search availability (NFR-009); the estimate uses a pessimistic minutes-per-km factor so errors hide borderline cooks instead of admitting out-of-range ones |
| Geocode kitchens | Synchronous in the approve handler; async job | Async job via `JobQueue`; ops can override with a pin | No external call inside a transaction (platform 2.12); retry and manual path |
| What customers see of a kitchen | Full address; area only | Area, city and travel minutes only | Home cooks' privacy (NFR-006); delivery gets the full address through `getCookProfile` |
| Diet semantics | Exact tag equality; ladder | Ladder: `veg` accepts veg; `jain` accepts jain; `egg` accepts veg and egg; `non_veg` accepts all | Customer eating eggs also eats veg; proposed, to confirm (OQ-62). Jain dishes must be tagged no-onion and no-garlic |
| Diet filter in search | Any safe dish in the week; every menu day has a safe dish | Every day that has a menu (`match=all`, default); `match=any` available | The promise is lunch every working day; a cook with a safe dish only on Monday is not safe to subscribe to |
| Search result paging | Cursor pagination; plain bounded list | Plain list of at most `catalog.search.maxResults` (50) | At most 50 cooks; order depends on per-request travel time, so cursors would not be stable (platform 2.8 allows bounded lists) |
| Rating collection (OQ-11) | Free review; 1-5 stars after delivery | Proposed default: 1-5 stars, one per delivered meal, within 3 days, no text. To confirm | Smallest design that satisfies REQ-015 and feeds REQ-059 |
| Rating eligibility source | Query orders; consume delivery event | Consume `delivery.meal.delivered` | Orders/delivery depend on catalog, so catalog cannot call them; needs payload fields (OQ-67) |
| Dish change notice | None; event | Extra event `catalog.dish.updated` (tags and archive) | A tag edit after assignment can make an assigned dish unsafe (REQ-011); consumers decide (OQ-62) |

## 7. Cross-cutting concerns
- **Security / privacy (NFR-006).** `@Roles` per route; cook routes derive `cookId` from the principal and never accept it in the path or body, so a cook cannot touch another cook's data (other cooks' dish ids answer 404). Customer responses omit address line, coordinates and exact distance. Customer `lat`/`lng` and typed addresses are not stored with any user identity, not logged, and not put in events; the platform log redaction list needs `lat`, `lng` added (OQ-66). Google receives coordinates and address text for lookups; the API key is server-side only (`SecretsProvider`). Dish text fields are plain text, length-limited, rendered escaped by clients.
- **Audit (NFR-008).** Audit entries for dish creation/archive, every tag change (before/after tags, the tag audit trail in plan.md risk table), every price row, capacity default and override changes, menu publish, location set, cook activation/deactivation.
- **Events.** Published inside the same transaction as the change (platform 2.14). Payloads carry IDs and facts only (no addresses, no coordinates). Consumers are idempotent through platform receipts.
- **Observability.** Metrics `dabba_catalog_maps_requests_total{api,outcome}`, `dabba_catalog_maps_elements_total`, `dabba_catalog_travel_cache_total{result=hit|miss|stale}`, `dabba_catalog_maps_fallback_total`, `dabba_catalog_maps_breaker_open` (gauge), `dabba_catalog_search_results` (histogram), `dabba_catalog_substitute_queries_total{result=found|empty}`, `dabba_catalog_geocode_total{outcome}`. Alarm proposals: breaker open more than 5 minutes; geocode failures for a cook; Maps error rate above 20% for 5 minutes. Logs: structured, module `catalog`, no coordinates or addresses.
- **Errors.** `CAT_*` codes (spec 2.1 catalogue), envelope per platform 2.7; every code has i18n key `errors.CAT_*` in the cook and customer namespaces (NFR-011).
- **Performance (NFR-001).** At most 50 active cooks: the active-cook list is held in a 30 s in-process cache invalidated by the profile events (and by `catalog.cook.*` writes on the same instance). One Maps request per search at most (25 destinations). Travel cache keyed by rounded coordinates.
- **Configuration.** All keys in spec section 7; `catalog.maxDeliveryMinutes` is required in staging and production (value unknown, OQ-20).
- **Release 2.** Ratings and boost code ships dark behind flags (platform 2.20); their endpoints answer 404 `PLT_FEATURE_DISABLED` when off and the consumer does nothing (so meals delivered while the flag was off are not rateable).

## 8. Risks and open questions
| Risk | Effect | Mitigation |
|------|--------|------------|
| Google Maps terms may not allow caching route results (and limit caching of coordinates) | Cache design may be non-compliant; cost rises if cache is disabled | TTL and rounding are config, cache can be set to 0; legal/terms check before launch (OQ-63) |
| Mass substitution (a cook with about 133 meals cannot cook) calls Maps for many customers | Cost spike, latency | Cheap filters first, nearest-N cap per query, batch function with one matrix request per customer chunk, cache; measure in M3 load test |
| Cook declares a diet tag wrongly (A-09) | Customer harm | Tags are the cook's responsibility by decision; audit trail of every change; `catalog.dish.updated` lets other modules re-check; food-safety review M6 (OQ-09) |
| Cook full: nothing stops customers subscribing to a cook with no spare capacity | Daily-lunch promise broken (plan.md risk 1) | Needs a REQ (OQ-65): subscriber count lives in subscriptions |
| Carry-forward shows a menu the cook did not plan | Wrong expectation | Flag `carried_forward` visible to apps and ops; ops list shows cooks overdue; default to be confirmed (OQ-61) |
| Delivery event payload lacks fields needed for ratings | R2 ratings blocked | Raised as contract change (OQ-67) |
| Delivery-time limit and city unknown (OQ-20) | Search cannot go live | Config required in staging/production; local default 30 in `config/local.json` |

Open questions are listed in spec.md section 9 (OQ-60 to OQ-69, prefix "(catalog)").
