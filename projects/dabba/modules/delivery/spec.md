# Spec: delivery

- Module ID: MOD-delivery
- Status: Draft
- Covers: REQ-020, REQ-030, REQ-031, REQ-032, REQ-034, REQ-035, REQ-036, REQ-037, REQ-038, REQ-049, REQ-050, REQ-051, REQ-052, REQ-053, REQ-054, REQ-055, REQ-056, NFR-002, NFR-005

## 1. Summary
`delivery` turns the day's final order book into rider routes (system proposal, ops can adjust), gives each rider a task list, and accepts what happened in the field through an offline-safe batch API of immutable, client-identified "marks" (pickup, delivery, reception handover, steel box collected/returned, plus a delivery-failed mark). Marks are facts: stored once by `markId`, first valid mark per subject wins, later conflicting marks are stored and flagged, nothing is ever dropped. From marks and `orders.meal.ready` it keeps per-meal stage times (ready, picked up, delivered) with device and server times, publishes stage events, posts `delivered` / `not_delivered` outcomes to billing, tracks steel box custody and triggers deposits, detects lateness against the 12:30 window and rider offline / unsynced marks and raises ops alerts, and (Release 2, flag `flag.release2.faultDecision`) attributes fault to cook, rider or platform from the stage times.

Conventions (from platform spec): `Instant`, `BusinessDate` (IST), `Paise`, IDs `<prefix>_<ULID>`, error envelope, `Page`, `@Roles`, `@Idempotent()`, `UnitOfWork`, `EventBus`, `JobRunner`, `JobQueue`, `AuditLog`, `ConfigService`, `FeatureFlags`, `DeliveryCalendar`, `ObjectStorage`. All HTTP under `/api/v1`. Rider endpoints are `@Roles('rider')`, ops endpoints `@Roles('ops')`. "Today" is the IST date of `Clock.now()`.

## 2. Public interface

### 2.1 Error codes (`errors.ts`, prefix DLV)
| Code | HTTP | Retryable | When |
|------|------|-----------|------|
| `DLV_BATCH_TOO_LARGE` | 400 | no | `marks` has more than `delivery.marksMaxBatchSize` (100) items |
| `DLV_TOO_MANY_IDS` | 400 | no | `ids` in marks status has more than 100 values |
| `DLV_PLAN_NOT_FOUND` | 404 | no | No plan exists for the date |
| `DLV_PLAN_EXISTS` | 409 | no | Generate when a plan exists and `force` is not allowed (see 2.11) |
| `DLV_ORDER_BOOK_NOT_FINAL` | 422 | no | Generate before `DeliveryCalendar.cutOffAt(date)` |
| `DLV_NO_RIDERS` | 422 | no | Generate with an empty roster and nothing to carry forward |
| `DLV_NOT_A_RIDER` | 422 | no | A user ID is unknown, not role `rider`, or not `active` |
| `DLV_ROUTE_INVALID` | 422 | no | An adjustment operation breaks a rule (BR-19, BR-20); `details[]` per operation |
| `DLV_TASK_NOT_FOUND` | 404 | no | Task ID unknown or not visible to the caller |
| `DLV_MEAL_NOT_FOUND` | 404 | no | Meal has no delivery record |
| `DLV_MEAL_ALREADY_RESOLVED` | 409 | no | Ops fail on a meal that already has an outcome |
| `DLV_BOX_NOT_FOUND` | 404 | no | Unknown `boxId` |
| `DLV_BOX_CODE_TAKEN` | 409 | no | `boxCode` already registered |
| `DLV_BOX_STATE_INVALID` | 409 | no | Transition not allowed (BR-62) |
| `DLV_PHOTO_NOT_FOUND` | 404 | no | Unknown `photoKey` or not the caller's |

Per-mark rejection reasons (data, not HTTP errors) are listed in 2.3.

### 2.2 GET /api/v1/delivery/rider/tasks
- Type: HTTP, `@Roles('rider')`. Purpose: the rider's pickups (kitchens), drops (customers) and box collections for a date (REQ-030, REQ-050).
- Inputs: query `date` (BusinessDate, default today).
- Outputs: 200 `{ "items": RiderTask[], "planVersion": number|null, "serverTime": Instant }`, header `ETag: "<planVersion>"`. Plain list, no cursor (bounded by the plan, OQ-90). `items` ordered by route `ordinal`, then `seq`. Empty `items` and `planVersion: null` when no plan or no route for this rider. Shape in 4.1.
- Errors: 400 `PLT_VALIDATION_FAILED` (bad date).
- Preconditions / postconditions: only tasks of routes whose `rider_id` is the caller; a task the caller lost to another rider mid-day is not listed (marks for it are still accepted, BR-21). Updates `rider_presence.last_seen_at` (BR-52).
- Idempotency / side effects: read-only apart from presence.
- Covers: REQ-030, REQ-050, REQ-054.

### 2.3 POST /api/v1/delivery/rider/marks (offline-sync-safe batch)
- Type: HTTP, `@Roles('rider')`. NOT `@Idempotent()`: dedupe is by `markId` (BR-33; OQ-96). The `Idempotency-Key` header is accepted and ignored.
- Purpose: record rider marks, possibly hours after they were made on the phone (REQ-031, 032, 034, 051, 052, 036, 050; NFR-002).
- Inputs: body `{ "deviceSentAt"?: Instant, "deviceId"?: string(1..64), "appVersion"?: string(1..32), "marks": Mark[1..100] }`; `Mark` (4.2): `markId` (`mrk_`, client generated with `newId('mrk')`), `type` in `pickup | delivery | reception_handover | box_collected | box_returned | delivery_failed` (`delivery_failed` is an addition to the catalogue, OQ-92, OQ-98), `taskRef { taskId, mealIds?[] }`, `markedAtDevice` (Instant), optional `photoRef`, `photoPending`, `receiverName` (1..80), `boxIds[]` (1..20), `failureReason`, `note` (<=200). Unknown fields are rejected per mark with `invalid_payload`.
- Outputs: 200 always when the body is well-formed:
```json
{ "results": [ { "markId": "mrk_...", "status": "recorded", "effect": "applied", "flags": [],
                 "effectiveAt": "2026-12-18T07:14:30.000Z", "receivedAt": "2026-12-18T07:44:30.120Z" } ],
  "serverTime": "2026-12-18T07:44:30.130Z" }
```
  `results` has the same length and order as the request. `status`: `recorded` (stored, whether or not it changed state), `duplicate` (same `markId` and same content already stored; adds `originalStatus: 'recorded'|'rejected'`), `rejected` (deterministic validation failure, with `reason`; the mark is stored for diagnostics unless the reason is `markid_reused`). `effect` (on `recorded`): `applied` (changed at least one subject), `superseded` (an earlier valid mark already decided every subject; this one is kept and flagged), `none` (no state effect, e.g. photo-only evidence). `flags` vocabulary in 4.2.
- Rejection reasons: `invalid_payload`, `unsupported_type`, `unknown_task`, `task_not_assigned`, `type_task_mismatch`, `meal_not_in_task`, `unknown_box`, `evidence_required`, `failure_reason_required`, `markid_reused`.
- Errors (whole request): 400 `PLT_VALIDATION_FAILED` (body not JSON object, `marks` missing/empty, `deviceSentAt` not an Instant); 400 `DLV_BATCH_TOO_LARGE`; 401/403 platform; 500/503 platform (nothing from the batch is committed; the client keeps its marks and retries).
- Preconditions / postconditions: one transaction per request (BR-49). After a 200, every mark in the request is stored exactly once under its `markId` (unless `markid_reused`) and will never be deleted by delivery. Rules: BR-30 to BR-52, time rules BR-53 to BR-58.
- Idempotency / side effects: sending the same batch any number of times, in any order, together with other batches, yields the same stored marks and the same stage times (BR-35, BR-39). Side effects per applied mark: `meal_stage` update, events (2.17), JobQueue jobs `delivery.post_meal_outcome`, `delivery.box_deposit_request`, `delivery.box_deposit_release`, optional ops alerts (BR-41, BR-70), presence update.
- Covers: REQ-031, REQ-032, REQ-034, REQ-036, REQ-038, REQ-050, REQ-051, REQ-052, NFR-002.

### 2.4 GET /api/v1/delivery/rider/marks/status
- Type: HTTP, `@Roles('rider')`. Purpose: let the app resolve "saved on phone" vs "recorded" when a POST response was lost or the app restarted (REQ-033 UI is rider-app).
- Inputs: query `ids` comma-separated `mrk_` IDs, 1..100.
- Outputs: 200 `{ "items": [ { "markId", "status": "recorded"|"rejected"|"unknown", "reason"?, "effect"?, "flags"?, "receivedAt"?, "effectiveAt"?, "photoStatus"?: "none"|"pending"|"attached" } ] }`, same order as `ids`. `unknown` means the server has never stored that ID (the app keeps showing "saved on phone"). Another rider's mark IDs also read `unknown`.
- Errors: `DLV_TOO_MANY_IDS`; 400 `PLT_VALIDATION_FAILED` (malformed ID).
- Preconditions / postconditions: reflects committed state only; a mark is visible here the moment its POST commits. Updates presence.
- Idempotency / side effects: read-only.
- Covers: REQ-033 (server side), REQ-032, NFR-002.

### 2.5 POST /api/v1/delivery/rider/photos
- Type: HTTP, `@Roles('rider')`, `@Idempotent()`. Purpose: presigned upload URL for a reception photo (REQ-034).
- Inputs: body `{ "markId": "mrk_...", "contentType": "image/jpeg"|"image/png"|"image/webp", "sizeBytes": int 1..5242880 }`. `markId` is the client's mark ID; the mark may not have synced yet.
- Outputs: 201 `{ "photoKey": string, "uploadUrl": string, "expiresAt": Instant }` from `ObjectStorage.createUploadUrl({ purpose: 'reception_photo', contentType, maxBytes })`; row `photo` (`issued`).
- Errors: 400 `PLT_VALIDATION_FAILED` (type or size); 503 `PLT_UNAVAILABLE`.
- Preconditions / postconditions: rider-only; a mark that already exists must belong to the caller (else 404 `PLT_NOT_FOUND`).
- Idempotency / side effects: a retry with a new `Idempotency-Key` issues a new key; old issued rows stay `issued` and are purged after 7 days.
- Covers: REQ-034.

### 2.6 POST /api/v1/delivery/rider/photos/{photoKey}/confirm
- Type: HTTP, `@Roles('rider')`. Purpose: tell the server the upload finished, so the photo attaches to its mark.
- Inputs: path `photoKey`. Outputs: 200 `{ "photoKey", "markId", "attached": boolean }` (`attached` false when the mark has not synced yet; it attaches when the mark arrives, BR-48).
- Errors: `DLV_PHOTO_NOT_FOUND`. Idempotency: naturally idempotent (second call returns the same 200).
- Covers: REQ-034.

### 2.7 PUT /api/v1/delivery/rider/heartbeat
- Type: HTTP, `@Roles('rider')`. Purpose: presence and unsynced-mark report for REQ-054 (added to the catalogue, OQ-98).
- Inputs: body `{ "deviceSentAt": Instant, "unsyncedMarkCount": int 0..10000, "oldestUnsyncedMarkedAt"?: Instant, "appVersion"?: string }`. App sends it every `delivery.heartbeatSeconds` (default 120, client-visible config) while it has network.
- Outputs: 200 `{ "serverTime": Instant, "planVersion": number|null }` (`planVersion` of today's plan for this rider so the app can refetch tasks).
- Errors: `PLT_VALIDATION_FAILED`. Idempotency: overwrites presence; naturally idempotent. Side effects: BR-70 (unsynced rule).
- Covers: REQ-054.

### 2.8 GET /api/v1/delivery/ops/routes
- Type: HTTP, `@Roles('ops')`. Purpose: view the system-proposed (and adjusted) plan (REQ-055, REQ-056).
- Inputs: query `date` (BusinessDate, required).
- Outputs: 200 `Plan` (4.3), header `ETag: "<version>"`.
- Errors: `DLV_PLAN_NOT_FOUND`.
- Covers: REQ-055, REQ-056.

### 2.9 PUT /api/v1/delivery/ops/routes
- Type: HTTP, `@Roles('ops')`. Purpose: adjust the plan (REQ-056).
- Inputs: query `date`; header `If-Match: "<version>"` (required); body `{ "reason": string 5..500, "operations": Operation[1..100] }` where `Operation` is one of
  `{ "op": "assign_rider", "routeId", "riderId": usr_|null }`,
  `{ "op": "move_drop", "taskId", "toRouteId", "beforeTaskId"?: tsk_ }`,
  `{ "op": "reorder", "routeId", "taskIds": tsk_[] }`,
  `{ "op": "create_route", "riderId"?: usr_ }`.
  Operations apply in order; `move_drop` and `assign_rider` may reference a route created earlier in the same request through `"routeId": "new:<n>"` (n = 1-based index of the `create_route` among operations).
- Outputs: 200 the updated `Plan`, `ETag` = new version.
- Errors: 428 `PLT_PRECONDITION_REQUIRED`; 412 `PLT_PRECONDITION_FAILED` (stale version); `DLV_PLAN_NOT_FOUND`; `DLV_TASK_NOT_FOUND`; `DLV_NOT_A_RIDER`; `DLV_ROUTE_INVALID` (`details[i].code` in `task_locked | meal_already_picked_up | pickup_after_drop | not_a_permutation | route_not_found | not_a_drop_task`).
- Preconditions / postconditions: all-or-nothing (BR-18); routes left with no open tasks become `cancelled` at the end of the request; version +1; `adjusted = true`.
- Idempotency / side effects: guarded by `If-Match` (a replay gets 412). Writes `route_change` and audit `delivery.plan.adjusted` (before/after route summary, `reason`), publishes `delivery.plan.adjusted`, maintains `task_assignment` history.
- Covers: REQ-056.

### 2.10 PUT and GET /api/v1/delivery/ops/roster
- Type: HTTP, `@Roles('ops')`. Purpose: which riders work a date (route proposal input; rider count is OQ-32).
- `GET ?date` -> 200 `{ "date", "riderIds": usr_[], "source": "ops"|"carried_forward"|"none", "riders": [{ "riderId", "displayName" }] }`.
- `PUT ?date` body `{ "riderIds": usr_[0..200] }` -> 200 same shape. Replaces the date's roster. Date must be today or later (400 `PLT_VALIDATION_FAILED` otherwise). Every ID validated through `IdentityService.getUsers`: role `rider` and `status: 'active'`, else `DLV_NOT_A_RIDER`. Changing the roster does not change an existing plan (use PUT routes). Audit `delivery.roster.set`.
- Covers: REQ-055.

### 2.11 POST /api/v1/delivery/ops/routes/generate
- Type: HTTP, `@Roles('ops')`, `@Idempotent()`. Purpose: run the route proposal now (first run, or redo).
- Inputs: body `{ "date": BusinessDate, "riderIds"?: usr_[], "force"?: boolean }`. `riderIds` overrides the roster for this run (and is saved as the date's roster).
- Outputs: 201 `Plan` (4.3).
- Errors: `PLT_NOT_A_WORKING_DAY`; `DLV_ORDER_BOOK_NOT_FINAL`; `DLV_NO_RIDERS`; `DLV_NOT_A_RIDER`; `DLV_PLAN_EXISTS` (plan exists and (`force` false, or any mark exists for the date)); `PLT_UNAVAILABLE` (orders unreachable).
- Preconditions / postconditions: with `force: true` and no marks for the date, the existing plan's routes and tasks are replaced (old ones `cancelled`, history kept), `generated_by` is the ops user. Algorithm 3.A.
- Idempotency / side effects: same as the job (2.16); audit `delivery.plan.generated`; event `delivery.plan.generated`.
- Covers: REQ-055.

### 2.12 GET /api/v1/delivery/ops/boxes/unreturned
- Type: HTTP, `@Roles('ops')`. Purpose: boxes not yet back at a kitchen (REQ-037).
- Inputs: query `customerId?`, `overdueOnly?` (boolean), `limit`, `cursor` (platform pagination).
- Outputs: 200 `Page<UnreturnedBox>` (4.4) ordered by `sinceAt` ascending (oldest first), tie-break `boxId`.
- Covers: REQ-035, REQ-037.

### 2.13 Box administration (ops)
- `POST /api/v1/delivery/ops/boxes` (`@Idempotent()`): body `{ "boxes": [{ "boxCode": string 1..32 }] 1..100 }`; creates boxes `at_kitchen`, custody `kitchen`, no kitchen; 201 `{ "items": Box[] }` (QR label content = `boxId`). `DLV_BOX_CODE_TAKEN` on a duplicate code (nothing created).
- `GET /api/v1/delivery/ops/boxes?state&customerId&limit&cursor`: `Page<Box>`.
- `POST /api/v1/delivery/ops/boxes/{boxId}/assign` (`@Idempotent()`): body `{ "customerId": usr_, "reason": string 5..500 }`; manual custody correction (for example a pilot box); same effects as BR-60; audit `delivery.box.assigned_manually`.
- `POST /api/v1/delivery/ops/boxes/{boxId}/mark-lost` (`@Idempotent()`): body `{ "reason": string 5..500 }`; `with_customer` or `returned` -> `lost`; releases deposit with `reason: 'lost'` (BR-63); `DLV_BOX_STATE_INVALID` if already lost or at kitchen; audit `delivery.box.marked_lost`.
- Errors: `DLV_BOX_NOT_FOUND`, `DLV_BOX_STATE_INVALID`. Covers: REQ-035, REQ-049, REQ-037.

### 2.14 GET /api/v1/delivery/ops/riders/status
- Type: HTTP, `@Roles('ops')`. Purpose: ops see which riders are online, progressing or silent (REQ-054).
- Inputs: query `date` (default today). Outputs: 200 `{ "items": RiderStatus[], "serverTime" }` (4.5) for every rider with a route that date.
- Covers: REQ-054.

### 2.15 Stage and mark inspection (ops)
- `GET /api/v1/delivery/ops/meals/{mealId}/stages` -> 200 `MealStages` (4.6): `readyAt`, `pickedUpAt`, `deliveredAt`, `outcome`, `handoverKind`, `sources` (device time, server receive time, skew, flags, markId, rider for each stage), all marks for the meal, fault decision if any. `DLV_MEAL_NOT_FOUND`. Covers REQ-038, REQ-020, NFR-005.
- `GET /api/v1/delivery/ops/marks/flagged?date&limit&cursor` -> `Page<FlaggedMark>`: marks of that business date with any of the flags `superseded`, `task_reassigned`, `box_custody_conflict`, `time_in_future`, `clock_skew_corrected`, `very_old`, `time_order_violation`, `no_pickup_mark`, `meal_cancelled`, `box_not_with_customer`, `box_not_in_transit`. Newest first.
- `GET /api/v1/delivery/ops/marks/{markId}/photo-url` -> 200 `{ "url", "expiresAt" }` via `ObjectStorage.createDownloadUrl`; 404 `PLT_NOT_FOUND` when the mark has no attached photo.
- `POST /api/v1/delivery/ops/meals/{mealId}/fail` (`@Idempotent()`): body `{ "reason": 'customer_unreachable'|'reception_refused'|'address_unusable'|'other', "note": string 5..500 }`; declares a meal not delivered (BR-76); `DLV_MEAL_NOT_FOUND`, `DLV_MEAL_ALREADY_RESOLVED`; audit `delivery.meal.failed_by_ops`.
- Covers: REQ-038, REQ-020, REQ-009 (supports), NFR-005.

### 2.16 Scheduled jobs (platform `JobRunner`)
All handlers are idempotent per tick (platform 2.16). All do nothing outside working days (`BusinessCalendar.isWorkingDay(today)`), except where stated.
| Job name | Schedule | Behaviour |
|----------|----------|-----------|
| `delivery.route_generate` | `everySeconds: 60`, `catchUp: 'latest'` | BR-1; generates the plan for today when due |
| `delivery.lateness_sweep` | `everySeconds: delivery.sweepSeconds` (60) | BR-67 to BR-69 |
| `delivery.day_close` | `everySeconds: 60` (acts once per date when `now >= atLocalTime(today, delivery.dayCloseTime)` and the date is not closed) | BR-75, fault decisions BR-78 |
| `delivery.metrics_refresh` | `everySeconds: 60` | Recomputes `dabba_delivery_meals_on_time_ratio{date}` (BR-73) for today and the previous working day |
Job-queue workers: `delivery.post_meal_outcome`, `delivery.box_deposit_request`, `delivery.box_deposit_release`, `delivery.post_compensation` (R2).
- Covers: REQ-053, REQ-054, REQ-055, REQ-020, NFR-005.

### 2.17 Events published (platform envelope, `schemaVersion: 1`)
Payload types in 4.7. Aggregate type in brackets.
| Event | Aggregate | Published when | Consumers (expected) |
|-------|-----------|----------------|----------------------|
| `delivery.meal.picked_up` | meal | a pickup mark is applied to a meal (first time only) | orders |
| `delivery.meal.delivered` | meal | a `delivery` or `reception_handover` mark is applied | orders, billing (may) |
| `delivery.meal.failed` | meal | `delivery_failed` mark applied, ops fail, or day-close auto-fail | orders |
| `delivery.meal.late_detected` | meal | first detection of pickup lateness or delivery lateness for a meal (once per meal and kind) | ops views |
| `delivery.box.assigned` | box | box custody goes to a customer | billing (may) |
| `delivery.box.collected` | box | empty collected from the customer | |
| `delivery.box.returned` | box | box handed back at a kitchen | |
| `delivery.box.lost` | box | ops mark lost | |
| `delivery.rider.offline_detected` | rider | BR-69 | |
| `delivery.mark.sync_overdue` | rider | BR-70 | |
| `delivery.mark.conflict_flagged` | mark | a mark is stored `superseded` with a different rider or a different completion type (BR-41) | |
| `delivery.plan.generated`, `delivery.plan.adjusted` | plan (date) | generation, adjustment | |
| `delivery.fault.decided` | meal | BR-78 (Release 2) | billing |
Each event is published in the same transaction as its cause (so a rolled back batch publishes nothing). `causationId` is set automatically when published from a handler.
- Covers: REQ-038, REQ-053, REQ-054, REQ-020, NFR-002.

### 2.18 Events consumed
Consumer IDs `delivery.<handler>`; all handlers idempotent (platform 2.15) and order-tolerant: they re-read the meal with `OrdersService.getMeal(mealId)` and use only `mealId`, `cookId`, `date`, `readyAt` from the payload.
| Event | Handler effect |
|-------|----------------|
| `orders.meal.ready {mealId, cookId, date, readyAt}` | upsert `meal_stage.ready_at` = `readyAt` if null (first wins), `ready_event_id`; stage source `cook_app` (BR-43) |
| `orders.meal.scheduled` | BR-24 (insert into an existing plan for today or later) |
| `orders.meal.cancelled` | BR-22 |
| `orders.meal.substituted {mealId, fromCookId, toCookId, date}` | BR-23 |
No `catalog.*` events are consumed in v1 (kitchen location is read at generation time).
- Covers: REQ-038, REQ-055, REQ-056.

### 2.19 Service functions (other modules call)
- `DeliveryService.getStageTimes(mealId: string): Promise<{ readyAt?: Instant, pickedUpAt?: Instant, deliveredAt?: Instant, sources: { ready?: StageSource, pickedUp?: StageSource, delivered?: StageSource } }>`; `StageSource { kind: 'cook_app'|'rider_mark'; markId?, riderId?, markedAtDevice?, receivedAt, effectiveAt, flags[] }`. Unknown meal -> all fields absent, `sources: {}` (no throw). Covers REQ-038, REQ-020.
- `DeliveryService.listUnreturnedBoxes(): Promise<Box[]>`: all boxes in state `with_customer` or `returned` (unpaged; bounded by the box inventory). Covers REQ-037.
- Calls delivery makes: `OrdersService.listMealsForDate`, `OrdersService.getMeal`; `CatalogService.getCookProfile`, `getTravelMinutes`, `geocode`, `getDish`; `IdentityService.getUsers`; `BillingService.recordMealOutcome`, `requestBoxDeposit`, `releaseBoxDeposit`, `recordCompensation` (R2); `NotificationsService.raiseOpsAlert` and `NotificationsService.resolveOpsAlert({dedupeKey, reason?, note?})` (added by the notifications spec; delivery uses it to close `pickup_late`, `delivery_late`, `rider_offline` and `mark_unsynced` alerts when the condition clears; resolves OQ-98 part b); all per contracts catalogue (section 5) plus that addition.

## 3. Behaviour rules
Numbered, testable. Values in `code` are exact. "Date" means BusinessDate. Example date used below: Friday `2026-12-18` (window end 12:30 IST = `2026-12-18T07:00:00.000Z`, cut-off 06:30 IST = `2026-12-18T01:00:00.000Z`).

### 3.A Route proposal (REQ-055)
- BR-1: Job `delivery.route_generate` generates the plan for today at the first tick where `now >= cutOffAt(today) + delivery.routeGenerationDelayMinutes` (default 15: `2026-12-18T01:15:00.000Z`) and no plan row exists. With three instances running, exactly one plan row, one set of routes and one `delivery.plan.generated` event result. Before that instant no plan is created. A failed attempt is retried at the next tick.
- BR-2: No plan is generated for a non-working day (Saturday, Sunday, holiday).
- BR-3: Input meals = `OrdersService.listMealsForDate(date, { states: delivery.deliverableMealStates })` (default `["scheduled","ready","substituted_in"]`, OQ-97). Conservation: number of distinct meals in non-removed `task_meal` rows of drop tasks + number in `plan.unassigned` = number of input meals; every assigned meal is in exactly one pickup task and one drop task.
- BR-4: Grouping. A drop stop is the set of input meals with the same `customerId` and the same normalised delivery address key (lower-cased, whitespace-collapsed `line1|line2|area|pincode`); one drop task per stop. One pickup task per (route, `cookId`).
- BR-5: Rider list = `rider_roster` rows of the date sorted by `riderId` ascending. If none and `delivery.rosterCarryForward` is true, the roster of the most recent earlier date that has one is used (`source: carried_forward`) and saved for this date. If still none: job creates no plan and logs ERROR; the manual endpoint returns `DLV_NO_RIDERS`.
- BR-6: Location resolution: kitchen point = `CatalogService.getCookProfile(cookId).kitchenAddress.geo`, else `CatalogService.geocode(kitchenAddress)`; drop point = `meal.deliveryAddress.geo`, else `geocode(deliveryAddress)`. A meal whose drop point cannot be resolved goes to `plan.unassigned` with reason `no_drop_location`; all meals of a cook whose kitchen cannot be resolved go there with `no_kitchen_location`. With an empty roster all meals are `no_riders`.
- BR-7 (assignment algorithm `sweep-nn-1`): let S = drop stops with a point, `total` = their meal count, K = min(number of riders, |S|). (1) centroid = arithmetic mean of stop latitudes and longitudes; (2) angle of a stop = `atan2(lat - cLat, lng - cLng)` normalised to [0, 2pi), rounded to 9 decimals; (3) sort stops by (angle, distance to centroid by haversine ascending, stopKey ascending), then rotate the circular list to start just after the largest gap between consecutive angles (first of equal gaps wins); (4) walk the rotated list adding stops to the current sector s (0-based); close sector s (for s < K-1) when cumulative meals >= `ceil(total * (s+1) / K)` and the stops left are at least the sectors left; the last sector takes the rest; (5) sector s goes to rider s in roster order (riderId ascending). Maps is not used in this step.
- BR-8: When every stop has one meal each route has `floor(total/K)` or `ceil(total/K)` meals; in general no route exceeds `ceil(total/K) + maxMealsInOneStop` meals and no route is empty. Bag capacity is not modelled (OQ-90).
- BR-9: Determinism: running `proposeRoutes` twice on identical meals, roster, coordinates and config returns identical route membership, task order, `seq` and assignment (ETAs excluded).
- BR-10: Pickup order in a route: nearest-neighbour by haversine distance starting at the kitchen with the most meals in that route (ties: lowest `cookId`), then repeatedly the nearest unvisited kitchen (ties: lowest `cookId`). All pickups precede all drops (`seq` 1..p for pickups, p+1.. for drops).
- BR-11: Drop order: nearest-neighbour by haversine starting from the last pickup kitchen, then the nearest unvisited drop stop (ties: lowest `stopKey`).
- BR-12: Planned times (informational): the last drop's `planned_at` = `deliveryWindowEnd(date) - delivery.routeMarginMinutes` (default 10 min: `12:20 IST`). Walking backwards, each earlier stop's `planned_at` = next stop's `planned_at` - leg minutes (from `CatalogService.getTravelMinutes(from, to)` for consecutive stops only) - service minutes of the earlier stop (`delivery.pickupServiceMinutes` 5, `delivery.dropServiceMinutes` 3). Route `planned_start_at` = first pickup `planned_at`, `planned_end_at` = last drop `planned_at`.
- BR-13: If a `getTravelMinutes` call fails or times out (3 s), that leg uses haversine km x `delivery.detourFactor` (1.4) / `delivery.fallbackSpeedKmh` (20) x 60 minutes, rounded up to a whole minute, and the route gets `eta_estimated = true`. Assignment and ordering are unaffected.
- BR-14: `feasible = false` for a route whose `planned_start_at` is earlier than `atLocalTime(date, delivery.earliestPickupTime)`; when that key is unset every route is feasible. Infeasible routes are still created and shown to ops.
- BR-15: Maps, orders, catalog and geocoding calls happen before the persistence transaction opens (platform UnitOfWork rule). If a plan for the date appears before persistence, the proposal is discarded.
- BR-16: Manual generate (2.11) before `cutOffAt(date)` returns `DLV_ORDER_BOOK_NOT_FINAL`. If a plan exists: without `force` -> `DLV_PLAN_EXISTS`; with `force` and at least one mark stored for the date -> `DLV_PLAN_EXISTS` (`details[0].code = 'marks_exist'`); with `force` and no marks the old routes/tasks are set `cancelled`, new ones created, `version` continues from the old value + 1, `adjusted` resets to false.

### 3.B Ops adjustment and incremental changes (REQ-056)
- BR-17: `GET /ops/routes` returns `ETag: "<plan.version>"`; `PUT` without `If-Match` returns 428, with a stale value 412.
- BR-18: A `PUT` applies all operations or none. One invalid operation fails the request with `DLV_ROUTE_INVALID` and `details[i]` naming the operation index; nothing is persisted.
- BR-19: Operation rules. `assign_rider`: rider must pass the BR-5 check (`active`, role `rider`) or be `null` (unassigned route, invisible to riders); a rider may hold several routes. `move_drop`: task must be an open `drop` task; none of its meals may have an applied pickup effect (`meal_already_picked_up`); its meals move to the target route; the target route gets a pickup task for each meal's cook (created and placed after the route's last pickup if missing); source pickup tasks left without open meals become `cancelled`; `beforeTaskId` must be a drop task of the target route, else the drop is appended last. `reorder`: `taskIds` must be a permutation of the route's open (not `done`, not `cancelled`) tasks (`not_a_permutation`) and every drop must come after the pickup tasks of all its meals (`pickup_after_drop`). Tasks with status `done` or `partial` cannot be moved or reordered (`task_locked`). `create_route`: new empty route with the next `ordinal`.
- BR-20: After a successful `PUT`: `plan.version` is increased by exactly 1, `adjusted = true`, one `route_change` row per operation, one audit entry `delivery.plan.adjusted` with `reason`, one event `delivery.plan.adjusted`; routes with no open task are `cancelled`; planned times are recomputed for changed routes (BR-12) after commit by a background job (the response carries the previous times with `plannedStale: true`).
- BR-21: When a task's rider changes, `task_assignment` closes the old row (`to_at` = now) and opens a new one. A mark from a rider who held the task at any time is accepted (`task_reassigned` flag if not the current rider); from any other rider it is rejected `task_not_assigned`.
- BR-22: `orders.meal.cancelled`: the meal is removed (`removed_at`, reason `meal_cancelled`) from its open tasks, a task with no meals left becomes `cancelled`, `plan.version` +1, `route_change` kind `system_remove`. If the meal already has an applied pickup or completion effect nothing is removed and `meal_stage.cancelled = true` (BR-46).
- BR-23: `orders.meal.substituted`: if the meal has not been picked up, it is removed from the old kitchen's pickup task (task `cancelled` when empty) and added to a pickup task for `toCookId` in the same route (created after the route's last pickup when missing); `meal_stage.cook_id` updated; `plan.version` +1. If it was already picked up, only `cook_id` is corrected and the event is logged at WARN.
- BR-24: `orders.meal.scheduled` for a date with a plan that is today or later and a meal not yet in the plan: if a drop stop with the same stop key exists the meal joins it; otherwise the meal is placed in the route that contains the geographically nearest existing drop stop by haversine (ties: lowest route `ordinal`), appended as a new drop task at the end of that route, with the pickup rule of BR-23. If the plan has no routes the first roster rider gets a new route; if no riders the meal goes to `unassigned` (`no_riders`). With no plan for the date nothing happens (BR-1 will include it).
- BR-25: All three handlers are idempotent: a replayed event changes nothing and does not bump `plan.version`.

### 3.C Rider tasks (REQ-030, REQ-050)
- BR-26: `GET /rider/tasks` returns only tasks of non-cancelled routes assigned to the caller on that date. Task `status` is `open` (no meal handled), `partial` (some meals handled), `done` (all meals handled), `cancelled` (not listed). For a pickup task a meal is handled by an applied `pickup` effect; for a drop by an applied `completion` effect.
- BR-27: A drop task carries `collectBoxes` = boxes with `state = with_customer` and `customer_id` = the stop's customer at request time (REQ-050); a pickup task carries `returnBoxes` = boxes with `custody = rider` and `holder_rider_id` = the caller. A customer who holds a box but has no delivery that day gets no collection (collection happens on the next delivery).
- BR-29: Tasks for a date are available to riders as soon as the plan exists (BR-1) and always reflect the current `plan.version`; a rider with no route that date gets `items: []`, `planVersion: null`; `planVersion` increases whenever any route of the date changes.
- BR-28: Drop tasks expose `recipientName` (first word of identity `displayName`) and the address; never a phone number or dietary data.

### 3.D Mark ingestion, conflicts and stage times (REQ-031, 032, 034, 038, 051, 052; NFR-002)
- BR-30: `marks` length 0 or missing -> 400 `PLT_VALIDATION_FAILED`; length > `delivery.marksMaxBatchSize` (100) -> 400 `DLV_BATCH_TOO_LARGE`; otherwise HTTP 200 with `results` of equal length and order.
- BR-31: Content hash = SHA-256 of the canonical JSON (sorted keys, no whitespace) of the mark object as received. `markId` must match `^mrk_[0-9A-HJKMNP-TV-Z]{26}$`, else `invalid_payload`.
- BR-32: If the same `markId` appears twice in one batch the first is processed and the second returns `duplicate`.
- BR-33: If a stored mark has the same `markId`: same rider and same hash -> `duplicate` with `originalStatus`; same rider but different hash, or another rider -> `rejected` with `markid_reused`, nothing stored, WARN log. Dedupe does not expire (no TTL).
- BR-34: Processing order inside a batch: ascending (`markedAtDevice`, index in the array); ties by index. Order across batches is the order of commit.
- BR-35: Replay safety (NFR-002): for any set of marks, any partition into batches, any order, any number of resends, and with failures injected before or after commit, the final set of stored marks, their effects and the resulting stage times are identical to a single in-order delivery, provided no two marks contest the same subject; when marks contest a subject the winner is the first committed (BR-39) and the others are present and flagged.
- BR-36: Type rules (task kind, required and allowed fields; any other field present -> `invalid_payload`):
  | type | task kind | required | allowed extra |
  |------|-----------|----------|---------------|
  | `pickup` | pickup | - | `mealIds`, `note` |
  | `delivery` | drop | - | `mealIds`, `boxIds`, `photoRef`, `receiverName`, `note` |
  | `reception_handover` | drop | one of `photoRef`, `receiverName`, `photoPending: true` | `mealIds`, `boxIds`, `note` |
  | `delivery_failed` | drop | `failureReason` in `customer_unreachable | reception_refused | address_unusable | other` | `mealIds`, `note` |
  | `box_collected` | drop | `boxIds` (1..20) | `note` |
  | `box_returned` | pickup | `boxIds` (1..20) | `note` |
  Common required: `markId`, `type`, `taskRef.taskId`, `markedAtDevice`. A task of the wrong kind -> `type_task_mismatch`; missing evidence -> `evidence_required` (empty or whitespace-only `receiverName` counts as missing); missing `failureReason` -> `failure_reason_required`; a `mealIds` entry not in the task -> `meal_not_in_task`; unknown task -> `unknown_task`; unknown `boxIds` entry -> `unknown_box`; task not held by the caller (BR-21) -> `task_not_assigned`. A rejected mark is stored with status `rejected` and its reason, and has no effect.
- BR-37: `mealIds` omitted means all meals of the task that do not yet have an applied effect of the mark's class; `[]` is `invalid_payload`.
- BR-38: Effect classes and subjects: `pickup` -> class `pickup`, subject = each meal; `delivery`, `reception_handover`, `delivery_failed` -> class `completion`, subject = each meal; `box_collected` -> class `box_collect`, subject = each box; `box_returned` -> class `box_return`, subject = each box; boxes on `delivery`/`reception_handover` -> class `box_assign`, subject = each box.
- BR-39: First valid mark wins. For each subject and class the first mark committed with a valid effect gets `effect = applied` (the database enforces one applied effect per subject and class). Any later valid mark for the same subject and class is stored, gets `effect = superseded`, `conflict_with` = the winner's `markId`, flag `superseded`. The result `effect` of a mark is `applied` if at least one subject was applied, else `superseded`; a mark that only adds evidence has `none`. A completion is also `superseded` when `meal_stage.outcome` is already set (ops-declared failure or day-close auto-fail, BR-75, BR-76), checked under the meal row lock. Nothing is deleted or overwritten.
- BR-40: A `completion` conflict between different types (for example `delivery` then `delivery_failed`) is resolved the same way: the first committed completion wins, the other is `superseded`.
- BR-41: A superseded mark from a different rider than the winner, of a different completion type, or against a system outcome (ops-declared failure, day close), publishes `delivery.mark.conflict_flagged` and raises an ops alert (interim use of type `mark_unsynced`, subject `{kind:'mark', id}`, `params.kind = 'conflict'`, dedupeKey `mark_conflict:<markId>`, severity `warning`; OQ-98). A superseded mark of the same type from the same rider (a repeated tap) raises nothing.
- BR-42: Out-of-order marks are never rejected for ordering: a `completion` before any `pickup` is applied with flag `no_pickup_mark` (and `picked_up_at` stays empty until a pickup mark arrives); a `pickup` whose `effectiveAt` is after the meal's `delivered_at` is applied with flag `time_order_violation`; a mark on a cancelled meal is applied with flag `meal_cancelled`.
- BR-43: Stage times: `ready_at` = `readyAt` of the first `orders.meal.ready` (source `cook_app`); `picked_up_at` = `effective_at` of the applied `pickup` effect; `delivered_at` = `effective_at` of the applied `completion` effect of type `delivery` or `reception_handover` (`handover_kind` `customer` or `reception`); a `delivery_failed` completion sets `outcome = failed`, `delivered_at` stays empty. Device time, server receive time and skew are stored per mark and returned in `sources`.
- BR-44: Event rules: `delivery.meal.picked_up` once per meal when its pickup effect is applied; `delivery.meal.delivered` once per meal when a delivering completion is applied (`onTime = DeliveryCalendar.isDeliveredOnTime(date, deliveredAt)`, `lateByMinutes = max(0, ceil((deliveredAt - windowEnd)/60000))`); `delivery.meal.failed` once per meal when a failing completion is applied. Superseded marks publish no stage event.
- BR-45: In the same transaction as an applied delivering completion the module enqueues `delivery.post_meal_outcome {mealId, outcome:'delivered'}`; for a failing completion `{mealId, outcome:'not_delivered'}`. The worker calls `BillingService.recordMealOutcome({ mealRef: { subscriptionId, customerId, cookId, date, mealId }, outcome, mealPricePaise, idempotencyKey: 'dlv-outcome:<mealId>:<outcome>' })` using `OrdersService.getMeal(mealId)`; `mealPricePaise` = `meal.pricePaise` when orders provides it, else `CatalogService.getDish(meal.dishId).pricePaise` (OQ-97). Failures retry with JobQueue backoff (default 5 attempts: 10, 60, 300, 900 s); after the last attempt ERROR and `dabba_delivery_outcome_post_failures_total`; mark processing is never affected.
- BR-46: No outcome job is enqueued for a meal with `cancelled = true`; the flag `meal_cancelled` stays visible to ops.
- BR-47: A `reception_handover` is a delivery for all purposes (stage `delivered_at`, `delivered` event, outcome `delivered`), with `handover_kind = reception`. `receiverName` is trimmed, 1..80 characters.
- BR-48: Photos: a photo row binds `photoKey` to a `markId`. On `confirm`, or when the mark arrives, if both a mark with that `markId` and a confirmed photo exist the mark's `photoRef` is set to the `photoKey`. A mark with `photoPending: true` whose photo never attaches stays valid (OQ-95); ops see `photoStatus: pending`. Only content types `image/jpeg`, `image/png`, `image/webp`, max 5 MB.
- BR-49: The whole batch is one database transaction. If any statement fails unexpectedly the response is 5xx and no mark of the batch is stored; per-mark `rejected` results are only for deterministic reasons.
- BR-50: Row locks: before processing, the transaction locks (`SELECT ... FOR UPDATE`) every `meal_stage` row and `box` row referenced by the batch in ascending ID order, so concurrent batches cannot deadlock.
- BR-51: Status endpoint: a stored mark of the caller reads `recorded` (with `effect`, `flags`) or `rejected` (with `reason`); anything else reads `unknown`; the answer reflects only committed rows.
- BR-52: Presence: every authenticated rider call (tasks, marks, status, photos, heartbeat) sets `rider_presence.last_seen_at = now` (written at most once per 30 s per rider); marks also set `last_sync_at`; the heartbeat sets `last_heartbeat_at`, `unsynced_count`, `oldest_unsynced_marked_at`.

### 3.E Device vs server time (NFR-002, REQ-038)
- BR-53: Every mark stores `marked_at_device`, `device_sent_at` (nullable), `received_at` (server `Clock.now()` when the request is handled, the same for all marks of the batch), `skew_ms`, `effective_at`, `time_flags`. `skewMs = received_at - device_sent_at` when `deviceSentAt` is present. Let T = `delivery.clockSkewToleranceSeconds` (120).
  1. If `deviceSentAt` is absent: `effective = markedAtDevice`, flag `no_device_clock_reference`.
  2. If `|skewMs| <= T`: `effective = markedAtDevice`.
  3. If `|skewMs| > T`: `effective = markedAtDevice + skewMs`, flag `clock_skew_corrected`.
  4. Afterwards, if `effective > received_at + T`: `effective = received_at`, flag `time_in_future`.
  5. If `effective < received_at - delivery.maxMarkAgeHours` (72 h): `effective` unchanged, flag `very_old`. No mark is ever rejected for its age or its time.
- BR-54: Worked cases. (a) `markedAtDevice 07:10:00Z`, `deviceSentAt 07:40:00Z`, `received 07:44:30Z`: skew +270 s > 120 s -> `effective 07:14:30Z`, `clock_skew_corrected`. (b) same mark, `received 07:41:30Z`: skew +90 s <= 120 s -> `effective 07:10:00Z`, no flag. (c) `markedAtDevice 08:00:00Z`, `deviceSentAt 07:00:00Z`, `received 07:00:10Z`: skew +10 s, `effective 08:00:00Z` > `received + 120 s` -> `effective 07:00:10Z`, `time_in_future`. (d) `deviceSentAt` absent -> `no_device_clock_reference`.
- BR-55: All lateness decisions (delivered on time, pickup late, fault decision, PT-08 metric) use `effective_at`; both device and server times remain available to ops in `GET /ops/meals/{id}/stages` and `GET /ops/marks/flagged`.
- BR-56: `effective_at` for a mark never changes after storage; a later mark with a better clock does not alter earlier ones.
- BR-57: `serverTime` is returned in the batch response, the tasks response and the heartbeat response so the app can display its offset to the server.
- BR-58: Boundary: `deliveredAt = 12:30:00.000 IST` is on time (`<=`), `12:30:00.001 IST` is late (platform `isDeliveredOnTime`).

### 3.F Steel boxes (REQ-035, 036, 037, 049, 050, 052)
- BR-59: Box states and custody: `at_kitchen` (custody `kitchen`), `with_customer` (custody `customer`), `returned` (custody `rider`, `holder_rider_id` set: customer handed the empty back, not yet at a kitchen), `lost`. A registered box starts `at_kitchen` with no kitchen.
- BR-60 (assign): an applied `box_assign` effect (boxes on a `delivery` or `reception_handover` mark, or ops assign) sets `state = with_customer`, `custody = customer`, `customer_id` = the drop task's customer, `holder_rider_id` null, `deposit_status = pending`, appends `box_event`, publishes `delivery.box.assigned {boxId, customerId, mealId?, markId?, source}`, enqueues `delivery.box_deposit_request {boxId, customerId}` (dedupeKey `box-dep-req:<boxId>:<state_version>`). If the box was `with_customer` of another customer: custody moves anyway, flag `box_custody_conflict`, alert as BR-41, no automatic deposit release. If the box was `lost`: assigned, flag `box_recovered`. If `delivery.maxBoxesPerCustomer` is set and the customer would hold more, the mark is applied with flag `over_limit` (OQ-91).
- BR-61 (collect, REQ-050, REQ-036): an applied `box_collect` effect on a box in state `with_customer` sets `state = returned`, `custody = rider`, `holder_rider_id` = marking rider, `customer_id = null`, `last_customer_id` = the customer, publishes `delivery.box.collected {boxId, customerId, riderId, collectedAt}`, and enqueues `delivery.box_deposit_release {boxId, reason:'returned'}`. If the box was not `with_customer` the effect is still applied with flag `box_not_with_customer` (state set as above; `last_customer_id` is set only if the box had a `customer_id`; the release job is enqueued only when `deposit_status` is `pending` or `requested`).
- BR-62 (return, REQ-052): an applied `box_return` effect on a box in state `returned` sets `state = at_kitchen`, `custody = kitchen`, `kitchen_cook_id` = the pickup task's `cook_id`, `holder_rider_id = null`, publishes `delivery.box.returned {boxId, cookId, riderId, returnedAt}`. A box in another state gets the same result with flag `box_not_in_transit`, except `lost`, which also gets `box_recovered`. Ops `mark-lost` is allowed only from `with_customer` or `returned`, else `DLV_BOX_STATE_INVALID`.
- BR-63 (lost): ops `mark-lost` sets `state = lost`, `custody = unknown`, publishes `delivery.box.lost`, and enqueues `delivery.box_deposit_release {boxId, reason:'lost'}`. Delivery never marks a box lost automatically; `delivery.boxLostAfterDays` (unset by default, OQ-14, OQ-91) only drives the `overdue` flag in the unreturned list.
- BR-64: Deposit jobs: `box_deposit_request` calls `BillingService.requestBoxDeposit({ customerId, boxId })` once per assignment, stores `deposit_id`, `deposit_status = requested`; on exhaustion of retries `deposit_status = failed`, ERROR, metric `dabba_delivery_box_deposit_failures_total`. `box_deposit_release` calls `BillingService.releaseBoxDeposit({ depositId, reason })`; if `deposit_id` is still null it retries (60 s) until the request job has stored it, then releases; success sets `deposit_status = released`. Both are idempotent: a stored `deposit_id` is never re-requested for the same assignment, a `released` status is never released again. A billing outage never blocks a mark.
- BR-65: Unreturned (REQ-037): boxes with state `with_customer` or `returned`. `sinceAt` = `state_since`; `daysOut = floor((now - sinceAt) / 86400000)`; `overdue = daysOut >= delivery.boxLostAfterDays` when that key is set, else `false`.

### 3.G Lateness and offline detection (REQ-053, REQ-054; NFR-005)
- BR-66: Sweeps run only on working days and only between `atLocalTime(today, delivery.monitoringStartTime)` (09:00) and `atLocalTime(today, delivery.dayCloseTime)` (20:00). Every alert call uses a `dedupeKey` and is recorded in `alert_sent` only after `raiseOpsAlert` succeeds, so a failed call is retried at the next sweep and an open alert is not re-raised.
- BR-67 (pickup late): a meal with `ready_at` set, no `picked_up_at`, not failed/cancelled, is pickup-late when `now - ready_at > delivery.pickupLateMinutes` minutes (exactly the threshold is not late; one millisecond more is). Effects, once: event `delivery.meal.late_detected` (kind `pickup`) per meal and `meal_stage.pickup_late_at`; alert `pickup_late`, severity `warning`, `subjectRef {kind:'cook', id: cookId}`, `businessDate`, `params {readyAt, minutesLate, mealCount, riderId?}`, `dedupeKey 'pickup_late:<date>:<cookId>'`. When `delivery.pickupLateMinutes` is unset this rule is off and a WARN is logged once per hour. A pickup mark that arrives late (`effective_at - ready_at` over the threshold) publishes the event with `detectedBy: 'mark'` if none was published, and raises no alert.
- BR-68 (delivery late): a meal in the plan with no outcome is delivery-late when `now > deliveryWindowEnd(date)` (`2026-12-18T07:00:00.000Z`, strictly after). Effects, once per meal: event `delivery.meal.late_detected` (kind `delivery`, `detectedBy: 'sweep'`), `meal_stage.delivery_late_at`, alert `delivery_late`, severity `critical`, `subjectRef {kind:'meal', id: mealId}`, `params {cookId, riderId?, riderLastSeenAt?, taskId}`, `dedupeKey 'delivery_late:<mealId>'`. A delivering mark whose `effective_at` is after the window end publishes `late_detected` with `detectedBy: 'mark'` only if the sweep has not already; a mark with an on-time `effective_at` publishes no late event even if the sweep already alerted (the alert stays for ops to acknowledge).
- BR-69 (rider offline): a rider is monitored on a date when they hold at least one route task with status `open` or `partial`. A monitored rider is offline when `now - max(last_seen_at, atLocalTime(today, monitoringStartTime)) > delivery.offlineAlertMinutes` minutes. Effects, once per episode key: event `delivery.rider.offline_detected`, alert `rider_offline`, severity `warning`, `subjectRef {kind:'rider', id}`, `params {lastSeenAt, openTaskCount}`, `dedupeKey 'rider_offline:<riderId>:<date>'`. Off when `delivery.offlineAlertMinutes` is unset (WARN hourly).
- BR-70 (unsynced mark): (a) inside the BR-66 window, on a heartbeat with `unsyncedMarkCount >= 1` and `oldestUnsyncedMarkedAt` (corrected by the BR-53 skew rule using the heartbeat's `deviceSentAt`) older than `delivery.offlineAlertMinutes`; (b) at any time, on a mark batch where a mark with a task date of today has `received_at - effective_at > delivery.offlineAlertMinutes`. Each raises event `delivery.mark.sync_overdue` (`detectedBy` `heartbeat` or `late_sync`) and alert `mark_unsynced`, severity `warning`, `subjectRef {kind:'rider', id}`, `params {markCount, oldestMarkedAt, maxLagMinutes}`, `dedupeKey 'mark_unsynced:<riderId>:<date>'` (one open alert per rider per day).
- BR-71: Alert and event timing target: a threshold crossing is detected within `delivery.sweepSeconds` + 30 s (90 s by default).
- BR-72: Today's plan changes (BR-22 to BR-24) are visible to sweeps at their next run; a meal removed from the plan is never alerted.
- BR-73 (metric, PT-08): `dabba_delivery_meals_on_time_ratio{date}` = (meals with `delivered_at <= windowEnd(date)`) / (meals from `OrdersService.listMealsForDate(date, { states: delivery.onTimeDenominatorStates })`), default states `["scheduled","ready","picked_up","delivered","substituted_in","not_delivered"]` (meals with no substitute stay in the denominator; skipped, paused, late-skipped and cancelled meals are excluded). When the denominator is 0 the gauge is not emitted.

### 3.H Day close, ops-declared failure, fault attribution (REQ-020, REQ-009 supports)
- BR-75: At the first tick with `now >= atLocalTime(date, delivery.dayCloseTime)` (default 20:00) on a working day, once per date: every meal with a plan task and no outcome gets `outcome = failed`, `failed_reason = 'no_delivery_mark'`, `outcome_source = 'day_close'`, event `delivery.meal.failed {reason:'no_delivery_mark', source:'day_close'}`, and an outcome job `not_delivered`. Meals with `cancelled = true` are skipped. A delivering mark that arrives afterwards is stored, stored as a `superseded` completion with flags `superseded` and `late_after_close`, raises the BR-41 alert, and is corrected by a manual billing adjustment (OQ-92); it does not change the posted outcome.
- BR-76: Ops `POST /ops/meals/{mealId}/fail` sets `outcome = failed`, `outcome_source = 'ops'`, publishes `delivery.meal.failed {reason, source:'ops'}`, enqueues the `not_delivered` outcome job, writes audit `delivery.meal.failed_by_ops`. A meal that already has an outcome returns `DLV_MEAL_ALREADY_RESOLVED`. Later rider completion marks for the meal become `superseded` (BR-39).
- BR-77: A meal has at most one outcome event and one outcome job per outcome value (unique `(meal_id, outcome)`).
- BR-78 (fault decision, Release 2, only when `flag.release2.faultDecision` is on; otherwise the job does nothing and `GET stages` omits `faultDecision`): runs in `delivery.day_close` after BR-75 for each meal in the plan that is an incident and has no `fault_decision` row. Incident kinds: `late` (`outcome = delivered` and `delivered_at > deliveryWindowEnd(date)`) and `not_delivered` (`outcome = failed`). Let `R = ready_at`, or `picked_up_at` when `ready_at` is null, else null; `readyDeadline = deliveryWindowEnd(date) - delivery.readyByMinutesBeforeWindowEnd` minutes (default 60: 11:30 IST). Decision in this order:
  1. `R` is null -> party `platform`, `reasonCode = 'no_stage_evidence'`.
  2. `R > readyDeadline` -> party `cook`, `reasonCode = 'kitchen_not_ready_on_time'`.
  3. kind `not_delivered` and `failed_reason` in `delivery.platformFaultFailureReasons` -> party `platform`, `reasonCode = 'failure_outside_cook_and_rider_control'`.
  4. otherwise -> party `rider`, `reasonCode = 'ready_on_time_picked_up_or_delivered_late'`.
  `R == readyDeadline` is on time. The decision, with `evidence { readyAt, pickedUpAt, deliveredAt, readyDeadline, windowEnd, pickupLateMinutes, readyByMinutesBeforeWindowEnd, markIds }`, is stored in `fault_decision`, written to the audit log (`delivery.fault.decided`, `causeEventId` = the outcome event) and published as `delivery.fault.decided`, all in one transaction. A decision is never changed by delivery; corrections are manual billing adjustments (OQ-99).
- BR-79: When `flag.release2.compensation` is also on, the same transaction enqueues `delivery.post_compensation`, which calls `BillingService.recordCompensation({ mealRef, kind: 'late'|'not_delivered', faultParty, evidence })` (retried like BR-45). With only the fault flag on, the decision and event exist and no compensation is requested.
- BR-80: Release 1 (flags off): stage times, marks, `delivered`/`not_delivered` outcomes and all events exist; no fault decision rows exist. `wrong` meals and meals orders marks `not_delivered` for lack of a substitute are not decided by delivery.

## 4. Data contracts

### 4.1 RiderTask
```ts
interface RiderTask {
  taskId: string;                      // tsk_
  routeId: string;                     // rte_
  kind: 'pickup' | 'drop';
  seq: number;                         // 1-based within the route
  status: 'open' | 'partial' | 'done';
  plannedAt: Instant | null;
  place: { address: Address; geo?: GeoPoint };           // kitchen or customer address
  kitchenName?: string;                // pickup only (CatalogService.getCookProfile displayName)
  recipientName?: string;              // drop only, first name
  meals: { mealId: string; handled: boolean }[];         // handled per BR-26
  collectBoxes?: { boxId: string; boxCode: string }[];   // drop only
  returnBoxes?: { boxId: string; boxCode: string }[];    // pickup only
}
```
`Address`, `GeoPoint` are the catalog types.

### 4.2 Mark (request) and result
```ts
type MarkType = 'pickup' | 'delivery' | 'reception_handover' | 'box_collected' | 'box_returned' | 'delivery_failed';
interface Mark {
  markId: string;                       // required, mrk_, client generated
  type: MarkType;                       // required
  taskRef: { taskId: string; mealIds?: string[] };   // required; mealIds 1..50
  markedAtDevice: Instant;              // required
  photoRef?: string;                    // photoKey from POST /rider/photos
  photoPending?: boolean;
  receiverName?: string;                // 1..80 after trim
  boxIds?: string[];                    // 1..20, box_ ids
  failureReason?: 'customer_unreachable' | 'reception_refused' | 'address_unusable' | 'other';
  note?: string;                        // <= 200
}
interface MarkResult {
  markId: string;
  status: 'recorded' | 'duplicate' | 'rejected';
  reason?: string;                      // rejected only, see 2.3
  originalStatus?: 'recorded' | 'rejected';   // duplicate only
  effect?: 'applied' | 'superseded' | 'none'; // recorded only
  flags?: string[];
  effectiveAt?: Instant;                // recorded only
  receivedAt: Instant;
}
```
Flag vocabulary (lower_snake, clients ignore unknown values): `clock_skew_corrected`, `time_in_future`, `very_old`, `no_device_clock_reference`, `superseded`, `task_reassigned`, `no_pickup_mark`, `time_order_violation`, `meal_cancelled`, `box_not_with_customer`, `box_not_in_transit`, `box_custody_conflict`, `box_recovered`, `over_limit`, `late_after_close`.

### 4.3 Plan, RouteSummary
```ts
interface Plan {
  date: BusinessDate; version: number; generatedAt: Instant; generatedBy: Actor;
  adjusted: boolean; algorithm: 'sweep-nn-1';
  routes: {
    routeId: string; ordinal: number; riderId: string | null; riderName?: string;
    status: 'active' | 'cancelled'; plannedStartAt: Instant | null; plannedEndAt: Instant | null;
    feasible: boolean; etaEstimated: boolean; plannedStale?: boolean; mealCount: number;
    tasks: { taskId: string; kind: 'pickup' | 'drop'; seq: number; status: string; plannedAt: Instant | null;
             cookId?: string; customerId?: string; place: { address: Address; geo?: GeoPoint }; mealIds: string[] }[];
  }[];
  unassigned: { mealId: string; reason: 'no_drop_location' | 'no_kitchen_location' | 'no_riders' }[];
}
```

### 4.4 Box, UnreturnedBox
```ts
interface Box {
  boxId: string; boxCode: string;
  customerId?: string;                  // set while state = with_customer
  state: 'at_kitchen' | 'with_customer' | 'returned' | 'lost';
  custody: 'kitchen' | 'customer' | 'rider' | 'unknown';
  holderRiderId?: string; kitchenCookId?: string; lastCustomerId?: string;
  sinceAt: Instant; depositStatus: 'none' | 'pending' | 'requested' | 'released' | 'failed';
}
interface UnreturnedBox extends Box { customerName?: string; daysOut: number; overdue: boolean; }
```

### 4.5 RiderStatus
```ts
interface RiderStatus {
  riderId: string; riderName?: string; routeIds: string[];
  state: 'not_started' | 'online' | 'offline' | 'finished';  // finished: no open or partial task; offline per BR-69 predicate; not_started: no last_seen today
  tasksTotal: number; tasksDone: number; tasksOpen: number;
  lastSeenAt: Instant | null; lastSyncAt: Instant | null; offlineMinutes: number | null;
  unsyncedMarkCount: number | null; oldestUnsyncedMarkedAt: Instant | null; appVersion?: string;
}
```

### 4.6 MealStages
```ts
interface StageSource { kind: 'cook_app' | 'rider_mark'; markId?: string; riderId?: string;
  markedAtDevice?: Instant; receivedAt: Instant; effectiveAt: Instant; skewMs?: number; flags: string[]; }
interface MealStages {
  mealId: string; date: BusinessDate; cookId: string; riderId?: string;
  readyAt?: Instant; pickedUpAt?: Instant; deliveredAt?: Instant;
  outcome?: 'delivered' | 'failed'; handoverKind?: 'customer' | 'reception'; failedReason?: string;
  onTime?: boolean; pickupLateAt?: Instant; deliveryLateAt?: Instant;
  sources: { ready?: StageSource; pickedUp?: StageSource; delivered?: StageSource };
  marks: { markId: string; type: MarkType; riderId: string; status: string; effect?: string; flags: string[];
           markedAtDevice: Instant; receivedAt: Instant; effectiveAt: Instant; photoStatus?: string }[];
  faultDecision?: { kind: 'late' | 'not_delivered'; party: 'cook' | 'rider' | 'platform'; reasonCode: string; decidedAt: Instant };
}
```

### 4.7 Event payloads (all `schemaVersion: 1`; ids and facts only, no addresses or names)
```ts
delivery.meal.picked_up      { mealId, cookId, riderId, date, taskId, markId, pickedUpAt, receivedAt, flags: string[] }
delivery.meal.delivered      { mealId, cookId, customerId, riderId, date, taskId, markId, deliveredAt, receivedAt,
                               handoverKind: 'customer'|'reception', onTime: boolean, lateByMinutes: number, flags: string[] }
delivery.meal.failed         { mealId, cookId, riderId?, date, reason: string /* failureReason | 'no_delivery_mark' */,
                               source: 'rider_mark'|'ops'|'day_close', markId? }
delivery.meal.late_detected  { mealId, cookId, riderId?, date, kind: 'pickup'|'delivery', thresholdAt, detectedAt,
                               detectedBy: 'sweep'|'mark', lateByMinutes }
delivery.box.assigned        { boxId, customerId, mealId?, markId?, source: 'rider_mark'|'ops' }
delivery.box.collected       { boxId, customerId, riderId, collectedAt, markId }
delivery.box.returned        { boxId, cookId, riderId, returnedAt, markId }
delivery.box.lost            { boxId, lastCustomerId?, reason }
delivery.rider.offline_detected { riderId, date, lastSeenAt: Instant|null, openTaskCount, detectedAt }
delivery.mark.sync_overdue   { riderId, date, markId?, markCount, oldestMarkedAt, maxLagMinutes, detectedBy: 'heartbeat'|'late_sync' }
delivery.mark.conflict_flagged { markId, winnerMarkId, riderId, winnerRiderId, subjectType, subjectId }
delivery.plan.generated      { date, version, routeCount, taskCount, unassignedMealCount, algorithm }
delivery.plan.adjusted       { date, version, actorUserId, operationCount }
delivery.fault.decided       { mealId, date, kind: 'late'|'not_delivered', party: 'cook'|'rider'|'platform',
                               reasonCode, evidence: { readyAt?, pickedUpAt?, deliveredAt?, readyDeadline, windowEnd, markIds: string[] } }
```
`Instant`, `BusinessDate` per platform. JSON Schemas are registered in `@dabba/contracts/events/delivery.ts` (owner: delivery).

### 4.8 Persisted data
See design.md section 4 for tables; this spec adds `box.holder_rider_id` (text null), `box.state_version` (int), `meal_stage.outcome_source`. Constraints that tests rely on: `mark(mark_id)` primary key; unique partial index on `mark_effect(subject_id, effect_class) WHERE effect = 'applied'`; unique `(meal_id, outcome)` for outcome jobs; `route(business_date, ordinal)` unique; `plan.version` strictly increasing.

## 5. Dependencies
| Depends on | Interface used (per contracts catalogue unless noted) | Failure handling |
|-----------|--------------------------------------------------------|------------------|
| platform | `UnitOfWork`, `EventBus`, `JobRunner`, `JobQueue`, `AuditLog`, `ConfigService`, `FeatureFlags`, `DeliveryCalendar`, `BusinessCalendar`, `Clock`, `ObjectStorage`, `@Roles`, error envelope, pagination, registerPersonalData / registerRetention | Platform failures surface as platform errors; jobs retry |
| orders | `OrdersService.listMealsForDate(date, filter?)`, `getMeal(mealId)`; consumes `orders.meal.ready|scheduled|cancelled|substituted` | Generation: no plan created, retried next tick, ERROR after 3 ticks; manual generate returns 503 `PLT_UNAVAILABLE`. Event handlers retry per platform |
| catalog | `CatalogService.getCookProfile`, `getTravelMinutes`, `geocode`, `getDish` | Maps/travel failure -> estimated legs (BR-13); geocode failure -> unassigned meal (BR-6); `getDish` failure in outcome job -> retry |
| identity | `IdentityService.getUsers(userIds)` (roster validation, rider names, customer names) | Roster/assign calls fail 503 `PLT_UNAVAILABLE`; display names omitted in read models if the call fails |
| billing | `BillingService.recordMealOutcome`, `requestBoxDeposit`, `releaseBoxDeposit`, R2 `recordCompensation` | Always through JobQueue jobs with backoff; never inside the mark transaction |
| notifications | `NotificationsService.raiseOpsAlert` (`pickup_late`, `delivery_late`, `rider_offline`, `mark_unsynced`), `NotificationsService.resolveOpsAlert` (close by `dedupeKey` when the condition clears) | Failure leaves no `alert_sent` row; the next sweep retries; ERROR after 5 consecutive failures per key |
| Google Maps | through `CatalogService.getTravelMinutes` only | See catalog row |
| rider-app, ops-web | HTTP clients of this module | n/a |

## 6. Non-functional targets
All "Proposed target (to confirm with Aniruddha/Rahul)", sized for PT-01 (2,000 meals per day, 15 cooks, maybe 40 riders) and PT-03 (rider sync burst of 2,000 marks in 10 minutes).
| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-002 | 0 lost marks: every `markId` sent at least once is stored exactly once and queryable via status, under random batch order, duplicates and injected failures before and after commit (BR-35). Marks of any age are accepted (flag after 72 h). A phone offline for a full working day syncs without loss. | Property-based replay test with fault injection; offline e2e on a real device (rider-app) |
| NFR-002 | `POST /rider/marks` of 100 marks: p95 <= 1.5 s, p99 <= 3 s at 20 concurrent batches; 2,000 marks in 10 minutes with 0 failed batches (PT-03); status endpoint p95 <= 300 ms (PT-04) | k6 load test (M6) |
| NFR-002 | Mark visible in `GET /marks/status` immediately after its POST returns | Integration test |
| NFR-005 | Late/offline/unsynced conditions detected and the alert call made within 90 s of the threshold crossing (BR-71); at most one alert per dedupe key | Time-travel test with `FakeClock` and `runJobTick` |
| NFR-005 | Route proposal for 2,000 meals ready within 120 s of the tick that starts it (p95), 7,000 meals within 5 minutes (stretch, not gating), so riders have routes by 07:00 IST with defaults | Load test with seed data; metric `dabba_delivery_plan_generation_seconds` |
| NFR-005 | Stage times for 100% of delivered meals that had a rider mark; `deliveredAt` equals the mark's `effective_at` to the millisecond; on-time ratio gauge refreshed within 60 s | Integration and unit tests |
| NFR-005 | Planned last-drop time is `windowEnd - 10 min` by construction (BR-12) | Unit test |
| NFR-008 (support) | 100% of fault decisions have an audit row with `causeEventId` | Contract test |

## 7. Configuration
All keys use `defineConfig` (owner delivery). R = runtime-editable, C = client-visible. "Unset" keys disable only the named feature until set.
| Name | Purpose | Default |
|------|---------|---------|
| `delivery.pickupLateMinutes` (R) | Minutes after `ready_at` without pickup before a pickup is late (REQ-053, OQ-17) | unset (pickup alerts off); proposed starting value 20 in staging config, to confirm |
| `delivery.offlineAlertMinutes` (R) | Silence or unsynced age that raises `rider_offline` / `mark_unsynced` (REQ-054, OQ-16) | unset (off); proposed starting value 20 |
| `delivery.routeGenerationDelayMinutes` | Delay after the cut-off before the route job runs | `15` |
| `delivery.deliverableMealStates` | Order meal states that need delivery | `["scheduled","ready","substituted_in"]` |
| `delivery.onTimeDenominatorStates` | Meal states counted in the PT-08 denominator | `["scheduled","ready","picked_up","delivered","substituted_in","not_delivered"]` |
| `delivery.rosterCarryForward` | Reuse the last roster when a date has none | `true` |
| `delivery.routeMarginMinutes` | Safety margin before the window end for the last drop | `10` |
| `delivery.pickupServiceMinutes`, `delivery.dropServiceMinutes` | Planning time per stop | `5`, `3` |
| `delivery.detourFactor`, `delivery.fallbackSpeedKmh` | Travel estimate when Maps fails | `1.4`, `20` |
| `delivery.earliestPickupTime` | Earliest kitchen pickup for the `feasible` flag | unset (no check) |
| `delivery.sweepSeconds` | Lateness/offline sweep period (min 15) | `60` |
| `delivery.monitoringStartTime` | Start of lateness and offline monitoring (IST `HH:mm`) | `"09:00"` (proposed) |
| `delivery.dayCloseTime` | Time unresolved meals are auto-failed (IST `HH:mm`) | `"20:00"` (proposed, OQ-92) |
| `delivery.heartbeatSeconds` (C) | Rider app heartbeat / refresh period | `120` |
| `delivery.marksMaxBatchSize` | Max marks per request | `100` |
| `delivery.clockSkewToleranceSeconds` | Skew below which device time is trusted | `120` |
| `delivery.maxMarkAgeHours` | Age after which a mark is flagged `very_old` (never rejected) | `72` |
| `delivery.boxLostAfterDays` | Days out after which a box is `overdue` (no auto-lost) | unset (OQ-14, OQ-91) |
| `delivery.maxBoxesPerCustomer` | Boxes per customer before flag `over_limit` | unset (OQ-14) |
| `delivery.readyByMinutesBeforeWindowEnd` | "Ready on time" deadline for fault decisions (REQ-020, OQ-08) | `60` (proposed, to confirm) |
| `delivery.platformFaultFailureReasons` | Failure reasons decided as `platform` fault | `["customer_unreachable","reception_refused","address_unusable"]` (proposed) |
| `delivery.photoRetentionDays` | Retention of reception photos and receiver names | `90` (proposed, OQ-95) |
| `delivery.markRetentionYears` | Retention of marks, stages, decisions | `8` (proposed, OQ-41 (platform)) |
Keys read from platform: `schedule.deliveryWindowEnd`, `schedule.cutOffHours`, `flag.release2.faultDecision`, `flag.release2.compensation`, `billing.boxDepositPaise` (read by billing, not delivery).

## 8. Out of scope
- The rider app UI and local SQLite store (rider-app; REQ-033 display, REQ-030 screens); push or WhatsApp messages to riders about plan changes (none exist in the catalogue; the app polls via heartbeat `planVersion`).
- Order book, capacity, substitution, meal state machine (orders); kitchen location and geocoding (catalog); deposit amounts, charging, refunds, credits, payouts, compensation amounts (billing); alert inbox, acknowledgement and auto-resolution (notifications).
- Fault decisions for `wrong` meals and for meals orders marks `not_delivered` for lack of a substitute; charging fault cost to a rider (OQ-08, billing R2).
- Rider GPS tracking, customer live tracking, proof-of-delivery signatures, cash handling.
- Route optimisation beyond `sweep-nn-1` (VRP, traffic-aware re-planning), bag capacity, multi-trip scheduling (OQ-90).
- Automatic marking of a box as lost; physical box inventory counts.
- Customer-facing delivery status (customers see no stage times in Release 1).

## 9. Open questions
Existing, relied on by this module: OQ-08 (ready-on-time threshold and rider cost; `delivery.readyByMinutesBeforeWindowEnd` is a proposed default), OQ-14 (deposit amount, boxes per customer, loss rule), OQ-16 (offline duration, conflict rules, unsynced alert time; this spec proposes the conflict rules and 72 h flag), OQ-17 (pickup threshold; `delivery.pickupLateMinutes` unset), OQ-20 (delivery-time limit), OQ-32 (rider count and engagement; the roster endpoint assumes ops can list riders per day).

New (delivery):
| # | Question | Owner | Needed by |
|---|----------|-------|-----------|
| OQ-90 (delivery) | Rider bag capacity and trips: at the launch ratio one kitchen has about 133 meals a day. How many meals can a rider carry per trip, may one kitchen be served by several riders (the planner allows it) and does a rider make more than one trip? Needed to add a capacity constraint to `sweep-nn-1` and to size the rider task list (currently unbounded). Also: should a failed route generation raise an ops alert (no alert type exists)? | Mitul, Rahul | Before M4 sizing |
| OQ-91 (delivery) | Steel boxes: are boxes owned per cook or pooled, how are they labelled (proposed: QR code containing `boxId`), is the box assigned at the customer's first delivery by the rider (proposed), is the deposit released when the rider collects the empty (proposed) or when it reaches a kitchen, maximum boxes per customer and the lost-box rule (days out, who decides; proposed: ops decides, `boxLostAfterDays` only flags overdue) | Mitul | Before M4 |
| OQ-92 (delivery) | Failed deliveries: confirm riders may mark `delivery_failed` with reasons `customer_unreachable`, `reception_refused`, `address_unusable`, `other`; confirm day-close auto-fail of unresolved meals at 20:00 as `not_delivered` (customer credited, REQ-009); how a delivery that syncs after close is corrected (proposed: manual billing adjustment) | Mitul, Rahul, Shatakshi | Before M4 |
| OQ-93 (delivery) | Lateness semantics: is pickup lateness measured from the cook's "ready" time (proposed) or from a planned pickup time; is a warning needed before 12:30 for meals not yet picked up or at risk (proposed: no, only after 12:30:00 for deliveries); who is alerted at which severity | Rahul, Mitul | Before M4 |
| OQ-94 (delivery) | Offline time rules: confirm tolerance 120 s, correction of device time by the send-time skew, clamp of future times, no rejection by age (flag after 72 h); is rider GPS at mark time wanted as extra proof (not collected in v1, privacy, NFR-006) | Mitul, Aniruddha | Before M4 |
| OQ-95 (delivery) | Reception evidence: retention of photos and receiver names (proposed 90 days), who may view photos (proposed ops only), whether a `photoPending` handover with no photo ever attached is acceptable, and whether riders may see the recipient's first name and address only | Aniruddha, legal (with OQ-23) | Before M4 |
| OQ-96 (delivery) | CONTRACT-CHANGE (platform): `POST /delivery/rider/marks` is deliberately not `@Idempotent()`; it dedupes by `markId`. Platform 2.9 says every state-changing POST must be marked; please record this exemption. `PUT /delivery/rider/heartbeat` and the other added endpoints follow platform rules | platform | Before M4 |
| OQ-97 (delivery) | CONTRACT-CHANGE (orders, billing): (a) orders `Meal` should carry a `pricePaise` snapshot (else delivery reads the current dish price, which is wrong after a price change, OQ-11); (b) orders must confirm the meal state names used in `delivery.deliverableMealStates` and that `orders.meal.scheduled|cancelled` payloads carry at least `mealId`; (c) orders must treat `delivery.meal.failed.reason` values as listed in 4.7; (d) billing's `recordMealOutcome` is idempotent per (subscriptionId, date): confirm a later `not_delivered` after `delivered` (or vice versa) is ignored | orders, billing | Reconciliation pass |
| OQ-98 (delivery) | CONTRACT-CHANGE (notifications, rider-app): (a) add alert types `mark_conflict` (subject `mark`) and `route_generation_failed`; until then conflicts use `mark_unsynced` with `params.kind = 'conflict'`; (b) add a way to resolve an alert by `dedupeKey` so delivery can close `delivery_late` / `rider_offline` when the cause clears; (c) rider-app must send `PUT /delivery/rider/heartbeat` every `delivery.heartbeatSeconds` while online and use `delivery_failed`, `photoPending`, `deviceSentAt`, `planVersion`; these are additions to the catalogue's mark types and fields | notifications, rider-app | Reconciliation pass |
| OQ-99 (delivery) | Fault decision (Release 2): confirm "ready on time" = ready at least 60 minutes before the window end (`readyByMinutesBeforeWindowEnd`), use of `picked_up_at` when the cook never tapped ready, the list of failure reasons decided as `platform`, and who decides `wrong` meals and no-substitute meals; whether a decision may be revised (proposed: only by a billing manual adjustment) | Aniruddha, Mitul, Rahul (with OQ-08) | Before M7 |
