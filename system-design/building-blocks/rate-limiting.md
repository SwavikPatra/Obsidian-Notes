---
tags: [system-design, interview, golang, redis, rate-limiting]
status: learning
last-reviewed: 2026-11-05
---
# Rate Limiting

*Originally written 19 Oct 2026 · @Swavik Patra*

Four algorithms you should be able to explain, compare and sketch in Go at 1.5 years of experience: fixed window, sliding window log, token bucket and leaky bucket. Then three ways to deploy the token bucket: local, Redis-backed, hybrid.

## At a glance
Token bucket is the safe default for a public API; the other three win in narrower cases.

| Algorithm | Memory per user | Bursts | Accuracy | Typical use |
|---|---|---|---|---|
| Fixed window | 1 counter + 1 timestamp | Up to 2x the limit at a window edge | Low | Login attempts, simple internal limits |
| Sliding window log | 1 timestamp per request (grows with the limit) | None, exact | Exact | Strict low limits, such as 5 OTPs per hour |
| Token bucket | 2 numbers (tokens, last refill) | Allowed up to bucket size | Good | Public APIs, API gateways |
| Leaky bucket | 2 numbers (meter) or a queue | Smoothed to a constant output rate | Good | Traffic shaping, calls to a third-party API |

## 1. Fixed window
Count requests in a fixed time slot (for example 100 per minute) and reset the counter when the slot ends.

**How it works**
- Keep a count and the windowStart time per user.
- On each request, if the window has expired, reset count to 0 and start a new window.
- If count < limit, increment and allow. Otherwise reject with 429.

**Pros**
- Simplest to build and explain.
- Tiny memory: one counter and one timestamp per user.
- Fast, O(1) per request.

**Cons**
- Boundary burst: 100 requests at 12:00:59 and 100 more at 12:01:00 means 200 requests in about 1 second, although the limit is 100 per minute.
- Traffic can be uneven, with a rush right after each reset.

**Go snippet**
```go
type FixedWindow struct {
	mu          sync.Mutex
	limit       int
	window      time.Duration
	count       int
	windowStart time.Time
}

func (f *FixedWindow) Allow() bool {
	f.mu.Lock()
	defer f.mu.Unlock()

	now := time.Now()
	if now.Sub(f.windowStart) >= f.window {
		f.windowStart = now // new window, reset the counter
		f.count = 0
	}
	if f.count < f.limit {
		f.count++
		return true
	}
	return false
}
```

**Likely follow-ups**
- **What is the main flaw?** The boundary burst above. A client can send up to 2x the limit across two adjacent windows.
- **How would you do it in Redis?** `INCR rl:{user}:{windowId}` and set a TTL (`EXPIRE`) when the count is 1. Reject if the value is above the limit. INCR is atomic, so no extra lock is needed.
- **Why do you need the mutex?** Many request goroutines hit `Allow()` at once. Without the lock, `count++` is a data race.
- **When is it still a fine choice?** When approximate limiting is enough and memory or simplicity matters most, such as login attempts.

## 2. Sliding window log
Store a timestamp for every request and count only those inside the last N seconds, which gives an exact limit with no boundary burst.

**How it works**
- Keep a sorted list of request timestamps per user.
- On each request, drop timestamps older than `now - window`.
- If the remaining count is below the limit, append now and allow. Otherwise reject.

**Pros**
- Most accurate: the limit holds for any rolling window, not just aligned ones.
- No boundary burst problem.

**Cons**
- Memory grows with the limit, since you store one timestamp per request. 1M users at 100 requests each is 100M timestamps.
- Cleanup work on every request.
- Poor fit for high limits (thousands per minute).

**Go snippet**
```go
type SlidingLog struct {
	mu     sync.Mutex
	limit  int
	window time.Duration
	log    []time.Time // oldest first
}

func (s *SlidingLog) Allow() bool {
	s.mu.Lock()
	defer s.mu.Unlock()

	now := time.Now()
	cutoff := now.Add(-s.window)

	// evict timestamps that fell out of the window
	i := 0
	for i < len(s.log) && s.log[i].Before(cutoff) {
		i++
	}
	s.log = s.log[i:]

	if len(s.log) < s.limit {
		s.log = append(s.log, now)
		return true
	}
	return false
}
```

**Likely follow-ups**
- **Why is memory the problem?** Cost is O(limit) per user, not O(1). That is why it suits small limits only.
- **What is a cheaper alternative?** Sliding window counter: keep the current and previous window counts, then estimate `prev * overlapFraction + current`. It is approximate but uses two numbers per user.
- **How would you do it in Redis?** A sorted set per user: `ZADD` with the timestamp as score, `ZREMRANGEBYSCORE` to drop old entries, `ZCARD` to count. Run the steps in a Lua script so they are atomic.
- **Should rejected requests be logged?** It is a design choice. Logging them punishes clients that keep retrying, because the window never clears. Not logging them is the more common choice.

## 3. Token bucket
A bucket refills with tokens at a steady rate, each request spends one token, and the bucket size caps how big a burst can be.

**How it works**
- The bucket has a `capacity` (max burst) and a `refillRate` (tokens per second, the sustained rate).
- On each request, add tokens for the time elapsed since the last request, capped at capacity.
- If at least 1 token is available, spend it and allow. Otherwise reject.

**Pros**
- Allows short bursts while still enforcing an average rate.
- Tiny memory: two numbers per user.
- Two clear knobs (burst size and rate), easy to tune.
- Widely used, and Go has a standard implementation.

**Cons**
- Bursts reach the backend as-is, so it must tolerate a spike of `capacity` requests.
- Two parameters to tune per endpoint or plan.
- Harder to explain precisely than a fixed counter.

**Go snippet**
```go
type TokenBucket struct {
	mu         sync.Mutex
	capacity   float64
	tokens     float64
	refillRate float64 // tokens per second
	lastRefill time.Time
}

func NewTokenBucket(capacity, rate float64) *TokenBucket {
	return &TokenBucket{capacity: capacity, tokens: capacity, refillRate: rate, lastRefill: time.Now()}
}

func (t *TokenBucket) Allow() bool {
	t.mu.Lock()
	defer t.mu.Unlock()

	now := time.Now()
	elapsed := now.Sub(t.lastRefill).Seconds()
	t.tokens = math.Min(t.capacity, t.tokens+elapsed*t.refillRate) // lazy refill
	t.lastRefill = now

	if t.tokens >= 1 {
		t.tokens--
		return true
	}
	return false
}
```

**Likely follow-ups**
- **Why refill lazily instead of with a ticker goroutine?** A goroutine per user does not scale. Computing the refill from elapsed time on each request needs no background work.
- **What do the two parameters mean?** `capacity` is the largest burst allowed. `refillRate` is the long-run average requests per second.
- **Token bucket vs leaky bucket?** Token bucket lets bursts through up to the bucket size. Leaky bucket forces a constant output rate.
- **Is there a library?** Yes: `golang.org/x/time/rate`. For example `rate.NewLimiter(10, 20)` is 10 per second with a burst of 20, using `Allow()`, `Wait(ctx)` or `Reserve()`.
- **How do you make it per user?** A `map[string]*TokenBucket` guarded by a mutex, with a cleanup job that removes idle entries so memory does not grow forever.

## 4. Leaky bucket
Requests pour into a fixed-size bucket that drains at a constant rate, so the output is smooth even when the input is bursty.

**How it works**
There are two variants, and interviewers usually expect you to know both.
- **Queue variant:** a buffered channel is the bucket. `Submit` does a non-blocking `select` and rejects when the channel is full. A worker goroutine on a `time.Ticker` takes one request per tick and processes it.
- **Meter variant:** no queue. Keep a `level` and `lastLeak` time. On each request, lower `level` by the elapsed time times the leak rate, then allow only if `level + 1 <= capacity`.

**Pros**
- Smooth, constant output, which protects a fragile backend or a rate-limited third-party API.
- Queue variant delays requests instead of dropping them, so short spikes are absorbed.
- Meter variant is as cheap as a token bucket: two numbers per user.

**Cons**
- No burst allowance in the output. A legitimate burst is delayed or rejected even when the system is idle.
- Queue variant makes callers wait, which needs timeouts and cancellation.
- Queue variant keeps requests in memory, so a crash loses them.
- Old queued requests can be served late and be no longer useful.

**Go snippet (queue variant)**

The `Submit` function is the one you already have. The part that makes it a leaky bucket is the worker:
```go
func NewLeakyBucketQueue(capacity int, interval time.Duration) *LeakyBucketQueue {
	lb := &LeakyBucketQueue{queue: make(chan Request, capacity)}
	go lb.worker(interval)
	return lb
}

func (lb *LeakyBucketQueue) worker(interval time.Duration) {
	ticker := time.NewTicker(interval) // 100ms means 10 requests per second
	defer ticker.Stop()

	for range ticker.C {
		select {
		case req := <-lb.queue:
			req.ResultChan <- process(req.Payload) // buffered, never blocks
		default: // bucket empty, nothing to leak this tick
		}
	}
}
```

**Go snippet (meter variant)**
```go
type LeakyBucket struct {
	mu       sync.Mutex
	capacity float64
	level    float64 // current water level
	leakRate float64 // requests drained per second
	lastLeak time.Time
}

func (l *LeakyBucket) Allow() bool {
	l.mu.Lock()
	defer l.mu.Unlock()

	now := time.Now()
	leaked := now.Sub(l.lastLeak).Seconds() * l.leakRate
	l.level = math.Max(0, l.level-leaked)
	l.lastLeak = now

	if l.level+1 <= l.capacity {
		l.level++
		return true
	}
	return false
}
```

**Likely follow-ups**
- **Where is the "leak" in the queue code?** In the worker goroutine. `Submit` only fills the bucket. The ticker drains it at a fixed rate.
- **How do you reject when full?** `select` with a `default` case on the channel send. If the buffer is full, `default` runs immediately and you return a rate-limited error (HTTP 429).
- **What if the client disconnects while waiting?** Pass a context into `Submit`, wait on `ctx.Done()` as well as the result, and have the worker skip requests whose context is already cancelled.
- **How do you stop one user filling the whole bucket?** Give each user their own bucket, or keep a per-user queue and serve them round robin.
- **Leaky bucket vs token bucket?** Leaky bucket shapes traffic to a constant rate. Token bucket allows bursts up to the bucket size. Pick leaky when the downstream cannot take spikes.
- **What are the weaknesses of your queue version?** In-memory only (lost on crash), no per-user fairness, and it works for one server. For several servers, keep state in Redis or use the meter variant with shared storage.

## Follow-ups that apply to all four
These come up whichever algorithm you were asked about, so keep a one-line answer ready for each.

- **Which one would you pick for a public API?** Token bucket. It allows small bursts, uses two numbers per user, and has a ready Go library.
- **Which one for calling a third-party API with a strict rate?** Leaky bucket, because it guarantees a constant outflow.
- **Which one for a strict rule like 5 OTPs per hour?** Sliding window log. The limit is small, so memory is not a concern, and accuracy matters.
- **What do you return when a request is limited?** HTTP 429 Too Many Requests, usually with a `Retry-After` header so clients know when to retry.
- **What key do you limit on?** User ID or API key when the user is known, IP address otherwise. Many users can share one IP behind NAT, so IP limits are coarse.
- **How does this work across several servers?** Move the state to Redis. The check and update must be atomic, so use `INCR` for fixed window or a Lua script for the others. A read-then-write from two servers would race.
- **How do you avoid memory growth with per-user limiters?** Store limiters in a map with a last-seen time, and run a cleanup goroutine that removes idle entries.
- **Where does the limiter sit?** In middleware or an API gateway, before the business logic, so rejected requests cost as little as possible.
- **How do you answer a "design a rate limiter" question?** State the concept, show the core code, then name the limits of your solution (single server, in-memory, no fairness) and say what you would change in production.

---

# Deploying the token bucket: local vs Redis vs hybrid
All three approaches run the same token-bucket algorithm; they differ only in where the bucket is stored.

## Core idea: token bucket
Each client has a bucket holding up to `burst` tokens, refilled at `rate` tokens per second. A request costs 1 token; no token means HTTP 429. Nothing runs on a timer: the refill is worked out lazily when a request arrives.

```
elapsed = now - last_ts
tokens  = min(burst, tokens + elapsed * rate)
last_ts = now
if tokens >= 1:  tokens -= 1  -> ALLOW
else:            REJECT, retry_after = (1 - tokens) / rate
```

## 1. Local limiter
Buckets live in each app instance's memory, in a map from client key to `{tokens, last_ts}`. A check is a map lookup plus arithmetic, so it takes microseconds and adds no failure mode. The catch: every instance counts on its own, so with N instances the real global limit is about N × limit, and counters reset on restart. Idle keys are evicted periodically so the map does not grow forever.

```
buckets = {}   // key -> {tokens, last_ts}

function allow(key):
    b = buckets[key] or {tokens: burst, last_ts: now()}
    b.tokens  = min(burst, b.tokens + (now() - b.last_ts) * rate)
    b.last_ts = now()
    buckets[key] = b
    if b.tokens >= 1:
        b.tokens -= 1
        return true
    return false
```

## 2. Redis-backed limiter
Same bucket, but stored in a shared Redis as a hash with two fields, `tokens` and `ts`. All app instances read and write the same bucket, so the limit is global. The read-refill-spend-write sequence runs as one Lua script, which Redis executes atomically, so two instances cannot spend the same token. The script uses Redis's own clock, so app-server clock skew does not matter, and a TTL removes idle buckets. The cost is one network round trip (about 1 ms) per check, and a decision on what to do if Redis is down: fail open (allow) or fail closed (block).

```lua
-- KEYS[1] = bucket key, ARGV[1] = rate/sec, ARGV[2] = burst
now = redis.call('TIME')                   -- Redis clock, in ms
tokens, ts = HMGET key tokens ts           -- default: burst, now
tokens = min(burst, tokens + (now - ts) * rate / 1000)
allowed = 0
if tokens >= 1 then tokens = tokens - 1; allowed = 1 end
HSET key tokens tokens ts now
PEXPIRE key ttl                            -- idle buckets disappear
return allowed
```

```
// app side, once per request
allowed = EVALSHA(script, key, rate, burst)
if not allowed: return 429
```

## 3. Hybrid
Run both checks in sequence. A generous local bucket goes first: it needs no network and sheds floods and bad actors before they reach Redis. Only requests that pass it hit the Redis bucket, which holds the real quota. A request is allowed only if both pass. Redis sees less traffic, and if it goes down the local limit still gives coarse protection.

```
function handle(request):
    key = client_id(request)

    if not local_allow(key):     // coarse limit, in memory, no network
        return 429

    if not redis_allow(key):     // real global quota, one round trip
        return 429

    return next(request)
```

## When to use which
Use local to protect a single instance, Redis for exact per-user or per-API-key quotas, and hybrid for production APIs that need both.

| | Local | Redis-backed | Hybrid |
|---|---|---|---|
| Where state lives | App memory | Shared Redis | Both |
| Accuracy across instances | Approximate (about N × limit) | Exact | Exact quota, plus a coarse local shield |
| Cost per check | Microseconds | About 1 ms round trip | About 1 ms, with less Redis load |
| If Redis is down | Not applicable | Fail open or closed | Local limit still applies |
| Survives restart | No | Yes | Quota yes, local no |
| Best for | Overload protection per node | Per-user quotas, billing tiers | Production APIs |

## Related
[[notification-system]] (user-level and provider-level limits), [[priority-queues-and-scheduling]], [[messaging-queues-and-streams]]
