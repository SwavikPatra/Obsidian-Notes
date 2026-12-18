# Background Jobs: Interview Revision Notes

*Revision note for TripSquad's background work (Go + Gin + Postgres + WebSockets).*

## 1. The 30-second pitch

Everything "background" in my backend is an **in-process goroutine**. There are three timer-based jobs: two purge tickers that delete expired OAuth states and revoked tokens, and one location-session cleanup ticker. There are also two WebSocket hub loops that manage live chat and live location connections. There is no queue, no cron framework, and no graceful shutdown. It is a deliberate **single-node** design that is simple and works, with a clear upgrade path.

One line to remember: **"Goroutines and tickers, idempotent jobs, single-goroutine hubs. Simple, single-node, and I know exactly what breaks when I scale."**

## 2. The inventory

| Job | Interval | On failure | Safe to run twice? |
| --- | --- | --- | --- |
| OAuth-state purge | every 15 min | logged | Yes |
| Revoked-token purge | every 24 h | logged | Yes |
| Location session cleanup | every 1 min | **ignored silently** | Mostly (it broadcasts events) |
| Chat WebSocket hub | event-driven | n/a | n/a |
| Location WebSocket hub | event-driven | n/a | n/a |
| Heartbeat ping per connection | every 54 s | closes the connection | n/a |

There are no other tickers, crons, or queues anywhere in the backend.

## 3. How each piece works

### Purge tickers

- Started inline in `main.go` as `go func()` with `time.NewTicker`.
- Each tick runs `DELETE ... WHERE expires_at < now()`.
- **OAuth states** are short-lived tokens for connector OAuth (5 min TTL) and Google login (10 min TTL). They protect the OAuth flow, so once expired they are junk.
- **Revoked tokens** are JWTs invalidated by logout or refresh. Each row only needs to live until the token's own expiry, then it can be deleted.
- They use `context.Background()`, so there is no cancellation. They wait one full interval before the first run.
- Because the work is a plain DELETE of expired rows, **running twice or overlapping is harmless**.

### Location cleanup scheduler

- A 1-minute ticker started once from `main.go` inside the location service.
- Each run does three things:
  1. Find sessions past their expiry that are not yet stopped.
  2. For each one: stop the session, delete the current location, and broadcast a `session_end` message to the group over the WebSocket hub. If a step fails, it moves on to the next session, so one session may be half-cleaned until the next tick.
  3. A final sweep marks any remaining expired rows as stopped and removes stale current locations.
- The return value is discarded (`_ =`), so **failures are completely invisible**.

### WebSocket hubs (chat and location)

- Same pattern: **one goroutine owns all connection state** and changes it only in response to channel messages in a `select` loop (register, unregister, broadcast).
- Broadcast marshals the message, sends it to every client in that group, and **drops clients whose send buffer is full** (slow consumers) instead of blocking everyone.
- The chat hub has no mutex because only its own goroutine touches the maps. The location hub also uses an `RWMutex`.
- Each connection has two goroutines: a **ReadPump** (reads messages, handles things like `typing`) and a **WritePump** (writes messages and sends pings).
- The chat hub is started as a **side effect of the chat service constructor**. The location hub is started explicitly in `main.go`.

### Heartbeats

- Each WritePump has a **54-second ticker** that sends a WebSocket protocol ping, with a 10-second write deadline.
- The read deadline is 60 s, so 54 s keeps idle connections alive with a small margin.
- If a ping write fails, the connection closes and a deferred `Unregister` cleans it out of the hub.
- Separate from this, the client can send an app-level `{"type":"ping"}` message. That is application logic, not the protocol heartbeat.

## 4. Libraries and tools (important ones)

- **Go standard library:** goroutines, channels, `select`, `time.NewTicker`, `context`, `sync.RWMutex`.
- **gorilla/websocket** style API (ping/pong, read/write deadlines, pumps). *(Confirm the exact package.)*
- **Gin:** HTTP server, with the health endpoint (`/health/`).
- **PostgreSQL:** all purge and cleanup work is plain SQL deletes and updates.

## 5. Core concepts to be able to explain

- **Goroutine + ticker pattern.** A goroutine blocks on `ticker.C` and runs the job each tick. It is cheap, but it dies with the process and has no persistence.
- **Idempotency.** Running a job twice gives the same result as once. This is what makes "run on every node, ignore errors" acceptable for the purges.
- **Single-owner goroutine (hub pattern).** Instead of locks, one goroutine owns the state and everyone else sends it messages. "Share memory by communicating."
- **Backpressure / slow consumers.** A full per-client send buffer means drop that client, so one slow client never stalls the whole group.
- **Heartbeat vs timeout.** Ping slightly faster than the idle timeout (54 s vs 60 s), so healthy but quiet connections do not get killed, and dead ones get detected.
- **Graceful shutdown.** Stop accepting requests, let in-flight work finish, close connections cleanly, stop tickers, and close the DB. I do not have this yet.
- **Leading-edge vs trailing-edge run.** Running once at boot and then every interval, versus waiting a full interval first. Mine waits.
- **Stateless vs stateful services.** The hubs hold connection state in memory, so the service is stateful and cannot simply be replicated.
- **Pub/sub.** The usual fix for multi-node broadcasts: nodes publish to a shared bus (like Redis) and each node forwards to its own local clients.

## 6. Why this, not that (design decisions)

**Why goroutines + tickers instead of a job framework or cron?** The jobs are tiny, periodic, and idempotent. A framework (asynq, robfig/cron) adds dependencies and infrastructure I do not need at this scale. It is also easy to replace later.

**Why a ticker and not an external cron / Kubernetes CronJob?** No extra deployment pieces, and the jobs live with the code. The trade-off is that every replica runs them.

**Why is it fine that every node runs the purges?** They are `DELETE WHERE expired`, which is idempotent, so duplicates only cost a little extra DB work. It is **not** fine for the location cleanup, because duplicates would broadcast duplicate `session_end` events.

**Why one location cleanup job every minute?** Location sharing is time-boxed. One minute is a fair balance between how stale an expired session can be and DB load.

**Why a single goroutine owning the hub?** It removes locking from the hot path and avoids races by construction. The cost is a throughput ceiling of one goroutine and state that disappears with the process.

**Why drop clients with a full buffer instead of blocking?** One slow client must not delay a broadcast for everyone else. The client can reconnect.

**Why 54 seconds for the ping?** To beat the 60-second idle timeout with margin, so connections that are quiet but alive stay open.

**Why `context.Background()` in jobs?** Simplicity, since there is no shutdown signal yet. It is also the first thing I would change when adding graceful shutdown.

**Why separate chat and location hubs?** Different message types, rates, and lifetimes. High-frequency location updates should not compete with chat traffic.

## 7. Bugs and gaps, each with a fix

| Issue | Why it matters | Fix |
| --- | --- | --- |
| **No graceful shutdown.** Nothing handles SIGTERM, and `db.Close()` never runs on a signal. | WebSocket clients get reset, in-flight requests can be cut off. | `signal.NotifyContext` → `server.Shutdown(ctx)` → close hubs with close frames → stop tickers → close DB. |
| **Hub state is per-process.** | With two replicas, a client on node A never receives broadcasts from node B. | Sticky sessions plus a shared bus (Redis pub/sub) behind `Broadcast`. |
| **Location cleanup swallows errors.** | A DB outage leaves expired sessions active, with no logs. | Log errors, add a metric or alert. |
| **First purge waits a full interval.** | After boot, expired rows linger up to 15 min / 24 h. A crash-looping instance may never run the 24 h purge. | Run once at startup (`runOnce()`), then tick. |
| **Chat hub starts inside a constructor.** | Hidden side effect, harder to test, and a second constructor call would start a second hub. | Start it explicitly from `main.go` (or an `Init`/`Start` method). |
| **No leader election or jitter.** | Replicas tick in phase, so duplicate `session_end` broadcasts line up. | Leader election, a DB advisory lock, or move the cleanup to one worker. |
| **No retries, metrics, or dead-letter.** | Failures are invisible or lost. | Job library with retries, plus basic metrics. |
| **Missing cleanups.** Expired join requests, old activities/notifications, cached media rows, soft-deleted records, and poll expiry are not handled in the background. | Tables grow, and poll expiry is only checked at vote time. | Add more purge jobs, or one generic "retention" job. |
| **Health check is liveness only.** | It does not show a dead ticker or failing cleanup. | Add readiness checks and last-run timestamps. |

## 8. Most important interview questions

**Q1. How do you run background work in your app?** In-process goroutines started at boot: tickers for purging expired rows and cleaning up location sessions, and event-loop goroutines for the WebSocket hubs. There is no external queue or scheduler.

**Q2. What happens if you run two instances?** Purges are harmless because they are idempotent. But location cleanup would send duplicate `session_end` events, and the hubs would not see each other's clients, so chat and presence would be split across nodes.

**Q3. How would you make it horizontally scalable?** Put a shared bus (Redis pub/sub) behind hub broadcasts, use sticky sessions for WebSockets, and move periodic jobs to a queue/worker or a single leader (a DB advisory lock or asynq).

**Q4. What is idempotency and why does it matter here?** It means repeating an operation does not change the result. It lets me run the same purge on every node with no locks or coordination.

**Q5. Explain your WebSocket hub design.** One goroutine runs a `select` loop on Register, Unregister, and Broadcast channels and owns all client maps. Handlers just send it messages. That avoids locks and races. Each client has a ReadPump and a WritePump goroutine.

**Q6. Why no mutex on the chat hub?** Only the hub goroutine touches the maps, so there is no concurrent access. (The location hub also exposes read helpers, so it uses an RWMutex.)

**Q7. How do you handle slow WebSocket clients?** Each client has a buffered send channel. If it is full during a broadcast, the hub drops that client instead of blocking.

**Q8. Why ping every 54 seconds?** The read deadline is 60 s, so pinging a bit faster keeps idle connections alive. If a ping fails, the connection closes and gets unregistered.

**Q9. How would you implement graceful shutdown?** Catch SIGINT/SIGTERM with `signal.NotifyContext`, call `server.Shutdown` with a timeout, cancel a root context shared by the jobs, send close frames to WebSocket clients, stop tickers, then close the DB.

**Q10. What would you change first?** Graceful shutdown with a cancelable root context, and logging errors in the location cleanup. Both are cheap and fix real blind spots.

**Q11. Why not use a job queue like asynq or a cron library?** The jobs are small and idempotent, and a queue would add Redis, workers, and operations work. I would adopt one as soon as I need retries, scheduling across nodes, or heavier jobs.

**Q12. How do you know a background job is failing?** Today, only the two purge tickers log errors. The location cleanup is silent, which I know is a gap. I would add logging, metrics (last success time, error count), and an alert.

**Q13. What if the server crashes at the wrong time?** Nothing is lost permanently. The next run picks up anything expired, because the jobs are state-based (`expires_at`), not event-based. The exception is the `session_end` broadcast, which could be missed by clients.

**Q14. Is there any risk of goroutine leaks?** The ticker goroutines live for the whole process, which is intended. Per-connection pumps exit when the connection closes, and a deferred `Unregister` removes the client from the hub.

## 9. Quick-recall cheat sheet

- **Intervals:** OAuth purge 15 min, token purge 24 h, location cleanup 1 min, heartbeat 54 s (read deadline 60 s, write deadline 10 s).
- **OAuth state TTL:** 5 min (connectors), 10 min (Google login).
- **Safe to duplicate:** the purges. **Not safe:** location cleanup broadcasts.
- **Hub pattern:** `select` over Register / Unregister / Broadcast, with a ReadPump and WritePump per client.
- **Missing:** graceful shutdown, queue, cross-node fan-out, leading-edge run, error logging in cleanup, retries and metrics.
- **Upgrade path:** graceful shutdown, `runOnce()` on boot, Redis pub/sub for hubs, asynq or advisory-lock leader for jobs, retention jobs for the other tables.
- **Closing line:** *"It is intentionally single-node. I kept it simple, made the jobs idempotent so duplicates are safe, and I know exactly what I would add to scale: shutdown handling, a shared bus, and a job queue."*
