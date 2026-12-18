# Caching Patterns & Failures

> Covers read/write strategies, common cache failure modes, mitigations, guarantees, layered defense, and interview one-liners.
> Related: [[DSA/00-index]] | [[02-Distributed-Locking]] | [[03-Internals-Memory-and-TTL]] | [[06-Interview-QA-and-Corrections]]

---

## 1. Caching Patterns

### Cache-Aside (Lazy Loading)
- **Read:** App checks Redis $\rightarrow$ on miss, queries DB $\rightarrow$ writes result to Redis with TTL $\rightarrow$ returns data.
- **Write:** App writes to DB $\rightarrow$ **deletes (invalidates)** cache key (preferred over updating cache to avoid race conditions).
- **Pros:** Only requested data is cached; resilient to Redis downtime (falls back to DB).
- **Cons:** Cache miss penalty (3 trips); potential stale window between DB write and cache invalidation.

### Read-Through
- App always talks to the cache provider; the cache itself loads missing entries from the DB on a miss.
- Simplifies application code, but requires cache-side loader support (less common with raw Redis; common in CDNs/Guava/Caffeine).

### Write-Through
- App writes to cache $\rightarrow$ cache synchronously writes to DB before returning success.
- **Pros:** Cache is always consistent with DB.
- **Cons:** Higher write latency (two synchronous writes); caches data that may never be read.

### Write-Behind (Write-Back)
- App writes to cache $\rightarrow$ cache immediately acknowledges $\rightarrow$ asynchronously batches and flushes writes to DB.
- **Pros:** Ultra-fast writes; absorbs write spikes via batching.
- **Cons:** **Risk of data loss** if cache node crashes before flushing; eventual consistency.

---

## 2. Caching Failure Modes

| Failure Mode | Cause | Impact |
| :--- | :--- | :--- |
| **Cache Stampede (Thundering Herd)** | A single **hot key** expires (or is invalidated), and thousands of concurrent requests miss simultaneously and hit the DB. | Sudden DB CPU/connection spike; cascading timeouts. |
| **Cache Penetration** | Requests query keys that **exist in neither cache nor DB** (e.g., invalid IDs, malicious scraping). | Every request bypasses cache and hits DB directly. |
| **Cache Avalanche** | **Massive number of keys expire at the exact same time** (uniform TTL) OR the entire Redis cluster crashes. | Huge sustained wave of DB queries; complete outage. |

---

## 3. Mitigations

### A. Preventing Cache Stampede

#### 1. Process-Local Request Coalescing (`singleflight` in Go)
- Deduplicates concurrent in-flight calls for the same key **within a single application instance**.
- Only 1 goroutine queries the DB; others wait on the shared result channel.
- *Limitation:* Does **not** coordinate across multiple app instances/pods.

```go
var g singleflight.Group

func GetUser(ctx context.Context, id string) (*User, error) {
    val, err, _ := g.Do("user:"+id, func() (any, error) {
        return fetchFromDBAndCache(ctx, id)
    })
    if err != nil {
        return nil, err
    }
    return val.(*User), nil
}
```

#### 2. Distributed Mutex Lock (Redis `SET NX PX`)
- On cache miss, acquire a short-lived lock (`lock:user:123`).
- Winner fetches from DB and populates cache; losers sleep briefly and retry reading from cache.
- Coordinates across **all** application servers.

#### 3. Probabilistic Early Expiration (XFetch)
- Recomputes the cache entry *before* its actual TTL expires using a probability that increases as expiry approaches:
  $$\text{currentTime} - \Delta \cdot \beta \cdot \ln(\text{rand}(0, 1)) \ge \text{expiry}$$
  where $\Delta$ is recomputation time and $\beta > 0$ (typically $1$).
- Refreshes hot keys seamlessly in the background without ever hitting a hard miss.

### B. Preventing Cache Penetration

#### 1. Cache Null / Empty Values
- When DB returns `NotFound`, store a sentinel value (`"__NULL__"`) in Redis with a **short TTL** (e.g., 30–60s).
- Stops repeated DB lookups for the same missing ID while bounding staleness if the record is later created.

#### 2. Bloom Filter
- Space-efficient probabilistic data structure placed in front of Redis (in-memory or via RedisBloom `BF.EXISTS`).
- **Guarantees:** Zero false negatives (if Bloom filter says "no", key definitely does not exist $\rightarrow$ reject immediately). Small false-positive rate (passes through to Redis/DB).
- *Note:* Standard Bloom filters do not support deletions (use Counting Bloom Filter or periodic rebuilds).

### C. Preventing Cache Avalanche

#### 1. TTL Jitter
- Add random jitter to base TTLs so bulk-loaded keys do not expire simultaneously:
  $$\text{TTL} = \text{baseTTL} + \text{rand}(0, \text{jitterRange})$$
  (e.g., `10m + rand(0, 120s)`).

#### 2. High Availability & Circuit Breaking
- Use Redis Sentinel / Redis Cluster for automatic failover.
- Add an application-level **circuit breaker** + local in-memory fallback cache (`Ristretto` / `BigCache`) to protect the DB if Redis goes down.

---

## 4. Guarantees Comparison

| Mechanism | Scope | Prevents Stampede? | Prevents Penetration? | Prevents Avalanche? |
| :--- | :--- | :---: | :---: | :---: |
| `singleflight` | Single process | Yes (per pod) | No | Partial |
| Distributed Lock (`SET NX`) | Cluster-wide | Yes | No | Partial |
| XFetch (Early Refresh) | Cluster-wide | Yes | No | No |
| Null Caching | Cluster-wide | No | Yes | No |
| Bloom Filter | Cluster-wide | No | Yes | No |
| TTL Jitter | Cluster-wide | No | No | Yes |

---

## 5. Layered Defense Architecture

Combine defenses in layers for production resilience:

1. **Layer 1 — Edge / Validation:** Input validation + **Bloom Filter** (rejects non-existent IDs before touching cache/DB).
2. **Layer 2 — Local Process:** In-memory L1 cache (optional, tiny TTL) + **`singleflight`** (collapses concurrent misses per pod).
3. **Layer 3 — Distributed Cache (Redis):** **Distributed Mutex** for expensive hot keys + **Null Caching** + **TTL Jitter** + **XFetch**.
4. **Layer 4 — Database Protection:** Connection pool limits, rate limiting, and circuit breakers.

---

## 6. Interview One-Liners

- **Cache-Aside write rule:** *"Update the database first, then delete the cache key—never update the cache directly during concurrent writes, or out-of-order execution will leave stale data."*
- **Stampede vs. Penetration vs. Avalanche:** *"Stampede is one hot key expiring; penetration is querying keys that don't exist anywhere; avalanche is many keys expiring at once or Redis crashing."*
- **`singleflight` vs. Redis Lock:** *"`singleflight` deduplicates concurrent misses inside one Go process; a Redis `SET NX` lock coordinates across all pods."*
- **Bloom Filter trade-off:** *"A Bloom filter has zero false negatives—if it says absent, we safely skip the DB—at the cost of a small, tunable false-positive rate and no native deletes."*