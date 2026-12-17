# Spec: identity

- Module ID: MOD-identity
- Status: Draft
- Covers: REQ-014, REQ-057, NFR-006

## 1. Summary
identity provides phone-OTP sign-in, sessions (JWT access token plus rotating refresh token), the platform `TokenVerifier`, accounts with roles `customer | cook | rider | ops` (several per user allowed, proposed default), ops-led cook registration with ID document reference, kitchen check records, approval and suspension (REQ-057), rider creation by ops, user suspension/deactivation, and one account per verified phone (REQ-014). It exposes `IdentityService` functions and `identity.*` events to other modules. Personal data is minimised, registered with the platform PII registry and covered by retention rules (NFR-006). Rationale and alternatives: design.md section 6 (decision IDs D-1 to D-16 are cited below).

Conventions (platform spec): all HTTP under `/api/v1`; money none in this module; `Instant`, `Id<'xxx'>`, `E164`; error envelope and `Page<T>` per platform 2.7/2.8; `@Idempotent()` per 2.9 (header `Idempotency-Key`); PATCH/PUT on versioned resources use `ETag`/`If-Match`. ID prefixes added by this module (registry PR): `otc` OTP challenge, `kch` kitchen check, `upl` document upload ticket. "App" = `customer | cook | rider | ops`. "Effective roles" = granted roles, with `cook` counted only when the cook's `registrationStatus = 'approved'`. Proposed defaults are labelled; all are configuration (section 7).

## 2. Public interface

### 2.1 POST /auth/otp/request
- Type: HTTP, `@Public()`, `@Idempotent()` (key scope is `anon:<ip hash>` per platform)
- Purpose: start a phone sign-in by sending a one-time password.
- Inputs: body `{ phone: string, app: 'customer'|'cook'|'rider'|'ops', channel?: 'whatsapp'|'sms' }`. `phone` is normalised with `normalisePhone` (platform 2.6). `channel` default `whatsapp`.
- Outputs: `202 { challengeId: Id<'otc'>, expiresAt: Instant, resendAvailableAt: Instant, channel: 'whatsapp'|'sms' }`. `expiresAt` = creation + `identity.otpTtlSeconds`; `resendAvailableAt` = creation + `identity.otpResendCooldownSeconds`; `channel` = channel actually used (for a suppressed challenge: the requested channel).
- Errors: `PLT_VALIDATION_FAILED` 400 (`details[].code = invalid_phone` or unknown field); `IDN_OTP_RESEND_TOO_SOON` 429 (`params.retryAfterSeconds`); `IDN_OTP_RATE_LIMITED` 429 (phone or IP hourly cap; `params.retryAfterSeconds`); `IDN_OTP_LOCKED` 429 (`params.retryAfterSeconds`); `IDN_OTP_CHANNEL_UNAVAILABLE` 422 (requested channel disabled); `IDN_OTP_DELIVERY_FAILED` 503 retryable; `PLT_IDEMPOTENCY_KEY_REQUIRED` 400. All 429 carry `Retry-After`.
- Preconditions / postconditions: see BR-1 to BR-16. Postcondition (eligible): one `otp_challenge` row `sent`, earlier `sent` challenges for the phone `superseded`, code delivered via the provider port (2.21). Postcondition (suppressed, BR-9): a `suppressed` row, nothing sent, same response shape.
- Idempotency / side effects: replay with the same key returns the stored `202` with `Idempotent-Replayed: true` and sends nothing. Counters (`otp_rate_bucket`) incremented once per accepted request. External call happens outside any DB transaction (D-16).
- Covers: NFR-006, REQ-014 (verified phone is the account key); answers OQ-12 (phone verification) proposal.

### 2.2 POST /auth/otp/verify
- Type: HTTP, `@Public()`. NOT `@Idempotent()` (D-10, OQ-58 (identity)).
- Purpose: prove possession of the phone and obtain a session.
- Inputs: body `{ challengeId: Id<'otc'>, code: string (^[0-9]{6}$), deviceId: string (16-64 chars of [A-Za-z0-9_-], generated once per app install), client?: 'mobile'|'web' (default 'mobile'), appVersion?: string (<= 32, logged only) }`.
- Outputs: `200 AuthSession` (4.1). For `client:'web'` the refresh token is NOT in the body; it is set as cookie `dabba_rt` (BR-36).
- Errors: `IDN_OTP_INVALID` 401 (wrong code, unknown challenge, or suppressed challenge; `params.attemptsRemaining` when the challenge exists); `IDN_OTP_ATTEMPTS_EXCEEDED` 401 (challenge burned, including on the 5th wrong attempt); `IDN_OTP_EXPIRED` 401 (past `expiresAt`, already consumed, or superseded); `IDN_OTP_LOCKED` 429; `IDN_ACCOUNT_DEACTIVATED` 403; `IDN_ACCOUNT_SUSPENDED` 403; `IDN_NO_ACTIVE_ROLE` 403 (user active but lacks an effective role for `app`; app `customer` never fails this way); `PLT_VALIDATION_FAILED` 400.
- Preconditions / postconditions: BR-17 to BR-30. On success, in one transaction: challenge `consumed`; user created if absent (customer app only); `customer` role added if absent (customer app only); `phone_verified_at` set if null; session and first refresh token created; oldest sessions revoked above `identity.maxActiveSessionsPerUser`; events and audit per 2.20 and BR-71.
- Idempotency / side effects: second verify of a consumed challenge returns `IDN_OTP_EXPIRED`. Failure counters commit before the error is returned (BR-22).
- Covers: NFR-006, REQ-014.

### 2.3 POST /auth/refresh
- Type: HTTP, `@Public()` (the refresh token is the credential). Not `@Idempotent()` (D-10; the 10 s grace is the retry protection).
- Purpose: exchange a refresh token for a new access token and a rotated refresh token.
- Inputs: body `{ refreshToken?: string, deviceId: string }`. For web the token is read from cookie `dabba_rt` and the request must carry header `X-Requested-With: XMLHttpRequest`.
- Outputs: `200 TokenPair` (4.1); web: new refresh token only in the cookie.
- Errors: `IDN_REFRESH_INVALID` 401 (unknown, revoked session, malformed); `IDN_REFRESH_EXPIRED` 401 (token or session absolute expiry passed); `IDN_REFRESH_REUSED` 401 (reuse after grace or device mismatch; session revoked); `IDN_ACCOUNT_DEACTIVATED` / `IDN_ACCOUNT_SUSPENDED` 403; `IDN_NO_ACTIVE_ROLE` 403; `PLT_FORBIDDEN` 403 (web request without the custom header); `PLT_VALIDATION_FAILED` 400.
- Preconditions / postconditions: BR-31 to BR-40.
- Idempotency / side effects: each success consumes the presented token (sets `used_at`) and inserts a child; revocations commit before the error is returned.
- Covers: NFR-006.

### 2.4 POST /auth/logout
- Type: HTTP, `@Public()`.
- Purpose: end the current session.
- Inputs: body `{ refreshToken?: string }` (web: cookie).
- Outputs: `204` always, also for an unknown, expired or already revoked token (no information leak). Web: cookie cleared (`Max-Age=0`).
- Errors: `PLT_VALIDATION_FAILED` only for a malformed body.
- Preconditions / postconditions: if the token maps to a live session it is revoked (`logout`); access tokens of that session stop working within `identity.principalCacheSeconds` (BR-43).
- Idempotency / side effects: naturally idempotent.
- Covers: NFR-006.

### 2.5 GET /users/me
- Type: HTTP, `@AnyRole()`
- Purpose: the signed-in user's profile and effective roles.
- Inputs: none.
- Outputs: `200 UserProfile` (4.1) with `ETag: "<version>"`.
- Errors: `PLT_UNAUTHENTICATED` 401.
- Covers: NFR-006; supports all apps.

### 2.6 PATCH /users/me
- Type: HTTP, `@AnyRole()`
- Purpose: set display name and preferred language (platform `user.locale`, NFR-011).
- Inputs: body `{ displayName?: string (trimmed, 1..100, no control characters), preferredLanguage?: string }`; header `If-Match` optional (if present it must equal the current version). `preferredLanguage` must be in `i18n.supportedLocales`.
- Outputs: `200 UserProfile`.
- Errors: `PLT_VALIDATION_FAILED` 400 (empty body, unsupported locale, bad name); `PLT_PRECONDITION_FAILED` 412.
- Preconditions / postconditions: `version` incremented; publishes `identity.user.profile_updated` when a value changed. Phone cannot be changed (OQ-56).
- Idempotency / side effects: PATCH with the same values is a no-op (no event, no version bump).
- Covers: NFR-006 (data limited to need), supports NFR-011.

### 2.7 POST /ops/cooks/id-document-uploads
- Type: HTTP, `@Roles('ops')`, `@Idempotent()`
- Purpose: obtain a one-time upload ticket for a cook's ID document scan (REQ-057).
- Inputs: body `{ contentType: 'image/jpeg'|'image/png'|'image/webp'|'application/pdf', sizeBytes: int 1..10485760 }`.
- Outputs: `201 { uploadId: Id<'upl'>, url: string, expiresAt: Instant, maxBytes: number }`. `url` is a presigned PUT URL from `ObjectStorage.createUploadUrl({ purpose: 'cook_id_document', ... })`, valid `storage.presignTtlSeconds` (300); the ticket itself is valid `identity.idDocumentUploadTtlHours` (24).
- Errors: `PLT_VALIDATION_FAILED` (type or size outside the allow-list).
- Postconditions: row in `document_upload` (issued_to = caller). The object key is never returned.
- Covers: REQ-057, NFR-006.

### 2.8 POST /ops/cooks
- Type: HTTP, `@Roles('ops')`, `@Idempotent()`
- Purpose: register a cook: identity, ID document reference and (optionally) the first kitchen check (REQ-057, A-22).
- Inputs: body `RegisterCookRequest` (4.2): `{ phone, displayName (1..100), preferredLanguage? (default 'en'), kitchenAddress: KitchenAddress, idDocument: { type, uploadId }, kitchenCheck?: { checkedAt, outcome, notes? } }`.
- Outputs: `201 CookRegistration` (4.2), `ETag`. `registrationStatus = 'pending'`.
- Errors: `PLT_VALIDATION_FAILED`; `IDN_DOCUMENT_TYPE_NOT_ACCEPTED` 422 (type not in `identity.cookIdDocumentTypes`); `IDN_DOCUMENT_UPLOAD_INVALID` 422 (unknown, expired, already consumed, or issued to another ops user); `IDN_COOK_ALREADY_REGISTERED` 409 (phone's user already has a cook profile); `IDN_USER_NOT_ACTIVE` 422 (phone belongs to a suspended or deactivated user).
- Preconditions / postconditions: if no user has this phone, one is created (`created_via = ops_cook_registration`, status `active`, `phone_verified_at` null until first OTP sign-in); otherwise the existing user gets the granted `cook` role (account kept, REQ-014). `cook_profile` created `pending`; upload ticket consumed; optional kitchen check inserted; audit `identity.cook.registered` (and `identity.cook.kitchen_check_recorded`); event `identity.user.created` only if the user is new. All in one transaction. A pending cook has no effective `cook` role.
- Idempotency / side effects: per platform key; a retry with the same key replays. Without the key but with the same phone the second call fails with `IDN_COOK_ALREADY_REGISTERED`.
- Covers: REQ-057, REQ-014, NFR-006.

### 2.9 GET /ops/cooks
- Type: HTTP, `@Roles('ops')`
- Purpose: registrations queue and cook directory for ops-web.
- Inputs: query `registrationStatus?` (`pending|approved|suspended`), `phone?` (normalised, exact), `limit`, `cursor`.
- Outputs: `200 Page<CookSummary>` newest registration first (`created_at desc, user_id`). `CookSummary` = `{ cookId, displayName, phoneE164, registrationStatus, kitchenCheckedAt?, createdAt }`.
- Errors: `PLT_VALIDATION_FAILED`, `PLT_INVALID_CURSOR`.
- Covers: REQ-057.

### 2.10 GET /ops/cooks/{cookId}
- Type: HTTP, `@Roles('ops')`
- Purpose: full registration record.
- Outputs: `200 CookRegistration` with `ETag`; includes all kitchen checks, newest first.
- Errors: `IDN_COOK_NOT_FOUND` 404.
- Covers: REQ-057.

### 2.11 PATCH /ops/cooks/{cookId}
- Type: HTTP, `@Roles('ops')`; header `If-Match` required.
- Purpose: edit registration details and decide approval, suspension or reinstatement (REQ-057).
- Inputs: body (at least one field) `{ displayName?, kitchenAddress?: KitchenAddress, idDocument?: { type, uploadId }, registrationStatus?: 'approved'|'suspended', reason?: string (5..500; required when registrationStatus is `suspended`, or `approved` from `suspended`) }`.
- Outputs: `200 CookRegistration`, new `ETag`.
- Errors: `IDN_COOK_NOT_FOUND` 404; `PLT_PRECONDITION_REQUIRED` 428; `PLT_PRECONDITION_FAILED` 412; `PLT_VALIDATION_FAILED`; `IDN_INVALID_STATE_TRANSITION` 422 (`params {from, to, reason?}`); `IDN_COOK_APPROVAL_REQUIREMENTS_UNMET` 422 (`params.missing` subset of `kitchen_check_passed`, `id_document`); `IDN_USER_NOT_ACTIVE` 422 (approve when the user is not `active`); `IDN_DOCUMENT_TYPE_NOT_ACCEPTED`, `IDN_DOCUMENT_UPLOAD_INVALID` 422.
- Preconditions / postconditions: transitions (BR-48 to BR-52): `pending -> approved`, `approved -> suspended`, `suspended -> approved` (only when `suspension_cause = ops_decision`). No other transition exists. Approval requires the latest kitchen check `passed`, an ID document on file, user `active`. Effects: `version` +1; audit (`identity.cook.updated`, `identity.cook.approved`, `identity.cook.suspended`, `identity.cook.reinstated`); events per 2.20; the cook's effective role changes immediately on this instance and within 15 s elsewhere. Replacing the ID document consumes a new ticket and queues the old file for deletion under retention (BR-59).
- Idempotency / side effects: repeating an identical edit is a no-op; repeating a status change fails with `IDN_INVALID_STATE_TRANSITION` (state conflict, not replayed).
- Covers: REQ-057, NFR-006.

### 2.12 POST /ops/cooks/{cookId}/kitchen-checks
- Type: HTTP, `@Roles('ops')`, `@Idempotent()`
- Purpose: record a kitchen check (first visit or re-check) (REQ-057).
- Inputs: body `{ checkedAt: Instant (not in the future), outcome: 'passed'|'failed'|'needs_follow_up', notes?: string (<= 2000) }`.
- Outputs: `201 KitchenCheck` (4.2).
- Errors: `IDN_COOK_NOT_FOUND` 404; `PLT_VALIDATION_FAILED` (future `checkedAt`).
- Postconditions: row appended (never edited); if the new check is the latest by `checkedAt` and `passed`, `cook_profile.kitchen_checked_at` = its `checkedAt`. A later `failed` or `needs_follow_up` check on an approved cook does NOT change status (ops decides, BR-55); audit `identity.cook.kitchen_check_recorded`.
- Covers: REQ-057.

### 2.13 GET /ops/cooks/{cookId}/id-document
- Type: HTTP, `@Roles('ops')`
- Purpose: view the stored ID document.
- Outputs: `200 { url: string, expiresAt: Instant }` (presigned GET, 300 s, `ObjectStorage.createDownloadUrl`).
- Errors: `IDN_COOK_NOT_FOUND` 404; `IDN_NO_ID_DOCUMENT` 404.
- Postconditions: audit `identity.cook.id_document_viewed` written before the URL is returned (BR-57).
- Covers: REQ-057, NFR-006.

### 2.14 POST /ops/riders
- Type: HTTP, `@Roles('ops')`, `@Idempotent()`
- Purpose: create a rider account (plan: rider creation by ops; rider needs an account for REQ-030/REQ-031, details OQ-55).
- Inputs: body `{ phone, displayName (1..100), preferredLanguage? }`.
- Outputs: `201 OpsUser` (4.2).
- Errors: `PLT_VALIDATION_FAILED`; `IDN_RIDER_ALREADY_EXISTS` 409; `IDN_USER_NOT_ACTIVE` 422 (existing user not `active`).
- Postconditions: user created (`created_via = ops_rider_creation`) or existing user (same phone) gains granted `rider` role; audit `identity.rider.created`; events `identity.user.created` (new) and/or `identity.user.roles_changed`. A rider can sign in from the rider app immediately (BR-9).
- Covers: NFR-006, REQ-014 (one account per phone); supports REQ-030, REQ-031.

### 2.15 GET /ops/users and GET /ops/users/{userId}
- Type: HTTP, `@Roles('ops')`
- Purpose: find and inspect accounts (support, deactivation).
- Inputs (list): query `phone?`, `role?`, `status?`, `limit`, `cursor`. Output `Page<OpsUser>` ordered `created_at desc, user_id`. Detail: `200 OpsUser` with `ETag`.
- Errors: `IDN_USER_NOT_FOUND` 404; validation errors.
- Covers: NFR-006.

### 2.16 PUT /ops/users/{userId}/status
- Type: HTTP, `@Roles('ops')`; header `If-Match` required.
- Purpose: suspend, deactivate or reactivate a user (account-level).
- Inputs: `{ status: 'active'|'suspended'|'deactivated', reason: string (5..500) }`.
- Outputs: `200 OpsUser`, new `ETag`.
- Errors: `IDN_USER_NOT_FOUND` 404; `PLT_PRECONDITION_REQUIRED` 428 / `PLT_PRECONDITION_FAILED` 412; `IDN_INVALID_STATE_TRANSITION` 422 (same status requested); `IDN_SELF_STATUS_CHANGE_FORBIDDEN` 422 (caller = target); `IDN_LAST_OPS_USER` 422 (change would leave zero `active` users with the `ops` role).
- Preconditions / postconditions: allowed transitions `active <-> suspended`, `active|suspended -> deactivated`, `deactivated -> active`. Effects in one transaction (BR-62 to BR-64): status and `status_reason`; all sessions revoked when leaving `active`; cook cascade; audit `identity.user.status_changed` with before/after/reason; events.
- Idempotency / side effects: not replayed (a repeat gets `IDN_INVALID_STATE_TRANSITION`).
- Covers: NFR-006, REQ-014 (phone stays reserved), REQ-057 (cook cascade).

### 2.17 DELETE /ops/users/{userId}/roles/{role}
- Type: HTTP, `@Roles('ops')`
- Purpose: remove a granted `rider` or `ops` role (for example a rider who leaves) without deactivating the person.
- Errors: `IDN_USER_NOT_FOUND` 404; `IDN_ROLE_NOT_REVOCABLE` 422 (`role` is `customer` or `cook`: customers are self-granted, cooks are suspended through 2.11); `IDN_LAST_OPS_USER` 422; `PLT_NOT_FOUND` 404 (user does not hold the role); `IDN_SELF_STATUS_CHANGE_FORBIDDEN` 422 (own `ops` role).
- Outputs: `200 OpsUser`.
- Postconditions: role row deleted; if no effective role remains all sessions revoked (`role_removed`); audit `identity.user.roles_changed`; event `identity.user.roles_changed`.
- Covers: NFR-006.

### 2.18 IdentityService (in-process functions for other modules)
- Type: functions, exported from `modules/identity/index.ts` (BR-61 of platform). Per contracts catalogue.
- `getUser(userId: Id<'usr'>): User`
  - `User { userId, roles: Role[], phoneE164, status: 'active'|'suspended'|'deactivated', displayName: string | null, preferredLanguage }`. `roles` = effective roles (may be empty).
  - Errors: throws `AppError(IDN_USER_NOT_FOUND)`.
- `getUsers(userIds: Id<'usr'>[]): User[]`
  - Up to `identity.getUsersMaxIds` (500) ids; unknown ids are omitted; result order follows input order; duplicates collapsed. More than 500 -> `PLT_VALIDATION_FAILED`.
- `getCook(userId: Id<'usr'>): { cookId, registrationStatus: 'pending'|'approved'|'suspended', kitchenCheckedAt?: Instant, kitchenAddress?: Address }`
  - `cookId` = the cook's `usr_` id. `kitchenAddress` is the verified text address without `geo` (`Address` type from `@dabba/contracts`, owned by catalog, type-only use). `kitchenCheckedAt` absent until a `passed` check exists. Errors: `IDN_COOK_NOT_FOUND` when the user has no cook profile.
- `listCooks(filter?: { registrationStatus? }, page: { limit, cursor }): Page<CookSummaryInternal>` (ADDED, OQ-52): `{ cookId, displayName, registrationStatus, kitchenCheckedAt?, kitchenAddress? }`, ordered by `user_id`. Purpose: backfill for subscribers that registered after an event was published (platform 2.14: late subscribers miss old events).
- Idempotency / side effects: read-only; no audit; no PII logged. Each call is a single indexed query (`getUsers`: one query).
- Covers: REQ-014 (consumers read `phoneE164` for the trial claim), REQ-057, NFR-006.

### 2.19 TokenVerifier implementation (`TOKEN_VERIFIER`)
- Type: function (`IdentityTokenVerifier implements TokenVerifier`), registered under DI token `TOKEN_VERIFIER`.
- Inputs: `verify(bearerToken: string): Promise<Principal>`.
- Outputs: `Principal { userId, roles (effective, >= 1), sessionId, issuedAt, expiresAt }` where `issuedAt/expiresAt` are the token's `iat/exp` as `Instant`.
- Errors: throws `AppError(PLT_UNAUTHENTICATED)` with `details[0].code`: `token_invalid` (malformed, wrong `alg`, unknown `kid`, bad signature, wrong `iss`/`aud`, session revoked or past absolute expiry, user not `active`, no effective role), `token_expired` (`exp` passed). `token_missing` is raised by the guard.
- Preconditions / postconditions: BR-41 to BR-45. No side effects (no `last_seen` writes). Never logs token content.
- Covers: NFR-006; supports REQ-057 (cook endpoints closed to unapproved cooks through role absence).

### 2.20 Events published
Names per contracts catalogue (first four) plus additions. Envelope per platform 4.2; aggregate in brackets; payload schemas in 4.3. All published through `EventBus.publish` inside the same transaction as the change; `schemaVersion` 1. No consumers in this module (identity consumes no events).
| Event | Aggregate | When | Planned consumers |
|-------|-----------|------|-------------------|
| `identity.user.created` | `user`/userId | A user row is inserted (self sign-up, cook registration, rider creation, bootstrap) | notifications, catalog |
| `identity.user.deactivated` | `user`/userId | status -> `deactivated` | notifications, catalog, subscriptions |
| `identity.cook.approved` | `cook`/cookId | `pending -> approved`, `suspended -> approved` (ops reinstatement or account reactivation, `reinstated: true`) | catalog (creates/reactivates profile) |
| `identity.cook.suspended` | `cook`/cookId | `approved -> suspended` by ops, or cascade from user suspension/deactivation | catalog, orders (via catalog's `catalog.cook.deactivated`) |
| `identity.user.suspended` (added) | `user`/userId | status -> `suspended` | notifications |
| `identity.user.reactivated` (added) | `user`/userId | status -> `active` from `suspended` or `deactivated` | notifications |
| `identity.user.roles_changed` (added) | `user`/userId | effective role set changed (cook approved/suspended, rider added/removed, customer added) | notifications |
| `identity.user.profile_updated` (added) | `user`/userId | `displayName` or `preferredLanguage` changed | notifications (locale) |
| `identity.cook.kitchen_address_changed` (added) | `cook`/cookId | kitchen address edited via 2.11 | catalog (re-geocode) |
- Covers: REQ-057, NFR-006, NFR-008 (traceability).

### 2.21 OtpDeliveryProvider (internal port)
- Type: function (TypeScript interface inside identity, DI token `OTP_DELIVERY_PROVIDERS`).
- Contract: `send(msg: { challengeId, phoneE164, code, ttlSeconds, locale }): Promise<{ accepted: boolean; providerMessageId?: string; errorKind?: 'not_on_whatsapp'|'rejected'|'timeout'|'provider_down' }>`; `channel: 'whatsapp'|'sms'`. Adapters: `WhatsAppOtpAdapter` (Business API authentication-category template named by `identity.otpWhatsappTemplateName`, one body variable = code, copy-code button, locale from user preference or `en`), `SmsOtpAdapter` (provider TBD; template id `identity.otpSmsTemplateId`), `FixedOtpAdapter` (local/test only, delivers nothing, code = `identity.devFixedOtp`).
- Rules: per-call timeout `identity.otpProviderTimeoutMs` (4000); never logs `code` or `phoneE164`; the adapter must not retry internally (orchestrator decides); result `accepted:false` or throw is "failed". Orchestration order in BR-12.
- Covers: NFR-006, OQ-28/PD-05.

### 2.22 Bootstrap CLI
- Type: CLI `identity:bootstrap-ops --phone <+91...> --name <text> [--language en]`, run by an engineer with database access (deployment task).
- Behaviour: create (or add `ops` to) the user for the phone; idempotent; writes audit `identity.user.created` / `identity.user.roles_changed` with actor `{type:'system', component:'identity.bootstrap'}`; publishes the same events. Exit code 0 on success or no-op, 1 on failure. Allowed in every environment; it is the only way to create `ops` users in Release 1 (D-14, OQ-54).
- Covers: NFR-006.

### 2.23 Scheduled jobs and privacy hooks
- Jobs (platform `JobRunner`, handlers idempotent): `identity.purge_otp` every 1 hour (delete `otp_challenge` older than `identity.otpRetentionDays`, `otp_rate_bucket` 2 days after `window_start`); `identity.purge_sessions` daily 02:30 IST (delete sessions and refresh tokens `identity.sessionRetentionDays` after expiry/revocation; delete expired `document_upload` rows 30 days after expiry); `identity.purge_id_documents` daily 02:45 IST (for cooks whose user is `deactivated` for more than `identity.idDocumentRetentionDaysAfterOffboarding` days, and for replaced documents: delete the file via `ObjectStorage` and null `id_document_key`; needs `ObjectStorage.delete`, OQ-57). Also registered as `registerRetention` datasets `identity.otp_challenge`, `identity.session`, `identity.cook_id_document`.
- `registerPersonalData` for entities in design.md section 4 with `erase` and `export` as described in design.md section 7.
- Covers: NFR-006.

## 3. Behaviour rules
Numbered, testable. Times use the injected `Clock`. "Now" below is `Clock.now()`.

OTP request
- BR-1: `phone` is normalised with `normalisePhone`; `98765 43210`, `+91 98765-43210` and `09876543210` all address the same account/challenge phone `+919876543210`; an invalid or non-IN phone returns 400 `PLT_VALIDATION_FAILED` with `details[0].code = 'invalid_phone'` and creates no row.
- BR-2: The code is exactly 6 decimal digits (`^[0-9]{6}$`, zero-padded) drawn from a CSPRNG (`crypto.randomInt(0, 1_000_000)`), never from the clock or a counter.
- BR-3: Only `code_hmac = HMAC-SHA256(identity/otp-hmac-key, challengeId + ':' + code)` is stored; no table, log line, audit row, event or error contains the code or its plaintext; comparison is constant-time.
- BR-4: `expiresAt = createdAt + identity.otpTtlSeconds` (default 300 s). A verify at exactly `expiresAt` succeeds; 1 ms later returns `IDN_OTP_EXPIRED`.
- BR-5: Creating a new challenge sets every earlier `sent` or `sending` challenge for the same phone to `superseded` in the same transaction; verifying a superseded challenge returns `IDN_OTP_EXPIRED`.
- BR-6: Cool-down: a request for a phone whose latest non-`send_failed` challenge was created less than `identity.otpResendCooldownSeconds` (30) before now returns 429 `IDN_OTP_RESEND_TOO_SOON` with `params.retryAfterSeconds = ceil(remaining)`; a request exactly 30.000 s after is accepted.
- BR-7: Hourly caps use fixed 60-minute windows starting at the first counted request: at most `identity.otpMaxRequestsPerPhonePerHour` (5) per phone and `identity.otpMaxRequestsPerIpPerHour` (30) per client IP (IP from the trusted proxy header, stored as HMAC with `identity/phone-pepper`). The 6th request for a phone in a window returns 429 `IDN_OTP_RATE_LIMITED` with `retryAfterSeconds` = seconds to window end; a request after the window end starts a new window with count 1. Rejected requests (BR-6, BR-7, BR-8) do not increment counters.
- BR-8: If the phone bucket's `locked_until > now`, request returns 429 `IDN_OTP_LOCKED` (`retryAfterSeconds` = remaining) and sends nothing.
- BR-9: Eligibility. `app = 'customer'`: always eligible. `app` in `cook|rider|ops`: eligible only if a user with that phone exists, is `active`, and holds that role as an effective role (cook: `registrationStatus = approved`). Ineligible requests store a `suppressed` challenge (random `challengeId`, no code, `code_hmac` null, same TTL and attempt budget), send nothing, count toward the caps, and return the same status, body shape and (padded to at least `identity.otpSuppressedDelayMs` = 800 ms) timing as an eligible one.
- BR-10: Request returns `202` in at most 3 s p95 including provider time (section 6); response body fields exactly `challengeId, expiresAt, resendAvailableAt, channel`.
- BR-11: Replaying the same `Idempotency-Key` and body returns the stored response, creates no new challenge and sends no message.
- BR-12: Delivery order for an eligible challenge: if `channel = 'whatsapp'` (default) and `identity.otpWhatsappEnabled`, try WhatsApp; on `accepted:false`, throw or timeout (4000 ms), and `identity.otpSmsEnabled`, try SMS; if `channel = 'sms'` try only SMS. If every attempted channel fails the challenge becomes `send_failed` and the response is 503 `IDN_OTP_DELIVERY_FAILED`. A requested channel that is disabled returns 422 `IDN_OTP_CHANNEL_UNAVAILABLE` before any counter changes.
- BR-13: Success sets `status = 'sent'`, `channel` to the channel that accepted it, and `provider_message_id`; a successful SMS after a WhatsApp failure increments `dabba_identity_otp_fallback_total`.
- BR-14: No provider call happens while a database transaction is open (verified by a test that fails if `UnitOfWork.current()` is set inside an adapter).
- BR-15: In `staging` and `production` the application refuses to start if `identity.devFixedOtp` is set or `FixedOtpAdapter` is registered, or if neither `identity.otpWhatsappEnabled` nor `identity.otpSmsEnabled` is true, or if `identity.otpWhatsappEnabled` is true and `identity.otpWhatsappTemplateName` is unset.
- BR-16: The OTP message states the code and its validity in minutes; it contains no other personal data.

OTP verify and account creation
- BR-17: `code` must match `^[0-9]{6}$`, otherwise 400 `PLT_VALIDATION_FAILED` and no attempt is counted.
- BR-18: Verification locks the challenge row (`FOR UPDATE`); two concurrent verifies of one challenge with the right code: exactly one succeeds, the other gets `IDN_OTP_EXPIRED`.
- BR-19: Unknown `challengeId` or a `suppressed` challenge returns 401 `IDN_OTP_INVALID` (suppressed challenges still count attempts and burn after 5, so behaviour is identical; unknown ids return no `attemptsRemaining`).
- BR-20: Each wrong code increments `attempts` and the phone bucket's `failure_count`; response `IDN_OTP_INVALID` with `params.attemptsRemaining = max_attempts - attempts` (default `identity.otpMaxAttempts` = 5, so 4, 3, 2, 1). The 5th wrong attempt sets status `burned` and returns `IDN_OTP_ATTEMPTS_EXCEEDED`; a later verify with the correct code on a burned challenge also returns `IDN_OTP_ATTEMPTS_EXCEEDED`.
- BR-21: Lockout: when a phone bucket reaches `identity.otpMaxFailuresPerPhonePerHour` (10) failures within its window, `locked_until = now + identity.otpLockoutMinutes` (30 min). While locked, verify (even with the correct code) and request return 429 `IDN_OTP_LOCKED`. A successful verify resets `failure_count` to 0 (not `request_count`).
- BR-22: Failure outcomes (attempt count, burn, failure_count, lock, session revocation on reuse) are committed before the error response is produced; a test asserts the counters persist after a 401.
- BR-23: On a correct code for an unexpired `sent` challenge, the challenge becomes `consumed`.
- BR-24: Account creation is race-safe: 20 parallel first-time verifies for the same phone (several challenges) create exactly one `user` row (`INSERT ... ON CONFLICT (phone_e164) DO NOTHING`); all 20 sign in to that one user; exactly one `identity.user.created` is published (REQ-014).
- BR-25: With `app='customer'`: a missing user is created (`status active`, roles `{customer}`, `created_via self_signup`, `phone_verified_at = now`, `preferred_language = 'en'`, `displayName` null); an existing user without `customer` gains it (event `identity.user.roles_changed`); `isNewUser` is true only on creation.
- BR-26: With `app` in `cook|rider|ops`, verify never creates a user or grants a role; if the user lacks the matching effective role the response is 403 `IDN_NO_ACTIVE_ROLE`.
- BR-27: A `deactivated` user gets 403 `IDN_ACCOUNT_DEACTIVATED`, a `suspended` user 403 `IDN_ACCOUNT_SUSPENDED`; no session is created. (Checked after the code is proven, so status is not revealed to someone without the phone.)
- BR-28: There is at most one `user` row per `phone_e164` over all statuses (unique constraint); a deactivated user's number cannot create a second account; `phone_e164` is never updated by any endpoint in Release 1.
- BR-29: Successful verify creates a session (`app`, `client`, `deviceId`, `expires_at = now + identity.refreshTokenDays` days clamped to `absolute_expires_at = now + identity.sessionAbsoluteMaxDays` days), a refresh token, and an access token; if the user then has more than `identity.maxActiveSessionsPerUser` (5) unrevoked sessions, the ones with the oldest `last_refreshed_at` are revoked with reason `max_sessions` until 5 remain.
- BR-30: `verify` p95 <= 600 ms server time (platform PT-04 write target); it makes no external call.

Sessions, tokens
- BR-31: Access token: JWT, header `alg: ES256` and `kid`; claims `iss = 'dabba-identity'`, `aud = 'dabba-api'`, `sub = userId`, `sid = sessionId`, `iat`, `exp = iat + identity.accessTokenMinutes * 60` s (default 900 s). No roles, phone or name in the token.
- BR-32: Refresh token: 32 random bytes, base64url, prefix `dbr_`; only SHA-256 stored. `refreshTokenExpiresAt = min(now + identity.refreshTokenDays days, session.absolute_expires_at)`; a session cannot be extended beyond 90 days (`identity.sessionAbsoluteMaxDays`) from creation; after that refresh returns 401 `IDN_REFRESH_EXPIRED`.
- BR-33: Refresh with a valid unused token returns a new access token and a new refresh token, marks the old token `used_at = now` and `replaced_by_hash`, sets `session.last_refreshed_at`, and requires `deviceId` equal to the session's.
- BR-34: Reuse detection: presenting an already-used token more than `identity.refreshReuseGraceSeconds` (10 s) after `used_at`, or with a different `deviceId`, revokes the whole session (`refresh_reuse` or `device_mismatch`), writes audit `identity.session.refresh_reuse_detected` (actor = system, subject = session), and returns 401 `IDN_REFRESH_REUSED`; every token and access token of that session stops working.
- BR-35: Grace: presenting a used token at most 10.000 s after `used_at` with the same `deviceId` returns 200 with a new child token and invalidates the previously issued child (its `used_at` is set); at 10.001 s BR-34 applies.
- BR-36: Web client (`client:'web'`): refresh token only in `Set-Cookie: dabba_rt=<token>; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth; Max-Age=<seconds to refreshTokenExpiresAt>`; the JSON body has no `refreshToken`; `POST /auth/refresh` and `/auth/logout` from a cookie without header `X-Requested-With: XMLHttpRequest` return 403 `PLT_FORBIDDEN` (refresh) or are ignored with 204 (logout, no revoke).
- BR-37: Mobile client: refresh token in the JSON body only; no cookie is set.
- BR-38: Refresh for a `suspended`/`deactivated` user fails with the matching 403 and revokes nothing further (sessions were already revoked at the status change); for a user with no effective role it fails 403 `IDN_NO_ACTIVE_ROLE`.
- BR-39: Refresh p95 <= 600 ms; unknown or malformed tokens return 401 `IDN_REFRESH_INVALID` in constant time relative to known ones (hash lookup only).
- BR-40: Concurrent refresh with the same unused token (two requests at once): exactly one wins the lock and rotates; the other sees `used_at` within grace and gets a fresh child (BR-35); no 5xx.
- BR-41: `TokenVerifier.verify` accepts only `alg = ES256` with a `kid` present in the key set from `identity/jwt-signing-keys`; `alg: none`, HS256 with the public key, unknown `kid`, wrong `iss` or `aud` -> `PLT_UNAUTHENTICATED` / `token_invalid`.
- BR-42: A token with `exp <= now` -> `token_expired` (an exactly-expiring token at `exp` is expired); no leeway.
- BR-43: Principal roles are the user's effective roles read from the database (cache `identity.principalCacheSeconds`, default 15 s), not the token. A revoked session, a non-`active` user, or an empty effective role set -> `token_invalid`. After deactivation, requests on the instance that processed the change fail immediately (cache entry dropped on commit) and on other instances within 15 s.
- BR-44: `verify` on a cache hit performs 0 database queries; on a miss exactly 1 (join of session, user, roles, cook status); p95 <= 5 ms on a hit and <= 20 ms on a miss (server time).
- BR-45: Signing key rotation: the key set holds `activeKid` plus any number of verify-only keys; tokens signed by a verify-only key remain valid until `exp`; a runbook step order is add -> wait >= 5 min (secrets cache) -> switch active -> remove old after >= `identity.accessTokenMinutes` + 5 min. `DevTokenVerifier` and `TOKEN_VERIFIER` registration rules are platform BR-29.
- BR-46: Logout revokes the session found by the token (reason `logout`), is safe to repeat, never returns 4xx for a bad token (204), and the access token of that session fails with `token_invalid` within 15 s.

Cook registration (REQ-057)
- BR-47: Only a user with effective role `ops` may call `/ops/*`; any other role gets 403 `PLT_FORBIDDEN`.
- BR-48: Cook registration status machine: `pending -> approved`, `approved -> suspended`, `suspended -> approved` (only if `suspension_cause = 'ops_decision'`). Every other requested transition returns 422 `IDN_INVALID_STATE_TRANSITION`. There is no `rejected` state in Release 1: a failed registration stays `pending` (or the user is deactivated).
- BR-49: Approval requires: (a) latest kitchen check by `checkedAt` has `outcome = 'passed'`, (b) `id_document_key` is set, (c) user `status = 'active'`. Otherwise 422: (a), (b) -> `IDN_COOK_APPROVAL_REQUIREMENTS_UNMET` with `params.missing` listing `kitchen_check_passed` and/or `id_document`; (c) -> `IDN_USER_NOT_ACTIVE`.
- BR-50: On approval: `registration_status = 'approved'`, `approved_at = now`, `approved_by = caller`, `kitchen_checked_at` = the passed check's `checkedAt`, audit `identity.cook.approved` (before/after status), events `identity.cook.approved {reinstated:false}` and `identity.user.roles_changed` (added `cook`), all in one transaction.
- BR-51: Suspension (`approved -> suspended`) requires `reason` (5..500 chars) else 400 `PLT_VALIDATION_FAILED`; sets `suspension_cause = 'ops_decision'`, `suspended_at`; audit `identity.cook.suspended` with the reason; events `identity.cook.suspended {cause:'ops_decision'}` and `identity.user.roles_changed` (removed `cook`). Reinstatement (`suspended -> approved`) requires `reason`, publishes `identity.cook.approved {reinstated:true}`.
- BR-52: A suspended or pending cook signs in to the cook app: OTP request is suppressed (BR-9); a still-valid access token of a just-suspended cook fails `token_invalid` if the user holds no other role, otherwise the Principal simply lacks `cook`.
- BR-53: Registering a phone that already has a user: the user keeps their account, phone, roles and status; `cook` is added as a granted role; the cook profile is `pending`; no second account and no second `identity.user.created`.
- BR-54: Registering a phone whose user already has a `cook_profile` returns 409 `IDN_COOK_ALREADY_REGISTERED`; a `suspended` or `deactivated` user returns 422 `IDN_USER_NOT_ACTIVE`.
- BR-55: Kitchen checks are append-only; `kitchen_checked_at` always equals the `checkedAt` of the latest `passed` check by `checkedAt` (ties: later `recorded_at`); `checkedAt` in the future (> now) is rejected; a later `failed` check does not change status or `kitchen_checked_at`.
- BR-56: ID document: allowed `type` values are `identity.cookIdDocumentTypes` (Proposed default, to confirm: `aadhaar`, `pan`, `voter_id`, `driving_licence`, `passport`; OQ-53); only the file reference and type are stored, never a document number; uploads must be one of `image/jpeg`, `image/png`, `image/webp`, `application/pdf`, at most 10 MB; an `uploadId` is single-use, valid 24 h, and usable only by the ops user it was issued to; the file goes to a private SSE-KMS bucket via presigned URL.
- BR-57: Every `GET /ops/cooks/{cookId}/id-document` writes an audit row `identity.cook.id_document_viewed` (actor, subject cook) before returning a presigned URL that expires in 300 s; the document URL or key never appears in any list response, event, or log.
- BR-58: `GET /ops/cooks/{cookId}` and the list never return the document key or URL, only `{ type, hasFile }`.
- BR-59: Replacing an ID document sets the new key, consumes the new ticket, audits `identity.cook.updated`, and the old file is deleted by `identity.purge_id_documents` (or immediately if `ObjectStorage.delete` exists).
- BR-60: Cook PATCH and status calls require `If-Match`; missing -> 428 `PLT_PRECONDITION_REQUIRED`; stale -> 412 `PLT_PRECONDITION_FAILED`; concurrent edits: the second gets 412.
- BR-61: Editing `kitchenAddress` validates `line1` 1..200, `area` and `city` 1..100, `pincode` `^[1-9][0-9]{5}$`, `geo` not accepted (400); publishes `identity.cook.kitchen_address_changed`; `getCook().kitchenAddress` reflects it after commit.

Users, status, roles, deactivation (REQ-014, NFR-006)
- BR-62: Status transitions are exactly `active -> suspended`, `suspended -> active`, `active -> deactivated`, `suspended -> deactivated`, `deactivated -> active`; same-status requests return 422 `IDN_INVALID_STATE_TRANSITION`; `reason` is mandatory (5..500).
- BR-63: Leaving `active` (suspend or deactivate) revokes every unrevoked session of the user in the same transaction (reason `suspended` / `deactivated`), so refresh fails immediately and access tokens fail within 15 s (immediately on the same instance).
- BR-64: Cook cascade: when a user with an `approved` cook profile leaves `active`, the profile becomes `suspended` with `suspension_cause = 'account_status'` and `identity.cook.suspended {cause:'account_suspended'|'account_deactivated'}` is published; when the user returns to `active`, profiles with `suspension_cause = 'account_status'` return to `approved` and `identity.cook.approved {reinstated:true}` is published; profiles suspended by `ops_decision` stay suspended.
- BR-65: An ops user cannot change their own status or remove their own `ops` role (422 `IDN_SELF_STATUS_CHANGE_FORBIDDEN`); a change that would leave no `active` user with the effective `ops` role returns 422 `IDN_LAST_OPS_USER`.
- BR-66: `DELETE /ops/users/{userId}/roles/{role}` works only for `rider` and `ops`; `customer` and `cook` return 422 `IDN_ROLE_NOT_REVOCABLE`; if the user then has no effective role, every session is revoked (`role_removed`).
- BR-67: A user may hold several roles in any non-empty combination (Proposed default, to confirm, OQ-59); `customer` is granted only by customer-app sign-in; `cook`, `rider`, `ops` only through 2.8, 2.14, 2.22 (no HTTP path grants `ops`).
- BR-68: `POST /ops/riders` for a new phone creates a `active` user with role `rider`; for an existing `active` user adds `rider`; for a user who already has `rider` returns 409 `IDN_RIDER_ALREADY_EXISTS`; `displayName` required.
- BR-69: `PATCH /users/me` changes only `displayName` and `preferredLanguage`; `preferredLanguage` outside `i18n.supportedLocales` returns 400; the response and `GET /users/me` never include another user's data; there is no endpoint to read another user's profile except ops (2.15).
- BR-70: `getUser` roles are effective roles: a pending or suspended cook who holds no other role returns `roles: []`; `getUsers` returns the same shape and omits unknown ids.

Audit, events, privacy
- BR-71: Audit entries (platform `AuditLog.append`, same transaction as the change, `before`/`after` redacted by the PII registry) exist for: `identity.user.created`, `identity.user.status_changed`, `identity.user.roles_changed`, `identity.cook.registered`, `identity.cook.updated`, `identity.cook.kitchen_check_recorded`, `identity.cook.approved`, `identity.cook.suspended`, `identity.cook.reinstated`, `identity.cook.id_document_viewed`, `identity.rider.created`, `identity.session.refresh_reuse_detected`. Each records actor (the ops user, the new user for self sign-up, or the system for CLI/cascade), subject and `reason` where required; an audit failure rolls back the change.
- BR-72: Events are published only in the transaction that made the change (rolled back -> no event); payload schemas are in 4.3; the only personal field is `phoneE164` on `identity.user.created`, flagged `pii: true`.
- BR-73: No log line, metric label, event, audit `before/after`, or error body contains an OTP, a token, a phone number, an address or a display name (platform BR-51 test is extended with identity fixtures).
- BR-74: `erase(userId)`: display name null; phone replaced by `erased:<HMAC-SHA256(identity/phone-pepper, phone) hex>`; status `deactivated`; all sessions revoked; OTP rows for the phone deleted; cook kitchen address nulled, ID document key nulled and file deletion requested; kitchen check notes nulled; it returns `retained: [{ reason: 'phone uniqueness for free-trial rule REQ-014; legal review OQ-23/OQ-41' }]`. After erase the phone cannot create a new account.
- BR-75: Retention: OTP challenges 7 days (`identity.otpRetentionDays`), rate buckets 2 days after window start, sessions and refresh tokens 90 days after expiry or revocation, upload tickets 30 days after expiry, ID document file `identity.idDocumentRetentionDaysAfterOffboarding` (365) days after the user is deactivated (Proposed, to confirm with legal, OQ-57); each purge job is idempotent and logs counts only.
- BR-76: Every identity table column matching `phone|address|name|document|otp|ip` is registered in the PII registry or marked non-personal (platform BR-56).

## 4. Data contracts

### 4.1 Auth and user types
```ts
type App = 'customer' | 'cook' | 'rider' | 'ops';
type UserStatus = 'active' | 'suspended' | 'deactivated';

interface UserProfile {            // GET/PATCH /users/me, inside AuthSession
  userId: Id<'usr'>; phoneE164: E164; displayName: string | null;
  preferredLanguage: string;       // BCP 47, in i18n.supportedLocales
  status: UserStatus;              // always 'active' when returned to the owner
  roles: Role[];                   // effective roles
  createdAt: Instant;
}
interface AuthSession {            // verify
  tokenType: 'Bearer';
  accessToken: string; accessTokenExpiresAt: Instant;
  refreshToken?: string;           // mobile only; web uses cookie dabba_rt
  refreshTokenExpiresAt: Instant;
  sessionId: Id<'ses'>; isNewUser: boolean; user: UserProfile;
}
interface TokenPair {              // refresh
  tokenType: 'Bearer';
  accessToken: string; accessTokenExpiresAt: Instant;
  refreshToken?: string; refreshTokenExpiresAt: Instant;
  sessionId: Id<'ses'>; roles: Role[];
}
interface User {                   // IdentityService.getUser (per contracts catalogue)
  userId: Id<'usr'>; roles: Role[]; phoneE164: E164;
  status: UserStatus; displayName: string | null; preferredLanguage: string;
}
```
JWT claims: `{ iss:'dabba-identity', aud:'dabba-api', sub: userId, sid: sessionId, iat, exp }`, header `{ alg:'ES256', typ:'JWT', kid }`.

### 4.2 Registration and ops types
```ts
interface KitchenAddress { line1: string; line2?: string; landmark?: string; area: string; city: string; pincode: string } // Address without geo
type CookRegistrationStatus = 'pending' | 'approved' | 'suspended';
interface RegisterCookRequest {
  phone: string; displayName: string; preferredLanguage?: string;
  kitchenAddress: KitchenAddress;
  idDocument: { type: string; uploadId: Id<'upl'> };
  kitchenCheck?: { checkedAt: Instant; outcome: 'passed' | 'failed' | 'needs_follow_up'; notes?: string };
}
interface KitchenCheck {
  kitchenCheckId: Id<'kch'>; cookId: Id<'usr'>; checkedAt: Instant;
  outcome: 'passed' | 'failed' | 'needs_follow_up'; notes: string | null;
  recordedBy: Id<'usr'>; recordedAt: Instant;
}
interface CookRegistration {
  cookId: Id<'usr'>;
  user: { phoneE164: E164; displayName: string | null; preferredLanguage: string; status: UserStatus };
  registrationStatus: CookRegistrationStatus;
  suspensionCause: 'ops_decision' | 'account_status' | null;
  kitchenAddress: KitchenAddress;
  idDocument: { type: string; hasFile: boolean };
  kitchenChecks: KitchenCheck[];         // newest first
  kitchenCheckedAt: Instant | null;
  registeredBy: Id<'usr'>; approvedAt: Instant | null; approvedBy: Id<'usr'> | null; suspendedAt: Instant | null;
  createdAt: Instant; updatedAt: Instant; version: number;   // ETag = "<version>"
}
interface OpsUser {
  userId: Id<'usr'>; phoneE164: E164; displayName: string | null; preferredLanguage: string;
  status: UserStatus; statusReason: string | null; statusChangedAt: Instant;
  grantedRoles: Role[]; roles: Role[]; phoneVerifiedAt: Instant | null; createdAt: Instant; version: number;
}
```
`ops` responses may contain `phoneE164` (ops need it for support); no other role's response contains another user's phone.

### 4.3 Event payloads (JSON Schema in `@dabba/contracts/events/identity.ts`, `schemaVersion` 1)
```ts
'identity.user.created':      { userId: Id<'usr'>; roles: Role[]; createdVia: 'self_signup'|'ops_cook_registration'|'ops_rider_creation'|'bootstrap';
                                phoneE164: E164 /* pii: true */; preferredLanguage: string }
'identity.user.deactivated':  { userId: Id<'usr'>; deactivatedAt: Instant; deactivatedBy: Id<'usr'> | null }
'identity.user.suspended':    { userId: Id<'usr'>; suspendedAt: Instant; suspendedBy: Id<'usr'> | null }
'identity.user.reactivated':  { userId: Id<'usr'>; reactivatedAt: Instant; previousStatus: 'suspended'|'deactivated' }
'identity.user.roles_changed':{ userId: Id<'usr'>; roles: Role[]; added: Role[]; removed: Role[] }          // effective roles
'identity.user.profile_updated': { userId: Id<'usr'>; preferredLanguage: string; changed: ('displayName'|'preferredLanguage')[] }
'identity.cook.approved':     { cookId: Id<'usr'>; approvedAt: Instant; kitchenCheckedAt: Instant; reinstated: boolean }
'identity.cook.suspended':    { cookId: Id<'usr'>; suspendedAt: Instant; cause: 'ops_decision'|'account_suspended'|'account_deactivated' }
'identity.cook.kitchen_address_changed': { cookId: Id<'usr'>; changedAt: Instant }   // read the address with getCook
```
No payload contains a name, address, document reference, OTP or token.

### 4.4 Error codes (`defineErrors('IDN', ...)`; status, retryable)
`IDN_OTP_INVALID` 401 no; `IDN_OTP_EXPIRED` 401 no; `IDN_OTP_ATTEMPTS_EXCEEDED` 401 no; `IDN_OTP_RESEND_TOO_SOON` 429 yes; `IDN_OTP_RATE_LIMITED` 429 yes; `IDN_OTP_LOCKED` 429 yes; `IDN_OTP_CHANNEL_UNAVAILABLE` 422 no; `IDN_OTP_DELIVERY_FAILED` 503 yes; `IDN_ACCOUNT_DEACTIVATED` 403 no; `IDN_ACCOUNT_SUSPENDED` 403 no; `IDN_NO_ACTIVE_ROLE` 403 no; `IDN_REFRESH_INVALID` 401 no; `IDN_REFRESH_EXPIRED` 401 no; `IDN_REFRESH_REUSED` 401 no; `IDN_USER_NOT_FOUND` 404 no; `IDN_COOK_NOT_FOUND` 404 no; `IDN_NO_ID_DOCUMENT` 404 no; `IDN_COOK_ALREADY_REGISTERED` 409 no; `IDN_RIDER_ALREADY_EXISTS` 409 no; `IDN_USER_NOT_ACTIVE` 422 no; `IDN_COOK_APPROVAL_REQUIREMENTS_UNMET` 422 no; `IDN_INVALID_STATE_TRANSITION` 422 no; `IDN_DOCUMENT_TYPE_NOT_ACCEPTED` 422 no; `IDN_DOCUMENT_UPLOAD_INVALID` 422 no; `IDN_SELF_STATUS_CHANGE_FORBIDDEN` 422 no; `IDN_LAST_OPS_USER` 422 no; `IDN_ROLE_NOT_REVOCABLE` 422 no. Each has i18n key `errors.<CODE>` (customer/cook/rider/ops namespaces per client).

### 4.5 Persisted data
Tables and constraints: design.md section 4.

## 5. Dependencies
| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|
| platform: `UnitOfWork`, `EventBus`, `AuditLog`, `ConfigService`, `FeatureFlags` (none used), `Clock`, `newId`, `normalisePhone`, `JobRunner`, `defineErrors`, `@Idempotent`, PII registry | per platform spec | A DB outage -> 503 `PLT_UNAVAILABLE`; verify() of cached principals keeps working up to 15 s; audit/event failure rolls the transaction back |
| platform `SecretsProvider` | `identity/jwt-signing-keys`, `otp-hmac-key`, `phone-pepper`, provider credentials | Start fails if keys are unreadable (fail fast); cached 5 min per platform; rotation per BR-45 |
| platform `ObjectStorage` | `createUploadUrl`/`createDownloadUrl` for `cook_id_document`; `delete` (requested, OQ-57) | Ticket/URL creation -> 503 `PLT_UNAVAILABLE`; retry by the caller; purge job retries next day |
| WhatsApp Business API (identity's own adapter, authentication template) | `OtpDeliveryProvider` | 4 s timeout, then SMS fallback if enabled, else 503 `IDN_OTP_DELIVERY_FAILED`; alarm at failure ratio > 10% over 10 min; no automatic retries after a final failure |
| SMS provider (TBD, OQ-50, OQ-28) | `OtpDeliveryProvider` | Disabled by config until chosen; when enabled, same timeout and alarm |
| catalog types (`Address`) | type-only import from `@dabba/contracts` | Compile-time only; no runtime call |
| Consumers: catalog, subscriptions, notifications, orders (via catalog), ops-web, customer/cook/rider apps | They call identity; identity calls none | n/a |

## 6. Non-functional targets
Proposed target (to confirm with Aniruddha/Rahul); sized for 15 cooks / 2,000 subscribers (peak sign-in burst about 400 users within 30 minutes, platform PT-03) and 50 cooks later. Server time, excluding third-party calls unless stated.
| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-006 | OTP: 6 digits CSPRNG, TTL 300 s, 5 attempts, 5 requests/h per phone, 30/h per IP, 30 s cool-down, 10 failures/h then 30 min lock (BR-1 to BR-21); stored hashed; refresh tokens rotating, hashed, device-bound, reuse detected (BR-31 to BR-40); ES256 only (BR-41); 0 OTP/token/phone/address in logs, events, audit (BR-73); ID documents private, audited (BR-56, BR-57); deactivation effective <= 15 s everywhere and immediate locally (BR-43, BR-63); retention per BR-75; every role/status/cook decision audited (BR-71) | Unit, integration and security tests; platform PII leakage test with identity fixtures; security review at M6 |
| REQ-014 (via NFR-006 data integrity) | 0 duplicate `phone_e164` rows over 20 parallel first sign-ins and over any status; deactivated and erased numbers cannot create new accounts | Concurrency test (BR-24), constraint test |
| NFR-009 (supports PT-04, PT-05) | `verify()` p95 <= 5 ms on cache hit, <= 20 ms on miss; `/auth/otp/verify`, `/auth/refresh`, ops writes p95 <= 600 ms, p99 <= 1,500 ms; `GET /users/me` p95 <= 300 ms; `/auth/otp/request` p95 <= 3 s including provider (PT-04 third-party rule); sign-in must not fail while the database is up and a provider channel works; identity adds 0 availability risk to already signed-in users when providers are down | k6 sign-in and authenticated-read scenarios in the M6 load test; component benchmark of `verify()` |
| NFR-001 (supports) | Handles 100 sign-ins/min and 100 authenticated requests/s (PT-03 burst) at 2x launch headroom on 1 vCPU task | Load test M6 |
| NFR-011 (supports) | `preferredLanguage` stored and exposed in `getUser`; validated against `i18n.supportedLocales` | Contract test |
| Delivery of OTP | At least 99% of eligible requests are accepted by a provider (WhatsApp or SMS) when the provider is up; user-visible delivery time is not measurable without receipts (D-2) and is an open metric (OQ-50) | Metric `dabba_identity_otp_requests_total{result}` |

## 7. Configuration
All keys use `defineConfig` (platform 2.19), owner `identity`. R = runtimeEditable (every override is audited by platform; platform requires a `reason` only for `schedule.`, `billing.`, `compensation.` keys). Defaults marked "Proposed default, to confirm" unless stated.
| Key | Purpose | Default | R |
|-----|---------|---------|---|
| `identity.accessTokenMinutes` | Access token life (platform PD-05) | `15` (allowed 5..60) | no |
| `identity.refreshTokenDays` | Refresh token life per rotation (PD-05) | `30` (7..90) | no |
| `identity.sessionAbsoluteMaxDays` | Max session age however often refreshed | `90` | no |
| `identity.maxActiveSessionsPerUser` | Concurrent sessions kept | `5` | R |
| `identity.refreshReuseGraceSeconds` | Retry window for a lost refresh response | `10` | no |
| `identity.principalCacheSeconds` | Max staleness of session/user/role checks in `verify` | `15` (0..60) | R |
| `identity.otpTtlSeconds` | OTP validity (platform section 7) | `300` (60..600) | R |
| `identity.otpMaxAttempts` | Wrong codes per challenge (platform section 7) | `5` (3..10) | R |
| `identity.otpResendCooldownSeconds` | Min gap between OTP requests per phone | `30` | R |
| `identity.otpMaxRequestsPerPhonePerHour` | Hourly cap per phone | `5` | R |
| `identity.otpMaxRequestsPerIpPerHour` | Hourly cap per client IP | `30` | R |
| `identity.otpMaxFailuresPerPhonePerHour` | Failures before lockout | `10` | R |
| `identity.otpLockoutMinutes` | Lockout length | `30` | R |
| `identity.otpProviderTimeoutMs` | Per-channel send timeout | `4000` | no |
| `identity.otpSuppressedDelayMs` | Minimum response time for suppressed requests (BR-9) | `800` | no |
| `identity.otpWhatsappEnabled` | Use WhatsApp for OTP | `true` | R |
| `identity.otpWhatsappTemplateName` | Approved authentication template | unset (required in staging/production) | no |
| `identity.otpSmsEnabled` | Use SMS for OTP/fallback | `false` until a provider exists (OQ-50) | R |
| `identity.otpSmsTemplateId` | Registered SMS template id (DLT) | unset (required when SMS enabled) | no |
| `identity.devFixedOtp` | Fixed code for local/test; start fails in staging/production if set | unset | no |
| `identity.cookIdDocumentTypes` | Accepted ID document types (OQ-22, OQ-53) | `["aadhaar","pan","voter_id","driving_licence","passport"]` | R |
| `identity.idDocumentUploadTtlHours` | Upload ticket validity | `24` | no |
| `identity.getUsersMaxIds` | Max ids per `getUsers` | `500` | no |
| `identity.otpRetentionDays` | OTP challenge retention | `7` | no |
| `identity.sessionRetentionDays` | Session/refresh-token retention after expiry or revocation | `90` | no |
| `identity.idDocumentRetentionDaysAfterOffboarding` | ID file kept after the cook's user is deactivated (legal to confirm, OQ-57) | `365` | no |
Secrets (not config, via `SecretsProvider`): `identity/jwt-signing-keys`, `identity/otp-hmac-key`, `identity/phone-pepper`, `identity/whatsapp-otp-credentials`, `identity/sms-provider-credentials`.
Client-visible keys: none (apps receive `resendAvailableAt` and `expiresAt` in the response).

## 8. Out of scope
- Passwords, social login, biometrics, MFA beyond the OTP, "remember me" choices.
- Changing a phone number, merging accounts (OQ-56); end-user account deletion endpoints (platform: ops-run erase only in Release 1).
- Customer delivery addresses, dietary restrictions, free-trial claim (subscriptions); cook public profile, menu, capacity, geocoding (catalog); notification preferences, device tokens, WhatsApp opt-in (notifications); cook bank details and payout accounts (billing/provider).
- Rider documents, vehicle or employment data, shift rosters (OQ-55, OQ-32); self-service cook sign-up; bulk import of cooks (OQ-22 asks how onboarding scales to 50).
- A role above `ops`, HTTP creation of `ops` users, four-eyes approval of cooks (OQ-54, OQ-46 (platform)).
- Delivery receipts and WhatsApp status webhooks for OTP (notifications owns the webhook, D-2).
- Fine-grained permissions; roles are coarse, resource ownership is each module's job.

## 9. Open questions
Existing: OQ-12 (how the phone is verified: this spec proposes OTP, to confirm), OQ-19 (languages: `preferredLanguage` list from `i18n.supportedLocales`), OQ-22 (cook documents and kitchen checks), OQ-23 (legal review of data protection), OQ-28 (OTP channel: WhatsApp selected, SMS not), OQ-32 (riders: how engaged), OQ-41 (platform) (retention), OQ-46 (platform) (role above ops).

New (identity), range OQ-50 to OQ-59:
| # | Question | Owner | Needed by |
|---|----------|-------|-----------|
| OQ-50 (identity) | OTP delivery. (a) Is WhatsApp authentication-template approval in progress on the same Business account as notifications; which SMS provider and Indian sender/DLT registration will be used (SMS is disabled until chosen)? (b) Confirm the decision that identity delivers OTPs itself (D-1) rather than via notifications, or ask notifications for a user-less `sendTransactionalOtp`. (c) Do we need a delivery-time metric (needs receipts, D-2)? | Aniruddha, backend lead | Before M0 exit (lead time) |
| OQ-51 (identity) | Cook, rider and ops apps receive no OTP and no explanation for an unregistered or not-yet-approved phone (anti-enumeration, D-9). Accept, or show "ask operations" in the app? | Aniruddha, Rahul | Before M1 |
| OQ-52 (identity) | CONTRACT-CHANGE: (1) `User.displayName` is `string | null` (customers have none until they set it); (2) added `IdentityService.listCooks` and events `identity.user.suspended`, `identity.user.reactivated`, `identity.user.roles_changed`, `identity.user.profile_updated`, `identity.cook.kitchen_address_changed`; (3) identity stores the verified kitchen address text while catalog holds the geocoded copy: confirm identity is the source of the text and catalog re-geocodes on the event; (4) `identity.user.created` carries `phoneE164` (`pii: true`) because notifications does not call identity: needs platform review under the event PII rule; (5) `IdentityService.getUser.roles` are effective roles, empty for an unapproved cook | Reconciliation pass (platform, catalog, notifications leads) | Before M1 |
| OQ-53 (identity) | Cook onboarding content (extends OQ-22): accepted ID document types (default list in config), whether storing an Aadhaar scan is permitted and in what form, whether the document number must be captured, what a kitchen check covers (checklist items, photos), and whether approval needs a second ops user (four-eyes, with only three ops users) | Rahul, legal (OQ-23) | Before M1 |
| OQ-54 (identity) | Who creates additional ops users and how often; is the CLI (engineer-run) acceptable in Release 1 (D-14) or does ops need a screen, which needs a role above `ops` (OQ-46 (platform))? | Rahul, User | Before M1 |
| OQ-55 (identity) | Rider onboarding: what is recorded (documents, employment type, OQ-32) and who verifies; spec creates riders with phone and name only; no requirement covers rider registration beyond REQ-030/REQ-031 needing an account, so anything more needs a REQ | Mitul | Before M4 |
| OQ-56 (identity) | Phone number change or lost SIM: not supported in Release 1 (phone immutable, number reserved even when deactivated). Is an ops-assisted change wanted, and how does it interact with the free-trial one-per-phone rule (REQ-014)? | Aniruddha | Before launch |
| OQ-57 (identity) | Retention and erasure (with OQ-23, OQ-41 (platform)): proposed OTP 7 days, sessions 90 days, cook ID file 365 days after the user is deactivated, erased users keep a hashed phone tombstone so the trial rule holds. Needs legal confirmation. CONTRACT-CHANGE request to platform: `ObjectStorage.delete(key)` is required for ID-document purge and erase | Legal, platform lead | Before M6 |
| OQ-58 (identity) | CONTRACT-CHANGE request to platform 2.9: allow an explicit exemption from `@Idempotent()` for credential-bearing POSTs (`/auth/otp/verify`, `/auth/refresh`), because the idempotency record stores response bodies for 72 hours and would persist live tokens (D-10) | Platform lead | Before M0 exit |
| OQ-59 (identity) | Confirm defaults: a user may hold several roles (D-5); a cook may also be a customer (including subscribing to a cook, even themselves: not blocked here, subscriptions/orders decide); access token 15 min, refresh 30 days, absolute 90 days, max 5 sessions | Aniruddha, Rahul | Before M1 |
