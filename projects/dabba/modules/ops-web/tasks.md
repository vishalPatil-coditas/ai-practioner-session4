# Tasks: ops-web

- Module ID: MOD-ops-web
- Based on: spec.md, design.md

| ID | Task | Covers | Depends on | Est. | Status |
|----|------|--------|------------|------|--------|
| T-ops-web-001 | React + Vite SPA skeleton in `modules/ops-web` (TypeScript), routing, layout shell, CI build and deploy to staging (S3 + CloudFront per platform) | NFR-009 | platform (monorepo, CI, hosting) | M | Todo |
| T-ops-web-002 | Generated typed API clients from OpenAPI, `Idempotency-Key` helper, `ETag`/`If-Match` helper, error mapper by `error.code` with `traceId` | REQ-056, NFR-008 | T-ops-web-001, platform contracts | M | Todo |
| T-ops-web-003 | O-01 OTP sign-in, session handling, `ops` role gate (BR-1), sign-out cache clear, `/client-config` flag loader | NFR-006 | T-ops-web-002, identity auth | M | Todo |
| T-ops-web-004 | Shared UI kit: paged server table (virtualised), filters, confirm-with-reason dialog (BR-4, BR-5), money and IST formatters (BR-22, BR-23), stale-data label (BR-25) | NFR-004, NFR-008 | T-ops-web-001 | M | Todo |
| T-ops-web-005 | O-02 Cooks list and detail, registration wizard: ID document upload, register, kitchen check, location geocode with map preview, approve/suspend, checklist (BR-6, BR-7) | REQ-057 | T-ops-web-004, identity ops endpoints, catalog ops location | L | Todo |
| T-ops-web-006 | O-04 Day board: summary, filters, per-cook capacity, state styling (BR-8, BR-9), 30 s polling pause-on-hidden | REQ-040, REQ-024 | T-ops-web-004, orders board | L | Todo |
| T-ops-web-007 | O-05 Meal detail with stage times, sources, flags, reception photo/receiver via presigned URL | REQ-040, REQ-038 | T-ops-web-006, delivery stages | M | Todo |
| T-ops-web-008 | O-06 Alerts inbox: list/filter, summary badge in shell, ack/resolve, links to subjects, preferences, 15 s polling, critical notice (BR-10..BR-13) | REQ-039, REQ-047, REQ-053, REQ-054 | T-ops-web-004, notifications ops alerts | L | Todo |
| T-ops-web-009 | O-07 Interventions: manual substitution, report cook unavailable on behalf, fail meal, regenerate book (BR-14) | REQ-028, REQ-039, REQ-047 | T-ops-web-006 | M | Todo |
| T-ops-web-010 | O-08 Routes page: view proposed plan per rider, typed adjustments with `If-Match` and 412 flow, generate, `plannedStale`/`adjusted` display (BR-15, BR-16) | REQ-056, REQ-055 | T-ops-web-004, delivery routes | L | Todo |
| T-ops-web-011 | O-03 Riders pages: create rider, status, roster, riders status table with unsynced counts | REQ-054, REQ-055 | T-ops-web-004, identity ops riders, delivery roster | M | Todo |
| T-ops-web-012 | O-09 Unreturned boxes list with holder and days out, optional CSV export of visible rows (proposed), box actions | REQ-037, REQ-035 | T-ops-web-004, delivery boxes | M | Todo |
| T-ops-web-013 | O-10 Reconciliation: month picker, report view with identity and integrity checks, `unexplainedPaise` failure state, versions, generate, file download, exceptions list/resolve (BR-18..BR-21) | REQ-044, NFR-004 | T-ops-web-004, billing reconciliation | L | Todo |
| T-ops-web-014 | O-11 Payout runs, ledger and journal views; write actions behind flag until OQ-153 answered | REQ-043, REQ-041, REQ-042 | T-ops-web-013 | M | Todo |
| T-ops-web-015 | Security hardening: CSP, no PII in logs/storage, presigned URL handling, dependency audit (BR-7, BR-26) | NFR-006 | T-ops-web-003 | S | Todo |
| T-ops-web-016 | i18n scaffolding with platform key pattern (English only until OQ-152), lint for hard-coded strings | NFR-011 | T-ops-web-001 | S | Todo |
| T-ops-web-017 | Unit tests: formatters, If-Match flow, reason validation, error mapping, state styling | NFR-004, NFR-008 | T-ops-web-009 | M | Todo |
| T-ops-web-018 | End-to-end tests (Playwright): register cook; board load and filter; cook-cannot-cook alert to manual substitution; route adjust with 412; unreturned boxes; reconcile and download | REQ-037, REQ-039, REQ-040, REQ-044, REQ-047, REQ-056, REQ-057 | T-ops-web-013 | L | Todo |
| T-ops-web-019 | Performance test with seed data (2,000 meals, 15 cooks): board first page <= 2 s, filter <= 1 s | NFR-001 | T-ops-web-006 | S | Todo |
| T-ops-web-020 | Env config, README (page-to-endpoint table, polling intervals), staging/production deploy runbook, ops user guide draft for Rahul's team | NFR-009 | T-ops-web-001 | S | Todo |
| T-ops-web-021 | Usability session with ops (Rahul's team) and finance (Shatakshi) on a dry-run day (M6); fix list | REQ-040, REQ-044 | T-ops-web-018 | M | Todo |

## Definition of done
- Code implements the spec items listed under "Covers"
- Tests in test-cases.md for those items pass
- Docs and config updated
- Reviewed and merged
- No business logic duplicated from backend modules; no PII in logs or storage

## Notes
- Ops user creation is a CLI in release 1 (identity); no UI for it.
- Backend changes to any `/ops/` endpoint must be mirrored here; billing and delivery have the largest surfaces.
- T-ops-web-014 write actions and the riders page may be cut or deferred depending on OQ-150 and OQ-153.
