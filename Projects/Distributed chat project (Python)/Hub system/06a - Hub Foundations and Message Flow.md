# 06a — The Central WebSocket Hub: Foundations & Message Flow

**Purpose:** the in-memory component on each worker that owns all local sockets, groups them into rooms, and fans out payloads without locking the hot path. It is the "central hub" people ask about. Note it is **per worker**, not global.

_Code pointers: `app/ws/hub.py`, `app/ws/client.py`, `app/bus.py`, `app/server.py`._ _Related: [[01 — Server & Request Routing]] (lifespan, subscriber wiring, shutdown sequence)._

> [!info] How to read this note Snippets marked **(real)** are copied from the codebase. Snippets marked **(illustrative)** are reconstructed from the description of the design, so check them against the source before quoting line numbers in an interview. Each step ends with a foldable **Check yourself** box. Answer out loud first, then unfold.

> [!abstract] This is note 1 of 3 (original note 06, split)
> 
> - **06a (this note):** §1-5 + Q1-Q4. How a message travels and why it is lock-free.
> - **[[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle]]:** §6-10 + Q5-Q9. What happens to one client.
> - **[[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference]]:** §11-13 + Q10-Q12 + Part 3. Presence, ops, weak-spot table, cheat sheet.
> 
> Section and question numbers are unchanged from the original, so "§8" or "Q5" always means the same thing. The Python port replaces Go's mutex + per-room goroutines with **one `asyncio.Task` + an `asyncio.Queue`**, and has no `bcastCh`/`done` channel.

---

## Contents

- **Part 1 (steps):** [[#1 - Big picture|1 Big picture]] · [[#2 - Cast of characters|2 Cast]] · [[#3 - The subscriber|3 Subscriber]] · [[#4 - Downstream path step by step|4 Downstream]] · [[#5 - The actor model|5 Actor model]]
- **Part 2 (Q&A):** [[#Q1 - Hub global or per worker|Q1]] to [[#Q4 - Avoiding locks on broadcast|Q4]]
- **In the other notes:** [[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle#6 - Buffers and backpressure|6 Buffers]] · [[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle#7 - Upstream path with read_pump|7 Upstream]] · [[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle#8 - write_pump and eviction|8 write_pump]] · [[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle#9 - A client's life and the chain reaction|9 Client life]] · [[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle#10 - Rooms create and release|10 Rooms]] · [[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference#11 - Presence coalescing|11 Presence]] · [[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference#12 - Stats and shutdown|12 Stats/shutdown]] · [[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference#13 - Known weak spots|13 Weak spots]]

> [!bug] Common mix-ups (from practice) that belong to this note
> 
> - `broadcast` returning an eviction count of 0 means "no slow clients", **not** "delivered" — the room may have been empty.
> - The Python Hub has **no mutex**: the single owner task + queue provides serialization.
> 
> The rest of the mix-ups are in [[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle]] and [[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference]].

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
|Server → clients|downstream / outbound|Hub → `send` → `write_pump`|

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
> > 1. `broadcast` loops over an empty set and does nothing. Normal under Design A: every worker hears every group and filters locally.
> > 2. A socket is a TCP connection tied to one process. Redis can only carry messages.

## 2 - Cast of characters

```python
class Hub:
    bus: Bus
    server_id: str
    rooms: dict[str, set]              # group_id -> local Client set (NOT a Room object)
    queue: asyncio.Queue               # (op, group_id, value, future) commands
    dirty: set[str]                    # groups whose roster changed
    last_sent: dict[str, list[str]]    # last published roster per group
    task: asyncio.Task                 # single owner task (_run)
    presence_task: asyncio.Task        # 1s flusher (_flush_presence)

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
    send: asyncio.Queue[bytes]         # 64-slot, this client's OWN queue
```

Who is protected by what:

|Thing|Protected by|
|---|---|
|`Hub.rooms`|the single `_run` task; all access via `_command` + `Future`|
|`Client.send` queue|`asyncio.Queue` (atomic put/get)|
|A client's socket writes|only `write_pump` writes|

Long-lived tasks on one worker:

|Task|Count|
|---|---|
|`Bus._run` subscriber|1 per worker|
|`Hub._run` + `Hub._flush_presence`|2 per worker|
|`read_pump`|1 per client|
|`write_pump`|1 per client|

The Hub has **one owner task**, not one per room. A worker with 3 clients runs 2 + 3 + 3 = 8 Hub/pump tasks; the subscriber is server-wide.

> [!question]- Check yourself
> 
> 1. Does `Hub.rooms` store rooms or clients?
>     
> 2. A worker has 4 clients. How many Hub + pump tasks belong to it (excluding the subscriber)?
>     
> 3. Why is `rooms` safe without a lock?
>     
> 
> > [!success]- Answers
> > 
> > 1. It maps group ID → a set of `Client` objects. The set *is* the room.
> > 2. 2 + 4 + 4 = 10.
> > 3. Only `_run` mutates it; everyone else goes through the queue and awaits a Future.

## 3 - The subscriber

One long-lived task per worker, started once at boot by `bus.subscribe(...)` in the lifespan (`app/server.py`).

**(real)** `app/bus.py`, `_subscribe_once`:

```python
pubsub = self.client.pubsub()
await pubsub.psubscribe(f"{CHANNEL_PREFIX}*")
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

Why is it called `_handler`? The bus doesn't know about hubs. It takes a **callback** and calls it per message. `app/server.py` decides what handling means:

```python
bus.subscribe(lambda group_id, payload: app.state.dispatch(group_id, payload))
app.state.dispatch = hub.dispatch
```

This keeps `app/bus.py` independent of `app/ws/hub.py`: you can unit-test the bus with a fake handler (`tests/test_bus.py`), or swap Redis for Kafka/NATS without touching the Hub. If Redis drops, `Bus._run` waits `RETRY_DELAY` (3s) and resubscribes. Redis pub/sub is fire-and-forget, so frames published during the gap are **lost** for that worker (a live radio broadcast, not a podcast).

> [!question]- Check yourself
> 
> 1. Why does `bus` take a handler callback instead of calling `hub.dispatch`?
>     
> 2. Redis drops for 3s. What happens to frames in that window?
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
3. **Subscriber calls the callback**, which is `hub.dispatch`, awaiting it if it is awaitable. This is a call on the subscriber's own task; the Hub owner task only receives a queue command.
4. **`dispatch` checks the queue depth.** At `BROADCAST_QUEUE_DEPTH` (256) it logs a warning and drops the frame.
5. **Hub enqueues a command.** `broadcast` calls `_command("broadcast", group_id, payload)`.

**(real)** `app/ws/hub.py`:

```python
async def _command(self, op: str, group_id: str, value: object = None) -> object:
    future = asyncio.get_running_loop().create_future()
    await self.queue.put((op, group_id, value, future))
    return await future
```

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

7. **Each client's `write_pump` writes it to the socket** with a 10s `WRITE_WAIT` timeout.

Full path in one line:

```
Redis -> Bus._run -> hub.dispatch -> Hub.queue -> Hub._run -> client.send -> write_pump -> socket
```

Things the happy path hides:

- The payload was JSON-encoded **once** (in `encode_message`) and the same `bytes` goes to every client. Treat it as **read-only**.
- Unlike Go's `room.broadcast`, there is no blocking `case <-r.done`; instead `dispatch` drops when the command queue is full. The worker never stalls on one busy group.
- `broadcast` returns the number of evicted clients. A 0 means "no slow clients", not "delivered" — the room may have been empty.

> [!question]- Check yourself
> 
> 1. Why does `dispatch` check the queue depth instead of enqueuing unconditionally?
>     
> 2. What happens to a client whose `send` buffer is full?
>     
> 3. `broadcast` returned 0. Was the message delivered?
>     
> 
> > [!success]- Answers
> > 
> > 1. To bound latency: a full queue means the owner task is behind, so dropping protects every other group.
> > 2. `put_nowait` raises `QueueFull`: the client is discarded and `force_close()`d (code 1008).
> > 3. Not necessarily. 0 = no evictions; there may have been no local clients.

## 5 - The actor model

Problem: join, leave, broadcast and stats all want the client set at once. A mutex puts a lock on the hot path and a long critical section (fan-out) makes every other operation wait.

Actor solution: **one asyncio task owns the data, everyone else sends it messages.** Restaurant analogy: customers don't walk into the kitchen. They give orders to one waiter who handles them one at a time.

**(real)** `app/ws/hub.py`, the owner loop (condensed):

```python
while True:
    op, group_id, value, future = await self.queue.get()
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
    elif op == "broadcast":
        ...  # put_nowait to each client, evict on QueueFull
    elif op == "snapshot":
        result = set(self.rooms.get(group_id, ()))
    elif op == "room_count":
        result = len(self.rooms)
    elif op == "connection_count":
        result = sum(len(room) for room in self.rooms.values())
    if not future.done():
        future.set_result(result)
```

The loop handles **one command at a time**, so a join can never interleave with a broadcast. Mutations are serialized by design, with no mutex on the client set.

Honest caveat: there is **no lock left at all** in this design. Safety rests on the event loop being single-threaded and on `_run` containing no `await` while it mutates `rooms`.

> [!tip] Interview one-liner "Instead of a mutex-protected set with per-room goroutines, one asyncio task owns the room map and is mutated only through a queue, so broadcast is lock-free."

> [!question]- Check yourself
> 
> 1. Why is a mutex around the client set unnecessary here?
>     
> 2. What stops a join from interleaving with a broadcast?
>     
> 3. Does the event loop alone make this safe, or is the queue important?
>     
> 
> > [!success]- Answers
> > 
> > 1. Only `_run` touches `rooms`; it processes one queue item at a time.
> > 2. One task, one queue, one command at a time.
> > 3. The queue is important: it routes every mutation through the owner and gives callers a Future to await.

---

# Part 2 - Interview Q&A

Each answer is a model answer you can say in about 30 seconds, with the keywords to hit.

## Q1 - Hub global or per worker

**Is the Hub global or per worker? What happens when a group's members are spread across workers?**

The Hub is per worker. It is an in-memory dict of group ID to a set of local clients, holding only the sockets connected to that worker. Sockets can't be shared across processes, so Redis pub/sub is the cross-worker layer. `read_pump` publishes to `group:<id>`, every worker's subscriber receives it and calls `hub.dispatch`, and a worker with no local clients for that group does no work.

**Keywords:** in-memory, Redis pub/sub, filters locally. _(Say "pub/sub", not "pops up".)_

## Q2 - Hub state vs shared state

**What state lives in the Hub versus shared infrastructure?**

The Hub holds only in-memory per-worker state: room map, command queue, dirty set, last-sent rosters and sockets. Redis is the cross-worker layer: `group:*` carries frames and `presence:<id>` ZSETs hold last-seen scores. Postgres is the durable message history. If a worker restarts, Hub state vanishes, but clients reconnect and rebuild it while messages and presence live elsewhere.

**Keywords:** in-memory/local, pub/sub, presence ZSET, durable history.

## Q3 - One room per group and lazy rooms

**Why one room per group, created lazily?**

One room per group because the set at `rooms[group_id]` is the single owner of that group's local clients. One task owns the set, so broadcasts and joins are serialized without locks and fan-out is a single loop. Two rooms for one group would split the state and a broadcast could miss clients. Rooms are created on first `register` via `setdefault` and deleted when the last client leaves, so memory is proportional to currently active groups.

**Keywords:** single owner, lazy `setdefault`, active groups only. _(Say "fan-out", not "fan in".)_

## Q4 - Avoiding locks on broadcast

**How do you avoid locking on every broadcast?**

There is no mutex at all. `Hub._run` is the only task that touches `rooms`; everyone else puts a command on an `asyncio.Queue` and awaits a `Future`. Because the event loop is single-threaded and `_run` handles one command at a time, mutations are serialized by design. This is the actor pattern implemented with asyncio primitives instead of Go channels.

**Keywords:** single owner task, queue + Future, event loop serialization, no mutex.

---

_Next: [[Projects/Distributed chat project (Python)/Hub system/06b - Hub Connections Buffers and Lifecycle]] (§6-10 + Q5-Q9)._
