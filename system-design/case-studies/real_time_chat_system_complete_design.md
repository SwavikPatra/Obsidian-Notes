---
tags: [system-design, lld, realtime, chat-system, websockets, redis, backend]
---

# Real-Time Chat System — System Design & LLD (1.5–2 YoE Scope)

> **Scope:** A practical, end-to-end system design and low-level implementation guide tailored for a mid-level/early-career backend engineer (1.5–2 YoE). Focuses on clean architecture, database basics, WebSocket lifecycle management, Redis Pub/Sub scaling, and common real-world edge cases without over-engineering for hyperscale.

---

## 1. Requirements

### Functional Requirements
- **1:1 and Group Messaging:** Users can view their chat rooms, open a conversation, and send/receive messages in real time.
- **Chat History:** Messages are saved in a database so users can load past messages when opening the app.
- **Multi-Device Support:** A user can be logged in on both phone and laptop simultaneously.
- **Online Presence & Offline Push:** Show online/offline status and send push notifications (FCM / APNs) when a user is offline.

### Non-Functional Requirements
- **Low Latency:** Instant delivery for online users over persistent connections.
- **Reliability:** Messages shouldn't get lost if a connection drops briefly, and retries shouldn't create duplicate messages.
- **Clean Resource Management:** Properly close dead sockets so the server doesn't leak memory or file descriptors.

---

## 2. Transport Protocols & Trade-Offs

| Feature | Long Polling | Server-Sent Events (SSE) | WebSockets |
| :--- | :--- | :--- | :--- |
| **Direction** | Half-duplex (client polls repeatedly) | Unidirectional (Server $\rightarrow$ Client) | Full-duplex (Bidirectional) |
| **Mechanism** | HTTP request held open until data arrives, then closed & reopened | Single long-lived HTTP response (`text/event-stream`) | HTTP request upgraded (`101 Switching Protocols`) to a persistent TCP socket |
| **Overhead** | High (HTTP headers sent on every poll) | Low (headers sent once) | Very low (tiny frame headers after handshake) |
| **Reconnection** | Manual | Automatic in browsers | Manual (client must implement retry logic) |
| **Best Use Case** | Legacy fallback | Live feeds, notifications | **Real-time chat** (frequent two-way messages) |

### How the WebSocket Upgrade Works
1. Client sends a standard HTTP `GET` request with `Upgrade: websocket`, `Connection: Upgrade`, and an auth token.
2. Server validates the user's token **before** upgrading.
3. Server responds with `101 Switching Protocols`, keeping the underlying TCP connection open for two-way frames (`ws://` or `wss://`).

---

## 3. High-Level Architecture

```
                     ┌──────────────────┐
                     │   Client Apps    │
                     │ (Web / iOS / And)│
                     └────────┬─────────┘
                              │
                ┌─────────────┴─────────────┐
                │  Load Balancer (Nginx/ALB)│
                └──────┬─────────────┬──────┘
                       │             │
          ┌────────────▼───┐     ┌───▼────────────┐
          │  Chat Server A │     │  Chat Server B │
          │  (REST + Hub)  │     │  (REST + Hub)  │
          └───┬────────┬───┘     └───┬────────┬───┘
              │        │             │        │
              │   ┌────▼─────────────▼────┐   │
              │   │         Redis         │   │
              │   │  (Pub/Sub + Presence) │   │
              │   └───────────────────────┘   │
              │                               │
     ┌────────▼───────────────────────────────▼────────┐
     │                   PostgreSQL                    │
     │        (Rooms, Members, Message History)        │
     └────────────────────────┬────────────────────────┘
                              │ (If user is offline)
                     ┌────────▼─────────┐
                     │ Push Worker / Job│
                     │  (FCM / APNs)    │
                     └──────────────────┘
```

### Component Breakdown
- **REST API:** Handles login, fetching room lists, loading chat history, and creating rooms.
- **WebSocket Server + Hub:** Holds active TCP connections in memory and routes live messages to connected clients.
- **Redis:**
  - *Pub/Sub:* Connects multiple chat server instances so Server A can deliver a message to a user connected to Server B.
  - *Key-Value / Sets:* Tracks which users are currently online.
- **PostgreSQL:** Persistent storage for users, rooms, and messages.
- **Push Notifications (FCM / APNs):** Wakes up mobile devices when the recipient has no active WebSocket connection.

---

## 4. Database Schema & Pagination

### Core Tables (PostgreSQL)

```sql
CREATE TABLE rooms (
    id          BIGSERIAL PRIMARY KEY,
    type        VARCHAR(16) NOT NULL, -- 'direct' or 'group'
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE room_members (
    room_id     BIGINT REFERENCES rooms(id),
    user_id     BIGINT NOT NULL,
    joined_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (room_id, user_id)
);

CREATE TABLE messages (
    id             BIGSERIAL PRIMARY KEY,
    room_id        BIGINT NOT NULL REFERENCES rooms(id),
    sender_id      BIGINT NOT NULL,
    client_msg_id  UUID NOT NULL, -- Prevents duplicate inserts on client retry
    content        TEXT NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (room_id, sender_id, client_msg_id)
);

-- Composite index to fetch recent messages in a room quickly
CREATE INDEX idx_messages_room_id ON messages (room_id, id DESC);
```

### Why Use `client_msg_id` and Cursor Pagination?
1. **Idempotency (`client_msg_id`):** If a client sends a message over a shaky network and retries because it didn't receive an ACK, the `UNIQUE (room_id, sender_id, client_msg_id)` constraint ensures the database doesn't save the message twice.
2. **Cursor Pagination (`id < last_seen_id`):** Instead of `OFFSET 5000` (which forces the DB to scan and discard rows), pass the oldest loaded message `id` as a cursor:
   ```sql
   SELECT id, sender_id, content, created_at
   FROM messages
   WHERE room_id = $1 AND id < $2
   ORDER BY id DESC
   LIMIT 50;
   ```

---

## 5. End-to-End Message Flows

### Phase 1: Room Discovery & History (REST API)
1. Client logs in via REST and receives a JWT.
2. Client calls `GET /rooms` to get its list of `room_id`s.
3. Client calls `GET /rooms/{room_id}/messages` to load recent history before opening the live socket.

### Phase 2: Sending & Receiving a Message
1. **Send:** Client sends a JSON payload over WebSocket:
   ```json
   {
     "type": "send_message",
     "client_msg_id": "550e8400-e29b-41d4-a716-446655440000",
     "room_id": 42,
     "content": "Hey, are we still meeting at 5?"
   }
   ```
2. **Validate & Save First:** Server verifies the user belongs to `room_id` and inserts the message into PostgreSQL **before** broadcasting. (If DB write fails, return an error to the sender rather than broadcasting an unsaved message.)
3. **Acknowledge Sender:** Server sends an `ack` frame back to the sender with the generated DB `id` and `created_at`.
4. **Publish to Redis:** Server publishes the message JSON to Redis channel `room:42`.
5. **Broadcast Locally:** Every chat server subscribed to `room:42` receives the event from Redis and pushes it to all locally connected sockets in that room.

### Phase 3: Handling Reconnect Gaps
Redis Pub/Sub does **not** store messages—if a user loses signal for 15 seconds, any message published during that time is missed by Pub/Sub.
- **Fix:** When the client reconnects, it calls `GET /rooms/{room_id}/messages?after_id={last_received_id}` to fetch any messages missed while offline.

### Phase 4: Offline Users & Push Notifications
1. When a message is sent to `room_id`, check if the recipient has an active connection in Redis.
2. If offline, push a background job (or async worker task) to call **FCM** (Android) or **APNs** (iOS) using the user's stored device push token.
3. When the user taps the notification, the app opens, connects to WebSocket, and fetches missed messages via REST.

---

## 6. Low-Level Connection Management (LLD)

Managing long-lived WebSocket connections requires explicit state tracking, safe concurrent writes, and dead-connection detection.

### 6.1 The Client Struct & Hub Registry

Each connection is wrapped in a `Client` struct:

```go
type Client struct {
    UserID int64
    Conn   *websocket.Conn
    Send   chan []byte    // Buffered channel to serialize outgoing writes
    Rooms  map[int64]bool // Rooms this connection is listening to
}
```

#### Why the Buffered `Send` Channel Matters
- WebSocket libraries allow **one reader** and **one writer** at a time. If multiple goroutines call `Conn.WriteMessage()` concurrently, it causes data races or panics.
- Instead, any goroutine wanting to send data pushes bytes into `client.Send`, and a single dedicated `writePump()` goroutine reads from `client.Send` and writes to the socket sequentially.

#### Hub Tracking Maps (Protected by `sync.RWMutex`)
- `users[UserID] -> Set of *Client` (supports multiple devices per user).
- `rooms[RoomID] -> Set of *Client` (tracks which local sockets should receive room broadcasts).

### 6.2 Handling Slow Consumers (Backpressure)
If a client's internet stalls, `writePump()` blocks while trying to flush TCP packets, and `client.Send` eventually fills up.
- **Never block the broadcast loop** waiting for one slow user:
  ```go
  select {
  case client.Send <- msg:
  default:
      // Buffer full: disconnect the slow client so it can reconnect cleanly later
      hub.Unregister(client)
  }
  ```

### 6.3 The "Half-Open" Connection Problem & Heartbeats
If a user walks into an elevator or switches from Wi-Fi to mobile data, the network drops without sending a TCP `FIN`/`RST` packet. The server still thinks the socket is open and wastes memory keeping it alive.

#### Ping-Pong Heartbeat Algorithm
1. **Ping Ticker (Server):** Every **30 seconds**, `writePump()` sends a WebSocket Ping frame (`Opcode 0x9`).
2. **Automatic Pong (Client):** Browser and mobile WebSocket libraries automatically reply with a Pong frame (`Opcode 0xA`) under the hood.
3. **Read Deadline (Dead Man's Switch):**
   - Set `Conn.SetReadDeadline(time.Now().Add(45 * time.Second))` before reading.
   - Reset that 45-second deadline every time a Pong (or any message) arrives from the client.
   - If 45 seconds pass with zero response, `ReadMessage()` times out with an error, confirming the connection is dead.
4. **Proxy Tip:** Configure Nginx / Load Balancer idle timeouts to be **higher** than your ping interval (e.g., 60s+) so the proxy doesn't drop healthy connections.

### 6.4 Graceful Disconnect & Cleanup
When a read timeout or client disconnect occurs, clean up in order (wrapped in `sync.Once` so cleanup only runs once):
1. **Unregister from Hub:** Remove the `*Client` from `rooms` and `users` maps (under a mutex lock).
2. **Close `Send` Channel:** `close(client.Send)` so `writePump()` exits cleanly without leaking a goroutine.
3. **Close Socket:** Call `Conn.Close()` to free the OS file descriptor.
4. **Update Presence:** If the user has no other active connections in `users[UserID]`, mark them as offline in Redis / update `last_seen` in PostgreSQL.