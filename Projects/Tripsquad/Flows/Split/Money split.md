# Money Split: First-Read Note

> [!abstract] What this is A self-sufficient note you can read top to bottom and understand the whole feature, without opening the code or asking anyone. Concurrency (section 6) is the heart of it and is deliberately the longest part. For rapid revision use the compact sheet instead.

> [!quote] Pitch (say this first) "It's a Splitwise-style group expense feature. One member pays, participants owe shares. I **don't store who owes whom**. I store only facts (expenses and confirmed repayments) and **derive balances with SQL on demand**. Repayments go pending → confirmed/rejected, and the **receiver confirms**. Concurrent payments are made safe with a **Postgres advisory lock** per user pair."

**Keywords:** derived state · single source of truth · receiver confirmation · advisory lock · transactions · compare-and-set

---

## 1. Architecture (one paragraph)

Go + Gin backend, raw SQL on Postgres (`database/sql`, no ORM), JWT auth, React Native (Expo) frontend. A request flows **Handler → Service → Repository → Postgres**. The handler parses input and maps errors to HTTP codes, the service holds business rules (membership, validation, share math), and the repository holds SQL, **transactions and locks**. That last point matters later: all the concurrency tricks live in the repository.

---

## 2. Data model

Three tables carry the feature:

- **`splits`**: one row per expense. Who paid, total amount (`BIGINT` paise, must be > 0), split type (`equal` / `custom` / `percentage`).
- **`split_details`**: one row per participant's share of an expense. `UNIQUE(split_id, user_id)` stops the same person appearing twice in one expense.
- **`repay`**: one row per payment claim. Payer, receiver, amount, and `status` ∈ `pending`, `confirmed`, `rejected`.

Group membership lives in a separate `group_members` table. Splits don't have a foreign key to it, so membership is checked at runtime in the service.

### Worked example (the best way to see it)

Group `g1` with Alice (`uA`), Bob (`uB`), Charlie (`uC`).

**`splits`**

|id|paid_by|amount|description|type|
|---|---|---|---|---|
|s1|uA|30.00|Dinner|equal|
|s2|uB|10.00|Taxi|equal|

**`split_details`** (everyone's share, including the payer's own)

|split|user|share|
|---|---|---|
|s1|uA|10.00|
|s1|uB|10.00|
|s1|uC|10.00|
|s2|uA|5.00|
|s2|uB|5.00|

**`repay`**

|id|payer|receiver|amount|status|
|---|---|---|---|---|
|r1|uB|uA|4.00|confirmed|
|r2|uC|uB|5.00|pending|
|r3|uB|uC|2.00|rejected|

**Derived balances:**

- **A vs B:** A owes B 5.00 (A's share of the taxi). B owes A 10.00 (B's share of the dinner). B already paid A 4.00 (confirmed). Net: B owes A 10 − 5 − 4 = **1.00**.
- **A vs C:** C owes A 10.00 (dinner). Nothing the other way. Net: **C owes A 10.00**.
- **B vs C:** r2 is pending and r3 is rejected, so neither counts. Net: **0**, settled, no row shown.

The settlement screen shows two rows: `B owes A 1.00` and `C owes A 10.00`. A's own 10.00 share of the dinner is stored but never creates a debt to themselves.

---

## 3. Core idea: derived balances

**Store facts, derive state.** Facts are expenses (with shares) and confirmed repayments. The balance between two people is computed by a query each time it's needed:

```
balance(a owes b) =   a's shares in expenses b paid
                    − b's shares in expenses a paid
                    − confirmed repayments a → b
                    + confirmed repayments b → a
```

Positive: a owes b. Negative: b owes a. Zero: settled.

**Three rules:**

1. Only `confirmed` repayments count. Pending and rejected are invisible.
2. The payer's own share never creates self-debt.
3. A negative result is valid. It just means overpayment flipped the direction.

**Settlement view:** two aggregate queries (share totals per pair, confirmed repayments per pair), then Go code nets them: each pair is normalized to unordered, opposite directions cancel, a negative net is swapped and negated. Output is one row per pair, always a positive amount, "owes → receives".

|Gain|Cost|
|---|---|
|One source of truth, nothing can drift out of sync|Recomputed on every read|
|No allocation logic ("which payment cleared which expense")|You lose that link entirely|
|Fixing or adding data just works, balances follow|Large groups may need a cache|

> [!warning] Limitation This nets **per pair** only. It is not debt minimization (A→B→C collapsing to A→C), which is a min-cash-flow graph problem. Out of scope on purpose.

> [!tip] Scaling answer (verified against the code) Single-column indexes exist on group, payer, receiver, status, etc., so queries work. But the balance query filters on **combinations**, and the `UNIQUE(split_id, user_id)` index leads with `split_id`, the wrong order for a filter on `user_id`. Missing composites: `splits(group_id, paid_by_user_id)`, `split_details(user_id, split_id)`, `repay(group_id, status, payer_user_id, receiver_user_id)`. Add those first. If still slow, add a **derived** cache or materialized view rebuilt from the facts, never a second source of truth.

---

## 4. Rounding and money

- Money is `int64` paise in Go and `BIGINT` in Postgres. The JSON wire format stays in major units and is parsed as raw text, so no `float64` conversion ever touches an amount.
- **Remainder rule:** equal shares use integer division; the first `rem` participants get one extra paisa, so shares always sum exactly to the total.
- **Equal split of 10 among 3:** `1000 / 3` → `334, 333, 333` paise → `3.34, 3.33, 3.33`. Percentages are integer hundredths (`33.33` → `3333`, total `10000`); `amount * pct / 10000` rounds half-up and leftover paise go to the first participant. Custom splits must sum to the total in paise.
- Percentages are read back from `DECIMAL(5,2)` through `PercentFromFloat`, which rounds (33.33 → 3333, never 3332).
- Amounts with more than two decimal places are rejected on parse, so a request like `2.675` gets a 400 before it reaches the service. "First participant" means creation order (`ORDER BY sd.created_at, sd.id`), not request order.
- No currency column; `$` is hardcoded in the frontend.

---

## 5. How the main operations behave

|Operation|What it does|Notable|
|---|---|---|
|**Create expense**|Computes shares, inserts the split and all detail rows in one transaction|No balance rows written, balances are derived. Creator, payer and all participants checked as group members in **one** query (`user_id = ANY(...)`), replacing an N+1 loop|
|**Record payment**|Under a lock, reads the pair balance, requires `0 < amount <= balance`, inserts one `pending` repay row|Balances do **not** move. A recorded payment is only a **claim**|
|**Confirm**|Receiver only. Guarded update `pending → confirmed`|No amount re-check. Overpay is valid by design|
|**Reject**|Same shape, status → `rejected`|No balance change|
|**Add member**|Creator only, equal splits only. Recomputes shares for n+1, remainder to first participant|Confirmed repayments untouched, balances are derived so they adapt|
|**Settlement**|Aggregate queries, netting in Go|Read-only|

Why two-phase payments? There's no payment gateway, so the app can't know money actually moved. Only the receiver knows. So recording is a claim and the receiver's confirmation makes it real. And only confirmed counts, so nobody can lower their own debt by typing a payment.

Why equal-only for add-member? Custom and percentage splits have no sensible automatic redistribution when someone joins.

---

## 6. Concurrency: five hotspots

A hotspot is a place where two requests running at the same moment can corrupt data even though each request is correct alone. This is the part interviewers dig into.

### Ground rules (read once, everything below depends on these)

- **MVCC:** Postgres gives every reader a snapshot, so a plain `SELECT` never blocks and is never blocked. Two transactions can read the same balance at the same time and neither knows about the other.
- **READ COMMITTED** (Postgres default): each _statement_ sees what was committed before **that statement** began, not before the transaction began. Wrapping code in `BEGIN/COMMIT` alone does **not** stop two readers seeing the same value, because a read creates no row conflict for the DB to detect.
- **Lock:** makes a conflicting transaction wait until the holder commits or rolls back. Held until the transaction ends, so keep transactions short. `UPDATE` and `FOR UPDATE` take exclusive row locks. Plain `SELECT` is never blocked.
- **Pessimistic vs optimistic:** pessimistic = lock first, then read and write. Optimistic (compare-and-set) = don't lock, put the _expected old state_ in the `WHERE` clause and fail if someone else changed it. Optimistic is cheaper when conflicts are rare.
- **Advisory lock:** a `sync.Mutex` that lives inside Postgres instead of one process. You give it an integer key, and anyone asking for the same key waits. Works across many server instances sharing one DB. The `xact` variant releases automatically at commit or rollback.

### Hotspot 1: Create expense (half-written expense)

**The story.** An expense is one parent row plus one detail row per participant. Say a 30.00 dinner among 3 people: insert the split, insert 3 details. If the second detail insert fails (constraint error, dropped connection, process crash), you're left with a committed expense that has only 1 share.

**What goes wrong.** Balances are derived from share rows, so the missing share means someone silently owes the wrong amount. Retrying creates a _second_ split instead of repairing the first. There's no safe partial state to recover from. And it doesn't need a bug in our code: anything interrupting the request after the first insert causes it.

**The fix.** Wrap the whole write in one transaction: begin, insert split, insert all details, commit. In Go, `defer tx.Rollback()` right after beginning is the standard idiom: after a successful commit it does nothing, but on any early return or panic it undoes everything. If the whole server dies mid-way, Postgres discards uncommitted rows when the connection drops. The request context goes into `BeginTx`, so a client disconnect cancels the work.

**Result:** a complete expense with all shares, or nothing. No cleanup job, no compensating delete.

**Why not the alternatives:**

- **No transaction:** each `INSERT` commits on its own, so a failure after the first leaves exactly the orphan split we're avoiding.
- **App-side validation only:** validation catches bad input, not a DB error, constraint violation or network drop halfway. All-or-nothing must be enforced by the database.
- **`SERIALIZABLE`:** isolation controls what _concurrent_ transactions can see. It doesn't make a group of statements atomic, that's the transaction's job. Higher isolation adds cost and fixes nothing here.

### Hotspot 2: Record payment (check-then-act race) ⭐ signature story

**The story.** Alice owes Bob 100. She taps "pay 80" twice quickly, or two devices submit at once. Each request alone is valid. Together they record 160 against a 100 debt.

**What goes wrong, step by step.**

```mermaid
sequenceDiagram
    participant T1
    participant DB
    participant T2
    T1->>DB: read balance (100)
    T2->>DB: read balance (100)
    T1->>DB: check 80 <= 100 OK, insert 80
    T2->>DB: check 80 <= 100 OK, insert 80
    Note over DB: 160 recorded against a 100 debt
```

This is a **check-then-act race** (also called **TOCTOU**, time-of-check to time-of-use): the check and the insert are separate statements, and another transaction can slip in between. READ COMMITTED makes it easy: T2's read doesn't see T1's uncommitted insert. Once both are confirmed, the derived balance becomes −60. Nothing crashes, a negative balance is representable, but the promise "amount <= balance at record time" was broken, and both users were told their payment was fine.

**The fix.** Serialize the whole check-and-insert **per user pair**. Inside one transaction:

1. Take `pg_advisory_xact_lock(hashtext(group:sortedUserA:sortedUserB))`
2. Read the derived balance
3. Validate the amount
4. Insert the pending row
5. Commit (lock auto-releases)

The lock must come **before** the read, otherwise it protects nothing. Now T2 blocks at step 1 while T1 works, and only reads after T1 has committed.

This is pessimistic concurrency with one narrow lock per pair, held for only a few statements. Unrelated pairs and groups never wait.

> [!bug] Known gap: the lock serializes, but reserves nothing The balance query counts only `confirmed` repayments. T1's insert is `pending`, so when T2 finally reads after the lock, it still sees 100, passes `80 <= 100`, and inserts a second pending 80. The lock stops two readers from checking the same snapshot at the same instant, but because pending rows are invisible to the check, 160 of pending claims against a 100 debt can still be recorded. If both are confirmed, the balance goes to −60 (valid by design, so nothing breaks loudly).
> 
> **The fix (not yet in the code):** make the check count the payer's own pending claims for that pair: `available = balance − SUM(pending payer→receiver)`, and require `amount <= available`. Now the lock is genuinely needed (T2 must see T1's pending row, which it can only do after T1 commits), and T2 computes 20 and gets a 400.
> 
> **How to say it in an interview:** "The lock makes check-and-insert atomic per pair. I found that the check ignores pending rows, so it serializes but doesn't reserve; the fix is to subtract pending claims from the available balance." Naming this yourself is much stronger than having it discovered.

**Three details interviewers love:**

1. **Sort the IDs in the key.** The key is `group_id + ":" + min(A,B) + ":" + max(A,B)`. Then A→B and B→A produce the identical key, so payments in opposite directions also serialize. Unsorted, they'd be two different locks and could still race. `hashtext` turns the string into the integer the lock function needs. Two different strings can collide on the same integer, which only means unrelated pairs briefly wait for each other: slower, never incorrect.
2. **`xact`, not session lock.** `pg_advisory_xact_lock` releases automatically when the transaction ends, including on rollback or an error return. The session version (`pg_advisory_lock`) stays held until explicitly unlocked or the connection closes. With Go's connection pool, a connection can be handed to another request while still holding the lock, causing mysterious stalls.
3. **Take the lock on `tx`, not `db`.** Advisory locks belong to a physical connection. `db` may hand each statement a different pooled connection, so you could lock one connection and read the balance on another, letting the race through. Running on `tx` guarantees lock, read and insert share one connection.

**Accepted residual:** if a brand-new expense commits between the balance read and the insert, an overpay can slip through. Accepted, because an overpay is just a negative balance and the next read shows the true picture.

**Why not the alternatives:**

- **`FOR UPDATE`:** the balance is `SUM(...)` over many `split_details` and `repay` rows. There's no single balance row to lock, and locking every contributing row is broad and easy to get wrong.
- **`SERIALIZABLE`:** would detect the conflict and abort one transaction, so it's correct, but the loser gets a serialization failure and the client must retry. That means retry logic, plus confusing duplicate submissions on a double-tap. It also guards more of the database than one pair needs.
- **Table lock:** correct but indiscriminate. Blocks every group and pair, turning a narrow check into a global bottleneck.
- **In-process mutex:** works only inside one Go process. With two server instances the mutexes are different objects while the DB is shared, so the race returns.
- **Unique constraint:** great for "at most one row with this key", but you can't express "sum of rows must stay <= a derived balance" as a constraint. It would also wrongly reject a legitimate second partial payment.

### Hotspot 3: Confirm / reject (double processing)

**The story.** A payment is pending. The receiver double-taps "confirm", or one device confirms while another rejects.

**What goes wrong.** The service first loads the payment (to check the receiver and that it's pending), then asks the repo to change it. In between, another request can process the same row. If the `UPDATE` filters only by `id`, both succeed: status flips twice, notifications fire twice, and a confirm can apply to a payment already rejected. Same check-then-act pattern as hotspot 2, but at row level.

**The fix.** Put the expected old state into the write itself:

```sql
UPDATE repay SET status = 'confirmed' WHERE id = $1 AND status = 'pending';
```

Then check how many rows were affected. Zero means someone already processed it, so return `409 Conflict`. Why it's safe: Postgres row-locks the row on `UPDATE`. A concurrent second `UPDATE` queues behind the first, and at READ COMMITTED it **re-evaluates its `WHERE` against the newly committed row**. It now sees `confirmed`, matches nothing, and affects 0 rows. Reject uses the same guard.

This is **optimistic concurrency** (compare-and-set): no lock requested explicitly, and the database arbitrates in one atomic statement.

**Note:** confirm deliberately does **not** re-check the amount against the balance. An overpay just yields a negative balance, which is valid, so no confirmation can get stuck.

**Why not the alternatives:**

- **`SELECT status` then `UPDATE`:** two separate statements, so two requests can both read `pending` and both proceed. That _is_ the race.
- **`FOR UPDATE` then `UPDATE`:** works, but the guarded `UPDATE` already takes the same row lock internally. The extra round trip buys nothing.
- **App-level flag (Go map/mutex):** visible to one process only. A second server instance could still confirm the same row.

### Hotspot 4: Add member (lost update / duplicate shares)

**The story.** An expense of 12.00 is split equally among 3 (4.00 each). Two people try to add a 4th member at the same moment, say D and E.

**What goes wrong.** Adding a member is a **read-modify-write** over the whole detail set: read the n shares, compute n+1 equal shares, delete all detail rows, insert the new set. Both requests read the same 3 shares and both compute for 4. Each deletes and re-inserts, so the second writer overwrites the first. One new member vanishes, yet both callers got a success response. This is a **lost update**.

Two more risks: without a uniqueness rule, an interleaving can leave two rows for the same person, double-counting their share. And the new shares must still sum to the amount (naive rounding of `10 / 3` gives 9.99).

**The fix.** Take an exclusive lock on the **parent row** before touching its children, inside the transaction:

```sql
SELECT id FROM splits WHERE id = $1 FOR UPDATE;
```

Then read details, recompute, delete, re-insert. A concurrent add blocks on that lock until the first commits, then reads the updated n+1 shares and computes n+2. No lost update.

Backstops: `UNIQUE(split_id, user_id)` makes the DB reject duplicate participants even if a bug slips through, and the remainder rule (extra cents to the first participant) keeps shares summing exactly to the amount. Confirmed repayments are untouched and stay valid, because balances are derived from the _current_ shares.

**Why not the alternatives:**

- **Optimistic version column:** needs a new column, a version check on every write and retry logic, all to protect a single parent row that is cheap to lock.
- **`UNIQUE` alone:** stops duplicate participants but not the lost update. The second request still computes from a stale snapshot and overwrites, giving an error or silent loss instead of waiting its turn.

### Hotspot 5: Activity log vs money write (non-atomic audit)

**The story.** After a payment succeeds, the app logs an activity ("Alice recorded a payment") and notifies the other members. Those are separate writes.

**What goes wrong.** The activity middleware runs after the handler, so the money can commit and then the activity insert can fail (DB error, timeout, process exit between the two). Result: money moved, no feed entry, no notification. The reverse failure is worse: an activity saying "expense created" for a write that rolled back, so users act on an event that never happened. You have to choose which failure you accept.

**The fix (a deliberate choice).** Keep the audit write **separate and non-fatal**. The middleware lets the handler finish first, then inserts the activity plus one notification per other member in its own transaction. Any error is logged and swallowed, and it must never turn a successful money operation into a failed HTTP response.

Accepted failure: a missing feed row, which can be rebuilt from the facts (splits and repayments) or tolerated. **Money correctness beats audit completeness.**

**Why not the alternatives:**

- **Same transaction:** an audit failure would roll back a valid payment, and the money transaction would stay open longer while notifications fan out to every member. A side effect would be allowed to break the core operation.
- **Outbox pattern:** write an event row inside the money transaction and publish it asynchronously. Near-guaranteed delivery, but adds a worker, retries and eventual consistency. Worth it only if audit completeness becomes a real requirement.
- **Inline in each service:** couples money logic to notifications. Middleware gives one place to map routes to actions.

### How the five fit together

|Operation|Mechanism|Style|
|---|---|---|
|Create expense|One transaction, no lock|Atomicity|
|Record payment|Advisory xact lock + check + insert in one tx|Pessimistic|
|Confirm / reject|Guarded `UPDATE ... WHERE status='pending'`|Optimistic (compare-and-set)|
|Add member|`FOR UPDATE` on the parent row, then delete + re-insert|Pessimistic|
|Activity log|Separate transaction, failures only logged|Deliberate trade-off|

**Why there are no deadlocks.** A deadlock needs a cycle: T1 holds X and waits for Y while T2 holds Y and waits for X. Here no transaction ever holds two locks at once (record takes one advisory lock, confirm takes one row lock, add-member takes one row lock, create takes none). No cycle can form.

**Accepted residuals (mention one or two, don't recite all):**

- A new expense landing between payment check and insert can cause a slight overpay (negative balances are valid).
- Confirm doesn't re-validate the amount.
- A member removed mid-request can still get rows (membership check-then-act).
- Double-tap on record payment makes two pending rows (no idempotency key). Since the balance only counts confirmed rows and confirm doesn't re-check, both can be confirmed. Idempotency key is the fix.

---

## 7. Decisions: why this, not that

|Decision|Why|Trade-off|
|---|---|---|
|Derived balances|One source of truth, no drift, no allocation|Recompute per read, lose payment→expense link|
|Receiver confirms|No gateway; only the receiver can verify|Extra step, pending state|
|Only confirmed counts|Payer can't reduce own debt|Balance lags|
|Advisory lock per pair|Narrow, works for aggregate checks|Hash collisions over-serialize (safe)|
|Guarded UPDATE|Atomic compare-and-set|Generic 409|
|Remainder to first participant|Exact sum|First person pays a few cents more|
|Membership check in service|Rule depends on the resource's own group|Repeated checks|
|Activity in separate tx|Logging must never break money ops|Can lose an activity|

---

## 8. Known bugs and gaps (admit with the fix)

**Two bugs worth telling:**

1. **Record payment reserves nothing.** The check counts only confirmed repayments, so two pending claims can both pass and later both confirm, leaving a negative balance (valid by design, but surprising). Fix: subtract the payer's pending claims for that pair from the available balance.
2. **Add member wipes `was_added_later`** and regenerates all detail IDs, because it deletes and re-inserts everything. Fix: update existing rows in place and insert only the new one.

(Others exist, e.g. list endpoint returns empty details, negative custom amount causes a 500, but those are minor.)

**Gaps to name (two or three, not all):**

- **Tests cover the math, not the flows.** `money_test.go`, `split_math_test.go` and `split_repository_money_test.go` cover parsing, shares and paise handling; the end-to-end flows are still verified manually. Next: N parallel record-payment calls against a real Postgres.
- **No idempotency key** on record payment.
- **Audit is a separate write** — a successful money operation can lose its activity row. Fix: outbox + worker.
- No pagination on lists; no update/delete expense.

---

## 9. Recall box (answer out loud, then check)

> [!question]- 1. Explain the race. What goes wrong with two parallel payments, and why does READ COMMITTED allow it? Both read the same balance because plain `SELECT`s don't block and each statement sees only committed data. Both pass the check, both insert, so the total exceeds the debt. Fix: serialize check+insert per pair with an advisory lock taken before the read. Honest caveat: the check only counts confirmed rows, so it serializes but doesn't reserve; subtracting the payer's pending claims from the available balance closes that gap.

> [!question]- 2. Why an advisory lock, not `FOR UPDATE` or `SERIALIZABLE`? The balance is an aggregate over many rows, so there's no single row to lock. `SERIALIZABLE` aborts one side and forces client retries. The advisory lock is narrow and simple.

> [!question]- 3. Why sort the IDs in the key, and why lock on `tx` not `db`? Sorting makes A→B and B→A the same lock. Locks belong to a physical connection, and `db` may use a different pooled connection per statement, so only `tx` guarantees lock, read and insert share one connection.

> [!question]- 4. How is confirm made safe? Guarded `UPDATE ... WHERE status='pending'`: atomic compare-and-set. Zero rows affected means already processed → 409. It doesn't re-check the amount; overpay is valid.

> [!question]- 5. Why derive balances, and what does it cost? One source of truth, nothing to drift, no allocation logic. Cost: recompute per read and no payment→expense link. If reads get heavy: composite indexes first, then a derived cache.

> [!question]- 6. 10 split among 3? 1000 paise / 3 → 334, 333, 333 paise (3.34, 3.33, 3.33). The remainder paisa goes to the first participant by creation order so the sum is exact.

> [!question]- 7. Server crashes mid-transaction? Postgres rolls back uncommitted work and releases the xact lock. Nothing partial is saved.

My questions: 
1. what we are doing to fix n+1 query
2. if we are checking amount should be between 0 to the amount, then from where the negetive money coming form.