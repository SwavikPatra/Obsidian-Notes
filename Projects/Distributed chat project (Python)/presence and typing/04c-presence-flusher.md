# 04c — The Flusher: Dirty Set + Ticker, Snapshots, Coalescing

**Series:** 04a Overview & Storage → 04b Presence Lifecycle → 04c Flusher → 04d Typing & Patterns

_Code pointers (reference only): `app/ws/hub.py` (`mark_dirty`, `dirty`, `last_sent`, `_flush_presence`)._

> **Design note (Python port):** the Go version's per-group `allowPresencePublish` 1/s limiter and the older 3-second flusher are **not** used. Python uses a **dirty set + 1s ticker**: join/leave only add a group ID to a set, and one background task publishes **one roster per dirty group every second** (skipping when the roster is unchanged).

---

## Step 6: The flusher (dirty set + ticker)

One background task, created in `Hub.__init__`, cancelled by `Hub.close()`. Every **1 second** (`PRESENCE_PUBLISH_INTERVAL`):

1. Snapshot and clear the dirty set: `groups = tuple(self.dirty); self.dirty.clear()`. Marks arriving during the awaits below survive for the next tick.
2. **Outside any lock** (there is no lock — the single event loop owns the state): for each group, call `bus.online_users` (prune + read + dedupe + sort, see 04b).
3. Publish a roster frame to `group:<G>` **if the roster differs from `last_sent[G]`** (the dirty flag only decides *which groups to check*; content comparison decides whether to publish).
4. Store the new `last_sent[G]`.

**(real)** `app/ws/hub.py`:

```python
async def _flush_presence(self) -> None:
    while True:
        await asyncio.sleep(PRESENCE_PUBLISH_INTERVAL)
        groups = tuple(self.dirty)
        self.dirty.clear()
        for group_id in groups:
            online = await self.bus.online_users(group_id)
            if online == self.last_sent.get(group_id):
                continue
            self.last_sent[group_id] = online
            frame = {"type": "presence", "group_id": group_id, "online": online}
            await self.bus.publish(group_id, json.dumps(frame, separators=(",", ":")).encode())
```

Every roster frame is a **full snapshot**, never a diff.

```json
{ "type": "presence", "group_id": "uuid", "online": ["uuid-a", "uuid-b"] }
```

**Cleanup:** `Hub.close()` cancels the flusher task and clears `rooms`, `dirty` and `last_sent`, so the maps do not leak across shutdown. There is no per-group `release` cleanup because `mark_dirty` only ever adds a group ID that is already a live room.

**No publish retry:** `Bus.publish` returns nothing, so a failed frame is not retried. It is corrected by the next dirty event or roster change.

---

## Topics explained

### The join storm and why the flusher fixes it

Without coalescing, C joins × C fan-out = C². The flusher caps broadcasts at **one per group per tick**, regardless of how many joins happen, turning the multiplier into a constant. (The heartbeat side of the C² problem is in 04b.)

### Why full snapshots (not diffs)

Dropping or coalescing is only safe when each frame is **self-contained**:

```
Snapshots:  [alice] ; [alice,bob] (skipped) ; [alice,bob,carol]  -> client fully correct again
Diffs:      +alice ; +bob (dropped) ; +carol                     -> bob missing forever
```

Snapshots _supersede_ earlier ones; diffs are _cumulative_. Lossy delivery + full state = self-healing. Lossy delivery + deltas = permanent corruption.

### Why dirty set + ticker (vs a per-group rate limiter)

||Old: per-group limiter (1/s)|Python: dirty set + 1s ticker|
|---|---|---|
|Trailing event|**Can be dropped**: if the last event in a burst is throttled, others stay stale|Never lost: the flag stays set until the next tick checks it|
|Roster build per burst|Each event may build one|One `online_users` per dirty group per tick|
|Idle group, lone join|Publishes immediately|Others see it after up to 1s (joiner unaffected, due to the direct send)|
|Crash expiry|Only noticed on a later join/leave|Detected by the tick's compare with `last_sent`|
|Moving parts|A timestamp map + mutex|A dirty set, a `last_sent` map, one asyncio task, cancellation|
|Cost|None when idle|One Redis prune+read per _dirty_ group per tick|

**Why 1s?** It balances "notices feel instant" against Redis/pub-sub load: 100 joiners in one second produce one roster publish instead of 100. The joiner itself is never delayed by the ticker because 04b sends the roster directly. `PRESENCE_PUBLISH_INTERVAL` is a module constant, so tests can use a shorter interval if needed.

**Multi-server nuance:** the dirty set and ticker are per worker. With S workers hosting the same group, up to S snapshots per tick can occur. Because each is a full snapshot, duplicates are harmless.

---

## Worked example: mass connect

500 users join group G within one second. Each one: registers, `zadd`, adds G to the dirty set (a set add — idempotent), and receives its own roster directly. At the next tick the flusher builds the roster **once** and publishes **one** frame. Fan-out is C writes, not C × C. If nobody's roster changed (e.g. two tabs of one user), `last_sent` comparison skips the publish entirely.

---

## Constants (this part)

|Constant|Value|Why|
|---|---|---|
|`PRESENCE_PUBLISH_INTERVAL`|**1s**|Roster coalescing window and crash-detection poll period|
|`PRESENCE_TTL` (bus)|150s|Last-seen cutoff used inside `online_users`|
|`OP_TIMEOUT` (bus)|3s|Bound on each Redis call in the flusher|

## Failure modes (this part)

|Situation|Behavior|
|---|---|
|Publish fails|Not retried (`Bus.publish` logs and returns); corrected by next dirty event or roster change|
|Burst of joins|One snapshot check per 1s tick; every joiner still gets the roster directly|
|Client misses a presence frame|Next published roster (a full snapshot) self-corrects the view|
|Roster unchanged|Dirty group is checked but no frame is published (`last_sent` compare)|
|Redis unavailable|`online_users` returns `[]`; if that differs from `last_sent`, an empty roster is published|
|Hub shutdown|`close()` cancels the flusher and clears `dirty`/`last_sent`|

## Key points (this part)

- **Broadcasts are coalesced** to one check per dirty group per 1s tick; the joiner is served directly so latency is unaffected.
- **Dirty set never loses the trailing event**; a rate limiter could.
- **The tick also detects crash-expiry** by comparing against `last_sent`.
- **Snapshots, not diffs,** make skipping/coalescing safe.
- **No mutex needed** — the set is cleared before any `await` on Redis.

---

## Possible interview questions (this part)

5. How do you avoid a presence storm during a mass connect? _Cue: join only marks dirty; flusher checks one roster per group per tick; joiner gets the roster directly._
7. Why are dropped/coalesced roster frames harmless but dropped diffs would not be? _Cue: snapshots are self-contained and supersede; diffs are cumulative._
12. Why dirty set + ticker instead of a per-group rate limiter? _Cue: a limiter can drop the trailing event; a flag guarantees convergence within one tick; costs a small delay and a poll per dirty group._
13. Why 1 second? _Cue: joins feel instant via the direct send; 1s cuts fan-out and Redis polling while still looking live to humans._
15. Why must the flusher not hold a lock while calling Redis? _Cue: a slow Redis call would block every join/leave; there is no lock in the Python design at all._
16. How does a client recover a missed roster? _Cue: the next published snapshot is a full roster._
18. What are the costs of poll-and-compare crash detection? _Cue: one Redis prune+read per dirty group per tick; per-worker, so with S workers up to S duplicate (harmless) snapshots._
