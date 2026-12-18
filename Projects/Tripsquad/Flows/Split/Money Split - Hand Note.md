# Money Split: Hand Note (read before the interview)

## Pitch (30 sec)

Splitwise-style group expenses. One member pays, participants owe shares. I **don't store who owes whom**. I store facts (expenses + confirmed repayments) and **derive balances with SQL on demand**. Repayments go pending → confirmed/rejected, and the **receiver confirms**. Concurrent payments are made safe with a **Postgres advisory lock per user pair**.

## Stack (1 line)

Go + Gin, raw SQL, Postgres. Handler → Service → Repository. Transactions and locks live in the repository.

## Data (3 tables)

- `splits`: one row per expense (payer, amount)
- `split_details`: one row per participant share, `UNIQUE(split_id, user_id)`
- `repay`: payer, receiver, amount, status (pending / confirmed / rejected)

## Derived balance

```
a owes b = a's shares in b's expenses − b's shares in a's expenses
           − confirmed a→b + confirmed b→a
```

- Only **confirmed** counts: nobody lowers their own debt by typing a payment.
- Negative = direction flips (overpay). Valid state.
- Gain: one source of truth, no drift. Cost: recompute per read, no payment→expense link.
- Scaling: composite indexes first (`splits(group_id, paid_by)`, `split_details(user_id, split_id)`, `repay(group_id, status, payer, receiver)`), then a **derived** cache. Never a second source of truth.
- Not debt minimization; nets per pair only.

## The 5 hotspots (problem → fix → why not)

**1. Create expense: half-written expense** Split inserted, a detail insert fails → orphan expense, wrong balances. Fix: one transaction, `defer tx.Rollback()`. Not: no tx (orphans), app validation (can't catch DB failure), SERIALIZABLE (isolation ≠ atomicity).

**2. Record payment: check-then-act race (signature story)** Balance 100, T1 and T2 both read 100 (MVCC, READ COMMITTED), both pass 80 ≤ 100, both insert. Fix: in one tx, `pg_advisory_xact_lock(hashtext(group:sortedA:sortedB))` → read balance → validate → insert pending.

- Sorted IDs: A→B and B→A share one lock.
- `xact` not session: auto-release on commit/rollback.
- Lock on `tx` not `db`: locks are per connection; pool may switch connections.
- Lock before the read. Not: FOR UPDATE (balance is an aggregate, no row), SERIALIZABLE (retries), table lock (global bottleneck), in-process mutex (fails with 2 instances), unique constraint (can't express a sum rule). ⚠ **Honest gap:** the check counts only confirmed rows, so the lock serializes but doesn't _reserve_. Second pending 80 still passes. Fix: subtract payer's pending claims from available balance.

**3. Confirm / reject: double processing** `UPDATE repay SET status='confirmed' WHERE id=$1 AND status='pending'`, 0 rows → 409. Atomic compare-and-set; the second UPDATE re-checks WHERE after the first commits. Confirm does **not** re-check the amount (overpay is valid). Not: SELECT then UPDATE (the race itself), FOR UPDATE first (extra round trip), Go mutex (single process).

**4. Add member: lost update** Read n shares → compute n+1 → delete + re-insert. Two concurrent adds overwrite each other. Fix: `SELECT ... FROM splits WHERE id=$1 FOR UPDATE` first, then recompute. `UNIQUE` is the backstop. Not: version column (extra column + retries), UNIQUE alone (stops duplicates, not lost update).

**5. Activity log: non-atomic audit** Separate tx, failures only logged. **Money correctness beats audit completeness.** Not: same tx (audit failure would roll back a valid payment), outbox (worker + eventual consistency, only if audit becomes critical).

**Deadlocks:** none. No transaction ever holds two locks at once.

## Money

Go `int64` paise, Postgres `BIGINT`; wire format stays in major units and is parsed as raw text (no float conversion, >2 decimals → 400). 1000 / 3 → **334, 333, 333 paise** (remainder to first participant by creation order), so shares always sum exactly. Percentages are integer hundredths, rounded on `DECIMAL(5,2)` read-back via `PercentFromFloat`. Settlement netting is exact integer math.

## Bugs I know (and the fix)

1. Record payment reserves nothing: the check counts only confirmed rows, so two pending claims can both pass and both confirm. Fix: subtract the payer's pending claims for that pair.
2. Add member wipes `was_added_later`, regenerates IDs. Update in place.

## Gaps (name 2–3, not all)

- **Tests cover the math, not the flows.** `money_test.go`, `split_math_test.go`, `split_repository_money_test.go` exist; next is N parallel payments against a real Postgres.
- No idempotency key (double-tap → two pending rows).
- No pagination; no update/delete expense.

## Rapid answers

- Receiver never confirms? Stays pending, no effect. Add expiry/reminders.
- Server crashes mid-tx? Postgres rolls back, releases the xact lock.
- Double tap? Two pending rows. Idempotency key + UNIQUE fixes it. (Confirm doesn't re-check, so don't claim balance checks stop it.)
- Member leaves with debt? Rows still count. Block leave while balance ≠ 0.
- Payer not a participant? Allowed; others owe the payer.
- What differently? Idempotency keys, pending-aware balance check, tests alongside code, cursor pagination.