# API Gateway: Revision Notes

Part of [[00 Index]] · Previous: [[Load Balancing and Gateways]] · Next: [[gRPC and Protobuf]]

## 1. Auth offloading

- Gateway validates the token once (signature, `exp`, `iss`, `aud`); services get only authenticated requests plus trusted headers (`X-User-Id`, roles).
- Invalid token gives **401** at the gateway; role not allowed for route gives **403**.
- **Token validation options:** local JWT (fast, hard to revoke), introspection (revocable, slower), API keys, session cookies.
- **Split of responsibility:** authentication at the gateway, coarse authz (role vs route) at the gateway, fine-grained authz (can user 42 edit order 99) in the service.
- **Pitfalls:** services trusting headers blindly, gateway as a single point of failure or a "god component", caching JWKS keys, revocation (use short TTL).

## 2. Securing gateway to service

**Zero trust:** a service must only accept traffic that provably came from the gateway.

Layers: private network/firewall, mTLS (both sides present certs; a service mesh automates it), short-lived signed internal JWT, and the gateway stripping client-supplied identity headers.

```go
tlsCfg := &tls.Config{ClientAuth: tls.RequireAndVerifyClientCert} // mTLS on the service
req.Header.Del("X-User-Id") // gateway: never forward client-forged identity headers
```

## 3. Routing

- Match on path (most common), method, host, headers, query. Most specific match wins.
- Features: path rewriting, load balancing, service discovery, versioning, retries/timeouts.
- **Canary/weighted routing:** send a small % to the new version, then ramp up; use sticky routing so a user stays on one version.
- **Service discovery:** a registry (K8s DNS, Consul, Eureka) tells the gateway which instances are healthy; no hardcoded IPs.
- **Aggregation:** the gateway calls several services in parallel and merges the results; set timeouts, allow partial data, and move complex cases to a BFF.

## 4. Circuit breaker

Prevents cascading failure when a service is slow or down.

- **States:** Closed (normal), Open (fail fast with 503 or a fallback), Half-open (trial requests after a cool-down).
- Use an error rate over a window; count only 5xx and timeouts; one breaker per service; tune it together with retries.
- Timeout limits each call, retry handles blips, breaker handles sustained failure. Library: `sony/gobreaker`.

## 5. Rate limiting

Returns **429** (plus `Retry-After`) when the limit is exceeded. Key by IP, user ID, API key or route; user ID is best after auth.

Multiple gateway instances need shared counters in Redis (atomic `INCR`, or Lua scripts to avoid races).

### Per-user, per-API limits

- Key is just a string: `rl:{user}:{routeName}`, plus `rl:{user}:global` for the generic limiter.
- Config map lists only the APIs with explicit limits. A restricted API checks both global and route keys; others check global only.
- Always set Expire (on first request, `count == 1`). Never put unbounded values (order IDs, raw URLs) in the key; use the route pattern.
- Key count is only active users x limited APIs, and keys auto-expire, so memory stays small.
- Rejected requests may still consume global budget; use a Lua script if you need exact semantics.

### Algorithms

| Algorithm | Idea | Notes |
|---|---|---|
| Fixed window | Counter per time slot | Boundary burst (about 2x limit) |
| Sliding window log | Sorted set of timestamps, drop old, count | Exact, memory heavy |
| Sliding window counter | Weighted previous + current window | Approximate, cheap |
| Token bucket | Tokens refill at a steady rate; a request takes one | Burst bounded by capacity (a deliberate setting) |
| Leaky bucket | Queue drained at a fixed rate; drop if full | Smooth output; adds latency |

```go
// Lazy refill: no goroutine per bucket
b.tokens = math.Min(capacity, b.tokens+elapsed*refillPerSec)
```

- Token bucket suits per-user API limits. Leaky bucket suits protecting slow or heavy backends (LLMs, GPUs).
- Leaky bucket costs: queue wait latency, fairness (use a queue per user), in-process queue per instance.
- Common pattern: token bucket per user at the edge plus a leaky bucket or concurrency limit before the heavy backend.

## 6. DDoS defence (layered)

Order: CDN/scrubbing, then firewall/LB, then gateway, then services.

- Volumetric/L3-L4 (SYN/UDP floods) is handled by the CDN, cloud provider and OS. L7 (HTTP floods) is handled by the gateway.
- **Gateway tools:** rate limits, request/header size caps, short timeouts (slowloris), cheap early auth rejection, temp IP bans, WAF, bot checks, caching, load shedding.
- Distributed attacks defeat per-IP limits. Trust `X-Forwarded-For` only from your own CDN/LB. Lock the origin so it accepts traffic only from the CDN.

## 7. CDN

Sits between client and gateway: Client, CDN edge, (LB), gateway, services.

- Beyond static caching: API GET caching, TLS termination, DDoS absorption, WAF/bots, hiding origin IP.
- Dynamic requests (POST etc.) pass through uncached. The gateway must read the real client IP from a header.
- Works mainly at L7, and also at L3/L4 for flood filtering.

## 8. OSI layers and visibility

- Data is nested like envelopes: `L2 | L3 IP | L4 TCP | L7 HTTP`.
- A device at layer N sees its own layer plus the lower ones (L4 device: IP + port; L7 device: also URL, headers, JWT).
- Gateway is L7 but still sees the IP (`r.RemoteAddr`), so IP limiting works.
- HTTP content is visible only after TLS termination. This is why per-user, per-route limiting needs L7.

## 9. SYN flood and SYN cookies

- TCP handshake: SYN, SYN-ACK, ACK. A SYN flood sends many SYNs (often spoofed IPs) and never completes the ACK, filling the half-open backlog.
- It happens below L7, so the gateway never sees it.
- **SYN cookie:** the server encodes `hash(IPs, ports, time, secret)` into the SYN-ACK sequence number and stores nothing. Only a valid ACK (cookie + 1) gets a real connection allocated.
- Other defences: bigger backlog, shorter timeouts, firewall SYN rate limits, CDN/scrubbing.

See also: [[Load Balancing and Gateways]], [[JWT Revocation Strategies]], [[RBAC and Design Patterns]]
