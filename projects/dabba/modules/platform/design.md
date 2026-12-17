# Design: platform

- Module ID: MOD-platform
- Status: Draft
- Covers: NFR-001, NFR-005, NFR-006, NFR-007, NFR-008, NFR-009, NFR-010, NFR-011

## 1. Purpose and boundaries
**Owns:** the shared contracts and runtime services every other module uses, and the delivery platform around the code.
- Contracts (`@dabba/contracts`, framework-free, also used by React Native and Vite): ID format, money (INR integer paise), time model (UTC storage, Asia/Kolkata business time), roles/actor/principal, error envelope and code catalogue, pagination, idempotency header, domain event envelope and event type registry.
- Backend runtime (`@dabba/platform`): `UnitOfWork`, `EventBus` with transactional outbox and idempotent consumers, `JobRunner` (scheduled) and `JobQueue` (background), `AuditLog`, `ConfigService` + `FeatureFlags`, `BusinessCalendar` + `DeliveryCalendar`, auth guard (roles) and `TokenVerifier` port, idempotency interceptor, observability, secrets, object-storage helper, PII/retention/data-subject registries, health endpoints, holiday/config/audit/ops admin endpoints.
- `@dabba/i18n` (English + one local language), `@dabba/testing` (test kit), `infra/` (AWS), CI/CD pipeline, monorepo tooling, and the project-wide NFR targets and proposed technology defaults (spec sections 6 and 2.34).

**Does not own:** any business rule (cut-off decisions, capacity, pricing, credits, commission), token issuance and accounts (identity), notification delivery and ops alert rules (notifications), third-party integrations (Razorpay, Maps, FCM, WhatsApp), offline sync logic (rider-app/delivery). Platform depends on no other module; it only defines the `TokenVerifier` port that identity implements.

## 2. Context
Every backend module depends on platform (plan.md section 2). Clients consume `@dabba/contracts`, `@dabba/i18n` and the generated `@dabba/api-client`. Platform runs inside the same NestJS process as the other backend modules and shares the one PostgreSQL database (own schema `platform`).

```mermaid
flowchart LR
  subgraph Clients
    APPS[customer / cook / rider apps, ops-web]
  end
  subgraph Backend["NestJS modular monolith (one deployable)"]
    MODS[identity, catalog, subscriptions, orders, delivery, billing, notifications]
    subgraph PLT["platform"]
      HTTP[HTTP pipeline: request context, auth guard, validation, idempotency, error filter]
      UOW[UnitOfWork]
      BUS[EventBus + outbox relay]
      JOB[JobRunner + JobQueue]
      AUD[AuditLog]
      CFG[Config + FeatureFlags]
      CAL[BusinessCalendar + DeliveryCalendar]
      OBS[Logging / tracing / metrics]
      PRIV[PII, retention, data-subject registries]
    end
  end
  DB[(PostgreSQL RDS: schema platform + module schemas)]
  SM[Secrets Manager / KMS]
  CW[CloudWatch / X-Ray / Sentry]
  APPS --> HTTP --> MODS
  MODS --> UOW & BUS & JOB & AUD & CFG & CAL
  ID[identity] -. TokenVerifier port .-> HTTP
  UOW & BUS & JOB & AUD & CFG & CAL --> DB
  CFG & HTTP --> SM
  OBS --> CW
  subgraph Delivery["Delivery platform"]
    CI[CI pipeline] --> IMG[Image + migrations] --> STG[Staging] --> PRD[Production]
    IAC[IaC: AWS ap-south-1] --> STG & PRD
  end
```

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| `@dabba/contracts` | Pure TypeScript + JSON Schema: `Id`, `Paise`, `Instant`, `BusinessDate`, `Role`, `Actor`, `ApiError`, `Page`, event types and payload schemas per module, `normalisePhone`. No Node-only imports, so mobile and web can use it |
| `RequestContext` | `AsyncLocalStorage` holding `requestId`, `traceId`, `principal`, `locale`; filled by middleware; read by logger, audit, event bus |
| HTTP pipeline | Versioning (`/api/v1`), validation pipe (zod, reject unknown fields), helmet, CORS, rate limit, auth guard, idempotency interceptor, transactional interceptor, global exception filter producing the error envelope |
| `AuthGuard` + decorators | `@Roles`, `@AnyRole`, `@Public`; default deny checked at boot; calls `TokenVerifier` (identity) and sets `Principal` |
| `UnitOfWork` | Opens a PostgreSQL transaction (ambient via `AsyncLocalStorage`), retries serialization failures, offers row locks and advisory locks, `afterCommit` hooks |
| `EventBus` + relay | `publish` writes `outbox_event` and `outbox_delivery` rows in the caller's transaction; relay in every instance claims pending deliveries with `FOR UPDATE SKIP LOCKED`, runs each consumer in its own UoW together with a `consumer_receipt` insert |
| `JobRunner` | Cron/interval scheduler loop on every instance; tick claim by unique insert into `job_run`; lease + heartbeat; retries; catch-up policy |
| `JobQueue` | Postgres-backed queue (`job_queue`), transactional enqueue, `SKIP LOCKED` workers, dedupe key, retries |
| `AuditLog` | Append in caller's transaction; immutable by grants and trigger; query endpoint |
| `ConfigService` / `FeatureFlags` | Typed keys declared with `defineConfig`; resolution: override > env var > env file > default; boot validation; admin and client-config endpoints |
| `BusinessCalendar` / `DeliveryCalendar` | Working days, holidays (in-memory cache refreshed from DB), delivery window end, cut-off, first modifiable delivery date |
| Observability | `pino` JSON logs with redaction, OpenTelemetry traces and metrics (ADOT sidecar), Sentry error tracking, alarms |
| Privacy registries | PII field registry (used for redaction and contract tests), retention policies + nightly sweep, data-subject export/erase handlers |
| `@dabba/i18n` | i18next + ICU resources, key naming, fallback, CI key checks, pseudo-locale |
| `@dabba/testing` | `FakeClock`, Testcontainers DB, outbox drain, audit/event assertions, job tick runner |
| `infra/` | AWS CDK app: network, ECS Fargate, RDS, ALB/WAF, S3/CloudFront, Secrets/KMS, observability, budgets |
| CI/CD | Provider-neutral stages (spec 2.31), default implementation GitHub Actions workflows, EAS mobile builds |

## 4. Data model
Schema `platform` (columns in spec 4.6). Ownership: platform only; other modules never query these tables, they call the interfaces.

- `holiday`, `holiday_year`: small reference data, kept indefinitely (needed to recompute historical working days).
- `outbox_event` (one row per event), `outbox_delivery` (one row per event x consumer; states pending / delivered / dead), `consumer_receipt` (consumer idempotency). Retention: delivered events 14 days, dead until resolved; receipts purged with their events plus 14 days (a replay older than that is not supported).
- `idempotency_record`: 72 hours.
- `job_run` (scheduled ticks) and `job_queue` (queued jobs): 30 days after finish.
- `audit_log`: append-only, partitioned by month when volume warrants (decision deferred; at about 100k rows per day a monthly partition is a cheap later change); proposed retention 8 years (OQ-41), then nightly export of closed months to an S3 bucket with Object Lock for tamper-evident archive (Could, T-platform-048).
- `config_override`: one row per overridden key; each change also audited.

Indexing and size: at launch volumes (about 2,000 meals/day, tens of events per meal-day) all platform tables stay small (< 5 million rows/year); the hot paths are `outbox_delivery` pending lookup (partial index), `job_run` primary key, `idempotency_record` primary key.

## 5. Key flows
**F1. Request with side effects (idempotent POST).** Client sends `POST` with `Idempotency-Key` -> request context + auth guard (401/403) -> validation (400) -> transactional interceptor opens UoW -> idempotency interceptor inserts `(principal, key)` row (a concurrent duplicate blocks on the unique index until the first commits, then replays; lock wait > 10 s -> 409 `PLT_IDEMPOTENCY_IN_PROGRESS`) -> handler writes its tables, calls `AuditLog.append` and `EventBus.publish` in the same transaction -> response stored on the idempotency row -> commit. Exception -> rollback (nothing persists, key reusable); 5xx not stored.

**F2. Event publish and consume.** Commit makes outbox rows visible; relay (any instance) claims pending deliveries (`SKIP LOCKED`), opens a UoW, inserts `consumer_receipt` (conflict -> skip as duplicate), runs the handler, marks delivered, commits. Handler error -> rollback of the handler's effects and receipt, `attempts+1`, `next_attempt_at` = backoff with jitter; after 8 attempts -> `dead`, metric and alarm; an ops/engineer retries via `POST /admin/event-deliveries/.../retry` once the cause is fixed. The handler's effects, the receipt and the `delivered` flag commit in one transaction, so a crash at any point leaves either all or none of them and a retry cannot duplicate the effect.

**F3. Scheduled job tick.** Each instance loops every second: for each registered job compute the due ticks since last evaluation, `INSERT INTO job_run (job_name, scheduled_for) ON CONFLICT DO NOTHING`; the winner runs the handler with a lease and heartbeat. Failure -> `retry_wait` with `next_attempt_at`; any instance may claim a due retry. Instance death -> lease expires -> another instance claims with the same `scheduledFor`. Missed ticks (all instances down) follow `catchUp`.

**F4. Cut-off check by a module (example).** subscriptions calls `DeliveryCalendar.isWithinCutOff(date, clock.now())`: reads `schedule.deliveryWindowEnd` and `schedule.cutOffHours` (config cache), checks `BusinessCalendar.isWorkingDay(date)` (else `PLT_NOT_A_WORKING_DAY`), compares instants. Config edit by ops (`PUT /config/schedule.cutOffHours` with reason and `If-Match`) is audited and visible on all instances within 30 s.

**F5. Holiday change.** Ops `PUT /holidays/{date}` -> UoW: reject past date (422) -> upsert -> audit -> publish `platform.calendar.holiday_added` -> commit. Calendar caches refresh on the event and every 60 s. Subscriptions/orders consume the event and decide consequences. Daily `platform.calendar_check` alarms if the current or next year's list is unconfirmed.

**F6. Startup and deploy.** Container starts -> config validated (fail fast listing bad keys) -> secrets fetched -> routes checked for auth decorators (fail on any missing) -> `TOKEN_VERIFIER` present (staging/production) -> event/job registries validated (unique names, valid cron, event schemas present) -> readiness 200 only after migrations check passes. Deploy: CI runs migrations as a one-off ECS task under an advisory lock, then rolling update behind the ALB with circuit-breaker rollback; SIGTERM drains requests, stops job claiming, releases leases.

**F7. Error paths.** DB down: readiness 503, requests fail `PLT_UNAVAILABLE`, outbox/jobs idle and resume. Telemetry down: dropped silently with a counter. Secrets unreadable at boot: start fails. Event relay stuck: lag alarm at 30 s, readiness degrades at 60 s.

## 6. Design decisions
| Decision | Options considered | Choice | Rationale |
|----------|--------------------|--------|-----------|
| ID format | UUIDv4; UUIDv7; DB serial; prefixed ULID | Prefixed ULID, stored as text | Self-describing in logs and audit (`ord_...`), sortable, generated in app so offline clients and events can pre-allocate; volumes small so index size is irrelevant |
| Money | float; decimal string; integer paise | Integer paise (`bigint`, `...Paise` fields) | Exact (NFR-004), no float; INR only; `allocate` guarantees splits sum exactly |
| Time | local time storage; UTC + IST business helpers | UTC `timestamptz` and ISO strings; IST only for business concepts via helpers; `Clock` injected | Avoids zone bugs; enables time-travel tests (plan section 9); India has no DST |
| Cut-off basis | from window end (12:30); from per-customer ETA | From window end, as config `schedule.cutOffHours` = 6 (so 06:30) | Matches the requirements risk note (about 6:30 am); simple; per-customer ETA unknown (OQ-43) |
| Inclusive boundary | cut-off strict vs inclusive | Request at exactly 6 h before is on time | REQ-007 says "at least 6 hours before" |
| Event delivery | direct in-process calls; outbox + relay; external broker (SNS/SQS, Kafka) | Transactional outbox + in-process relay | Events only if commit succeeds; no broker to run at launch scale; module split later can swap the relay for SQS without changing publishers |
| Consumer idempotency | at-most-once; dedupe by receipt in same tx | Receipt row in handler transaction | Exactly-once DB effects with at-least-once delivery |
| Event ordering | strict global/per-aggregate ordering; best effort | Ordered when no failures, order-tolerant consumers otherwise | Strict ordering needs head-of-line blocking; consumers use state checks and `occurredAt` |
| Job scheduling across instances | leader election; external scheduler (EventBridge); tick-claim by unique insert | Unique-insert tick claim + lease | No extra infrastructure; at most one claimant per tick; crash takeover after lease |
| Job queue | PostgreSQL table; BullMQ + Redis; SQS; pg-boss | PostgreSQL table behind `JobQueue` (PD-03) | Transactional enqueue, no new infrastructure or cost (NFR-010), tiny volume; interface lets us swap |
| Audit immutability | app convention; DB grants + trigger; hash chain; ledger DB | Grants + trigger, optional S3 Object Lock archive | Cheap, enforceable, meets NFR-008 without contention of a global hash chain |
| Idempotency scope | global key; per principal + request fingerprint | Per principal, bound to method/path/body hash, stored with the business transaction | Prevents cross-user collisions and key reuse for different requests; atomic with the effect |
| Pagination | offset; cursor | Cursor (opaque, keyset) | Stable under inserts; cheap at scale |
| API versioning | header; query; URI | URI `/api/v1`, additive changes in place | Simple for mobile clients and OpenAPI; apps may lag behind releases |
| Error contract | RFC 7807 problem+json; custom envelope | Custom envelope with stable `code`, `retryable`, `params` | Clients map `code` to localized text; `retryable` helps offline retry logic. Fields align with problem+json concepts if we adopt it later |
| Config | env vars only; DB only; layered | Layered (override > env > file > default), typed, validated; secrets separate | Per-environment control, safe runtime tuning of a few business constants, fail-fast |
| Feature flags | third-party service; config booleans | Boolean config keys | Only Release 2 switches needed; no vendor |
| i18n library | react-intl; i18next | i18next + ICU | Works in React Native and web; namespaces; fallback; plurals for local language |
| Technology defaults for plan.md "still to decide" | see spec 2.34 | PD-01 to PD-12 (GitHub Actions label, CDK, DB queue, expo-sqlite, OTP login with WhatsApp + SMS, pino/CloudWatch, Sentry, ADOT/CloudWatch, S3 + CloudFront, Kysely, pnpm/Turborepo, OpenAPI via Nest swagger + zod) | Smallest set of managed services, one language, India region; each recorded with alternatives so changing it is cheap. All "Proposed default, to confirm" |
| Compute | ECS Fargate; EKS; Lambda; EC2 | ECS Fargate | No servers to patch, fits a single container image with scheduler and relay loops (long-lived processes rule out Lambda) |
| Environments / accounts | one account; one account per environment | Separate accounts for staging and production (OQ-44) | Blast-radius and access separation (NFR-006) |

## 7. Cross-cutting concerns
- **Security:** default-deny routes; coarse role checks in platform, ownership checks in modules (404 for others' resources); secrets only in Secrets Manager; TLS everywhere; KMS encryption; private buckets with presigned URLs; Helmet, CORS allow-list, rate limits; dependency and secret scanning in CI; PII registry drives log/audit redaction and erasure/export; payment details never stored (A-23). Data-protection law (assumed DPDP Act 2023, confirm in OQ-23): collect only needed data, purpose limitation by registering fields per module, breach and grievance procedure documented in the launch-readiness checklist (NFR-007), erasure that anonymises rather than deletes ledger data.
- **Observability:** structured logs with `traceId`/`requestId`, W3C trace propagation from clients through events and jobs, golden-signal dashboards per module, alarms in BR-68, business metric for NFR-005 (on-time ratio, PT-08).
- **Error handling:** one envelope; unhandled -> `PLT_INTERNAL`; telemetry errors swallowed; programmer errors (`PLT_NO_ACTIVE_TRANSACTION`) fail loudly in tests.
- **Performance:** keyset pagination, partial indexes, connection pool sized to ECS tasks (default 10 per task; RDS max connections checked), no transaction across external calls, config and calendar served from memory.
- **Configuration:** spec section 7 lists project-wide keys; each module adds its own keys in its spec using `defineConfig`.
- **Cost (NFR-010):** NAT gateway and Multi-AZ RDS are the main fixed costs; tags and budgets from day one; staging scaled to minimum and stoppable outside working hours (proposed); budget amount unset until OQ-02.
- **Operability:** runbooks for dead-letter retry, job failure, restore, rollback, holiday/config edits; admin endpoints are ops-role and audited.

## 8. Risks and open questions
| Risk | Mitigation |
|------|------------|
| Platform is on the critical path (everything depends on it; M0) and proposed defaults may be rejected late | Keep every default behind an interface or a single IaC/CI file; confirm PD-01 to PD-12 at the M0 kickoff (OQ-47) |
| Outbox relay or job runner subtle bugs (duplicate or lost work) | Multi-instance integration tests, chaos tests (kill instance mid-run), property tests for allocate/idempotency; lag and dead-letter alarms |
| Holiday list wrong or missing -> wrong working days and wrong charges | Year confirmation flag and daily check; ops owns list (OQ-40); calendar helper warns on unconfirmed years |
| Cut-off semantics differ from business intent (6 h before 12:30 vs per-customer ETA) | Config key + OQ-43; helper is the single place to change |
| Availability targets (99.9% in window) vs cost of Multi-AZ and budget unknown | Targets labelled proposed; staging single-AZ; revisit at OQ-02 |
| Telemetry leaving India (Sentry SaaS) | Scrubbing, `sendDefaultPii=false`, self-host fallback (OQ-45) |
| SMS OTP lead time (registration of sender/templates in India) | WhatsApp OTP first, SMS fallback optional (PD-05); identity confirms |
| DB-backed queue becomes a bottleneck | Interface allows SQS/BullMQ swap; trigger threshold documented (PD-03) |
| Single ops role can change cut-off hours at runtime | Audited with reason and `If-Match`; role split possible (OQ-46) |

Open questions: OQ-40 to OQ-47 (platform) in spec section 9, plus existing OQ-02, 03, 09, 18, 19, 21, 23, 28, 29, 35, 36.
