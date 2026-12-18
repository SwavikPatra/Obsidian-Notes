# TripSquad System Design: Interview Revision Notes

  

*The master note: how to explain the whole system in a structured way. Use it with the feature notes (activity, background jobs, groups, itinerary, connectors, polls, profile, search) for deep dives.*

  

## 1. How to deliver this answer

  

Always use a **funnel**: start wide, then zoom in only where the interviewer pulls.

  

1. **Product frame** (one sentence): what the app is and who it is for.

2. **Shape of the system** (one sentence): client, API, data stores, realtime.

3. **Offer depth**: "I can go deeper on money splits, the storage connectors, or the realtime layer." Let them choose. It turns a monologue into a conversation and steers toward your strongest material.

  

**Rules**

  

- Start with the **problem the design solves**, not with "I used Gin and Postgres".

- Speak in **decisions and trade-offs**: every "I chose X" carries a "because Y, at the cost of Z".

- Do **not invent numbers** (users, QPS). It is a personal project. Quantify your reasoning instead: "fan-out is O(members) per event, so it breaks around hundreds of members per group."

- Volunteer weaknesses **before** they are found, with the fix already named.

- If they interrupt with questions, good. That is the real interview.

  

## 2. The 30-second version

  

> TripSquad is a mobile group-trip-planning app: an Expo / React Native client, a Go REST API, and Postgres, with WebSockets for chat and live location.

>

> It is a **modular monolith**: a layered handler → service → repository backend, where cross-cutting concerns are middleware. One default-deny JWT middleware enforces auth and a 15-minute access token is paired with a rotating, hashed 30-day refresh token, so a stolen session can be killed without a per-request blacklist lookup. Every authenticated 2xx/3xx mutation is automatically recorded in an activity log with notification fan-out, so features do not each reimplement auth or logging.

>

> The two pieces I am proudest of are the **money-split ledger**, where pairwise balances are *derived* from shares and confirmed repayments instead of stored, and the **media-connector layer**, a provider-agnostic adapter where a new cloud-storage provider is a database row, not new code. I can walk through either, or the realtime layer.

  

*(Correction anchors: `Backend/internal/services/jwt_service.go:18`, `Backend/internal/repositories/refresh_token_repository.go:23,77-140`, `Backend/internal/middleware/activity.go:87-99`.)*

  

## 3. The 2-minute version

  

Use this for a straight "walk me through your project."

  

**Product.** A group plans a trip together: members, chat, polls, itinerary, shared expenses with settlement, live location during the trip, and photos pulled from cloud storage.

  

**Shape.** One Go binary, one Postgres, one S3-compatible store. Handlers parse, services decide, repositories touch SQL, all wired by hand in `main.go` with no DI framework.

  

**Four things cut across every feature:**

  

1. **Auth:** one default-deny JWT middleware with an explicit public-route allowlist. Access JWTs live 15 minutes; a 32-byte opaque refresh token is stored only as SHA-256, rotates on every use, and revokes its whole family on replay. Web keeps both in HttpOnly cookies; native keeps the access JWT in AsyncStorage and the refresh token in SecureStore. Google login uses authorization code + backend PKCE **and** a client-bound PKCE on the last hop; the JWT never travels in a URL — a short-lived single-use code is deep-linked instead.

2. **RBAC:** three group roles enforced in the service layer, with a partial unique index so the database can never hold two super-admins.

3. **Realtime:** two in-process WebSocket hubs using the actor pattern: a single goroutine owns the client map through channels, with a mutex guarding concurrent registration and broadcast.

4. **Audit:** a global middleware records every authenticated 2xx/3xx mutation as an activity row and, for flagged routes, creates notifications in the same transaction.

  

*(Correction anchors: `Backend/internal/middleware/auth.go:13-43`, `Backend/internal/repositories/refresh_token_repository.go:37-49,77-140`, `Backend/internal/middleware/auth_cookie.go:13-34`, `Frontend/services/token-storage.ts:5-32`, `Backend/internal/handlers/google_auth_handler.go:90-98`, `Backend/internal/services/chat_service.go:58,71-108`, `Backend/internal/websocket/hub.go:69-70,84-97`, `Backend/internal/middleware/activity.go:87-133`.)*

  

**Data choices worth noting.** Money is never a mutable balance. The pair balance is derived on read from split shares minus repayments, so no ledger row can disagree with reality. Photo downloads stream through our API so receiver permissions stay enforceable.

  

**Honest state.** It is single-node by design today: hubs are in-process and there is no job queue. I know exactly what changes to scale: Redis pub/sub behind the hub broadcast, a job runner for the cleanup tickers, and sticky sessions until then.

  

## 4. The 5-minute walkthrough

  

### Architecture (say it top to bottom)

  

```text

Expo / React Native app (expo-router, authenticatedFetch + single-flight

| silent refresh, expo-web-browser for OAuth, deep links)

| HTTPS (15-min JWT / HttpOnly cookies) WSS

v v

Go API (Gin, :8080)

middleware: CORS -> Logger/Recovery -> Auth (default-deny + allowlist)

-> Activity (after handler, authenticated mutations only)

layers: routes -> handlers (parse) -> services (decide) -> repositories (raw SQL)

goroutines: chat hub, location hub, 2 purge tickers, location cleanup ticker

|

+--> PostgreSQL (34 SQL migrations, UUID PKs, JSONB, pgcrypto)

+--> S3 / R2 (profile pictures, group avatars)

+--> OAuth providers (Google login + Drive, others via DB config)

```

  

*(Correction anchors: `Backend/cmd/server/main.go:153-169`, `Backend/database/migrator.go:32,67` — the migrator keys on the full filename, so 34 SQL files count as 34 versions, including duplicate-numbered 007/009/012.)*

  

### The walkthrough script, in order

  

1. **Client.** Expo with expo-router. Every authenticated call goes through one `authenticatedFetch` (or `apiFetch`), which does one silent refresh and one retry on a 401. Images go through a backend proxy. OAuth opens in `expo-web-browser` and returns by a `tripsquad://` deep link.

2. **Edge of the server.** Four middleware layers: CORS, Logger/Recovery, auth, then activity. Auth is default-deny: everything is private except an explicit allowlist — signup, signin, refresh, logout, OAuth callbacks, invite preview, health, image proxy and the chat WebSocket. The activity middleware runs *after* the handler, records only authenticated 2xx/3xx mutations, and skips auth, health, proxy, WebSocket, notification and high-frequency location-poll routes.

3. **Layers.** Handlers parse and validate. Services hold business rules (RBAC, expiry, permissions). Repositories own all SQL. Manual wiring, deliberately.

4. **Data.** Postgres only. 34 numbered SQL migrations with a custom migrator. UUID primary keys. Connector user tokens are encrypted at rest with pgcrypto; provider client secrets are still plaintext in the DB (named debt below).

5. **Realtime.** Two hubs using the Go channel / actor idiom. One goroutine owns the client map and mutates it through channels; a mutex also protects concurrent registration/broadcast. Per-connection pumps send a 54-second ping to beat the 60-second idle timeout.

6. **Background.** Five goroutines total: two purge tickers (OAuth state, refresh tokens), one location cleanup, two hub loops. The work is idempotent, so it is safe to duplicate per node.

7. **The interesting parts.** Point to the signature decisions (section 7) and offer a deep dive.

  

## 5. Tech stack and why

  

| Layer | Choice | Why, and the cost |

| --- | --- | --- |

| API | **Go + Gin** | Static typing, easy concurrency for hubs and tickers, small binary. Cost: no ORM magic, verbose handlers. |

| Data access | **`lib/pq` raw SQL, hand-written repositories** | Full control of queries, locks, and indexes, which the money redesign needed. Cost: SQL lives in Go files and N+1s are easy to write (I found several). |

| Database | **PostgreSQL** | UUIDs, JSONB, partial unique indexes, advisory locks, pgcrypto, and real transactions across features. One store keeps consistency simple. |

| Auth | **HS256 JWT (15 min) + bcrypt + rotating refresh tokens, default-deny middleware** | Stateless access with a small blast radius; refresh rows (SHA-256 hashes, 30-day sliding expiry, reuse detection) carry revocation, so the jti blocklist is gone. Cost: a refresh table, rotation logic, and an unavoidable ≤15-minute window where a logged-out access JWT still works. (`jwt_service.go:18`, `refresh_token_repository.go:23,77-140`, `migrations/030_drop_revoked_tokens.sql:5`) |

| Social login | **Google OIDC, authorization code + PKCE (server and client)** | Secret stays server-side; state, nonce, both verifiers are checked server-side; the JWT never appears in a URL. Cost: two extra round trips per login; the provider client secret is still plaintext in DB. (`google_auth_handler.go:90-98`, `auth_account_repository.go:122-128`) |

| Realtime | **gorilla/websocket, in-process hubs** | Zero extra infrastructure. Cost: state is per process, so it is single-node. |

| Storage | **S3 API (S3, R2, or MinIO via an endpoint setting)** | Standard, swappable. Public-read for avatars. |

| Crypto at rest | **pgcrypto `PGP_SYM_ENCRYPT`** | Key stays in one environment variable, encryption happens in SQL. Cost: a DB round trip per decrypt (cached on the credential struct). Applies to connector user tokens, not to provider client secrets today. |

| Client | **Expo / React Native + expo-router** | One codebase for iOS, Android, and web, with file-based routing and a clean OAuth loop. |

| Migrations | **34 numbered SQL files + custom migrator** | Reviewable history, no ORM lock-in. |

  

## 6. Domain modules in one line each

  

- **Auth:** email/password and Google login, 15-minute access JWTs, rotating hashed refresh tokens with family revocation, client-PKCE-bound single-use session codes.

- **Groups and RBAC:** three roles; join requests share one table with 24-hour expiry, while invites are plain group-ID links with no invite table or expiry; a partial unique index guarantees at most one super-admin. (`migrations/011_add_expires_to_requests.sql:3`, `routes/invite_routes.go:12-22`, `services/group_service.go:334-344`)

- **Chat:** room-based WebSocket hub with typing indicators; messages stored in Postgres and served paginated.

- **Polls:** options and votes with expiry, change-vote toggle, and member-added options.

- **Money split:** equal, custom, and percent shares; derived pairwise balances; repayment request and confirm; settlement netting.

- **Itinerary:** per-day activities, editable by the author or an admin.

- **Activity and notifications:** global middleware turns every authenticated 2xx/3xx mutation into an audit row, with same-transaction notification fan-out.

- **Media connectors:** OAuth into Google Drive (or any DB-configured provider), one folder per group, receivers browse and download.

- **Location sharing:** session start and stop with TTL cleanup, presence broadcast over the location hub.

- **Search:** users and groups via `ILIKE` (email/username for users, name for groups), capped at 10 each, with emails returned.

- **Profile:** username handles, `COALESCE(username, name, email)` for display names, DiceBear or S3 avatars, image proxy.

  

## 7. Signature design decisions (deep-dive stories)

  

Pick one or two based on the interviewer: **data** → money split, **extensibility** → connectors, **platform** → middleware, **security** → login flow.

  

### 7.1 Money split: derived balances, not a ledger table

  

- **Problem:** the naive design writes a debt row on every split payment. Balances drift, rows need merging, and repayments double-count.

- **Decision:** balances are **derived**. For a pair (A, B): A's shares in splits B paid, minus B's shares in splits A paid, minus confirmed B→A repayments, plus confirmed A→B repayments. Computed with scalar subqueries at read time. Split payments consume no rows. (`repositories/split_repository.go:230-271,280-390`)

- **Safety:** recalculations run under `FOR UPDATE` on the split row plus a pair-level advisory lock (`pg_advisory_xact_lock`). Payments are verified *inside the transaction* at insert time so a payment cannot overpay then; confirm/reject are single guarded `UPDATE ... WHERE status = 'pending'`, so a replay cannot double-credit — but confirmation deliberately does **not** re-check the balance, and an overpaying confirmation simply leaves a negative balance, which is valid by design. (`repositories/split_repository.go:190,404-418`, `services/split_service.go:196-199`)

- **Bonus:** settle-up computes a netting list with one positive row per pair, so the frontend needed no changes when the backend was redesigned.

- **Trade-offs:** reads pay several subqueries (fine at trip scale). Money is `int64` paise end to end; the JSON layer parses the major-unit wire format as raw text and rejects more than two decimal places, so no float conversion ever touches an amount. The old debt table was dropped outright because there was no real user data, which would not be acceptable in production.

  

### 7.2 Media connectors: adapter interface + config-driven providers

  

- **Problem:** support several cloud-storage providers without one codebase per provider.

- **Decision:** a Go interface (`ICloudStorageAdapter`) covers auth, folders, and files. A factory returns a registered **custom adapter** if one exists (Google Drive has one for its multipart upload and query escaping), or falls back to a **generic REST adapter** driven by a JSONB `endpoints_config` column. **New provider = one INSERT, no deploy.** (`connectors/adapter.go:72`, `connectors/factory.go:15-47`, `connectors/generic_adapter.go:38-74`, `connectors/google_drive.go:19`)

- **Token lifecycle:** connector user tokens are encrypted with pgcrypto. Before every provider call, `EnsureFresh` refreshes if expiry is within 60 seconds. OAuth `state` is single-use (transaction + `FOR UPDATE` + delete) with a 5-minute TTL. (`connectors/token_service.go:111-119`, `services/connector_service.go:216`, `repositories/oauth_state_repository.go:71-88`)

- **Access model:** one connector per (group, sender). Receivers get `view` or `download` rows. Downloads stream through our API, so permissions stay enforceable and provider links are never handed out.

- **Trade-off:** receivers use the **sender's** token. Simple, but if the sender disconnects, the folder stops working. The disconnect response lists affected groups so the UI can warn. Second debt: the provider client secret in `client_secret_encrypted` is plaintext despite the name.

  

### 7.3 Platform: cross-cutting behavior as middleware

  

- **Auth:** one default-deny middleware, now paired with rotating refresh tokens. New endpoints are private by default, which is the correct failure mode; the allowlist explicitly includes `/auth/refresh` and `/auth/logout` so an expired access JWT cannot trap a client.

- **Activity and notifications:** a middleware runs *after* the handler and records authenticated 2xx/3xx mutations keyed by route template (`POST /groups/:id/splits` → entity, action, notify), with a generic fallback. Notification fan-out is in the **same transaction** as the activity row, so you never get one without the other. (`repositories/activity_repository.go:23-64`)

- **Honest caveats:** the route map must stay in sync with route registration — today six connector keys omit the `/api` prefix and silently fall through to the generic fallback (the routes are mounted under `/api`). Recording is synchronous: failures are swallowed so the request never fails, but it adds latency. "Non-blocking" means error-isolated, not asynchronous. (`middleware/activity.go:74-79`, `cmd/server/main.go:181`)

- **Lesson:** middleware is the right start for cross-cutting concerns. The failure mode is configuration drift, so I would add a startup check that every map key matches a registered route.

  

### 7.4 Security: login without a JWT in a URL

  

- **Flow:** the app generates a PKCE verifier and sends only its S256 challenge to the API. The API stores `state`, the backend↔Google `code_verifier`, a `nonce` and the client challenge (10-minute login-state TTL), then sends the user to Google. The server callback verifies everything (issuer, audience, expiry, verified email, nonce), binds the client challenge to a **2-minute single-use session code**, and the app exchanges that code **together with the original verifier** for an access + refresh pair via a POST. A wrong verifier fails without consuming the code. (`google_oauth_service.go:85-121,203-212`, `handlers/google_auth_handler.go:90-98`, `repositories/auth_account_repository.go:122-128,154-164`, `Frontend/services/google-pkce.ts:19-30`)

- **Principles:** the client secret never leaves the backend (but is stored plaintext in the DB — named debt). The JWT is never in a redirect URL. Google accounts never auto-link to password accounts (account-takeover protection): Google users simply have no password hash. (`google_oauth_service.go:375-402`, `migrations/020_google_oauth_login.sql:6`)

- **Trade-off:** two extra round trips and a verifier that must survive the OAuth redirect (sessionStorage on web, AsyncStorage on native), for a much smaller interception surface.

  

## 8. Cross-cutting concerns

  

| Concern | How it is done |

| --- | --- |

| Authentication | Global default-deny JWT middleware plus an explicit public allowlist; 15-minute access JWT + rotating, hashed refresh tokens with family-wide reuse detection |

| Authorization | Service-layer RBAC for groups; sender and access-row checks for connectors; author-or-admin for itinerary; a DB partial index backstops the super-admin rule |

| Data integrity | Transactions on multi-write paths; advisory locks for pair serialization; `ON CONFLICT` for idempotent joins |

| Audit | Global activity middleware; append-only `activities`, mutable `notifications` (read flags are updated) |

| Secrets | Environment variables; connector tokens encrypted at rest with pgcrypto; provider `client_secret_encrypted` is still plaintext (named debt) |

| Validation | Binding in handlers; format checks in services (usernames, dates) |

| Pagination | `LIMIT` with clamps; no cursors yet |

| Realtime | Per-group WebSocket rooms; actor-style hubs with channel-owned state and a mutex; typing and presence events; 54-second pings |

| Background work | Five goroutines, idempotent, all single-node |

| Schema evolution | 34 numbered SQL migrations with a custom migrator |

  

## 9. Honest weaknesses and the scaling plan

  

Say these first, each with its fix.

  

1. **Single-node realtime.** Hubs are in-process, so two replicas split chat and location rooms. *Fix:* sticky sessions now, then Redis pub/sub behind the hub broadcast.

2. **No job queue and no graceful shutdown.** Five goroutines, no retries or metrics, and no signal handling. *Fix:* run each job once at boot, wire `signal.NotifyContext` and `server.Shutdown`, and add a small queue (asynq) for jobs that need retries.

3. **Search is `ILIKE '%q%'` on email/username and group name.** Unescaped wildcards, no trigram index, sequential scans, and it returns emails to any logged-in user. *Fix:* escape patterns, add a `pg_trgm` GIN index, return username and name only, and scope results. (`services/search_service.go:61,105-111`)

4. **No payment idempotency key.** A timed-out `RecordPaymentChecked` retry can create a duplicate pending request; confirmation is guarded against replay, but the request itself is not deduplicated. *Fix:* a client-supplied key with a unique constraint.

5. **N+1 queries and no cursor pagination.** Group roles, poll voters and notification fan-out are O(members) or O(rows); search batches pending requests but still issues per-result role/count queries. *Fix:* batch joins, cursor pagination, and an async worker for large groups. (`services/search_service.go:72,78-79`)

6. **Security gaps in specific features.** The public image proxy is an SSRF risk (`routes/user.go:35-66`), the connector callback page interpolates the deep link unescaped into a meta-refresh attribute (`handlers/connector_handler.go:578-596`), chat history has no membership check (`handlers/chat_handler.go:82-100`), provider client secrets are plaintext, and the poll vote path still has a check-then-act pattern (`repositories/poll_repository.go:342-395`). *Fix:* allow-list the proxy, escape the callback output, enforce membership checks centrally, encrypt provider secrets with pgcrypto, and lock the poll row inside the transaction with `ON CONFLICT` as the final arbiter.

7. **Auth hardening still missing.** No rate limiting on signin/refresh/Google endpoints (`RATE_LIMITER_PLAN.md:3`), `JWT_SECRET` has a hardcoded development fallback (`services/jwt_service.go:26-31`), and an access JWT remains valid for up to 15 minutes after logout because validation is stateless. *Fix:* implement the two-tier limiter, fail startup on an unset secret in production, and check refresh-family revocation in the middleware (or keep a short-lived jti denylist until expiry).

8. **Test coverage is narrow.** Money parsing, split math and repository money paths have table-driven tests, and `go build`, `go vet` and `go test` are clean, but most service and handler flows are still verified manually end to end. *Next:* broaden service tests against a real Postgres and add a CI migration check.

9. **Audit map can drift.** Six connector keys currently miss the `/api` prefix and fall through to generic metadata. *Fix:* a startup assertion that map keys match registered routes.

10. **Minor client/server mismatch.** The client validates a 6-character password minimum while the server requires 8. *Fix:* validate 8 on the client too. (`Frontend/services/auth.ts:43-45`, `Backend/internal/dto/auth_dto.go:8`)

  

**Scaling narrative (if asked):** stateless API behind a load balancer → sticky sessions for WebSockets → Redis pub/sub for cross-node broadcast → Postgres read replicas for feeds → a queue for background jobs → S3 and a CDN for media. The **order** matters more than the list. Do the hub bus first, because it is a correctness problem, not just a performance one.

  

## 10. Follow-up questions

  

**Why a monolith instead of microservices?** One team, one deployable, and transactions that span features (activity plus notifications, payment check plus insert). I kept the boundaries clean at the layer level, and the connector adapter interface proves a service could be extracted later without rewriting callers.

  

**How do you authenticate, and where is the token kept?** Login/signup/Google exchange return a 15-minute HS256 access JWT and a 32-byte opaque refresh token stored only as SHA-256 in `refresh_tokens`. Web uses two HttpOnly cookies (access at `/`, refresh scoped to `/auth`); native keeps the access JWT in AsyncStorage and the refresh in expo-secure-store. On any 401 outside `/auth`, one shared `refreshSession()` rotates the pair and retries the request once. The Google flow never puts the JWT in a URL — a 2-minute single-use, client-PKCE-bound code is deep-linked instead. (`jwt_service.go:18`, `refresh_token_repository.go:37-49,77-140`, `middleware/auth_cookie.go:13-34`, `Frontend/services/token-storage.ts:5-32`, `Frontend/constants/api.ts:81-122`)

  

**How do you handle authorization?** Three layers: middleware for authentication, service-layer RBAC for groups (with a database backstop for super-admin), and per-resource ownership checks elsewhere. Because auth is default-deny, new endpoints are private until someone deliberately opens them.

  

**How do you prevent double-spending in payments?** One transaction: take the pair advisory lock, recompute the derived balance, reject if the payment exceeds it, then insert. Confirm and reject are single guarded updates, so replays cannot double-credit; confirmation intentionally does not re-validate the balance, so an overpay leaves a negative balance rather than an error. (`repositories/split_repository.go:404-418`, `services/split_service.go:196-199`)

  

**How does realtime work, and what if users are on different servers?** Today there is one server with actor-pattern hubs: one goroutine owns the client map and mutates it through channels, with a mutex protecting concurrent broadcast. Two servers would split rooms. The fix is sticky sessions plus Redis pub/sub behind broadcast.

  

**How do you keep the activity log from slowing requests?** It runs after the handler, failures are swallowed, and notifications commit atomically with the activity row. The honest trade-off is that the write is synchronous. If it mattered, I would move to an outbox plus a worker.

  

**How do you add a new third-party provider?** Insert a row into `oauth_providers` with the endpoint config (methods, paths, field maps). The generic adapter handles auth, folders, and files. Only providers with unusual flows need a custom adapter registered in the factory.

  

**How would you test this?** Service-layer table-driven tests against a real Postgres (for example testcontainers), because most bugs here were data-model bugs (constraints, order-dependent branches, races), plus one end-to-end script per feature flow.

  

**What is the hardest bug you fixed?** The money-split redesign. Split payments used to mutate a debt table, causing drift and double counting. The root cause was storing derived state. The fix was deriving balances on read and locking on write.

  

**What would you do differently?** Encrypted provider secrets from day one, cursor pagination and trigram search before they hurt, pointer fields for consistent partial-update semantics across endpoints, an idempotency key on record-payment, and membership checks enforced in one place instead of per method.

  

**Which feature has the best "I found my own bug" story?** Polls: the vote path still calls `HasUserVoted` outside the transaction — a classic check-then-act race — while the `UNIQUE(poll_id, user_id, option_id)` constraint is the database backstop. The full fix is a `FOR UPDATE` on the poll row plus `ON CONFLICT` on insert. (`repositories/poll_repository.go:342-395`, `migrations/009_create_polls_tables.sql:44`)

  

## 11. Memory hooks and cheat sheet

  

**One line per layer (anchors the 30-second version)**

  

- **Client:** Expo, one fetch wrapper with single-flight silent refresh, deep links return OAuth.

- **Edge:** CORS → Logger/Recovery → default-deny JWT → activity after the handler.

- **Core:** handlers parse, services decide, repositories own SQL, manual wiring.

- **Data:** one Postgres: 34 migrations, UUID keys, JSONB, partial unique indexes, advisory locks, pgcrypto.

- **Realtime:** two actor hubs in-process with channel-owned state plus a mutex, 54-second pings.

- **Background:** five goroutines, idempotent, single-node by design.

- **Jewels:** derived money balances, config-driven connector adapters, single-use login codes with client PKCE, rotating refresh tokens with reuse detection.

- **Debt:** no payment idempotency key, `ILIKE` search, N+1s, plaintext provider secret, no rate limiting, narrow test coverage, each with a named fix.

  

**Numbers worth remembering**

  

- 3 roles, one super-admin per group (DB-enforced).

- 24-hour join-request expiry; invites are plain group links with no expiry.

- 5-minute connector OAuth state, 10-minute login state, 2-minute session code.

- 15-minute access JWT, 30-day sliding refresh token, SHA-256 hash stored, 32 random bytes.

- 60-second connector token refresh window, 5-minute file-list cache.

- 54-second WebSocket ping against a 60-second timeout.

- 5 goroutines, 15 connector routes, 34 migrations.

- Search: 10 users and 10 groups per query.

  

**Patterns to name-drop** Actor pattern, adapter plus factory, derive-don't-store, default-deny, defense in depth (service check plus DB constraint), check-then-act race, fan-out on write, refresh rotation with reuse detection, client-bound PKCE, outbox (as the upgrade path), idempotent jobs.

  

**Closing line:** *"It is a deliberately simple, single-node modular monolith with strong choices where correctness matters: derived money, DB-backed invariants, hashed rotating sessions and safe login. I know its weak points, and I know the order I would fix them in."*