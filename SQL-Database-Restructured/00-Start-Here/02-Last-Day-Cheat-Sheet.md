---
tags:
  - type/cheat-sheet
  - role/backend-1-5yoe
---

# Last-Day Revision Cheat Sheet

1. **Logical Execution Order:** `FROM / JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` (including window functions) → `DISTINCT` → `ORDER BY` → `LIMIT / OFFSET`.
2. **NULL Traps:** `NULL = NULL` and `x <> NULL` evaluate to `UNKNOWN`. `NOT IN` with a single `NULL` in the list returns **zero rows**—always prefer `NOT EXISTS`.
3. **LEFT JOIN Filter Placement:** Conditions on the right table belong in `ON` to preserve unmatched left rows; putting them in `WHERE` turns it into an `INNER JOIN`.
4. **Top-N Per Group:** Compute `ROW_NUMBER()` (strict N rows) or `DENSE_RANK()` (include ties) inside a CTE, then filter `rn <= N` in the outer `WHERE`.
5. **Window Frames:** Default frame with `ORDER BY` is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (groups peers together and breaks `LAST_VALUE`). Always specify `ROWS BETWEEN ...` for physical row offsets.
6. **Composite Index Rule:** Order columns as **Equality (`=`) → Range (`>`, `<`, `BETWEEN`) → Sort (`ORDER BY`)**, and add non-searched selected columns in `INCLUDE (...)` for an Index-Only Scan.
7. **Sargability:** Keep indexed columns bare on the left (`created_at >= '2026-01-01' AND created_at < '2026-02-01'`). Never wrap indexed columns in functions (`DATE(created_at)`), implicit casts, or leading wildcards (`LIKE '%foo'`).
8. **Reading `EXPLAIN (ANALYZE, BUFFERS)`:** Read bottom-up; multiply `actual time` and `rows` by `loops`; watch for `Seq Scan` with huge `Rows Removed by Filter` and 10x+ gaps between estimated and actual rows (`ANALYZE`).
9. **Isolation & MVCC:** Readers never block writers and writers never block readers (`xmin`/`xmax` snapshots). PostgreSQL defaults to `READ COMMITTED` (stops dirty reads); MySQL InnoDB defaults to `REPEATABLE READ`.
10. **Concurrency Priority Ladder:**
    - Single-row math → **Atomic SQL** (`SET stock = stock - 1 WHERE stock > 0`)
    - Multi-step check-then-act on an existing row → **`SELECT ... FOR UPDATE`**
    - Derived balance / no target row → **`pg_advisory_xact_lock(hashtext(key))`**
    - Low-contention UI/profile edits → **Optimistic locking** (`WHERE version = ?`)
    - Always lock resources in a deterministic global order to prevent deadlocks (`40P01`), and retry `40P01`/`40001` idempotently.
11. **Schema & Production Hygiene:** Normalize to 3NF first; use `NUMERIC(p,s)` for money; `TIMESTAMPTZ` in UTC for timestamps; index foreign keys manually in PostgreSQL; use keyset pagination over deep `OFFSET`; eager-load in ORMs to prevent N+1.
