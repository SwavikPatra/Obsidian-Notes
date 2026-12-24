---
tags:
  - topic/query-bank
  - pattern/joins
  - db/postgresql
---

# Query Pattern 02: Joins, Anti-Joins & Self-Joins

Mastering `ON` vs `WHERE` filtering, anti-joins, self-joins, and join fan-out prevention.

---

## Tier 1: Must Write Live `#tier/1`

### 1. Preserving Unmatched Left Rows with Right-Table Filters `#tier/1`
Given `customers(id, name)` and `orders(id, customer_id, status, amount)`, fetch all customers along with their `'COMPLETED'` orders, keeping customers who have no completed orders.

> [!answer]- Solution & Explanation
> Place `o.status = 'COMPLETED'` inside `ON`. Moving it to `WHERE` filters out `NULL` rows and turns the query into an `INNER JOIN`.
> ```sql
> SELECT c.id, c.name, o.id AS order_id, o.status, o.amount
> FROM customers c
> LEFT JOIN orders o
>        ON o.customer_id = c.id AND o.status = 'COMPLETED';
> ```

---

### 2. Anti-Join: Users Who Never Placed an Order `#tier/1`
Given `users(id, name)` and `orders(id, user_id)`, find users with zero orders using both `NOT EXISTS` and `LEFT JOIN`.

> [!answer]- Solution & Explanation
> ```sql
> -- Preferred: NULL-safe and short-circuits
> SELECT u.id, u.name
> FROM users u
> WHERE NOT EXISTS (
>     SELECT 1 FROM orders o WHERE o.user_id = u.id
> );
>
> -- Alternative: LEFT JOIN anti-join
> SELECT u.id, u.name
> FROM users u
> LEFT JOIN orders o ON o.user_id = u.id
> WHERE o.id IS NULL;
> ```

---

### 3. Self-Join: Employees Earning More Than Their Direct Manager `#tier/1`
Given `employees(id, name, manager_id, salary)`, find employees whose salary exceeds their direct manager's salary.

> [!answer]- Solution & Explanation
> ```sql
> SELECT e.id, e.name, e.salary,
>        m.name AS manager_name, m.salary AS manager_salary
> FROM employees e
> JOIN employees m ON e.manager_id = m.id
> WHERE e.salary > m.salary;
> ```

---

### 4. Department Average Salary Including Empty Departments `#tier/1`
Given `departments(id, dept_name)` and `employees(id, dept_id, salary)`, list every department with its average salary, displaying `0` for departments with no employees.

> [!answer]- Solution & Explanation
> ```sql
> SELECT d.id, d.dept_name, COALESCE(AVG(e.salary), 0) AS avg_salary
> FROM departments d
> LEFT JOIN employees e ON e.dept_id = d.id
> GROUP BY d.id, d.dept_name;
> ```

---

### 5. Students Enrolled in More Than 3 Courses `#tier/1`
Given `students(id, name)`, `courses(id, title)`, and `enrollments(student_id, course_id)`, find students enrolled in more than 3 courses.

> [!answer]- Solution & Explanation
> ```sql
> SELECT s.id, s.name, COUNT(DISTINCT e.course_id) AS course_count
> FROM students s
> JOIN enrollments e ON e.student_id = s.id
> GROUP BY s.id, s.name
> HAVING COUNT(DISTINCT e.course_id) > 3;
> ```

---

### 6. `IN` vs `EXISTS` Functional & Optimizer Behavior `#tier/1`
Explain the difference between `WHERE id IN (SELECT user_id ...)` and `WHERE EXISTS (SELECT 1 ...)` when `NULL`s are involved.

> [!answer]- Solution & Explanation
> - **Positive (`IN` vs `EXISTS`):** Both produce identical results (a `NULL` in `IN` simply fails to match) and modern PostgreSQL/MySQL planners compile both into the same semi-join plan.
> - **Negated (`NOT IN` vs `NOT EXISTS`):** A single `NULL` in `NOT IN` causes every comparison to evaluate to `UNKNOWN`, returning **0 rows**. `NOT EXISTS` checks row existence and is completely `NULL`-safe.

---

### 7. Join Fan-Out & Aggregate Inflation `#tier/1`
Explain what happens when a `LEFT JOIN` matches multiple right rows per left row, and how to prevent inflated aggregates.

> [!answer]- Solution & Explanation
> Each matching right row duplicates the left row (fan-out), inflating `COUNT(*)` and `SUM(left.col)` by the match multiplicity, while unmatched left rows still contribute `1` to `COUNT(*)`. Fix by counting a non-null right column (`COUNT(o.id)`), using `COUNT(DISTINCT left.id)`, or pre-aggregating the many-side table in a CTE before joining.

---

## Tier 2: Should Know `#tier/2`

### 8. Unique Customer Pairs in the Same City (No Self or Mirror Pairs) `#tier/2`
Given `customers(id, name, city)`, return all distinct pairs of customers living in the same city.

> [!answer]- Solution & Explanation
> Using strict `<` (`a.id < b.id`) eliminates both `(A, A)` self-pairs and duplicate `(B, A)` reverse pairs.
> ```sql
> SELECT a.id AS customer_1, b.id AS customer_2, a.city
> FROM customers a
> JOIN customers b ON a.city = b.city AND a.id < b.id;
> ```

---

### 9. Store Pairs Holding Identical Stock `#tier/2`
Given `inventory(store_id, product_id, quantity)`, find pairs of stores holding the exact same stock of `product_id = 101`.

> [!answer]- Solution & Explanation
> ```sql
> WITH p AS (
>     SELECT store_id, quantity
>     FROM inventory
>     WHERE product_id = 101
> )
> SELECT a.store_id AS store_1, b.store_id AS store_2, a.quantity
> FROM p a
> JOIN p b ON a.quantity = b.quantity AND a.store_id < b.store_id;
> ```

---

### 10. Late Payments (> 7 Days After Order) `#tier/2`
Given `orders(id, user_id, order_date)` and `payments(id, order_id, payment_date, amount)`, find orders paid more than 7 days after placement.

> [!answer]- Solution & Explanation
> ```sql
> SELECT o.id, o.order_date, p.payment_date
> FROM orders o
> JOIN payments p ON p.order_id = o.id
> WHERE p.payment_date > o.order_date + INTERVAL '7 days';
> -- MySQL: WHERE p.payment_date > DATE_ADD(o.order_date, INTERVAL 7 DAY)
> ```

---

### 11. Cartesian Combinations with `CROSS JOIN` `#tier/2`
Given `sizes(size_name)` and `colors(color_name)`, generate all valid SKU combinations.

> [!answer]- Solution & Explanation
> ```sql
> SELECT s.size_name, c.color_name
> FROM sizes s
> CROSS JOIN colors c;
> ```

---

## Tier 3: Bonus / Parked `#tier/3`

> [!faq]- Collapsed Tier 3 Problems (`FULL OUTER JOIN` & MySQL Emulation)
> ### 12. Full Outer Presence Comparison `#tier/3`
> Given `table_a(id)` with `(1, 2, 3)` and `table_b(id)` with `(2, 3, 4)`, show presence across both tables.
> ```sql
> SELECT a.id AS a_id, b.id AS b_id,
>        CASE WHEN a.id IS NULL THEN 'only in B'
>             WHEN b.id IS NULL THEN 'only in A'
>             ELSE 'in both' END AS presence
> FROM table_a a
> FULL OUTER JOIN table_b b ON a.id = b.id;
> ```
>
> ### 13. Emulating `FULL OUTER JOIN` in MySQL `#tier/3`
> MySQL lacks `FULL OUTER JOIN`. Combine a `LEFT JOIN` with an anti-joined `RIGHT JOIN` using `UNION ALL` (avoiding `UNION`'s sort/dedup pass):
> ```sql
> SELECT a.id AS a_id, b.id AS b_id FROM table_a a LEFT JOIN table_b b ON a.id = b.id
> UNION ALL
> SELECT a.id, b.id FROM table_a a RIGHT JOIN table_b b ON a.id = b.id WHERE a.id IS NULL;
> ```
