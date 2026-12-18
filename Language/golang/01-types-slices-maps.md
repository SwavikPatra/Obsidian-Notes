---
tags: [golang, basics, slices, maps, strings, interview]
status: learning
last-reviewed: 2026-12-16
---
# Types, Zero Values, Slices, Maps & Strings

## Zero values
Every variable declared without a value gets a **zero value**. There is no uninitialized memory in Go.

| Type | Zero value |
|---|---|
| `int`, `float64` | `0` |
| `string` | `""` |
| `bool` | `false` |
| pointer, slice, map, channel, func, interface | `nil` |
| struct | every field set to its own zero value |

- Good Go design makes the zero value useful. A `sync.Mutex` is unlocked and ready, a `bytes.Buffer` is empty and ready, and a nil slice works with `append` and `len`.
- Not every nil is equally safe: reading a nil map is fine, but **writing to a nil map panics**.

## `var`, `:=`, `const`, `iota`
- `:=` declares and assigns, and works only inside functions. At least one variable on the left must be new.
- **Shadowing gotcha:** `:=` inside an inner block (`if`, `for`) creates a *new* variable that hides the outer one. A common bug is `err :=` inside an `if` block, so the outer `err` never gets the value.
- `const` values are fixed at compile time. Untyped constants (like `1 << 20`) have arbitrary precision until used.
- `iota` auto-increments inside a `const` block and is used for enums:

```go
type Status int
const (
    Pending Status = iota // 0
    Active                // 1
    Closed                // 2
)
```

## Arrays vs slices
- **Array:** fixed length, and the length is part of the type (`[3]int` and `[4]int` are different types). It is a value type, so assigning or passing it copies all elements. Rarely used directly.
- **Slice:** a small struct (a *slice header*) with three fields: pointer to a backing array, `len`, and `cap`. This is what you use day to day.
- Passing a slice copies only the header (24 bytes on 64-bit). The copy still points to the **same backing array**, so changing an element in a function is visible to the caller.

## How slices work
```go
s := make([]int, 3, 5) // len=3, cap=5
t := s[1:3]            // shares s's array: len=2, cap=4
t[0] = 99              // s[1] is now 99 too
```
- `len` is how many elements you can read. `cap` is how many fit in the backing array before it must be replaced.
- `s[low:high]` creates a new header over the same array. The cap of the result runs from `low` to the end of the original array.
- The full slice expression `s[1:3:3]` caps the capacity, so a later `append` is forced to copy instead of overwriting shared memory.

### `append` behavior
- If `len < cap`, `append` writes into the existing backing array (in place). If `len == cap`, it allocates a bigger array (roughly 2x for small slices, less for large ones), copies the elements, and returns a header pointing to the new array.
- Because the result may be a different array, **always assign it back**: `s = append(s, x)`.
- Preallocate when you know the size: `make([]T, 0, n)` avoids repeated reallocation.

### Slice gotchas (very common in interviews)
1. **Append inside a function doesn't change the caller's length.** The function gets a copy of the header, so its `append` updates only its own `len`. Return the new slice (`s = add(s, x)`) or pass `*[]T`.
2. **Aliasing after append:**
   ```go
   a := make([]int, 3, 4)
   b := append(a, 1) // fits in cap: writes into a's array
   c := append(a, 2) // overwrites the same slot, so b[3] is now 2
   ```
3. **Memory retention:** `small := huge[:10]` keeps the entire huge array alive. Copy what you need: `small := append([]T(nil), huge[:10]...)`.
4. **nil vs empty:** both have `len == 0` and both work with `append`. Only the nil slice `== nil`. JSON encodes nil as `null` and empty as `[]`, which matters in APIs.
5. **`copy(dst, src)`** copies `min(len(dst), len(src))` elements. A destination with `len 0` copies nothing.
6. **Deleting an element:** `s = append(s[:i], s[i+1:]...)` keeps order. Since Go 1.21, `slices.Delete(s, i, i+1)` does the same.

## Maps
- A map is a hash table. Create it with `make(map[string]int)` or a literal. A `var m map[string]int` is **nil**: reads work, writes panic with "assignment to entry in nil map".
- **Missing key** returns the zero value, so you can't tell "absent" from "stored zero" without the comma-ok form:
  ```go
  v, ok := m["x"] // ok is false if the key is absent
  ```
- **Keys must be comparable** (`==` works): ints, strings, bools, pointers, arrays, and structs whose fields are all comparable. Slices, maps, and functions cannot be keys.
- **Iteration order is random on purpose**, so code never depends on it. For ordered output, collect keys, sort them, then loop.
- Deleting during a `range` is safe. Inserting during a `range` may or may not show up in the loop.
- A map variable holds a pointer to the real table, so passing a map to a function lets it modify the original (including adding keys).
- **Struct values in a map are not addressable:** `m["a"].count++` does not compile. Either store pointers (`map[string]*Item`), or copy out, modify, and store back.
- **Not safe for concurrent use.** Two goroutines writing at once causes `fatal error: concurrent map writes`, which is a crash that `recover` cannot catch. Protect with `sync.RWMutex` or `sync.Map` (see [[06-concurrency-sync-context-race]]).
- A set is usually `map[T]struct{}`, because the empty struct uses zero bytes.
- Hint: deleting keys doesn't shrink a map's memory. Rebuild the map if it grew huge and emptied out.

## Strings, bytes and runes
- A `string` is an **immutable** sequence of bytes, normally UTF-8. `byte` is an alias for `uint8`. `rune` is an alias for `int32` and holds one Unicode code point.
- `len(s)` counts **bytes**, not characters. `s[i]` returns a byte.
  ```go
  s := "héllo"
  len(s)                    // 6 (é takes 2 bytes)
  utf8.RuneCountInString(s) // 5
  ```
- `for i, r := range s` iterates **runes**; `i` is the byte offset of each rune. A plain `for i := 0; i < len(s); i++` iterates bytes and will split multi-byte characters.
- Convert with `[]rune(s)` when you need to index by character (for example, reversing a string). Conversions between `string` and `[]byte` copy the data.
- Strings are immutable, so `s += "x"` in a loop creates a new string every time (O(n²)). Use `strings.Builder`:
  ```go
  var sb strings.Builder
  for _, w := range words { sb.WriteString(w) }
  result := sb.String()
  ```
- Useful packages: `strings` (Split, Join, Contains, TrimSpace, Fields), `strconv` (Atoi, Itoa, ParseFloat), `unicode/utf8`.

## Structs
- A struct groups named fields. Create one with a literal, and prefer **named fields** so adding a field later doesn't break the code:
  ```go
  type User struct {
      ID    int
      Name  string
      Email string `json:"email,omitempty"` // struct tag, read via reflection (JSON, DB mappers)
  }
  u := User{ID: 1, Name: "Asha"} // Email is the zero value ""
  p := &u                        // p.Name works: Go auto-dereferences
  ```
- Fields starting with an **uppercase** letter are exported (visible to other packages and to `encoding/json`). Lowercase fields are private to the package, and `json` silently skips them. This is a very common "why is my JSON empty" bug.
- A struct is **comparable with `==`** only if all its fields are comparable. That is also why such a struct can be a map key.
- Anonymous structs (`struct{ A int }{1}`) are handy for one-off test tables and quick JSON payloads.
- Embedding and methods on structs are covered in [[03-pointers-interfaces-memory]].

## Named types and conversions
- Go has **no implicit conversions**, not even `int` to `int64` or `int` to `float64`. You write `float64(n)` explicitly.
- `type Celsius float64` creates a **new defined type**. It has the same underlying type as `float64` but is a different type, so you can attach methods to it and the compiler stops you from mixing it with plain floats by accident.
- `type MyInt = int` is an **alias**: it is exactly the same type under another name. Aliases are mostly used for refactoring.
- Integer overflow wraps silently (`int8(127) + 1` becomes `-128`). Division of two ints truncates (`7 / 2 == 3`). `int` is 64-bit on 64-bit platforms.

## Interview Q&A
**Array vs slice?** An array has a fixed size that is part of its type and is copied on assignment. A slice is a header (pointer, len, cap) over a backing array and is cheap to pass around.

**What happens when `append` exceeds capacity?** Go allocates a larger array, copies the old elements, and returns a header pointing to the new array. The old array is untouched, so older slices keep seeing the old data.

**Why can a slice change after you pass it to a function?** The header is copied, but both headers point to the same backing array. Element writes are shared. Length changes from `append` are not.

**nil slice vs empty slice?** Both have len 0 and both work with `append`. The nil one equals `nil`. Use `len(s) == 0` for emptiness checks. JSON treats them differently.

**Can you read from a nil map? Write to it?** Reading returns zero values. Writing panics.

**Why is map iteration random?** The Go team randomized it deliberately so programs don't accidentally depend on an order that isn't guaranteed.

**Is a map safe for concurrent use?** No. Concurrent writes crash the program. Use a mutex or `sync.Map`.

**Why does `len("héllo")` return 6?** `len` counts bytes and `é` takes two bytes in UTF-8. Use `utf8.RuneCountInString` for characters.

**Why is a field missing from my JSON output?** Most likely the field name starts with a lowercase letter, so it is unexported and `encoding/json` can't see it.

**How do you modify a struct stored in a map?** You can't assign to a field of `m[k]` directly. Store pointers in the map, or copy the value out, change it, and put it back.

**`int` vs `int64`?** They are different types. Go never converts between them implicitly, so you must convert explicitly.

## Related
[[02-functions-defer-errors]], [[03-pointers-interfaces-memory]] (slice/map header copies and escape to heap), [[06-concurrency-sync-context-race]] (`sync.Map`, `RWMutex`), [[10-testing-json-logging]] (nil vs empty in JSON)
