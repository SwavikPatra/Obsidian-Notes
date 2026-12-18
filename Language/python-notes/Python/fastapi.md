---
tags: [python, fastapi, backend, interview]
status: learning
last-reviewed: 2026-11-05
---
---

## title: FastAPI aliases: [FastAPI Interview Notes] tags: [python, fastapi, backend, interview] status: learning created: 2026-11-05 last-reviewed: 2026-12-16

# FastAPI

Covers days 9-19 of [[20-day-study-plan]]. Write the matching piece in the TripSquad AI service as you read each section.

> [!abstract] Map of this note
> 
> 1. [[#1. Basics and Pydantic]]
> 2. [[#2. Responses, errors, pagination, uploads]]
> 3. [[#3. Structuring the app with APIRouter]]
> 4. [[#4. Dependency injection (Depends)]]
> 5. [[#5. Sync vs async, middleware, lifespan]]
> 6. [[#6. Database layer]]
> 7. [[#7. Authentication]]
> 8. [[#8. Testing]]
> 9. [[#9. Redis, Celery, background work]]
> 10. [[#10. WebSockets and streaming]]
> 11. [[#11. Production readiness]]
> 12. [[#12. Calling other services reliably]]
> 13. [[#Interview questions]]

## 1. Basics and Pydantic

FastAPI = **Starlette** (the ASGI web layer: routing, requests, responses) + **Pydantic** (validation) + type hints. **ASGI** is the async successor to WSGI: it lets a Python web app handle many requests concurrently and also supports WebSockets. The type hints you write do triple duty: they validate input, parse it into Python objects, and generate the auto docs at `/docs`.

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class TripIn(BaseModel):
    name: str = Field(min_length=1)       # validation rules live on the model
    days: int = Field(gt=0, le=30)

@app.post("/trips", status_code=201)
async def create_trip(trip: TripIn):      # body parsed + validated from the type hint
    return {"name": trip.name}
```

- **Params:** FastAPI decides where each argument comes from by its shape. Path (`/trips/{id}`) if the name appears in the URL, query (`?page=2`) for simple types with defaults, and body (JSON) for a Pydantic model.
- **Pydantic v2:** `Field(...)` constraints, `@field_validator` (check one field), `@model_validator` (check fields together), and nested models. Its core is written in Rust, which is part of why it is fast.
- **422:** if input fails validation, FastAPI never calls your function. It raises `RequestValidationError` and returns 422 with a list of which fields failed and why, so you don't hand-write input checks.
- **Docs:** `/docs` (Swagger UI) and `/redoc` are generated from your type hints and models, so they stay in sync with the code for free.

## 2. Responses, errors, pagination, uploads

- `response_model=TripOut` filters and validates what you return. Example: your DB object has a `password_hash`, but `TripOut`/`UserOut` doesn't, so it never leaks.
- Set `status_code` on the decorator (201 for created, 204 for no content). Raise `HTTPException(status_code=404, detail="...")` to return an error from anywhere in your code.
- Custom handlers: `@app.exception_handler(MyError)` turns your own exception classes into proper HTTP responses, so business code can just `raise` instead of building responses.

**Pagination:** list endpoints should never return everything. Take `limit` and `offset` as query params, with sane bounds.

```python
from fastapi import Query

@app.get("/trips")
async def list_trips(
    limit: int = Query(20, ge=1, le=100),   # cap it so nobody asks for a million rows
    offset: int = Query(0, ge=0),
):
    ...  # SELECT ... ORDER BY id LIMIT :limit OFFSET :offset  (always ORDER BY something stable)
```

- **Offset** pagination is simple, but the DB still has to skip all earlier rows, so it gets slow on big tables. **Cursor** (keyset) pagination ("give me rows after id X") stays fast. Know both names; use offset in an interview unless asked for more.
- Without a stable `ORDER BY`, pages can repeat or skip rows, because the DB is free to return rows in any order.

**File upload:** type the parameter as `UploadFile` (needs the `python-multipart` package).

```python
from fastapi import UploadFile

@app.post("/upload")
async def upload(file: UploadFile):
    data = await file.read()          # fine for small files; stream/chunk big ones
    return {"name": file.filename, "size": len(data)}
```

## 3. Structuring the app with APIRouter

> [!question] Likely interview question _"How do you structure a FastAPI project?"_ Split routes into modules with `APIRouter`, then plug them into the main app. One giant `main.py` stops being readable fast.

```python
# routers/trips.py
from fastapi import APIRouter

router = APIRouter(prefix="/trips", tags=["trips"])   # prefix saves repeating "/trips"; tags group the docs

@router.get("/{trip_id}")
async def get_trip(trip_id: int): ...

# main.py
from routers import trips
app.include_router(trips.router)
```

A common layout, kept simple: `routers/` (endpoints), `schemas/` (Pydantic models), `models/` (DB tables), `services/` (business logic), `deps.py` (dependencies), `main.py`. The idea is that endpoints stay thin (parse input, call a service, return output) and the real logic lives in services, which makes it easy to test.

## 4. Dependency injection (`Depends`)

FastAPI's core idea: instead of creating things inside your endpoint, you **declare what the endpoint needs** and FastAPI builds it and passes it in. Think of a restaurant order: you say "I need a DB session" and the kitchen (FastAPI) handles making and cleaning it. Use it for DB sessions, config, the current user, shared HTTP clients.

```python
from typing import Annotated
from fastapi import Depends

async def get_db():
    async with SessionLocal() as session:   # setup
        yield session                        # injected into the endpoint
    # cleanup runs after the endpoint finishes

@app.get("/trips/{trip_id}")
async def get_trip(trip_id: int, db: Annotated[AsyncSession, Depends(get_db)]):
    ...
```

- Dependencies with `yield` give setup + cleanup (like a context manager), so the session always gets closed, even if the endpoint errors.
- Dependencies can depend on other dependencies. For example, `get_current_user` depends on a token dependency, and `require_admin` depends on `get_current_user`. This chaining is how you apply auth and role checks cleanly.
- Why it matters: your endpoint code never imports a global DB or user, so in tests you can swap them out (see [[#8. Testing]]).

## 5. Sync vs async, middleware, lifespan

**`def` vs `async def` endpoints** (see [[python-concurrency]]). The **event loop** is a single thread that juggles many requests by switching whenever one is waiting (on the DB, network, etc.). That only works if everything running on it cooperates:

- `async def` runs on the event loop. It must only `await` non-blocking calls.
- Plain `def` runs in a separate threadpool, so blocking code is safe there and won't freeze other requests.

```python
# FINE: plain def runs in a threadpool thread, so blocking is OK
@app.get("/a")
def a():
    time.sleep(1)

# BAD: blocking call inside async def freezes the event loop for EVERY request
@app.get("/b_bad")
async def b_bad():
    time.sleep(1)

# GOOD: non-blocking wait lets other requests run meanwhile
@app.get("/b_good")
async def b_good():
    await asyncio.sleep(1)
```

Rule of thumb: use `async def` only if your libraries are async too (httpx, async SQLAlchemy). If you call a blocking library (like `requests` or a sync DB driver), use plain `def`.

**Middleware:** code that wraps every request (request ID, timing, logging). Use middleware for cross-cutting concerns that apply to everything; use `Depends` for things specific to certain endpoints.

```python
@app.middleware("http")
async def timing(request, call_next):
    start = time.perf_counter()
    response = await call_next(request)                              # run the endpoint
    response.headers["X-Process-Time"] = str(time.perf_counter() - start)
    return response
```

**Lifespan:** run code once at app startup and shutdown. Typical use: create a shared HTTP client or connection pool once, instead of per request, and close it cleanly on exit.

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app):
    app.state.http = httpx.AsyncClient(timeout=5)   # startup
    yield
    await app.state.http.aclose()                   # shutdown

app = FastAPI(lifespan=lifespan)
```

> [!note] Old tutorials Older guides use `@app.on_event("startup")` and `("shutdown")`. Those are deprecated; `lifespan` replaces them.

`BackgroundTasks` runs a function after the response is sent, in the same process (good for e.g. sending a welcome email without making the user wait). It is not durable: if the process dies, the task is lost.

## 6. Database layer

- **SQLAlchemy 2.0 async:** `create_async_engine` (the connection pool), `async_sessionmaker` (a factory for sessions), `AsyncSession` (one unit of work). Use one session per request, handed out by a `yield` dependency.
- **Transactions:** a group of DB changes that succeed or fail together. Commit on success, rollback on error, and keep them short so you don't hold locks longer than needed.
- **N+1 problem:** you load a list of 50 trips (1 query), then touching `trip.stops` on each fires 50 more queries (N). Fix with eager loading (`selectinload` / `joinedload`), which fetches related rows up front. In async code, lazy loading usually raises an error, so you must eager load anyway.
- **Alembic:** schema migrations, i.e. version control for your DB tables (`alembic revision --autogenerate`, `alembic upgrade head`). Without it, changing a model means hand-editing production tables.

> [!bug] Async gotcha Create the sessionmaker with `expire_on_commit=False`. By default, after `commit()` SQLAlchemy marks objects as expired, so touching an attribute tries to reload it from the DB, which fails in async code.
> 
> ```python
> SessionLocal = async_sessionmaker(engine, expire_on_commit=False)
> ```

## 7. Authentication

- **JWT:** a signed token in three parts, header.payload.signature. The signature proves it wasn't tampered with; the payload is only base64-encoded, not encrypted, so anyone can read it. Never put secrets in it.
- **Decode safely:** always set an `exp` (expiry) claim, and pass the allowed algorithms explicitly when decoding, e.g. `jwt.decode(token, key, algorithms=["HS256"])`. Never let the token's own header decide the algorithm, or an attacker can pick a weak one.
- **Access + refresh tokens:** a short-lived access token (minutes) limits damage if stolen; a longer-lived refresh token gets new access tokens without a re-login.
- **Where to store the token:** an httpOnly cookie can't be read by JavaScript, so it is safer against XSS than `localStorage`, but cookies bring CSRF risk, so set `SameSite` (and `Secure`). Know the tradeoff; both answers are acceptable if you can explain them.
- **Passwords:** store a slow salted hash (bcrypt or argon2), never plain text or a fast hash like SHA-256. Older tutorials use `passlib`; newer ones use argon2 (e.g. `pwdlib`) or `bcrypt` directly.
- **OAuth2 password flow:** `OAuth2PasswordBearer` extracts the bearer token from the request, plus a dependency that decodes it and returns the user.
- **Roles:** a dependency like `require_role("admin")` that raises 403 if the user lacks the role.
- **Service-to-service (Go -> AI service):** a shared secret in a header, or a signed token, checked in a dependency. Never expose the AI service publicly.

## 8. Testing

- `TestClient` for simple tests; `httpx.AsyncClient` with `ASGITransport` for async tests. Both call your app in-process, with no real server needed.
- **Fake dependencies:** this is the payoff of `Depends`.

```python
app.dependency_overrides[get_db] = fake_db     # swap the real DB or LLM call for a fake in tests
```

- Use a separate test database with fixtures that create tables and roll back state after each test, so tests don't affect each other.
- Mock external APIs (LLM, payment) because they are slow, cost money and are non-deterministic. Don't mock your own DB layer if you can use a real test DB, since mocks can hide real query bugs.

> [!bug] Lifespan in tests `httpx.AsyncClient` with `ASGITransport` does **not** run lifespan startup/shutdown, so anything created there (like `app.state.http`) won't exist. `TestClient` used as a context manager (`with TestClient(app) as client:`) does run it.

## 9. Redis, Celery, background work

- **Caching (cache-aside):** read the cache first; on a miss, load from DB and store the result with a **TTL** (time-to-live, i.e. auto-expiry). Delete or update the cached value on writes, or readers see stale data. See [[rate-limiting]] for Redis counters too.
- **Celery:** a task queue. Your API drops a job on a **broker** (Redis/RabbitMQ), separate **worker** processes pick it up, with retries, and results can be saved in a result backend. It survives API restarts, unlike `BackgroundTasks`.
- **Idempotency:** a retried task may run twice, so running it twice must be safe. Example: "charge the card" twice is a disaster, so use an idempotency key to detect repeats. See [[notification-system]].
- **Which to use:** `BackgroundTasks` for tiny, non-critical follow-ups; Celery (or another queue) for durable, retryable, long jobs.
- **Job pattern:** for slow work, `POST /jobs` returns `202 Accepted` plus a job ID right away; the client polls `GET /jobs/{id}` for the status.

## 10. WebSockets and streaming

- `@app.websocket("/ws")` gives a two-way, long-lived connection (chat, live updates); track connected clients in a manager object.
- **Handle disconnects:** catch `WebSocketDisconnect` and remove the client from your manager, or dead connections pile up.

```python
from fastapi import WebSocket, WebSocketDisconnect

@app.websocket("/ws")
async def ws(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            msg = await websocket.receive_text()
            await websocket.send_text(f"echo: {msg}")
    except WebSocketDisconnect:
        pass  # remove this client from your connection manager here
```

- For **one-way** server-to-client streams, use `StreamingResponse` with an async generator, or Server-Sent Events (SSE, `media_type="text/event-stream"`), which is simpler than WebSockets and works over plain HTTP.
- **Why LLM apps stream tokens:** users see output as it is generated instead of staring at a spinner until the whole answer is ready.

```python
from fastapi.responses import StreamingResponse

async def token_stream():
    for word in ["Hello", " from", " FastAPI"]:
        yield f"data: {word}\n\n"            # SSE format
        await asyncio.sleep(0.1)             # fake delay between tokens

@app.get("/stream")
async def stream():
    return StreamingResponse(token_stream(), media_type="text/event-stream")
```

## 11. Production readiness

- **Servers:** `uvicorn` is the ASGI server that actually runs your app. For several workers on one machine, `uvicorn --workers N` is enough, since one worker uses only one CPU core. (`gunicorn -k uvicorn.workers.UvicornWorker` is the older pattern; that worker class is deprecated and now lives in a separate `uvicorn-worker` package.)
- **In Docker/Kubernetes:** the usual approach is **one process per container** and scaling with more replicas, instead of many workers inside one container. The orchestrator then handles restarts and load balancing.
- **Settings:** `pydantic-settings` (`BaseSettings`) reads env vars and `.env` into a typed config object. Keep a `.env.example` so others know which variables exist.
- **CORS** middleware: browsers block frontend JS from calling an API on a different origin unless the API says it's allowed; `CORSMiddleware` adds those headers. Rate limiting and request size limits go at the gateway or via a library.
- **Docker:** a Dockerfile for the API; Docker Compose to run API + Redis + Postgres together locally.
- **Health:** `/health` (process is up, used for restarts) and `/ready` (dependencies like DB are reachable, used to decide whether to send traffic); structured logs (JSON) so they can be searched.

## 12. Calling other services reliably

- Use one shared `httpx.AsyncClient` (created in lifespan) with timeouts and connection pooling. Without a timeout, one slow dependency can hang your requests forever. See [[http-client-server-keepalive]] for the Go equivalent.
- **Retries with exponential backoff and jitter:** wait longer after each failure (1s, 2s, 4s) plus some randomness, so many clients don't retry in sync and hammer a struggling service. Add a **circuit breaker** for long outages: after repeated failures, stop calling for a while and fail fast. See [[circuit-breaker-and-backoff]].
- **Validate LLM output:** LLMs return unpredictable text, so parse it into a Pydantic model; on failure, retry with a clearer prompt, up to a limit.
- **Go -> Python call:** HTTP is simplest; gRPC gives typed contracts and streaming. The Go side should always set a timeout and have a fallback, so the Python service being down doesn't take Go down too.

## Interview questions

- **FastAPI vs Flask vs Django?** FastAPI: async, type-driven validation, auto docs, great for APIs and services. Flask: minimal and flexible, sync-first, you pick your own pieces. Django: batteries included (ORM, admin, auth), best for full web apps.
- **Why is FastAPI fast?** It runs on ASGI (Starlette) with async support, and Pydantic v2 validates in Rust. Speed still depends on not blocking the event loop.
- **Sync vs async in FastAPI?** `async def` on the event loop for non-blocking I/O; `def` in a threadpool for blocking code. A blocking call inside `async def` stalls every request.
- **What is `Depends`?** FastAPI's dependency injection: declare needs in the signature and FastAPI provides them (and cleans up), which also makes tests easy via `dependency_overrides`.
- **How do you structure a project?** `APIRouter` modules for routes, Pydantic schemas separate from DB models, business logic in a services layer, shared pieces as dependencies (see [[#3. Structuring the app with APIRouter]]).
- **How do you paginate?** `limit`/`offset` query params with bounds and a stable `ORDER BY`; mention cursor pagination for big tables.
- **Python vs Go for a backend?** Python: faster to build, rich AI/data ecosystem, scaling through processes. Go: lower memory per connection, real parallelism, simple deployment. Add an honest example from your own work.
- **Design a small service on paper:** API -> validation -> DB -> cache -> queue -> failure cases (timeouts, retries, idempotency, rate limits). Walk through them in that order and say what happens when each piece fails.

## Just so you know (hints only)

- `BaseHTTPMiddleware` has known quirks vs pure ASGI middleware.
- The threadpool that runs `def` endpoints has a default size cap (via `anyio`).
- Cache stampede: many requests rebuilding the same expired cache key at once.

## Related

[[python-core]], [[python-concurrency]], [[rate-limiting]], [[messaging-queues-and-streams]], [[circuit-breaker-and-backoff]], [[database-sql-connection-pool]]