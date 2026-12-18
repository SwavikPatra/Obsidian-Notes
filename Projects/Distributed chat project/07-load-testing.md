# 07 — Load Testing (M4)

**Purpose:** prove the design meets the PRD targets at scale — 500K+ connections, p95 < 500ms, 0% message loss, and scale-out with a 4th server. This flow is about a **separate Go binary** that acts as a realistic client fleet, not about the chat server itself.

*Code pointer (reference only): `backend/cmd/loadtest/main.go`.*

## What it is

A command-line load generator that:

1. provisions throwaway users/groups over the real REST API,
2. opens a target number of WebSocket connections spread across the backends,
3. sends chat traffic from a subset of those connections,
4. reports connection rate, delivery loss, latency percentiles, and server memory.

It is deliberately a **separate binary** from the server so it can run on another machine. When run on the same box it still reports server and generator memory separately, so the per-connection cost estimate stays honest.

```
   Load generator (this binary)
        │  REST: signup / login / groups / members   (provisioning)
        ▼
   Backend :8001 ──> Postgres
        │  WS: N sockets spread round-robin over :8001/:8002/:8003
        ▼
   readLoop per socket (counts frames, measures latency)
   sendLoop on a few sockets (ticker at rate Hz)
        │
        ▼
   REPORT: connect rate · loss % · p50/90/95/99 · RSS per connection
```

## How it is run

```bash
cd backend
go run ./cmd/loadtest \
  -servers http://localhost:8001,http://localhost:8002,http://localhost:8003 \
  -clients 50000 -users 500 -groups 20 \
  -senders 50 -rate 2 -duration 60s -ramp 30s -hold 10s \
  -pids <pid1>,<pid2>,<pid3>
```

Provisioning is skipped with `-skip-provision` to reuse users/groups with the same `-prefix` on later runs.

## Flags

| Flag | Default | Meaning |
|---|---|---|
| `-servers` | `http://localhost:8001,http://localhost:8002,http://localhost:8003` | Backend base URLs; sockets distributed round-robin |
| `-api` | first server | REST base URL for provisioning |
| `-clients` | 1000 | Total WebSocket connections to open |
| `-users` | 50 | Distinct accounts (`clients/users` sockets each) |
| `-groups` | 5 | Groups to spread connections across |
| `-senders` | 10 | Connections that actually send messages |
| `-rate` | 2 | Messages/sec per sender |
| `-duration` | 30s | Traffic phase length |
| `-ramp` | 5s | Time over which all connections are opened |
| `-hold` | 5s | Idle period after connect, for baseline memory |
| `-prefix` | `lt` | Username/group prefix (enables reuse) |
| `-password` | `Loadtest!123` | Password for provisioned users |
| `-pids` | empty | Server PIDs for RSS sampling |
| `-skip-provision` | false | Log in to existing users instead of creating them |

## Flow

### A. Provisioning

1. For each of `users`: `POST /api/auth/signup` then `POST /api/auth/login`. Signup errors are ignored (accounts may exist); login must return `200`.
2. Decode the `userID` claim from the returned JWT payload (base64url decode of the middle segment — **no signature verification**; the server already did that) to build the `user_ids` list.
3. `GET /api/group/` with the first token; reuse existing groups whose names start with the prefix, create the rest with `POST /api/group/`.
4. For each group, `POST /api/group/:id/members` with all user IDs. The endpoint is idempotent (`ON CONFLICT DO NOTHING`), so re-running provisioning is safe.
5. With `-skip-provision`, only login + group listing happen; it aborts if fewer than `groups` prefixed groups exist.

### B. Build the client fleet

6. For connection `i`: user index `i % users`, group index `i % groups`, server index `i % servers`. This gives an even, deterministic spread — every server sees clients from every group, which is exactly what exercises cross-server fan-out.
7. Sample RSS `before` for each server PID from `/proc/<pid>/status` (`VmRSS:` line).

### C. Connect phase (ramped)

8. One goroutine per client. Client `i` sleeps `ramp * i / clients` before dialing, so connection attempts are spread evenly over the ramp window instead of arriving in one burst.
9. Dialer uses a 15s handshake timeout. One retry after 200ms on failure; a second failure increments `dialFailed`.
10. Report connected/failed count and connection rate (`connected / connectTime`).
11. Start a `readLoop` goroutine for every connected socket. It sets a 1MB read limit and classifies frames: `message` → count + latency, `error` → dropped, anything else → otherFrames (presence/typing/server).

### D. Hold phase

12. Sleep `hold` with no traffic, then sample RSS again. The delta from `before` is the memory cost of idle connections — the cleanest basis for per-connection memory.

### E. Traffic phase

13. Start `senders` goroutines (capped at `clients`). Each uses a ticker at `1/rateHz` seconds.
14. Each sent frame is `{type:"message", content:"loadtest N", client_msg_id:"<UnixNano>"}` — the client message ID is deliberately a **timestamp in nanoseconds**, so the receiving side can compute latency without a separate coordination channel.
15. At traffic end: sample RSS `mid`, signal senders to stop via a channel, and wait for them.
16. Sleep 2s to drain in-flight frames.
17. **Snapshot `connsPerGroup` before closing sockets** — when sockets close, readLoops flip `connected=false`, which would otherwise zero the delivery accounting.
18. Send clean close frames, close all sockets, wait 500ms, sample RSS `after`.

### F. Report

19. Merge every client's latency slice, sort it, and print p50/p90/p95/p99/max plus average.
20. Compute expected deliveries as `Σ(sent_g × conns_g)` — each sent message should reach every connection in its group, including the sender's own echo. Loss is `100 × (1 − received/expected)`.
21. Print server RSS at before/hold/mid/after, the hold-phase delta, per-connection memory (`totalHoldDelta / connected`, in KB), and an extrapolation to 500K connections across N servers.

## Metrics explained

| Metric | How it is computed | Why it matters |
|---|---|---|
| Connect rate | `connected / connectTime` | How fast the system accepts sockets |
| Messages sent/received | Atomic counters per client and global | Raw throughput |
| Server errors | Count of `type:"error"` frames | Validation/save failures |
| Other frames | Presence/typing/server frames | Confirms those flows ran |
| Expected deliveries | `Σ sent_g × conns_g` | Ground truth for loss |
| Delivery loss | `1 − received/expected` | PRD requires ~0% |
| Latency | `now − UnixNano(client_msg_id)` | End-to-end time including DB + Redis |
| p50/p90/p95/p99 | Sorted-index percentile (`ceil(p/100 × n) − 1`) | Tail latency, not just average |
| Per-connection memory | `(RSS_hold − RSS_before) / connected` | Capacity planning |

Reference-only send/latency idea:

```json
{ "type": "message", "content": "loadtest 17", "client_msg_id": "1780000000123456789" }
// receiver: latency = time.Now().UnixNano() - parsed client_msg_id
```

## Reported results (from the milestone notes)

| Scenario | Result |
|---|---|
| Graduated runs | 100 → 1K → 5K → 10K → 20K → 50K connections |
| Delivery loss at 50K | **0%** |
| p99 latency at 50K | **299 ms** (PRD target: p95 < 500 ms) |
| Server memory per connection | **~31 KB** |
| Scale-out | A 4th server started mid-traffic, accepted connections and exchanged messages with **zero code changes and no downtime** for existing clients |

## Key points

- **The generator uses the real API**, so provisioning exercises auth, membership, and group creation too.
- **Clients are spread over users, groups and servers by modulo**, which tests cross-server fan-out rather than a single machine.
- **Ramping avoids a synthetic connection thundering herd** that would measure the generator, not the server.
- **Hold phase isolates idle-connection memory** from traffic-time allocations.
- **`client_msg_id` doubles as a timestamp** — a neat way to measure latency without a shared clock channel.
- **Loss accounting uses expected deliveries, not just sent/received totals**, because each message fans out to many clients.
- **Counters are atomic** because many goroutines update them concurrently; latency slices are per-connection and merged once at the end.

## Topics explained

**Why a separate binary?** Keeping the generator out of the server process means the load does not distort the server's own memory/CPU numbers. It can also be run from a different host, which is the only way to test realistically once you approach machine limits.

**Why ramp and hold?** Opening 50K sockets instantly would mostly test the OS accept queue and the generator's scheduling. Ramping models a real audience arriving over time. Holding with no traffic establishes a baseline: `(RSS_hold − RSS_before) / connections` is a clean per-connection cost, whereas measuring during traffic mixes in queue and buffer churn.

**Why put a timestamp in `client_msg_id`?** The echo carries the field back through the whole pipeline. Using `time.Now().UnixNano()` as its value means the receiver can subtract it on arrival with no shared map of message IDs — elegant, though it requires the sender and receiver to share a monotonic wall clock (true when both are on the same host, which is how these runs were done).

**Why expected = sent × connections per group?** A single sent message should appear on every socket subscribed to that group, including the sender's own echo. Comparing raw `sent` to raw `received` would be meaningless when one message legitimately produces 500 copies. Snapshotting connection counts *before* closing is essential because closing flips the `connected` flags.

**Percentiles vs averages.** An average hides the slow tail. Chat latency is felt at p95/p99, so the report prints p50/p90/p95/p99 and max. The percentile function uses `ceil(p/100 × n) − 1` on the sorted slice.

**Why report generator and server memory separately?** If both run on one box, total RSS is ambiguous. Sampling specific server PIDs and reporting before/hold/mid/after makes the per-connection number attributable to the server, and the extrapolation to 500K turns it into a capacity estimate.

**Backpressure in the load test.** The generator itself has one goroutine per connection and one read loop per socket, so it mirrors the server's concurrency model. If the generator were single-threaded it would become the bottleneck and the latency numbers would be wrong.

## Limitations / things to mention honestly

| Limitation | Why it matters |
|---|---|
| Provisioning via one REST endpoint | Login/signup could bottleneck before the WS path is stressed |
| Timestamp-based latency assumes one clock | Cross-machine generators need clock sync (NTP) |
| HTTP helper reads only the first 4KB/64KB of a response | Fine for these DTOs, not a general client |
| Loss formula assumes all group members are connected | Disconnects during the run affect `expected` |
| Single Postgres writer | Write throughput may cap before connection count does |
| `-pids` is Linux-specific (`/proc/<pid>/status`) | Memory reporting won't work on other OSes |

## Summary

The load test is a separate Go binary that provisions users/groups over REST, opens N sockets distributed round-robin across backends with a ramped connect, holds idle to measure per-connection memory, then drives traffic from a subset of senders with `client_msg_id` set to a nanosecond timestamp. It computes loss as `1 − received / Σ(sent_g × conns_g)`, reports p50–p99 latency, and samples server RSS at four points. Graduated runs reached 50K connections with 0% loss, p99 299ms, ~31KB per connection, and a successful 4th-server scale-out with no downtime.

## Possible interview questions

1. What does the load test actually measure? *Cue: connect rate, loss, latency percentiles, server memory.*
2. Why a separate binary? *Cue: avoid distorting server metrics; can run remotely.*
3. How is traffic spread across servers and groups? *Cue: `i % users`, `i % groups`, `i % servers`.*
4. Why ramp connections? *Cue: avoid a synthetic thundering herd.*
5. Why have a hold phase? *Cue: baseline idle memory per connection.*
6. How is latency measured? *Cue: `client_msg_id` = UnixNano; receiver subtracts it.*
7. How is delivery loss computed? *Cue: `Σ(sent_g × conns_g)` expected vs received.*
8. Why snapshot connections before closing sockets? *Cue: closing flips `connected=false` and zeroes accounting.*
9. Why percentiles instead of average? *Cue: tail latency is what users feel.*
10. What were the results at 50K? *Cue: 0% loss, p99 299ms, ~31KB/conn.*
11. How did you verify horizontal scale-out? *Cue: started a 4th server mid-traffic, no code change or downtime.*
12. What are the test's limitations? *Cue: single Postgres writer, clock-dependent latency, Linux-only RSS.*
13. How do you avoid re-creating users on every run? *Cue: `-skip-provision` + prefixed names.*
