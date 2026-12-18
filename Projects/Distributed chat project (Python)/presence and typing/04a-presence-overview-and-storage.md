# 04a — Presence & Typing: Overview and Storage

**Series:** 04a Overview & Storage → 04b Presence Lifecycle → 04c Flusher → 04d Typing & Patterns

**Purpose:** show who is online in a group and who is typing. Both are _ephemeral signals_: they must reach every worker, but they must never flood the network at scale. Both reuse the message pub/sub channel (`group:<id>`); no separate transport exists.

_Code pointers (reference only): `app/ws/hub.py` (dirty set, flusher), `app/ws/client.py` (join/leave/heartbeat/typing), `app/bus.py` (Redis helpers)._

> **Design note (Python port):** the Go version's per-group `allowPresencePublish` 1/s limiter and the older 3-second flusher design are **not** used here. Python uses a **dirty set + 1s ticker**: join/leave only add a group ID to `Hub.dirty`, and one background task publishes **one full roster per dirty group every second** (skipping unchanged rosters via `last_sent`). See 04c for the reasoning and trade-offs.

---

## 0. The big picture

Two properties drive every decision in this document.

**1. The signals are ephemeral.** A chat message must never be lost, so it is stored in the database. Presence and typing are the opposite:

- Nobody cares that Alice was typing at 4:47 PM last Tuesday.
- A missed typing frame is corrected by the next keystroke.
- A missed roster frame is corrected by the next roster.

Because losing one is harmless, we are _allowed_ to throttle, coalesce, and drop them. That freedom is what makes large groups feasible. (Analogy: presence/typing are "UDP-ish" — fast, lossy, self-correcting. Messages are "TCP-ish" — must arrive.)

**2. The signals must cross workers.** Alice may be connected to worker 1 and Bob to worker 3. Worker 1 only knows its _own local sockets_, so it cannot deliver anything to Bob directly. A shared bus is required: every worker subscribes to `group:<G>`; whoever has news publishes there; Redis delivers it to all workers; each worker forwards it to its own local sockets. The publisher's own worker also receives the frame, so even local friends are served by the same single code path.

Messages, rosters, and typing notices all travel the same channel. The client tells them apart by the `type` field, and **unknown types are ignored**, so new signal types can be added without breaking old clients.

```
                          join / leave / typing frame
Client ──> WS ──> FastAPI worker ──> PUBLISH group:<G> ──> Redis ──> all workers ──> local rooms
                      │
                      └──> ZADD / ZREM / ZRANGEBYSCORE / ZREMRANGEBYSCORE
                                                    ──> presence:<G> (Redis sorted set)
```

---

## 1. Presence storage (Redis ZSET)

`presence:<groupID>` is a Redis **sorted set (ZSET)**: a set of unique members where each member carries a numeric **score**, kept ordered by score.

|Part|Value|
|---|---|
|Key|`presence:<groupID>` (one per **group**, shared by all workers)|
|Member|`userID:connID` (`connID` = `str(uuid.uuid4())` per socket, created in `Client.__init__`)|
|Score|last-seen Unix time (`int(time.time())`)|

```
presence:G
  alice:c1  -> 1733220000     (Alice, laptop tab)
  alice:c2  -> 1733220005     (Alice, phone)
  bob:c9    -> 1733220003
```

**Why `userID:connID` and not just `userID`?** Presence is stored **per connection** but displayed **per user**. If the member were only `alice`, closing one tab would remove her while the other tab is still open. With separate members, closing one tab removes only that connection. Multi-tab support falls out of the member format for free.

**Why a ZSET and not something simpler?**

|Option|Problem|
|---|---|
|Plain SET|No "last seen", so a crashed worker leaves ghosts forever|
|One key per connection + `EXPIRE`|One key per socket and no cheap way to enumerate them for a roster|
|**ZSET**|One key per group. One range-delete removes every stale connection, one range-read returns every fresh one|

**The commands used (`app/bus.py`):**

|Method / command|Used for|
|---|---|
|`add_presence` → `zadd`|join _and_ heartbeat (upsert)|
|`remove_presence` → `zrem`|clean disconnect|
|`online_users` → `zremrangebyscore`|prune stale connections|
|`online_users` → `zrangebyscore`|read fresh connections|

Internally a ZSET is a hash table (member → score, O(1) updates) plus a skip list (members ordered by score, O(log N) range jumps). That is why range prune/read stay cheap even with many members.

**The ZSET is state; the roster is a query result.** The ZSET lives in Redis (created by the first `zadd`, deleted automatically when empty). The _roster_ (clean, sorted list of user IDs) is never stored — it is recomputed from the ZSET by `Bus.online_users` whenever someone needs it.

**Redis restart:** presence is ephemeral, so an empty Redis is not a disaster. Every live connection's next 54s heartbeat `zadd` recreates its entry.

**`zadd` is an idempotent upsert:** insert if the member is new, refresh the score if it exists. So the same call serves as "I joined" and "I'm still alive". Benefits: one code path (no `if exists` branching), safe under retries/duplicates, and self-healing if Redis loses the entry.

All four operations use `asyncio.timeout(OP_TIMEOUT)` (3s) and swallow `RedisError`/`TimeoutError`/`OSError` with a `log.warning`; `online_users` returns `[]` on failure, so a Redis blip never blocks a chat send.

### Why reuse the message channel?

One subscriber loop, one fan-out path, one room lookup. Self-describing `type` frames and ignore-unknown-types make the protocol forward compatible. The trade-off is that cheap signals share a pipe with important messages, which is why so much of this design is about not flooding it.

### Companion pattern: state vs notification

The ZSET is _state_ (who is online, read on demand); pub/sub is _notification_ (something changed, fire-and-forget). Pub/sub stores nothing — if nobody is subscribed at that instant, the frame is gone — which is exactly why presence needs the ZSET.

---

## Possible interview questions (this part)

1. How is presence stored? _Cue: ZSET `presence:<G>`, member `userID:connID`, score = last-seen Unix time (`int(time.time())`)._
2. Why a connection ID in the member? _Cue: multi-tab; per-connection storage, per-user display; `conn_id = uuid4()` in `Client.__init__`._
3. Why `zadd` for both join and heartbeat? _Cue: idempotent upsert, one code path, self-heals if Redis loses the entry._
