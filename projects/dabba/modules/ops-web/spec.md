# Spec: ops-web

- Module ID: MOD-ops-web
- Status: Draft
- Covers: REQ-037, REQ-040, REQ-044, REQ-056, REQ-057, REQ-039, REQ-047, REQ-053, REQ-054 (supports REQ-028, REQ-043, REQ-055)

## 1. Summary
The operations web app (React + Vite single-page app, TypeScript, desktop browsers) for the operations team and finance. It registers cooks, shows the status of every meal for the day, shows and manages problem alerts, lets ops intervene (manual substitution, report cook unavailable, fail a meal), views and adjusts rider routes, lists unreturned steel boxes, and produces and downloads the month-end reconciliation. It contains no business rules: it calls the `/ops/` endpoints of identity, catalog, orders, delivery, billing and notifications and renders their responses. Request and response shapes are cited from those specs, not redefined.

## 2. Public interface
Pages (O-nn); paths under `/api/v1`. All actions require role `ops`; every state-changing POST sends an `Idempotency-Key`.

### O-01 Sign-in and shell
- Type: page. Calls: `POST /auth/otp/request`, `/auth/otp/verify`, `/auth/refresh`, `/auth/logout`, `GET /users/me`.
- Outputs: session; non-`ops` users see "no access".
- Covers: NFR-006.

### O-02 Cooks and registration
- Type: pages (list, detail, register). Calls (identity): `POST /ops/cooks/id-document-uploads`, `POST /ops/cooks`, `GET /ops/cooks`, `GET/PATCH /ops/cooks/{cookId}`, `POST /ops/cooks/{cookId}/kitchen-checks`, `GET /ops/cooks/{cookId}/id-document`, `PUT /ops/users/{userId}/status`; (catalog) `PUT /catalog/ops/cooks/{cookId}/location`, `GET /catalog/ops/cooks`, `GET /catalog/ops/cooks/{cookId}`.
- Outputs: cook checklist: identity registered, ID document recorded, kitchen check recorded, location geocoded, approved, active in catalog.
- Errors: identity `IDN_*`, catalog `CAT_*` shown with field-level messages; `CAT_COOK_INACTIVE`/`location_pending` reason explained.
- Covers: REQ-057.

### O-03 Riders
- Type: pages. Calls: `POST /ops/riders`, `GET /ops/users`, `GET /ops/users/{userId}`, `PUT /ops/users/{userId}/status`, `GET/PUT /delivery/ops/roster`, `GET /delivery/ops/riders/status`.
- Outputs: rider list, roster for the day, rider status (last seen, unsynced count and oldest unsynced mark).
- Covers: REQ-054 (view), REQ-055 (roster input), REQ-057 (neighbour, riders created by ops).

### O-04 Day board
- Type: page. Calls: `GET /orders/ops/board?date&cookId&state&includeHistorical&limit&cursor` (orders 2.5).
- Outputs: `summary`, per-meal rows (state, cook, substitution info, delivery stage and flags), per-cook capacity (declared/assigned/spare); refresh every 30 s while visible.
- Covers: REQ-040, REQ-024 (visibility), REQ-039, REQ-047.

### O-05 Meal detail
- Type: page. Calls: `GET /orders/ops/meals/{mealId}`, `GET /delivery/ops/meals/{mealId}/stages`, `GET /delivery/ops/marks/flagged`, `GET /delivery/ops/marks/{id}/photo-url`.
- Outputs: meal history, ready/picked-up/delivered times with sources and flags, reception photo/receiver name.
- Covers: REQ-040, REQ-038 (view).

### O-06 Alerts inbox
- Type: page. Calls (notifications): `GET /notifications/ops/alerts?status&type`, `GET /notifications/ops/alerts/{alertId}`, `GET /notifications/ops/alerts/summary`, `POST .../ack`, `POST .../resolve`, `GET/PUT /notifications/ops/alert-preferences/me`.
- Outputs: alerts of types `cook_unable`, `no_substitute`, `pickup_late`, `delivery_late`, `rider_offline`, `mark_unsynced` (and delivery's interim conflict use of `mark_unsynced`), with severity, subject link (cook/meal/rider/mark), age, acknowledged-by; header badge with open counts.
- Covers: REQ-039, REQ-047, REQ-053, REQ-054.

### O-07 Interventions
- Type: dialogs. Calls: `POST /orders/ops/substitutions {mealId, toCookId, dishId, reason}`, `POST /orders/ops/cooks/{cookId}/unavailable`, `POST /delivery/ops/meals/{mealId}/fail`, `POST /orders/ops/books/{date}/generate`.
- Outputs: result shown; board refreshed. Required `reason` 5-500 characters.
- Errors: `ORD_*` capacity/diet errors (e.g. no spare capacity, unsafe dish) shown with the server message; candidates come from the orders response (the app never computes candidates).
- Covers: REQ-028, REQ-039, REQ-047.

### O-08 Routes
- Type: page. Calls: `GET /delivery/ops/routes?date`, `PUT /delivery/ops/routes` (typed operations, `If-Match`), `POST /delivery/ops/routes/generate`.
- Outputs: per-rider route (kitchen pickups, drops), `planVersion`, `adjusted`, `plannedStale`; operations: move task to another rider/route, reorder, per delivery 2.9.
- Errors: `DLV_PLAN_NOT_FOUND`; 412 (stale `If-Match`) -> reload and re-apply; operation-specific `DLV_*` errors.
- Covers: REQ-056, REQ-055 (view of proposals).

### O-09 Steel boxes
- Type: page. Calls: `GET /delivery/ops/boxes/unreturned`, `POST/GET /delivery/ops/boxes`, `assign`, `mark-lost` as delivery 2.12-2.13 allow.
- Outputs: unreturned boxes with holder and days out.
- Covers: REQ-037, REQ-035 (view).

### O-10 Month-end reconciliation
- Type: page. Calls (billing): `GET /billing/ops/reconciliation?month&version&live`, `POST /billing/ops/reconciliation/{month}/generate`, `GET /billing/ops/reconciliation/{month}/file?format=csv|xlsx&version`, `GET /billing/ops/exceptions?status&type`, `POST /billing/ops/exceptions/{exceptionId}/resolve`, `POST /billing/ops/razorpay-sync`.
- Outputs: report view (money-in identity, integrity checks, `unexplainedPaise`, provisional flag, versions), file download with the server's `Content-Disposition` name.
- Errors: `BIL_REPORT_NOT_FOUND`, `BIL_MONTH_NOT_STARTED`, `BIL_FORMAT_NOT_ENABLED`.
- Covers: REQ-044, NFR-004, NFR-008.

### O-11 Payouts and ledger (finance view)
- Type: pages. Calls: `GET /billing/ops/payout-runs`, `GET /billing/ops/payout-runs/{runId}`, `POST /billing/ops/payout-runs`, `POST /billing/ops/payouts/{payoutId}/retry`, `GET /billing/ops/ledger?...`, `GET /billing/ops/journals/{journalId}`, `POST /billing/ops/adjustments`.
- Covers: REQ-043 (view of payouts), REQ-041, REQ-042 (view of ledger), NFR-008. Write actions (run payouts, retry, adjustments) are proposed and need confirmation (OQ-153).

## 3. Behaviour rules
- BR-1: Every page and route must require a valid session with role `ops`; otherwise redirect to O-01 or show "no access".
- BR-2: The app must not compute or infer business outcomes (capacity, safety, lateness, fault, money); it displays server fields and server-provided candidate lists only.
- BR-3: Every state-changing POST must send one `Idempotency-Key` per user intent, reused on retry.
- BR-4: Actions that require a `reason` on the server (substitution, fail meal, manual payout run, payout retry, adjustments, report on behalf) must not be submittable without a reason of 5 to 500 characters.
- BR-5: Destructive or financial actions (manual payout run, retry payout, adjustment, mark box lost, fail meal, suspend user) must show a confirmation dialog stating the target and effect before sending.
- BR-6: Cook registration must show a checklist with the status of each step (identity registered, ID document recorded, kitchen check recorded, location geocoded, approved, active in catalog) and must not mark a cook ready until the server reports it.
- BR-7: ID documents and reception photos must be opened only through the server-issued short-lived URLs and never cached or logged by the app.
- BR-8: The day board must show the summary counts returned by the server independently of the current filters and must refresh automatically every 30 seconds (proposed) while the tab is visible, pausing when hidden.
- BR-9: The board must visually and textually distinguish the states `scheduled`, `ready`, `picked_up`, `delivered`, `skipped`, `paused`, `unassigned`, `substituted_out`, `substituted_in`, `not_delivered`, `cancelled`, and rows with delivery flags or late status.
- BR-10: The alerts inbox must poll every 15 seconds (proposed) while visible and show a count badge of open alerts by severity in the shell at all times.
- BR-11: A newly arrived `critical` alert must produce an in-page notice (and optionally a sound) without taking focus; the sound is off by default.
- BR-12: Alert actions are acknowledge and resolve only; the app must not delete alerts; resolve takes an optional note up to the server limit.
- BR-13: Each alert must link to its subject (cook, meal, rider or mark) and display type, severity, businessDate, age and who acknowledged it.
- BR-14: Manual substitution must offer only the cook/dish choices provided by the server for that meal; capacity and diet-safety rejections are shown verbatim from the error and nothing is retried automatically.
- BR-15: Route adjustments must send `If-Match` with the loaded `planVersion`; on 412 the app reloads the plan, tells the user what changed and does not re-send automatically.
- BR-16: The route page must display `adjusted` and `plannedStale` states and the `planVersion`.
- BR-17: The unreturned boxes list must show each box's holder (customer or rider) and days since it left, as returned by the server.
- BR-18: The reconciliation page must show `unexplainedPaise` prominently; a non-zero value must be shown as a failure with the integrity checks and open exceptions listed.
- BR-19: A month that has not ended must be labelled "provisional" per the server flag.
- BR-20: "Generate" creates a new report version only on explicit click and shows the version number; earlier versions remain viewable.
- BR-21: Downloading the file must use the server endpoint and the server's file name; the app must not reformat or generate the report itself (REQ-044: downloadable file produced by the system).
- BR-22: Money is formatted from integer paise without floating-point arithmetic, and is shown with two decimals (`Rs 1,234.50`).
- BR-23: All dates are `BusinessDate` strings in IST; instants are shown in IST with the timezone label.
- BR-24: All tables are server-paged using `limit`/`cursor`; the app must not load unbounded lists.
- BR-25: Every API failure shows the message for its `error.code` and the `traceId`; the app must label stale data with "last updated HH:MM" and offer retry.
- BR-26: No PII (phone, address, document, photo) in logs, analytics or browser storage; session in memory or a secure cookie per platform decision; sign-out clears all caches.
- BR-27: Release 2 pages (fault decisions, compensation views) appear only when the matching flag in `GET /client-config` is on.

## 4. Data contracts
No data owned. Types are generated from the owning modules' OpenAPI: `OpsBoard`, `OpsMealRow`, `Meal`, `Plan`, route operation payloads, `Box`, `Alert`/alert summary, `ReconciliationReport`, `ExceptionView`, `PayoutRunView`, `LedgerEntryView`, cook registration types. Client-only: UI preferences `{date, filters, columns}` in localStorage; session.

## 5. Dependencies
| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|
| identity | `/auth/*`, `/ops/cooks*`, `/ops/riders`, `/ops/users*` | 401 -> sign-in; field errors inline |
| catalog | `/catalog/ops/cooks*` location and list | message for `CAT_*`; retry |
| orders | `/orders/ops/board`, `/meals/{id}`, `/substitutions`, `/cooks/{id}/unavailable`, `/books/{date}/generate` | stale-data label, retry, no automatic retries of interventions |
| delivery | `/delivery/ops/routes`, `roster`, `boxes*`, `riders/status`, `meals/{id}/stages`, `marks/flagged`, `meals/{id}/fail` | 412 handling (BR-15) |
| billing | `/billing/ops/reconciliation*`, `exceptions*`, `payout-runs*`, `ledger`, `journals`, `adjustments`, `razorpay-sync` | per-code message; downloads retry |
| notifications | `/notifications/ops/alerts*`, `alert-preferences/me` | "alerts unavailable" banner (never silent) |
| platform | `/client-config`, error envelope, idempotency, auth | defaults off |

## 6. Non-functional targets
Proposed (to confirm with Rahul and Shatakshi).
| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-001 | Board with 2,000 meals usable: first page <= 2 s at p95, filter/sort <= 1 s | Seed data test (15 cooks / 2,000 subscribers) |
| NFR-005 | An alert raised by the backend is visible in the inbox within 20 seconds (15 s polling + backend latency) | E2E timing test |
| NFR-004 | Money exactly from paise; reconciliation numbers displayed exactly as returned | Unit and snapshot tests |
| NFR-006 | Role gate, no PII in logs/storage, presigned URLs only for documents and photos | Security review, tests BR-1/7/26 |
| NFR-008 | Every ops write action carries a reason where required and is traceable server-side | E2E tests, audit check |
| NFR-009 | Availability follows static hosting (CloudFront) targets in platform; app load <= 3 s on office broadband | Synthetic check |
| NFR-011 | Languages for ops-web TBD (OQ-152); all strings keyed | i18n lint |

## 7. Configuration
| Name | Purpose | Default |
|------|---------|---------|
| `VITE_API_BASE_URL` | Backend URL per environment | per environment |
| `poll.boardSeconds` | Day board refresh | 30 |
| `poll.alertsSeconds` | Alerts inbox refresh | 15 |
| `ui.criticalSound` | Sound on critical alert | off |
| `ui.pageSize` | Table page size within server limits | 100 |
| Flags from `GET /client-config` | Release 2 pages | off |

## 8. Out of scope
Any server-side rule; creating ops users (CLI in release 1, identity OQ-54); customer or cook support tooling beyond the listed pages; editing cook menus, prices or capacity on behalf of a cook (no REQ); editing bank accounts (billing OQ-104); ratings moderation; analytics dashboards; mobile layout (desktop only); realtime push to the browser.

## 9. Open questions
- OQ-150 (ops-web): Which pages are needed on day one? Cook registration, day board, alerts, routes and unreturned boxes trace to REQs; payouts and ledger pages (O-11) and the riders page (O-03) are proposed support pages. Confirm or cut.
- OQ-151 (ops-web): How many ops users and which screens do finance and ops each use (OQ-17)? Is a separate finance role needed (platform OQ-46, billing OQ-105)?
- OQ-152 (ops-web): Which languages for ops-web (OQ-19)? English only is assumed.
- OQ-153 (ops-web): May ops trigger money actions (manual payout run, retry, adjustments)? Maker-checker or finance-only (billing OQ-105)? Until answered, O-11 write actions stay disabled by flag.
- OQ-154 (ops-web): How should ops be alerted if nobody is looking at the inbox? Notifications OQ-112 proposes WhatsApp to an ops list; the app only has polling and an optional sound.
- OQ-155 (ops-web): Accessibility standard and supported browsers.
- OQ-156 (ops-web): Does ops need to see customer contact details (to call a customer) or only the rider's (identity decides what `/ops/users/{id}` returns)? Delivery exposes first name only to riders.
- OQ-157 (ops-web): Is there an ops need for a "what customers see" view or a cook's menu/capacity view (support questions)? No REQ.
- Carried: OQ-16, OQ-17 (alert thresholds), OQ-08 (compensation and fault, Release 2), OQ-22 (cook onboarding scale: a 50-cook phase may need bulk tools).
