# Activity Log & Notifications: Interview Revision Notes

*Revision note for my group-app backend (Go + Gin + Postgres).*

## 1. The 30-second pitch

I built a global Gin middleware that runs **after** the handler. If the request was a successful mutation (POST/PUT/PATCH/DELETE with status below 400, by a logged-in user), it writes one row to an `activities` table. For selected routes it also creates a `notifications` row for every other group member. Activity and notifications are written in **one DB transaction**. If logging fails, the error is logged and swallowed, so the user's request never fails because of it.

One line to remember: **"One interception point, keyed by route template, same-transaction fan-out, failures never break the request."**

## 2. How the flow works

1. Request comes in, passes auth, then hits the activity middleware.
2. Middleware calls `c.Next()` first, so the real handler runs and does its work.
3. After the handler, it applies filters:
   - Not a mutating method? Skip.
   - Status 400 or above? Skip (failed requests are not activity).
   - No authenticated user? Skip.
   - Path is noise (`/auth`, `/health`, `/proxy`, `/ws`, `/notifications`, the location poll)? Skip.
4. It takes the **route template** (`/groups/:id/splits`), not the real URL, and looks up `"METHOD template"` in a map.
5. The map gives `{entity, idParam, action, notify}`. If the route is not in the map, a generic fallback derives the entity from the path and the action from the HTTP method, with `notify = false`.
6. The service opens a transaction, inserts the activity, and, if `notify` is true and there is a group, inserts one notification per member except the actor. Then it commits.
7. Any error is logged only. The response is unaffected.

**Reading side:** the app polls. A group activity feed (member-only), a cross-group personal feed (excludes my own actions), a notifications list, mark-one-read, and mark-all-read.

## 3. Where things live (for reference only)

- **Middleware + route map:** `middleware/activity.go`. This is the heart of it.
- **Repository:** the transaction, insert, and fan-out logic.
- **Service:** thin layer; adds the membership check before reading a group feed.
- **Handler + routes:** 5 endpoints (below).
- **Migrations:** 023 (activities), 024 (notifications).
- **Wiring:** `main.go`, with the middleware registered before all routes.
- **Frontend:** a service file for API calls, a util that turns an activity into readable text and an icon, a group activity screen, and a notifications screen opened from the bell.

## 4. Tech and libraries (important ones)

- **Gin:** HTTP framework. Middleware chain, `c.Next()`, `c.FullPath()`.
- **PostgreSQL** with **lib/pq** through `database/sql`: transactions, JSONB, UUIDs.
- **uuid-ossp:** `uuid_generate_v4()` for primary keys.
- **JWT auth:** default-deny auth middleware, so the user ID is available to the activity middleware.
- **Frontend:** React Native/Expo-style app using an `authenticatedFetch` wrapper and polling on screen focus. *(Confirm the exact framework before the interview.)*

## 5. Database design

**activities** (append-only audit log)

- `group_id` (nullable), `actor_user_id`, `entity_type`, `entity_id` (nullable), `action`, `metadata` JSONB, `created_at`.
- Index on `(group_id, created_at DESC)` serves the group feed query directly. Extra indexes on actor and entity.
- No `updated_at` and no deletes, since it is a log.

**notifications** (per-recipient inbox)

- `user_id` (recipient), `activity_id`, `group_id` (denormalized), `is_read`, `read_at`, `created_at`.
- Index on `(user_id, is_read, created_at DESC)` serves "my unread, newest first".
- Both foreign keys use CASCADE, so deleting a group or activity cleans up the notifications.

**Key idea:** one activity is shared, and each recipient gets their own notification row pointing to it. The activity stores *what happened*, and the notification stores *who needs to know and whether they read it*.

## 6. Core concepts to be able to explain

- **Middleware order.** Gin copies the handler chain per route at registration, so the activity middleware must be registered before the routes or they will not get it.
- **Post-handler middleware.** Code after `c.Next()` runs once the handler finishes, so I can see the final status code. That is how I record only successes.
- **Route template vs URL.** `c.FullPath()` returns `/groups/:id/splits`, not `/groups/abc123/splits`. That makes it a stable key for a lookup map.
- **Fan-out on write.** Notifications are created at write time, one per recipient, so reading the inbox is a simple indexed query. The alternative is fan-out on read, which is cheaper to write but slower and more complex to read.
- **Transactions and atomicity.** Activity plus all its notifications commit together or not at all.
- **Append-only log.** Never updated, only inserted, so it is simple, auditable, and index-friendly.
- **Denormalization.** `group_id` is copied onto notifications to avoid a join on every inbox read.
- **JSONB gotcha with lib/pq.** Passing `[]byte` is sent as `bytea` and Postgres errors with "unsupported jsonb version". Passing `string(metadata)` fixes it.
- **Non-blocking is not async.** I swallow errors, but the insert still runs synchronously before the response is flushed. So the request cannot fail from logging, but it can get slower.
- **Polling vs push.** Clients poll on screen focus. There is no websocket or push channel for notifications.

## 7. Why this, not that (design decisions)

**Why middleware instead of calling a logger in each handler?** One place to maintain, handlers stay clean, and nobody can forget to log. The cost is a central map that must be kept in sync with the routes. The generic fallback covers that gap, but with less detail.

**Why run it after the handler, not before?** I only want to log things that actually succeeded. Before the handler I would not know the outcome and would log failed attempts.

**Why swallow errors?** Availability over durability. A failed audit insert should not turn a successful action into an error for the user. The trade-off is that an activity can be silently lost, so I log it.

**Why synchronous, not a background worker or queue?** Simplicity and transactional consistency at current scale. A queue adds infrastructure, retries, and ordering concerns. The honest trade-off is added request latency, especially for big groups.

**Why one transaction for activity and notifications?** They must never disagree: no notification without its activity, and no activity that was supposed to notify but did not. It is simple atomicity without an outbox.

**Why separate `activities` and `notifications` tables?** Different lifecycles and different readers. Activities are a shared, immutable history. Notifications are per-user and mutable (read state). Merging them would duplicate the event data for every recipient.

**Why a route map keyed by `METHOD + template`?** O(1) lookup, explicit control over entity name, action, and whether to notify, and no URL parsing at runtime.

**Why a `notify` flag per route?** Not every event deserves a notification. Creating a poll does, updating a profile does not. It is the cheapest form of noise control.

**Why skip some paths?** Signal vs noise: `/auth` (noisy and sensitive), `/proxy` and `/ws` (not business actions), `/notifications` (logging reads of notifications would be meta-noise), and the location poll (very high frequency, so only start and stop are tracked).

**Why exclude my own actions from my personal feed?** The feed answers "what did others do?". I already know what I did. My own events still show in the group feed.

**Why `POST /notifications/read-all` and not PUT?** Gin's PUT tree already has `/notifications/:id/read`. A `PUT /notifications/read-all` would clash with the wildcard segment and panic at registration. POST avoids the conflict.

**Why polling instead of websockets/push?** Much simpler, with no connection management, and fine for a non-urgent feed. The cost is delay and extra requests.

**Why UUID primary keys?** No guessable IDs, easy to generate anywhere, and safe to expose in URLs. The cost is larger indexes than integers.

## 8. Bugs and gaps, each with a fix

| Issue | Why it matters | Fix |
| --- | --- | --- |
| **Canceled context.** Recording uses the request context after `c.Next()`. If the client disconnects, the insert can be canceled and the activity is lost. | Silent data loss, and the notifications roll back too. | Use a detached context (`context.WithoutCancel`) or a fresh context with a timeout. |
| **O(members) inserts.** One INSERT per recipient in the request path. | A 500-member group means 500 inserts before the response. | Single `INSERT ... SELECT` from `group_members`, or move to an async worker. |
| **NULL-group activities are unreachable.** Profile updates and group creation have no group, and feed queries inner-join on group. | Write-only data that nobody sees. | Add a personal "my activity" query, or stop recording them. |
| **No-op updates still log.** Any 2xx counts. | Noisy, misleading history. | Diff before/after, or let handlers signal "changed". |
| **Stale map entry.** An itinerary route is in the map but never registered. | Dead config, misleading if ever wired. | Delete it, and add a test that map keys match registered routes. |
| **Metadata always `{}`.** | The log says *what* but not *what changed*. | Let handlers put details into the Gin context for the middleware to store. |
| **No pagination.** Only `limit` (max 200). | "Load older" is impossible. | Cursor pagination on `(created_at, id)`. |
| **No retention.** Tables grow forever. | Storage and query cost over time. | Scheduled purge or partitioning by month. |
| **No unread-count endpoint, no mute settings.** | Client derives the count, and users cannot opt out. | Add `GET /notifications/unread-count` and a per-user preferences table. |

## 9. Most important interview questions

**Q1. Walk me through what happens when a user creates a split.** Auth passes, the handler creates the split, then the middleware sees a POST with status 2xx. It looks up `POST /groups/:id/splits`, finds notify = true, opens a transaction, inserts the activity, inserts a notification for each other member, and commits. If anything fails, it logs and the user still gets their success response.

**Q2. Is your logging really non-blocking?** No. It never *fails* the request, but it is synchronous, so it adds latency. "Non-blocking" here means error-isolated, not asynchronous.

**Q3. What happens if the server crashes right after the handler but before the activity is written?** The action happened but is not logged. That is the cost of recording after the handler outside the handler's own transaction. To be strictly consistent I would write the activity inside the handler's transaction, or use an outbox pattern.

**Q4. How would you scale this to 100k users or very large groups?** Batch the fan-out insert, move it to a queue plus worker (outbox pattern), add cursor pagination and retention, and consider fan-out on read for very large groups.

**Q5. Why not an outbox pattern or message queue now?** It would decouple latency and add retries, but it also adds infrastructure and complexity. At my scale, a same-transaction insert is simpler and gives atomicity for free. I know where it breaks, and the queue is my upgrade path.

**Q6. What is the weakest part of this design?** The canceled-context bug: a disconnecting client can silently drop the audit record. Close second is the synchronous O(members) fan-out.

**Q7. How do you keep the route map from drifting out of sync?** Currently the generic fallback handles unknown routes, but with less detail. I would add a startup or test check that compares map keys with registered routes, which would also catch the stale entry.

**Q8. Why use `c.FullPath()` and not the request URL?** The URL contains concrete IDs, so I would need to parse or pattern-match it. The template is stable and directly usable as a map key.

**Q9. Why does the middleware have to be registered before the routes?** Gin builds each route's handler chain at registration time. Middleware added later does not apply to routes already registered.

**Q10. How do you secure the activity feed?** The feed endpoint checks membership in the service layer before reading. Notification read/mark operations are scoped to the owning user, and anything else returns 404 so it does not leak existence.

**Q11. What was the JSONB problem you hit?** lib/pq sends `[]byte` as `bytea`, so Postgres rejected it as invalid JSONB. Casting to `string` makes it a text parameter that Postgres parses as JSON.

**Q12. Why store `group_id` on notifications when it is derivable from the activity?** It is a deliberate denormalization to avoid a join on the most frequent query and to allow direct group-level filtering. The cost is some redundancy.

**Q13. Would you notify through push notifications?** Yes, as the next step. The notifications table stays the source of truth, and a worker would read new rows and send push (FCM/APNs), so push is an addition, not a rewrite.

**Q14. How would you add per-user notification preferences?** A preferences table keyed by user and event type (or group). During fan-out I would filter recipients through it, ideally in the same `INSERT ... SELECT`.

**Q15. How would you test this?** Integration tests with a real test DB: send a request, assert the activity and notification rows (and that none exist for failed requests, skipped paths, or for the actor). Plus a unit test that the route map matches registered routes.

## 10. Quick-recall cheat sheet

- **Recorded:** POST/PUT/PATCH/DELETE, status below 400, authenticated user.
- **Skipped prefixes:** `/auth`, `/health`, `/proxy`, `/ws`, `/notifications`, plus the location poll (only start/stop tracked).
- **Notify recipients:** all group members except the actor, and only when `notify` is true and a group exists.
- **Endpoints (5):** group activity, personal feed, list notifications, mark one read (PUT), mark all read (**POST**).
- **Limit:** default 50, clamped between 1 and 200.
- **Tables:** `activities` (append-only), `notifications` (per-user, with read state).
- **Top three flaws to volunteer:** canceled context, O(members) synchronous fan-out, NULL-group rows unreachable.
- **Upgrade path:** detached context, batched insert, outbox + worker, cursor pagination, retention, push channel.
- **Closing line:** *"I chose the simplest design that is atomic and low-maintenance, I know exactly where it stops scaling, and I know what I would change first."*