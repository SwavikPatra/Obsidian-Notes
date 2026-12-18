# RESTful APIs and HTTP

Part of [[00 Index]] · Next: [[API Idempotency and Redis Middleware]]

*From: RESTful APIs, HTTP, & API Idempotency Cheat Sheet*

## RESTful API Modeling & HTTP

**Resource Modeling:** Nouns over verbs (`/orders`, not `/getOrders`). Plurals for collections (`/users/123/orders`). Query params for filtering/pagination (`?status=active&limit=20`).

### HTTP Verbs

- **GET:** Safe & Idempotent (Read).
- **POST:** Unsafe & Non-Idempotent (Create).
- **PUT:** Unsafe & Idempotent (Full Replace).
- **PATCH:** Unsafe & Conditional Idempotency (Partial Update).
- **DELETE:** Unsafe & Idempotent (Remove).

### Core Status Codes

- **200** OK (Success), **201** Created (POST success), **204** No Content (DELETE/PUT success without body).
- **400** Bad Request (Validation error), **401** Unauthorized (Missing auth), **403** Forbidden (No permission), **404** Not Found, **409** Conflict (State collision/concurrent lock), **422** Unprocessable Entity (Domain rule failure).
- **500** Internal Error, **502** Bad Gateway, **503** Service Unavailable.

### Custom Headers

Avoid deprecated `X-` prefix (RFC 6648). Use domain names like `Request-ID`, `Correlation-ID`, `Idempotency-Key`, `API-Version`.

See also: [[API Idempotency and Redis Middleware]]
