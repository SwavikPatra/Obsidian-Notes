# 05 — Reliability UX (Optimistic Send, Reconnect, Backfill)

**Purpose:** make chat feel instant while staying correct after disconnects, worker kills, and missed pub/sub frames. This flow is almost entirely frontend behavior plus the history endpoint — the React app is reused verbatim from the Go project.

*Code pointer (reference only): `frontend/src/components/Chat.jsx`, `frontend/src/api.js`, `app/group/repo.py` (`history`).*

## Where it fits

```
   send()                WS (open)      ──> server echo ──> merge() ──> real bubble
     ├── pending bubble ─┤
     └── outbox (closed) ─── buffered frames ── flushed on reconnect ──┘
   onclose ──> backoff timer ──> onopen ──> flush outbox ──> loadInitial() backfill
   scroll top ──> loadOlder(before = oldest.created_at) ──> prepend older page
```

## Client-side state to remember

| State / ref | Purpose |
|---|---|
| `messages` | The rendered list (pending + confirmed), always sorted by `created_at` |
| `members` | `userID → username` map from group detail |
| `status` | `connecting` / `online` / `offline` (label shown in header) |
| `online`, `serverId`, `typing` | Ephemeral presence / server / typing UI state |
| `hasOlder`, `loadingOlder` | Infinite-scroll pagination controls |
| `wsRef` | The current socket |
| `outboxRef` | Frames typed while disconnected, in order |
| `stickToBottomRef` | Auto-scroll only when the user is near the bottom |
| `firstOpenRef` | Suppresses backfill on the very first successful connect |
| `lastTypingSentRef` | Client-side typing throttle |

`api.js` adds two details worth knowing: `VITE_WS_URL` defaults to `VITE_API_URL` with `http`→`ws` (so `http://localhost:8080` → `ws://localhost:8080`, the load balancer), and `getLastServerId()` reads the `X-Server-ID` response header set by `ServerIdMiddleware` on every response. REST and WS both go through the balancer on `:8080`, but there is no sticky session: every backend subscribes to `group:*`, so a reconnect can land on any server.

## Flow

### A. Mount

1. `GET /api/group/:id` supplies the group name and `members[]`; the client builds a `userID → username` map so history rows need no username join.
2. `loadInitial()` calls `GET /api/group/:id/messages?limit=50`, keeps any currently pending bubbles, merges the fetched rows, sets `hasOlder` from `list.length >= 50`, and scrolls to the bottom.

### B. Send (optimistic)

3. Generate a `client_msg_id` with `crypto.randomUUID()` (fallback: timestamp + random string via `newClientMsgId()`).
4. Build `{type:"message", content, client_msg_id}`.
5. If the socket is `OPEN`, send immediately; otherwise push the frame into `outboxRef`.
6. Insert a local bubble with `id = "pending-<clientMsgId>"`, the same `client_msg_id`, `sender_id = my userId`, `created_at = new Date().toISOString()`, and `pending: true`. The composer clears immediately — no waiting for the server.

### C. Receive and reconcile

7. `onmessage` parses the frame and dispatches on `type`: `server` sets the server label (from the Python `server` frame; `server_id` defaults to `PORT` when `SERVER_ID` is unset, and the 3-server setup uses 1/2/3), `presence` sets the online list, `typing` stores a 3s-lived notice, a frame with no `type` but with `content` is treated as a message; all other types (including the Python `{"type":"ping"}` text frame) are ignored.
8. `merge([frame])` processes messages in order:
   - If `client_msg_id` is present, find a message with that ID and **replace** it with the confirmed frame (`pending: false, failed: false`). This is the primary path.
   - Otherwise, if a message with the same server `id` already exists, skip it (dedup for reconnects/backfill).
   - Otherwise append it.
9. A second pass removes any remaining pending bubble of mine whose `sender_id` and `content` match an unclaimed confirmed echo — a fallback for servers/older frames that omit `client_msg_id`.
10. The list is sorted by `created_at` (tie-break by `id`) so all sources produce one stable order.

### D. Disconnect and reconnect

11. `onclose` (unless intentionally stopped) sets status `offline`, clears `online` and `serverId`, and schedules `connect` after `min(500ms × 2^attempt, 8s) × (0.7 + random×0.6)`. `onerror` closes the socket to trigger the same path.
12. On `onopen`: reset the attempt counter to 0, set status `online`, flush the outbox **in order**, then — only if this is not the first ever open — call `loadInitial()` to backfill missed messages. Skipping backfill on first connect avoids a redundant fetch right after mount.
13. `loadInitial` filters current `pending` bubbles back into the fetched list so they survive the backfill before their echoes arrive.

### E. History pagination

14. A scroll listener marks `stickToBottomRef` based on distance from the bottom (< 120px) and calls `loadOlder()` when within 80px of the top.
15. `loadOlder` uses `before = oldest.created_at`, calls `GET /api/group/:id/messages?limit=50&before=<RFC3339>`, dedups by `id`, prepends, and sets `hasOlder = false` if `has_more === false` or nothing new was added. `GroupRepo.history` builds `created_at < $2`, reads `limit + 1` rows to compute `has_more`, and returns rows in `DESC` order.
16. It captures `scrollHeight`/`scrollTop` before the prepend and restores `scrollTop = scrollHeight - prevHeight + prevTop` in the next animation frame, so the view doesn't jump.

### F. Session expiry

17. Any REST `401` clears `sessionStorage` (`chat.token`, `chat.username`) and calls the global unauthorized handler, which drops `session` state in `App`; the login screen replaces the chat. The WS effect also checks `getToken()` before each connect and logs out if the token is gone. The Python WS handler independently closes with `4401` if the token in `?token=` is invalid or expired.

Reference-only query:

```text
GET /api/group/:id/messages?limit=50&before=2026-09-27T10:42:03.123Z
→ { "messages": [...], "has_more": true }
```

## Constants

| Constant | Value | Purpose |
|---|---|---|
| `BASE_BACKOFF` | 500ms | First reconnect delay |
| `MAX_BACKOFF` | 8s | Cap on exponential growth |
| Jitter | ×(0.7–1.3) | Spread reconnects |
| `PAGE_SIZE` | 50 | History page size (API default 50, server max 100) |
| `NEAR_BOTTOM_PX` | 120 | Auto-scroll threshold |
| `TYPING_SEND_MS` | 1500ms | Typing frame throttle |
| `TYPING_LIVE_MS` | 3000ms | Typing label lifetime |

## Worked example — two sends and a drop

Alice types "hi", gets a pending bubble, and the socket is open → frame goes out with `client_msg_id=abc` through the load balancer. Before the echo returns, one backend server is killed. Her second send finds the socket closed → frame `client_msg_id=def` goes into the outbox with another pending bubble. `onclose` schedules a reconnect at ~500ms × jitter; the next attempt waits ~1s, ~2s, etc. With 3 servers, the balancer routes her reconnect to another healthy backend (no sticky session needed); `onopen` flushes `def` (and `abc` if it was never written — the outbox only holds frames that were not written), then calls `loadInitial()`. The backfill brings back the "hi" row that was saved before the crash and preserves both pending bubbles. When the echoes for `abc` and `def` arrive, `merge` replaces the pending bubbles by `client_msg_id`. The fallback pass removes any bubble matched only by sender+content. End state: four possible sends become exactly the confirmed rows, no duplicates, no ghosts.

## Key points

- **Optimistic UI hides latency** — the bubble appears before the round-trip completes.
- **`client_msg_id` is the primary correlation key**; server `id` is the dedup key for reconnect/backfill.
- **The fallback match (sender + content) is lossy** if the same text is sent twice consecutively.
- **Outbox preserves order** and is flushed before backfill.
- **Backfill is the safety net** for fire-and-forget pub/sub — not an optional feature.
- **Cursor is `created_at`, not `id`** — stable under inserts and supported by `idx_messages_group_created`.
- Server returns DESC; the client sorts ascending. Who sorts is an interview favorite.

## Topics explained

**Optimistic UI and reconciliation.** You render the expected result before confirmation, then must replace the guess with the authoritative version. The hard part is correlation: which incoming frame is the answer to which pending bubble? A client-generated UUID echoed by the server solves it exactly. Without it you guess by content, which fails for duplicate text.

**Why `id` dedup is still needed.** A message can arrive twice from different sources: once live and once from a backfill page. Matching on the server-assigned `id` prevents double rendering. The two mechanisms are complementary: `client_msg_id` upgrades *pending → confirmed*, `id` prevents *confirmed → duplicated*.

**Cursor pagination vs OFFSET.** `OFFSET n` shifts when new rows are inserted at the top of a live conversation, causing duplicates or gaps. A cursor (`created_at < before`) means "strictly older than this instant" regardless of new inserts, and `idx_messages_group_created` makes it index-backed. Reading `limit + 1` rows lets the server compute `has_more` without an expensive `COUNT(*)`.

**Exponential backoff + jitter.** Immediate retries hammer a worker that may still be recovering. Doubling the delay bounds retry rate; random jitter spreads clients so they don't all reconnect in the same millisecond (a thundering herd).

**Why pending bubbles survive backfill.** A naive history reload replaces the message array and deletes locally queued bubbles that have not been echoed. Filtering `pending` items back in after the fetch keeps the UI truthful — the user still sees what they typed.

**Scroll stability.** Prepending items increases `scrollHeight`; without adjustment the viewport jumps. Recording the old height and scroll offset and restoring `scrollTop` after the DOM update keeps the user's position anchored.

**Client-side decoding of JWT.** The browser decodes the payload only to learn its own `userId` and check expiry — it does not verify the signature (it has no secret). The server is the authority; the client just avoids obviously stale sessions.

## Failure modes

| Situation | Behavior |
|---|---|
| Socket closed while composing | Frame queued; composer stays enabled with a "will send when reconnected" hint |
| Worker killed mid-send | Message already saved is recovered by backfill; unsent frames flushed from outbox |
| Duplicate echo (live + backfill) | `id` dedup skips the second copy |
| Same text sent twice without `client_msg_id` | Fallback match is ambiguous; possible ghost bubble |
| Backfill arrives before echoes | Pending bubbles are preserved; echo still matches by `client_msg_id` |
| Token expires mid-chat | Next REST call 401 → session cleared → login screen; WS closes 4401 |
| Infinite scroll at end | `has_more=false` stops further requests; "start of conversation" shown |
| Reconnect storm | Backoff + jitter spreads attempts |
| Redis blip | Live frames missed, next reconnect backfill repairs the view |

## Summary

The UI generates a `client_msg_id`, inserts a pending bubble immediately, sends over WS or queues in the outbox, then reconciles the server echo by that ID (with `id`-based dedup and a lossy content fallback). On disconnect it retries with jittered exponential backoff, flushes the outbox first, and backfills via `GET /api/group/:id/messages` using a `created_at` cursor with `limit + 1` for `has_more`. Pending bubbles survive the backfill, and scroll position is preserved during pagination. This is what turns at-most-once pub/sub into a reliable-feeling chat.

## Possible interview questions

1. What is `client_msg_id` for? *Cue: correlate optimistic bubble with server echo.*
2. What if it is missing? *Cue: lossy fallback by sender + content.*
3. Why also dedup by server `id`? *Cue: a message can arrive from live feed and backfill.*
4. What happens to a message typed while offline? *Cue: queued in outbox, flushed in order on reconnect.*
5. Why backfill after reconnect? *Cue: pub/sub is fire-and-forget; frames may be missed.*
6. What is the reconnect strategy? *Cue: 500ms → 8s exponential + jitter.*
7. Why skip backfill on first connect? *Cue: mount already fetched history.*
8. Why cursor pagination instead of OFFSET? *Cue: stable under new inserts, index-backed.*
9. How do you compute `has_more`? *Cue: read `limit + 1` rows.*
10. Who sorts the messages? *Cue: client by `created_at`; server returns DESC.*
11. How do pending bubbles survive a backfill? *Cue: re-append locally pending messages after fetch.*
12. How do you keep scroll position when prepending older messages? *Cue: restore previous height/scrollTop in the next animation frame.*
