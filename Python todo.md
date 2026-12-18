# 20-Day Python + FastAPI Study Plan

Each day is about 3-4 hours, plus 1-2 DSA problems (Python). Keep outreach going throughout, even a few messages a week.

- Days 1-8: Core Python
- Days 9-20: FastAPI, built into the TripSquad AI service as you go

If a day runs over, move leftover items to the next day instead of skipping them. A rough working version of each Project item is enough. Say what you learn out loud, as if explaining it to an interviewer.

---

## Phase 1: Python Core (Days 1-8)

### Day 1: Data model and common gotchas
- [x] Mutable vs immutable types, `is` vs `==`, how references work
- [x] Shallow vs deep copy, and the mutable default argument bug
- [x] list, dict, set, tuple internals (time complexity, hashing, why dict keys must be hashable)
- [x] Slicing, unpacking, `*args` / `**kwargs`
- [x] Practice: write 10 small snippets that show each gotcha

### Day 2: Functions, closures, decorators
- [x] First-class functions, lambda, `map`/`filter`, `sorted(key=)`
- [x] Closures and the `nonlocal` keyword
- [x] Write a decorator (with and without arguments), plus `functools.wraps`
- [x] `functools`: `lru_cache`, `partial`
- [x] Practice: build a `@retry(times=3)` and a `@timer` decorator

### Day 3: Iterators, generators, context managers
- [x] Iterator protocol (`__iter__`, `__next__`)
- [x] Generators, `yield`, generator expressions, and why they save memory
- [x] Comprehensions (list, dict, set)
- [x] Context managers: `with`, `__enter__`/`__exit__`, `contextlib.contextmanager`
- [x] Practice: a generator that streams a large file line by line

### Day 4: OOP and typing
- [x] Classes, `__init__`, `@classmethod`, `@staticmethod`, `@property`
- [x] Dunder methods (`__repr__`, `__eq__`, `__hash__`, `__len__`)
- [x] Inheritance, MRO, `super()`
- [x] `dataclasses`, `abc.ABC`, `typing.Protocol`
- [x] Type hints: `Optional`, `Union`, `list[str]`, `TypedDict`, generics basics

### Day 5: Errors, modules, tooling
- [x] Exceptions: try/except/else/finally, custom exceptions, exception chaining
- [x] `logging` module (levels, handlers, structured logs)
- [x] Modules, packages, imports, circular import problem
- [x] Virtual envs, `pip`, `pyproject.toml`, `uv` or `poetry` basics
- [x] pytest basics: fixtures, parametrize, mocking with `unittest.mock`

### Day 6: Memory, GIL, threads
- [x] Reference counting and garbage collector, in brief
- [x] The GIL: what it is, what it blocks, and why it exists
- [x] `threading` vs `multiprocessing` vs `concurrent.futures`
- [x] CPU-bound vs I/O-bound: which tool for which
- [x] Be ready to compare with Go goroutines (you can answer this well)

### Day 7: asyncio
- [ ] Event loop, `async`/`await`, coroutines vs tasks
- [ ] `asyncio.gather`, `create_task`, timeouts, cancellation
- [ ] Why one blocking call freezes the whole loop
- [ ] `run_in_executor` for blocking code
- [ ] Practice: call 10 URLs concurrently with `httpx.AsyncClient`

### Day 8: Revision and mock Q&A
- [ ] Redo the snippets you got wrong on days 1-7
- [ ] Answer out loud: decorators, generators, GIL, `async` vs threads
- [ ] 5 small Python coding problems in 30 minutes each
- [ ] Note your weak spots, and revisit them on day 20

---

## Phase 2: FastAPI (Days 9-20)

### Day 9: FastAPI basics and Pydantic
- [ ] Project setup, routers, path and query params, request body
- [x] Pydantic v2 models: validation, `Field`, validators, nested models
- [ ] How validation errors (422) are produced
- [ ] Auto docs (`/docs`) and how they come from type hints
- [ ] Project: create the AI service skeleton with a health endpoint

### Day 10: Responses and dependency injection
- [x] `response_model`, status codes, `HTTPException`, custom exception handlers
- [x] Dependency injection with `Depends` (and why it's FastAPI's core idea)
- [x] Dependencies with `yield` for setup and cleanup
- [x] Project: a config dependency and a shared HTTP client dependency

### Day 11: Async vs sync, middleware, lifespan
- [x] `def` vs `async def` endpoints: what happens to each (threadpool vs event loop)
- [x] The classic mistake: blocking calls inside `async def`
- [ ] Middleware (request ID, timing, logging)
- [ ] `lifespan` events (startup and shutdown), `BackgroundTasks`
- [ ] Project: add request-ID and timing middleware

### Day 12: Database layer
- [ ] SQLAlchemy 2.0 (async session), models, relationships
- [ ] Session per request through dependency injection
- [ ] Transactions, rollback, and the N+1 query problem
- [ ] Alembic migrations
- [ ] Project: store itinerary and job records in PostgreSQL

### Day 13: Authentication
- [ ] JWT: structure, expiry, refresh tokens, where it's safe to store them
- [ ] OAuth2 password flow in FastAPI, password hashing
- [ ] Role-based access through dependencies
- [ ] Service-to-service auth (Go calling the AI service with a shared secret or signed token)
- [ ] Project: protect the AI service so only the Go service can call it

### Day 14: Testing
- [ ] `TestClient` and `httpx.AsyncClient` for async tests
- [ ] `app.dependency_overrides` to fake the DB or an LLM
- [ ] Test fixtures for a test database
- [ ] What to mock (external APIs) and what not to
- [ ] Project: 5 tests for your first endpoints

### Day 15: Redis, Celery, background work
- [ ] Redis caching patterns: TTL, cache-aside, invalidation
- [ ] Celery: tasks, workers, retries, result backend
- [ ] Idempotency: why a retried task must be safe
- [ ] Celery vs `BackgroundTasks` vs an async task: when to use which
- [ ] Project: a job endpoint that returns a job ID and a status endpoint

### Day 16: WebSockets and streaming
- [ ] WebSocket endpoints in FastAPI, connection management
- [ ] `StreamingResponse` and Server-Sent Events
- [ ] Why LLM apps stream tokens
- [ ] Project: stream a response from an endpoint (a fake token stream is fine for now)

### Day 17: Production readiness
- [ ] `uvicorn` vs `gunicorn` workers, and how to size them
- [ ] Settings with `pydantic-settings` and env vars
- [ ] CORS, rate limiting, request size limits
- [ ] Dockerfile and Docker Compose (API, Redis, Postgres)
- [ ] Health and readiness endpoints, structured logging

### Day 18: Calling other services reliably
- [ ] `httpx` async client: timeouts, connection pooling
- [ ] Retries with backoff, circuit breaker idea
- [ ] Validating external or LLM output with Pydantic and retrying on failure
- [ ] Go-to-Python call design (HTTP vs gRPC) and why the Go side keeps a timeout
- [ ] Project: Go service calls the AI service with timeout and fallback

### Day 19: Interview questions day
- [ ] FastAPI vs Flask vs Django: when to pick which
- [ ] How does FastAPI achieve its speed (Starlette, ASGI, Pydantic)?
- [ ] Sync vs async in FastAPI, explained with an example
- [ ] Design a small service on paper: API, DB, cache, queue, failure cases
- [ ] Python vs Go for a backend, with honest trade-offs from your own experience

### Day 20: Polish and mock interview
- [ ] Revisit the weak spots you noted on day 8
- [ ] Record yourself answering 10 questions out loud
- [ ] Clean up the AI service: README, `.env.example`, Docker Compose, run instructions
- [ ] Update both resume versions with the new Python and FastAPI work
- [ ] Start the gen/agentic AI learning as a continuation, using this service as the base