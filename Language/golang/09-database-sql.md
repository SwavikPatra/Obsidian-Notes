---
tags: [golang, database, sql, postgres, transactions, interview]
status: learning
last-reviewed: 2026-12-16
---
# `database/sql`: Pool, Queries, Transactions & NULLs

## The basics
`*sql.DB` is **not a single connection**. It is a pool of connections that Go manages for you, and it is safe for concurrent use. Create it **once** at startup and share it.
```go
db, err := sql.Open("postgres", dsn) // validates arguments only: does NOT connect yet
if err != nil { return err }
defer db.Close()

ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()
if err := db.PingContext(ctx); err != nil { // actually opens a connection to verify it works
    return err
}
```
You also need a driver, registered with a blank import (`_ "github.com/lib/pq"` or `_ "github.com/jackc/pgx/v5/stdlib"`). Placeholders depend on the database: `$1, $2` for Postgres, `?` for MySQL.

## Connection pool settings
```go
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(25)
db.SetConnMaxLifetime(30 * time.Minute)
db.SetConnMaxIdleTime(5 * time.Minute)
```
**`MaxOpenConns`**: maximum connections open at once (in use + idle).
- Default is **0 = unlimited**, which can overwhelm the database under load.
- When the limit is reached, new queries **wait** for a free connection (they block until one frees up or the context ends).
- Size it from the database's `max_connections` divided by the number of app instances, leaving headroom for migrations and admin tools.

**`MaxIdleConns`**: connections kept open and ready in the pool.
- Default is **2**, which is usually too low for a busy service. Too few idle connections means constant reconnecting, with TCP, TLS and auth overhead on every burst.
- For steady services, set it equal to `MaxOpenConns`. Go caps it to `MaxOpenConns` automatically.

**`ConnMaxLifetime`**: the longest a connection may be reused before being closed and replaced.
- Default is 0 (reuse forever). Long-lived connections can be silently killed by firewalls, load balancers, or server idle timeouts, giving `driver: bad connection` errors.
- Set it well below the shortest such timeout, for example 30 minutes. It also helps spread load after a database failover.

**`ConnMaxIdleTime`**: how long an idle connection may sit unused before being closed. It lets the pool shrink after a traffic spike, while `ConnMaxLifetime` still recycles busy connections.

**Monitoring:** `db.Stats()` returns `OpenConnections`, `InUse`, `Idle` and `WaitCount`/`WaitDuration`. A growing `WaitCount` means the pool is too small or connections are leaking.

## Query, QueryRow and Exec
Always use the `...Context` versions so a cancelled request aborts the query and frees the connection (see [[06-concurrency-sync-context-race]]).
```go
// one row
var name string
err := db.QueryRowContext(ctx, `SELECT name FROM users WHERE id = $1`, id).Scan(&name)
if errors.Is(err, sql.ErrNoRows) { return ErrNotFound } // "no row" is an error you must handle
if err != nil { return err }

// many rows
rows, err := db.QueryContext(ctx, `SELECT id, name FROM users WHERE active = $1`, true)
if err != nil { return err }
defer rows.Close() // releases the connection back to the pool
for rows.Next() {
    var u User
    if err := rows.Scan(&u.ID, &u.Name); err != nil { return err }
    users = append(users, u)
}
if err := rows.Err(); err != nil { return err } // errors that ended the loop early

// no rows returned (INSERT / UPDATE / DELETE)
res, err := db.ExecContext(ctx, `UPDATE users SET name = $1 WHERE id = $2`, name, id)
n, _ := res.RowsAffected()
```
- **`rows.Close()` matters.** A forgotten `Close` keeps the connection checked out. Do that often enough and the pool runs dry and the app hangs. `Next()` returning false closes automatically, but `defer rows.Close()` protects early returns.
- **Check `rows.Err()`** after the loop, since a network failure mid-scan just makes `Next()` return false.
- `QueryRow` defers its error until `Scan`.

## SQL injection and placeholders
**Never** build SQL by concatenating user input (`"... WHERE name = '" + input + "'"`). Pass values as arguments (`$1`, `?`) so the driver sends them separately from the SQL text. Placeholders work for **values only**, not for table or column names. If a column name is dynamic, validate it against an allow-list.

## Transactions
A transaction groups statements so they all succeed or none do (for example, moving money between accounts).
```go
func Transfer(ctx context.Context, db *sql.DB, from, to int, amt int64) error {
    tx, err := db.BeginTx(ctx, nil)
    if err != nil { return err }
    defer tx.Rollback() // safe after Commit (it becomes a no-op), so every error path rolls back

    if _, err := tx.ExecContext(ctx, `UPDATE accounts SET balance = balance - $1 WHERE id = $2`, amt, from); err != nil {
        return err
    }
    if _, err := tx.ExecContext(ctx, `UPDATE accounts SET balance = balance + $1 WHERE id = $2`, amt, to); err != nil {
        return err
    }
    return tx.Commit()
}
```
- A transaction **holds one connection** until `Commit` or `Rollback`. Forgetting both leaks it.
- Run every statement of the transaction on `tx`, not `db`. Using `db` inside runs outside the transaction on another connection.
- Keep transactions short. Don't make HTTP calls inside them, because locks stay held while you wait.
- Deadlocks happen when two transactions lock rows in opposite orders. Lock in a consistent order, and be ready to retry. (Hint: isolation levels such as Read Committed and Serializable trade consistency for concurrency.)

## NULL handling
A SQL `NULL` cannot be scanned into a plain `string` or `int`, because Go has no null for them, and `Scan` returns an error.
```go
var nick sql.NullString          // {String, Valid}: Valid is false when NULL
db.QueryRowContext(ctx, q).Scan(&nick)
if nick.Valid { fmt.Println(nick.String) }

var age *int                      // pointer: nil means NULL (also encodes to JSON null)
```
Options: `sql.NullString`/`NullInt64`/`NullTime`, pointer fields, or `COALESCE(col, '')` in the SQL. Pointers are the most convenient for JSON APIs.

## Prepared statements
`db.PrepareContext` parses a statement once and reuses it, which helps when the same query runs many times. The pool prepares it on each connection as needed, and you must `Close()` it. For most code, plain parameterized queries are enough.

## Example: a small repository layer
Keep SQL in one place, translate database errors into your own errors, and expose an interface the service can mock (see [[03-pointers-interfaces-memory]]).
```go
type UserRepo struct{ db *sql.DB }

func NewUserRepo(db *sql.DB) *UserRepo { return &UserRepo{db: db} }

func (r *UserRepo) Find(ctx context.Context, id int) (*User, error) {
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second) // per-query deadline
    defer cancel()

    var u User
    err := r.db.QueryRowContext(ctx,
        `SELECT id, name, email FROM users WHERE id = $1`, id,
    ).Scan(&u.ID, &u.Name, &u.Email)
    switch {
    case errors.Is(err, sql.ErrNoRows):
        return nil, ErrNotFound // callers don't need to know about database/sql
    case err != nil:
        return nil, fmt.Errorf("find user %d: %w", id, err)
    }
    return &u, nil
}
```
The service layer depends on a `UserStore` interface, the handler maps `ErrNotFound` to a 404, and tests use a fake store instead of a real database.

## Common problems
- **N+1 queries:** fetching a list, then running one query per item inside a loop. Fix with a `JOIN` or `WHERE id = ANY($1)` to fetch everything in one round trip.
- **Connection leaks:** unclosed `rows`, or a transaction with neither `Commit` nor `Rollback`. Symptom: `InUse` stays at max and requests hang.
- **Pool exhaustion:** too many concurrent goroutines for `MaxOpenConns`. Bound concurrency with a worker pool (see [[07-concurrency-patterns]]).
- **Bad connection errors:** usually a missing `ConnMaxLifetime` or `ConnMaxIdleTime`.
- **Missing index:** slow queries hold connections longer, which looks like pool exhaustion. Check with `EXPLAIN`.
- Hint: `sqlx` reduces scanning boilerplate, `pgx` is a popular Postgres driver, GORM is a full ORM, and tools like `golang-migrate` handle schema migrations.

## Interview Q&A
**Is `*sql.DB` a connection?** No. It is a concurrency-safe pool, created once and shared.

**What does `sql.Open` do?** It only prepares the handle. Call `PingContext` to verify the database is reachable.

**What happens when `MaxOpenConns` is reached?** New queries block until a connection is free (or the context ends).

**Why is the default `MaxIdleConns` of 2 a problem?** Under bursts it forces constant opening and closing of connections instead of reusing warm ones.

**Why `defer tx.Rollback()` right after `BeginTx`?** It guarantees cleanup on any early return, and it is harmless after a successful commit.

**How do you handle NULL columns?** `sql.NullXxx`, pointers, or `COALESCE`.

**What is the N+1 problem?** One query for the list plus N queries for details. Replace it with a join or a batched `IN` query.

## Related
[[06-concurrency-sync-context-race]] (contexts abort queries), [[07-concurrency-patterns]], [[08-http-and-resilience]] (same idea of connection reuse), [[02-functions-defer-errors]] (`errors.Is(err, sql.ErrNoRows)`)
