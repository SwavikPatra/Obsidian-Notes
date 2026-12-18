# 06c — The Central WebSocket Hub: Presence, Ops & Reference

**Purpose:** the in-memory component on each server that owns all local sockets, groups them into rooms, and fans out payloads without locking the hot path. It is the "central hub" people ask about. Note it is **per server**, not global.

_Code pointers: `internal/ws/hub.go`, `internal/ws/client.go`, `internal/bus/bus.go`, `cmd/server/main.go`._ _Related: [[01 — Server & Request Routing]] (boot order, subscriber wiring, shutdown sequence)._

> [!info] How to read this note Snippets marked **(real)** are copied from the codebase. Snippets marked **(illustrative)** are reconstructed from the description of the design, so check them against the source before quoting line numbers in an interview. Each step ends with a foldable **Check yourself** box. Answer out loud first, then unfold.

> [!abstract] This is note 3 of 3 (original note 06, split)
> 
> - **[[Projects/Distributed chat project/Hub system/06a - Hub Foundations and Message Flow]]:** §1-5 + Q1-Q4. How a message travels and why it is lock-free.
> - **[[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle]]:** §6-10 + Q5-Q9. What happens to one client.
> - **06c (this note):** §11-13 + Q10-Q12 + Part 3. Presence, ops, weak-spot table, cheat sheet.
> 
> Section and question numbers are unchanged from the original, so "§8" or "Q5" always means the same thing. Where this note says "§9" (the chain reaction), it is in 06b. Part 3 below references everything, so use it as the last-minute revision sheet after 06a and 06b.

---

## Contents

- **Part 1 (steps):** [[#11 - Presence coalescing|11 Presence]] · [[#12 - Stats and shutdown|12 Stats/shutdown]] · [[#13 - Known weak spots|13 Weak spots]]
- **Part 2 (Q&A):** [[#Q10 - Presence rate limiting|Q10]] to [[#Q12 - Shutdown without dead sockets|Q12]]
- **Part 3 (reference):** [[#Constants]] · [[#Worked example]] · [[#Failure modes]] · [[#Summary]]
- **In the other notes:** [[Projects/Distributed chat project/Hub system/06a - Hub Foundations and Message Flow#1 - Big picture|1-5 (big picture to actor model)]] · [[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle#6 - Buffers and backpressure|6-10 (buffers to roomFor/release)]]

> [!warning] Weak spots to revise twice (the one that belongs to this note)
> 
> 1. [[#11 - Presence coalescing]] — heartbeat vs snapshot, and why O(C²).
> 
> The others are in [[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle]]: §8 (`close(send)` causes the exit), §6 (256 blocks, 64 evicts), Q5 (don't forget `done`).

> [!bug] Common mix-ups (from practice) that belong to this note
> 
> - **Heartbeat** = silent Redis liveness. **Snapshot** = full roster sent to everyone.
> 
> The other mix-ups are in [[Projects/Distributed chat project/Hub system/06a - Hub Foundations and Message Flow]] (`Broadcast` returning `true`) and [[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle]] (readPump vs writePump, `send` vs "read", ticker vs deadline, late `unregister`).

---

# Part 1 - Detailed explanation

## 11 - Presence coalescing

**Presence = "who is online in this group right now."** Think of the green dots.

||Heartbeat|Snapshot|
|---|---|---|
|When|every 54s, in `writePump`|only on join or leave|
|Goes to|**Redis only** (`AddPresence`)|**everyone in the group**, via the normal publish path|
|Carries|"this user is still alive"|the **full roster**, like `{"type":"presence","online":["alice","bob"]}`|
|Notifies users?|No, silent|Yes, that is how UIs update|

Why snapshots need a limit: a snapshot goes to **every client**. With C clients, one snapshot = C frames. If C clients join at once (after a restart), each join triggers its own snapshot, giving C joins × C frames = **O(C²)**. 100 clients means 10,000 frames in a second.

The fix lives in the Hub. **(illustrative)**:

```go
func (h *Hub) allowPresencePublish(groupID string) bool {
    h.presenceMu.Lock(); defer h.presenceMu.Unlock()   // its own mutex, separate from h.mu
    if time.Since(h.lastPresence[groupID]) < time.Second { return false } // too soon: SKIP
    h.lastPresence[groupID] = time.Now()
    return true
}
```

At most **one snapshot per group per second**, called on join and leave, never on heartbeat. A burst of 100 joins produces about one snapshot. It **skips**, it doesn't queue or batch. Skipping is safe because each snapshot carries the full latest roster, not a delta, so any later one repairs everything. (Caveat: if no later join/leave happens, a skipped snapshot isn't retried by this limiter. Verify in the source.)

Why its own mutex: `h.mu` guards the room map and `Broadcast` read-locks it on every message. `lastPresence` is _written_ on every join/leave check, so sharing `h.mu` would make presence bookkeeping block the hot path. Buffer sizes are **not** a rate limiter.

> [!question]- Check yourself
> 
> 1. Heartbeat vs snapshot: what does each do and who is notified?
>     
> 2. Why O(C²) without coalescing?
>     
> 3. Why is dropping a snapshot safe?
>     
> 4. Why does the limiter use its own mutex?
>     
> 
> > [!success]- Answers
> > 
> > 1. Heartbeat: silent Redis liveness refresh. Snapshot: full roster sent to everyone.
> > 2. Every join triggers a snapshot and every snapshot goes to all C clients: C × C.
> > 3. Snapshots are full state, not deltas, so the next one fixes everything.
> > 4. Writes to `lastPresence` must not contend with the per-message read lock on `h.mu`.

## 12 - Stats and shutdown

**Stats.** A room's `clients` set belongs to its goroutine, so another goroutine can't safely read it. Instead each room keeps an `atomic.Int64`, updated on register and remove, safe to read from anywhere. `ConnectionCount()` takes a read lock on the room **map** only and sums each room's `count.Load()`, never touching a room's channels. `RoomCount()` is just `len(h.rooms)` under the read lock. The atomic also gives `isEmpty()` a lock-free answer during `release`. Stats can never slow message delivery.

**Shutdown (`Hub.Close`).** **(illustrative)**:

```go
h.mu.Lock()
h.closed = true                          // new connects/broadcasts rejected at once
rooms := copyOf(h.rooms); h.rooms = map[string]*Room{}
h.mu.Unlock()                            // release BEFORE the slow part
for _, r := range rooms { r.shutdown() } // close(done), exactly once per room
```

Then the chain from §9 runs: `done` → room closes every `send` → each `writePump` writes a proper close frame and exits → its defer closes the conn → `readPump` exits. Every socket gets a clean close and no goroutine leaks. Snapshotting first avoids holding the Hub lock while closing hundreds of channels. In `main.go` this runs _before_ `srv.Shutdown` with its 15s drain (see [[01 — Server & Request Routing]]).

> [!question]- Check yourself
> 
> 1. Why an atomic counter for stats instead of reading `clients`?
>     
> 2. Why copy the rooms and clear the map before shutting them down?
>     
> 3. What does `closed = true` do?
>     
> 
> > [!success]- Answers
> > 
> > 1. `clients` belongs to the room goroutine; an atomic is safely readable from anywhere and never touches the room loop.
> > 2. So the Hub lock isn't held while closing many rooms, which would freeze connects and broadcasts.
> > 3. Rejects new rooms and broadcasts immediately.

## 13 - Known weak spots

Good material for "what would you improve?" questions.

|#|Weak spot|Why it matters|Possible fix|
|---|---|---|---|
|1|One subscriber goroutine runs `Broadcast` for all groups|A full `bcastCh` blocks every group on the server|Per-room consumer with a drop policy, or sharded subscribers|
|2|`sendError` sends on `c.send` from `readPump`, while the room goroutine may close `send`|Send on a closed channel panics, even inside `select`|Route errors through the room, or recover, or use a separate closed flag|
|3|Redis pub/sub has no replay|Messages during a Redis blip or the 3s reconnect gap are lost for that server|Clients refetch history from Postgres on reconnect (verify this exists)|
|4|Design A: every server gets every group's messages|Wasted work as the fleet grows|Per-group subscribe (adds lifecycle races) or shard groups by server|
|5|`Broadcast` returns `true` even if `done` dropped the payload|The return value means "a room existed", not "delivered"|Return a richer result|
|6|Eviction drops the connection, not just a message|An evicted client misses frames until it reconnects|Resume from last message ID|

> [!question]- Check yourself
> 
> 1. Why can `sendError` panic?
>     
> 2. Which weak spots lose messages?
>     
> 3. Name two fixes for head-of-line blocking.
>     
> 
> > [!success]- Answers
> > 
> > 1. The room may `close(send)` concurrently; sending on a closed channel panics, even inside `select`.
> > 2. #3 (Redis gap) and #6 (eviction), plus #1 if a drop policy is added.
> > 3. Drop policy (`default:`) on `bcastCh`; sharded subscribers.

---

# Part 2 - Interview Q&A

Each answer is a model answer you can say in about 30 seconds, with the keywords to hit.

## Q10 - Presence rate limiting

**Where does presence rate-limiting live, and why?**

In the Hub: a `lastPresence` map keyed by group ID, guarded by its own mutex, allows at most one presence snapshot per group per second. It is checked on join and leave, not on the heartbeat. A snapshot goes to every client in the group, so a burst of joins would cause O(C²) frame deliveries. Coalescing bounds that, and nothing is lost because the next snapshot has the full latest roster.

**Keywords:** Hub, `lastPresence`, 1 per second per group, join/leave only, O(C²).

## Q11 - Stats without locking rooms

**How does `/stats` get its counts without locking the rooms?**

Each room keeps an `atomic.Int64` count updated on register and remove. `ConnectionCount()` takes a read lock on the room map and sums the atomic counters. `RoomCount()` is the map length. It never touches a room's goroutine or channels, so stats can't slow down message delivery.

**Keywords:** atomic counter, read lock on the map only, never touches the room loop.

## Q12 - Shutdown without dead sockets

**How does shutdown avoid dead sockets?**

`Hub.Close` sets `closed` so no new rooms or broadcasts are accepted, copies the rooms into a slice and clears the map under the lock, then shuts each room down **outside** the lock so the Hub lock isn't held while closing hundreds of channels. Each room's `shutdown` closes `done` exactly once. The room then closes every client's `send`, each `writePump` writes a proper close frame and exits, and its defer closes the connection, which also ends `readPump`. Every socket is closed cleanly and no goroutines leak.

**Keywords:** `closed` flag, snapshot and clear, shutdown outside the lock, `close(done)` once, `close(send)` → close frame.

---

# Part 3 - Reference

## Constants

|Constant|Value|Effect|
|---|---|---|
|`sendBuffer`|64|Per-client queue depth; overflow evicts|
|`broadcastQueueDepth`|256|Per-room queue depth before the room goroutine processes|
|`presencePublishInterval`|1s|Snapshot coalescing window|
|Register attempts|2|Retry if room torn down mid-race|
|`writeWait`|10s|Write deadline per frame|
|`pongWait`|60s|Read deadline, reset on each pong|
|`pingPeriod`|54s|`(pongWait*9)/10`, leaves 6s slack|
|`maxMessageSize`|4096|Max inbound frame size|
|`maxContentLength`|4000|Max message content in runes|
|`retryDelay` (bus)|3s|Wait before resubscribing to Redis|

## Worked example

Server :8001 has clients Alice and Bob in room G; server :8003 has Carol in her own room G. A message published to `group:G` reaches both servers. On :8001, `Broadcast` finds room G and drops the bytes into `bcastCh`; the room goroutine pushes the same slice into Alice's and Bob's `send` channels. Alice's write pump writes it. Bob's socket has stopped reading; after 64 queued frames his next send hits `default`, so Bob is evicted and his `send` channel closed. Alice and room G keep working. Carol's server has its own independent room and eviction logic. Later Alice disconnects; the room count reaches 0, `release` deletes the room and closes `done`.

## Failure modes

|Situation|Behavior|
|---|---|
|Room deleted between lookup and register|`register` returns false; handler retries with a fresh room (up to 2 attempts)|
|Client not reading|Evicted after its 64-slot buffer fills|
|Broadcast for a group with no local clients|`Broadcast` returns false; no work done|
|Subscriber delivers during shutdown|Hub is marked closed; new rooms rejected, existing ones shutting down|
|Burst of presence snapshots|Coalesced to one per group per second|
|Two goroutines release/create same group|Pointer comparison protects the fresh room|
|`bcastCh` full|Subscriber waits (head-of-line blocking across groups)|
|Redis connection drops|Subscriber returns, `run()` retries after 3s; messages in the gap are lost|
|Client dies silently|Read deadline (60s) expires, `readPump` exits, cleanup chain runs|
|Panic in a handler|Global recovery middleware keeps the process alive|

## Summary

The Hub is a per-server registry of rooms. Rooms are created lazily on first connection and destroyed when empty; each room's single goroutine exclusively owns its client set and serializes register/unregister/broadcast/done through channels, so broadcast needs no lock. Payloads are marshalled once, queued (256), then non-blockingly pushed into per-client buffers (64). Slow clients are evicted instead of blocking the group. The Hub also coalesces presence snapshots to 1/second per group, serves `/stats`, and closes all rooms cleanly on shutdown.

---

_Previous: [[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle]] · Start of series: [[Projects/Distributed chat project/Hub system/06a - Hub Foundations and Message Flow]]._
