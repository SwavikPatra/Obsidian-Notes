# 03 — Message Delivery

**Purpose:** the end-to-end path of one chat message — from the composer to every client on every worker, with Postgres as the durable record and Redis as the live transport.

*Code pointer (reference only): `app/ws/client.py`, `app/ws/handler.py`, `app/bus.py`, `app/message/repo.py`.*

## Where it fits

```
Alice's browser ── LB :8080 ──> server :8001                Redis             server :8002 / :8003
      │  WS frame                     │                          │                        │
      ├──────────────────────────────>│ validate                 │                        │
      │                               │ INSERT messages ────> DB │                        │
      │                               │ PUBLISH group:G ────────>│                        │
      │                               │                          ├── PSubscribe ─────────>│
      │                               │<─────── own echo ─────────┤                        │
      │<──────────── echo (reconciles)┤                          │        broadcast ──────>│ Bob's browser
```

## Flow

### A. Connection setup (precondition)

1. `GET /ws/groups/:id?token=<jwt>` — `parse_token` validates the JWT (close `4401` on failure), the group path segment is parsed with `uuid.UUID(...)` (close `4400`), and `GroupRepo.member_info(group_id, user_id)` confirms membership and fetches the username (close `4403` for a non-member). All checks happen **before** `websocket.accept()`.
2. The connection is accepted. A `Client` is constructed with a fresh `conn_id = str(uuid.uuid4())` for presence tracking, a 64-slot `asyncio.Queue` for outbound frames, and the verified `user_id`/`username`.
3. `await hub.register(group_id, client)` adds it to the room (lazily created). `await client.join_presence()` ZADDs presence and enqueues the direct roster frame; `client.send_server_id()` enqueues the `server` frame. A `write_pump` task starts, and the handler awaits `read_pump` until the socket closes.

### B. Client → server

4. The browser sends `{"type":"message","content":"...","client_msg_id":"<uuid>"}`.
5. `read_pump` is the only reader. It calls `websocket.receive()`, checks for `websocket.disconnect`, and reads `text` or `bytes`. Either representation larger than 4096 bytes is rejected; bytes are decoded with `errors="replace"`.
6. **Validation:**

| Check | Rule | On failure |
|---|---|---|
| JSON parse | must decode into a `dict` | `{"type":"error","error":"malformed message"}` |
| `type == "typing"` | handled by the typing relay (flow 04) | — |
| `type != "message"` | silently ignored (future frame types won't break it) | — |
| `content` | must be a string, `.strip()`, non-empty | error frame `empty message` |
| length | ≤ 4000 characters after strip (frame limit 4096 bytes) | error frame `message too long` |
| `client_msg_id` | must be a string; otherwise `""` | no error (optional field) |

Errors go **only to the sending socket**, via `client.send_error()` → `enqueue()` → the write pump, never to the group. If that client's queue is full, the error frame is dropped.

### C. Persist before publish

7. `MessageRepo.save(group_id, sender_id, content)` generates the id in the app (`uuid.uuid4()`), then runs:
   `INSERT INTO messages (id, group_id, sender_id, content) VALUES ($1,$2,$3,$4) RETURNING id, group_id, sender_id, content, created_at`.
   `sender_id` comes from the verified JWT context, not the client payload.
8. There is no local `try/except` around the save in `read_pump`: a DB failure propagates out of the read task and ends that connection — nothing is broadcast. **Postgres acknowledgement happens before any fan-out.** (The REST `POST /api/message/:id` path applies the same validation and membership gate, but publishes nothing.)

### D. Encode and publish

9. `Client.encode_message(saved, client_msg_id)` builds the broadcast frame:

| Field | Source | Notes |
|---|---|---|
| `type` | literal `"message"` | Old clients also accept a frame with `content` and no `type` |
| `id`, `group_id`, `sender_id`, `content`, `created_at` | saved row (`model_dump(mode="json")`) | `created_at` is the DB clock, not the client's |
| `sender_name` | username from the pre-accept query | Optional; omitted when empty |
| `client_msg_id` | echoed from inbound frame | Optional, but echoed when present |

10. `await bus.publish(group_id, payload)` sends to Redis channel `group:<group_id>` with a 3s `OP_TIMEOUT`. `redis.asyncio` errors (`RedisError`, `TimeoutError`, `OSError`) are logged via `log.warning`, not returned — the message is already durable, so a Redis outage degrades *live delivery*, not the send itself.

Reference-only wire shapes:

```json
{ "type": "message", "content": "hello", "client_msg_id": "uuid-v4" }
{ "type": "message", "id": "uuid", "group_id": "uuid", "sender_id": "uuid",
  "sender_name": "alice", "content": "hello", "created_at": "2026-09-27T10:42:03Z",
  "client_msg_id": "uuid-v4" }
```

### E. Fan-out and local delivery

11. Every worker has one `Bus._run` task that does `psubscribe("group:*")`. On each `pmessage` it strips the `group:` prefix with `channel.removeprefix(...)`, passes raw `message["data"]` bytes to the callback, and awaits it if it is awaitable (`inspect.isawaitable`). The callback wired in the lifespan is `hub.dispatch`.
12. The subscriber auto-retries every 3s (`RETRY_DELAY`) if it ends. `redis.asyncio` also handles lower-level reconnects.
13. `Hub.dispatch` drops the frame with a warning if the command queue has reached `BROADCAST_QUEUE_DEPTH` (256); otherwise it calls `hub.broadcast`. The single `Hub._run` task processes commands from its `asyncio.Queue` one at a time.
14. `broadcast` looks up `rooms[group_id]` and calls `client.send.put_nowait(payload)` for each member. A client whose 64-slot buffer is full is evicted from the room and `force_close()`d (WebSocket close code 1008) rather than blocking the rest of the group. A group with no local clients is a no-op.
15. `write_pump` is the only coroutine that writes the socket. It awaits `send.get()` with a 54s timeout (`PING_PERIOD`), writes text frames with a 10s timeout (`WRITE_WAIT`), and on timeout refreshes presence (`ZADD`) and sends `{"type":"ping"}`.

### F. The echo

16. The sender's own socket receives the frame through the exact same Redis path. The client matches `client_msg_id` and replaces the optimistic pending bubble with the authoritative message (flow 05). This is why no local shortcut is used.

## Key points

- **One delivery pipeline.** The writing worker does not broadcast locally; it is subscribed like everyone else. Exactly one copy per client, no dedup logic on the server.
- **Durability first.** A message is never announced unless Postgres accepted it.
- **Fire-and-forget transport.** Redis pub/sub has no replay and no acknowledgements; missed frames are recovered from history on reconnect.
- **Cross-worker by construction.** One publish reaches all 3 workers; group isolation comes from the channel name.
- **Backpressure is explicit.** Slow clients are evicted; the group keeps flowing.
- **`POST /api/message/:id` is a fallback** for non-WS clients: it applies the same validation/membership gate and saves to Postgres, but publishes nothing, so no one sees it live.

## Constants

| Constant | Value | Purpose |
|---|---|---|
| `MAX_MESSAGE_SIZE` | 4096 bytes | Socket read limit (text and binary) |
| `MAX_CONTENT_LENGTH` | 4000 characters | Application-level content limit |
| `SEND_BUFFER` | 64 | Per-client queue |
| `BROADCAST_QUEUE_DEPTH` | 256 | Hub command queue depth |
| `WRITE_WAIT` | 10s | `asyncio.wait_for` on `send_text` |
| `PONG_WAIT` | 60s | Constant used to derive the ping period |
| `PING_PERIOD` | 54s | `PONG_WAIT * 9 // 10` |
| `OP_TIMEOUT` | 3s | Redis publish / presence / ping timeout |
| `RETRY_DELAY` | 3s | Redis resubscribe delay |

## Worked example — Alice on worker 1, Bob on worker 3

- Both are members of group G and connected to different servers via the load balancer's round-robin on `:8080`.
- Alice sends "hello" with `client_msg_id=abc`. Worker 1 validates, INSERTs a row with server-generated UUID, publishes to `group:G`.
- Worker 1's subscriber receives its own publish → Hub #1 → Alice's socket. Alice's UI replaces `pending-abc` with the confirmed message.
- Worker 3's subscriber receives the same publish → Hub #3 → room G → Bob's socket. Bob sees "alice: hello".
- Worker 2's subscriber also receives it but has no local clients in G, so the broadcast is a no-op.

## Topics explained

**Pub/sub vs a message queue.** A queue persists messages until a consumer acknowledges them; Redis pub/sub drops a frame if nobody is subscribed at that moment. That is acceptable here because Postgres is the canonical record and history backfill is the recovery path. The trade buys very low latency and trivial fan-out in exchange for "at-most-once live delivery".

**Why persist before publish?** If you published first and the INSERT failed, other users would see a message that never existed — a correctness bug that is hard to undo. If you persist first and Redis is down, users simply don't see it live but can load it later — a temporary availability issue with no data corruption. Choose the failure mode that is recoverable.

**Single pipeline vs local shortcut.** A tempting optimization is to broadcast locally *and* publish to Redis. Then the sender's own clients would get two copies, requiring dedup IDs and suppression logic. Routing everything through Redis costs one extra round-trip but makes every client's experience identical and the code much simpler.

**Read/write pump pattern.** `FastAPI`/Starlette WebSockets allow one reader and one writer task per connection. `read_pump` and `write_pump` own those roles; every other component communicates with the writer through a buffered `asyncio.Queue`. This mirrors the Go gorilla/websocket pattern but with asyncio tasks instead of goroutines.

**What "at-most-once" means for the UI.** A frame may be lost if Redis or the socket is down, but the message row is safe. The client's reconnect backfill (flow 05) turns at-most-once *live* delivery into effectively-once *visible* delivery.

**Extensible frame types.** Unknown inbound types are ignored; unknown outbound types are ignored by the M1 client. That is why presence/typing/server/ping/error frames could be added without breaking older clients.

## Failure modes

| Situation | Behavior |
|---|---|
| Malformed JSON / empty / too-long content | Error frame to sender; no INSERT, no publish |
| Postgres down | Save raises inside `read_pump`; connection ends; nothing broadcast |
| Redis down at send time | Message saved; no live delivery; `log.warning` only |
| Redis connection drops later | Subscriber retries every 3s; in-between frames missed, recovered by backfill |
| Slow client | Evicted from room when its 64-slot buffer fills; `force_close` code 1008 |
| Worker killed after INSERT but before publish | Message in DB; clients backfill on reconnect |
| Worker killed after publish | Other workers may have delivered it; sender backfills to be sure |
| Non-member on WS | Closed with 4403 before `accept()` |

## Summary

A validated WS frame is saved to `messages` first, encoded with server-assigned `id`/`created_at` and an echoed `client_msg_id`, then published to `group:<id>`. Every worker's Redis subscriber forwards the raw bytes to its Hub, which pushes them into each client's 64-slot send queue; a single write pump writes them to the socket. The sender's echo uses the same path, so there is one pipeline and no server-side dedup. Postgres guarantees durability; Redis provides low-latency fan-out; history backfill covers the at-most-once gap.

## Possible interview questions

1. Walk a message from browser to browser. *Cue: WS → validate → INSERT → PUBLISH → all subscribers → Hubs → write pumps.*
2. Why save to Postgres before publishing? *Cue: never broadcast a message that failed to persist.*
3. Does the sending worker broadcast locally? *Cue: no — its own echo comes back through Redis.*
4. What happens if Redis is down when you send? *Cue: message still saved; live delivery degrades; backfill recovers.*
5. How are groups isolated? *Cue: `group:<id>` channel per group and a room per group.*
6. Why can't two coroutines write to one socket? *Cue: one writer task allowed; use an `asyncio.Queue`.*
7. What is `client_msg_id` and why echo it? *Cue: client-generated correlation ID for optimistic reconciliation.*
8. Which fields are server-assigned? *Cue: `id`, `created_at`, `sender_name`; `sender_id` from JWT.*
9. How are bad frames handled? *Cue: error frame to sender only; no DB write.*
10. What is the delivery guarantee? *Cue: at-most-once live; effectively-once via backfill.*
11. Why is the payload published as raw bytes (no decode in subscriber)? *Cue: one encode, no extra work per worker.*
12. Difference between WS send and `POST /api/message/:id`? *Cue: REST saves but never publishes.*
