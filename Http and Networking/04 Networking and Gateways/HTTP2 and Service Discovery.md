# HTTP/2 and Service Discovery

Part of [[00 Index]] · Previous: [[gRPC and Protobuf]]

*From: gRPC, Protobuf, HTTP/2 and Service Discovery: Quick Notes*

## 3. HTTP/2 Binary Framing

HTTP/1.1 is text-based. HTTP/2 keeps the same semantics (methods, headers, status codes) but encodes everything into binary frames.

**Terms:** Frame (smallest unit, with a 9-byte header and a stream ID), Message (a full request or response), Stream (one request/response exchange), Connection (one TCP connection carrying many streams).

**Common frame types:** HEADERS, DATA, SETTINGS, RST_STREAM, PING, GOAWAY, WINDOW_UPDATE.

### Key features

- **Multiplexing:** many requests and responses interleaved on one connection, removing HTTP-level head-of-line blocking and the need for multiple connections.
- **HPACK header compression:** repeated headers sent as small table references.
- **Flow control and stream prioritization.**
- **Server push:** exists, but rarely used and removed from most browsers.

### Limitation

It runs over TCP, so one lost packet stalls all streams (TCP-level head-of-line blocking). HTTP/3 (QUIC over UDP) fixes this.

### Link to gRPC

Each gRPC call is an HTTP/2 stream. The method goes in the path (`/payment.PaymentService/Charge`), the message in DATA frames, and the status in trailers. This is why gRPC streaming works. See [[gRPC and Protobuf]].

## 4. Service Discovery Basics

**Problem:** instance addresses change constantly (autoscaling, redeploys, crashes), so they can't be hardcoded. Service discovery lets a service find another service's current address by name.

### Components

- **Service registry:** stores available instances (Consul, Eureka, etcd, ZooKeeper).
- **Registration:** self-registration by the instance, or third-party registration (Kubernetes).
- **Health checks / heartbeats:** remove dead instances.
- **Lookup:** ask for `payment-service`, get healthy instances.

### Two patterns

| | Client-side discovery | Server-side discovery |
|---|---|---|
| Who picks the instance | The calling service | The load balancer / router |
| Pros | Fewer hops, flexible balancing | Simple clients, centralized logic |
| Cons | Every client needs discovery logic | Extra component, must be highly available |
| Examples | Eureka + Spring Cloud LoadBalancer, gRPC client-side LB | Kubernetes Services, AWS ALB, Nginx, Envoy |

### Extra points

- Even with one instance per service, discovery is still needed to find the current address. Load balancing is the extra part that applies only with multiple instances.
- **Kubernetes:** a Service gives a stable DNS name (`payment-service`), and kube-proxy routes to healthy pods. You rarely build discovery yourself.
- **DNS-based discovery** is simple, but caching and TTLs can return stale addresses.
- **Service mesh** (Istio, Linkerd): sidecar proxies handle discovery, load balancing, retries and TLS, so app code just calls the service name.

## 5. Quick Interview Answers (HTTP/2 and discovery)

- **Why is HTTP/2 faster than HTTP/1.1?** Binary framing, multiplexing, header compression, one connection.
- **Does HTTP/2 fully fix head-of-line blocking?** Only at the HTTP layer. TCP still blocks. HTTP/3 fixes it.
- **Client-side vs server-side discovery?** Caller picks the instance vs load balancer picks it.
- **How does the registry know an instance is dead?** Health checks or expiring heartbeat leases.

The first four quick answers (gRPC vs REST, is gRPC just HTTP/2, the `.proto` address, field numbers) are in [[gRPC and Protobuf]].

See also: [[Load Balancing and Gateways]], [[API Gateway]]
