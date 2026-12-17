# Tasks: customer-app

- Module ID: MOD-customer-app
- Based on: spec.md, design.md

| ID | Task | Covers | Depends on | Est. | Status |
|----|------|--------|------------|------|--------|
| T-customer-app-001 | Expo app skeleton in `modules/customer-app` (TypeScript, EAS profiles, development build), navigation shell, lint/type-check wired to platform CI | NFR-009 | platform (monorepo, CI) | M | Todo |
| T-customer-app-002 | Generated typed API client from OpenAPI (`@dabba/contracts`); `Idempotency-Key` helper (ULID per intent, persisted until success); error-envelope mapper by `error.code` | REQ-002, REQ-004, NFR-004 | T-customer-app-001, platform contracts | M | Todo |
| T-customer-app-003 | i18n setup with platform key pattern and `en` fallback; lint rule against hard-coded strings; money/date formatters (paise to rupees, IST) with unit tests | NFR-011, NFR-004 | T-customer-app-001 | S | Todo |
| T-customer-app-004 | S-01 Sign-in: OTP request/verify, secure token storage, silent refresh, logout, session expiry handling (BR-17, BR-18) | REQ-014, NFR-006 | T-customer-app-002, identity auth endpoints | M | Todo |
| T-customer-app-005 | `GET /client-config` flag loader; hide Release 2 screens when off (BR-22) | REQ-012, REQ-015 | T-customer-app-002 | S | Todo |
| T-customer-app-006 | Location: GPS permission flow, typed-address geocode (`POST /catalog/geocode`), no-permission fallback (BR-7) | REQ-001 | T-customer-app-002, catalog geocode | M | Todo |
| T-customer-app-007 | S-02 Find a cook: search with dietary filter, list, empty state, Release 2 `isNew`/`rating` display behind flags | REQ-001, REQ-011 | T-customer-app-006 | M | Todo |
| T-customer-app-008 | S-03 Cook detail and menu with per-dish `safe`/`conflicts`, `withinDeliveryRange` gating (BR-8, BR-9) | REQ-001, REQ-011, REQ-058 | T-customer-app-007 | M | Todo |
| T-customer-app-009 | S-11 Dietary profile screen and `clearedSelections` warning (BR-15); pre-fill search filter from it | REQ-010, REQ-011 | T-customer-app-002 | S | Todo |
| T-customer-app-010 | S-04 Free trial action with all `SUB_TRIAL_*` error states | REQ-013, REQ-014 | T-customer-app-008, subscriptions trial | S | Todo |
| T-customer-app-011 | Razorpay checkout integration in development build (native module spike first; OQ-120), success/failure/cancel callbacks | REQ-003 | T-customer-app-001 | M | Todo |
| T-customer-app-012 | S-05 Subscribe and pay: wizard, draft persistence, payment sheet with credit applied, polling (BR-10..BR-13), resume/cancel unpaid, renewal | REQ-002, REQ-003, REQ-008, REQ-058 | T-customer-app-008, T-customer-app-011 | L | Todo |
| T-customer-app-013 | S-06 Subscriptions list and calendar with `canModify`, `cutOffAt`, state chips and charge/credit indicators | REQ-004, REQ-005, REQ-006, REQ-007, REQ-046 | T-customer-app-012 | M | Todo |
| T-customer-app-014 | S-07 Skip with late-charge confirmation dialog (BR-1, BR-4), undo (BR-16) | REQ-004, REQ-007, REQ-008, REQ-046 | T-customer-app-013 | M | Todo |
| T-customer-app-015 | S-08 Pause with on-time/late date breakdown (BR-14), undo | REQ-005, REQ-007, REQ-008, REQ-046 | T-customer-app-013 | M | Todo |
| T-customer-app-016 | S-09 Redirect with geocode, serviceability errors, undo | REQ-006, REQ-007 | T-customer-app-013, T-customer-app-006 | M | Todo |
| T-customer-app-017 | S-10 Per-day dish selection (only if OQ-123 confirms) | REQ-011, REQ-010 | T-customer-app-013 | S | Todo |
| T-customer-app-018 | S-12 Credits and payments screens (expiry shown only when configured, BR-24) | REQ-008, REQ-009, REQ-041, REQ-042 | T-customer-app-004, billing `/me/*` | S | Todo |
| T-customer-app-019 | S-13 Steel box deposit list and pay-deposit flow | REQ-049 | T-customer-app-011, billing deposits | M | Todo |
| T-customer-app-020 | S-14 Device token registration, WhatsApp opt-in, logout deregistration (kept minimal, OQ-124) | NFR-006 | T-customer-app-004, notifications devices | S | Todo |
| T-customer-app-021 | Offline/degraded behaviour: read cache, disabled actions, "no connection" banner, retry-state re-read (BR-3, BR-20) | NFR-009 | T-customer-app-002 | M | Todo |
| T-customer-app-022 | Privacy hardening: scrub PII from logs/Sentry, secure-storage audit, location "while in use" only (BR-19) | NFR-006 | T-customer-app-004 | S | Todo |
| T-customer-app-023 | Release 2: S-15 Rate a cook (flag) | REQ-015 | T-customer-app-013, catalog ratings | S | Todo |
| T-customer-app-024 | Release 2: S-16 Shared subscription creation (flag) | REQ-012 | T-customer-app-012, subscriptions shared | M | Todo |
| T-customer-app-025 | Unit tests: formatter, idempotency-key reuse, late-charge flow, polling state machine, error mapping | REQ-004, REQ-007, NFR-004 | T-customer-app-014 | M | Todo |
| T-customer-app-026 | End-to-end tests (Maestro/Detox, tool to confirm) for: sign-in; search and trial; subscribe and pay (Razorpay test mode); skip/pause/redirect on-time and late; undo | REQ-001..REQ-007, REQ-013 | T-customer-app-015, T-customer-app-016 | L | Todo |
| T-customer-app-027 | Accessibility and device-matrix pass (text scaling, touch targets, min OS) once OQ-125 is answered | NFR-009 | T-customer-app-026 | S | Todo |
| T-customer-app-028 | Config per build profile (API base URL, flags), crash/trace reporting setup, README and screen-to-endpoint table; EAS internal test track | NFR-009, NFR-006 | T-customer-app-001 | S | Todo |

## Definition of done
- Code implements the spec items listed under "Covers"
- Tests in test-cases.md for those items pass
- Docs and config updated
- Reviewed and merged
- Strings are translatable; no hard-coded strings; no PII in logs (BR-19)

## Notes
- Backend interfaces are consumed per the owning module's spec; a backend change to an endpoint or error code requires an update here (watch subscriptions, catalog and billing).
- T-customer-app-011 is a spike to run early: Razorpay needs a native module and a development build (OQ-120).
- T-customer-app-017, 023, 024 depend on open questions or Release 2 flags and may be dropped or deferred.
