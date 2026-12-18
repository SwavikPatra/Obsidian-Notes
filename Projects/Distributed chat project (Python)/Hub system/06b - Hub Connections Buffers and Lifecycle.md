# 06b — The Central WebSocket Hub: Connections, Buffers & Lifecycle

**Purpose:** the in-memory component on each worker that owns all local sockets, groups them into rooms, and fans out payloads without locking the hot path. It is the "central hub" people ask about. Note it is **per worker**, not global.

_Code pointers: `app/ws/hub.py`, `app/ws/client.py`, `app/ws/handler.py`, `app/bus.py`._ _Related: [[01 — Server & Request Routing]] (lifespan, subscriber wiring, shutdown sequence)._

> [!info] How to read this note Snippets marked **(real)** are copied from the codebase. Snippets marked **(illustrative)** are reconstructed from the description of the design, so check them against the source before quoting line numbers in an interview. Each step ends with a foldable **Check yourself** box. Answer out loud first, then unfold.

> [!abstract] This is note 2 of 3 (original note 06, split)
> 
> - **[[Projects/Distributed chat project (Python)/Hub system/06a - Hub Foundations and Message Flow]]:** §1-5 + Q1-Q4. How a message travels and why it is lock-free.
> - **06b (this note):** §6-10 + Q5-Q9. What happens to one client.
> - **[[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference]]:** §11-13 + Q10-Q12 + Part 3. Presence, ops, weak-spot table, cheat sheet.
> 
> Section and question numbers are unchanged from the original, so "§8" or "Q5" always means the same thing. Where this note says "§4" or "§9", §4 is in 06a and §9 is in this note.

---

## Contents

- **Part 1 (steps):** [[#6 - Buffers and backpressure|6 Buffers]] · [[#7 - Upstream path with read_pump|7 Upstream]] · [[#8 - write_pump and eviction|8 write_pump]] · [[#9 - A client's life and the chain reaction|9 Client life]] · [[#10 - Rooms create and release|10 Rooms]]
- **Part 2 (Q&A):** [[#Q5 - The four room commands|Q5]] to [[#Q9 - What force_close does|Q9]]
- **In the other notes:** [[Projects/Distributed chat project (Python)/Hub system/06a - Hub Foundations and Message Flow#1 - Big picture|1-5 (big picture to actor model)]] · [[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference#11 - Presence coalescing|11 Presence]] · [[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference#12 - Stats and shutdown|12 Stats/shutdown]] · [[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference#13 - Known weak spots|13 Weak spots]]

> [!warning] Weak spots to revise twice (the ones that belong to this note)
> 
> 1. [[#8 - write_pump and eviction]] — a full 64-slot queue evicts the client; the write task only sends.
> 2. [[#6 - Buffers and backpressure]] — 256 is the Hub command queue (drop), 64 is the client queue (evict).
> 3. [[#Q5 - The four room commands]] — there is no `done` channel in Python; shutdown cancels tasks.
> 
> The presence weak spot (heartbeat vs snapshot, O(C²)) is in [[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference#11 - Presence coalescing]].

> [!bug] Common mix-ups (from practice) that belong to this note
> 
> - **`read_pump` detects** a dead connection (receive fails). **`write_pump` only sends** frames and the text ping.
> - The Hub **discards a client and calls `force_close()`**; Python has no "close the send channel".
> - **Ping period** (54s, derived from 60s) is a write-side timer; Python does not set a read deadline — `PONG_WAIT` only feeds the formula.
> - Late `unregister` happens in eviction and shutdown cleanup, **not** as the sole disconnect signal.
> 
> The other mix-ups are in [[Projects/Distributed chat project (Python)/Hub system/06a - Hub Foundations and Message Flow]] (`broadcast` returning an eviction count) and [[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference]] (heartbeat vs snapshot).

---

# Part 1 - Detailed explanation

## 6 - Buffers and backpressure

Two queues, two different behaviours when full:

|Queue|Belongs to|Producer → Consumer|Depth|When full|
|---|---|---|---|---|
|`send`|each **Client**|Hub `_run` → `write_pump`|64|**evict the client** (`asyncio.QueueFull`)|
|`queue`|the **Hub**|subscriber callbacks → `Hub._run`|256|**drop the frame** in `dispatch` with a warning|

The difference: `put_nowait` raises immediately on a full client queue, identifying a specific slow reader. `dispatch` checks `qsize()` before enqueueing, so a flooded owner task never blocks the subscriber (and therefore never stalls other groups).

(Both snippets are in [[Projects/Distributed chat project (Python)/Hub system/06a - Hub Foundations and Message Flow#4 - Downstream path step by step]], steps 5 and 6.)

Why evict at `send`: there is a specific culprit (the slow reader) and one stalled phone must not hold up the group. Why not at the Hub queue: the consumer is the single owner task, which only does cheap non-blocking sends, so there is nobody to blame — dropping the frame is the honest policy.

> [!warning] Head-of-line blocking is traded for loss Go's single subscriber could block on one full room queue, delaying unrelated groups. Python avoids that by dropping at 256 in `dispatch`. Frames dropped this way are never replayed; clients recover via history backfill on reconnect.

Eviction means more than losing one message: the client is **removed from the room and its connection closed** with code 1008, so it must reconnect. It is an availability-over-completeness tradeoff. Buffer sizes are queue _depths_, not rate limiters.

> [!question]- Check yourself
> 
> 1. Which queue evicts, which drops, and what Python constructs make the difference?
>     
> 2. Why is evicting right for `send` but not for the Hub queue?
>     
> 3. Explain what replaced Go's head-of-line blocking.
>     
> 
> > [!success]- Answers
> > 
> > 1. `send` evicts via `QueueFull` on `put_nowait`; the Hub queue is checked with `qsize() >= 256` and dropped.
> > 2. `send` has a specific slow consumer to remove; the Hub queue protects all groups from one slow path.
> > 3. The drop policy in `dispatch` — no group waits behind another.

## 7 - Upstream path with read_pump

Upstream is short and direct. `read_pump` publishes **straight to Redis**. It never calls `hub.broadcast`, never writes to `client.send` (except error frames) and never writes to the socket.

```
socket -> read_pump -> validate -> save to Postgres -> encode -> Redis
```

**(real)** `app/ws/client.py`, condensed:

```python
async def read_pump(client: Client) -> None:
    try:
        while True:
            message = await websocket.receive()
            if message["type"] == "websocket.disconnect":
                break
            raw = message.get("text")
            if raw is None:
                data = message.get("bytes")
                if data is None:
                    continue
                if len(data) > MAX_MESSAGE_SIZE:
                    client.send_error("message too long"); continue
                raw = data.decode("utf-8", errors="replace")
            if len(raw.encode("utf-8")) > MAX_MESSAGE_SIZE:
                client.send_error("message too long"); continue
            inbound = json.loads(raw)                       # ValueError -> error frame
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
            await client.bus.publish(client.group_id,
                                     client.encode_message(saved, inbound.get("client_msg_id", "")))
    except CLOSE_ERRORS:
        pass
    finally:
        await client.hub.unregister(client.group_id, client)
        await client.leave_presence()
```

Details worth knowing:

- **Save, then publish**: what people see always matches what is stored ("not saved = not published"), and offline users can catch up from Postgres later.
- Alice's own message returns to her through the normal downstream path. `client_msg_id` lets her app match the echo.
- `len(content)` counts characters, after a 4096-byte raw frame limit.
- Upstream is 1 → 1 so it needs no queues. Downstream is 1 → many, which is why it needs the Hub, rooms and `send` buffers.
- `send_error` writes into `client.send` via `enqueue()`, not the socket, because only `write_pump` may write (see [[#8 - write_pump and eviction]]).
- A DB save failure is **not** caught here: it propagates out of `read_pump` and closes that connection without an error frame. (Known weak spot, see [[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference#13 - Known weak spots]].)

> [!question]- Check yourself
> 
> 1. Why save to Postgres before publishing to Redis?
>     
> 2. Which task detects a phone that silently lost signal?
>     
> 
> > [!success]- Answers
> > 
> > 1. Consistency (not saved = not published) plus later catch-up.
> > 2. `read_pump`, via `websocket.receive()` failing or reporting a disconnect. `write_pump` only sends.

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

Why **only one writer**: a WebSocket should have one task writing at a time. Chat frames, error frames and the text ping all funnel through this one loop. `send_error` (called from `read_pump`) drops into `client.send` rather than writing directly for the same reason.

`force_close()` is called by eviction, drain and handler cleanup:

```python
async def force_close(self) -> None:
    if self.closed:
        return
    self.closed = True
    try:
        await self.websocket.close(code=1008)
    except CLOSE_ERRORS:
        pass
```

> [!warning] Weak spot: the 54s timer is not a pong handshake The Python port defines `PONG_WAIT = 60` only to compute `PING_PERIOD = 54`. It sends a **text** `{"type":"ping"}` frame and refreshes presence on that timer, but sets no read deadline and tracks no pongs. A dead peer is caught by send failures (`WRITE_WAIT` timeout, `WebSocketDisconnect`), not by an unanswered ping.

### Heartbeat: who does what

|Piece|Who|Notes|
|---|---|---|
|Send `{"type":"ping"}` every 54s|`write_pump` (timeout on `send.get()`)|a text frame; M1 client ignores unknown types|
|Reply / pong|the client's WebSocket library|browsers answer protocol pings natively; the text ping needs no reply|
|Refresh presence|`write_pump` on the same timeout|`zadd` with current Unix time|
|Detect a dead peer|`read_pump` receive failure + 10s write timeout|no explicit pong handler in this port|

- **Timer ≠ deadline.** The 54s timer lives in `write_pump` and is never reset by anything; the ZSET window (150s) is a separate, server-independent liveness layer.
- `asyncio.wait_for(..., WRITE_WAIT)` bounds each write to 10s. A slow client that fills 64 slots is evicted before this matters.
- The invariant kept from Go: `PING_PERIOD < PONG_WAIT` (54 < 60), leaving 6s slack.

> [!question]- Check yourself
> 
> 1. Walk the eviction chain in order.
>     
> 2. Why must all writes go through `write_pump`, and what does `send_error` do because of it?
>     
> 3. Who calls `force_close`, and why is the `closed` flag important?
>     
> 4. Who sends pings and who detects a dead connection in this port?
>     
> 
> > [!success]- Answers
> > 
> > 1. `put_nowait` raises `QueueFull` → client discarded from room → `force_close()` (1008) → `read_pump` receive fails → cleanup in `finally`.
> > 2. One writer task; `send_error` enqueues an error frame into `client.send`.
> > 3. Eviction, drain and handler cleanup; the flag makes repeated calls harmless and stops `write_pump`.
> > 4. `write_pump` pings (a write); `read_pump` detects via receive failures. No pong handler exists.

## 9 - A client's life and the chain reaction

```
accept -> register -> join_presence -> [write_pump task + read_pump]
       -> read_pump exits -> unregister + leave_presence -> cancel write_pump -> force_close
```

1. **Connect:** `await websocket.accept()` happens *after* token, UUID and membership checks (`app/ws/handler.py` closes with 4401/4400/4403 before accepting).
2. **Register:** `await hub.register(group_id, client)` adds the client to the room set (lazy create). There is no retry — the single owner task cannot fail a register due to a torn-down room.
3. **Pumps start:** `await client.join_presence()` enqueues the direct roster and marks dirty; `send_server_id()` enqueues the server frame; `write_task = asyncio.create_task(write_pump(client))`; `read_pump` is awaited directly until disconnect.
4. **Disconnect:** `read_pump`'s `finally` calls `unregister` and `leave_presence` (ZREM + `mark_dirty`). The handler cancels `write_task`, repeats cleanup and calls `force_close()`.
5. **Cleanup:** `unregister` deletes the room when empty; `force_close` is idempotent via `closed`.

The chain reaction differs by trigger:

|Trigger|Sequence|
|---|---|
|Disconnect / receive error|`read_pump` exits → `unregister` → `leave_presence` → handler cancels `write_pump` → `force_close`|
|Eviction (slow client)|Hub discards client → `force_close` → `read_pump` receive fails → its `finally` cleanup (idempotent)|
|Shutdown|`hub.drain()` gathers `force_close()` for every client → both pumps end|

The direction flips: disconnect starts at `read_pump`; eviction starts at the Hub. Cleanup is idempotent because `set.discard`, the `closed` flag and the guarded `close()` tolerate repeats.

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
> > 1. Both paths call `discard`/`force_close`; idempotency makes the race harmless.
> > 2. Disconnect starts in `read_pump`; eviction starts in `Hub._run`.
> > 3. `set.discard` on an already-removed client is a no-op; `closed` guards the close.
> > 4. Closing the WebSocket with 1008 makes `receive()` raise or report disconnect.

## 10 - Rooms create and release

Both are commands handled by the single owner task, so Go's double-checked locking and compare-before-delete have no Python equivalent.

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

- `setdefault` gives lazy creation: no room exists for a group until someone connects.
- Delete-on-empty keeps memory proportional to active groups.
- No stale-release race: a late `unregister` is just another command applied in order to the current set. `discard` is idempotent.

Every gap in the Go design has a simpler Python counterpart:

|Go gap / safety net|Python equivalent|
|---|---|
|Between `RUnlock` and `Lock` → double check|No second lookup; owner task only|
|Between lookup and `release` → pointer + `isEmpty()`|`unregister` is one atomic command; `if not room`|
|Between `roomFor` and `register` → `done` + retry|`setdefault` + `add`, cannot fail|

> [!question]- Check yourself
> 
> 1. Why does Python need no double-checked locking for rooms?
>     
> 2. What does the pointer comparison in Go's `release` protect, and why is it unnecessary here?
>     
> 3. Why also delete the room when it is empty?
>     
> 4. What replaces Go's "register returned false, retry" logic?
>     
> 
> > [!success]- Answers
> > 
> > 1. One owner task processes commands serially; there is no gap between lookup and create.
> > 2. It prevents a stale release deleting a fresh room; Python has no separate `release` call and no second owner.
> > 3. Memory stays proportional to groups with live local clients.
> > 4. Nothing — `register` always succeeds under the single-owner model.

---

# Part 2 - Interview Q&A

Each answer is a model answer you can say in about 30 seconds, with the keywords to hit.

## Q5 - The four room commands

**What are the four hub commands and what does each do?**

`register` adds a client to `rooms[group_id]` (lazy create via `setdefault`), `unregister` removes it and deletes an empty room, `broadcast` does `put_nowait` into every client's 64-slot queue and evicts slow clients, and `snapshot` returns a copy of the room set (used in tests). There is no `done` channel in Python — shutdown cancels the owner tasks and calls `force_close()` on every client.

**Keywords:** register / unregister / broadcast / snapshot; no `done` channel in the port.

## Q6 - Slow client

**What happens to a slow client?**

The owner task fans out with `client.send.put_nowait(payload)`. If the 64-slot queue is full, `asyncio.QueueFull` fires: the client is discarded, `force_close()` closes the socket with code 1008, the write task ends, and the read task sees the disconnect and cleans up. One stalled reader never blocks the group. It is availability over completeness, and the evicted client has to reconnect.

**Keywords:** `put_nowait`, `QueueFull`, evict, `force_close`, availability over completeness. _(The Hub does the send, not the handler.)_

## Q7 - Pointer comparison in release

**Why doesn't Python need Go's pointer comparison when releasing a room?**

Because there is only one owner task. Go needed compare-before-delete so a stale release couldn't delete a newer room. In Python `unregister` is a command processed in order by `_run`, so a late call is applied to the current set. `set.discard` is idempotent, and there is no `roomFor`/`release` gap to protect.

**Keywords:** single owner, ordered commands, `set.discard`, no stale release.

## Q8 - Buffer sizes 256 and 64

**What do the buffer sizes 256 and 64 mean?**

`BROADCAST_QUEUE_DEPTH = 256` is the Hub command queue: `dispatch` drops a frame with a warning when it is full, so one busy path can't stall other groups. `SEND_BUFFER = 64` is each client's outbound queue: when it fills, that client is evicted. One is a server-level drop policy, the other a client-level eviction policy.

**Keywords:** per Hub vs per client, drop vs evict, burst absorption.

## Q9 - What force_close does

**What does `force_close()` do?**

It sets `client.closed = True` and awaits `websocket.close(code=1008)`, swallowing normal disconnect errors. Eviction, drain and handler cleanup all call it. The flag stops `write_pump` on its next loop and the close frame makes `read_pump`'s `receive()` fail, so both tasks end. Because the flag is checked first, repeated calls are harmless.

**Keywords:** close code 1008, `closed` flag, guarded closer, both pumps end. _(The close is caused by eviction/shutdown, not by a "channel close".)_

---

_Previous: [[Projects/Distributed chat project (Python)/Hub system/06a - Hub Foundations and Message Flow]] · Next: [[Projects/Distributed chat project (Python)/Hub system/06c - Hub Presence Ops and Reference]] (§11-13 + Q10-Q12 + Part 3)._
