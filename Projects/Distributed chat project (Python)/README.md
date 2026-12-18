# Flow Notes — Distributed Real-Time Chat Platform (Python / FastAPI)

Revision notes for interviews. Start here for the API/schema/constant map, then read each flow file for a full walkthrough with worked examples, concepts, failure modes, summaries, and likely questions. These notes describe the **Python port** (`Distributed Real-Time Chat Platform-Python`), not the Go reference implementation.

> **Warning about stale numbers:** the Go repo's 50K connections / p99 299 ms / 0 % loss were measured on the **Go implementation**. Python numbers come from local runs in `loadtest/RESULTS.md`: fan-out at 100/500/1000 connections (0 % loss, p99 166 / 501 / 1085 ms), a 500-connection kill-a-backend run (27.276 % loss in the failure window), and the older 100/500-user Locust runs (p99 17 / 50 ms, 0 % request failures). `README.md`, `ws-protocol.md` and `docs/IMPLEMENTATION_ANCHORS.md` match this implementation; `PORTING_PLAN.md` is the step-by-step build log and **predates** the load balancer and `/stats`, so treat it as history, not a contract. **These notes follow the implementation.**

## How to use these notes

1. Read this file once to memorize the shape of the system: 4 tables, ~15 endpoints, 2 Redis key types, 1 Hub per server process (3 servers behind a load balancer).
2. Read a flow file the day before the interview. Each has: **Flow → Worked example → Key points → Topics explained → Failure modes → Summary → Questions**.
3. Use the link table below to jump straight to a topic you are unsure about.
4. The short code blocks are *reference only* — they exist so you can recall a field name or query shape without opening the repo. You do not need to memorize them.

## Index

| File | What it covers | Read it when you need |
|---|---|---|
| [01-server-and-routing.md](01-server-and-routing.md) | Startup, 3 single-process servers + load balancer, lifespan, health, shutdown | "How does a request reach a server?" |
| [02-auth-and-authorization.md](Projects/Distributed%20chat%20project%20(Python)/02-auth-and-authorization.md) | Signup/login, PyJWT, Bearer vs query token, membership gate | "How do we know who the user is?" |
| [03-message-delivery.md](Projects/Distributed%20chat%20project%20(Python)/03-message-delivery.md) | Send → Postgres → Redis → Hub → client | "How does a chat message travel?" |
| [04-presence-and-typing.md](04-presence-and-typing.md) | Online roster and typing relay (split into 04a–04d) | "How do we scale presence?" |
| [05-reliability-ux.md](Projects/Distributed%20chat%20project%20(Python)/05-reliability-ux.md) | Optimistic UI, offline queue, reconnect, backfill | "What if the socket drops?" |
| [06-central-websocket-hub.md](06-central-websocket-hub.md) | The asyncio Hub/Room concurrency model (see `Websocket Hub.md` + `Hub system/`) | "Why no mutex?" |
| [07-load-testing.md](Projects/Distributed%20chat%20project%20(Python)/07-load-testing.md) | Load generators, techniques, metrics and results | "How did we prove it scales?" |

## Architecture in one paragraph

The React app talks to a **load balancer** (`loadbalancer/main.py`) on `:8080` that round-robins REST and WebSocket traffic across three **identical** single-process FastAPI servers on `:8001`/`:8002`/`:8003` (each started with `python -m app.main`, `workers=1`, distinct `SERVER_ID`s). Each server holds only ephemeral in-memory state — its Hub of WebSocket clients, owned by a single `asyncio.Task`. Durable state lives in one Postgres. Cross-server live delivery lives in Redis pub/sub. Because every server subscribes to every `group:*` channel, there are **no sticky sessions**: a client can land on any server and still receive every message.

```
                         REST (Bearer) + WS (?token) ──┐
Browser ── VITE_API_URL ──> load balancer :8080 (round-robin + /health)
                                  │
             server :8001      server :8002      server :8003
             SERVER_ID=1       SERVER_ID=2       SERVER_ID=3
             [Hub #1]          [Hub #2]          [Hub #3]   ← in-memory only
                             └──────────┼──────────┘
                                        │ PSubscribe group:*
                                    Redis pub/sub  ── ZSET presence:<group>
                                        │
                                Postgres (asyncpg pool 20/10/5m)
                                users | groups | memberships | messages
                                index: (group_id, created_at DESC)
```

Two paths to remember:

- **REST path:** Browser → load balancer → FastAPI server → Postgres → JSON response. No Redis involved.
- **WebSocket path:** Browser → load balancer → FastAPI server → Postgres **then** Redis → *all* servers → their local sockets.

## Component responsibilities

| Component | Owns | Does NOT own | Failure behavior |
|---|---|---|---|
| React app | Session token, pending bubbles, outbox, reconnect timer | Any server state | Reconnects + backfills history |
| Load balancer | Round-robin routing, `/health` checks (2s), HTTP+WS proxy | Auth/chat/DB | Skips dead backends; 503 / WS close 1013 if none healthy |
| uvicorn (one per server) | 1 worker process per server, graceful shutdown | Routing decisions | Process can be killed; clients reconnect |
| FastAPI server | Hub/rooms, request handling, WS pumps, `/stats` | Shared durable state | Can be killed; clients reconnect |
| Redis | Pub/sub channels, presence ZSETs | Message history | Publish errors logged; messages already in Postgres |
| Postgres | Users, groups, memberships, messages | Live delivery | Single writer; DB unavailable = saves fail |

## API map

| Method | Path | Auth | Request / response summary |
|---|---|---|---|
| GET | `/health` | none | `200 {"ok":true}` — liveness; `X-Server-ID` on every response |
| GET | `/stats` | none | `200 {"connections":N,"rooms":M}` — per-server Hub counts for load-test visibility |
| POST | `/api/auth/signup` | none | `{user_name,email,password}` → `201 {"Success":"User created successfully."}` |
| POST | `/api/auth/login` | none | `{user_name,password}` → `200 {"message":"Login successfull","token":"<jwt>"}` |
| GET | `/api/auth/me` | Bearer/query | `200 {"user_id":"<uuid>"}` — test/echo route |
| GET | `/api/group/` | Bearer | `200 {"groups":[{id,name,created_by,created_at}]}` |
| GET | `/api/group/?available=true` | Bearer | Same shape, but groups the user has **not** joined |
| POST | `/api/group/` | Bearer | `{name}` → `201` group; creator added to `memberships` |
| GET | `/api/group/:id` | Bearer + member | Group + `members:[{user_id,username,joined_at}]` |
| GET | `/api/group/:id/messages?limit=&before=` | Bearer + member | `{messages:[...],has_more:bool}`; default 50, max 100 |
| POST | `/api/group/:id/join` | Bearer | Idempotent self-join → `200 {"message":"joined group"}` |
| POST | `/api/group/:id/members` | Bearer + member | `{user_ids:[uuid,...]}` → `200 {"message":"members added"}` |
| DELETE | `/api/group/:id/members/me` | Bearer + member | Leaves group → `200 {"message":"left group"}` |
| POST | `/api/message/:id` | Bearer + member | `{content}` → `201` saved message; **no fan-out** |
| GET | `/ws/groups/:id?token=<jwt>` | JWT in query | Upgrade; member check **before** `accept()` |

All IDs are UUID v4 strings (Python `uuid.uuid4()`; DB default `gen_random_uuid()`). All timestamps on the wire are RFC3339 (`created_at`, via Pydantic `model_dump(mode="json")`). Error bodies use `{"error": "..."}`.

### Error code map

| Status | Typical cause |
|---|---|
| 400 | Bad JSON body, invalid group UUID, `limit < 1`, malformed `before` cursor |
| 401 | Missing/invalid/expired JWT (Bearer or query) |
| 403 | Valid user but no row in `memberships` for that group |
| 404 | Group does not exist |
| 409 | Duplicate username/email at signup |
| 500 | DB/Redis/internal failure |
| WS 4400 / 4401 / 4403 | Bad group UUID / bad token / non-member — close frame before upgrade |

`GET /stats` **is present** in the Python port: it returns `connections` and `rooms` from the server's Hub owner task. It was added for load-test visibility (the load scripts read it directly on `:8001`–`:8003`); all normal REST/WS traffic still goes through the load balancer.

## Database schema

Created at every server startup from sorted `app/migrations/*.up.sql`. The `pgcrypto` extension supplies `gen_random_uuid()`. A `schema_migrations` marker table makes the run idempotent.

**`users`**

| Column | Type / constraint | Notes |
|---|---|---|
| `id` | UUID PK `DEFAULT gen_random_uuid()` | Login returns only the token; id lives inside the JWT |
| `username` | TEXT UNIQUE NOT NULL | Login key; signup checks existence first |
| `email` | TEXT UNIQUE NOT NULL | |
| `password_hash` | TEXT NOT NULL | bcrypt via `bcrypt.hashpw`; excluded from the Pydantic model |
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
| `id` | UUID PK, generated **in the app** before INSERT (`uuid.uuid4()`) | Migration also has a DB default, but `MessageRepo.save` always supplies the id |
| `group_id` | UUID FK → `groups(id)` | Filter for history |
| `sender_id` | UUID FK → `users(id)` | Taken from the verified JWT, never the request body |
| `content` | TEXT NOT NULL | Trimmed; max 4000 runes |
| `created_at` | TIMESTAMPTZ DEFAULT now() | Cursor for history + sort key on the client |

Index: `idx_messages_group_created ON messages(group_id, created_at DESC)` — exactly matches the history query shape.

Connection pool (`app/db.py`): `max_size=20`, `min_size=10`, `max_inactive_connection_lifetime=5m` **per server process**. Three processes × 20 = 60, leaving headroom under Postgres's default `max_connections=100`.

## Redis keys

| Key | Type | Commands used | Notes |
|---|---|---|---|
| `group:<groupID>` | pub/sub channel | `publish`, `psubscribe` | Carries message, typing, presence and ping frames; no persistence |
| `presence:<groupID>` | sorted set | `zadd`, `zrem`, `zrangebyscore`, `zremrangebyscore` | Member `userID:connID`, score = last-seen Unix time |

`Bus._run` retries every 3s (`RETRY_DELAY`) if the subscription ends. `publish` uses a 3s timeout (`OP_TIMEOUT`) and logs failures via `log.warning` instead of raising — the message is already in Postgres. `online_users` prunes scores older than `now - 150` on every read.

## Constants quick reference

| Constant | Value | Where it matters |
|---|---|---|
| JWT lifetime | 24h (`exp = now + 24*60*60`) | Login token, PyJWT HS256 |
| History page size | 50 (max 100) | Frontend `PAGE_SIZE`, handler clamp |
| WS content limit | 4000 runes / 4096-byte read | Validation in `read_pump` |
| Ping period | 54s (`PONG_WAIT * 9 // 10` from 60s) | Presence refresh + text ping |
| Write wait | 10s | `asyncio.wait_for` on `send_text` |
| Presence TTL | 150s | Self-healing roster |
| Presence snapshot interval | 1s per group (`PRESENCE_PUBLISH_INTERVAL`) | Hub dirty-set flusher |
| Typing throttle | client 1.5s, server 1s, display 3s | `Client.relay_typing` + frontend |
| Reconnect backoff | 500ms → 8s, exponential + jitter | Frontend (flow 05) |
| Client send buffer | 64 messages | `SEND_BUFFER` |
| Broadcast queue | 256 payloads | `BROADCAST_QUEUE_DEPTH` |
| Redis retry / publish timeout | 3s / 3s | `RETRY_DELAY`, `OP_TIMEOUT` |
| Shutdown timeout | 15s | `SHUTDOWN_TIMEOUT`, uvicorn flag |

## Config

| Env var | Default | Notes |
|---|---|---|
| `DATABASE_URL` | **required** | `Config.from_env` aborts if missing |
| `PORT` | `8001` | Bind port for `python -m app.main`; `SERVER_ID` defaults to it |
| `SERVER_ID` | equals `PORT` | Sent as `X-Server-ID` and in the `server` frame; set 1/2/3 for the 3-server setup |
| `REDIS_ADDR` | `localhost:6379` | Pinged at startup in the lifespan |
| `JWT_SECRET` | `dev-secret-change-me` | HS256 shared secret for PyJWT |
| `LISTEN` | `:8080` | Load balancer listener (`loadbalancer/main.py`) |
| `BACKENDS` | `http://localhost:8001,http://localhost:8002,http://localhost:8003` | Load balancer backends |
| `VITE_API_URL` | `http://localhost:8080` | Frontend REST base — the load balancer (`frontend/.env`) |
| `VITE_WS_URL` | derived from API URL (`http`→`ws`) | Same host as REST |

Run the Go-style setup: `PORT=8001 SERVER_ID=1 python -m app.main` (and 8002/8003 with IDs 2/3), then `python -m loadbalancer.main` for `:8080`. `python -m app.main` uses `workers=1` and a 15s graceful shutdown. Single-server dev mode is still available with `uvicorn app.main:app --workers 3 --port 8001` (no load balancer). Docker Compose provides Postgres 16 + Redis 7.

## Common misconceptions to correct in an interview

| Misconception | Reality |
|---|---|
| "We use OAuth" | No OAuth. Username/password + JWT only. |
| "We don't run a load balancer" | We do: `loadbalancer/main.py` (`:8080`) round-robins HTTP + WS over 3 single-process servers with 2s health checks; nginx/HAProxy only if you need TLS/production buffering. |
| "There is no `/stats` endpoint" | There is: `GET /stats` per server returns `connections`/`rooms` from the Hub owner task (used by the load scripts). |
| "The sender broadcasts locally and Redis handles others" | No. **All** delivery goes through Redis, including the sender's echo. |
| "Tokens go in localStorage" | Code uses `sessionStorage` (`chat.token`, `chat.username`). |
| "We need sticky sessions for WebSocket" | No — every server subscribes to `group:*`, so the balancer can route a reconnect anywhere. |
| "`POST /api/message/:id` is the main send path" | It only saves; the WS path publishes. |
| "History paginates by message id" | It paginates by `created_at`; `id <` was removed. |
| "Presence is a plain set with a TTL key" | It is a ZSET with last-seen scores; 150s is a time window. |
| "Hub has a mutex and per-room tasks" | Python: one `asyncio.Task` owns the room map, mutated via `asyncio.Queue`; no lock. |
| "50K / p99 299 ms was measured here" | That was Go. Python has local fan-out (100/500/1000, 0 % loss), a 500-connection kill test, and 100/500-user Locust runs. |

## Glossary of concepts used across flows

- **JWT / HS256** — header.payload.signature signed with a shared secret; `PyJWT` verifies signature *and* `algorithms=["HS256"]`. Claims: `userID`, `exp`.
- **bcrypt** — salted, deliberately slow password hash. You compare (`bcrypt.checkpw`), never decrypt.
- **Authentication vs authorization** — token proves *who* you are; `memberships` proves you may access *that group*.
- **Pub/sub** — fire-and-forget broadcast, no replay. Postgres + backfill is the recovery path.
- **Fan-out** — one publish reaches every server process; each server delivers to its own local clients.
- **ZSET** — member scored by time; enables TTL-style expiry without per-connection timers.
- **Cursor pagination** — `created_at < before`, stable while new rows arrive, index-backed.
- **Optimistic UI** — show locally, reconcile with the server echo using `client_msg_id`.
- **Exponential backoff + jitter** — growing retry delay with randomness to avoid a reconnect storm.
- **Graceful drain** — stop accepting, close sockets deliberately, finish in-flight work (15s).
- **Actor-style concurrency** — one `asyncio.Task` owns mutable state; everything else talks to it through an `asyncio.Queue` and awaits a `Future`.
- **Asyncio event loop** — single-threaded cooperative scheduling; no data races on state touched only by the loop.

## 30-second end-to-end trace

Alice signs in → JWT in sessionStorage → Home lists her groups → she opens group G → app loads group detail + last 50 messages → opens WS with `?token=` through `:8080` → a server checks membership (close 4403 if not a member), registers her in G's room, sends `presence` + `server` frames → she types "hi": pending bubble appears, frame goes over WS → the server saves to `messages`, publishes `group:G` → every server's subscriber forwards it → their Hub broadcasts → Alice's echo replaces the pending bubble, Bob's screen shows the message → presence/typing ride the same channel → if Alice's socket drops, she reconnects with backoff through the balancer, flushes the outbox, and backfills history.
