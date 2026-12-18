---
tags:
  - topic/database-objects
  - topic/migrations
  - topic/soft-delete
  - db/postgresql
---

# Views, Procedures, Triggers, Soft Deletes & Migrations

## 1. One-Line Definition
Database objects (`VIEW`, `MATERIALIZED VIEW`, `PROCEDURE`, `TRIGGER`) encapsulate queries and automation inside the engine, while safe DDL migrations and partial-index soft deletes protect live production traffic.

## 2. Why It Matters
Backend engineers at 1.5 YOE are routinely asked how to add columns without locking production tables, implement soft deletes without breaking `UNIQUE` constraints, and trade off triggers vs application code.

## 3. How It Works

### Views vs Materialized Views
- **View:** A saved `SELECT` alias storing no data; recomputes on every query. Great for hiding complex joins or restricting column/row visibility.
- **Materialized View:** Physically stores the query result on disk for fast analytical reads, at the cost of staleness. Refresh in PostgreSQL without blocking readers via:
  ```sql
  REFRESH MATERIALIZED VIEW CONCURRENTLY daily_revenue_mv; -- requires a UNIQUE index on the MV
  ```

### Stored Procedures, Functions & Triggers
- **Function (UDF):** Must return a value, can be invoked inside `SELECT`, and should avoid side effects.
- **Stored Procedure:** Invoked via `CALL`, can manage transactions (`COMMIT`/`ROLLBACK`), and executes multi-step DB work in one round trip.
- **Trigger:** Fires automatically `BEFORE`/`AFTER` `INSERT`/`UPDATE`/`DELETE` (useful for immutable audit logs). **Drawbacks:** Hidden business logic invisible in application code/git diffs, harder debugging, and per-row write overhead.

### Soft Deletes Without Breaking `UNIQUE`
Marking `deleted_at TIMESTAMPTZ NULL` instead of `DELETE` preserves audit history, but a plain `UNIQUE(email)` blocks re-registering a soft-deleted email. Fix with a **partial unique index**:
```sql
CREATE UNIQUE INDEX uq_users_email_active
ON users (email)
WHERE deleted_at IS NULL;
```

### Zero-Downtime Production Migrations (`ALTER TABLE`)
Adding a column or constraint to a 100M-row table can acquire an `ACCESS EXCLUSIVE` lock, queuing all reads and writes behind it.
1. **Set `lock_timeout`:** `SET lock_timeout = '2s';` so the migration fails fast instead of blocking live traffic.
2. **Add Nullable Column First:** In PostgreSQL 11+, adding a column that is nullable or has a constant `DEFAULT` is an instant metadata-only operation.
3. **Backfill in Small Batches:** Update rows in chunks of 5,000–10,000 in separate short transactions.
4. **Add Constraints Without Full-Table Locks:**
   ```sql
   ALTER TABLE orders ADD CONSTRAINT chk_amt CHECK (amount >= 0) NOT VALID; -- fast metadata lock
   ALTER TABLE orders VALIDATE CONSTRAINT chk_amt; -- scans table without blocking writes
   ```
5. **Create Indexes Online:** Always use `CREATE INDEX CONCURRENTLY ...` (cannot run inside a transaction block).

> [!note] MySQL Differences
> - MySQL has no native materialized views (emulate via summary tables + scheduled jobs) and no partial indexes (use composite `(email, deleted_at)` or generated columns).
> - MySQL 8 supports `ALGORITHM=INSTANT` for adding columns; for complex schema changes on huge tables, tools like `gh-ost` or `pt-online-schema-change` are used.

## 4. Gotchas & Common Mistakes
- **Overusing Triggers for Core Business Logic:** Keep domain rules in backend services where they can be unit-tested and versioned; reserve triggers for narrow audit logging.
- **Running `CREATE INDEX` Without `CONCURRENTLY`:** Standard `CREATE INDEX` blocks all writes on the table until the build finishes.

## 5. 30-Second Interview Answer
> "I use regular views for access abstraction and materialized views with `REFRESH CONCURRENTLY` for expensive, slightly stale dashboards. For production migrations on large tables, I set a short `lock_timeout`, add columns as nullable first, backfill in small batches, build indexes with `CONCURRENTLY`, and add constraints as `NOT VALID` before validating so writes are never blocked."

## 6. Related Notes
- [[02-Keys-Constraints-and-Data-Types]]
- [[04-Schema-Design-Scenarios]]
