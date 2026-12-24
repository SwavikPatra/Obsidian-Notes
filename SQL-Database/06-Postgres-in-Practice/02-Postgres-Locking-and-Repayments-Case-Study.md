---
tags:
  - topic/postgresql-locking
  - topic/advisory-locks
  - db/postgresql
---

# PostgreSQL Locking in Practice: `FOR UPDATE` vs Advisory Locks

## 1. The Check-Then-Act Concurrency Problem
A plain `SELECT` acquires no row locks under MVCC. Two concurrent requests executing a read-check-write sequence will both read stale state and double-spend:
```text
Req 1: SELECT balance -> 100 (ok to pay 100)
Req 2: SELECT balance -> 100 (stale read, also ok to pay 100)
Req 1: write -100
Req 2: write -100 -> overpaid!
```

## 2. `SELECT ... FOR UPDATE` vs Advisory Locks
| Dimension | `SELECT ... FOR UPDATE` | Advisory Lock (`pg_advisory_xact_lock`) |
| --- | --- | --- |
| **What It Locks** | Existing physical table rows | App-defined 64-bit integer key in shared RAM |
| **Needs Existing Row?** | **Yes** (cannot lock rows that don't exist yet) | **No** |
| **Enforcement** | Enforced automatically by DB engine | **Cooperative** (all code paths must acquire the same key) |
| **Lifecycle** | Auto-released at `COMMIT` / `ROLLBACK` | `xact` variant auto-releases at `COMMIT` / `ROLLBACK` |
| **Best Fit** | Read-modify-write on a stored row (`wallets.balance`) | Derived balances across tables, once-only jobs, migrations |

### Advisory Lock Variants
- `pg_advisory_xact_lock(key)` — **Preferred:** transaction-scoped, auto-releases on commit/rollback, safe with PgBouncer transaction pooling.
- `pg_try_advisory_xact_lock(key)` — Non-blocking: returns `true` if acquired or `false` immediately.
- `pg_advisory_lock(key)` / `pg_advisory_unlock(key)` — Session-scoped (avoid behind connection poolers; can leak if unlock is skipped).

## 3. Production Case Study: Concurrent Pair Repayments
- **Problem:** In an expense-splitting backend, the owed balance between User A and User B is **derived** dynamically from `split_details` minus confirmed `repayments`—there is **no single balance row** to lock with `FOR UPDATE`. Two concurrent `RecordPaymentChecked` requests could both compute the same remaining balance and record duplicate/overpaid repayments.
- **Solution:** Acquire a deterministic, transaction-scoped advisory lock per user pair before computing the balance:
  ```python
  with conn.transaction():
      # Canonical order-insensitive key: A->B and B->A map to the exact same lock
      u1, u2 = min(user_a, user_b), max(user_a, user_b)
      pair_key = f"{group_id}:{u1}:{u2}"

      cur.execute("SELECT pg_advisory_xact_lock(hashtext(%s))", (pair_key,))

      # Recompute derived balance AFTER acquiring the lock
      remaining = compute_pair_balance(cur, group_id, user_a, user_b)
      if not (0 < amount <= remaining):
          raise InvalidRepaymentAmountError()

      insert_pending_repayment(cur, group_id, user_a, user_b, amount)
  # COMMIT releases the advisory lock; any waiting request proceeds and sees the updated balance
  ```
- **Key Architectural Decisions:**
  - **Order-Insensitive Key (`min`/`max`):** Guarantees `A -> B` and `B -> A` serialize on the same lock.
  - **Group-Scoped Key:** Including `group_id` prevents unrelated groups from contending on the same lock.
  - **Hash Collisions:** `hashtext()` collisions only cause harmless extra waiting, never incorrect data.
  - **Confirm / Reject Endpoints:** Require no advisory lock because they execute a single guarded row update (`UPDATE repayments SET status = 'confirmed' WHERE id = %s AND status = 'pending'`), which PostgreSQL's row lock already serializes.

## 4. Inspecting Live Locks
```sql
SELECT locktype, relation::regclass, mode, granted, pid
FROM pg_locks
WHERE NOT granted OR locktype = 'advisory';
```

## 5. Related Notes
- [[03-Locking-Strategies-and-Deadlocks]]
- [[02-My-Project-Stories]]
