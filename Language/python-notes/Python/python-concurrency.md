---
tags: [python, concurrency, gil, asyncio, interview]
status: learning
last-reviewed: 2026-11-05
---
---

## title: Python Concurrency aliases: [Python Concurrency Interview Notes, GIL notes] tags: [python, concurrency, interview] status: learning created: 2026-12-16 last-reviewed: 2026-12-16

# Python Concurrency

Covers days 6-7 of [[20-day-study-plan]]. Kept short on purpose: for backends the main questions are "what is the GIL" and "threads vs asyncio vs processes". Go comparison: [[concurrency-go-vs-python]].

> [!abstract] Map of this note
> 
> 1. [[#1. Which tool for which job]]
> 2. [[#2. The GIL (Global Interpreter Lock)]]
> 3. [[#3. Threads, pools and processes]]
> 4. [[#4. asyncio]]
> 5. [[#5. Python vs Go (honest summary)]]
> 6. [[#Quick interview answers]]

## 1. Which tool for which job

- **Concurrency:** many tasks in progress by interleaving them (one cook switching between pots).
- **Parallelism:** tasks running at the same instant on different cores (many cooks).
- **CPU-bound** = the CPU is the bottleneck (parsing, number crunching). **I/O-bound** = waiting on network, disk or DB.

Step one in any answer: _"is this I/O-bound or CPU-bound?"_

|Workload|Use|Why|
|---|---|---|
|I/O-bound, few tasks|`threading` / `ThreadPoolExecutor`|Threads wait on I/O, and the GIL is released while waiting|
|I/O-bound, thousands of tasks|`asyncio`|Cheap tasks on one thread, no thread-per-connection|
|CPU-bound|`multiprocessing` / `ProcessPoolExecutor`|Separate processes, each with its own GIL, so real parallelism|

## 2. The GIL (Global Interpreter Lock)

- In CPython, only one thread executes Python bytecode at a time. (Interview-relevant, asked very often.)
- **Why it exists:** it keeps reference counting simple and safe (see [[python-core]]). Without it, two threads could corrupt an object's refcount.
- **What it blocks:** parallel CPU work across threads. Four threads doing math run no faster than one.
- **What it doesn't block:** I/O. The GIL is released while a thread waits on network or disk, and many C extensions (NumPy) release it for heavy work.
- **It does not make your code thread-safe.** `count += 1` is several bytecode steps (read, add, write), so threads can interleave and lose updates. Use a `threading.Lock`.
- Free-threaded builds (no GIL) exist in newer CPython versions but are not the default, so check the current status before relying on them.

## 3. Threads, pools and processes

Threads are **preemptive**: the OS can switch between them at any moment, which is why race conditions happen.

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=10) as pool:       # bounded pool, like a Go worker pool
    results = list(pool.map(fetch, urls))              # I/O-bound: threads are fine despite the GIL
```

**Race condition and lock:** two threads modify shared data and one update is lost. A lock lets only one thread in at a time.

```python
import threading
lock = threading.Lock()
with lock:                 # protect shared state, same idea as sync.Mutex in Go
    counter += 1
```

- **Deadlock:** thread A holds lock 1 and waits for lock 2, while B holds lock 2 and waits for lock 1, so both wait forever. Avoid by always taking locks in the same order.
- Prefer passing data through a `queue.Queue` (thread-safe) over sharing variables.

**Processes (CPU-bound):** swap in `ProcessPoolExecutor`. Each process has its own memory and its own GIL, so they run on different cores. Arguments and results are **pickled** (serialized and copied) between processes, so huge objects can erase the speedup. On some platforms you need an `if __name__ == "__main__":` guard.

## 4. asyncio

- **Event loop:** one thread runs many coroutines. A coroutine runs until it hits `await`, then hands control back so another can run (cooperative, not preemptive).
- **Coroutine vs task:** calling an `async def` gives a coroutine object that does nothing until awaited. `asyncio.create_task()` schedules it to run concurrently. Forgetting `await` is a classic bug.

```python
import asyncio, httpx

async def fetch_all(urls):
    async with httpx.AsyncClient(timeout=5) as client:     # one shared client = pooled connections
        calls = [client.get(u) for u in urls]
        return await asyncio.gather(*calls)                # all requests in flight together

# entry point: asyncio.run(fetch_all(urls))
```

- **Timeout and cancellation:** `async with asyncio.timeout(2):` (3.11+) cancels the work and raises `TimeoutError` when time runs out. `task.cancel()` raises `CancelledError` inside the task. `asyncio.TaskGroup` (3.11+) cancels siblings if one fails (plain `gather` does not).
- **Limit concurrency:** `asyncio.Semaphore(10)` caps how many tasks run at once (e.g. max 10 requests in flight).
- **The classic mistake:** a blocking call inside `async def` freezes the whole loop, so every other request waits.

```python
async def bad():
    time.sleep(1)                         # BLOCKS the loop: nothing else runs for 1s
async def good():
    await asyncio.sleep(1)                # yields control while waiting
async def wrap_blocking():
    await asyncio.to_thread(blocking_fn)  # run blocking code in a thread (or loop.run_in_executor)
```

## 5. Python vs Go (honest summary)

- **Go:** goroutines are cheap and run in parallel on all cores; channels and `select` are built in. See [[scheduler-gmp]] and [[channels-and-select]].
- **Python:** threads are limited by the GIL for CPU work; asyncio gives high I/O concurrency on one core; real parallelism needs multiple processes.
- **Backend impact:** a Python service scales by running several worker processes (e.g. one per core) and using asyncio for I/O, where Go would use one process with many goroutines.
- Equivalents: `queue.Queue` ~ channel, `threading.Lock` ~ `sync.Mutex`, `ThreadPoolExecutor` ~ worker pool, `asyncio.timeout` ~ `context.WithTimeout`.

## Quick interview answers

- **What is the GIL and why does it exist?** A lock in CPython so only one thread runs bytecode at a time, which keeps memory management (refcounting) simple and safe.
- **Threads or asyncio?** Threads for a modest number of blocking I/O calls or blocking libraries; asyncio for many concurrent connections with async libraries; processes for CPU-bound work.
- **Threads or processes for CPU-bound work?** Processes, since each has its own GIL.
- **Why does one blocking call freeze asyncio?** There is one thread running all coroutines, and a blocking call never yields back to the loop.
- **Is `count += 1` thread-safe with the GIL?** No, it is not atomic. Use a lock.
- **Concurrency vs parallelism?** Interleaving tasks vs running them at the same instant on multiple cores.
- **What is a deadlock?** Two threads each waiting for a lock the other holds. Avoid with a consistent lock order.

## Just so you know (hints only)

- `threading.Event`, `Condition`, `RLock` for more advanced thread coordination.
- `multiprocessing.shared_memory` to share data between processes without pickling.

## Related

[[python-core]], [[fastapi]] (sync vs async endpoints), [[concurrency-go-vs-python]], [[worker-pool-graceful-shutdown]] (Go)