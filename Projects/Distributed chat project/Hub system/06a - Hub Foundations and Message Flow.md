# 06a — The Central WebSocket Hub: Foundations & Message Flow

**Purpose:** the in-memory component on each server that owns all local sockets, groups them into rooms, and fans out payloads without locking the hot path. It is the "central hub" people ask about. Note it is **per server**, not global.

_Code pointers: `internal/ws/hub.go`, `internal/ws/client.go`, `internal/bus/bus.go`, `cmd/server/main.go`._ _Related: [[01 — Server & Request Routing]] (boot order, subscriber wiring, shutdown sequence)._

> [!info] How to read this note Snippets marked **(real)** are copied from the codebase. Snippets marked **(illustrative)** are reconstructed from the description of the design, so check them against the source before quoting line numbers in an interview. Each step ends with a foldable **Check yourself** box. Answer out loud first, then unfold.

> [!abstract] This is note 1 of 3 (original note 06, split)
> 
> - **06a (this note):** §1-5 + Q1-Q4. How a message travels and why it is lock-free.
> - **[[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle]]:** §6-10 + Q5-Q9. What happens to one client.
> - **[[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference]]:** §11-13 + Q10-Q12 + Part 3. Presence, ops, weak-spot table, cheat sheet.
> 
> Section and question numbers are unchanged from the original, so "§8" or "Q5" always means the same thing.

---

## Contents

- **Part 1 (steps):** [[#1 - Big picture|1 Big picture]] · [[#2 - Cast of characters|2 Cast]] · [[#3 - The subscriber|3 Subscriber]] · [[#4 - Downstream path step by step|4 Downstream]] · [[#5 - The actor model|5 Actor model]]
- **Part 2 (Q&A):** [[#Q1 - Hub global or per server|Q1]] to [[#Q4 - Avoiding locks on broadcast|Q4]]
- **In the other notes:** [[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle#6 - Buffers and backpressure|6 Buffers]] · [[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle#7 - Upstream path with readPump|7 Upstream]] · [[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle#8 - writePump and close(send)|8 writePump]] · [[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle#9 - A client's life and the chain reaction|9 Client life]] · [[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle#10 - roomFor and release|10 roomFor/release]] · [[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference#11 - Presence coalescing|11 Presence]] · [[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference#12 - Stats and shutdown|12 Stats/shutdown]] · [[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference#13 - Known weak spots|13 Weak spots]]

> [!bug] Common mix-ups (from practice) that belong to this note
> 
> - `Broadcast` returning `true` means "a room existed", **not** "delivered".
> 
> The rest of the mix-ups are in [[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle]] and [[Projects/Distributed chat project/Hub system/06c - Hub Presence Ops and Reference]].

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

---

_Next: [[Projects/Distributed chat project/Hub system/06b - Hub Connections Buffers and Lifecycle]] (§6-10 + Q5-Q9)._
