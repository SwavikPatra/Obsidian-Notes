---
tags: [golang, concurrency, worker-pool, errgroup, pipeline, goroutine-leak, interview]
status: learning
last-reviewed: 2026-12-16
---
# Concurrency Patterns: Worker Pools, errgroup, Pipelines & Leaks

## Why a worker pool
Starting one goroutine per task is cheap, but not free of consequences. 100,000 tasks hitting a database at once exhaust its connection pool, and calling a rate-limited API that way gets you blocked. A **worker pool** runs a fixed number of goroutines (N) that pull tasks from a channel, so concurrency is **bounded** and predictable.

## Two shutdown signals
A production pool needs two different ways to stop, for two different situations.

**1. `close(tasks)` = graceful drain (the normal way)**
- Meaning: "No more tasks are coming. Finish what is in the queue, then go home."
- Workers keep receiving the buffered tasks (`ok == true`). When the channel is closed **and** empty, `ok` becomes `false` and the worker returns cleanly.

**2. `ctx.Done()` = emergency stop**
- Meaning: "Stop now, even if tasks remain in the queue."
- Triggered by a timeout, a cancelled request, or another worker hitting a fatal error.

```go
func worker(ctx context.Context, tasks <-chan Task, wg *sync.WaitGroup) {
    defer wg.Done()
    for {
        select {
        case <-ctx.Done():
            return // emergency stop: abandon the queue
        case task, ok := <-tasks:
            if !ok {
                return // closed and drained: normal exit
            }
            process(ctx, task)
        }
    }
}
```
> `select` gives `ctx.Done()` **no priority**. If both cases are ready, Go picks randomly, so a worker may handle one more task after cancellation. For a strict stop, check `ctx.Err() != nil` at the top of the loop before the `select`.

Also pass `ctx` into `process`. Cancellation is cooperative, so a task that ignores the context keeps running to completion even after the pool is told to stop.

## A complete, leak-free pool
This version collects results and also protects the producer, which is the part people forget.
```go
func Run(ctx context.Context, jobs []Job, n int) []Result {
    tasks := make(chan Job)
    results := make(chan Result)
    var wg sync.WaitGroup

    for i := 0; i < n; i++ { // 1. start N workers
        wg.Add(1)
        go func() {
            defer wg.Done()
            for job := range tasks {
                select {
                case results <- process(ctx, job):
                case <-ctx.Done():
                    return
                }
            }
        }()
    }

    go func() { // 2. producer: owns and closes tasks
        defer close(tasks)
        for _, j := range jobs {
            select {
            case tasks <- j:
            case <-ctx.Done():
                return // don't block forever if workers are gone
            }
        }
    }()

    go func() { wg.Wait(); close(results) }() // 3. closer: results closes after all workers exit

    var out []Result
    for r := range results { // 4. collect until closed
        out = append(out, r)
    }
    return out
}
```
**Why each piece is there**
- The **producer** is separate and uses `select` with `ctx.Done()`. If it did a bare `tasks <- j` and the workers had exited after cancellation, it would block forever, which is a goroutine leak.
- The **closer goroutine** is needed because there are many senders on `results`. No single worker may close it, so we close it after `wg.Wait()`.
- Each worker's send to `results` also watches `ctx.Done()`, so workers never hang if the collector stops reading.
- `wg.Wait()` guarantees that no goroutine still runs when we return.

## `errgroup`: the usual shortcut
`golang.org/x/sync/errgroup` combines a WaitGroup, error collection and cancellation.
```go
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(5) // at most 5 goroutines at once: a built-in worker pool

for _, id := range ids {
    g.Go(func() error {
        return fetchUser(ctx, id) // first error cancels ctx for the others
    })
}
if err := g.Wait(); err != nil { // waits for all, returns the first error
    return err
}
```
Use `errgroup` when "fail fast and cancel the rest" is what you want. Use a hand-built pool when you need to collect every result and every error.

## Semaphore with a buffered channel
Limit concurrency without a fixed set of workers:
```go
sem := make(chan struct{}, 5)         // capacity = max concurrent
for _, u := range urls {
    sem <- struct{}{}                 // acquire (blocks when 5 are running)
    go func() {
        defer func() { <-sem }()      // release
        fetch(u)
    }()
}
```
(Add a `WaitGroup` to wait for the last ones to finish.)

## Pipeline and fan-out / fan-in
- **Pipeline:** stages connected by channels, each stage a goroutine that reads from the previous and writes to the next. Each stage closes its output when its input ends.
- **Fan-out:** several goroutines read from the same channel to parallelize a slow stage.
- **Fan-in:** merge several channels into one (see the merge example in [[05-concurrency-runtime-channels]]).
```go
func square(ctx context.Context, in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for v := range in {
            select {
            case out <- v * v:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}
```
Every stage takes a `ctx` so cancelling it unwinds the whole pipeline without leaks.

## Goroutine leaks
A leak is a goroutine that can never finish. It uses memory forever and shows no error.
- **Common causes:**
  - blocked send or receive that nobody will complete (the producer bug above),
  - a `range` over a channel that is never closed,
  - no `ctx`/done path in a long-running goroutine,
  - `time.Ticker` never stopped (`defer ticker.Stop()`),
  - HTTP response bodies not closed, and unfinished database `rows`.
- **Detect them:**
  - watch `runtime.NumGoroutine()` over time,
  - take a goroutine dump from `pprof` (`/debug/pprof/goroutine?debug=2`) and look for many identical stacks,
  - use `go.uber.org/goleak` in tests to fail when a goroutine is left behind.
- **Prevent them:** for every `go` statement, be able to answer "how does this goroutine end?"

## Rate limiting (hint)
Use `time.Ticker` for a simple fixed rate, or `golang.org/x/time/rate` (token bucket) for bursts and per-client limits.

## Interview Q&A
**Why bound concurrency?** To protect downstream resources (database pool, API quotas, memory) and keep behavior predictable.

**How do you shut a worker pool down gracefully?** Stop sending, `close(tasks)`, let workers drain, then `wg.Wait()`. Use a context as the emergency exit.

**Who closes the results channel when many workers send to it?** A separate goroutine after `wg.Wait()`. Never a worker.

**`errgroup` vs `WaitGroup`?** `errgroup` adds error propagation, a shared cancelling context and `SetLimit`.

**How do you find a goroutine leak?** Compare goroutine counts over time, inspect a `pprof` goroutine dump, and add `goleak` to tests.

**What leaks if the producer does `tasks <- j` without a `select`?** If workers exit early, the producer blocks forever on the send.

## Related
[[05-concurrency-runtime-channels]], [[06-concurrency-sync-context-race]], [[09-database-sql]] (pool size caps useful worker counts), [[11-interview-qa-and-star]] (OAuth refresh story uses a bounded pool)
