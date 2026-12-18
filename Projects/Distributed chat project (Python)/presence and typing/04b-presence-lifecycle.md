# 04b — Presence Lifecycle: Join, Roster, Heartbeat, Leave, Crash

**Series:** 04a Overview & Storage → 04b Presence Lifecycle → 04c Flusher → 04d Typing & Patterns

_Code pointers (reference only): `app/ws/client.py` (`join_presence`, `leave_presence`, `write_pump`), `app/bus.py` (`add_presence`, `remove_presence`, `online_users`)._

---

## Flow — Presence

### Step 1: Join

1. The socket is registered in the local room first (`await hub.register(...)`), so it can receive the broadcast that announces it.
2. `await client.join_presence()` calls `bus.add_presence(group_id, user_id, conn_id)` → `ZADD presence:<G> <now> userID:connID`.
3. The group is added to the Hub's dirty set (`hub.mark_dirty(group_id)` → `dirty.add(...)`). Nothing is published yet — the flusher in 04c does that.
4. The roster is built (`bus.online_users`) and sent **directly** to the joiner via `client.enqueue({"type":"presence", "group_id":..., "online":...})`. This direct send is never throttled, so the joiner sees the list immediately.

### Step 2: Roster read (`bus.online_users`)

Redis holds _connections_; the UI wants _users_. `online_users` translates in four mini-steps:

**(real)** `app/bus.py`:

```python
key = f"presence:{group_id}"
cutoff = int(time.time()) - PRESENCE_TTL
await self.client.zremrangebyscore(key, "-inf", cutoff)
members = await self.client.zrangebyscore(key, cutoff, "+inf")
users = set()
for member in members:
    if isinstance(member, bytes):
        member = member.decode()
    users.add(member.split(":", 1)[0])
return sorted(users)
```

1. **Prune:** `zremrangebyscore(key, "-inf", cutoff)` removes entries not seen for 150s.
2. **Read:** `zrangebyscore(key, cutoff, "+inf")`.
3. **Dedupe:** split each member at the first `:`, keep the user ID in a set (`alice:c1` and `alice:c2` become one `alice`).
4. **Sort:** `sorted(users)` makes the output deterministic (Redis returns members by score, which changes at every heartbeat), so every client sees the same stable list instead of a reshuffling one.

**Pruning is lazy.** There is no background cleaner. A stale entry may sit in the ZSET for a while, but it is harmless because every read filters by the cutoff first. Cleanup happens at the moment of use.

_Caveat on `split(":", 1)`:_ it is safe only because user IDs and connection IDs are UUIDs (no colons). If an ID could contain `:`, split once from the right (conn ID is always the last piece).

Cost per read is roughly O(log N + M): find the cutoff in the skip list, then walk M members.

### Step 3: Heartbeat (every 54s)

On each 54s timeout of the write pump's `send.get()`:

1. `bus.add_presence(...)` — a cheap `zadd` that refreshes the score.
2. Sends a WebSocket text frame `{"type":"ping"}` with a 10s `WRITE_WAIT` timeout.

It deliberately does **not** read a roster, mark dirty, or publish. A heartbeat does not change who is online, so there is nothing new to tell anyone.

Two independent liveness layers:

|Layer|Detects|Needs a live worker?|
|---|---|---|
|`read_pump` receive failure / 10s write timeout|A dead socket on _this_ worker|Yes|
|ZSET score + 150s window|A dead connection anywhere, even a dead worker|No|

**Where the numbers come from:**

- `PING_PERIOD = PONG_WAIT * 9 // 10 = 54s`. Pinging at 90% of the 60s window leaves a 6s buffer. Unlike Go, Python does **not** set a read deadline or handle pongs; `PONG_WAIT` only feeds this formula (a known weak spot).
- `PRESENCE_TTL = 150s ≈ 2.8 × 54s`. A live connection can miss two full heartbeats and still be under the cutoff, so one slow Redis call never flickers a user offline.

### Step 4: Clean leave

`client.leave_presence()` calls `bus.remove_presence(...)` → `ZREM userID:connID` and `hub.mark_dirty(group_id)`. It is invoked from `read_pump`'s `finally` block and again from the handler's cleanup — idempotent by design. There is no direct frame because the socket is closing; the flusher publishes the new roster.

Removal is keyed by connection, so closing one tab does not mark a user offline while another tab is open. The user only leaves the roster when their _last_ connection is gone.

### Step 5: Worker crash

If a worker is hard-killed, no `ZREM` runs and no dirty mark fires. The entries keep their old scores. Once they are older than 150s, the next `online_users` call prunes them. The flusher (04c) also sees the difference against `last_sent` and publishes the corrected roster — so a crash is reflected on screens without waiting for an unrelated join/leave.

The 150s is measured from each entry's _last score_, not from the moment of the crash.

---

## Event-to-frame summary

|Event|ZSET write|Direct to joiner|Marks dirty|Group broadcast|
|---|---|---|---|---|
|Connect|`zadd`|yes (immediate roster)|yes|next 1s tick|
|54s heartbeat|`zadd` refresh only|no|**no**|**no**|
|Clean disconnect|`zrem`|n/a|yes|next 1s tick|
|Worker crash|none (stale score)|n/a|no|next tick after the entry crosses 150s (roster differs from `last_sent`)|

---

## Topics explained

### Why the heartbeat must not broadcast (the O(C²) problem)

With C connections in one group, one roster broadcast costs C socket writes. If each of the C heartbeats also broadcast, that is C events × C writes = **C²** per window. At C = 1,000 that is 1,000,000 writes. And a heartbeat changes nothing about who is online, so every one of those writes is wasted — and heartbeats never stop, so the load would be permanent. Hence the heartbeat is a silent `zadd` only.

### TTL-style failure detection vs explicit disconnect

Explicit `zrem` is fast and precise but never runs on a crash. A last-seen window converges with no cooperation from the dead worker, at the cost of up to 150s delay. Live sockets heartbeat every 54s, comfortably inside the window, so they are never falsely expired. The two paths are layered: clean path for speed, window for safety.

### Why prune on read (and the alternative)

Stale entries are harmless until read, and reads prune first, so no timer is needed. A periodic prune would be extra machinery for no correctness gain. The one real gap of read-time pruning is a quiet group where nobody triggers a read; the flusher's per-tick compare (04c) closes that gap.

---

## Worked example: multi-tab + crash

Alice opens two tabs in group G. Each socket gets a distinct `conn_id`: `zadd ... alice:c1` and `zadd ... alice:c2`. `online_users` sees two members but dedupes to `["alice"]`. She closes one tab: `zrem alice:c1`, group marked dirty, next tick publishes `["alice", ...]` (unchanged content) — she is still online. The worker hosting her other tab is then hard-killed: no `zrem`. Her entry's score freezes; after 150s the next tick's `online_users` prunes it, the roster differs from `last_sent`, and the flusher publishes a roster without Alice.

---

## Constants (this part)

|Constant|Value|Why|
|---|---|---|
|`PRESENCE_TTL`|150s|Stale-connection cutoff (≈2.8 heartbeats)|
|`PONG_WAIT`|60s|Constant only — used to derive the ping period|
|`PING_PERIOD`|54s|`PONG_WAIT * 9 // 10` — heartbeat before the deadline|
|`OP_TIMEOUT`|3s|Redis ops (zadd/zrem/zrange) time out and log, never raise|

## Failure modes (this part)

|Situation|Behavior|
|---|---|
|User opens several tabs|Multiple ZSET members, deduped to one user in the roster|
|One tab closes|Only that connection is removed; user stays online|
|Client's wifi drops, worker alive|Receive error / write timeout ends the socket, normal leave flow runs|
|Worker hard-killed|Stale scores pruned after 150s; flusher notices the roster change and publishes|
|Redis unavailable|`online_users` returns `[]` and writes are logged; chat messages still save|
|Two users named alike|Roster uses UUIDs; username is only a display label|

## Key points (this part)

- **Presence is per connection, displayed per user.**
- **Heartbeat is deliberately silent:** a `zadd` refresh, never a broadcast. This is the main scaling trick.
- **Pruning is lazy**, done on read.
- **Python has no pong deadline**; socket liveness comes from receive/write failures plus the ZSET window.

---

## Possible interview questions (this part)

4. Why doesn't the heartbeat broadcast? Give the math. _Cue: C heartbeats × C fan-out = C², for zero new information; heartbeat is `zadd` only._
6. A worker is `kill -9`'d. How does Alice disappear? _Cue: no `zrem`; score freezes; after 150s `online_users` prunes it; the tick sees roster != `last_sent` and publishes._
9. Why does pruning happen on read instead of via a background job? _Cue: clean at moment of use; reads filter by cutoff anyway; the tick covers quiet groups._
10. Why sort the roster? _Cue: Redis orders by score, which changes every heartbeat; `sorted(users)` makes output deterministic._
