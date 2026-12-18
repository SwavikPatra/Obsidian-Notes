# 04d — Typing Indicator & the Lease Pattern

**Series:** 04a Overview & Storage → 04b Presence Lifecycle → 04c Flusher → 04d Typing & Patterns

_Code pointers (reference only): `internal/ws/client.go` (`relayTyping`, read pump)._

---

## Flow — Typing

Typing is the lightweight cousin of presence: **no ZSET, no Redis state, no snapshot, no direct-to-joiner path, and it does not go through the flusher.** Just a tiny frame on `group:<G>`.

```json
{ "type": "typing", "group_id": "uuid", "user_id": "uuid", "username": "alice" }
```

1. The frontend calls `notifyTyping()` on every keystroke but drops sends within **1.5s** of the last one (`TYPING_SEND_MS`).
2. The server's read pump sees `type == "typing"` and calls `relayTyping()`, which enforces a second throttle of **1s per connection**, using a timestamp owned by that single read goroutine (no lock needed).
3. It publishes the typing frame to `group:<G>`. Every server relays it to its local clients in that group.
4. The receiving client stores `{username, expires: now + 3s}` keyed by `user_id`, renders "X is typing…", **ignores frames from itself** (`user_id === my userId`), and a 1s interval removes expired entries.

**Why throttle twice?** The two layers do different jobs:

- Client throttle = **efficiency**: without it every keystroke becomes a WebSocket frame that the server must process just to reject.
- Server throttle = **enforcement**: a buggy or malicious client can ignore its own throttle. Never trust the client.

**Why does the server throttle need no mutex?** Its timestamp is owned by exactly one goroutine (that connection's read pump). A single owner means no data race. Contrast with the Hub's shared dirty map (04c), which many connections' goroutines touch and therefore needs a mutex.

**Why is there no "stopped typing" event?** The label disappears because _no new frame arrived_ (a lease; see below). It is also crash-proof: if Alice's laptop dies mid-sentence, her label still fades.

The 3s display window is 2× the 1.5s send interval, so one delayed frame does not make the label flicker off.

### Worked example

Alice types fast. The client sends at most one typing frame per 1.5s; the server relays at most one per second per connection; Bob sees "alice is typing…" and it fades 3s after her last frame.

---

## Lease with expiry (the pattern behind everything)

Renew to stay alive; stop renewing and you expire. **Absence of a signal is the signal**, which is why it survives crashes.

|Mechanism|Renewal|Expiry|
|---|---|---|
|Presence|`ZADD` every 54s|pruned after 150s|
|Socket liveness|pong resets deadline|closed after 60s|
|Typing label|each frame sets `expires = now + 3s`|fades after 3s|

---

## Constants (this part)

|Constant|Value|Why|
|---|---|---|
|`TYPING_SEND_MS`|1.5s|Client throttle|
|`typingThrottle`|1s|Server throttle|
|`TYPING_LIVE_MS`|3s|UI display window|

## Failure modes (this part)

|Situation|Behavior|
|---|---|
|Spam typing|Client 1.5s + server 1s throttles cap the frame rate|

## Key points (this part)

- **Lease with expiry** is the common pattern (ZSET score, pong deadline, typing label).
- **No dedicated infrastructure:** presence and typing share the message channel.
- **Typing's single-owner state needs no mutex at all.**

---

## Summary of the whole feature

Presence lives in `presence:<group>`, a ZSET of `userID:connID` scored by last-seen time (04a). Join `ZADD`s, sends the roster directly to the joiner, and marks the group dirty; leave `ZREM`s and marks dirty; the 54s heartbeat only refreshes scores and never broadcasts (04b). A single Hub-owned flusher wakes every 3s, builds the roster once per active group, and publishes a full snapshot if the group was dirty or the roster differs from `lastSent` — which also catches crash-expiry (04c). A 150s last-seen window prunes dead connections lazily on read. Typing is a stateless frame throttled at 1.5s (client) and 1s (server), displayed for 3s and ignored for self. Everything rides the same `group:<id>` pub/sub channel as messages.

---

## Possible interview questions (this part)

8. Where is typing throttled, and why at each layer? _Cue: client 1.5s (efficiency), server 1s (enforcement), display 3s (replaces a stopped event)._
11. What pattern ties presence, pong, and typing together? _Cue: lease with expiry; absence of a signal is the signal._
14. Why does the server typing throttle need no mutex but the dirty map does? _Cue: single-owner goroutine vs state shared by many connection goroutines._
17. Does typing use a separate channel or the flusher? _Cue: no; same `group:<id>` channel, published immediately after the server throttle._
