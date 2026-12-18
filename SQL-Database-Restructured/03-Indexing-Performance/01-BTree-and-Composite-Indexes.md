---
tags:
  - topic/indexing
  - db/postgresql
---

# B-Tree & Composite Index Design

## 1. One-Line Definition
A B-Tree (B+ Tree in practice) is a self-balancing sorted tree structure whose linked leaf pages enable $O(\log N)$ point lookups, range scans, and pre-sorted `ORDER BY` reads at the cost of extra disk space and write amplification.

## 2. Why It Matters
Designing the right composite, covering, or partial index is the single highest-leverage skill for turning multi-second table scans into sub-millisecond lookups.

## 3. How It Works

### B-Tree Mechanics & Specialized Index Types
- **Balanced Splits & Merges:** When a leaf page fills up (e.g., from random UUID inserts), it splits in two and pushes a median key upward; all leaves stay at identical depth ($O(\log N)$ height). Linked leaf nodes let range scans walk sequentially without re-traversing the tree.
- **Specialized PostgreSQL Indexes:**
  - **B-Tree (default):** `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, prefix `LIKE 'abc%'`, `IS NULL`.
  - **GIN:** Containment (`@>`) on `JSONB`, arrays, full-text search, and `pg_trgm` substring `LIKE '%abc%'`.
  - **GiST:** Geospatial (`PostGIS`) and range overlaps (`tstzrange`).
  - **BRIN:** Tiny block-range summaries for massive, append-only time-series tables.

### Composite Index Design Rules
1. **Leftmost Prefix Rule:** An index on `(tenant_id, status, created_at)` serves queries filtering on `(tenant_id)`, `(tenant_id, status)`, or `(tenant_id, status, created_at)`. It **cannot** seek efficiently on `status` or `created_at` alone.
2. **Equality → Range → Sort Rule:**
   $$	ext{Column Order} = [	ext{Equality } (=)] \longrightarrow [	ext{Range } (>, <, 	ext{BETWEEN})] \longrightarrow [	ext{Sort } (	ext{ORDER BY})]$$
   A range condition stops index ordering for all subsequent columns.
3. **Covering Indexes (`INCLUDE`):**
   ```sql
   -- Query: SELECT status, amount FROM orders WHERE user_id = 10 ORDER BY order_date DESC;
   CREATE INDEX idx_orders_user_date
   ON orders (user_id, order_date DESC)
   INCLUDE (status, amount);
   ```
   `order_date DESC` eliminates the `Sort` node; `INCLUDE` stores `status` and `amount` in leaf pages so PostgreSQL can perform an **Index-Only Scan** without touching the heap.
4. **Partial & Expression Indexes:**
   ```sql
   -- Partial index: 1% size, ignores the 99% INFO rows
   CREATE INDEX idx_logs_fatal ON logs (created_at) WHERE level = 'FATAL';

   -- Expression index: matches LOWER(email) queries
   CREATE INDEX idx_users_lower_email ON users (LOWER(email));
   ```

> [!note] MySQL Differences
> - **Clustered vs Heap:** MySQL InnoDB **clusters** table rows inside the Primary Key B+ Tree; secondary indexes store the PK value (requiring a second PK tree lookup unless covered). PostgreSQL stores rows in an unordered **Heap**, and all indexes point to physical `(page, offset)` Tuple IDs (`TID`).
> - **No `INCLUDE` or Partial Indexes:** In MySQL, append covering payload columns as trailing key columns (`(user_id, order_date DESC, status, amount)`), and emulate partial indexes with composite indexes `(level, created_at)`.
> - **Auto FK Indexes:** MySQL InnoDB automatically indexes foreign key columns; **PostgreSQL does not**—always index FK columns manually to avoid full child scans on parent `DELETE`s.

## 4. Gotchas & Common Mistakes
- **Low-Selectivity Indexes:** Indexing a boolean (`is_active`) or 3-value status column usually loses to a `Seq Scan` because matching >15–20% of rows triggers thousands of random heap page jumps. Use a **partial index** on the rare value instead.
- **Index Bloat & Over-Indexing:** Every `INSERT`/`UPDATE`/`DELETE` updates every index on the table. Audit unused indexes via `pg_stat_user_indexes` (`idx_scan = 0`) and rebuild fragmented indexes online with `REINDEX INDEX CONCURRENTLY`.

## 5. 30-Second Interview Answer
> "I order composite index columns by equality predicates first, range predicates second, and `ORDER BY` columns last, because a range filter breaks sort order for any trailing columns. In PostgreSQL I also use `INCLUDE` to build covering indexes for Index-Only Scans, partial indexes for skewed statuses, and always manually index foreign keys so parent deletes don't scan child tables."

## 6. Related Notes
- [[02-Execution-Plans-and-Scan-Types]]
- [[03-Query-Rewrites-and-N-Plus-1]]
- [[01-Postgres-Lab-and-Query-Tuning]]
