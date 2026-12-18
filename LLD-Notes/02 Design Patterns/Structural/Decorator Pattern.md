---
tags: [design-pattern, structural, decorator, go, interview]
---
# Decorator Design Pattern: Revision Notes

## 1. What is it?

Decorator is a **structural pattern** that adds new behavior to an object by **wrapping** it inside another object that implements the **same interface**. The wrapper does its extra work, delegates to the wrapped object, and may do more work afterwards.

**Interview pitch:** "Decorator dynamically attaches behaviors like logging, caching, or rate-limiting to an object by wrapping it in another type that implements the same interface. It's a flexible alternative to subclassing and doesn't change the original business logic."

**The problem it solves:** if you add every feature through inheritance, you get a class explosion (`CachedLoggedRepo`, `LoggedRepo`, `CachedRepo`, ...). With decorators you stack only what you need.

**Typical uses:** logging, caching, retry, auth checks, rate limiting, metrics, compression/encryption of streams, toppings on a pizza or coffee.

**Core ingredients (any language):**

1. A common interface
2. A core component (does the real work)
3. Decorators that implement the same interface **and hold a reference to another instance of it**
4. Wiring: wrap them in the order you want

**Key mechanism:** wrapping + delegation.

---

## 2. The onion model

```text
Request
   │
   ▼
┌─────────────────────────────────────────┐
│ Logging Decorator  (start timer)        │
│   ┌───────────────────────────────────┐ │
│   │ Caching Decorator (check cache)   │ │
│   │   ┌───────────────────────────┐   │ │
│   │   │ PostgresRepo (core, DB)   │   │ │
│   │   └───────────────────────────┘   │ │
│   └───────────────────────────────────┘ │
│ (stop timer, log duration)              │
└─────────────────────────────────────────┘
```

The call travels **inward**, the result travels back **outward**. Each layer can act before the call, after it, or skip delegating entirely (a cache hit returns early).

**Order matters:** `Logging(Caching(DB))` logs every call including cache hits. `Caching(Logging(DB))` logs only cache misses.

---

## 3. Python examples

### Object-wrapping version (the real pattern)

```python
from abc import ABC, abstractmethod
import time

class UserRepository(ABC):                 # 1. common interface
    @abstractmethod
    def get_user(self, user_id): ...

class PostgresRepo(UserRepository):        # 2. core component
    def get_user(self, user_id):
        time.sleep(0.1)                    # simulate DB latency
        return f"User_Data_{user_id}"

class CachingDecorator(UserRepository):    # 3. decorator: same interface
    def __init__(self, wrapped: UserRepository):
        self._wrapped = wrapped            # holds the next layer
        self._cache = {}

    def get_user(self, user_id):
        if user_id in self._cache:         # hit: skip delegation
            return self._cache[user_id]
        data = self._wrapped.get_user(user_id)   # delegate down
        self._cache[user_id] = data
        return data

class LoggingDecorator(UserRepository):
    def __init__(self, wrapped: UserRepository):
        self._wrapped = wrapped

    def get_user(self, user_id):
        start = time.perf_counter()
        data = self._wrapped.get_user(user_id)   # delegate down
        print(f"[LOG] took {time.perf_counter() - start:.3f}s")
        return data

# 4. Wiring: Logging -> Caching -> Postgres
repo = LoggingDecorator(CachingDecorator(PostgresRepo()))
repo.get_user("101")   # slow (miss)
repo.get_user("101")   # fast (hit)
```

### Python's `@decorator` syntax (related, but not the same thing)

```python
import functools, time

def timed(func):                            # wraps a FUNCTION
    @functools.wraps(func)                  # keeps the original name/docstring
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)      # delegate
        print(f"{func.__name__} took {time.perf_counter() - start:.3f}s")
        return result
    return wrapper

@timed
def get_user(user_id): ...
```

Same idea (wrap and delegate), but it wraps **functions** at definition time. The GoF Decorator pattern wraps **objects** that share an interface, and can be stacked at runtime.

---

## 4. Go examples

Go has no inheritance, so Decorator fits naturally: a struct holds the interface it wraps and implements the same interface.

```go
package main

import (
	"fmt"
	"time"
)

// 1. Core interface (wrappers and concrete types all implement this)
type UserRepository interface {
	GetUser(id string) string
}

// 2. Core component
type PostgresRepo struct{}

func (p *PostgresRepo) GetUser(id string) string {
	time.Sleep(100 * time.Millisecond) // simulate DB latency
	return "User_Data_" + id
}

// 3. Decorator 1: caching
type CachingDecorator struct {
	wrapped UserRepository // reference to the next layer
	cache   map[string]string
}

func NewCachingDecorator(repo UserRepository) *CachingDecorator {
	return &CachingDecorator{wrapped: repo, cache: make(map[string]string)}
}

func (c *CachingDecorator) GetUser(id string) string {
	if val, ok := c.cache[id]; ok {
		fmt.Println("[CACHE] Hit")
		return val // early return, no delegation
	}
	data := c.wrapped.GetUser(id) // delegate down
	c.cache[id] = data
	fmt.Println("[CACHE] Miss: fetched and cached")
	return data
}

// 4. Decorator 2: logging
type LoggingDecorator struct {
	wrapped UserRepository
}

func NewLoggingDecorator(repo UserRepository) *LoggingDecorator {
	return &LoggingDecorator{wrapped: repo}
}

func (l *LoggingDecorator) GetUser(id string) string {
	start := time.Now()
	data := l.wrapped.GetUser(id) // delegate down
	fmt.Printf("[LOG] took %v\n", time.Since(start))
	return data
}

// 5. Wiring
func main() {
	db := &PostgresRepo{}
	cachedDB := NewCachingDecorator(db)
	appRepo := NewLoggingDecorator(cachedDB) // Logging -> Caching -> Postgres

	appRepo.GetUser("101") // miss
	appRepo.GetUser("101") // hit
}
```

**Improvement to mention in an interview:** the `map` in `CachingDecorator` is **not safe for concurrent use**. If multiple goroutines call `GetUser`, add a `sync.RWMutex` (or use `sync.Map`), otherwise you risk a data race or a fatal "concurrent map writes" panic.

```go
type CachingDecorator struct {
	wrapped UserRepository
	mu      sync.RWMutex          // guards cache
	cache   map[string]string
}
```

---

## 5. Real-world parallel: HTTP middleware (Gin, etc.)

Middleware follows the same wrap-and-delegate idea:

- The handler (`GetUser`) is the core.
- Middlewares (Logger, Recovery) wrap it.
- `c.Next()` is the delegation step that runs the inner layers.

```text
Request → Logger (start timer) → Recovery (defer recover) → Handler
Response ← Logger (log duration) ← Recovery (catch panics) ← Handler
```

**Accuracy note:** strictly, middleware chains are often described as **Chain of Responsibility**, because a layer may stop the chain (e.g., auth rejecting a request). They look and feel like Decorator, so "middleware is Decorator-like" is a safe thing to say, but don't claim they are identical.

---

## 6. Python vs Go

|                             | Python                                         | Go                                        |
| --------------------------- | ---------------------------------------------- | ----------------------------------------- |
| **Common type**             | ABC (or duck typing)                           | `interface` (satisfied implicitly)        |
| **Wrapper holds**           | Reference to another instance of the interface | A field of the interface type             |
| **Function-level shortcut** | `@decorator` syntax                            | Higher-order functions / middleware funcs |
| **Stacking**                | `A(B(C()))`                                    | `NewA(NewB(c))`                           |
| **Thread safety of state**  | Use `threading.Lock`                           | Use `sync.RWMutex`                        |

---

## 7. Things to remember

- Decorator = **same interface + holds a wrapped instance + delegates**.
- Behavior can be added **before and/or after** delegating, or **instead of** it (cache hit).
- **Order of wrapping matters** (`Logging(Caching(DB))` vs `Caching(Logging(DB))`).
- Callers only see the **interface**, so they don't know (or care) how many layers exist.
- Supports **Open/Closed**: add a new decorator without editing existing code.
- Supports **Single Responsibility**: core logic stays clean, each concern lives in its own wrapper.
- **Decorator vs Strategy:** Strategy _replaces_ an algorithm (LRU vs LFU). Decorator _enhances_ an existing object by wrapping it (logging around Postgres).
- **Decorator vs Inheritance:** inheritance is fixed at compile time; decorators are composed at runtime.
- **Decorator vs Adapter:** Adapter _changes_ the interface; Decorator _keeps_ the same interface and adds behavior.
- Python's `@decorator` is related but not identical: it wraps functions. Use `functools.wraps`.
- Keep decorators thread-safe if they hold state (caches, counters).
- Classic examples: Java I/O streams (`BufferedReader(FileReader(...))`), coffee/pizza toppings, middleware.

---

## 8. Advantages

- **Adds behavior without modifying** existing code (Open/Closed).
- **Avoids class explosion** from subclass combinations.
- **Runtime flexibility:** choose and stack behaviors by configuration.
- **Single responsibility:** each decorator does one thing.
- **Reusable:** the same logging or caching decorator can wrap any implementation of the interface.
- **Easy to test:** test the core and each decorator separately.

## 9. Disadvantages

- **Many small objects/types**, which can make code harder to follow.
- **Order-dependent bugs:** a wrong wrapping order gives surprising behavior.
- **Harder debugging:** stack traces pass through several layers.
- **Wide interfaces are painful:** every decorator must implement all methods of the interface (even if it only adds behavior to one), usually by writing delegation boilerplate.
- **Identity issues:** a decorated object is not the same object as the core, so type checks and equality comparisons can behave unexpectedly.
- **Over-engineering risk** for a one-off need that a simple function could handle.

---

## 10. Interview questions (1 YOE level)

**1. What is the Decorator pattern?** A structural pattern that adds behavior to an object by wrapping it in another object implementing the same interface. The wrapper delegates to the inner object and adds work before or after.

**2. What problem does it solve?** It avoids subclass explosion and lets you add features (logging, caching, retries) without modifying existing code.

**3. Give a real-world example.** Wrapping a database repository with caching and logging layers. Other examples: Java I/O streams, coffee toppings, HTTP middleware.

**4. How is Decorator different from simple inheritance?** Inheritance adds behavior at compile time and one fixed combination per subclass. Decorator composes behavior at runtime and can stack any combination.

**5. How is Decorator different from Strategy?** Strategy _replaces_ the algorithm (LRU vs LFU). Decorator _wraps_ an existing object to enhance it, while the core behavior still runs.

**6. How is Decorator different from Adapter?** Adapter converts one interface into another. Decorator keeps the same interface and adds behavior.

**7. Does the order of decorators matter?** Yes. `Logging(Caching(DB))` logs every call including cache hits, while `Caching(Logging(DB))` logs only cache misses.

**8. How do you implement Decorator in Go?** Define an interface, write the core struct, then write decorator structs that hold the interface as a field, implement the same methods, and delegate to the wrapped value.

**9. Is Python's `@decorator` the same as the Decorator pattern?** Not exactly. Both wrap and delegate, but `@decorator` wraps functions at definition time, while the pattern wraps objects sharing an interface and can be composed at runtime. Use `functools.wraps` to preserve the wrapped function's metadata.

**10. What issue could a caching decorator have in a concurrent program?** The cache map is shared state. Without a lock, concurrent reads/writes cause data races (in Go, even a fatal "concurrent map writes" panic). Protect it with `sync.RWMutex` in Go or `threading.Lock` in Python.

**Bonus follow-ups:**

- Why must the decorator implement the same interface as the core?
- Is HTTP middleware a Decorator or Chain of Responsibility? (Decorator-like; strictly closer to Chain of Responsibility when a layer can stop the chain.)
- How would you add a retry decorator to the repository?
- What are the downsides of stacking many decorators?