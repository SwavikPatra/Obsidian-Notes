---
tags:
  - topic/connection-pooling
  - topic/caching
  - db/postgresql
---

# Connection Pooling & Redis Caching

## 1. One-Line Definition
Connection pooling reuses a bounded set of database connections across app workers, while Redis caching absorbs repetitive read traffic and rate-limits hot write paths in memory.

## 2. Why It Matters
In PostgreSQL, every client connection spawns a dedicated OS backend process (~5–10 MB RAM). Opening a new connection per HTTP request—or failing to invalidate cached rows on update—quickly takes down production services.

## 3. How It Works

### Connection Pooling (PgBouncer / App Pools)
- **Why Direct Per-Request Connections Fail:** TCP + TLS + auth handshake adds latency, and 500 concurrent web workers opening 500 connections exhaust `max_connections` and cause CPU context-switch thrashing.
- **How Pooling Solves It:** A pooler (e.g., **PgBouncer** in `transaction` mode, or `pgxpool` / SQLAlchemy pool) holds ~20–50 warm DB connections and multiplexes thousands of short app queries onto them.
- **Rule:** Never hold a pooled DB connection open while making slow external HTTP/payment API calls.

### Cache-Aside Pattern & Invalidation
```text
Read:  Check Redis -> HIT: return data
                   -> MISS: query Postgres -> write to Redis with TTL -> return data
Write: Update Postgres -> DELETE cache key (invalidate, don't overwrite)
```
- **Why Delete Over Update:** Updating the cache in place risks race conditions where two concurrent updates overwrite each other out of order. Deleting forces the next reader to load fresh state.
- **Safety Nets:** Always attach a **TTL** (with random jitter to prevent simultaneous expiration / **cache stampede**), and use single-flight / distributed locks when rebuilding expensive keys.

### High-Concurrency Backend Patterns (Redis + SQL)
- **Flash Sale / Ticket Inventory:** Decrement an atomic counter in Redis (`DECRBY tickets 1`) to shed excess traffic at the edge; for requests that pass, enforce the true invariant in PostgreSQL (`UPDATE inventory SET stock = stock - 1 WHERE id = ? AND stock > 0`).
- **Viral Post Likes:** Buffer rapid increments in Redis (`INCR post:123:likes`) and flush batched deltas to PostgreSQL every few seconds, or shard counter rows across `1..10` buckets in SQL to avoid single-row lock contention.

## 4. Gotchas & Common Mistakes
- **Session Features Behind Transaction-Mode PgBouncer:** Session-level `SET` variables, prepared statements (unless configured), `LISTEN/NOTIFY`, and session-scoped `pg_advisory_lock` do not work reliably when PgBouncer reassigns connections per transaction.
- **Caching Without TTLs:** Any missed invalidation path leaves permanent stale data unless a bounded TTL expires it.

## 5. 30-Second Interview Answer
> "Because each PostgreSQL connection is an OS process, opening connections per request causes handshake latency and memory exhaustion; I use a bounded connection pool like `pgxpool` or PgBouncer and keep external API calls outside transactions. For read-heavy endpoints, I use Redis cache-aside with jittered TTLs and delete—rather than overwrite—cache keys on database writes."

## 6. Related Notes
- [[01-Scaling-Replication-and-Sharding]]
- [[03-Locking-Strategies-and-Deadlocks]]
