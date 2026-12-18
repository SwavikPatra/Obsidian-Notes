# TripSquad Chat + Location: Concepts

> [!quote] Pitch **Chat** pushes messages live over WebSocket. **Location** is opt-in, expires automatically, and uses simple REST polling.

## 1. Polling vs WebSocket

- **Polling:** the app keeps asking "anything new?" Simple, slightly delayed, many empty requests.
- **WebSocket:** one connection stays open and either side can send at any time, like a phone call. It starts as an HTTP request and is **upgraded** (`101 Switching Protocols`).
- Chat needs instant delivery, so WebSocket. A map can be a few seconds old, so polling.
- History uses REST: load old messages once, then receive new ones live.

## 2. The Hub

A **switchboard** in server memory. Each trip group is a room, and the Hub keeps the list of connections in each.

```mermaid
flowchart LR
    A[Sender] --> R[ReadPump] --> D[(Postgres)] --> H[Hub]
    H --> W[WritePumps] --> M[All group members]
```

A message is **saved first, then broadcast**, so anything people see is really stored.

## 3. Goroutines and channels

- **Goroutine:** a very cheap background task.
- **Channel:** a pipe for passing data between goroutines safely.
- Each connection has two: **ReadPump** listens, **WritePump** talks. The library allows only one reader and one writer at a time.
- **Mutex:** a lock, so two goroutines don't change the client list at once.

## 4. Slow and dead clients

- **Backpressure:** each client has a mailbox of 256 messages. If it is full, that client is dropped so the room isn't stalled.
- **Deadlock:** two parties wait forever. Yours: the Hub waited for itself to take a note. Fix: remove the client directly.
- **Heartbeat:** the server pings every 54 s. No reply within 60 s means the connection is dead.

## 5. How location works

1. Tap share and pick 5 min to 8 h.
2. The app sends GPS every 10 s.
3. Members fetch positions every 5 s.
4. Stop, expiry or leaving the group ends it.

Your own blue dot stays on your phone until you share. Sharing works only while the app is open (**foreground**).

## 6. Database ideas

- **Upsert:** "insert, or update if it exists" in one step. So there is one latest position per user per group, with no history.
- **Exclusion constraint:** the database itself refuses a second active session for the same user and group, even if two requests arrive together.
- **Race condition:** the result depends on who gets there first. Checking in code, then inserting, can let both through.

## 7. Expiry (TTL)

- **Lazy:** queries ignore expired data, so it disappears at once.
- **Active:** a job runs every minute and cleans up.
- Positions older than 5 minutes are hidden, and deleted after 10.

## 8. Security idea

**Authentication** is who you are; **authorization** is what you may access. Location checks group membership. Chat currently checks only who you are.

## 9. Scaling

The Hub lives in one server's memory, so users on two servers can't hear each other. **Redis pub/sub** would act as a shared loudspeaker between servers (planned, not built).

## Weak spots, in brief

> [!warning] Mention if asked Chat has no membership check or reconnect, a re-fetch race can mix up messages, tokens reach server logs, and there are no tests.

## Self-test

> [!question]- Why WebSocket for chat but polling for location? Chat needs instant push; a slightly old map is fine.

> [!question]- Why two pumps per connection? One dedicated reader and one dedicated writer.

> [!question]- What is backpressure? Handling a receiver that can't keep up, without slowing everyone else.

> [!question]- Why enforce one session in the database? It is safe even when requests arrive at the same moment.