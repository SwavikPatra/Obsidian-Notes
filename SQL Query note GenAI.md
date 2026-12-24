---

## tags: [interview, genai-support, sql] created: 2026-12-19 role: GenAI support engineer (client round) count: 35

# SQL Interview Query Bank

35 support-style queries with explained answers. Try to write each query yourself before reading the answer.

|Section|Queries|
|---|---|
|[[#Basics]]|6|
|[[#Aggregation]]|7|
|[[#Joins]]|7|
|[[#Classic puzzles]]|5|
|[[#Dates and NULL]]|5|
|[[#Window functions]]|3|
|[[#Concepts]]|2|

## Practice tables

All queries use these four tables. Create them in any database (SQLite, PostgreSQL, MySQL) and add a few rows of your own.

```sql
CREATE TABLE users (
    id          INT PRIMARY KEY,
    name        VARCHAR(100),
    email       VARCHAR(150),
    country     VARCHAR(50),
    created_at  TIMESTAMP
);

CREATE TABLE agents (
    id    INT PRIMARY KEY,
    name  VARCHAR(100),
    team  VARCHAR(50)
);

CREATE TABLE tickets (
    id           INT PRIMARY KEY,
    user_id      INT,            -- who raised it
    agent_id     INT,            -- NULL means unassigned
    subject      VARCHAR(200),
    status       VARCHAR(20),    -- 'open', 'pending', 'resolved'
    priority     VARCHAR(20),    -- 'low', 'medium', 'high'
    created_at   TIMESTAMP,
    resolved_at  TIMESTAMP       -- NULL until resolved
);

CREATE TABLE api_logs (
    id          INT PRIMARY KEY,
    user_id     INT,
    endpoint    VARCHAR(100),
    status      INT,             -- HTTP status code
    latency_ms  INT,
    created_at  TIMESTAMP
);
```

## How to use

- Read the question, write the query yourself, then compare with the answer.
- Missed or shaky? Add `#shaky` next to the question and search that tag for a second pass.
- Remember the order SQL actually runs in: `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`, `LIMIT`. Most "why doesn't this work" bugs come from forgetting it.
- Date functions differ between databases. Where it matters, both PostgreSQL and MySQL versions are shown.

---

## Basics

#### 1. List all open tickets.

```sql
SELECT id, subject, priority
FROM tickets
WHERE status = 'open';
```

`WHERE` filters rows before anything else happens. Select only the columns you need instead of `*`; it is faster and shows you know what the output is for.

#### 2. Show the 5 most recent tickets.

```sql
SELECT *
FROM tickets
ORDER BY created_at DESC
LIMIT 5;
```

`ORDER BY ... DESC` puts the newest first and `LIMIT` keeps the top 5. SQL Server uses `SELECT TOP 5` instead of `LIMIT`, and Oracle uses `FETCH FIRST 5 ROWS ONLY`.

#### 3. Find users from India or Nepal.

```sql
SELECT name, country
FROM users
WHERE country IN ('India', 'Nepal');
```

`IN` is a cleaner version of several `OR` conditions. It works the same for any list, or for a subquery returning one column.

#### 4. Find users with a Gmail address.

```sql
SELECT name, email
FROM users
WHERE email LIKE '%@gmail.com';
```

In `LIKE`, `%` matches any number of characters and `_` matches exactly one. A pattern that starts with `%` cannot use a normal index, so on huge tables it is slow.

#### 5. High priority tickets created in December 2026.

```sql
SELECT id, subject
FROM tickets
WHERE priority = 'high'
  AND created_at >= '2026-12-01'
  AND created_at <  '2027-01-01';
```

Use a half-open range (`>=` start, `<` next period start) with timestamps. `BETWEEN '2026-12-01' AND '2026-12-31'` silently drops everything after midnight on December 31, which is a classic bug.

#### 6. List the distinct countries of users, sorted.

```sql
SELECT DISTINCT country
FROM users
ORDER BY country;
```

`DISTINCT` removes duplicate rows from the result. It applies to the whole selected row, so `SELECT DISTINCT country, name` would return unique pairs, not unique countries.

---

## Aggregation

#### 7. Count tickets per status.

```sql
SELECT status, COUNT(*) AS total
FROM tickets
GROUP BY status;
```

`GROUP BY` collapses rows into one row per group, and aggregate functions like `COUNT` work on each group. Every selected column must be either in the `GROUP BY` or inside an aggregate.

#### 8. Which 5 endpoints had the most server errors since 18 December?

```sql
SELECT endpoint, COUNT(*) AS errors
FROM api_logs
WHERE status >= 500
  AND created_at >= '2026-12-18'
GROUP BY endpoint
ORDER BY errors DESC
LIMIT 5;
```

This is the most typical support query: filter first, group, then rank. In a real investigation replace the literal date with `CURRENT_DATE` to mean "today".

#### 9. Average and maximum latency per endpoint, slowest first.

```sql
SELECT endpoint,
       ROUND(AVG(latency_ms), 1) AS avg_ms,
       MAX(latency_ms)           AS max_ms
FROM api_logs
GROUP BY endpoint
ORDER BY avg_ms DESC;
```

You can sort by an alias like `avg_ms` because `ORDER BY` runs after `SELECT`. Showing the max next to the average exposes endpoints that are mostly fine but have bad outliers.

#### 10. Which users raised more than 3 tickets?

```sql
SELECT user_id, COUNT(*) AS ticket_count
FROM tickets
GROUP BY user_id
HAVING COUNT(*) > 3;
```

`HAVING` filters groups after aggregation. `WHERE` cannot use `COUNT(*)` because it runs before grouping happens.

#### 11. Endpoints with at least 2 server errors since 18 December (WHERE and HAVING together).

```sql
SELECT endpoint, COUNT(*) AS errors
FROM api_logs
WHERE status >= 500
  AND created_at >= '2026-12-18'
GROUP BY endpoint
HAVING COUNT(*) >= 2;
```

The rule of thumb: `WHERE` filters individual rows before grouping, `HAVING` filters whole groups after. Interviewers love asking you to explain this difference.

#### 12. How many tickets were created per day?

```sql
SELECT DATE(created_at) AS day, COUNT(*) AS tickets
FROM tickets
GROUP BY DATE(created_at)
ORDER BY day;
```

`DATE()` strips the time part so all tickets from the same day group together. The same idea works for months, or for hours when you hunt for a spike.

#### 13. Failure percentage per endpoint.

```sql
SELECT endpoint,
       ROUND(100.0 * SUM(CASE WHEN status >= 500 THEN 1 ELSE 0 END) / COUNT(*), 2) AS failure_pct
FROM api_logs
GROUP BY endpoint
ORDER BY failure_pct DESC;
```

`CASE` inside `SUM` is the standard trick for conditional counting. Multiply by `100.0` (not `100`) so the division doesn't get truncated to an integer in databases that do integer division.

---

## Joins

#### 14. Show each ticket with the name of the user who raised it.

```sql
SELECT t.id, t.subject, u.name
FROM tickets t
JOIN users u ON u.id = t.user_id;
```

`JOIN` is the same as `INNER JOIN`: only rows with a match on both sides survive. Table aliases (`t`, `u`) keep the query readable.

#### 15. Find users who never raised a ticket.

```sql
SELECT u.id, u.name
FROM users u
LEFT JOIN tickets t ON t.user_id = u.id
WHERE t.id IS NULL;
```

`LEFT JOIN` keeps every user, and fills ticket columns with `NULL` when there is no match. Filtering for `NULL` on the right side then leaves only the users with no tickets. This "anti-join" is one of the most asked patterns.

#### 16. Tickets per agent, including agents with zero tickets.

```sql
SELECT a.name, COUNT(t.id) AS tickets
FROM agents a
LEFT JOIN tickets t ON t.agent_id = a.id
GROUP BY a.id, a.name
ORDER BY tickets DESC;
```

Count `t.id`, not `*`. `COUNT(*)` counts the row itself, so an agent with no tickets would show 1 instead of 0. `COUNT(column)` skips `NULL`.

#### 17. Top 3 users by number of tickets, with names.

```sql
SELECT u.name, COUNT(*) AS ticket_count
FROM users u
JOIN tickets t ON t.user_id = u.id
GROUP BY u.id, u.name
ORDER BY ticket_count DESC
LIMIT 3;
```

Join first, group second, then sort and limit. Group by `u.id` as well as the name, because two different users can share the same name.

#### 18. List all unassigned tickets.

```sql
SELECT id, subject, created_at
FROM tickets
WHERE agent_id IS NULL;
```

Use `IS NULL`, never `= NULL`. Comparing anything to `NULL` with `=` gives "unknown", not true, so that query returns nothing.

#### 19. Show each ticket with the user name and agent name, keeping unassigned tickets.

```sql
SELECT t.id, u.name AS user_name, a.name AS agent_name
FROM tickets t
JOIN users u       ON u.id = t.user_id
LEFT JOIN agents a ON a.id = t.agent_id;
```

Mixing join types is normal. The user always exists, so `JOIN` is fine there, but an unassigned ticket has no agent, so `LEFT JOIN` keeps it. Using `JOIN` for the agent would silently hide those tickets.

#### 20. Users who hit a server error but never raised a ticket.

```sql
SELECT DISTINCT u.id, u.name
FROM users u
JOIN api_logs l ON l.user_id = u.id
WHERE l.status >= 500
  AND NOT EXISTS (
        SELECT 1 FROM tickets t WHERE t.user_id = u.id
  );
```

These are the silent sufferers a support team wants to reach out to. Prefer `NOT EXISTS` over `NOT IN`: if the subquery returns even one `NULL`, `NOT IN` returns no rows at all, which is a nasty trap.

---

## Classic puzzles

#### 21. Find duplicate emails in users.

```sql
SELECT email, COUNT(*) AS times
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

Group by the column that should be unique and keep groups bigger than one. This is the most common data-quality check, and it is the first half of the "delete duplicates" question below.

#### 22. Find the second highest latency.

```sql
SELECT MAX(latency_ms) AS second_highest
FROM api_logs
WHERE latency_ms < (SELECT MAX(latency_ms) FROM api_logs);
```

The inner query finds the highest value, and the outer one finds the highest value below it, so duplicates of the top value don't confuse it. For the Nth highest, use `DENSE_RANK()` (see the window section) or `ORDER BY ... LIMIT 1 OFFSET N-1` on distinct values.

#### 23. Delete duplicate users, keeping the lowest id for each email.

```sql
DELETE FROM users
WHERE id NOT IN (
    SELECT MIN(id)
    FROM users
    GROUP BY email
);
```

Keep one row per email (the smallest id) and delete the rest. In MySQL you cannot select from the table you are deleting from directly, so wrap the subquery in another `SELECT * FROM (...) AS keep`. Always run it as a `SELECT` first to check what would be deleted.

#### 24. Users who raised a ticket AND hit a server error.

```sql
SELECT user_id FROM tickets
INTERSECT
SELECT user_id FROM api_logs WHERE status >= 500;
```

`INTERSECT` returns rows present in both results, `UNION` combines them, and `EXCEPT` (or `MINUS` in Oracle) gives rows in the first but not the second. MySQL supports `INTERSECT` only from version 8.0.31; before that, use `JOIN` or `EXISTS`.

#### 25. Latest ticket for each user (without window functions).

```sql
SELECT t.*
FROM tickets t
JOIN (
    SELECT user_id, MAX(created_at) AS last_at
    FROM tickets
    GROUP BY user_id
) m ON m.user_id = t.user_id
   AND m.last_at = t.created_at;
```

The subquery finds each user's newest timestamp, then the join pulls back the full rows. It's the classic "greatest-N-per-group" pattern. If two tickets share the exact same timestamp you get both, which is why the window version (query 31) is often cleaner.

---

## Dates and NULL

#### 26. Average resolution time in hours for resolved tickets.

```sql
-- PostgreSQL
SELECT AVG(EXTRACT(EPOCH FROM (resolved_at - created_at)) / 3600) AS avg_hours
FROM tickets
WHERE resolved_at IS NOT NULL;

-- MySQL
SELECT AVG(TIMESTAMPDIFF(HOUR, created_at, resolved_at)) AS avg_hours
FROM tickets
WHERE resolved_at IS NOT NULL;
```

Subtract the two timestamps and convert to hours. The `IS NOT NULL` filter makes the intent clear: unresolved tickets have no resolution time yet. This is a typical support metric, so it's worth knowing by heart.

#### 27. Tickets still unresolved after 7 days.

```sql
-- PostgreSQL
SELECT id, subject, created_at
FROM tickets
WHERE resolved_at IS NULL
  AND created_at < CURRENT_DATE - INTERVAL '7 days';

-- MySQL
SELECT id, subject, created_at
FROM tickets
WHERE resolved_at IS NULL
  AND created_at < CURDATE() - INTERVAL 7 DAY;
```

This is the SLA-breach style query: still open, and older than a threshold. The two databases write the date arithmetic slightly differently, but the logic is identical.

#### 28. Show the agent name for each ticket, or "Unassigned".

```sql
SELECT t.id,
       COALESCE(a.name, 'Unassigned') AS agent
FROM tickets t
LEFT JOIN agents a ON a.id = t.agent_id;
```

`COALESCE` returns the first non-`NULL` value from its arguments. It's the standard way to give `NULL` a readable default in reports.

#### 29. Count all tickets and resolved tickets in one query.

```sql
SELECT COUNT(*)           AS all_tickets,
       COUNT(resolved_at) AS resolved_count
FROM tickets;
```

`COUNT(*)` counts rows, while `COUNT(column)` counts only rows where that column is not `NULL`. Since `resolved_at` is `NULL` until resolution, it doubles as a resolved counter. This difference comes up in interviews very often.

#### 30. At which hour of the day do server errors peak? (your 3 AM question)

```sql
-- PostgreSQL
SELECT EXTRACT(HOUR FROM created_at) AS hr, COUNT(*) AS errors
FROM api_logs
WHERE status >= 500
GROUP BY hr
ORDER BY errors DESC;

-- MySQL
SELECT HOUR(created_at) AS hr, COUNT(*) AS errors
FROM api_logs
WHERE status >= 500
GROUP BY hr
ORDER BY errors DESC;
```

If the top hour is 3 or 4 every day, that backs up the "something scheduled runs then" theory from your interview. Being able to say "I would check this with a query like this" makes the 3 AM answer much stronger.

---

## Window functions

Window functions are a step above the basics, but they come up often enough in interviews to be worth knowing at this level.

#### 31. Top 3 slowest requests per endpoint.

```sql
SELECT endpoint, id, latency_ms
FROM (
    SELECT endpoint, id, latency_ms,
           ROW_NUMBER() OVER (
               PARTITION BY endpoint
               ORDER BY latency_ms DESC
           ) AS rn
    FROM api_logs
) ranked
WHERE rn <= 3;
```

`PARTITION BY` restarts the numbering for each endpoint, and `ORDER BY` inside `OVER` decides who gets number 1. You need the subquery because `WHERE` can't see window results directly. This is the standard "top N per group" answer.

#### 32. Rank agents by number of resolved tickets.

```sql
SELECT agent_id,
       COUNT(*) AS resolved,
       RANK() OVER (ORDER BY COUNT(*) DESC) AS rnk
FROM tickets
WHERE status = 'resolved'
GROUP BY agent_id;
```

The three ranking functions differ on ties: `ROW_NUMBER` never ties (1,2,3,4), `RANK` leaves gaps after ties (1,1,3,4), and `DENSE_RANK` doesn't (1,1,2,3). Knowing this difference is the usual follow-up question.

#### 33. Running total of tickets per day.

```sql
SELECT day,
       cnt,
       SUM(cnt) OVER (ORDER BY day) AS running_total
FROM (
    SELECT DATE(created_at) AS day, COUNT(*) AS cnt
    FROM tickets
    GROUP BY DATE(created_at)
) d
ORDER BY day;
```

Aggregate first in the subquery, then use `SUM() OVER (ORDER BY ...)` to accumulate. A close cousin is `LAG(cnt) OVER (ORDER BY day)`, which fetches the previous day's value so you can compute day-over-day change.

---

## Concepts

#### 34. This query is slow on a big table. What do you do?

```sql
-- Slow: scans the whole api_logs table
SELECT * FROM api_logs
WHERE endpoint = '/chat' AND created_at >= '2026-12-18';

-- Add an index that matches the filter
CREATE INDEX idx_logs_endpoint_created
    ON api_logs (endpoint, created_at);

-- Check that the database now uses it
EXPLAIN SELECT * FROM api_logs
WHERE endpoint = '/chat' AND created_at >= '2026-12-18';
```

An index is like a book's index: the database jumps to matching rows instead of reading every page. Column order matters in a composite index (equality filter first, range filter second). Trade-offs: indexes take storage and slow down inserts and updates. Also, wrapping an indexed column in a function (for example `WHERE DATE(created_at) = ...`) can stop the index from being used.

#### 35. DELETE vs TRUNCATE vs DROP?

```sql
-- Removes only matching rows, can be rolled back, fires triggers
DELETE FROM api_logs WHERE created_at < '2026-01-01';

-- Removes ALL rows quickly, keeps the table structure
TRUNCATE TABLE api_logs;

-- Removes the entire table (structure and data)
DROP TABLE api_logs;
```

`DELETE` is selective and logged row by row, so it's slower but safe inside a transaction. `TRUNCATE` is a fast reset with no `WHERE`, and in some databases it can't be rolled back. `DROP` deletes the table itself. A safe habit on production: run a `SELECT` with the same `WHERE` first, and wrap changes in `BEGIN ... COMMIT` so you can `ROLLBACK` if the row count looks wrong.