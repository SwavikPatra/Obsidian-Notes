---
tags:
  - topic/query-bank
  - pattern/dml-pagination
  - db/postgresql
---

# Query Pattern 07: Pagination, Upserts & Batch DML

Production backend patterns: keyset pagination, idempotent upserts, joined updates, and lock-safe bulk deletes.

---

## Tier 1: Must Write Live `#tier/1`

### 1. Keyset (Seek) Pagination vs `OFFSET` Pagination `#tier/1`
Implement page 5 (20 items/page) of `posts(id, created_at, title)` newest-first using `OFFSET`, then rewrite with keyset pagination and explain performance at page 50,000.

> [!answer]- Solution & Explanation
> At page 50,000, `OFFSET 999980` forces PostgreSQL to fetch and discard ~1 million rows and causes rows to shift/duplicate when new posts are inserted. Keyset pagination seeks directly into the composite index `(created_at DESC, id DESC)` in $O(\log N)$ time.
> ```sql
> -- Offset pagination (degrades linearly with depth)
> SELECT id, created_at, title
> FROM posts
> ORDER BY created_at DESC, id DESC
> LIMIT 20 OFFSET 80;
>
> -- Keyset pagination (constant speed at any page depth)
> SELECT id, created_at, title
> FROM posts
> WHERE (created_at, id) < (:last_created_at, :last_id)
> ORDER BY created_at DESC, id DESC
> LIMIT 20;
> -- Supporting index: CREATE INDEX idx_posts_feed ON posts (created_at DESC, id DESC);
> ```

---

### 2. Idempotent Upsert (`ON CONFLICT`) `#tier/1`
Write an upsert for `user_settings(user_id, setting_key, setting_val)` in PostgreSQL and MySQL.

> [!answer]- Solution & Explanation
> Requires a `UNIQUE` or `PRIMARY KEY` constraint on `(user_id, setting_key)`.
> ```sql
> -- PostgreSQL
> INSERT INTO user_settings (user_id, setting_key, setting_val)
> VALUES (1, 'theme', 'dark')
> ON CONFLICT (user_id, setting_key)
> DO UPDATE SET setting_val = EXCLUDED.setting_val;
>
> -- MySQL
> INSERT INTO user_settings (user_id, setting_key, setting_val)
> VALUES (1, 'theme', 'dark')
> ON DUPLICATE KEY UPDATE setting_val = VALUES(setting_val);
> ```

---

### 3. `UPDATE` with a Join (`UPDATE ... FROM`) `#tier/1`
Update `orders.status` to `'VIP'` for all orders belonging to customers whose lifetime spend exceeds `$10,000`.

> [!answer]- Solution & Explanation
> ```sql
> -- PostgreSQL
> UPDATE orders o
> SET status = 'VIP'
> FROM (
>     SELECT customer_id
>     FROM orders
>     GROUP BY customer_id
>     HAVING SUM(total_amount) > 10000
> ) v
> WHERE o.customer_id = v.customer_id;
>
> -- MySQL
> UPDATE orders o
> JOIN (
>     SELECT customer_id
>     FROM orders
>     GROUP BY customer_id
>     HAVING SUM(total_amount) > 10000
> ) v ON o.customer_id = v.customer_id
> SET o.status = 'VIP';
> ```

---

## Tier 2: Should Know `#tier/2`

### 4. Deleting 50 Million Old Rows Without Long Locks `#tier/2`
How do you delete 50 million expired rows from a live production table without causing lock contention, replication lag, or WAL spikes?

> [!answer]- Solution & Explanation
> Delete in small, indexed batches inside short transactions with a brief sleep between iterations, then run `VACUUM` (or drop partitions if partitioned by date).
> ```sql
> -- PostgreSQL batch loop (repeat until 0 rows affected)
> DELETE FROM events
> WHERE id IN (
>     SELECT id FROM events
>     WHERE created_at < '2025-01-01'
>     ORDER BY id
>     LIMIT 10000
> );
>
> -- MySQL batch loop
> DELETE FROM events WHERE created_at < '2025-01-01' LIMIT 10000;
> ```
