---
tags:
  - topic/acid
  - topic/wal
  - db/postgresql
---
---

tags:

- topic/acid
- topic/wal
- db/postgresql

---

# ACID, COMMIT & Write-Ahead Logging (WAL)

## 1. One-Line Definition

A transaction groups statements into one all-or-nothing unit. Postgres makes it durable by appending changes to a sequential **WAL** and `fsync`ing it at `COMMIT`, while the real table files are updated lazily by **checkpoints**. After a crash, **replay (redo)** of the WAL repairs the table files.

## 2. Vocabulary (read this first)

|Term|Meaning|
|---|---|
|**Page**|Fixed 8 KB chunk. Tables/indexes are read and written in pages, never single rows|
|**Buffer pool** (shared buffers)|RAM cache of pages. All reads/writes go here first|
|**Dirty page**|Page changed in RAM but not yet written to its table file|
|**WAL**|Append-only file on disk: "page X changed like so". Written _before_ the table file is touched|
|**WAL buffer**|RAM staging area for WAL records, flushed to the WAL file in batches|
|**LSN**|Log Sequence Number = byte position in the WAL (like `f.tell()`). Only grows, so it orders events. Every page remembers the LSN of its last change|
|**xid / xmin / xmax**|Transaction ID / xid that created a row version / xid that deleted or replaced it|
|**pg_xact** (old name `clog`)|Lookup: is each xid in-progress, committed or aborted? (~2 bits per xid)|
|**ProcArray**|Shared list of currently running transactions|
|**Snapshot**|"Which xids count as finished from my point of view?" Decides which row versions you see|
|**Hint bits**|Flags on a row ("creator is committed") so readers skip the `pg_xact` lookup. Set lazily by readers|
|**Checkpoint**|Timed job (every `checkpoint_timeout`, default 5 min, or when WAL exceeds `max_wal_size`) that flushes dirty pages to table files and records a recovery start point|
|**write() vs fsync()**|`write` = handed to the OS cache (RAM, lost on power cut). `fsync` = OS forces it onto the physical disk and waits. Only fsync is durable. Go: `Write` then `Sync()`|
|**ack**|The "COMMIT OK" reply to the client|

```python
f.write(b"commit record"); f.flush()   # reaches OS cache only: power cut now = data gone
os.fsync(f.fileno())                   # on physical disk: durable
```

## 3. ACID (what, how, and the catch)

||Guarantee|Postgres mechanism|Extra to know|
|---|---|---|---|
|**A**tomicity|All or nothing|New row versions stamped with your xid. Rollback/crash = xid marked _aborted_ in `pg_xact`, versions stay invisible, VACUUM cleans later. **No undo log** (InnoDB uses one)|Applies per statement too. The single **commit record** is the switch from "doesn't exist" to "exists". WAL records have CRC checksums, so a half-written commit record is discarded|
|**C**onsistency|Declared rules always hold|`CHECK`, `UNIQUE`, `NOT NULL`, FKs (`DEFERRABLE` ones checked at commit)|The odd one out: _you_ define the invariants, the DB only enforces what you declared. Not the same as CAP's "C"|
|**I**solation|Concurrent txns don't interfere|MVCC snapshots, row locks, SSI|See note `02-Isolation-Levels-and-MVCC`|
|**D**urability|Committed survives crash|WAL + `fsync` at commit, replay on restart|Not disk loss (see section 8)|

## 4. Life of a write

```text
UPDATE runs:   RAM: buffer-pool page modified (dirty) + WAL record in WAL buffer.   Disk: nothing yet
COMMIT:        RAM: commit record added to WAL buffer
               Disk: WAL flushed + fsync   <-- DURABLE here
               client gets "COMMIT OK"
~5 min later:  checkpoint flushes dirty pages to table files
```

- **The write-ahead rule:** a dirty page may never reach the table file before its WAL record is on disk.
- **Why not write table files directly?** Pages are scattered (slow random I/O). WAL is sequential (fast). Many updates to the same page coalesce into one later flush.
- The WAL buffer can also flush early (full buffer, WAL writer every ~200 ms). Harmless: without a commit record those changes still count as uncommitted.
- **Reads see changes immediately** because other sessions read the same dirty page from shared buffers. Disk is not involved.

## 5. What COMMIT does, step by step

1. Append a **COMMIT record** to the WAL buffer (gets an LSN).
2. **Flush WAL up to that LSN: write + fsync.** This is the durability point, and the slow step (ms).
3. Mark xid **committed in `pg_xact`**.
4. (Only with synchronous replication) wait for the standby to confirm receiving the WAL.
5. Remove xid from **ProcArray**, release locks. Snapshots taken from now on see your rows (**visibility** flips here).
6. Send ack to client.

- Durable at step 2, visible to others at step 5. They are independent concerns.
- **Not done at commit:** data pages are not flushed, old versions are not cleaned (VACUUM), hint bits are not set.
- **Group commit:** concurrent commits share one fsync (one backend flushes up to the highest LSN, everyone covered is released).
- **Read-only txns:** no xid, no WAL, commit is nearly free.

**Who sends COMMIT?** Nobody's timer. Every statement runs in a transaction; the question is who ends it.

```python
# psycopg2: autocommit OFF. Driver silently sends BEGIN; forget this and the change rolls back
cur.execute("UPDATE ..."); conn.commit()
# Go database/sql: db.Exec() autocommits each call; use db.Begin() ... tx.Commit() for multi-statement
```

`psql` / plain SQL without `BEGIN` = autocommit (one statement = one txn = one fsync). psycopg 3 and other drivers differ, so check the docs.

## 6. Crash recovery: checkpoint vs replay

||**Checkpoint**|**Replay (redo)**|
|---|---|---|
|When|Normal operation, timed|Only at startup after a crash|
|Source|Finished dirty pages in RAM|Old pages on disk + WAL records (RAM is gone)|
|Work|**Copy** RAM to disk|**Reconstruct** pages by re-applying logged changes|
|Reads WAL?|No|Yes|

```python
def replay(last_checkpoint_lsn):          # PATCHES existing files, never rebuilds from scratch
    for rec in wal.read_from(last_checkpoint_lsn):
        page = load_page(rec.page_id)
        if page.lsn >= rec.lsn: continue  # page already has it (bgwriter flushed it) -> idempotent
        apply(rec, page)
```

- Startup: read `pg_control` for last checkpoint LSN, replay forward, then run a fresh checkpoint, then accept connections.
- Postgres redoes **everything** in the WAL, including never-committed transactions. They have no commit record, so they are treated as aborted by visibility rules. (InnoDB: redo, then roll back uncommitted work using undo.)
- Table files after a crash are a _mix_ of old and newer pages, which is why the page-LSN check exists.
- More frequent checkpoints = less WAL to replay = faster recovery (but more write I/O).

|Crash happens...|Outcome|
|---|---|
|Before commit record fsynced|Txn lost (aborted)|
|After fsync, before client got ack|**Committed**, client never heard. A timeout on COMMIT does not tell you the result, so use idempotency keys|
|After ack|Committed, replay restores it|

## 7. DDL is transactional in Postgres

DML = changes rows (`INSERT/UPDATE/DELETE`). DDL = changes structure (`CREATE/ALTER/DROP`).

```sql
BEGIN; ALTER TABLE users ADD COLUMN phone text; UPDATE ...; ALTER ... SET NOT NULL; ROLLBACK;  -- schema fully restored
```

- Why: the catalog (`pg_class`, ...) is ordinary MVCC tables, so rollback just aborts the xid. Failed migrations (Alembic) leave no half-state.
- MySQL implicitly commits around most DDL. 8.0 atomic DDL only makes a _single_ DDL statement crash-safe, you still can't roll back a bundle.
- Exceptions in PG: `CREATE INDEX CONCURRENTLY`, `CREATE/DROP DATABASE`, `VACUUM` can't run in a transaction block.
- DDL takes strong locks (`ALTER TABLE` often `ACCESS EXCLUSIVE`, blocks even SELECTs) until you commit/rollback.

## 8. Gotchas & knobs

- **Idle in transaction:** `BEGIN` then hanging on an HTTP call holds locks and an old snapshot (xmin horizon), blocking VACUUM. Fix: keep txns short, set `idle_in_transaction_session_timeout` (kills and rolls back).
- **WAL does not protect against disk loss.** Needs streaming replication, WAL archiving (PITR = restore base backup + replay archived WAL), off-site backups.
- `synchronous_commit = off`: skips waiting at step 2. A crash can lose the last few hundred ms of commits, **never corrupts**.
- `fsync` is only as honest as the hardware (volatile write cache without power-loss protection can lie).
- Any error inside a `BEGIN` block aborts the whole txn until `ROLLBACK` (or `ROLLBACK TO SAVEPOINT sp`).
- `full_page_writes` (to revisit): after a checkpoint, the first change to a page logs the whole page, protecting against torn (half-written) 8 KB pages.

## 9. 30-Second Interview Answer

> "At COMMIT, Postgres appends a commit record to the WAL and fsyncs it, which is the durability point, then marks the xid committed in pg_xact, makes it visible via the ProcArray, and acks the client. Modified pages stay dirty in the buffer pool and are flushed lazily by checkpoints, which is safe because a page's WAL record always hits disk first. This converts random writes into sequential ones. After a crash, recovery replays the WAL from the last checkpoint, and transactions without a commit record count as aborted. WAL covers crashes, not disk loss, which needs replication and archived backups."

## 10. Self-Test

- `write()` vs `fsync()`? _(OS cache vs physical disk)_
- Which step makes it durable, which visible? _(2 and 5)_
- Checkpoint vs replay? _(copy RAM to disk vs rebuild lost pages from WAL)_
- Forgot `conn.commit()` in psycopg2? _(rolled back)_

## 11. Related Notes

- [[02-Isolation-Levels-and-MVCC]]
- [[03-Locking-Strategies-and-Deadlocks]]