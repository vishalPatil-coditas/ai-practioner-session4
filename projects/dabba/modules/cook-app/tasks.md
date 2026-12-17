# Tasks: cook-app

- Module ID: MOD-cook-app
- Based on: spec.md, design.md

| ID | Task | Covers | Depends on | Est. | Status |
|----|------|--------|------------|------|--------|
| T-cook-app-001 | Expo app skeleton in `modules/cook-app` (TypeScript, EAS profiles), navigation, CI wiring, low-end device baseline | NFR-001 | platform (monorepo, CI) | M | Todo |
| T-cook-app-002 | Generated typed API client, `Idempotency-Key` helper, error-envelope mapper, `If-Match`/ETag handling | REQ-022, REQ-025 | T-cook-app-001, platform contracts | M | Todo |
| T-cook-app-003 | i18n: English plus local language (OQ-130), switcher, `preferredLanguage` sync, fallback `en`, lint for hard-coded strings, translation review process | NFR-011 | T-cook-app-001 | M | Todo |
| T-cook-app-004 | C-01 Sign-in (OTP), secure storage, refresh, approval gate for non-cook accounts (BR-1) | NFR-006 | T-cook-app-002, identity auth | M | Todo |
| T-cook-app-005 | `/client-config` loader (max capacity, ops contact) | REQ-023 | T-cook-app-002 | S | Todo |
| T-cook-app-006 | C-03 Dish list and editor: tag pickers, explicit "no allergens" confirmation, rupee-to-paise input, price effective date, versioned save, archive (BR-4..BR-7) | REQ-048, REQ-025, REQ-058 | T-cook-app-002, catalog dishes | L | Todo |
| T-cook-app-007 | C-04 Weekly menu editor: per-day dish selection and ordering, draft/publish, locked days, missing dates, deadline display (BR-8..BR-10) | REQ-022 | T-cook-app-006 | L | Todo |
| T-cook-app-008 | C-05 Capacity screen: weekday defaults, per-date overrides, decrease warning (BR-11) | REQ-023 | T-cook-app-002, catalog capacity | M | Todo |
| T-cook-app-009 | C-06 Order book: day view, per-state styling, capacity bar, refresh, pagination (BR-12, BR-13) | REQ-029, REQ-024 | T-cook-app-002, orders book | L | Todo |
| T-cook-app-010 | C-07 Mark ready: single and batch (BR-14) | REQ-038 | T-cook-app-009 | S | Todo |
| T-cook-app-011 | C-08 "I cannot cook": reason picker, confirmation, result, cut-off error with ops contact (BR-15..BR-17) | REQ-027, REQ-028, REQ-039 | T-cook-app-009 | M | Todo |
| T-cook-app-012 | C-09 Earnings, payouts and bank-account views (BR-18, BR-19) | REQ-026, REQ-043, REQ-045 | T-cook-app-004, billing cook endpoints | M | Todo |
| T-cook-app-013 | C-10 Push registration, WhatsApp opt-in, push deep link to order book (BR-20) | REQ-029 | T-cook-app-009, notifications devices | M | Todo |
| T-cook-app-014 | Degraded network behaviour: cache-first, "last updated", disabled actions (BR-23); slow-network test on 3G profile | NFR-001, NFR-009 | T-cook-app-009 | M | Todo |
| T-cook-app-015 | Privacy hardening: PII scrub in logs/Sentry, secure storage audit, no customer data (BR-12, BR-21) | NFR-006 | T-cook-app-004 | S | Todo |
| T-cook-app-016 | Unit tests: paise conversion, idempotency reuse, If-Match conflict, i18n fallback, state mapping | REQ-025, NFR-011 | T-cook-app-006 | M | Todo |
| T-cook-app-017 | End-to-end tests: publish menu with tags; set capacity; read order book; mark ready; report cannot cook; language switch | REQ-022, REQ-023, REQ-027, REQ-048, NFR-011 | T-cook-app-011 | L | Todo |
| T-cook-app-018 | Usability test with 3-5 real cooks (pilot cooks) and fix list; decide on voice/WhatsApp-first fallback (OQ-132) | NFR-011 | T-cook-app-017 | M | Todo |
| T-cook-app-019 | Build profiles, config, crash/trace reporting, README and screen-to-endpoint table, EAS internal track | NFR-009 | T-cook-app-001 | S | Todo |

## Definition of done
- Code implements the spec items listed under "Covers"
- Tests in test-cases.md for those items pass
- Docs and config updated
- Reviewed and merged
- All strings translated in English and the local language; no hard-coded strings; no customer PII anywhere

## Notes
- The local language must be chosen (OQ-19) before T-cook-app-003 can finish; plan M1 exit requires it.
- Cook onboarding is ops-led (ops-web, identity): the cook-app has no sign-up flow.
- Backend changes to catalog/orders/billing cook endpoints must be mirrored here.
