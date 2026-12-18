# 04b — Presence Lifecycle: Join, Roster, Heartbeat, Leave, Crash

**Series:** 04a Overview & Storage → 04b Presence Lifecycle → 04c Flusher → 04d Typing & Patterns

_Code pointers (reference only): `internal/ws/client.go` (join/leave/heartbeat), `internal/bus/bus.go` (Redis helpers)._

---

## Flow — Presence

### Step 1: Join

1. The socket registers in the local room first (so it can receive the broadcast that announces it).
2. The connection calls `AddPresence`: `ZADD presence:<G> <now> userID:connID`.
3. The group is **marked dirty** in the Hub (`markDirty`): `dirty[G] = true`, under the Hub mutex. Nothing is published yet (the flusher in 04c does that).
4. The roster is built (`OnlineUsers`, step 2 below) and sent **directly** to the joiner through its own `send` channel. This is never throttled, so the joiner sees the list immediately.

### Step 2: Roster read (`OnlineUsers`)

Redis holds _connections_; the UI wants _users_. `OnlineUsers` translates in four mini-steps:

1. **Prune:** `ZREMRANGEBYSCORE key -inf (now-150s)` removes entries not seen for 150s.
2. **Read:** `ZRANGEBYSCORE key (now-150s) +inf`.
3. **Dedupe:** split each member at `:`, keep the user ID in a seen-set (`alice:c1` and `alice:c2` become one `alice`).
4. **Sort:** Redis returns members ordered by _score_, which changes at every heartbeat. Sorting by user ID makes the output deterministic so every client sees the same stable list instead of a reshuffling one.

**Pruning is lazy.** There is no background cleaner. A stale entry may sit in the ZSET for a while, but it is harmless because every read filters by the cutoff first. Cleanup happens at the moment of use.

_Caveat on `split(":")`:_ it is safe only because user IDs and connection IDs are UUIDs (no colons). If an ID could contain `:`, split once from the right (conn ID is always the last piece).

Cost per read is roughly O(log N + M): find the cutoff in the skip list, then walk M members.

### Step 3: Heartbeat (every 54s)

On each tick of the ping ticker, the write pump does exactly two things:

1. `AddPresence` — a cheap `ZADD` that refreshes the score.
2. Sends a WebSocket **ping** (the client's pong resets the 60s read deadline).

It deliberately does **not** read a roster, mark dirty, or publish. A heartbeat does not change who is online, so there is nothing new to tell anyone.

Two independent liveness layers:

|Layer|Detects|Needs a live server?|
|---|---|---|
|Ping/pong (60s read deadline)|A dead socket on _this_ server|Yes|
|ZSET score + 150s window|A dead connection anywhere, even a dead server|No|

**Where the numbers come from:**

- `pingPeriod = pongWait × 9/10 = 54s`. Pinging at 90% of the window leaves a 6s buffer so network jitter cannot kill a healthy socket.
- `presenceTTL = 150s ≈ 2.8 × 54s`. A live connection can miss two full heartbeats and still be under the cutoff, so one slow Redis call or GC pause never flickers a user offline. (The 2.8× tolerance is a reading of the constants, not a documented requirement.)

### Step 4: Clean leave

When the write pump exits it calls `RemovePresence` (`ZREM userID:connID`) and **marks the group dirty**. There is no direct frame because the socket is closing.

Removal is keyed by connection, so closing one tab does not mark a user offline while another tab is open. The user only leaves the roster when their _last_ connection is gone.

### Step 5: Server crash

If a server is hard-killed (`kill -9`), no `ZREM` ever runs and no leave event fires. The entries keep their old scores. Once they are older than 150s, the next `OnlineUsers` call prunes them. **The flusher (04c) also detects this:** it rebuilds the roster for every active group each tick, sees it differs from `lastSent`, and publishes the corrected roster. So a crash is reflected on screens without waiting for some unrelated join/leave.

The 150s is measured from each entry's _last score_, not from the moment of the crash.

---

## Event-to-frame summary

|Event|ZSET write|Direct to joiner|Marks dirty|Group broadcast|
|---|---|---|---|---|
|Connect|`ZADD`|yes (immediate roster)|yes|next 3s tick|
|54s heartbeat|`ZADD` refresh only|no|**no**|**no**|
|Clean disconnect|`ZREM`|n/a|yes|next 3s tick|
|Server crash|none (stale score)|n/a|no|next tick after the entry crosses 150s (roster differs from `lastSent`)|

---

## Topics explained

### Why the heartbeat must not broadcast (the O(C²) problem)

With C connections in one group, one roster broadcast costs C socket writes. If each of the C heartbeats (per 54s) also broadcast, that is C events × C writes = **C²** per window. At C = 1,000 that is 1,000,000 writes; at 50K it is 2.5 billion. And a heartbeat changes nothing about who is online, so every one of those writes is wasted — and heartbeats never stop, so the load would be permanent. Hence the heartbeat is a silent `ZADD` only.

### TTL-style failure detection vs explicit disconnect

Explicit `ZREM` is fast and precise but never runs on a crash. A last-seen window converges with no cooperation from the dead server, at the cost of up to 150s delay. Live sockets heartbeat every 54s, comfortably inside the window, so they are never falsely expired. The two paths are layered: clean path for speed, window for safety.

### Why prune on read (and the alternative)

Stale entries are harmless until read, and reads prune first, so no timer is needed. A periodic prune would be extra machinery for no correctness gain. The one real gap of read-time pruning is a quiet group where nobody triggers a read; the flusher's per-tick compare (04c) closes that gap.

---

## Worked example: multi-tab + crash

Alice opens two tabs in group G. Each socket gets a distinct `connID`: `ZADD ... alice:c1` and `ZADD ... alice:c2`. `OnlineUsers` sees two members but dedupes to `["alice"]`. She closes one tab: `ZREM alice:c1`, group marked dirty, next tick publishes `["alice", ...]` (unchanged content) — she is still online. The server hosting her other tab is then `kill -9`'d: no `ZREM`. Her entry's score freezes; after 150s the next tick's `OnlineUsers` prunes it, the roster differs from `lastSent`, and the flusher publishes a roster without Alice.

---

## Constants (this part)

|Constant|Value|Why|
|---|---|---|
|`presenceTTL`|150s|Stale-connection cutoff (≈2.8 heartbeats)|
|`pongWait` / read deadline|60s|Socket liveness|
|`pingPeriod`|54s|`pongWait * 9/10` — heartbeat/ping before the deadline|

## Failure modes (this part)

|Situation|Behavior|
|---|---|
|User opens several tabs|Multiple ZSET members, deduped to one user in the roster|
|One tab closes|Only that connection is removed; user stays online|
|Client's wifi drops, server alive|Ping/pong deadline (~60s) closes the socket, normal leave flow runs|
|Server hard-killed|Stale scores pruned after 150s; flusher notices the roster change and publishes|
|Redis unavailable|Presence writes/reads fail and are logged; chat messages still save|
|Two users named alike|Roster uses UUIDs; username is only a display label|

## Key points (this part)

- **Presence is per connection, displayed per user.**
- **Heartbeat is deliberately silent:** a ZADD refresh, never a broadcast. This is the main scaling trick.
- **Pruning is lazy**, done on read.

---

## Possible interview questions (this part)

4. Why doesn't the heartbeat broadcast? Give the math. _Cue: C heartbeats × C fan-out = C², for zero new information; heartbeat is ZADD only._
6. A server is `kill -9`'d. How does Alice disappear? _Cue: no ZREM; score freezes; after 150s `OnlineUsers` prunes it; the tick sees roster != lastSent and publishes._
9. Why does pruning happen on read instead of via a background job? _Cue: clean at moment of use; reads filter by cutoff anyway; the tick covers quiet groups._
10. Why sort the roster? _Cue: Redis orders by score, which changes every heartbeat; sort makes output deterministic._
