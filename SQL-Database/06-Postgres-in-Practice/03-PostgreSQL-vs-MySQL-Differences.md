---
tags:
  - topic/postgresql-vs-mysql
  - db/postgresql
  - db/mysql
---

# PostgreSQL vs MySQL (InnoDB): Key Differences

A concise side-by-side reference for interviews where PostgreSQL is your primary database and MySQL appears as a comparison point.

## 1. Storage, Indexing & MVCC Internals
| Area | PostgreSQL | MySQL (InnoDB) |
| --- | --- | --- |
| **Table Storage Layout** | **Heap** (unordered 8 KB pages); all indexes are secondary and point to physical `(page, offset)` TIDs. | **Clustered on Primary Key**; table rows live inside the PK B+ Tree leaves. Secondary indexes store the PK value (2 tree lookups unless covered). |
| **MVCC Mechanism** | Appends new row tuple (`xmin`/`xmax`) in heap; old dead tuples cleaned asynchronously by `VACUUM`. | Updates row in place and writes prior versions to **Undo Logs**. |
| **Foreign Key Indexes** | **Not auto-created** — must index FK columns manually. | **Automatically created** on FK columns. |
| **Covering & Partial Indexes** | Native `INCLUDE (...)` clause and partial indexes (`WHERE status = 'queued'`). | No `INCLUDE` (append columns to key) and no partial indexes. |

## 2. Transactions, Isolation & Locking
| Area | PostgreSQL | MySQL (InnoDB) |
| --- | --- | --- |
| **Default Isolation Level** | `READ COMMITTED` (`READ UNCOMMITTED` maps to `READ COMMITTED`). | `REPEATABLE READ`. |
| **Phantom Read Prevention** | Snapshot isolation at `REPEATABLE READ` + SSI at `SERIALIZABLE`. | **Gap Locks & Next-Key Locks** at `REPEATABLE READ` (can cause extra blocking/deadlocks). |
| **Write Conflict at `REPEATABLE READ`** | Aborts second writer on commit with `40001` serialization error (requires retry). | Waits for first writer's lock, then overwrites row. |
| **DDL Transactions** | Transactional DDL (`CREATE`/`ALTER`/`DROP`/`TRUNCATE` can roll back inside `BEGIN ... ROLLBACK`). | Implicitly commits current transaction; DDL cannot be rolled back. |

## 3. SQL Syntax & Dialect Quick Reference
| Feature | PostgreSQL | MySQL |
| --- | --- | --- |
| **Auto-Increment PK** | `BIGINT GENERATED ALWAYS AS IDENTITY` (or `BIGSERIAL`) | `BIGINT AUTO_INCREMENT` |
| **Case-Insensitive Search** | `ILIKE` (default `LIKE` is case-sensitive) | `LIKE` (default collation is case-insensitive) |
| **Latest Row Per Group** | `DISTINCT ON (group_col)` or `ROW_NUMBER()` | `ROW_NUMBER()` (no `DISTINCT ON`) |
| **Upsert Syntax** | `INSERT ... ON CONFLICT (k) DO UPDATE SET v = EXCLUDED.v` | `INSERT ... ON DUPLICATE KEY UPDATE v = VALUES(v)` |
| **Joined `UPDATE`** | `UPDATE a SET x = b.x FROM b WHERE a.id = b.id` | `UPDATE a JOIN b ON a.id = b.id SET a.x = b.x` |
| **Joined `DELETE`** | `DELETE FROM a USING b WHERE a.id = b.id` (or `WHERE id IN (CTE)`) | `DELETE a FROM a JOIN b ON a.id = b.id` |
| **Full Outer Join** | Native `FULL OUTER JOIN` | Emulate via `LEFT JOIN UNION ALL RIGHT JOIN ... WHERE a.id IS NULL` |
| **Materialized Views** | Native (`REFRESH MATERIALIZED VIEW CONCURRENTLY`) | No native support (use summary table + cron/trigger) |
| **Series Generation** | `generate_series(start, stop, step)` | `WITH RECURSIVE` |
| **Conditional Count** | `COUNT(*) FILTER (WHERE cond)` | `SUM(CASE WHEN cond THEN 1 ELSE 0 END)` |
| **Integer Division** | `5 / 2 = 2` (truncates; multiply by `1.0` for decimal) | `5 / 2 = 2.5000` (use `DIV` for integer division) |
| **Schema Hierarchy** | Cluster → Databases → Schemas → Tables | Server → Databases (synonym for Schemas) → Tables |
