# 06 — The Central WebSocket Hub

**Purpose:** the in-memory component on each server that owns all local sockets, groups them into rooms, and fans out payloads without locking the hot path. It is the "central hub" people ask about. Note it is **per server**, not global.

_Code pointers: `internal/ws/hub.go`, `internal/ws/client.go`, `internal/bus/bus.go`, `cmd/server/main.go`._ _Related: [[01 — Server & Request Routing]] (boot order, subscriber wiring, shutdown sequence)._

> [!info] How to read this note Snippets marked **(real)** are copied from the codebase. Snippets marked **(illustrative)** are reconstructed from the description of the design, so check them against the source before quoting line numbers in an interview. Each step ends with a foldable **Check yourself** box. Answer out loud first, then unfold.

---

## Contents

- **Part 1 (steps):** [[#1 - Big picture|1 Big picture]] · [[#2 - Cast of characters|2 Cast]] · [[#3 - The subscriber|3 Subscriber]] · [[#4 - Downstream path step by step|4 Downstream]] · [[#5 - The actor model|5 Actor model]] · [[#6 - Buffers and backpressure|6 Buffers]] · [[#7 - Upstream path with readPump|7 Upstream]] · [[#8 - writePump and close(send)|8 writePump]] · [[#9 - A client's life and the chain reaction|9 Client life]] · [[#10 - roomFor and release|10 roomFor/release]] · [[#11 - Presence coalescing|11 Presence]] · [[#12 - Stats and shutdown|12 Stats/shutdown]] · [[#13 - Known weak spots|13 Weak spots]]
- **Part 2 (Q&A):** [[#Q1 - Hub global or per server|Q1]] to [[#Q12 - Shutdown without dead sockets|Q12]]
- **Part 3 (reference):** [[#Constants]] · [[#Worked example]] · [[#Failure modes]] · [[#Summary]]

> [!warning] Weak spots to revise twice
> 
> 1. [[#8 - writePump and close(send)]] — the close _causes_ the exit.
> 2. [[#6 - Buffers and backpressure]] — 256 blocks, 64 evicts.
> 3. [[#11 - Presence coalescing]] — heartbeat vs snapshot, and why O(C²).
> 4. [[#Q5 - The four room channels]] — don't forget `done`.

> [!bug] Common mix-ups (from practice)
> 
> - **`readPump` detects** a dead connection (read deadline). **`writePump` only sends** pings.
> - The room closes the **`send`** channel, not "read".
> - **Ticker** (54s, in `writePump`, never reset) is not the **read deadline** (60s, on the conn, reset by each pong).
> - `Broadcast` returning `true` means "a room existed", **not** "delivered".
> - **Heartbeat** = silent Redis liveness. **Snapshot** = full roster sent to everyone.
> - Late `unregister` happens in eviction and shutdown, **not** in a normal disconnect.

---

# Part 1 - Detailed explanation

## 1 - Big picture

A chat app has _groups_. When Alice sends a message to group G, every member of G must get it over their open WebSocket. In production you run several servers (:8001, :8003...), and G's members are spread across them.

Analogy: each server is a **building**. The **Hub** is that building's receptionist with a directory of active chat rooms and who sits in each. **Redis** is the intercom between buildings. The receptionist in building A knows nothing about building B.

Key consequences:

- A WebSocket is a TCP connection that belongs to **one machine**. You cannot store a socket in Redis.
- So each server keeps its local sockets in memory (the Hub), and Redis only carries the **messages** between servers.
- Hub = **per server**. This is the most-asked point.

Terminology:

|Direction|Name|In this system|
|---|---|---|
|Client → server|upstream / inbound|`readPump`|
|Server → Redis|publish|`bus.Publish`|
|Redis → servers|fan-out (pub/sub delivery)|every subscribed server gets it|
|Server → clients|downstream / outbound|room → `send` → `writePump`|

**Fan-out** = one message, many receivers. It happens twice downstream: Redis → servers, then room → clients.

**Design A confirmed in code:** each server does one wildcard `PSubscribe("group:*")` at startup (`bus.go:98`). Every server receives every group's messages and filters locally. Rooms being created and destroyed never touches Redis subscriptions. Tradeoff: simple, no subscribe/unsubscribe races, but wasted work for groups a server doesn't host.

> [!question]- Check yourself
> 
> 1. A server has no local clients for group G and receives a message for G. What happens, and why is it not an error?
>     
> 2. Why can't a socket live in Redis?
>     
> 
> > [!success]- Answers
> > 
> > 1. `Broadcast` finds no room, returns `false`, does nothing. Normal under Design A: every server hears every group and filters locally.
> > 2. A socket is a TCP connection tied to one machine. Redis can only carry messages.

## 2 - Cast of characters

```go
type Hub struct {
    mu           sync.RWMutex
    rooms        map[string]*Room      // groupID -> Room (NOT clients)
    closed       bool
    lastPresence map[string]time.Time  // presence rate limiter
}
type Room struct {
    clients map[*Client]struct{}       // owned by the room goroutine
    count   atomic.Int64
    regCh, unregCh chan *Client       // join / leave
    bcastCh chan []byte                // 256-slot payload queue
    done    chan struct{}              // shutdown signal
}
type Client struct {
    conn *websocket.Conn
    send chan []byte                   // 64-slot, this client's OWN queue
}
```

Who is protected by what:

|Thing|Protected by|
|---|---|
|`Hub.rooms` map|RW mutex (short lookups only)|
|`Room.clients` set|one owner goroutine, no lock|
|A client's socket writes|only `writePump` writes|

Goroutines on one server:

|Goroutine|Count|
|---|---|
|Redis subscriber|1 per server|
|Room goroutine|1 per active room|
|`readPump`|1 per client|
|`writePump`|1 per client|

The Hub itself has **no goroutine**. It is a struct with a map and a lock. A room with N clients = 1 + 2N goroutines (3 clients = 7). The subscriber is server-wide, so it isn't counted per room.

> [!question]- Check yourself
> 
> 1. Does `Hub.rooms` store rooms or clients?
>     
> 2. A room has 4 clients. How many goroutines belong to it?
>     
> 3. Why is `Room.clients` safe without a lock?
>     
> 
> > [!success]- Answers
> > 
> > 1. Rooms. Hub → Room → Clients.
> > 2. 1 + 4 + 4 = 9.
> > 3. Only the room goroutine touches it. Everyone else sends requests over channels, and its `select` handles one case at a time.

## 3 - The subscriber

One long-lived goroutine per server, started once at boot (`main.go:56` calls `Subscribe`, which does `go b.run(...)` at `bus.go:77`; a guard makes repeat calls no-ops).

**(real)** `bus.go:101-113`:

```go
ch := pubsub.Channel()
for {
    select {
    case <-ctx.Done():              // server shutting down
        return nil
    case msg, ok := <-ch:           // a message from Redis
        if !ok { return nil }       // channel closed = connection lost -> run() reconnects
        groupID := strings.TrimPrefix(msg.Channel, channelPrefix) // "group:abc" -> "abc"
        handler(groupID, []byte(msg.Payload))
    }
}
```

Why is it called `handler`? The bus doesn't know about hubs. It takes a **callback** and calls it per message. `main.go:56` decides what handling means:

```go
msgBus.Subscribe(ctx, func(groupID string, payload []byte) {
    hub.Broadcast(groupID, payload)
})
```

This keeps the `bus` package independent of `ws`: you can unit-test the bus with a fake handler, or swap Redis for Kafka/NATS without touching the Hub. If Redis drops, `run()` waits `retryDelay` (3s) and resubscribes. Redis pub/sub is fire-and-forget, so messages published during the gap are **lost** for that server (a live radio broadcast, not a podcast).

> [!question]- Check yourself
> 
> 1. Why does `bus` take a `handler` callback instead of calling `hub.Broadcast`?
>     
> 2. Redis drops for 3s. What happens to messages in that window?
>     
> 3. How many subscriber goroutines on a server with 500 active groups?
>     
> 
> > [!success]- Answers
> > 
> > 1. Decoupling: `bus` never imports `ws`, so each side is testable and swappable alone.
> > 2. Lost for this server. Pub/sub has no history, replay or ack. Mitigation: clients refetch from Postgres on reconnect (verify it exists).
> > 3. One. The wildcard subscribe serves all groups.

## 4 - Downstream path step by step

One message, seven small steps.

1. **Redis → subscriber.** `msg := <-ch`.
2. **Subscriber extracts the group ID.** Strip the `group:` prefix.
3. **Subscriber calls the handler**, which calls `hub.Broadcast`. This is a plain **function call on the subscriber's own goroutine**. The Hub is not a separate worker.
4. **Hub looks up the room briefly under a read lock.**

**(real)** `hub.go:82-92`:

```go
func (h *Hub) Broadcast(groupID string, payload []byte) bool {
    h.mu.RLock()
    room, closed := h.rooms[groupID], h.closed
    h.mu.RUnlock()                       // lock gone before the real work

    if room == nil || closed { return false }   // false = no local clients: NORMAL under Design A
    room.broadcast(payload)
    return true
}
```

5. **Hub drops the payload into the room's queue.**

**(real)** `hub.go:237-242`:

```go
func (r *Room) broadcast(payload []byte) {
    select {
    case r.bcastCh <- payload:   // space: done
    case <-r.done:               // room dying: give up instead of hanging
    }
}
```

6. **Room goroutine fans out with a non-blocking send.**

**(real)** `hub.go:193-201`:

```go
case payload := <-r.bcastCh:
    for client := range r.clients {
        select {
        case client.send <- payload:      // queued
        default:                          // buffer full -> slow client
            r.remove(client)
            log.Printf("[ws] evicted slow client from group %s", r.groupID)
        }
    }
```

7. **Each client's `writePump` writes it to the socket.**

Full path in one line:

```
Redis -> subscriber -> Hub.Broadcast -> room.bcastCh -> room goroutine -> client.send -> writePump -> socket
```

Things the happy path hides:

- The payload was JSON-marshalled **once** (in `readPump`) and the same `[]byte` goes to every client. Treat it as **read-only**.
- `Broadcast` unlocks before `room.broadcast` because the push can block, and holding the lock while blocked would freeze every connect, release and stats call. The price: the room could die in the gap. That is why `room.broadcast` has `case <-r.done`.
- If `done` fires, the payload is silently dropped but `Broadcast` still returns `true`. So `true` means "a room existed", not "delivered". Only `false` is a reliable signal.

> [!question]- Check yourself
> 
> 1. Why does `Broadcast` release the read lock before `room.broadcast`, and what does `done` fix?
>     
> 2. What happens to a client whose `send` buffer is full?
>     
> 3. `Broadcast` returned `true`. Was the message delivered?
>     
> 
> > [!success]- Answers
> > 
> > 1. The push can block, and a held lock would freeze the Hub. The gap lets the room die, so `done` stops the subscriber hanging on a queue nobody reads.
> > 2. `default` fires: `remove` → `close(send)` → `writePump` sends close frame and exits → its defer closes conn → `readPump` errors and exits.
> > 3. Not necessarily. `true` = a room existed; payload may have been enqueued or dropped.

## 5 - The actor model

Problem: join, leave, broadcast and stats all want the client set at once. A mutex puts a lock on the hot path, and fan-out under the lock makes every other operation wait for the whole loop (and anything that blocks inside the lock freezes everyone).

Actor solution: **one goroutine owns the data, everyone else sends it messages.** Restaurant analogy: customers don't walk into the kitchen. They give orders to one waiter who handles them one at a time.

**(real)** `hub.go:181-210`, the room loop:

```go
for {
    select {
    case client := <-r.regCh:   r.clients[client] = struct{}{}; r.count.Add(1)
    case client := <-r.unregCh: if _, ok := r.clients[client]; ok { r.remove(client) }
    case payload := <-r.bcastCh: /* non-blocking send to each client, evict if full */
    case <-r.done:              for c := range r.clients { close(c.send) }; return
    }
}
```

The `select` handles **one case at a time**, so a join can never interleave with a broadcast. Mutations are serialized by design, with no mutex on the client set. (If several channels are ready, Go picks one at random: you get _serialization_, not a strict global order.)

Honest caveat: there **is** still one lock, the Hub's room-map RW mutex. Broadcast takes its **read** lock on every message (many readers at once), while `roomFor`/`release`/`Close` take the **write** lock rarely. It is never held during fan-out.

> [!tip] Interview one-liner "Instead of a mutex-protected set, each room is owned by one goroutine and mutated only via channels, so the broadcast path is lock-free."

> [!question]- Check yourself
> 
> 1. Why is a mutex around the client set a problem on the hot path?
>     
> 2. What stops a join from interleaving with a broadcast?
>     
> 3. Which lock still exists, and why is it acceptable?
>     
> 
> > [!success]- Answers
> > 
> > 1. Contention, a long critical section (fan-out under the lock), and deadlock risk if something blocks inside it.
> > 2. One goroutine, one `select`, one case at a time.
> > 3. The Hub's RW map lock: held only for a lookup, read lock per message, write lock rarely, never during fan-out.

## 6 - Buffers and backpressure

Two queues, two different behaviours when full:

|Buffer|Belongs to|Producer → Consumer|Depth|When full|
|---|---|---|---|---|
|`send`|each **Client**|room goroutine → `writePump`|64|**evict the client** (`default:` case)|
|`bcastCh`|each **Room**|subscriber → room goroutine|256|**producer waits** (no `default:`)|

Why the difference is the whole point: a `select` with a `default:` never waits, and a `select` without one parks the goroutine until a case is ready.

(Both snippets are in [[#4 - Downstream path step by step]], steps 5 and 6.)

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

## Q1 - Hub global or per server

**Is the Hub global or per server? What happens when a group's members are spread across servers?**

The Hub is per server. It is an in-memory map of group ID to room, holding only the sockets connected to that server. Sockets can't be shared across machines, so Redis pub/sub is the cross-server layer. A client's `readPump` publishes the message to `group:<id>`, every server's subscriber receives it and calls `Hub.Broadcast`, and a server with no local clients for that group returns false and does nothing.

**Keywords:** in-memory, Redis pub/sub, filters locally. _(Say "pub/sub", not "pops up".)_

## Q2 - Hub state vs shared state

**What state lives in the Hub versus shared infrastructure?**

The Hub holds only in-memory per-server state: the room map, each room's local clients and the sockets. Redis is the cross-server layer. Its pub/sub channel name carries the group, but it knows nothing about who is listening, and it also stores **presence**. Postgres is the durable message history (group, sender, content). If a server restarts, Hub state vanishes, but clients reconnect and rebuild it while messages and presence live elsewhere.

**Keywords:** in-memory/local, pub/sub, presence, durable history.

## Q3 - One room per group and lazy rooms

**Why one room per group, created lazily?**

One room per group because the room is the single owner of that group's local clients. One goroutine owns the set, so broadcasts and joins are serialized without locks and fan-out is a single loop. Two rooms for one group would split the state and a broadcast could miss clients. Rooms are created on first connect and deleted when the last client leaves, so memory is proportional to currently active groups. A group with nobody online on this server costs zero.

**Keywords:** single owner, one goroutine, active groups only. _(Say "fan-out", not "fan in".)_

## Q4 - Avoiding locks on broadcast

**How do you avoid locking on every broadcast?**

Broadcast takes only a **read lock** on the Hub's room map, just long enough to fetch the room, and releases it. It then pushes the payload into the room's buffered `bcastCh`. Each room has a single goroutine that owns its client set and handles register, unregister, broadcast and done through one `select` loop, so mutations are serialized by design and the fan-out path needs no mutex.

**Keywords:** read lock, released before the push, single owner goroutine, `select` loop, actor-style.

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