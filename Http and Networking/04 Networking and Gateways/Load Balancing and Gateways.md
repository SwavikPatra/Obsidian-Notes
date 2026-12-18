# Load Balancing & Gateways: Interview Revision Notes

Part of [[00 Index]] · Next: [[API Gateway]]

## 0. Big picture

```
Client → L4 LB (edge) → API Gateway cluster (Nginx/Envoy/Kong) → Microservices → DB/Redis
         picks a gateway      picks a service instance
```

- **Load balancer:** distributes traffic across servers.
- **Reverse proxy:** sits in front of servers, hides them, forwards requests. LB is one of its jobs.
- **API gateway:** reverse proxy + API policies (auth, rate limiting).
- **Health checks:** how each hop knows which backends are alive.

## 1. Layer 4 vs Layer 7

- **L4:** routes on IP, port, protocol. Doesn't read content. Forwards or NATs the connection.
- **L7:** terminates the client connection, reads the HTTP request, opens a new connection to a chosen backend. Full reverse proxy.

| | L4 (TCP/UDP) | L7 (HTTP) |
|---|---|---|
| Routes on | IP, port | URL, headers, cookies, host |
| Speed | Very fast, low CPU | Slower, parses requests |
| TLS | Passthrough | Can terminate |
| Protocols | Any TCP/UDP | HTTP, gRPC, WebSocket |
| Content routing | No | Yes (`/api` → API servers) |
| Stickiness | Client IP | Cookie/header |
| Health check | TCP connect | App-level (HTTP 200) |
| Extras | Minimal | Caching, WAF, rate limit, auth, canary |
| Client IP | Preserved | Lost; use `X-Forwarded-For` |
| Examples | AWS NLB, LVS | AWS ALB, Nginx, Envoy |

**Use L4:** max speed, non-HTTP traffic, end-to-end encryption. **Use L7:** web apps/APIs, path routing, TLS offload, WAF, cookie stickiness. Common pattern: L4 at edge → L7 proxies → services.

> L4 = fast but blind. L7 = smart but costlier.

## 2. TLS and offloading

TLS secures HTTPS: encryption, server authentication (CA-signed cert), integrity. Handshake: server sends cert → client verifies → key exchange (e.g., ECDHE) creates a session key → data encrypted with fast symmetric crypto (AES).

**Why offload TLS at the LB/proxy:**

- Saves backend CPU (handshakes are expensive)
- Certs managed in one place
- Needed for L7 features (can't read encrypted URLs/headers)
- Simpler backends, easier logging

**Trade-offs:** LB → backend is plaintext unless re-encrypted or mTLS; LB holds private keys. For end-to-end encryption, use L4 passthrough.

## 3. Load balancing algorithms

| | Round Robin | Least Connections | IP Hash |
|---|---|---|---|
| How | Rotate A→B→C | Fewest active connections | `hash(client_ip) % N` |
| Load-aware | No | Yes | No |
| Sticky | No | No | Yes |
| Pros | Simple, no state | Adapts to uneven/long requests | Sticky without cookies, cache locality |
| Cons | Ignores load | Connections ≠ real load | NAT clumping, reshuffles on server change |
| Best for | Uniform, stateless | Variable/long-lived (WebSocket) | Stateful apps, no shared sessions |

- Weighted variants give stronger servers more traffic.
- Consistent hashing fixes IP Hash reshuffling.
- Others: Least Response Time, Power of Two Choices.

## 4. Stateful vs stateless

**Stateful:** server remembers the client between requests (in-memory cart, session, game world, WebSocket, DB).

- Problem: needs sticky routing, state lost on crash, hard to scale.
- Fix: keep app servers stateless; store state in Redis/DB/JWT. Then Round Robin works.

**When pure JWT + DB isn't enough:**

- JWT is hard to revoke (needs blocklist = state again)
- Real-time, high-frequency state (games, chat) must be in memory
- Memory is microseconds, DB is milliseconds
- Long-lived connections are tied to one server

## 5. Reverse proxies: Nginx vs Envoy

Forward proxy hides clients. Reverse proxy hides servers.

Does: load balancing, TLS termination, routing, caching, compression, rate limiting.

| | Nginx | Envoy |
|---|---|---|
| Config | Static, reload to apply | Dynamic (xDS), live updates |
| Strength | Fast, simple, web server/edge | Observability, retries, circuit breaking |
| Typical use | Edge proxy, ingress | Service mesh sidecar, internal traffic |

## 6. Health checks

- **Passive:** watch real traffic; N errors → mark unhealthy.
- **Active:** probe on a schedule (e.g., `GET /health` every 5s).
- **Depth:** TCP (port open) → HTTP (`/health` 200) → deep (checks DB; risk of cascading removal).
- **Settings:** interval, timeout, unhealthy threshold, healthy threshold (prevents flapping).
- **Kubernetes:** liveness (restart), readiness (send traffic), startup (slow boot).
- Keep endpoints cheap; drain gracefully.

## 7. API gateways

Reverse proxy as the single entry point for APIs. Does what a reverse proxy does plus:

- Auth (JWT, API keys, OAuth)
- Rate limiting and quotas
- Path-based routing to services
- Request aggregation and transformation
- Versioning, analytics

**LB vs Reverse Proxy vs Gateway:** LB spreads traffic; reverse proxy fronts and secures servers; gateway adds API management. They overlap, and one gateway can do all three.

**Why still separate layers?**

- L4 LB is cheaper and faster for raw traffic
- Multiple gateways avoid a single point of failure, and something must balance across them
- A gateway can't balance traffic to itself
- Separation of concerns; non-HTTP traffic needs L4

**Two LB decisions:** LB picks a gateway. Gateway routes by path, then picks a service instance.

**LB redundancy:** cloud LBs are redundant by default; self-managed use a pair with a floating IP (Keepalived).

## 8. Auth at the gateway

**Flow:** read credential → validate (signature, `exp`, `iss`, `aud`) → 401 if invalid, 403 if not allowed → forward with `X-User-Id`.

- AuthN = who are you. AuthZ = allowed? Gateway does coarse authz (role per route); services do fine-grained ("is this your order?").
- JWT needs only the key, no DB. Prefer RS256/ES256 (public key/JWKS; only the auth service can issue) over HS256 (shared secret can forge).
- Gateway doesn't touch the user table. A separate auth service handles login and issues tokens.
- **Revocation:** short-lived JWT + refresh token, or Redis blocklist.
- **Two-point check:** services also verify the JWT (public key only, microseconds). Forward the original JWT, not just a header; check `aud`. Or use mTLS between gateway and services.
- **Caution:** backends must not be directly reachable, or headers can be forged.

## 9. Quick Q&A

- **L4 vs L7?** L4 = IP/port, fast. L7 = reads HTTP, smart routing, TLS offload.
- **Why offload TLS?** Centralize crypto/certs, enable L7 features. Trade-off: plaintext inside network unless re-encrypted.
- **Round Robin vs Least Connections?** Blind rotation vs fewest active connections.
- **IP Hash problem?** NAT clumping, reshuffling on change, not load-aware.
- **Sessions with many servers?** Stateless servers + Redis/JWT; otherwise sticky sessions.
- **Gateway vs reverse proxy?** Gateway = reverse proxy + auth, rate limiting, aggregation.
- **Why multiple gateways?** Avoid SPOF and bottleneck; LB spreads traffic across them.
- **Does the gateway need the user DB?** No. JWT needs only a public key; login lives in the auth service.
- **HS256 vs RS256?** HS256 shared secret (verifiers can forge); RS256 public key verifies only.
- **Status codes:** 401 not authenticated, 403 not allowed, 502 bad backend response, 503 no healthy backend.

See also: [[API Gateway]], [[JWT Anatomy and Algorithms]], [[RBAC and Design Patterns]]
