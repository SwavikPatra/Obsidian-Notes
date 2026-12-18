# 06 — The Central WebSocket Hub

**Purpose:** the in-memory component on each worker that owns all local sockets, groups them into rooms, and fans out payloads without locking the hot path. It is the "central hub" people ask about. Note it is **per worker**, not global.

_Code pointers: `app/ws/hub.py`, `app/ws/client.py`, `app/bus.py`, `app/server.py`._ _Related: [[01 — Server & Request Routing]] (lifespan, subscriber wiring, shutdown sequence)._

> [!info] How to read this note Snippets marked **(real)** are copied from the codebase. Snippets marked **(illustrative)** are reconstructed from the description of the design, so check them against the source before quoting line numbers in an interview. Each step ends with a foldable **Check yourself** box. Answer out loud first, then unfold.

> [!warning] Go → Python differences that matter in an interview
> - The Go Hub has a mutex and **one goroutine per room**. The Python Hub has **no mutex at all** and **one `asyncio.Task` for the whole room map**, fed by an `asyncio.Queue`. The event loop serializes all operations.
> - There is no `bcastCh`, no `done` channel, no `register` retry and no per-room task in the Python port. `/stats` now exists as an HTTP endpoint on each server (`connections`/`rooms`), but it just reads the Hub's owner-task counts.
> - Presence snapshots are coalesced by a **dirty set + 1s ticker** (`PRESENCE_PUBLISH_INTERVAL = 1`), not the Go `lastPresence` 1/s limiter or the older 3s design.

---

## Contents

- **Part 1 (steps):** [[#1 - Big picture|1 Big picture]] · [[#2 - Cast of characters|2 Cast]] · [[#3 - The subscriber|3 Subscriber]] · [[#4 - Downstream path step by step|4 Downstream]] · [[#5 - The actor model|5 Actor model]] · [[#6 - Buffers and backpressure|6 Buffers]] · [[#7 - Upstream path with read_pump|7 Upstream]] · [[#8 - write_pump and eviction|8 write_pump]] · [[#9 - A client's life and the chain reaction|9 Client life]] · [[#10 - Rooms: create and release|10 Rooms]] · [[#11 - Presence coalescing|11 Presence]] · [[#12 - Stats and shutdown|12 Stats/shutdown]] · [[#13 - Known weak spots|13 Weak spots]]
- **Part 2 (Q&A):** [[#Q1 - Hub global or per worker|Q1]] to [[#Q12 - Shutdown without dead sockets|Q12]]
- **Part 3 (reference):** [[#Constants]] · [[#Worked example]] · [[#Failure modes]] · [[#Summary]]

> [!warning] Weak spots to revise twice
> 1. [[#8 - write_pump and eviction]] — a full 64-slot queue evicts the client; the write task only sends.
> 2. [[#6 - Buffers and backpressure]] — 256 is the Hub command queue, 64 is the client queue.
> 3. [[#11 - Presence coalescing]] — heartbeat (silent ZADD) vs snapshot (full roster), and why O(C²).

> [!bug] Common mix-ups (from practice)
> - **`read_pump` detects** a dead connection (receive fails / socket disconnect). **`write_pump` only sends** frames and the `{"type":"ping"}` text frame.
> - The room **discards a client and calls `force_close()`**; it does not "close the read channel" (Python has no channel close).
> - **Ping period** (54s, derived from 60s) is a write timeout, not a read deadline — Python does not set a read deadline; `PONG_WAIT` only feeds the formula.
> - `broadcast` returning a count of evicted clients (possibly 0) says nothing about whether a room existed — an empty room is a no-op.
> - **Heartbeat** = silent Redis liveness. **Snapshot** = full roster sent to everyone.
> - Late `unregister` is harmless: the client is already gone from the set, and eviction is idempotent.

---

# Part 1 - Detailed explanation

## 1 - Big picture

A chat app has _groups_. When Alice sends a message to group G, every member of G must get it over their open WebSocket. In production you run several server processes (three by default, on `:8001`/`:8002`/`:8003` behind a load balancer on `:8080`), and G's members are spread across them.

Analogy: each worker is a **building**. The **Hub** is that building's receptionist with a directory of active chat rooms and who sits in each. **Redis** is the intercom between buildings. The receptionist in building A knows nothing about building B.

Key consequences:

- A WebSocket is a TCP connection that belongs to **one process**. You cannot store a socket in Redis.
- So each worker keeps its local sockets in memory (the Hub), and Redis only carries the **messages** between workers.
- Hub = **per worker**. This is the most-asked point.

Terminology:

|Direction|Name|In this system|
|---|---|---|
|Client → server|upstream / inbound|`read_pump`|
|Server → Redis|publish|`bus.publish`|
|Redis → workers|fan-out (pub/sub delivery)|every subscribed worker gets it|
|Server → clients|downstream / outbound|Hub → client `send` queue → `write_pump`|

**Fan-out** = one message, many receivers. It happens twice downstream: Redis → workers, then Hub → clients.

**Design A confirmed in code:** each worker does one wildcard `psubscribe("group:*")` in `Bus._run` (`app/bus.py`). Every worker receives every group's messages and filters locally. Rooms being created and destroyed never touches Redis subscriptions. Tradeoff: simple, no subscribe/unsubscribe races, but wasted work for groups a worker doesn't host.

> [!question]- Check yourself
>
> 1. A worker has no local clients for group G and receives a message for G. What happens, and why is it not an error?
>     
> 2. Why can't a socket live in Redis?
>     
> 
> > [!success]- Answers
> > 
> > 1. `broadcast` finds no room and loops over zero clients. Normal under Design A: every worker hears every group and filters locally.
> > 2. A socket is a TCP connection tied to one process. Redis can only carry messages.

## 2 - Cast of characters

```python
class Hub:
    bus: Bus
    server_id: str
    rooms: dict[str, set]              # group_id -> set of local Client objects
    queue: asyncio.Queue               # (op, group_id, value, future) commands
    dirty: set[str]                    # groups whose roster changed
    last_sent: dict[str, list[str]]    # last published roster per group
    task: asyncio.Task                 # the single owner task (_run)
    presence_task: asyncio.Task        # 1-second flusher (_flush_presence)

class Client:
    websocket: WebSocket
    hub: Hub
    bus: Bus
    messages: MessageService
    group_id: str
    user_id: str
    username: str
    conn_id: str                       # fresh uuid4 per socket
    server_id: str
    send: asyncio.Queue[bytes]         # maxsize=64, this client's OWN queue
    last_typing: float                 # single-owner throttle timestamp
    closed: bool
```

Who is protected by what:

|Thing|Protected by|
|---|---|
|`Hub.rooms`|the single `_run` task; all access goes through `_command` + `Future`|
|`Client.send` queue|`asyncio.Queue` (put/get are atomic)|
|`Client.last_typing`|the single `read_pump` task for that socket|
|`Hub.dirty` / `last_sent`|event loop only; tasks switch only at `await` points|

Tasks on one worker:

|Task|Count|
|---|---|
|`Bus._run` subscriber|1 per worker|
|`Hub._run` + `Hub._flush_presence`|2 per worker|
|`read_pump`|1 per client|
|`write_pump`|1 per client|

The Hub has **one owner task**, not one per room. A worker with N clients runs 2 + 2N long-lived tasks (plus the subscriber). There are no locks and no room-owned tasks.

> [!question]- Check yourself
>
> 1. Does `Hub.rooms` store rooms or clients?
>     
> 2. A worker has 3 clients. How many long-lived Hub/pump tasks are there (excluding the subscriber)?
>     
> 3. Why is `rooms` safe with no lock?
>     
> 
> > [!success]- Answers
> > 
> > 1. It maps group ID → a set of `Client` objects (the "room" is the set itself).
> > 2. 2 Hub tasks + 3 read pumps + 3 write pumps = 8.
> > 3. Only `_run` mutates it; everyone else sends a command through the queue and awaits a Future.

## 3 - The subscriber

One long-lived task per worker, started at boot by `bus.subscribe(...)` in the lifespan (`app/server.py`). The bus takes a **callback** rather than knowing about hubs.

**(real)** `app/bus.py`, `_subscribe_once` (condensed):

```python
pubsub = self.client.pubsub()
await pubsub.psubscribe(f"{CHANNEL_PREFIX}*")       # "group:*"
async for message in pubsub.listen():
    if message["type"] != "pmessage":
        continue
    channel = message["channel"]
    if isinstance(channel, bytes):
        channel = channel.decode()
    group_id = channel.removeprefix(CHANNEL_PREFIX)
    result = self._handler(group_id, message["data"])
    if inspect.isawaitable(result):
        await result
```

The callback is wired in `app/server.py`:

```python
bus.subscribe(lambda group_id, payload: app.state.dispatch(group_id, payload))
app.state.dispatch = hub.dispatch
```

This keeps `app/bus.py` independent of `app/ws/hub.py`: you can unit-test the bus with a fake handler (`tests/test_bus.py`), or swap Redis for another transport without touching the Hub. If Redis drops, `Bus._run` waits `RETRY_DELAY` (3s) and resubscribes. Redis pub/sub is fire-and-forget, so frames published during the gap are **lost** for that worker (a live radio broadcast, not a podcast).

> [!question]- Check yourself
>
> 1. Why does `bus` take a handler callback instead of calling `hub.dispatch`?
>     
> 2. Redis drops for 3s. What happens to messages in that window?
>     
> 3. How many subscriber tasks on a worker with 500 active groups?
>     
> 
> > [!success]- Answers
> > 
> > 1. Decoupling: `bus` never imports `ws`, so each side is testable and swappable alone.
> > 2. Lost for this worker. Pub/sub has no history, replay or ack. Mitigation: clients refetch from Postgres on reconnect (flow 05).
> > 3. One. The wildcard subscribe serves all groups.

## 4 - Downstream path step by step

One message, seven small steps.

1. **Redis → subscriber.** `async for message in pubsub.listen()`.
2. **Subscriber extracts the group ID.** `channel.removeprefix("group:")`.
3. **Subscriber calls the callback**, which is `hub.dispatch`. It awaits the result if awaitable.
4. **`dispatch` checks the queue depth.** If `queue.qsize() >= BROADCAST_QUEUE_DEPTH` (256), it logs a warning and drops the frame.
5. **Hub enqueues a command.** `broadcast` calls `_command("broadcast", group_id, payload)` — putting `(op, group_id, value, future)` on `queue` and awaiting the future.
6. **Owner task fans out with a non-blocking send.**

**(real)** `app/ws/hub.py`, inside `_run`:

```python
elif op == "broadcast":
    evicted = []
    for client in tuple(self.rooms.get(group_id, ())):
        try:
            client.send.put_nowait(value)
        except asyncio.QueueFull:
            evicted.append(client)
    for client in evicted:
        room = self.rooms.get(group_id)
        if room is not None:
            room.discard(client)
        asyncio.create_task(client.force_close())
    result = len(evicted)
```

7. **Each client's `write_pump` writes it to the socket** with a 10s `asyncio.wait_for` timeout.

Full path in one line:

```
Redis -> Bus._run -> hub.dispatch -> Hub.queue -> Hub._run -> client.send -> write_pump -> socket
```

Things the happy path hides:

- The payload was JSON-encoded **once** (in `read_pump` / `encode_message`) and the same `bytes` goes to every client. Treat it as **read-only**.
- Unlike Go, there is no room queue to block on: `dispatch` checks the Hub queue depth and **drops** when full. Every other group keeps flowing, but frames in that window are lost for this worker.
- `broadcast` returns the number of evicted clients. An eviction count of 0 does **not** mean "delivered" — it can mean "no local clients".

> [!question]- Check yourself
>
> 1. Why does `dispatch` check `queue.qsize()` and what does it do when full?
>     
> 2. What happens to a client whose `send` buffer is full?
>     
> 3. `broadcast` returned 0. Was the message delivered?
>     
> 
> > [!success]- Answers
> > 
> > 1. To bound latency under load; it logs a warning and drops the frame for this worker.
> > 2. `put_nowait` raises `QueueFull`: the client is discarded from the room and `force_close()`d (close code 1008).
> > 3. Not necessarily. 0 = no slow clients; there may have been no local clients in that room at all.

## 5 - The actor model

Problem: join, leave, broadcast and stats all want the client set at once. A mutex puts a lock on the hot path and invites deadlocks.

Actor solution: **one asyncio task owns the data, everyone else sends it messages.** Restaurant analogy: customers don't walk into the kitchen. They give orders to one waiter who handles them one at a time.

**(real)** `app/ws/hub.py`:

```python
async def _command(self, op: str, group_id: str, value: object = None) -> object:
    future = asyncio.get_running_loop().create_future()
    await self.queue.put((op, group_id, value, future))
    return await future
```

`_run` pulls one command at a time and sets the future's result. A join can never interleave with a broadcast, so no mutex is needed. Because the event loop is single-threaded, `register`/`unregister`/`broadcast` mutations are serialized by the queue.

Honest caveat: there is **no lock anywhere**, but cooperative scheduling still means an `await` inside `_run` yields. `_run` itself contains no awaits while mutating the room map, so the critical section is effectively the whole command handler.

> [!tip] Interview one-liner "Instead of a mutex-protected set with per-room goroutines, one asyncio task owns the room map and mutates it from a queue; the event loop serializes everything, so broadcast needs no lock."

> [!question]- Check yourself
>
> 1. Why is a mutex around the client set unnecessary here?
>     
> 2. What stops a join from interleaving with a broadcast?
>     
> 3. Does the event loop make this safe by itself, or is the queue important?
>     
> 
> > [!success]- Answers
> > 
> > 1. Only `_run` touches `rooms`; it processes one queue item at a time.
> > 2. One task, one queue, one command at a time.
> > 3. The queue is important: it routes every mutation through the single owner and gives callers a Future to await.

## 6 - Buffers and backpressure

Two queues, two different behaviours when full:

|Queue|Belongs to|Producer → Consumer|Depth|When full|
|---|---|---|---|---|
|`send`|each **Client**|Hub `_run` → `write_pump`|64|**evict the client** (`asyncio.QueueFull`)|
|`queue`|the **Hub**|subscriber callbacks → `Hub._run`|256|**drop the frame in `dispatch`** (warning logged)|

Why the difference is the whole point: `put_nowait` raises immediately on a full client queue, so the culprit (the slow reader) can be removed. The Hub queue is checked *before* enqueueing, so one slow Hub consumer cannot make the subscriber await indefinitely — it trades blocking for loss on that worker.

Eviction means more than losing one message: the client is **removed from the room and its connection closed**, so it must reconnect. It is an availability-over-completeness tradeoff. Buffer sizes are queue _depths_, not rate limiters.

> [!warning] Head-of-line blocking is avoided by dropping The Go design could block its single subscriber on one full room queue. The Python port checks `queue.qsize()` and drops instead, so a flood of broadcasts cannot stall unrelated groups. The price: those dropped frames are never replayed (clients recover via history backfill).

> [!question]- Check yourself
>
> 1. Which queue evicts, which drops, and what Python constructs make the difference?
>     
> 2. Why is evicting right for `send` but not for the Hub queue?
>     
> 3. What replaces Go's head-of-line blocking problem?
>     
> 
> > [!success]- Answers
> > 
> > 1. `send` evicts via `asyncio.QueueFull` on `put_nowait`; the Hub queue is checked with `qsize() >= 256` and dropped.
> > 2. `send` has a specific slow consumer to remove; the Hub queue protects all groups from one slow path.
> > 3. The drop policy in `dispatch` — no group waits behind another.

## 7 - Upstream path with read_pump

Upstream is short and direct. `read_pump` publishes **straight to Redis**. It never calls `hub.broadcast`, never writes to `client.send` (except error frames) and never writes to the socket.

```
socket -> read_pump -> validate -> save to Postgres -> encode -> Redis
```

**(real)** `app/ws/client.py`, condensed:

```python
while True:
    message = await websocket.receive()
    if message["type"] == "websocket.disconnect":
        break
    raw = message.get("text")
    if raw is None:
        data = message.get("bytes")
        if data is None or len(data) > MAX_MESSAGE_SIZE:
            continue                      # too-large binary: error frame in real code
        raw = data.decode("utf-8", errors="replace")
    if len(raw.encode("utf-8")) > MAX_MESSAGE_SIZE:
        client.send_error("message too long"); continue
    inbound = json.loads(raw)
    if not isinstance(inbound, dict):
        client.send_error("malformed message"); continue
    if inbound.get("type") == "typing":
        client.relay_typing(); continue
    if inbound.get("type") != "message":
        continue
    content = inbound.get("content")
    if not isinstance(content, str) or not content.strip():
        client.send_error("empty message"); continue
    if len(content) > MAX_CONTENT_LENGTH:
        client.send_error("message too long"); continue
    saved = await client.messages.save(client.group_id, client.user_id, content.strip())
    await client.bus.publish(client.group_id, client.encode_message(saved, client_msg_id))
```

Details worth knowing:

- **Save, then publish**: what people see always matches what is stored ("not saved = not published"), and offline users can catch up from Postgres later.
- Alice's own message returns to her through the normal downstream path. `client_msg_id` lets her app match the echo.
- `len(content)` counts characters, not bytes (after a 4096-byte raw frame limit).
- Upstream is 1 → 1 so it needs no queues. Downstream is 1 → many, which is why it needs the Hub, rooms and `send` buffers.
- `send_error` puts frames into `client.send` via `enqueue()`, never writing the socket from the read task.
- The `finally` block always runs `await hub.unregister(...)` and `await client.leave_presence()`.

> [!question]- Check yourself
>
> 1. Why save to Postgres before publishing to Redis?
>     
> 2. Which task detects a socket that silently died?
>     
> 
> > [!success]- Answers
> > 
> > 1. Consistency (not saved = not published) plus later catch-up.
> > 2. `read_pump` — `websocket.receive()` raises or reports `websocket.disconnect` when the peer is gone.

## 8 - write_pump and eviction

**(real)** `app/ws/client.py`:

```python
async def write_pump(client: Client) -> None:
    try:
        while True:
            try:
                payload = await asyncio.wait_for(client.send.get(), timeout=PING_PERIOD)
            except TimeoutError:
                await client.bus.add_presence(client.group_id, client.user_id, client.conn_id)
                await asyncio.wait_for(websocket.send_text('{"type":"ping"}'), timeout=WRITE_WAIT)
                continue
            if client.closed:
                break
            await asyncio.wait_for(websocket.send_text(payload.decode()), timeout=WRITE_WAIT)
    except CLOSE_ERRORS:
        pass
```

Why **only one writer**: Starlette/FastAPI WebSockets should have one task writing at a time. Frames, pings and error frames all funnel through this one loop, which is also why `send_error` drops into `client.send` instead of writing directly.

`force_close()` (called by eviction, drain and handler cleanup) sets `closed = True` and calls `await websocket.close(code=1008)`, swallowing `WebSocketDisconnect`/`RuntimeError`/`OSError`.

> [!warning] Weak spot: the 54s timeout is a timer, not a pong handshake The Python port defines `PONG_WAIT = 60` only to compute `PING_PERIOD = 54`. It sends a **text** `{"type":"ping"}` frame and refreshes the presence ZSET on that timer, but it does not set a read deadline or track pongs. A dead peer is noticed through send failures (`WRITE_WAIT` timeout / `WebSocketDisconnect`), not a pong deadline. This is a deliberate simplification vs Go.

### Heartbeat: who does what

|Piece|Who|Notes|
|---|---|---|
|Send `{"type":"ping"}` every 54s|`write_pump` (timeout on `send.get()`)|a text frame; M1 client ignores unknown types|
|Reply / pong|the client's WebSocket library|browsers answer protocol pings natively; the text ping needs no reply|
|Refresh presence|`write_pump` on the same timeout|`zadd` with the current Unix time|
|Detect a dead peer|`read_pump` (receive fails) + send timeouts|no explicit pong handler in the Python port|

- **Timer ≠ liveness proof.** A quiet-but-healthy client is kept warm by the 54s timer; a dead one is caught by send failures or the 150s ZSET window.
- `asyncio.wait_for(..., timeout=WRITE_WAIT)` bounds each write to 10s; a slow client that fills its 64-slot queue is evicted first anyway.
- 54s and 60s are **this codebase's constants**, not protocol rules. The invariant kept from Go is `PING_PERIOD < PONG_WAIT` (9/10).

> [!question]- Check yourself
>
> 1. Walk the eviction chain in order.
>     
> 2. Why must all writes go through `write_pump`, and what does `send_error` do because of it?
>     
> 3. What detects a dead connection in Python, given there is no read deadline?
>     
> 4. Who refreshes presence, and when?
>     
> 
> > [!success]- Answers
> > 
> > 1. `put_nowait` raises `QueueFull` → client discarded from room → `create_task(force_close())` → close code 1008 → `read_pump` ends and runs cleanup.
> > 2. One writer task; `send_error` enqueues an error frame into `client.send`.
> > 3. `read_pump` receive failures / disconnect plus 10s write timeouts; the 150s ZSET window covers hard-killed workers.
> > 4. `write_pump`, on every 54s send timeout (and at join via `join_presence`).

## 9 - A client's life and the chain reaction

```
accept -> register -> join_presence -> [write_pump task + read_pump]
       -> read_pump exits -> unregister + leave_presence -> cancel write_pump -> force_close
```

1. **Connect:** `await websocket.accept()` happens *after* token, UUID and membership checks.
2. **Register:** `await hub.register(group_id, client)` — the room set is created lazily.
3. **Presence:** `await client.join_presence()` ZADDs and enqueues the direct roster; `send_server_id()` enqueues the `server` frame; `write_task = create_task(write_pump(client))`.
4. **Disconnect:** `read_pump` ends; its `finally` calls `unregister` and `leave_presence` (ZREM + `mark_dirty`). The handler cancels `write_task`, repeats cleanup and calls `force_close()`.
5. **Cleanup:** the room is deleted when empty (inside the same `unregister` command).

The chain reaction differs by trigger:

|Trigger|Sequence|
|---|---|
|Disconnect / receive error|`read_pump` exits → `unregister` → `leave_presence` → handler cancels `write_pump` → `force_close`|
|Eviction (slow client)|Hub discards client → `force_close` → `read_pump` receive fails → its `finally` cleanup (idempotent)|
|Shutdown|`hub.drain()` gathers `force_close()` for every client → both pumps end|

Cleanup is idempotent: `unregister` uses `room.discard(client)`, `Hub.close()` is guarded by `closed`, and `force_close` checks `self.closed` first.

> [!question]- Check yourself
>
> 1. What happens if a client disconnects while its room is being evicted?
>     
> 2. Compare the disconnect and eviction chains. Where does each start?
>     
> 3. Why is the duplicate `unregister` in the handler harmless?
>     
> 4. What wakes a `read_pump` blocked in `receive()` during eviction?
>     
> 
> > [!success]- Answers
> > 
> > 1. Both paths call `discard`/`force_close`; set discard and the `closed` flag make them idempotent.
> > 2. Disconnect starts in `read_pump`; eviction starts in `Hub._run`.
> > 3. `set.discard` on an already-removed client is a no-op; no double close.
> > 4. Closing the WebSocket (code 1008) makes `receive()` raise/return disconnect.

## 10 - Rooms: create and release

Both are commands handled by `_run`, so there is no double-checked locking and no pointer comparison — the single owner makes those Go safeguards unnecessary.

**(real)** `app/ws/hub.py`:

```python
if op == "register":
    self.rooms.setdefault(group_id, set()).add(value)
    result = True
elif op == "unregister":
    room = self.rooms.get(group_id)
    if room is not None:
        room.discard(value)
        if not room:
            del self.rooms[group_id]
    result = True
```

- `setdefault` gives lazy creation: a group with nobody online costs one empty set only while a command is in flight, and is deleted when the last client leaves.
- No stale-release race: there is only one owner task, so a late `unregister` is processed after the new `register` and sees the current set.
- No `roomFor`/`register` race and no retry: `register` cannot fail because of a torn-down room.

> [!question]- Check yourself
>
> 1. Why does Python need no double-checked locking for rooms?
>     
> 2. When is an empty room deleted?
>     
> 3. What replaces Go's "register returned false, retry" logic?
>     
> 
> > [!success]- Answers
> > 
> > 1. One owner task processes commands serially; there is no gap between lookup and create.
> > 2. In `unregister`, when the set becomes empty.
> > 3. Nothing — `register` always succeeds under the single-owner model.

## 11 - Presence coalescing

**Presence = "who is online in this group right now."** Think of the green dots.

||Heartbeat|Snapshot|
|---|---|---|
|When|every 54s, in `write_pump`|on `mark_dirty()` (join/leave), flushed every 1s|
|Goes to|**Redis only** (`add_presence` ZADD)|**everyone in the group**, via the normal publish path|
|Carries|"this user is still alive"|the **full roster**, like `{"type":"presence","online":["uuid-a","uuid-b"]}`|
|Notifies users?|No, silent|Yes, that is how UIs update|

Why snapshots need a limit: a snapshot goes to **every client**. With C clients, one snapshot = C frames. If C clients join at once (after a restart), each join would trigger its own snapshot, giving C × C = **O(C²)** frames. 100 clients mean 10,000 frames in a second.

The fix is a dirty set plus one background task. **(real)** `app/ws/hub.py`:

```python
def mark_dirty(self, group_id: str) -> None:
    self.dirty.add(group_id)

async def _flush_presence(self) -> None:
    while True:
        await asyncio.sleep(PRESENCE_PUBLISH_INTERVAL)     # 1s
        groups = tuple(self.dirty)
        self.dirty.clear()
        for group_id in groups:
            online = await self.bus.online_users(group_id)
            if online == self.last_sent.get(group_id):
                continue
            self.last_sent[group_id] = online
            frame = {"type": "presence", "group_id": group_id, "online": online}
            await self.bus.publish(group_id, json.dumps(frame, separators=(",", ":")).encode())
```

At most **one snapshot per dirty group per second**. Join/leave only add to a set, so a burst of 100 joins produces one publish. It **skips** unchanged rosters (comparing `last_sent`) and does not queue. Skipping is safe because each snapshot carries the full latest roster, not a delta — the next one repairs everything.

Why no mutex: `dirty` and `last_sent` are only touched in event-loop code, and the loop switches tasks only at `await` points. The loop snapshots and clears `dirty` before awaiting Redis, so marks arriving during the await are kept for the next tick.

> [!question]- Check yourself
>
> 1. Heartbeat vs snapshot: what does each do and who is notified?
>     
> 2. Why O(C²) without coalescing?
>     
> 3. Why is dropping/ skipping a snapshot safe?
>     
> 4. Why no mutex for `dirty`?
>     
> 
> > [!success]- Answers
> > 
> > 1. Heartbeat: silent Redis ZADD. Snapshot: full roster published to the group.
> > 2. Every join marks dirty and every snapshot goes to all C clients: C × C.
> > 3. Snapshots are full state, not deltas, so the next one fixes everything.
> > 4. Single-threaded event loop; the set is cleared before any `await` on Redis.

## 12 - Stats and shutdown

**Stats.** `GET /stats` now exists on each server (`app/server.py`, ported for load-test visibility): it returns `{"connections": N, "rooms": M}` from the Hub's `connection_count()` and `room_count()`. Both are commands processed by `_run`, so counts are always consistent with the room map; `snapshot(group_id)` is the third read command, used in tests (`tests/test_ws_hub.py`). The load scripts read `/stats` directly on `:8001`–`:8003` while traffic goes through the balancer on `:8080`.

**Shutdown.** Draining is coordinated by the lifespan in `app/server.py`:

```python
try:
    await asyncio.wait_for(hub.drain(), timeout=SHUTDOWN_TIMEOUT)   # 15s
except TimeoutError:
    log.warning("shutdown: timed out draining websocket clients")
await hub.close()
await bus.close()
await pool.close()
```

`Hub.drain()` gathers `force_close()` over every client in every room. `Hub.close()` cancels both owner tasks (`_run`, `_flush_presence`), awaits them, and clears `rooms`. Every socket gets close code 1008; no task leaks. There is no `closed` flag check in `dispatch`/`broadcast`, but the Hub is only closed after the lifespan has stopped accepting new sockets.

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
> > 1. Through the same `_run` command loop that owns `rooms`; counts are a `len`/sum over the map.
> > 2. So clients receive a clean close frame while the write pumps are still alive.
> > 3. It bounds shutdown so one stuck socket cannot hang the process indefinitely.

## 13 - Known weak spots

Good material for "what would you improve?" questions.

|#|Weak spot|Why it matters|Possible fix|
|---|---|---|---|
|1|No read deadline / pong handling in Python|A half-open TCP socket is kept until a write fails or the 150s ZSET window expires|Track pongs and close on a missed deadline like Go|
|2|`dispatch` drops frames when the command queue hits 256|Messages can be lost for a busy worker|Per-group queues, backpressure to publisher, or a durable fan-out (Kafka)|
|3|Redis pub/sub has no replay|Frames during a Redis blip or the 3s reconnect gap are lost|History backfill already exists; a durable log would remove the gap|
|4|Design A: every worker gets every group's messages|Wasted work as the fleet grows|Per-group subscription or shard groups by worker|
|5|`broadcast` returns an eviction count, not delivery status|Callers can't tell "no room" from "delivered"|Return a richer result (room existed / frames queued / evicted)|
|6|Eviction drops the connection, not just a message|An evicted client misses frames until it reconnects|Resume from the last message id|
|7|DB save errors in `read_pump` are not converted to error frames|Connection ends without a friendly `could not save message`|Wrap the save in try/except and `send_error`|
|8|`send_error` drops into a 64-slot queue that may be full|The error itself can be lost|Reserve a slot for control frames or scale the buffer|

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
> > 2. Nothing equivalent — only send timeouts plus the 150s ZSET window (#1).
> > 3. Per-group queues; durable fan-out; or backpressure to the publisher instead of dropping.

---

# Part 2 - Interview Q&A

Each answer is a model answer you can say in about 30 seconds, with the keywords to hit.

## Q1 - Hub global or per worker

**Is the Hub global or per worker? What happens when a group's members are spread across workers?**

The Hub is per worker. It is an in-memory dict of group ID to a set of local `Client` objects, holding only the sockets connected to that worker. Sockets can't be shared across processes, so Redis pub/sub is the cross-worker layer. `read_pump` publishes to `group:<id>`, every worker's `Bus._run` receives it and calls `hub.dispatch`, and a worker with no local clients for that group does no work.

**Keywords:** in-memory, Redis pub/sub, filters locally. _(Say "pub/sub", not "pops up".)_

## Q2 - Hub state vs shared state

**What state lives in the Hub versus shared infrastructure?**

The Hub holds only in-memory per-worker state: the room map, command queue, dirty set, last-sent rosters and the local sockets. Redis is the cross-worker layer: its `group:*` channels carry messages/typing/presence and `presence:<id>` ZSETs hold last-seen scores. Postgres is the durable message history. If a worker restarts, Hub state vanishes, but clients reconnect and rebuild it while messages and presence live elsewhere.

**Keywords:** in-memory/local, pub/sub, presence ZSET, durable history.

## Q3 - One room per group and lazy rooms

**Why one room per group, created lazily?**

One room per group because the set in `rooms[group_id]` is the single owner of that group's local clients. One task owns the set, so broadcasts and joins are serialized without locks and fan-out is a single loop. Two rooms for one group would split the state and a broadcast could miss clients. Rooms are created on first `register` (via `setdefault`) and deleted when the last client leaves, so memory is proportional to currently active groups.

**Keywords:** single owner, lazy `setdefault`, active groups only. _(Say "fan-out", not "fan in".)_

## Q4 - Avoiding locks on broadcast

**How do you avoid locking on every broadcast?**

There is no mutex at all. `Hub._run` is the only task that touches `rooms`; every other component puts a command on `asyncio.Queue` and awaits a `Future`. Because the event loop is single-threaded and `_run` handles one command at a time, mutations are serialized by design. This is the actor pattern implemented with an asyncio queue instead of Go channels.

**Keywords:** single owner task, queue + Future, event loop serialization, no mutex.

## Q5 - The four room commands

**What are the four hub commands and what does each do?**

`register` adds a client to `rooms[group_id]` (lazy create), `unregister` removes it and deletes an empty room, `broadcast` does `put_nowait` into every client's 64-slot queue and evicts slow clients, and `snapshot` returns a copy of the room set for tests/introspection. There is no `done` channel in Python — shutdown cancels the owner tasks and calls `force_close()` on every client.

**Keywords:** register / unregister / broadcast / snapshot; no `done` channel in the port.

## Q6 - Slow client

**What happens to a slow client?**

The owner task fans out with `client.send.put_nowait(payload)`. If the 64-slot queue is full, `asyncio.QueueFull` fires: the client is discarded from the room and `force_close()` is scheduled, which closes the WebSocket with code 1008. Its write task ends, the read task sees the disconnect and runs cleanup. One stalled reader never blocks the group. It is availability over completeness, and the evicted client has to reconnect.

**Keywords:** `put_nowait`, `QueueFull`, evict, `force_close`, availability over completeness.

## Q7 - Pointer comparison in release

**Why doesn't Python need Go's pointer comparison when releasing a room?**

Because there is only one owner task. Go needed compare-before-delete to stop a stale release from deleting a newly created room; in Python `unregister` is a command processed in order by `_run`, so a "late" unregister is simply applied to the current set. `set.discard` is idempotent, and there is no separate `roomFor`/`release` gap to protect.

**Keywords:** single owner, ordered commands, `set.discard`, no stale release.

## Q8 - Buffer sizes 256 and 64

**What do the buffer sizes 256 and 64 mean?**

`BROADCAST_QUEUE_DEPTH = 256` is the Hub command queue depth: `dispatch` drops a frame with a warning when it is full, so one busy path can't stall other groups. `SEND_BUFFER = 64` is each client's outbound queue: when it fills, that client is evicted. One is a drop policy at the server level, the other an eviction policy at the client level.

**Keywords:** per Hub vs per client, drop vs evict, burst absorption.

## Q9 - What force_close does

**What does `force_close()` do?**

It sets `client.closed = True` and awaits `websocket.close(code=1008)`, swallowing normal disconnect errors. It is called by eviction, drain and handler cleanup. The `closed` flag stops the write pump on its next loop, and the close frame makes the read pump's `receive()` fail, so both tasks end. The flag also makes repeated calls harmless.

**Keywords:** close code 1008, `closed` flag, single guarded closer, both pumps end.

## Q10 - Presence rate limiting

**Where does presence rate-limiting live, and why?**

In the Hub: `mark_dirty(group_id)` just adds to a set on join/leave, and `_flush_presence` wakes once per second, clears the set, rebuilds each dirty group's roster via `online_users`, and publishes only if it differs from `last_sent`. A snapshot goes to every client, so a burst of joins would cause O(C²) frame deliveries. Coalescing bounds that; full snapshots make skips safe.

**Keywords:** dirty set, 1-second ticker, `last_sent`, join/leave only, O(C²).

## Q11 - Stats without locking rooms

**How do you get connection counts without locking the rooms?**

`room_count()` and `connection_count()` are commands on the same queue, so `_run` computes `len(self.rooms)` and a sum over room sets inside the owner task. There is no lock and no need for atomics. `GET /stats` on each server now returns those two counts over HTTP for load-test visibility; it just reads the owner-task state.

**Keywords:** owner task, queue command, no lock, `/stats` per server.

## Q12 - Shutdown without dead sockets

**How does shutdown avoid dead sockets?**

The lifespan calls `hub.drain()` under a 15s timeout: it gathers `force_close()` for every client while write pumps are still alive, so every socket gets a clean close. Then `hub.close()` cancels the two owner tasks and clears the rooms, followed by `bus.close()` and `pool.close()`. No task leaks and no socket is left half-open by the server itself.

**Keywords:** `drain()` first, 15s bound, `force_close`, cancel owner tasks, close bus/pool.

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

Worker 1 has clients Alice and Bob in room G; worker 3 has Carol in its own room G. A message published to `group:G` reaches both workers. Worker 1's subscriber calls `hub.dispatch` → `broadcast`, and the owner task pushes the bytes into Alice's and Bob's `send` queues. Alice's write pump writes them. Bob's socket has stopped reading; after 64 queued frames the next `put_nowait` raises `QueueFull`, so Bob is discarded and closed with 1008. Alice and room G keep working. Carol's worker has its own independent room and eviction logic. Later Alice disconnects; the room set becomes empty and `unregister` deletes it.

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
