---
tags:
  - topic/window-functions
  - db/postgresql
---
---

tags:

- topic/window-functions
- db/postgresql
- interview/sql aliases:
- Window Functions
- OVER clause created: 2026-12-12 status: revising

---

# Window Functions

> [!abstract] Sample table used in every example `employees(name, dept, hire_date, salary)`
> 
> |name|dept|hire_date|salary|
> |---|---|---|---|
> |Asha|Eng|2022-01-10|100|
> |Bala|Eng|2022-03-15|120|
> |Chitra|Eng|2023-02-01|80|
> |Dev|Sales|2021-06-01|50|
> |Esha|Sales|2022-09-20|70|
> |Farid|Sales|2023-04-05|60|

## 1. One-Line Definition

A window function computes an aggregate, ranking, or offset value across a partition of related rows ==without collapsing them== into a single output row like `GROUP BY`.

```sql
SELECT name, dept, salary,
       AVG(salary) OVER (PARTITION BY dept) AS dept_avg
FROM employees;
```

All 6 rows come back (Eng rows show 100, Sales rows show 60). `GROUP BY dept` would return only 2 rows.

> [!tip] Analogy `GROUP BY` is a shredder. A window function is a sticky note stuck on every row.

## 2. Why It Matters

Window functions replace slow, unreadable self-joins and correlated subqueries with a single sorted pass (`O(N log N)`), powering Top-N per group, running balances, deduplication, and retention analytics.

```sql
-- Before: correlated subquery, re-scans the table per row
SELECT * FROM employees e
WHERE salary = (SELECT MAX(salary) FROM employees WHERE dept = e.dept);

-- After: one pass (full CTE form in Section 4)
ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC)
```

## 3. How It Works

```sql
function_name(...) OVER (
    PARTITION BY group_col          -- which rows are "neighbors"
    ORDER BY sort_col               -- order inside the partition
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW   -- which neighbors this row sees
)
```

> [!info] What each part changes
> 
> - No `PARTITION BY`: whole table is one partition.
> - No `ORDER BY`: every row sees the whole partition.
> - With `ORDER BY`: the window ==grows==. Each row sees itself plus earlier rows (bank-statement style).

### Core Function Families

#### 1. Ranking

All need `ORDER BY`; they differ only on ties.

- `ROW_NUMBER()`: Strict sequential integers `1, 2, 3, 4` (breaks ties arbitrarily unless `ORDER BY` has a unique tie-breaker).
- `RANK()`: Ties share a rank and skip numbers (`1, 2, 2, 4`).
- `DENSE_RANK()`: Ties share a rank with **no gaps** (`1, 2, 2, 3`).
- `NTILE(n)`: Splits an ordered partition into `n` roughly equal buckets.

```sql
-- salaries 100, 90, 90, 80 in one dept
RANK()       OVER (ORDER BY salary DESC)  -- 1, 2, 2, 4
DENSE_RANK() OVER (ORDER BY salary DESC)  -- 1, 2, 2, 3
NTILE(2)     OVER (ORDER BY salary DESC)  -- 1, 1, 2, 2
```

> [!tip] Rule of thumb `ROW_NUMBER` for "exactly one per group". `DENSE_RANK` for "Nth distinct value".

#### 2. Offset / Navigation

- `LAG(col, offset, default)` / `LEAD(col, offset, default)`: Reads a preceding or following row in the partition without a self-join. Needs `ORDER BY`, since "previous" is meaningless in an unordered set.
- `FIRST_VALUE(col)` / `LAST_VALUE(col)`: Reads the first or last value in the current window frame.

```sql
-- salary change vs previous hire in the same dept (0 for the first hire)
SELECT name, dept, salary,
       salary - LAG(salary, 1, salary) OVER (PARTITION BY dept ORDER BY hire_date) AS salary_diff
FROM employees;
-- Asha 0, Bala 20, Chitra -40 | Dev 0, Esha 20, Farid -10
```

The default (3rd argument) fires _before_ the subtraction, so passing the row's own salary makes the first diff 0.

#### 3. Window Aggregates

- `SUM(x) OVER (...)`, `AVG(x) OVER (...)`, `COUNT(*) OVER (...)`: Computes running or partition-wide totals alongside detail rows.

```sql
SELECT name, dept, salary,
       SUM(salary) OVER (PARTITION BY dept ORDER BY hire_date) AS running_total
FROM employees;
-- Eng: 100, 220, 300 | Sales: 50, 120, 180
```

### Frame Clause: Edge Words

|Edge|Meaning|
|---|---|
|`UNBOUNDED PRECEDING`|first row of the partition|
|`n PRECEDING`|n rows before current|
|`CURRENT ROW`|the current row|
|`n FOLLOWING`|n rows after current|
|`UNBOUNDED FOLLOWING`|last row of the partition|

### `ROWS` vs `RANGE`

- **`ROWS`:** Counts physical rows relative to the current row (`ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` = 7-row moving window).
- **`RANGE`:** Groups all peer rows with identical `ORDER BY` values together.
- **Default Frame Trap:** When `ORDER BY` is present without an explicit frame, SQL defaults to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.

```sql
-- salaries ordered: 50, 60, 60, 70   (running SUM)
-- RANGE (default): 50, 170, 170, 240   <- both 60s are peers, so both see both
-- ROWS:            50, 110, 170, 240   <- steps up row by row
```

3-row moving average (current + 2 before):

```sql
AVG(salary) OVER (ORDER BY hire_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)
```

> [!note] MySQL Differences
> 
> - Window functions are fully supported in MySQL 8.0+ with identical syntax.
> - PostgreSQL supports `RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW` for true calendar-gap sliding windows, as well as `DISTINCT ON (col)` as a concise alternative to `ROW_NUMBER() = 1`.

## 4. Gotchas & Common Mistakes

> [!warning] Filtering window output in `WHERE` Window functions are evaluated during the `SELECT` step, after `WHERE` and `HAVING`. Wrap the window query in a CTE and filter in the outer `WHERE`.
> 
> ```sql
> WITH ranked AS (
>   SELECT name, dept, salary,
>          ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) AS rn
>   FROM employees
> )
> SELECT name, dept, salary FROM ranked WHERE rn = 1;   -- top earner per dept
> ```

> [!warning] `LAST_VALUE()` returning the current row Because the default frame ends at `CURRENT ROW`, `LAST_VALUE(x) OVER (ORDER BY y)` stops at the current row. Fix by adding `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, or simply invert `ORDER BY` with `FIRST_VALUE()`.
> 
> ```sql
> FIRST_VALUE(salary) OVER (PARTITION BY dept ORDER BY salary DESC)  -- highest salary per dept
> ```

> [!warning] Peer ties in running totals Using default `RANGE` on `ORDER BY txn_date` gives two transactions on the same date the same combined running total. Use `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` with a deterministic tie-breaker (`ORDER BY txn_date, id`).

> [!warning] Wrong sort direction `FIRST_VALUE(salary) OVER (... ORDER BY salary)` is ascending, so it returns the _lowest_. Add `DESC` for the highest.

## 5. 30-Second Interview Answer

> [!quote] Say this "Window functions compute metrics across related rows while preserving row-level granularity. I use `DENSE_RANK` when ties should share the same rank without gaps—like finding the 3rd highest distinct salary—and `ROW_NUMBER` with a deterministic tie-breaker for deduplication or strict Top-N per group. Because they run in the `SELECT` phase, you must wrap them in a CTE before filtering on the result."

> [!todo] Write from memory (revision)
> 
> - [ ] Top earner per dept
> - [ ] 2nd highest salary per dept (`DENSE_RANK`, `dr = 2`)
> - [ ] Salary diff vs previous hire (`LAG`)

## 6. Related Notes

- [[04-CTEs-Subqueries-and-DML]]
- [[03-Top-N-and-Ranking]]
- [[05-Running-Totals-LAG-LEAD-and-Analytics]]