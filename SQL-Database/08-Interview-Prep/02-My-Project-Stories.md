---
tags:
  - topic/interview-prep
  - type/project-stories
  - db/postgresql
---

# My Backend Project Stories (STAR & Technical Pitches)

Use these concrete engineering stories whenever an interviewer asks: *"Tell me about a concurrency bug, a race condition, or a slow query you fixed in production."*

---

## Story 1: Preventing Double-Spend Race Conditions with PostgreSQL Advisory Locks
- **Context:** In an expense-splitting backend, users record repayments against group splits. The remaining balance owed between User A and User B is **derived dynamically** by aggregating `split_details` minus confirmed `repayments`—meaning there was no single `balances` row to lock with `SELECT ... FOR UPDATE`.
- **Problem:** Under concurrent requests, two simultaneous `RecordPaymentChecked` API calls could both read the same derived balance before either inserted a pending repayment, allowing an overpayment race condition.
- **Action:**
  1. Wrapped the check-and-insert flow inside an explicit database transaction.
  2. Acquired a transaction-scoped advisory lock using a canonical, order-insensitive key: `pg_advisory_xact_lock(hashtext(group_id + ':' + min(userA, userB) + ':' + max(userA, userB)))`.
  3. Recomputed the derived balance *after* acquiring the lock, validated `0 < amount <= balance`, and inserted the pending repayment.
  4. Kept the confirm/reject endpoints lock-free at the advisory level by using single guarded row updates (`UPDATE repayments SET status = 'confirmed' WHERE id = $1 AND status = 'pending'`).
- **Result & Trade-offs:** Eliminated concurrent overpayments with zero lock leaks (since `xact` locks auto-release on `COMMIT`/`ROLLBACK` and work cleanly with connection poolers), while scoping locks by `group_id` so unrelated groups never block each other.

**30-Second Spoken Pitch:**
> "In an expense-splitting service, pair balances were derived from split history rather than stored in a single row, so `FOR UPDATE` had no row to lock. To stop two concurrent repayment requests from overpaying, I used a transaction-scoped PostgreSQL advisory lock keyed on `group_id` plus the sorted pair of user IDs. Any second request waits, recomputes the fresh balance after commit, and gets rejected if the debt is already settled."

---

## Story 2: Eliminating Page-Read Bottlenecks with Composite Covering Indexes
- **Context:** Querying user order history filtered by `user_id` and `status` sorted by `created_at DESC` was causing high latency and disk reads as table volume grew toward 1M+ rows.
- **Problem:** `EXPLAIN (ANALYZE, BUFFERS)` showed a `Seq Scan` touching over 7,600 8 KB pages (~20 ms) and discarding >99% of rows via `Rows Removed by Filter`.
- **Action:**
  1. Designed a composite covering index following the **Equality → Range/Sort → `INCLUDE`** rule: `CREATE INDEX CONCURRENTLY idx_orders_user_status_created ON orders (user_id, status, created_at DESC) INCLUDE (total_amount)`.
  2. Replaced `SELECT *` with explicit columns and switched deep `OFFSET` pagination to keyset pagination `WHERE (created_at, id) < ($1, $2)`.
- **Result:** Reduced buffers touched from 7,616 pages down to 18 pages (~0.08 ms, ~250x faster) and eliminated the in-memory `Sort` node completely.
