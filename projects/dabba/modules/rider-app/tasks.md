# Tasks: rider-app

- Module ID: MOD-rider-app
- Based on: spec.md, design.md

| ID | Task | Covers | Depends on | Est. | Status |
|----|------|--------|------------|------|--------|
| T-rider-app-001 | **Offline prototype (early, highest risk):** Expo app skeleton, expo-sqlite outbox, mark service, sync engine against a stubbed delivery API; test airplane mode, kill, reboot, response loss; measure background-task limits (OQ-140) | NFR-002, REQ-032 | platform (monorepo, CI), delivery OpenAPI draft | L | Todo |
| T-rider-app-002 | Expo app skeleton in `modules/rider-app`, EAS profiles, navigation, CI wiring | NFR-009 | platform | M | Todo |
| T-rider-app-003 | Local store: schema and migrations (`mark_outbox`, `task_cache`, `photo_queue`, `kv`), transactional write API, retention purge, backup exclusion (BR-1, BR-5, BR-29) | NFR-002, NFR-006 | T-rider-app-001 | M | Todo |
| T-rider-app-004 | Generated typed delivery client; `mrk_` ULID generator; client-side mark validation mirroring delivery BR-36 | REQ-031, REQ-051 | T-rider-app-003, delivery OpenAPI | M | Todo |
| T-rider-app-005 | Sync engine: single-flight loop, batching <=100, ordering, backoff, connectivity/foreground/new-mark triggers, `deviceSentAt`, batch split on 4xx (BR-10, BR-11, BR-16) | REQ-032, NFR-002 | T-rider-app-004 | L | Todo |
| T-rider-app-006 | Start-up reconcile: revert `sending`, `GET marks/status` before resend (BR-15, SY-02) | REQ-033, NFR-002 | T-rider-app-005 | M | Todo |
| T-rider-app-007 | Result handling: recorded/duplicate/rejected mapping, effect/flags display, human messages per reason (BR-12..BR-14) | REQ-033 | T-rider-app-005 | M | Todo |
| T-rider-app-008 | i18n: English + local language (OQ-141), switcher, fallback, lint for hard-coded strings, translation review | NFR-011 | T-rider-app-002 | M | Todo |
| T-rider-app-009 | R-01 Sign-in with OTP; offline-tolerant session, refresh on sync, rider role gate, sign-out guard (BR-9, BR-17) | NFR-002, NFR-006 | T-rider-app-002, identity auth | M | Todo |
| T-rider-app-010 | R-02 Today's tasks: fetch/cache, merge with outbox, "last updated" banner, `planVersion` change handling (BR-18, BR-19) | REQ-030 | T-rider-app-005 | L | Todo |
| T-rider-app-011 | R-03 Pickup marking incl. partial meals | REQ-051 | T-rider-app-010 | M | Todo |
| T-rider-app-012 | R-04 Delivery marking | REQ-031, REQ-032 | T-rider-app-010 | M | Todo |
| T-rider-app-013 | R-09 Status badges, home unsynced counter, mark history, needs-attention list (BR-6..BR-8) | REQ-033 | T-rider-app-007 | M | Todo |
| T-rider-app-014 | Photo capture, compression, queue, upload (`photos`, `confirm`), `photoPending` handling (BR-20..BR-22) | REQ-034 | T-rider-app-005 | L | Todo |
| T-rider-app-015 | R-05 Reception handover (receiver name / photo / pending photo) | REQ-034 | T-rider-app-014 | M | Todo |
| T-rider-app-016 | R-06/R-07 Box collection and return, box id entry or scan (OQ-147), local validation (BR-23) | REQ-050, REQ-052, REQ-036 | T-rider-app-010 | M | Todo |
| T-rider-app-017 | R-08 "Could not deliver" (only if OQ-142 confirms) | REQ-031 | T-rider-app-010 | S | Todo |
| T-rider-app-018 | Heartbeat SY-04 with unsynced count and oldest unsynced time | REQ-054 | T-rider-app-005, delivery heartbeat | S | Todo |
| T-rider-app-019 | Diagnostics screen (outbox counts, last sync, last error), Sentry with PII scrub (BR-31) | NFR-002, NFR-006 | T-rider-app-005 | S | Todo |
| T-rider-app-020 | Field-usability design pass: glove-friendly targets, sunlight contrast, icon-first layout; test with 3-5 pilot riders | NFR-011 | T-rider-app-012 | M | Todo |
| T-rider-app-021 | Unit tests: outbox invariants, ordering, backoff, result mapping, validation per mark type, i18n fallback | NFR-002 | T-rider-app-007 | M | Todo |
| T-rider-app-022 | Replay property tests: random interleavings of offline, kill, resend, lost responses against a delivery simulator: server set == phone set (BR-32) | NFR-002 | T-rider-app-006 | L | Todo |
| T-rider-app-023 | Real-device tests on Android (low-end) with airplane mode: 8-hour offline, reboot, basement scenario, 500 queued marks, clock skew | NFR-002, NFR-005 | T-rider-app-022 | L | Todo |
| T-rider-app-024 | End-to-end tests against staging delivery: day flow incl. box return and reception handover with photo sync | REQ-030..REQ-034, REQ-050..REQ-052 | T-rider-app-016 | L | Todo |
| T-rider-app-025 | Build profiles, config (`/client-config` values), README (offline model, schema, screens-to-endpoints), EAS internal track | NFR-009 | T-rider-app-002 | S | Todo |

## Definition of done
- Code implements the spec items listed under "Covers"
- Tests in test-cases.md for those items pass
- Docs and config updated
- Reviewed and merged
- Offline tests pass on a real device with airplane mode; 0 lost marks in the replay and device tests
- Strings translated; no PII in logs

## Notes
- T-rider-app-001 is the early prototype recommended by the plan; its findings (background limits, battery, SQLite performance) can reshape T-rider-app-005.
- Delivery changes to the marks API, rejection reasons or task shape must be mirrored here.
- T-rider-app-017 and the box scan part of T-rider-app-016 depend on open questions.
