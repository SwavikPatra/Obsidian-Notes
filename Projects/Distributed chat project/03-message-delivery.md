# 03 — Message Delivery

**Purpose:** the end-to-end path of one chat message — from the composer to every client on every server, with Postgres as the durable record and Redis as the live transport.

*Code pointer (reference only): `internal/ws/client.go`, `internal/bus/bus.go`.*

## Where it fits

```
Alice's browser                     Server :8001                 Redis              Server :8002 / :8003
     │  WS frame                         │                          │                        │
     ├──────────────────────────────────>│ validate                 │                        │
     │                                   │ INSERT messages ────> DB │                        │
     │                                   │ PUBLISH group:G ────────>│                        │
     │                                   │                          ├── PSubscribe ─────────>│
     │                                   │<─────── own echo ─────────┤                        │
     │<──────────── echo (reconciles) ───┤                          │        broadcast ──────>│ Bob's browser
```

## Flow

### A. Connection setup (precondition)

1. `GET /ws/groups/:id?token=<jwt>` — query-token middleware validates the JWT; the group path segment is parsed as a UUID; a joined `memberships`/`users` query confirms membership and fetches the username. A non-member is rejected with `403` **before** the upgrade.
2. The HTTP connection is upgraded to WebSocket. A random `connID` is minted for presence tracking.
3. The handler gets or lazily creates the room for this group (flow 06), registers the client (with one retry if the room was torn down mid-race), and starts two goroutines: `writePump` and `readPump`. The handler itself blocks in `readPump` until the socket closes.

### B. Client → server

4. The browser sends `{"type":"message","content":"...","client_msg_id":"<uuid>"}`.
5. `readPump` owns all reads on the socket. It sets a read limit of 4096 bytes and a 60s read deadline, reset by each pong.
6. **Validation:**

| Check | Rule | On failure |
|---|---|---|
| JSON parse | must decode into `{type, content, client_msg_id}` | `{"type":"error","error":"malformed message"}` |
| `type == "typing"` | handled by the typing relay (flow 04) | — |
| `type != "message"` | silently ignored (future frame types won't break it) | — |
| content | `TrimSpace`, must be non-empty | error frame `empty message` |
| length | ≤ 4000 Unicode runes (frame limit 4096 bytes) | error frame `message too long` |

Errors go **only to the sending socket**, never to the group.

### C. Persist before publish

7. `message.Save(groupID, senderID, content)` inserts with an app-generated UUID:
   `INSERT INTO messages (id, group_id, sender_id, content) VALUES ($1,$2,$3,$4) RETURNING id, group_id, sender_id, content, created_at`.
   `sender_id` comes from the verified JWT context, not the client payload.
8. If the INSERT fails, the server sends `could not save message` to that socket and continues — nothing is broadcast. **Postgres acknowledgement happens before any fan-out.**

### D. Encode and publish

9. Build the broadcast frame:

| Field | Source | Notes |
|---|---|---|
| `type` | literal `"message"` | Old clients also accept a frame with `content` and no `type` |
| `id` | `RETURNING` from Postgres | Server-assigned; primary dedup key on reconnect |
| `group_id`, `sender_id`, `content`, `created_at` | saved row | `created_at` is the DB clock, not the client's |
| `sender_name` | username from the pre-upgrade query | Optional |
| `client_msg_id` | echoed from inbound frame | Optional, but echoed when present |

10. `Publish(groupID, payload)` sends to Redis channel `group:<groupID>` with a 3s timeout. Errors are logged, not returned — the message is already durable, so a Redis outage degrades *live delivery*, not the send itself.

Reference-only wire shapes:

```json
{ "type": "message", "content": "hello", "client_msg_id": "uuid-v4" }
{ "type": "message", "id": "uuid", "group_id": "uuid", "sender_id": "uuid",
  "sender_name": "alice", "content": "hello", "created_at": "2026-09-27T10:42:03Z",
  "client_msg_id": "uuid-v4" }
```

### E. Fan-out and local delivery

11. Every server holds a `PSUBSCRIBE group:*` loop. On each frame it strips the `group:` prefix, decodes nothing, and calls `Hub.Broadcast(groupID, payload)` with the raw bytes.
12. The subscriber auto-retries every 3s if the channel closes; `go-redis` handles lower-level reconnects internally.
13. `Hub.Broadcast` looks up the room under a read lock and pushes the payload into that room's buffered broadcast channel (depth 256). If no local client is in that group, it returns false — the normal case for messages about groups this server doesn't serve.
14. The room's single goroutine pushes the **same byte slice** into each client's `send` channel (capacity 64). A client whose buffer is full is evicted (flow 06) rather than blocking the rest of the group.
15. `writePump` is the only goroutine allowed to write the socket. It sets a 10s write deadline, writes the text frame, and on a closed `send` channel writes a clean WebSocket close frame. Every 54s it also refreshes presence (`ZADD`) and sends a ping (flow 04).

### F. The echo

16. The sender's own socket receives the frame through the exact same Redis path. The client matches `client_msg_id` and replaces the optimistic pending bubble with the authoritative message (flow 05). This is why no local shortcut is used.

## Key points

- **One delivery pipeline.** The writing server does not broadcast locally; it is subscribed like everyone else. Exactly one copy per client, no dedup logic on the server.
- **Durability first.** A message is never announced unless Postgres accepted it.
- **Fire-and-forget transport.** Redis pub/sub has no replay and no acknowledgements; missed frames are recovered from history on reconnect.
- **Cross-server by construction.** One publish reaches all 3 servers; group isolation comes from the channel name.
- **Backpressure is explicit.** Slow clients are evicted; the group keeps flowing.
- **`POST /api/message/:id` is a fallback** for non-WS clients: it applies the same validation/membership gate and saves to Postgres, but publishes nothing, so no one sees it live.

## Constants

| Constant | Value | Purpose |
|---|---|---|
| `maxMessageSize` | 4096 bytes | Socket read limit |
| `maxContentLength` | 4000 runes | Application-level content limit |
| `sendBuffer` | 64 | Per-client queue |
| `broadcastQueueDepth` | 256 | Per-room queue |
| `writeWait` | 10s | Write deadline |
| `pongWait` | 60s | Read deadline |
| `pingPeriod` | 54s | `pongWait * 9/10` |
| Publish timeout | 3s | Redis `PUBLISH` |

## Worked example — Alice on server 1, Bob on server 3

- Both are members of group G and connected to different backends via the LB.
- Alice sends "hello" with `client_msg_id=abc`. Server 1 validates, INSERTs row `id=42`, publishes to `group:G`.
- Server 1's subscriber receives its own publish → Hub #1 → Alice's socket. Alice's UI replaces `pending-abc` with row 42.
- Server 3's subscriber receives the same publish → Hub #3 → room G → Bob's socket. Bob sees "alice: hello".
- Server 2's subscriber also receives it but has no local clients in G, so `Broadcast` returns false and it does nothing.

## Topics explained

**Pub/sub vs a message queue.** A queue persists messages until a consumer acknowledges them; Redis pub/sub drops a frame if nobody is subscribed at that moment. That is acceptable here because Postgres is the canonical record and history backfill is the recovery path. The trade buys very low latency and trivial fan-out in exchange for "at-most-once live delivery".

**Why persist before publish?** If you published first and the INSERT failed, other users would see a message that never existed — a correctness bug that is hard to undo. If you persist first and Redis is down, users simply don't see it live but can load it later — a temporary availability issue with no data corruption. Choose the failure mode that is recoverable.

**Single pipeline vs local shortcut.** A tempting optimization is to broadcast locally *and* publish to Redis. Then the sender's own clients would get two copies, requiring dedup IDs and suppression logic. Routing everything through Redis costs one extra round-trip but makes every client's experience identical and the code much simpler.

**Read/write pump pattern.** `gorilla/websocket` permits exactly one concurrent reader and one concurrent writer per connection. Two dedicated goroutines own those roles; every other component communicates with the writer through a buffered channel. The read deadline is refreshed by a pong handler rather than by a timer.

**What "at-most-once" means for the UI.** A frame may be lost if Redis or the socket is down, but the message row is safe. The client's reconnect backfill (flow 05) turns at-most-once *live* delivery into effectively-once *visible* delivery.

**Extensible frame types.** Unknown inbound types are ignored; unknown outbound types are ignored by the M1 client. That is why presence/typing/server/error frames could be added without breaking older clients.

## Failure modes

| Situation | Behavior |
|---|---|
| Malformed JSON / empty / too-long content | Error frame to sender; no INSERT, no publish |
| Postgres down | `could not save message`; nothing broadcast |
| Redis down at send time | Message saved; no live delivery; publish error logged |
| Redis connection drops later | Subscriber retries every 3s; in-between frames missed, recovered by backfill |
| Slow client | Evicted from room when its 64-slot buffer fills |
| Server killed after INSERT but before publish | Message in DB; clients backfill on reconnect |
| Server killed after publish | Other servers may have delivered it; sender backfills to be sure |
| Non-member on WS | Rejected with 403 before upgrade |

## Summary

A validated WS frame is saved to `messages` first, encoded with server-assigned `id`/`created_at` and an echoed `client_msg_id`, then published to `group:<id>`. Every server's Redis subscriber forwards the raw payload to its Hub, which pushes it into the group room's queue and out to each client's send buffer; a single write pump writes it to the socket. The sender's echo uses the same path, so there is one pipeline and no server-side dedup. Postgres guarantees durability; Redis provides low-latency fan-out; history backfill covers the at-most-once gap.

## Possible interview questions

1. Walk a message from browser to browser. *Cue: WS → validate → INSERT → PUBLISH → all subscribers → Hubs → write pumps.*
2. Why save to Postgres before publishing? *Cue: never broadcast a message that failed to persist.*
3. Does the sending server broadcast locally? *Cue: no — its own echo comes back through Redis.*
4. What happens if Redis is down when you send? *Cue: message still saved; live delivery degrades; backfill recovers.*
5. How are groups isolated? *Cue: `group:<id>` channel per group and a room per group.*
6. Why can't two goroutines write to one socket? *Cue: one concurrent writer allowed; use a `send` channel.*
7. What is `client_msg_id` and why echo it? *Cue: client-generated correlation ID for optimistic reconciliation.*
8. Which fields are server-assigned? *Cue: `id`, `created_at`, `sender_name`; `sender_id` from JWT.*
9. How are bad frames handled? *Cue: error frame to sender only; no DB write.*
10. What is the delivery guarantee? *Cue: at-most-once live; effectively-once via backfill.*
11. Why is the payload published as raw bytes (no decode in subscriber)? *Cue: one marshal, no extra work per server.*
12. Difference between WS send and `POST /api/message/:id`? *Cue: REST saves but never publishes.*
