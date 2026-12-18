---
tags: [golang, generics, modules, tooling, interview]
status: learning
last-reviewed: 2026-12-16
---
# Generics, Modules & Tooling

## Generics: what they are
Generics (Go 1.18+) let you write functions and types that work with many types while the compiler still checks types at compile time. You write the logic once instead of copy-pasting per type or falling back to `any` plus type assertions.

```go
func Max[T cmp.Ordered](a, b T) T { // cmp.Ordered: ints, floats, strings
    if a > b { return a }
    return b
}
type Stack[T any] struct{ items []T }
func (s *Stack[T]) Push(item T) { s.items = append(s.items, item) }
```
`T` is a placeholder for a type, the same way a parameter is a placeholder for a value. (Since Go 1.21, `min` and `max` are also built in, so you rarely need your own.)

## Constraints
A constraint says which types a type parameter may be, and therefore which operations you can use on it.

| Constraint | Meaning |
|---|---|
| `any` | No restriction (alias for `interface{}`). You can't use `==` or `+`. |
| `comparable` | Supports `==` and `!=`. Required for map keys. |
| `cmp.Ordered` | Supports `<`, `>` (all ints, floats, strings). |
| `int \| float64` | Union: only these types. |
| `~int` | `int` or any type whose **underlying** type is `int` (e.g. `type ID int`). |
| Custom interface | Your own set of types and/or methods. |

```go
type Number interface{ ~int | ~int64 | ~float64 }

func Sum[T Number](nums []T) T {
    var total T
    for _, n := range nums { total += n }
    return total
}
```
Without the `~`, `type Price float64` would not be accepted, because it is a different type from `float64`.

## Calling generic code
```go
Max[int](3, 5)        // explicit type argument
Max(3, 5)             // inferred from the arguments (the usual way)
s := Stack[string]{}  // generic types always need explicit arguments
```
Go infers type arguments for functions from the values you pass. When there is nothing to infer from (a constructor with no arguments), you must write them.

## Example: a generic thread-safe map
```go
type SafeMap[K comparable, V any] struct {
    mu sync.RWMutex
    m  map[K]V
}

func NewSafeMap[K comparable, V any]() *SafeMap[K, V] {
    return &SafeMap[K, V]{m: make(map[K]V)}
}
func (s *SafeMap[K, V]) Get(k K) (V, bool) {
    s.mu.RLock(); defer s.mu.RUnlock()
    v, ok := s.m[k]
    return v, ok
}
func (s *SafeMap[K, V]) Set(k K, v V) {
    s.mu.Lock(); defer s.mu.Unlock()
    s.m[k] = v
}
cache := NewSafeMap[string, int]() // no arguments, so types are written out
```
`K comparable` is required because map keys must support `==`.

## Example: generic helpers with two type parameters
```go
func Map[T, U any](in []T, f func(T) U) []U {
    out := make([]U, 0, len(in)) // preallocate: we know the size
    for _, v := range in { out = append(out, f(v)) }
    return out
}
func Filter[T any](in []T, keep func(T) bool) []T {
    var out []T
    for _, v := range in { if keep(v) { out = append(out, v) } }
    return out
}
names := Map(users, func(u User) string { return u.Name }) // T=User, U=string inferred
adults := Filter(users, func(u User) bool { return u.Age >= 18 })
```
Go has no built-in `Map`/`Filter`, and a plain `for` loop is often clearer. Use helpers like these only when the same pattern repeats a lot.

## Rules, limits and when to use them
- **Methods can't have their own type parameters.** They can only use the ones declared on the receiver type.
- Union constraints (`int | string`) are only for constraints. You can't declare a normal variable of that type.
- You can only call methods or use operators the constraint allows. With `any` you can't even compare.
- Generics are checked at **compile time**. Nothing is chosen at runtime. (Hint: the compiler shares code between types of similar memory shape, so generics are not always free of overhead.)
- **Good fit:** containers (stack, queue, set), helpers like `Map`/`Filter`/`Reduce`, and algorithms that work for many types.
- **Skip them** when a plain interface already does the job, or when only one type is ever used. Don't add generics "just in case".
- Before writing your own helpers, check the standard library: `slices` (Sort, Contains, Index, Reverse) and `maps` (Clone, Copy). Since Go 1.23, `maps.Keys` returns an iterator, so use `slices.Collect(maps.Keys(m))` when you need a slice.

## Modules: the files
- **`go.mod`** declares the module path, the Go version and required dependencies (`require`), plus optional `replace` and `exclude` lines.
- **`go.sum`** stores cryptographic hashes of every dependency version. When Go downloads a module it verifies the hash, so a tampered or changed dependency is detected. Commit both files.
- **`go mod tidy`** adds missing dependencies and removes unused ones. Run it before committing.

## Modules: how versions work
- Versions use **semantic versioning**: `v1.4.2` (major.minor.patch). Untagged commits get pseudo-versions like `v0.0.0-20240101120000-abcdef123456`.
- **Major version 2+ changes the import path:** `github.com/foo/bar/v2`. Two major versions can therefore live in one build.
- **MVS (Minimal Version Selection):** Go picks the *lowest* version that satisfies every requirement, which is the highest of the minimums asked for by your dependencies. It does not jump to the latest, so builds are deterministic and reproducible.
- `go get github.com/foo/bar@v1.4.2` adds or changes a version. `go get -u ./...` upgrades dependencies.
- `go install pkg@version` installs a **binary tool**. `go get` manages **dependencies** in `go.mod`.
- `replace example.com/lib => ../lib` points a dependency at a local directory, useful when developing two modules together. Don't commit a local-path `replace` for production.
- `go mod vendor` copies dependencies into `vendor/` for offline or locked builds. `go mod why pkg` explains why a dependency is needed.
- **Private modules:** set `GOPRIVATE=github.com/yourorg/*` so Go skips the public proxy and checksum database for them.

## Project layout (common convention)
```text
myapp/
├── go.mod
├── cmd/api/main.go     # entry points; keep main small
├── internal/           # private code: other modules cannot import it
│   ├── service/
│   └── repo/
└── pkg/                # optional: code meant for external use
```
`internal/` is enforced by the compiler, which makes it a real privacy boundary, not just a convention.

## Everyday tooling
| Command | What it does |
|---|---|
| `go run .` / `go build ./...` | Run or compile. |
| `go test ./...` | Run tests. Useful flags: `-run Name`, `-v`, `-count=1` (skip cache), `-cover`, `-race`, `-bench .` |
| `go fmt ./...` | Standard formatting. No style debates. |
| `go vet ./...` | Catches suspicious code: copied locks, lost `cancel`, wrong `Printf` verbs. |
| `go mod tidy` | Clean up dependencies. |
| `go build -gcflags="-m"` | Show escape analysis decisions. |
| `GOOS=linux GOARCH=amd64 go build` | Cross-compile with no extra toolchain. |

- `CGO_ENABLED=0` produces a fully static binary, which is ideal for tiny Docker images.
- Beyond the standard tools, teams usually run `golangci-lint` or `staticcheck` in CI, and `govulncheck` to scan for known vulnerabilities.
- Go's standard library has no separate linter or formatter to configure, which is one reason Go projects look alike.

## Interview Q&A
**`go.mod` vs `go.sum`?** `go.mod` lists what you need and which versions. `go.sum` holds the hashes that prove the downloaded code is the expected code.

**What does `go mod tidy` do?** It syncs `go.mod` and `go.sum` with the imports actually used in your code.

**What is MVS?** Go selects the minimum version that satisfies all requirements, not the newest, so builds stay reproducible.

**Why does a v2 module have `/v2` in its path?** Import compatibility: different major versions are treated as different packages so they can coexist.

**Generics vs interfaces?** Use an interface when you care about *behavior* (methods). Use generics when the *same logic* works across types and you want type safety without assertions.

**What does `~int` mean in a constraint?** Any type whose underlying type is `int`, including your own defined types like `type ID int`.

**What is `internal/` for?** The compiler stops code outside the parent module from importing it, so you can refactor it freely.

## Related
[[03-pointers-interfaces-memory]] (interfaces vs generics), [[06-concurrency-sync-context-race]] (`go vet` and the race detector), [[10-testing-json-logging]] (`go test` flags), [[08-http-and-resilience]] (adding a library with `go get`)
