---
tags: [golang, concurrency, mutex, atomic, context, race-condition, interview]
status: learning
last-reviewed: 2026-12-16
---
# Sync Primitives, Context & Data Races

## Data races: what and why
A **data race** happens when two or more goroutines access the same memory location at the same time, at least one of them writes, and there is no synchronization between them. The result is undefined: lost updates, corrupted values, or crashes.

```go
count := 0
for i := 0; i < 1000; i++ {
    go func() { count++ }() // race: count++ is read, add, write (3 steps)
}
```
Two goroutines can both read `5` and both write `6`, so one increment is lost. A race is not always a visible bug on your laptop, which is why you test for it deliberately.

### Three ways to prevent races
| Mechanism | How it works | Best for |
|---|---|---|
| `sync/atomic` | Single indivisible CPU instruction. No lock. | Counters, flags, metrics. |
| `sync.Mutex` | Only one goroutine in the critical section at a time. | Maps, structs, multi-step updates. |
| Channels | Pass ownership of data so only one goroutine touches it. | Pipelines, handing off work. |

### The race detector
`go test -race ./...` or `go run -race main.go` instruments memory accesses using ThreadSanitizer and reports a race with the stack traces of both accesses.
- It finds races that **actually happen** during that run, so run it with tests that exercise concurrent paths. Passing doesn't prove there are none.
- Overhead: about 2-10x CPU and 5-20x memory. Use it in local development and CI, not in production binaries.
- A concurrent map write is caught by the runtime itself even without `-race`, as `fatal error: concurrent map writes`, which can't be recovered.

## Mutex and RWMutex
```go
type Counter struct {
    mu sync.Mutex
    n  map[string]int
}
func (c *Counter) Inc(k string) {
    c.mu.Lock()
    defer c.mu.Unlock() // always defer, so every return path unlocks
    c.n[k]++
}
```
- `sync.Mutex` is **not reentrant**. Locking it twice from the same goroutine deadlocks, so a locked method must never call another method that locks the same mutex.
- `sync.RWMutex` allows many readers (`RLock`) **or** one writer (`Lock`). It pays off only for read-heavy workloads with non-trivial critical sections. Under write contention a plain `Mutex` can be faster. A waiting writer blocks new readers, so a reader can't take a second `RLock` while holding one (that can deadlock).
- Keep critical sections short, and never hold a lock while doing I/O or calling unknown code.
- **Never copy a mutex or a struct containing one.** Copying duplicates its state. Pass pointers, use pointer receivers, and let `go vet` catch mistakes.
- **Lock ordering:** if two locks are needed, always take them in the same order everywhere, or two goroutines can deadlock holding one each.

## WaitGroup, Once, atomic
| Primitive | Behavior | Rules |
|---|---|---|
| `sync.WaitGroup` | Counter: `Add(n)`, `Done()`, `Wait()`. `Wait` blocks until zero. | Call `Add` **before** starting the goroutine, not inside it. Pass by pointer. Newer Go versions (1.25) add `wg.Go(f)` which does both. |
| `sync.Once` | `Do(f)` runs `f` exactly once even under concurrent calls. | Lazy init, singletons. `OnceFunc`/`OnceValue` (1.21) are shorter forms. |
| `sync/atomic` | `Add`, `Load`, `Store`, `CompareAndSwap`; typed `atomic.Int64`, `atomic.Bool`, `atomic.Pointer[T]`. | Use for a single value. Anything involving two fields needs a mutex. |

`CompareAndSwap(old, new)` sets the value only if it still equals `old`. For example, `running.CompareAndSwap(false, true)` lets exactly one caller start a job, and the others skip.

### Examples
```go
// atomic counter and a "run only once at a time" guard
var hits atomic.Int64
hits.Add(1)
total := hits.Load()

var running atomic.Bool
if !running.CompareAndSwap(false, true) {
    return // another run is in progress: skip
}
defer running.Store(false)

// lazy, thread-safe initialization
var (
    once sync.Once
    cfg  *Config
)
func GetConfig() *Config {
    once.Do(func() { cfg = loadConfig() }) // runs once, all callers wait for it
    return cfg
}

// sync.Pool: reuse buffers to cut allocations
var bufPool = sync.Pool{New: func() any { return new(bytes.Buffer) }}
func render(data []byte) string {
    buf := bufPool.Get().(*bytes.Buffer)
    defer bufPool.Put(buf)
    buf.Reset() // a pooled object may hold old data
    buf.Write(data)
    return buf.String()
}
```

## Other sync tools (know when, not all details)
- **`sync.Pool`:** a pool of reusable temporary objects (buffers) to reduce allocations and GC load. It is a cache, so the runtime may empty it at any time. Always reset objects before reuse and never rely on an item being there.
- **`sync.Map`:** a concurrent map optimized for two patterns: keys written once and read many times, or goroutines working on disjoint keys. For general use, a `map` plus `RWMutex` is typed, simpler, and usually fine.
- **`sync.Cond`:** wait for a condition and wake waiters with `Signal`/`Broadcast`. Rarely needed, and channels are usually clearer.
- **`errgroup`** (`golang.org/x/sync/errgroup`): a WaitGroup that also collects the first error and cancels the rest (see [[07-concurrency-patterns]]).

## `context.Context`
A context carries **cancellation signals, deadlines and request-scoped values** across API boundaries and goroutines.
```go
ctx, cancel := context.WithTimeout(parent, 2*time.Second)
defer cancel() // ALWAYS call cancel to release resources, even if the timeout fires first
rows, err := db.QueryContext(ctx, query)
```
- **Constructors:** `WithCancel` (manual `cancel()`), `WithTimeout` (duration) and `WithDeadline` (absolute time) all close `ctx.Done()` when triggered. `WithValue` attaches data. Contexts form a tree, and cancelling a parent cancels every child.
- **`ctx.Err()`** returns `context.Canceled` or `context.DeadlineExceeded` after `Done()` closes. Check it with `errors.Is`.
- **Conventions:**
  - `ctx` is the **first parameter**, named `ctx`.
  - Don't store a context inside a struct. Pass it per call.
  - Don't pass `nil`. Use `context.Background()` at the top (`main`, tests) or `context.TODO()` as a placeholder.
  - Use `WithValue` only for request-scoped data like request IDs or auth info, never for optional function parameters. Use a private key type, not a plain string.
- **Real effect:** database drivers and `http.Client` watch `ctx.Done()`. If the client disconnects, the context is cancelled, the running query is aborted, and the connection returns to the pool.
- Your own long loops must check it: `select { case <-ctx.Done(): return ctx.Err(); default: }`. Cancellation is **cooperative**, so nothing stops a goroutine that ignores the context.

### Context examples
```go
// 1. Honor cancellation in your own loop
func process(ctx context.Context, items []Item) error {
    for _, it := range items {
        select {
        case <-ctx.Done():
            return ctx.Err() // Canceled or DeadlineExceeded
        default:
        }
        if err := handle(ctx, it); err != nil { return err }
    }
    return nil
}

// 2. WithValue: use a private key type, so other packages can't collide with it
type ctxKey string
const requestIDKey ctxKey = "request_id"

ctx = context.WithValue(ctx, requestIDKey, "abc-123")
id, _ := ctx.Value(requestIDKey).(string) // always comma-ok: the value may be absent

// 3. Distinguish why it stopped
if errors.Is(err, context.DeadlineExceeded) { /* timeout: 504 */ }
if errors.Is(err, context.Canceled)         { /* client left: stop quietly */ }
```

## `gin.Context` vs `context.Context`
- `gin.Context` is the framework toolbox (`c.Param`, `c.JSON`, `c.ShouldBindJSON`). It is **not** the standard context, and it is reused by Gin after the handler returns.
- Get the standard one with `c.Request.Context()` and pass that to DB and RPC calls.
- **Background work that outlives the response:** don't use `c`, and don't pass `c.Request.Context()` directly, because it is cancelled as soon as the request finishes. Use `context.WithoutCancel(c.Request.Context())` (Go 1.21+) to keep the values without the cancellation, or a fresh `context.Background()` with its own timeout. `c.Copy()` makes `c` itself safe to read in a goroutine, but its request context is still the cancelled one.

## Race and goroutine-safety checklist
- Shared variable written by more than one goroutine? Protect it or hand ownership via a channel.
- Loop variable captured by a goroutine? Fixed since Go 1.22, but check `go.mod` (see [[02-functions-defer-errors]]).
- Maps and slices are not safe for concurrent writes.
- Did every goroutine get a way to stop (context, done channel, closed input channel)?

## Interview Q&A
**What is a data race?** Concurrent access to the same memory with at least one write and no synchronization.

**Mutex or atomic?** Atomic for a single simple value. Mutex when several fields or steps must change together.

**Does `RWMutex` always beat `Mutex`?** No. It helps with many readers and meaningful read work. Otherwise it adds overhead.

**Why must `wg.Add` happen before `go`?** If it runs inside the goroutine, `Wait()` might run first, see zero, and return too early.

**Why call `defer cancel()` after `WithTimeout`?** The timer and child resources are released only when the context is cancelled or expires. Skipping it leaks them until the timeout.

**What does cancelling a context actually do?** It closes `ctx.Done()` and sets `ctx.Err()`. Code that listens reacts; code that ignores it keeps running.

**Can `-race` prove my code is race-free?** No. It only reports races that occurred in that run.

## Related
[[05-concurrency-runtime-channels]], [[07-concurrency-patterns]], [[09-database-sql]] (`QueryContext`), [[08-http-and-resilience]] (request contexts), [[03-pointers-interfaces-memory]] (copying structs with locks)
