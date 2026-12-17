# Module specs: cross-module review items

- Produced by `/module-specs dabba` on 2026-12-17. Status: for human review before `/module-test-cases`.
- All twelve modules now have `design.md`, `spec.md`, `tasks.md` in `modules/<slug>/`.
- Backend modules (platform, identity, catalog, subscriptions, orders, delivery, billing, notifications) were written in parallel against an agreed interface catalogue, then checked mechanically: every plan REQ/NFR appears in the owning spec and tasks; every cross-module function exists in its owner's spec; every consumed event exists in its publisher's spec (one fixed, see "Fixed during review").
- The four apps (customer-app, cook-app, rider-app, ops-web) were written afterwards against the real backend specs.
- Open question ranges: platform 40-47, identity 50-59, catalog 60-69, subscriptions 70-79, orders 80-89, delivery 90-99, billing 100-109, notifications 110-119, customer-app 120-127, cook-app 130-135, rider-app 140-147, ops-web 150-157.
- Every numeric target in the specs is a "Proposed target/default, to confirm" (the user deferred numeric targets to this step, A-29).

## Fixed during review
- notifications consumed a non-existent `identity.user.updated`; it now consumes identity's `identity.user.profile_updated` and `identity.user.roles_changed`.
- delivery now lists `NotificationsService.resolveOpsAlert` (added by notifications) as a call, to close late/offline alerts.

## Needs a decision or a spec edit (owner in brackets)
1. **Platform edits requested by other modules** [platform]
   - Idempotency exemption for endpoints that dedupe themselves or return secrets: identity `/auth/otp/verify` and `/auth/refresh` (identity OQ-58), delivery `POST /delivery/rider/marks` (delivery OQ-96).
   - `ObjectStorage.delete` for ID-document purge and erasure (identity OQ-57).
   - New ID prefixes: identity `otc`, `kch`, `upl`; catalog `rtg`; orders `sbr`, `rpt`; notifications `dvc`; billing `dep`, `crl`, `out`, `jrn`, `rfd`, `cmp`, `bnk`, `prn`, `rcn`, `exc`, `mad`.
   - Registry conflict: platform reserves `cok` for a cook profile, but the catalogue (and identity, catalog, orders, billing, delivery) use the cook's `usr_` id as `cookId`. Pick one and delete the other (catalog OQ-60).
   - `lat`/`lng` added to the log-redaction list (catalog OQ-66); i18n namespace `notifications` (notifications OQ-116); webhook raw-body and rate-limit support (notifications OQ-110).
   - PII in an event: `identity.user.created` carries `phoneE164` (so notifications does not call identity), and `subscriptions.delivery.redirected` carries an address. Needs platform privacy review (notifications OQ-113, subscriptions OQ-79).
2. **identity** [identity]: expose the raw kitchen address and publish `identity.cook.approved` (catalog depends on both). `User.displayName` is nullable (customers have no name yet).
3. **orders** [orders]
   - Subscriptions asks orders to also consume `subscriptions.subscription.activated`, `subscriptions.dish_selection.changed` and `subscriptions.dietary.updated` (subscriptions OQ-76). Orders consumes only `activated` and compensates with a 15-minute refresh of open books. Decide which is intended.
   - `orders.meal.substituted.mealId` is the NEW substitute meal and `originalMealId` is added; delivery re-reads meals with `getMeal`, so this is consistent, but delivery's BR text should confirm it.
   - Payloads: `delivery.meal.*` and `orders.meal.cancelled` must include `mealId`; `delivery.meal.delivered` needs `{mealId, cookId, customerId, date, deliveredAt}` for Release 2 ratings (catalog OQ-67).
4. **billing** [billing]: subscriptions asks for `createPaymentOrder` idempotent per `referenceId`, `capturedAt` on `billing.payment.captured`, `isTrial` on `recordMealOutcome`, and a refund path for payments that arrive after the deadline (subscriptions OQ-72/75). Billing's spec mentions `isTrial`, `reverseMealOutcome` and `cashPaise`/`creditApplied`; confirm each request is fully met. Billing cannot alert ops (no finance alert type), so it publishes `billing.exception.raised` and exposes a list endpoint.
5. **delivery** [delivery, notifications]: extra mark type `delivery_failed` (no REQ), alert types `mark_conflict` and `route_generation_failed` (interim: `mark_unsynced` with `params.kind='conflict'`), heartbeat endpoint (supports REQ-054).
6. **Requirements gaps found by the specs** [user / Aniruddha]
   - No admission control: nothing stops more subscribers than a cook's capacity; oversubscription surfaces only as `unassigned` meals (orders OQ-83). Needs a REQ.
   - No owner for saved customer addresses (catalog OQ-65, customer-app OQ-121). Needs a REQ if wanted.
   - Customer-facing notices (receipts, skip confirmations, delivery status) have no REQ (customer-app OQ-124, OQ-126).
   - Cook payout for late-skipped and substitute meals is open (OQ-04, OQ-06, OQ-34); billing carries explicit policy flags with proposed defaults.
7. **Screens/behaviour without a REQ (proposed, flagged in the specs)**: customer-app S-10 per-day dish choice and S-14 notification setup; rider-app R-08 failed delivery; ops-web O-03 riders page and O-11 payouts/ledger pages and money write actions.

## Open questions that block build (from the specs)
OQ-19 (local language) before M1; OQ-18/OQ-11 (payment provider, commission rate) before M2; OQ-33 (renewal), OQ-12 (trial), OQ-20 (city, delivery-time limit); OQ-16/OQ-17 (offline and lateness thresholds), OQ-14 (box deposit) before M4; OQ-34 (cook payout rules) before M5; OQ-36 (CI provider and repo host) before M0. Late-pickup and offline alerts stay off until `delivery.pickupLateMinutes` and `delivery.offlineAlertMinutes` are set (proposed start 20 minutes each).

## Next step
Review the specs and the items above, then run `/module-test-cases dabba`.
