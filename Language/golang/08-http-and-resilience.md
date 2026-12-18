---
tags: [golang, http, gin, resilience, circuit-breaker, interview]
status: learning
last-reviewed: 2026-12-16
---
# HTTP Client & Server, Middleware, Retries & Circuit Breaker

## Three connections in a Gin app
```text
1. Browser/mobile → Gin app     incoming   http.Server (Gin runs on top of it)
2. Gin app → Postgres           outgoing   database/sql (see [[09-database-sql]])
3. Gin app → another API        outgoing   http.Client
```
- `http.Client` is for backend-to-backend calls (payment gateway, SMS provider, another microservice). It lives in the standard library, so there is nothing to install.
- `http.Get(...)` uses `http.DefaultClient`, which reuses connections but has **no timeout**. A hung server can block your goroutine forever, so never use it in production code.

## Keep-alive and connection reuse
A new connection costs a TCP handshake plus a TLS handshake. **Keep-alive** keeps the connection open after a response so the next request skips that setup. Go does it automatically, but only if you don't break it.

| `http.Transport` setting | Meaning |
|---|---|
| `MaxIdleConnsPerHost` | Spare connections kept per host. **Default is only 2**, which is too low if you call one host a lot. |
| `MaxIdleConns` | Total spare connections across all hosts. |
| `IdleConnTimeout` | Close a spare connection after this long. Keep it below the remote side's idle timeout. |
| `DisableKeepAlives` | `true` turns reuse off. Leave it `false`. |

```go
func NewClient() *http.Client {
    t := http.DefaultTransport.(*http.Transport).Clone() // keeps proxy, dial timeouts, HTTP/2
    t.MaxIdleConns = 100
    t.MaxIdleConnsPerHost = 20
    t.IdleConnTimeout = 60 * time.Second
    return &http.Client{Timeout: 10 * time.Second, Transport: t}
}
```
Cloning the default transport matters: a hand-written `&http.Transport{}` has no `IdleConnTimeout` (unlimited), ignores proxy environment variables and doesn't enable HTTP/2 automatically.

### Mistakes that break reuse or leak
- **Not reading and closing the body.** The connection returns to the pool only after the body is read to the end and closed.
  ```go
  resp, err := client.Do(req)
  if err != nil { return err }
  defer resp.Body.Close()
  io.Copy(io.Discard, resp.Body) // drain, even if you ignore the content
  ```
- **A new client per request.** Each client has its own pool, so nothing is reused and sockets pile up.
- **No timeout.** `Client.Timeout` covers the whole exchange including reading the body. For per-request control, use `http.NewRequestWithContext(ctx, ...)`.

**Where to create the client:** create it **once** and share it. It is safe for concurrent use, like your `*sql.DB`. Either keep it as a package-level variable, or build it in `main` and pass it into your services (`payment.NewService(client)`), which is easier to test.

## The server side
- `http.Client` makes requests, `http.Server` receives them. For browser-to-Gin traffic, Gin is the server and the browser is the client. Server keep-alive is on by default.
- `r.Run(":8080")` sets **no timeouts**, which is fine for learning but risky in production. A slow or malicious client can hold connections open forever.

```go
srv := &http.Server{
    Addr:              ":8080",
    Handler:           r,
    ReadHeaderTimeout: 5 * time.Second,  // protects against slow-header attacks (Slowloris)
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      10 * time.Second,
    IdleTimeout:       60 * time.Second, // server-side keep-alive limit
}
```

### Graceful shutdown
On a deploy, Kubernetes sends `SIGTERM`. Without handling it, in-flight requests are cut off.
```go
go func() {
    if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
        log.Fatalf("listen: %v", err)
    }
}()

ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()
<-ctx.Done() // wait for the signal

shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
if err := srv.Shutdown(shutdownCtx); err != nil { // stops accepting, waits for in-flight
    log.Printf("forced shutdown: %v", err)
}
```
`Shutdown` stops accepting new connections and waits for active requests until the deadline. Close your database and stop background workers after it returns.

## Goroutines per request and middleware
- Go starts one goroutine per **connection**, and each request runs in its own goroutine. Requests on one HTTP/1.1 connection run one after another, and different connections run in parallel.
- Consequences: handlers run concurrently, so **protect shared mutable state** with a mutex or atomics. `*sql.DB` and `http.Client` are safe to share.
- Don't use `c *gin.Context` in your own goroutine after the handler returns (see [[06-concurrency-sync-context-race]]).
- A panic in one handler doesn't crash others when the Recovery middleware is on (`gin.Default()` includes it).

**Middleware** wraps a handler to add cross-cutting behavior (logging, auth, recovery, request IDs):
```go
// net/http style
func Logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("%s %s took %s", r.Method, r.URL.Path, time.Since(start))
    })
}
// Gin style: c.Next() runs the rest of the chain, c.Abort() stops it
func Auth() gin.HandlerFunc {
    return func(c *gin.Context) {
        if c.GetHeader("Authorization") == "" {
            c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "unauthorized"})
            return
        }
        c.Next()
    }
}
```

## Retries and exponential backoff with jitter
Retries recover from short glitches. **Backoff** waits longer after each failure (1s, 2s, 4s... up to a cap). **Jitter** randomizes the wait so thousands of clients don't retry at the same moment and hammer a recovering server.
```go
func backoff(attempt int) time.Duration {
    d := time.Second << min(attempt, 5) // cap the shift to avoid overflow
    if d > 30*time.Second { d = 30 * time.Second }
    return time.Duration(rand.Int63n(int64(d))) // "full jitter": random in [0, d)
}
```
**Rules of thumb**
- Retry only **safe** requests: GET, or POST with an **idempotency key**. Otherwise a retry can charge a payment twice.
- Retry on timeouts, connection errors, 5xx and 429. Don't retry other 4xx, because the request itself is wrong.
- Cap attempts and the maximum wait, and stop when `ctx` is done (as the code below does).

## Circuit breaker
Like a fuse: when a dependency is clearly failing, stop calling it so your app doesn't pile up slow, doomed requests.
```text
       too many failures
CLOSED ──────────────────→ OPEN
  ↑                          │
  │ test call succeeds       │ cooldown ends
  │                          ↓
  └──────────────────── HALF-OPEN   (test call fails → back to OPEN)
```
- **Closed:** requests flow, failures are counted. Too many (for example 5 in a row) opens the breaker.
- **Open:** requests fail immediately with no network call. This protects your resources and lets the dependency recover.
- **Half-open:** after a cooldown (say 30s), a few trial requests are allowed. Success closes it, failure reopens it.

Retries handle short blips, the breaker handles longer outages, and together they fail fast.

### Putting it together (`sony/gobreaker`)
```go
var paymentCB = gobreaker.NewCircuitBreaker(gobreaker.Settings{ // one per external service
    Name:        "payment-api",
    MaxRequests: 3,                // trial calls in half-open
    Timeout:     30 * time.Second, // how long it stays open
    ReadyToTrip: func(c gobreaker.Counts) bool { return c.ConsecutiveFailures >= 5 },
})

func GetPayment(ctx context.Context, url string) ([]byte, error) {
    var lastErr error
    for attempt := 0; attempt < 3; attempt++ {
        body, err := paymentCB.Execute(func() (any, error) {
            req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
            if err != nil { return nil, err }
            resp, err := client.Do(req)
            if err != nil { return nil, err }
            defer resp.Body.Close()
            data, err := io.ReadAll(resp.Body)
            if err != nil { return nil, err }
            if resp.StatusCode >= 500 || resp.StatusCode == http.StatusTooManyRequests {
                return nil, fmt.Errorf("retryable status %d", resp.StatusCode)
            }
            return data, nil // other 4xx are the caller's problem: not counted as a failure
        })
        if err == nil { return body.([]byte), nil }
        lastErr = err
        if errors.Is(err, gobreaker.ErrOpenState) || errors.Is(err, gobreaker.ErrTooManyRequests) {
            return nil, err // breaker is open: fail fast, don't retry
        }
        select {
        case <-time.After(backoff(attempt)):
        case <-ctx.Done():
            return nil, ctx.Err()
        }
    }
    return nil, lastErr
}
```
In the handler, call `GetPayment(c.Request.Context(), url)` and return `503` if it fails. (Check your gobreaker version's API: newer releases are generic.) Alternatives: `cenkalti/backoff`, `hashicorp/go-retryablehttp`.

## Interview Q&A
**Why not use `http.DefaultClient`?** It has no timeout, so a stalled server can hang your goroutines forever.

**Why does reading and closing the response body matter?** The connection goes back to the keep-alive pool only after the body is fully read and closed. Otherwise you leak connections and lose reuse.

**What are server timeouts for?** To stop slow or stuck clients from tying up connections. `ReadHeaderTimeout` specifically defends against slow-header attacks.

**How do you shut a Go HTTP server down gracefully?** Catch `SIGTERM`, call `srv.Shutdown(ctx)` with a deadline, then close other resources.

**Why add jitter to backoff?** To avoid a thundering herd where all clients retry at the same instant.

**Circuit breaker vs retry?** A retry gives a failing call another chance. A breaker stops calls to a dependency already known to be down. Retrying a POST is safe only with an idempotency key.

## Related
[[06-concurrency-sync-context-race]], [[09-database-sql]], [[02-functions-defer-errors]] (Recovery, error mapping), [[10-testing-json-logging]] (`httptest`)
