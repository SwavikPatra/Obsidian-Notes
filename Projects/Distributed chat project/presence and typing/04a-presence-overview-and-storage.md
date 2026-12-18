# 04a — Presence & Typing: Overview and Storage

**Series:** 04a Overview & Storage → 04b Presence Lifecycle → 04c Flusher → 04d Typing & Patterns

**Purpose:** show who is online in a group and who is typing. Both are _ephemeral signals_: they must reach every server, but they must never flood the network at scale. Both reuse the message pub/sub channel (`group:<id>`); no separate transport exists.

_Code pointers (reference only): `internal/ws/hub.go` (dirty flags, flusher), `internal/ws/client.go` (join/leave/heartbeat/typing), `internal/bus/bus.go` (Redis helpers)._

> **Design note (changed):** the old design rate-limited roster broadcasts with a per-group "1 per second" limiter (`allowPresencePublish`). It is replaced by a **dirty flag + flush ticker**: join/leave only _mark_ a group dirty, and one background goroutine publishes **one** roster per dirty group every **3 seconds**. See 04c for the reasoning and trade-offs.

---

## 0. The big picture

Two properties drive every decision in this document.

**1. The signals are ephemeral.** A chat message must never be lost, so it is stored in the database. Presence and typing are the opposite:

- Nobody cares that Alice was typing at 4:47 PM last Tuesday.
- A missed typing frame is corrected by the next keystroke.
- A missed roster frame is corrected by the next roster.

Because losing one is harmless, we are _allowed_ to throttle, coalesce, and drop them. That freedom is what makes 50K-member groups feasible. (Analogy: presence/typing are "UDP-ish" — fast, lossy, self-correcting. Messages are "TCP-ish" — must arrive.)

**2. The signals must cross servers.** Alice may be connected to server 1 and Bob to server 3. Server 1 only knows its _own local sockets_, so it cannot deliver anything to Bob directly. A shared bus is required: every server subscribes to `group:<G>`; whoever has news publishes there; Redis delivers it to all servers; each server forwards it to its own local sockets. The publisher's own server also receives the frame, so even local friends are served by the same single code path.

Messages, rosters, and typing notices all travel the same channel. The client tells them apart by the `type` field, and **unknown types are ignored**, so new signal types can be added without breaking old clients.

```
                         join / leave / typing frame
Client ──> WS ──> Backend ──> PUBLISH group:<G> ──> Redis ──> all backends ──> local rooms
                     │
                     └──> ZADD / ZREM / ZRANGEBYSCORE ──> presence:<G> (Redis sorted set)
```

---

## 1. Presence storage (Redis ZSET)

`presence:<groupID>` is a Redis **sorted set (ZSET)**: a set of unique members where each member carries a numeric **score**, kept ordered by score.

|Part|Value|
|---|---|
|Key|`presence:<groupID>` (one per **group**, shared by all servers)|
|Member|`userID:connID` (`connID` = fresh UUID per socket)|
|Score|last-seen Unix time (`time.Now().Unix()`)|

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
|Plain SET|No "last seen", so a crashed server leaves ghosts forever|
|One key per connection + `EXPIRE`|One key per socket (50K keys per group) and no cheap way to enumerate them for a roster|
|**ZSET**|One key per group. One range-delete removes every stale connection, one range-read returns every fresh one|

**The commands used:**

|Command|Used for|
|---|---|
|`ZADD`|join _and_ heartbeat (upsert)|
|`ZREM`|clean disconnect|
|`ZREMRANGEBYSCORE`|prune stale connections|
|`ZRANGEBYSCORE`|read fresh connections|

Internally a ZSET is a hash table (member → score, O(1) updates) plus a skip list (members ordered by score, O(log N) range jumps). That is why range prune/read stay cheap even with 50K members.

**The ZSET is state; the roster is a query result.** The ZSET lives in Redis (created by the first `ZADD`, deleted automatically when empty). The _roster_ (clean list of user IDs) is never stored — it is recomputed from the ZSET whenever someone needs it.

**Redis restart:** presence is ephemeral, so an empty Redis is not a disaster. Every live connection's next heartbeat `ZADD` recreates its entry.

**`ZADD` is an idempotent upsert:** insert if the member is new, refresh the score if it exists. So the same call serves as "I joined" and "I'm still alive". Benefits: one code path (no `if exists` branching), safe under retries/duplicates, and self-healing (if Redis loses the entry, the next heartbeat recreates it).

### Why reuse the message channel?

One subscriber loop, one fan-out path, one room lookup. Self-describing `type` frames and ignore-unknown-types make the protocol forward compatible. The trade-off is that cheap signals share a pipe with important messages, which is why so much of this design is about not flooding it.

### Companion pattern: state vs notification

The ZSET is _state_ (who is online, read on demand); pub/sub is _notification_ (something changed, fire-and-forget). Pub/sub stores nothing — if nobody is subscribed at that instant, the frame is gone — which is exactly why presence needs the ZSET.

---

## Possible interview questions (this part)

1. How is presence stored? _Cue: ZSET `presence:<G>`, member `userID:connID`, score = last-seen Unix time._
2. Why a connection ID in the member? _Cue: multi-tab; per-connection storage, per-user display._
3. Why `ZADD` for both join and heartbeat? _Cue: idempotent upsert, one code path, self-heals if Redis loses the entry._
