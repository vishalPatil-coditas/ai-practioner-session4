# Design: notifications

- Module ID: MOD-notifications
- Status: Draft
- Covers: REQ-029, REQ-039, REQ-047, REQ-053, REQ-054, NFR-005

## 1. Purpose and boundaries
**Owns**
- Message delivery over two channels: FCM push (customer, cook, rider apps) and WhatsApp Business API (notifications only; never group coordination, plan.md section 4).
- The approved WhatsApp template catalogue (logical templates, per-language registry and approval status), WhatsApp opt-in capture and storage (with history), device push-token registry.
- Channel selection and fallback (WhatsApp unavailable -> push), delivery status tracking, retries, provider webhook handling, rate limits.
- Ops alerts: the six alert types raised by orders and delivery (REQ-039, REQ-047, REQ-053, REQ-054), dedupe, severity, ops inbox lifecycle (open / acknowledged / resolved), re-alert and escalation timing, auto-resolve, routing to ops users (in-app inbox plus WhatsApp to opted-in ops users).
- Cook order-change notices (REQ-029): buffering, batching window, aggregate message.
- Its own contact table (userId -> phone, language, roles, status) fed by identity events, so it never calls identity.

**Does NOT own**
- Deciding that something is late, offline, unsynced or that a cook cannot cook, or any threshold (pickup lateness OQ-17, offline minutes OQ-16): the caller (delivery, orders) decides and calls `raiseOpsAlert`. Notifications owns only what happens after the call.
- The ops-web screens (ops-web renders the inbox from the HTTP API), OTP sending policy (identity, PD-05; see OQ-115), technical alarms for engineers (platform).
- Any business state (meals, subscriptions, money). It never calls another business module; it exposes functions and publishes/consumes events only (contracts catalogue).
- Quiet hours (no requirement; OQ-114), customer-facing marketing messages, in-app chat, WhatsApp groups, SMS.

## 2. Context
Depends on platform only (`UnitOfWork`, `EventBus`, `JobRunner`, `JobQueue`, `AuditLog`, `ConfigService`, `SecretsProvider`, i18n, PII registry, `Clock`). Callers: orders (`raiseOpsAlert` for `cook_unable`, `no_substitute`; `notifyCookOrderChange`), delivery (`raiseOpsAlert` for `pickup_late`, `delivery_late`, `rider_offline`, `mark_unsynced`; `resolveOpsAlert`), any module via `sendMessage`. Consumes identity events to build its contact table and orders/delivery events to auto-resolve alerts. Clients: cook/customer/rider apps register tokens and opt-in; ops-web reads and acts on the alert inbox.

```mermaid
flowchart LR
  ORD[orders] -- raiseOpsAlert / notifyCookOrderChange --> API
  DLV[delivery] -- raiseOpsAlert / resolveOpsAlert --> API
  OTH[any module] -- sendMessage --> API
  IDN[identity] -. identity.user.created / updated / deactivated .-> CON
  ORD -. orders.meal.substituted / cancelled .-> AR
  DLV -. delivery.meal.picked_up / delivered / failed .-> AR
  APPS[customer / cook / rider apps] -- POST devices, whatsapp opt-in --> HTTP
  OPSW[ops-web] -- alerts list, ack, resolve, prefs --> HTTP
  subgraph NTF["notifications (schema notifications)"]
    API[Service functions]
    HTTP[HTTP controllers]
    CON[Contact sync consumer]
    AR[Alert auto-resolve consumer]
    ALR[Alert engine: dedupe, lifecycle, routing]
    CCB[Cook change buffer + flush job]
    SEL[Channel selector + fallback]
    DSP[Dispatch worker: retry, throttle, circuit breaker]
    WHK[WhatsApp webhook handler]
    SWP[Alert sweep job: reminders, escalation, day close]
    TPL[Template registry + i18n renderer]
  end
  API --> ALR & CCB & SEL
  HTTP --> ALR
  ALR --> SEL
  CCB --> SEL
  SEL --> TPL
  SEL --> DSP
  SWP --> ALR
  DSP --> FCM[(FCM HTTP v1)]
  DSP --> WA[(WhatsApp Business API)]
  WA -- status webhooks --> WHK --> DSP
  NTF --> PLT[platform: UoW, EventBus, JobRunner, JobQueue, AuditLog, Config, i18n]
```

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| `NotificationsService` (public API) | `raiseOpsAlert`, `resolveOpsAlert` (added), `notifyCookOrderChange`, `sendMessage`. Only writes rows and enqueues jobs inside the caller's transaction; never calls a provider synchronously |
| Contact sync consumer | Consumes `identity.user.created`, `identity.user.profile_updated`, `identity.user.roles_changed`, `identity.user.deactivated`; upserts `contact`; on deactivation nulls the phone, revokes devices, suppresses queued messages |
| Device registry | `POST/DELETE /notifications/devices`; FCM tokens per user (max 5), revoked on FCM `UNREGISTERED` |
| Consent service | `GET/POST /notifications/whatsapp/opt-in`; current state plus append-only consent history; keyword opt-out from inbound webhook |
| Template registry | Code-defined logical templates (name, params, default channels, urgency, push i18n keys) plus table `template` (per language WhatsApp approval status, param order). Status changed by webhook or ops endpoint |
| i18n renderer | Resolves recipient locale (user locale -> base language -> `en`), renders push title/body from `@dabba/i18n` namespace `notifications`, and picks the approved WhatsApp template language |
| Channel selector | Ordered eligibility check per notification: enabled switch, consent, phone present, approved template, active device; produces the channel plan for fallback |
| Dispatch worker | JobQueue worker `notifications.dispatch`; one attempt = one provider call outside any DB transaction; classifies errors (transient / permanent), schedules retry or fallback; token-bucket throttle; circuit breaker per provider |
| FCM adapter, WhatsApp adapter | Thin provider clients behind one `ChannelProvider` port (`send(attempt)`, `classify(error)`), so a BSP or another push provider can replace them (OQ-110) |
| WhatsApp webhook handler | `GET` verification, `POST` with HMAC signature check; monotonic status updates; inbound opt-out keyword; template-status updates |
| Alert engine | `raiseOpsAlert` dedupe/upgrade, lifecycle transitions (open -> acknowledged -> resolved), publishes alert events, writes audit entries |
| Alert router | Computes recipients (ops users, consent, preferences, severity), applies flood cap and digest, creates `sendMessage` notifications with deterministic idempotency keys |
| Alert sweep job | `notifications.alert_sweep` every 30 s: reminders for unacknowledged critical alerts, timed escalation warning -> critical, day-close expiry |
| Auto-resolve consumer | Closes alerts when the underlying fact is resolved (meal substituted, picked up, delivered, cancelled) |
| Cook change buffer | Stores `notifyCookOrderChange` items; `notifications.cook_change_flush` (every 30 s) sends one aggregate message per (cook, date) when the batch is due |

## 4. Data model
Schema `notifications`; no other module reads it. All IDs are platform prefixed ULIDs (`ntf_`, `alr_`, new `dvc_` for devices, registered in the platform ID registry by pull request). Money is not involved.

| Table | Key columns | Notes and retention |
|-------|-------------|---------------------|
| `contact` | **user_id**, phone_e164 (null after deactivation, unique when not null), preferred_language, roles text[], status `active`/`deactivated`, updated_at | PII (class contact). Fed only by identity events. Row kept (id and status) after deactivation, phone erased |
| `device` | **device_id** (`dvc_`), user_id, platform `android`/`ios`, fcm_token (unique), app_version, created_at, last_seen_at, revoked_at, revoked_reason | Token is personal data (class other). Max 5 active per user; revoked rows deleted after 30 days |
| `whatsapp_consent` | **user_id**, opted_in bool, opted_in_at, opted_out_at, source, consent_text_version, updated_at | Current state, one row per user |
| `whatsapp_consent_event` | **seq**, user_id, action `opt_in`/`opt_out`, source, consent_text_version, via `api`/`keyword`/`system`, at, request_id | Append-only proof of consent. Retention proposed 3 years after the last event (legal, OQ-119) |
| `template` | **(name, language)**, category `utility`/`authentication`, status `not_submitted`/`pending`/`approved`/`rejected`/`paused`, provider_template_id, param_order jsonb, status_updated_at, updated_by | Seeded from the code catalogue by migration. Language = locale code (`en`, plus `i18n.localLocale`) |
| `notification` | **notification_id**, recipient_user_id, template, params jsonb, locale_resolved, urgent bool, status, channel_plan jsonb, failure_reason, idempotency_key (unique when not null), alert_id null, correlation_id, created_at, completed_at | Params nulled after 90 days (anonymise), row kept 1 year then deleted |
| `notification_attempt` | **(notification_id, attempt_no)**, channel, status `queued`/`sent`/`delivered`/`read`/`failed`, error_class `transient`/`permanent`, provider_error_code, provider_message_id (unique when not null), created_at, sent_at, delivered_at, read_at, failed_at | Same retention as the notification |
| `whatsapp_status_event` | **(provider_message_id, status, provider_ts)**, error_code, received_at | Replay dedupe and audit. Deleted after 90 days. Recipient phone from the provider payload is never stored |
| `ops_alert` | **alert_id**, type, severity, subject_kind, subject_id, business_date, params jsonb, dedupe_key, status `open`/`acknowledged`/`resolved`, raised_at, last_raised_at, occurrence_count, acknowledged_at, acknowledged_by, resolved_at, resolved_by_user, resolved_by_system, resolution_reason, resolution_note, escalated_at, reminder_count, next_reminder_at | Unique partial index on dedupe_key where status in (`open`,`acknowledged`); index (status, severity, raised_at desc). Retention 1 year after resolve (proposed; alert history for ops review) |
| `ops_alert_pref` | **user_id**, whatsapp bool, min_severity `info`/`warning`/`critical`, updated_at | Only for ops users; absent row = config defaults |
| `cook_change_item` | **item_id**, cook_id, business_date, change, meal_count_delta, params jsonb, idempotency_key (unique with cook_id when not null), received_at, flush_after, flushed_notification_id null | Index (flushed_notification_id is null, flush_after). Deleted 30 days after flush |

Relationships: `notification.alert_id` links alert dispatch messages to `ops_alert`; `cook_change_item.flushed_notification_id` links to the aggregate message. No foreign keys to other schemas; `user_id`, `cook_id` are opaque identity IDs (the cook's `cookId` equals the cook's `usr_` id, contracts catalogue).

Personal data registered with platform (`registerPersonalData`): `contact.phone_e164` (contact), `contact.preferred_language` (other), `device.fcm_token` (other), `notification.params` and `ops_alert.params` (other: may carry a cook or rider display name; never customer name, address or allergens, BR-60). `erase(userId)`: null phone, delete devices, anonymise notification params, keep consent events (retained, reason: proof of consent).

## 5. Key flows
**F1. sendMessage and channel selection.** Caller (inside its UoW) calls `sendMessage` -> validate template and params against the catalogue (error throws and rolls back the caller: programmer error) -> if `idempotencyKey` exists return the existing `ntf_` id -> load `contact` (unknown or deactivated: create the row as `suppressed`, publish `notifications.message.failed`, return the id; the caller's transaction is not broken) -> per-recipient rate check (non-urgent only) -> build channel plan: take `channels` (or the template default order `whatsapp`, `push`), keep the channels that pass eligibility (spec BR-9 to BR-11), stop there -> insert `notification` + enqueue `notifications.dispatch` (joined to the caller's transaction) -> return. After commit the worker loads the notification, picks the next channel in the plan, renders (push text via i18n, or WhatsApp template language + ordered params), calls the provider outside any transaction, records the attempt:
- accepted -> attempt `sent`; notification `sent`. WhatsApp: delivered/read later by webhook. Urgent templates also enqueue a delayed `notifications.confirm_check` (runAt = now + `notifications.whatsapp.fallbackAfterMinutes`).
- transient error (network, timeout, 5xx, 429, circuit open) -> attempt `failed` (transient), re-enqueue with backoff, up to the per-channel attempt limit, then treat as permanent.
- permanent error (recipient not on WhatsApp, template not approved or paused, parameter mismatch, FCM `UNREGISTERED`) -> attempt `failed` (permanent), device revoked if token invalid, go to the next channel in the plan.
- no channel left -> notification `failed`, publish `notifications.message.failed {notificationId, template, recipientUserId, reason, channelsTried}`.

**F2. WhatsApp status webhook.** Meta calls `POST /notifications/webhooks/whatsapp` -> verify `X-Hub-Signature-256` over the raw body (401 on mismatch, nothing processed) -> in one UoW, for each status: dedupe on `(provider_message_id, status, provider_ts)`, find the attempt by `provider_message_id` (unknown: ignore, INFO), advance the attempt monotonically (`sent` < `delivered` < `read`; `failed` only if not yet delivered), update notification status. A `failed` on an attempt whose notification still has plan channels left enqueues the next dispatch (fallback). Inbound messages: only an opt-out keyword matters (revokes consent, history row with `via=keyword`); all other inbound text is ignored (we do not run conversations). Template status updates update `template.status`. Responds 200 `{received:true}`; a DB failure returns 500 so the provider retries.

**F3. raiseOpsAlert.** Caller (orders/delivery, inside its UoW) -> validate enums and business date -> look for an open or acknowledged alert with the same `dedupeKey` (row lock on the unique key): found -> `occurrence_count + 1`, `last_raised_at = now`, params merged (new values win); if the new severity is higher, upgrade severity (publish `notifications.alert.escalated`, enqueue a dispatch of kind `severity_upgrade`); lower or equal severity: silent. Not found but a resolved alert with the same key resolved less than `suppressAfterResolveSeconds` (300) ago: return that alert id, change nothing (guards redelivered events). Otherwise insert `ops_alert` (`open`), set `next_reminder_at` for critical, publish `notifications.alert.raised`, enqueue a dispatch of kind `initial`. Returns `{ alertId }`. The alert exists and is visible in the inbox as soon as the caller's transaction commits; WhatsApp is secondary.

**F4. Alert routing.** The dispatch job (`notifications.alert_dispatch {alertId, kind, seq}`) loads current ops recipients (contacts with role `ops`, status active), applies each user's preference (WhatsApp on/off, minimum severity; defaults from config; escalation kind ignores the minimum), caps non-critical messages per recipient (`whatsappMaxPer10Min`), and calls `sendMessage` for each with template `ops_alert_<type>` (or `ops_alert_digest` over the cap) and idempotency key `alert:{alertId}:{userId}:{kind}:{seq}`. Recipients without consent or phone are skipped silently (the inbox still has the alert); if no recipient could be messaged for a critical alert, WARN `alert.no_whatsapp_recipient` and metric (engineers see it, OQ-112).

**F5. Lifecycle and sweep.** Ops-web polls `GET /notifications/ops/alerts?status=open,acknowledged` (recommended every 15 s) and a summary badge. `ack` moves open -> acknowledged (user and time stored, first acknowledger wins, reminders stop). `resolve` moves open or acknowledged -> resolved (manual). System resolves: auto-resolve consumer (event-driven), `resolveOpsAlert` (caller-driven, for facts without an event such as a rider coming back online), and the sweep's day-close expiry. `notifications.alert_sweep` runs every 30 s: (a) critical, open, `next_reminder_at <= now`, `reminder_count < maxReminders` -> dispatch kind `reminder`, `reminder_count + 1`, next reminder in `reminderMinutes`; after the last reminder -> dispatch kind `escalation` once (everyone with WhatsApp enabled, ignoring minimum severity); (b) warning, open, older than `escalateAfterMinutes` -> upgrade to critical (reason `timeout`), dispatch kind `severity_upgrade`; (c) alerts past day close -> resolved with reason `expired`.

**F6. notifyCookOrderChange.** Caller passes `{cookId, businessDate, change, mealCountDelta, params}` -> insert `cook_change_item` with `flush_after` = `now` for changes in `immediateChanges` (substitutions) else `max(now + batchWindowMinutes, holdUntil)` where holdUntil is the optional "evening before" time (`notifications.cookChange.holdUntilLocalTime`, default none) on the previous working day. The flush job groups pending items by (cook, date): when the group's earliest `flush_after <= now` it flushes all pending items of the group into one `cook_order_change` message (net change, counts per change type), links the items, and calls `sendMessage` (urgent). A later change after a flush starts a new batch and a new message ("update"). Duplicate calls with the same idempotency key are ignored.

**F7. Opt-in.** App shows the consent text (version string), user taps; `POST /notifications/whatsapp/opt-in {optedIn:true, consentTextVersion, source}` -> contact must exist (else 409 retryable `NTF_CONTACT_UNKNOWN`, identity event not yet consumed) -> upsert `whatsapp_consent`, append history, audit entry. Opt-out the same endpoint with `optedIn:false`, or the user replies with a keyword. Without consent, the channel selector skips WhatsApp and uses push.

**F8. Failure paths.** FCM or WhatsApp outage: callers are unaffected (they only write rows); attempts retry with backoff, the circuit breaker opens after 5 consecutive transient failures for 30 s and the selector treats an open circuit as "unavailable" so fallback is immediate; ops alerts remain in the inbox regardless of any channel. Webhook endpoint down: statuses stay `sent`; urgent messages fall back to push after the confirm check. Handler crash after the provider accepted but before the attempt row was updated: the retry may send a duplicate (providers give no idempotency key for sends; accepted risk, section 8).

## 6. Design decisions
| Decision | Options considered | Choice | Rationale |
|----------|--------------------|--------|-----------|
| Where provider calls happen | Inline in `raiseOpsAlert`/`sendMessage`; queue worker | JobQueue worker, never in a business transaction | Platform rule (no external call inside a UoW); a provider outage must not fail an order or delivery operation; enqueue is transactional with the caller's change |
| Ops alert primary channel | Push to ops devices; in-app inbox; WhatsApp | Inbox is the system of record, WhatsApp is the out-of-band nudge | ops-web is a web app with no device token in Release 1; the inbox cannot be lost; WhatsApp reaches ops away from the screen (A-17) |
| Channel order | push first; WhatsApp first | WhatsApp first, push fallback, per-template override | User requirement (fallback WhatsApp -> push); cooks and ops act on WhatsApp outside the app. Cost per message is open (OQ-110, NFR-010) |
| Fallback trigger | only on API error; also on webhook `failed`; also on no-delivery timeout | API permanent error, webhook `failed`, and (urgent templates only) no `delivered` within 10 min | Covers "recipient not on WhatsApp" which the API accepts and the webhook reports later; the timeout covers phones switched off for time-critical cook notices |
| Alert dedupe | notifications derives keys; caller supplies | Caller supplies `dedupeKey` (contract); notifications treats it as opaque, unique among open/acknowledged alerts; recommended key shapes in the spec | Callers know the subject identity; keeps the module free of business knowledge |
| Severity | notifications decides; caller decides | Caller decides, notifications only ever raises it (caller re-raise or timeout) | Thresholds belong to delivery/orders (OQ-16, OQ-17); one-way ratchet keeps routing predictable |
| Alert auto-resolve | manual only; event-driven; caller-driven | All three: event-driven where the catalogue has an event keyed by `mealId`, explicit `resolveOpsAlert` elsewhere, day-close expiry as the backstop | Stale alerts train ops to ignore the inbox; no alert is left open forever |
| Re-alert and escalation | none; fixed repeat; per-type config | Per-type config object with proposed defaults (critical: remind every 10 min up to 3 then escalate once; warning: escalate to critical after 15 min unacknowledged) | Numbers unknown (OQ-117); config keeps them cheap to change |
| Cook notice timing | immediate; fixed evening digest; batching window | Batching window config (default 10 min) with immediate bypass for substitutions and an optional hold-until time | REQ-029 timing is TBD; supports all three policies by config, decision stays open (OQ-111) |
| Recipient contact data | call identity per send; copy at send time; own table fed by events | Own `contact` table from `identity.user.*` events | Hard rule: notifications never calls other modules; also works if identity is down |
| Message text | server stores English text; render per recipient locale | Push rendered from `@dabba/i18n` keys in the recipient locale; WhatsApp uses the approved template in the recipient language with positional parameters | Meta only delivers pre-approved template text; same i18n files as the apps (platform 2.21) |
| Idempotent sends | none; our key + provider dedupe | Our `idempotencyKey` per notification (alert dispatch keys are deterministic); no provider-side dedupe available | Event redelivery must not double message (platform 2.15); a rare duplicate after a lost provider response is accepted |
| Quiet hours | implement; defer | Defer, open question | No requirement; ops alerts and cook notices are time-critical by definition (OQ-114) |
| Webhook auth | shared secret in URL; HMAC signature | HMAC-SHA256 signature of the raw body with the app secret, plus verify-token on the GET handshake | Standard for the Cloud API; constant-time compare; adapter-specific if a BSP is chosen |

## 7. Cross-cutting concerns
- **Security and privacy (NFR-006):** phone numbers live only in `contact`; logs, errors, events and audit rows carry `userId` only (platform redaction plus BR-60); webhook is `@Public()` but signature-verified; secrets (WhatsApp access token, app secret, verify token, FCM service account) via `SecretsProvider`; alert `params` never include customer name, address or allergens; ops-facing responses never include phone numbers; consent history is retained as proof; deactivation erases the phone immediately.
- **Authorisation:** ops endpoints `@Roles('ops')`; device and opt-in endpoints `@AnyRole()` / `@Roles('customer','cook','rider')` acting only on the caller's own `userId` (never a path userId).
- **Observability:** metrics `dabba_notifications_*` (spec section 6); every notification and alert carries `correlationId` of the causing request/event; logs include `notificationId`, `alertId`, `template`, `channel`, never recipients' contact data; platform alarms plus module alarms (delivery failure ratio, provider circuit open, critical alert unacknowledged for more than 30 minutes).
- **Error handling:** NTF codes via `defineErrors('NTF', ...)`; service functions throw only on programmer errors (unknown template, bad enum); delivery problems are states, never exceptions to callers.
- **Performance:** hot paths are index lookups; launch volume is tens of alerts and a few hundred messages per day; provider throughput caps (token bucket) are the limit, not the database. Sweep and flush jobs scan partial indexes.
- **Configuration:** all keys in spec section 7; kill switches `notifications.whatsappEnabled`, `notifications.pushEnabled` are runtime editable and take effect within `config.refreshSeconds`.
- **Time:** all comparisons via injected `Clock`; local times (`dayCloseLocalTime`, `holdUntilLocalTime`) via `atLocalTime` (IST); tests use `FakeClock`.
- **Localisation (NFR-011, OQ-19):** locales from `i18n.supportedLocales`; new namespace `notifications` in `@dabba/i18n` (platform lists namespaces per client module; see OQ-116).

## 8. Risks and open questions
| Risk | Impact | Mitigation |
|------|--------|-----------|
| WhatsApp Business verification and template approval have external lead time (plan.md section 6; approval time not stated anywhere in the sources, assume days to weeks, to verify) | Ops alerts and cook notices have no WhatsApp channel at M3; templates in the local language cannot be submitted until OQ-19 is answered | Start tasks T-notifications-030 to 033 in M1; fallback push for users with devices; ops inbox works without WhatsApp; ship with `en` templates first |
| Ops not in front of ops-web at 06:30 and no opted-in ops WhatsApp | Critical alert unseen (REQ-039/047 purpose lost) | Reminders and escalation, metric and engineer alarm for "critical unacknowledged 30 min", launch checklist item: at least 2 opted-in ops users (OQ-112) |
| Provider sends are not idempotent | Rare duplicate message after a lost response | Accept; push uses `notificationId` for client-side dedupe; WhatsApp duplicate is harmless text |
| Alert floods (one kitchen late = many meals) | Inbox noise, WhatsApp cost, alert fatigue | Callers dedupe per kitchen or per meal as recommended; per-recipient cap and digest; mark_unsynced noise limited to inbox (WhatsApp only for critical by default) |
| Event payload assumptions about sibling modules (identity user events, `mealId` in delivery/orders events) | Contact table incomplete, auto-resolve silent | Listed as CONTRACT-CHANGE items OQ-113 and OQ-117; contract tests T-notifications-038; day-close backstop |
| Recipient language unknown until OQ-19 | Wrong-language messages | Fallback chain ends at `en`; per-language template approval gate |
| Cook never gets the order-change notice (no WhatsApp, no device, provider failure) and shops for the wrong number of meals | Waste or shortage (REQ-029 purpose) | `notifications.message.failed` event; open question whether ops is alerted (OQ-118) |

Open questions (details in spec section 9): OQ-110 to OQ-119 (notifications). Existing ones relied on: OQ-06, OQ-16, OQ-17, OQ-19, OQ-23, OQ-28, OQ-31.
