---
tags:
  - topic/query-bank
  - pattern/deduplication
  - db/postgresql
---

# Query Pattern 04: Deduplication & Latest Row Per Group

Fetching the most recent record per entity and safely deleting duplicate rows in PostgreSQL and MySQL.

---

## Tier 1: Must Write Live `#tier/1`

### 1. Customer's Most Recent Order (`ROW_NUMBER` & `DISTINCT ON`) `#tier/1`
Given `orders(id, customer_id, order_date, amount)`, return the full row for each customer's most recent order.

> [!answer]- Solution & Explanation
> A plain `GROUP BY customer_id` with `MAX(order_date)` cannot safely return the corresponding `id` and `amount`. Use `ROW_NUMBER()` with `id DESC` as a deterministic tie-breaker, or PostgreSQL's `DISTINCT ON`.
> ```sql
> -- Standard SQL (PostgreSQL & MySQL 8+)
> WITH ranked AS (
>     SELECT *,
>            ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC, id DESC) AS rn
>     FROM orders
> )
> SELECT * FROM ranked WHERE rn = 1;
>
> -- PostgreSQL-specific shortcut (uses index on (customer_id, order_date DESC, id DESC))
> SELECT DISTINCT ON (customer_id) *
> FROM orders
> ORDER BY customer_id, order_date DESC, id DESC;
> ```

---

### 2. Deduplicating a Table While Keeping the Earliest Row `#tier/1`
Given `events(id, user_id, event_type, created_at)`, delete duplicate rows sharing `(user_id, event_type)`, retaining only the earliest `created_at` (breaking ties by lowest `id`).

> [!answer]- Solution & Explanation
> Always preview with `SELECT` before running `DELETE`.
> ```sql
> -- PostgreSQL
> WITH ranked AS (
>     SELECT id,
>            ROW_NUMBER() OVER (
>                PARTITION BY user_id, event_type
>                ORDER BY created_at ASC, id ASC
>            ) AS rn
>     FROM events
> )
> DELETE FROM events
> WHERE id IN (SELECT id FROM ranked WHERE rn > 1);
>
> -- MySQL 8+
> DELETE e
> FROM events e
> JOIN (
>     SELECT id,
>            ROW_NUMBER() OVER (
>                PARTITION BY user_id, event_type
>                ORDER BY created_at ASC, id ASC
>            ) AS rn
>     FROM events
> ) r ON r.id = e.id
> WHERE r.rn > 1;
> ```
