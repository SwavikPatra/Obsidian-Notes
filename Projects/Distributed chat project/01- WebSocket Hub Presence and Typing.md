---

## tags: [interview, websocket, chat-project]

# WebSocket Hub: Read and Revise

> [!abstract] Outline [[#The hub in 30 seconds|30 seconds]] · [[#The pieces|Pieces]] · [[#Flow 1: sending a message|Send]] · [[#Flow 2: receiving a message|Receive]] · [[#Flow 3: connecting and disconnecting|Connect]] · [[#Presence: who is online|Presence]] · [[#Typing indicator|Typing]] · [[#Stats and shutdown|Shutdown]] · [[#Why it is designed this way|Design]] · [[#Weak spots|Weak spots]] · [[#Constants|Constants]] · [[#Self-test|Self-test]]

## The hub in 30 seconds

The Hub is an in-memory directory on **each server**. It maps a group ID to a room, and a room holds the clients connected to _this_ server. Redis pub/sub carries messages between servers. One goroutine owns each room, so its client list needs no lock.

```
SEND:     socket → readPump → Postgres → Redis
RECEIVE:  Redis → subscriber → Hub → room → send → writePump → socket
```

Think of each server as a building. The Hub is its receptionist, and Redis is the intercom between buildings. A WebSocket is a connection to one machine, so it can't be stored in Redis.

## The pieces

|Piece|How many|Its one job|
|---|---|---|
|Hub|1 per server|Find the room for a group (no goroutine of its own)|
|Subscriber|1 per server|Take messages from Redis and pass them to the Hub|
|Flusher|1 per server|Publish presence updates|
|Room|1 per active group|Own the client list; join, leave, fan-out|
|`readPump`|1 per client|Read from the socket|
|`writePump`|1 per client|The **only** writer to the socket|

A room with N clients uses 1 + 2N goroutines.

|Queue|Belongs to|Size|When full|
|---|---|---|---|
|`bcastCh`|room|256|the subscriber **waits**|
|`send`|client|64|the client is **evicted**|

A room has four channels: `regCh` (join), `unregCh` (leave), `bcastCh` (messages) and `done` (shut down).

> [!info] The idea behind the room Joins, leaves and messages all want the client list at once. Instead of locking it, one goroutine owns it. Others send requests on channels, and the room takes one at a time, so a join can't happen halfway through a broadcast.

## Flow 1: sending a message

1. `readPump` reads the frame and validates it (not empty, at most 4000 characters).
2. It saves the message to Postgres. If the save fails, nothing is published.
3. It encodes the message once and publishes it to `group:<id>`.

It never calls the Hub directly. The sender gets their own message back through the receive path. Saving first means nobody sees a message that isn't stored.

## Flow 2: receiving a message

1. Every server subscribes once, to `group:*`, so it hears every group.
2. The subscriber strips `group:` and calls `Hub.Broadcast`.
3. The Hub takes a read lock, finds the room and **unlocks**. No room means no local members, which is normal.
4. The payload goes into `bcastCh`. If the room is shutting down, `done` lets the caller give up.
5. The room puts it into each client's `send` without waiting.
6. Each `writePump` writes it to its socket (10s write deadline).

> [!warning] `Broadcast` returning `true` means a room existed, **not** that the message was delivered.

**Why the two queues differ:** a full `send` has a clear culprit, the slow client, so it is removed. `bcastCh` is drained by the room itself, so there is nobody to remove and the subscriber waits. While it waits, no other group gets messages.

## Flow 3: connecting and disconnecting

**Connect:** `roomFor` gets or creates the room, `register` adds the client, then both pumps start. If the room died in between, `register` returns `false` and the handler retries (2 attempts).

|Trigger|What happens, in order|
|---|---|
|Client leaves or times out|`readPump` exits → `unregister` → room closes `send` → `writePump` exits|
|Slow client or room shutdown|room closes `send` → `writePump` exits, closes the connection → `readPump` errors and exits|

Closing `send` **causes** `writePump` to exit. Only the room goroutine closes it, so it is never closed twice. After `readPump` returns, `release` deletes the room if empty.

**Dead clients:** `writePump` pings every 54s. Each pong makes `readPump` push its read deadline 60s ahead. No pong, and the read fails.

> [!example] A slow phone Bob's network stalls and 64 messages pile up. The next one doesn't fit, so the room removes Bob and closes his `send`. Both his pumps stop and he has to reconnect.

**Two races**

- `roomFor` checks the map again after taking the write lock, so two connects can't create two rooms.
- `release` deletes only if the map still holds **that same room** and it is **empty**. A late call can't delete a newer room.

## Presence: who is online

The shared list lives in Redis as a sorted set per group, `presence:<group>`. Each entry is one **connection** (`userID:connID`), scored by the time it was last seen.

- Storing connections makes multiple tabs work: closing one leaves the others.
- A plain set has no last-seen time, so crashes leave ghosts. One expiring key per connection is hard to list. A sorted set reads and prunes by time in one go.

|Event|In Redis|What others see|
|---|---|---|
|Join|add the entry|new list at the next 3s flush|
|Heartbeat (54s)|refresh the time|nothing, it is silent|
|Clean leave|remove the entry|new list at the next flush|
|Server crash|entry goes stale|gone after 150s, at the next flush|

**Reading the list:** drop entries older than 150s, read the rest, merge each user's connections and sort. A new joiner gets the list directly.

**The flusher:** join and leave only mark the group "dirty". Every 3s it rebuilds the list for each active group, and publishes if the group is dirty or the list differs from the last one sent. That is how crashes are noticed.

**Why not publish every event?** 500 joins broadcast to 500 people is 250,000 writes. One list per flush is 500. The older 1-per-second limiter could drop the last change in a burst.

**Why the full list?** The next one repairs any lost update. A lost "+Bob" change would leave Bob missing.

## Typing indicator

Typing is never stored. It uses the same `group:<id>` channel. The browser sends at most one frame every 1.5s (saves work), and the server allows one per second per connection (protects against a bad client). The label shows for 3s, so no "stopped typing" event is needed.

> [!tip] One pattern: a lease Keep renewing or you expire. Presence 150s, silent socket 60s, typing label 3s.

## Stats and shutdown

- **Stats:** each room keeps an atomic client count. `/stats` adds them up without interrupting any room.
- **Shutdown:** `Hub.Close` marks the Hub closed, copies the room list and empties the map. It unlocks, then shuts down each room. Every `send` is closed, so each `writePump` sends a close frame and exits.

## Why it is designed this way

|Choice|Reason|Cost|
|---|---|---|
|Hub per server|A socket lives on one machine|Needs Redis between servers|
|One `group:*` subscription|Simple, no subscribe races|Servers receive groups they don't host|
|One goroutine per room|No lock during fan-out|Everything goes through channels|
|Save, then publish|What people see is stored|A database write before every send|
|Evict slow clients|One slow phone can't stall the group|That client must reconnect|
|Only `writePump` writes|One concurrent writer allowed|Errors and pings go through it|

## Weak spots

- **Redis gap:** pub/sub keeps no history, so messages published during a reconnect (3s retry) are lost to that server. Refetching from Postgres would fix it (check the code).
- **Head-of-line blocking:** one subscriber serves all groups. Fix with a drop policy or several subscribers.
- **Possible `sendError` crash:** sending on a channel the room has just closed panics. Route it through the room (check the code).
- **Eviction loses messages:** resume from the last message ID.
- **Every server gets every group:** per-group subscriptions would cut waste but add races.
- **Redis down:** presence fails and is logged; messages still save. Check what happens when publishing them fails.

## Constants

|What|Value|
|---|---|
|Client `send` / room `bcastCh`|64 / 256|
|Ping period / read deadline / write deadline|54s / 60s / 10s|
|Max frame / max message|4096 bytes / 4000 characters|
|Register attempts / Redis retry|2 / 3s|
|Presence flush / stale after|3s / 150s|
|Typing: client / server / display|1.5s / 1s / 3s|

## Code pointers

`internal/ws/hub.go` · `internal/ws/client.go` · `internal/bus/bus.go` · `cmd/server/main.go`

## Self-test

Answer out loud, then unfold.

> [!question]- Is the Hub global? No. Per server, in memory, with Redis pub/sub between servers.

> [!question]- Where does each kind of data live? Sockets in the Hub, messages in Postgres, presence in Redis.

> [!question]- Why one room per group, created lazily? A single owner of the client list, and memory only for active groups.

> [!question]- How do you avoid locks on broadcast? A short read lock for the lookup, then channels and one owner goroutine.

> [!question]- What happens to a slow client? 64 slots fill, it is evicted, `send` is closed and the connection ends.

> [!question]- What does `close(send)` do? Tells `writePump` to send a close frame and exit.

> [!question]- Why compare room pointers in `release`? So a late call can't delete a newer room.

> [!question]- What do 256 and 64 mean? Queue depth per room (blocks) and per client (evicts).

> [!question]- How is presence stored? Redis sorted set, `userID:connID`, scored by last-seen time.

> [!question]- Why is the heartbeat silent? Nothing changed, and broadcasting it costs C × C writes.

> [!question]- How does a user on a crashed server disappear? No heartbeat, stale after 150s, and the flusher sees the list changed.

> [!question]- Why a dirty flag instead of a rate limiter? The last change is never lost. The cost is up to 3s delay and polling Redis.

> [!question]- Why throttle typing twice? The client saves work, the server enforces.

> [!question]- How are sockets closed on shutdown? Shut rooms outside the lock, close each `send`, send close frames.