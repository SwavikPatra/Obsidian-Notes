---
tags:
  - type/study-plan
  - role/backend-1-5yoe
---

# 2-Week SQL & Database Prep Plan (1.5 YOE Backend)

## Priority Tiers Across the Vault

Every query problem in `02-Query-Bank/` is tagged by interview priority so you spend live-coding prep time where it counts:

| Tier | Tag | Meaning | Target |
| --- | --- | --- | --- |
| **Tier 1: Must Write Live** | `#tier/1` | Core 1.5 YOE live-coding questions. Write these cold without hints. | ~32 queries |
| **Tier 2: Should Know** | `#tier/2` | Common follow-ups and slightly deeper business logic. | ~22 queries |
| **Tier 3: Bonus / Parked** | `#tier/3` | Senior-level or edge-case patterns. Collapsed at the bottom of query notes. | ~19 queries |

---

## 14-Day Execution Schedule

| Days | Focus Area | Concrete Output |
| --- | --- | --- |
| **1–2** | `01-SQL-Core` + `08-Interview-Prep/01-Rapid-Fire-One-Liners` | Spin up [[00-Practice-Dataset]]; write all `#tier/1` queries in [[01-Filtering-Grouping-and-NULL-Traps]] and [[02-Joins-Anti-Joins-and-Self-Joins]]; recite one-liners aloud. |
| **3–5** | Window Functions & CTEs (`01-SQL-Core` + `02-Query-Bank`) | Write all `#tier/1` and `#tier/2` queries in [[03-Top-N-and-Ranking]], [[04-Dedup-and-Latest-Row-Per-Group]], and [[05-Running-Totals-LAG-LEAD-and-Analytics]]. |
| **6–7** | Backend Patterns (`02-Query-Bank`) | Complete [[06-Date-Ranges-Strings-and-Pivots]] and [[07-Pagination-Upsert-and-Batch-DML]] (keyset pagination, upserts, `UPDATE ... FROM`). |
| **8–9** | Database Design (`05-Database-Design`) | Decompose a denormalized table to 3NF; sketch 3 scenarios from [[04-Schema-Design-Scenarios]] in 10 minutes each with indexes and constraints. |
| **10–11** | Indexing & Plans (`03-Indexing-Performance` + `06-Postgres-in-Practice`) | Load 1M rows in Postgres; compare `EXPLAIN (ANALYZE, BUFFERS)` before and after single, composite, and covering indexes. |
| **12–13** | Transactions & Concurrency (`04-Transactions-Concurrency` + `06-Postgres-in-Practice`) | Reproduce a lost update, deadlock (`40P01`), and `FOR UPDATE` vs `pg_advisory_xact_lock` in two `psql` sessions. |
| **14** | Awareness, Stories & Mock (`07-Concepts-Awareness` + `08-Interview-Prep`) | Practice your 30-second pitch from [[02-My-Project-Stories]]; do a timed 45-minute mock (2 live queries + 1 schema + 2 concurrency/index questions). |
