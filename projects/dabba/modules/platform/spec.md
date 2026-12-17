# Spec: platform

- Module ID: MOD-platform
- Status: Draft
- Covers: NFR-001, NFR-005, NFR-006, NFR-007, NFR-008, NFR-009, NFR-010, NFR-011 (also "supports" REQ-007, REQ-014, REQ-024, REQ-044 and others by providing shared contracts; those REQs are covered by their owning modules)

## 1. Summary
`platform` is the foundation every other module builds on. It owns no business behaviour. It provides: (a) shared TypeScript contracts (IDs, money, timestamps, roles, error envelope, pagination, idempotency, domain events) in `@dabba/contracts`, usable by backend, mobile and web; (b) backend runtime services in `@dabba/platform` (transactions, event bus with transactional outbox, scheduled-job runner and job queue, audit log, config and feature flags, working-day/holiday calendar and delivery-date helper, auth guard contract, observability, security baseline); (c) `@dabba/i18n` (English plus one local language, OQ-19); (d) monorepo tooling, CI/CD and AWS infrastructure expectations; (e) the project-wide NFR targets (section 6) that other modules cite, and the proposed defaults for technology choices plan.md left open (section 2.34). Everything in section 2 marked "Contract" is binding on all modules; a module that needs to deviate raises it here first. All numeric targets and technology defaults are "Proposed ... to confirm" (A-29; plan.md section 4).

Conventions used in this file: `Instant` = UTC ISO-8601 string with milliseconds and `Z` (e.g. `2026-12-17T01:00:00.000Z`); `BusinessDate` = `YYYY-MM-DD` interpreted in Asia/Kolkata (IST, UTC+05:30, no daylight saving); `Paise` = non-negative-or-signed safe integer of INR paise. "Module code" = three-letter error prefix (section 2.7).

## 2. Public interface

### 2.1 Identifiers
- Type: function (`@dabba/contracts/ids`) - Contract
- Purpose: one ID format for every aggregate, event, audit entry and job, usable in DB, API, events and logs.
- Inputs: `newId(prefix: IdPrefix): Id<P>`; `parseId(value: string, expected?: IdPrefix): { prefix, ulid }`; `isId(value, prefix?): boolean`.
- Outputs: string `<prefix>_<ULID>`: prefix 3 lowercase letters from the registry (section 4.1), then 26-char Crockford-base32 ULID, e.g. `ord_01J9Z8Y3QK7M2V4N6P8R0T1W3X`. Regex `^[a-z]{3}_[0-9A-HJKMNP-TV-Z]{26}$`. Monotonic within a millisecond per process; lexicographic order approximates creation order.
- Errors: `parseId` on a malformed value or wrong prefix -> throws `AppError(PLT_VALIDATION_FAILED)`.
- Preconditions / postconditions: IDs are generated in the application (never by the database); stored as `text` primary keys. IDs are opaque to clients. Phone numbers, `BusinessDate` and month keys (`YYYY-MM`) are the only non-ULID identifiers.
- Idempotency / side effects: none (uses an injectable random source and `Clock` for tests).
- Covers: NFR-008 (traceability); supports every REQ.

### 2.2 Money
- Type: function (`@dabba/contracts/money`) - Contract
- Purpose: exact INR arithmetic; no floating point anywhere in money paths.
- Inputs/Outputs: type `Paise` = integer in the safe-integer range. Functions: `paise(n)` (throws if not an integer), `add`, `sub`, `negate`, `sum(list)`, `mulInt(p, k)`, `percentBps(p, bps, mode: 'half_up'|'floor'|'ceil')` (basis points, 1% = 100 bps; default `half_up`, ties away from zero), `allocate(total: Paise, weights: number[]): Paise[]` (largest-remainder; result sums exactly to `total`; ties broken by lowest index), `formatInr(p, locale)` (display only; rupee sign, two decimals, Indian digit grouping, e.g. `₹1,234.50`), `rupeesToPaise(string)` (parses `"1234.50"` exactly; more than 2 decimals -> error).
- Wire/DB representation: JSON number field whose name ends `Paise` (e.g. `amountPaise`); DB column `bigint` named `*_paise`; currency is implicitly INR and never sent. Negative values allowed only where the owning spec says so (ledger reversals, adjustments).
- Errors: non-integer or unsafe value -> `PLT_VALIDATION_FAILED`.
- Preconditions / postconditions: `allocate(total, w).reduce(+) == total`; `percentBps(p, 0) == 0`; `sub(add(a,b),b) == a`.
- Idempotency / side effects: pure.
- Covers: NFR-004 (supports; billing owns the ledger), NFR-008.

### 2.3 Time: Clock, Instant, BusinessDate
- Type: function (`@dabba/contracts/time`, `Clock` provider in `@dabba/platform`) - Contract
- Purpose: one time model; testable "time travel" (plan.md section 9).
- Inputs/Outputs: `Clock.now(): Instant`; `toBusinessDate(instant): BusinessDate` (IST calendar date of the instant); `atLocalTime(date: BusinessDate, hhmm: string): Instant` (e.g. `atLocalTime('2026-12-18','12:30')` = `2026-12-18T07:00:00.000Z`); `addDays(date, n)`, `dayOfWeek(date): 1..7` (ISO, 1 = Monday), `monthOf(date): 'YYYY-MM'`, `monthRange('YYYY-MM'): { first, last }`, `compare`. Test double `FakeClock` (`set`, `advance`).
- Rules: all stored timestamps are `timestamptz` (UTC), serialised as `Instant`. Business concepts (working day, cut-off, delivery window, billing day/week/month) use IST via `toBusinessDate`/`atLocalTime`; modules never call `Date.now()` or `new Date()` directly (lint rule), they inject `Clock`.
- Errors: invalid date string -> `PLT_VALIDATION_FAILED`.
- Idempotency / side effects: pure except `Clock.now`.
- Covers: NFR-005, NFR-008; supports REQ-007, REQ-026.

### 2.4 BusinessCalendar (working days and holidays)
- Type: function (`@dabba/platform` `BusinessCalendar`) - Contract
- Purpose: single definition of a working day (A-07): Monday to Friday excluding public holidays.
- Inputs/Outputs: `isWorkingDay(d: BusinessDate): boolean`; `isHoliday(d): boolean`; `nextWorkingDay(d): BusinessDate` (strictly after `d`); `previousWorkingDay(d)`; `addWorkingDays(d, n: int)` (n may be negative; n = 0 returns `d` only if it is a working day, otherwise the next working day); `workingDaysBetween(from, to): BusinessDate[]` (inclusive, ascending); `countWorkingDays(from, to): int`; `workingDaysInMonth('YYYY-MM'): BusinessDate[]`; `listHolidays(from, to): { date, name }[]`.
- Errors: range longer than 400 days -> `PLT_VALIDATION_FAILED`; `from > to` -> `PLT_VALIDATION_FAILED`.
- Preconditions / postconditions: working weekdays come from config `schedule.workingWeekdays` (default `[1,2,3,4,5]`); a holiday on a Saturday or Sunday has no effect. Holiday data is held in memory and refreshed every 60 s and on `platform.calendar.holiday_added|removed`.
- Idempotency / side effects: read-only. If the date's calendar year has not been confirmed (section 2.27) the call still answers, logs WARN `calendar.year_unconfirmed` and increments metric `dabba_platform_calendar_unconfirmed_lookups_total`.
- Covers: NFR-005; supports G-2 and REQ-004, REQ-005, REQ-007, REQ-046.

### 2.5 DeliveryCalendar (delivery-date and cut-off helper)
- Type: function (`@dabba/platform` `DeliveryCalendar`) - Contract
- Purpose: the only place the 12:30 delivery window end and the 6-hour cut-off are computed (A-04, A-07).
- Inputs/Outputs: `deliveryWindowEnd(d): Instant` = `atLocalTime(d, schedule.deliveryWindowEnd)` (default 12:30 IST); `cutOffAt(d): Instant` = `deliveryWindowEnd(d)` minus `schedule.cutOffHours` hours (default 6, so 06:30 IST on `d`); `isWithinCutOff(d, requestedAt: Instant): boolean` = `requestedAt <= cutOffAt(d)` (exactly 6 hours before is on time; one millisecond later is late); `firstModifiableDeliveryDate(now: Instant): BusinessDate` = earliest working day `d` with `now <= cutOffAt(d)`; `deliveryDatesBetween(from, to)` = `workingDaysBetween`; `isDeliveredOnTime(d, deliveredAt: Instant): boolean` = `deliveredAt <= deliveryWindowEnd(d)` (12:30:00.000 IST inclusive).
- Errors: `cutOffAt`, `isWithinCutOff`, `deliveryWindowEnd` on a non-working day -> `PLT_NOT_A_WORKING_DAY` (422).
- Preconditions / postconditions: the cut-off is computed from the window end, not from a per-customer ETA (Proposed default, to confirm, OQ-43 (platform)). Config changes apply to calls made after the change; modules that must freeze a cut-off for an already accepted request store the computed `Instant`.
- Idempotency / side effects: pure given config and calendar.
- Covers: NFR-005; supports REQ-007, REQ-046, REQ-053.

### 2.6 Phone normaliser
- Type: function (`@dabba/contracts/phone`) - Contract
- Purpose: one canonical phone key so the free trial limit (REQ-014) and login cannot be bypassed by formatting.
- Inputs: `normalisePhone(raw: string): E164`.
- Outputs: `+91XXXXXXXXXX` (10 digits starting 6-9). Accepted input forms: spaces, hyphens, parentheses stripped; leading `+91`, `91` (when 12 digits) or `0` (when 11 digits) removed.
- Errors: anything else -> `AppError(PLT_VALIDATION_FAILED, details[{field, code:'invalid_phone'}])`. Countries other than those in config `phone.allowedCountries` (default `["IN"]`) are rejected.
- Idempotency / side effects: pure.
- Covers: NFR-006; supports REQ-014.

### 2.7 REST error envelope and error-code catalogue
- Type: other (`@dabba/contracts/errors`, `@dabba/platform` `AppError`, global exception filter) - Contract
- Purpose: every non-2xx HTTP response has the same body.
- Body (Content-Type `application/json`):
```json
{ "error": {
    "code": "SUB_CUTOFF_PASSED",
    "message": "English developer message, not for display",
    "status": 422,
    "retryable": false,
    "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
    "requestId": "req_01J9...",
    "details": [ { "field": "/date", "code": "cutoff_passed", "message": "..." } ],
    "params": { "cutOffAt": "2026-12-18T01:00:00.000Z" }
} }
```
- Fields: `code` (required, `^[A-Z]{3}_[A-Z0-9_]+$`), `message` (required, English), `status` (required, equals HTTP status), `retryable` (required boolean), `traceId` and `requestId` (required), `details` (optional array of `{field: JSON pointer, code: lower_snake, message}`; used for validation), `params` (optional object of machine-readable values for client text). Clients show localized text from i18n key `error.<code>` (section 2.21) using `params`; they never show `message`.
- Module codes (prefix): PLT platform, IDN identity, CAT catalog, SUB subscriptions, ORD orders, DLV delivery, BIL billing, NTF notifications. Each module declares its errors with `defineErrors('SUB', { CUTOFF_PASSED: { status: 422, retryable: false } })` in its `errors.ts`; the build aggregates all into `docs/error-catalogue.md` and the OpenAPI `x-error-codes`. Codes are never renamed or reused; deprecate instead.
- Status mapping convention: 400 malformed/validation; 401 unauthenticated; 403 role not allowed; 404 not found (also used for another user's resource, to avoid enumeration); 409 state conflict or concurrent update; 412/428 `If-Match` failures; 413; 422 business-rule violation; 429 rate limited (with `Retry-After`); 500 unexpected; 503 dependency down (with `Retry-After`).
- Platform codes (all HTTP-level, `retryable` in brackets): `PLT_VALIDATION_FAILED` 400 [no], `PLT_INVALID_CURSOR` 400 [no], `PLT_IDEMPOTENCY_KEY_REQUIRED` 400 [no], `PLT_UNAUTHENTICATED` 401 [no; client may refresh token], `PLT_FORBIDDEN` 403 [no], `PLT_NOT_FOUND` 404 [no], `PLT_FEATURE_DISABLED` 404 [no], `PLT_CONFLICT` 409 [no], `PLT_IDEMPOTENCY_IN_PROGRESS` 409 [yes], `PLT_PRECONDITION_FAILED` 412 [no], `PLT_PRECONDITION_REQUIRED` 428 [no], `PLT_PAYLOAD_TOO_LARGE` 413 [no], `PLT_IDEMPOTENCY_KEY_REUSED` 422 [no], `PLT_NOT_A_WORKING_DAY` 422 [no], `PLT_HOLIDAY_IN_PAST` 422 [no], `PLT_CONFIG_NOT_EDITABLE` 422 [no], `PLT_CONFIG_INVALID_VALUE` 422 [no], `PLT_NO_ACTIVE_TRANSACTION` 500 [no], `PLT_RATE_LIMITED` 429 [yes], `PLT_INTERNAL` 500 [yes], `PLT_UNAVAILABLE` 503 [yes].
- Errors: n/a. Unhandled exceptions become `PLT_INTERNAL` with no internal detail in the body (stack goes to logs and error tracking only).
- Idempotency / side effects: filter logs every 5xx at ERROR and every 4xx at INFO with `error.code`.
- Covers: NFR-009 (diagnosability), NFR-011 (i18n key per code).

### 2.8 Pagination
- Type: other (`@dabba/contracts/pagination`, `paginate()` helper) - Contract
- Purpose: one list convention.
- Inputs (query): `limit` int 1..`pagination.maxLimit` (default `pagination.defaultLimit` = 25, max 100); `cursor` opaque string from a previous response.
- Outputs: `{ "items": [ ... ], "page": { "limit": 25, "nextCursor": "opaque|null" } }`. `nextCursor` is `null` on the last page. Ordering must be deterministic (sort key plus `id` tie-break); each list endpoint documents its default order. Offset pagination and total counts are not offered by default.
- Errors: bad `limit` -> `PLT_VALIDATION_FAILED`; unreadable cursor -> `PLT_INVALID_CURSOR`.
- Preconditions / postconditions: a cursor is valid for 24 h against the same filter set. Lists that are naturally bounded (at most 200 items, e.g. a rider's day list) may return a plain `{ "items": [...] }` if the endpoint says so.
- Covers: NFR-001 (bounded queries), NFR-009.

### 2.9 Idempotency-Key
- Type: other (`@Idempotent()` route decorator + interceptor, table `platform.idempotency_record`) - Contract
- Purpose: safe client retries of state-changing calls (mobile networks, rider offline sync, payments).
- Inputs: request header `Idempotency-Key` (client-generated UUIDv4 or ULID, 16-64 chars of `[A-Za-z0-9_-]`). Required on every route marked `@Idempotent()`. Every `POST` that creates a resource, moves money or changes subscription/order state MUST be marked; `PUT` and `DELETE` are naturally idempotent and need not be.
- Outputs: first execution returns the normal response and stores `(principal, key, method, path template + params, SHA-256 of body, status, body)` in the same DB transaction as the business effect. A retry with the same key and same request returns the stored status and body with header `Idempotent-Replayed: true`.
- Errors: header missing on a marked route -> `PLT_IDEMPOTENCY_KEY_REQUIRED`; same key with a different method, path or body hash -> `PLT_IDEMPOTENCY_KEY_REUSED`; same key while the first call is still running and lock wait exceeds 10 s -> `PLT_IDEMPOTENCY_IN_PROGRESS` (409, `Retry-After: 2`).
- Preconditions / postconditions: scope is per authenticated principal (`userId`), so two users may use the same key. Records are kept `idempotency.ttlHours` (default 72) then purged. Stored for 2xx and for deterministic 4xx (400, 404, 409, 422); never for 5xx or 429 (the key stays usable).
- Idempotency / side effects: endpoints that sync offline data (rider marks) additionally carry client-generated mark IDs in the body so dedupe survives beyond the TTL (delivery owns, NFR-002).
- Covers: NFR-002 (supports), NFR-004, NFR-009; supports REQ-003, REQ-031, REQ-032, REQ-051, REQ-052.

### 2.10 API versioning and request conventions
- Type: other - Contract
- Purpose: stable base for the four clients.
- Rules: all endpoints live under `/api/v1/`. JSON only, UTF-8, `camelCase` fields, enum values `lower_snake_case`, `Instant` and `BusinessDate` strings, money `...Paise`, IDs `...Id` (strings). A breaking change (removed/renamed field, changed meaning, new required input) needs `/api/v2/` for that endpoint family and the `v1` family stays for at least `api.deprecationDays` (default 90) after a mobile minimum-version rollout; additive changes (new optional field, new enum value documented as "clients must ignore unknown values") stay in `v1`. Request headers: `Authorization: Bearer <token>`, `Accept-Language` (locale, section 2.21), `X-Request-Id` (optional, echoed or generated, returned as `X-Request-Id`), `traceparent` (W3C, propagated), `X-App-Version` and `X-App-Platform` (mobile and web, logged only). Concurrency-controlled resources return `ETag: "<version>"` and require `If-Match` on update.
- Errors: unknown version -> 404 `PLT_NOT_FOUND`; body over `http.maxBodyBytes` (default 1,048,576; upload endpoints excepted) -> `PLT_PAYLOAD_TOO_LARGE`.
- Idempotency / side effects: unknown request fields are rejected (`whitelist` + `forbidNonWhitelisted`) with `PLT_VALIDATION_FAILED`.
- Covers: NFR-009; supports all client modules.

### 2.11 Auth guard contract (roles)
- Type: function (`@dabba/platform/auth`) - Contract. Identity implements the token side; platform provides the guard.
- Purpose: one way for a module to declare who may call an endpoint, without knowing how tokens work.
- Inputs: decorators `@Roles('cook','ops')` (any-of; roles are exactly `customer | cook | rider | ops`), `@Public()` (no token needed, e.g. health, client-config, sign-in), `@AnyRole()` (any valid authenticated user). Port `TokenVerifier { verify(bearerToken: string): Promise<Principal> }` registered by identity under DI token `TOKEN_VERIFIER`. Types: `Principal { userId: Id<'usr'>; roles: Role[] (at least one); sessionId: Id<'ses'>; issuedAt: Instant; expiresAt: Instant }`, `Actor` (section 4.3).
- Outputs: the guard puts `Principal` in `RequestContext`; controllers read it with `@CurrentPrincipal()`.
- Errors: no/invalid/expired token -> 401 `PLT_UNAUTHENTICATED` (`details[0].code` = `token_missing | token_invalid | token_expired`); valid token but none of the required roles -> 403 `PLT_FORBIDDEN`.
- Preconditions / postconditions: default deny: a route with neither `@Roles`, `@AnyRole` nor `@Public` fails application start. Role checks are coarse; resource ownership (a customer sees only their own subscription) is the owning module's job and returns 404 for others' resources. `DevTokenVerifier` (`Bearer dev:<userId>:<role>`) exists for local/test only and the app refuses to start in `staging`/`production` if it is registered.
- Idempotency / side effects: none beyond a `PLT_UNAUTHENTICATED`/`PLT_FORBIDDEN` log line (no token content logged).
- Covers: NFR-006; supports REQ-057.

### 2.12 UnitOfWork (transaction context)
- Type: function (`@dabba/platform` `UnitOfWork`) - Contract
- Purpose: one place that opens a PostgreSQL transaction and makes it ambient, so repositories, the outbox, the audit log, idempotency record and job enqueue all commit or roll back together.
- Inputs: `run<T>(fn: (tx) => Promise<T>, opts?: { isolation?: 'read_committed' | 'repeatable_read' | 'serializable'; readOnly?: boolean; retrySerialization?: number }): Promise<T>`; `current(): Tx | undefined`; `lockRows` helpers (`SELECT ... FOR UPDATE`) and `advisoryLock(key: string)`.
- Outputs: result of `fn`; commit on resolve, rollback on throw.
- Errors: serialization failure (SQLSTATE 40001) or deadlock (40P01) is retried up to `retrySerialization` (default 3, jittered 20-200 ms) then surfaces `PLT_CONFLICT` (409, retryable). Nested `run` joins the outer transaction (no savepoints unless `{ savepoint: true }`).
- Preconditions / postconditions: HTTP handlers marked `@Transactional()` run entirely in one UoW (default for non-GET routes). Never hold a transaction open across a call to an external service (Razorpay, Maps, FCM, WhatsApp).
- Idempotency / side effects: owns the post-commit hook `afterCommit(fn)`.
- Covers: NFR-003, NFR-004, NFR-008 (supports; orders and billing rely on it for capacity and ledger).

### 2.13 Domain event envelope
- Type: event (schema in `@dabba/contracts/events`) - Contract
- Purpose: one shape for every event so consumers, audit and logs can trace causes (NFR-008).
- Shape: see 4.2. Naming: `<module>.<aggregate>.<past_tense_event>`, all lowercase, e.g. `subscriptions.adjustment.skipped`, `orders.meal.substituted`, `platform.calendar.holiday_added`. Payload types live in `@dabba/contracts/events/<module>.ts`; the producing module owns the file (CODEOWNERS) and the event name list is exported as a TypeScript union.
- Rules: `schemaVersion` starts at 1. Adding optional payload fields does not bump it. A breaking change bumps it and the producer publishes both versions for `events.dualPublishDays` (default 30) so consumers can migrate. Payloads carry identifiers and facts, not contact details, addresses or allergies; a field that must carry personal data is marked `pii: true` in its schema and needs platform review. Max serialised size 64 KB.
- Errors: publishing an event whose payload fails its registered JSON Schema -> throws `PLT_VALIDATION_FAILED` before the transaction commits (so bad events never persist).
- Covers: NFR-008; supports REQ-020, REQ-038 (stage events) and every cross-module flow.

### 2.14 EventBus (publish/subscribe with transactional outbox)
- Type: function (`@dabba/platform` `EventBus`) - Contract
- Purpose: in-process publish/subscribe where an event is delivered only if the publishing transaction committed.
- Inputs: `publish<E extends DomainEvent>(event: NewEvent<E>): Promise<EventId>` where `NewEvent` omits `id`, `occurredAt`, `actor`, `correlationId` (filled from `Clock` and `RequestContext`) and supplies `type`, `aggregateType`, `aggregateId`, `payload`, optional `causationId`, optional `schemaVersion` (default current). `subscribe(consumerId: string, types: EventType[], handler: (event, ctx) => Promise<void>, opts?: { maxAttempts?: number })` or the decorator `@OnEvent(consumerId, types)`. `consumerId` is `<module>.<handler-name>` and is the idempotency scope.
- Outputs: `publish` returns the new event ID after inserting into `platform.outbox_event` and one `platform.outbox_delivery` row per registered consumer, inside the caller's transaction.
- Errors: called outside a UoW -> `PLT_NO_ACTIVE_TRANSACTION` (500, programmer error); schema failure as in 2.13.
- Preconditions / postconditions: delivery is at-least-once, in `seq` order per consumer when nothing fails; after a failed attempt later events for the same aggregate may overtake, so consumers must be order-tolerant (check current state, use `occurredAt`). The relay runs in every app instance (claims with `FOR UPDATE SKIP LOCKED`, batch `outbox.batchSize` = 100, poll `outbox.pollIntervalMs` = 500 plus a Postgres `NOTIFY` wake-up). Retries use exponential backoff `min(outbox.backoffBaseMs * 2^(attempt-1), 900000)` ms with jitter, up to `outbox.maxAttempts` (default 8), then the delivery becomes `dead`: metric `dabba_platform_outbox_dead_total`, ERROR log, error-tracking event, and it appears in the admin dead-letter list (2.29). A handler throwing `PermanentError` goes straight to `dead`.
- Idempotency / side effects: see 2.15. Subscribers added after an event was published do not receive it.
- Covers: NFR-008, NFR-009, NFR-002 (supports); supports REQ-009, REQ-028, REQ-038, REQ-047.

### 2.15 Event consumer contract (idempotent consumers)
- Type: function (part of `EventBus.subscribe`) - Contract
- Purpose: duplicates and replays cause no double effect (double credit, double notification).
- Rules: the bus runs each handler inside a UoW and, in that same transaction, inserts `(consumer_id, event_id)` into `platform.consumer_receipt`; if the row already exists the handler is skipped and the delivery marked delivered. Therefore a handler's database effects are exactly-once; effects on external systems (push, WhatsApp, Razorpay) must use their own idempotency key derived from `event.id` (e.g. Razorpay `Idempotency` header = `event.id`). Handlers must not publish events outside the UoW they are given; events they publish carry `causationId = incoming event.id` automatically.
- Errors: handler exceptions follow the retry rules in 2.14.
- Covers: NFR-004, NFR-008; supports REQ-042, REQ-043.

### 2.16 JobRunner (scheduled jobs)
- Type: function (`@dabba/platform` `JobRunner`) - Contract
- Purpose: run time-based work (generate the day's order book, weekly payout, lateness sweeps) exactly once per tick across instances.
- Inputs: `register(def: JobDefinition)` where `JobDefinition { name: '<module>.<job>'; schedule: { cron: string; timezone?: string } | { everySeconds: number }; handler(ctx: JobContext): Promise<void>; timeoutSeconds?: number; retry?: { maxAttempts?: number; backoffSeconds?: number[] }; catchUp?: 'none' | 'latest'; enabledFlag?: string }`; `JobContext { runId: Id<'run'>; jobName; scheduledFor: Instant; businessDate: BusinessDate; attempt: int; signal: AbortSignal }`.
- Defaults: `cron` is 5-field standard cron, evaluated in `timezone` (default `Asia/Kolkata`); `everySeconds` min 5, ticks aligned to epoch multiples so all instances agree; `timeoutSeconds` 300; `retry.maxAttempts` 3, `backoffSeconds` `[30, 120, 600]`; `catchUp` `none`.
- Outputs: a row in `platform.job_run` per tick (`PRIMARY KEY (job_name, scheduled_for)`) with status `running | succeeded | retry_wait | failed`.
- Errors: duplicate `name` at boot or invalid cron -> application start fails. Handler exceptions -> retry; after the last attempt status `failed`, metric `dabba_platform_job_failures_total{job}`, ERROR log and error-tracking event.
- Preconditions / postconditions: every instance runs a scheduler loop every `jobs.pollSeconds` (default 1); for each due tick it `INSERT ... ON CONFLICT DO NOTHING` into `job_run`; only the instance whose insert succeeded runs the tick (single claimant). The claimant holds a lease (`jobs.leaseSeconds` 120, heartbeat every `jobs.heartbeatSeconds` 30). If the process dies, another instance may take the run after the lease expires; therefore handlers MUST be idempotent per `scheduledFor` (use `scheduledFor`/`runId` as the idempotency key for their effects). `catchUp: 'latest'` runs only the most recent missed tick, and only if it is no older than `jobs.catchUpWindowMinutes` (default 60); otherwise missed ticks are skipped and a WARN `job.tick_missed` is logged. Jobs whose `enabledFlag` is off are skipped. On SIGTERM the runner stops claiming and lets running jobs finish up to 25 s, then aborts them via `signal` and releases the lease.
- Idempotency / side effects: see above.
- Covers: NFR-009, NFR-005 (supports order generation before the cut-off), NFR-004; supports REQ-026.

### 2.17 JobQueue (background jobs)
- Type: function (`@dabba/platform` `JobQueue`) - Contract
- Purpose: deferred or retryable work started by code (send a notification batch, generate a report file, call Razorpay with retries) without blocking a request.
- Inputs: `enqueue<T>(job: { name: '<module>.<job>'; payload: T; runAt?: Instant; dedupeKey?: string; maxAttempts?: number }): Promise<Id<'job'>>`; `registerWorker(name, handler(ctx: { jobId, payload, attempt, signal }), opts?: { concurrency?: number })` (default concurrency 4 per instance).
- Outputs: job ID. `enqueue` joins the active UoW (so a job exists only if the surrounding transaction commits); outside a UoW it commits on its own.
- Errors: payload over 64 KB -> `PLT_PAYLOAD_TOO_LARGE`; unknown worker name at claim time -> job stays `queued` and WARN `job.no_worker`.
- Preconditions / postconditions: backed by table `platform.job_queue` and claimed with `FOR UPDATE SKIP LOCKED` ordered by `run_at, created_at`; at-least-once; same retry/backoff/lease rules as 2.16 (default `maxAttempts` 5, backoff `[10, 60, 300, 900]` s); a `dedupeKey` is unique among jobs not yet finished (re-enqueue returns the existing ID). Finished jobs are kept `jobs.runRetentionDays` (30).
- Idempotency / side effects: handlers must be idempotent (key = `jobId`).
- Covers: NFR-009, NFR-001; supports REQ-044.

### 2.18 AuditLog
- Type: function (`@dabba/platform` `AuditLog`) - Contract
- Purpose: append-only record of who did what, when, with what before/after, and the event that caused it (NFR-008).
- Inputs: `append(entry: { action: string; subject: { type: string; id: string }; before?: object | null; after?: object | null; causeEventId?: Id<'evt'>; reason?: string })`; `actor`, `occurredAt`, `requestId`, `correlationId` are filled from context. `query(filter: { subjectType?; subjectId?; actorUserId?; action?; causeEventId?; from?: Instant; to?: Instant }, page): Page<AuditEntry>`.
- Outputs: `append` returns `Id<'aud'>`; entry shape in 4.4.
- Errors: `before`+`after` over `audit.maxPayloadBytes` (default 65,536) -> `PLT_PAYLOAD_TOO_LARGE`; called outside a UoW -> `PLT_NO_ACTIVE_TRANSACTION`.
- Preconditions / postconditions: `append` runs inside the caller's transaction so the audit row exists if and only if the change committed. Rows cannot be updated or deleted: DB trigger raises on `UPDATE`/`DELETE`, and the runtime DB role has only `INSERT`/`SELECT` on `platform.audit_log`. Fields named in the PII registry (2.24) are redacted from `before`/`after` before storage (stored as `"[redacted]"`).
- Mandatory use (checked in code review and by contract tests in owning modules): every money movement and ledger entry (billing), every credit and compensation, every payout, every fault decision (delivery/billing), every substitute assignment and capacity override (orders), every role or account-status change and cook registration decision (identity), every config override and holiday change (platform). `action` is `<module>.<aggregate>.<verb>`.
- Idempotency / side effects: not idempotent by itself; event-driven writers must derive writes from `receipt`-guarded handlers so a replay does not duplicate.
- Covers: NFR-008; supports REQ-020, REQ-042, REQ-043.

### 2.19 ConfigService
- Type: function (`@dabba/platform` `ConfigService`, `defineConfig`) - Contract
- Purpose: typed, validated, per-environment configuration; no module reads `process.env` directly.
- Inputs: `defineConfig({ key, schema (zod), default?, owner, description, runtimeEditable?: boolean, clientVisible?: boolean, requiredIn?: ('staging'|'production')[] })` at module load; `get<T>(key): T`; `getAll(prefix?)`; `onChange(key, cb)`.
- Outputs: effective value. Resolution order (highest wins): runtime override row (only if `runtimeEditable`) > environment variable `DABBA_<KEY>` (dots to `__`, camelCase to `UPPER_SNAKE`, e.g. `schedule.cutOffHours` -> `DABBA_SCHEDULE__CUT_OFF_HOURS`) > `config/<env>.json` in the repo (non-secret) > code default. Environments: `local | test | staging | production`.
- Errors: unknown key -> throws at call site; invalid value or missing `requiredIn` value at start -> application start fails listing every bad key (fail fast); invalid runtime override -> `PLT_CONFIG_INVALID_VALUE`.
- Preconditions / postconditions: secrets are never config (use SecretsProvider, 2.23). Runtime overrides are re-read every `config.refreshSeconds` (default 30) by every instance. Key names are `<owner-module>.<name>` camelCase.
- Idempotency / side effects: each override write is audited (2.18) with `reason` required for keys under `schedule.`, `billing.`, `compensation.`.
- Covers: NFR-005, NFR-009, NFR-008; supports REQ-007, REQ-045.

### 2.20 FeatureFlags
- Type: function (`@dabba/platform` `FeatureFlags`, decorator `@RequiresFlag(name)`) - Contract
- Purpose: keep Release 2 (M7, "Later") code in the build but dark in production.
- Inputs: `isEnabled(flag: FlagName): boolean`; `@RequiresFlag('release2.ratings')` on a controller or handler.
- Outputs: flags are boolean config keys named `flag.<name>`, `runtimeEditable: true`, `clientVisible: true`, default `false` in every environment except `local` and `test` (default `true` there so Release 2 code is exercised by tests).
- Release 2 flags (fixed names, all default `false` in staging and production): `flag.release2.ratings` (REQ-015, REQ-059), `flag.release2.newCookBoost` (REQ-016), `flag.release2.compensation` (REQ-017, REQ-018, REQ-019), `flag.release2.faultDecision` (REQ-020, REQ-021), `flag.release2.sharedSubscriptions` (REQ-012). A flag turned off makes its endpoints return 404 `PLT_FEATURE_DISABLED` and its jobs/consumers do nothing. Boolean only; percentage or per-user rollout is not provided (soft launch, OQ-35, is handled by data, not flags).
- Errors: unknown flag name -> start fails (flag names are a TypeScript union).
- Covers: NFR-009; supports REQ-012, REQ-015 to REQ-021, REQ-059.

### 2.21 i18n framework
- Type: function/library (`@dabba/i18n`) - Contract
- Purpose: English plus one local language for the cook and rider apps (A-19, NFR-011); same mechanism for customer and ops apps if OQ-19 adds languages.
- Rules: library i18next with ICU message format (plurals, numbers). Resource files `modules/platform/i18n/locales/<locale>/<namespace>.json`; namespaces `common`, `errors`, and one per client module (`customer`, `cook`, `rider`, `ops`). Key naming: `<area>.<screen_or_component>.<element>` lowercase snake segments joined by dots, e.g. `cook.menu.save_button`; API errors use `errors.<CODE>` with the full code (e.g. `errors.SUB_CUTOFF_PASSED`) and may interpolate `{{cutOffTime}}` from `params`. Locale codes BCP 47. Supported locales are config `i18n.supportedLocales` (default `["en"]`) and `i18n.localLocale` (default `null` until OQ-19 is closed); the cook and rider apps expose the local language only when set. Fallback chain: user locale -> its base language -> `en`; a missing key falls back to `en`, and never shows the raw key (dev builds show `[missing:key]`).
- Locale selection: stored user preference (identity field `user.locale`), else device locale if supported, else `en`. Backend sends `Accept-Language`-independent English `message` only; localized text is produced on clients and, for WhatsApp/push, by notifications using the same resource files and the recipient's locale.
- Formatting: `formatInr`, dates and times shown in IST using `Intl` with the locale (`en-IN` grouping for English); never format on the server for display.
- CI gates: all keys used in code exist in `en`; no unused or duplicate keys; for `cook` and `rider` namespaces, once `i18n.localLocale` is set, 100% of `en` keys must have a local-language value before a release build (NFR-011 gate); pseudo-locale `en-XA` build for layout tests (long strings).
- Errors: n/a at runtime (fallback).
- Covers: NFR-011.

### 2.22 Observability
- Type: other (`@dabba/platform/observability`; mobile/web SDK wrappers) - Contract
- Purpose: one logging, tracing, metrics and error-tracking setup (Proposed defaults in 2.34).
- Logging rules: structured JSON, one line per event, stdout; fields `ts`, `level`, `msg`, `service`, `env`, `version`, `module`, `traceId`, `spanId`, `requestId`, `userId` (opaque ID only), `eventId`, `jobName`, `error.code`, `durationMs`. Levels ERROR/WARN/INFO/DEBUG (DEBUG off in production). Redaction (pino `redact` + regex scrub) of: `authorization`, `cookie`, `phone`, `address`, `name`, `email`, `allergies`, `dietaryRestrictions`, `otp`, tokens, and any 13-19 digit run that passes a Luhn check; request/response bodies are not logged by default.
- Tracing: OpenTelemetry SDK, W3C `traceparent` accepted from clients and propagated to outbound calls, outbox events (stored as `traceId` in the event row) and job runs; spans for HTTP, DB queries, outbox handlers, jobs, and each external call. Sampling: 100% of errors, 10% of other traces in production (`otel.sampleRatio`).
- Metrics: OpenTelemetry metrics, names `dabba_<module>_<name>_<unit>`, low-cardinality labels only (never user or order IDs). Mandatory platform metrics: `dabba_http_server_duration_seconds{route,method,status_class}`, `dabba_platform_outbox_lag_seconds`, `dabba_platform_outbox_pending`, `dabba_platform_outbox_dead_total`, `dabba_platform_job_duration_seconds{job}`, `dabba_platform_job_failures_total{job}`, `dabba_platform_job_start_delay_seconds{job}`, `dabba_db_pool_in_use`, `dabba_platform_calendar_unconfirmed_lookups_total`. Business metrics are defined by owners (e.g. delivery emits the on-time ratio, PT-08).
- Error tracking: every unhandled exception and every `PLT_INTERNAL` is sent with `traceId`, release version and user ID only (no PII); mobile and web apps use the same service with source-map/symbol upload in CI.
- Alarms (provisioned by platform, thresholds in section 6): availability probe failure, 5xx rate, p95 latency, outbox lag, any dead letter, job failure, RDS CPU/storage/connections, certificate expiry, budget.
- Errors: telemetry failures never fail a request (drop and count `dabba_platform_telemetry_dropped_total`).
- Covers: NFR-009, NFR-006, NFR-008.

### 2.23 Security baseline and secrets
- Type: other (`SecretsProvider`, `ObjectStorage`, HTTP middleware, CI checks) - Contract
- Purpose: the minimum every module inherits (NFR-006, NFR-007).
- Interfaces: `SecretsProvider.get(name): Promise<string>` (AWS Secrets Manager in AWS, `.env.local` in local; values cached 5 min); `ObjectStorage.createUploadUrl({ purpose: 'reception_photo'|'cook_id_document'|'report_export'|..., contentType, maxBytes }): { url, key, expiresAt }` and `createDownloadUrl(key): { url, expiresAt }` (presigned, TTL `storage.presignTtlSeconds` default 300, buckets private, SSE-KMS); HTTP middleware: Helmet headers, CORS allow-list `http.corsOrigins` (ops-web origin only; mobile apps are not browsers), rate limiting `http.rateLimit.perMinutePerPrincipal` (default 120; per IP 300 for unauthenticated); input validation on every DTO.
- Rules: see BR-47 to BR-60.
- Errors: `PLT_RATE_LIMITED` 429 with `Retry-After`; upload outside `maxBytes` or content type allow-list (images `image/jpeg`, `image/png`, `image/webp`, max 5 MB; documents also `application/pdf`, max 10 MB) -> `PLT_VALIDATION_FAILED`.
- Covers: NFR-006, NFR-007.

### 2.24 PII registry, data-subject and retention hooks
- Type: function (`@dabba/platform/privacy`) - Contract
- Purpose: let every module declare what personal data it holds so redaction, erasure/export and retention are uniform (NFR-006, NFR-007).
- Inputs: `registerPersonalData({ module, entity, fields: [{ name, class: 'contact'|'location'|'health'|'identity_document'|'financial_ref'|'other' }], erase(userId, ctx): Promise<{ erased: number; retained: { reason: string; until?: Instant }[] }>, export(userId): Promise<object> })`; `registerRetention({ dataset: string; retainFor: string /* ISO-8601 duration */; action: 'delete'|'anonymise'; run(cutoff: Instant): Promise<number> })`.
- Outputs: platform job `platform.retention_sweep` (daily 02:00 IST) calls each retention `run`; `DataSubjectService.exportFor(userId)` and `eraseFor(userId)` call every registered handler (used by an ops-run procedure; there is no end-user endpoint in Release 1).
- Preconditions / postconditions: `erase` must anonymise rather than delete records the business must keep (ledger, payouts, audit) and report them under `retained`. Whether and how long to keep them is a legal question (OQ-23, OQ-41 (platform)).
- Errors: a registered handler that throws marks the sweep run `failed` and alarms; other handlers still run.
- Covers: NFR-006, NFR-007.

### 2.25 Testing kit
- Type: function (`@dabba/testing`) - Contract
- Purpose: let every module test against the shared contracts.
- Contents: `FakeClock`; `startTestDatabase()` (Testcontainers PostgreSQL with all module migrations); `testPrincipal(role)`; `InMemoryEventBus` flushing helper `drainOutbox()` (runs the real relay until empty); `expectAudit(...)`; `expectEvent(...)`; contract-test helper that asserts an OpenAPI response matches the error envelope; `runJobTick(name, scheduledFor)`.
- Covers: NFR-003, NFR-004, NFR-008 (verification support); supports plan.md section 9.

### 2.26 Health and version endpoints
- Type: HTTP
- `GET /api/v1/health/live` - `@Public()`. 200 `{ "status": "ok" }` whenever the process answers. Used by the container liveness probe.
- `GET /api/v1/health/ready` - `@Public()`. 200 `{ "status": "ok", "checks": { "database": "ok", "migrations": "ok", "outboxLagSeconds": 0.4 } }` when the database answers in 1 s, all migrations are applied, and outbox lag is below `health.maxOutboxLagSeconds` (default 60); otherwise 503 `PLT_UNAVAILABLE` with the failing checks in `details`. Used by the load balancer; does not call external providers.
- Errors: 503 as above. Idempotency: GET. Covers: NFR-009.

### 2.27 Holiday and calendar admin
- Type: HTTP
- `GET /api/v1/holidays?from=YYYY-MM-DD&to=YYYY-MM-DD` - `@AnyRole()`. 200 `{ "items": [{ "date": "2026-01-26", "name": "Republic Day" }] }`; range max 400 days.
- `PUT /api/v1/holidays/{date}` - `@Roles('ops')`, `@Idempotent()` not required (naturally idempotent). Body `{ "name": "string 1..100" }`. Creates or renames the holiday. 200 returns the holiday. Errors: `date` before today (IST) -> `PLT_HOLIDAY_IN_PAST`.
- `DELETE /api/v1/holidays/{date}` - `@Roles('ops')`. 204; unknown date -> 404; past date -> `PLT_HOLIDAY_IN_PAST`.
- `PUT /api/v1/holidays/years/{year}/confirmation` - `@Roles('ops')`. Marks the year's holiday list as complete (`confirmedAt`, `confirmedBy`). 200 `{ "year": 2027, "confirmedAt": "..." }`.
- Side effects: add/remove publishes `platform.calendar.holiday_added` or `platform.calendar.holiday_removed` (payload `{ date, name }`) and an audit entry (`platform.holiday.added|removed|renamed`) in the same transaction. Consumers (subscriptions, orders) decide what a changed working day means for existing subscriptions and orders; platform does not touch them. A daily job `platform.calendar_check` (06:00 IST) logs ERROR and raises alarm `calendar_year_unconfirmed` when the current year, or next year from 1 December, is not confirmed.
- Covers: NFR-005, NFR-008; supports REQ-004, REQ-005, REQ-046.

### 2.28 Config and client-config endpoints
- Type: HTTP
- `GET /api/v1/client-config` - `@Public()`. 200 `{ "version": "<hash>", "values": { "schedule.cutOffHours": 6, "schedule.deliveryWindowEnd": "12:30", "i18n.supportedLocales": ["en"], "flag.release2.ratings": false, ... } }` containing only keys with `clientVisible: true`; response header `Cache-Control: max-age=60`. Mobile and web apps call it at start and daily.
- `GET /api/v1/config` - `@Roles('ops')`. 200 list of all non-secret keys: `{ key, owner, value, source: 'default'|'file'|'env'|'override', runtimeEditable, description, updatedAt?, updatedBy? }`.
- `PUT /api/v1/config/{key}` - `@Roles('ops')`. Body `{ "value": <json>, "reason": "string 5..500" }`, header `If-Match: "<version>"`. Errors: key not `runtimeEditable` -> `PLT_CONFIG_NOT_EDITABLE`; value fails schema -> `PLT_CONFIG_INVALID_VALUE`; stale version -> `PLT_PRECONDITION_FAILED`; header missing -> `PLT_PRECONDITION_REQUIRED`. Writes an audit entry with before/after and `reason`.
- `DELETE /api/v1/config/{key}` - `@Roles('ops')`. Removes the override (back to env/file/default); audited. 204.
- Covers: NFR-005, NFR-008, NFR-009; supports REQ-007, REQ-045.

### 2.29 Audit query and operations endpoints
- Type: HTTP, all `@Roles('ops')`, read-mostly.
- `GET /api/v1/audit-log` - query params `subjectType`, `subjectId`, `actorUserId`, `action`, `causeEventId`, `from`, `to`, `limit`, `cursor`. 200 `Page<AuditEntry>` newest first. At least one of `subjectId`, `actorUserId`, `causeEventId` or a `from`/`to` window of at most 31 days is required, else `PLT_VALIDATION_FAILED`.
- `GET /api/v1/admin/job-runs?jobName&status&from&to` - 200 `Page<{ jobName, scheduledFor, status, attempts, startedAt, finishedAt, lastError }>`.
- `GET /api/v1/admin/event-deliveries?status=dead` - 200 `Page<{ eventId, type, consumerId, attempts, lastError, createdAt }>`.
- `POST /api/v1/admin/event-deliveries/{eventId}/{consumerId}/retry` - re-queues one dead delivery (status `pending`, attempts 0). 202. Audited. 404 if not dead.
- Covers: NFR-008, NFR-009.

### 2.30 Events published by platform
- Type: event
- `platform.calendar.holiday_added` v1, payload `{ date: BusinessDate, name: string }`, aggregate `holiday`/`date`.
- `platform.calendar.holiday_removed` v1, payload `{ date: BusinessDate, name: string }`.
- Planned consumers: subscriptions, orders (react to a changed working day). Platform consumes no events.
- Covers: NFR-005, NFR-008.

### 2.31 CI pipeline contract
- Type: other - Contract (provider-neutral; OQ-36 open)
- Required pipeline stages for every pull request (a provider implementation must provide all; the default implementation is labelled in 2.34): (1) checkout and install with a locked package manager (`pnpm install --frozen-lockfile`), cached; (2) lint (ESLint) and format check; (3) type-check (`tsc --noEmit`, project references) for affected packages; (4) unit tests for affected packages; (5) integration tests against a real PostgreSQL container, including all module migrations; (6) contract checks: OpenAPI generated from code, compared with the committed `openapi.json`, breaking-change detector fails the build unless the PR carries a `breaking-api` label and a `/api/v2` route; error-code catalogue and ID-prefix registry uniqueness; event JSON-Schema compatibility check; i18n key check (2.21); (7) module-boundary checks (BR-61); (8) security: dependency vulnerability scan (fail on critical/high with a fix available), secret scan (gitleaks), IaC static scan, container image scan on build; (9) build artefacts (backend image, ops-web bundle); (10) required status checks and at least one approving review before merge to `main`.
- On merge to `main`: build and push image tagged with commit SHA, run migrations as a one-off task, deploy to staging automatically, run smoke tests (`/health/ready`, one authenticated read, one idempotent write, one event round-trip); production deploy is a manual approval of the same image, rolling with automatic rollback if `/health/ready` or the 5xx alarm fails within 10 minutes; no production deploy between 05:00 and 13:30 IST on working days (critical window, PT-05) except an approved hotfix. Mobile: pull requests build a preview with Expo EAS on request; `main` builds internal-track binaries and OTA updates to the `staging` channel; production binaries and OTA need manual approval. Credentials to AWS use short-lived OIDC federation, not stored keys.
- Pipeline time targets (proposed): pull-request pipeline p90 <= 15 minutes; main-to-staging <= 20 minutes.
- Covers: NFR-006, NFR-007, NFR-009.

### 2.32 AWS infrastructure baseline
- Type: other - Contract (Terraform/CDK details in 2.34)
- Expectations (all in `ap-south-1`, NFR-006 data residency): separate AWS accounts for `staging` and `production` under one organisation (Proposed default, to confirm, OQ-44 (platform)); VPC across 2 Availability Zones, public subnets for the load balancer only, private subnets for compute and database; Application Load Balancer with ACM certificates and AWS WAF managed rule groups; backend on ECS Fargate (initial size, to be revised after load test: 2 tasks of 1 vCPU / 2 GB in production, 1 task in staging; autoscale 2 to 6 on CPU 60%); PostgreSQL on Amazon RDS (production Multi-AZ, staging single-AZ; initial class 2 vCPU / 8 GB, gp3 storage with autoscaling, encryption with KMS, automated backups with point-in-time recovery retained 14 days, deletion protection, parameter `rds.force_ssl=1`); S3 buckets (uploads, exports, ops-web static site, logs) private with block-public-access and SSE-KMS; CloudFront in front of the ops-web bucket; Secrets Manager and KMS; CloudWatch Logs, metrics and alarms, X-Ray/ADOT for traces; SNS topics for alarms; ECR; AWS Budgets and cost-allocation tags `project=dabba`, `env`, `module`. Outbound internet through NAT for Razorpay, Google Maps, FCM and WhatsApp APIs; no public database access; administrators use SSO and a bastion-less session tool.
- Environments: `local` (docker-compose PostgreSQL, no AWS), `staging` (Razorpay test mode, WhatsApp test number, synthetic data only), `production`. Production data is never copied to lower environments (plan.md section 9).
- Backup and recovery: RDS PITR (PT-06 RPO), daily snapshot copied to a second AWS region (Hyderabad `ap-south-2`, Proposed default, to confirm: copies must stay in India); restore drill every quarter and before launch, with measured RTO recorded (PT-07).
- Covers: NFR-001, NFR-006, NFR-009, NFR-010.

### 2.33 Monorepo layout and tooling
- Type: other - Contract
- Layout: `modules/<slug>/` per plan; platform exposes three workspace packages: `@dabba/contracts` (`modules/platform/contracts`, framework-free, usable by React Native and Vite), `@dabba/platform` (`modules/platform/src`, NestJS runtime), `@dabba/i18n` (`modules/platform/i18n`), plus `@dabba/testing` (`modules/platform/testing`) and `infra/` (`modules/platform/infra`). Generated TypeScript API client `@dabba/api-client` (from OpenAPI via `openapi-typescript`) is published inside the workspace for the four apps.
- Rules: see BR-61 to BR-64.
- Covers: NFR-009, NFR-006.

### 2.34 Proposed technology defaults (items plan.md section 4 left open)
- Type: other. Each row is "Proposed default, to confirm" with Aniruddha/Rahul/User; alternatives are recorded so a change is cheap. Owner column = module that details it.

| ID | Decision | Proposed default, to confirm | Why | Alternatives | Owner |
|----|----------|------------------------------|-----|--------------|-------|
| PD-01 | CI provider (OQ-36 open) | Provider-neutral pipeline in 2.31. Labelled default implementation: GitHub Actions, on the assumption that the repository is hosted on GitHub (unconfirmed, OQ-36) | Native OIDC to AWS, matrix builds, mature caching | GitLab CI, Bitbucket Pipelines, AWS CodeBuild | platform |
| PD-02 | Infrastructure as code | AWS CDK v2 in TypeScript | Same language as the team; typed constructs; AWS-only target | Terraform/OpenTofu (more portable, HCL), Pulumi (TS, extra vendor) | platform |
| PD-03 | Background job queue | Database-backed on PostgreSQL (`platform.job_queue`, `FOR UPDATE SKIP LOCKED`), behind the `JobQueue` interface | One datastore to run; enqueue is transactional with business changes (no lost or phantom jobs); volume is tiny (about 2,000 orders per day, tens of thousands of jobs per day); no extra infrastructure cost while budget is unknown (NFR-010). Revisit (SQS or BullMQ with Redis) if sustained above about 50 jobs per second or if DB load from polling shows in the load test | SQS + Lambda/workers; BullMQ + ElastiCache Redis; pg-boss library | platform |
| PD-04 | Mobile offline store | `expo-sqlite` (SQLite, WAL) with a small typed access layer, plus an append-only "mark outbox" table the rider app owns | First-party Expo module; durable and transactional (marks survive app kill and reboot, NFR-002); no sync framework imposed - our sync is a custom idempotent push of marks and pull of tasks | WatermelonDB (more machinery), MMKV (key-value only, no transactions across records), Realm (vendor sync product reported as deprecated; to verify) | rider-app |
| PD-05 | Authentication approach | Phone number login with one-time password (OTP) delivered by WhatsApp Business authentication template, with SMS fallback through a registered Indian SMS provider (provider TBD; Indian SMS needs sender and template registration with lead time - to verify). Session: short-lived access token (JWT, 15 min) plus rotating refresh token (30 days, stored hashed server-side, bound to device/session), tokens kept in the device secure store; ops-web keeps the access token in memory and the refresh token in an `HttpOnly` `Secure` `SameSite=Strict` cookie. Platform only fixes the `Principal`/`TokenVerifier` contract (2.11); identity details everything else | Matches OQ-28 (WhatsApp selected, SMS not yet); avoids passwords | Firebase Phone Auth; password + OTP for ops | identity (owner), platform (contract) |
| PD-06 | Logging stack | Structured JSON via `pino` (`nestjs-pino`) to stdout, shipped to CloudWatch Logs in `ap-south-1`; 30 days retention in staging, 90 days in production (access/application logs only; audit data is in PostgreSQL) | Zero extra vendor; data stays in India | ELK/OpenSearch, Datadog, Grafana Loki | platform |
| PD-07 | Error tracking | Sentry (SaaS) for backend, React Native and web, PII sending off (`sendDefaultPii=false`) plus scrubbing; self-hosted GlitchTip/Sentry in `ap-south-1` is the fallback if legal review (OQ-45 (platform)) says telemetry must stay in India | Best RN + Nest support, source maps, release tracking | Bugsnag, Rollbar, CloudWatch-only (weak mobile story) | platform |
| PD-08 | Metrics and traces | OpenTelemetry SDK, AWS Distro for OpenTelemetry collector as an ECS sidecar, metrics to CloudWatch (EMF), traces to X-Ray; dashboards and alarms in CloudWatch | Native AWS, no extra vendor | Grafana Cloud, Datadog | platform |
| PD-09 | Web hosting for ops-web | Static React + Vite build in a private S3 bucket behind CloudFront (Origin Access Control), custom domain via Route 53 and ACM, SPA fallback to `index.html`, security headers via CloudFront response-headers policy; API on the ALB with CORS allow-list | Cheapest, no servers, same account and region | AWS Amplify Hosting, Vercel/Netlify (outside AWS) | platform |
| PD-10 | Data access and migrations | PostgreSQL 16 or later; Kysely (typed SQL builder) with `node-pg` and `node-pg-migrate`; one migration folder per module (`modules/<slug>/migrations`), each module in its own schema named after its slug; forward-only, expand/contract migrations | Row locks, serializable transactions and explicit SQL for capacity and ledger are first-class; no ORM magic | TypeORM, Prisma, MikroORM | platform |
| PD-11 | Monorepo tooling and tests | pnpm workspaces + Turborepo (task caching); TypeScript project references; ESLint flat config + Prettier; Jest for backend and React Native (`jest-expo`), Vitest for ops-web; Testcontainers for PostgreSQL; Playwright for ops-web end-to-end; Maestro (or Detox) for mobile end-to-end; k6 for load tests | One toolchain, fast CI via caching | Nx, Yarn workspaces | platform |
| PD-12 | OpenAPI and validation | `@nestjs/swagger` generating OpenAPI 3.1, DTO validation with `zod` (shared with clients through `@dabba/contracts`) | One schema for server validation and client types | class-validator | platform |

- Covers: NFR-009, NFR-010 (cost-aware choices), NFR-006, NFR-002 (PD-04), NFR-011.

## 3. Behaviour rules
Numbered, testable. Values in `code` are exact.

Identifiers, money, time
- BR-1: `newId('ord')` returns a string matching `^ord_[0-9A-HJKMNP-TV-Z]{26}$`; 10,000 IDs generated in one millisecond window are unique and strictly increasing within a process.
- BR-2: `parseId('sub_X...', 'ord')` throws `PLT_VALIDATION_FAILED`.
- BR-3: `allocate(paise(10000), [1,1,1])` returns `[3334, 3333, 3333]` and always sums to the input; `percentBps(paise(1005), 250, 'half_up')` returns `25` (25.125 rounds down) and `percentBps(paise(1010), 250, 'half_up')` returns `25` (25.25), `percentBps(paise(1020), 250, 'half_up')` returns `26` (25.5 rounds up).
- BR-4: `paise(10.5)` and `paise(Number.MAX_SAFE_INTEGER + 1)` throw; `rupeesToPaise("1234.5")` = `123450`, `rupeesToPaise("1234.567")` throws.
- BR-5: Every API money field name ends in `Paise` and carries an integer; an OpenAPI lint fails the build on a money-named field (`amount`, `price`, `total`, `fee`) of type `number` that lacks the suffix.
- BR-6: `atLocalTime('2026-12-18','12:30')` returns `2026-12-18T07:00:00.000Z`; `toBusinessDate('2026-12-17T19:00:00.000Z')` returns `2026-12-18` (00:30 IST).
- BR-7: A lint rule fails the build on `Date.now()`, `new Date()` (no args) or `moment()` outside `Clock`.

Calendar and delivery helper
- BR-8: `isWorkingDay` is true for Monday to Friday not in the holiday table, false for Saturday, Sunday and any listed holiday (with default `schedule.workingWeekdays`).
- BR-9: `nextWorkingDay('2026-12-18')` (a Friday) returns `2026-12-21` (Monday); if `2026-12-21` is a holiday it returns `2026-12-22`.
- BR-10: `countWorkingDays('2026-12-01','2026-12-31')` equals 23 minus the number of weekday holidays entered in that range (December 2026 has 23 Monday-Friday days).
- BR-11: With defaults, `cutOffAt('2026-12-18')` is `2026-12-18T01:00:00.000Z` (06:30 IST) and `deliveryWindowEnd('2026-12-18')` is `2026-12-18T07:00:00.000Z` (12:30 IST).
- BR-12: `isWithinCutOff(d, cutOffAt(d))` is true; `isWithinCutOff(d, cutOffAt(d) + 1 ms)` is false.
- BR-13: Setting `schedule.cutOffHours` to 8 moves `cutOffAt('2026-12-18')` to 04:30 IST on the next config refresh (within 30 s on all instances).
- BR-14: `firstModifiableDeliveryDate('2026-12-17T10:00:00.000Z')` (15:30 IST Thursday) returns `2026-12-18`; at `2026-12-18T01:00:00.001Z` (just after cut-off) it returns `2026-12-21`.
- BR-15: `isDeliveredOnTime(d, 12:30:00.000 IST)` is true; 12:30:00.001 IST is false.
- BR-16: `cutOffAt` of a Saturday or a holiday throws `PLT_NOT_A_WORKING_DAY` (422).
- BR-17: Adding a holiday for a past IST date returns 422 `PLT_HOLIDAY_IN_PAST`; adding for today or a future date returns 200, writes one audit row and one outbox event `platform.calendar.holiday_added`; all in one transaction (if the audit insert fails, neither exists).
- BR-18: After holiday add, `isWorkingDay` reflects it on the same instance immediately and on other instances within 60 s.
- BR-19: `normalisePhone('098765 43210')`, `normalisePhone('+91 98765-43210')` and `normalisePhone('919876543210')` all return `+919876543210`; `normalisePhone('12345')` and `normalisePhone('+14155550123')` throw `PLT_VALIDATION_FAILED`.

HTTP conventions
- BR-20: Every non-2xx response body validates against the error envelope schema (4.5); `status` equals the HTTP status; an unhandled exception yields 500 `PLT_INTERNAL` with no stack or SQL text in the body.
- BR-21: Error codes match `^[A-Z]{3}_[A-Z0-9_]+$`, are globally unique, and the prefix equals the declaring module's code; the build fails otherwise.
- BR-22: A list request without `limit` returns at most 25 items; `limit=101` returns 400 `PLT_VALIDATION_FAILED`; following `nextCursor` until `null` returns every item exactly once with no repeats when rows are inserted during paging.
- BR-23: A `POST` marked `@Idempotent()` without `Idempotency-Key` returns 400 `PLT_IDEMPOTENCY_KEY_REQUIRED`; the same key and body sent twice returns the same status and body and header `Idempotent-Replayed: true`, and the business effect (e.g. one row created) happens once, including when two requests arrive concurrently.
- BR-24: The same key with a different body returns 422 `PLT_IDEMPOTENCY_KEY_REUSED`; the same key used by a different user is independent.
- BR-25: A 5xx or 429 response is not stored, so retrying the same key re-executes.
- BR-26: Idempotency records older than 72 h (config) are deleted by the daily retention sweep.
- BR-27: Starting the application with a controller route lacking `@Roles`, `@AnyRole` and `@Public` fails with a message naming the route.
- BR-28: A request with no token to a `@Roles` route returns 401 `PLT_UNAUTHENTICATED`; a `customer` token to a `@Roles('ops')` route returns 403 `PLT_FORBIDDEN`; a `cook` token to `@Roles('cook','rider')` succeeds.
- BR-29: In `production` and `staging` the application refuses to start if `DevTokenVerifier` is registered or `TOKEN_VERIFIER` is missing.
- BR-30: Unknown JSON fields in a request body return 400 `PLT_VALIDATION_FAILED` listing the field.

Transactions, events, jobs
- BR-31: If the transaction that called `EventBus.publish` rolls back, no row exists in `outbox_event` or `outbox_delivery` and no consumer ever sees the event; if it commits, every registered consumer receives the event at least once.
- BR-32: Publishing outside a UoW throws `PLT_NO_ACTIVE_TRANSACTION`.
- BR-33: Delivering the same event to the same `consumerId` twice (forced replay) runs the handler's effects once (receipt row exists; second run skipped).
- BR-34: A handler that fails is retried with delays of about 1 s, 2 s, 4 s, ... capped at 900 s with jitter, up to 8 attempts, then status `dead` and metric `dabba_platform_outbox_dead_total` increments; one failing consumer does not block other consumers of the same event.
- BR-35: With three app instances running, 1,000 published events are each handled once per consumer (no double handling), and relay lag p95 is within PT-10.
- BR-36: An event published by a handler has `causationId` equal to the handled event's `id` and the same `correlationId`.
- BR-37: Publishing an event whose payload violates its JSON Schema fails before commit with `PLT_VALIDATION_FAILED`; the business change is rolled back.
- BR-38: Outbox rows with all deliveries `delivered` are deleted after `outbox.retentionDays` (14); `dead` rows are kept until resolved.
- BR-39: A job with cron `30 5 * * 1-5` in `Asia/Kolkata` produces ticks only on Monday-Friday at 05:30 IST (`2026-12-18T00:00:00.000Z`); with three instances each tick has exactly one `job_run` row and the handler starts on exactly one instance.
- BR-40: If the claimant is killed mid-run, another instance takes the run only after `jobs.leaseSeconds` (120 s) and passes the same `scheduledFor`; no second concurrent execution while the lease is valid.
- BR-41: A failing job retries after 30 s, 120 s, 600 s (3 attempts total) then `failed`, with one ERROR log and one error-tracking event.
- BR-42: With `catchUp: 'latest'`, after 20 minutes of downtime the missed tick runs once on restart; after 90 minutes (beyond 60) it is skipped with WARN `job.tick_missed`.
- BR-43: `JobQueue.enqueue` inside a UoW that rolls back leaves no job; two enqueues with the same `dedupeKey` while the first is unfinished return the same ID.
- BR-44: An audit entry is written in the same transaction as the change; `UPDATE` or `DELETE` on `platform.audit_log` by the runtime role fails (permission denied) and by trigger for any role.
- BR-45: Audit entries store actor as `{type:'user'|'system'|'job'|'webhook', ...}`; an entry created inside a job has `actor.type = 'job'` and `actor.jobName`; one created inside an event handler records `causeEventId` of the handled event when the module passes it.
- BR-46: Audit redaction replaces PII-registered field values with `"[redacted]"` in `before` and `after`.

Security and privacy
- BR-47: No secret (API key, token, DB password, Razorpay key) is stored in the repository, container image or config files; CI secret scan fails the build on a detected secret.
- BR-48: Secrets are read through `SecretsProvider` from AWS Secrets Manager at start and cached at most 5 minutes; rotation requires no code change.
- BR-49: All traffic uses TLS 1.2 or later; HTTP on port 80 redirects to HTTPS; RDS requires SSL; HSTS header `max-age=31536000` is sent.
- BR-50: RDS storage, snapshots, S3 buckets and EBS volumes are encrypted with KMS; no S3 bucket allows public access.
- BR-51: Logs, traces, error-tracking events and audit `before`/`after` contain no phone numbers, addresses, names, allergies, OTPs, tokens or card-like numbers; an automated test feeds known PII through request, log, error and audit paths and asserts it is absent.
- BR-52: Platform and modules store no card numbers, CVV, UPI VPA or bank-account numbers; only provider references (Razorpay IDs). Cook bank details are held by the payout provider (billing's design must confirm, A-23).
- BR-53: Uploaded files go to private buckets by presigned URL (5 minutes), with content-type and size checks; downloads use presigned URLs (5 minutes) only to authorised callers.
- BR-54: An unauthenticated client exceeding 300 requests per minute per IP, or an authenticated principal exceeding 120 per minute, receives 429 `PLT_RATE_LIMITED` with `Retry-After`.
- BR-55: Dependency scan fails CI on a critical or high vulnerability that has a fix; accepted exceptions are recorded with an expiry date of at most 14 days.
- BR-56: Every module registers its personal-data fields with the PII registry before its spec is Approved; a contract test fails if a table column matching `phone|address|name|email|allergen|diet|otp|id_document` is not registered or explicitly marked non-personal.
- BR-57: `eraseFor(userId)` calls every registered handler, never deletes ledger, payout or audit rows (it anonymises references) and returns the `retained` reasons; an unregistered module is a CI failure (BR-56).
- BR-58: Retention defaults (Proposed, to confirm): outbox 14 days, idempotency records 72 hours, job runs 30 days, application logs 90 days (production), audit and ledger-related records 8 years (OQ-41 (platform)); module-specific datasets (OTP records, location pings, photos, ID documents) are proposed by their owning modules in their specs and registered through `registerRetention`.
- BR-59: A launch-readiness checklist (`modules/platform/docs/launch-readiness.md`) lists every compliance duty with owner, status and evidence: data-protection legal review (OQ-23), food-safety and licensing duties (OQ-09), payment-provider KYC (OQ-18), WhatsApp business verification and template approval, security review, restore drill, load test. Release 1 launch is blocked while any item is open (NFR-007).
- BR-60: Production access by humans is by SSO with least privilege and MFA; no shared accounts; every production database change outside migrations is recorded in a change log and reviewed (proposed process, to confirm).

Repo and delivery
- BR-61: A module may import another module's code only through that module's `index.ts` public API and `@dabba/contracts`; an import-boundary check fails CI otherwise. A module reads and writes only its own PostgreSQL schema; a SQL static check fails on a cross-schema reference outside `platform` helper views (none are provided in v1).
- BR-62: Migrations are forward-only and backwards compatible with the previous release (expand then contract across two releases); each runs once as a pre-deploy task under a PostgreSQL advisory lock so concurrent starts cannot double-apply.
- BR-63: The OpenAPI document is generated from code, committed, and a breaking change without a new version fails CI.
- BR-64: Every pull request must pass all stages in 2.31 before merge; production deploys are manual and never run 05:00-13:30 IST on working days without an approved hotfix.

Observability and operations
- BR-65: Every log line from a request has `traceId` and `requestId`; the same `requestId` appears in the response header, the error envelope and the audit rows created by that request.
- BR-66: `GET /health/ready` returns 503 when the database is unreachable, when migrations are pending, or when outbox lag exceeds 60 s; `GET /health/live` stays 200.
- BR-67: Graceful shutdown on SIGTERM: stop accepting new connections, finish in-flight requests up to 25 s, stop job claiming, release leases; deploys cause no failed requests for clients that retry idempotent calls.
- BR-68: Alarms exist and are tested for: availability probe failing 2 consecutive minutes, 5xx rate above 2% for 5 minutes, p95 latency above target for 10 minutes, outbox lag above 30 s for 5 minutes, any dead delivery, any failed job, RDS free storage under 20%, certificate expiry within 14 days, and monthly cost at 80% and 100% of budget when a budget is set (OQ-02).

Config, flags, i18n
- BR-69: Starting with an invalid or missing required config value fails with one message listing all offending keys; a runtime override to a non-`runtimeEditable` key returns 422 `PLT_CONFIG_NOT_EDITABLE`.
- BR-70: A config override requires `If-Match`; two concurrent edits: the second gets 412; every successful edit creates an audit row with before, after, actor and reason.
- BR-71: With `flag.release2.compensation` false, a controller marked `@RequiresFlag('release2.compensation')` returns 404 `PLT_FEATURE_DISABLED`; flags default false in staging and production and true in local/test.
- BR-72: `GET /client-config` returns only keys with `clientVisible: true` and never a secret or an unlisted key.
- BR-73: i18n: requesting `hi` (or any unsupported locale) falls back to `en`; a key missing in the local language falls back to the `en` string; the CI check fails when a code-referenced key is absent from `en`, and (once `i18n.localLocale` is set) when a `cook` or `rider` key lacks the local value.
- BR-74: `formatInr(paise(123456), 'en-IN')` returns `₹1,234.56`; `formatInr(paise(123456700), 'en-IN')` returns `₹12,34,567.00` (Indian digit grouping).

## 4. Data contracts

### 4.1 ID prefix registry (`@dabba/contracts/ids`)
Prefix = 3 lowercase letters, unique project-wide, declared in `ID_PREFIXES` with owner. Initial registry (Proposed; an owning module may add prefixes in its own spec by editing the registry file through a pull request, and must not reuse or rename one):

| Prefix | Entity | Owner |
|--------|--------|-------|
| `evt` | domain event | platform |
| `aud` | audit entry | platform |
| `job` | queued job | platform |
| `run` | scheduled job run | platform |
| `usr` | user account | identity |
| `ses` | session | identity |
| `cok` | cook profile | catalog |
| `dsh` | dish | catalog |
| `mnu` | weekly menu | catalog |
| `sub` | subscription | subscriptions |
| `adj` | skip / pause / redirect adjustment | subscriptions |
| `ord` | order | orders |
| `mel` | meal (one customer's lunch on one date) | orders |
| `rte` | rider route | delivery |
| `tsk` | rider task | delivery |
| `mrk` | rider mark (client-generated, offline-safe) | delivery |
| `box` | steel box | delivery |
| `led` | ledger entry | billing |
| `pay` | payment | billing |
| `pyo` | payout | billing |
| `ntf` | notification | notifications |
| `alr` | ops alert | notifications |

### 4.2 Domain event envelope
```ts
interface DomainEvent<T = unknown> {
  id: Id<'evt'>;                 // required
  type: string;                  // required, '<module>.<aggregate>.<past_tense>'
  schemaVersion: number;         // required, integer >= 1
  occurredAt: Instant;           // required, set from Clock at publish
  aggregateType: string;         // required, e.g. 'meal'
  aggregateId: string;           // required, an Id or BusinessDate key
  actor: Actor;                  // required
  correlationId: string;         // required, = requestId or job run id, constant along a causal chain
  causationId: Id<'evt'> | null; // required, event that caused this one
  traceId: string | null;
  payload: T;                    // required, <= 64 KB, JSON Schema registered per (type, schemaVersion)
}
```
Persisted as one row in `platform.outbox_event` (4.6).

### 4.3 Actor, Role, Principal
```ts
type Role = 'customer' | 'cook' | 'rider' | 'ops';
type Actor =
  | { type: 'user'; userId: Id<'usr'>; role: Role }
  | { type: 'system'; component: string }              // e.g. 'orders.substitution'
  | { type: 'job'; jobName: string; runId: Id<'run'> }
  | { type: 'webhook'; source: 'razorpay' | 'whatsapp' | 'fcm' | string };
interface Principal { userId: Id<'usr'>; roles: Role[]; sessionId: Id<'ses'>; issuedAt: Instant; expiresAt: Instant }
```

### 4.4 AuditEntry
```ts
interface AuditEntry {
  id: Id<'aud'>; occurredAt: Instant; actor: Actor;
  action: string;                       // '<module>.<aggregate>.<verb>'
  subject: { type: string; id: string };
  before: object | null; after: object | null;   // redacted per PII registry
  causeEventId: Id<'evt'> | null; reason: string | null;
  requestId: string | null; correlationId: string | null;
}
```

### 4.5 Error envelope, Page, Money and wire types
```ts
interface ApiError { error: { code: string; message: string; status: number; retryable: boolean;
  traceId: string; requestId: string;
  details?: { field: string; code: string; message: string }[]; params?: Record<string, string|number|boolean> } }
interface Page<T> { items: T[]; page: { limit: number; nextCursor: string | null } }
type Paise = number;          // integer
type Instant = string;        // 'YYYY-MM-DDTHH:mm:ss.SSSZ'
type BusinessDate = string;   // 'YYYY-MM-DD' (IST)
type E164 = string;           // '+91XXXXXXXXXX'
```
JSON Schema for each of these ships in `@dabba/contracts/schemas/` and is used by the contract-test helper.

### 4.6 Persisted data (schema `platform`)
| Table | Columns (key in bold) | Notes |
|-------|----------------------|-------|
| `holiday` | **date** date, name text not null, created_by text, created_at timestamptz | name length 1-100 |
| `holiday_year` | **year** int, confirmed_at timestamptz, confirmed_by text | |
| `outbox_event` | **seq** bigserial, event_id text unique, type text, schema_version int, occurred_at timestamptz, aggregate_type text, aggregate_id text, actor jsonb, correlation_id text, causation_id text null, trace_id text null, payload jsonb | index (aggregate_type, aggregate_id, seq) |
| `outbox_delivery` | **(event_seq, consumer_id)**, status text check in (pending, delivered, dead), attempts int, next_attempt_at timestamptz, last_error text, delivered_at timestamptz | partial index on (next_attempt_at) where status = 'pending' |
| `consumer_receipt` | **(consumer_id, event_id)**, processed_at timestamptz | |
| `idempotency_record` | **(principal_key, idem_key)**, method text, path text, request_hash bytea, status_code int, response_body jsonb, created_at, expires_at | principal_key = userId or `anon:<ip hash>` |
| `job_run` | **(job_name, scheduled_for)**, run_id text, status, attempts int, locked_by text, lease_expires_at, next_attempt_at, started_at, finished_at, last_error text | |
| `job_queue` | **job_id**, name, payload jsonb, run_at, status (queued, running, succeeded, failed), attempts, max_attempts, dedupe_key text, locked_by, lease_expires_at, last_error, created_at | unique partial index on dedupe_key where status in (queued, running) |
| `audit_log` | **id**, occurred_at, actor jsonb, actor_user_id text null, action, subject_type, subject_id, before jsonb, after jsonb, cause_event_id text null, correlation_id, request_id, reason | indexes (subject_type, subject_id, occurred_at), (cause_event_id), (actor_user_id, occurred_at); insert/select only |
| `config_override` | **key** text, value jsonb, version int, updated_by text, updated_at | |

### 4.7 Project-wide configuration keys
See section 7.

## 5. Dependencies
| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|
| Amazon RDS PostgreSQL | `pg` pool via `UnitOfWork` | Readiness fails (503), traffic drained by ALB; requests return `PLT_UNAVAILABLE` (503, retryable); outbox and jobs resume when DB returns |
| AWS Secrets Manager / KMS | `SecretsProvider` | Cached values used up to 5 min; start fails if a required secret cannot be read |
| AWS CloudWatch / X-Ray / Sentry | OpenTelemetry exporters, Sentry SDK | Telemetry dropped and counted; never fails a request |
| AWS S3 | `ObjectStorage` | `PLT_UNAVAILABLE` for upload/download URL creation; callers retry |
| identity (`TOKEN_VERIFIER`) | `TokenVerifier.verify` | If missing at start in staging/production the app does not start (BR-29); verification errors -> 401 |
| All other modules | They depend on platform (reverse direction); platform depends on no module | n/a |
| Razorpay, Google Maps, FCM, WhatsApp | Not used by platform; those modules use platform's retry/jobs | n/a |

## 6. Non-functional targets
Project-wide targets (PT) other modules cite. All are "Proposed target (to confirm with Aniruddha/Rahul)", sized for 15 cooks / 2,000 subscribers at launch and 50 cooks later (OQ-03 gives no later subscriber count; design ratio is the launch ratio of about 133 subscribers per cook).

| ID | NFR | Target | How verified |
|----|-----|--------|--------------|
| PT-01 | NFR-001 | Launch volume: 15 cooks, 2,000 subscribers, about 2,000 meals per working day (more with shared subscriptions, Later). Later phase: 50 cooks, up to 7,000 subscribers (50 x about 133, rounded up; an assumption until OQ-03 is answered) | Load test (M6) with seed data of that size |
| PT-02 | NFR-001 | Headroom: every PT below holds at 2x launch (4,000 subscribers, 30 cooks) in the M6 load test; 7,000 subscribers / 50 cooks run as a stretch test reported but not gating | k6 load test |
| PT-03 | NFR-001 | Peak profile used for load tests (assumption, to confirm): 20% of subscribers (400) active in the 30 minutes before the 06:30 IST cut-off and in the evening before; sustained 50 requests/s mixed API, burst 100 requests/s for 60 s; rider sync burst of 2,000 marks within 10 minutes; ops-web 10 concurrent users | k6 scenarios |
| PT-04 | NFR-009 | API latency measured at the server, excluding time in third-party calls: reads p95 <= 300 ms, p99 <= 1,000 ms; writes p95 <= 600 ms, p99 <= 1,500 ms. Endpoints that call Razorpay or Google Maps synchronously: p95 <= 3 s total. Nearby-cook search p95 <= 800 ms | Load test; production dashboards (`dabba_http_server_duration_seconds`) |
| PT-05 | NFR-009 | Availability of the API (successful = non-5xx answer to a synthetic request every minute): >= 99.5% per calendar month, and >= 99.9% inside the critical window 05:00-13:30 IST on working days. No planned downtime in the critical window | Synthetic probe + CloudWatch, monthly report |
| PT-06 | NFR-009 | RPO <= 5 minutes for PostgreSQL (point-in-time recovery); 0 on Availability Zone failure (Multi-AZ) | Quarterly restore drill; recovery-point measured |
| PT-07 | NFR-009 | RTO: Availability Zone failure <= 5 minutes (automatic failover); full restore from backup <= 60 minutes; measured in drill | Restore drill before launch and quarterly |
| PT-08 | NFR-005 | Delivery by 12:30 measure. Per working day D: denominator = meals due on D, i.e. scheduled meals remaining after on-time skips and pauses, excluding meals skipped after the cut-off (charged, not delivered) and meals cancelled by ops with a recorded reason; meals with no substitute stay in the denominator. Numerator = those with `deliveredAt <= 12:30:00.000 IST` on D (`isDeliveredOnTime`), where `deliveredAt` is the rider's recorded mark time (device time for offline marks, as stored by delivery) and a reception handover counts at its mark time. Target: >= 95% per calendar month for the first 3 months after launch, >= 98% after; no single day below 90%. Pilot baseline unknown (OQ-21), so the target is to be revisited after the first month. Delivery emits `dabba_delivery_meals_on_time_ratio{date}`; ops-web shows it | Metric + monthly report from delivery data |
| PT-09 | NFR-002 | 0 lost delivery marks (owned by delivery and rider-app; platform supplies idempotency, 2.9) | Offline sync tests (delivery) |
| PT-10 | NFR-009 | Event relay lag p95 <= 2 s and p99 <= 10 s under PT-03 load; throughput at least 200 events/s; 0 unhandled dead deliveries older than 1 h | Load test; alarm |
| PT-11 | NFR-009 | Scheduled job start delay p99 <= 5 s after `scheduledFor`; every tick has exactly one run row | Multi-instance test; metric |
| PT-12 | NFR-003/004 | 0 capacity violations; 0 ledger imbalance; 0 rupees unexplained at month end (owned by orders and billing) | Their tests |
| PT-13 | NFR-009 | Deployment: zero failed non-retried requests during a rolling deploy; rollback within 10 minutes | Staging deploy test |
| PT-14 | NFR-006 | No open critical or high vulnerability with a fix older than 14 days; secret scan clean; 0 PII fields in logs (BR-51) | CI and quarterly review |
| PT-15 | NFR-009 | Mobile crash-free sessions >= 99.5% per month per app | Error tracking |
| PT-16 | NFR-011 | 100% of `en` keys in `cook` and `rider` namespaces translated in the local language before launch | CI gate (2.21) |
| PT-17 | NFR-010 | Cost: no number can be set until OQ-02 is answered. Platform provides tagging, a monthly cost report per module and alarms at 80% and 100% of budget once a budget is set | AWS Budgets |
| PT-18 | NFR-007 | Compliance: 100% of items in the launch-readiness checklist (BR-59) closed before Release 1 go-live | Checklist review at M6 |

| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-001 | PT-01 to PT-03, PT-10: platform services do not become the bottleneck: outbox relay >= 200 events/s, job queue >= 50 jobs/s, idempotency check adds <= 5 ms p95 | M6 load test; component benchmarks in T-platform tasks |
| NFR-005 | PT-08 definition and `DeliveryCalendar` helpers exact to the millisecond (BR-11 to BR-16) | Unit and time-travel tests |
| NFR-006 | BR-47 to BR-58, PT-14 | Security review (M6), automated PII tests, CI scans |
| NFR-007 | BR-59, PT-18 | Checklist review |
| NFR-008 | Audit and event traceability BR-31 to BR-46: 100% of money movements and fault decisions have an audit row and `causeEventId` (modules prove it in their tests) | Contract tests in billing/orders/delivery; platform audit tests |
| NFR-009 | PT-04 to PT-07, PT-10, PT-11, PT-13, PT-15 | Dashboards, alarms (BR-68), drills |
| NFR-010 | PT-17; tagging and budgets in place by M0 | AWS Budgets, tag policy test |
| NFR-011 | PT-16 and the i18n gates (BR-73) | CI |

## 7. Configuration
All keys are defined with `defineConfig` (2.19). "Owner" is the module that owns the meaning and default; every module may read any key. "R/E/C" = `runtimeEditable` (R), `clientVisible` (C). A default of "unset" means no default exists because the value depends on an open question; the owning feature must stay disabled or refuse to start in production until set.

Platform-owned keys
| Key | Purpose | Default | R/E/C |
|-----|---------|---------|-------|
| `schedule.timezone` | Business time zone | `Asia/Kolkata` | no / yes |
| `schedule.workingWeekdays` | ISO weekdays that are working days | `[1,2,3,4,5]` | no / yes |
| `schedule.deliveryWindowEnd` | End of lunch delivery window (A-07) | `"12:30"` | R / yes |
| `schedule.cutOffHours` | Hours before delivery window end after which skip/pause/redirect is late (A-04, REQ-007) | `6` (allowed 1 to 24) | R / yes |
| `phone.allowedCountries` | Countries accepted by `normalisePhone` | `["IN"]` | no / yes |
| `pagination.defaultLimit` / `pagination.maxLimit` | List paging | `25` / `100` | no / no |
| `idempotency.ttlHours` | Idempotency record retention | `72` | no / no |
| `http.maxBodyBytes`, `http.corsOrigins`, `http.rateLimit.perMinutePerPrincipal`, `http.rateLimit.perMinutePerIp` | HTTP limits | `1048576`, `[]` (set per env), `120`, `300` | no / no |
| `api.deprecationDays` | Minimum support of a superseded API version | `90` | no / no |
| `events.dualPublishDays` | Dual publishing after breaking event change | `30` | no / no |
| `outbox.pollIntervalMs`, `outbox.batchSize`, `outbox.maxAttempts`, `outbox.backoffBaseMs`, `outbox.retentionDays` | Outbox relay | `500`, `100`, `8`, `1000`, `14` | no / no |
| `jobs.pollSeconds`, `jobs.leaseSeconds`, `jobs.heartbeatSeconds`, `jobs.catchUpWindowMinutes`, `jobs.runRetentionDays` | Job runner and queue | `1`, `120`, `30`, `60`, `30` | no / no |
| `audit.maxPayloadBytes`, `audit.retentionYears` | Audit limits (retention proposed, OQ-41 (platform)) | `65536`, `8` | no / no |
| `config.refreshSeconds` | Override re-read period | `30` | no / no |
| `storage.presignTtlSeconds` | Presigned URL life | `300` | no / no |
| `health.maxOutboxLagSeconds` | Readiness threshold | `60` | no / no |
| `otel.sampleRatio` | Trace sampling (non-error) in production | `0.1` | R / no |
| `i18n.supportedLocales`, `i18n.localLocale` | Languages (OQ-19) | `["en"]`, `null` | no / yes |
| `flag.release2.ratings`, `flag.release2.newCookBoost`, `flag.release2.compensation`, `flag.release2.faultDecision`, `flag.release2.sharedSubscriptions` | Release 2 (M7) switches | `false` in staging and production; `true` in local and test | R / yes |
| `budget.monthlyInr` | Monthly cost budget for alarms (OQ-02) | unset | no / no |

Keys owned by other modules (listed so everyone uses one name; the owner's spec states the full definition, bounds and who may edit)
| Key | Purpose | Default | Owner |
|-----|---------|---------|-------|
| `subscriptions.freeTrialDays` | Free trial length (REQ-013, OQ-12) | unset | subscriptions |
| `subscriptions.freeTrialPerPhone` | Free trials allowed per phone (REQ-014, A-12) | `1` | subscriptions |
| `catalog.maxDeliveryMinutes` | Delivery-time limit for nearby cook search (REQ-001, A-20, OQ-20) | unset | catalog |
| `catalog.defaultWeekdayCapacity` | Default meals per weekday when a cook sets none (REQ-023, OQ-25) | unset | catalog |
| `orders.generationTime` | Local time the day's order book is generated | unset (set by orders) | orders |
| `delivery.pickupLateMinutes` | Pickup lateness alert threshold (REQ-053, OQ-17) | unset | delivery |
| `delivery.offlineAlertMinutes` | Rider offline/unsynced alert threshold (REQ-054, OQ-16) | unset | delivery |
| `billing.commissionBps` | Platform commission in basis points (REQ-045, OQ-11) | unset | billing |
| `billing.boxDepositPaise` | Steel box deposit (REQ-049, OQ-14) | unset | billing |
| `billing.payoutWeekday` | Weekday of the weekly cook payout (REQ-026) | unset | billing |
| `billing.creditExpiryDays` | Credit expiry (OQ-05) | unset (no expiry until decided) | billing |
| `compensation.mealCreditPercent` | Compensation as percent of meal price (REQ-017 to REQ-019, A-08) | `100` | billing (Release 2) |
| `notifications.whatsappEnabled`, `notifications.pushEnabled` | Channel switches (OQ-28) | `true`, `true` | notifications |
| `identity.accessTokenMinutes`, `identity.refreshTokenDays`, `identity.otpTtlSeconds`, `identity.otpMaxAttempts` | Session and OTP parameters (PD-05) | proposed by identity | identity |

## 8. Out of scope
- Any business rule (cut-off decisions, capacity, pricing, ledger entries): owning modules. Platform only provides the helper that computes the cut-off instant.
- The token format, OTP sending, sessions, accounts and role assignment (identity); platform defines only the guard and the `Principal` contract.
- Notification delivery and ops alert rules (notifications); platform only provides technical alarms for engineers.
- Maps, payments and messaging provider integrations.
- Mobile offline sync logic (rider-app and delivery); platform only proposes the store (PD-04) and provides idempotency.
- End-user self-service data export/erasure endpoints (Release 1 handles requests by an ops-run procedure).
- Multi-region active-active, microservice split, Kubernetes.
- A separate admin role above `ops` (see OQ-46 (platform)).

## 9. Open questions
Existing: OQ-02 (budget; NFR-010 cannot be sized), OQ-03 (later subscriber count; PT-01/PT-02 use the launch ratio), OQ-09 (food-safety duties; NFR-007), OQ-18 (payment provider, financial controls), OQ-19 (local language; `i18n.localLocale`), OQ-21 (pilot baseline for PT-08), OQ-23 (legal review of data protection), OQ-28 (SMS/OTP channel; PD-05), OQ-29 (numeric targets, proposed here), OQ-35 (soft launch), OQ-36 (CI provider and repository host; PD-01 is a labelled default only).

New (platform):
| # | Question | Owner | Needed by |
|---|----------|-------|-----------|
| OQ-40 (platform) | Who maintains the public-holiday list and which calendar applies (national, state, city; depends on OQ-20)? Are non-holiday closures (strike, flood, a festival day cooks do not cook) treated as holidays? | Rahul, Aniruddha | Before M0 exit (calendar seed) |
| OQ-41 (platform) | Retention periods: audit and ledger-related records (proposed 8 years), logs (90 days), and how erasure requests interact with records the business must keep | Shatakshi, legal (with OQ-23) | Before M6 |
| OQ-42 (platform) | Who receives technical alarms and what support hours apply (on-call during the 05:00-13:30 IST critical window)? Is a 24x7 obligation intended (PT-05)? | Aniruddha, Rahul | Before M6 |
| OQ-43 (platform) | Is the cut-off always 6 hours before the 12:30 window end (06:30 IST), or 6 hours before each customer's own expected delivery time? Does the window have a start time? | Aniruddha, Rahul (with OQ-04) | Before M3 |
| OQ-44 (platform) | AWS organisation: separate accounts for staging and production, who owns billing and root access, is there an existing AWS account? | User | Before M0 |
| OQ-45 (platform) | Is sending scrubbed error and trace telemetry to a SaaS outside India (Sentry) acceptable, or must it be self-hosted in `ap-south-1` (PD-07)? | Aniruddha, legal (with OQ-23) | Before M0 |
| OQ-46 (platform) | Is a role above `ops` needed for config, holiday and dead-letter operations (the contract fixes four roles)? Who among the three ops users may change `schedule.cutOffHours`? | Rahul | Before M3 |
| OQ-47 (platform) | Confirm the proposed targets PT-01 to PT-18, in particular availability 99.5% / 99.9% critical window, on-time 95%, RPO 5 min, RTO 60 min, and the proposed technology defaults PD-01 to PD-12 | Aniruddha, Rahul, User | Before M0 exit |
