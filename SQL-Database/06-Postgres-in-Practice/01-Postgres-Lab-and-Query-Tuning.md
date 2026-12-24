---
tags:
  - topic/postgresql-internals
  - topic/query-tuning
  - db/postgresql
---

# PostgreSQL Lab Notes: Pages, Buffers & Query Tuning

## 1. Core Storage Vocabulary
| Term | Meaning |
| --- | --- |
| **Page** | One **8 KB** block of a table or index. PostgreSQL always reads/writes whole 8 KB pages, never single rows. |
| **Heap** | The table's physical storage—an unordered collection of 8 KB pages (`base/<db_oid>/<relfilenode>`). |
| **Buffer** | One 8 KB page cached in RAM (`shared_buffers`). `Buffers: shared hit=N` = memory hits; `shared read=N` = disk reads. |
| **Node** | One operator step in a query plan tree (Scan, Sort, Hash Join, Gather). |
| **Loops** | Number of times a node executed (parallel workers, or once per outer row in a Nested Loop). |
| **Cost** | Arbitrary planner units (default: sequential page = `1.0`, random page = `4.0`, row processed = `0.01`). Not milliseconds. |

**The Core Optimization Rule:** Fewer 8 KB pages touched = faster query.
- *Lab benchmark (1M-row `orders`, ~7,616 pages, ~131 rows/page):*
  - No index (`Seq Scan`): **7,616 pages touched**, `20.1 ms`
  - With B-Tree index (`Index Scan`): **18 pages touched**, `0.078 ms` (~250x faster)

## 2. 5-Question Plan Diagnostic Checklist
When inspecting `EXPLAIN (ANALYZE, BUFFERS)`:
1. **What is the scan type?** (`Seq Scan` vs `Index Scan` vs `Bitmap Heap Scan` vs `Index-Only Scan`)
2. **Is the predicate an `Index Cond` or a `Filter`?** (`Index Cond` seeks the B-Tree; `Filter` checks rows post-fetch—watch `Rows Removed by Filter`).
3. **How many `Buffers` were touched?** Lower `shared hit + shared read` means less I/O.
4. **Do estimated `rows` match actual `rows`?** A 10x+ gap means stale stats (`ANALYZE`) or correlated columns (`CREATE STATISTICS`).
5. **What is `actual time × loops`?** Check execution time last, because steps 1–4 explain *why*.

## 3. Statistics, Correlation & Skew
```text
Bad stats -> wrong row estimate -> wrong cost -> wrong join/scan choice -> slow query
```
- `ANALYZE table_name` samples rows ahead of time (never during query execution) to record distinct counts and most common values. Stats affect **plan selection**, never query correctness.
- **Correlated Columns (`city = 'Mumbai' AND state = 'Maharashtra'`):** PostgreSQL assumes column independence by default, underestimating combined selectivity. Fix with:
  ```sql
  CREATE STATISTICS stats_city_state (dependencies) ON city, state FROM addresses;
  ANALYZE addresses;
  ```
- **Skewed Columns:** Increase histogram resolution via `ALTER TABLE t ALTER COLUMN c SET STATISTICS 500;`.
- **PostgreSQL 18 Skip Scan Nuance:** Historically, `(a, b)` could not efficiently serve `WHERE b = 5` alone; PostgreSQL 18 introduced B-Tree skip scans when `a` has low cardinality.

## 4. Production Hygiene & Lab Experiments
- **Bloat & `VACUUM`:** Because MVCC leaves dead row versions (`xmax`) in heap pages, `autovacuum` marks dead space reusable and updates the **Visibility Map** (which enables `Heap Fetches: 0` on Index-Only Scans).
- **Hands-On Lab Checklist:**
  - Compare `WHERE id = 42` (`Index Scan`) vs low-selectivity `WHERE status = 'paid'` matching 25% of rows (`Bitmap Heap Scan` or `Seq Scan`).
  - Omit `ANALYZE` on skewed data to observe wrong Nested Loop selection, then fix with `ANALYZE`.
  - Test composite index `(user_id, status, created_at)` with and without equality on `status`.

## 5. Related Notes
- [[01-BTree-and-Composite-Indexes]]
- [[02-Execution-Plans-and-Scan-Types]]
- [[03-PostgreSQL-vs-MySQL-Differences]]
