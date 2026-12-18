---
tags:
  - topic/query-bank
  - pattern/filtering-grouping
  - db/postgresql
---
---

tags:

- topic/query-bank
- pattern/filtering-grouping
- db/postgresql

---

# Query Pattern 01: Filtering, Grouping & NULL Traps

Core execution-order, `HAVING`, three-valued `NULL`, and conditional aggregation problems, with the reasoning behind each answer.

---

## Primer: 4 Ideas Behind Every Question

### A. Logical execution order

SQL does not run in the order you write it. It runs roughly:

`FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`

Consequences that explain most bugs in this note:

- `WHERE` sees **individual rows**. Aggregates (`SUM`, `COUNT`) don't exist yet, so they can't be used there.
- `HAVING` sees **groups** (one row per bucket). It can use aggregates.
- `SELECT` aliases are created **after** `WHERE` and `HAVING`, so those two can't use them (in PostgreSQL). `ORDER BY` runs after `SELECT`, so it can.

### B. How `GROUP BY` reshapes the table

Take `orders`:

|id|customer_id|total_amount|
|---|---|---|
|1|A|300|
|2|A|400|
|3|B|200|
|4|B|100|
|5|C|600|

`GROUP BY customer_id` turns "one row per order" into "one bucket per customer": A holds {300, 400}, B holds {200, 100}, C holds {600}.

`HAVING SUM(total_amount) > 500` sums each bucket (A=700, B=300, C=600) and discards B. `SELECT` then builds the output and creates aliases.

- `WHERE` removes **rows** (before grouping).
- `HAVING` removes **groups** (after grouping).

**The pile rule:** after grouping, every column that isn't a `GROUP BY` column holds a _pile_ of values, but a result cell holds one value. So every column in `SELECT` / `HAVING` must be either (1) in `GROUP BY`, or (2) wrapped in an aggregate (`SUM`, `COUNT`, `MAX`, ...) that collapses the pile into one number. PostgreSQL errors otherwise; MySQL (loose mode) silently picks a random value, which is worse.

### C. `SELECT` vs `HAVING`

- `SELECT` decides **what to show** (computes values).
- `HAVING` decides **which groups survive** (one true/false condition).

`HAVING` uses a number internally to decide, then throws it away. If you also want it displayed, compute it again in `SELECT`. If the task never says to remove groups, you don't need `HAVING` at all.

### D. Three-valued logic (`NULL`)

`NULL` means "unknown", not "zero" or "empty". Any comparison or arithmetic with `NULL` gives `NULL` / `UNKNOWN`. `WHERE` keeps only rows that are `TRUE`, so `UNKNOWN` rows are silently dropped.

|Expression|Result|
|---|---|
|`NULL + 5`|`NULL`|
|`NULL = NULL`|`UNKNOWN` (use `IS NULL`)|
|`TRUE AND UNKNOWN`|`UNKNOWN`|
|`FALSE AND UNKNOWN`|`FALSE`|
|`TRUE OR UNKNOWN`|`TRUE`|
|`FALSE OR UNKNOWN`|`UNKNOWN`|

Rule of thumb: `UNKNOWN` can be overruled by `FALSE` under `AND` and by `TRUE` under `OR`, but otherwise it survives.

---

## Tier 1: Must Write Live `#tier/1`

### 1. High-Value Customers in 2025 (`WHERE` vs `HAVING` + Half-Open Dates) `#tier/1`

Given `orders(id, customer_id, order_date, total_amount)`, find all customers who spent more than `$1,000` in total across orders placed in 2025.

> [!answer]- Solution & Explanation
> 
> ```sql
> SELECT customer_id, SUM(total_amount) AS total_2025
> FROM orders
> WHERE order_date >= '2025-01-01' AND order_date < '2026-01-01'  -- row filter, before grouping
> GROUP BY customer_id                                             -- one bucket per customer
> HAVING SUM(total_amount) > 1000;                                 -- group filter, after grouping
> ```
> 
> **Why two filters?** "Order is from 2025" is a fact about one row, so it goes in `WHERE`. "Customer spent more than 1000" is a fact about a sum, which only exists after grouping, so it goes in `HAVING`. Putting `total_amount > 1000` in `WHERE` would test each _single order_, wrongly dropping a customer with five $300 orders.
> 
> **Why `SUM` appears twice:** `HAVING` runs before `SELECT`, so the alias `total_2025` doesn't exist yet. Repeat the expression (the database computes it once, so it's syntax, not double work).
> 
> **Why half-open dates (`>=` start, `<` next start)?**
> 
> - `BETWEEN` is inclusive on both ends, so `BETWEEN '2025-01-01' AND '2025-12-31'` misses orders later on Dec 31 if `order_date` is a timestamp.
> - It stays correct for dates and timestamps alike, and it lets an index on `order_date` be used.
> - Always write dates as ISO `YYYY-MM-DD`.

---

### 2. Fixing Alias & Aggregate Errors in `WHERE` `#tier/1`

Explain why this query fails and fix it:

```sql
SELECT customer_id, SUM(total_amount) AS grand_total
FROM orders
WHERE grand_total > 500
GROUP BY customer_id;
```

> [!answer]- Solution & Explanation `WHERE` executes before `GROUP BY` and `SELECT`, so neither `SUM(total_amount)` nor the alias `grand_total` exists yet. Move the aggregate predicate to `HAVING` and repeat the expression (PostgreSQL does not allow `SELECT` aliases in `HAVING`; MySQL does, as a convenience).
> 
> ```sql
> SELECT customer_id, SUM(total_amount) AS grand_total
> FROM orders
> GROUP BY customer_id
> HAVING SUM(total_amount) > 500;
> ```
> 
> **What `HAVING` can contain:** aggregate comparisons (`SUM(x) > 1000`), conditional aggregates (`COUNT(*) FILTER (WHERE ...) > 2`), `GROUP BY` columns, combined with `AND`/`OR`/`NOT`. It takes **one** true/false condition, never a comma-separated list. If a condition needs no aggregate, put it in `WHERE`: it filters earlier, so less data gets grouped.

---

### 3. Finding Duplicate Email Addresses `#tier/1`

Given `users(id, email, status)`, return duplicate email addresses alongside their occurrence counts.

> [!answer]- Solution & Explanation
> 
> ```sql
> SELECT email, COUNT(*) AS occurrences
> FROM users
> GROUP BY email
> HAVING COUNT(*) > 1;
> ```
> 
> Group by the thing that should be unique, count the bucket size, keep buckets bigger than 1.
> 
> **Common bug:** adding `id` to `SELECT`. A duplicated email has several ids (the pile rule), so PostgreSQL errors. The question only asks for the email and its count.
> 
> **Style notes:** prefer `COUNT(*)` ("rows in the bucket") over `COUNT(email)`, which skips `NULL`s. Avoid `count` as an alias since it shadows a function name.

---

### 4. Handling `NULL` Discounts with `COALESCE` `#tier/1`

Given `products(id, name, price, discount)`, calculate `net_price` as `price - discount`, treating a `NULL` discount as `0`.

> [!answer]- Solution & Explanation
> 
> ```sql
> SELECT id, name, price - COALESCE(discount, 0) AS net_price
> FROM products;
> ```
> 
> Any arithmetic with `NULL` yields `NULL` (`100 - NULL` is `NULL`, not `100`), so a product with no discount would show no price at all.
> 
> `COALESCE(a, b, c, ...)` returns the **first non-NULL** argument. `COALESCE(discount, 0)` means "use the discount, or 0 if it's NULL". `COALESCE(NULL, NULL, 7)` is `7`.
> 
> Unlike Python's `x or 0`, it only replaces `NULL`, never a legitimate `0`.

---

### 5. Division-by-Zero Protection with `NULLIF` `#tier/1`

From `metrics(category, completed_orders, total_orders)`, calculate the completion rate safely when `total_orders` can be `0`.

> [!answer]- Solution & Explanation
> 
> ```sql
> SELECT category,
>        COALESCE(completed_orders * 1.0 / NULLIF(total_orders, 0), 0) AS completion_rate
> FROM metrics;
> ```
> 
> Three separate tricks:
> 
> - **`NULLIF(a, b)`** returns `NULL` if `a = b`, otherwise returns `a` unchanged. `NULLIF(5, 5)` is `NULL`; `NULLIF(5, 0)` is `5`. It's the mirror of `COALESCE`. Here it turns a `0` denominator into `NULL`, and `x / NULL` is `NULL`, so there's no crash. Real denominators pass through untouched.
> - **`* 1.0`** forces decimal math. In PostgreSQL `int / int` truncates (`3 / 4` is `0`), but `3 * 1.0 / 4` is `0.75`. Multiply first, then divide.
> - **Outer `COALESCE(..., 0)`** is optional. It displays "undefined" as `0`. Leaving it `NULL` is arguably more honest, since 0 orders is not a 0% rate.
> 
> **Trap:** `MAX(total_orders, 1)` is not valid for this. `MAX` is an aggregate over rows; the row-wise version is `GREATEST`. And `GREATEST(total_orders, 1)` would silently fake a denominator of 1.

---

### 6. Filtering `NULL` or Low Commission `#tier/1`

Given `employees(id, name, commission)`, retrieve employees whose commission is `NULL` or less than `$100`.

> [!answer]- Solution & Explanation
> 
> ```sql
> SELECT id, name, commission
> FROM employees
> WHERE commission IS NULL OR commission < 100;
> ```
> 
> For a `NULL` commission, `commission < 100` is `UNKNOWN`, and `WHERE` keeps only `TRUE`, so those employees would vanish silently. Test `NULL` explicitly with `IS NULL`. Never write `= NULL` (also `UNKNOWN`, never true).

---

### 7. Single-Pass Conditional Aggregation `#tier/1`

Return total orders, pending orders, and shipped orders in one row per customer from `orders`.

> [!answer]- Solution & Explanation
> 
> ```sql
> SELECT customer_id,
>        COUNT(*) AS total_orders,
>        COUNT(*) FILTER (WHERE status = 'PENDING') AS pending_orders,
>        COUNT(*) FILTER (WHERE status = 'SHIPPED') AS shipped_orders
> FROM orders
> GROUP BY customer_id;
> -- Portable ANSI/MySQL alternative: SUM(CASE WHEN status = 'PENDING' THEN 1 ELSE 0 END)
> ```
> 
> `GROUP BY` makes one bucket per customer. Each aggregate then runs inside the bucket, and `FILTER (WHERE ...)` tells it to count only rows passing the condition. All three counts come from one scan, and no customer is removed.
> 
> **No `HAVING` needed:** nobody asked to remove customers, only to show three numbers.
> 
> **Why `COUNT(status = 'PENDING')` is wrong:** `COUNT(x)` counts non-NULL values, and `false` is not `NULL`, so it counts every row. `FILTER` actually skips failing rows.
> 
> **`CASE` version:** turns each row into 1 or 0, then `SUM` adds them up. Same result, works everywhere.

---

### 8. The `NOT IN (..., NULL)` Trap `#tier/1`

What does `SELECT * FROM users WHERE status NOT IN ('ACTIVE', 'PENDING', NULL);` return for a row with `status = 'INACTIVE'`, and why?

> [!answer]- Solution & Explanation It returns **zero rows**, for the entire table.
> 
> `NOT IN` expands with `AND` and `<>`: `status <> 'ACTIVE' AND status <> 'PENDING' AND status <> NULL`
> 
> For `'INACTIVE'`: `TRUE AND TRUE AND UNKNOWN` = `UNKNOWN`. `WHERE` drops anything not `TRUE`, so the row disappears, and so does every other row.
> 
> Compare `IN`, which expands with `OR` and `=`: `status = 'ACTIVE' OR status = 'PENDING' OR status = NULL`. For an `'ACTIVE'` row that's `TRUE OR ... OR UNKNOWN` = `TRUE`, so it's returned. A `NULL` in an `IN` list is harmless; in a `NOT IN` list it kills everything.
> 
> Without the `NULL`, `NOT IN ('ACTIVE', 'PENDING')` correctly returns `'INACTIVE'` rows (`TRUE AND TRUE`).
> 
> **Fix:** strip `NULL`s from the list, or rewrite with `NOT EXISTS`, which doesn't have this trap. The same failure happens with `NOT IN (subquery)` when the subquery returns a `NULL`.

---

### 9. Top 3 Sales Reps in a Region with Deterministic Tie-Breaking `#tier/1`

Given `sales(id, rep_id, region, amount)`, return the top 3 reps by total sales in `'West'`, breaking ties by `rep_id` ascending.

> [!answer]- Solution & Explanation
> 
> ```sql
> SELECT rep_id, SUM(amount) AS total_sales
> FROM sales
> WHERE region = 'West'                  -- row filter first (case-sensitive value)
> GROUP BY rep_id                        -- one bucket per rep
> ORDER BY total_sales DESC, rep_id ASC  -- biggest total first; ties go to lower rep_id
> LIMIT 3;                               -- keep first 3 after sorting
> ```
> 
> - **Why `GROUP BY` is required:** `sales` has one row per _sale_, so a rep has many rows even within one region. "Top reps by _total_" needs `SUM` per rep. Without grouping, you'd rank individual sales and one rep could fill all three spots.
> - **Why no `HAVING`:** we rank reps, we don't remove any by their total.
> - **Why `ORDER BY` can use the alias:** it runs after `SELECT`.
> - **Why the tie-breaker:** if two reps tie at rank 3, the database may return either on different runs. A second sort key makes the result deterministic.
> - **Syntax:** column first, then direction (`ORDER BY total_sales DESC`). String comparison is case-sensitive, so `'west'` matches nothing.
> 
> Follow-up: if tied reps should share a rank, use `RANK()` / `DENSE_RANK()` instead (window functions; interview-relevant).

---

## Tier 2: Should Know `#tier/2`

### 10. Users Active in Every Month of 2025 (Relational Division) `#tier/2`

Given `orders(id, user_id, order_date, amount)`, find users who placed at least one order in every month of 2025.

> [!answer]- Solution & Explanation
> 
> ```sql
> SELECT user_id
> FROM orders
> WHERE order_date >= '2025-01-01' AND order_date < '2026-01-01'
> GROUP BY user_id
> HAVING COUNT(DISTINCT EXTRACT(MONTH FROM order_date)) = 12;
> ```
> 
> - **`EXTRACT(MONTH FROM order_date)`** reads one part of a date as a number (`'2025-03-17'` gives `3`). It runs once per row. (`DATE_PART('month', ...)` is the Postgres equivalent; MySQL uses `MONTH(...)`.)
> - **`COUNT(DISTINCT ...)`** counts _different_ months in the user's pile. A pile {1, 1, 2} gives 2.
> - **`= 12`, not `> 12`:** a year has only 12 months, so 12 distinct months means all of them. `COUNT(*) > 12` is wrong twice: it counts orders, not months.
> - **Why the `WHERE` matters:** without restricting to 2025, January 2024 and January 2025 would both be "month 1", letting a user "cover" the year across two different years.
> 
> This pattern (count distinct things and compare to the total) is called relational division.

---

### 11. Bought Product A But Never Product B `#tier/2`

Find customers who bought product `'A'` but never bought product `'B'` using both `EXISTS` and conditional aggregation. Tables: `customers(id)`, `orders(id, customer_id)`, `order_items(order_id, product)`.

> [!answer]- Solution & Explanation "Never bought B" is a statement about a customer's _whole set_ of items, so a plain `WHERE product = 'A' AND product <> 'B'` can't express it: `WHERE` sees one row at a time, and a customer with both A and B rows would still have an `'A'` row that passes.
> 
> ```sql
> -- Approach 1: Semi-join + Anti-join (index-friendly)
> SELECT c.id
> FROM customers c
> WHERE EXISTS (
>     SELECT 1 FROM orders o JOIN order_items i ON i.order_id = o.id
>     WHERE o.customer_id = c.id AND i.product = 'A'
> )
> AND NOT EXISTS (
>     SELECT 1 FROM orders o JOIN order_items i ON i.order_id = o.id
>     WHERE o.customer_id = c.id AND i.product = 'B'
> );
> 
> -- Approach 2: Single-pass conditional aggregation
> SELECT o.customer_id
> FROM orders o
> JOIN order_items i ON i.order_id = o.id
> GROUP BY o.customer_id
> HAVING COUNT(*) FILTER (WHERE i.product = 'A') > 0
>    AND COUNT(*) FILTER (WHERE i.product = 'B') = 0;
> ```
> 
> **Approach 1:** `EXISTS` asks "is there at least one matching row?" and stops at the first hit. `NOT EXISTS` asks "are there none?". Each customer is checked against the subquery. It's `NULL`-safe and can use indexes.
> 
> **Approach 2:** join orders to their items, bucket by customer, then count A rows (must be at least one) and B rows (must be zero) in one scan. Remember the bracket placement: `FILTER (WHERE ...)` closes **first**, then the comparison (`> 0`) comes after it.
> 
> `customers` isn't needed in Approach 2 because `orders.customer_id` already holds the id.

---

### 12. Case-Insensitive Log Search `#tier/2`

Given `logs(id, message, created_at)`, find all messages containing `'Error'` regardless of casing.

> [!answer]- Solution & Explanation
> 
> ```sql
> -- PostgreSQL
> SELECT id, message, created_at FROM logs WHERE message ILIKE '%error%';
> 
> -- Portable ANSI
> SELECT id, message, created_at FROM logs WHERE LOWER(message) LIKE '%error%';
> ```
> 
> - **Why not `message IN ('Error', 'ERROR', 'error')`:** `IN` is exact equality, so it only matches messages that are _exactly_ that word, missing `"Error: connection timed out"`. It also can't cover `eRRor` and other variants.
> - **`ILIKE`** is `LIKE` with case ignored, so one lowercase pattern matches every casing. Plain `LIKE` is case-sensitive.
> - **`LOWER(message) LIKE`** achieves the same by lowercasing the column first.
> 
> **`%` wildcard:** means "any characters, including none".
> 
> |Pattern|Matches|
> |---|---|
> |`'%error%'`|error anywhere|
> |`'error%'`|starts with error|
> |`'%error'`|ends with error|
> |`'error'`|whole text equals error|
> 
> (`_` matches exactly one character.)
> 
> **Performance:** a leading `%` prevents a standard B-Tree index from helping (no prefix to seek on), so the database scans every row. At scale in PostgreSQL, use a `pg_trgm` GIN index.

---

## Quick Revision Checklist

- Row condition → `WHERE`. Aggregate condition → `HAVING`. Need to show a number → `SELECT`.
- Every non-grouped column must be inside an aggregate.
- `NULL`: use `IS NULL`, `COALESCE` to replace, `NULLIF` to create; `NOT IN` + `NULL` returns nothing.
- Conditional count: `COUNT(*) FILTER (WHERE ...) > n`; the bracket closes before the comparison.
- Rankings need `ORDER BY ..., tie_breaker` and `LIMIT`.
- Dates: ISO format, half-open ranges.