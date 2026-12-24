---
tags:
  - topic/isolation
  - topic/mvcc
  - db/postgresql
---
---

tags:

- topic/isolation
- topic/mvcc
- db/postgresql

---

# Isolation Levels & MVCC Internals

## 1. One-Line Definition

MVCC keeps multiple physical versions of a row so readers see a point-in-time **snapshot** without blocking writers. The **isolation level** is a per-transaction dial deciding how strict that snapshot is and which concurrency anomalies can still occur.

## 2. How MVCC Works (Postgres)

- `UPDATE` never edits in place: it inserts a **new row version** (`xmin` = your xid) and sets the old version's `xmax` = your xid. Rollback = xid marked aborted in `pg_xact`, so the new version stays invisible. `VACUUM` reclaims dead versions later.
- A reader's **snapshot** says "xids up to N, minus those still running, count as finished". A version is visible if its `xmin` is finished and its `xmax` is not.
- **Readers never block writers, writers never block readers.** Only two writers on the **same row** wait for each other. Different rows run fully in parallel.
- Locks are taken when a statement touches a row, not at `BEGIN`. Postgres is **optimistic**: it lets everyone run and resolves collisions at the last moment (wait, or abort with `40001`). Making everyone queue at `BEGIN` would kill concurrency.
- MySQL InnoDB differs: updates in place, old versions kept in **undo logs**.

## 3. The Three Levels (rename them in your head)

|Level|Mental name|Snapshot|Choose it for|
|---|---|---|---|
|**Read Committed** (PG default)|"Fresh every statement"|New one per _statement_|Normal CRUD, single-statement updates|
|**Repeatable Read**|"Frozen snapshot"|One per _transaction_, taken at the first statement (not at `BEGIN`)|Multi-query reports/exports that must agree (`pg_dump` uses it), read-modify-write needing conflict detection|
|**Serializable**|"Frozen snapshot + referee"|Same as RR + conflict tracking (SSI)|"Check then write" rules across rows (seat booking, on-call roster)|

`READ UNCOMMITTED` is accepted but treated as Read Committed. **Postgres has no dirty reads at any level.**

```python
cur.execute("BEGIN ISOLATION LEVEL REPEATABLE READ")   # per transaction
# conn.set_session(isolation_level="SERIALIZABLE")     # per psycopg2 connection
# SET default_transaction_isolation = 'repeatable read'; -- per session/db
```

## 4. Anomalies (with examples)

|Anomaly|Example|RC|RR (PG)|SER|
|---|---|---|---|---|
|**Dirty read**|See another txn's uncommitted data|No|No|No|
|**Non-repeatable read**|Same `SELECT` twice, 100 then 50 because someone committed in between. Report: `count(*)` and `sum()` disagree|**Yes**|No|No|
|**Phantom**|Re-run a range query, new matching rows appear|**Yes**|No (PG snapshot)|No|
|**Lost update**|Read balance in Python, write `bal-50`, overwriting someone else's change|**Yes**|Caught (`40001`)|Caught|
|**Write skew**|Two doctors on call, both check "count=2, safe to leave", each sets _their own_ row off call, zero on call|**Yes**|**Yes**|Caught|

## 5. Two writers on the same row: what actually happens

|Level|Behaviour|
|---|---|
|**Read Committed**|B **waits** on A's row lock. If A commits, B **re-reads the newest version and re-checks its `WHERE`** (EvalPlanQual), then applies on top. Both succeed, no error. If A rolls back, B just proceeds|
|**Repeatable Read / Serializable**|B waits. If A **committed** after B's snapshot, B's write fails immediately with `40001 could not serialize access due to concurrent update` (not at COMMIT). Retry the whole txn. If A rolled back, B proceeds|

Why RR aborts: B's snapshot still says 100, the real row says 50. Applying -50 to 100 loses A's update, applying it to 50 breaks "repeatable". So it aborts.

```sql
-- Safe in Read Committed: logic lives inside one statement, B re-evaluates after waiting
UPDATE accounts SET balance = balance - 50 WHERE name='alice' AND balance >= 50;
-- Constant like SET balance = 70 is NOT protected: it overwrites A's result
```

- EPQ re-checks only the row being updated, **not** decisions your app made from an earlier `SELECT`.
- Only a conflict on **the same row** triggers it. Other txns committing other rows in between don't matter, and pure readers never fail.
- Other ways to get aborted: **deadlock** (A waits on B's row while B waits on A's; PG kills one after `deadlock_timeout`, 1s. Fix: touch rows in a consistent order), constraint violation, Serializable conflict.

## 6. Repeatable Read vs Serializable

||Repeatable Read|Serializable (SSI)|
|---|---|---|
|Watches|write-write on the same row|write-write **plus read-write dependencies**|
|Catches write skew|No|**Yes**|
|Abort timing|at write time|at write time **or at commit**|
|Cost|retry on `40001`|retry on `40001`, plus possible false positives|

- SSI doesn't block reads: it records what each txn read (SIREAD markers) and aborts one if reads/writes form a dangerous cycle that no one-at-a-time order could produce.
- Two doctors: A read bob's row which B wrote, B read alice's row which A wrote, so a cycle and one gets `40001`. After retry it sees count=1 and stays on call.
- Shortcut: **RR watches what you write. Serializable watches what you read and write.**

## 7. Pessimistic option: lock up front

```sql
BEGIN;
SELECT balance FROM accounts WHERE name='alice' FOR UPDATE;  -- others wanting to write alice now wait
UPDATE accounts SET balance = balance - 50 WHERE name='alice';
COMMIT;
```

Plain reads never wait for `FOR UPDATE`. Under RR, if the row changed before you locked it, you still get `40001` (the lock can't change what your snapshot sees). `LOCK TABLE` is the sledgehammer.

## 8. Mandatory retry pattern (RR / Serializable)

```python
for attempt in range(3):
    try:
        run_transaction()                 # whole BEGIN ... COMMIT, fresh snapshot each time
        break
    except SerializationFailure:          # psycopg2.errors.SerializationFailure (SQLSTATE 40001)
        continue
```

## 9. Decision Guide

1. Does the txn read, decide, then write based on it? **No** (single statements, `balance = balance - 50`) -> **Read Committed**.
2. Yes, conflicts only on the same row -> **Repeatable Read + retry**, or `FOR UPDATE`.
3. Yes, rule spans multiple rows (write skew) -> **Serializable + retry**, or `FOR UPDATE` on the rows.
4. Read-only multi-query report -> **Repeatable Read** (never fails, always consistent).

- Stronger levels cost retries and concurrency. Long frozen snapshots also hold old versions and delay VACUUM.
- Checkout race (`SELECT stock`, check in Python, then decrement) oversells under RC. Fix: `UPDATE ... SET stock = stock - 1 WHERE stock > 0`, or `FOR UPDATE`, or RR/Serializable with retry.

## 10. PostgreSQL vs MySQL InnoDB

||PostgreSQL|InnoDB|
|---|---|---|
|Default|Read Committed|**Repeatable Read**|
|Old versions|In the heap (VACUUM)|Undo logs|
|RR same-row write conflict|Second writer gets `40001`|Second waits, then UPDATE runs on the **latest committed row** (no error). Read-then-write in app code can still lose updates unless `FOR UPDATE`|
|Phantoms in RR|Prevented by snapshot|Prevented via next-key/gap locks (locking reads)|

## 11. 30-Second Interview Answer

> "Under MVCC, updates create new row versions (xmin/xmax) and readers use a snapshot, so readers and writers never block each other. Postgres defaults to Read Committed: a new snapshot per statement, no dirty reads, and a blocked writer re-reads the latest row after waiting. Repeatable Read freezes one snapshot per transaction and aborts a writer with 40001 if the row changed after its snapshot, but still allows write skew. Serializable adds SSI read-write dependency tracking to catch write skew. Both stricter levels require an app-side retry on 40001."

## 12. Self-Test

- Two RC writers, same row? _(second waits, re-reads, both succeed)_
- Same under RR when first committed? _(second gets `40001`)_
- RR vs Serializable? _(write-write only vs plus read-write cycles)_
- Which level for a 3-query nightly report? _(Repeatable Read)_

## 13. Related Notes

- [[01-ACID-and-WAL-Internals]]
- [[03-Locking-Strategies-and-Deadlocks]]
- [[03-PostgreSQL-vs-MySQL-Differences]]