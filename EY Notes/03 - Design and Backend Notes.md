---
tags: [design, backend, interview]
created: 2026-12-24
---

# Design and Backend Notes

## 1. SOLID

Five habits that keep code easy to change.

| Letter | Principle | Meaning | Smell when broken |
| --- | --- | --- | --- |
| **S** | Single Responsibility | One reason to change | A `TripService` that also sends emails and takes payments |
| **O** | Open/Closed | Add behaviour without editing tested code | An `if/elif` chain that grows with every payment type |
| **L** | Liskov Substitution | A subtype must work wherever the parent does | A child class raising `NotImplementedError` |
| **I** | Interface Segregation | Small, focused interfaces | Forced to implement methods you never use |
| **D** | Dependency Inversion | Depend on abstractions, not concrete classes | Business logic creating its own DB client |

**O and D** in one example:

```python
from typing import Protocol

class Notifier(Protocol):          # the abstraction
    def send(self, msg: str) -> None: ...

class BookingService:
    def __init__(self, notifier: Notifier):  # injected, so easy to mock
        self.notifier = notifier

    def book(self):
        self.notifier.send("Trip booked")    # SMS can be added without edits here
```

> [!warning] Caveat
> SOLID is a guide, not a law. An interface with one implementation and no testing need may be over-engineering.

## 2. Design patterns

Named, reusable solutions to common design problems.

- **Creational:** how objects are made (Singleton, Factory, Builder)
- **Structural:** how objects fit together (Adapter, Decorator)
- **Behavioural:** how objects talk (Strategy, Observer)

| Pattern | Idea | Use it for | Advantage | Disadvantage |
| --- | --- | --- | --- | --- |
| **Singleton** | One shared instance | Config, DB pool | No duplicate resources | Hidden global state, harder tests |
| **Factory** | One place decides what to create | Picking a payment provider | Callers don't know concrete types | Extra layer |
| **Builder** | Build step by step | Objects with many optional fields | Readable construction | More boilerplate |
| **Adapter** | Convert one interface to another | Wrapping a third-party SDK | Vendor is easy to swap | More indirection |
| **Decorator** | Wrap to add behaviour | Logging, auth, retry middleware | Original code untouched | Deep wrapping is hard to debug |
| **Strategy** | Swappable algorithms | Split: equal, percentage, exact | Removes `if/else` chains | More types, caller must choose |
| **Observer** | Subscribers react to an event | "Payment done" sends email and updates ledger | Loose coupling | Flow is harder to trace |

Strategy, the one to know well:

```python
def equal_split(total, people):      # amounts in paise, never floats
    share, extra = divmod(total, len(people))
    # hand the leftover paise to the first few people
    return {p: share + (i < extra) for i, p in enumerate(people)}

def settle(total, people, strategy): # strategy is passed in
    return strategy(total, people)
```

Factory picks **which object** you get. Strategy decides **how a task is done**.

## 3. Idempotency

Doing an operation many times has the **same effect as doing it once**. Like a lift button: pressing it five times still calls one lift.

**Why it matters:** clients retry after timeouts, users double-click, and webhooks and queues can deliver the same message twice. Without it, someone pays twice.

| HTTP method | Idempotent? |
| --- | --- |
| GET, PUT, DELETE | Yes, by definition (your code must honour it) |
| POST, PATCH | Not guaranteed |

**Idempotency key flow**

1. Client creates a unique key for one payment attempt and reuses it on retries.
2. Server saves the key under a **unique constraint**.
3. New key: process the payment and store the response.
4. Seen key: return the stored response without charging again.

```sql
CREATE TABLE idempotency_keys (
    user_id    BIGINT,
    key        TEXT,
    body_hash  TEXT,
    response   JSONB,               -- NULL while still processing
    PRIMARY KEY (user_id, key)      -- blocks duplicates
);
```

> [!warning] Caveats
> - "Check, then insert" has a race. Insert first and let the constraint reject the duplicate.
> - Same key with a different body should be an error.
> - A duplicate may arrive while the first is still running: return `409 Conflict`.
> - A database transaction cannot undo a call to a payment gateway. Pass the gateway an idempotency key too, if it supports one.
> - Expire old keys after a set period.
