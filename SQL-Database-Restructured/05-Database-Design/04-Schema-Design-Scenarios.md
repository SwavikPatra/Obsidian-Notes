---
tags:
  - topic/schema-design
  - db/postgresql
---

# Schema Design Scenarios (6-Step Framework)

## 1. The 6-Step Interview Approach
1. **Clarify requirements:** Scale (rows/QPS), read-vs-write ratio, and critical access patterns.
2. **Identify core entities** and attributes.
3. **Define relationships** (`1:1`, `1:N`, `M:N` junction tables) and foreign keys.
4. **Pick keys, constraints & types** (`BIGINT`/`UUIDv7`, `NUMERIC` for money, `TIMESTAMPTZ`, `CHECK`, `UNIQUE`).
5. **Add targeted indexes** matching your main query predicates and sort orders.
6. **Discuss scale & edge cases:** Historical snapshots, audit logs, soft deletes, concurrency, and partitioning.

---

## 2. Six Core Backend Schema Sketches

### Scenario 1: E-Commerce Store
```sql
users       (id PK, email UNIQUE, name, created_at)
addresses   (id PK, user_id FK, line1, city, country, is_default)
categories  (id PK, name, parent_id FK NULL)
products    (id PK, category_id FK, name, price NUMERIC(12,2), stock INT CHECK (stock >= 0))
orders      (id PK, user_id FK, shipping_address_id FK, status, total NUMERIC(12,2), created_at)
order_items (order_id FK, product_id FK, quantity INT CHECK (quantity > 0),
             unit_price NUMERIC(12,2), PRIMARY KEY (order_id, product_id))
payments    (id PK, order_id FK, amount NUMERIC(12,2), method, status, paid_at)
-- Indexes: orders(user_id, created_at DESC), order_items(product_id), products(category_id)
```
- **Key Points:** Store `unit_price` in `order_items` (prices change over time); decrement stock atomically (`UPDATE products SET stock = stock - :qty WHERE id = :id AND stock >= :qty`); partition `orders` by month at 100M+ rows.

### Scenario 2: Library Management System
```sql
books        (id PK, isbn UNIQUE, title, author)
copies       (id PK, book_id FK, barcode UNIQUE, condition)
members      (id PK, name, email UNIQUE, joined_on)
loans        (id PK, copy_id FK, member_id FK, loaned_at, due_date, returned_at NULL)
reservations (id PK, book_id FK, member_id FK, reserved_at, status)
CREATE UNIQUE INDEX uq_open_loan ON loans (copy_id) WHERE returned_at IS NULL;
```
- **Key Points:** Separate abstract `books` (titles) from physical `copies` (items lent out); the partial unique index prevents lending the same physical copy twice simultaneously.

### Scenario 3: Ride-Hailing / Food Delivery
```sql
users               (id PK, name, phone UNIQUE)
drivers             (id PK, user_id FK, vehicle, status)
trips               (id PK, rider_id FK, driver_id FK NULL, pickup_geo, dropoff_geo, status, fare NUMERIC(10,2), requested_at)
trip_status_history (id PK, trip_id FK, status, changed_at)
driver_locations    (driver_id PK, lat, lon, updated_at)
```
- **Key Points:** Append-only `trip_status_history` preserves audit timestamps; use PostGIS/GiST spatial indexes for nearby driver search; keep ultra-hot GPS pings in Redis and flush periodically to SQL.

### Scenario 4: Social Media (Follows, Posts & Likes)
```sql
users    (id PK, username UNIQUE, created_at)
posts    (id PK, user_id FK, body, created_at, like_count INT DEFAULT 0)
follows  (follower_id FK, following_id FK, created_at, PRIMARY KEY (follower_id, following_id),
          CHECK (follower_id <> following_id))
likes    (user_id FK, post_id FK, created_at, PRIMARY KEY (user_id, post_id))
comments (id PK, post_id FK, user_id FK, body, created_at)
-- Indexes: follows(following_id), posts(user_id, created_at DESC), likes(post_id)
```
- **Key Points:** Composite PKs prevent duplicate follows/likes; `follows(following_id)` serves "who follows X"; denormalized `like_count` avoids `COUNT(*)` scans on viral posts.

### Scenario 5: Double-Entry Banking Ledger
```sql
accounts       (id PK, owner_id FK, currency CHAR(3), created_at)
transactions   (id PK, description, idempotency_key UNIQUE, created_at)
ledger_entries (id PK, transaction_id FK, account_id FK, amount NUMERIC(18,2), direction CHAR(1) CHECK (direction IN ('D','C')))
```
- **Key Points:** Every transaction creates balanced debit (`'D'`) and credit (`'C'`) entries; rows are **immutable** (corrections are reversing entries); `idempotency_key` makes retries safe; lock accounts in deterministic ID order.

### Scenario 6: URL Shortener
```sql
urls   (id BIGINT GENERATED ALWAYS AS IDENTITY PK, short_code VARCHAR(10) UNIQUE NOT NULL,
        long_url TEXT NOT NULL, user_id BIGINT NULL, created_at TIMESTAMPTZ, expires_at TIMESTAMPTZ NULL)
clicks (id BIGINT GENERATED ALWAYS AS IDENTITY PK, url_id BIGINT FK, clicked_at TIMESTAMPTZ, referrer TEXT, country CHAR(2))
```
- **Key Points:** Base62-encode sequential IDs for collision-free short codes; cache hot `short_code -> long_url` lookups in Redis (cache-aside); ingest high-volume `clicks` asynchronously via a queue and partition by date.

## 3. Related Notes
- [[01-Normalization-and-ER-Modeling]]
- [[02-Keys-Constraints-and-Data-Types]]
