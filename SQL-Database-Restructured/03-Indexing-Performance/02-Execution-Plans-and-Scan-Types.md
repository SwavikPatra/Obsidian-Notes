---
tags:
  - topic/execution-plans
  - db/postgresql
---

# Execution Plans & Scan Types

## 1. One-Line Definition
`EXPLAIN (ANALYZE, BUFFERS)` executes a query and reveals the planner's operator tree, row-count estimates vs actuals, loop counts, and 8 KB memory/disk page touches (`Buffers`).

## 2. Why It Matters
When an endpoint times out, guessing at indexes wastes hours. Reading the execution plan pinpoints the exact node where estimated rows diverge from reality or where millions of rows are discarded by a filter.

## 3. How It Works

### How to Read a Plan Tree
1. Read **bottom-up, innermost child first** (`->` arrows feed rows upward).
2. Compare **Estimate** `(cost=startup..total rows=E width=W)` against **Reality** `(actual time=first..last rows=A loops=L)`.
3. Multiply `actual time` and `rows` by `loops`—a `0.05 ms` inner index scan with `loops=20000` actually costs `1,000 ms`.
4. Wrap `UPDATE`/`DELETE` plans in `BEGIN; EXPLAIN ANALYZE ...; ROLLBACK;` so changes aren't committed.

### The 4 Core Scan Types
| Scan Type | Mechanism | Heap Access? | Best Used When |
| --- | --- | --- | --- |
| **Seq Scan** | Reads every 8 KB heap page sequentially | Full table read | Small tables, or queries fetching >15–20% of rows |
| **Index Scan** | Traverses B-Tree and fetches matching heap TIDs one by one | Yes (random I/O) | Highly selective lookups (1 to a few dozen rows) |
| **Bitmap Index + Heap Scan** | Collects all matching TIDs into a bitmap, sorts by page number, reads each heap page once | Yes (batched/sorted) | Moderate selectivity (hundreds to thousands of rows) |
| **Index-Only Scan** | Reads all requested columns directly from B-Tree leaf pages | No (if visibility map is clean) | Covering indexes where `Heap Fetches: 0` |

### Join Algorithms
- **Nested Loop:** Iterates outer rows and probes inner table (best when outer input is small and inner join key is indexed).
- **Hash Join:** Builds an in-memory hash table on the smaller input and probes with the larger input (best for large, unsorted equality joins).
- **Merge Join:** Walks two pre-sorted inputs simultaneously (best when both sides already come sorted from indexes or `ORDER BY`).

## 4. Gotchas & Common Mistakes
- **`Rows Removed by Filter` on a `Seq Scan`:** Seeing `Rows Removed by Filter: 9999960` with `rows=40` means 99.9996% of disk I/O was wasted—add an index on the filter predicate.
- **10x+ Estimate vs Actual Row Mismatch:** If `rows=10` (estimated) vs `rows=2,000,000` (actual), the planner picked a Nested Loop for 10 rows that explodes at 2M rows. Run `ANALYZE table_name;` (or `CREATE STATISTICS` for correlated columns like `city` + `state`).
- **`EXPLAIN ANALYZE` vs `ANALYZE table`:** `EXPLAIN ANALYZE` runs and profiles a query; standalone `ANALYZE table` updates table statistics for the planner.

## 5. 30-Second Interview Answer
> "To diagnose a slow query, I run `EXPLAIN (ANALYZE, BUFFERS)` and read bottom-up, multiplying `actual time` by `loops`. I look for sequential scans with high `Rows Removed by Filter`, disk-spilling sorts, and large gaps between estimated and actual row counts caused by stale statistics—which I fix with `ANALYZE`, query rewrites, or targeted composite indexes."

## 6. Related Notes
- [[01-BTree-and-Composite-Indexes]]
- [[03-Query-Rewrites-and-N-Plus-1]]
- [[01-Postgres-Lab-and-Query-Tuning]]
