# Q12 Side Notes: Facade, Reverse Proxy, API Gateway

## Facade
- A single front door that hides the complexity behind it.
- In the strangler fig pattern, it sits in front of the monolith and routes each request either to a new service or to the old monolith.
- Clients never notice the migration, and a bad step can be rolled back by flipping the route.
- It's also an OOP design pattern: a simple class wrapping a messy subsystem.

## Reverse Proxy
- A middleman in front of your servers. Clients talk to the proxy, never to the backend directly.
- Jobs: routing, load balancing, TLS termination, caching, hiding backend addresses.
- Examples: Nginx, HAProxy.

## API Gateway
- A reverse proxy plus API-level features: authentication, rate limiting, API keys, request/response transformation, versioning, aggregating multiple service calls, analytics.
- Examples: Kong, AWS API Gateway, Apigee.

## Difference
- Every API gateway is a reverse proxy, but not every reverse proxy is an API gateway.
- A proxy moves traffic around. A gateway also applies API policy to that traffic.
- For a facade that only routes URLs, a plain reverse proxy is enough.

## TLS Termination
- The proxy decrypts HTTPS, so backends can speak plain HTTP internally.
- Advantages:
  - Certificates are managed in one place.
  - Backends spend less CPU on encryption.
  - The proxy can read URLs and headers to route.
  - Internal traffic is easier to debug.
- Trade-off: internal traffic is unencrypted, so it's only safe inside a trusted network.
- Stricter setups use **mTLS** (often via a service mesh like Istio) to encrypt internal traffic too. (interview-relevant, look up later)

## Revise Later
- Shared database problem: database-per-service, sagas (interview-relevant), anti-corruption layer.
- When *not* to use microservices.