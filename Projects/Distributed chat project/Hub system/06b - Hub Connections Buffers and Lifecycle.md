# 06b — The Central WebSocket Hub: Connections, Buffers & Lifecycle

**Purpose:** the in-memory component on each server that owns all local sockets, groups them into rooms, and fans out payloads without locking the hot path. It is the "central hub" people ask about. Note it is **per server**, not global.

_Code pointers: `internal/ws/hub.go`, `internal/ws/client.go`, `internal/bus/bus.go`, `cmd/server/main.go`._ _Related: [[01 — Server & Request Routing]] (boot order, subscriber wiring, shutdown sequence)._

> [!info] How to read this note Snippets marked **(real)** are copied from the codebase. Snippets marked **(illustrative)** are reconstructed from the description of the design, so check them against the source before quoting line numbers in an interview. Each step ends with a foldable **Check yourself** box. Answer out loud first, then unfold.

> [!abstract] This is note 2 of 3 (original note 06, split)
> 
> - **[[Projects/Distributed chat project/Hub system/06a - Hub Foundations and Message Flow]]:** §1-5 + Q1-Q4. How a message travels and why it is lock-free.
> - **06b (this note):** §6-10 + Q5-Q9. What happens to one client.
> - **[[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference]]:** §11-13 + Q10-Q12 + Part 3. Presence, ops, weak-spot table, cheat sheet.
> 
> Section and question numbers are unchanged from the original, so "§8" or "Q5" always means the same thing. Where this note says "§4" or "§9", §4 is in 06a and §9 is in this note.

---

## Contents

- **Part 1 (steps):** [[#6 - Buffers and backpressure|6 Buffers]] · [[#7 - Upstream path with readPump|7 Upstream]] · [[#8 - writePump and close(send)|8 writePump]] · [[#9 - A client's life and the chain reaction|9 Client life]] · [[#10 - roomFor and release|10 roomFor/release]]
- **Part 2 (Q&A):** [[#Q5 - The four room channels|Q5]] to [[#Q9 - What close(send) does|Q9]]
- **In the other notes:** [[Projects/Distributed chat project/Hub system/06a - Hub Foundations and Message Flow#1 - Big picture|1-5 (big picture to actor model)]] · [[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference#11 - Presence coalescing|11 Presence]] · [[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference#12 - Stats and shutdown|12 Stats/shutdown]] · [[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference#13 - Known weak spots|13 Weak spots]]

> [!warning] Weak spots to revise twice (the ones that belong to this note)
> 
> 1. [[#8 - writePump and close(send)]] — the close _causes_ the exit.
> 2. [[#6 - Buffers and backpressure]] — 256 blocks, 64 evicts.
> 3. [[#Q5 - The four room channels]] — don't forget `done`.
> 
> The presence weak spot (heartbeat vs snapshot, O(C²)) is in [[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference#11 - Presence coalescing]].

> [!bug] Common mix-ups (from practice) that belong to this note
> 
> - **`readPump` detects** a dead connection (read deadline). **`writePump` only sends** pings.
> - The room closes the **`send`** channel, not "read".
> - **Ticker** (54s, in `writePump`, never reset) is not the **read deadline** (60s, on the conn, reset by each pong).
> - Late `unregister` happens in eviction and shutdown, **not** in a normal disconnect.
> 
> The other mix-ups are in [[Projects/Distributed chat project/Hub system/06a - Hub Foundations and Message Flow]] (`Broadcast` returning `true`) and [[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference]] (heartbeat vs snapshot).

---

# Part 1 - Detailed explanation

## 6 - Buffers and backpressure

Two queues, two different behaviours when full:

|Buffer|Belongs to|Producer → Consumer|Depth|When full|
|---|---|---|---|---|
|`send`|each **Client**|room goroutine → `writePump`|64|**evict the client** (`default:` case)|
|`bcastCh`|each **Room**|subscriber → room goroutine|256|**producer waits** (no `default:`)|

Why the difference is the whole point: a `select` with a `default:` never waits, and a `select` without one parks the goroutine until a case is ready.

(Both snippets are in [[Projects/Distributed chat project/Hub system/06a - Hub Foundations and Message Flow#4 - Downstream path step by step]], steps 5 and 6.)

Why evict at `send`: there is a specific culprit (the slow reader) and one stalled phone must not hold up the group. Why not at `bcastCh`: the consumer is the room goroutine itself, which only does cheap non-blocking sends and drains fast, so there is nobody to blame.

> [!warning] Head-of-line blocking at the room level When one stuck item at the front of a shared queue holds up unrelated items behind it (one slow truck on a single-lane road). Here: there is **one** subscriber goroutine for all groups on the server, and `Broadcast` runs on it. If a room's 256-slot queue ever fills, the subscriber waits on that room and every other group waits behind it. Rare, but it is the honest bottleneck. Fixes: a `default:` drop policy on `bcastCh` (trades blocking for lost messages in that room), or sharded subscribers (`hash(groupID) % N`).

Eviction means more than losing one message: the client is **removed from the room and its connection closes**, so it must reconnect. It is an availability-over-completeness tradeoff. Buffer sizes are queue _depths_, not rate limiters.

> [!question]- Check yourself
> 
> 1. Which buffer evicts, which blocks, and what Go syntax makes the difference?
>     
> 2. Why is evicting right for `send` but not `bcastCh`?
>     
> 3. Explain head-of-line blocking and name one fix.
>     
> 
> > [!success]- Answers
> > 
> > 1. `send` evicts, `bcastCh` blocks. `select` with `default:` never waits; without it, it parks.
> > 2. `send` has a specific slow consumer to remove; `bcastCh`'s consumer is the fast room goroutine.
> > 3. One shared subscriber blocked on one full room delays unrelated groups. Fix: drop policy or sharded subscribers.

## 7 - Upstream path with readPump

Upstream is short and direct. `readPump` publishes **straight to Redis**. It never calls `hub.Broadcast`, never writes to `c.send` (except error frames) and never writes to the socket.

```
socket -> readPump -> validate -> save to Postgres -> encode -> Redis
```

**(real)** `client.go:84-143`, condensed:

```go
defer func() { c.room.unregister(c); c.conn.Close() }()   // cleanup on ANY exit
c.conn.SetReadLimit(maxMessageSize)
c.conn.SetReadDeadline(time.Now().Add(pongWait))          // dead-connection detector
c.conn.SetPongHandler(func(string) error {
    return c.conn.SetReadDeadline(time.Now().Add(pongWait)) // each pong resets the timer
})
for {
    _, raw, err := c.conn.ReadMessage()        // the only place it waits
    if err != nil { return }                   // disconnect/timeout -> defer runs
    var in inbound
    if json.Unmarshal(raw, &in) != nil { c.sendError("malformed message"); continue }
    if in.Type == "typing"  { c.relayTyping(); continue }
    if in.Type != "message" { continue }
    content := strings.TrimSpace(in.Content)
    // reject empty, or > maxContentLength (4000) runes
    saved, err := c.messages.Save(c.groupID, c.userID.String(), content) // persist FIRST
    if err != nil { c.sendError("could not save message"); continue }    // not saved = not published
    payload, _ := c.encodeMessage(saved, in.ClientMsgID)  // marshal ONCE
    c.bus.Publish(c.groupID, payload)                     // -> Redis
}
```

Details worth knowing:

- **Save, then publish**: what people see always matches what is stored ("not saved = not published"), and offline users can catch up from Postgres later.
- Alice's own message returns to her through the normal downstream path. `ClientMsgID` lets her app match the echo (inference: the usual purpose of such an ID).
- `len([]rune(content))` counts characters, not bytes.
- Upstream is 1 → 1 so it needs no queues. Downstream is 1 → many, which is why it needs the Hub, room, `send` buffers and `writePump`.
- `sendError` writes into `c.send`, not the socket, because only `writePump` may write (see [[#8 - writePump and close(send)]]).

> [!question]- Check yourself
> 
> 1. Why save to Postgres before publishing to Redis?
>     
> 2. Which pump detects a phone that silently lost signal?
>     
> 
> > [!success]- Answers
> > 
> > 1. Consistency (not saved = not published) plus later catch-up.
> > 2. `readPump`, through its read deadline. `writePump` only sends pings.

## 8 - writePump and close(send)

**(real)** `client.go:145-188`, condensed. The comment above it says: _"writePump is the only writer on the connection; gorilla/websocket permits exactly one concurrent writer."_

```go
ticker := time.NewTicker(pingPeriod)            // 54s
defer func() { ticker.Stop(); c.conn.Close(); c.leavePresence() }()
for {
    select {
    case payload, ok := <-c.send:
        c.conn.SetWriteDeadline(time.Now().Add(writeWait))   // 10s
        if !ok {                                             // send was CLOSED
            c.conn.WriteMessage(websocket.CloseMessage, websocket.FormatCloseMessage(websocket.CloseNormalClosure, ""))
            return
        }
        if c.conn.WriteMessage(websocket.TextMessage, payload) != nil { return }
    case <-ticker.C:
        c.bus.AddPresence(c.groupID, c.userID.String(), c.connID) // quiet heartbeat in Redis
        c.conn.SetWriteDeadline(time.Now().Add(writeWait))
        if c.conn.WriteMessage(websocket.PingMessage, nil) != nil { return }
    }
}
```

Why **only one writer**: the library allows one concurrent writer. Chat frames, pings and the close frame all need the socket, so they funnel through this one `select`. That is also why `sendError` (called from `readPump`'s goroutine) drops errors into `c.send` instead of writing directly: two writers would race and corrupt frames.

> [!warning] Weak spot: `close(send)` CAUSES the exit The order is `close(send)` → `writePump` receives `ok == false` → sends a close frame → returns. Closing the channel is what stops the goroutine. Not the other way round.

Who closes `send`? Only the **room goroutine**, always via `remove` (or the `done` case): on **eviction**, on **disconnect** (`unregister`) and on **room shutdown**. One closer means no double close (a panic in Go). `remove` has no internal guard, but it is safe because only the room goroutine calls it and `unregCh` checks membership first (`hub.go:189`).

### Heartbeat: who does what

|Piece|Who|Notes|
|---|---|---|
|Send ping every 54s|`writePump` (ticker)|pings are writes, so only the writer may do it|
|Reply with pong|the **client's** library, automatically|browsers do it natively|
|Handle pong|`readPump`'s pong handler (**your code**)|resets the read deadline to now+60s|
|Detect a dead peer|the **read deadline**|no pong → deadline passes → `ReadMessage` returns a timeout error|

- **Ticker ≠ deadline.** The ticker (54s) lives in `writePump`, runs on its own and is never reset. The read deadline (60s) lives on the connection and is reset by each pong. Nothing tells `readPump` to "expect" a pong: it is a **dead man's switch**, and absence is detected by a countdown nobody refreshed.
- `ReadMessage` is a **blocking call on `readPump`'s own goroutine**, not a goroutine. It consumes pongs silently (calling your handler) and returns only on a data frame or an error.
- 60s and 54s are **this codebase's constants**, not protocol rules. The one rule: `pingPeriod < pongWait` (here 9/10, leaving 6s slack for one late pong).
- Why not `readPump` alone? A bare read deadline would kill quiet-but-healthy clients. Pings force the client to prove it is alive.

> [!question]- Check yourself
> 
> 1. Walk the eviction chain in order.
>     
> 2. Why must all writes go through `writePump`, and what does `sendError` do because of it?
>     
> 3. Who may close `send`, and why does that prevent a panic?
>     
> 4. Who sends pings and who detects a dead connection? Why that split?
>     
> 
> > [!success]- Answers
> > 
> > 1. Room `close(send)` → `writePump` sees `ok == false` → close frame → returns → defer closes conn → `readPump`'s read errors → `readPump` exits.
> > 2. One concurrent writer allowed. `sendError` puts the frame into `c.send`.
> > 3. Only the room goroutine: single closer, no double close.
> > 4. `writePump` pings (a write); `readPump` detects (pongs arrive as reads, deadline fires inside `ReadMessage`). Neither can do the other's job.

## 9 - A client's life and the chain reaction

```
roomFor -> register -> [readPump + writePump run] -> readPump exits -> unregister (closes send) -> writePump exits -> release
```

1. **Connect:** `room := hub.roomFor(groupID)`.
2. **Register:** `room.register(client)` sends on `regCh` with a `select` on `done`. It returns `false` if the room just died (it emptied and was shut down between lookup and register), so the handler retries with a fresh room (max 2 attempts, then the client reconnects).
3. **Pumps start:** `writePump` in its own goroutine, `readPump` blocks until disconnect. _(Inference: `readPump` runs on the handler's goroutine, because the handler calls `release` right after it returns. Check `handler.go`.)_
4. **Disconnect:** `readPump` exits, its defer runs `unregister` (room removes the client and closes `send`) and closes the conn.
5. **Cleanup:** the handler calls `hub.release(groupID, room)`.

The chain reaction differs by trigger:

|Trigger|Sequence|
|---|---|
|Disconnect / timeout|`readPump` exits → `unregister` → `close(send)` → `writePump` exits|
|Eviction (slow client)|`close(send)` → `writePump` exits → its defer closes the conn → `readPump`'s blocked read errors → `readPump` exits|
|Room shutdown|`done` → room closes every `send` → same as eviction|

The direction flips: disconnect starts at `readPump`; eviction and shutdown start at the **room**. Closing the **connection** is what wakes a `readPump` blocked in `ReadMessage`. In eviction/shutdown, `readPump`'s later `unregister` is harmless for two reasons: the client is already gone from the set (membership check, so no double close), and a dead room's `done` case lets the call return instead of hanging.

> [!question]- Check yourself
> 
> 1. `register` returns `false`. Why, and what does the handler do?
>     
> 2. Compare the disconnect and eviction chains. Where does each start?
>     
> 3. Give both reasons the late `unregister` is harmless.
>     
> 4. What wakes a `readPump` blocked in `ReadMessage` during eviction?
>     
> 
> > [!success]- Answers
> > 
> > 1. Room torn down between `roomFor` and `register`; retry with a fresh room, up to 2 attempts.
> > 2. Disconnect starts at `readPump`; eviction starts at the room. Disconnect has no second `unregister`.
> > 3. Membership check (no double `close(send)`) and the `done` case (no hang).
> > 4. Closing the connection (done by `writePump`'s defer).

## 10 - roomFor and release

Both are the Hub's write-lock operations. **(illustrative)**, reconstructed from the description:

```go
func (h *Hub) roomFor(groupID string) *Room {
    h.mu.RLock(); room := h.rooms[groupID]; h.mu.RUnlock()
    if room != nil { return room }                 // fast path
    h.mu.Lock(); defer h.mu.Unlock()
    if room = h.rooms[groupID]; room != nil { return room }   // DOUBLE CHECK
    if h.closed { return nil }
    room = newRoom(groupID)
    go room.run()
    h.rooms[groupID] = room
    return room
}

func (h *Hub) release(groupID string, room *Room) {
    h.mu.Lock(); defer h.mu.Unlock()
    if h.rooms[groupID] == room && room.isEmpty() {   // SAME pointer AND empty
        delete(h.rooms, groupID)
        room.shutdown()                               // close(done), guarded so it runs once
    }
}
```

**Double-checked locking.** Go can't upgrade a read lock to a write lock, so there is a gap between `RUnlock` and `Lock`. Another goroutine may create the room in that gap. Without the second check you would create two rooms for one group. Most connects take the cheap read-lock path.

**Compare-before-delete.** The map holds one room per group, so the danger is a **stale** `release` deleting a **fresh** room:

```
Alice and Carol (last two clients) leave together -> both call release(G, R)
Alice's release deletes R. Bob connects -> roomFor creates R2 as rooms[G].
Carol's STALE release(G, R) runs. Without the check it would delete rooms[G] = R2.
With the check: rooms[G] != R, so it does nothing.
```

**Why also check empty?** The pointer only proves "same room", not "unused". A client can join the _same_ room R between the last leave and `release` taking the lock. The pointer matches but the room has a live client, so it must not be torn down. `isEmpty()` reads the atomic count.

Every gap in this design has its own safety net:

|Gap|Safety net|
|---|---|
|Between `RUnlock` and `Lock`|double check|
|Between lookup and `release`|pointer + `isEmpty()`|
|Between `roomFor` and `register`|`done` + retry|

> [!question]- Check yourself
> 
> 1. Why does `roomFor` re-check the map after taking the write lock?
>     
> 2. What does the pointer comparison prevent? Walk the scenario.
>     
> 3. Why also check `isEmpty()`?
>     
> 4. What covers a room shutting down right after `roomFor` returned it?
>     
> 
> > [!success]- Answers
> > 
> > 1. The lock is dropped between read and write, so someone else may have created the room: avoids two rooms per group.
> > 2. A stale `release(G, R)` deleting the newer `R2`.
> > 3. A client may have joined R just before the lock; pointer matches but R is in use.
> > 4. `register`'s `case <-r.done` returning `false`, plus the handler's retry.

---

# Part 2 - Interview Q&A

Each answer is a model answer you can say in about 30 seconds, with the keywords to hit.

## Q5 - The four room channels

**What are the four room channels and what does each do?**

- `regCh`: join requests (unbuffered)
- `unregCh`: leave requests (unbuffered)
- `bcastCh`: payload queue (buffered, 256)
- `done`: closed to signal shutdown. The room closes every client's `send` and exits, and it also releases any caller blocked in `register`, `unregister` or `broadcast` via their `case <-r.done`.

Memory trick: **door in, door out, mailbox, fire alarm** 🚨.

**Keywords:** `done` is the fire alarm. It both stops the room and frees blocked callers.

## Q6 - Slow client

**What happens to a slow client?**

The room goroutine fans out with a non-blocking send into each client's 64-slot `send` channel. If the buffer is full, the `default` case fires: the client is removed from the set, the count is decremented and its `send` is closed. That makes its `writePump` send a close frame and exit, and the connection ends. One stalled reader never blocks the group. It is an availability-over-completeness tradeoff, and the evicted client has to reconnect.

**Keywords:** non-blocking send, `default` case, close `send`, `writePump` exits, availability over completeness. _(The room does the send, not the handler.)_

## Q7 - Pointer comparison in release

**Why compare the room pointer before deleting in `release`?**

`release` can run late. By then, a newer room for the same group may have replaced the old one in the map (for example two last clients leaving together, the first release deletes the room, a new client creates a fresh one, and the second, stale release runs). `release` takes the write lock and deletes only if `rooms[groupID]` is still the exact pointer it was given **and** the room is empty. Without the check a stale release would delete the fresh room and kill its live clients. The empty check covers a client joining the same room just before the lock.

**Keywords:** stale release, exact pointer, write lock, newer room, empty check.

## Q8 - Buffer sizes 256 and 64

**What do the buffer sizes 256 and 64 mean?**

They are queue depths at two levels. `bcastCh` is a 256-slot buffer per room, absorbing bursts between the Redis subscriber and the room goroutine. `send` is a 64-slot buffer per client, absorbing bursts between the room goroutine and that client's `writePump`. When a client's 64 slots fill, the room **evicts** it so one slow reader can't block the group. When the room's 256 slots fill, the subscriber **waits**, so a stuck room can delay other groups on that server.

**Keywords:** per room vs per client, burst absorption, evict vs block.

## Q9 - What close(send) does

**What does `close(send)` do?**

It is the shutdown signal for a client's `writePump`. When the room removes a client (disconnect, eviction or room shutdown) it closes that client's `send`. `writePump` then receives `ok == false`, writes a WebSocket close frame and returns. Its defer closes the connection, which also makes `readPump`'s blocked read fail, so both goroutines end. It is cleaner than a separate flag because a close can't race with a send, and only the room goroutine closes it, so there is a single closer.

**Keywords:** shutdown signal, `ok == false`, close frame, single closer. _(The close **causes** the exit.)_

---

_Previous: [[Projects/Distributed chat project/Hub system/06a - Hub Foundations and Message Flow]] · Next: [[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference]] (§11-13 + Q10-Q12 + Part 3)._
