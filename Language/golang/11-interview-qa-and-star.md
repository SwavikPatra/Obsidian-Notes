---
tags: [golang, interview, qa, star, revision]
status: learning
last-reviewed: 2026-12-16
---
# Interview Revision: Rapid-Fire Q&A and STAR Story

> Use this the night before. Each answer is short on purpose. If one feels shaky, open the linked note.

## Language fundamentals
**Array vs slice?** An array has a fixed length that is part of its type and is copied on assignment. A slice is a header (pointer, len, cap) over a backing array, so copies share data. [[01-types-slices-maps]]

**Why doesn't `append` inside a function change the caller's slice length?** The function got a copy of the header, so only its own `len` grew. Return the new slice and assign it back.

**What happens writing to a nil map? Reading?** Writing panics, reading returns the zero value. Maps also aren't safe for concurrent writes (a fatal error).

**Order of `defer`, and when are its arguments evaluated?** Last in, first out. Arguments are evaluated at the `defer` statement. [[02-functions-defer-errors]]

**Where does `recover` work?** Only directly inside a deferred function, and only for a panic in the same goroutine.

**`errors.Is` vs `errors.As`, and why `%w`?** `Is` finds a specific error value in the chain, `As` finds a type and extracts it. `%w` keeps the chain intact so both work.

**Value vs pointer receiver?** Pointer when the method mutates, the struct is large, or it contains a lock. A `T` value's method set has only value-receiver methods, while `*T` has both. [[03-pointers-interfaces-memory]]

**Why is `err != nil` true when I returned a nil pointer as `error`?** An interface is nil only if both its type and value are nil, and the typed nil pointer sets the type. Return a literal `nil`.

**"Accept interfaces, return structs" means?** Take the smallest interface you need as input for flexibility and testing, and return concrete types so callers get full functionality. Define the interface in the consumer package.

**Is embedding inheritance?** No, it is composition. Methods are promoted, but there is no virtual dispatch to the outer type.

**What is escape analysis?** The compiler decides at build time whether a variable lives on the stack or must go to the heap (for example, when a pointer to it is returned). Check with `go build -gcflags="-m"`.

**Generics or interfaces?** Interfaces for shared behavior, generics for the same logic across types with compile-time type safety. [[04-generics-modules-tooling]]

**`go.mod` vs `go.sum`, and what is MVS?** `go.mod` lists requirements, `go.sum` holds hashes to verify downloads. MVS picks the minimum version that satisfies every requirement, so builds are reproducible.

## Concurrency
**Goroutine vs OS thread?** Goroutines are runtime-managed with tiny growable stacks (about 2 KB) and cheap switching, multiplexed onto few OS threads. [[05-concurrency-runtime-channels]]

**Explain GMP.** G is a goroutine, M an OS thread, P a processor context that holds a run queue and is required to run Go code. Idle Ps steal work, and a P is handed to another M if its thread blocks in a syscall.

**What does reading a closed channel do? Who should close?** It drains buffered values, then returns zero values with `ok == false`. The sender closes, never the receiver.

**If several `select` cases are ready?** One is chosen at random. There is no priority.

**Deadlock vs goroutine leak?** A deadlock is when all goroutines are blocked, which the runtime reports as a fatal error. A leak is a goroutine blocked forever while the program runs on, so it is silent and shows up as growing memory.

**Mutex, atomic or channel?** Atomic for a single value, mutex for multi-field or multi-step state, channels to hand off ownership and coordinate work. [[06-concurrency-sync-context-race]]

**What is a data race, and how do you find one?** Concurrent access to the same memory with at least one write and no synchronization. Run tests with `go test -race`, which reports only races that actually occur in that run.

**Why `defer cancel()` after `WithTimeout`?** Cancelling releases the timer and child resources. Skipping it leaks them until the deadline, and `go vet` warns about it.

**How do you shut down a worker pool gracefully?** The producer closes the tasks channel so workers drain it, a `WaitGroup` waits for them, and a context is the emergency stop. [[07-concurrency-patterns]]

**Who closes the results channel with many workers?** A separate goroutine after `wg.Wait()`.

**When use `errgroup`?** When you want to run tasks concurrently, return the first error, and cancel the rest. `SetLimit` bounds concurrency.

## Backend and tooling
**Why not use `http.DefaultClient` in production?** It has no timeout, so one slow server can hang goroutines forever. Create one shared client with a timeout. [[08-http-and-resilience]]

**Why read and close `resp.Body`?** The connection returns to the keep-alive pool only after that, otherwise you leak connections and lose reuse.

**How do you shut down an HTTP server gracefully?** Handle `SIGTERM`, call `srv.Shutdown(ctx)` with a deadline so in-flight requests finish, then close other resources.

**Retry, backoff, jitter, circuit breaker?** Retry transient failures with growing delays plus randomness to avoid a thundering herd. A breaker stops calling a dependency that is clearly down. Retry only idempotent requests.

**Explain the `database/sql` pool settings.** `MaxOpenConns` caps total connections (default unlimited), `MaxIdleConns` keeps warm ones (default 2), `ConnMaxLifetime` and `ConnMaxIdleTime` recycle stale ones. [[09-database-sql]]

**How do transactions work in Go?** `BeginTx`, `defer tx.Rollback()`, run statements on `tx`, then `Commit`. A transaction holds one connection until it ends.

**What causes `database/sql` connection leaks?** Not closing `rows` and not ending a transaction.

**How do you test code that calls a database or API?** Depend on interfaces and pass fakes, use `httptest` for HTTP, and add integration tests with a real database. [[10-testing-json-logging]]

**JSON gotchas?** Unexported fields are skipped, `omitempty` drops zero values (use a pointer to send `0`), and nil slices encode as `null`.

## Coding exercises to practice by hand
Write each one from a blank file in 15-20 minutes, then run with `-race`:
1. Worker pool with graceful shutdown and a results channel.
2. Concurrent-safe counter and cache (mutex vs `atomic`).
3. Rate limiter (ticker-based, then token bucket).
4. LRU cache using a map and `container/list`.
5. Fan-in: merge several channels into one with `select` and a `WaitGroup`.
6. Retry with exponential backoff, jitter and context cancellation.
7. Reverse a string with runes, and count word frequencies.
8. Table-driven tests for any one of the above.

## "Is it production-ready?" checklist
Interviewers like it when you review your own design against this list:
- [ ] Every outgoing call has a **timeout** and uses the request `ctx`.
- [ ] HTTP server has `ReadHeaderTimeout`/`IdleTimeout` and **graceful shutdown**.
- [ ] One shared `http.Client` and one `*sql.DB`, with pool limits set.
- [ ] Concurrency is **bounded** (worker pool, semaphore or `errgroup.SetLimit`).
- [ ] Every goroutine has a way to stop (context, done channel, closed input).
- [ ] Shared state is protected, and tests ran with `-race`.
- [ ] Errors are wrapped with `%w`, handled once, and mapped to proper status codes.
- [ ] Retries only for idempotent calls, with backoff, jitter and a cap.
- [ ] Panics are recovered at boundaries (middleware, goroutine tops).
- [ ] Structured logs with request IDs, no secrets, and basic metrics.
- [ ] Config from environment variables, validated at startup.

---

# STAR Story: Proactive OAuth Token Refresh (Go worker pool)

> **Private:** this names internal company details. Keep the vault in a private repo.
> **Fill in the `[ ]` placeholders** with real numbers before the interview. Interviewers trust concrete numbers more than "it went to zero".

## Situation
Our multi-tenant platform (RP360) integrates Google Drive, OneDrive/SharePoint, Salesforce and Dropbox through OAuth 2.0. Tokens were refreshed only lazily, when a user made an API call. Integrations went stale overnight, support tickets piled up ("my Drive connector stopped working"), and one slow tenant could delay refreshes for everyone. About `[N]` tickets per `[week/month]` were caused by expired tokens.

## Task
I owned fixing this reliability problem. The goal: keep tokens valid *before* they expire for all active tenants, without slowing the API request path and without exceeding provider rate limits.

## Action
I built a cron job (`token_refresh_job.go`) running every 15 minutes with `robfig/cron`, using three layers of concurrency safety:
1. **Bounded worker pool:** fan-out/fan-in with a buffered channel of tenant IDs, N=10 workers (configurable through `RP360_MAX_REFRESH_WORKERS`), a `sync.WaitGroup`, and a closer goroutine that closes the result channel so the aggregator drains cleanly. Each tenant is one unit of work, isolated on its own database.
2. **Re-entrancy guard:** an `atomic.Bool` with `CompareAndSwap`, so if a run takes longer than 15 minutes the next tick skips itself instead of piling up.
3. **Per-connection dedupe:** a mutex-guarded map of in-flight refreshes, so the job never refreshes a token that a live request is already refreshing.

I also optimized the data path with one SQL query per tenant (`token_expires_at < now+15min`) instead of one per provider, and each worker queries only its own tenant database. Failed refreshes mark the connection expired and are retried on the next tick, and errors are aggregated into stats and logged, never fatal. On shutdown, `cron.Stop()` drains in-flight jobs before the HTTP server closes.

## Result
- All expiring tokens across tenants refresh within `[X seconds/minutes]` per run (previously refreshed only on demand).
- Token-related tickets dropped from `[N]` to `[M]` per `[period]`, and connector outages from expired tokens effectively disappeared.
- The job logs processed / refreshed / skipped / failed / duration per run, which made it easy to monitor, and the worker cap kept DB and provider load predictable as tenant count grew `[from A to B]`.
- It sits alongside the existing lazy-refresh safety net and 401-retry layer.

## 30-second spoken version
"Our OAuth tokens were only refreshed when a user made a call, so integrations went stale overnight and support tickets piled up. I built a background job in Go that runs every 15 minutes and refreshes tokens that are about to expire, using a bounded worker pool of 10 so we didn't overload the database or the providers. I added an atomic guard so overlapping runs skip, and a mutex map so it doesn't collide with live requests. Token-related tickets dropped from `[N]` to `[M]`, and the job reports its own stats so we can monitor it."

## Other questions this story can answer
- "Tell me about a time you improved reliability or fixed a production problem."
- "Describe a concurrency problem you solved." (pool, guard, dedupe)
- "A time you made a design trade-off." (bounded workers vs speed, lazy refresh kept as a fallback)
- "How do you handle failures and retries?" (mark expired, retry next tick, errors aggregated, never fatal)
- "How do you make sure a background job doesn't hurt production?" (bounded workers, re-entrancy guard, per-tenant queries)

## Follow-up answers they might ask
- **Why a worker pool instead of a goroutine per tenant?** Unbounded goroutines would exhaust the database connection pool and hit provider rate limits. Ten workers matched our Postgres pool budget. [[07-concurrency-patterns]]
- **Could two workers race on the same connection?** No. A connection belongs to exactly one tenant, and each tenant is handled by one worker. The mutex map covers the other path, a live request refreshing the same token. [[06-concurrency-sync-context-race]]
- **What if a run takes longer than 15 minutes?** The `atomic.Bool` guard makes the next tick skip rather than overlap.
- **What would you improve?** Be upfront about two known tradeoffs: the `refreshed` counter increments before the attempt (a metrics quirk), and shutdown uses `context.Background()` instead of a cancellable context. Mention that you would pass a context through the pool and add jittered retries. Owning known limitations reads as maturity.
- **How would you test it?** Fake the provider with `httptest`, run the pool with `-race`, and assert the guard skips an overlapping run. [[10-testing-json-logging]]

## Concepts used
[[07-concurrency-patterns]] (bounded pool, fan-out/fan-in), [[06-concurrency-sync-context-race]] (`atomic.Bool`, mutex map), [[05-concurrency-runtime-channels]] (channels), [[09-database-sql]] (pool budget)
