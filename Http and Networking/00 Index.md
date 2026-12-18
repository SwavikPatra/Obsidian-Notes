# Backend Notes: Index

Revision notes on web security, REST/APIs, authentication, networking and file uploads. Start here.

## 01 Web Security
- [[SOP and CORS]] (threat model, origins, preflight, misconfigurations)
- [[CSRF]] (attack, defenses, token patterns, why the evil site fails)
- [[XSS]] (stored, reflected, blind XSS, prevention)
- [[Cookies and Storage]] (localStorage vs cookies, cookie flags)
- [[Web Security Summary]] (comparison table, priority order, memory aids)

## 02 REST and APIs
- [[RESTful APIs and HTTP]] (resource modeling, verbs, status codes, headers)
- [[API Idempotency and Redis Middleware]] (Redis workflow, PhonePe/UPI example)
- [[Financial Ledger Design]] (immutable double-entry ledger)

## 03 Authentication and Authorization
- [[Session vs JWT Auth]]
- [[JWT Revocation Strategies]]
- [[RBAC and Design Patterns]] (Go/Gin middleware, Chain of Responsibility, Factory)
- [[JWT Anatomy and Algorithms]]
- [[Refresh Token Rotation]]
- [[JWT Security Risks]]

## 04 Networking and Gateways
- [[Load Balancing and Gateways]] (L4/L7, TLS offload, algorithms, health checks, Q&A)
- [[API Gateway]] (auth offloading, routing, circuit breaker, rate limiting, DDoS, CDN, SYN floods)
- [[gRPC and Protobuf]]
- [[HTTP2 and Service Discovery]]

## 05 File Uploads
- [[Upload Fundamentals]] (multipart, presigned URLs, S3 multipart, tus)
- [[Uploads in Go Gin]] (streaming, safe disk writes, disk to S3, tusd)
