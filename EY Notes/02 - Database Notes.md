---
tags: [database, interview]
created: 2026-12-24
---

# Database Notes

Examples use PostgreSQL. Amounts are in paise.

## 1. Transactions

A group of statements that **all succeed or all fail**.

```sql
BEGIN;
UPDATE wallets SET balance = balance - 50000 WHERE user_id = 1;
UPDATE wallets SET balance = balance + 50000 WHERE user_id = 2;
COMMIT;   -- or ROLLBACK to undo both
```

Keep them short: long transactions hold locks and block others. Avoid API calls inside them.

## 2. ACID

| Property | Meaning | Money transfer example |
| --- | --- | --- |
| **Atomicity** | All or nothing | A crash after the debit rolls it back |
| **Consistency** | Rules stay true | `CHECK (balance >= 0)` rejects an overdraft |
| **Isolation** | Concurrent transactions don't disturb each other (degree depends on level) | Another user doesn't see the half-done transfer |
| **Durability** | Committed data survives a crash | Saved to the write-ahead log (WAL) before success is reported |

## 3. Isolation levels

First, the problems they prevent:

| Problem | What happens |
| --- | --- |
| **Dirty read** | T1 reads T2's uncommitted balance, then T2 rolls back |
| **Non-repeatable read** | T1 reads a row twice, T2 updates it in between: two answers |
| **Phantom read** | T1 counts a trip's expenses twice, T2 inserts one in between |
| **Lost update** | Both read 1000, both subtract in app code, one write overwrites the other |
| **Write skew** | Both check "another admin still exists", then each removes themselves: no admin left |

SQL standard levels:

| Level | Dirty | Non-repeatable | Phantom |
| --- | --- | --- | --- |
| Read Uncommitted | possible | possible | possible |
| Read Committed | no | possible | possible |
| Repeatable Read | no | no | possible |
| Serializable | no | no | no |

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT SUM(amount) FROM expenses WHERE trip_id = 7;
-- another transaction inserts an expense and commits
SELECT SUM(amount) FROM expenses WHERE trip_id = 7; -- same result in Postgres
COMMIT;
```

At Read Committed, the second `SELECT` would include the new expense.

> [!warning] Caveats
> - Defaults: Postgres = Read Committed, MySQL InnoDB = Repeatable Read.
> - Postgres treats Read Uncommitted as Read Committed.
> - Postgres Repeatable Read also blocks phantoms, but still allows write skew.
> - Serializable can abort a transaction, so your code must retry.

## 4. Locking strategies

### Pessimistic: lock first

Use when conflicts are likely.

```sql
BEGIN;
SELECT balance FROM wallets WHERE user_id = 1 FOR UPDATE; -- others wait
UPDATE wallets SET balance = balance - 50000 WHERE user_id = 1;
COMMIT;  -- lock released
```

The app must check the balance between the two statements.

### Optimistic: check at write time

Use when conflicts are rare. No lock is held while the user thinks.

```sql
UPDATE expenses
SET amount = 90000, version = version + 1
WHERE id = 10 AND version = 3;  -- 0 rows = someone else changed it, retry
```

### Also worth knowing

- **Atomic update:** often the simplest fix.
  `UPDATE wallets SET balance = balance - 500 WHERE user_id = 1 AND balance >= 500;`
- **Shared lock** (`FOR SHARE`): many can hold it, writers wait.
- **`FOR UPDATE SKIP LOCKED`:** workers pick different jobs from a queue table.
- **Deadlock:** two transactions wait on each other. The DB aborts one. Lock rows in a fixed order and retry.

## 5. Indexing

An index is like a book's index: jump to the page without reading the whole book. The usual type is a **B-tree**, good for `=`, ranges and `ORDER BY`.

```sql
CREATE INDEX idx_exp_trip_date ON expenses (trip_id, created_at);

EXPLAIN ANALYZE
SELECT * FROM expenses WHERE trip_id = 7 ORDER BY created_at; -- can use it
```

| Type | Use |
| --- | --- |
| Composite | Several columns, order matters |
| Unique | Blocks duplicates |
| Partial | Only some rows: `WHERE status = 'pending'` |
| Covering | Holds every column the query needs |
| Hash | Equality only |
| GIN | JSONB, arrays, full-text search |

> [!warning] Caveats
> - **Leftmost prefix:** `(trip_id, created_at)` serves `trip_id` well, but usually not `created_at` alone.
> - Indexes slow down writes and take space.
> - `WHERE lower(email) = ...` skips a plain index on `email`. Index the expression instead.
> - `LIKE '%goa'` can't use a normal B-tree.
> - On small tables or unselective columns, a full scan may be chosen.
> - Postgres does not auto-index foreign key columns.

## 6. Cross-questions

**Does a transaction alone stop double spending?**
No. At Read Committed, two requests can both read the old balance. Use `FOR UPDATE`, an atomic update, or Serializable with retry.

**Consistency in ACID vs in CAP?**
ACID: data obeys your rules. CAP: every read sees the latest write across nodes.

**Optimistic or pessimistic for a payment?**
Pessimistic or an atomic update when many requests hit the same wallet. Optimistic when clashes are rare, like editing an expense.

**Why not use Serializable everywhere?**
More aborts and retries, so less throughput under contention.

**Go mutex or database lock?**
A mutex covers one process. A database lock works across all server instances using that database.

**The query is slow. What do you do?**
Run `EXPLAIN ANALYZE`, look for scans reading many unwanted rows, then fix the query or add an index and measure again.

**Why not index every column?**
Each insert and many updates must maintain the indexes too.

**Clustered vs non-clustered index?**
Clustered stores rows in index order (InnoDB primary key). Non-clustered is separate and points to the row. Postgres tables are not kept clustered.

**How do you add an index on a large live table?**
`CREATE INDEX CONCURRENTLY` in Postgres. It allows writes, but runs slower and can't be inside a transaction.
