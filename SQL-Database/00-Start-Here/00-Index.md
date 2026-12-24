---
tags:
  - type/index
  - role/backend-1-5yoe
  - db/postgresql
---

# SQL & Database Engineering Vault (PostgreSQL-First · 1.5 YOE Backend)

Welcome to your restructured, standalone SQL and database vault. Everything is written with **PostgreSQL** as the primary dialect, with concise **MySQL differences** called out where syntax or engine internals diverge.

---

## 00 · Start Here
- [[01-Study-Plan]] — 2-week structured prep schedule organized by priority tier
- [[02-Last-Day-Cheat-Sheet]] — High-yield rules, execution order, locking, and indexing checklist

## 01 · SQL Core (Concepts & Mental Models)
- [[01-Core-SQL-and-Execution-Order]] — Logical execution order, three-valued NULL logic, `COALESCE`/`NULLIF`, conditional aggregation
- [[02-Joins-and-Set-Operations]] — Join types, `ON` vs `WHERE` traps, anti-joins, self-joins, join fan-out, `UNION`/`INTERSECT`/`EXCEPT`
- [[03-Window-Functions]] — `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`/`LEAD`, running totals, `ROWS` vs `RANGE` frames
- [[04-CTEs-Subqueries-and-DML]] — CTE inlining vs materialization, derived tables, temp tables, upserts, `UPDATE`/`DELETE` with joins

## 02 · Query Bank (Pattern-Grouped & Tiered)
- [[00-Practice-Dataset]] — Runnable PostgreSQL schemas and sample seed data for testing every query live
- [[01-Filtering-Grouping-and-NULL-Traps]] — Execution order bugs, `HAVING`, `NULLIF`, `COALESCE`, `NOT IN` vs `NOT EXISTS`
- [[02-Joins-Anti-Joins-and-Self-Joins]] — Left-join filter placement, anti-joins, manager/pair self-joins, fan-out control
- [[03-Top-N-and-Ranking]] — Top-N per group, Nth highest salary (with and without window functions), quartiles, percentiles
- [[04-Dedup-and-Latest-Row-Per-Group]] — Latest row per entity (`ROW_NUMBER`, `DISTINCT ON`), safe deduplication deletes
- [[05-Running-Totals-LAG-LEAD-and-Analytics]] — Running balances, moving averages, MoM growth, cohort retention
- [[06-Date-Ranges-Strings-and-Pivots]] — Sargable half-open date ranges, `DATE_TRUNC`, string splitting, conditional pivots
- [[07-Pagination-Upsert-and-Batch-DML]] — Keyset vs offset pagination, `ON CONFLICT` upserts, `UPDATE ... FROM`, batched deletes
- [[08-Gaps-Islands-and-Recursive-CTEs]] — Consecutive login streaks, missing ranges, sessionization, hierarchies, calendars

## 03 · Indexing & Performance
- [[01-BTree-and-Composite-Indexes]] — B+ Tree mechanics, leftmost prefix, equality → range → sort rule, covering, partial & expression indexes
- [[02-Execution-Plans-and-Scan-Types]] — `EXPLAIN (ANALYZE, BUFFERS)`, reading nodes/loops, Seq/Index/Bitmap/Index-Only scans, join algorithms
- [[03-Query-Rewrites-and-N-Plus-1]] — Sargability, `SELECT *` costs, `OR` vs `UNION ALL`, SQL & ORM N+1 fixes, slow-query runbook

## 04 · Transactions & Concurrency
- [[01-ACID-and-WAL-Internals]] — Atomicity, Consistency, Isolation, Durability, `fsync`, buffer pool dirty pages, crash recovery
- [[02-Isolation-Levels-and-MVCC]] — Read Committed, Repeatable Read, Serializable, `xmin`/`xmax` snapshots, read anomalies, write skew
- [[03-Locking-Strategies-and-Deadlocks]] — Atomic SQL, `FOR UPDATE`, `SKIP LOCKED`, optimistic versioning, advisory locks, deadlock prevention

## 05 · Database Design
- [[01-Normalization-and-ER-Modeling]] — 1NF–BCNF, functional dependencies, 1:1/1:N/M:N junction tables, deliberate denormalization, OLTP vs OLAP
- [[02-Keys-Constraints-and-Data-Types]] — PK/FK/UNIQUE/CHECK, `ON DELETE` actions, `NUMERIC` vs `FLOAT`, `TIMESTAMPTZ`, UUID vs `BIGINT`
- [[03-Views-Procedures-Triggers-and-Migrations]] — Views vs materialized views, functions vs procedures, triggers, zero-downtime DDL migrations, soft deletes
- [[04-Schema-Design-Scenarios]] — 6-step design framework + complete sketches (E-commerce, Library, Ride-hailing, Social, Ledger, URL Shortener)

## 06 · PostgreSQL in Practice
- [[01-Postgres-Lab-and-Query-Tuning]] — Real 8 KB page/buffer math, `EXPLAIN (ANALYZE, BUFFERS)` walkthroughs, statistics & `CREATE STATISTICS`
- [[02-Postgres-Locking-and-Repayments-Case-Study]] — `FOR UPDATE` vs `pg_advisory_xact_lock`, cooperative locking, production repayment race-condition design
- [[03-PostgreSQL-vs-MySQL-Differences]] — Side-by-side comparison of MVCC, storage layout, isolation defaults, locking, indexes, and SQL syntax

## 07 · Concepts & Backend Awareness
- [[01-Scaling-Replication-and-Sharding]] — Vertical vs horizontal scaling, async/sync replication & lag, partitioning vs sharding, CAP theorem
- [[02-Connection-Pooling-and-Redis-Caching]] — PgBouncer/pool sizing, cache-aside invalidation, stampede prevention, flash-sale & counter patterns
- [[03-SQL-vs-NoSQL-and-Storage-Engines]] — Relational vs NoSQL trade-offs, B-Tree vs LSM-Tree awareness, backups, RPO & RTO

## 08 · Interview Prep
- [[01-Rapid-Fire-One-Liners]] — Crisp 15-second answers to classic junior/mid-level comparison questions
- [[02-My-Project-Stories]] — STAR/technical narratives built from real backend concurrency and optimization work
- [[03-Security-and-Production-Hygiene]] — Parameterized queries against SQL injection, least-privilege roles, idempotency, retries (`40P01`/`40001`)
