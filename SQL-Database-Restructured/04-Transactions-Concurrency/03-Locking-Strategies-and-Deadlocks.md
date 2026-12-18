---
tags:
  - topic/locking
  - topic/deadlocks
  - db/postgresql
---
---

tags:

- topic/locking
- topic/deadlocks
- topic/concurrency
- topic/saga
- topic/idempotency
- db/postgresql

---

# Locking Strategies, Deadlocks, Sagas & Idempotency

## 1. The Problem: Lost Updates

Two requests read the same value, both compute a new one, and both write back. The second write silently overwrites the first.

```
Stock = 1
T1 reads 1   T2 reads 1
T1 writes 0  T2 writes 0   -> two buyers got the last item
```

Every strategy below is a different way of making "read, decide, write" behave as if it happened one request at a time. They differ in _when_ they make others wait (or fail).

## 2. The Strategies (simplest first)

### 2.1 Atomic SQL statement

Put the check and the change in **one** statement. The database computes from the row's _current_ value, and the row lock queues concurrent writers.

```sql
UPDATE inventory
SET stock = stock - 1              -- uses the latest committed value, inside the DB
WHERE product_id = 101 AND stock > 0;  -- the check lives in the same statement
-- rows_affected == 1 -> success; 0 -> condition failed (e.g. sold out)
```

- Safe because of two things together: the row lock + computing from the current value (not a number you read into app code earlier).
- Limit: the whole rule must fit in one statement on one row. No app-side logic in the middle.

**Why it is safe with no explicit lock:** a plain `UPDATE` already takes the row lock. If two run at once, the second waits for the first to commit, then (in READ COMMITTED) re-checks its `WHERE` against the new row version. With 1 ticket left, the winner sets stock to 0, and the loser wakes up, sees `stock = 0`, matches no row, and gets `rows_affected == 0`.

**Use it when:** counters, stock, balances, "claim this if still available". Anything where the decision can be written in SQL.

### 2.2 Pessimistic locking (`SELECT ... FOR UPDATE`)

Lock the row when you read it, so nobody can change it until you commit. Use when you must read, run app-side logic, then write.

```sql
BEGIN;
SELECT balance FROM wallets WHERE user_id = 42 FOR UPDATE;  -- lock taken here
-- app code decides what to do
UPDATE wallets SET balance = balance - 100 WHERE user_id = 42;
COMMIT;                                                      -- lock released here
```

- Blocks other writers and other locking reads. Plain `SELECT`s still read the old snapshot (MVCC), they don't wait.
- Holds the lock for the whole transaction, so keep it short and make no network calls inside.

**Modifiers on `FOR UPDATE`** (they only change what happens when the row is already locked):

- default: wait for the lock
- `SKIP LOCKED`: skip locked rows. Standard for multi-worker job queues, so each worker grabs a different job.
- `NOWAIT`: fail immediately with an error.

```sql
WITH next_job AS (
    SELECT id FROM jobs
    WHERE status = 'queued'
    ORDER BY created_at
    LIMIT 1
    FOR UPDATE SKIP LOCKED
)
UPDATE jobs j SET status = 'running', started_at = now()
FROM next_job WHERE j.id = next_job.id
RETURNING j.*;
```

### 2.2.1 `UPDATE` vs `SELECT ... FOR UPDATE`: same lock, different job

Both take the same row lock. The difference is **what you get back while holding it**:

- `UPDATE` locks and writes in one shot. The decision lives **inside the SQL**.
- `SELECT ... FOR UPDATE` locks and **hands you the value**, so the decision can live **in your code**. The lock extends backwards to cover the read, so the whole read, decide, write sequence is protected.

Ticket example, 1 ticket left, two users click buy at the same time:

```python
# WITHOUT FOR UPDATE: lost update / oversell
stock = db.query("SELECT stock FROM tickets WHERE id = 1")   # A and B both read 1
if stock > 0:                                                # both pass the check
    db.execute("UPDATE tickets SET stock = %s WHERE id = 1", (stock - 1,))
    # both write 0 -> two people got the last ticket
```

```python
# WITH FOR UPDATE: B waits at the SELECT
stock = db.query("SELECT stock FROM tickets WHERE id = 1 FOR UPDATE")
# A gets the lock, reads 1. B blocks here until A commits.
if stock > 0:
    db.execute("UPDATE tickets SET stock = %s WHERE id = 1", (stock - 1,))
# A commits -> B wakes up, re-reads stock = 0, fails the check. No oversell.
```

```sql
-- If the decision fits in SQL, skip FOR UPDATE entirely:
UPDATE tickets SET stock = stock - 1 WHERE id = 1 AND stock > 0;
-- 0 rows affected = sold out
```

**When to use which:**

|Situation|Use|
|---|---|
|Rule fits in one statement (`stock > 0`, `balance >= x`)|Atomic `UPDATE`|
|Need to read, run app logic (rules, calculations), then write, work in between is short and DB-only|`SELECT ... FOR UPDATE`|
|Only need the value for display|Plain `SELECT` (no lock needed)|

`FOR UPDATE` is not "needed because you get the value back", it is needed because you get the value back **and then make a decision SQL can't easily express**.

### 2.3 Advisory locks (application-defined key)

A lock on a _name you invent_, not on a row. Use when there is no single row to lock: the row doesn't exist yet (prevent duplicate creation), or the invariant spans multiple rows or tables.

```sql
BEGIN;
SELECT pg_advisory_xact_lock(hashtext('group_1:userA:userB'));  -- waits if someone holds this key
-- check-then-insert / compute derived state safely
COMMIT;  -- auto-released on COMMIT or ROLLBACK
```

- The DB doesn't know what the key means. It only works if every code path uses the same key.
- Use the `xact` version. Session-level `pg_advisory_lock()` can leak behind a connection pooler (e.g. PgBouncer in transaction mode).

### 2.4 Optimistic locking (`version` column)

Don't lock. Read the row with its version, do your work, and at write time only succeed if the version is unchanged.

```sql
UPDATE articles
SET body = :new_body, version = version + 1
WHERE id = :id AND version = :expected_version;
-- rows_affected == 0 -> someone edited first: re-read and retry
```

- Nothing is held while the user thinks, so it suits low-contention edits (profiles, documents).
- Under high contention you burn retries, and pessimistic locking wins.
- This is the answer when you **can't hold a transaction open** across requests (see 3).

## 3. Lock Scope: the Transaction, Not the Request

A row lock lives until `COMMIT` or `ROLLBACK` on that connection. It is released the moment the transaction ends.

- **Both statements inside one `BEGIN ... COMMIT`:** the lock covers them. Works.
- **SELECT in HTTP request 1, UPDATE in HTTP request 2:** the lock died with request 1's transaction. Anyone can sneak in between, so the oversell bug is back. A lock can't span requests.
- **External API call (payment gateway, email) between SELECT and UPDATE:** technically works, but it is a trap. The row stays locked while you wait on a slow network, everyone else queues behind you, and your DB connection stays pinned.

**What the user sees while browsing:** a plain `SELECT` never blocks (MVCC), and no lock is held while someone stares at a product page. Both users see "1 left". Locks only exist inside the short checkout transaction. Both click buy, one wins, the loser gets "sold out".

## 4. Deadlocks

A deadlock is a circular wait: T1 holds A and wants B, T2 holds B and wants A.

- **Engine behaviour:** Postgres detects it (after `deadlock_timeout`, default 1s), kills one transaction with error `40P01`, and lets the other continue. The app should catch `40P01` and retry.
- **Prevention rule:** always acquire locks in the **same global order** on every code path (e.g. ascending ID), and keep transactions short.

```python
def transfer(conn, from_id, to_id, amount):
    first, second = sorted((from_id, to_id))   # order by ID, not by sender/receiver
    with conn.transaction():
        conn.execute("SELECT 1 FROM accounts WHERE id = %s FOR UPDATE", (first,))
        conn.execute("SELECT 1 FROM accounts WHERE id = %s FOR UPDATE", (second,))
        conn.execute("UPDATE accounts SET balance = balance - %s WHERE id = %s", (amount, from_id))
        conn.execute("UPDATE accounts SET balance = balance + %s WHERE id = %s", (amount, to_id))
```

- Locking in two explicit statements is the bulletproof version. `ORDER BY id FOR UPDATE` in one query is the common pattern, but lock acquisition order isn't strictly guaranteed by every query plan.
- Same rule as locking two mutexes in a fixed order in Go.

## 5. Reserve First, Pay Second (don't lock across a payment call)

Problem: checkout needs an external payment call, and you must not hold a DB lock during it.

Solution: **reserve, then pay**.

1. Atomic `UPDATE` claims the item (stock - 1, or seat marked `held`). Lock released immediately.
2. Call the payment API with **no lock held**.
3. Payment fails or times out: release the item (add stock back). Or let the hold **expire** after N minutes, which is the "held in your cart" behaviour on real sites.

### Hold hoarding (abuse)

Holds can be abused: an attacker (or bot) keeps re-holding the same seats and the show runs half empty. Cheap defences, none perfect:

- Cap active holds per **logged-in user** (not just per IP), e.g. 1 session, max 6 seats.
- Cooldown after an expired hold: can't instantly re-grab the same seat.
- No TTL extension once the countdown starts. Shorter holds for hot shows.
- Rate limit + CAPTCHA on the hold endpoint.
- Tie the hold to a payment attempt once the user reaches the payment step.

You can't make it impossible, only expensive. It's a tradeoff between friction for real users and protection.

## 6. Saga Pattern

A multi-step process across services (reserve seat, charge card, send ticket) where **each step is its own small local transaction** and each step has a **compensating action** that undoes it if a later step fails. No giant lock across services.

Analogy: booking a holiday. If the car rental fails, you cancel the hotel and the flight instead of freezing all three until everyone agrees.

### Two flavours: who decides what happens next?

|Flavour|How it works|Pros|Cons|
|---|---|---|---|
|**Choreography**|No boss. Each service does its step and publishes an event; the next service reacts. `SeatReserved` triggers payment, `PaymentFailed` triggers seat release.|Simple for 2-3 steps, no central component|Flow is scattered, hard to see the whole picture, debugging "why is this order stuck?" is detective work|
|**Orchestration**|One coordinator holds the whole script and tells each service what to do, and what to undo on failure.|Flow lives in one place, easy to follow and monitor|Extra component; must not become a bottleneck or single point of failure|

```python
# Orchestrator sketch: each step is paired with its undo
steps = [(reserve_seat, release_seat), (charge_card, refund_card), (send_ticket, None)]
done = []
for action, undo in steps:
    try:
        action()
        done.append(undo)
    except Exception:
        for u in reversed(done):   # compensate in reverse order (last done, first undone)
            if u:
                u()
        break
```

### Traps

- **Compensation is not rollback.** A refund doesn't erase the charge, it adds a new opposite transaction. The customer may briefly see the charge. Sagas are **not isolated** like a DB transaction.
- **Compensating steps must be idempotent** (safe to run twice), because retries happen. See 7.

**When needed:** a business flow spans several services/DBs, so one DB transaction can't cover it. If everything is in one Postgres transaction, you don't need a Saga.

Name to look up later (advanced): **outbox pattern**, for surviving a crash between "DB write" and "publish event".

## 7. Idempotency (same request twice = same effect as once)

Why it matters: networks time out, clients retry. Without it, a retry after a lost response charges the customer twice.

### How it works

1. **The client generates the key** (UUID), once per _intent_ ("pay for order X"), and sends the same key on every retry. If the server generated it and the first response got lost, the client would have nothing to retry with. (Stripe's `Idempotency-Key` header works this way.)
2. **Claim the key atomically.** `SELECT` then `INSERT` is broken: two simultaneous retries both see "no key" and both charge (same race as the oversell bug). Let a **unique constraint** pick the winner.
3. **Store the response**, so a retry gets the same answer as the original.

```python
# idempotency_keys.key has a UNIQUE constraint, so only one insert can win
cur.execute(
    "INSERT INTO idempotency_keys (key, status) VALUES (%s, 'in_progress') "
    "ON CONFLICT (key) DO NOTHING",
    (key,),
)
if cur.rowcount == 0:
    # Key already claimed: return the saved result, don't charge again
    return load_saved_response(key)

result = charge_card()        # only the winner reaches here
save_response(key, result)    # mark 'done' and store the response for future retries
```

- Key can live as a **unique column on the payment table** (simple) or in a **separate table** (common).
- `status` matters: a retry that arrives while the first attempt is still `in_progress` should wait or return "processing".

### What a retry does

- First attempt **actually succeeded** (response lost on a flaky network): backend finds the key, returns the saved result. Nobody is charged twice.
- First attempt **died before reaching the gateway**: backend can safely resume the same payment.

### Reuse the key or make a new one?

- **Reuse** for "I'm not sure what happened" failures: timeouts, network errors.
- **New key** when it's a new intent: card clearly **declined**, user switches card, user changes the amount. Reusing the old key would replay the saved decline forever.

## 8. Gotchas

- `FOR UPDATE` does **not** block plain `SELECT`s (MVCC).
- Reading a value in app code and then writing `SET stock = 5` brings back the lost update, even inside a transaction at the default isolation level.
- `SKIP LOCKED` and `NOWAIT` are modifiers of `FOR UPDATE`, not separate lock types.
- Never make external calls (HTTP, queues) while holding row locks.
- A lock can't span two HTTP requests. The transaction can't either.
- Idempotency check-then-insert has the same race as check-then-write. Use a unique constraint.
- Compensation (refund, release seat) is a new transaction, not an undo of the old one.

## 9. Comparison

|Strategy|Blocks others?|Needs an existing row?|Best for|Weakness|
|---|---|---|---|---|
|Atomic `UPDATE`|Briefly (row lock during the statement)|Yes (single row)|Counters, stock, simple conditional updates|Whole rule must fit in one statement|
|`FOR UPDATE`|Yes, until commit|Yes|Read, compute in app, write (short, DB-only work)|Longer lock hold, deadlock risk|
|`FOR UPDATE SKIP LOCKED`|No, skips locked rows|Yes|Job queues with many workers|Skipped rows may be processed out of order|
|`FOR UPDATE NOWAIT`|No, fails fast|Yes|"Try now or error out" flows|App must handle the error|
|Advisory lock|Yes, on the key only|No|Rows that don't exist yet, multi-row or multi-table invariants|Only works if everyone uses the same key|
|Optimistic (`version`)|No|Yes|Low-contention edits, anything spanning requests or user think-time|Retries pile up under contention|
|Reserve + expiry|No (short claim, then hold)|Yes|Checkout with an external payment call|Hold hoarding needs abuse defences|
|Saga|No cross-service lock|n/a|Multi-service flows with undo steps|Not isolated; compensations must be idempotent|
|Idempotency key|Only on the key insert|n/a|Safe retries on payments and other side effects|Needs key storage and response replay|

**Rule of thumb:** try atomic first, then `FOR UPDATE`, then advisory lock. Use optimistic when holding a lock across user think-time or requests is unacceptable. Use reserve-then-pay when an external call is in the middle, a Saga when the flow spans services, and idempotency keys on anything that can be retried.

## 10. 30-Second Interview Answer

> "To prevent lost updates I pick the simplest tool that fits: a single atomic `UPDATE ... WHERE` when the rule fits in one statement; `SELECT ... FOR UPDATE` when I need to read, compute in app code, and write inside one short transaction; an advisory lock when there's no single row to lock; and optimistic versioning when I can't hold a lock across requests or user think-time. For checkout with an external payment call I reserve the item first with an atomic update, then pay with no lock held, with an expiry on the hold. Across services I use a Saga with compensating actions, and I put an idempotency key on the payment so retries never double-charge. To prevent deadlocks I always lock in a consistent global order and keep transactions short with no external calls inside."

## 11. Revise Later (recall questions)

- Why is `UPDATE ... SET stock = stock - 1 WHERE stock > 0` safe with no explicit lock?
- Why does the "SELECT in request 1, UPDATE in request 2" flow bring the oversell bug back?
- Why does reserve-then-pay avoid holding a DB lock during the payment call?
- In the Saga sketch, why do we undo in `reversed` order?
- Why is `SELECT` then `INSERT` broken for idempotency keys, but `INSERT ... ON CONFLICT` safe?
- When is a decline a new key, and a timeout the same key?

## 12. Related Notes

- [[02-Isolation-Levels-and-MVCC]]
- [[02-Postgres-Locking-and-Repayments-Case-Study]]
- [[03-Security-and-Production-Hygiene]]