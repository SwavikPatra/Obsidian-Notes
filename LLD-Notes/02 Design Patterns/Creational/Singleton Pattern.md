# Singleton Design Pattern: Revision Notes

## 1. What is it?

Singleton guarantees a class has **only one instance** in the whole program, and provides a **global access point** to it.

**Typical uses:** config, logger, DB connection pool, cache.

**Core ingredients (any language):**

1. Block free creation (no one can freely make new instances)
2. Store the single instance somewhere
3. Provide one way to get it

---

## 2. Two helper concepts

### `__new__` (Python)

When you write `Config()`, Python does two steps:

1. `__new__` **creates** the empty object
2. `__init__` **initializes** it (sets attributes)

||`__new__`|`__init__`|
|---|---|---|
|Job|Creates the object|Initializes the object|
|First argument|`cls`|`self`|
|Returns|The new object|Nothing|
|Runs|First|Second|

Singleton uses `__new__` because it decides what `Config()` hands back, so it can return the same existing object every time.

### `sync.Once` (Go)

A type from the `sync` package that guarantees a function runs **exactly once**, even if many goroutines call it at the same time.

- First `once.Do(f)` runs `f`.
- Later calls do nothing.
- If many goroutines call `Do` simultaneously, one runs `f` and the others **wait** until it finishes. So when `Do` returns, setup is complete.

---

## 3. Python examples

### Way 1: `__new__` (classic interview version)

```python
class Config:
    _instance = None                        # holds the one instance

    def __new__(cls):
        if cls._instance is None:           # first call: create it
            cls._instance = super().__new__(cls)
            cls._instance.settings = {}     # init data once here
        return cls._instance                # later calls: same object

a = Config()
b = Config()
print(a is b)   # True
```

**Gotcha:** setup placed in `__init__` runs on **every** `Config()` call, even though the object is the same. Put one-time setup inside the `if` in `__new__`.

### Way 2: Module-level object (most Pythonic)

A module executes only once on import, so it is already a singleton.

```python
# config.py
class _Config:
    def __init__(self):
        self.settings = {}

config = _Config()    # created once, on first import
```

```python
# anywhere else
from config import config   # same object everywhere
```

### Thread-safe version (double-checked locking)

```python
import threading

class Config:
    _instance = None
    _lock = threading.Lock()

    def __new__(cls):
        if cls._instance is None:               # 1st check (fast, no lock)
            with cls._lock:
                if cls._instance is None:       # 2nd check (inside lock)
                    cls._instance = super().__new__(cls)
        return cls._instance
```

---

## 4. Go examples

Go has no classes or `__new__`, so use a package-level variable plus a getter function.

### Basic version (NOT thread-safe)

```go
package config

type Config struct {
    Settings map[string]string
}

var instance *Config   // lowercase = private to the package

func GetInstance() *Config {
    if instance == nil {
        instance = &Config{Settings: map[string]string{}}
    }
    return instance
}
```

### Thread-safe version with `sync.Once` (idiomatic)

```go
package config

import "sync"

type Config struct {
    Settings map[string]string
}

var (
    instance *Config
    once     sync.Once
)

func GetInstance() *Config {
    once.Do(func() {          // safe even with 1000 goroutines
        instance = &Config{Settings: map[string]string{}}
    })
    return instance
}
```

```go
a := config.GetInstance()
b := config.GetInstance()
fmt.Println(a == b)   // true (same pointer)
```

---

## 5. Python vs Go

||Python|Go|
|---|---|---|
|Store the instance|`_instance` class variable|package-level `instance` variable|
|Block outside creation|`__new__` override (or module object)|lowercase variable + `GetInstance()`|
|Thread safety|`threading.Lock` + double check|`sync.Once`|
|Simplest approach|Module-level object|`sync.Once`|

---

## 6. Things to remember

- Singleton = **one instance + global access point**.
- In Python, `__new__` creates, `__init__` initializes. Put one-time setup in `__new__` (inside the `if`).
- A **module-level object** is the simplest Pythonic singleton.
- Basic singleton is **not thread-safe**. Python: lock + double-check. Go: `sync.Once`.
- In Go, a lowercase variable is private to the package, so callers must use `GetInstance()`.
- `sync.Once` = run exactly once, and other callers **wait** until it completes.
- Prefer **dependency injection** (create one instance at startup, pass it in) when testability matters.
- Don't overuse it. Not everything "shared" needs to be a singleton.

---

## 7. Advantages

- **Single shared instance:** saves memory and avoids duplicate expensive setup (e.g., many DB connections).
- **Consistent state:** everyone reads and writes the same config or cache.
- **Global access:** easy to reach from anywhere without passing it around.
- **Lazy creation:** can be created only when first needed.
- **Controlled access:** one place manages how the instance is created and used.

## 8. Disadvantages

- **Hard to test:** global state leaks between tests, and mocking is awkward.
- **Hidden dependencies:** any code can reach it, so it's unclear what depends on what.
- **Global state problems:** harder to reason about and debug.
- **Thread-safety bugs** if implemented carelessly.
- **Violates Single Responsibility:** the class manages its own lifecycle plus its real job.
- **Tight coupling:** code depends on the concrete singleton rather than an interface.

---

## 9. Interview questions (1 YOE level)

**1. What is the Singleton pattern?** A pattern that ensures only one instance of a class exists and provides a global access point to it.

**2. Where would you use it?** Logger, configuration manager, DB connection pool, cache.

**3. How do you implement it in Python?** Override `__new__` to store and return a single `_instance`, or simply use a module-level object, since modules are imported once.

**4. What is the difference between `__new__` and `__init__`?** `__new__` creates the object (takes `cls`, returns the object). `__init__` initializes it (takes `self`, returns nothing). `__new__` runs first.

**5. Why might `__init__` cause a bug in a Singleton?** `__init__` runs on every `Config()` call even if `__new__` returns the same object, so state can get reset. Do one-time setup inside `__new__`.

**6. Is the basic Singleton thread-safe? How do you fix it?** No. Two threads can both see the instance as `None` and create two. In Python use a `threading.Lock` with double-checked locking. In Go use `sync.Once`.

**7. What is `sync.Once` in Go?** A type that guarantees a function runs exactly once, even with concurrent goroutines. Other callers wait until the first one finishes.

**8. What is double-checked locking?** Check if the instance exists (without lock), then take the lock and check again before creating. It avoids locking on every call while staying safe.

**9. What are the disadvantages of Singleton?** Hard to test, hidden dependencies, global state, and tight coupling.

**10. How would you get "one instance" without the downsides?** Create the object once at startup and pass it in using dependency injection. You get a single instance without global access.

**Bonus follow-ups:**

- Why is a module a singleton in Python?
- How do you reset a Singleton between tests?
- Why is `instance` lowercase in the Go example?
- Singleton vs a class with only static methods: what's the difference?