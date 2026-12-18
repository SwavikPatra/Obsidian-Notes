# 06c — The Central WebSocket Hub: Presence, Ops & Reference

**Purpose:** the in-memory component on each worker that owns all local sockets, groups them into rooms, and fans out payloads without locking the hot path. It is the "central hub" people ask about. Note it is **per worker**, not global.

_Code pointers: `app/ws/hub.py`, `app/ws/client.py`, `app/bus.py`, `app/server.py`._ _Related: [[01 — Server & Request Routing]] (lifespan, subscriber wiring, shutdown sequence)._

> [!info] How to read this note Snippets marked **(real)** are copied from the codebase. Snippets marked **(illustrative)** are reconstructed from the description of the design, so check them against the source before quoting line numbers in an interview. Each step ends with a foldable **Check yourself** box. Answer out loud first, then unfold.

> [!abstract] This is note 3 of 3 (original note 06, split)
> 
> - **[[Projects/Distributed chat project (Python)/Hub system/06a - Hub Foundations and Message Flow]]:** §1-5 + Q1-Q4. How a message travels and why it is lock-free.
> - **[[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle]]:** §6-10 + Q5-Q9. What happens to one client.
> - **06c (this note):** §11-13 + Q10-Q12 + Part 3. Presence, ops, weak-spot table, cheat sheet.
> 
> Section and question numbers are unchanged from the original, so "§8" or "Q5" always means the same thing. Where this note says "§9" (the chain reaction), it is in 06b. Part 3 below references everything, so use it as the last-minute revision sheet after 06a and 06b.

---

## Contents

- **Part 1 (steps):** [[#11 - Presence coalescing|11 Presence]] · [[#12 - Stats and shutdown|12 Stats/shutdown]] · [[#13 - Known weak spots|13 Weak spots]]
- **Part 2 (Q&A):** [[#Q10 - Presence rate limiting|Q10]] to [[#Q12 - Shutdown without dead sockets|Q12]]
- **Part 3 (reference):** [[#Constants]] · [[#Worked example]] · [[#Failure modes]] · [[#Summary]]
- **In the other notes:** [[Projects/Distributed chat project (Python)/Hub system/06a - Hub Foundations and Message Flow#1 - Big picture|1-5 (big picture to actor model)]] · [[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle#6 - Buffers and backpressure|6-10 (buffers to rooms)]]

> [!warning] Weak spots to revise twice (the one that belongs to this note)
> 
> 1. [[#11 - Presence coalescing]] — heartbeat (silent ZADD) vs snapshot (full roster), and why O(C²).
> 
> The others are in [[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle]]: §8 (a full queue evicts; the write task only sends), §6 (256 drops, 64 evicts), Q5 (no `done` channel in Python).

> [!bug] Common mix-ups (from practice) that belong to this note
> 
> - **Heartbeat** = silent Redis liveness refresh. **Snapshot** = full roster sent to everyone.
> 
> The other mix-ups are in [[Projects/Distributed chat project (Python)/Hub system/06a - Hub Foundations and Message Flow]] (`broadcast` returning an eviction count) and [[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle]] (read_pump vs write_pump, 256 vs 64, no `done` channel, late cleanup).

---

# Part 1 - Detailed explanation

## 11 - Presence coalescing

**Presence = "who is online in this group right now."** Think of the green dots.

||Heartbeat|Snapshot|
|---|---|---|
|When|every 54s, in `write_pump`|on `mark_dirty()` (join/leave), flushed every 1s|
|Goes to|**Redis only** (`add_presence` ZADD)|**everyone in the group**, via the normal publish path|
|Carries|"this user is still alive"|the **full roster**, like `{"type":"presence","group_id":"uuid","online":["uuid-a","uuid-b"]}`|
|Notifies users?|No, silent|Yes, that is how UIs update|

Why snapshots need a limit: a snapshot goes to **every client**. With C clients, one snapshot = C frames. If C clients join at once (after a restart), each join would trigger its own snapshot, giving C joins × C frames = **O(C²)**. 100 clients mean 10,000 frames in a second.

The fix is a dirty set plus one background task owned by the Hub. **(real)** `app/ws/hub.py`:

```python
def mark_dirty(self, group_id: str) -> None:
    self.dirty.add(group_id)

async def _flush_presence(self) -> None:
    while True:
        await asyncio.sleep(PRESENCE_PUBLISH_INTERVAL)       # 1 second
        groups = tuple(self.dirty)
        self.dirty.clear()
        for group_id in groups:
            online = await self.bus.online_users(group_id)
            if online == self.last_sent.get(group_id):
                continue
            self.last_sent[group_id] = online
            frame = {"type": "presence", "group_id": group_id, "online": online}
            await self.bus.publish(
                group_id, json.dumps(frame, separators=(",", ":")).encode()
            )
```

At most **one snapshot per dirty group per second**. A burst of 100 joins produces one publish. The flusher **skips** groups whose roster is unchanged (`last_sent` compare), and snapshots are **full state, not diffs**, so a skipped frame is repaired by the next one.

Why no mutex: `dirty` and `last_sent` are touched only in event-loop code. The loop snapshots and clears `dirty` *before* awaiting Redis, so marks arriving during the await are retained for the next tick. `Bus.online_users` itself prunes entries older than 150s, dedupes by `userID` and sorts — so a hard-killed worker is reflected even without a leave event.

> [!question]- Check yourself
> 
> 1. Heartbeat vs snapshot: what does each do and who is notified?
>     
> 2. Why O(C²) without coalescing?
>     
> 3. Why is skipping a snapshot safe?
>     
> 4. Why no mutex for `dirty`?
>     
> 
> > [!success]- Answers
> > 
> > 1. Heartbeat: silent Redis ZADD refresh. Snapshot: full roster published to the group.
> > 2. Every join marks dirty and every snapshot goes to all C clients: C × C.
> > 3. Snapshots are full state, not deltas, so the next one fixes everything.
> > 4. Single-threaded event loop; the set is cleared before any `await` on Redis.

## 12 - Stats and shutdown

**Stats.** `GET /stats` is present on each server (`app/server.py`) and returns `{"connections": N, "rooms": M}` from the Hub — it was ported for load-test visibility, with the load scripts reading it directly on `:8001`–`:8003` while normal traffic goes through the balancer on `:8080`. `Hub` exposes `room_count()`, `connection_count()` and `snapshot(group_id)` as commands processed by the single owner task, so counts are always consistent with `rooms`. They are exercised in `tests/test_ws_hub.py`.

**Shutdown.** Coordinated by the lifespan in `app/server.py`:

```python
try:
    await asyncio.wait_for(hub.drain(), timeout=SHUTDOWN_TIMEOUT)   # 15s
except TimeoutError:
    log.warning("shutdown: timed out draining websocket clients")
await hub.close()
await bus.close()
await pool.close()
```

`Hub.drain()` gathers `force_close()` for every client in every room, so each gets a clean close (code 1008) while its write pump is still alive. `Hub.close()` cancels `_run` and `_flush_presence`, awaits them, and clears `rooms`. `python -m app.main` passes the same 15s value as uvicorn's `timeout_graceful_shutdown`.

> [!question]- Check yourself
> 
> 1. How do you get connection counts without a lock?
>     
> 2. Why gather `force_close()` before cancelling the Hub tasks?
>     
> 3. What does the 15s timeout protect?
>     
> 
> > [!success]- Answers
> > 
> > 1. Through the same `_run` command loop that owns `rooms`: `len(rooms)` and a sum over set sizes.
> > 2. So clients receive a clean close frame while write pumps are still alive.
> > 3. It bounds shutdown so one stuck socket cannot hang the process indefinitely.

## 13 - Known weak spots

Good material for "what would you improve?" questions.

|#|Weak spot|Why it matters|Possible fix|
|---|---|---|---|
|1|No read deadline / pong handling|A half-open socket lingers until a write fails or the 150s ZSET window expires|Track pongs and close on a missed deadline like Go|
|2|`dispatch` drops frames at 256|Messages can be lost for a busy worker|Per-group queues, backpressure, or a durable fan-out|
|3|Redis pub/sub has no replay|Frames during a Redis blip or the 3s gap are lost|History backfill exists; a durable log would remove the gap|
|4|Design A: every worker gets every group's frames|Wasted work as the fleet grows|Per-group subscription or shard groups by worker|
|5|`broadcast` returns an eviction count, not delivery status|Callers can't tell "no room" from "delivered"|Return a richer result|
|6|Eviction drops the connection, not just a message|An evicted client misses frames until it reconnects|Resume from the last message id|
|7|DB save errors in `read_pump` aren't converted to error frames|Connection ends without a friendly `could not save message`|Wrap the save in try/except and `send_error`|
|8|`send_error` uses the same 64-slot queue|A full queue can drop the error itself|Reserve a control-frame slot|

> [!question]- Check yourself
> 
> 1. Which weak spots lose messages?
>     
> 2. What replaces Go's read deadline?
>     
> 3. Name two fixes for the drop-on-full policy.
>     
> 
> > [!success]- Answers
> > 
> > 1. #2 (queue drop), #3 (Redis gap), #6 (eviction), #8 (dropped error frames).
> > 2. Nothing equivalent — send timeouts plus the 150s ZSET window (#1).
> > 3. Per-group queues; durable fan-out; or backpressure to the publisher instead of dropping.

---

# Part 2 - Interview Q&A

Each answer is a model answer you can say in about 30 seconds, with the keywords to hit.

## Q10 - Presence rate limiting

**Where does presence rate-limiting live, and why?**

In the Hub: `mark_dirty(group_id)` just adds to a set on join/leave, and `_flush_presence` wakes once per second, clears the set, rebuilds each dirty group's roster via `online_users`, and publishes only if it differs from `last_sent`. A snapshot goes to every client, so a burst of joins would cause O(C²) deliveries. Coalescing bounds that, and full snapshots make skips safe.

**Keywords:** dirty set, 1-second ticker, `last_sent`, join/leave only, O(C²).

## Q11 - Stats without locking rooms

**How do you get connection counts without locking the rooms?**

`room_count()` and `connection_count()` are commands on the same queue, so `_run` computes `len(self.rooms)` and a sum over room sets inside the owner task. No lock, no atomics. `GET /stats` on each server now exposes those two counts over HTTP for the load tests; it is a thin read of the owner-task state, not a separate source of truth.

**Keywords:** owner task, queue command, no lock, `/stats` per server.

## Q12 - Shutdown without dead sockets

**How does shutdown avoid dead sockets?**

The lifespan calls `hub.drain()` under a 15s timeout: it gathers `force_close()` for every client while write pumps are still alive, so every socket gets a clean close. Then `hub.close()` cancels the two owner tasks and clears the rooms, followed by `bus.close()` and `pool.close()`. No task leaks and no socket is left half-open by the server itself.

**Keywords:** `drain()` first, 15s bound, code 1008, cancel owner tasks, close bus/pool.

---

# Part 3 - Reference

## Constants

|Constant|Value|Effect|
|---|---|---|
|`SEND_BUFFER`|64|Per-client queue depth; overflow evicts|
|`BROADCAST_QUEUE_DEPTH`|256|Hub command queue depth; overflow drops with a warning|
|`PRESENCE_PUBLISH_INTERVAL`|1s|Snapshot coalescing window|
|`WRITE_WAIT`|10s|`asyncio.wait_for` timeout per socket write|
|`PONG_WAIT`|60s|Only used to derive the ping period|
|`PING_PERIOD`|54s|`PONG_WAIT * 9 // 10`|
|`MAX_MESSAGE_SIZE`|4096|Max inbound frame size in bytes|
|`MAX_CONTENT_LENGTH`|4000|Max message content in characters|
|`TYPING_THROTTLE`|1.0s|Per-connection typing relay throttle|
|`RETRY_DELAY` (bus)|3s|Wait before resubscribing to Redis|
|`PRESENCE_TTL` (bus)|150s|Stale-connection cutoff|
|`OP_TIMEOUT` (bus)|3s|Redis op timeout|
|`SHUTDOWN_TIMEOUT` (server)|15s|Bound on `hub.drain()`|

## Worked example

Worker 1 has Alice and Bob in room G; worker 3 has Carol in its own room G. A message to `group:G` reaches both workers. Worker 1's subscriber calls `hub.dispatch` → `broadcast`, and the owner task pushes the bytes into Alice's and Bob's `send` queues. Alice's write pump writes them. Bob's socket has stopped reading; after 64 queued frames the next `put_nowait` raises `QueueFull`, so Bob is discarded and closed with 1008. Alice and room G keep working. Carol's worker has its own independent room. Later Alice disconnects; the room set becomes empty and `unregister` deletes it. Meanwhile the presence flusher sees `dirty = {"G"}` from the join/leave events and publishes one full roster to `group:G` on its next 1s tick.

## Failure modes

|Situation|Behavior|
|---|---|
|Client not reading|Evicted after its 64-slot buffer fills; closed with 1008|
|Hub command queue full|`dispatch` logs a warning and drops the frame|
|Broadcast for a group with no local clients|No-op; loop over an empty set|
|Redis connection drops|`Bus._run` retries after 3s; frames in the gap are lost|
|Client dies silently|Receive error or write timeout; cleanup chain runs|
|DB save fails in `read_pump`|Exception ends the connection; nothing published|
|Shutdown with live clients|`drain()` closes them all within 15s, then tasks are cancelled|
|Duplicate cleanup calls|`discard`, `closed` flag and guarded `close()` make them harmless|

## Summary

The Hub is a per-worker registry of rooms owned by a single `asyncio.Task` fed through an `asyncio.Queue` — no mutex, no per-room tasks. `register`/`unregister`/`broadcast`/`snapshot` are commands, so joins and broadcasts are serialized. Payloads are encoded once and pushed into 64-slot client queues; slow clients are evicted instead of blocking the group, and a 256-deep command queue drops frames with a warning when overwhelmed. The Hub also coalesces presence snapshots to one per dirty group per second and closes every socket cleanly on a 15s drain.

---

_Previous: [[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle]] · Start of series: [[Projects/Distributed chat project (Python)/Hub system/06a - Hub Foundations and Message Flow]]._
