---
tags:
  - topic/query-optimization
  - topic/n-plus-1
  - db/postgresql
---

# Query Rewrites & N+1 Prevention

## 1. One-Line Definition
Query rewriting transforms non-sargable predicates, row-by-row N+1 loops, and wide `SELECT *` fetches into set-based, index-friendly SQL without changing semantics.

## 2. Why It Matters
Even with perfect indexes in place, wrapping an indexed column in a function or firing N+1 queries inside an ORM loop will cripple production latency.

## 3. How It Works

### Sargable Predicates (Keep Indexed Columns Naked)
| Non-Sargable (Forces Scan) | Sargable (Uses B-Tree Index) |
| --- | --- |
| `WHERE DATE(created_at) = '2026-11-24'` | `WHERE created_at >= '2026-11-24' AND created_at < '2026-11-25'` |
| `WHERE LOWER(email) = 'a@b.com'` | `WHERE LOWER(email) = 'a@b.com'` **with** `INDEX ON users (LOWER(email))` |
| `WHERE varchar_phone = 123456` (implicit cast) | `WHERE varchar_phone = '123456'` (matching type) |
| `WHERE name LIKE '%smith'` | `WHERE name LIKE 'smith%'` (or `pg_trgm` GIN index) |
| `WHERE a = 1 OR b = 2` (cross-column `OR`) | `SELECT ... WHERE a = 1 UNION ALL SELECT ... WHERE b = 2 AND a IS DISTINCT FROM 1` |

### Eliminating N+1 Queries (SQL & ORM Layers)
- **Bad (1 + N round trips):** Fetching 500 users, then firing `SELECT * FROM orders WHERE user_id = ?` inside a loop (or via a correlated subquery in `SELECT`).
- **SQL Fix:** Single `LEFT JOIN` + `GROUP BY`, or batched `WHERE user_id = ANY($1::bigint[])`.
- **ORM Fix:** Use eager loading—`selectinload(User.orders)` in SQLAlchemy (2 queries total: parents + `WHERE user_id IN (...)`) or `Preload` in GORM—rather than lazy loading in loops.

### Why `SELECT *` Hurts Production
1. Blocks **Index-Only Scans** because non-indexed columns force heap fetches.
2. Transfers wide `TEXT`/`JSONB` blobs over the network and bloats sort/hash memory buffers.
3. Makes application code fragile to column additions, drops, or accidental sensitive-field leaks.

## 4. Gotchas & Common Mistakes
- **Using `joinedload` on Large 1:N Collections:** Joining 1,000 parents with 50 children each returns 50,000 duplicated parent rows over the wire. Prefer `selectinload` (two clean queries) for one-to-many collections.
- **Adding Indexes Blindly Without Measuring Writes:** Always verify with `EXPLAIN (ANALYZE, BUFFERS)` before and after, and check write latency on high-insert tables.

## 5. 30-Second Interview Answer
> "Beyond adding indexes, I make sure predicates are sargable—keeping indexed columns free of functions, implicit casts, and leading wildcards. At the application layer, I eliminate N+1 queries by replacing lazy-loaded loops with batched `IN` queries or ORM eager loading like `selectinload`, and I avoid `SELECT *` so covering indexes can serve Index-Only Scans."

## 6. Related Notes
- [[01-BTree-and-Composite-Indexes]]
- [[02-Execution-Plans-and-Scan-Types]]
- [[07-Pagination-Upsert-and-Batch-DML]]
