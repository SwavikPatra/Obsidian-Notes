# 07 — Load Testing (current setup)

**Purpose:** show what the Python port actually measured and how. This flow is about the **separate load scripts** in `loadtest/`, not the chat server itself. The port includes a small load balancer (`loadbalancer/main.py`) and a `/stats` endpoint on each backend for load-test visibility.

_Code pointer (reference only): `loadtest/common.py`, `loadtest/fanout.py`, `loadtest/kill_server.py`, `loadtest/RESULTS.md`, `loadtest/README.md`, `loadbalancer/main.py`, `app/server.py`._

## What it is

Three files (two test scripts and one shared helper module):

1. `loadtest/common.py` — shared helpers: REST provisioning through the real API, WS URL builder, `/stats` snapshots from each backend, load-balancer `/health` probes, a CPU/RSS monitor, and a percentile helper. Imported, not run directly.
2. `loadtest/fanout.py` — **Test 1**: ramps N sockets, holds, runs 10 senders at 1 msg/s, drains, then reports delivery loss and p50/p95/p99/max latency per tier.
3. `loadtest/kill_server.py` — **Test 2**: 500 sockets, kills one backend mid-traffic, optionally reconnects clients and restarts the killed backend, then reports drops, recovery time, balancer routing lag, and loss by phase.

The generators are separate processes so load does not distort the servers' own CPU numbers. **All measured REST/WS traffic goes through the load balancer on `:8080`**; `/stats` is read directly on `:8001`–`:8003` only for verification.

```
   Load generator (separate asyncio process)
        │  REST: signup / login / group / members  (provisioning, outside measurement)
        ▼
   Load balancer :8080 (round-robin + /health checks every 2s)
        │  WS: N sockets, each send tagged with client_msg_id
        ▼
   3 × FastAPI server :8001/:8002/:8003 ──> Postgres + Redis
        │  GET /stats → {"connections": N, "rooms": M} (read directly per backend)
        ▼
   REPORT: loss %  ·  p50/p95/p99/max  ·  connect rate  ·  CPU/RSS  ·  balancer split
           one JSON per run → loadtest/results/<test>_<UTC>.json
```

## Setup under test

- One machine, 12 cores, ~11 GiB RAM (≈2.7 GiB available during the runs), Python 3.12.3.
- Versions: FastAPI 0.168.0, uvicorn 0.56.0, httpx 0.29.0, websockets 17.4.
- Three FastAPI servers on `:8001`/`:8002`/`:8003` (`SERVER_ID` 1/2/3, **one process each**), Python load balancer on `:8080`, Postgres 16, Redis 7 — all on the same machine as the generator.

## How it is run

```bash
# system under test: 3 single-process servers + load balancer
PORT=8001 SERVER_ID=1 python -m app.main   # terminals 1-3
PORT=8002 SERVER_ID=2 python -m app.main
PORT=8003 SERVER_ID=3 python -m app.main
python -m loadbalancer.main                # :8080, default backends 8001/8002/8003

# Test 1 - fan-out under ramp
.venv/bin/python -m loadtest.fanout \
  --host http://localhost:8080 \
  --tiers 100,500,1000 \
  --users 20 --senders 10 \
  --ramp 10 --hold 5 --traffic 30 --drain 3

# Test 2 - kill a backend mid-traffic
.venv/bin/python -m loadtest.kill_server \
  --host http://localhost:8080 \
  --connections 500 --users 20 --senders 10 \
  --ramp 5 --duration 60 --kill-at 20 \
  --kill-port 8002 --kill-server-id 2 \
  --reconnect --restart --restart-after 20 \
  --restart-cmd 'PORT=8002 SERVER_ID=2 .venv/bin/python -m app.main'
```

Before a run: `curl http://localhost:8080/health` and `for p in 8001 8002 8003; do curl localhost:$p/stats; done`.

## Flags / options

|Option|Default|Meaning|
|---|---|---|
|`--host` (both)|`http://localhost:8080`|Load balancer base URL; `http`→`ws` derived for sockets|
|`--tiers` (`fanout.py`)|`100,500,1000`|Comma-separated connection counts, run in sequence|
|`--users` (both)|`20`|Accounts provisioned before the measured window|
|`--senders` (both)|`10`|Clients sending at 1 msg/s during traffic (fixed, not a percentage)|
|`--ramp` (both)|`10` / `5`|Seconds over which sockets are dialed evenly|
|`--hold` (`fanout.py`)|`5`|Idle window after the ramp (only a `/stats` snapshot), before traffic|
|`--traffic` (`fanout.py`)|`30`|Sender duration per tier|
|`--drain` (`fanout.py`)|`3`|Observation after traffic stops|
|`--connections` (`kill_server.py`)|`500`|Socket count for the kill test|
|`--duration` (`kill_server.py`)|`60`|Total measured window|
|`--kill-at` (`kill_server.py`)|`20`|Seconds into the window when the backend dies|
|`--kill-port` / `--kill-pid` (`kill_server.py`)|`8002` / —|Find the listener PID via `ss -ltnp`, or pass it directly|
|`--kill-server-id` (`kill_server.py`)|`2`|`X-Server-ID` expected for the dead backend|
|`--reconnect` / `--restart` (`kill_server.py`)|off|Retry dropped sockets / relaunch the killed backend|
|`--restart-after` / `--restart-cmd` (`kill_server.py`)|`20` / `""`|Delay and shell command for the relaunch; `--restart` requires a command|

Provisioning happens once per run.

## Flow

### A. Provisioning

1. `common.provision(host, users, group_name)` creates N accounts named `lt_<hex>_<i>`: `POST /api/auth/signup` → `POST /api/auth/login` for a JWT → `GET /api/auth/me` for the UUID. The first account creates **one group** (`fanout-room` / `kill-room`) and adds the others via `POST /api/group/:id/members`. All of this happens **outside** the measured window.
2. Only ~20 accounts exist, so each token is reused across many sockets (about 50 sockets per account at the 1000 tier). The server cares about open sockets, not unique humans.

### B. Build the client fleet

3. Both tests dial with scheduled concurrent tasks: connection _i_ waits `ramp * i / count` seconds, so sockets arrive evenly across the ramp instead of being dialed sequentially. Tokens round-robin over the provisioned identities. All sockets join the same single group via `ws://.../ws/groups/<group>?token=<jwt>`; the balancer proxies the upgrade to a backend.
4. A receiver task per socket matches inbound frames by `client_msg_id` against a `pending` map stamped with `time.perf_counter()` just before the send.
5. `kill_server.py` wraps each socket in a `Client` with a `reader` loop. With `--reconnect`, a dropped socket retries at `min(0.5 × 2^retries, 5)` seconds and records its first successful reconnect.

### C. Connect / traffic phase

6. In `fanout.py`, after the ramp the script holds `--hold` seconds, snapshots `/stats` on all three backends, and sets `connections_in_group = len(live)`. Then `--senders` (10) senders each send one frame per second for `--traffic` (30) seconds: `{"type":"message","content":"fanout-...","client_msg_id":"<uuid hex>"}`. That is 10 × 30 = **300 messages per tier**.
7. **Expected = messages_sent × connections_in_group** — every socket, including each sender's own echo. At 1000 sockets: 300 × 1000 = 300,000.
8. Only the 10 senders' own echoes are timed (300 latency samples per tier). The other sockets are only counted, for loss.
9. In `kill_server.py`, senders run for `--duration` at 1 msg/s; at `--kill-at` the script kills the listener on `--kill-port` (PID from `--kill-pid` or `ss -ltnp`), starts a `probe_lb` task polling the **balancer's** `/health` every 0.25 s, and optionally relaunches the backend with `--restart-cmd`. With `--reconnect`, dropped clients re-dial through the balancer.

### D. Hold phase

10. **Only `fanout.py` has a hold phase.** It has explicit phases: ramp → hold (5 s) → traffic (30 s) → drain (3 s). Each hold/drain only takes a `/stats` snapshot, so the script can verify the balancer spread connections evenly before traffic and that sockets stay connected once senders stop. There is **no memory-per-connection measurement**. `kill_server.py` uses one ramp (5 s) and one 60 s window with the kill and restart inside it.
11. Both scripts sample generator CPU every 1 s (`time.process_time()`) and record peak RSS once (`resource.getrusage`). A run is flagged `valid` only when **average generator CPU ≤ 80 %** — a saturated generator would distort latency.

### E. Report

12. `fanout.py` writes one JSON per run to `loadtest/results/fanout_<UTC>.json`, with a block per tier: `connected`, `dial_failed`, `connect_rate_per_s`, `/stats` after hold and drain, `messages_sent`, `expected_deliveries`, `received_deliveries`, `delivery_loss_pct`, `latency_ms` (p50/p95/p99/max), generator CPU/RSS, and `valid`. **Percentiles are computed per tier** from that tier's own 300 samples.
13. `kill_server.py` writes `kill_server_<UTC>.json`: kill/restart events (with offsets), total drops and drops-at-kill, 95 % recovery offset, last balancer probe routed to the dead backend (including 503s), probe failure count, per-phase (`before`/`failure`/`after`) sent/expected/received/loss/p50/p99, `/stats` before and after, generator CPU/RSS, and `valid`.
14. `common.percentile()` uses `ceil(p/100 × n) − 1` on the sorted list (capped at `n−1`).

## Metrics explained

|Metric|How it is computed|Why it matters|
|---|---|---|
|Connect rate|`connected / connect_elapsed` after the ramp|How fast the balancer + servers accept sockets|
|`/stats` split|`connections`/`rooms` read directly on `:8001`/`:8002`/`:8003`|Confirms round-robin at WebSocket upgrade and that a killed backend has no sockets|
|Loss % (fan-out)|`100 × (1 − received / expected)`, `expected = sent × connections_in_group`|Real delivery completeness over hundreds of thousands of copies|
|Loss % (kill test)|Same formula, but per `before`/`failure`/`after` phase|Separates the transient cost of backend failure from steady state|
|Latency|`perf_counter` from just before send to the matching echo|End-to-end time including DB + Redis + balancer|
|p50 / p95 / p99 / max|`percentile()` (ceil-rank) on sorted latencies, per tier / per phase|Tail latency, not just the average|
|Drops / recovery|Sockets ending at kill time; 95th percentile of reconnect times|Quantifies blast radius and convergence|
|Balancer probe|`/health` every 0.25 s; last offset with dead `X-Server-ID` or a 503|How long the balancer still misbehaved for the dead backend|
|Generator CPU / RSS|`process_time()` samples, `getrusage().ru_maxrss`|Validity gate (≤ 80 % avg) and rough capacity planning|

Reference-only send/echo shape:

```json
{ "type": "message", "content": "fanout-17", "client_msg_id": "<uuid hex>" }
// receiver: wait until frame["type"] == "message" and frame["client_msg_id"] == sent id
```

## Reported results (from `loadtest/RESULTS.md`)

**Test 1 — fan-out under ramp** (10 senders × 1 msg/s for 30 s = 300 messages per tier; expected = sent × connections):

|Tier|Connected|Dial failed|Connect rate|`/stats` 8001/8002/8003|Sent|Expected|Received|Loss|p50|p95|p99|max|CPU avg/peak|Valid|
|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|:-:|
|100|100|0|10.09/s|33 / 33 / 34|300|30,000|30,000|0 %|68.99 ms|132.54 ms|165.87 ms|180.47 ms|6.0 % / 12.2 %|yes|
|500|500|0|50.02/s|167 / 167 / 166|300|150,000|150,000|0 %|290.59 ms|451.30 ms|501.44 ms|524.77 ms|24.1 % / 40.5 %|yes|
|1000|1000|0|99.46/s|333 / 333 / 334|300|300,000|300,000|0 %|589.10 ms|950.94 ms|1084.62 ms|1264.32 ms|45.4 % / 75.9 %|yes|

Latency grows with fan-out (300 copies per message at 1000 sockets), not with message count. Peak generator RSS: 41,832 / 72,672 / 115,304 KB for the three tiers. Raw file: `results/fanout_20261215T110531Z.json`.

**Test 2 — kill server on `:8002` mid-traffic** (500 connections, kill at t = 20 s, restart at t ≈ 40 s, reconnect on):

|Phase|Window|Sent|Expected|Received|Loss|p50|p99|
|---|---|--:|--:|--:|--:|--:|--:|
|before|0–20 s|200|100,000|100,000|0 %|283.17 ms|498.40 ms|
|failure|20 s → 95 % recovery|25|11,006|8,004|27.276 %|325.00 ms|550.15 ms|
|after|recovery–60 s|370|185,000|185,000|0 %|324.73 ms|575.37 ms|

167 sockets dropped (first drops 0.45–0.48 s after the kill); 95 % reconnected 2.849 s after the kill; the last probe that saw a bad response (a 503 with no `X-Server-ID`) came 0.81 s after the kill, and 0 probes were successfully served by server 2. Connected at end: 500/500. `/stats` before: 166 / 167 / 167; after: **250 / 0 / 250** — the restarted server was healthy but had no sockets, because WebSocket connections do not migrate and survivors had already reconnected to the other two. Generator: CPU 35.4 % avg / 45.5 % peak, RSS 100,360 KB — valid. Raw file: `results/kill_server_20261215T110948Z.json`.

## Key points

- **The generator is a client**, not a server. It plays the front end: signup, login, JWT, WebSocket, send/receive.
- **The generators use the real API**, so provisioning exercises auth, membership and group creation too.
- **Traffic goes through the load balancer**; `/stats` is read directly per backend only for verification.
- **One group holds every socket**; fan-out cost comes from one message being copied to all of them.
- **Senders are fixed at 10** in every tier, so only fan-out changes between tiers.
- **`client_msg_id` is the correlation key**, generated with `uuid.uuid4().hex`.
- **Loss is measured against expected deliveries** (`sent × connections_in_group`).
- **A failure window is measured separately**: 0 % before/after does not erase the 27.276 % loss while the backend was dead.
- **Round-robin only places new connections**, so nothing rebalances after a failure.

## Topics explained

**Why separate processes and an 80 % CPU gate?** The generator must not distort the servers' numbers; it can also move to another host. If its own CPU climbs, latency readings reflect the generator loop, not the system — hence `valid = average CPU ≤ 80 %`.

**Why ramp / hold / drain?** Dialing over `--ramp` seconds avoids a connection storm and measures a realistic connect rate. The hold gives a clean `/stats` snapshot of idle connections before traffic; the drain shows connections survive after senders stop. Neither measures memory.

**Why 10 senders at 1 msg/s?** With 1000 sockets, each message produces 1000 copies. Holding the send rate constant isolates fan-out cost: p99 rises from 166 ms to 1085 ms as connections grow 10×, while `messages_sent` stays at 300.

**Percentiles vs averages.** An average hides the slow tail. `common.percentile()` uses a ceil-based rank (`ceil(p/100 × n) − 1`) on each tier's (or phase's) own samples.

**Why is latency high?** It is not added by the script. The stopwatch covers only send → echo. The cost is real: save to Postgres, publish via Redis, copy to every socket from a single-process server, all on one shared machine.

**Why an explicit kill test?** Killing `:8002` measures blast radius (167 dropped sockets), convergence (95 % back in 2.849 s), and balancer lag. The balancer checks its backends every 2 s, so for up to that long it can still be unaware of a dead backend; the 0.25 s figure is only the test probe's polling interval. The 250/0/250 `/stats` split proves WebSocket sessions do not migrate: restarting a server does not reclaim its old clients.

**Did you measure memory?** No. `resource.getrusage` gives only the generator's own peak RSS, and `/stats` exposes only connection and room counts. There is no per-connection memory figure.

## Limitations / things to mention honestly

|Limitation|Why it matters|
|---|---|
|Generator is a single process|The 1000-socket tier hit 75.9 % CPU (still valid); higher tiers need a distributed generator|
|One machine for everything|Balancer, 3 servers, Postgres, Redis and generator are co-located: a local baseline, not a capacity claim|
|One process per server ≈ one core|No multi-box or WAN path was measured|
|"0 % loss" is per-run only|It means received == expected for that run and topology|
|Failure-window loss is separate|The 27.276 % in Test 2 is the cost of sockets whose backend died before reconnect|
|One reported run per tier|300 latency samples per tier, so p99 rests on about 3 points; no repeated runs|
|Kill test was re-run once|The first valid run was replaced after the probe was extended to count 503s; its failure-window loss was lower (9.054 %), so that figure varies between runs|
|No server RSS sampling|`/stats` reports only connections and rooms, not memory|
|Single Postgres writer|Write throughput may cap before connection count does|

## Summary

The load tests use three files: shared helpers (`common.py`), a fan-out-under-ramp test (`fanout.py`), and a kill-a-backend test (`kill_server.py`). Every echo is correlated by `client_msg_id` (`uuid4().hex`). Traffic goes through the Python load balancer on `:8080`, with `/stats` read directly per backend. Fan-out runs at 100/500/1000 connections delivered 0 % loss with p99 166/501/1085 ms; killing a backend at 500 connections dropped 167 sockets, recovered 95 % in 2.849 s, and cost 27.276 % loss in the failure window. Everything ran on one machine, so the numbers are a local baseline.

## Possible interview questions

1. What does the load test actually measure? _Cue: expected-delivery loss, p50/p95/p99/max, connect rate, `/stats` split, generator CPU/RSS._
2. Why are there two test scripts and a helper module? _Cue: shared helpers, fan-out ramp for capacity, kill/restart for failure behavior._
3. How is traffic spread across users and groups? _Cue: `provision()` creates 20 users and one group; tokens round-robin; 10 senders at 1 msg/s._
4. What are the phases of the fan-out test? _Cue: ramp → hold → traffic → drain; the hold checks connection spread via `/stats`, not memory._
5. How is WS echo latency measured? _Cue: `perf_counter` from just before send to the frame with the matching `client_msg_id`; only the 10 senders' echoes are timed._
6. What does "0 % loss" mean? _Cue: received == expected for that run; the kill test's failure window is reported separately._
7. Why isn't a tier above 1000 reported? _Cue: single-process generator peaked at 75.9 % CPU near the 80 % validity line; a higher tier needs distributed workers._
8. How is p99 computed? _Cue: `ceil(0.99 × n) − 1` rank on each tier's sorted latencies._
9. Is there a `/stats` endpoint? _Cue: yes — `GET /stats` on each backend returns `connections`/`rooms`; the scripts read it directly while traffic uses the balancer._
10. What happened when a backend was killed mid-traffic? _Cue: 167 sockets dropped, 95 % reconnected in 2.849 s, 27.276 % failure-window loss, restarted server ended with 0 sockets._
11. Why did the restarted server end up empty? _Cue: WebSockets don't migrate and round-robin only places new connections, so nothing rebalances._
12. Did you measure memory? _Cue: no — only generator RSS; no per-connection figure._