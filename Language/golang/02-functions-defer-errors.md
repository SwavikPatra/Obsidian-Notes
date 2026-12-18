---
tags: [golang, basics, defer, errors, closures, interview]
status: learning
last-reviewed: 2026-12-16
---
# Functions, Closures, `defer`/`panic`/`recover` & Errors

## Function basics
- Functions can return **multiple values**. The idiom is `(result, error)`, and the caller checks `err` first.
- **Named results** (`func f() (n int, err error)`) are declared as variables at the top of the function. A bare `return` returns their current values. Use them for short functions or when a `defer` needs to change the result. Avoid bare returns in long functions because they hide what is returned.
- **Variadic** functions take `...T`. Inside, the parameter is a `[]T`. To pass an existing slice, spread it: `sum(nums...)`.
- Functions are values: you can store them in variables, pass them as arguments, and return them. Go has no overloading and no default arguments.
- Everything is passed by value, including slices, maps and pointers (their headers or addresses are copied). See [[03-pointers-interfaces-memory]].

## Closures
A closure is a function literal that **captures variables from the surrounding scope by reference**, not a copy of their values.
```go
func counter() func() int {
    n := 0
    return func() int { n++; return n } // n lives on, shared by every call
}
c := counter()
c(); c() // 1, 2
```
### The loop variable gotcha
```go
for i := 0; i < 3; i++ {
    go func() { fmt.Println(i) }() // captures i
}
```
- **Before Go 1.22**, the loop had one `i` shared by all iterations. By the time goroutines ran, `i` was often `3`, so you would see `3 3 3`.
- **Since Go 1.22**, each iteration gets its own copy of the variable, which fixes this. The fix applies only if your `go.mod` says `go 1.22` or newer, so check the version in older projects.
- The classic fix for old code: pass the value as an argument, `go func(i int) {...}(i)`, or shadow it with `i := i`.

## `defer`
`defer f()` schedules `f` to run when the **surrounding function returns** (not when the block ends), whether it returns normally or panics.
- **LIFO order:** the last deferred call runs first.
- **Arguments are evaluated immediately**, at the `defer` line, not when the call finally runs:
  ```go
  x := 1
  defer fmt.Println(x) // prints 1, even if x becomes 5 later
  x = 5
  ```
- **Named results can be changed by a deferred closure**, since it runs after the `return` value is set but before the function really exits:
  ```go
  func f() (n int) {
      defer func() { n *= 2 }()
      return 3 // f() returns 6
  }
  ```
- **Defer in a loop is a trap.** Deferred calls pile up until the function ends, so opening many files in a loop keeps them all open. Move the loop body into its own function so the defer runs per iteration.
- Typical uses: `defer mu.Unlock()`, `defer f.Close()`, `defer cancel()`, `defer wg.Done()`. Write the defer right after acquiring the resource so you can't forget it.
- For writes, `Close()` can return an important error (data may not be flushed). Don't blindly ignore it in write paths.

## `panic` and `recover`
- `panic` stops normal execution, runs the deferred functions while unwinding the stack, and crashes the program if nobody recovers.
- `recover()` returns the panic value and stops the unwinding, but **only when called directly inside a deferred function**:
  ```go
  defer func() {
      if r := recover(); r != nil {
          log.Printf("recovered: %v", r)
      }
  }()
  ```
- **A panic only unwinds its own goroutine.** If a goroutine panics and has no `recover` of its own, the whole program crashes. A `recover` in `main` or the parent does not help.
- Use `recover` at boundaries (HTTP middleware such as Gin's Recovery, top of worker goroutines) so one bad request doesn't take down the service.
- Don't use panic for normal errors. Reserve it for bugs and impossible states.
- Common runtime panics: nil pointer dereference, index out of range, writing to a nil map, closing a closed channel, sending on a closed channel, and a failed single-value type assertion.
- `fatal error: concurrent map writes` and deadlocks (`all goroutines are asleep`) are fatal errors, **not** panics. `recover` can't catch them.

## Errors
An error is any value with the method `Error() string`. Go has no exceptions: functions return errors and callers handle them explicitly.

### Creating and wrapping
```go
var ErrNotFound = errors.New("not found")                  // sentinel error

func GetUser(id int) (*User, error) {
    u, err := repo.Find(id)
    if err != nil {
        return nil, fmt.Errorf("get user %d: %w", id, err) // %w wraps
    }
    return u, nil
}
```
- `%w` wraps the original error so it stays inspectable. `%v` only formats text and **loses the chain**.
- Add context at each layer ("get user 7: query: connection refused") so the final message reads like a trace.

### Checking errors
- `errors.Is(err, ErrNotFound)` walks the wrapped chain looking for an equal error. Use it instead of `err == ErrNotFound`, which fails once the error has been wrapped (for example, `sql.ErrNoRows`).
- `errors.As(err, &target)` walks the chain looking for an error of a particular **type** and assigns it to `target`:
  ```go
  type ValidationError struct{ Field string }
  func (e *ValidationError) Error() string { return "invalid " + e.Field }

  var ve *ValidationError
  if errors.As(err, &ve) { fmt.Println(ve.Field) }
  ```
- `errors.Join(e1, e2)` (Go 1.20+) combines several errors into one.

### Sentinel vs custom error types
- **Sentinel errors** (`ErrNotFound`) answer "which error is it?" and are checked with `Is`. They are simple but part of your public API.
- **Custom types** carry extra data (the field name, an HTTP status, a retry flag) and are checked with `As`.
- Typical API use: map errors to responses at the handler layer, for example `errors.Is(err, ErrNotFound)` becomes a 404 and everything else a 500.

### Example: mapping errors to HTTP responses
Keep the service layer free of HTTP details and translate errors once, at the handler:
```go
func handleGetUser(c *gin.Context) {
    u, err := svc.GetUser(c.Request.Context(), id)
    var ve *ValidationError
    switch {
    case err == nil:
        c.JSON(http.StatusOK, u)
    case errors.Is(err, ErrNotFound):
        c.JSON(http.StatusNotFound, gin.H{"error": "user not found"})
    case errors.As(err, &ve):
        c.JSON(http.StatusBadRequest, gin.H{"error": ve.Error()})
    default:
        log.Printf("get user: %v", err)                 // log the real cause once
        c.JSON(http.StatusInternalServerError, gin.H{"error": "internal error"})
    }
}
```
The client gets a safe message and the logs keep the full wrapped chain.

### Good habits
- Check `err` immediately. Don't ignore errors with `_` unless you can explain why.
- **Handle an error once:** either log it or return it, not both, otherwise one failure produces duplicate logs at every layer.
- Error strings start lowercase with no trailing punctuation, because they are usually wrapped inside longer messages.
- A function that returns a nil pointer inside an `error` interface can make `err != nil` true by mistake (see the nil-interface gotcha in [[03-pointers-interfaces-memory]]).

## Packages, visibility and `init`
- Code is organized in **packages**; one directory is one package. A name starting with an uppercase letter is exported, anything else is private to the package. There are no `public`/`private` keywords.
- `init()` functions run automatically once per package, after variable initialization and before `main()`. A package can have several. Use them sparingly because hidden startup logic is hard to test.
- **Initialization order:** imported packages first (dependencies before dependents), then package-level variables, then `init()`, then `main()`.
- **Import cycles are a compile error** (A imports B imports A). The usual fix is to move shared types into a third package or depend on an interface defined by the consumer.
- An unused import or unused local variable is also a compile error. A blank import (`import _ "github.com/lib/pq"`) is used only for its `init()` side effect, such as registering a database driver.

## Interview Q&A
**When does a deferred call's argument get evaluated?** At the `defer` statement, not at execution time.

**What order do multiple defers run in?** Last in, first out.

**Can `recover` catch a panic from another goroutine?** No. Each goroutine needs its own `recover`.

**`errors.Is` vs `errors.As`?** `Is` checks whether a specific error value is in the chain. `As` checks whether an error of a specific type is in the chain and extracts it.

**Why use `%w` instead of `%v` in `fmt.Errorf`?** `%w` keeps the original error in the chain so `Is` and `As` still work. `%v` flattens it to text.

**What did Go 1.22 change about `for` loops?** Each iteration has its own copy of the loop variable, which removes the classic closure-captures-loop-variable bug.

**Should you panic in library code?** Generally no. Return errors and let the caller decide. Panic is for programmer errors and unrecoverable states.

## Related
[[01-types-slices-maps]], [[03-pointers-interfaces-memory]], [[06-concurrency-sync-context-race]] (`defer` with locks, `cancel()`), [[08-http-and-resilience]] (Recovery middleware), [[10-testing-json-logging]] (testing error paths)
