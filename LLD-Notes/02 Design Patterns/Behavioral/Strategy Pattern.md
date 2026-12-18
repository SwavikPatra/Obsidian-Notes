---
tags: [design-pattern, behavioral, strategy, go, interview]
---
# Strategy Design Pattern: Revision Notes

## 1. What is it?

Strategy is a **behavioral pattern** that defines a family of interchangeable algorithms, puts each one behind a **common interface**, and lets the caller **pick or swap one at runtime** without changing the code that uses it.

**Interview pitch:** "Strategy pulls an algorithm out of a class into its own object behind an interface. The class (the context) just holds a strategy and calls it, so I can swap behavior, like payment method or discount rule, without `if/elif` chains or editing existing code."

**The problem it solves:** a growing `if type == "x" ... elif type == "y" ...` chain inside one class. Every new variant means editing that class (violates Open/Closed), and the class becomes hard to test.

```python
# Without strategy: this keeps growing
def pay(self, method, amount):
    if method == "card":
        ...
    elif method == "upi":
        ...
    elif method == "wallet":
        ...
```

**Typical uses:** payment methods, discount/pricing rules, sorting or compression algorithms, cache eviction (LRU/LFU/FIFO), routing or matching in ride booking, validation rules.

**Core ingredients (any language):**

1. **Strategy interface:** one method every algorithm implements
2. **Concrete strategies:** each algorithm in its own type
3. **Context:** holds a strategy and calls it (doesn't know which concrete one)
4. **Client:** chooses which strategy to give the context

---

## 2. Structure

```text
        ┌──────────────┐   uses    ┌────────────────────┐
        │   Context    │──────────▶│  Strategy (iface)  │
        │ (Cart/Order) │           │  + apply(amount)   │
        └──────────────┘           └─────────▲──────────┘
                                             │ implements
                       ┌─────────────────────┼─────────────────────┐
                       │                     │                     │
                ┌──────┴──────┐      ┌───────┴──────┐      ┌───────┴──────┐
                │ NoDiscount  │      │ PercentOff   │      │ FlatOff      │
                └─────────────┘      └──────────────┘      └──────────────┘
```

The context depends only on the **interface**. Adding a new strategy means adding a new class; the context is untouched.

---

## 3. Python examples

```python
from abc import ABC, abstractmethod

class DiscountStrategy(ABC):                  # 1. strategy interface
    @abstractmethod
    def apply(self, amount: float) -> float: ...

class NoDiscount(DiscountStrategy):           # 2. concrete strategies
    def apply(self, amount): return amount

class PercentOff(DiscountStrategy):
    def __init__(self, percent):
        self.percent = percent
    def apply(self, amount):
        return amount * (1 - self.percent / 100)

class FlatOff(DiscountStrategy):
    def __init__(self, off):
        self.off = off
    def apply(self, amount):
        return max(amount - self.off, 0)      # never go negative

class Cart:                                   # 3. context
    def __init__(self, strategy: DiscountStrategy):
        self._strategy = strategy             # injected behavior

    def set_strategy(self, strategy):         # swap at runtime
        self._strategy = strategy

    def total(self, amount):
        return self._strategy.apply(amount)   # no if/else on type

# 4. client picks the strategy
cart = Cart(PercentOff(10))
print(cart.total(1000))     # 900.0
cart.set_strategy(FlatOff(200))
print(cart.total(1000))     # 800
```

### Pythonic shortcut: functions are strategies

Since functions are first-class objects, a simple strategy doesn't need a class.

```python
def percent_off(p):
    return lambda amount: amount * (1 - p / 100)   # returns a strategy function

class Cart:
    def __init__(self, strategy):
        self._strategy = strategy
    def total(self, amount):
        return self._strategy(amount)              # just call it

cart = Cart(percent_off(10))
```

Use classes when a strategy has state or multiple methods; use functions when it's one simple operation.

---

## 4. Go examples

Go's implicit interfaces make Strategy very natural: any type with the right method is a strategy, no `implements` keyword needed.

```go
package main

import "fmt"

// 1. Strategy interface
type DiscountStrategy interface {
	Apply(amount float64) float64
}

// 2. Concrete strategies
type NoDiscount struct{}

func (NoDiscount) Apply(amount float64) float64 { return amount }

type PercentOff struct{ Percent float64 }

func (p PercentOff) Apply(amount float64) float64 {
	return amount * (1 - p.Percent/100)
}

type FlatOff struct{ Off float64 }

func (f FlatOff) Apply(amount float64) float64 {
	if amount < f.Off {
		return 0 // never go negative
	}
	return amount - f.Off
}

// 3. Context
type Cart struct {
	strategy DiscountStrategy // holds the interface, not a concrete type
}

func NewCart(s DiscountStrategy) *Cart { return &Cart{strategy: s} }

func (c *Cart) SetStrategy(s DiscountStrategy) { c.strategy = s } // swap at runtime

func (c *Cart) Total(amount float64) float64 {
	return c.strategy.Apply(amount) // no switch on type
}

// 4. Client
func main() {
	cart := NewCart(PercentOff{Percent: 10})
	fmt.Println(cart.Total(1000)) // 900

	cart.SetStrategy(FlatOff{Off: 200})
	fmt.Println(cart.Total(1000)) // 800
}
```

### Go shortcut: function type as a strategy

```go
type DiscountFunc func(amount float64) float64

func PercentOffFn(p float64) DiscountFunc {
	return func(a float64) float64 { return a * (1 - p/100) }
}

// Context stores a DiscountFunc and just calls it.
```

(The standard library does this: `sort.Slice(items, func(i, j int) bool {...})` takes the comparison strategy as a function.)

---

## 5. Python vs Go

| Aspect | Python | Go |
|---|---|---|
| Strategy type | ABC (or duck typing / plain function) | `interface` (satisfied implicitly) |
| Concrete strategy | Class implementing the method | Struct with the method |
| Context holds | Reference to a strategy object | Field of the interface type |
| Lightweight form | Function / lambda | Function type (`type X func(...)`) |
| Swap at runtime | `set_strategy()` or reassign | `SetStrategy()` or reassign field 

---

## 6. Things to remember

- Strategy = **encapsulate each algorithm, make them interchangeable behind one interface**.
- The context depends on the **interface**, never on a concrete strategy.
- It removes `if/elif` chains on type and supports **Open/Closed**: add a new strategy without editing the context.
- It supports **Single Responsibility**: each algorithm lives in its own class.
- Strategy is chosen by the **client** (or a factory) and passed in, usually via the constructor (dependency injection).
- **Strategy vs Decorator:** Strategy _replaces_ the algorithm (LRU vs LFU). Decorator _wraps_ an object to add behavior while the core still runs.
- **Strategy vs State:** both swap a behavior object. In Strategy the **client** chooses and the strategies are independent. In State the object **changes its own state** and states often trigger transitions to each other.
- **Strategy vs Factory:** Factory decides _which object to create_. Strategy decides _which behavior to run_. They combine well: a factory returns the right strategy.
- Strategies should ideally be **stateless** (or immutable), so one instance can be shared safely across threads.
- Use a **dict/map registry** to look up a strategy by name (`{"upi": UpiPay(), "card": CardPay()}`), so no `if/elif` returns.
- Don't use it for a single, never-changing algorithm. That's over-engineering.
- Common LLD uses: payment, pricing, parking fee calculation, cache eviction, ride matching.

---

## 7. Advantages

- **Removes conditional chains** (`if/elif`) on type.
- **Open/Closed:** new algorithms don't touch existing code.
- **Runtime flexibility:** swap behavior while the program runs.
- **Easy to test:** test each strategy in isolation, and test the context with a fake strategy.
- **Reusable:** the same strategy can be used by different contexts.
- **Cleaner context class:** it focuses on its job, not on algorithm details.

## 8. Disadvantages

- **More classes/types** for what might be a simple `if`.
- **Client must know the strategies** to choose the right one (or you need a factory/registry).
- **Over-engineering risk** when there are only two simple variants that never change.
- **Communication overhead:** the interface must fit all strategies, so some may receive parameters they don't use.
- Indirection makes it slightly harder to trace which algorithm actually ran.

---

## 9. Interview questions (1 YOE level)

**1. What is the Strategy pattern?** A behavioral pattern where a family of algorithms is placed behind a common interface and made interchangeable, so the context can use any of them and swap them at runtime.

**2. What problem does it solve?** It removes long `if/elif` chains that pick an algorithm by type, which would otherwise need editing every time a new variant is added.

**3. Give a real-world example.** Payment methods (card, UPI, wallet), discount rules, parking fee calculation, or cache eviction policies (LRU, LFU, FIFO).

**4. What are the main components?** The strategy interface, concrete strategies, the context that holds a strategy, and the client that chooses which one to pass in.

**5. How does Strategy support the Open/Closed Principle?** To add a new algorithm, you write a new class implementing the interface. The context and existing strategies don't change.

**6. How is Strategy different from Decorator?** Strategy replaces an algorithm completely (LRU vs LFU). Decorator wraps an object to add behavior, while the core logic still runs (logging around a repository).

**7. How is Strategy different from State?** In Strategy the client picks the behavior and strategies don't know about each other. In State, the object's own state drives behavior and states usually trigger transitions to other states.

**8. How is Strategy different from Factory?** Factory is about _creating_ the right object. Strategy is about _which behavior runs_. A common combo is a factory that returns the right strategy.

**9. How would you implement Strategy in Go?** Define an interface, create structs that implement it, and have the context struct hold the interface as a field. Go's implicit interfaces mean no `implements` keyword. For simple cases, a function type works too.

**10. When would you not use Strategy?** When there's only one algorithm or two tiny variants that will never change. A simple `if` is clearer than extra classes.

**Bonus follow-ups:**

- How would you choose a strategy by name from user input? (registry/map, possibly via a factory)
- Why should strategies be stateless?
- Can a Python function or Go function type be a strategy? When is that better than a class?
- How would you design a parking lot fee calculator with Strategy?