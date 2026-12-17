# Design: rider-app

- Module ID: MOD-rider-app
- Status: Draft
- Covers: REQ-030, REQ-031, REQ-032, REQ-033, REQ-034, REQ-036, REQ-050, REQ-051, REQ-052, NFR-002, NFR-011 (supports REQ-054 via heartbeat)

## 1. Purpose and boundaries
**Owns:** the rider mobile app (React Native + Expo, TypeScript, English plus one local language), **offline-first**: the day's pickup and drop list, marking pickups, deliveries, reception handovers, failed deliveries and steel-box collections/returns with no network, a durable on-phone outbox, idempotent background sync, and a visible "saved on phone" versus "recorded" status for every mark (REQ-033). It fixes the pilot failure where the app hung in a basement and the rider could not tell whether a delivery was marked (P8).

**Does not own:** route planning and adjustment (delivery, ops-web), stage-time and lateness decisions (delivery), box custody rules and deposits (delivery, billing), fault decisions (delivery, Release 2), compensation. The app records facts with device time; the server decides what they mean. It never decides on-time/late.

## 2. Context
Rider role only (`@Roles('rider')`; riders are created by ops, identity 2.14). Heavily used outdoors, in lifts and basements, on mid-range Android phones, by riders who may be non-English readers.

```mermaid
flowchart LR
  RA[rider-app]
  UI[UI layer<br/>never awaits network]
  DB[(expo-sqlite<br/>tasks cache, mark outbox, photo queue)]
  SY[Sync engine<br/>foreground + best-effort background]
  UI <--> DB
  SY <--> DB
  SY --> DLV[delivery<br/>GET tasks, POST marks, GET marks/status, photos, heartbeat]
  RA --- UI
  RA --- SY
  RA --> ID[identity<br/>OTP login]
  NET{{network}} -.-> SY
```

## 3. Key components
| Component | Responsibility |
|-----------|----------------|
| Local store (expo-sqlite, platform PD default) | Tables: `task_cache` (last fetched RiderTask list and `planVersion`), `mark_outbox` (every mark ever made today and until acknowledged), `photo_queue`, `kv` (session, deviceId, last sync times). Writes are synchronous transactions before UI feedback |
| Mark service | Creates a mark with a new `markId` (`mrk_`+ULID), `markedAtDevice` = device time at the tap, writes it to `mark_outbox` as `saved_on_phone`, updates local task state immediately |
| Sync engine | Single-flight loop: (1) reconcile, (2) push outbox in batches of up to 100 (`POST /delivery/rider/marks`), (3) upload photos, (4) pull tasks, (5) heartbeat. Runs on: app foreground, mark creation, connectivity regained, every 60 s while foreground with network, and via background task when the OS allows |
| Task view model | Merges `task_cache` with local outbox so the screen always reflects what the rider already did |
| Status badge | Per mark: `saved_on_phone` (grey), `recorded` (green tick, "recorded by Dabba"), `needs_attention` (red: server rejected or conflicting) |
| Photo capture and queue | Camera capture, local compression, upload via presigned URL (`POST /rider/photos`), confirm (`.../confirm`), retry; mark can be synced with `photoPending: true` |
| Connectivity monitor | Network state + reachability probe (a failed API call, not just radio state) |
| Heartbeat | `PUT /delivery/rider/heartbeat` every `heartbeatSeconds` while network is available, with `unsyncedMarkCount` and `oldestUnsyncedMarkedAt` |
| i18n | English + local language (OQ-19); icon-first UI |
| Auth | OTP login; the session must survive long offline periods (no forced logout while offline) |

## 4. Data model (on device)
- `mark_outbox(markId PK, type, taskId, mealIds JSON, boxIds JSON, photoRef, photoPending, receiverName, failureReason, note, markedAtDevice, createdSeq, syncState, serverStatus, serverReason, serverEffect, flagsJson, receivedAt, attempts, lastAttemptAt)`
  - `syncState`: `saved_on_phone` | `sending` | `recorded` | `rejected`. `serverStatus` mirrors the server (`recorded`, `duplicate`, `rejected`).
  - Rows are **never deleted** while `syncState != recorded|rejected`; recorded rows are kept for the rest of the day plus 7 days for the rider's history and for support, then purged. Rejected rows are kept until the rider dismisses them and are always shown.
- `task_cache(taskId PK, planVersion, json, fetchedAt)`; `task_state(taskId, mealId, localHandled)` derived from the outbox.
- `photo_queue(photoId, markId, localPath, sizeBytes, state: queued|issued|uploaded|confirmed|failed, photoKey, uploadUrl, expiresAt, attempts)`.
- Retention: marks and photos are PII-adjacent (addresses, receiver names, photos): purged per policy (delivery OQ-95: 90 days server-side proposed; device 7 days after recorded).

## 5. Key flows
1. **Login:** OTP while online. Tokens in secure storage; the app keeps working offline with an expired access token; refresh happens on the next sync.
2. **Start of day:** fetch `GET /rider/tasks?date` (while online); cache it. If no network, show the last cached list for today with a "not updated since HH:MM" banner. Plan changes (`planVersion` from tasks/heartbeat) trigger a refetch and a visible "route updated" notice (REQ-056 effect).
3. **Mark (any type), no network or with network:** tap -> (a) write to `mark_outbox` in one SQLite transaction, (b) update the UI to "saved on phone" in <100 ms, (c) signal the sync engine. The UI never awaits a network call and never shows a spinner for marking (fixes the hang, P8).
4. **Sync:** push all `saved_on_phone` marks ordered by `markedAtDevice`, <=100 per batch, with `deviceSentAt` = send time. For each result: `recorded` or `duplicate` -> `recorded` (store `effect`, `flags`); `rejected` -> `rejected` with reason shown; a network/5xx failure leaves rows `saved_on_phone` and retries with exponential backoff (max 5 min), the same `markId`s (safe: dedupe by `markId`, delivery BR-33).
5. **Lost response / app killed mid-send:** on next start, rows in `sending` revert to `saved_on_phone`; before re-sending, call `GET /rider/marks/status?ids=` for them: `recorded` -> mark recorded locally; `unknown` -> re-send. This resolves "was my mark saved?" without double effects.
6. **Pickup (REQ-051):** at a kitchen task, rider confirms meals picked (all by default, or select) -> `pickup` mark. Also shows `returnBoxes` to hand back at the kitchen -> `box_returned` mark (REQ-052).
7. **Delivery (REQ-031, REQ-032):** at a drop task -> `delivery` mark (optionally `boxIds` if a new box was handed over). Also lists `collectBoxes` to collect empties -> `box_collected` mark on the same drop (REQ-050, REQ-036).
8. **Reception handover (REQ-034):** `reception_handover` with receiver name and/or photo. Photo taken locally; if no network, mark synced with `photoPending: true` and the photo uploads later (the delivery spec accepts it, BR-48).
9. **Could not deliver:** `delivery_failed` with a reason picker. (Not in the requirements list; supplied by delivery to give `delivery.meal.failed` a source: see OQ-142.)
10. **Conflict/flag display:** `superseded` effect or flags like `task_reassigned` -> `needs_attention` info banner "another entry already exists; operations will check", never an error that blocks the rider.
11. **Day end:** unsynced count visible on the home screen; the app warns the rider before sign-out or app-data clear if marks are unsynced and blocks sign-out while any `saved_on_phone` mark exists.
12. **Heartbeat/offline detection (REQ-054 support):** while the app has network, `PUT /rider/heartbeat` reports unsynced count and oldest unsynced time so ops can see riders who are offline or stuck.

## 6. Design decisions
| Decision | Options considered | Choice | Rationale |
|----------|--------------------|--------|-----------|
| Where truth lives for the rider UI | Wait for server confirm; local first | Local first: UI state derives from the local outbox | NFR-002, P8: the rider must never wait on or doubt a mark |
| Mark identity | Server ids on sync; client ULID | Client-generated `mrk_` ULID at tap | Idempotent resend (delivery BR-33/35); safe on lost responses |
| Store | AsyncStorage; MMKV; expo-sqlite | expo-sqlite (platform PD) | Transactions and durability across kills/reboots; queryable outbox; platform default |
| Time source | Server time; device time | Device time at tap plus `deviceSentAt` at send | Delivery corrects skew (BR-50..); lets late syncs keep true event time |
| Background sync | Rely on OS background tasks; foreground-only | Foreground sync + best-effort background task, never relied on | Expo background execution is limited and unreliable (plan risk); the unsynced-warning and heartbeat cover the gap |
| Photos | Block mark until uploaded; mark first, photo later | Mark first with `photoPending: true`, upload queue | Reception in a no-signal basement must not block delivery marks |
| Session handling | Force re-login on token expiry | Keep working offline with expired token; refresh on reconnect | Rider must not be locked out mid-route |
| Failed-delivery mark | Omit until a REQ exists; include | Include, flagged OQ-142 | Delivery needs a source for `delivery.meal.failed`; remove if not accepted |

## 7. Cross-cutting concerns
- **Reliability (NFR-002):** 0 lost marks. Marks are written before any network call; no code path deletes an unacknowledged mark; sign-out/storage-clear is blocked while unsynced; DB writes in transactions; outbox survives app kill, crash, reboot, OS update (SQLite file in app storage; Android backup excluded).
- **Security/privacy (NFR-006):** tokens in secure store; local DB holds recipient first name, addresses and receiver names; DB file encrypted at rest if the chosen SQLite build supports it (proposed, OQ-143); photos are deleted from the device after `confirmed`; no customer phone or dietary data is ever sent to the app by delivery (BR-28).
- **Battery and data:** polling limited; photo compressed to <= 5 MB (server limit) and uploaded on any network; batch <= 100.
- **Accessibility/usability:** large touch targets, glove-friendly, icon+label, high contrast for sunlight, minimal text.
- **Observability:** local diagnostics screen (outbox counts, last sync, last error); sync metrics via heartbeat; Sentry with PII scrubbing.
- **Localisation (NFR-011):** all strings keyed; English + local language.

## 8. Risks and open questions
- Expo background execution limits could delay sync when the app is closed: mitigated by foreground sync, heartbeat alerts and the sign-out guard; validated by a prototype early (plan section 6, risk "Rider app offline behaviour").
- Local language and device specs unknown (OQ-19, OQ-21).
- See spec section 9.
