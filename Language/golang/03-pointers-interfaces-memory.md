---
tags: [golang, pointers, interfaces, memory, gc, interview]
status: learning
last-reviewed: 2026-12-16
---
# Pointers, Methods, Interfaces & Memory

## Value vs pointer semantics
- **Value semantics:** the function gets a copy of the data. Changes affect only the copy. Good for small structs, primitives and data you treat as immutable.
- **Pointer semantics:** the function gets a copy of the *address*, so it can change the original. Use it for large structs, methods that mutate state, and types that must not be copied (`sync.Mutex`, `sync.WaitGroup`).

```text
Location 0x100 (original variable) : [ Age: 25 ]
                                          ▲
Location 0x200 (pointer variable)  : [  0x100  ]
```
- **Go is strictly pass-by-value.** Passing a pointer copies the 8-byte address, not the struct. Writing through it (`p.Age = 26`) changes the data at `0x100`.
- **Slices, maps and channels** contain internal pointers, so passing them by value still lets a function change elements or entries. But a slice's *length* lives in its header, so an `append` inside a function is not visible to the caller (see [[01-types-slices-maps]]).
- `new(T)` returns a `*T` pointing to a zero value. `&T{...}` does the same with initial values and is more common.
- A nil pointer is safe to hold and compare, but dereferencing it panics. Always check before use when `nil` is a valid state.

## Methods: value vs pointer receivers
```go
func (u User) Name() string   { return u.name } // value receiver: works on a copy
func (u *User) Rename(n string) { u.name = n }  // pointer receiver: can modify u
```
- Use a **pointer receiver** when the method modifies the receiver, when the struct is large, or when the type contains a lock.
- **Consistency rule:** if any method needs a pointer receiver, make them all pointer receivers. Mixing is legal but confusing.
- Go auto-takes the address for you (`u.Rename("x")` works on an addressable variable), but **map elements and values inside an interface are not addressable**, so that shortcut fails there.

### Method sets (decides if a type satisfies an interface)
| Type | Methods it has |
|---|---|
| `T` (value) | only methods declared with receiver `T` |
| `*T` (pointer) | methods declared with receiver `T` **and** `*T` |

If `Rename` has a pointer receiver, then a plain `User` value does **not** implement an interface that includes `Rename`. Only `*User` does. The compile error "method has pointer receiver" comes from this rule.

## Interfaces
- An interface is a set of method signatures. A type satisfies it **implicitly** by having those methods, with no `implements` keyword. This lets the consumer define the interface, even for types it doesn't own.
- Internally an interface value is two words:
  - **`eface`** (empty interface, `any`): `[ type info | data pointer ]`. No methods to look up, so no itable.
  - **`iface`** (non-empty interface): `[ itable pointer | data pointer ]`. The **itable** maps the interface's methods to the concrete type's function addresses, so calls go through one indirection.
- Storing a value in an interface usually copies it to the heap (the data word points to it). This is one reason hot paths avoid `any`.

### Why use interfaces
- **Decoupling:** functions accept behavior rather than a concrete type, so you can swap Postgres for MySQL or a fake.
- **Testing:** pass a mock that implements the interface instead of hitting a real database or API.
- **Standard library composability:** small interfaces like `io.Reader` and `io.Writer` let one function work with files, HTTP bodies and buffers.
- **Encapsulation:** callers see a small contract, not the struct's internals.

### Design guidelines
- **Accept interfaces, return structs.** Callers get flexibility on input and full concrete types on output.
- **Keep interfaces small** (one to three methods). `io.Reader` has one method, which is why it is so widely implemented.
- **Define the interface where it is used** (the consumer package), not next to the implementation. Don't create an interface until you have two implementations or need a mock.

### Example: an interface that makes code testable
```go
// defined in the consumer package, only the methods it needs
type UserStore interface {
    Find(ctx context.Context, id int) (*User, error)
}

type Service struct{ store UserStore }

func NewService(s UserStore) *Service { return &Service{store: s} } // accept interface, return struct

// production: *PostgresStore implements Find
// test: a tiny fake, no database needed
type fakeStore struct{ user *User; err error }

func (f fakeStore) Find(ctx context.Context, id int) (*User, error) { return f.user, f.err }

func TestServiceNotFound(t *testing.T) {
    svc := NewService(fakeStore{err: ErrNotFound})
    _, err := svc.Get(context.Background(), 1)
    if !errors.Is(err, ErrNotFound) { t.Fatalf("got %v", err) }
}
```
`Service` doesn't know or care whether the store is Postgres or a fake. That is the decoupling and testing benefit in one example.

### Type assertions and type switches
```go
s, ok := v.(string) // safe form: ok is false on mismatch
s := v.(string)     // panics if v is not a string

switch x := v.(type) {
case int:    fmt.Println("int", x)
case string: fmt.Println("string", x)
default:     fmt.Println("unknown")
}
```
Prefer the comma-ok form unless a mismatch is truly a bug.

### The nil-interface gotcha (very common question)
An interface is `nil` only when **both** its type and data words are nil.
```go
type MyErr struct{}
func (*MyErr) Error() string { return "boom" }

func find() error {
    var e *MyErr = nil
    return e // interface holds (type=*MyErr, data=nil)
}
fmt.Println(find() == nil) // false!
```
The returned `error` has a type set, so it isn't nil, and `if err != nil` fires even though nothing went wrong. **Fix:** return a literal `nil` on success. Never return a typed nil pointer through an interface.

## Struct embedding
```go
type Animal struct{ Name string }
func (a Animal) Speak() string { return a.Name + " makes a sound" }

type Dog struct {
    Animal        // embedded: its fields and methods are promoted
    Breed string
}
d := Dog{Animal{"Rex"}, "Lab"}
d.Speak() // promoted from Animal
```
- Embedding is **composition, not inheritance**. `Dog` is not an `Animal` and can't be used where an `Animal` is required. The promoted method runs with the *embedded* value as receiver, so there is no virtual dispatch to `Dog`.
- You can override by defining the same method on `Dog`, and still call `d.Animal.Speak()`.
- If two embedded types promote the same name at the same depth, using it is a compile error ("ambiguous selector").
- Interfaces can be embedded too (`type ReadWriter interface { Reader; Writer }`).

## Stack vs heap & escape analysis
- **Stack:** very fast, no GC work. Holds values whose lifetime is tied to a function call, and memory is reclaimed automatically when the function returns. Each goroutine starts with a small stack (about 2 KB) that grows as needed.
- **Heap:** managed by the garbage collector. Holds values that outlive their function or whose size or lifetime isn't known at compile time.
- **Escape analysis** is the compiler's decision, at build time, about where each variable lives. You never choose directly. A value usually **escapes to the heap** when:
  - you return a pointer to a local variable,
  - it is stored in a slice or map that outlives the function, or captured by a closure that outlives it,
  - it is passed to an `any` parameter (often, though inlining can avoid it),
  - its size is large or only known at runtime.
- Check decisions with `go build -gcflags="-m" ./...`. Look for `escapes to heap` and `moved to heap: x`.
- Heap allocations are not "bad". Optimize only after profiling shows allocation pressure on a hot path.

## Garbage collection basics
- Go uses a **concurrent tri-color mark-and-sweep** collector. It marks reachable objects (white, grey, black) while your code keeps running, then sweeps the rest.
- Stop-the-world pauses exist but are very short. The real cost of heavy allocation is CPU spent on GC and slightly higher latency.
- **`GOGC`** (default 100): a collection starts when the heap has grown 100% over the live heap of the previous cycle. Raising it trades memory for less GC work.
- **`GOMEMLIMIT`** (Go 1.19+) sets a soft memory cap, useful in containers to avoid OOM kills.
- Reduce pressure by preallocating slices, reusing buffers, and using `sync.Pool` for short-lived objects (see [[06-concurrency-sync-context-race]]).
- **Memory leaks in Go** are usually logical: goroutines that never exit, unbounded caches or maps, slices holding a huge backing array, and unstopped tickers.

## Interview Q&A
**Is Go pass-by-reference?** No, always pass-by-value. A pointer's address is copied, so it behaves like a reference.

**Value or pointer receiver?** Pointer if the method mutates, the struct is large, or it holds a lock. Be consistent across the type.

**Why doesn't `User` satisfy my interface but `*User` does?** The interface needs a method with a pointer receiver, and only `*User`'s method set includes it.

**Why is `err != nil` true when I returned a nil pointer?** The interface carries a type, so it isn't nil. Return a literal `nil`.

**`eface` vs `iface`?** `eface` is `any` (type + data); `iface` is a non-empty interface (itable + data).

**How do you know if a variable is on the stack or heap?** `go build -gcflags="-m"`. You don't control it directly.

## Related
[[01-types-slices-maps]], [[02-functions-defer-errors]], [[04-generics-modules-tooling]] (when a plain interface is enough), [[06-concurrency-sync-context-race]] (never copy a mutex), [[10-testing-json-logging]] (mocking through interfaces)
