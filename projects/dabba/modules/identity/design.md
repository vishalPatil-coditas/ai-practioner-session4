# Design: identity

- Module ID: MOD-identity
- Status: Draft
- Covers: REQ-014, REQ-057, NFR-006

Conventions: `Instant`, `BusinessDate`, `Id<'xxx'>`, `Role`, `Principal`, `Actor`, error envelope, `@Roles/@Public/@AnyRole`, `@Idempotent`, `UnitOfWork`, `EventBus`, `AuditLog`, `ConfigService`, `ObjectStorage`, `SecretsProvider`, PII registry are the platform contracts (modules/platform/spec.md) and are not redefined here. Items labelled "Proposed default, to confirm" are configuration values, not silent assumptions.

## 1. Purpose and boundaries
identity answers three questions for the rest of the system: who is this caller (authentication and sessions), what may they do at a coarse level (roles and account status), and is this cook allowed to operate (ops-led registration, REQ-057). It also guarantees one account per verified phone number (REQ-014).

Owns:
- User accounts keyed by a unique normalised phone (`phoneE164`), account status (`active | suspended | deactivated`), display name, preferred language (platform's `user.locale`).
- Phone OTP sign-in, including delivery of the OTP (WhatsApp authentication template, SMS fallback) through an identity-owned provider port.
- Sessions: short-lived access token (JWT) plus rotating refresh token; logout; revocation on deactivation.
- Implementation of platform `TOKEN_VERIFIER` (`TokenVerifier.verify` -> `Principal`).
- Roles: `customer`, `cook`, `rider`, `ops`; a user may hold several (decision D-5).
- Cook registration record: ID document reference, kitchen check records, approval, suspension, reinstatement. Rider creation by ops. User suspension, deactivation, reactivation by ops.
- `IdentityService` functions other backend modules call (`getUser`, `getUsers`, `getCook`, plus `listCooks`), and the `identity.*` events.
- Registration of identity's personal data and retention with the platform PII registry; audit entries for every role, status and cook-registration decision.

Does NOT own:
- Roles' business meaning, resource ownership checks (each module returns 404 for another user's resource), cook public profile, menu, capacity, geocoded location (catalog), free-trial claim and its uniqueness (subscriptions, keyed by `phoneE164` from `getUser`), notification delivery and preferences (notifications), customer delivery addresses and dietary data (subscriptions), bank details of cooks (held by the payout provider, billing, A-23).
- Platform-level guards, rate limiting middleware, secrets and object storage primitives (platform); identity only uses them.
- The cook's first menu (A-22 lists it as part of onboarding; it is catalog's, done by the cook or by ops through catalog).

## 2. Context
```mermaid
flowchart LR
  CA[customer-app] -->|/auth, /users/me| ID
  KA[cook-app] -->|/auth, /users/me| ID
  RA[rider-app] -->|/auth, /users/me| ID
  OW[ops-web] -->|/auth, /users/me, /ops/cooks, /ops/riders, /ops/users| ID

  subgraph ID[identity]
    AUTH[AuthController]
    OTP[OtpService]
    SES[SessionService + TokenService]
    TV[IdentityTokenVerifier]
    USR[UserService + RoleService]
    COOK[CookRegistrationService]
    OPS[OpsUserAdminService]
    FAC[IdentityService facade]
  end

  PLT[platform: guard, UnitOfWork, EventBus, AuditLog, Config, ObjectStorage, Secrets, PII registry] --> TV
  ID --> PLT
  OTP -->|OtpDeliveryProvider port| WA[WhatsApp Business API<br/>authentication template]
  OTP -->|fallback| SMS[SMS provider, TBD]
  CAT[catalog] -->|getCook, getUser, listCooks| FAC
  SUB[subscriptions] -->|getUser| FAC
  ID -. events .-> NOT[notifications]
  ID -. events .-> CAT
```
Solid arrows are code or network dependencies. Dotted arrows are domain events (consumers subscribe; identity never calls them). The platform guard calls `TOKEN_VERIFIER` on every authenticated request. Per the contracts catalogue, other modules never read identity's tables.

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| `AuthController` | `/auth/otp/request`, `/auth/otp/verify`, `/auth/refresh`, `/auth/logout`; cookie handling for `client: 'web'` (ops-web) |
| `OtpService` | Generate, store (HMAC only), rate-limit, supersede, verify OTP challenges; counts failures; decides eligibility per app (anti-enumeration) |
| `OtpDeliveryProvider` (port) + `WhatsAppOtpAdapter`, `SmsOtpAdapter`, `FixedOtpAdapter` (local/test only) | Send the code; owned by identity (D-1) |
| `TokenService` | Signs and parses ES256 JWT access tokens from a key set in `SecretsProvider`; key rotation |
| `SessionService` | Create session, rotate refresh tokens, reuse detection and grace, device binding, max sessions, revoke one or all |
| `IdentityTokenVerifier` | Implements `TokenVerifier`; signature + expiry, then session/user/role revalidation from an in-process cache (15 s) |
| `UserService` / `RoleService` | Account create-or-get by phone (race-safe), profile, effective-role computation, status transitions |
| `CookRegistrationService` | Register cook (new or existing user), kitchen checks, approval, suspension, reinstatement, ID document tickets and viewing |
| `OpsUserAdminService` | User search, suspend/reactivate/deactivate, role revoke, rider creation, last-ops and self-change guards |
| `IdentityService` (facade) | `getUser`, `getUsers`, `getCook`, `listCooks` for other modules |
| `IdentityEvents` | Builds and publishes `identity.*` events with JSON Schemas |
| `PrivacyHandlers` | PII registry registration, export, erase, retention jobs |
| `BootstrapCli` | Creates the first (and further) ops user; there is no HTTP path to create an `ops` user in Release 1 (D-14) |

## 4. Data model
PostgreSQL schema `identity` (PD-10: Kysely, forward-only migrations in `modules/identity/migrations`). Timestamps `timestamptz`; IDs are application-generated (`usr_`, `ses_` from the platform registry; `otc_` OTP challenge, `kch_` kitchen check, `upl_` document upload ticket are added by this module through the registry file). No other module reads or writes these tables.

| Table | Columns (PK in bold) | Constraints and notes | Retention |
|-------|---------------------|-----------------------|-----------|
| `user` | **user_id** (`usr_`), phone_e164 text not null, display_name text null (1..100), preferred_language text not null default `'en'`, status text not null check in (`active`,`suspended`,`deactivated`), status_reason text null (<= 500), status_changed_at, phone_verified_at null, created_via text check in (`self_signup`,`ops_cook_registration`,`ops_rider_creation`,`bootstrap`), created_at, updated_at, version int not null default 1 | `UNIQUE (phone_e164)` over all rows regardless of status (REQ-014); phone_e164 matches `^\+91[6-9][0-9]{9}$` or the tombstone form `erased:<64 hex>`; `version` is the ETag | Row kept; erased by anonymisation (section 7) |
| `user_role` | **(user_id, role)**, role check in (`customer`,`cook`,`rider`,`ops`), granted_at, granted_by text (`usr_` id or `system`) | Holds granted roles. Effective roles (what `getUser` and `Principal` expose) = granted roles, except `cook` counts only while `cook_profile.registration_status = 'approved'` | With user |
| `cook_profile` | **user_id** (= cookId), registration_status check in (`pending`,`approved`,`suspended`), suspension_cause null check in (`ops_decision`,`account_status`), kitchen_address jsonb not null (`Address` without `geo`: line1, line2?, landmark?, area, city, pincode), id_document_type text not null, id_document_key text null, kitchen_checked_at timestamptz null (checked_at of the latest `passed` check), approved_at, approved_by, suspended_at, registered_by, created_at, updated_at, version int | Exactly one row per cook-role user. `suspension_cause` is non-null iff status = `suspended` | While registered plus `identity.idDocumentRetentionDaysAfterOffboarding` (365) for the document file |
| `kitchen_check` | **kitchen_check_id** (`kch_`), cook_id fk, checked_at timestamptz not null (<= now), outcome check in (`passed`,`failed`,`needs_follow_up`), notes text null (<= 2000), recorded_by (`usr_`), recorded_at | Append-only (no update, no delete); several per cook | With cook_profile |
| `document_upload` | **upload_id** (`upl_`), object_key text unique, content_type, issued_to (`usr_` of the ops user), issued_at, expires_at (issued_at + 24 h), consumed_at null | A ticket is consumed by at most one registration or PATCH, by the same ops user | 30 days after expiry |
| `otp_challenge` | **challenge_id** (`otc_`), phone_e164, app check in (`customer`,`cook`,`rider`,`ops`), code_hmac bytea null (null when `suppressed`), status check in (`sending`,`sent`,`consumed`,`expired`,`burned`,`superseded`,`send_failed`,`suppressed`), channel null check in (`whatsapp`,`sms`), provider_message_id null, attempts int default 0, max_attempts int, created_at, expires_at, ip_hash text | Index (phone_e164, created_at desc). `suppressed` rows look like real ones to the client (D-9) | `identity.otpRetentionDays` (7), then deleted |
| `otp_rate_bucket` | **bucket_key** (`phone:<e164>` or `ip:<hmac>`), window_start, request_count int, failure_count int, locked_until null | Fixed 60-minute window from the first counted request; reset when `now >= window_start + 1 h` | Deleted 2 days after window_start |
| `session` | **session_id** (`ses_`), user_id fk, app, client check in (`mobile`,`web`), device_id text, created_at, last_refreshed_at, expires_at (current refresh-token expiry), absolute_expires_at (created_at + `identity.sessionAbsoluteMaxDays`), revoked_at null, revoke_reason null check in (`logout`,`deactivated`,`suspended`,`role_removed`,`refresh_reuse`,`device_mismatch`,`max_sessions`,`erased`) | Index (user_id) where revoked_at is null | `identity.sessionRetentionDays` (90) after expiry or revocation |
| `refresh_token` | **token_hash** bytea (SHA-256 of the opaque token), session_id fk, issued_at, expires_at, used_at null, replaced_by_hash null | Token plaintext is never stored. 256-bit random, so a fast hash is sufficient | With session |

Ownership of personal data (registered with the platform PII registry, spec section 2.24): `user.phone_e164` (contact), `user.display_name` (contact), `cook_profile.kitchen_address` (location), `cook_profile.id_document_key` plus the stored file (identity_document), `kitchen_check.notes` (other), `otp_challenge.phone_e164` (contact), `otp_challenge.ip_hash` and `session.device_id` (other, pseudonymous).

Secrets held in `SecretsProvider`, never in the database or config: `identity/jwt-signing-keys` (ES256 key set), `identity/otp-hmac-key`, `identity/phone-pepper` (HMAC key for tombstones and IP hashes), `identity/whatsapp-otp-credentials`, `identity/sms-provider-credentials`.

## 5. Key flows

### 5.1 Customer sign-in (first time and returning)
1. App calls `POST /auth/otp/request` `{phone, app:'customer'}` with an `Idempotency-Key`. identity normalises the phone (`normalisePhone`), runs rate-limit and cool-down checks, creates `otp_challenge` (status `sending`, HMAC of the code), commits, then sends the code outside any transaction (WhatsApp, fallback SMS), then marks `sent`. Response `202 {challengeId, expiresAt, resendAvailableAt, channel}`.
2. App calls `POST /auth/otp/verify` `{challengeId, code, deviceId}`. One transaction: lock the challenge, compare, then `INSERT ... ON CONFLICT (phone_e164) DO NOTHING` the user (customer role, `created_via=self_signup`) and select it (REQ-014: two concurrent first sign-ins produce one account), create the session and refresh token, publish `identity.user.created` (first time), commit. Response carries the tokens and `isNewUser`.
3. Error paths: wrong code increments `attempts`; the 5th wrong attempt burns the challenge (`IDN_OTP_ATTEMPTS_EXCEEDED`); 10 failures per phone per hour lock the phone 30 minutes (`IDN_OTP_LOCKED`); expired code `IDN_OTP_EXPIRED`; deactivated or suspended account `IDN_ACCOUNT_DEACTIVATED` / `IDN_ACCOUNT_SUSPENDED` only after the code is proven. Failure counters are committed before the error is thrown (the handler returns a result and the controller throws after the transaction commits, otherwise `@Transactional` would roll the counters back).

### 5.2 Cook / rider / ops sign-in (no self-registration)
Same as 5.1 with `app:'cook'|'rider'|'ops'`, except at request time: the OTP is sent only if a user with that phone exists, is `active`, and holds the matching effective role (for cook: `approved`). Otherwise a `suppressed` challenge is stored, nothing is sent, the response is identical and padded to `identity.otpSuppressedDelayMs` (800 ms), so a caller cannot learn which phones are registered (D-9). At verify, a suppressed challenge fails like a wrong code.

### 5.3 OTP delivery and fallback
`OtpDeliveryProvider.send` is tried in this order: requested channel (default `whatsapp`), then `sms` if enabled. A synchronous provider rejection, timeout (`identity.otpProviderTimeoutMs` 4000 each) or "recipient not on WhatsApp" error triggers the fallback automatically; the client can also ask for `channel:'sms'` on a resend after the cool-down. If every enabled channel fails: challenge `send_failed`, response 503 `IDN_OTP_DELIVERY_FAILED` (retryable; this failure does not start the 30 s cool-down). Delivery receipts are not used for fallback (the WhatsApp status webhook belongs to notifications; see D-2).

### 5.4 Authenticated request
Platform guard -> `TokenVerifier.verify(bearer)`: check ES256 signature, `iss`, `aud`, `exp` (using `Clock`); look up (cache 15 s) the session, its user, effective roles; reject if the session is revoked or past its absolute expiry, the user is not `active`, or there is no effective role. Principal roles come from the database, never from the token. Typical cost: zero queries on a cache hit, one indexed join on a miss.

### 5.5 Refresh with rotation and reuse detection
`POST /auth/refresh {refreshToken, deviceId}`: look up by SHA-256 hash with `FOR UPDATE`. Unused and valid: mark `used_at`, insert a child token, return a new pair (access 15 min, refresh up to 30 days, clamped to the session's absolute expiry). Already used within `identity.refreshReuseGraceSeconds` (10) and same `deviceId`: this is a lost response being retried; issue a new child and mark the previously issued child used. Already used after the grace, or `deviceId` differs: treat as theft, revoke the whole session (`refresh_reuse` / `device_mismatch`), write audit `identity.session.refresh_reuse_detected`, return 401 `IDN_REFRESH_REUSED`; the user signs in again. Revocation commits before the error is thrown. Web clients: refresh token in `HttpOnly; Secure; SameSite=Strict` cookie `dabba_rt` (path `/api/v1/auth`), access token held in memory by ops-web.

### 5.6 Ops registers and approves a cook (REQ-057, A-22)
1. Ops asks `POST /ops/cooks/id-document-uploads` for an upload ticket, uploads the scan straight to the private bucket with the presigned URL.
2. Ops calls `POST /ops/cooks` with phone, name, kitchen address, ID document type, `uploadId`, optionally a first kitchen check. identity creates (or finds by phone) the user, adds the granted `cook` role, creates `cook_profile` status `pending`, consumes the ticket, writes audit `identity.cook.registered`, publishes `identity.user.created` if the user is new. A pending cook cannot sign in to the cook app and holds no effective `cook` role.
3. After the visit, ops records `POST /ops/cooks/{cookId}/kitchen-checks` (outcome `passed|failed|needs_follow_up`, date, notes).
4. Ops approves with `PATCH /ops/cooks/{cookId}` `{registrationStatus:'approved'}` (If-Match). Allowed only if the latest kitchen check is `passed`, an ID document is on file, and the user is `active` (else `IDN_COOK_APPROVAL_REQUIREMENTS_UNMET`). Effects in one transaction: status `approved`, `kitchen_checked_at`, audit `identity.cook.approved`, events `identity.cook.approved` and `identity.user.roles_changed`. Catalog then creates the cook's public profile; ops geocodes the location in catalog (`PUT /catalog/ops/cooks/{cookId}/location`).
5. Suspension (`approved -> suspended`, reason required) or reinstatement (`suspended -> approved`, reason required, only when `suspension_cause = ops_decision`) use the same PATCH. Suspension publishes `identity.cook.suspended`; the cook's effective role disappears within 15 s on every instance.

### 5.7 Deactivating a user (ops)
`PUT /ops/users/{userId}/status {status, reason}` (If-Match). One transaction: set status, revoke every session (`deactivated` or `suspended`), if the user has a cook profile set it to `suspended` with `suspension_cause = account_status` (when it was `approved`), write audit `identity.user.status_changed` (and `identity.cook.suspended`), publish `identity.user.deactivated` (or `.suspended`) and `identity.cook.suspended`. Reactivation (`-> active`) restores cooks suspended with cause `account_status` to `approved` and publishes `identity.user.reactivated` and `identity.cook.approved` with `reinstated:true`. The phone stays reserved: a deactivated account blocks creation of a second account for the same number (REQ-014; closes the "deactivate then re-register for another free trial" route).

### 5.8 Provider outage
If WhatsApp is down and SMS is disabled or down, new sign-ins fail with 503; existing sessions keep working (verification touches only the database). Refresh tokens last 30 days so a one-day outage does not log people out. Alarm: provider failure ratio above 10% for 10 minutes.

## 6. Design decisions
| ID | Decision | Options considered | Choice | Rationale |
|----|----------|--------------------|--------|-----------|
| D-1 | Who delivers OTPs | (A) identity owns an `OtpDeliveryProvider` port with WhatsApp and SMS adapters; (B) identity calls `NotificationsService.sendMessage` | A (Proposed default, to confirm) | Notifications depends only on platform and is built in parallel; `sendMessage` needs a `recipientUserId` and a new customer has no user yet; OTP is auth-critical, so sign-in must not depend on notification queues, opt-in rules or alert logic; plan.md draws no identity -> notifications edge. Cost of A: a thin second WhatsApp client (same Business account, own credentials and template) duplicated in identity. Alternative B stays possible later if notifications exposes a user-less `sendTransactionalOtp` (open question OQ-50 (identity)) |
| D-2 | When to fall back to SMS | Auto on synchronous failure; also on missing delivery receipt; only on user request | Auto on synchronous failure or timeout, plus user-requested `channel:'sms'` on resend | The WhatsApp delivery-status webhook is owned by notifications, so identity cannot observe receipts without a cycle; user-initiated SMS covers the silent-failure case |
| D-3 | OTP at rest | Plain; HMAC-SHA256 with server key | HMAC (key `identity/otp-hmac-key`, input `challengeId:code`), constant-time compare | A database leak must not reveal live codes; 6-digit space is small, so the key matters |
| D-4 | Token format and revocation | Opaque random tokens with DB lookup each call; JWT only (no revocation); JWT + short DB-revalidation cache | JWT (ES256, 15 min) + session/user/role revalidation with a 15 s in-process cache | Fast (no query on cache hit), asymmetric keys can later let another service verify, and deactivation still bites within 15 s. Roles are not in the token so a role or cook-status change needs no re-login |
| D-5 | One user, several roles? | One account per role (same phone twice); one account with a role set | One account per phone with a role set; any non-empty combination (Proposed default, to confirm, OQ-59) | REQ-014 requires one account per phone. A cook who also orders lunch, an ops user testing the customer app, a rider who is also a customer are all realistic. `customer` is self-granted at first customer-app sign-in; `cook`, `rider`, `ops` only by ops or the bootstrap CLI |
| D-6 | Cook role while not approved | Cook can sign in and see "pending"; cook role present only when approved | Effective `cook` role only when `approved`; pending or suspended cooks cannot sign in to the cook app | Keeps the guard coarse and safe: every cook endpoint in catalog and orders is then automatically closed to unapproved and suspended cooks without each module re-checking |
| D-7 | What `suspended` means | Per-role suspension; account-level | User `status` is account-level (all roles, all sessions). Cook suspension is a separate `registration_status` that removes only the cook role | Matches the contract (`status` in `getUser`, `registrationStatus` in `getCook`); an account-level change cascades to the cook profile with cause `account_status` so catalog has one source of truth |
| D-8 | Phone reuse after deactivation | Free the number; keep it reserved | Keep reserved; `phoneE164` immutable in Release 1 (OQ-56) | Prevents deactivate-and-re-register to get another free trial (REQ-014, G-7). Changing a number is a manual ops-assisted decision not designed here |
| D-9 | Account enumeration | Tell the user "not registered"; stay silent | For `cook|rider|ops` apps, silently suppress sending and answer identically (delay-padded); customer app sends to any phone | Registered cooks and ops staff are a small, guessable set; also avoids paying for OTP messages to unregistered numbers (OQ-51 (identity) on UX) |
| D-10 | Credential endpoints and idempotency | Mark `verify` and `refresh` `@Idempotent()`; do not | Not idempotent via the platform record; `otp/request` IS `@Idempotent()` | Platform stores response bodies for 72 hours; storing live tokens there would be a credential leak. A lost verify response means requesting a new OTP; a lost refresh response is covered by the 10 s grace (CONTRACT-CHANGE requested, OQ-58 (identity)) |
| D-11 | Refresh tokens | Static long-lived; rotating without reuse detection; rotating with reuse detection and grace | Rotating, hashed, bound to `deviceId`, reuse detection, 10 s grace, 90-day absolute cap, max 5 sessions | PD-05 asks for rotating tokens bound to device/session; grace stops mobile retries logging users out; the cap bounds a stolen token's life |
| D-12 | Cook identity document | Store the document number; store file only | Store the scanned file in the private bucket (`cook_id_document`) and only a reference and document type in the database; never the number | Data minimisation (A-23, NFR-006); Aadhaar-number handling restrictions are a legal question (OQ-23, OQ-53 (identity)). Ops views the file through a 5-minute presigned URL and every view is audited |
| D-13 | Kitchen address ownership | Identity holds nothing; identity holds the verified text; catalog only | Identity stores the verified kitchen address text recorded at registration (no coordinates) and returns it from `getCook`; catalog owns the geocoded location | Contract says identity stores raw text and catalog owns the geocode. A duplicate exists in catalog's profile; `identity.cook.kitchen_address_changed` tells catalog to re-geocode (CONTRACT-CHANGE, OQ-52 (identity)) |
| D-14 | Creating ops users | HTTP endpoint for ops to add ops; CLI only | CLI only in Release 1 | Avoids ops privilege escalation with no role above ops (OQ-46 (platform)); three ops users, rarely changed. OQ-54 (identity) |
| D-15 | Phone lock / rate limit storage | Redis; PostgreSQL | PostgreSQL fixed-window buckets (`otp_rate_bucket`) | PD-03 spirit: no extra infrastructure; volume is tiny; platform HTTP rate limit sits in front |
| D-16 | Provider call vs transaction | Send inside the transaction; outside | Outside: commit challenge, send, commit result | Platform rule: no transaction held across external calls. A crash between steps leaves a `sending` challenge that simply expires |

## 7. Cross-cutting concerns
- Security (NFR-006): OTP hashed, 6 digits from a CSPRNG, TTL 300 s, 5 attempts, per-phone and per-IP caps, lockout; ES256 only (reject `alg` none/HS256); refresh tokens hashed; cookie flags for web; ID documents private, presigned, audited; no OTP, token, phone or address in logs, events (except the flagged `phoneE164` on `identity.user.created`), audit before/after (redacted by the platform PII registry), or error bodies; `DevTokenVerifier` and `identity.devFixedOtp` are refused in staging and production (start-up check, same rule as platform BR-29).
- Privacy: registered fields and retention in section 4; `export(userId)` returns profile, roles, cook profile, session metadata, kitchen checks; `erase(userId)` anonymises: display name null, phone replaced by tombstone `erased:<HMAC>` (keeps uniqueness so the free-trial rule cannot be bypassed), status `deactivated`, sessions revoked, OTP rows deleted, kitchen address nulled, ID document reference nulled and file deletion requested (needs `ObjectStorage.delete`, see OQ-57 (identity)); it reports under `retained` the tombstone ("phone uniqueness for REQ-014, until legal review OQ-23/OQ-41 (platform)").
- Observability: metrics `dabba_identity_otp_requests_total{channel,result}`, `dabba_identity_otp_send_duration_seconds{channel}`, `dabba_identity_otp_fallback_total`, `dabba_identity_otp_verify_total{result}`, `dabba_identity_otp_lockouts_total`, `dabba_identity_refresh_total{result}`, `dabba_identity_refresh_reuse_detected_total`, `dabba_identity_token_verify_total{result}`, `dabba_identity_principal_cache_total{result}`; logs carry `userId`, `sessionId`, `challengeId` only. Alarms: OTP provider failure ratio > 10% for 10 minutes; any `refresh_reuse_detected` spike (> 5 in 10 minutes); lockouts > 20 in 10 minutes.
- Error handling: all errors use the platform envelope with `IDN_*` codes declared by `defineErrors('IDN', ...)`; messages are English and never reveal whether a phone exists on the OTP path.
- Performance: `verify` needs no external call; p95 targets in spec section 6. Outbound OTP send is the only slow path (bounded by 2 x 4 s worst case, p95 target 3 s).
- Configuration: every threshold is a `identity.*` key (spec section 7); rate-limit and TTL keys are runtime-editable (audited by platform) so ops can tighten them during an attack.
- Client contract (rider-app and others): an expired access token plus no network must NOT clear the session; the app keeps the refresh token and refreshes when online. Offline marks carry device time (delivery, NFR-002) so a late refresh never loses them.

## 8. Risks and open questions
| Risk | Impact | Mitigation |
|------|--------|-----------|
| WhatsApp authentication template approval and Indian SMS sender/DLT registration have external lead time (OQ-28, PD-05) | No one can sign in at staging or launch | Submit template and SMS registration at M0 start (task T-identity-033); `FixedOtpAdapter` for local/test only; SMS fallback disabled by config until a provider exists |
| OTP pumping (attacker triggers messages to cost money or harass) | Cost, provider block | Per-phone 5/h, per-IP 30/h, cool-down 30 s, platform IP limit, suppression for non-customer apps |
| Mobile carriers share IPs (CGNAT), so the per-IP cap could block real users | Legit customers locked out | Cap is 30/h and runtime-editable; per-IP counts requests only, not failures |
| A stolen refresh token | Account takeover for up to 90 days | Rotation + reuse detection + device binding + absolute cap; max 5 sessions; deactivation revokes all |
| 15 s stale window after deactivation on other instances | A deactivated user may act for up to 15 s | Accepted; same-instance invalidation is immediate; value is configurable (`identity.principalCacheSeconds`) |
| Event `identity.user.created` carries `phoneE164` (needed by notifications, which does not call identity) | Personal data in the outbox (14 days) | Field flagged `pii: true`, needs platform review (OQ-52 (identity)); retention 14 days via outbox sweep |

Open questions: see spec.md section 9 (OQ-50 to OQ-59 (identity)); existing OQ-12 (phone verification: answered here by OTP, to confirm), OQ-22 (cook documents), OQ-23, OQ-28, OQ-32, OQ-46 (platform), OQ-41 (platform).
