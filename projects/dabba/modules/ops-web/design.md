# Design: ops-web

- Module ID: MOD-ops-web
- Status: Draft
- Covers: REQ-037, REQ-040, REQ-044, REQ-056, REQ-057, REQ-039, REQ-047, REQ-053, REQ-054 (supports REQ-028, REQ-055, REQ-043)

## 1. Purpose and boundaries
**Owns:** the operations web app (React + Vite SPA, TypeScript, desktop browsers) used by Rahul's team and finance: cook registration, the day board of every meal's status, the alerts inbox (cook cannot cook, no substitute, pickup/delivery late, rider offline or unsynced), manual substitution and report-on-behalf-of-cook, route view and adjustment, the unreturned-steel-box list, and the month-end reconciliation report with its download. It replaces the WhatsApp groups and manual phone calls the pilot ran on (P11).

**Does not own:** any rule or data. Capacity, substitution, routing, alert generation, ledger and reconciliation are done by orders, delivery, notifications and billing; ops-web calls their `/ops/` endpoints and renders results. It never writes to a module's tables and has no server of its own (static hosting, platform PD: S3 + CloudFront).

## 2. Context
Ops role only (`@Roles('ops')`). Ops users are created by a CLI in release 1 (identity OQ-54), so the app has no ops sign-up. Finance (Shatakshi) uses the same app with the `ops` role (a separate finance role is an open question, platform OQ-46, billing OQ-105).

```mermaid
flowchart LR
  OW[ops-web SPA]
  OW --> ID[identity<br/>OTP login, ops/cooks, ops/riders, ops/users]
  OW --> CAT[catalog<br/>ops cook location, ops cook list]
  OW --> ORD[orders<br/>ops board, meal detail, manual substitution, report on behalf]
  OW --> DEL[delivery<br/>routes, roster, boxes, riders status, flagged marks, stages]
  OW --> BIL[billing<br/>reconciliation, file download, ledger, exceptions, payout runs]
  OW --> NOT[notifications<br/>alerts inbox, preferences]
```

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| Shell and auth | OTP login (ops), session handling, navigation, role gate, global error and offline banners |
| API client | Typed clients from OpenAPI; `Idempotency-Key` per action; `ETag`/`If-Match` handling for routes; error mapper by `error.code` |
| Cook registration (REQ-057) | Register cook (identity ops/cooks), upload ID document, record kitchen check, approve/suspend; set kitchen location (catalog geocode) so the cook becomes searchable |
| Day board (REQ-040) | Per-date table of every meal with state, cook, rider/delivery status and flags; filters; summary counts; per-cook capacity (declared/assigned/spare); polling refresh |
| Meal detail | Meal history, stage times (`GET /delivery/ops/meals/{id}/stages`), substitution lineage |
| Alerts inbox (REQ-039, 047, 053, 054) | List by status and type, summary badges, acknowledge, resolve with note, link to the meal/cook/rider |
| Interventions | Manual substitution (`POST /orders/ops/substitutions`), report cook unavailable on behalf (`POST /orders/ops/cooks/{id}/unavailable`), fail a meal (`POST /delivery/ops/meals/{id}/fail`), regenerate book (`POST /orders/ops/books/{date}/generate`) |
| Routes (REQ-055 view, REQ-056) | Show system-proposed routes (kitchens and drops per rider), typed adjustments with `If-Match`, regenerate, roster; shows `plannedStale` and `adjusted` |
| Boxes (REQ-037) | Unreturned boxes with holder (customer/rider), days out; mark-lost and assign actions as delivery allows |
| Riders status | Last seen, unsynced count and oldest unsynced (REQ-054) |
| Reconciliation (REQ-044) | Select month, view report (identity check, integrity checks, `unexplainedPaise`), generate new version, download CSV/XLSX, list exceptions |
| Finance extras (REQ-043 view) | Payout runs list and detail, retry payout, ledger search; kept read-mostly (see OQ-153) |

## 4. Data model
No persistent client data besides the session token (in memory plus httpOnly-equivalent storage as decided by auth design, platform PD) and UI preferences (selected date, filters) in localStorage. No PII cached beyond the session. Every table is server-paged (`limit`/`cursor`) with the page size the owning module allows.

## 5. Key flows
1. **Register a cook (REQ-057, A-22):** upload ID document (`POST /ops/cooks/id-document-uploads` -> presigned upload) -> `POST /ops/cooks` -> `POST /ops/cooks/{id}/kitchen-checks` -> `PUT /catalog/ops/cooks/{id}/location` (geocode confirmation on a map preview) -> approve (`PATCH /ops/cooks/{id}`). The cook becomes visible to customers only when identity and catalog both say active; the UI shows a checklist with each step's status (`location_pending` is a catalog reason).
2. **Morning board (REQ-040):** pick today -> `GET /orders/ops/board?date` summary + rows; filter by state/cook; open a row for the meal detail; color-coded late/unassigned/failed. Auto-refresh every 30 s while visible.
3. **Cook cannot cook (REQ-039, REQ-047):** alert appears in the inbox (summary badge); ops opens it -> sees affected meals, substitutes found or `unassigned`; for `unassigned` ops uses manual substitution with candidate cook and dish (server enforces capacity and diet-safety) or leaves it (credit is issued by the system). Resolve with a note.
4. **Late pickup/delivery (REQ-053):** alert -> link to meal and route -> ops phones the rider (phone via identity `/ops/users/{id}`), then resolves; delivery may auto-resolve.
5. **Rider offline / unsynced (REQ-054):** alert or the riders status page; ops contacts the rider.
6. **Routes (REQ-056):** open the day's plan; drag/assign tasks between riders or reorder using typed operations (delivery 2.9) with `If-Match`; on 412 (plan changed) reload and re-apply; show `planVersion` and `plannedStale`.
7. **Unreturned boxes (REQ-037):** list with holder and days; export visible rows (CSV) for follow-up (proposed).
8. **Month end (REQ-044):** choose a month -> `GET /billing/ops/reconciliation?month=` -> report; if provisional or unexplained != 0 show exceptions (`GET /billing/ops/exceptions`), resolve with note; Generate a new version (`POST .../generate`); Download file `GET .../file?format=csv|xlsx`.
9. **Error path:** every call failure shows the code-specific message and the `traceId`; a stale alert list is never silently shown (a "last updated HH:MM" label plus retry).

## 6. Design decisions
| Decision | Options considered | Choice | Rationale |
|----------|--------------------|--------|-----------|
| Update mechanism | WebSocket/SSE; polling | Polling (board 30 s, alerts 15 s) | Launch scale is small; no push channel for web defined (notifications is in-app inbox, notifications OQ-112); avoids new infra |
| Where alert logic lives | Compute in the UI; show server alerts | Show server alerts only | Notifications owns rules (REQ-039..054) |
| Finance role | Separate role; reuse `ops` | `ops` for release 1 | Platform OQ-46/billing OQ-105 open; role split deferred |
| Dangerous actions | Immediate; confirm + reason | Confirm dialog with required reason (5-500 chars) where the backend requires `reason` | Audit trail for money and assignment (NFR-008) |
| Map display | Embedded map; text only | Small map only for the geocode confirmation of a kitchen | Needed for REQ-057 location check; Google Maps cost (OQ-28) kept low |
| Hosting | Next.js SSR; static SPA | React + Vite static on S3 + CloudFront (plan) | Internal tool; no SEO need |

## 7. Cross-cutting concerns
- **Security (NFR-006):** `ops` role gate on every route; tokens not exposed to scripts of other origins; CSP and strict CORS via platform; ID documents and reception photos shown only through short-lived presigned URLs; no PII in logs/analytics; sensitive actions audited server-side.
- **Usability:** keyboard-friendly tables, sticky filters, clear color+text status (not color alone), English UI (languages TBD, OQ-152).
- **Performance:** board of up to 2,000 meals paged 100-500 at a time; virtualised table.
- **Observability:** Sentry web SDK with PII scrub; page-load and API timing.
- **Accessibility:** WCAG 2.1 AA target proposed (no requirement; OQ-155).

## 8. Risks and open questions
- Alert delivery to ops is in-app only in release 1; if no one has the inbox open, alerts are missed (notifications OQ-112: WhatsApp to an ops list is proposed).
- Finance and ops sharing one role (OQ-153).
- Ops-web may become the place everyone expects "everything"; screens not tied to a REQ are flagged in the spec as proposed.
- See spec section 9.
