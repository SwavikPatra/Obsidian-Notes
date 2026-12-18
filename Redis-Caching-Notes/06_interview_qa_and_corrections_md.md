# Interview Q&A & Technical Clarifications

> Consolidated interview questions with concise answers, plus important technical corrections to common misconceptions.
> Related: [[DSA/00-index]] | [[01-Caching-Patterns-and-Failures]] | [[02-Distributed-Locking]] | [[03-Internals-Memory-and-TTL]]

---

## 1. Practice Interview Q&A

### Q1: Why delete the cache key instead of updating it on a DB write in Cache-Aside?
**Answer:** Updating the cache during concurrent writes introduces race conditions. If Thread A updates the DB first, Thread B updates the DB second, and Thread B updates the cache before Thread A updates the cache, Redis ends up holding Thread A's **stale** value. Deleting (invalidating) the key ensures the next read fetches the latest committed value from the DB.

### Q2: How do you handle the edge case where a read populates stale data right as a write invalidates the cache?
**Answer:** Use **delayed double deletion** (delete cache $\rightarrow$ update DB $\rightarrow$ sleep ~100–500ms $\rightarrow$ delete cache again), set a bounded **TTL** as a safety net, or use **Change Data Capture (CDC)** (e.g., Debezium reading DB binlog/WAL) to asynchronously invalidate Redis in exact commit order.

### Q3: Compare Cache Stampede, Penetration, and Avalanche—and how do you mitigate each?
**Answer:**
- **Stampede:** One hot key expires and concurrent requests hammer the DB $\rightarrow$ mitigate with `singleflight`, distributed mutex (`SET NX PX`), or probabilistic early refresh (XFetch).
- **Penetration:** Queries for non-existent keys miss both cache and DB $\rightarrow$ mitigate with input validation, null caching (short TTL), and Bloom filters.
- **Avalanche:** Many keys expire simultaneously or Redis crashes $\rightarrow$ mitigate with TTL jitter, Redis HA (Sentinel/Cluster), local fallback cache, and circuit breakers.

### Q4: How do you safely implement a distributed lock in Redis?
**Answer:** Acquire with `SET key <unique_token> NX PX <ttl_ms>` so setting and expiry are atomic. Release using a **Lua script** that checks `GET key == token` before calling `DEL` so a slow process cannot delete another process's lock after expiry. For variable-length jobs, use a **watchdog** to renew the TTL periodically; for strict correctness across failovers, use **fencing tokens** or a consensus store like ZooKeeper/etcd.

### Q5: Why is a single-instance or Sentinel Redis lock not 100% safe for financial transactions?
**Answer:** Redis replication is asynchronous. If a client acquires a lock on the Primary and the Primary crashes before replicating that key to a Replica, Sentinel promotes the Replica, allowing a second client to acquire the same lock simultaneously. Financial correctness requires **fencing tokens** at the storage layer, DB ACID transactions (`SELECT FOR UPDATE` / optimistic locking), or a CP consensus lock (ZooKeeper/etcd).

### Q6: If Redis is single-threaded, how does it handle 100,000+ ops/sec?
**Answer:** All data lives in RAM (nanosecond latency), network sockets are multiplexed on one thread using `epoll`/`kqueue` (avoiding context-switching and lock contention), and Redis 6+ offloads socket read/write parsing to background I/O threads while executing commands sequentially on the main thread.

### Q7: What is the difference between `DEL` and `UNLINK`?
**Answer:** `DEL` reclaims memory synchronously on the main event loop, which stalls Redis if the key is a large Hash/Set/List. `UNLINK` removes the key from the keyspace in $O(1)$ and frees the underlying memory asynchronously in a background thread.

### Q8: How does Redis expire keys without scanning the entire keyspace?
**Answer:** Redis combines **lazy expiration** (checking TTL on access) with **active expiration** (sampling 20 keys with TTLs 10 times per second, deleting expired ones, and repeating immediately if $> 25\%$ of sampled keys were expired).

### Q9: Which `maxmemory-policy` should you choose for a pure cache vs. a primary store?
**Answer:** Use `allkeys-lru` (or `allkeys-lfu` for skewed hot-key workloads) for a pure cache so Redis evicts old entries when full. Use `noeviction` when Redis stores critical state/queues where silent data eviction would cause bugs.

### Q10: How would you implement a distributed sliding-window rate limiter in Redis?
**Answer:** Use a **Sorted Set (`ZSET`)** per user/IP where both member and score are the request timestamp (plus a unique suffix). In a pipeline or Lua script: `ZREMRANGEBYSCORE` removes timestamps older than `now - window`, `ZCARD` checks current count against the limit, `ZADD` records the new request, and `PEXPIRE` cleans up idle keys.

---

## 2. Technical Corrections & Clarifications

Keep these distinctions sharp during design discussions and interviews:

| Topic | Common Misconception | Accurate Behavior |
| :--- | :--- | :--- |
| **Redis Threading** | *"Redis is completely single-threaded."* | **Command execution** is single-threaded, but Redis uses background BIO threads (for `UNLINK`, AOF `fsync`, RDB saving) and **I/O threads** (Redis 6+) for socket reads/writes. |
| **LRU Eviction** | *"Redis maintains a strict global LRU linked list."* | Exact LRU consumes too much RAM. Redis uses **approximated LRU/LFU** by randomly sampling `maxmemory-samples` (default 5) keys and evicting the best candidate. |
| **LRU vs. LFU** | *"`allkeys-lru` is always best for caching."* | If a rarely-used batch scan touches thousands of keys once, LRU evicts genuinely hot items. **`allkeys-lfu`** tracks access frequency (with decay) and protects hot keys against scan pollution. |
| **Hash Field TTLs** | *"Redis Hashes never support per-field TTLs."* | Historically true (TTL was top-level key only), which required workarounds; however, **Redis 7.4+** added native per-field expiration (`HEXPIRE`, `HPEXPIRE`). |
| **`singleflight` Scope** | *"`singleflight` prevents database stampedes across my whole cluster."* | `golang.org/x/sync/singleflight` only deduplicates concurrent calls **within a single OS process**. Across $N$ pods, up to $N$ requests still reach the DB unless paired with a Redis distributed lock. |
| **Bloom Filter Deletes** | *"You can delete keys from a standard Bloom Filter when records are deleted."* | Standard Bloom filters **cannot delete** bits without risking false negatives for other keys. Use a **Counting Bloom Filter**, **Cuckoo Filter**, or periodic rebuilds. |
| **RDB `BGSAVE` Memory** | *"RDB snapshotting doubles Redis RAM usage."* | `fork()` uses OS **Copy-on-Write (CoW)**—pages are only duplicated if modified while `BGSAVE` runs. Worst-case 2x RAM happens only if almost all pages are rewritten during the snapshot. |