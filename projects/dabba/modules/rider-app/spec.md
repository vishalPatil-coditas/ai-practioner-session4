# Spec: rider-app

- Module ID: MOD-rider-app
- Status: Draft
- Covers: REQ-030, REQ-031, REQ-032, REQ-033, REQ-034, REQ-036, REQ-050, REQ-051, REQ-052, NFR-002, NFR-011 (supports REQ-054)

## 1. Summary
The rider mobile app (React Native + Expo, TypeScript; English and one local language), offline-first. It shows the rider's day (kitchen pickups, customer drops, box collections and returns), lets the rider mark every action with or without network, stores marks durably on the phone with a client-generated id, syncs them idempotently to the delivery module, and shows per mark whether it is "saved on phone" or "recorded". No mark is ever lost (NFR-002). Server rules (what a mark means, conflicts, lateness) belong to delivery; shapes below are cited from `modules/delivery/spec.md` 2.2-2.7 and 4.1-4.2.

## 2. Public interface
Screens (R-nn) and sync interfaces (SY-nn). HTTP under `/api/v1/delivery/rider/` unless stated.

### R-01 Sign-in
- Type: screen. Calls (identity): `POST /auth/otp/request`, `/auth/otp/verify`, `/auth/refresh`, `/auth/logout`, `GET/PATCH /users/me`.
- Outputs: session persisted in secure storage; works offline with an expired access token (refresh on next sync). If roles lack `rider`: blocked screen.
- Covers: NFR-006 (riders are created by ops, REQ-057 neighbour).

### R-02 Today's tasks
- Type: screen. Calls: `GET tasks?date` (delivery 2.2) -> `{items: RiderTask[], planVersion, serverTime}`; local `task_cache`.
- Outputs: ordered list (route `seq`): pickups per kitchen (kitchen name, address, meals, `returnBoxes`) and drops (recipient first name, address, meals, `collectBoxes`), with local handled state merged from the outbox, banner "last updated HH:MM" when offline, "route updated" notice when `planVersion` changes.
- Errors: network failure -> cached list; none cached -> empty state "connect once to load today's list".
- Covers: REQ-030, REQ-050 (shows boxes to collect), REQ-056 (receives adjusted routes).

### R-03 Pickup at kitchen
- Type: action. Creates mark `{type: 'pickup', taskRef: {taskId, mealIds?}, markedAtDevice}`.
- Covers: REQ-051.

### R-04 Deliver
- Type: action. Creates mark `{type: 'delivery', taskRef, boxIds?}` (box handed to customer when applicable).
- Covers: REQ-031, REQ-032, REQ-035 (box assigned on delivery).

### R-05 Reception handover
- Type: action. Creates `{type: 'reception_handover', taskRef, receiverName?, photoRef? | photoPending: true}`; requires a receiver name or a photo (server rule `evidence_required`).
- Covers: REQ-034.

### R-06 Collect empty box
- Type: action on a drop task. Creates `{type: 'box_collected', taskRef, boxIds}` from `collectBoxes`.
- Covers: REQ-050, REQ-036.

### R-07 Return boxes at kitchen
- Type: action on a pickup task. Creates `{type: 'box_returned', taskRef, boxIds}` from `returnBoxes`.
- Covers: REQ-052, REQ-036.

### R-08 Could not deliver
- Type: action. Creates `{type: 'delivery_failed', taskRef, failureReason: customer_unreachable|reception_refused|address_unusable|other, note?}`.
- Covers: none in the requirements list; supplies the source for delivery's `delivery.meal.failed` (OQ-142).

### R-09 Mark status and history
- Type: screen. Shows each mark with status badge: `saved_on_phone`, `recorded` (with receipt time), `needs_attention` (rejected reason or `superseded`/flag).
- Covers: REQ-033.

### R-10 Language
- Type: setting. `PATCH /users/me` `preferredLanguage`. Covers: NFR-011.

### SY-01 Outbox push
- Type: internal. Calls `POST marks` with `{deviceSentAt, deviceId?, marks[1..100]}` (delivery 2.3, 4.2); per-result handling per BR-12..BR-16.
- Covers: REQ-031, REQ-032, REQ-051, REQ-052, NFR-002.

### SY-02 Status reconcile
- Type: internal. Calls `GET marks/status?ids=` (delivery 2.4) for ids in `sending`/`saved_on_phone` that may have been committed.
- Covers: REQ-033, NFR-002.

### SY-03 Photo upload
- Type: internal. Calls `POST photos` -> upload to `uploadUrl` -> `POST photos/{photoKey}/confirm` (delivery 2.5-2.6).
- Covers: REQ-034.

### SY-04 Heartbeat
- Type: internal. `PUT heartbeat` `{deviceSentAt, unsyncedMarkCount, oldestUnsyncedMarkedAt?, appVersion?}` every `heartbeatSeconds` (delivery 2.7).
- Covers: supports REQ-054.

## 3. Behaviour rules
- BR-1: Every mark must be committed to the local `mark_outbox` in a single SQLite transaction before the UI shows any confirmation and before any network call is made.
- BR-2: The UI must never block on, wait for, or show a network spinner for a marking action; marking latency must not depend on connectivity.
- BR-3: A mark's `markId` must be `mrk_` + ULID, generated once at tap time and never changed or regenerated on retry.
- BR-4: `markedAtDevice` must be the device clock at the moment the rider tapped (UTC ISO with milliseconds), never the sync time.
- BR-5: A mark in the outbox must never be deleted or edited until the server returned `recorded`, `duplicate` or `rejected` for it; a `rejected` mark is retained and shown until the rider dismisses it.
- BR-6: The app must show for every mark exactly one of: "saved on phone" (not yet acknowledged), "recorded" (server returned `recorded` or `duplicate`), or "needs attention" (`rejected`, or `recorded` with effect `superseded`) (REQ-033).
- BR-7: The status badge for a mark must change from "saved on phone" to "recorded" only after a server acknowledgement (POST result or `marks/status` = recorded); never on a timer or on connectivity alone.
- BR-8: The home screen must show the count of marks still "saved on phone" and the age of the oldest.
- BR-9: Sign-out, app-data clear prompts and account switch must be blocked while any mark is `saved_on_phone` or `sending`, with an explanation; (logging out from the server side does not delete the local outbox).
- BR-10: Marks must be sent in ascending (`markedAtDevice`, creation sequence) order, at most 100 per request, together with `deviceSentAt` = device time at send.
- BR-11: On network error, timeout (10 s proposed) or 5xx, marks stay `saved_on_phone` and are retried with the same `markId`s with exponential backoff capped at 5 minutes; retries are triggered also by connectivity regained, app foreground and new marks.
- BR-12: A `recorded` or `duplicate` result sets the mark to recorded; the app stores `effect`, `flags`, `effectiveAt`, `receivedAt`.
- BR-13: A `rejected` result sets the mark to needs-attention and shows a human message for the `reason` (`unknown_task`, `task_not_assigned`, `meal_not_in_task`, `unknown_box`, `evidence_required`, `failure_reason_required`, `type_task_mismatch`, `invalid_payload`, `unsupported_type`, `markid_reused`); unknown reasons show a generic message. The app must not auto-edit and re-send a rejected mark.
- BR-14: A recorded mark with `effect: 'superseded'` or flags such as `task_reassigned` shows an informational "operations will check" message and must not block the rider.
- BR-15: On app start, marks in `sending` must revert to `saved_on_phone`, and before re-sending them the app must call `GET marks/status` for their ids; marks the server reports `recorded` become recorded without re-sending (SY-02).
- BR-16: A response of HTTP 4xx other than 408/429 for the whole batch (for example `DLV_BATCH_TOO_LARGE`, 400) must not drop marks: the app splits the batch and retries; a persistent 401 triggers token refresh; marks stay in the outbox.
- BR-17: The app must keep working offline after token expiry; token refresh is attempted at the next sync and a failed refresh (401 on refresh) must not discard any outbox data and must prompt re-login only while the outbox is retained.
- BR-18: Task data must be cached on every successful fetch; with no network the app must show the cached list for today with the "last updated" time; it must also apply local outbox state so completed tasks show as handled.
- BR-19: When `planVersion` returned by tasks or heartbeat differs from the cached one, the app refetches tasks at the next opportunity and shows "route updated"; local marks for tasks no longer listed stay in the outbox and are still synced.
- BR-20: A `reception_handover` mark must have a receiver name or a photo or `photoPending: true`; the UI must not allow saving without one of them.
- BR-21: When the rider takes a reception photo without network the mark is saved with `photoPending: true` and the photo is queued; the photo is uploaded (SY-03) when possible, independent of the mark's sync state; the local photo file is deleted only after `confirm` returned `attached` or the mark's photo status is `attached`.
- BR-22: Photos must be JPEG/PNG/WebP and compressed to at most 5 MB (5,242,880 bytes) before upload.
- BR-23: Box actions (`box_collected`, `box_returned`, `boxIds` on `delivery`) must use box ids from the task's `collectBoxes`/`returnBoxes` or a scan/entry validated locally against the boxes known; unknown boxes are rejected by the server (`unknown_box`) and shown per BR-13.
- BR-24: A `delivery_failed` mark requires one `failureReason` chosen by the rider.
- BR-25: The same action on the same task must be prevented from being created twice by a double tap (debounce 1 s) but an intentional second mark after the first is shown is allowed and handled by the server (duplicate/superseded).
- BR-26: The heartbeat is sent every `heartbeatSeconds` (default 120) while the app is in foreground with network, with the current unsynced count and the oldest unsynced `markedAtDevice`; it is never required for marking.
- BR-27: The app must never compute, display or act on lateness or fault; it may show the planned time (`plannedAt`) only as information.
- BR-28: All user-visible strings are i18n keys in English and the local language with fallback `en` (NFR-011); language changes apply without restart.
- BR-29: The local database and photo files must be excluded from OS cloud backup; recorded marks and delivered photos are purged 7 days after acknowledgement.
- BR-30: No customer phone, dietary data or payment data is stored or shown (delivery BR-28 sends none); recipient is shown as first name only.
- BR-31: No PII (addresses, names, photos, tokens) in logs or crash reports.
- BR-32: Replay safety: for any interleaving of connectivity loss, app kill, resend and duplicate delivery of responses, the set of marks recorded by the server must equal the set of marks created on the phone (each exactly once), and the UI state must converge to it (NFR-002).

## 4. Data contracts
Server shapes (not redefined): `RiderTask` (delivery 4.1), `Mark`, `MarkResult` (delivery 4.2), `Address`, `GeoPoint` (catalog). Local schemas are in design section 4. Local mark states: `saved_on_phone | sending | recorded | rejected`. Mark types: `pickup | delivery | reception_handover | delivery_failed | box_collected | box_returned`. Validation on device mirrors delivery BR-36 (required/allowed fields per type) so malformed marks are never created.

## 5. Dependencies
| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|
| delivery | tasks, marks, marks/status, photos, confirm, heartbeat | Offline queue, retry with backoff, status reconcile (BR-11..BR-16) |
| identity | OTP login, refresh, `/users/me` | Offline use with expired token (BR-17) |
| platform | i18n, error envelope, `/client-config` (`heartbeatSeconds`), Sentry | defaults if unavailable |
| notifications | `POST /notifications/devices` for push of route changes (optional) | best effort; not required in release 1 (OQ-144) |
| expo-sqlite, expo-camera, expo-network, background task API | local store, photos, reachability, background sync | Foreground sync fallback |

## 6. Non-functional targets
Proposed (to confirm with Mitul/Aniruddha).
| NFR | Target for this module | How verified |
|-----|------------------------|--------------|
| NFR-002 | 0 lost or duplicated marks across offline periods of at least 8 hours, app kill, phone reboot and response loss; sync of 500 queued marks completes within 2 minutes on 4G once network returns | Device tests on real Android with airplane mode, kill/reboot, fault injection; replay property test against delivery |
| NFR-002 | Mark tap to visible "saved on phone" <= 100 ms at p95, independent of network | Instrumented test |
| NFR-005 | Marks carry true device time so delivery can judge the 12:30 window; app contributes no added delay | Test with skewed clocks (delivery BR-50 range) |
| NFR-006 | No PII in logs; DB and photos excluded from backup; tokens in secure storage | Review, tests BR-29/30/31 |
| NFR-011 | 100% strings keyed; English + local language complete before M4 exit | i18n lint, review |
| NFR-001 | Works for the launch rider roster (count unknown, OQ-32); task list of up to 150 tasks scrolls smoothly | Profiling |
| NFR-009 | Crash-free sessions >= 99.5% (proposed); battery use acceptable for a 6-hour shift (target to confirm) | EAS monitoring, field test |

## 7. Configuration
| Name | Purpose | Default |
|------|---------|---------|
| `sync.requestTimeoutMs` | Timeout per API call | 10000 (proposed) |
| `sync.maxBatch` | Marks per POST | 100 (matches `delivery.marksMaxBatchSize`) |
| `sync.backoff` | Retry backoff base / cap | 2 s / 300 s |
| `sync.foregroundIntervalSeconds` | Periodic sync while foreground | 60 |
| `heartbeatSeconds` | From `/client-config` (`delivery.heartbeatSeconds`) | 120 |
| `retention.recordedDays` | Days to keep recorded marks locally | 7 |
| `photo.maxBytes` | Compression ceiling | 5242880 |

## 8. Out of scope
Route planning or editing; stage-time, lateness and fault logic; customer contact or phone calls; payments and deposits; navigation turn-by-turn (not required; may open a maps app via deep link, OQ-145); cook-side kitchen readiness; rider earnings.

## 9. Open questions
- OQ-140 (rider-app): Expo background tasks are limited. Is foreground sync plus the sign-out guard and heartbeat acceptable, or is a native foreground service needed? Prototype in M4 start (plan risk).
- OQ-141 (rider-app): Which local language (OQ-19) and the riders' literacy and phone models (OQ-21)? Drives icon-only design and minimum OS.
- OQ-142 (rider-app): `delivery_failed` (R-08) comes from delivery, not from a REQ. Confirm the failed-delivery flow or remove R-08 (delivery OQ-92).
- OQ-143 (rider-app): Encrypt the local SQLite file (SQLCipher) given addresses and photos on the device? Proposed yes; cost on low-end phones to be measured.
- OQ-144 (rider-app): Should the app receive push when ops adjusts a route (REQ-056)? Not required; planVersion polling and heartbeat cover it in release 1.
- OQ-145 (rider-app): Navigation: open Google Maps via deep link, or in-app map (cost, OQ-28/maps)? No REQ.
- OQ-146 (rider-app): Longest offline period to support (OQ-16) and phone storage budget for queued photos; clock-skew tolerance (delivery OQ-94, 120 s proposed).
- OQ-147 (rider-app): Box identification: QR scan or manual box code entry (delivery OQ-91 proposes a QR with `boxId`)? Camera permissions and scan library to confirm.
- Carried: OQ-17 (pickup lateness), OQ-32 (rider count and engagement), OQ-14 (box deposit and lost-box rule).
