---
tags:
  - topic/query-bank
  - pattern/ranking
  - db/postgresql
---

# Query Pattern 03: Top-N Per Group & Nth Highest

Window ranking functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`), tie-breaking, and classic Nth-highest patterns.

---

## Tier 1: Must Write Live `#tier/1`

### 1. Top 2 Most Expensive Products Per Category (`ROW_NUMBER`) `#tier/1`
Given `products(id, category_id, name, price)`, return the top 2 highest-priced products in each category.

> [!answer]- Solution & Explanation
> Always include `id` as a tie-breaker in `ORDER BY` so `ROW_NUMBER()` is deterministic.
> ```sql
> WITH ranked AS (
>     SELECT id, category_id, name, price,
>            ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY price DESC, id ASC) AS rn
>     FROM products
> )
> SELECT id, category_id, name, price
> FROM ranked
> WHERE rn <= 2;
> ```

---

### 2. 3rd Highest Salary Per Department (`DENSE_RANK`) `#tier/1`
Given `employees(id, dept_id, name, salary)`, find all employees earning the 3rd highest distinct salary in their department.

> [!answer]- Solution & Explanation
> Use `DENSE_RANK()` because "3rd highest salary" refers to the 3rd distinct pay tier without skipping ranks on ties.
> ```sql
> WITH ranked AS (
>     SELECT id, dept_id, name, salary,
>            DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
>     FROM employees
> )
> SELECT id, dept_id, name, salary
> FROM ranked
> WHERE rnk = 3;
> ```

---

### 3. Nth Highest Salary (With & Without Window Functions) `#tier/1`
Return the Nth highest distinct salary from `employees(id, salary)` using `DENSE_RANK`, and again without window functions.

> [!answer]- Solution & Explanation
> ```sql
> -- 1. Window function approach (handles ties cleanly)
> SELECT DISTINCT salary
> FROM (
>     SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
>     FROM employees
> ) x
> WHERE rnk = :n;
>
> -- 2. LIMIT / OFFSET approach
> SELECT DISTINCT salary
> FROM employees
> ORDER BY salary DESC
> LIMIT 1 OFFSET (:n - 1);
>
> -- 3. Correlated subquery (pure ANSI SQL, no LIMIT or windows)
> SELECT DISTINCT e1.salary
> FROM employees e1
> WHERE (
>     SELECT COUNT(DISTINCT e2.salary)
>     FROM employees e2
>     WHERE e2.salary > e1.salary
> ) = :n - 1;
> ```

---

### 4. Second Highest Order Amount Without `LIMIT` `#tier/1`
Find the second highest single order amount from `orders(id, amount)` without `LIMIT` or `OFFSET`.

> [!answer]- Solution & Explanation
> Returns `NULL` cleanly if fewer than 2 distinct amounts exist.
> ```sql
> SELECT MAX(amount) AS second_highest
> FROM orders
> WHERE amount < (SELECT MAX(amount) FROM orders);
> ```

---

### 5. `RANK()` vs `DENSE_RANK()` vs `ROW_NUMBER()` Output Trace `#tier/1`
Show the exact rank values produced for salaries `100, 90, 90, 80, 70`.

> [!answer]- Solution & Explanation
> | Salary | `ROW_NUMBER` | `RANK` | `DENSE_RANK` |
> | --- | --- | --- | --- |
> | 100 | 1 | 1 | 1 |
> | 90 | 2 | 2 | 2 |
> | 90 | 3 | 2 | 2 |
> | 80 | 4 | 4 | 3 |
> | 70 | 5 | 5 | 4 |

---

### 6. Employees Earning Above Their Department Average `#tier/1`
Given `employees(id, name, dept_id, salary)`, return employees paid strictly above their department's average salary.

> [!answer]- Solution & Explanation
> ```sql
> -- Window function (single pass)
> WITH dept_stats AS (
>     SELECT id, name, dept_id, salary,
>            AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg
>     FROM employees
> )
> SELECT id, name, dept_id, salary, dept_avg
> FROM dept_stats
> WHERE salary > dept_avg;
>
> -- CTE + Join alternative
> WITH dept_avg AS (
>     SELECT dept_id, AVG(salary) AS avg_salary
>     FROM employees
>     GROUP BY dept_id
> )
> SELECT e.id, e.name, e.dept_id, e.salary
> FROM employees e
> JOIN dept_avg d ON d.dept_id = e.dept_id
> WHERE e.salary > d.avg_salary;
> ```

---

## Tier 2: Should Know `#tier/2`

### 7. Highest-Paid Employee Alongside Every Colleague (`FIRST_VALUE`) `#tier/2`
Given `employees(id, dept_id, name, salary)`, display each employee alongside the name and salary of their department's top earner.

> [!answer]- Solution & Explanation
> ```sql
> SELECT id, dept_id, name, salary,
>        FIRST_VALUE(name) OVER (PARTITION BY dept_id ORDER BY salary DESC, id ASC) AS top_earner,
>        MAX(salary) OVER (PARTITION BY dept_id) AS top_salary
> FROM employees;
> ```

---

### 8. Splitting Students into Score Quartiles (`NTILE`) `#tier/2`
Given `students(id, class_id, score)`, assign each student in a class to a quartile (`1` = top 25%).

> [!answer]- Solution & Explanation
> ```sql
> SELECT id, class_id, score,
>        NTILE(4) OVER (PARTITION BY class_id ORDER BY score DESC) AS quartile
> FROM students;
> ```

---

### 9. Top 10% Earners Per Department (`CUME_DIST`) `#tier/2`
Given `employees(id, dept_id, salary)`, return employees in the top 10% of pay within their department.

> [!answer]- Solution & Explanation
> ```sql
> WITH ranked AS (
>     SELECT id, dept_id, salary,
>            CUME_DIST() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS cd
>     FROM employees
> )
> SELECT id, dept_id, salary
> FROM ranked
> WHERE cd <= 0.10;
> ```
