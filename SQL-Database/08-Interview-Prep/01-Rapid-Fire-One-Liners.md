---
tags:
  - topic/interview-prep
  - type/one-liners
---

# Rapid-Fire 15-Second One-Liners

Practice saying each comparison aloud in under 15 seconds, followed by a quick project example.

| Topic | Crisp 15-Second Answer |
| --- | --- |
| **`DELETE` vs `TRUNCATE` vs `DROP`** | `DELETE` is DML that removes matching rows with `WHERE`, logs per row, fires triggers, and can roll back. `TRUNCATE` is DDL that quickly wipes all rows and resets identities (rollback-safe in PostgreSQL, not in MySQL). `DROP` removes the table definition itself. |
| **`WHERE` vs `HAVING`** | `WHERE` filters individual rows *before* `GROUP BY` and cannot use aggregates; `HAVING` filters groups *after* aggregation. |
| **`COUNT(*)` vs `COUNT(col)` vs `COUNT(DISTINCT col)`** | `COUNT(*)` counts all rows including `NULL`s; `COUNT(col)` counts non-`NULL` values; `COUNT(DISTINCT col)` counts unique non-`NULL` values. |
| **`DISTINCT` vs `GROUP BY`** | Both deduplicate rows (and planners often execute them identically), but `GROUP BY` also lets you compute aggregate functions per group. |
| **`NULL` vs `''` vs `0`** | `NULL` means unknown/missing, `''` is a known empty string, and `0` is a known number; `NULL = ''` evaluates to `UNKNOWN`. |
| **`UNION` vs `UNION ALL`** | `UNION ALL` appends result sets directly and is faster; `UNION` runs an extra sort/hash step to remove duplicates. |
| **`IN` vs `EXISTS`** | Positive `IN` and `EXISTS` usually compile to the same semi-join, but `NOT IN` returns **zero rows** if any `NULL` is in the subquery—always use `NOT EXISTS`. |
| **`ROW_NUMBER` vs `RANK` vs `DENSE_RANK`** | `ROW_NUMBER` assigns unique sequential integers (`1,2,3,4`); `RANK` gives ties the same rank and skips numbers (`1,2,2,4`); `DENSE_RANK` gives ties the same rank with no gaps (`1,2,2,3`). |
| **View vs Materialized View** | A regular view is a saved query storing no data (always fresh, recomputed each read); a materialized view persists the result on disk (fast reads, needs `REFRESH` to stay current). |
| **Primary Key vs Unique Key** | A table has at most one Primary Key, which forbids `NULL`s and identifies rows; it can have many `UNIQUE` keys, which allow `NULL`s. |
| **Database vs Schema vs Table** | In PostgreSQL, a database contains schemas (namespaces), and schemas contain tables; in MySQL, `DATABASE` and `SCHEMA` are synonyms. |
| **`COALESCE` vs `IFNULL` / `ISNULL`** | `COALESCE` is standard ANSI SQL accepting $N$ arguments; `IFNULL` (MySQL) and `ISNULL` (SQL Server) are vendor-specific 2-argument functions. |
