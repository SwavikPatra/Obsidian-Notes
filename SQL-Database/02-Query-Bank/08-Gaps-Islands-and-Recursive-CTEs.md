---
tags:
  - topic/query-bank
  - pattern/gaps-islands-recursive
  - db/postgresql
---

# Query Pattern 08: Gaps, Islands & Recursive CTEs

Pattern-based differentiator queries: consecutive streaks, missing sequence ranges, sessionization, and hierarchical trees.

---

## Tier 2: Should Know `#tier/2`

### 1. Consecutive Login Streaks of 3+ Days (Gaps & Islands) `#tier/2`
Given `user_logins(user_id, login_date)`, find continuous login streaks of 3 or more consecutive days per user.

> [!answer]- Solution & Explanation
> Deduplicate `(user_id, login_date)` first so multiple logins on the same day do not break the streak. Subtracting `ROW_NUMBER()` (in days) from `login_date` produces an identical anchor date (`grp`) for every consecutive day in an island.
> ```sql
> WITH distinct_logins AS (
>     SELECT DISTINCT user_id, login_date FROM user_logins
> ),
> grouped AS (
>     SELECT user_id, login_date,
>            login_date - (ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date))::int AS grp
>     FROM distinct_logins
> )
> SELECT user_id,
>        MIN(login_date) AS streak_start,
>        MAX(login_date) AS streak_end,
>        COUNT(*) AS streak_days
> FROM grouped
> GROUP BY user_id, grp
> HAVING COUNT(*) >= 3;
> -- MySQL: DATE_SUB(login_date, INTERVAL ROW_NUMBER() OVER (...) DAY)
> ```

---

### 2. Finding Missing Invoice Ranges (Gaps) `#tier/2`
Given `invoices(invoice_number)` containing `1, 2, 3, 6, 7, 10`, output the missing ranges `(4, 5)` and `(8, 9)`.

> [!answer]- Solution & Explanation
> ```sql
> WITH next_vals AS (
>     SELECT invoice_number,
>            LEAD(invoice_number) OVER (ORDER BY invoice_number) AS next_num
>     FROM invoices
> )
> SELECT invoice_number + 1 AS gap_start,
>        next_num - 1 AS gap_end
> FROM next_vals
> WHERE next_num - invoice_number > 1;
> ```

---

## Tier 3: Bonus / Parked `#tier/3`

> [!faq]- Collapsed Tier 3 Problems (Recursive CTEs, Sessionization, Overlaps & Median)
> ### 3. Org Chart Depth & Manager Traversal (`WITH RECURSIVE`) `#tier/3`
> Given `employees(id, name, manager_id)`, compute each employee's depth in the org tree.
> ```sql
> WITH RECURSIVE org AS (
>     SELECT id, name, manager_id, 1 AS depth
>     FROM employees
>     WHERE manager_id IS NULL
>     UNION ALL
>     SELECT e.id, e.name, e.manager_id, o.depth + 1
>     FROM employees e
>     JOIN org o ON e.manager_id = o.id
> )
> SELECT o.id, o.name, m.name AS manager_name, o.depth
> FROM org o
> LEFT JOIN employees m ON m.id = o.manager_id
> ORDER BY o.depth, o.id;
> ```
>
> ### 4. All Direct & Indirect Reports Under Manager 7 `#tier/3`
> ```sql
> WITH RECURSIVE reports AS (
>     SELECT id, name, manager_id FROM employees WHERE manager_id = 7
>     UNION ALL
>     SELECT e.id, e.name, e.manager_id
>     FROM employees e
>     JOIN reports r ON e.manager_id = r.id
> )
> SELECT * FROM reports;
> ```
>
> ### 5. Category Breadcrumb Paths `#tier/3`
> Given `categories(id, category_name, parent_id)`, build `'Electronics > Laptops > Gaming'`.
> ```sql
> WITH RECURSIVE tree AS (
>     SELECT id, category_name, parent_id, category_name::text AS path
>     FROM categories
>     WHERE parent_id IS NULL
>     UNION ALL
>     SELECT c.id, c.category_name, c.parent_id, t.path || ' > ' || c.category_name
>     FROM categories c
>     JOIN tree t ON c.parent_id = t.id
> )
> SELECT id, path FROM tree;
> -- MySQL: CAST(category_name AS CHAR(500)) and CONCAT(t.path, ' > ', c.category_name)
> ```
>
> ### 6. Guarding Recursive CTEs Against Cycles `#tier/3`
> Cyclic data (`A -> B -> A`) causes infinite loops. Guard with a depth limit (`WHERE depth < 20`), visited path array (`WHERE NOT e.id = ANY(path)`), or PostgreSQL 14+ `CYCLE id SET is_cycle USING path`.
>
> ### 7. Sessionization (30-Minute Inactivity Timeout) `#tier/3`
> Given `user_clicks(user_id, click_time)`, assign an incremental `session_id` whenever inactivity exceeds 30 minutes.
> ```sql
> WITH flagged AS (
>     SELECT user_id, click_time,
>            CASE WHEN click_time - LAG(click_time) OVER (PARTITION BY user_id ORDER BY click_time) > INTERVAL '30 minutes'
>                   OR LAG(click_time) OVER (PARTITION BY user_id ORDER BY click_time) IS NULL
>                 THEN 1 ELSE 0 END AS is_new
>     FROM user_clicks
> )
> SELECT user_id, click_time,
>        SUM(is_new) OVER (PARTITION BY user_id ORDER BY click_time ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS session_id
> FROM flagged;
> ```
>
> ### 8. Overlapping Hotel Reservations `#tier/3`
> Given `hotel_reservations(id, room_id, check_in, check_out)`, find conflicting bookings for the same room.
> ```sql
> SELECT a.id AS res_1, b.id AS res_2, a.room_id
> FROM hotel_reservations a
> JOIN hotel_reservations b
>   ON a.room_id = b.room_id
>  AND a.id < b.id
>  AND a.check_in < b.check_out
>  AND b.check_in < a.check_out;
> ```
>
> ### 9. Exact Median Salary Per Department `#tier/3`
> ```sql
> -- PostgreSQL built-in ordered-set aggregate
> SELECT dept_id,
>        PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) AS median_salary
> FROM employee_salaries
> GROUP BY dept_id;
>
> -- Portable ANSI SQL without built-in median
> WITH ranked AS (
>     SELECT dept_id, salary,
>            ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary) AS rn,
>            COUNT(*) OVER (PARTITION BY dept_id) AS cnt
>     FROM employee_salaries
> )
> SELECT dept_id, AVG(salary) AS median_salary
> FROM ranked
> WHERE rn IN (FLOOR((cnt + 1) / 2.0), CEIL((cnt + 1) / 2.0))
> GROUP BY dept_id;
> ```
>
> ### 10. Generating a 365-Day Calendar Series `#tier/3`
> ```sql
> -- PostgreSQL generate_series
> SELECT d::date FROM generate_series('2026-01-01'::date, '2026-12-31'::date, INTERVAL '1 day') AS d;
>
> -- Portable WITH RECURSIVE
> WITH RECURSIVE cal AS (
>     SELECT DATE '2026-01-01' AS d
>     UNION ALL
>     SELECT (d + INTERVAL '1 day')::date FROM cal WHERE d < DATE '2026-12-31'
> )
> SELECT d FROM cal;
> ```
