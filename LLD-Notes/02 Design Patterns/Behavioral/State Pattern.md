---
tags: [design-pattern, behavioral, state, python, interview]
---
# State Design Pattern: Revision Notes

## 1. What is it?

State is a **behavioral pattern** that lets an object change its behavior when its internal state changes. Each state gets its **own class**, the object **delegates** every action to its current state, and the state decides **what is allowed** and **what state comes next**.

**Interview pitch:** "State replaces `if/elif` chains on a status field by giving each state its own class. The object (the context) just delegates to its current state object, so adding a new state means adding a class instead of editing every method."

**The problem it solves:** a `status` field checked inside every method.

```python
# Without State: this chain is repeated in pay(), ship(), cancel()...
if self.status == "created": ...
elif self.status == "paid": ...
# New state = edit every method (violates Open/Closed)
```

**Typical uses:** order lifecycle (created → paid → shipped → delivered), vending machine, ATM, traffic signal, ticket workflow (open → in progress → closed), media player, connection status.

**Core ingredients (any language):**

1. **State interface/base:** declares every action (`pay`, `ship`, ...)
2. **Concrete states:** each implements the actions allowed in that state and rejects the rest
3. **Context:** holds the current state and delegates actions to it
4. **Transitions:** the state (or context) switches the current state when an action succeeds

---

## 2. Structure and flow

```text
              ┌──────────┐  delegates   ┌───────────────────┐
              │  Order   │─────────────▶│   State (iface)   │
              │(context) │              │ + pay() + ship()  │
              │ .state   │              └─────────▲─────────┘
              └──────────┘                        │ implements
                          ┌───────────────────────┼──────────────────┐
                    ┌─────┴─────┐          ┌──────┴─────┐      ┌─────┴──────┐
                    │  Created  │          │    Paid    │      │  Shipped   │
                    └───────────┘          └────────────┘      └────────────┘

 State diagram (what each state allows):

   [Created] ──pay()──▶ [Paid] ──ship()──▶ [Shipped]
       │                   │
       └─────cancel()──────┴──────────────▶ [Cancelled]
```

`order.pay()` does not check any status. It calls `self.state.pay(self)`, and the **current state** decides: allow and move on, or reject.

---

## 3. Python examples

### State classes (full pattern)

```python
class InvalidTransition(Exception):          # custom exception, not a bare Exception
    pass

class State:                                 # base: everything rejected by default
    def pay(self, order):
        raise InvalidTransition(f"pay not allowed in {type(self).__name__}")
    def ship(self, order):
        raise InvalidTransition(f"ship not allowed in {type(self).__name__}")

class Created(State):
    def pay(self, order):
        order.state = Paid()                 # created -> paid

class Paid(State):
    def ship(self, order):
        order.state = Shipped()              # paid -> shipped

class Shipped(State):
    pass                                     # terminal: nothing allowed

class Order:                                 # context
    def __init__(self):
        self.state = Created()               # initial state

    def pay(self):
        self.state.pay(self)                 # delegate, no if/elif
    def ship(self):
        self.state.ship(self)

o = Order()
o.pay()      # Created -> Paid
o.ship()     # Paid -> Shipped
o.pay()      # raises InvalidTransition (pay not allowed in Shipped)
```

**Design notes:**

- The base class rejects everything, so each state only overrides what it **allows**.
- The state sets `order.state`, so **transition rules live inside the states**.
- States here hold no data, so you could reuse single instances instead of creating `Paid()` every time.

### Lightweight alternative: Enum + transition table

```python
from enum import Enum

class Status(Enum):
    CREATED = "created"
    PAID = "paid"
    SHIPPED = "shipped"

TRANSITIONS = {
    (Status.CREATED, "pay"): Status.PAID,
    (Status.PAID, "ship"): Status.SHIPPED,
}

def handle(status, event):
    if (status, event) not in TRANSITIONS:
        raise ValueError(f"{event} not allowed in {status.value}")
    return TRANSITIONS[(status, event)]       # returns the new status
```

All rules are visible in one table. Good when states differ only in "which move is allowed", not in logic.

---

## 4. Go examples

Go has no inheritance, so the "base class that rejects everything" is done with **struct embedding**: a small base struct provides default (rejecting) methods, and concrete states embed it and override only what they allow.

```go
package main

import (
	"errors"
	"fmt"
)

var ErrNotAllowed = errors.New("action not allowed in current state")

// 1. State interface
type State interface {
	Pay(o *Order) error
	Ship(o *Order) error
}

// Default behavior: reject everything (embedded by concrete states)
type baseState struct{}

func (baseState) Pay(*Order) error  { return ErrNotAllowed }
func (baseState) Ship(*Order) error { return ErrNotAllowed }

// 2. Concrete states
type Created struct{ baseState }

func (Created) Pay(o *Order) error {
	o.state = Paid{} // created -> paid
	return nil
}

type Paid struct{ baseState }

func (Paid) Ship(o *Order) error {
	o.state = Shipped{} // paid -> shipped
	return nil
}

type Shipped struct{ baseState } // terminal: nothing allowed

// 3. Context
type Order struct {
	state State
}

func NewOrder() *Order { return &Order{state: Created{}} }

func (o *Order) Pay() error  { return o.state.Pay(o) }  // delegate
func (o *Order) Ship() error { return o.state.Ship(o) } // delegate

// 4. Usage
func main() {
	o := NewOrder()
	fmt.Println(o.Pay())  // <nil>  (Created -> Paid)
	fmt.Println(o.Ship()) // <nil>  (Paid -> Shipped)
	fmt.Println(o.Pay())  // action not allowed in current state
	fmt.Printf("%T\n", o.state) // main.Shipped
}
```

**Go notes:**

- Invalid actions return an **`error`** (Go style) instead of raising an exception.
- Check with `errors.Is(err, ErrNotAllowed)` in callers.
- If the context is used from multiple goroutines, the `state` field needs a `sync.Mutex`, because a transition changes shared data.

### Go lightweight version: table of transitions

```go
type Status string

const (
	StatusCreated Status = "created"
	StatusPaid    Status = "paid"
	StatusShipped Status = "shipped"
)

type key struct {
	from  Status
	event string
}

var transitions = map[key]Status{
	{StatusCreated, "pay"}:  StatusPaid,
	{StatusPaid, "ship"}:    StatusShipped,
}
```

---

## 5. When to use which

|Situation|Use|
|---|---|
|Few states, only "which move is allowed"|Enum + transition table|
|Each state has **different behavior/logic**|State pattern (classes)|
|Many states and events, config-driven rules|Table or a state-machine library|

---

## 6. Python vs Go

||Python|Go|
|---|---|---|
|State type|Base class (or duck typing)|`interface`|
|Default "reject" behavior|Base class methods raise|Embedded `baseState` struct returns error|
|Invalid action|`raise InvalidTransition`|`return ErrNotAllowed`|
|Transition|`order.state = Paid()`|`o.state = Paid{}`|
|Table version|`dict` keyed by `(status, event)`|`map` keyed by a struct|
|Thread safety|`threading.Lock` around transitions|`sync.Mutex` around transitions|

---

## 7. Things to remember

- State = **one class per state, context delegates to the current state**.
- The context has **no `if/elif` on status**. The state objects hold the rules.
- **Transitions are usually triggered by the states themselves** (`order.state = Paid()`), though a context or table can do it too.
- **Terminal states** (Shipped, Cancelled) simply allow nothing.
- Make invalid actions **fail clearly**: a custom exception in Python, an `error` in Go. Don't silently ignore them.
- **Open/Closed:** a new state is a new class (plus the transitions that lead to it).
- **Tell, Don't Ask:** call `order.pay()` and let the state enforce the rules, instead of asking `order.status` and deciding outside.
- **Strategy vs State:**
    - Strategy: the **caller** picks the behavior from outside, strategies are independent and don't know each other.
    - State: the **object changes its own behavior** as events happen, and states usually know about each other (they trigger transitions).
- If states hold no data, they can be **shared single instances** instead of being created on every transition.
- Persist the state as a **string/enum in the DB** and rebuild the state object when loading.
- Don't use State for a status that never affects behavior. A plain field is fine.
- Classic LLD problems: **vending machine, ATM, traffic light, order lifecycle, elevator**.

---

## 8. Advantages

- **Removes big `if/elif` chains** on status from every method.
- **Open/Closed:** adding a state doesn't mean editing existing states or the context.
- **Single Responsibility:** each state's behavior lives in one class.
- **Makes the rules explicit:** the allowed moves of each state are in one place.
- **Prevents invalid transitions** by design (default rejection).
- **Easy to test:** test each state in isolation.

## 9. Disadvantages

- **Many small classes** for a simple lifecycle.
- **Transition logic is spread** across states, so the full flow is harder to see than in a single table.
- **States know about each other** (tight coupling between states, e.g. `Created` creates `Paid`).
- **Over-engineering** when there are only 2 or 3 states with no real behavior differences.
- Adding a new **action** (not state) means touching every state class.
- Needs care for **concurrency**: transitions mutate shared data.

---

## 10. Interview questions (1 YOE level)

**1. What is the State pattern?** A behavioral pattern where an object's behavior changes with its internal state. Each state is its own class, and the object delegates actions to its current state, which decides what is allowed and what state comes next.

**2. What problem does it solve?** It removes repeated `if/elif` chains on a status field across many methods, so adding a state doesn't mean editing everywhere.

**3. Give a real-world example.** Order lifecycle (created → paid → shipped), a vending machine (idle → has money → dispensing), an ATM, a traffic light, or a ticket workflow.

**4. What are the main components?** The state interface/base, concrete states, the context that holds the current state and delegates to it, and the transitions between states.

**5. How is State different from Strategy?** In Strategy the **client chooses** the behavior and strategies are independent. In State the **object changes its own behavior** as events happen, and states usually trigger transitions to other states.

**6. How do you handle an action that isn't allowed in a state?** The base state rejects every action by default (raise a custom exception in Python, return an error in Go). Concrete states override only the actions they allow.

**7. Where should transition logic live?** Usually inside the states (each state sets the next one). Alternatives are the context or a transition table. States are better when behavior differs per state, a table is better when only the allowed moves differ.

**8. When would you use an Enum + transition table instead of State classes?** When there are few states and they differ only in which moves are allowed, not in actual logic. The table keeps all rules visible in one place.

**9. How would you implement State in Go?** Define a `State` interface, write one struct per state, embed a base struct that returns `ErrNotAllowed` by default, and let the context struct hold the current `State` and delegate to it.

**10. How do you store the current state in a database?** Store it as an enum/string column and map it back to the state object when loading. The state object itself isn't persisted.

**Bonus follow-ups:**

- Design a vending machine using State. What are the states and transitions?
- Why might you make state objects shared single instances?
- What's the downside when you add a new action to a State design?
- How would you make transitions thread-safe?
- What does "Tell, Don't Ask" mean here?