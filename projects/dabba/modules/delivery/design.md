# Design: delivery

- Module ID: MOD-delivery
- Status: Draft
- Covers: REQ-020, REQ-030, REQ-031, REQ-032, REQ-034, REQ-035, REQ-036, REQ-037, REQ-038, REQ-049, REQ-050, REQ-051, REQ-052, REQ-053, REQ-054, REQ-055, REQ-056, NFR-002, NFR-005

## 1. Purpose and boundaries
**Owns (schema `delivery`):**
- Daily route plan: system proposal (REQ-055) and ops adjustment (REQ-056); the rider task list derived from it (REQ-030).
- The rider mark ledger: an append-only store of facts reported by rider phones, with the offline-safe batch sync API (REQ-031, 032, 051, 052; NFR-002), the idempotency/ordering/conflict rules, device-vs-server time handling, and the "recorded vs saved on phone" status endpoint (REQ-033 UI lives in rider-app).
- Meal stage times: ready (consumed from orders), picked up, delivered (REQ-038), with the source of each.
- Reception handover with photo or receiver name (REQ-034); photo upload through platform `ObjectStorage`.
- Steel box inventory and custody, empties collection and return, deposit trigger (REQ-035, 036, 037, 049, 050, 052).
- Lateness detection against the 12:30 window and pickup threshold (REQ-053), rider-offline and unsynced-mark detection (REQ-054), the on-time-ratio metric (PT-08, NFR-005).
- Posting the delivered / not_delivered outcome of each meal to billing; fault attribution from stage times (REQ-020, Release 2 behind `flag.release2.faultDecision`).

**Does not own:** the order book, meal state machine, capacity and substitution (orders); cook kitchen location and Google Maps wrapper (catalog); ledger, credits, deposits money handling (billing); alert inbox, rules routing, message sending (notifications); rider accounts and login (identity); the rider and ops UIs (rider-app, ops-web); the customer "wrong meal" complaint flow. Delivery never writes another module's tables and never reads a customer's allergies or payment data.

## 2. Context
Delivery sits downstream of orders (which meals to deliver, from which cook, to which address) and upstream of orders and billing (it reports what physically happened). It is the only module that talks to rider phones, which are offline for long periods (basement, reception-only offices; P8), so its public API is designed around replay: every write is a fact keyed by a client-generated ID, and the server never loses or reorders the meaning of a fact.

```mermaid
flowchart LR
  RA[rider-app<br/>offline-first SQLite mark outbox] -->|"GET tasks / POST marks batch / GET marks status / PUT heartbeat / photos"| API
  OW[ops-web] -->|"routes, roster, boxes, riders status, stages"| API
  subgraph DEL["delivery (NestJS module, schema delivery)"]
    API[HTTP controllers]
    RP[RoutePlanner<br/>pure sweep + nearest-neighbour]
    PS[PlanService<br/>plans, tasks, adjustments]
    MI[MarkIngestor<br/>validate, time-resolve, conflict engine]
    SP[StageProjector<br/>meal_stage + events]
    BX[BoxService<br/>inventory, custody]
    MON[Monitors<br/>lateness sweep, offline, day close]
    FD[FaultDecider R2<br/>pure rules]
    OP[OutcomePoster<br/>job: billing calls]
    API --> PS & MI & BX
    PS --> RP
    MI --> SP & BX
    MON --> SP
    SP --> OP & FD
  end
  ORD[orders] -->|"listMealsForDate, getMeal"| DEL
  ORD -. "events: meal.ready / scheduled / cancelled / substituted" .-> DEL
  DEL -->|"getCookProfile, getTravelMinutes, geocode, getDish"| CAT[catalog]
  DEL -->|"getUsers (rider validation, names)"| IDN[identity]
  DEL -->|"recordMealOutcome, requestBoxDeposit, releaseBoxDeposit, recordCompensation R2"| BIL[billing]
  DEL -->|"raiseOpsAlert"| NTF[notifications]
  DEL -. "events: meal.picked_up / delivered / failed / late_detected, box.*, rider.offline_detected, mark.sync_overdue, fault.decided" .-> ORD & BIL
  DEL --> PLT[platform: UnitOfWork, EventBus, JobRunner, JobQueue, AuditLog, ConfigService, FeatureFlags, DeliveryCalendar, ObjectStorage]
```

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| `RouteController`, `RiderController`, `BoxController`, `OpsMonitorController` | HTTP surface, role guards (`rider`, `ops`), DTO validation with zod from `@dabba/contracts`, ETag/`If-Match` on the plan |
| `RoutePlanner` (pure functions, no I/O) | `proposeRoutes(input): PlanProposal`; algorithm `sweep-nn-1` (spec 3.A). Deterministic: same meals, roster and config give the same assignment. Travel-time lookups are injected (`legMinutes(from,to)`) and affect only ETAs |
| `PlanService` | Assembles planner input (orders, catalog kitchen locations, geocoding), persists plan/routes/tasks in one transaction, applies ops operations and incremental changes from order events, keeps assignment history |
| `RosterService` | Per-date rider roster (ops-set, carry-forward) |
| `MarkIngestor` | Per mark: schema check, ownership check, time resolution (device vs server, skew rule), conflict decision, persistence of mark and per-subject effects. Processes a batch in one transaction in a deterministic order |
| `StageProjector` | Maintains `meal_stage` from marks and orders events, publishes `delivery.meal.*` events, enqueues outcome posting |
| `OutcomePoster` (JobQueue worker `delivery.post_meal_outcome`) | Calls `BillingService.recordMealOutcome` with retries; a billing failure never affects mark persistence |
| `BoxService` | Box registry, custody state machine, deposit request/release jobs, unreturned list, lost marking |
| `PresenceService` | Rider last-seen / heartbeat / unsynced report |
| `LatenessSweep`, `OfflineSweep`, `DayCloseJob` (platform `JobRunner`) | Detect lateness and offline riders, raise ops alerts (deduped), auto-fail unresolved meals at day close, refresh the on-time metric, run fault decisions |
| `FaultDecider` (pure) | `decideFault(stages, params)`; used by the day-close job when `flag.release2.faultDecision` is on |
| `PhotoService` | Issues presigned upload URLs for reception photos, records confirmation, issues ops download URLs |
| `OrdersEventConsumer` | `@OnEvent('delivery.orders-events', [...])` handlers for `orders.meal.*` |

## 4. Data model
All tables in schema `delivery`, IDs are platform `<prefix>_<ULID>` text unless stated, timestamps `timestamptz`. Only delivery reads/writes them.

| Table | Key columns | Notes |
|-------|-------------|-------|
| `rider_roster` | **(business_date, rider_id)** | Rider usr_ ids working that date; set by ops |
| `plan` | **business_date**, version int, generated_at, generated_by (actor jsonb), adjusted bool, algorithm text (`sweep-nn-1`), params jsonb (inputs echoed for audit), unassigned jsonb | One plan per date. `version` is the ETag; +1 on every generation, adjustment or incremental change |
| `route` | **route_id** (`rte_`), business_date, rider_id null, ordinal int, status (`active`,`cancelled`), planned_start_at, planned_end_at, feasible bool, eta_estimated bool | Unique (business_date, ordinal) |
| `task` | **task_id** (`tsk_`), route_id, business_date, kind (`pickup`,`drop`), seq int, cook_id null (pickup), customer_id null (drop), address jsonb, geo jsonb, planned_at null, status (`open`,`partial`,`done`,`cancelled`) | `address` is a snapshot at generation (PII class `location`); `status` derived from marks, stored for fast listing |
| `task_meal` | **(task_id, meal_id)**, removed_at null, removed_reason null | Meals covered by a task. A meal appears in exactly one pickup task and one drop task that are not removed |
| `task_assignment` | **(task_id, rider_id, from_at)**, to_at null | History used to accept marks from a rider who lost the task mid-day |
| `route_change` | **change_id** bigserial, business_date, plan_version, kind, details jsonb, actor jsonb, reason, at | Every system or ops change to a plan (REQ-056 trace) |
| `meal_stage` | **meal_id**, business_date, cook_id, customer_id, subscription_id, rider_id null, ready_at, ready_event_id, picked_up_at, picked_up_mark_id, picked_up_received_at, delivered_at, delivered_mark_id, delivered_received_at, handover_kind (`customer`,`reception`), outcome (`delivered`,`failed`) null, failed_reason, outcome_source (`rider_mark`,`ops`,`day_close`), pickup_late_at, delivery_late_at, cancelled bool, outcome_job_id | One row per meal that enters a plan or receives a ready event. Row lock target for mark processing |
| `mark` | **mark_id** (`mrk_`), rider_id, type, task_id, payload_hash bytea, payload jsonb, marked_at_device, device_sent_at null, received_at, skew_ms null, effective_at, time_flags text[], status (`recorded`,`rejected`), reject_reason null, flags text[], device_id, app_version, batch_id | Append-only; no UPDATE of business fields (only `flags` may be appended). `payload.receiverName` is PII class `identity`-adjacent (see 7) |
| `mark_effect` | **(mark_id, subject_type, subject_id)**, effect_class (`pickup`,`completion`,`box_assign`,`box_collect`,`box_return`), effect (`applied`,`superseded`,`noop`), conflict_with null, flags text[] | Partial unique index on (subject_id, effect_class) where effect = `applied` enforces "first valid mark wins" even under concurrency |
| `photo` | **photo_key**, mark_id, rider_id, content_type, status (`issued`,`uploaded`), issued_at, confirmed_at | Bound to a client mark ID that may not have synced yet |
| `box` | **box_id** (`box_`), box_code unique, state (`at_kitchen`,`with_customer`,`returned`,`lost`), custody (`kitchen`,`customer`,`rider`,`unknown`), customer_id null, last_customer_id, kitchen_cook_id null, deposit_id null, deposit_status (`none`,`pending`,`requested`,`released`,`failed`), holder_rider_id null, state_since, state_version int | State machine in spec 3.F |
| `box_event` | **seq** bigserial, box_id, kind, from_state, to_state, mark_id null, actor jsonb, at | Append-only custody history |
| `rider_presence` | **rider_id**, last_seen_at, last_heartbeat_at, last_sync_at, unsynced_count, oldest_unsynced_marked_at, app_version | Written at most once per 30 s per rider from any rider call |
| `fault_decision` | **(meal_id, kind)** (`late`,`not_delivered`), party, reason_code, evidence jsonb, decided_at, event_id | Immutable (Release 2) |
| `alert_sent` | **dedupe_key**, alert_id, raised_at | Avoids calling `raiseOpsAlert` every sweep for an open alert |

Retention (Proposed, to confirm, registered through platform `registerRetention`): marks, mark effects, stage times, fault decisions: 8 years (evidence for compensation and disputes, aligned with the billing proposal, OQ-41 (platform)); task/route address snapshots anonymised after 90 days; reception photos and `receiverName` deleted after 90 days (OQ-95 (delivery)); `rider_presence` 30 days; `alert_sent` 90 days.

## 5. Key flows

**F1 Route generation (REQ-055).** Job `delivery.route_generate` ticks every 60 s. On a working day, once `now >= DeliveryCalendar.cutOffAt(date) + delivery.routeGenerationDelayMinutes` (default 15, so 06:45 IST) and no plan exists: (1) `OrdersService.listMealsForDate(date, {states: deliverable})`; (2) resolve kitchen and drop coordinates (catalog profile / `geocode`); (3) run `proposeRoutes` (no database, no I/O); (4) fetch leg travel times from `CatalogService.getTravelMinutes` for consecutive legs only, fall back to a straight-line estimate on failure; (5) open a transaction, insert plan, routes, tasks, `meal_stage` rows, assignment history, `route_change`, audit entry and events; if a plan appeared meanwhile, discard. Maps and orders calls happen before the transaction. Errors: empty roster (no roster for the date and nothing to carry forward) -> no plan is created; the job logs ERROR and increments `dabba_delivery_plan_failures_total`, `GET /ops/routes` answers `DLV_PLAN_NOT_FOUND`, and ops set the roster and call generate by hand (no alert type exists for this; OQ-98 asks for one).

**F2 Ops adjustment (REQ-056).** Ops opens the plan (ETag = version), sends `PUT /ops/routes?date` with `If-Match` and typed operations (`assign_rider`, `move_drop`, `reorder`, `create_route`). All operations validate against the current plan inside one transaction; any invalid operation fails the whole request with `DLV_ROUTE_INVALID` and details; success bumps `version`, writes `route_change`, audit, event `delivery.plan.adjusted`. Tasks reassigned away keep a `task_assignment` history row so the former rider's offline marks are still accepted.

**F3 Rider task list (REQ-030).** `GET /rider/tasks?date` returns the rider's open and done tasks (own routes only) with planned times, addresses, meals, boxes to collect (drops) and boxes to hand back (pickups), plus `planVersion` and `serverTime`. The app caches it for offline use and re-fetches on reconnect and on heartbeat when `planVersion` changed.

**F4 Mark sync (REQ-031, 032, 051, 052; NFR-002).** The app writes every mark to its local SQLite outbox with a new `mrk_` ID and `markedAtDevice`. When it has network it POSTs batches of up to 100 (oldest first) with `deviceSentAt`. Server, in one transaction: sort marks by (`markedAtDevice`, array index); lock the involved `meal_stage`/`box` rows in id order; per mark: duplicate check by `markId` (same payload hash -> `duplicate`; different -> `rejected markid_reused`), validate, resolve time, decide effect (first valid mark of a class per subject wins; others stored as `superseded` and flagged), update projections, publish events, enqueue outcome/deposit jobs; respond 200 with per-mark results. A network or 5xx failure leaves the marks in the outbox; resending is always safe. The app marks a local row "recorded" only after it sees `recorded`, `duplicate` or `rejected` for that ID; if the response is lost it asks `GET /rider/marks/status?ids=` (REQ-033).

**F5 Reception handover (REQ-034).** Same as F4 with type `reception_handover`; requires `photoRef` or `receiverName` or `photoPending=true`. The photo goes through `POST /rider/photos` (presigned URL, rider uploads, then `confirm`); it can be uploaded after the mark has synced. The meal is delivered at the mark's effective time (PT-08).

**F6 Box lifecycle (REQ-035, 036, 037, 049, 050, 052).** Ops registers boxes (QR label encodes `boxId`). A `delivery` or `reception_handover` mark carrying `boxIds` assigns the box to the customer (`with_customer`), publishes `delivery.box.assigned` and enqueues `delivery.box_deposit_request` (billing `requestBoxDeposit`). The next drop to that customer lists `collectBoxes`; a `box_collected` mark moves it to `returned` (custody rider), publishes `delivery.box.collected`, enqueues `delivery.box_deposit_release` (`reason: returned`). A `box_returned` mark on a kitchen pickup task moves it to `at_kitchen`. Ops mark a box `lost` manually (release with `reason: lost`). `unreturned` = `with_customer` or `returned` (not yet at a kitchen).

**F7 Lateness and offline monitoring (REQ-053, 054; NFR-005).** `delivery.lateness_sweep` every 60 s while a working day is between `monitoringStartTime` and `dayCloseTime`: pickup late (ready for more than `pickupLateMinutes` and not picked up) -> alert `pickup_late` per kitchen and event per meal; delivery late (now after 12:30:00.000 IST and not delivered/failed) -> alert `delivery_late` per meal and one `late_detected` event per meal; rider offline (open tasks and silent for more than `offlineAlertMinutes`) -> alert `rider_offline` and event. On mark receipt and heartbeat: late-synced or still-unsynced marks older than `offlineAlertMinutes` -> alert `mark_unsynced` (one per rider per day) and event `delivery.mark.sync_overdue`.

**F8 Day close and outcomes.** `delivery.day_close` at `dayCloseTime` (default 20:00 IST): every meal in the plan with no outcome becomes `failed` with reason `no_delivery_mark` (source `day_close`), event `delivery.meal.failed`, outcome job `not_delivered`; then, if `flag.release2.faultDecision`, fault decisions for late and not-delivered meals (F9). Meals delivered earlier already posted `delivered` when their mark was applied.

**F9 Fault decision (REQ-020, Release 2).** For each late or failed meal without a decision: compute from `ready_at`, `picked_up_at`, `delivered_at` using `decideFault` (spec 3.H); write `fault_decision`, audit, event `delivery.fault.decided`; if `flag.release2.compensation` is on also call `BillingService.recordCompensation` (job, retried).

**Error paths.** Orders unreachable during generation: retry at next tick (job is idempotent), ERROR after 3 failed ticks. Maps down: ETAs estimated, route flagged `eta_estimated`. Billing or notifications down: outcome/deposit jobs retry with platform backoff; alert sends are retried by the next sweep (`alert_sent` row written only after success). Mark ingestion never calls an external service inside its transaction.

## 6. Design decisions
| Decision | Options considered | Choice | Rationale |
|----------|--------------------|--------|-----------|
| Mark semantics | (a) Mutable state set by last write; (b) append-only facts, first valid per subject wins, later stored and flagged | (b) | NFR-002 and "nothing is ever dropped": a stale or duplicated offline mark must not erase or reorder the truth; ops and fault decisions can see everything |
| Dedupe key | Platform `Idempotency-Key` per request; client `markId` per mark | `markId` per mark; no `Idempotency-Key` on the batch | Retried batches change composition (new marks added), so request-hash idempotency would return 422; markId dedupe survives beyond the 72 h key TTL (platform 2.9 anticipates this). Raised as OQ-96 |
| Which mark wins | Earliest device time; earliest server receipt | Earliest server receipt (batch sorted by device time first) | Deterministic under concurrency with one DB constraint; one device's own marks are ordered by device time inside and across its sequential batches; cross-rider conflicts are rare and flagged for ops |
| Time used for lateness | Device time as is; server receive time; device time with skew correction | Device time, corrected by `serverReceivedAt - deviceSentAt` only when the skew exceeds 120 s; future times clamped to receipt time; both stored | Offline marks are only meaningful with the device time; a mis-set clock must not make a meal look on time or late; platform PT-08 defines `deliveredAt` as the recorded mark time |
| Rejected marks | Drop; store | Store, status `rejected` with reason | 0 lost marks; ops can diagnose; client stops retrying |
| Transient server error for a mark | Return `rejected`; fail whole request | Fail the whole request (5xx); per-mark `rejected` only for deterministic reasons | A transient failure must leave the mark in the phone outbox, not mark it terminal |
| Billing/deposit calls | Inline in the mark transaction; transactional job | Transactional JobQueue job per effect | Billing outage must not fail or delay mark persistence; retries are idempotent (`idempotencyKey`, stored `deposit_id`) |
| Route algorithm | Google Route Optimization API; VRP solver (OR-tools); sweep + nearest neighbour | Sweep partition + nearest neighbour, travel times only for final legs | Default must be simple, deterministic and cheap in Maps calls (NFR-010); ops adjust (REQ-056). VRP/optimizer is a later upgrade behind the same `proposeRoutes` signature |
| Capacity of a rider | Model bag capacity now; ignore | Ignore in v1, OQ-90 | Rider count and bag size are unknown (OQ-32); at launch ratios a kitchen alone has about 133 meals/day, so capacity matters and must be confirmed |
| Box states | Add `in_transit` state; keep catalogue set plus `custody` attribute | Keep the four catalogue states plus `custody` | The catalogue fixes `state`; custody gives the rider-held phase without breaking consumers |
| Reception evidence | Require upload before sync; allow `photoPending` | Allow `photoPending`, photo attaches later | An offline rider cannot request a presigned URL; the delivered time must still sync immediately for lateness |
| Failed delivery | Only ops can fail a meal; rider mark too | Rider `delivery_failed` mark (added type), ops endpoint, and day-close auto-fail | Billing needs a `not_delivered` outcome (REQ-009) and orders needs `delivery.meal.failed`; confirmed as OQ-92 |
| Lateness detection | Rely on marks; server sweep against the clock | Sweep against server clock plus event on late marks | Offline riders cannot report; the sweep is the only way to notice silence (REQ-053/054) |
| Plan regeneration | Overwrite on every change; incremental | One generation per date; incremental changes from order events; manual regenerate needs `force` when ops adjusted | Protects ops adjustments; later cook-unavailable substitutions still reach riders |

## 7. Cross-cutting concerns
- **Security / privacy (NFR-006):** rider endpoints are `@Roles('rider')` and scoped to the caller's own tasks and marks (another rider's marks read as `unknown`, 404 for tasks); ops endpoints `@Roles('ops')`. Rider sees the recipient's first name and address for the day only, no phone number, no dietary data (OQ-95). Photos are in the private bucket (`purpose: reception_photo`), presigned 300 s, downloadable only by ops. PII registry entries: `task.address`, `mark.payload.receiverName`, `photo`. No rider GPS is collected in v1 (OQ-94). Logs never carry addresses or receiver names (platform redaction).
- **Audit (NFR-008):** audit rows for plan generation and every ops adjustment, roster changes, ops box assignment / lost, ops-declared failure, every fault decision with `causeEventId`.
- **Observability (NFR-009):** metrics `dabba_delivery_marks_received_total{result}` (recorded/duplicate/rejected), `dabba_delivery_marks_flagged_total{flag}`, `dabba_delivery_mark_sync_lag_seconds` (histogram), `dabba_delivery_batch_size`, `dabba_delivery_plan_generation_seconds`, `dabba_delivery_plan_failures_total`, `dabba_delivery_meals_on_time_ratio{date}` (PT-08), `dabba_delivery_alerts_raised_total{type}`, `dabba_delivery_outcome_post_failures_total`, `dabba_delivery_box_deposit_failures_total`, `dabba_delivery_boxes_unreturned`. Logs carry `markId`, `batchId`, `riderId` (opaque), `mealId`. Trace spans around Maps, orders and billing calls.
- **Error handling:** codes prefixed `DLV_` (spec 2.1), platform envelope, `retryable` set per code; per-mark rejections are data, not HTTP errors.
- **Performance (NFR-001 supporting, PT-03):** mark batch of 100 in one transaction with row locks taken in id order (no deadlocks between concurrent batches); tasks list is a bounded `{items}` (<= 200 tasks per rider-day); plan generation does no per-pair Maps calls.
- **Configuration:** all thresholds are `delivery.*` keys (spec section 7); unset keys disable only their own feature (pickup alerts, offline alerts, lost-box overdue flag, earliest pickup check).
- **Feature flags:** fault decision and compensation call run only with `flag.release2.faultDecision` (and `flag.release2.compensation` for the billing call); stage times are always recorded in Release 1 (plan.md REQ-020 row).

## 8. Risks and open questions
| Risk | Mitigation |
|------|------------|
| Launch ratio (about 133 meals per kitchen) exceeds what one rider can carry; sweep ignores capacity | OQ-90; ops adjust; capacity constraint is a planner input to add once known |
| Offline rider falsely triggers `delivery_late` alerts (server cannot see the mark) | Alert carries `riderLastSeenAt`; `rider_offline` explains it; late mark with on-time device time publishes no late event |
| Phone clock wrong or changed between marking and sending | Skew rule, both times stored and shown to ops, flags; OQ-94 |
| Auto-fail at day close vs a rider who syncs next morning | Default close 20:00 and flagged late marks; correction is a manual billing adjustment; OQ-92 |
| Contract gaps with parallel modules (orders meal price, event payloads, alert types, rider-app heartbeat) | CONTRACT-CHANGE questions OQ-96 to OQ-98; delivery uses `getMeal(mealId)` rather than event payloads |
| Maps cost and quota | Haversine for assignment and ordering; Maps only for consecutive legs (about one call per stop per day, cached by catalog) |

Open questions are listed in spec.md section 9 (OQ-90 to OQ-99, plus existing OQ-08, OQ-14, OQ-16, OQ-17, OQ-20, OQ-32).
