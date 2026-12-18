# Polls & Voting: Interview Revision Notes

*Revision note for TripSquad's group polls feature (Go + Gin + Postgres).*

## 1. The 30-second pitch

Admins create a poll with 2 to 10 options. Group members vote, and admins can end or delete it. Polls support **single or multi select**, optional **anonymity**, a per-user **vote cap**, **change-vote** rules, **member-added options**, and an **expiry** time. Voting writes inside a database transaction, but two of its guards, the "has this user already voted?" check and the option-order calculation, are **not protected against concurrent requests**. That makes this feature a great example of **check-then-act race conditions**. Polls are soft-deleted (`status = 'deleted'`), and expiry is just a timestamp checked at vote time, so nothing flips the status automatically.

One line to remember: **"Transactional inserts, but the decision inputs are read outside the transaction, which is a classic check-then-act race that the database constraints don't fully cover."**

## 2. How the flow works

**Create (admin only)**

1. Check group membership and admin role.
2. Validate 2 to 10 options, each at most 100 characters, and that the expiry is not in the past.
3. Apply defaults. For a multi-select poll, bump the vote cap to the option count if it is below 2.
4. In one transaction, insert the poll and its options with `option_order = 1, 2, 3...`.

**Vote (member)**

1. Load the poll. Check membership, `status = 'active'`, and that it has not expired.
2. Validate the choice: at least one option; single poll means at most one; multi poll means at most the vote cap; every option must belong to this poll.
3. In a transaction: re-check status, read `allow_change_vote`, check whether the user has already voted, delete old votes if changing is allowed, insert the new ones, commit.

**List polls**

1. Check membership, load the group's polls (active first, then ended).
2. For each poll, load options with counts, then check whether the caller voted and which options they chose.

**End, delete, add option**

- **End** (admin): set `status = 'ended'` and `ended_at`, only if currently active.
- **Delete** (admin): soft delete by setting `status = 'deleted'`.
- **Add option** (member): only if the poll is active, `allow_add_options` is on, and the option count is under the maximum. The next order number is `MAX(option_order) + 1`.

**Voters list**

- Members only, and blocked for anonymous polls.

## 3. Where things live (for reference only)

- **Routes:** everything under `/groups/:id/polls`: create, list, get, vote, end, delete, add option, voters.
- **Service:** all the rules (membership, admin checks, validation, vote limits).
- **Repository:** SQL and the vote transaction.
- **Migration:** 009 creates the enums and three tables.
- **Activity log:** create, vote, end, delete, and add-option are recorded. Create, end, and add-option notify the group.
- **Frontend:** one polls screen (grouped by status, admin-only end and delete) and a service file for the API.

## 4. Tech and libraries (important ones)

- **Gin:** routing and request binding (`binding:"required,min=1"` on the vote request).
- **PostgreSQL** with **lib/pq:** enums, CHECK constraints, transactions, `UNIQUE` constraints, and a trigger for `updated_at`.
- **google/uuid:** IDs.
- **JWT** with default-deny middleware.
- **Frontend:** React Native / Expo with `authenticatedFetch`. *(Confirm the exact framework before the interview.)*

## 5. Database design

**polls**

- Enums: `poll_type` (`single`, `multi`) and `poll_status` (`active`, `ended`, `deleted`).
- Flags and limits: `is_anonymous`, `allow_add_options`, `allow_change_vote`, `max_votes_per_user` (CHECK 1 to 50), and `max_options` (CHECK 2 to 20).
- `expires_at` and `ended_at` are nullable timestamps. There is a trigger that maintains `updated_at`.

**poll\_options**

- `option_text` with a length CHECK (1 to 100), and `option_order`.
- `UNIQUE(poll_id, option_order)`, which matters for the add-option race.

**poll\_votes**

- One row per (poll, user, option) with `UNIQUE(poll_id, user_id, option_id)`.
- This stops the **same option** being voted twice, but it does **not** limit a user to one row per poll. That gap is what makes the double-vote race possible.

**Key idea:** a constraint only protects the rule it actually expresses. Here, uniqueness per option is not the same as one vote per voter.

## 6. Core concepts to be able to explain

- **Check-then-act race (TOCTOU).** Checking a condition and acting on it as two separate steps, where another request can change things in between.
- **Transaction boundary.** A transaction only protects the statements inside it. Reads done on the connection pool outside it are not part of its isolation.
- **Row locking.** `SELECT ... FOR UPDATE` locks rows so concurrent transactions queue up instead of both reading the same stale state.
- **Constraints as the final arbiter.** A database constraint is the strongest guarantee, because it holds regardless of application bugs or races.
- **Unique constraint granularity.** A composite unique key only blocks exact duplicates of all its columns.
- **Partial unique index.** A uniqueness rule that applies only to rows matching a condition.
- **Soft delete.** Mark the row as deleted instead of removing it, then filter it out on reads.
- **Expiry by timestamp vs by status.** Checking `expires_at` at action time is simple, but displays can go stale unless every read re-checks it.
- **N+1 query problem.** One query per item in a loop, instead of one aggregated query.
- **Anonymity design.** Hiding voters at read time versus never storing who voted.
- **Enum types and CHECK constraints.** Push validation into the schema so bad data cannot get in.
- **Information leakage.** Returning more data than needed, like voter email addresses.

## 7. Why this, not that (design decisions)

**Why soft delete for polls?** It keeps the history and the votes, makes deletion reversible, and avoids cascading deletes. The cost is that every read must filter out deleted rows.

**Why check expiry at vote time instead of using a scheduler?** No background job is needed. The vote path is the only place where expiry matters for correctness. The downside is that lists can show an expired poll as active.

**Why separate `poll_votes` rows per option instead of one row per user?** It supports both single and multi select with the same table, and counting votes per option is a simple `GROUP BY`.

**Why delete and re-insert votes when changing a vote?** Simple and correct for both single and multi poll types. The alternative is diffing old and new selections, which is more code for little gain.

**Why validate in the service and also in the database?** The service gives friendly error messages. The CHECK constraints and enums are a safety net if some other code path writes data.

**Why allow members to add options?** It lets a group crowd-source choices, like picking a restaurant. It is opt-in per poll (`allow_add_options`), with a cap on total options.

**Why a `max_votes_per_user` setting?** Multi-select polls need a limit like "pick up to 3", which the service enforces on each vote.

**Why store `user_id` on every vote, even for anonymous polls?** Change-vote and one-person-limit rules need to know who voted. Anonymity is therefore a display feature, not true anonymity.

**Why keep `allow_change_vote` as a poll setting?** Some polls are meant to be final (a lock-in decision), others are casual. The creator chooses.

**Why `option_order` with a unique constraint?** It gives a stable display order, and the unique constraint prevents two options from taking the same position.

## 8. Bugs and gaps, each with a fix

| Issue | Why it matters | Fix |
| --- | --- | --- |
| **Double-vote race.** The "has the user voted?" check runs on the connection pool, not inside the transaction. Two simultaneous votes both see "not voted" and both insert. | A user can end up with two votes on different options in a single-select poll, even when changing votes is disabled. The most serious bug. | Run the check inside the transaction with `SELECT ... FOR UPDATE` on the poll row, or add a database rule for one vote per user in single polls. |
| **`MAX(option_order) + 1` with no lock.** Two concurrent add-option calls compute the same next number. | One fails on the unique constraint and returns a raw 500 error. | Lock the poll row first, retry on unique violation, or generate the order from a sequence. |
| **Status re-check inside the transaction is not locked.** An admin can end the poll between the check and the insert. | Votes land on an ended poll. | Lock the poll row with `FOR UPDATE` in the vote transaction. |
| **N+1 queries on the list endpoint.** Options per poll, a voters query per option, and vote checks per poll. | About 120 queries for 20 polls with 5 options each. | One aggregated query for options and counts (`array_agg` or a join), and one query for the caller's votes across all polls. |
| **Expiry is check-only.** An expired poll keeps `status = 'active'`, and lists still show it as active. | Misleading UI. | Compute the status at read time (`CASE WHEN expires_at < now()`), or add a periodic job to mark them ended. |
| **Voter emails leak.** Non-anonymous polls return voter emails to the whole group. | Exposes members' private contact data. | Return display name only. |
| **Anonymous polls still store who voted.** | It is not truly anonymous, and timing or voter counts can leak identity. | Document it as "hidden" not "anonymous", or store only aggregated tallies and a separate "has voted" marker. |
| **Single polls accept `max_votes_per_user` above 1.** | Harmless today, but the data is inconsistent. | Validate or force it to 1 for single polls. |
| **`allow_add_options` is checked in the repository, not the service.** | The rule is split across layers. | Move it to the service with the other rules. |
| **No pagination, no edit-poll endpoint, no "who hasn't voted", no notification on expiry.** | Missing features. | Add as needed. |

Fix priority: the double-vote race, the status lock, then the voter email leak, then the N+1.

## 9. Most important interview questions

**Q1. Walk me through what happens when a user votes.** The service loads the poll, checks membership, that the poll is active and not expired, and validates the number and ownership of the chosen options. The repository then opens a transaction, deletes the user's previous votes if changing is allowed, inserts the new rows, and commits.

**Q2. What race condition does your voting code have?** The "has this user already voted" check runs on the connection pool, outside the transaction. Two concurrent requests both see "no vote yet" and both insert, so a user can vote on two different options in a single-select poll.

**Q3. Why doesn't your unique constraint prevent that?** It is `UNIQUE(poll_id, user_id, option_id)`, so it only blocks the same option twice. One vote per user per poll is a different rule that the schema does not express.

**Q4. How would you fix it?** Three options. First, do the check inside the transaction after locking the poll row with `SELECT ... FOR UPDATE`. Second, for single polls add a partial unique index on `(poll_id, user_id)`. Third, use a serializable transaction and retry on conflict. Locking the poll row is the simplest.

**Q5. What is `SELECT ... FOR UPDATE` and when do you use it?** It locks the selected rows until the transaction ends, so other transactions that try to lock or modify them have to wait. You use it when you read a value and then make a decision that depends on it staying unchanged.

**Q6. How do you enforce "at most N votes" for multi-select at the database level?** A unique constraint cannot express a count limit. You would need a trigger, or an application-level lock like the poll row lock. That is why the service validates the count.

**Q7. What happens if two people add an option at the same time?** Both compute the same `MAX(option_order) + 1`. One insert hits the unique constraint and fails with a raw database error. I would lock the poll row, or retry on a unique violation.

**Q8. How does expiry work, and what is wrong with it?** The `expires_at` timestamp is checked when someone votes. Nothing changes the status, so expired polls still show as active in the list. I would compute the effective status at read time or run a periodic job.

**Q9. Are anonymous polls truly anonymous?** No. Votes are stored with `user_id`, and anonymity only hides voters on reads. True anonymity would mean storing only tallies, but that makes change-vote and one-vote-per-user impossible without a separate marker.

**Q10. Where is your N+1 problem and how would you fix it?** The list endpoint loads options per poll, voters per option, and the caller's votes per poll. I would fetch all options and counts in one grouped query, and the caller's votes for all polls in a second query, then assemble the result in memory.

**Q11. What data exposure issue do you have?** Non-anonymous polls return voters' email addresses to the whole group. They should return display names only.

**Q12. Why soft delete?** It keeps history, supports undo, and avoids cascading deletes of votes. The trade-off is remembering to filter deleted rows in every query.

**Q13. How would you test the race condition?** An integration test that fires many concurrent vote requests from the same user at a single-select poll, then asserts only one vote row exists. It should fail before the fix and pass after.

**Q14. What isolation level does your transaction run at?** The Postgres default, READ COMMITTED. Each statement sees data committed before it started, so it does not prevent the check-then-act race. Locking or a higher isolation level plus retries would.

**Q15. What would you fix first?** The double-vote race and the status lock, by locking the poll row in the vote transaction, because they break poll correctness. Then the email leak, then the N+1.

## 10. Quick-recall cheat sheet

- **Poll types:** `single` and `multi`. **Statuses:** `active`, `ended`, `deleted`.
- **Limits:** 2 to 10 options at creation, option text up to 100 characters, vote cap 1 to 50, max options 2 to 20.
- **Who can do what:** admins create, end, and delete. Members vote, view, and add options if allowed.
- **Vote storage:** one row per (poll, user, option). Changing a vote means delete then insert.
- **Constraint gap:** `UNIQUE(poll_id, user_id, option_id)` does not stop two different options by the same user.
- **Expiry:** checked at vote time only. Status is never flipped automatically.
- **Anonymous:** hides voters on reads, but `user_id` is still stored.
- **Top flaws to volunteer:** double-vote race, option-order race, status not locked, N+1 on the list, voter email leak.
- **Fix pattern:** lock the poll row with `FOR UPDATE` inside the transaction, and let a constraint be the final arbiter wherever possible.
- **Closing line:** *"The feature works for normal use, but the voting rules are enforced by checks that run outside the transaction. I know the exact fix: move the checks inside, lock the poll row, and add a constraint where the rule can be expressed in the schema."*
