---
tags: [design-pattern, creational, factory, go, interview]
---
# Factory Design Pattern: Revision Notes

## 1. What is it?

Factory is a **creational pattern** that moves object creation into one place, so the caller asks for "a thing of this kind" without knowing which concrete class is built or how.

**The problem it solves:** without it, `if/elif` chains that pick a class get copy-pasted everywhere, and every new type means editing many files.

```python
# Without factory: caller knows every concrete class
if kind == "email":
    n = EmailNotifier()
elif kind == "sms":
    n = SmsNotifier()
# ...repeated in many places
```

**Typical uses:** notification types (email/SMS/push), payment methods, vehicles in a parking lot, DB drivers, file parsers (JSON/CSV/XML).

**Core ingredients (any language):**

1. A common interface or base type (all products behave the same way)
2. Concrete implementations of it
3. A factory that decides which one to create and returns it as the common type

---

## 2. Three flavours (know the names)

|Flavour|Idea|Interview priority|
|---|---|---|
|**Simple Factory**|One function or class with a switch that returns the right object. Not an official GoF pattern, but what most people mean by "factory".|Must know|
|**Factory Method**|A base class defines a `create()` method, and subclasses decide what to create.|Should know|
|**Abstract Factory**|A factory that creates a whole _family_ of related objects (e.g., a Windows UI kit vs a Mac UI kit: button + checkbox + menu).|Just know the idea|

---

## 3. Python examples

### Simple Factory (most common)

```python
from abc import ABC, abstractmethod

class Notifier(ABC):                      # common interface
    @abstractmethod
    def send(self, msg): ...

class EmailNotifier(Notifier):
    def send(self, msg): print(f"Email: {msg}")

class SmsNotifier(Notifier):
    def send(self, msg): print(f"SMS: {msg}")

def get_notifier(kind: str) -> Notifier:
    if kind == "email":
        return EmailNotifier()
    if kind == "sms":
        return SmsNotifier()
    raise ValueError(f"Unknown notifier: {kind}")   # fail loudly on bad input

n = get_notifier("sms")      # caller never mentions SmsNotifier
n.send("hello")
```

### Dictionary / registry version (cleaner, easier to extend)

```python
_REGISTRY = {"email": EmailNotifier, "sms": SmsNotifier}

def get_notifier(kind):
    try:
        return _REGISTRY[kind]()          # look up the class, then instantiate
    except KeyError:
        raise ValueError(f"Unknown notifier: {kind}") from None

# Adding push notifications = one new class + one new dict entry
```

### Factory Method

```python
class Report(ABC):
    def run(self):
        parser = self.create_parser()     # subclass decides which parser
        return parser.parse(self.data)

class CsvReport(Report):
    def create_parser(self): return CsvParser()

class JsonReport(Report):
    def create_parser(self): return JsonParser()
```

---

## 4. Go examples

Go has no classes or inheritance. The "common interface" is a real `interface`, and the factory is just a **function that returns that interface**. Constructors in Go are conventionally named `NewXxx`.

### Simple Factory

```go
package notify

import "fmt"

// Common interface: anything with Send() is a Notifier
type Notifier interface {
    Send(msg string)
}

type EmailNotifier struct{}
func (EmailNotifier) Send(msg string) { fmt.Println("Email:", msg) }

type SmsNotifier struct{}
func (SmsNotifier) Send(msg string) { fmt.Println("SMS:", msg) }

// Factory: returns the interface, hides the concrete type
func NewNotifier(kind string) (Notifier, error) {
    switch kind {
    case "email":
        return EmailNotifier{}, nil
    case "sms":
        return SmsNotifier{}, nil
    default:
        return nil, fmt.Errorf("unknown notifier: %s", kind)  // Go style: return an error
    }
}
```

```go
n, err := notify.NewNotifier("sms")
if err != nil {
    log.Fatal(err)
}
n.Send("hello")
```

### Map version (like the Python registry)

```go
var registry = map[string]func() Notifier{
    "email": func() Notifier { return EmailNotifier{} },
    "sms":   func() Notifier { return SmsNotifier{} },
}

func NewNotifier(kind string) (Notifier, error) {
    build, ok := registry[kind]          // ok is false if the key is missing
    if !ok {
        return nil, fmt.Errorf("unknown notifier: %s", kind)
    }
    return build(), nil
}
```

---

## 5. Python vs Go

||Python|Go|
|---|---|---|
|Common type|Abstract base class (`ABC`) or just duck typing|`interface` (satisfied implicitly)|
|Factory|Function (or classmethod) returning an object|`NewXxx` function returning an interface|
|Bad input|`raise ValueError`|`return nil, error`|
|Registry|`dict` of classes|`map` of constructor funcs|
|Factory Method via|Subclass overriding a method|Rarely used (no inheritance); use funcs or interfaces|

---

## 6. Things to remember

- Factory = **creation logic in one place**, caller depends on an interface, not concrete classes.
- The return type should be the **common interface**, not the concrete class. That's the whole point.
- **Simple Factory** (a function with a switch or dict) is what you'll usually code in interviews.
- **Fail loudly** on unknown input (`ValueError` in Python, `error` in Go). Never silently return `None`/`nil`.
- A dict/map registry avoids a growing `if/elif` chain.
- Adding a new type should mean **adding a class + registering it**, not editing every caller (Open/Closed Principle).
- Don't use a factory for objects that are trivial to create. That's over-engineering.
- Factory decides _which object to create_. **Strategy** decides _which behavior to run_. They often work together.
- Factory vs Builder: Factory picks _which type_, Builder constructs _one complex object step by step_.
- Go idiom: `NewXxx` naming, return interfaces from factories, return `(value, error)`.

---

## 7. Advantages

- **Decouples** caller code from concrete classes.
- **Single place** to change creation logic (config, validation, defaults).
- **Easy to extend:** add new types without touching callers (Open/Closed).
- **Cleaner callers:** no repeated `if/elif` chains.
- **Easier testing:** swap in a fake implementation through the same interface.
- Can hide complicated setup (credentials, connections, defaults).

## 8. Disadvantages

- **More code and more classes** for what might be a simple `if`.
- **Over-engineering risk** when there are only one or two types that never change.
- The factory itself can become a **big switch** that must be edited for every new type (unless you use a registry).
- Indirection makes it slightly harder to trace which concrete class is used.
- Factory Method can lead to **many subclasses**, one per product.

---

## 9. Interview questions (1 YOE level)

**1. What is the Factory pattern?** A creational pattern where object creation is handled by a factory instead of the caller using `new`/the constructor directly. The caller gets an object through a common interface without knowing the concrete class.

**2. What problem does it solve?** It removes scattered `if/elif` chains that pick which class to create, and decouples callers from concrete classes, so adding a new type doesn't mean editing many places.

**3. Give a real-world example.** A notification system where `get_notifier("sms")` returns an `SmsNotifier`. Other examples: payment methods, vehicle types in a parking lot, file parsers.

**4. What is the difference between Simple Factory, Factory Method, and Abstract Factory?**

- Simple Factory: one function/class with a switch that returns the right object.
- Factory Method: a base class defines a `create()` method, and subclasses decide what to create.
- Abstract Factory: creates a family of related objects (e.g., UI kit for Windows vs Mac).

**5. How is Factory different from Strategy?** Factory is about **creating** the right object. Strategy is about **swapping behavior** at runtime. A common combo: a factory returns the right strategy object.

**6. How is Factory different from Builder?** Factory chooses _which type_ to create and usually returns it in one call. Builder constructs _one complex object_ step by step (many optional fields).

**7. How would you add a new type, like `PushNotifier`?** Write the new class implementing the common interface, then register it in the factory (a new dict/map entry or switch case). No caller code changes.

**8. How do you implement a Factory in Go, given there are no classes?** Define an `interface`, write concrete structs implementing it, and write a `NewXxx(kind)` function that returns the interface plus an `error` for unknown kinds.

**9. What should a factory do when given an unknown type?** Fail clearly: raise `ValueError` in Python or return an `error` in Go. Returning `None`/`nil` silently leads to confusing crashes later.

**10. When would you NOT use a Factory?** When there's only one concrete type or creation is trivial. A factory would add indirection with no benefit.

**Bonus follow-ups:**

- Why should the factory return the interface type and not the concrete type?
- How does a registry (dict/map) improve a simple factory?
- Which SOLID principle does Factory support? (Open/Closed, plus Dependency Inversion)
- How would you unit test code that uses a factory?