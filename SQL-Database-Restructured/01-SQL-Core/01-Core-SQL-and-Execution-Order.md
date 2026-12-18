---
tags:
  - topic/sql-core
  - db/postgresql
---

# Core SQL & Logical Execution Order

## 1. One-Line Definition
SQL is a declarative language whose clauses execute in a strict logical pipeline (`FROM` down to `LIMIT`), independent of the order in which you write `SELECT` first.

## 2. Why It Matters
Almost every "column/alias does not exist" syntax error, unexpected `NULL` disappearance, and window-function filter failure comes down to logical execution order and three-valued logic.

## 3. How It Works

### Logical Execution Pipeline
```text
1. FROM / JOIN    ──> Build working row set (evaluate ON predicates)
2. WHERE          ──> Filter individual rows (aliases & aggregates do not exist yet)
3. GROUP BY       ──> Collapse rows into groups
4. HAVING         ──> Filter groups using aggregate functions
5. SELECT         ──> Compute expressions, aliases, and window functions
6. DISTINCT       ──> Deduplicate output rows
7. ORDER BY       ──> Sort final rows (SELECT aliases are visible here)
8. LIMIT / OFFSET ──> Slice final result set
```

### Three-Valued Logic & NULL Handling
SQL predicates evaluate to `TRUE`, `FALSE`, or `UNKNOWN`. A `WHERE` or `HAVING` clause only keeps rows where the condition evaluates to `TRUE`.
- `NULL = NULL` and `x <> NULL` evaluate to `UNKNOWN`. Always use `IS NULL` or `IS NOT NULL` (or `IS DISTINCT FROM` for null-safe inequality).
- `COALESCE(a, b, ...)` returns the first non-NULL argument.
- `NULLIF(a, b)` returns `NULL` when `a = b`, preventing division-by-zero (`completed * 1.0 / NULLIF(total, 0)`).
- Aggregates (`SUM`, `AVG`, `MIN`, `MAX`, `COUNT(col)`) ignore `NULL`s; `COUNT(*)` counts all rows including `NULL`s.

### Conditional Aggregation
Compute multiple filtered metrics in a single table scan:
```sql
SELECT customer_id,
       COUNT(*) AS total_orders,
       COUNT(*) FILTER (WHERE status = 'PENDING') AS pending_orders,
       SUM(CASE WHEN status = 'SHIPPED' THEN amount ELSE 0 END) AS shipped_revenue
FROM orders
GROUP BY customer_id;
```

> [!note] MySQL Differences
> - MySQL does not support `COUNT(*) FILTER (WHERE ...)`; use `SUM(CASE WHEN ... THEN 1 ELSE 0 END)`.
> - MySQL allows referencing `SELECT` column aliases in `GROUP BY` and `HAVING`; PostgreSQL strictly forbids aliases in `WHERE`, `GROUP BY`, and `HAVING`.

## 4. Gotchas & Common Mistakes
- **`NOT IN` with `NULL`:** `WHERE status NOT IN ('ACTIVE', NULL)` expands to `status <> 'ACTIVE' AND status <> NULL`, which evaluates to `UNKNOWN` for every row and returns **0 rows**. Use `NOT EXISTS` or filter `WHERE col IS NOT NULL`.
- **Integer division in PostgreSQL:** `5 / 2` evaluates to `2` in PostgreSQL (whereas MySQL returns `2.5000`). Multiply by `1.0` or cast `::numeric` before dividing.
- **`BETWEEN` on timestamps:** `BETWEEN '2026-01-01' AND '2026-01-31'` means `<= '2026-01-31 00:00:00'`, dropping orders placed later on Jan 31. Always use half-open intervals: `>= '2026-01-01' AND < '2026-02-01'`.

## 5. 30-Second Interview Answer
> "SQL evaluates `FROM` and `WHERE` before `GROUP BY`, `HAVING`, and `SELECT`, which is why you cannot reference a `SELECT` alias or a window function inside `WHERE`. Also, SQL uses three-valued logic where any comparison with `NULL` yields `UNKNOWN`, so `NOT IN` breaks silently if a `NULL` is present—making `NOT EXISTS` the safe default."

## 6. Related Notes
- [[02-Joins-and-Set-Operations]]
- [[03-Window-Functions]]
- [[01-Filtering-Grouping-and-NULL-Traps]]
