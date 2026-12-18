---
tags:
  - topic/cte
  - topic/dml
  - db/postgresql
---
---

tags:

- topic/cte
- topic/dml
- db/postgresql
- interview/sql aliases:
- CTE
- Recursive CTE
- Upsert

---

# CTEs, Subqueries & Advanced DML

## 1. One-Line Definition

Common Table Expressions (`WITH`) define temporary named result sets for a single SQL statement, while `EXISTS`, upserts, and joined DML perform set-based filtering and mutations cleanly.

## 2. Why It Matters

Chained CTEs make multi-step queries readable top-to-bottom, and knowing when PostgreSQL inlines vs materializes a CTE avoids hidden performance cliffs.

> [!tip] Interview priority (1.5 YOE)
> 
> - **Know cold:** `NOT IN` vs `NOT EXISTS`, upsert, top-N-per-group, recursive CTE (org chart).
> - **One-liner is enough:** inlined vs materialized, `UPDATE ... FROM`.
> - **Skip for now:** MySQL differences, `EXPLAIN` internals, `CYCLE` clause.

---

## 3. How It Works

### CTE vs Derived Table vs Temp Table

|Construct|Lifetime|Stored?|Indexable?|Best Use|
|---|---|---|---|---|
|**Derived table** (`FROM (...)`)|One clause|No|No|Small one-off subquery|
|**CTE** (`WITH x AS (...)`)|One statement|Only if materialized|No|Readability, window filtering, recursion|
|**Temp table**|Session / Tx|Yes|Yes|Large intermediate data reused across queries|

### Inlined vs Materialized (PostgreSQL 12+)

- **Referenced once** → **inlined**: pasted into the outer query, so filters push down and indexes work.
- **Referenced many times** → **materialized**: computed once and cached, but has **no indexes** and outer filters can't push into it.
- Override with `AS MATERIALIZED` / `AS NOT MATERIALIZED`.
- Memory hook: **once → inlined, many → materialized.**
- Example: a CTE `recent` filtering orders by date, used once with an outer filter `customer_id = 42`, gets merged into one query, so an index on `customer_id` is usable.

> [!info] Two separate axes Recursive vs non-recursive = _what the CTE does_. Inlined vs materialized = _how the optimizer runs it_. (Recursive CTEs are always materialized.)

---

## 4. `NOT IN` vs `NOT EXISTS`

`id NOT IN (1, 2, NULL)` becomes `id <> 1 AND id <> 2 AND id <> NULL`. The last part is **unknown** (SQL is true / false / unknown), and `WHERE` keeps only _true_ rows, so you get **zero rows**.

- **Bad:** `WHERE id NOT IN (SELECT user_id FROM blocked_users)` returns nothing if `blocked_users.user_id` has even one NULL.
- **Good:** `WHERE NOT EXISTS (SELECT 1 FROM blocked_users b WHERE b.user_id = u.id)`. NULL rows never match, and it short-circuits on the first match.

> [!warning] Say "unknown", not "false" `x <> NULL` is unknown. Same effect in `WHERE`, but it is the word interviewers listen for.

---

## 5. Upsert & Joined UPDATE

- **Upsert:** `INSERT ... ON CONFLICT (user_id, setting_key) DO UPDATE SET setting_val = EXCLUDED.setting_val`.
- `EXCLUDED` = the row you tried to insert.
- Use `DO NOTHING` instead to silently skip duplicates.

> [!warning] Needs a uniqueness rule No `UNIQUE` / `PRIMARY KEY` on exactly the `ON CONFLICT` columns → Postgres **errors**. No unique rule = nothing to conflict with.

- **Joined UPDATE (Postgres):** `UPDATE orders o SET status = 'VIP' FROM vip_customers v WHERE o.customer_id = v.customer_id`. Postgres uses `FROM`, MySQL puts `JOIN` before `SET`.

---

## 6. Recursive CTEs

Two parts joined by `UNION ALL`:

1. **Anchor:** starting rows (runs once).
2. **Recursive step:** uses the _previous round's_ rows to find the next level. Stops when it returns nothing.

> [!info] Analogy Anchor = "start with the CEO". Recursive step = "find everyone who reports to whoever I found last round". Repeat until nobody is left.

### Org chart: all subordinates of a manager

- **Table:** `employees(id, name, manager_id)`, `manager_id` is NULL for the CEO.
- **Anchor:** select the starting manager, with `1 AS level`.
- **Recursive step:** join `employees e` to the CTE `s` on `e.manager_id = s.id`, selecting `s.level + 1`.
- **Final:** select from the CTE, ordered by `level`.

### Chain of command (bottom-up)

Same idea with the join flipped: anchor is the employee, and the step joins on `e.id = c.manager_id` to find "my manager".

### Avoiding infinite loops

If data has a cycle (A reports to B, B reports to A), recursion never ends. Simplest guard: carry a `depth` column (start at 1, add 1 each round) and add `WHERE depth < 20` in the recursive step.

> [!tip] Checklist
> 
> - Anchor and step must return the **same columns and types**.
> - Always have a **termination condition**.
> - Prefer `UNION ALL` (faster than `UNION`).

---

## 7. Practice Problems

Table: `employees(id, name, dept_id, salary)`.

### Top 3 earners per department

Build a CTE `ranked` selecting name, dept, salary and `DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk`. Then outside: `WHERE rnk <= 3`.

> [!note] Why a CTE? You can't filter on a window function in the same `WHERE`, so compute it in a CTE first. `ROW_NUMBER` = always unique, `RANK` = ties share a rank and leave gaps, `DENSE_RANK` = ties share a rank, no gaps.

### Second highest salary

Same pattern: CTE with `DENSE_RANK() OVER (ORDER BY salary DESC)`, then `SELECT DISTINCT salary WHERE rnk = 2`.

### Remove duplicates (keep lowest id per email)

CTE with `ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn`, then `DELETE FROM users WHERE id IN (SELECT id FROM dupes WHERE rn > 1)`.

---

## 8. Gotchas

- **Upsert without a unique constraint:** errors out.
- **`NOT IN` with NULLs:** zero rows. Use `NOT EXISTS`.
- **Materialized CTE has no indexes:** if you need an index on an intermediate result, use a `TEMP TABLE`.
- **Recursive CTE with no termination:** infinite loop.
- **Window function in `WHERE`:** not allowed, wrap it in a CTE.

---

## 9. Interview Q&A (click to reveal)

> [!question]- What is a CTE and why use it? A named temporary result set for one statement. Makes multi-step queries readable instead of nested subqueries, and is required for recursion.

> [!question]- CTE vs subquery vs temp table? CTE and subquery live for one statement. A temp table is stored, indexable, and lasts the session. Use it for large, reused intermediate results.

> [!question]- Are CTEs always computed once? Not since PG 12. Single-use CTEs are inlined so filters push down. Multi-use ones are materialized once.

> [!question]- Why does `NOT IN` return nothing when there's a NULL? `id <> NULL` is _unknown_, and `WHERE` keeps only _true_ rows. Use `NOT EXISTS`.

> [!question]- How do you insert-or-update in one statement? `INSERT ... ON CONFLICT (cols) DO UPDATE SET col = EXCLUDED.col`, with a unique constraint on `cols`.

> [!question]- How does a recursive CTE work, and how do you stop infinite recursion? Anchor gives starting rows, the recursive step joins back to find the next level until nothing new returns. Stop loops with a termination condition or a depth limit.

---

## 10. Self-Test (revise later)

1. CTE referenced three times: inlined or materialized, and what's the downside?
2. Why does `ON CONFLICT` fail without a unique constraint?
3. Write "all subordinates of employee 1 with level" from memory.
4. Write top-N-per-group from memory.

## 11. 30-Second Interview Answer

> "Since PostgreSQL 12, single-use CTEs are inlined so outer filters push down into indexes, while multi-use CTEs are materialized once. For existence checks I default to `NOT EXISTS` because it's NULL-safe, unlike `NOT IN`. For hierarchies I use a recursive CTE with an anchor and a recursive step, plus a termination condition."

## 12. Related Notes

- [[01-Core-SQL-and-Execution-Order]]
- [[07-Pagination-Upsert-and-Batch-DML]]
- [[08-Gaps-Islands-and-Recursive-CTEs]]