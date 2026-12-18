# TripSquad Location Sharing: Interview Revision Notes

Live location sharing for trip groups (Go + Gin + PostgreSQL, React Native/Expo client). Opt-in sessions with a fixed TTL, one latest position per user per group, foreground-only.

**Current state:**

- Your own position is shown even when you are _not_ sharing.
- Membership is checked on **every** location path.
- Sharing is allowed in multiple groups at once.
- The WebSocket hub is intentionally dormant (code kept, no broadcasters, no clients).

---

## 0. The 30-second pitch

> "Members opt in to share their live location with a group for 5 minutes to 8 hours. The app sends its GPS position every 10 seconds and the backend upserts a single row per user per group, so I only store the latest position, not history. Other members poll every 5 seconds, and each user also sees their own blue dot locally without sharing. Sessions expire via a TTL enforced in SQL filters and a 1-minute sweeper. I built a WebSocket hub but deliberately cut all broadcast calls and ship REST polling; the hub code stays for a future push migration. Every location route, including the dormant socket, checks group membership and returns 403 for outsiders, and leaving a group stops your session immediately."

**Scope facts:** 6 REST routes + 1 dormant WS route, 2 tables, no location history, no geofencing, no PostGIS, foreground-only, one active session per user **per group**.

---

## Getting Location from the OS

### Library

**`expo-location`**: one JS API that wraps each platform's native location service.

|Platform|Underneath|
|---|---|
|iOS|CoreLocation (`CLLocationManager`)|
|Android|`FusedLocationProviderClient`|
|Web|`navigator.geolocation`|

**Concept: permission tiers.**

- _Foreground_ permission (`requestForegroundPermissionsAsync`) lets the app read location only while it is visible/active.
- _Background_ permission ("Always" on iOS, `ACCESS_BACKGROUND_LOCATION` on Android) is a separate, much more tightly reviewed grant needed to keep reading with the screen off.
- `app.json` declares background permission strings and `NSLocationAlwaysAndWhenInUseUsageDescription`, but the app never requests background permission and registers no background task. Background sharing was deliberately skipped for now.

**Concept: one-shot fix vs stream.**

- `getCurrentPositionAsync` asks the OS for a single fix and resolves once.
- `watchPositionAsync` registers a subscription that delivers a callback every time the device moves past a threshold (`timeInterval` / `distanceInterval`).
- I use one-shot fixes on a timer because it aligns sends to a fixed cadence and is simpler to reason about.
- The streaming helper exists in `geolocation.ts` but is never called. It is the more battery-efficient design for later.

### Snippet

```ts
import * as Location from 'expo-location';

await Location.requestForegroundPermissionsAsync();       // OS prompt
const pos = await Location.getCurrentPositionAsync({
  accuracy: Location.Accuracy.Balanced,                   // battery vs precision hint
});
console.log(pos.coords.latitude, pos.coords.longitude);
```

**Concept: accuracy hint.** `Balanced` lets the OS fuse GPS/Wi-Fi/cell without forcing the GPS radio at full power. `High` is more precise but drains battery faster; a group map does not need meter-level accuracy.

**Concept: timeout.** A native fix is wrapped in a 15 s timeout. Without it, a slow GPS fix could hang the sharing loop forever. Web uses `navigator.geolocation.getCurrentPosition` with `timeout: 15000, maximumAge: 10000`, so a recent cached fix is acceptable.

### In my app

```ts
// on mount, and every 30s while NOT sharing: show yourself on the map
const fetchMyLocation = async () => {
  const result = await geoServiceRef.current.getCurrentLocation();
  if (!result.success) { setLocationError(result.error); return; }
  setUserLocation({
    latitude: result.location.latitude,
    longitude: result.location.longitude,
  });
};

// while sharing, the same fetch runs every 10s before each PUT
setInterval(sendLocationUpdate, 10_000);
```

The fetched position is **local-only**: it drives the blue "You" marker and never touches the network unless you start sharing. That is an important privacy property: just opening the map does not upload anything.

### One-liner

> "I use `expo-location`, which wraps CoreLocation on iOS, FusedLocationProvider on Android, and `navigator.geolocation` on web. I fetch a one-shot fix with `Balanced` accuracy every 10s while sharing, PUT it to the backend, and additionally fetch it on mount plus every 30s while idle so the user sees their own dot without sharing."

---

## 1. Flow

```text
SELF    getCurrentPositionAsync on mount + every 30s while not sharing
        -> local blue "You" marker only (no network)

START   POST /groups/:id/location/start {duration_minutes}
        -> membership check (403 if outsider)
        -> reject if active session -> INSERT (expires_at = now + d)
        -> frontend stores session_id, sends first update after 1s

UPDATE  PUT /groups/:id/location  (every 10s, foreground)
        -> membership check -> active session -> IsActive() -> UPSERT

READ    GET /groups/:id/location  (every 5s, all members poll)
        -> membership check -> positions newer than 5 min JOIN active sessions
        -> client filters OUT its own row by session_id (blue dot drawn locally)

STOP    POST /groups/:id/location/stop
        -> membership check -> set stopped_at -> delete position

LEAVE   POST /groups/:id/leave or DELETE member
        -> remove membership -> stop their sessions + delete their rows in that group

EXPIRE  sweeper goroutine every 1 min
        -> stop sessions with expires_at <= now AND stopped_at IS NULL
        -> delete positions older than 10 min
```

**Key point:** the live view is **REST polling**. The WS hub, route and handler still exist, but all four server-side broadcast call sites were removed and no client connects. It is deliberately inert code kept for a future push migration.

### Frontend flow

`location.tsx` loads the access token (web uses the HttpOnly cookie, so no token) and renders `LocationSharingManager`. The manager:

- loads the user's session (`GET /location/session`) **before** locations, so it knows its own `session_id`;
- polls `GET /location` every 5s and filters out its own shared row by that `session_id`;
- fetches its own GPS on mount and every 30s while not sharing; while sharing, the 10s update loop refreshes the same state;
- runs a 1-second countdown and ends locally at zero;
- shows a red banner if location permission fails, instead of failing silently.

The map is `react-native-maps` with `PROVIDER_OSM` on native and Leaflet + OSM tiles on web.

---

## 2. Stack and where each piece is used

|Tech|Where|Why|
|---|---|---|
|**Go + Gin**|handlers, routes, middleware|HTTP API|
|**PostgreSQL** (`database/sql`)|sessions, positions|persistence, constraints, TTL queries|
|**gorilla/websocket**|`internal/websocket/hub.go`|push channel, **dormant** (no broadcasts, no clients)|
|**Goroutine + `time.Ticker`**|cleanup scheduler, hub loop, pumps|background work|
|**JWT**|global `AuthMiddleware`|identity from Bearer header or web cookie|
|**Sentinel errors + `errors.Is`**|location service/handler|403 for non-members without leaking DB text|
|**expo-location**|`geolocation.ts`|permissions + GPS|
|**react-native-maps (OSM)**|`group-map-view.tsx`|native map, no Google API key|
|**Leaflet**|`group-map-view.web.tsx`|web map, OSM tiles, dynamic import to avoid SSR|
|**AsyncStorage / expo-secure-store**|`token-storage.ts`|access JWT native / refresh token in Keychain-Keystore; web uses cookies only|

### Backend layers

```text
routes/location.go -> location_handler.go -> location_service.go -> location_repository.go -> Postgres
                           |
                           \-> websocket/hub.go  (registered but dormant: no broadcasts)
```

**Concept: dependency injection of the hub.** The service gets the hub through `SetHub` after construction instead of building it inside the constructor. That avoids an initialization-order cycle and lets the same hub be shared with the handler. It also makes it easy to disable broadcasting without deleting the code, which is exactly what we did.

---

## 3. Database design (with concepts)

### `location_sessions`

|Column|Notes|
|---|---|
|`id`, `user_id`, `group_id`|UUIDs, FK with `ON DELETE CASCADE`|
|`started_at`, `expires_at` (NOT NULL)|TTL lives in the row|
|`stopped_at`|**NULL = still active** (soft stop)|
|`updated_at`|maintained by a `BEFORE UPDATE` trigger|

```sql
EXCLUDE (user_id WITH =, group_id WITH =) WHERE (stopped_at IS NULL)
```

This is migration `031`. The original constraint was `EXCLUDE (user_id WITH =) ...`, which is why the earlier notes said "one open session per user globally". That was a bug: a user could not share in two groups at once.

The migration drops every exclusion constraint on the table and adds the pair-based one. It was verified against a throwaway Postgres:

- two groups succeed;
- a duplicate in the same group is rejected;
- re-sharing after a stop succeeds.

**Concept: exclusion constraint.** A `UNIQUE` constraint is really "no two rows with equal values under `=`". An exclusion constraint generalizes that to _any_ operator (`=`, `&&`, distance...). Here it is equality on two columns, so it behaves like a composite unique rule, with one crucial extra: the `WHERE (stopped_at IS NULL)` makes it **partial**, applying only to currently active rows. Old, stopped sessions are history and are allowed to repeat the same `(user_id, group_id)`.

**Concept: why the DB, not just the code check.** `SELECT` then `INSERT` is a time-of-check/time-of-use race: two concurrent start requests can both see "no active session" and both insert. The database constraint is atomic under concurrency and across multiple server instances; the code check only produces a friendly error. A loser gets SQLSTATE `23P01`.

**Concept: btree vs btree_gist.** Equality-only exclusion constraints can use a plain `btree` operator class, so no `btree_gist` extension is needed. That is how Postgres resolves this constraint (`EXCLUDE USING btree (user_id WITH =, group_id WITH =)`). `btree_gist` is only needed when mixing equality with gist-friendly operators like range overlap. The old note claiming the migration silently required the extension was wrong.

**Concept: partial index.** `INDEX ... WHERE stopped_at IS NULL` stores index entries only for active rows. Most rows become history, so the index stays small and lookups for "current sessions" are fast. Same idea as the partial constraint above.

### `current_locations`

|Column|Notes|
|---|---|
|`user_id, group_id, session_id`|`UNIQUE(user_id, group_id)`|
|`latitude`, `longitude`|`DECIMAL(10,7)`|
|`accuracy, altitude, speed, heading`|nullable|
|`timestamp`|**client-supplied** fix time|

**Concept: upsert.** `INSERT ... ON CONFLICT (user_id, group_id) DO UPDATE SET ...` is one atomic statement meaning "insert the first row, overwrite later ones". It removes the classic check-then-insert race and keeps exactly one row per sharer.

**Concept: DECIMAL(10,7).** 7 decimals of a degree is roughly 1 cm, which is more precision than GPS actually provides. `DECIMAL` is exact, unlike `FLOAT`, so repeated writes never drift. The privacy trade-off is that the stored value is far more precise than a "nearby friends" feature would need.

**No PostGIS.** No distance, radius or geofence queries, so plain numeric columns are sufficient. PostGIS becomes the right choice the moment that changes (`geography` column, `ST_DWithin`, GiST index).

---

## 4. Backend deep dive

### 4.1 Service methods

- **StartSharing:** membership check, reject an existing active session, `expires_at = now + duration`, insert, re-read. No WS broadcast anymore.
- **StopSharing:** membership check, ownership check, `stopped_at = NOW()`, delete the position row. Still not wrapped in one transaction.
- **UpdateLocation:** membership check, active session, `IsActive()` (stopped_at nil and now < expires_at), upsert. No broadcast.
- **GetGroupLocations:** membership check first. `userID` was added to the signature specifically so the handler cannot forget it.
- **GetUserSession:** membership check, then the caller's own session.
- **CleanupExpiredSessions:** sweeper, no user context, no broadcast.
- **IsUserMember:** exposed so the WS handler can check membership before the upgrade.

**Concept: sentinel errors.** Instead of comparing error strings (`err.Error() == "..."`), each meaningful failure is a package-level `error` value. Handlers use `errors.Is(err, services.ErrNotGroupMember)` and return **403**. Anything else keeps its previous status. This prevents internal SQL text from reaching the client and makes the status mapping explicit. `ErrNotGroupMember` is shared with the split flow because the message and meaning are identical.

### 4.2 TTL: how expiry works (three layers)

|Layer|Mechanism|
|---|---|
|Query-time|`expires_at > NOW() AND stopped_at IS NULL` in active-session reads, so expired sessions are invisible immediately|
|Code-time|`IsActive()` in `UpdateLocation`|
|Background|1-minute ticker marks `stopped_at` on expired-but-unstopped rows and deletes positions older than 10 minutes|

Positions are also hidden by a 5-minute read filter. A sharer whose phone dies therefore disappears from the map within about 5 minutes and their row is deleted after 10 minutes, while the session itself expires at `expires_at`.

**Concept: lazy vs active expiry.**

- _Lazy_ expiry evaluates the deadline when data is read. Correctness is immediate and no job is required, but stale rows still occupy storage.
- _Active_ expiry is a sweeper that physically marks/deletes rows and can emit events.
- I use both: lazy makes correctness independent of the job's timing; active reclaims space.
- Since the WS broadcasters are gone, the sweeper no longer emits `session_end` either.

### 4.3 Handlers

- `StartSharing` binds `{duration_minutes}` with `binding:"required,min=5,max=480"`.
- `UpdateLocation` validates lat -90..90 and lng -180..180, and replaces a zero timestamp with server `time.Now()`.
- `GetLocations` now parses and forwards the caller's UUID (it used to throw it away with `_`), and joins sessions to positions, skipping positions with no active session.
- `respondMembershipError` is called at all five error sites; a membership failure short-circuits with 403.
- The WS handler performs the same check via `IsUserMember` **before** `Upgrade`, so an outsider never becomes a hub client.

### 4.4 The WebSocket hub (built, deliberately dormant)

**Structure:**

- `Hub.groups map[uuid][]*Client`, Register / Unregister / Broadcast channels, one `Run` loop.
- `ReadPump` + `WritePump`, buffered `Send` of 256, 54 s ping ticker.

**What was cut:**

- All four `BroadcastToGroup` calls were removed from `location_service.go` (session start, session end, location update, cleanup).
- The route, handler, hub goroutine, message models and the unused frontend client remain.

**Auth correction to the old notes:**

- The location WS route is _not_ on the public allowlist, so the global middleware runs.
- `ExtractToken` accepts `Authorization: Bearer` **or** the web HttpOnly cookie, so a browser socket would in fact authenticate via cookie automatically.
- The real reason it is unusable is that native `WebSocket` cannot set an Authorization header and no client ever connects.
- Chat's `/ws/groups/:groupId` _is_ public and validates `?token=` inside `ServeWS`, with a cookie fallback for web.

**Dormant bugs (not exercised today, fix before enabling):**

- The service passed `models.*` while the hub type-switch matched `websocket.*`, so updates would arrive as `{type:"message",...}`.
- `broadcastToGroup` sends to the unbuffered `Unregister` channel from inside the same `Run` loop, which deadlocks on a full buffer.
- `unregisterClient` closes `Send` while a pong write may race it.
- A client-sent `location_update` is re-broadcast verbatim without validation or persistence.

**Concept: buffered channel and backpressure.** `Send: make(chan Message, 256)` lets a briefly slow client absorb bursts. When the buffer fills, the producer has to decide: block everyone, or drop/kick that client. The current code tries to kick via `Unregister`, but because `Run` itself is the broadcaster at that moment, the send has no receiver: the classic self-deadlock. A buffered/non-blocking unregister or a `done` channel is the fix.

### 4.5 Comparison with chat

||Chat|Location|
|---|---|---|
|Live transport shipped|WebSocket|REST polling|
|WS auth|public route + `?token=` or cookie|global middleware (Bearer or cookie), but **no client connects**|
|Membership on connect|none (known gap)|checked before `Upgrade`|
|Data|append-only messages|one upserted row per user/group|
|Lifecycle|permanent|TTL session + sweeper|
|Expiry handling|token expiry only checked at handshake; open socket stays alive|client countdown + server TTL; dormant socket|
|Broadcasts|active|removed; hub inert|

---

## 5. Frontend deep dive

### Permissions

- Foreground only.
- `requestForegroundPermissionsAsync()` runs the first time `fetchMyLocation()` is called, i.e. **on screen open**, not only on Share.
- The permission strings in `app.json` were reworded to mention showing yourself on the map.

### Own location

- `fetchMyLocation()` runs on mount and every 30s while not sharing (`myLocationIntervalRef`); while sharing, the 10s `sendLocationUpdate` calls the same function.
- It feeds a local blue marker: a custom `Marker` on native (with `TouchableOpacity` now correctly imported) and a pulsing blue Leaflet `divIcon` on web.
- In the Expo Go / no-native-maps fallback it appears as a "You — your location • not shared" card.
- The map's `initialRegion` / `fitBounds` includes it, and the web recenter button now appears even when nobody else is sharing.

### Self de-duplication

- `loadLocations` filters out the row whose `session_id` matches `selfSessionIdRef`.
- That ref is populated from `GET /session` on mount and from the `start` response, and cleared on stop/expiry.
- Without this, you would see yourself twice: the green avatar marker from the server plus the blue dot.

### Error surfacing

- If the GPS call fails or permission is denied, a red banner says "... Enable location access to see yourself on the map."
- It disappears once a fix succeeds.

### State mirror refs

- `isSharingRef`, `timeRemainingRef` and `selfSessionIdRef` mirror state so interval callbacks never read stale closures.
- This matters because the timers are created once in a `useEffect` with `[groupId]` dependencies.

### Polling and expiry

- `loadLocations` runs every 5s, with a `JSON.stringify` equality check before `setLocations`.
- A server error containing "no active location sharing session" triggers `handleSessionExpired()`.
- The 1s client countdown also ends at zero and clears the self-session ref.

### Map

- `fitMapToMarkers` computes a padded bounding box (1.5×, minimum delta 0.01) and only runs on first load or when the sharer count changes, so it does not fight manual panning.
- Web uses a dynamic `import('leaflet/dist/leaflet.js')` to avoid SSR issues.

### Unused code

- `services/websocket.ts`: reconnecting client with 1-2-4-8-16 s backoff and 30 s ping, hard-coded placeholder URL, zero importers.
- `LocationService.getWebSocketURL()`.

### Background reality

- Updates come from JS `setInterval`, which is suspended when the app is backgrounded.
- True background sharing would need `expo-task-manager`, background permission and iOS `UIBackgroundModes`. We intentionally skipped it for now.

**Concept: memoized map.** `GroupMapView` is wrapped in `memo` with a custom comparator that ignores unchanged `locations` / `userLocation` / `showUserLocation` references. Combined with the `JSON.stringify` guard, this prevents Leaflet markers being torn down and rebuilt on every poll.

---

## 6. Why this, why not that (design choices)

### Why REST polling instead of WebSocket?

Stateless, proxy-friendly, works with the existing Bearer/cookie auth, and about 5 s staleness is fine for a map. Load is tiny: one GET per viewer per 5 s.

I built the hub, then deliberately disconnected the broadcasters rather than delete it. Keeping the code makes a later migration cheaper, while removing all runtime coupling means there is no deadlock/spoofing surface in production.

**Next step:** unify the message envelope, fix the hub loop, add a short-lived WS ticket for native, then switch with REST as fallback.

### Why not SSE?

SSE is simpler for server-to-client push over plain HTTP. But positions also flow client-to-server, and browser `EventSource` cannot set headers either, so it has the same auth problem for web. SSE for downloads + PUT for uploads would be a reasonable middle path.

### Why upsert one row per user instead of storing every position?

The feature only needs the latest position. One row means a tiny table, fast indexed reads, and nothing sensitive accumulating. Deleting on stop/leave is a privacy feature.

**Trade-off:** no trail or replay. Add an append-only `location_history` table with retention if that is ever needed.

### Why sessions with a fixed TTL instead of an on/off toggle?

Privacy by default: sharing ends if the user forgets or the phone dies. It also gives the UI a countdown and lets the server expire stale shares without any client call.

### Why an exclusion constraint on `(user_id, group_id)` instead of a code check?

The code check is friendly but racy; the DB constraint is atomic across concurrent requests and multiple instances. It is scoped to the pair so the same user can share in two different groups simultaneously. The earlier user-global version incorrectly forbade that and was fixed in migration 031.

A partial **unique** index would be an equally correct, simpler alternative for pure equality; exclusion constraints earn their keep when the rule involves operators like time-range overlap.

### Why `stopped_at` (soft stop) instead of deleting sessions?

Keeps an audit trail and makes "active" one simple predicate. FKs with `ON DELETE CASCADE` still remove positions when the user/group is deleted. Leaving a group now explicitly stops and deletes that group's rows via `CleanupUserLocations(userID, groupID)`.

### Why a separate `current_locations` table?

Sessions are lifecycle data (who, how long); positions are high-write data. Separating them keeps session rows stable and the position table tiny.

### Why DECIMAL instead of FLOAT/PostGIS?

Exact and simple for display-only coordinates. PostGIS is the right choice the moment distance, radius or geofencing appears.

### Why 10 s update and 5 s poll?

Freshness vs battery. Worst-case visible lag is about 15 s.

**Better:** adaptive intervals, `distanceInterval`, and pausing the poll when no one is sharing.

### Why a 5 min read window plus 10 min delete?

Two defenses: the read filter hides stale positions immediately, the delete reclaims storage later. The gap avoids deleting a row that might still be valid.

### Why show my own position without sharing?

UX: you should see where you are on the map even if you opt out of sharing. The position never leaves the device until you press Share, so it costs privacy nothing.

### Why foreground-only?

True background location requires a much broader permission, a foreground-service notification on Android, Play Store justification, and real-device testing in a dev build. For a personal project that cost was not worth it; the design was deferred, not forgotten.

### Why a 1-minute ticker instead of cron/pg_cron?

No extra infra and the code is self-contained.

**Limits:** it runs on every instance (needs leader election or `FOR UPDATE SKIP LOCKED`), errors are currently swallowed, and there is no graceful shutdown.

### Why sentinel errors for membership?

A 403 is a precise, stable contract. Returning `err.Error()` would sometimes expose SQL/constraint text and would couple the client to English strings.

---

## 7. Known issues and fixes (ranked)

### Fixed since the last revision

|#|Was|Now|
|---|---|---|
|1|Membership checked only at start|All five service methods and the WS handler check it; `respondMembershipError` maps `ErrNotGroupMember` to 403|
|2|Removed members kept sharing until TTL|`LeaveGroup` / `RemoveMember` call `CleanupUserLocations(userID, groupID)`|
|3|Exclusion constraint was per user globally|Migration 031 makes it per `(user_id, group_id)`, so multi-group sharing works|
|4|Own location invisible unless sharing|Own GPS fetched on mount + 30 s while idle, drawn as a blue dot / "You" card|
|5|Duplicate self marker while sharing|Own row filtered out by `session_id` ref|
|6|Web recenter missing when only self existed|Recenter shown whenever any marker exists|
|7|Permission denial was silent|Red error banner|
|8|`TouchableOpacity` unimported in native map|Imported|

### Still open

|#|Problem|Fix|
|---|---|---|
|1|**No transactional stop/create.** Two statements each.|Wrap in one transaction; a crash between them leaves an orphan row (eventually cleared by the 5/10 min rules).|
|2|**`UpdateLocation` re-reads the whole group** to find its own row.|Use `RETURNING` from the upsert.|
|3|**Hub defects dormant, not fixed:** type mismatch, self-deadlock on full buffer, `close(Send)` vs pong race, unvalidated client `location_update`.|Fix before re-enabling push: one shared envelope type, buffered/non-blocking unregister, single owner of close, server-only broadcasts.|
|4|**Future client timestamp** keeps a row fresh forever (read filter and cleanup both use it).|Clamp to server time or clean by `created_at`.|
|5|**`user_email` leaks** in raw session payloads.|Return a response DTO.|
|6|**Raw `err.Error()`** still returned for non-membership failures.|More sentinels mapped to statuses.|
|7|**Concurrent start loser** gets a raw `23P01` mapped to 400.|Map the constraint violation to 409 Conflict.|
|8|**Cleanup ticker** runs on every instance, swallows errors, never stops.|Leader lock / `SKIP LOCKED`, log errors, context cancel.|
|9|**Env var mismatch:** WS builder reads `EXPO_PUBLIC_API_URL`, REST uses `EXPO_PUBLIC_API_BASE_URL`.|One variable.|
|10|**No background location** (deliberate deferral).|`expo-task-manager`, background permission, `UIBackgroundModes`.|
|11|**No tests.**|Unit-test `IsActive`/TTL with a fake clock, repo tests against a test DB, hub tests with `-race`.|

---

## 8. Scaling and privacy

**Load model:** with S sharers and V viewers per group, requests/s is about `S/10 + V/5`. A 10-person group is about 3 requests/s of tiny indexed queries. Reads are cheap: one `current_locations` row per user plus a `group_id` index.

**What breaks first:**

1. Polling traffic scales with viewers, so move to push (WS/SSE).
2. The in-memory hub works on one instance only, so use Redis pub/sub for fan-out across replicas.
3. The cleanup ticker runs on every replica, so use leader election or `FOR UPDATE SKIP LOCKED`.
4. `UpdateLocation` reads the whole group per write, so use `RETURNING`.

**Concept: `SKIP LOCKED`.** It lets several workers claim disjoint rows from the same query without blocking each other, so the job is naturally distributed.

**Battery:** foreground-only, 10 s interval, `Balanced` accuracy, 15 s timeout. Improvements: `distanceInterval`, adaptive intervals, and idling when stationary.

**Privacy model:**

- Opt-in, scoped to one group, auto-expiring, latest position only, deleted on stop/leave.
- Own position stays on-device until sharing.
- Weak points that remain: full 7 dp precision, `user_email` in session payloads, and raw error strings.
- Ideas: coarsen precision, per-viewer visibility, "ends in X" reminder.

---

## 9. Interview Q&A

### Basics

**Q1. How does location sharing work end to end?** Start a session with a duration (membership checked, 403 otherwise). While active the client PUTs every 10 s; the server upserts one row per user per group. Members poll every 5 s. Stop or TTL removes the row. Your own GPS is also shown locally as a blue dot even when you are not sharing.

**Q2. Why isn't it using WebSocket?** The hub is built but I removed all broadcast calls and ship REST polling: no runtime coupling, no deadlock/spoofing surface. To enable it I need a unified message envelope, a hub-loop fix, and a native auth ticket; web would authenticate via the existing cookie.

**Q3. What are the endpoints?** `POST start`, `POST stop`, `PUT` update, `GET` locations, `GET session`, and the dormant `GET ws`.

**Q4. What does an update carry?** Latitude, longitude, optional accuracy/altitude/speed/heading, and client timestamp (defaulted to server time when missing).

### Database

**Q5. How do you guarantee one active session?** `EXCLUDE (user_id WITH =, group_id WITH =) WHERE (stopped_at IS NULL)`. It is atomic under concurrent starts and across instances. The code check is only for a friendly error.

**Q6. Exclusion constraint vs unique partial index?** For plain equality they are equivalent; `CREATE UNIQUE INDEX ... (user_id, group_id) WHERE stopped_at IS NULL` is simpler and needs no special operator class. Exclusion constraints shine for overlap rules such as "no two active time ranges". Mine only uses `=` so btree suffices, with no `btree_gist` needed.

**Q7. What is an upsert and why here?** One atomic `INSERT ... ON CONFLICT DO UPDATE`; perfect for "latest position per user per group" with no check-then-insert race.

**Q8. Why store only the latest position?** Simpler and private; history would need a separate table and retention policy.

**Q9. Which indexes matter?** Partial index on active sessions, `group_id` on positions for the poll query, partial `expires_at` index for the sweeper.

**Q10. Why DECIMAL(10,7)?** Exact numeric; about 1 cm precision, more than GPS provides. PostGIS only if spatial queries appear.

**Q11. What happens on group delete vs member removal?** `ON DELETE CASCADE` removes sessions and positions on group delete. On member removal/leave we now also stop their sessions and delete their rows **in that group only**.

**Q12. Can one user share in two groups at once?** Yes, after migration 031. The old user-global constraint incorrectly blocked it.

### TTL and cleanup

**Q13. How does a session expire?** Three ways: SQL filters hide it, `IsActive()` rejects updates, and a 1-minute sweeper marks `stopped_at` and deletes positions older than 10 minutes.

**Q14. Why both lazy and active expiry?** Lazy is instantly correct with no job dependency; active reclaims storage. Since broadcasts were removed, the sweeper no longer emits events either.

**Q15. Phone dies mid-share?** Updates stop; the position disappears from reads after 5 min, is deleted after 10 min, and the session expires at `expires_at`.

**Q16. Problem with client timestamp?** A future timestamp stays fresh forever. Clamp to server time or sweep by `created_at`.

**Q17. Cleanup ticker issues?** Per-instance, errors swallowed, no shutdown. Fix with leader election/`SKIP LOCKED`, logging, and context cancel.

### Concurrency

**Q18. Two simultaneous starts for the same group?** The DB exclusion constraint rejects one with `23P01`. Today that surfaces as a 400; the plan is to map it to 409 rather than leaking SQL text.

**Q19. Describe the dormant hub deadlock.** `broadcastToGroup` runs inside the hub loop; on a full buffer it sends to `Unregister`, which only that same loop reads, so it waits on itself.

**Q20. And the panic risk?** `unregisterClient` closes `Send` while `ReadPump` may still send a pong; no `recover`. Neither path is reachable today because nothing broadcasts or connects.

### Security and privacy

**Q21. Biggest privacy bug, fixed?** It was membership checked only at start. Now every REST route and the WS handshake check membership and return 403. Remaining concerns are precision, `user_email`, and raw error strings.

**Q22. Member leaves while sharing?** Their sessions are stopped and their position rows deleted for that group.

**Q23. Spoofing risk?** The WS client-push path is dormant; the REST path validates the session and coordinate bounds. Before enabling WS, drop the verbatim client `location_update` rebroadcast.

**Q24. Sensitive data leaks?** Membership errors now use a sentinel; `user_email` in session payloads and generic raw errors remain to fix.

**Q25. Privacy by design?** Opt-in, group-scoped, auto-expiring, latest-only, deleted on stop/leave, and own GPS never uploaded unless you opt in.

### Frontend

**Q26. Why does sharing stop when backgrounded?** JS timers are suspended. True background needs a task manager, background permission and `UIBackgroundModes`; we deliberately skipped it for now.

**Q27. How do you save battery?** Balanced accuracy, 10 s interval, 15 s timeout. Better: distance filtering, adaptive intervals, and idling when stationary.

**Q28. Why compare `JSON.stringify` before `setLocations`?** Polls return new objects each time; skipping equal data avoids re-renders and map jitter. The memoized `GroupMapView` compounds that.

**Q29. How do map failures degrade?** Web uses Leaflet via dynamic import; Expo Go or a missing native module falls back to a text list that now also shows you.

**Q30. What if permission is denied?** A red banner explains it; the map still shows others. No crash, no silent failure.

### Scaling and improvement

**Q31. How would you move to real-time push?** Fix the hub loop and envelope, add a native WS ticket, validate membership on connect (already done), broadcast only from validated REST writes, add read limits/deadlines, use Redis pub/sub, and keep REST as fallback.

**Q32. Distance/geofencing?** Haversine client-side for display, or PostGIS `geography` + `ST_DWithin` + GiST for server alerts.

**Q33. Store a trail?** Append-only `location_history(session_id, lat, lng, ts)` with time partitioning and retention, plus explicit consent.

**Q34. How would you test it?** None today. Fake-clock unit tests for TTL, repo integration tests for upsert/constraint/cleanup, and `httptest` + two gorilla clients under `-race` for the hub.

**Q35. What would you do differently?** Most of the old list is now done: membership everywhere, multi-group constraint, own dot, sentinel 403s. Remaining: transactional stop, `RETURNING` instead of re-read, one WS design shared with chat, clamped timestamps, and tests.

**Q36. Why did you disconnect the WS instead of deleting it?** The code is useful reference for a later push migration, but leaving broadcasters in place meant shipping dormant deadlock/spoofing code paths. Cutting the four broadcast call sites removed all runtime behavior while keeping the implementation.

---

## 10. Numbers cheat-sheet

|Item|Value|
|---|---|
|Session duration|5 to 480 min|
|Client update interval (sharing)|10 s|
|Own-location refresh (not sharing)|30 s|
|Client poll interval (others)|5 s|
|Read freshness window|5 min|
|Position delete threshold|10 min|
|Sweeper interval|1 min|
|Coordinate precision|DECIMAL(10,7), about 1 cm|
|WS ping / buffer|54 s / 256 messages (dormant)|
|GPS call timeout|15 s|
|Map fit padding|1.5×, min delta 0.01|
|Membership failure status|403 via `ErrNotGroupMember`|
|Active-session constraint|`(user_id, group_id)`, partial on `stopped_at IS NULL`|

## 11. Interview tips

- Lead with the flow, be upfront that live view is REST polling, and add that your own dot is local-only until you opt in.
- Present the WS as **built, deliberately disconnected, with a concrete re-enable checklist**, not as an unexplained auth failure.
- Say clearly: **"Every location path checks membership; a user can share in multiple groups; leaving a group stops sharing immediately."**
- Keep these phrases ready: _"upsert one row per user per group"_, _"partial exclusion constraint on the user-group pair"_, _"lazy plus active expiry"_, _"sentinel errors mapped to 403"_, _"foreground-only by design, background deferred"_.