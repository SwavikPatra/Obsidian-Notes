---
tags: [concurrency, golang, python, comparison]
status: learning
last-reviewed: 2026-11-05
---
# Concurrency: Go vs Python

Go side: [[00-concurrency-index]]. Python side: [[python-concurrency]].

| Concept | Go | Python |
|---|---|---|
| Unit of concurrency | Goroutine (~2 KB stack, runtime-scheduled) | Thread, asyncio task, or process |
| Parallelism on multi-core | Yes, `GOMAXPROCS` Ps run Gs in parallel | Not with threads for CPU work (GIL); use processes |
| Scheduler | GMP model, work-stealing, preemption: [[scheduler-gmp]] | OS schedules threads; asyncio event loop is cooperative (switches only at `await`) |
| Message passing | Channels, `select`: [[channels-and-select]] | `queue.Queue`, `asyncio.Queue` |
| Mutual exclusion | `sync.Mutex`, `RWMutex`: [[sync-primitives]] | `threading.Lock`, `asyncio.Lock` |
| Wait for all workers | `sync.WaitGroup` | `join()`, `asyncio.gather`, executor context manager |
| Run once | `sync.Once` | Module-level init, `functools.cache`, or a lock-guarded flag |
| Cancellation / timeout | `context.Context`: [[context-cancellation]] | `asyncio.timeout`, `Task.cancel()` |
| Graceful shutdown | `close(tasks)` + `ctx.Done()`: [[worker-pool-graceful-shutdown]] | Sentinel value (`None`) in a queue, `queue.join()`, cancel tasks |
| Race detection | `go test -race`: [[race-detector-and-data-races]] | No built-in detector; use locks and careful design, plus tests |
| Typical scaling model | One process, many goroutines | Several worker processes, asyncio inside each |

## Questions to answer
- **What does the GIL stop, and what does it not stop?** It stops threads from running Python bytecode in parallel. It does not stop I/O waits from overlapping, and it does not make `count += 1` atomic.
- **When do you pick threads vs asyncio vs multiprocessing?** Blocking I/O with a small number of tasks: threads. Many concurrent connections with async libraries: asyncio. CPU-bound: processes.
- **Does `count += 1` need a lock in Python?** Yes, it is read, add, write.

```python
# Test it yourself: does this lose updates without a lock?
import threading
count = 0
def inc():
    global count
    for _ in range(100_000):
        count += 1          # read -> modify -> write, not atomic
threads = [threading.Thread(target=inc) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print(count)                # compare with 400000 (results vary by Python version)
```
