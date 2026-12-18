# Redis Internals, Memory Management & TTL

> Covers the event loop, I/O threading, memory allocators, eviction policies, lazy/active expiration, lazy freeing, and TTL strategies.
> Related: [[DSA/00-index]] | [[04-Data-Structures]] | [[01-Caching-Patterns-and-Failures]] | [[06-Interview-QA-and-Corrections]]

---

## 1. Event Loop & Threading Model

### Why Redis is Fast Despite a Single Command Thread
1. **Pure In-Memory Execution:** RAM access is nanoseconds vs. milliseconds for disk.
2. **I/O Multiplexing (`epoll` / `kqueue`):** A single event loop monitors thousands of concurrent client sockets without thread context-switching overhead.
3. **Zero Lock Contention:** Because commands execute sequentially on one thread, Redis avoids mutexes/locks on internal data structures—making every single command **atomic**.

### Redis 6.0+ Threaded Network I/O
- Network socket reads and response writes are CPU-heavy at scale.
- Redis 6+ offloads **socket read/parse** and **socket write** to configurable I/O threads (`io-threads 4`), while **all command execution still runs on the single main thread**.

### Commands That Block the Event Loop (Avoid in Production)
- `KEYS *` $\rightarrow$ use `SCAN` (cursor-based, non-blocking).
- `FLUSHALL` / `FLUSHDB` $\rightarrow$ use `FLUSHALL ASYNC`.
- `DEL` on huge collections (millions of fields/elements) $\rightarrow$ use `UNLINK`.
- `SMEMBERS` / `HGETALL` on massive keys $\rightarrow$ use `SSCAN` / `HSCAN`.
- Heavy `SORT` or long-running Lua scripts.

---

## 2. Memory Management

### Memory Allocator (`jemalloc`)
- Redis uses **`jemalloc`** by default on Linux because it minimizes fragmentation using size-class slabs and thread-local arenas.
- Check memory stats with `INFO memory`:
  - `used_memory`: Bytes allocated by Redis allocator.
  - `used_memory_rss`: Resident Set Size (physical memory seen by OS).
  - `mem_fragmentation_ratio` = $\frac{\text{used\_memory\_rss}}{\text{used\_memory}}$.

### Interpreting Fragmentation Ratio
- **$\approx 1.0 - 1.5$:** Healthy.
- **$> 1.5$:** Significant external fragmentation (often caused by frequent variable-sized updates/deletes). Fix via `CONFIG SET activedefrag yes` or rolling restarts.
- **$< 1.0$:** Redis is swapping to disk—severe latency degradation! Disable swap or add RAM immediately.

### Memory Optimization Techniques
- Use **Hashes** instead of many separate String keys for small objects (triggers compact `listpack` encoding).
- Always set **TTLs** on cache keys.
- Prefer **integers** and short key names (`u:123` instead of `application:production:user:profile:123`).

---

## 3. Eviction & Expiration

### Eviction Policies (`maxmemory-policy`)
Triggered when `used_memory` reaches `maxmemory`:

| Policy | Behavior | Best For |
| :--- | :--- | :--- |
| `noeviction` | Returns errors on write commands (`OOM`) once full. | Persistent queues / primary data store where data loss is unacceptable. |
| `allkeys-lru` | Evicts least recently used keys across **all** keys. | **General-purpose caching** (most common). |
| `allkeys-lfu` | Evicts least frequently used keys across **all** keys. | Skewed workloads with hot items that must stay cached despite occasional idle gaps. |
| `volatile-lru` | Evicts LRU keys **only among keys with a TTL**. | Mixed workloads (persistent keys + cache keys in same instance). |
| `volatile-lfu` | Evicts LFU keys **only among keys with a TTL**. | Mixed workloads prioritizing hot cache keys. |
| `volatile-ttl` | Evicts keys with the **shortest remaining TTL**. | Time-sensitive expiring datasets. |
| `allkeys-random` / `volatile-random` | Evicts random keys. | Uniform access patterns where LRU/LFU overhead isn't needed. |

*Note:* Redis uses **approximated LRU/LFU** (sampling `maxmemory-samples`, default 5 keys, and evicting the best candidate) to save memory over exact linked-list LRU.

### How Key Expiration Works (Lazy + Active)
Redis uses two complementary mechanisms to delete expired keys:
1. **Lazy Expiration (Passive):** When a client accesses a key (`GET`), Redis checks if its TTL has passed; if expired, it deletes it immediately and returns `nil`. *(Downside: never-accessed expired keys waste RAM.)*
2. **Active Expiration (Periodic):** 10 times per second (configurable via `hz`), Redis samples 20 random keys with TTLs, deletes expired ones, and **repeats immediately if $> 25\%$ of sampled keys were expired**.

### Lazy Freeing (`UNLINK` & Async Eviction)
- `DEL big_hash` frees memory synchronously on the main thread (blocks event loop).
- `UNLINK big_hash` unlinks the key from the keyspace in $O(1)$ and frees memory asynchronously in a background BIO thread.
- Enable async freeing for eviction and expiration in `redis.conf`:
  ```conf
  lazyfree-lazy-eviction yes
  lazyfree-lazy-expire yes
  lazyfree-lazy-server-del yes
  ```

---

## 4. TTL Strategies

| Strategy | Description | Use Case |
| :--- | :--- | :--- |
| **Fixed TTL + Jitter** | `base_ttl + random(0, jitter)` | Standard cache-aside entries; prevents cache avalanche. |
| **Sliding Expiration** | Reset TTL on every read (`GETEX key EX 3600`). | User sessions, auth tokens, active shopping carts. |
| **Versioned Keys (No Invalidation)** | Include version/hash in key (`user:123:v4`). Old keys expire naturally via TTL. | Immutable config snapshots, schema/deploy rollouts. |
| **Soft + Hard TTL (Stale-While-Revalidate)** | Store `{data, soft_expiry}` with a longer Redis hard TTL. Serve stale immediately if past `soft_expiry` while refreshing asynchronously. | High-traffic APIs prioritizing ultra-low tail latency. |
| **Event-Driven Invalidation + Safety TTL** | Delete cache on DB mutation (CDC / app event), plus a long fallback TTL (e.g., 24h) to self-heal missed events. | High-consistency transactional data. |