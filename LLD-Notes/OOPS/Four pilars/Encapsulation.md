# Encapsulation: Quick Reference

## 1. Definition & mental model

**Encapsulation** = bundle state with the behavior that operates on it, and hide the state so it can only change through that behavior (intent-driven methods).

- **Before:** client directly reads and mutates raw internal state.
- **After:** client requests a behavior; the object validates its own invariants before changing state.
- **Why it matters:** the object protects its own rules, and you can change internals without breaking callers.

|Concept|Description|Examples|
|---|---|---|
|State|Data held by the class/struct (fields)|`balance`, `spots`|
|Behavior|Explicit domain operations that manipulate state|`deposit()`, `withdraw()`, `park_vehicle()`|

---

## 2. Flawed implementations vs true encapsulation

**Anti-pattern 1: public mutable fields.** `account.balance = -500` is possible, so the object can't protect itself.

**Anti-pattern 2: fake encapsulation via naked setters.** Private field + blind `set_balance(b)` is a public field in disguise. Callers still bypass the rules. (A setter that validates is acceptable, but a domain method is better: it expresses intent and can enforce rules across several fields.)

**Pattern: domain operations that enforce rules inside the method.**

### Python

```python
class InsufficientFunds(Exception): ...

class BankAccount:
    def __init__(self, initial_balance: float = 0.0):
        if initial_balance < 0:                       # enforce invariant at creation too
            raise ValueError("Initial balance cannot be negative")
        self._balance = initial_balance               # _ = internal by convention

    @property
    def balance(self) -> float:                       # read-only access, no setter
        return self._balance

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Deposit amount must be positive")
        self._balance += amount

    def withdraw(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Withdraw amount must be positive")
        if amount > self._balance:                    # guard invariant: balance >= 0
            raise InsufficientFunds()
        self._balance -= amount
```

### Go

```go
var ErrInsufficientFunds = errors.New("insufficient funds")

type BankAccount struct {
    balance int64 // unexported; money in paise (integer), not float64
}

func NewBankAccount(initial int64) (*BankAccount, error) { // constructor enforces invariant
    if initial < 0 {
        return nil, errors.New("initial balance cannot be negative")
    }
    return &BankAccount{balance: initial}, nil
}

func (a *BankAccount) Balance() int64 { return a.balance } // idiomatic: no "Get" prefix

func (a *BankAccount) Deposit(amount int64) error {
    if amount <= 0 {
        return errors.New("deposit amount must be positive")
    }
    a.balance += amount
    return nil
}

func (a *BankAccount) Withdraw(amount int64) error {
    if amount <= 0 {
        return errors.New("withdraw amount must be positive")
    }
    if amount > a.balance {
        return ErrInsufficientFunds
    }
    a.balance -= amount
    return nil
}
```

**Notes:**

- Python's `_` is only a **convention**. `__x` triggers name mangling, not real privacy. Python relies on discipline.
- Go hides at the **package level**, not the type level: unexported fields are visible to all code in the same package.
- Never use `float` for money. Use integer minor units (paise/cents) or `Decimal`.

---

## 3. Invariants & domain naming

**Invariants** = conditions that must always hold for an object to be valid.

- `BankAccount`: `balance >= 0` (unless a credit limit is configured)
- `ParkingSpot`: can't be occupied and vacant at once
- `Order`: can't move to `PAID` from `CANCELLED`

**Make illegal states unrepresentable.** For `ParkingSpot`, use one field (`occupied: bool` or an enum) instead of two (`is_occupied`, `is_vacant`). Then the contradiction can't exist and there's nothing to guard.

**Use domain action names** (`mark_as_paid` / `MarkAsPaid`) instead of raw status setters.

### Python

```python
from enum import Enum

class Status(Enum):
    PENDING = "PENDING"
    PAID = "PAID"
    CANCELLED = "CANCELLED"

class Order:
    def __init__(self):
        self._status = Status.PENDING

    def mark_as_paid(self) -> None:
        if self._status != Status.PENDING:            # allow-list, not deny-list
            raise ValueError(f"Cannot pay an order that is {self._status.value}")
        self._status = Status.PAID
```

### Go

```go
type OrderStatus int

const (
    StatusPending OrderStatus = iota // zero value = valid starting state
    StatusPaid
    StatusCancelled
)

var ErrInvalidTransition = errors.New("invalid status transition")

type Order struct {
    status OrderStatus // unexported
}

func (o *Order) MarkAsPaid() error {
    if o.status != StatusPending { // allow-list
        return ErrInvalidTransition
    }
    o.status = StatusPaid
    return nil
}
```

**Why allow-list:** checking only `== CANCELLED` still lets an already-PAID or SHIPPED order be paid again. Check what **is** allowed. When the rules grow (many states and transitions), move to the **State pattern**.

Use an **Enum / typed constant** for status, not a raw string.

---

## 4. Collection reference leak trap

Returning an internal list/slice lets callers mutate state without going through your methods.

### Python

```python
class ParkingLot:
    def __init__(self, spots):
        self._spots = list(spots)       # copy on the way IN (don't keep caller's list)

    def get_spots_bad(self):
        return self._spots              # BAD: caller can .clear() it

    @property
    def spots(self) -> tuple:           # GOOD: immutable snapshot
        return tuple(self._spots)
```

For dicts: `types.MappingProxyType(self._data)` gives a read-only view.

### Go

```go
type ParkingLot struct {
    spots []Spot // unexported
}

func (p *ParkingLot) SpotsBad() []Spot { return p.spots } // BAD: shares underlying array

func (p *ParkingLot) Spots() []Spot {                      // GOOD: copy
    cp := make([]Spot, len(p.spots))
    copy(cp, p.spots)
    return cp
}
```

**Shallow copy caveat:** a copy only protects the container. If the elements are mutable objects (Python `Spot` objects, Go `[]*Spot` pointers), callers can still mutate each element. Either make elements immutable/value types, return copies of the values, or skip returning the collection and offer methods like `spot_count()` or `find_spot(id)`.

---

## 5. Thread safety (bonus)

Because state is hidden, you can add locking **inside** the class without changing callers.

```go
type BankAccount struct {
    mu      sync.Mutex
    balance int64
}

func (a *BankAccount) Deposit(amount int64) error {
    a.mu.Lock()
    defer a.mu.Unlock()   // check-and-update must be atomic
    ...
}
```

In Python, use `threading.Lock` the same way.

---

## 6. Checklist

- **Hide state:** unexported fields in Go (lowercase); `_` prefix in Python (convention).
- **Expose intent:** `park_vehicle()`, `vacate()` instead of raw setters.
- **Guard invariants inside methods**, and also in the **constructor**.
- **Prevent reference leaks:** copy or return immutable collections, on the way in and on the way out.
- **Keep ownership tight:** the object that holds the data holds the business logic for it (Tell, Don't Ask).
- **Make illegal states unrepresentable** (one field or enum instead of contradicting flags).
- **Read-only access:** `@property` without setter in Python, a method without `Get` prefix in Go.

## 7. Common mistakes

- Public fields, or private fields with naked getters and setters.
- Constructor that skips validation, so the object starts invalid.
- Returning internal lists/maps/pointers directly.
- Business logic outside the object (anemic model: object is just a bag of data, a service does all the work).
- Using `float` for money.

---

## 8. Encapsulation vs Abstraction (classic interview question)

- **Encapsulation:** **how** you protect state. Hide data, expose controlled behavior.
- **Abstraction:** **what** you show. Expose a simple interface and hide complexity of how it works (e.g., `pay()` hides the payment steps).
- Short version: encapsulation = data hiding and protection. Abstraction = hiding complexity behind an interface.

---

## 9. Interview questions

1. **What is encapsulation?** Bundling state with behavior and hiding the state, so it changes only through methods that enforce the object's rules.
2. **Why not just make fields public?** Anyone can put the object into an invalid state, and changing internals breaks every caller.
3. **Why are naked setters bad?** They're a public field in disguise. Rules are bypassed. Use domain methods like `withdraw()`.
4. **What is an invariant? Example?** A condition that must always hold. `balance >= 0` for a bank account.
5. **How do you encapsulate in Python vs Go?** Python: `_` convention, `@property`. Go: unexported (lowercase) identifiers, and it's enforced at package level.
6. **What is the reference leak problem?** Returning an internal list/slice lets callers mutate state directly. Return a copy or an immutable view.
7. **Is returning a copy always enough?** No. It's shallow, so mutable elements can still be changed.
8. **Encapsulation vs abstraction?** Encapsulation protects data. Abstraction hides complexity behind a simple interface.
9. **What is "Tell, Don't Ask"?** Tell the object to do something (`order.pay()`) instead of reading its state and deciding outside.
10. **Why validate in the constructor too?** So an invalid object can never be created, and the invariant holds from the start.