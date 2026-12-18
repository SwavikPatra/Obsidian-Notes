# TripSquad Chat System: Interview Revision Notes

Group chat over WebSocket (Go + Gin + gorilla/websocket + PostgreSQL) with a React Native (Expo) client.

---

## 0. The 30-second pitch

> "TripSquad has a group chat where each trip group is a room. The client opens a WebSocket to `/ws/groups/:id` with its JWT. The Go backend validates the token, upgrades the connection, and registers it with an in-memory **Hub** keyed by group ID. Each connection runs two goroutines, a **ReadPump** and a **WritePump**. When a message arrives, I persist it to Postgres and then the Hub fans it out to every client in that group. History is loaded over a REST endpoint. It is text-only by design. I know its weaknesses: no membership check, a re-fetch race, and no reconnect on the client. I have a ranked fix plan for each."

**Scope facts to remember:** 2 endpoints, 1 table, text-only. No edit, delete, reactions, receipts, presence or attachments.

**Recently fixed (hub safety):**

- The slow-client kick path used to deadlock the hub loop and could panic by sending on a closed channel.
- Both hubs (chat and location) now use a `Done` channel for shutdown, non-blocking `trySend`, and inline removal of slow clients.
- See §4.5 and §4.5.1.

**Stale bits in this note (kept as-is, don't quote as current):**

- The JWT sections (§2 table, §4.1 step 3, §21, §26) describe the old `jti` revocation design.
- The project now uses 15-minute access JWTs plus rotating refresh tokens.
- Token storage goes through `token-storage.ts` rather than a bare `@tripsquad_token` AsyncStorage key.
- The chat mechanics below are unaffected.

---

## 1. Big picture and flow

```text
REST (history)                         WebSocket (live)

Client --GET /api/groups/:id/messages--> Gin --> GetHistory --> Repo --> Postgres

Client --ws://host/ws/groups/:id?token=JWT--> ServeWS

ServeWS: validate JWT -> upgrade HTTP->WS -> Client{Send chan 256, Done chan}
         -> Hub.Register <- client -> go WritePump(), go ReadPump()
```

### Send flow (most important to explain)

```text
User A types "hello"
 -> ws.send({"content":"hello"})
 -> ReadPump(A) reads frame, json.Unmarshal
 -> repo.Create()                  (INSERT ... RETURNING id, created_at)
 -> repo.GetByGroupID(limit 1)     (re-fetch to get author_name via JOIN)
 -> Hub.Broadcast <- message
 -> Hub.Run(): marshal once, for each client in group: client.trySend(bytes)
 -> WritePump(each client) writes to its socket (including A, the sender)
 -> React: onmessage -> append to list
```

**Key point:** the sender's own bubble only appears when the server echoes it back. There is no optimistic UI.

### Typing flow

- Client sends `{"type":"typing","user_name":"Alice"}`, throttled to once per 2s.
- ReadPump forwards it to everyone in the group **except the sender**, without persisting it.
- The receiver shows "Alice is typing..." and clears it after 3s.

### Disconnect flow

```text
Read error or timeout
 -> defer in ReadPump
 -> Hub.Unregister <- client
 -> Hub removes the client from its group
 -> close(client.Done) and Conn.Close()
 -> WritePump's select sees Done and exits
```

`client.Send` is **never closed**.

---

## 2. Stack and where each piece is used

|Tech|Where|Why|
|---|---|---|
|**Go**|whole backend|goroutines and channels fit connection-per-goroutine servers|
|**Gin**|routing, middleware (CORS, logger, recovery, auth, activity)|fast HTTP framework|
|**gorilla/websocket**|`Upgrader`, `Conn`, pumps|de facto Go WebSocket library|
|**PostgreSQL** (`database/sql`)|`messages` table, history, last-message preview|persistence|
|**JWT (HS256)**|`ServeWS` validates `?token=`, REST uses Bearer header|stateless auth, with a `jti` revocation list for logout _(see "Stale bits" above)_|
|**`sync.RWMutex`**|protects the Hub's client map|many readers (broadcast/typing), few writers (join/leave)|
|**Channels**|`Register`, `Unregister`, `Broadcast`, per-client `Send` (256 buffer), per-client `Done` (shutdown signal)|goroutine communication; `Done` replaces closing `Send`|
|**React Native + Expo**|mobile client|cross-platform|
|**expo-router**|navigation to `/chats`, `/groups/[id]/chat`|file-based routing|
|**Native `WebSocket`**|`chat.tsx`|browser/RN built-in, no library|
|**AsyncStorage**|stores `@tripsquad_token`|JWT persistence|
|**FlatList**|message list|virtualised list, `scrollToEnd`|
|**emoji-datasource**|emoji picker|emoji grid|

### Layers (backend)

```text
main.go (wiring, inline routes)
  -> chat_handler.go       ServeWS, GetHistory
  -> chat_service.go       Hub, Client, ReadPump, WritePump (ChatService itself has no methods)
  -> message_repository.go Create, GetByGroupID
  -> Postgres messages
```

---

## 3. Database and API

### Table `messages`

```sql
CREATE TABLE messages (
    id         UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    group_id   UUID NOT NULL REFERENCES groups(id) ON DELETE CASCADE,
    user_id    UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    content    TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_messages_group_id ON messages(group_id);
CREATE INDEX idx_messages_created_at ON messages(created_at);
```

- **ON DELETE CASCADE:** deleting a group or user deletes their messages.
- **Better index:** composite `(group_id, created_at DESC)`. A query filtering on `group_id` and sorting by `created_at` can then be served by one index scan with no sort step.
- `author_name` is **not a column**. It is filled by `JOIN users` with `COALESCE(username, name, email)`.

### Endpoints

|Endpoint|Auth|Purpose|
|---|---|---|
|`GET /ws/groups/:groupId?token=JWT`|public route, token validated inside the handler|live chat|
|`GET /api/groups/:groupId/messages?limit=50&offset=0`|Bearer JWT via middleware|history, newest first|

There is **no REST send**. Sending is WebSocket-only.

### Wire format

```json
// client -> server (message)
{ "content": "hello" }

// client -> server (typing)
{ "type": "typing", "user_name": "Alice" }

// server -> client (message)
{ "id": "uuid", "group_id": "uuid", "user_id": "uuid", "content": "hello",
  "created_at": "...", "author_name": "alice" }

// server -> client (typing)
{ "type": "typing", "user_id": "uuid", "user_name": "Alice" }
```

- The server takes `user_id` from the authenticated connection, never from the payload, so identity cannot be spoofed.
- `user_name` in typing events **is** client-supplied.

---

## 4. Backend deep dive (with concepts)

### 4.1 ServeWS: the handshake

1. Parse `groupId` (400 if invalid).
2. Read `?token=` (401 if missing).
3. `ValidateToken`: signature, expiry, and `jti` revocation (so a logged-out token cannot open a socket).
4. `upgrader.Upgrade()` turns HTTP into WebSocket.
5. Create the client with `services.NewClient(hub, userID, groupID, conn)`. The constructor allocates `Send: make(chan []byte, 256)` and `Done: make(chan struct{})`.
6. `Hub.Register <- client`, then `go WritePump()`, `go ReadPump()`.

**Concept: HTTP to WebSocket upgrade.**

- The client sends a normal HTTP GET with `Upgrade: websocket` and `Sec-WebSocket-Key`.
- The server replies `101 Switching Protocols` and the same TCP connection becomes a full-duplex, persistent channel.
- After that there are no HTTP headers per message, which makes it cheaper than polling and allows server push.

**Concept: why the token is in the query string.**

- Browsers' `WebSocket` API cannot set custom headers like `Authorization`.
- Alternatives: cookies, a `Sec-WebSocket-Protocol` subprotocol trick, or a short-lived one-time ticket obtained via REST.
- The query string is simplest but leaks into logs, proxies and history.

**Concept: `CheckOrigin`.** The upgrader checks the `Origin` header to prevent cross-site WebSocket hijacking. Mine returns `true` (dev only). In production, use an allowlist.

### 4.2 The Hub: rooms and fan-out

```go
type Hub struct {
    Clients    map[uuid.UUID]map[*Client]bool // groupID -> set of clients
    Broadcast  chan *models.Message
    Register   chan *Client
    Unregister chan *Client
    mu         sync.RWMutex
}
```

- **Room = group ID.** The map key is the group, the inner map is a **set** (`map[*Client]bool`).
- `Hub.Run()` is one goroutine running a `select` loop over Register, Unregister and Broadcast. Because one goroutine owns the mutations, state changes are serialized.
- On Broadcast it marshals the JSON **once**, then pushes the bytes to each client's `Send` channel with a non-blocking `trySend`.

```go
type Client struct {
    Conn *websocket.Conn
    Send chan []byte   // buffered 256, never closed
    Done chan struct{} // closed once by the hub to signal shutdown
    // ... IDs and Hub pointer
}
```

**Concept: Hub pattern.** A central coordinator holds all connections. Producers (ReadPumps) send to channels, the hub goroutine does the fan-out. This is the standard gorilla chat example.

**Concept: why a mutex plus channels?** The hub loop mutates the map, but ReadPump also reads the map directly for typing events. So `RWMutex` protects the map: many concurrent readers, exclusive writers.

### 4.3 Why two pumps per connection

**gorilla/websocket allows only one concurrent reader and one concurrent writer per connection.** So:

- **ReadPump** is the only goroutine that reads.
- **WritePump** is the only goroutine that writes. Everyone else writes to `client.Send` (a channel), and WritePump drains it. That makes the single-writer rule structural, not something to remember.
- **WritePump also watches `Done`.** When the hub removes a client it closes `Done` and the socket, so WritePump exits through that case instead of relying on a closed `Send`.

### 4.4 Heartbeat, deadlines and limits

|Setting|Value|Purpose|
|---|---|---|
|Ping interval (WritePump ticker)|**54 s**|detect dead peers|
|Read deadline|**60 s**, reset on every pong|no pong within 60s means the connection is dead|
|Write deadline|**10 s**|a stuck client cannot block the writer forever|
|Read limit|**4096 bytes**|oversized frame closes the connection (code 1009)|
|`Send` buffer|**256** messages|absorbs bursts|

**Concept: ping/pong.**

- Ping and pong are control frames defined by the WebSocket protocol. The browser/OS answers pong automatically.
- The ping interval is deliberately **less than** the read deadline (54 s vs 60 s), so a healthy client always refreshes the deadline in time.
- It also keeps NATs and load balancers from dropping idle connections.
- In plain terms: the server asks "are you still there?" before the timeout expires, and the client's automatic "yes" resets the timer.
- Without this, a phone that loses signal might leave a half-open socket that the server holds forever.

**Two kinds of ping in this codebase:**

- **Control frame ping:** the one in the table, sent by `WritePump`. It is automatic and tied to the read deadline.
- **Application-level JSON ping:** the location hub understands `{"type":"ping"}` from the client and answers with a JSON `pong`. Chat does not handle that JSON type (see §6, issue 8).
- Both exist for the same reason (liveness).

**Concept: half-open connections.** If a phone loses signal, TCP may never send FIN. Without deadlines the server would hold that goroutine forever. Deadlines plus pings are how you detect it.

### 4.5 Backpressure: slow consumers

```go
func (c *Client) trySend(msg []byte) bool {
    select {
    case c.Send <- msg:
        return true
    default:
        return false
    }
}

// inside Hub.Run(), on Broadcast:
if !client.trySend(msgBytes) {
    h.mu.Lock()
    h.removeClientLocked(client)
    h.mu.Unlock()
}
```

In plain words:

- `Send` is a shelf with 256 slots.
- `trySend` puts the message on the shelf and returns `true`. If the shelf is full, it takes the `default` path and returns `false` **without waiting**.
- That is the backpressure guarantee: one slow reader cannot stall the whole room.
- When it returns `false`, the hub calls `removeClientLocked`, which removes the client from the group, closes `Done` and the socket, and deletes the group key if it became empty.
- Calling it twice is harmless: it only acts if the client is still in the map, so a later `Unregister` is a no-op.

### 4.5.1 The hub self-deadlock (and the panic next to it)

**The problem.** The **location** hub's `broadcastToGroup` used to kick a slow client like this:

```go
default:
    h.Unregister <- client // blocking send on an UNBUFFERED channel
```

- `Hub.Run()` is one goroutine and the **only receiver** of `Unregister`.
- But `broadcastToGroup` is called _from that same loop_.
- An unbuffered channel is a hand-off, not a shelf: the sender must wait until a receiver is ready.
- The only receiver was busy inside the very function doing the send, so both waited forever and the entire hub froze.

**Easy version.** One person at a desk is the only one who can take notes out of a tray. While reading a broadcast letter, they try to drop a note into that same tray. The tray has no shelf, so someone must be standing there to take it. The only person who can take it is the one holding the note. They wait for themselves to become free, which never happens.

**The fix.**

- Never send to `Unregister` from inside the loop. Remove the slow client inline under the write lock.
- The `Unregister` channel stays for `ReadPump`'s `defer`, which runs in a **different goroutine**, so its send simply waits until the loop is free.
- No self-wait, no deadlock.

**The cousin bug in chat.**

- The chat hub called `close(client.Send)` from two places while other goroutines could still send to `Send`.
- That panics with `send on closed channel` (and a double close panics too).
- Fix: **never close `Send`.** Closing `Done` is the shutdown signal, and Go's garbage collector reclaims the still-open channel once nothing references it.
- Closing a channel is a signal to receivers, not how memory gets freed.

### 4.6 ReadPump logic (all inbound logic lives here)

1. `ReadMessage()`. On error, `break` (defer unregisters and closes).
2. `json.Unmarshal` into an anonymous struct `{type, content, user_name}`. A bad JSON frame is silently skipped.
3. If `type == "typing"`: forward to the others, not persisted.
4. Otherwise: `repo.Create()`. On failure, log only and **never tell the sender**.
5. Re-fetch the newest message to get `author_name`.
6. `Hub.Broadcast <- fullMessage`.

### 4.7 Repository

- `Create`: `INSERT ... RETURNING id, created_at`.
- `GetByGroupID`: JOIN users, `ORDER BY created_at DESC LIMIT $2 OFFSET $3`.
- The groups list uses a `LEFT JOIN LATERAL (... LIMIT 1)` to fetch each group's last message preview. **LATERAL** lets the subquery reference the outer row (`g.id`), like a per-row subquery.

### 4.8 What chat does NOT touch

- **Activity log:** sends bypass HTTP, and `/ws` is excluded in the activity middleware.
- **Notifications:** none for chat messages.
- **S3 and media:** completely separate, no attachments.
- **Location sharing:** a _separate_ hub and protocol (`/groups/:id/location/ws`). Same library, different code. It handles `ping` and uses a Bearer header; chat does neither. Both hubs now share the same shutdown pattern (`Done`, `trySend`, inline removal) even though their protocols differ.

---

## 5. Frontend deep dive

### `app/groups/[id]/chat.tsx`

1. Read the token from AsyncStorage (`@tripsquad_token`).
2. `Promise.all` loads group meta and `GET /api/groups/:id/messages?limit=50`. The server returns newest-first, so the client **reverses** to ascending order.
3. Open `new WebSocket(API_BASE_URL.replace('http','ws') + '/ws/groups/' + id + '?token=' + token)`.
4. `onmessage`: typing events set an indicator for 3s; otherwise append the message to state and `scrollToEnd`.
5. `onerror` and `onclose` are **empty**, so there is no reconnect.
6. Send: `ws.send(JSON.stringify({content}))`. No client ID, no pending state.
7. Cleanup on unmount: `ws.close()` and clear timers.

### Other pieces

- `chat-message.tsx`: bubble. Mine is right-aligned with a blue gradient (`expo-linear-gradient`), others get an avatar and a grey bubble.
- `chats.tsx`: list of groups with last message preview. The "unread" filter and "direct" tab are stubs.
- `services/websocket.ts`: a full `WebSocketClient` with exponential backoff (1, 2, 4, 8, 16s), max 5 attempts and a 30s app-level ping. **It is not used anywhere.** The chat screen uses a raw socket.

**Interview framing:** "I wrote a reconnecting client but never wired it in. Wiring it in, plus a REST backfill after reconnect, is on my fix list."

---

## 6. Known issues and how I would fix them

Ranked by priority:

|#|Problem|Fix|
|---|---|---|
|1|**No group-membership check** on WS or history. Any logged-in user can read and write any group's chat.|Call `CheckUserIsMember(userID, groupID)` in `ServeWS` before upgrading and in `GetHistory`. The repo already has this function used in 24 places.|
|2|**Re-fetch race.** After INSERT, I fetch the "newest" message. With two concurrent senders, A's fetch can return B's message, so A's message is saved but never broadcast and B's is sent twice.|Build the broadcast from the INSERT result. Either `INSERT ... RETURNING` plus a name lookup, or a CTE that inserts and joins users in one statement. Cache `author_name` on the Client at connect time.|
|3|**No client message IDs** (no idempotency), so duplicates on retry or reconnect overlap.|Client generates a UUID per message, sent with it. Server does `INSERT ... ON CONFLICT DO NOTHING`. Client dedupes by `id` and can show "pending" then "sent".|
|4|**Offset pagination**, and only the first 50 messages are ever loaded.|Cursor pagination: `WHERE group_id=$1 AND (created_at,id) < ($2,$3) ORDER BY created_at DESC, id DESC LIMIT n`. Add the composite index.|
|5|**Token in query string.**|Short-lived one-time WS ticket from an authenticated REST call, or subprotocol header.|
|6|**No client reconnect**, and a slow-consumer kick leaves the client dead.|Use `WebSocketClient`, then backfill missed messages with `GET ...?after=<last_id>`.|
|7|**Save failure is silent**; the sender never learns.|Send an `{type:"error"}` or ack frame.|
|8|A client `{"type":"ping"}` would be stored as an **empty message**.|Handle `ping` in ReadPump; reject empty or oversized `content`.|
|9|No rate limit. Each message costs 1 INSERT + 1 SELECT.|Per-connection token bucket, drop the re-fetch (fix 2).|
|10|Typing `user_name` is spoofable; `CheckOrigin` allows all.|Use the server-known name; origin allowlist.|
|11|Open sockets are never revoked after logout.|Hub method to disconnect by user on logout, or short token TTL.|

---

## 7. Scaling story

**Current limit:** the Hub is **in-memory in one process**. With two server instances, a user on server 1 never sees messages from a user on server 2.

**Fix: Redis pub/sub (or NATS/Kafka)**

```text
ReadPump -> save to DB -> PUBLISH chat:{groupId}
Every server SUBSCRIBEs to the groups it has local clients for
  -> on receive: Hub.Broadcast to local clients only
```

Other points:

- **Load balancer:** WebSockets are long-lived. Use least-connections balancing. Sticky sessions are not required if Redis syncs the hub.
- **Connection limits:** each connection costs two goroutines (a few KB each), so tens of thousands per node is realistic. Watch file descriptors (`ulimit -n`).
- **DB load:** drop the re-fetch, batch writes if needed, add the composite index.
- **Ordering:** order by DB `created_at` plus `id`. Consider a per-group sequence number for strict ordering.
- **Delivery:** at-most-once today. For at-least-once, use client IDs, acks and backfill on reconnect.

(My PRD sketches a Redis design, but the code does not use Redis yet. Be honest about that.)

---

## 8. Interview Q&A

### Basics

**Q1. Why WebSocket and not polling?** Chat needs low-latency server push. Polling wastes requests and adds latency. A WebSocket is one persistent full-duplex connection with tiny frame overhead. SSE would work for push but is one-directional.

**Q2. How does a WebSocket connection start?** HTTP GET with `Upgrade: websocket` and `Sec-WebSocket-Key`. The server replies `101 Switching Protocols` and the TCP connection is reused as a WebSocket.

**Q3. Why do you use both REST and WebSocket?** WS for live events, REST for history. REST is cacheable, paginated and simple, and the app needs history on screen open before any live message arrives. Sending is WS-only to keep one write path.

**Q4. What are the two endpoints?** `GET /ws/groups/:groupId?token=` for live chat, and `GET /api/groups/:groupId/messages` for history.

**Q5. What does a message look like on the wire?** Client sends `{content}`. Server broadcasts the full message object (`id`, `group_id`, `user_id`, `content`, `created_at`, `author_name`).

### Design decisions

**Q6. Explain your Hub.** An in-memory map `groupID -> set of clients`. One goroutine runs a `select` over Register, Unregister and Broadcast channels. Broadcast marshals once and pushes bytes into each client's buffered `Send` channel via non-blocking `trySend`.

**Q7. Why two goroutines per connection?** The library permits only one concurrent writer and one reader. WritePump is the sole writer and everything else goes through the `Send` channel; it also exits when `Done` is closed. ReadPump is the sole reader and is where the read deadline and read limit are set.

**Q8. Why persist before broadcasting?** So anything a user sees is durable, and history after refresh matches the live view. The cost is added latency per message. An alternative is broadcast-then-persist asynchronously, which risks showing messages that were never saved.

**Q9. Why do you broadcast to the sender too?** The echo carries the server-assigned `id`, `created_at` and `author_name`, and acts as the delivery confirmation. Downside: no optimistic UI.

**Q10. Why is `author_name` fetched with a JOIN rather than stored on the message?** Names can change, and storing it denormalised would go stale. The cost is a lookup per message, which I would avoid by caching the name on the `Client`.

**Q11. Why UUIDs for IDs?** Unguessable, generated without coordination, safe to expose in URLs. Trade-off: bigger indexes and not time-ordered, so I sort on `created_at`.

### Concurrency

**Q12. What stops data races on the Hub map?** Map mutations are serialized in `Hub.Run` and guarded by `sync.RWMutex`. ReadPump copies the group's clients into a slice while holding `RLock`, then releases the lock before sending typing events, so a concurrent removal cannot race with map iteration.

**Q13. What happens if a client is slow?** Its `Send` buffer (256) fills, `trySend` returns `false`, and the hub removes it inline under the write lock, closing `Done` and the socket. This protects the room from one bad client. `Send` itself is never closed, so no other goroutine can panic by sending to it.

**Q14. Why buffered channels?** A buffered channel is a small shelf: the producer can drop up to 256 messages and keep going without a receiver standing there at that exact instant. An unbuffered channel would couple the hub to the slowest writer, because every send would wait for WritePump to be ready. The `default` in `trySend` goes one step further: even a full shelf never blocks.

**Q15. How do you avoid goroutine leaks?** ReadPump's `defer` unregisters and closes the connection. The hub closes `Done`, so WritePump exits too. Deadlines ensure dead connections eventually error out. `removeClientLocked` also deletes empty group keys, so the old "empty groups are never pruned" gap is gone.

**Q16. Describe the re-fetch race.** After saving, I read "the newest message" for the group. Two concurrent senders can interleave: A saves, B saves, A re-fetches and gets B's row. Result: A's message is never broadcast and B's goes out twice. Fix: build the broadcast from the INSERT's own `RETURNING` data.

**Q17. What is a deadlock risk here?**

- **The one I actually hit** was in the location hub. The slow-client kick did `h.Unregister <- client`, a blocking send to an unbuffered channel whose only receiver is `Hub.Run` itself. The send happened _inside_ `broadcastToGroup`, which `Run` had called, so the loop waited for itself and froze.
- **The fix:** remove slow clients inline instead of routing through `Unregister`. `Unregister` is still safe for `ReadPump` because that is a different goroutine.
- **The related chat bug:** closing `Send` while other goroutines could send to it (`send on closed channel`). Fixed by closing `Done` instead.
- **Also:** copy clients to a slice under `RLock` before iterating, or a concurrent delete can cause a map-iteration panic.

### Connection health

**Q18. How do you detect dead connections?** Server pings every 54s. The read deadline is 60s and is extended by each pong. No pong means a read error, then unregister. A 10s write deadline stops stuck writes.

**Q19. Why is ping interval smaller than read deadline?** So a healthy client always responds in time and refreshes the deadline before it expires.

**Q20. What happens when the client's network drops?** Server side: cleaned up within about 60s. Client side: my chat screen has empty `onclose`, so it stays silent. I have a reconnecting client class unused and the plan is to wire it in plus backfill.

### Security

**Q21. How do you authenticate the WebSocket?** JWT in `?token=`, validated in `ServeWS` (signature, expiry, revocation). The route is on the public allowlist because the global middleware expects a Bearer header.

**Q22. What is wrong with the query-string token?** It appears in access logs, proxies and browser history. Better: one-time short-lived ticket or a subprotocol header.

**Q23. What is the biggest security hole?** No group-membership check. Any authenticated user who knows a group ID can read and write its chat. Fix is a one-line call to the existing `CheckUserIsMember`, before the upgrade and in history.

**Q24. Can a user impersonate another in chat?** No for messages, because `user_id` comes from the token. Typing `user_name` is client-supplied and spoofable, so fix by using the server-known name.

**Q25. What is CSWSH and are you vulnerable?** Cross-site WebSocket hijacking: a malicious page opens a socket using the victim's ambient credentials. Since I use a token (not cookies), the risk is lower, but `CheckOrigin: true` is still lax. Use an allowlist.

**Q26. How do you handle logout?** Tokens have a `jti` stored in a revocation table, checked at handshake. Already-open sockets are not disconnected, which is a known gap.

### Data and pagination

**Q27. Offset vs cursor pagination?** Offset (`LIMIT/OFFSET`) breaks when new rows arrive (items shift or duplicate) and gets slower as offset grows. Cursor (keyset) uses `WHERE (created_at,id) < (last values)`, is stable and index-friendly.

**Q28. What index would you add?** Composite `(group_id, created_at DESC, id DESC)`. It matches the filter plus sort, so no separate sort step.

**Q29. Why does the frontend reverse the list?** The API returns newest-first for efficient `LIMIT`, but a chat UI renders oldest at top.

**Q30. What is idempotency and why do you need it?** Sending the same request twice has the same effect as once. Needed because retries and reconnects can resend a message. Implement with a client-generated message ID and `ON CONFLICT DO NOTHING`.

### Scaling and improvement

**Q31. What breaks with two server instances?** The Hub is in-process, so rooms are split per server. Use Redis pub/sub so each server forwards group messages to its local clients.

**Q32. How would you add read receipts or unread counts?** A `group_members.last_read_at` (or last read message ID) per user. Unread count is `COUNT(messages WHERE created_at > last_read_at)`. Update on a `read` WS event.

**Q33. How would you add attachments?** Upload to S3 via presigned URL (the app already uses S3), then send a message with a `type` and `attachment_url`. Store metadata in a column or table.

**Q34. How would you add push notifications?** On broadcast, for group members with no active socket, enqueue an FCM/APNs push. This needs presence tracking, which I do not have yet.

**Q35. How would you test this?** Currently there are zero tests. I would unit test repo methods against a test DB and integration test the hub using `httptest` plus a gorilla `Dialer` with two clients. The race test (`go test -race`) should reproduce the re-fetch bug.

**Q36. Why not use Socket.IO or a managed service?** Go plus gorilla gives full control and low overhead. Managed services (Ably, Pusher) save time but add cost and vendor lock-in. For this scope, a minimal hub is enough.

**Q37. What would you do differently if you started over?** (1) Membership check from day one. (2) Build the broadcast from `RETURNING` data. (3) Client message IDs and an ack frame. (4) Cursor pagination and the composite index. (5) Wire in the reconnecting client with backfill. (6) Tests.

---

## 9. Numbers cheat-sheet

|Item|Value|
|---|---|
|Ping interval|54 s|
|Read deadline|60 s (reset on pong)|
|Write deadline|10 s|
|Read limit|4096 bytes|
|Send buffer|256 messages|
|Default history page|50|
|Typing throttle (client)|2 s|
|Typing indicator auto-clear|3 s|
|Client backoff (unused)|1, 2, 4, 8, 16 s, max 5 tries|

## 10. Tips for the interview

- Lead with the **flow** (connect, send, persist, fan-out, receive), then go deeper only where asked.
- Present weaknesses as **known and ranked with a fix**, not as surprises. Start with membership check and the re-fetch race.
- If asked about scale, say **Redis pub/sub** and be honest it is a plan, not built.
- Keep these phrases ready: _"single writer per connection"_, _"backpressure via non-blocking send"_, _"persist then broadcast"_, and _"close `Done`, never `Send`"_.