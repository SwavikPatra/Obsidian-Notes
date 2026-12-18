# Inheritance vs Composition: Quick Reference

## 1. Core definitions

- **Inheritance (IS-A):** a child class acquires state and behavior from a base class. Use it only for a true hierarchy with stable, shared code that **every** subclass needs (e.g., `SavingsAccount` IS-A `BankAccount`).
- **Composition (HAS-A):** build objects by combining independent components, usually behind an interface. Preferred when behavior varies between types.

|Aspect|Inheritance (IS-A)|Composition (HAS-A)|
|---|---|---|
|Coupling|Tight: a parent change cascades to all children|Loose: components talk through contracts|
|Flexibility|Rigid: hierarchy is fixed when the classes are defined|Dynamic: components can be swapped at runtime|
|Reuse|Shares implementation down a class tree|Reuses self-contained components anywhere|
|Encapsulation|Weak: subclass depends on the parent's internals|Strong: only the public contract is used|

**Design rule:** _favor_ composition + interfaces. Inherit only for a real, permanent IS-A with substantial shared code. ("Favor" does not mean "never inherit".)

**Related idea:** inherit for **subtyping** (a shared interface) is fine. Inheriting for **code reuse** (implementation) is what causes most of the trouble.

---

## 2. Anti-pattern (deep inheritance) vs composition

**Anti-pattern:** a `Car` base class with `start_engine()`, extended into `ElectricCar`, `GasCar`, `HybridCar`. Electric cars have no traditional engine, hybrids need two drivetrains, and every new combination (SUV + hybrid + automatic) means another subclass: the tree explodes and stays rigid.

**Fix:** extract the part that varies (the drivetrain) into an interface. A `Car` **has a** `Drivetrain` instead of inheriting from one.

### Python

```python
from abc import ABC, abstractmethod

class Drivetrain(ABC):                       # the varying part, behind a contract
    @abstractmethod
    def start(self) -> None: ...

class ElectricMotor(Drivetrain):
    def start(self): print("Initializing high-voltage battery pack...")

class GasEngine(Drivetrain):
    def start(self): print("Igniting fuel-air mixture...")

class HybridDrivetrain(Drivetrain):          # composition again: HAS two drivetrains
    def __init__(self, electric: Drivetrain, gas: Drivetrain):
        self._parts = [electric, gas]
    def start(self):
        for part in self._parts:
            part.start()

class Car:
    def __init__(self, drivetrain: Drivetrain):
        self._drivetrain = drivetrain        # HAS-A Drivetrain
    def start_car(self) -> None:
        self._drivetrain.start()             # delegate

Car(ElectricMotor()).start_car()
Car(HybridDrivetrain(ElectricMotor(), GasEngine())).start_car()   # hybrid, no new Car subclass
```

### Go

```go
type Drivetrain interface {
	Start()
}

type ElectricMotor struct{}

func (e *ElectricMotor) Start() { fmt.Println("Initializing high-voltage battery pack...") }

type GasEngine struct{}

func (g *GasEngine) Start() { fmt.Println("Igniting fuel-air mixture...") }

type HybridDrivetrain struct{ parts []Drivetrain }

func (h *HybridDrivetrain) Start() {
	for _, p := range h.parts {
		p.Start()
	}
}

type Car struct {
	drivetrain Drivetrain // HAS-A Drivetrain
}

func NewCar(d Drivetrain) *Car { return &Car{drivetrain: d} }

func (c *Car) StartCar() { c.drivetrain.Start() } // delegate

// usage
tesla := NewCar(&ElectricMotor{})
hybrid := NewCar(&HybridDrivetrain{parts: []Drivetrain{&ElectricMotor{}, &GasEngine{}}})
```

This is the **Strategy** pattern in disguise. Strategy, Decorator, State and Adapter are all built on composition.

### Go: embedding is composition, not inheritance

```go
type Logger struct{}

func (Logger) Log(msg string) { fmt.Println(msg) }

type Service struct {
	Logger // embedded: Log() is promoted, so svc.Log("hi") works
}

type Service2 struct {
	logger Logger // named field: same reuse, but Log() is NOT exposed on Service2's API
}
```

Embedding saves typing but **promotes the embedded type's methods into your public API** (embedding `sync.Mutex` exposes `Lock`/`Unlock` to callers). Prefer a named field unless you want that.

---

## 3. When inheritance is the right tool

- **True IS-A with stable shared code** (`SavingsAccount` / `CurrentAccount` extending `BankAccount`).
- **Interfaces/abstract classes as contracts** (`ABC` with abstract methods).
- **Custom exceptions:** `class PaymentError(Exception)` is the standard, correct use.
- **Framework extension points** (Django models, test base classes, `Thread`).
- **Template Method** pattern: base defines the steps, subclasses fill in one.
- **Small, stateless mixins** in Python.

**Quick test before inheriting:**

1. Is it a permanent IS-A?
2. Does the child need **everything** the parent has?
3. Can the child be used **anywhere the parent is** (Liskov)?

If any answer is no, use composition.

---

## 4. Pitfalls and language nuances

### 4.1 Fragile base class

A change in the parent (even an internal one) silently breaks subclasses, because they depend on its internals. Inheritance weakens encapsulation.

```python
class Base:
    def add(self, item): ...
    def add_all(self, items):
        for i in items:
            self.add(i)                  # internally calls add()

class Counting(Base):
    count = 0
    def add(self, item):
        self.count += 1
        super().add(item)
    def add_all(self, items):
        self.count += len(items)         # counts here...
        super().add_all(items)           # ...and again via add(): double counted!
```

The subclass is correct only if it knows how the parent works internally. Composition (wrap `Base` in a field and call its public methods) avoids this.

### 4.2 Diamond problem

`D` inherits from `B` and `C`, which both inherit from `A` and both override a method. Which one does `D` use?

**Python:** resolved deterministically by the **MRO** (C3 linearization). `super()` follows the MRO, not simply "the parent".

```python
class A: ...
class B(A): ...
class C(A): ...
class D(B, C): ...
print(D.__mro__)    # D, B, C, A, object
```

**Go:** no class inheritance. With embedding, an **ambiguous selector is an error only when you use it** (and only if both methods are at the same embedding depth). A method defined directly on the outer struct always wins.

```go
type B struct{}
func (B) Hello() string { return "B" }
type C struct{}
func (C) Hello() string { return "C" }
type D struct{ B; C }

d := D{}
// d.Hello()    // compile error: ambiguous selector d.Hello
d.B.Hello()     // OK: qualify explicitly
```

Because the ambiguous method isn't promoted, `D` also would not satisfy an interface that requires `Hello()`.

### 4.3 Square vs Rectangle (Liskov violation)

Mathematically a square is a rectangle, but as classes it breaks. For a `Rectangle`, `set_width(5); set_height(4)` gives area 20. If `Square` overrides both setters to keep sides equal, the same code gives 16, so a `Square` can't safely replace a `Rectangle`.

**Lesson:** inheritance must model **behavioral substitutability**, not real-world taxonomy. Fix: make them separate classes under a common `Shape` interface (with `area()`).

### 4.4 Calling an overridable method in a constructor

The parent's constructor runs first. If it calls a method the child overrides, the child's version runs **before the child has initialized its own fields**.

```python
class Base:
    def __init__(self):
        self.setup()                 # calls an overridable method

    def setup(self): ...

class Child(Base):
    def __init__(self):
        super().__init__()           # Base.__init__ runs first, which calls Child.setup()
        self.items = []              # not created yet at that point

    def setup(self):
        self.items.append(1)         # AttributeError: no attribute 'items'
```

Avoid calling overridable methods in constructors (same bug exists in Java). **Go** avoids this particular bug because embedding has **no virtual dispatch**: the embedded type's methods only call its own methods.

### 4.5 Code smells

- **Yo-yo problem:** understanding one method means jumping up and down through many levels of the hierarchy.
- **Gorilla/banana problem:** you wanted a banana (a bit of functionality) but got the gorilla holding it and the whole jungle (all the parent's baggage and dependencies).

---

## 5. Python vs Go

||Python|Go|
|---|---|---|
|Inheritance|Yes, including multiple|None|
|Code reuse|Inheritance, mixins, composition|Embedding (composition) + interfaces|
|Overriding|Yes|No (embedding promotes methods, no virtual dispatch)|
|Diamond|MRO (C3) with `super()`|Ambiguous selector error when used; qualify or define on the outer type|
|Contract|`ABC` / `Protocol`|`interface`|
|Overridable call in constructor|`AttributeError` risk|Not applicable (no virtual dispatch)|

---

## 6. OOP pillars: how they fit together

|Pillar|Responsibility|Key question|
|---|---|---|
|Encapsulation|Protect state and boundaries|Who owns and controls this data?|
|Abstraction|Hide complexity behind a contract|What contract does the caller need?|
|Polymorphism|Handle varying behavior|Can different objects do this their own way?|
|Inheritance|Share stable implementation|Is it a strict IS-A with stable shared code?|

**Default rule:** composition + interfaces. Inheritance only for an undeniable IS-A with substantial, stable shared code.

---

## 7. Checklist

- **Ask "IS-A or HAS-A?"** and run the quick test in section 3.
- **Extract what varies** behind an interface and inject it.
- **Keep hierarchies shallow** (1 to 2 levels).
- **Subclasses must honor the parent's contract** (Liskov).
- **Don't call overridable methods** from constructors.
- **In Go, prefer named fields** over embedding unless you want the methods promoted.
- **Inherit for interfaces,** compose for implementation reuse.

## 8. Common mistakes

- Inheriting just to reuse a few methods (gorilla/banana).
- Modelling real-world taxonomy instead of behavior (Square extends Rectangle).
- Deep hierarchies and subclass combinations (`ElectricAutomaticSUV`).
- Subclasses that throw "not supported" for inherited methods.
- Overriding a method without knowing how the parent calls it (fragile base class).
- Claiming Go embedding is inheritance.

---

## 9. LLD decision guide: which one for which case?

Three classic "inheritance or composition?" questions. Use the test from section 3: permanent IS-A? Does the child honor the **whole** parent contract? Does the behavior stay fixed at runtime?

### 9.1 Manager & Employee → Inheritance (composition if roles change)

**Rationale:** a `Manager` is an `Employee` with the same core fields (id, name, salary) plus extras (`team_size`). That is a true, stable IS-A, so inheritance fits. But if an employee's role changes at runtime (promotion, transfer, holding two roles), inheritance can't change an existing object's class. Then **compose a `Role`** instead.

**Python: inheritance (static IS-A)**

```python
class Employee:
    def __init__(self, emp_id: str, name: str, salary: float):
        self.emp_id = emp_id
        self.name = name
        self.salary = salary

class Manager(Employee):
    def __init__(self, emp_id: str, name: str, salary: float, team_size: int):
        super().__init__(emp_id, name, salary)
        self.team_size = team_size            # extends the base state
```

**Python: composition (roles change at runtime)**

```python
class Role(ABC):
    @abstractmethod
    def title(self) -> str: ...

class Engineer(Role):
    def title(self): return "Engineer"

class ManagerRole(Role):
    def __init__(self, team_size: int): self.team_size = team_size
    def title(self): return "Manager"

class Employee:
    def __init__(self, emp_id, name, salary, role: Role):
        self.emp_id, self.name, self.salary = emp_id, name, salary
        self.role = role                      # HAS-A role

    def promote(self, new_role: Role):
        self.role = new_role                  # same object, new behavior
```

**Go: embedding (reuse, not subtyping)**

```go
type Employee struct {
	ID     string
	Name   string
	Salary float64
}

type Manager struct {
	Employee // embedded: ID, Name, Salary are promoted
	TeamSize int
}

m := Manager{Employee{"1", "Asha", 90000}, 5}
fmt.Println(m.Name)           // works (promoted field)
// var e Employee = m         // compile error: a Manager is NOT an Employee type
var e Employee = m.Employee   // explicit access to the embedded value
```

In Go, embedding gives reuse but **not subtyping**. If functions should accept both, define an interface (e.g., `type Person interface{ DisplayName() string }`) and let both satisfy it.

**Interview framing:** "Inheritance is the textbook answer for shared stable fields. In a real system I'd lean to composition, because roles change and people can hold more than one."

### 9.2 Stack vs Vector → Composition

**Rationale:** Java's `Stack extends Vector` is a known design mistake. `Vector` allows random access, so `stack.add(0, 99)` inserts `99` at the **bottom** of the stack and breaks LIFO. A `Stack` is not a `Vector` (Liskov violation): the parent's contract is far wider than a stack should allow. **Compose** an internal list and expose only `push`, `pop`, `peek`. (Java's own docs recommend `Deque`/`ArrayDeque` instead.)

**Python**

```python
class EmptyStackError(Exception): ...

class Stack:
    def __init__(self):
        self._items = []                      # HAS-A list, hidden

    def push(self, val):
        self._items.append(val)

    def pop(self):
        if not self._items:
            raise EmptyStackError()
        return self._items.pop()              # only the top is reachable

    def peek(self):
        if not self._items:
            raise EmptyStackError()
        return self._items[-1]

    def __len__(self):
        return len(self._items)
```

`class Stack(list)` would have the same flaw: it exposes `insert()`, `sort()`, `remove()` and more.

**Go**

```go
var ErrEmptyStack = errors.New("stack is empty")

type Stack struct {
	items []int // unexported: no arbitrary index access
}

func (s *Stack) Push(val int) { s.items = append(s.items, val) }

func (s *Stack) Pop() (int, error) {
	if len(s.items) == 0 {
		return 0, ErrEmptyStack // popping an empty slice would panic
	}
	top := s.items[len(s.items)-1]
	s.items = s.items[:len(s.items)-1]
	return top, nil
}
```

(Optional upgrade: make it generic, `Stack[T any]`.) This is also the **encapsulation** lesson: don't expose the internal collection.

### 9.3 Logger (Console, File, Cloud) → Composition

**Rationale:** the output destination is the part that varies and should be configurable at runtime. `ConsoleLogger`, `FileLogger`, `CloudLogger` subclasses lead to class explosion (and another one for every combination with a new format). Instead, a `Logger` **has a** writer behind an interface, so formatting and delivery are decoupled.

**Python**

```python
class Appender(ABC):                          # the contract
    @abstractmethod
    def write(self, msg: str) -> None: ...

class ConsoleAppender(Appender):
    def write(self, msg): print(msg)

class FileAppender(Appender):
    def __init__(self, path): self._path = path
    def write(self, msg):
        with open(self._path, "a") as f:
            f.write(msg + "\n")

class Logger:
    def __init__(self, appender: Appender):
        self._appender = appender             # injected sink

    def log(self, msg: str) -> None:
        self._appender.write(f"[LOG] {msg}")  # format, then delegate

Logger(ConsoleAppender()).log("started")
Logger(FileAppender("app.log")).log("started")   # swap sink, Logger unchanged
```

**Go**

```go
type LogWriter interface {
	Write(msg string) error
}

type ConsoleWriter struct{}

func (ConsoleWriter) Write(msg string) error {
	_, err := fmt.Println(msg)
	return err
}

type Logger struct {
	writer LogWriter // composed contract
}

func (l *Logger) Log(msg string) error {
	return l.writer.Write("[LOG] " + msg) // return the error, don't drop it
}
```

(The standard library already has `io.Writer`, which is often the right sink type.)

**Link to earlier notes:** this is the **Strategy** pattern, and Python's `logging` module works exactly this way: a `Logger` holds `Handler`s (and `Formatter`s), so you add or swap destinations without subclassing.

### Summary

|Case|Preferred choice|Primary reason|
|---|---|---|
|Manager / Employee|Inheritance (composition if roles change)|Stable shared state, clear IS-A|
|Stack / Vector|Composition|Protects the LIFO invariant; Vector's contract is too wide (Liskov)|
|Logger|Composition|Destination varies and is swappable at runtime; avoids class explosion|
|Car / Drivetrain (section 2)|Composition|Varying part extracted; hybrid needs no new subclass|

**One-line interview answer:** "I inherit only for a permanent IS-A where the child honors the entire parent contract. If the parent exposes more than I want, or the behavior varies or changes at runtime, I compose."

---

## 10. Interview questions

1. **Inheritance vs composition?** Inheritance is IS-A and shares implementation down a tree. Composition is HAS-A and combines components through contracts.
2. **Why favor composition?** Looser coupling, behavior can be swapped at runtime, no deep trees, and better encapsulation.
3. **When is inheritance appropriate?** A true, permanent IS-A with substantial shared code, abstract contracts, custom exceptions, and framework extension points.
4. **What is the diamond problem? How do Python and Go handle it?** Ambiguity when a class inherits the same method via two paths. Python uses the MRO (C3). Go has no inheritance, and an ambiguous promoted method is an error only when used, resolved by qualifying it.
5. **What is the Square-Rectangle problem?** A square can't safely substitute for a rectangle because their setters have different expectations. It violates Liskov. Inheritance must follow behavior, not taxonomy.
6. **What is the fragile base class problem?** Parent changes silently break subclasses that depend on its internals.
7. **What are the gorilla/banana and yo-yo problems?** Gorilla/banana: inheriting a lot of baggage for a little functionality. Yo-yo: jumping up and down a deep hierarchy to understand the code.
8. **Why is calling an overridable method in a constructor risky?** The child's override runs before the child's fields are set up, causing errors like `AttributeError`.
9. **Does Go have inheritance?** No. It has struct embedding (composition with method promotion) and interfaces. There's no overriding or virtual dispatch through embedding.
10. **Which design patterns rely on composition?** Strategy, Decorator, State, Adapter and Observer: each holds a reference to another object and delegates to it.