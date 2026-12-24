---
tags: [go, interview]
created: 2026-12-24
---

# Go Interview Notes

## 1. Go basics

Go is compiled, statically typed and garbage collected, with concurrency built in.

- **Pass by value:** every argument is copied. Slices and maps feel like references because the copy points to the same data.
- **Slices:** a pointer, a length and a capacity over an array.
- **Maps:** random iteration order. Reading a nil map is fine, writing to it panics.
- **Errors:** returned values. Wrap with `%w`, check with `errors.Is` / `errors.As`.
- **defer:** runs when the function returns, last in first out. Arguments are evaluated immediately.
- **panic / recover:** `recover` works only inside a deferred function, in the goroutine that panicked.

```go
a := make([]int, 2, 3) // len 2, cap 3
b := append(a, 1)      // fits in cap: a and b share memory
b[0] = 99              // a[0] is now 99 too
c := append(b, 2)      // cap exceeded: c gets a new array
```

## 2. Interfaces and OOP the Go way

No classes, no inheritance.

| OOP idea | Go way |
| --- | --- |
| Class | Struct + methods |
| Encapsulation | `Capital` = exported, `lowercase` = package only |
| Inheritance | Embedding (composition) |
| Polymorphism | Interfaces, satisfied implicitly |
| Constructor | Plain function, `NewX()` |

A type satisfies an interface just by having its methods: duck typing, but checked at compile time.

```go
type Notifier interface{ Notify(msg string) error }

type Email struct{ addr string }

func (e Email) Notify(msg string) error { return nil } // Email is a Notifier

func Alert(n Notifier) error { return n.Notify("trip booked") } // easy to mock
```

> [!warning] Caveats
> - A value receiver gets a copy. Use a pointer receiver to modify, to avoid big copies, or when the struct holds a mutex.
> - If `Notify` had a pointer receiver, only `*Email` would satisfy `Notifier`.
> - An interface is nil only if **both** type and value are nil. A nil `*MyError` returned as `error` is not `== nil`.
> - `any` is `interface{}`. Unwrap with `v, ok := x.(string)` or a type switch.

## 3. Goroutines and channels

A **goroutine** is a lightweight thread managed by the Go runtime. It starts with a few KB of stack, so thousands are normal.

- When `main` returns, all goroutines die.
- Since Go 1.22, each loop iteration gets its own loop variable.
- **Leak:** a goroutine blocked forever. Always give it a way to exit.
- Advanced: the GMP scheduler model (interview-relevant).

A **channel** passes data between goroutines.

- **Unbuffered:** send waits for a receiver (a handshake).
- **Buffered:** send blocks only when the buffer is full (a mailbox).
- Only the sender should close. Closing is a "no more values" signal.

| Operation | Nil channel | Closed channel |
| --- | --- | --- |
| Send | blocks forever | panic |
| Receive | blocks forever | buffered values, then zero value with `ok == false` |
| Close | panic | panic |

`select` waits on several channel operations. If many are ready, one is picked at random.

```go
select {
case res := <-results:
    fmt.Println(res)
case <-time.After(2 * time.Second): // timeout
    fmt.Println("too slow")
}
```

## 4. Synchronization

A **race condition** here means goroutines touch the same data at once and at least one writes. Detect with `go test -race`. It only catches races that actually run.

| Need | Tool |
| --- | --- |
| Wait for goroutines to finish | `WaitGroup` |
| Protect shared state | `Mutex` |
| Many readers, few writers | `RWMutex` |
| Run once | `sync.Once` |
| Simple counter or flag | `sync/atomic` |
| Pass data or ownership | Channel |
| Cancel or time out | `context` |

### WaitGroup

```go
var wg sync.WaitGroup
for _, id := range ids {
    wg.Add(1) // Add BEFORE starting the goroutine
    go func() {
        defer wg.Done()
        fetch(id)
    }()
}
wg.Wait()
```

Go 1.25+ has `wg.Go(func() { ... })`. For error handling, use `errgroup`.

### Mutex

```go
type Wallet struct {
    mu      sync.Mutex
    balance int
}

func (w *Wallet) Spend(amt int) bool {
    w.mu.Lock()
    defer w.mu.Unlock()
    if w.balance < amt { // check and update under the SAME lock
        return false
    }
    w.balance -= amt
    return true
}
```

> [!warning] Caveats
> - Not reentrant: locking twice in one goroutine deadlocks.
> - Never copy a struct that contains a mutex.
> - Keep the critical section small, avoid network calls inside it.
> - A mutex works inside **one process** only. With several server instances, use a database lock or constraint.

### RWMutex

```go
type Cache struct {
    mu sync.RWMutex
    m  map[string]string // plain maps are unsafe for concurrent writes
}

func (c *Cache) Get(k string) string {
    c.mu.RLock() // many readers at once
    defer c.mu.RUnlock()
    return c.m[k]
}

func (c *Cache) Set(k, v string) {
    c.mu.Lock() // one writer, no readers
    defer c.mu.Unlock()
    c.m[k] = v
}
```

> [!warning] Caveats
> - You cannot upgrade `RLock` to `Lock`: it deadlocks.
> - A waiting writer blocks new readers, so recursive `RLock` can deadlock.
> - With many writes or tiny critical sections, a plain `Mutex` can be faster.

### Once and atomic

```go
var once sync.Once
once.Do(connectDB) // runs once, even with 100 callers

var hits atomic.Int64
hits.Add(1) // safe without a lock
```

### Context

Carries cancellation and deadlines down the call chain. Pass it as the first argument.

```go
ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
defer cancel() // always release resources
```

Cancellation is cooperative: the goroutine must watch `ctx.Done()`.

### Deadlock

Goroutines waiting on each other forever. The classic case: A locks `x` then `y`, B locks `y` then `x`. Fix: always lock in the same order.

> [!tip] Channel or mutex?
> Mutex to guard state. Channel to hand off work or signal events.

## 5. Patterns

### Worker pool (with fan-out and fan-in)

Like 3 billing counters serving one queue.

- **Fan-out:** many workers read from one channel.
- **Fan-in:** their results merge into one channel.

```go
func sumSquares(jobs []int, workers int) int {
    in, out := make(chan int), make(chan int)
    var wg sync.WaitGroup

    for range workers { // fan-out
        wg.Add(1)
        go func() {
            defer wg.Done()
            for j := range in {
                out <- j * j
            }
        }()
    }
    go func() { // producer
        for _, j := range jobs {
            in <- j
        }
        close(in)
    }()
    go func() { wg.Wait(); close(out) }() // close after all workers exit

    sum := 0
    for r := range out { // fan-in
        sum += r
    }
    return sum
}
```

> [!warning] Caveats
> - `workers` must be at least 1.
> - Results arrive in no fixed order.
> - If the consumer stops early, workers leak. Add `context` cancellation.

### Graceful shutdown

Stop taking new requests, finish the current ones, then exit. Like a shop closing its door but serving those inside.

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

srv := &http.Server{Addr: ":8080"}
go func() {
    if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
        log.Fatal(err)
    }
}()

<-ctx.Done() // wait for Ctrl+C or SIGTERM

shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
if err := srv.Shutdown(shutdownCtx); err != nil {
    log.Println(err)
}
// then close DB connections, queues, etc.
```

> [!warning] Caveats
> - Use a fresh context for `Shutdown`: `ctx` is already cancelled.
> - `Shutdown` does not wait for your background goroutines or WebSockets. Track them yourself.
