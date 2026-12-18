# Distributed Locking (Interview Core)

> Only what's needed for interviews. Related: [[DSA/00-index]] | [[01-Caching-Patterns-and-Failures]] | [[06-Interview-QA-and-Corrections]]

---

## 1. Why it exists

`sync.Mutex` / `threading.Lock` only work inside **one process**. With multiple servers, each has its own memory, so a local lock is invisible to the others. Put the lock in a shared place (Redis) so all servers see it.

It is **advisory**: Redis only stores a key. It cannot stop a client from touching the resource.

---

## 2. First ask: do I even need one?

**No lock needed** (everything lives in one DB row), use the DB:

- Atomic SQL: `UPDATE accounts SET balance = balance - 100 WHERE id = 1 AND balance >= 100`
- `SELECT ... FOR UPDATE` (row lock until transaction ends)
- Optimistic locking: `UPDATE ... WHERE version = :expected_version`

**Lock needed** (outside the DB's reach):

- Duplicate payment / external API calls
- Cron job that must run on only one instance
- Workflows spanning systems (S3 + DB)

> Interview tip: for "prevent double spending", start with the atomic UPDATE. Mention a distributed lock only if the work goes beyond the DB.

---

## 3. Redis lock

**Acquire**

```redis
SET lock:order:123 <uuid> NX PX 30000
```

- `NX`: only one client wins
- `PX 30000`: auto-expires, so a crashed holder doesn't block forever
- `uuid`: so you only release **your own** lock

**Release** (Lua, so check + delete is atomic)

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

Never do `GET` then `DEL` from app code: the lock can change hands between the two calls.

**Key design:** `lock:<domain>:<entity_id>`, as fine-grained as possible (`lock:user:42`, not `lock:orders`). Taking multiple locks? Always acquire in sorted order to avoid deadlocks.

---

## 4. The weakness: lock expiry trap

1. A takes the lock (10s TTL), then stalls (GC pause / network) for 12s
2. Lock expires, B takes it and writes
3. A wakes up, doesn't know it lost the lock, and overwrites B

Redis can't prevent this, so **the resource must defend itself**:

- **Fencing token:** each lock grant gets an increasing number; DB rejects writes with an older number
- **Optimistic locking:** `WHERE version = :expected_version`
- **Idempotency keys:** dedupe repeated requests by unique ID

**Watchdog:** a background task extends the TTL (every TTL/3) while the worker is alive. Helps with slow jobs, but not with a total freeze.

---

## 5. Just recognize the names

- **Redlock:** 5 independent Redis masters, lock = majority (3/5) within the TTL. Criticized by Martin Kleppmann (relies on clocks, no fencing tokens).
- **Redis failover risk:** async replication means the primary can die before copying the lock, so the new primary gives it to a second client.
- **ZooKeeper / etcd:** consensus-based (ZAB / Raft), for strict correctness. Slower, heavier to run.
- **Postgres advisory locks:** `pg_try_advisory_xact_lock(id)`, a lock with no extra infrastructure, released on commit/rollback.

---

## One-line answer for interviews

> "A Redis lock is best-effort, good for efficiency. For real correctness, the resource itself must enforce it with fencing tokens or versioning."