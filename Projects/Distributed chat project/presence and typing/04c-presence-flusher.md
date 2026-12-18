# 04c — The Flusher: Dirty Flag + Ticker, Snapshots, Coalescing

**Series:** 04a Overview & Storage → 04b Presence Lifecycle → 04c Flusher → 04d Typing & Patterns

_Code pointers (reference only): `internal/ws/hub.go` (dirty flags, `lastSent`, flusher)._

> **Design note (changed):** the old design rate-limited roster broadcasts with a per-group "1 per second" limiter (`allowPresencePublish`). It is replaced by a **dirty flag + flush ticker**: join/leave only _mark_ a group dirty, and one background goroutine publishes **one** roster per dirty group every **3 seconds**.

---

## Step 6: The flusher (dirty flag + ticker)

One background goroutine, owned by the Hub, bound to the Hub's context (so `Hub.Close()` stops it). Every **3 seconds**:

1. Under the Hub mutex: collect the groups that are dirty or active, **reset the dirty flags**, and copy what is needed (e.g. `lastSent`). Release the lock.
2. **Outside the lock** (never hold the mutex across Redis or publish calls): for each group, call `OnlineUsers` (see 04b).
3. Publish a roster frame to `group:<G>` **if the group was dirty OR the roster differs from `lastSent[G]`**.
4. Store the new `lastSent[G]` (under the mutex).

```python
# Conceptual flusher tick (Python flavour; real code is Go in hub.go)
with lock:
    groups = list(active_groups)
    was_dirty = {g: dirty.pop(g, False) for g in groups}
for g in groups:
    roster = online_users(g)                          # prune + read + dedupe + sort
    if was_dirty[g] or roster != last_sent.get(g):    # event happened OR stale-expiry changed it
        publish(g, roster)
        with lock: last_sent[g] = roster
```

Every roster frame is a **full snapshot**, never a diff.

```json
{ "type": "presence", "group_id": "uuid", "online": ["uuid-a", "uuid-b"] }
```

**Cleanup:** when a group's last local connection leaves (`release`) or the Hub closes, that group's entries in `dirty` and `lastSent` are deleted so the maps do not leak.

**No publish retry:** `Bus.Publish` returns nothing, so a failed frame is not retried. It is corrected by the next dirty event or roster change.

---

## Topics explained

### The join storm and why the flusher fixes it

Without coalescing, C joins × C fan-out = C². The flusher caps broadcasts at **one per group per tick** regardless of how many joins happen, turning the multiplier into a constant. (The heartbeat side of the C² problem is in 04b.)

### Why full snapshots (not diffs)

Dropping or coalescing is only safe when each frame is **self-contained**:

```
Snapshots:  [alice] ; [alice,bob] (dropped) ; [alice,bob,carol]  -> client fully correct again
Diffs:      +alice ; +bob (dropped) ; +carol                     -> bob missing forever
```

Snapshots _supersede_ earlier ones; diffs are _cumulative_. Lossy delivery + full state = self-healing. Lossy delivery + deltas = permanent corruption.

### Why dirty flag + ticker (vs the old 1/s limiter)

||Old: per-group limiter (1/s)|New: dirty flag + 3s ticker|
|---|---|---|
|Trailing event|**Can be dropped**: if the last event in a burst is throttled, others stay stale until the next join/leave|Never lost: the flag stays set until the next tick publishes|
|Roster build per burst|Each joiner builds one for its direct send; broadcast builds happen per allowed event|One build per tick per group for the broadcast|
|Idle group, lone join|Publishes immediately|Others see it after up to 3s (joiner unaffected, due to the direct send)|
|Crash expiry|Only noticed on a later join/leave|Detected by the tick's compare-with-`lastSent`|
|Moving parts|A timestamp map + mutex|A flag map, a `lastSent` map, one goroutine, shutdown + cleanup|
|Cost|None when idle|One Redis prune+read per _active_ group per tick|

**Why 3s?** Humans take a couple of seconds to look at "who is online" after opening a group, so a 3s delay on "Bob came online" is imperceptible, while fan-out drops to a third of the 1s design and Redis polling load drops likewise. (Option if it ever feels laggy: add a _leading edge_ — publish immediately if the group was idle, otherwise mark dirty.)

**Multi-server nuance:** the flag and ticker are per server. With S servers hosting the same group, up to S broadcasts per tick can occur. Because each is a full snapshot, duplicates are harmless.

---

## Worked example: mass connect

500 users join group G within one second. Each one: registers, `ZADD`, marks dirty (a boolean set — idempotent), and receives its own roster directly. At the next tick the flusher builds the roster **once** and publishes **one** frame. Fan-out is C writes, not C × C.

---

## Constants (this part)

|Constant|Value|Why|
|---|---|---|
|Presence flush interval|**3s**|Roster coalescing window and crash-detection poll period (injectable, so tests use milliseconds)|

## Failure modes (this part)

|Situation|Behavior|
|---|---|
|Publish fails|Not retried (`Bus.Publish` returns nothing); corrected by next dirty event or roster change|
|Burst of joins|One snapshot per 3s tick; every joiner still gets the roster directly|
|Client misses a presence frame|Next published roster (a full snapshot) self-corrects the view|
|Last local connection leaves a group|Its `dirty`/`lastSent` entries are deleted (no leak)|
|Hub shutdown|`Close()` stops the flusher via the Hub's context and clears the maps|

## Key points (this part)

- **Broadcasts are coalesced** to one per group per 3s tick; the joiner is served directly so latency is unaffected.
- **Dirty flag never loses the trailing event;** the old limiter could.
- **The tick also detects crash-expiry** by comparing against `lastSent`.
- **Snapshots, not diffs,** make dropping/coalescing safe.
- **Don't hold the mutex across Redis/publish calls.**

---

## Possible interview questions (this part)

5. How do you avoid a presence storm during a mass connect? _Cue: join only marks dirty; flusher publishes one snapshot per group per tick; joiner gets the roster directly._
7. Why are dropped/coalesced roster frames harmless but dropped diffs would not be? _Cue: snapshots are self-contained and supersede; diffs are cumulative._
12. Why dirty flag + ticker instead of a per-group rate limiter? _Cue: limiter can drop the trailing event; flag guarantees convergence within one tick; costs added latency, a goroutine, and a poll per active group._
13. Why 3 seconds? _Cue: humans take 2–3s to look at the roster; joiner gets direct send; cuts fan-out and Redis polling by 3× vs 1s._
15. Why must the flusher not hold the mutex while calling Redis? _Cue: a slow Redis call would block every join/leave on the server._
16. How does a client recover a missed roster? _Cue: next published snapshot is a full roster._
18. What are the costs of the poll-and-compare crash detection? _Cue: one Redis prune+read per active group per tick; per-server, so with S servers up to S duplicate (harmless) snapshots._
