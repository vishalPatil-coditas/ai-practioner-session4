# Spec: notifications

- Module ID: MOD-notifications
- Status: Draft
- Covers: REQ-029, REQ-039, REQ-047, REQ-053, REQ-054, NFR-005

## 1. Summary
`notifications` delivers messages over FCM push and the WhatsApp Business API (notifications only, never group coordination) and owns the ops alert system. It exposes four service functions (`raiseOpsAlert`, `notifyCookOrderChange`, `sendMessage`, plus added `resolveOpsAlert`), HTTP endpoints for device tokens, WhatsApp opt-in, the ops alert inbox and the WhatsApp status webhook, and publishes alert/failure events. It keeps its own contact table from identity events and never calls another business module. Conventions (`Instant`, `BusinessDate`, error envelope, `Idempotency-Key`, `@Roles`, pagination, events, jobs, config) are the platform contracts (modules/platform/spec.md); this file does not redefine them. All numeric values labelled "Proposed default" are configuration, to be confirmed. All HTTP is under `/api/v1/`. Error prefix `NTF`; new ID prefix `dvc` (device) is added to the platform registry by pull request; `ntf` and `alr` already exist.

## 2. Public interface

### 2.1 NotificationsService.raiseOpsAlert
- Type: function (per contracts catalogue; callers: orders, delivery)
- Purpose: record an ops alert, deduplicate it, make it visible in the ops inbox and notify ops (REQ-039, REQ-047, REQ-053, REQ-054).
- Inputs: `{ type: 'cook_unable'|'no_substitute'|'pickup_late'|'delivery_late'|'rider_offline'|'mark_unsynced'; severity: 'info'|'warning'|'critical'; subjectRef: { kind: 'cook'|'meal'|'rider'|'mark'; id: string }; businessDate: BusinessDate; params: Record<string,string|number>; dedupeKey: string (1..200 chars) }`.
- Outputs: `{ alertId: Id<'alr'> }`.
- Errors: enum value outside the lists, `businessDate` not `YYYY-MM-DD`, empty or over-long `dedupeKey`, `params` with a non-string/number value or a string over 200 chars -> throws `PLT_VALIDATION_FAILED` (programmer error). Missing expected params never throw (BR-38).
- Preconditions / postconditions: runs inside the caller's `UnitOfWork` (joins it, or opens one). Postcondition after commit: exactly one open or acknowledged alert exists for the `dedupeKey`; initial dispatch job enqueued; events published in the same transaction. No provider call is made.
- Idempotency / side effects: same `dedupeKey` while the alert is open or acknowledged returns the same `alertId` (BR-33 to BR-36). Side effects: row in `ops_alert`, job `notifications.alert_dispatch`, events `notifications.alert.raised` (new) or `notifications.alert.escalated` (severity upgraded). Recommended dedupe key shapes and severities per type are in 4.4.
- Covers: REQ-039, REQ-047, REQ-053, REQ-054, NFR-005

### 2.2 NotificationsService.resolveOpsAlert (added; not in the catalogue)
- Type: function (callers: delivery, orders; optional)
- Purpose: close an alert when the caller knows the cause has cleared and no event carries that fact (rider back online, mark synced, all pickups from a kitchen done).
- Inputs: `{ dedupeKey: string; reason?: 'caller_resolved' (default); note?: string 1..500 }`.
- Outputs: `{ alertId: Id<'alr'>, status: 'resolved' } | null` (`null` when no open or acknowledged alert has that key; not an error).
- Errors: invalid input -> `PLT_VALIDATION_FAILED`.
- Preconditions / postconditions: joins the caller's UoW. Alert becomes `resolved`, `resolved_by_system = 'caller'`, reason `caller_resolved`; event `notifications.alert.resolved` published.
- Idempotency / side effects: a second call returns `null`. Dependency on this function from delivery is a CONTRACT-CHANGE (OQ-117).
- Covers: REQ-053, REQ-054, NFR-005

### 2.3 NotificationsService.notifyCookOrderChange
- Type: function (per contracts catalogue; caller: orders)
- Purpose: tell a cook about a skip, pause, redirect or substitution that changes their orders (REQ-029).
- Inputs: `{ cookId: Id<'usr'>; businessDate: BusinessDate; change: 'skip'|'pause'|'redirect'|'substitution_in'|'substitution_out'; mealCountDelta: integer (signed; skip/pause/substitution_out negative, substitution_in positive, redirect 0; -50..50); params: Record<string,string|number>; idempotencyKey?: string (added, optional, 1..100) }`.
- Outputs: `void` (the aggregate message id is not returned because the message is sent later).
- Errors: invalid enum or `mealCountDelta` not an integer -> `PLT_VALIDATION_FAILED`.
- Preconditions / postconditions: joins the caller's UoW. Postcondition: one `cook_change_item` row (unless a duplicate, BR-59) with `flush_after` computed per BR-56/57. No provider call.
- Idempotency / side effects: duplicate = same `(cookId, idempotencyKey)`; if `idempotencyKey` is absent and `params.mealId` is present the key is `<change>:<params.mealId>`; otherwise every call is a new item (callers are expected to pass a key, derived from the triggering event id and meal id). The flush job later creates one `cook_order_change` notification (2.4).
- Covers: REQ-029

### 2.4 NotificationsService.sendMessage
- Type: function (per contracts catalogue; any module, including identity for OTP if OQ-115 confirms)
- Purpose: send one templated message to one user over push and/or WhatsApp with fallback.
- Inputs: `{ recipientUserId: Id<'usr'>; template: string (name in 4.5); params: Record<string,string|number>; channels?: ('push'|'whatsapp')[] (ordered preference; default = template default order); mode?: 'fallback'|'all' (added; default 'fallback'); idempotencyKey?: string (added, 1..100) }`.
- Outputs: `{ notificationId: Id<'ntf'> }`.
- Errors: unknown template -> `NTF_TEMPLATE_UNKNOWN` (422); missing, extra or wrongly typed params against the template definition -> `NTF_TEMPLATE_PARAMS_INVALID` (422, `details[]` lists the params). An unknown or deactivated recipient does NOT throw: the notification is created `suppressed` (BR-18).
- Preconditions / postconditions: joins the caller's UoW; the provider is called later by the worker. Postcondition: a `notification` row (`queued`, or `suppressed`) and, if queued, a `notifications.dispatch` job.
- Idempotency / side effects: same `idempotencyKey` returns the same `notificationId` and creates nothing new. `mode:'fallback'`: the first channel that succeeds ends delivery; `mode:'all'`: every eligible channel is attempted.
- Covers: REQ-029, REQ-039, REQ-047, REQ-053, REQ-054 (transport for all alert and cook messages)

### 2.5 POST /notifications/devices
- Type: HTTP. Roles: `customer`, `cook`, `rider`. `@Idempotent()`.
- Purpose: register or refresh the caller's FCM token (supports REQ-029 push channel and the WhatsApp fallback).
- Inputs: body `{ platform: 'android'|'ios'; token: string (1..512); appVersion?: string (1..32) }`.
- Outputs: 201 `{ deviceId: Id<'dvc'> }` for a new token; 200 `{ deviceId }` when the token already belonged to this user (refresh).
- Errors: 400 `PLT_VALIDATION_FAILED`; 401/403 platform.
- Preconditions / postconditions: the token is unique. A token already registered to another user is moved to the caller (the previous user's row is revoked, reason `token_reassigned`). More than `notifications.devices.maxPerUser` (5) active devices: the one with the oldest `last_seen_at` is revoked (reason `limit`).
- Idempotency / side effects: upsert by token; no event.
- Covers: REQ-029

### 2.6 DELETE /notifications/devices/{deviceId}
- Type: HTTP. Roles: `customer`, `cook`, `rider`.
- Purpose: remove the token at logout or when the user turns push off.
- Inputs: path `deviceId`. Outputs: 204. Errors: `NTF_DEVICE_NOT_FOUND` 404 (also for another user's device).
- Idempotency: a revoked device returns 204 again.
- Covers: REQ-029

### 2.7 GET /notifications/whatsapp/opt-in and POST /notifications/whatsapp/opt-in
- Type: HTTP. Roles: any authenticated role (`@AnyRole()`), acts only on the caller. POST is `@Idempotent()`.
- Purpose: capture and read WhatsApp consent (REQ-029; WhatsApp policy requires opt-in for business-initiated messages).
- Inputs (POST body): `{ optedIn: boolean; consentTextVersion: string (1..32); source: 'customer_app'|'cook_app'|'rider_app'|'ops_web' }`.
- Outputs: 200 `{ optedIn: boolean; optedInAt?: Instant; optedOutAt?: Instant; consentTextVersion?: string; phoneKnown: boolean }` (GET returns the same, with `optedIn:false` when no row exists). The phone number is never returned.
- Errors: `NTF_CONTACT_UNKNOWN` (409, retryable) when the identity event for this user has not been consumed yet; 400 validation.
- Preconditions / postconditions: every change appends a `whatsapp_consent_event` and an audit entry `notifications.whatsapp_consent.changed` (before/after state only, no phone) in the same transaction. Opting in when already opted in with the same `consentTextVersion` changes nothing and writes no history row.
- Idempotency / side effects: state based.
- Covers: REQ-029

### 2.8 GET /notifications/ops/alerts
- Type: HTTP. Roles: `ops`.
- Purpose: the ops alert inbox (REQ-039, REQ-047, REQ-053, REQ-054); ops-web is expected to poll every 15 s.
- Inputs (query): `status` repeatable, values `open|acknowledged|resolved`, default `open` and `acknowledged`; `type` repeatable; `severity` repeatable; `businessDate`; `limit`, `cursor` (platform pagination).
- Outputs: 200 `Page<OpsAlert>` (4.2) ordered `raisedAt` descending then `alertId` descending (documented default order; ops-web sorts by severity client side). Resolved alerts are returned only when `status=resolved` is requested.
- Errors: 400 `PLT_VALIDATION_FAILED` bad enum.
- Idempotency: GET. Covers: REQ-039, REQ-047, REQ-053, REQ-054, NFR-005

### 2.9 GET /notifications/ops/alerts/{alertId} and GET /notifications/ops/alerts/summary
- Type: HTTP. Roles: `ops`.
- Purpose: detail view; badge counts for the ops-web header.
- Outputs: detail 200 `OpsAlert`; summary 200 `{ open: { info: n, warning: n, critical: n }, acknowledged: n, oldestUnacknowledgedAt?: Instant }`.
- Errors: `NTF_ALERT_NOT_FOUND` 404. Covers: REQ-039, REQ-047, REQ-053, REQ-054

### 2.10 POST /notifications/ops/alerts/{alertId}/ack
- Type: HTTP. Roles: `ops`.
- Purpose: an ops user takes ownership of an alert; stops reminders.
- Inputs: none (body `{}` accepted). Outputs: 200 `OpsAlert` with `status:'acknowledged'`, `acknowledgedBy` = caller's `userId`, `acknowledgedAt` = now.
- Errors: `NTF_ALERT_NOT_FOUND` 404; `NTF_ALERT_ALREADY_RESOLVED` 409.
- Preconditions / postconditions: state `open` -> `acknowledged` by conditional update. If already `acknowledged` (by anyone), nothing changes and 200 returns the existing acknowledgement (first acknowledger wins). Audit entry `notifications.alert.acknowledged`; event `notifications.alert.acknowledged`.
- Idempotency / side effects: state based; `Idempotency-Key` accepted, not required.
- Covers: REQ-039, REQ-047, REQ-053, REQ-054

### 2.11 POST /notifications/ops/alerts/{alertId}/resolve
- Type: HTTP. Roles: `ops`.
- Purpose: ops closes an alert (manual resolution).
- Inputs: body `{ note?: string (1..500) }`. Outputs: 200 `OpsAlert` with `status:'resolved'`, `resolvedBy: { type:'user', userId }`, `resolutionReason:'manual'`, `resolvedAt`.
- Errors: `NTF_ALERT_NOT_FOUND` 404.
- Preconditions / postconditions: from `open` or `acknowledged` (an unacknowledged alert can be resolved directly; `acknowledgedBy` stays empty). Already `resolved` -> 200 unchanged (idempotent, original resolver kept). Audit entry `notifications.alert.resolved` (before/after status, note); event `notifications.alert.resolved`.
- Covers: REQ-039, REQ-047, REQ-053, REQ-054

### 2.12 GET and PUT /notifications/ops/alert-preferences/me
- Type: HTTP. Roles: `ops`.
- Purpose: each ops user chooses whether and from which severity they get WhatsApp alerts (routing, OQ-17 number of ops users).
- Inputs (PUT): `{ whatsapp: boolean; minSeverity: 'info'|'warning'|'critical' }`. Outputs: 200 same shape (GET returns config defaults `notifications.ops.whatsappAlertsDefault`, `notifications.ops.defaultMinSeverity` when no row).
- Errors: 400 validation. Idempotency: PUT is naturally idempotent; audited (`notifications.alert_preference.changed`).
- Covers: REQ-039, REQ-047, REQ-053, REQ-054

### 2.13 GET /notifications/ops/messages and GET /notifications/ops/messages/{notificationId}
- Type: HTTP. Roles: `ops`.
- Purpose: delivery status tracking view for support: did a cook or ops user get the message, on which channel, why did it fail.
- Inputs (list): `status`, `template`, `recipientUserId`, `alertId`, `from`, `to` (Instant); at least one of `recipientUserId`, `alertId` or a `from`/`to` window of at most 7 days is required; pagination.
- Outputs: `Page<MessageStatus>` (4.3) newest first; no phone numbers, no params.
- Errors: `PLT_VALIDATION_FAILED`; `PLT_NOT_FOUND` for an unknown id. Covers: REQ-029, REQ-039, NFR-005

### 2.14 GET /notifications/ops/templates and PUT /notifications/ops/templates/{name}/{language}
- Type: HTTP. Roles: `ops`.
- Purpose: see approval status per template and language; record it manually when the provider webhook is not configured (template approval is an external process).
- Inputs (PUT): `{ status: 'not_submitted'|'pending'|'approved'|'rejected'|'paused'; providerTemplateId?: string; note?: string (1..500) }`. Outputs: 200 `TemplateStatus` (4.5). Errors: `NTF_TEMPLATE_NOT_FOUND` 404 (name or language not in the catalogue). Audited (`notifications.template.status_changed`).
- Covers: REQ-029, REQ-039, REQ-047, REQ-053, REQ-054 (WhatsApp channel availability)

### 2.15 GET /notifications/webhooks/whatsapp and POST /notifications/webhooks/whatsapp
- Type: HTTP, `@Public()` (signature protected; no principal). Called by the WhatsApp provider.
- Purpose: GET = webhook verification handshake. POST = delivery status updates, inbound opt-out keywords, template status updates.
- Inputs: GET query `hub.mode`, `hub.verify_token`, `hub.challenge`. POST: header `X-Hub-Signature-256: sha256=<hex>`, raw JSON body in the provider format (adapter shape recorded in 4.6; assumes Meta WhatsApp Cloud API, OQ-110).
- Outputs: GET 200 `text/plain` echoing `hub.challenge`. POST 200 `{ "received": true }`.
- Errors: GET token mismatch -> `NTF_WEBHOOK_VERIFY_FAILED` 403; POST bad or missing signature -> `NTF_WEBHOOK_SIGNATURE_INVALID` 401 (nothing processed, WARN log without body); processing/database failure -> 500 `PLT_INTERNAL` (provider retries).
- Preconditions / postconditions: raw body bytes are used for the signature (route has raw-body capture, T-notifications-017). Statuses are applied in one UoW (BR-24, BR-28 to BR-31).
- Idempotency / side effects: replays and out-of-order deliveries are safe (BR-28). Audit actor `{type:'webhook', source:'whatsapp'}`.
- Covers: REQ-029, REQ-039 (status tracking, fallback), NFR-005

### 2.16 Events consumed
- Type: event (consumer ids `notifications.<handler>`, idempotent per platform 2.15).
| Event | Producer | Handler effect | Payload fields used |
|-------|----------|----------------|---------------------|
| `identity.user.created` | identity (catalogue) | upsert `contact` (BR-1) | `userId`, `roles`, `phoneE164` (pii), `preferredLanguage` (assumed; OQ-113) |
| `identity.user.profile_updated`, `identity.user.roles_changed` | identity (published by identity spec 2.x; resolves the earlier proposal of `identity.user.updated`, OQ-113) | update language and roles (phone changes are not supported by identity, identity OQ-56) | `userId`, changed fields |
| `identity.user.deactivated` | identity (catalogue) | BR-3 | `userId` |
| `orders.meal.substituted` | orders (catalogue) | auto-resolve `no_substitute` (BR-50) | `mealId` |
| `orders.meal.cancelled` | orders (catalogue) | auto-resolve meal-subject alerts | `mealId` (assumed) |
| `delivery.meal.picked_up` | delivery (catalogue) | auto-resolve `pickup_late` on a meal subject | `mealId` (assumed) |
| `delivery.meal.delivered` | delivery (catalogue) | auto-resolve `pickup_late`, `delivery_late` on a meal subject | `mealId` (assumed) |
| `delivery.meal.failed` | delivery (catalogue) | auto-resolve `delivery_late` on a meal subject (the failure is tracked elsewhere) | `mealId` (assumed) |
- Failure handling: a payload missing a required field is a `PermanentError` (dead letter, platform alarm). Event order is tolerated (state is checked, not assumed).
- Covers: REQ-039, REQ-047, REQ-053, REQ-054 (auto-resolve), REQ-029 (contact for cook)

### 2.17 Events published
- Type: event (schema registered in `@dabba/contracts/events/notifications.ts`, `schemaVersion` 1; payloads carry identifiers and facts only, no contact data).
| Event | Aggregate | Payload |
|-------|-----------|---------|
| `notifications.alert.raised` | `alert` / `alertId` | `{ alertId, type, severity, subjectRef: {kind,id}, businessDate, dedupeKey }` (on creation only) |
| `notifications.alert.resolved` | `alert` | `{ alertId, type, subjectRef, businessDate, resolution: { by: 'user'\|'system', userId?, reason, resolvedAt } }` |
| `notifications.message.failed` | `notification` / `notificationId` | `{ notificationId, template, recipientUserId, reason: 'recipient_unknown'\|'recipient_deactivated'\|'no_channel'\|'all_channels_failed'\|'rate_limited', channelsTried: ('push'\|'whatsapp')[], alertId? }` |
| `notifications.alert.acknowledged` (added) | `alert` | `{ alertId, type, acknowledgedBy, acknowledgedAt }` |
| `notifications.alert.escalated` (added) | `alert` | `{ alertId, type, fromSeverity, toSeverity, reason: 'caller'\|'timeout' }` |
- Planned consumers: none in Release 1 (ops-web reads HTTP). Published in the same transaction as the state change.
- Covers: REQ-039, REQ-047, REQ-053, REQ-054, NFR-005

### 2.18 Scheduled jobs and workers (internal)
| Name | Type | Schedule | Purpose |
|------|------|----------|---------|
| `notifications.dispatch` | JobQueue worker | on enqueue | one provider attempt for one notification (BR-19 to BR-25) |
| `notifications.confirm_check` | JobQueue (delayed) | `runAt = sentAt + fallbackAfterMinutes` | urgent WhatsApp not delivered: add push (BR-14) |
| `notifications.alert_dispatch` | JobQueue worker | on enqueue | route one alert event to recipients (BR-43) |
| `notifications.alert_sweep` | JobRunner | `everySeconds: 30`, `catchUp: 'latest'` | reminders, timed escalation, day-close expiry (BR-45 to BR-52) |
| `notifications.cook_change_flush` | JobRunner | `everySeconds: 30`, `catchUp: 'latest'` | flush due cook change batches (BR-56 to BR-62) |
| retention sweep handlers | registered with `registerRetention` | platform daily 02:00 IST | BR-64 |

## 3. Behaviour rules
Contacts, devices, consent, PII
- BR-1: On `identity.user.created` the module upserts `contact(user_id, phone_e164, preferred_language, roles, status='active')`; replaying the event leaves one row. A phone number that is not `+91` followed by 10 digits is stored as received only if it passes `normalisePhone`; otherwise the row is created with `phone_e164 = null` and WARN `contact.invalid_phone` (no phone in the log).
- BR-2: On `identity.user.profile_updated` and `identity.user.roles_changed` the changed language and roles overwrite the row; a phone change is not supported by identity (identity OQ-56) so the phone is set from `identity.user.created` only (OQ-113).
- BR-3: On `identity.user.deactivated`: `contact.status = 'deactivated'`, `phone_e164 = null`, all devices revoked (reason `user_deactivated`), `queued` notifications to the user become `suppressed` with `failure_reason = 'recipient_deactivated'`, WhatsApp consent is marked opted out (via `system`) and history is kept. A later `identity.user.created`/`updated` for the same user reactivates the contact but never restores consent.
- BR-4: The module imports nothing from identity (only `@dabba/contracts`), performs no call to any other business module, and never stores the provider's recipient phone (`wa_id`) from webhooks.
- BR-5: No log line, audit `before/after`, event payload, error body or ops-facing response contains a phone number, FCM token, or customer name/address/allergen (automated test feeds known values through each path, platform BR-52).
- BR-6: Registering the same token twice for one user returns the same `deviceId` (200) and updates `last_seen_at`; the 6th distinct active token for a user revokes the least recently seen one.
- BR-7: WhatsApp opt-in is stored with `source`, `consentTextVersion`, timestamp and request id; opt-out is the same endpoint with `optedIn:false`, or an inbound message whose trimmed, case-insensitive text equals a keyword in `notifications.whatsapp.optOutKeywords` (default `["STOP","UNSUBSCRIBE"]`), which records `via='keyword'`.
- BR-8: Consent is re-checked at every WhatsApp attempt; an opt-out between enqueue and send prevents the send (attempt `failed`, permanent, reason `no_consent`) and the next channel is tried.

Channel selection and fallback
- BR-9: Default channel order is `['whatsapp','push']` (`notifications.channelOrder.default`); a template may override it; `channels` on `sendMessage` replaces both, order preserved. `mode:'fallback'` (default) stops at the first channel whose attempt is accepted; `mode:'all'` attempts every eligible channel.
- BR-10: WhatsApp is eligible iff `notifications.whatsappEnabled`, the user has active consent, `contact.phone_e164` is set, a template row with `status='approved'` exists for the template in the resolved language (BR-15) and the WhatsApp circuit is not open (BR-22).
- BR-11: Push is eligible iff `notifications.pushEnabled`, the user has at least one active device and the FCM circuit is not open. A push is sent to every active device of the user; the attempt succeeds if at least one is accepted by FCM.
- BR-12: If no channel is eligible when the notification is created or when the plan is exhausted, the notification ends `suppressed` (no channel was ever eligible, reason `no_channel`) or `failed` (all attempted channels failed, reason `all_channels_failed`), and `notifications.message.failed` is published.
- BR-13: A permanent attempt failure (BR-20) or a WhatsApp webhook status `failed` for an attempt whose notification is not yet `delivered` moves delivery to the next channel in the plan with no delay. Example: opted-in cook whose WhatsApp send is rejected as "not on WhatsApp" receives the push.
- BR-14: For an urgent template (`cook_order_change`, all `ops_alert_*`), if the WhatsApp attempt is `sent` but not `delivered`/`read` after `notifications.whatsapp.fallbackAfterMinutes` (10), a push attempt is added when push is eligible and not yet attempted; the WhatsApp attempt is left as is (a late `delivered` still updates it). Non-urgent templates never time out.
- BR-15: Recipient locale = `contact.preferred_language` if it is in `i18n.supportedLocales`, else its base language if supported, else `en`. For WhatsApp the language used is the first of [locale, base language, `en`] for which the template is `approved`; push text is rendered from `@dabba/i18n` namespace `notifications` keys `notifications.<template>.title` and `.body` with the same fallback chain (a missing key falls back to `en`, never the raw key).
- BR-16: WhatsApp parameters are sent in the template's `param_order`; each value is converted to a string, CR/LF/tab replaced by a single space, runs of 4 or more spaces collapsed to 3, trimmed, truncated to 100 characters (`notifications.whatsapp.paramMaxChars`); an empty value is replaced by `-`.

Sending, retries, status
- BR-17: `sendMessage`, `raiseOpsAlert` and `notifyCookOrderChange` never wait for a provider; their added latency is database time only.
- BR-18: `sendMessage` with an unknown template throws `NTF_TEMPLATE_UNKNOWN`; with invalid params `NTF_TEMPLATE_PARAMS_INVALID`; with an unknown or deactivated recipient it returns an id for a notification created `suppressed` (reason `recipient_unknown` or `recipient_deactivated`) and publishes `notifications.message.failed`.
- BR-19: Transient failures (network error, timeout over `notifications.provider.timeoutMs` = 10,000 ms, HTTP 5xx, HTTP 429, FCM `UNAVAILABLE`/`INTERNAL`/`QUOTA_EXCEEDED`, open circuit) are retried on the same channel up to 5 attempts in total with delays 10 s, 60 s, 300 s, 900 s (urgent templates: 4 attempts, delays 5 s, 15 s, 45 s), honouring a `Retry-After` header when it is longer; after the last attempt the failure is treated as permanent for that channel (BR-13).
- BR-20: Permanent failures (no retry): WhatsApp recipient not reachable on WhatsApp, template not approved/paused/not found, parameter count or format mismatch, WhatsApp account or phone-number restriction, no consent (BR-8), FCM `UNREGISTERED` or `INVALID_ARGUMENT` on the token, any other 4xx except 429. The provider's error code is stored in `provider_error_code`.
- BR-21: A token rejected by FCM as `UNREGISTERED` is revoked immediately (reason `fcm_unregistered`).
- BR-22: Per provider, 5 consecutive transient failures open a circuit for `notifications.provider.circuitResetSeconds` (30 s); while open, attempts are not sent and count as an unavailable channel (BR-10/11) so fallback is immediate; after 30 s one probe attempt is allowed; success closes the circuit.
- BR-23: Outbound sends are throttled by a token bucket `notifications.whatsapp.maxPerSecond` (default 20) and `notifications.push.maxPerSecond` (default 100); an empty bucket delays the job by 1 s, it is not a failure and consumes no attempt.
- BR-24: Attempt status is monotonic `queued` -> `sent` -> `delivered` -> `read`; `failed` can replace `queued`/`sent` only. A `failed` webhook after `delivered` is ignored (INFO log). Notification status derives: `queued` (no attempt sent), `sent` (any attempt sent), `delivered` (WhatsApp delivered or read), `failed`, `suppressed`. Push never goes beyond `sent` (FCM gives no delivery receipt; client receipts are not tracked).
- BR-25: For non-urgent templates, more than `notifications.rateLimit.perRecipientPerHour` (20) notifications created for one recipient in a rolling hour are created `suppressed` with reason `rate_limited` (event published). Urgent templates are exempt.

WhatsApp webhook
- BR-26: A POST whose `X-Hub-Signature-256` is missing or does not equal `sha256=` plus HMAC-SHA256 of the raw body with the app secret (constant-time comparison) returns 401 `NTF_WEBHOOK_SIGNATURE_INVALID` and changes nothing.
- BR-27: A GET with `hub.mode=subscribe` and `hub.verify_token` equal to the stored verify token returns 200 with `hub.challenge` as `text/plain`; any other combination returns 403.
- BR-28: Each status is stored once per `(provider_message_id, status, provider_ts)`; delivering the same webhook twice, or `delivered` before `sent`, yields the same final attempt state and exactly one fallback dispatch at most.
- BR-29: A status for an unknown `provider_message_id` is acknowledged with 200 and logged at INFO.
- BR-30: Inbound messages other than an opt-out keyword (BR-7) are ignored; the module never replies to them.
- BR-31: A template status update (`APPROVED`, `REJECTED`, `PAUSED`, reinstated) sets `template.status` for the named template and language and is audited with actor `webhook`; an unknown template name is ignored with WARN.
- BR-32: If applying a webhook payload fails for any reason other than a bad signature (for example the database is unavailable), the endpoint returns 500 `PLT_INTERNAL` and persists nothing from that request, so the provider retries; a payload that parses but contains nothing the module uses returns 200.

Ops alerts: raise, dedupe, severity
- BR-33: `raiseOpsAlert` with a new `dedupeKey` creates an alert with status `open`, `occurrence_count = 1`, `raised_at = last_raised_at = now`, publishes `notifications.alert.raised`, enqueues an `initial` dispatch and returns its `alertId`; the alert is visible to `GET /notifications/ops/alerts` once the caller's transaction commits.
- BR-34: While an alert with the same `dedupeKey` is `open` or `acknowledged`, a further call returns the same `alertId`, increments `occurrence_count`, sets `last_raised_at`, merges `params` (new values replace old) and creates no new alert and no new message, unless BR-35 applies. Concurrent calls with one key create exactly one alert (unique partial index on `dedupe_key`).
- BR-35: Severity only ratchets up (`info` < `warning` < `critical`). A re-raise with a higher severity updates severity, publishes `notifications.alert.escalated (reason 'caller')`, sets `escalated_at`, enqueues a `severity_upgrade` dispatch, and, if the new severity is `critical`, starts the reminder schedule (BR-45). It does not change `status` (an acknowledged alert stays acknowledged). A re-raise with equal or lower severity changes nothing but counters and params.
- BR-36: After an alert is `resolved`, a call with the same `dedupeKey` within `notifications.alerts.suppressAfterResolveSeconds` (300) of the resolution returns the resolved alert's id and changes nothing; later calls create a new alert (new `alertId`).
- BR-37: Alert state change, audit entry and event are written in one transaction; `notifications.alert.raised|acknowledged|escalated|resolved` are published exactly once per transition.
- BR-38: `raiseOpsAlert` never fails or drops an alert because `params` lack the keys in 4.4 or `subjectRef.kind` is unusual for the type: the alert is stored as given, WhatsApp parameters that are missing become `-` (BR-16) and WARN `alert.params_incomplete` is logged with the type and missing key names.

Ops alerts: lifecycle
- BR-39: Allowed transitions: `open` -> `acknowledged`, `open` -> `resolved`, `acknowledged` -> `resolved`; `resolved` is terminal (no reopen). Acknowledge stores `acknowledged_by` (ops `userId`) and `acknowledged_at`; resolve stores `resolved_at` and either `resolved_by_user` (ops `userId`) or `resolved_by_system` (`event`, `caller` or `sweep`) plus `resolution_reason`.
- BR-40: Two ops users acknowledging at the same time: one conditional update wins, both receive 200 with the winner's `acknowledgedBy`; acknowledging a `resolved` alert returns 409 `NTF_ALERT_ALREADY_RESOLVED`; resolving a `resolved` alert returns 200 unchanged.
- BR-41: `resolution_reason` is one of `manual`, `substituted`, `picked_up`, `delivered`, `delivery_failed`, `meal_cancelled`, `caller_resolved`, `expired`.
- BR-42: Per-type policy values (4.4) are read from `notifications.alerts.policy.<type>` at the time of each sweep, so a config change applies to alerts already open.

Ops alerts: routing
- BR-43: The inbox (HTTP) shows every alert to every user with role `ops`. WhatsApp recipients of a dispatch are the contacts with role `ops` and status `active`, active WhatsApp consent, a phone, `whatsapp` preference true (default `notifications.ops.whatsappAlertsDefault` = true) and `minSeverity` <= the alert severity (default `notifications.ops.defaultMinSeverity` = `critical`); kind `escalation` ignores `minSeverity`. Each recipient gets one `sendMessage` with template `ops_alert_<type>` and idempotency key `alert:{alertId}:{userId}:{kind}:{seq}` (so a retried dispatch job cannot message twice). Push is not attempted for ops alerts unless the ops user has a registered device (none expected, OQ-112); with no WhatsApp consent the recipient is skipped silently.
- BR-44: Dispatch jobs are enqueued in the transaction that creates/changes the alert; the first WhatsApp send of a critical alert is handed to the provider within 30 s of `raiseOpsAlert` for 95% of alerts and within 60 s for 99% (excluding provider outage), measured by `dabba_notifications_alert_dispatch_seconds`.
- BR-45: Reminders (critical alerts only): while `status='open'` and `reminder_count < maxReminders`, at `next_reminder_at` a `reminder` dispatch (same recipients and rules as the initial dispatch) is enqueued, `reminder_count + 1`, `next_reminder_at = now + reminderMinutes`. Proposed default: `reminderMinutes` 10, `maxReminders` 3. The first `next_reminder_at` is `raised_at + reminderMinutes` (or the severity-upgrade time + `reminderMinutes`).
- BR-46: When `reminder_count = maxReminders` and the alert is still `open` one `reminderMinutes` after the last reminder, one `escalation` dispatch is sent (all ops users with WhatsApp consent and preference true, ignoring `minSeverity`), `escalated_at` is set, and no further reminders are sent. A further stage (call, on-call person) is not built (OQ-112).
- BR-47: A `warning` alert still `open` after `escalateAfterMinutes` (Proposed default 15) from `raised_at` is upgraded to `critical` by the sweep (event `notifications.alert.escalated`, reason `timeout`, `severity_upgrade` dispatch, reminder schedule starts). `escalateAfterMinutes: null` disables it. An `acknowledged` alert is never upgraded.
- BR-48: Acknowledging an alert stops reminders and escalation; resolving stops everything.
- BR-49: Flood cap: per recipient, WhatsApp alert messages with alert severity below `critical` (and any reminder) are limited to `notifications.ops.whatsappMaxPer10Min` (10) in a rolling 10 minutes; beyond that the individual message is not created, and one `ops_alert_digest` (params `totalOpen`, `criticalOpen`) is sent per recipient per 10 minutes. The first dispatch of a `critical` alert is never capped. The inbox is unaffected.

Ops alerts: closing
- BR-50: Event-driven auto-resolve matches alerts with `subject_kind='meal'` and `subject_id = payload.mealId`: `orders.meal.substituted` resolves `no_substitute` (reason `substituted`); `delivery.meal.picked_up` resolves `pickup_late` (`picked_up`); `delivery.meal.delivered` resolves `pickup_late` and `delivery_late` (`delivered`); `delivery.meal.failed` resolves `delivery_late` (`delivery_failed`); `orders.meal.cancelled` resolves every open or acknowledged meal-subject alert for that meal (`meal_cancelled`). Alerts of other subject kinds are closed by `resolveOpsAlert`, ops, or BR-52.
- BR-51: `resolveOpsAlert({dedupeKey})` resolves the open or acknowledged alert with that key (reason `caller_resolved`), returns `null` if none; it never reopens.
- BR-52: Day-close expiry: an alert not yet resolved is resolved by the sweep with reason `expired` once `now >= max(atLocalTime(businessDate, dayCloseLocalTime), raised_at + minLifetimeMinutes)`; Proposed defaults `dayCloseLocalTime` `"18:00"`, `minLifetimeMinutes` 30. Each alert expiring without ever being acknowledged increments `dabba_notifications_alerts_expired_unacked_total` and logs WARN `alert.expired_unacked`.
- BR-53: `GET /notifications/ops/alerts` without filters returns open and acknowledged alerts, newest `raisedAt` first; `summary.open.critical` equals the number of open critical alerts at the time of the call.
- BR-54: Acknowledge, resolve, preference change, consent change and template status change each write an `AuditLog` entry in the same transaction (action names in 2.7, 2.10 to 2.14); system resolutions write one with actor `system`/`job`/`webhook` as applicable.
- BR-55: The module returns structured data (`type`, `params`) for alerts; it never returns display text. ops-web renders it from `@dabba/i18n` keys `ops.alert.<type>.title|body` in the user's locale.

Cook order-change notices (REQ-029)
- BR-56: `notifyCookOrderChange` inserts a `cook_change_item` with `flush_after = now` when `change` is in `notifications.cookChange.immediateChanges` (default `["substitution_in","substitution_out"]`); otherwise `flush_after = now + notifications.cookChange.batchWindowMinutes` (Proposed default 10; `0` = immediate for all). If `notifications.cookChange.holdUntilLocalTime` is set (default null, e.g. `"20:00"`) and `now < atLocalTime(BusinessCalendar.previousWorkingDay(businessDate), holdUntilLocalTime)` then `flush_after = max(that value, now + window)`.
- BR-57: `cook_change_flush` runs every 30 s: for each `(cook_id, business_date)` with pending items, if `min(flush_after) <= now` then ALL pending items of that group are flushed into one `sendMessage` call and marked with the notification id, in one transaction. A group never produces two messages in the same run.
- BR-58: Message `cook_order_change` params: `businessDate` (display string in the cook's locale, e.g. `Fri 18 Dec`), `netChange` = sum of `mealCountDelta` with explicit sign (`+2`, `-3`, `0`), `skips` = max(0, -sum of deltas of `skip` items), `pauses` = same for `pause`, `redirects` = count of `redirect` items, `subsIn` = max(0, sum of deltas of `substitution_in`), `subsOut` = max(0, -sum of deltas of `substitution_out`). Example: two skips (-1 each) and one substitution_in (+1) -> `netChange "-1"`, `skips 2`, `subsIn 1`.
- BR-59: Duplicate calls (same `(cookId, key)`, BR in 2.3) insert nothing and do not change `flush_after`.
- BR-60: Cook change `params` and alert `params` must not contain customer name, address, phone or allergens; the module stores only what the caller passes and the cook message uses only the counts above. Extra keys are stored, never sent.
- BR-61: A change arriving after its group was flushed starts a new group batch and a new message (the second message is a separate `cook_order_change` for the same date; the template text says "update").
- BR-62: The message is `urgent` (BR-14 applies, retries use the urgent schedule). A cook with no eligible channel yields `notifications.message.failed` (OQ-118).
- BR-63: Changes for a `businessDate` earlier than today (IST) are accepted and sent immediately, with `flush_after = now`.

Privacy, retention, switches
- BR-64: Retention (Proposed, registered via `registerRetention`, OQ-41 platform): `notification.params` nulled 90 days after `created_at`; `notification` and `notification_attempt` rows deleted 1 year after `created_at`; `whatsapp_status_event` deleted after 90 days; flushed `cook_change_item` deleted after 30 days; `ops_alert` deleted 1 year after `resolved_at`; revoked `device` rows deleted after 30 days; `whatsapp_consent_event` kept 3 years after the user's last event (legal, OQ-119).
- BR-65: `notifications.whatsappEnabled=false` makes WhatsApp ineligible within `config.refreshSeconds` (30 s) and all channel plans fall back to push; `notifications.pushEnabled=false` likewise; both false: notifications are `suppressed` (reason `no_channel`) while ops alerts remain visible in the inbox.
- BR-66: Data subject handlers: `erase(userId)` nulls `contact.phone_e164`, deletes devices, anonymises `notification.params` of that user, keeps `whatsapp_consent_event` and reports it under `retained` (reason `proof_of_consent`); `export(userId)` returns contact language and roles, devices (platform, appVersion, dates), consent history and the user's notifications (template, status, timestamps) without the phone.

## 4. Data contracts

### 4.1 Persisted data
See design.md section 4 for tables, keys and retention. Constraints: `ops_alert` unique partial index `(dedupe_key) WHERE status IN ('open','acknowledged')`; `notification.idempotency_key` unique when not null; `notification_attempt.provider_message_id` unique when not null; `contact.phone_e164` unique when not null; `device.fcm_token` unique; `cook_change_item (cook_id, idempotency_key)` unique when key not null. Money columns: none. All timestamps `timestamptz`.

### 4.2 OpsAlert (HTTP response)
```ts
interface OpsAlert {
  alertId: Id<'alr'>;                                   // required
  type: 'cook_unable'|'no_substitute'|'pickup_late'|'delivery_late'|'rider_offline'|'mark_unsynced';
  severity: 'info'|'warning'|'critical';
  status: 'open'|'acknowledged'|'resolved';
  subjectRef: { kind: 'cook'|'meal'|'rider'|'mark'; id: string };
  businessDate: BusinessDate;
  params: Record<string, string | number>;
  raisedAt: Instant; lastRaisedAt: Instant; occurrenceCount: number;
  acknowledgedAt?: Instant; acknowledgedBy?: Id<'usr'>;
  resolvedAt?: Instant;
  resolvedBy?: { type: 'user'; userId: Id<'usr'> } | { type: 'system'; source: 'event'|'caller'|'sweep' };
  resolutionReason?: 'manual'|'substituted'|'picked_up'|'delivered'|'delivery_failed'|'meal_cancelled'|'caller_resolved'|'expired';
  resolutionNote?: string;
  escalatedAt?: Instant; reminderCount: number;
}
```
`dedupeKey` is not returned (internal). Unknown fields may be added later; clients ignore unknown values.

### 4.3 MessageStatus (HTTP response)
```ts
interface MessageStatus {
  notificationId: Id<'ntf'>; recipientUserId: Id<'usr'>; template: string;
  status: 'queued'|'sent'|'delivered'|'failed'|'suppressed';
  failureReason?: 'recipient_unknown'|'recipient_deactivated'|'no_channel'|'all_channels_failed'|'rate_limited';
  alertId?: Id<'alr'>; createdAt: Instant; completedAt?: Instant;
  attempts: { attemptNo: number; channel: 'push'|'whatsapp'; status: 'queued'|'sent'|'delivered'|'read'|'failed';
              errorClass?: 'transient'|'permanent'; providerErrorCode?: string; at: Instant }[];
}
```

### 4.4 Ops alert catalogue (the six types)
Callers own the trigger and thresholds; notifications owns routing. Severity and dedupe key shapes are Proposed defaults for callers (config-like, to confirm with orders/delivery); notifications treats `dedupeKey` as an opaque string. Policy = `notifications.alerts.policy.<type>` = `{ reminderMinutes, maxReminders, escalateAfterMinutes }`.

| Type | REQ | Trigger owner / caller | Recommended severity | Dedupe key (recommended) | Subject | Required params for the WhatsApp text | Reminder (critical) | Timed escalation | Auto-resolve |
|------|-----|------------------------|----------------------|--------------------------|---------|---------------------------------------|---------------------|------------------|--------------|
| `cook_unable` | REQ-039 | orders, when a cook (or ops for a cook) reports unavailable | `critical` | `cook_unable:{cookId}:{businessDate}` | `cook` / cookId | `cookName`, `affectedMeals` | every 10 min, max 3, then escalation | none (already critical) | no event; ops resolve, or orders calls `resolveOpsAlert` when all affected meals are handled; day-close expiry |
| `no_substitute` | REQ-047 | orders, when no substitute is found for a meal | `critical` | `no_substitute:{mealId}` | `meal` / mealId | `cookName`, `mealRef` | every 10 min, max 3, then escalation | none | `orders.meal.substituted` (reason `substituted`), `orders.meal.cancelled`; day-close |
| `pickup_late` | REQ-053 | delivery, when a kitchen pickup is late by `delivery.pickupLateMinutes` (OQ-17) | `warning`; delivery re-raises `critical` when 12:30 can no longer be met | `pickup_late:{cookId}:{businessDate}` (one per kitchen) | `cook` (or `meal`) | `cookName`, `lateMinutes` | every 10 min, max 3 once critical | after 15 min unacknowledged | `resolveOpsAlert` by delivery when the pickup is done; if the subject is a meal: `delivery.meal.picked_up`/`delivered`; day-close |
| `delivery_late` | REQ-053 | delivery, when a drop is running late against 12:30 pm | `warning`; `critical` after 12:30 | `delivery_late:{mealId}` | `meal` / mealId | `lateMinutes`, `mealRef` | every 10 min, max 3 once critical | after 15 min unacknowledged | `delivery.meal.delivered`, `delivery.meal.failed`, `orders.meal.cancelled`; day-close |
| `rider_offline` | REQ-054 | delivery, when a rider is offline beyond `delivery.offlineAlertMinutes` (OQ-16) | `warning` | `rider_offline:{riderId}:{businessDate}` | `rider` / riderId | `riderName`, `offlineMinutes` | every 10 min, max 3 once critical | after 15 min unacknowledged | `resolveOpsAlert` by delivery on the rider's next sync (CONTRACT-CHANGE, OQ-117); day-close |
| `mark_unsynced` | REQ-054 | delivery, when a mark stays unsynced beyond the same threshold | `warning` | `mark_unsynced:{markId}` | `mark` / markId | `riderName`, `unsyncedMinutes` | every 10 min, max 3 once critical | after 15 min unacknowledged | `resolveOpsAlert` by delivery when the mark is recorded; day-close |

`mealRef` = last 6 characters of the meal id (never customer data). Where the caller omits `cookName` or `riderName` the text shows `-` (BR-38). The alert's structured data is what ops-web shows (BR-55).

### 4.5 Template catalogue
Logical template name = WhatsApp template name (lowercase snake). `urgent` governs BR-14, BR-19, BR-25. Languages: `en` always; the local language only once `i18n.localLocale` is set (OQ-19, OQ-116); each language is submitted and approved separately. Channel order `whatsapp, push` unless stated. Parameters are positional for WhatsApp (`param_order`), named for push. WhatsApp category is the provider's category (utility) and is proposed, to verify. Text is illustrative, final wording is approved with the provider.

| Template | Purpose | Parameters (in order) | Languages | Channels | Urgent | REQ |
|----------|---------|-----------------------|-----------|----------|--------|-----|
| `cook_order_change` | Tell a cook the net effect of skips, pauses, redirects and substitutions on a day's meals | 1 `businessDate`, 2 `netChange`, 3 `skips`, 4 `pauses`, 5 `redirects`, 6 `subsIn`, 7 `subsOut` | en (+ local) | whatsapp, push | yes | REQ-029 |
| `ops_alert_cook_unable` | Ops: a cook cannot cook | 1 `cookName`, 2 `affectedMeals`, 3 `businessDate` | en (+ local if ops languages, OQ-116) | whatsapp | yes | REQ-039 |
| `ops_alert_no_substitute` | Ops: no substitute found for a meal | 1 `cookName`, 2 `mealRef`, 3 `businessDate` | en | whatsapp | yes | REQ-047 |
| `ops_alert_pickup_late` | Ops: kitchen pickup late | 1 `cookName`, 2 `lateMinutes`, 3 `businessDate` | en | whatsapp | yes | REQ-053 |
| `ops_alert_delivery_late` | Ops: delivery running late against 12:30 | 1 `lateMinutes`, 2 `mealRef`, 3 `businessDate` | en | whatsapp | yes | REQ-053 |
| `ops_alert_rider_offline` | Ops: rider offline too long | 1 `riderName`, 2 `offlineMinutes` | en | whatsapp | yes | REQ-054 |
| `ops_alert_mark_unsynced` | Ops: a delivery mark is still unsynced | 1 `riderName`, 2 `unsyncedMinutes` | en | whatsapp | yes | REQ-054 |
| `ops_alert_digest` | Ops: summary when the flood cap is reached (BR-49) | 1 `totalOpen`, 2 `criticalOpen` | en | whatsapp | yes | REQ-039, REQ-047, REQ-053, REQ-054 |
| `otp_login` (reserved, NOT built by this module until OQ-115 is closed) | Login one-time code (platform PD-05); identity would call `sendMessage` | 1 `code` | en | whatsapp (authentication category) | yes | none in this module; PD-05 |

Push renders only `cook_order_change` for cooks (same params, i18n keys `notifications.cook_order_change.title|body`); `ops_alert_*` have no push text because ops users have no devices (a push text is added only if OQ-112 decides on ops push). No customer-facing templates are defined: no requirement in this module's scope asks for them (OQ-115).

`TemplateStatus` (HTTP): `{ name, language, category, status, providerTemplateId?, paramOrder: string[], statusUpdatedAt?, updatedBy? }`.
Template approval lead time is a launch dependency (T-notifications-030 to 033, risk in design.md section 8); until a template is `approved` for a language, that language is ineligible on WhatsApp (BR-10).

### 4.6 WhatsApp webhook adapter shape (assumes Meta WhatsApp Cloud API; OQ-110)
```jsonc
{ "entry": [ { "changes": [ { "field": "messages", "value": {
    "statuses": [ { "id": "<wamid>", "status": "sent|delivered|read|failed", "timestamp": "1766000000",
                    "errors": [ { "code": 131026, "title": "..." } ] } ],
    "messages": [ { "from": "<wa_id, never stored>", "text": { "body": "STOP" } } ] } },
  { "field": "message_template_status_update", "value": {
    "event": "APPROVED|REJECTED|PAUSED|...", "message_template_name": "cook_order_change", "message_template_language": "en" } } ] } ] }
```
Field names are provider details to verify; they sit behind the `ChannelProvider` adapter so a BSP changes only the adapter.

### 4.7 Error codes (`defineErrors('NTF', ...)`)
| Code | HTTP | Retryable | When |
|------|------|-----------|------|
| `NTF_TEMPLATE_UNKNOWN` | 422 | no | `sendMessage` with a template not in 4.5 |
| `NTF_TEMPLATE_PARAMS_INVALID` | 422 | no | params missing, extra or wrong type |
| `NTF_ALERT_NOT_FOUND` | 404 | no | unknown alert id |
| `NTF_ALERT_ALREADY_RESOLVED` | 409 | no | acknowledge on a resolved alert |
| `NTF_DEVICE_NOT_FOUND` | 404 | no | unknown device or another user's device |
| `NTF_CONTACT_UNKNOWN` | 409 | yes | opt-in before the identity event was consumed |
| `NTF_TEMPLATE_NOT_FOUND` | 404 | no | template name or language not in the catalogue |
| `NTF_WEBHOOK_SIGNATURE_INVALID` | 401 | no | bad webhook signature |
| `NTF_WEBHOOK_VERIFY_FAILED` | 403 | no | bad verify token |
Client i18n keys `errors.NTF_*` are added to `@dabba/i18n`.

## 5. Dependencies
| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|
| platform | `UnitOfWork`, `EventBus` (publish and `@OnEvent`), `JobRunner`, `JobQueue`, `AuditLog`, `ConfigService`, `SecretsProvider`, `Clock`, `BusinessCalendar.previousWorkingDay`, i18n, PII registry (`registerPersonalData`, `registerRetention`), error envelope, pagination, `@Idempotent()`, `@Roles` (per platform spec) | Platform failures follow platform spec section 5; a DB outage makes service functions throw `PLT_UNAVAILABLE` in the caller's transaction (callers already have a failing transaction) |
| identity (events only) | `identity.user.created`, `identity.user.deactivated` (catalogue), `identity.user.profile_updated`, `identity.user.roles_changed` | Events are at-least-once and may be late: `NTF_CONTACT_UNKNOWN` (retryable) for opt-in; `sendMessage` creates a `suppressed` notification for an unknown recipient |
| orders, delivery (callers and event producers) | called by them: `raiseOpsAlert`, `resolveOpsAlert`, `notifyCookOrderChange`, `sendMessage`; events listed in 2.16 | Notifications never calls them; payload assumptions are CONTRACT-CHANGE items (OQ-113, OQ-117); day-close expiry is the backstop |
| FCM (HTTP v1) | adapter `ChannelProvider` using service-account secret `fcm/service-account` | Retry/circuit per BR-19 to BR-22; invalid tokens revoked; failure never reaches callers |
| WhatsApp Business API (Cloud API assumed) | adapter using secrets `whatsapp/access-token`, `whatsapp/app-secret`, `whatsapp/verify-token`; non-secret config for phone-number id and API version | Same; template approval and business verification are external prerequisites (BR-10) |
| AWS Secrets Manager | `SecretsProvider.get` | Start fails if a required secret is unreadable in staging/production when the channel is enabled; otherwise the channel is treated as unavailable and WARN logged |

## 6. Non-functional targets
All values are "Proposed target (to confirm with Aniruddha/Rahul)", sized for 15 cooks, 2,000 subscribers, about 3 ops users at launch (PT-01); 50 cooks later is a 3 to 4 times larger alert and cook-message volume.

| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-005 (timeliness) | Alert visible in the ops inbox at the moment the caller's transaction commits (no async hop); `raiseOpsAlert` adds <= 100 ms p95 server time; first WhatsApp send of a critical alert handed to the provider <= 30 s p95, <= 60 s p99 after raise (BR-44); reminders fire within 60 s of `next_reminder_at` (sweep period 30 s); 0 committed alerts without a dispatch job; warning alerts escalated to critical at 15 min +/- 60 s; urgent cook notice handed to the provider <= `batchWindowMinutes` + 60 s after the first change in the batch (substitutions <= 30 s) | Time-travel tests with `FakeClock`; metrics `dabba_notifications_alert_dispatch_seconds`, `dabba_notifications_cook_notice_delay_seconds`; staging smoke with WhatsApp test number |
| NFR-005 (resilience) | A provider outage causes 0 failed caller transactions and 0 lost alerts (inbox is authoritative); fallback to push within one retry cycle of a permanent WhatsApp failure | Fault-injection integration tests |
| NFR-001 (supports) | Handles a burst of 50 alerts within 60 s and 500 messages per day at launch; throughput bounded by the provider throttle (WhatsApp 20/s, push 100/s) not the DB; webhook handler p95 <= 200 ms, p99 <= 1 s; `GET /notifications/ops/alerts` p95 <= 150 ms with 10,000 alert rows | Load test (T-notifications-039) |
| NFR-006 (supports) | 0 phone numbers, tokens, customer names, addresses or allergens in logs, events, audit, errors, ops responses (BR-5, BR-60); webhook rejects 100% of unsigned requests | Automated PII test, security tests |
| NFR-009 (supports) | Metrics: `dabba_notifications_sent_total{channel,template,status}`, `dabba_notifications_alerts_open{severity}`, `dabba_notifications_alert_oldest_unacked_seconds`, `dabba_notifications_alerts_expired_unacked_total`, `dabba_notifications_provider_errors_total{channel,class}`, `dabba_notifications_fallback_total{from,to}`, `dabba_notifications_circuit_open{provider}`, `dabba_notifications_webhook_total{result}`, `dabba_notifications_alert_dispatch_seconds`, `dabba_notifications_cook_notice_delay_seconds`. Alarms (engineers): delivery failure ratio > 20% over 5 min, circuit open > 5 min, critical alert unacknowledged > 30 min with no WhatsApp recipient available, any dead letter in this module's consumers | Dashboards, alarm tests |

## 7. Configuration
All keys defined with `defineConfig`, owner `notifications`. R = runtime editable (ops, audited). Defaults are Proposed, to confirm.

| Name | Purpose | Default |
|------|---------|---------|
| `notifications.whatsappEnabled` (R) | Channel kill switch (platform list) | `true` |
| `notifications.pushEnabled` (R) | Channel kill switch (platform list) | `true` |
| `notifications.channelOrder.default` | Default channel order | `["whatsapp","push"]` |
| `notifications.whatsapp.fallbackAfterMinutes` | Urgent WhatsApp not delivered after this: add push (BR-14) | `10` |
| `notifications.whatsapp.maxPerSecond` / `notifications.push.maxPerSecond` | Outbound throttle (BR-23) | `20` / `100` |
| `notifications.whatsapp.optOutKeywords` | Inbound opt-out keywords (BR-7) | `["STOP","UNSUBSCRIBE"]` |
| `notifications.whatsapp.paramMaxChars` | WhatsApp parameter length (BR-16) | `100` |
| `notifications.whatsapp.phoneNumberId`, `notifications.whatsapp.apiVersion` | Provider identifiers (not secrets); required in staging/production when WhatsApp enabled | unset |
| `notifications.provider.timeoutMs` | Provider call timeout | `10000` |
| `notifications.provider.circuitFailures` / `notifications.provider.circuitResetSeconds` | Circuit breaker (BR-22) | `5` / `30` |
| `notifications.retry.backoffSeconds` / `notifications.retry.maxAttempts` | Normal retry schedule (BR-19) | `[10,60,300,900]` / `5` |
| `notifications.retry.urgentBackoffSeconds` / `notifications.retry.urgentMaxAttempts` | Urgent schedule | `[5,15,45]` / `4` |
| `notifications.rateLimit.perRecipientPerHour` | Non-urgent cap per recipient (BR-25) | `20` |
| `notifications.devices.maxPerUser` | Active tokens per user | `5` |
| `notifications.ops.whatsappAlertsDefault` (R) | Default WhatsApp preference of an ops user | `true` |
| `notifications.ops.defaultMinSeverity` (R) | Default minimum severity for ops WhatsApp | `"critical"` |
| `notifications.ops.whatsappMaxPer10Min` (R) | Flood cap before digest (BR-49) | `10` |
| `notifications.alerts.policy.cook_unable` (R) | `{reminderMinutes, maxReminders, escalateAfterMinutes}` | `{10,3,null}` |
| `notifications.alerts.policy.no_substitute` (R) | same | `{10,3,null}` |
| `notifications.alerts.policy.pickup_late` (R) | same | `{10,3,15}` |
| `notifications.alerts.policy.delivery_late` (R) | same | `{10,3,15}` |
| `notifications.alerts.policy.rider_offline` (R) | same | `{10,3,15}` |
| `notifications.alerts.policy.mark_unsynced` (R) | same | `{10,3,15}` |
| `notifications.alerts.suppressAfterResolveSeconds` | Re-raise guard after resolve (BR-36) | `300` |
| `notifications.alerts.dayCloseLocalTime` (R) | Local time after which open alerts expire (BR-52) | `"18:00"` |
| `notifications.alerts.minLifetimeMinutes` | Minimum alert life before expiry | `30` |
| `notifications.cookChange.batchWindowMinutes` (R) | Batching window for cook notices (BR-56); `0` = immediate | `10` |
| `notifications.cookChange.immediateChanges` (R) | Change types sent without waiting | `["substitution_in","substitution_out"]` |
| `notifications.cookChange.holdUntilLocalTime` (R) | Optional evening-before digest time (BR-56); `null` = off | `null` |
| `notifications.retention.notificationParamsDays`, `...notificationDays`, `...statusEventDays`, `...cookChangeItemDays`, `...alertDays`, `...revokedDeviceDays`, `...consentEventYears` | Retention (BR-64) | `90`, `365`, `90`, `30`, `365`, `30`, `3` |
Secrets (not config): `whatsapp/access-token`, `whatsapp/app-secret`, `whatsapp/verify-token`, `fcm/service-account`.

## 8. Out of scope
- Deciding lateness, offline or unsynced thresholds, cook-unable detection, substitution (delivery, orders; OQ-16, OQ-17).
- ops-web screens, sounds, desktop notifications; web push for ops-web (OQ-112).
- WhatsApp group coordination, two-way chat, replies handling beyond opt-out keywords; SMS; email.
- Customer-facing messages (skip/pause confirmations, credits, payment, trial reminders) and quiet hours: no requirement in this module's scope (OQ-114, OQ-115). `sendMessage` is the transport if they are added.
- OTP content and policy (identity, PD-05); marketing messages.
- Client-side push display, deep-link handling (apps).
- Phone-call or SMS escalation beyond `escalation` WhatsApp dispatch.

## 9. Open questions
Numbers OQ-110 to OQ-119 are this module's range. Existing questions relied on: OQ-06 (is the customer told of a substitution), OQ-16 and OQ-17 (thresholds, ops user count), OQ-19 (local language), OQ-23 (data protection), OQ-28 (WhatsApp for notifications), OQ-31 (cook notifications are Release 1, resolved in plan.md).

| # | Question | Owner | Needed by |
|---|----------|-------|-----------|
| OQ-110 (notifications) | WhatsApp provider and account: Meta Cloud API directly or a Business Solution Provider; who owns the Meta business verification and the sender number; template approval lead time and category (utility vs authentication) and per-message cost (no figures in the sources; NFR-010 / OQ-02); the webhook shape in 4.6 and the throttle default are assumptions | Aniruddha, Rahul | Before M1 (lead time starts) |
| OQ-111 (notifications) | Cook order-change timing (REQ-029 "timing TBD"): proposed default is batching 10 min with immediate substitutions; alternatives are immediate for everything or an evening-before digest (`holdUntilLocalTime`, e.g. 20:00). When do cooks shop (before the 06:30 cut-off, K3)? Does a skip made after the cook already shopped still need a message? Are reversals (customer cancels a skip) expected as a positive delta? | Rahul, cooks, Aniruddha | Before M3 |
| OQ-112 (notifications) | Ops routing: how many ops users receive WhatsApp (OQ-17: Rahul + two others, more?), shared on-call phone that is not a user account, after-hours cover, whether ops-web needs browser/web push, and the escalation step after the last reminder (nothing is built beyond one all-ops WhatsApp) | Rahul | Before M3 |
| OQ-113 (notifications) | CONTRACT-CHANGE: `identity.user.created` must carry `phoneE164` (marked `pii: true` per platform 2.13, needs platform review), `roles`, `preferredLanguage`; use identity's existing `identity.user.profile_updated` and `identity.user.roles_changed` (identity spec) instead of a new `identity.user.updated`; `identity.user.deactivated` carries `userId`. Without them the contact table cannot be built (rule: notifications does not call identity) | identity, platform, coordinator | Before M1 |
| OQ-114 (notifications) | Quiet hours / do-not-disturb for non-urgent messages: no requirement exists, so none is built; ops alerts and cook order changes are urgent by definition. Needed only if customer-facing messages (OQ-115) are added | Aniruddha | Before any customer message is added |
| OQ-115 (notifications) | Which customer-facing messages are wanted (substitution notice per OQ-06, credit issued, payment failure, trial ending)? Each needs a REQ and a template. CONTRACT-CHANGE: identity sending OTP through `sendMessage` (`otp_login`, PD-05) is not in the catalogue: identity depends on platform only, notifications on platform only, so identity -> notifications is allowed by direction but must be agreed | Aniruddha, identity | Before M2 |
| OQ-116 (notifications) | Languages (OQ-19): local language for cook notices and ops messages, languages for customer/ops; each template-language pair is a separate approval. CONTRACT-CHANGE: add namespace `notifications` to `@dabba/i18n` (platform 2.21 lists namespaces common, errors, customer, cook, rider, ops) | Aniruddha, platform | Before M3 |
| OQ-117 (notifications) | CONTRACT-CHANGE for alert closing: (a) delivery calls `resolveOpsAlert` (added function) for `rider_offline`, `mark_unsynced`, `pickup_late`; (b) payloads of `delivery.meal.picked_up|delivered|failed` and `orders.meal.cancelled` include `mealId`; (c) confirm proposed severities, dedupe keys (4.4) and timings: reminder 10 min x 3, warning-to-critical 15 min, day close 18:00 | delivery, orders, Rahul | Before M4 |
| OQ-118 (notifications) | If a cook's order-change message cannot be delivered (no consent, no device, provider failure) should ops get an alert (a seventh type, not in the catalogue) or only the `notifications.message.failed` event and the ops messages list? | Rahul | Before M3 |
| OQ-119 (notifications) | Consent capture: cooks are onboarded by hand by ops (A-22): is consent captured in the cook app at first login (proposed) or on paper/verbally by ops (needs legal view)? Retention of consent history (proposed 3 years), keyword list for opt-out in the local language, whether riders receive any WhatsApp message. Legal review (OQ-23) | Aniruddha, legal | Before launch |
