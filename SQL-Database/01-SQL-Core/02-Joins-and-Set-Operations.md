---
tags:
  - topic/joins
  - topic/set-operations
  - db/postgresql
---
---

tags:

- topic/joins
- topic/set-operations
- db/postgresql

---

# Joins & Set Operations

## 1. One-Line Definition

Joins combine columns horizontally across related tables based on a join predicate, while set operations (`UNION`, `INTERSECT`, `EXCEPT`) stack rows vertically from compatible queries.

## 2. Why It Matters

Join bugs are the #1 source of silent data corruption in backend queries—either accidentally turning a `LEFT JOIN` into an `INNER JOIN` via `WHERE`, or inflating sums via one-to-many join fan-out.

## 3. How It Works

### Sample Tables (used by all examples below)

**`users`**

|id|name|city|
|---|---|---|
|1|Asha|Pune|
|2|Ben|Pune|
|3|Chen|Delhi|
|4|Dia|Delhi|

**`orders`** (`user_id` is nullable, order 105 is an orphan)

|id|user_id|amount|status|
|---|---|---|---|
|101|1|500|PAID|
|102|1|200|REFUNDED|
|103|2|300|PAID|
|104|3|150|PENDING|
|105|NULL|80|PAID|

**`payments`** (used for the fan-out example)

|id|user_id|amount|
|---|---|---|
|1|1|300|
|2|1|400|
|3|2|300|

**`employees`** (used for the self-join)

|id|name|manager_id|
|---|---|---|
|1|Priya|NULL|
|2|Raj|1|
|3|Sam|1|
|4|Tina|2|

### Join Types & Predicate Placement

- **`INNER JOIN`:** Returns only matching rows from both tables.

```sql
SELECT u.name, o.id AS order_id, o.status
FROM users u
INNER JOIN orders o ON o.user_id = u.id;
```

|name|order_id|status|
|---|---|---|
|Asha|101|PAID|
|Asha|102|REFUNDED|
|Ben|103|PAID|
|Chen|104|PENDING|

Dia (no orders) and order 105 (no user) are both dropped.

- **`LEFT JOIN`:** Returns all rows from the left table; unmatched right columns become `NULL`.

```sql
SELECT u.name, o.id AS order_id, o.status
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;
```

|name|order_id|status|
|---|---|---|
|Asha|101|PAID|
|Asha|102|REFUNDED|
|Ben|103|PAID|
|Chen|104|PENDING|
|Dia|NULL|NULL|

- Filter on the right table **in `ON`**: keeps unmatched left rows (`LEFT JOIN orders o ON o.user_id = u.id AND o.status = 'PAID'`).

```sql
SELECT u.name, o.id AS order_id, o.status
FROM users u
LEFT JOIN orders o ON o.user_id = u.id AND o.status = 'PAID';
```

|name|order_id|status|
|---|---|---|
|Asha|101|PAID|
|Ben|103|PAID|
|Chen|NULL|NULL|
|Dia|NULL|NULL|

- Filter on the right table **in `WHERE`**: drops rows where `o.status` is `NULL`, silently turning the join into an `INNER JOIN`.

```sql
SELECT u.name, o.id AS order_id, o.status
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.status = 'PAID';   -- NULL = 'PAID' is not true, so Chen and Dia vanish
```

|name|order_id|status|
|---|---|---|
|Asha|101|PAID|
|Ben|103|PAID|

- **`FULL OUTER JOIN`:** Keeps unmatched rows from both sides.

```sql
SELECT u.name, o.id AS order_id, o.status
FROM users u
FULL OUTER JOIN orders o ON o.user_id = u.id;
```

|name|order_id|status|
|---|---|---|
|Asha|101|PAID|
|Asha|102|REFUNDED|
|Ben|103|PAID|
|Chen|104|PENDING|
|Dia|NULL|NULL|
|NULL|105|PAID|

- **`CROSS JOIN`:** Cartesian product ($M \times N$ rows), useful for pairing dimensions or calendars.

**`report_months`**

|month|
|---|
|2026-11|
|2026-12|

```sql
-- every user paired with every month (4 x 2 = 8 rows), e.g. to build a zero-filled report grid
SELECT u.name, m.month
FROM users u
CROSS JOIN report_months m;
```

|name|month|
|---|---|
|Asha|2026-11|
|Asha|2026-12|
|Ben|2026-11|
|Ben|2026-12|
|Chen|2026-11|
|Chen|2026-12|
|Dia|2026-11|
|Dia|2026-12|

- **Self-Join:** Joining a table to itself using distinct aliases (e.g., `employees e JOIN employees m ON e.manager_id = m.id`).

```sql
-- LEFT JOIN so the top boss (no manager) is not dropped
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

|employee|manager|
|---|---|
|Priya|NULL|
|Raj|Priya|
|Sam|Priya|
|Tina|Raj|

- **Anti-Join:** Finding rows in A with no match in B via `NOT EXISTS` or `LEFT JOIN ... WHERE b.id IS NULL`.

```sql
-- Users who never placed an order (NOT EXISTS form)
SELECT u.name
FROM users u
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

-- Same result (LEFT JOIN form)
SELECT u.name
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;
```

|name|
|---|
|Dia|

### Set Operations

Both queries must have the **same column count** and **compatible types**; column names come from the first query.

**`newsletter_subscribers`**

|email|
|---|
|alice@x.com|
|bob@x.com|
|carol@x.com|

**`app_users`**

|email|
|---|
|bob@x.com|
|carol@x.com|
|dave@x.com|

- **`UNION ALL`:** Appends all rows without deduplication (fast, no sort/hash). Prefer by default.

```sql
SELECT email FROM newsletter_subscribers
UNION ALL
SELECT email FROM app_users;
```

|email|
|---|
|alice@x.com|
|bob@x.com|
|carol@x.com|
|bob@x.com|
|carol@x.com|
|dave@x.com|

- **`UNION`:** Appends rows and removes duplicates via sort/hash (slower).

```sql
SELECT email FROM newsletter_subscribers
UNION
SELECT email FROM app_users;
```

|email|
|---|
|alice@x.com|
|bob@x.com|
|carol@x.com|
|dave@x.com|

- **`INTERSECT` / `EXCEPT`:** Rows present in both / rows in the first query but not the second (deduplicates by default).

```sql
-- Subscribed AND has an app account
SELECT email FROM newsletter_subscribers
INTERSECT
SELECT email FROM app_users;
```

|email|
|---|
|bob@x.com|
|carol@x.com|

```sql
-- Subscribed but NO app account
SELECT email FROM newsletter_subscribers
EXCEPT
SELECT email FROM app_users;
```

|email|
|---|
|alice@x.com|

> [!note] MySQL Differences
> 
> - MySQL does not support `FULL OUTER JOIN`. Emulate it with `LEFT JOIN` + `UNION ALL` + right anti-join (`RIGHT JOIN ... WHERE a.id IS NULL`).
> - MySQL added `INTERSECT` and `EXCEPT` in version **8.0.31**; older MySQL versions require `EXISTS` / `NOT EXISTS`.

```sql
-- FULL OUTER JOIN emulation in MySQL (same result as the FULL OUTER example above)
SELECT u.name, o.id AS order_id, o.status
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
UNION ALL
SELECT u.name, o.id AS order_id, o.status
FROM users u
RIGHT JOIN orders o ON o.user_id = u.id
WHERE u.id IS NULL;        -- right anti-join: only the orphan orders

-- INTERSECT emulation for MySQL < 8.0.31
SELECT DISTINCT s.email
FROM newsletter_subscribers s
WHERE EXISTS (SELECT 1 FROM app_users a WHERE a.email = s.email);

-- EXCEPT emulation for MySQL < 8.0.31
SELECT DISTINCT s.email
FROM newsletter_subscribers s
WHERE NOT EXISTS (SELECT 1 FROM app_users a WHERE a.email = s.email);
```

## 4. Gotchas & Common Mistakes

- **Join Fan-Out (Row Multiplication):** Joining a `users` table to `orders` (1:N) and `payments` (1:N) multiplies rows, causing `SUM(o.amount)` to double-count. **Fix:** Pre-aggregate the many-side in a CTE before joining, or use `COUNT(DISTINCT ...)`.

```sql
-- BAD: Asha has 2 orders x 2 payments = 4 rows, so her order amounts are counted twice
SELECT u.name, SUM(o.amount) AS order_total, SUM(p.amount) AS paid_total
FROM users u
JOIN orders o   ON o.user_id = u.id
JOIN payments p ON p.user_id = u.id
GROUP BY u.name;
```

|name|order_total|paid_total|
|---|---|---|
|Asha|1400|1400|
|Ben|300|300|

Asha's real order total is 500 + 200 = 700, and real paid total is 300 + 400 = 700.

```sql
-- FIX: collapse each many-side to one row per user BEFORE joining
WITH o AS (
  SELECT user_id, SUM(amount) AS order_total
  FROM orders GROUP BY user_id
),
p AS (
  SELECT user_id, SUM(amount) AS paid_total
  FROM payments GROUP BY user_id
)
SELECT u.name, o.order_total, p.paid_total
FROM users u
JOIN o ON o.user_id = u.id
JOIN p ON p.user_id = u.id;
```

|name|order_total|paid_total|
|---|---|---|
|Asha|700|700|
|Ben|300|300|

- **Self-Pair & Mirror Duplicates:** When finding pairs in the same table (`users a JOIN users b ON a.city = b.city`), always add `AND a.id < b.id` to eliminate `(A, A)` and mirrored `(B, A)` pairs.

```sql
-- BAD: 8 rows, includes (Asha, Asha) and both (Asha, Ben) and (Ben, Asha)
SELECT a.name AS user_a, b.name AS user_b
FROM users a
JOIN users b ON a.city = b.city;

-- GOOD: each pair appears exactly once
SELECT a.name AS user_a, b.name AS user_b
FROM users a
JOIN users b ON a.city = b.city AND a.id < b.id;
```

|user_a|user_b|
|---|---|
|Asha|Ben|
|Chen|Dia|

- **`NATURAL JOIN`:** Joins implicitly on all columns sharing the same name—never use it in production because adding a column like `updated_at` to both tables silently breaks queries.

```sql
-- Looks fine today: the only shared column name is `id`... which is NOT the right key here
-- (users.id would be matched against orders.id), so the result is garbage.
SELECT * FROM users NATURAL JOIN orders;

-- Even if the shared column is the right key, adding updated_at to both tables later
-- silently adds "AND users.updated_at = orders.updated_at" and rows vanish.
-- Always write the join explicitly:
SELECT * FROM users u JOIN orders o ON o.user_id = u.id;
```

## 5. 30-Second Interview Answer

> "When using a `LEFT JOIN`, filters on the right table must go in the `ON` clause if you want to preserve unmatched left rows—putting them in `WHERE` filters out the `NULL`s and turns it into an `INNER JOIN`. For multi-table aggregations, I watch out for one-to-many join fan-out and pre-aggregate child tables in CTEs before joining."

## 6. Related Notes

- [[01-Core-SQL-and-Execution-Order]]
- [[02-Joins-Anti-Joins-and-Self-Joins]]