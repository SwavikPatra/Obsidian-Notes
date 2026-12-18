---
tags: [golang, concurrency, scheduler, channels, select, interview]
status: learning
last-reviewed: 2026-12-16
---
# Goroutines, the Scheduler (GMP) & Channels

## Goroutines vs OS threads
A goroutine is a lightweight task managed by the Go runtime, not the OS.
- **Stack:** starts at about 2 KB and grows or shrinks as needed. An OS thread typically reserves 1 MB or more, often 8 MB of virtual memory on Linux.
- **Switching:** done in user space by the runtime, so it is far cheaper than a kernel thread switch. Hundreds of thousands of goroutines are realistic.
- Start one with `go f(x)`. The **arguments are evaluated immediately** in the calling goroutine, and `f` runs later.
- When `main` returns, the program exits and **all other goroutines are killed**, even if they are mid-work. That's why you need `WaitGroup` or channels to wait.

## The GMP model
- **G (goroutine):** the task: its stack, instruction pointer and state.
- **M (machine):** a real OS thread managed by the kernel.
- **P (processor):** a logical context that an M must hold in order to run Go code. The number of Ps equals `GOMAXPROCS`, which defaults to the number of CPU cores. Each P has a **local run queue (LRQ)** holding up to 256 Gs.
- There is also a **global run queue** for overflow and new goroutines.
- Go 1.25+ makes `GOMAXPROCS` aware of container CPU limits. On older versions inside Kubernetes you may see it set to the host's core count, which `uber-go/automaxprocs` fixes.

### How a P finds work
1. Take a G from its own local queue.
2. Every 61st scheduling tick, check the global queue first so it isn't starved.
3. Check the network poller for goroutines whose I/O is ready.
4. **Work-stealing:** if still idle, steal **half** of the goroutines from a random busy P's local queue. This keeps all cores busy without a central lock.

## Blocking and the scheduler
- **Network I/O (HTTP, database sockets):** the goroutine is parked and the OS **netpoller** (epoll/kqueue) watches the socket. The M immediately runs another G, and when data arrives the G becomes runnable again.
- **Channel, mutex and `time.Sleep` blocking:** the G is parked by the runtime. The thread is not blocked, which is why blocking in Go is cheap.
- **Blocking system calls (file I/O, cgo):** the thread really blocks. The runtime detaches the P from that M (a background monitor, `sysmon`, notices) and gives the P to another thread so other goroutines keep running.

## Preemption
- **Cooperative:** the compiler inserts checks at function calls. If a goroutine runs more than about 10 ms, `sysmon` flags it and it yields at the next check.
- **Asynchronous (Go 1.14+):** `sysmon` sends an OS signal (`SIGURG`) to interrupt tight loops that never call a function, so one busy loop can't freeze a core.
- `runtime.Gosched()` yields voluntarily. `runtime.NumGoroutine()` returns the current count, useful when hunting leaks.

## Channels: basics
A channel is a typed, thread-safe pipe for passing values between goroutines. The Go proverb: *don't communicate by sharing memory; share memory by communicating.*
```go
ch := make(chan int)      // unbuffered
bch := make(chan int, 3)  // buffered, capacity 3
ch <- 1                   // send
v := <-ch                 // receive
v, ok := <-ch             // ok == false when closed AND empty
for v := range ch { ... } // receives until the channel is closed
```
- **Unbuffered:** a send blocks until a receiver is ready, and vice versa. It is a handshake, so it also **synchronizes** the two goroutines.
- **Buffered:** a send blocks only when the buffer is full, and a receive only when it is empty. Use it to absorb bursts or bound concurrency, not to "fix" a deadlock.
- `len(ch)` is the number of queued items, `cap(ch)` the buffer size. Treat `len` as a hint only, since it changes immediately.
- **Directional types** document intent and are checked by the compiler: `chan<- int` is send-only, `<-chan int` is receive-only. A bidirectional channel converts to either implicitly.

## Internal structure (`hchan`)
An `hchan` is allocated on the heap and contains:
- a **circular ring buffer** (`buf`) for queued elements when capacity > 0,
- a **mutex** (`lock`) that guards every channel operation,
- two wait queues, **`recvq`** and **`sendq`**, which are lists of blocked goroutines (`sudog`).

On an unbuffered channel, if a receiver is already waiting, the sender copies the value **directly** into the receiver's stack and wakes it. No buffer is involved.

## Channel operation matrix (memorize this)
| Operation | nil channel | Open channel | Closed channel |
|---|---|---|---|
| Receive `<-ch` | Blocks forever | Value (blocks if empty) | Zero value immediately, `ok == false` |
| Send `ch <- v` | Blocks forever | Sends (blocks if full) | **PANIC** |
| `close(ch)` | **PANIC** | Closes | **PANIC** |

## Closing rules
- Closing does **not** discard buffered data. Receivers keep getting the queued items with `ok == true`. Only after the buffer is empty does a receive return the zero value with `ok == false`. That is the signal "finished".
- **Only the sender should close**, and only when there is a single owner. Closing from the receiver side risks a send-on-closed panic in a sender.
- With several senders, don't close from any of them. Use a `WaitGroup` and a separate goroutine that closes after `wg.Wait()` (see [[07-concurrency-patterns]]).
- You don't *have* to close a channel. Close only when receivers need to know "no more data", such as when using `range`. An unreferenced channel is garbage collected.
- A closed channel works as a **broadcast**: every receiver wakes up. `close(done)` is the standard way to tell many goroutines to stop.

## `select`
`select` waits on several channel operations and runs whichever is ready.
```go
select {
case v := <-results:
    handle(v)
case <-ctx.Done():
    return ctx.Err()
case <-time.After(2 * time.Second):
    return errTimeout
default:
    // runs immediately if nothing is ready (non-blocking attempt)
}
```
- If **several cases are ready, Go picks one at random**. There is no priority, so you can't rely on order.
- With no `default` and nothing ready, the goroutine sleeps on every case's wait queue until one fires.
- With `default`, `select` never blocks. Beware of tight loops that spin the CPU.
- A **nil channel case is never ready**. Setting a channel variable to `nil` disables that case, a handy trick when one input is exhausted and the other continues.
- Internally (`selectgo`), the runtime shuffles the cases and locks all involved channels **in address order** to avoid deadlocks between concurrent selects.
- `time.After` inside a loop creates a new timer every iteration. In hot loops prefer one `time.NewTimer` that you `Reset`, or a `context` deadline.

## Examples worth knowing by heart
**1. Producer/consumer with `range` and `close`**
```go
func main() {
    ch := make(chan int)
    go func() {
        defer close(ch)              // the sender closes
        for i := 1; i <= 3; i++ { ch <- i }
    }()
    for v := range ch { fmt.Println(v) } // ends when ch is closed and empty
}
```

**2. Broadcast stop with a `done` channel**
```go
done := make(chan struct{}) // struct{} carries no data, only the signal
for i := 0; i < 3; i++ {
    go func(id int) {
        for {
            select {
            case <-done:
                return                // every worker sees the close
            default:
                work(id)
            }
        }
    }(i)
}
close(done) // wakes all receivers at once
```

**3. Merge two channels; disable a case with `nil`**
```go
for a != nil || b != nil {
    select {
    case v, ok := <-a:
        if !ok { a = nil; continue }  // a is finished: never selected again
        out <- v
    case v, ok := <-b:
        if !ok { b = nil; continue }
        out <- v
    }
}
```
Without setting the closed channel to `nil`, the loop would spin on the closed channel, which is always ready.

## Common failures
- **Deadlock:** `fatal error: all goroutines are asleep - deadlock!` appears when every goroutine is blocked, for example a send on an unbuffered channel with no receiver. It is a fatal error, not a recoverable panic.
- **Goroutine leak:** a goroutine blocked forever on a send or receive nobody will complete. It never shows an error, only growing memory.
- **Channel vs mutex:** channels transfer ownership of data and coordinate work. For protecting shared state like a counter or cache, a mutex is simpler and faster (see [[06-concurrency-sync-context-race]]).

## Interview Q&A
**Goroutine vs thread?** Goroutines are cheap runtime-managed tasks (about 2 KB stack, growable) multiplexed onto a small number of OS threads.

**Explain GMP in two sentences.** Goroutines (G) run on OS threads (M), but only a thread that holds a processor (P) can execute Go code, and each P has its own run queue. Idle Ps steal work from busy ones.

**What happens when a goroutine does a blocking syscall?** The thread blocks, so the runtime hands the P to another thread to keep running other goroutines.

**What does reading from a closed channel return?** The remaining buffered values first, then zero values with `ok == false`.

**Who should close a channel?** The sender (the single owner), never the receiver.

**What if multiple cases in `select` are ready?** One is chosen at random.

**Buffered vs unbuffered?** Unbuffered synchronizes sender and receiver. Buffered decouples them up to its capacity.

**How do you stop many goroutines at once?** Close a `done` channel or cancel a shared `context`.

## Related
[[06-concurrency-sync-context-race]], [[07-concurrency-patterns]], [[03-pointers-interfaces-memory]] (stack growth, escape analysis)
