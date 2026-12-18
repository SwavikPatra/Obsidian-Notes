---
tags: [golang, testing, json, logging, pprof, interview]
status: learning
last-reviewed: 2026-12-16
---
# Testing, JSON, Logging, Config & Profiling

## Testing basics
- Tests live in `*_test.go` files next to the code. A test is `func TestXxx(t *testing.T)`. Run with `go test ./...`.
- `t.Errorf` records a failure and **continues**. `t.Fatalf` records it and **stops** that test immediately. Use `Fatal` when later lines would panic or make no sense (for example, after an unexpected error).
- Useful helpers: `t.Helper()` (marks a function as a helper so failures point at the caller), `t.Cleanup(f)` (runs after the test, like `defer` but also for subtests), `t.TempDir()`, `t.Setenv(k, v)`.
- Name the test package `foo_test` for **black-box** tests that use only the exported API, or `foo` for white-box tests that need internals.
- Handy flags: `-run TestName`, `-v`, `-count=1` (bypass the test cache), `-race`, `-cover`, `-coverprofile=c.out`, `-short`.

## Table-driven tests with subtests
The standard Go style: one test function, many cases in a slice, each run as a named subtest.
```go
func TestDivide(t *testing.T) {
    tests := []struct {
        name    string
        a, b    float64
        want    float64
        wantErr error
    }{
        {"normal", 10, 2, 5, nil},
        {"negative", -9, 3, -3, nil},
        {"divide by zero", 1, 0, 0, ErrDivZero},
    }
    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            got, err := Divide(tc.a, tc.b)
            if !errors.Is(err, tc.wantErr) { // compare errors with errors.Is, not ==
                t.Fatalf("err = %v, want %v", err, tc.wantErr)
            }
            if got != tc.want {
                t.Errorf("Divide(%v, %v) = %v, want %v", tc.a, tc.b, got, tc.want)
            }
        })
    }
}
```
- Adding a case means adding one line. Failures name the subtest (`TestDivide/divide_by_zero`), and `-run 'TestDivide/zero'` runs just that one.
- Add `t.Parallel()` inside a subtest to run cases concurrently. Since Go 1.22 each iteration has its own `tc`, so this is safe. In older code you had to write `tc := tc`.
- Failure messages should say **what was called, what you got, what you wanted**.

## Testing HTTP handlers and clients
**Handler (server side)**, with no real network:
```go
func TestGetUser(t *testing.T) {
    gin.SetMode(gin.TestMode)
    r := gin.New()
    r.GET("/users/:id", getUserHandler(fakeService{}))

    req := httptest.NewRequest(http.MethodGet, "/users/1", nil)
    w := httptest.NewRecorder() // captures status, headers, body
    r.ServeHTTP(w, req)

    if w.Code != http.StatusOK { t.Fatalf("status = %d, body = %s", w.Code, w.Body) }
}
```
**Client code** that calls an external API: start a fake server and point the client at it.
```go
srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusServiceUnavailable) // simulate an outage
}))
defer srv.Close()
_, err := GetPayment(context.Background(), srv.URL) // exercise your retry/breaker logic
```

## Mocking and what to test
- Go mocks through **interfaces**: the service depends on a small interface, and the test passes a hand-written fake (see the example in [[03-pointers-interfaces-memory]]). No framework needed for most cases. Libraries like `testify` (assert/require) or `gomock` help for larger interfaces.
- Test **behavior and error paths**, not just the happy path: not found, timeout, invalid input, database error.
- **Unit tests** use fakes and run fast. **Integration tests** hit a real database (often a throwaway container) and are separated with build tags or `-short`.
- Always run `go test -race ./...` in CI so concurrency bugs surface (see [[06-concurrency-sync-context-race]]).
- Hint: fuzz testing (`func FuzzXxx(f *testing.F)`) and golden files exist for parsers and formatters.

## Benchmarks
```go
func BenchmarkConcat(b *testing.B) {
    for i := 0; i < b.N; i++ { // Go 1.24+ also offers: for b.Loop() { ... }
        concat(words)
    }
}
```
Run `go test -bench . -benchmem`. The output shows ns/op, bytes/op and **allocs/op**, which is the number to watch when reducing GC pressure (see [[03-pointers-interfaces-memory]]). Compare before/after results rather than trusting a single run.

## JSON
```go
type User struct {
    ID      int        `json:"id"`
    Name    string     `json:"name"`
    Email   string     `json:"email,omitempty"` // dropped when empty
    Age     *int       `json:"age"`             // nil → null, distinguishes "0" from "absent"
    Secret  string     `json:"-"`               // never encoded
    private string                              // unexported: always skipped
}
b, err := json.Marshal(u)          // Go value → JSON bytes
err = json.Unmarshal(b, &u)        // JSON bytes → Go value (pass a pointer!)
err = json.NewDecoder(r.Body).Decode(&u) // streaming decode: right for HTTP bodies
```
- **Only exported fields** are encoded. A lowercase field silently disappears from the output.
- `omitempty` skips zero values (`0`, `""`, `false`, nil, empty slice/map). It does **not** skip a zero struct. Use a pointer (`*int`) when `0` is a meaningful value you must still send.
- Unmarshalling into `map[string]any` turns every JSON number into `float64`. Prefer typed structs.
- `decoder.DisallowUnknownFields()` rejects unexpected keys, useful for strict APIs.
- A nil slice encodes as `null`, an empty one as `[]` (see [[01-types-slices-maps]]). Initialize with `[]T{}` if clients expect an array.
- `time.Time` encodes as RFC 3339. Large `int64` IDs can lose precision in JavaScript, so APIs often send them as strings.
- **Custom encoding:** implement `MarshalJSON() ([]byte, error)` / `UnmarshalJSON([]byte) error`, for example to render an enum as text:
  ```go
  func (s Status) MarshalJSON() ([]byte, error) { return json.Marshal(s.String()) }
  ```
- **In Gin:** `c.ShouldBindJSON(&req)` returns an error you handle yourself, while `c.BindJSON` writes a 400 and aborts automatically. Validation tags such as `binding:"required,email"` are checked during binding.

## Logging with `log/slog` (Go 1.21+)
```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}))
slog.SetDefault(logger)

slog.Info("order created", "order_id", id, "user_id", uid, "amount", amt)
reqLog := logger.With("request_id", reqID) // attach fields once, reuse
reqLog.Error("payment failed", "err", err)
```
- **Structured logs** (key-value or JSON) can be searched and aggregated, unlike free-text lines. Use levels (Debug, Info, Warn, Error) properly.
- Log an error **once**, where it is handled, with context (ids), and never log secrets, tokens or full card/PII data.
- `log.Fatal` calls `os.Exit(1)` immediately, so **deferred functions don't run**. Avoid it outside `main` startup.
- Put a request ID into the context in middleware and include it in every log line for tracing a single request.

## Configuration
- Read settings from **environment variables** (`os.Getenv`, or `os.LookupEnv` to tell "unset" from "empty"), then convert with `strconv`. Validate at startup and fail fast if something required is missing.
- Never hard-code secrets or commit them. Libraries such as `viper` or `envconfig` help for larger apps. The `flag` package handles command-line options.

## Profiling with `pprof`
- Add `import _ "net/http/pprof"` and serve it on an **internal-only** port (never expose it publicly). Endpoints include `/debug/pprof/profile` (CPU), `/heap`, and `/goroutine`.
- Analyze with `go tool pprof http://localhost:6060/debug/pprof/heap`, then `top` or `web`.
- Typical uses: find CPU hot spots, heap growth, and goroutine leaks (see [[07-concurrency-patterns]]). Measure first, and optimize only what the profile points at.

## Interview Q&A
**What is a table-driven test and why use it?** A slice of cases looped with `t.Run`. It keeps tests compact, makes adding cases trivial, and gives named failures.

**`t.Error` vs `t.Fatal`?** `Error` logs and continues, `Fatal` logs and stops that test.

**How do you test an HTTP handler?** Build a request with `httptest.NewRequest`, record the response with `httptest.NewRecorder`, call `ServeHTTP`, and assert on status and body.

**How do you mock a database in Go?** Depend on an interface and pass a fake. For the SQL itself, use an integration test with a real database.

**Why doesn't my struct field appear in JSON?** It is unexported, tagged `json:"-"`, or removed by `omitempty`.

**How do you tell `0` from "missing" in JSON?** Use a pointer field (`*int`).

**How would you find a memory or goroutine problem in production?** Expose `pprof` internally, take heap and goroutine profiles, and compare over time.

## Related
[[02-functions-defer-errors]], [[03-pointers-interfaces-memory]], [[08-http-and-resilience]], [[09-database-sql]], [[04-generics-modules-tooling]] (`go test` flags)
