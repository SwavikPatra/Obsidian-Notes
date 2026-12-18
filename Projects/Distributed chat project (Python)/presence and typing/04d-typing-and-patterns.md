# 04d — Typing Indicator & the Lease Pattern

**Series:** 04a Overview & Storage → 04b Presence Lifecycle → 04c Flusher → 04d Typing & Patterns

_Code pointers (reference only): `app/ws/client.py` (`relay_typing`, `read_pump`), `app/bus.py` (`publish`)._

---

## Flow — Typing

Typing is the lightweight cousin of presence: **no ZSET, no Redis state, no snapshot, no direct-to-joiner path, and it does not go through the flusher.** Just a tiny frame on `group:<G>`.

```json
{ "type": "typing", "group_id": "uuid", "user_id": "uuid", "username": "alice" }
```

1. The frontend calls `notifyTyping()` on every keystroke but drops sends within **1.5s** of the last one (`TYPING_SEND_MS` is a frontend constant).
2. The server's `read_pump` sees `type == "typing"` and calls `client.relay_typing()`, which enforces a second throttle of **1s per connection** using `time.monotonic()` and `self.last_typing`.
3. It publishes the typing frame to `group:<G>` via `asyncio.create_task(bus.publish(...))`. Every worker relays it to its local clients in that group.
4. The receiving client stores `{username, expires: now + 3s}` keyed by `user_id`, renders "X is typing…", **ignores frames from itself** (`user_id === my userId`), and a 1s interval removes expired entries.

**(real)** `app/ws/client.py`:

```python
def relay_typing(self) -> None:
    now = time.monotonic()
    if now - self.last_typing < TYPING_THROTTLE:   # 1.0s
        return
    self.last_typing = now
    frame = {
        "type": "typing",
        "group_id": self.group_id,
        "user_id": self.user_id,
        "username": self.username,
    }
    asyncio.create_task(self.bus.publish(self.group_id, json.dumps(frame).encode()))
```

**Why throttle twice?** The two layers do different jobs:

- Client throttle = **efficiency**: without it every keystroke becomes a WebSocket frame that the server must process just to reject.
- Server throttle = **enforcement**: a buggy or malicious client can ignore its own throttle. Never trust the client.

**Why does the server throttle need no mutex?** `last_typing` is owned by exactly one task — that connection's `read_pump`. A single owner means no data race. Contrast with the Hub's `dirty` set (04c), which many connections' tasks touch (and which is safe only because the event loop serializes task switches at `await` points).

**Why is there no "stopped typing" event?** The label disappears because _no new frame arrived_ (a lease; see below). It is also crash-proof: if Alice's laptop dies mid-sentence, her label still fades.

The 3s display window is 2× the 1.5s send interval, so one delayed frame does not make the label flicker off.

### Worked example

Alice types fast. The client sends at most one typing frame per 1.5s; the server relays at most one per second per connection; Bob sees "alice is typing…" and it fades 3s after her last frame. A test (`tests/test_presence.py::test_second_typing_frame_inside_one_second_dropped`) calls `relay_typing()` twice on a `Client` with a `FakeBus` and asserts only one publish.

---

## Lease with expiry (the pattern behind everything)

Renew to stay alive; stop renewing and you expire. **Absence of a signal is the signal**, which is why it survives crashes.

|Mechanism|Renewal|Expiry|
|---|---|---|
|Presence|`zadd` every 54s (`add_presence`)|pruned after 150s (`zremrangebyscore` in `online_users`)|
|Socket liveness|no pong handler in Python; send/ receive activity|receive error / 10s write timeout; ZSET window as backstop|
|Typing label|each frame sets `expires = now + 3s`|fades after 3s|

---

## Constants (this part)

|Constant|Value|Why|
|---|---|---|
|`TYPING_SEND_MS`|1.5s|Client throttle (frontend)|
|`TYPING_THROTTLE`|1.0s|Server throttle (`app/ws/client.py`)|
|`TYPING_LIVE_MS`|3s|UI display window (frontend)|

## Failure modes (this part)

|Situation|Behavior|
|---|---|
|Spam typing|Client 1.5s + server 1s throttles cap the frame rate|
|Malicious client ignores its throttle|Server still enforces 1s per connection|
|Redis down when typing|`bus.publish` logs the failure; the typing frame is simply missed (self-correcting)|
|Client dies mid-sentence|No stop frame needed — the 3s label expires on its own|

## Key points (this part)

- **Lease with expiry** is the common pattern (ZSET score, socket liveness, typing label).
- **No dedicated infrastructure:** presence and typing share the message channel.
- **Typing's single-owner state needs no mutex at all.**

---

## Summary of the whole feature

Presence lives in `presence:<group>`, a ZSET of `userID:connID` scored by last-seen time (04a). Join `zadd`s, sends the roster directly to the joiner, and marks the group dirty; leave `zrem`s and marks dirty; the 54s heartbeat only refreshes scores and sends a text ping, never a roster (04b). A single Hub-owned task wakes every 1s, builds the roster once per dirty group, and publishes a full snapshot when it differs from `last_sent` — which also catches crash-expiry (04c). A 150s last-seen window prunes dead connections lazily on read. Typing is a stateless frame throttled at 1.5s (client) and 1s (server), displayed for 3s and ignored for self, published immediately to the same `group:<id>` channel (04d). Everything rides the Redis pub/sub channel used by messages.

---

## Possible interview questions (this part)

8. Where is typing throttled, and why at each layer? _Cue: client 1.5s (efficiency), server 1s (enforcement), display 3s (replaces a stopped event)._
11. What pattern ties presence, liveness, and typing together? _Cue: lease with expiry; absence of a signal is the signal._
14. Why does the server typing throttle need no mutex but the dirty set does? _Cue: single-owner task vs state touched by many connection tasks (event-loop serialized)._
17. Does typing use a separate channel or the flusher? _Cue: no; same `group:<id>` channel, published immediately after the server throttle._
