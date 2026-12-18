# Redis Data Structures

> Covers core Redis data types, internal encodings, commands, use cases, and time complexity.
> Related: [[DSA/00-index]] | [[03-Internals-Memory-and-TTL]] | [[05-Go-Integration-and-Ops]] | [[06-Interview-QA-and-Corrections]]

---

## 1. Overview

Redis is a **data structure server**, not just a plain key-value store. Choosing the right structure reduces network round-trips, enforces atomicity, and cuts memory usage via compact internal encodings (`int`, `embstr`, `listpack`, `ziplist`, `skiplist`).

---

## 2. Strings

- **Description:** Binary-safe byte sequences up to **512 MB** (text, serialized JSON/Protobuf, integers, bitmaps).
- **Internal Encodings:** `int` (64-bit signed integer), `embstr` ($\le 44$ bytes, single allocation), `raw` ($> 44$ bytes).
- **Key Commands:**
  - `SET key val EX 60 NX` (atomic cache populate / lock)
  - `GET`, `MGET`, `MSET` (batching reduces RTT)
  - `INCR`, `INCRBY`, `DECR` (atomic counters)
  - `GETDEL`, `GETEX`
- **Use Cases:** Caching serialized payloads, distributed locks (`SET NX PX`), rate-limiting counters, feature flags.

---

## 3. Hashes

- **Description:** Field-value maps stored under a single key (analogous to a Go `map[string]string` or JSON object).
- **Internal Encodings:** `listpack` (very memory-efficient when fields $\le 128$ and values $\le 64$ bytes) or `hashtable`.
- **Key Commands:**
  - `HSET user:1 name "Alice" role "admin"`
  - `HGET user:1 name`, `HMGET`, `HGETALL` (avoid on huge hashes; use `HSCAN`)
  - `HINCRBY user:1 login_count 1`
  - `HDEL`, `HEXISTS`
- **Use Cases:** User profiles, session state, shopping carts (allows updating a single field without deserializing/reserializing an entire JSON blob).
- *Note:* Per-field TTLs (`HEXPIRE`) were introduced in **Redis 7.4+**; on older versions, TTL applies only to the top-level hash key.

---

## 4. Lists

- **Description:** Doubly-linked lists (`quicklist`—a linked list of `listpack` nodes) ordered by insertion.
- **Key Commands:**
  - `LPUSH`, `RPUSH`, `LPOP`, `RPOP`
  - `BLPOP`, `BRPOP` (blocking pop for workers)
  - `LRANGE key 0 9` (fetch latest 10 items)
  - `LTRIM key 0 99` (cap list to 100 items)
- **Use Cases:** Simple producer-consumer work queues (`LPUSH` + `BRPOP`), recent activity feeds / timelines (`LPUSH` + `LTRIM`).
- *Note:* For durable consumer groups with acknowledgments and replay, prefer **Redis Streams** (`XADD` / `XREADGROUP`) over Lists.

---

## 5. Sets

- **Description:** Unordered collections of **unique** strings.
- **Internal Encodings:** `intset` (all integers, small count), `listpack`, or `hashtable`.
- **Key Commands:**
  - `SADD`, `SREM`, `SISMEMBER`, `SMISMEMBER`
  - `SCARD` (cardinality in $O(1)$)
  - `SINTER`, `SUNION`, `SDIFF` (server-side set algebra)
  - `SRANDMEMBER`, `SPOP`
- **Use Cases:** Tagging systems, unique visitor tracking, mutual friends (`SINTER user:1:friends user:2:friends`), raffles/random draws (`SPOP`).

---

## 6. Sorted Sets (`ZSET`)

- **Description:** Collection of unique string members, each associated with a floating-point **score**, ordered by score (and lexicographically on ties).
- **Internal Encodings:** `listpack` (small sets) or **`skiplist` + `hashtable`** (enables $O(\log N)$ rank queries and $O(1)$ score lookups).
- **Key Commands:**
  - `ZADD leaderboard 1500 "player1"`
  - `ZINCRBY leaderboard 50 "player1"`
  - `ZREVRANGE leaderboard 0 9 WITHSCORES` (top 10)
  - `ZRANK` / `ZREVRANK` (0-based rank)
  - `ZRANGEBYSCORE` / `ZREMRANGEBYSCORE` (range queries & pruning)
- **Use Cases:**
  - Real-time gaming/sales **leaderboards**.
  - **Sliding-window rate limiter** (score = timestamp in ms, `ZREMRANGEBYSCORE` prunes old window, `ZCARD` counts requests).
  - Priority queues / delayed job schedulers (score = execution timestamp).

---

## 7. Time Complexity Summary

| Data Structure | Operation | Command(s) | Time Complexity |
| :--- | :--- | :--- | :--- |
| **String** | Get / Set / Incr | `GET`, `SET`, `INCR` | $O(1)$ |
| **Hash** | Get / Set / Delete field | `HGET`, `HSET`, `HDEL` | $O(1)$ |
| **Hash** | Get all fields | `HGETALL` | $O(N)$ |
| **List** | Push / Pop head or tail | `LPUSH`, `RPUSH`, `LPOP`, `RPOP` | $O(1)$ |
| **List** | Access by index / range | `LINDEX`, `LRANGE` | $O(N)$ ($O(S+N)$ for range) |
| **Set** | Add / Remove / Check member | `SADD`, `SREM`, `SISMEMBER` | $O(1)$ |
| **Set** | Intersection / Union / Diff | `SINTER`, `SUNION`, `SDIFF` | $O(N \cdot M)$ / $O(N)$ |
| **Sorted Set** | Add / Remove / Update score | `ZADD`, `ZREM`, `ZINCRBY` | $O(\log N)$ |
| **Sorted Set** | Get member score | `ZSCORE` | $O(1)$ |
| **Sorted Set** | Get rank / Range by rank | `ZRANK`, `ZREVRANGE` | $O(\log N + M)$ |