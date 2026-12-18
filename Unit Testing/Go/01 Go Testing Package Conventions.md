---
tags: [testing, go, interview]
---
# 1. Go testing package conventions

## File and function rules
- Test files end with `_test.go`. The compiler excludes them from normal builds.
- Test functions: `func TestXxx(t *testing.T)`. After `Test`, the next letter must be uppercase (`TestAdd` works, `Testadd` is ignored).
- Same package (`package calc`) = white-box testing, can access unexported identifiers.
- `package calc_test` = black-box testing, only the public API. Preferred for testing what users of your package see.
- Benchmarks: `func BenchmarkXxx(b *testing.B)` with a `for i := 0; i < b.N; i++` loop (or `b.Loop()` in newer Go).
- Examples: `func ExampleXxx()` with an `// Output:` comment. They run as tests and appear in godoc.
- Fuzz tests: `func FuzzXxx(f *testing.F)` (Go 1.18+).
- `TestMain(m *testing.M)`: one-time setup/teardown for a whole package. Must call `os.Exit(m.Run())`.

## Running tests
```bash
go test ./...                 # all packages
go test -v ./...              # verbose
go test -run TestAdd          # regex filter on test names
go test -run TestDivide/by_zero   # a subtest (spaces become underscores)
go test -count=1 ./...        # bypass test cache
go test -race ./...           # race detector
go test -cover ./...          # coverage %
go test -coverprofile=c.out ./... && go tool cover -html=c.out
go test -short ./...          # tests can skip when testing.Short()
go test -bench=. -benchmem    # benchmarks
go test -timeout 30s ./...
```

## `*testing.T` methods to know

| Method | Behavior |
|---|---|
| `t.Error` / `t.Errorf` | Mark failed, continue test |
| `t.Fatal` / `t.Fatalf` | Mark failed, stop test (`runtime.Goexit`) |
| `t.Log` / `t.Logf` | Output shown on failure or with `-v` |
| `t.Skip` | Skip the test |
| `t.Helper()` | Marks function as helper so failure line points at the caller |
| `t.Cleanup(fn)` | Runs after test and its subtests finish (LIFO order) |
| `t.TempDir()` | Temp dir auto-removed after test |
| `t.Setenv(k, v)` | Set env var, restored after test |
| `t.Run(name, fn)` | Subtest |
| `t.Parallel()` | Run in parallel with other parallel tests |

## Gotchas worth remembering
- **Fatal must be called from the test goroutine.** Calling `t.Fatal` inside a spawned goroutine is wrong; use `t.Error` and signal back.
- **Test cache:** Go caches passing results when inputs are unchanged. Use `-count=1` to force a rerun.
- **Helpers:** call `t.Helper()` first so errors report the calling line.
- **Go 1.22+ changed loop variable semantics:** each iteration now has its own copy of the loop variable, so the old `tc := tc` line is no longer needed. In older versions it was required with `t.Parallel()`.
- **Convention for messages:** `got X, want Y`.

```go
if got != want {
    t.Errorf("Add(2,3) = %d, want %d", got, want)
}
```

## Helper function example
```go
func newTestServer(t *testing.T) *Server {
    t.Helper()
    s := NewServer()
    t.Cleanup(s.Close)
    return s
}
```

---
Next: [[02 Table-Driven Tests]] | Up: [[00 Go Testing - Index]]
