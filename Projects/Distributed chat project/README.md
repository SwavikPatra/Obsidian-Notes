# Flow Notes — Distributed Real-Time Chat Platform

Revision notes for interviews. Start here for the API/schema/constant map, then read each flow file for a full walkthrough with worked examples, concepts, failure modes, summaries, and likely questions.

> **Warning about stale docs:** the root `backend.md` and `loadbalancer.md` are early scaffold docs (integer IDs, `/api/signup`, JWT `sub` claim, `id <` pagination, one-file `package main`). The running code uses UUIDs, `/api/auth/*`, a `userID` claim, a `created_at` cursor, and `internal/` packages. `ws-protocol.md` and `m1-todo.md` match the implementation. **These notes follow the implementation.**

## How to use these notes

1. Read this file once to memorize the shape of the system: 4 tables, ~14 endpoints, 2 Redis key types, 1 Hub per server.
2. Read a flow file the day before the interview. Each has: **Flow → Worked example → Key points → Topics explained → Failure modes → Summary → Questions**.
3. Use the link table below to jump straight to a topic you are unsure about.
4. The short code blocks are *reference only* — they exist so you can recall a field name or query shape without opening the repo. You do not need to memorize them.

## Index

| File | What it covers | Read it when you need |
|---|---|---|
| [01-server-and-routing.md](01-server-and-routing.md) | Startup, load balancer, health checks, server ID, shutdown | "How does a request reach a server?" |
| [02-auth-and-authorization.md](Projects/Distributed%20chat%20project/02-auth-and-authorization.md) | Signup/login, JWT, Bearer vs query token, membership gate | "How do we know who the user is?" |
| [03-message-delivery.md](Projects/Distributed%20chat%20project/03-message-delivery.md) | Send → Postgres → Redis → Hub → client | "How does a chat message travel?" |
| [04-presence-and-typing.md](04-presence-and-typing.md) | Online roster and typing relay | "How do we scale presence?" |
| [05-reliability-ux.md](Projects/Distributed%20chat%20project/05-reliability-ux.md) | Optimistic UI, offline queue, reconnect, backfill | "What if the socket drops?" |
| [06-central-websocket-hub.md](06-central-websocket-hub.md) | The in-memory Hub/Room concurrency model | "Why not a global mutex?" |
| [07-load-testing.md](Projects/Distributed%20chat%20project/07-load-testing.md) | Load generator, techniques, metrics and results | "How did we prove it scales?" |

## Architecture in one paragraph

The React app talks to a Go reverse proxy on `:8080`, which round-robins to N **identical** Go API servers on `:8001`, `:8002`, `:8003`. Each server holds only ephemeral in-memory state — its Hub of WebSocket clients. Durable state lives in one Postgres. Cross-server live delivery lives in Redis pub/sub. Because every server subscribes to every `group:*` channel, there are **no sticky sessions**: a client can land on any server and still receive every message.

```
                            ┌──────────────── REST (Bearer) ──────┐
Browser ── VITE_API_URL ──> │ Load balancer :8080                 │
                            │ round-robin + /health every 2s      │
                            └──┬──────────┬──────────┬────────────┘
                               │          │          │
                        Go :8001      Go :8002     Go :8003
                        [Hub #1]      [Hub #2]     [Hub #3]   ← in-memory only
                               └──────────┼──────────┘
                                          │ PSubscribe group:*
                                      Redis pub/sub  ── ZSET presence:<group>
                                          │
                                    Postgres (source of truth)
```

Two paths to remember:

- **REST path:** Browser → LB → one backend → Postgres → JSON response. No Redis involved.
- **WebSocket path:** Browser → LB → one backend (upgraded socket) → Postgres **then** Redis → *all* backends → their local sockets.

## Component responsibilities

| Component | Owns | Does NOT own | Failure behavior |
|---|---|---|---|
| React app | Session token, pending bubbles, outbox, reconnect timer | Any server state | Reconnects + backfills history |
| Load balancer | Backend list, health flags, round-robin cursor | Auth, chat, DB | 503 if no healthy backend |
| Go API server | Hub/rooms, request handling | Shared durable state | Can be killed; clients reconnect |
| Redis | Pub/sub channels, presence ZSETs | Message history | Publish errors logged; messages already in Postgres |
| Postgres | Users, groups, memberships, messages | Live delivery | Single writer; DB unavailable = sends fail |

## API map

| Method | Path | Auth | Request / response summary |
|---|---|---|---|
| GET | `/health` | none | `200 {"ok":true}` — LB liveness |
| GET | `/stats` | none | `200 {"connections":N,"rooms":M}` — aggregate only |
| POST | `/api/auth/signup` | none | `{user_name,email,password}` → `201 {"Success":"..."}` |
| POST | `/api/auth/login` | none | `{user_name,password}` → `200 {"message":"...","token":"<jwt>"}` |
| GET | `/api/group/` | Bearer | `200 {"groups":[{id,name,created_by,created_at}]}` |
| GET | `/api/group/?available=true` | Bearer | Same shape, but groups the user has **not** joined |
| POST | `/api/group/` | Bearer | `{name}` → `201` group; creator added to `memberships` |
| GET | `/api/group/:id` | Bearer + member | Group + `members:[{user_id,username,joined_at}]` |
| GET | `/api/group/:id/messages?limit=&before=` | Bearer + member | `{messages:[...],has_more:bool}` |
| POST | `/api/group/:id/join` | Bearer | Idempotent self-join → `200 {"message":"joined group"}` |
| POST | `/api/group/:id/members` | Bearer + member | `{user_ids:[uuid,...]}` → `200 {"message":"members added"}` |
| DELETE | `/api/group/:id/members/me` | Bearer + member | Leaves group → `200 {"message":"left group"}` |
| POST | `/api/message/:id` | Bearer + member | `{content}` → `201` saved message; **no fan-out** |
| GET | `/ws/groups/:id?token=<jwt>` | JWT in query | Upgrade; member check before `101` |

All IDs are UUID v4 strings. All timestamps on the wire are RFC3339 (`created_at`).

### Error code map

| Status | Typical cause |
|---|---|
| 400 | Bad JSON body, invalid group UUID, `limit < 1`, malformed `before` cursor |
| 401 | Missing/invalid/expired JWT (Bearer or query) |
| 403 | Valid user but no row in `memberships` for that group |
| 404 | Group does not exist |
| 500 | DB/redis/internal failure |
| 503 | LB has no healthy backend |

## Database schema

Created at every server startup from embedded, sorted `*.up.sql` migrations. The `pgcrypto` extension supplies `gen_random_uuid()`.

**`users`**

| Column | Type / constraint | Notes |
|---|---|---|
| `id` | UUID PK `DEFAULT gen_random_uuid()` | Login returns only the token; id lives inside the JWT |
| `username` | TEXT UNIQUE NOT NULL | Login key; signup checks existence first |
| `email` | TEXT UNIQUE NOT NULL | |
| `password_hash` | TEXT NOT NULL | bcrypt; excluded from JSON via the model tag |
| `created_at` | TIMESTAMPTZ DEFAULT now() | |

**`groups`**

| Column | Type / constraint | Notes |
|---|---|---|
| `id` | UUID PK | |
| `name` | TEXT NOT NULL | Comes from `POST /api/group/` body |
| `created_by` | UUID FK → `users(id)` | Creator is auto-inserted into `memberships` |
| `created_at` | TIMESTAMPTZ DEFAULT now() | Sort order for group lists |

**`memberships`** — the authorization table; every per-group check queries it.

| Column | Type / constraint | Notes |
|---|---|---|
| `group_id` | UUID FK → `groups(id)` | Composite PK with `user_id` |
| `user_id` | UUID FK → `users(id)` | |
| `joined_at` | TIMESTAMPTZ DEFAULT now() | Returned in group detail |

**`messages`**

| Column | Type / constraint | Notes |
|---|---|---|
| `id` | UUID PK, generated **in the app** before INSERT | Not a DB default here |
| `group_id` | UUID FK → `groups(id)` | Filter for history |
| `sender_id` | UUID FK → `users(id)` | Taken from the verified JWT, never the request body |
| `content` | TEXT NOT NULL | Trimmed; max 4000 runes |
| `created_at` | TIMESTAMPTZ DEFAULT now() | Cursor for history + sort key on the client |

Index: `idx_messages_group_created ON messages(group_id, created_at DESC)` — exactly matches the history query shape.

Connection pool: `SetMaxOpenConns(20)`, `SetMaxIdleConns(10)`, `SetConnMaxIdleTime(5m)` **per server**. Three servers × 20 = 60, leaving headroom under Postgres's default `max_connections=100`.

## Redis keys

| Key | Type | Commands used | Notes |
|---|---|---|---|
| `group:<groupID>` | pub/sub channel | `PUBLISH`, `PSUBSCRIBE group:*` | Carries message, typing and presence frames; no persistence |
| `presence:<groupID>` | sorted set | `ZADD`, `ZREM`, `ZRangeByScore`, `ZRemRangeByScore` | Member `userID:connID`, score = last-seen Unix time |

The subscriber auto-retries every 3s if the channel closes. `PUBLISH` uses a 3s timeout and logs failures instead of failing the send.

## Constants quick reference

| Constant | Value | Where it matters |
|---|---|---|
| JWT lifetime | 24h | Login token |
| History page size | 50 (max 100) | Client `PAGE_SIZE`, handler clamp |
| WS content limit | 4000 runes / 4096-byte read limit | Validation |
| Ping period | 54s (`pongWait*9/10` from 60s) | Presence refresh + keepalive |
| Presence TTL | 150s | Self-healing roster |
| Presence snapshot interval | 1s per group | Hub coalescing |
| Typing throttle | client 1.5s, server 1s, display 3s | Flow 04 |
| Reconnect backoff | 500ms → 8s, exponential + jitter | Flow 05 |
| Client send buffer | 64 messages | Flow 06 |
| Broadcast queue | 256 payloads | Flow 06 |
| Shutdown timeout | 15s | Flow 01 |

## Config

| Env var | Default | Notes |
|---|---|---|
| `DATABASE_URL` | **required** | Startup aborts if missing |
| `PORT` | `8001` | `-port` flag overrides it |
| `SERVER_ID` | equals `PORT` | Display label: "via server-N" |
| `REDIS_ADDR` | `localhost:6379` | Pinged at startup |
| `JWT_SECRET` | `dev-secret-change-me` | HS256 shared secret |
| `VITE_API_URL` | `http://localhost:8001` | Should be `http://localhost:8080` for the LB |
| `VITE_WS_URL` | derived from API URL (`http`→`ws`) | Same host as REST |

## Common misconceptions to correct in an interview

| Misconception | Reality |
|---|---|
| "We use OAuth" | No OAuth. Username/password + JWT only. |
| "The sender broadcasts locally and Redis handles others" | No. **All** delivery goes through Redis, including the sender's echo. |
| "Tokens go in localStorage" | Code uses `sessionStorage` (tab-scoped). |
| "We need sticky sessions for WebSocket" | No — every server subscribes to `group:*`. |
| "`POST /api/message/:id` is the main send path" | It only saves; the WS path publishes. |
| "History paginates by message id" | It paginates by `created_at` (the old id-based method was removed). |
| "Presence is a plain set with a TTL key" | It is a ZSET with last-seen scores; TTL is a 150s time window. |

## Glossary of concepts used across flows

- **JWT / HS256** — header.payload.signature signed with a shared secret. Claims here: `userID`, `exp`. Verify signature *and* algorithm.
- **bcrypt** — salted, deliberately slow password hash. You compare, never decrypt.
- **Authentication vs authorization** — token proves *who* you are; `memberships` proves you may access *that group*.
- **Pub/sub** — fire-and-forget broadcast, no replay. Postgres + backfill is the recovery path.
- **Fan-out** — one publish reaches every server; each server delivers to its own local clients.
- **ZSET** — member scored by time; enables TTL-style expiry without per-connection timers.
- **Cursor pagination** — `created_at < before`, stable while new rows arrive, index-backed.
- **Optimistic UI** — show locally, reconcile with the server echo using `client_msg_id`.
- **Exponential backoff + jitter** — growing retry delay with randomness to avoid a reconnect storm.
- **Graceful drain** — close sockets deliberately, then let in-flight HTTP work finish.
- **Hijacked connection** — after a WS upgrade, `net/http` no longer owns the TCP stream, so its timeouts must be avoided.
- **Actor-style concurrency** — one goroutine owns mutable state; everything else communicates by channel.

## 30-second end-to-end trace

Alice signs in → JWT in sessionStorage → Home lists her groups → she opens group G → app loads group detail + last 50 messages → opens WS with `?token=` → server checks membership, registers her in G's room, sends presence + server-id frames → she types "hi": pending bubble appears, frame goes over WS → server saves to `messages`, publishes `group:G` → every server's Hub broadcasts → Alice's echo replaces the pending bubble, Bob's screen shows the message → presence/typing ride the same channel → if Alice's socket drops, she reconnects with backoff, flushes any queued frames, and backfills history.
