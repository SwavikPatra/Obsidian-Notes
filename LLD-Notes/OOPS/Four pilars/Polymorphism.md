# Polymorphism: Quick Reference

## 1. Core concept

**Polymorphism** = one call (`v.required_spot_size()`) behaves differently depending on the **concrete object** handling it. The caller works with a common type and never checks which concrete type it has.

**Anti-pattern: type checks with `if/else` or `switch`.** In a parking lot handling `Car`, `Motorcycle`, `Truck`, routing code that inspects the type is fragile. Adding `Bus` or `EV` means editing existing logic in many places, which violates **Open/Closed**.

```python
# BAD: every new vehicle edits this (and every other place that has the same chain)
if isinstance(v, Car):          size = "REGULAR"
elif isinstance(v, Motorcycle): size = "SMALL"
elif isinstance(v, Truck):      size = "LARGE"
```

**Fix: put the behavior inside the object** and let the caller just call the method. Adding a new vehicle = adding a new class, nothing else changes.

---

## 2. Polymorphism in Python and Go

### Python

```python
from abc import ABC, abstractmethod
from enum import Enum

class SpotSize(Enum):
    SMALL = 1
    REGULAR = 2
    LARGE = 3

class Vehicle(ABC):                                   # contract
    @abstractmethod
    def required_spot_size(self) -> SpotSize: ...

class Motorcycle(Vehicle):
    def required_spot_size(self): return SpotSize.SMALL

class Car(Vehicle):
    def required_spot_size(self): return SpotSize.REGULAR

def park(v: Vehicle) -> SpotSize:                     # no isinstance anywhere
    return v.required_spot_size()                     # same call, different behavior

for v in [Motorcycle(), Car()]:
    print(park(v))                                    # SMALL, then REGULAR
# Adding Bus = new class with the method. park() is untouched.
```

**Three ways to get it in Python:**

- **Duck typing:** any object with the method works, no declaration needed.
- **`abc.ABC`:** explicit base class (**nominal** typing). Python refuses to instantiate a subclass that misses an abstract method.
- **`typing.Protocol`:** **structural** typing. Any class with the right methods fits, without inheriting. It is checked by type checkers (mypy), **not enforced at runtime** unless you add `@runtime_checkable`.

```python
from typing import Protocol

class Vehicle(Protocol):
    def required_spot_size(self) -> SpotSize: ...
```

### Go

```go
type SpotSize int

const (
	Small SpotSize = iota
	Regular
	Large
)

type Vehicle interface {
	RequiredSpotSize() SpotSize // idiomatic Go: no "Get" prefix
}

type Car struct{}

func (Car) RequiredSpotSize() SpotSize { return Regular }

type Motorcycle struct{}

func (Motorcycle) RequiredSpotSize() SpotSize { return Small }

func SizeNeeded(v Vehicle) SpotSize {
	return v.RequiredSpotSize() // no type switch
}

vehicles := []Vehicle{Motorcycle{}, Car{}}
for _, v := range vehicles {
	fmt.Println(SizeNeeded(v)) // 0, then 1
}
```

Go uses **implicit interfaces**: a type satisfies `Vehicle` just by having the method (no `implements`).

---

## 3. Kinds of polymorphism

|Kind|Also called|Resolved|Python|Go|
|---|---|---|---|---|
|**Subtype** (overriding / interfaces)|Dynamic, runtime|At **runtime**, by the actual object|Inheritance, duck typing, Protocol|Interfaces|
|**Ad-hoc** (overloading)|Static, compile-time|At **compile time**, by declared types|Not supported by signature|Not supported|
|**Parametric** (generics)|Generic programming|Compile time|`TypeVar` (checked by type checkers only)|Generics (Go 1.18+)|

**Key rule:** overriding follows the **actual object at runtime**. Overloading follows the **declared type at compile time**.

### How dynamic dispatch works (one line each)

- **Java/C++:** a virtual method table (vtable) per class.
- **Python:** each call looks up the method on the object's class (following the MRO) at runtime.
- **Go:** an interface value holds (concrete type, value) and calls through a method table.

### Overloading in Python and Go

- **Python:** a later `def` with the same name **replaces** the earlier one. Use default arguments, `*args/**kwargs`, or `functools.singledispatch` (dispatches at runtime on the type of the first argument). `typing.overload` is only for type checkers.
- **Go:** no overloading. Use distinct names, variadic arguments (`...`), generics, or functional options.

### Go has no overriding (gotcha)

Go has no inheritance. Embedding **promotes** methods but gives **no virtual dispatch**:

```go
type Animal struct{}

func (Animal) Sound() string    { return "..." }
func (a Animal) Describe() string { return a.Sound() } // always calls Animal.Sound

type Dog struct{ Animal }

func (Dog) Sound() string { return "Woof" }

Dog{}.Sound()    // "Woof"
Dog{}.Describe() // "..."  (NOT "Woof": Describe's receiver is the embedded Animal)
```

In Python/Java, `Dog().describe()` would return `"Woof"`. In Go, get polymorphism through **interfaces**, not embedding.

---

## 4. if/else vs polymorphism: when to use which

- **Replace conditional with polymorphism** when:
    - The **same switch is repeated** in several places, or
    - New variants are **expected to keep coming**, or
    - Each branch has its **own substantial logic** (SDKs, validation, retries).
- **if/else is fine** when there are 2 or 3 fixed types, the branches are tiny, and it's unlikely to grow. You keep everything readable in one place (locality of behavior).
- **Go note:** a `type switch` is idiomatic for a small **closed** set of types (e.g., AST nodes).
- **Python note:** `match` (3.10+) and a dict of functions are lighter alternatives for simple cases.
- Don't abstract prematurely. It should solve a real structural problem, not be OOP ceremony.

### The trade-off (expression problem)

|Adding a new...|Polymorphism (classes/interfaces)|if/else or switch|
|---|---|---|
|**Type** (e.g., Bus)|Easy: add a class, no edits|Hard: edit every switch|
|**Operation** (e.g., new method)|Hard: edit every class|Easy: add one function|

Pick the side that matches what will change more often. (Same trade-off you saw with the State pattern.)

---

## 5. Polymorphism needs Liskov Substitution (LSP)

Polymorphism is only safe if a subtype can replace its parent **without breaking correctness**.

```python
class Bird:
    def fly(self): ...

class Penguin(Bird):
    def fly(self): raise NotImplementedError   # breaks callers that trust Bird.fly()
```

Fix: don't put `fly()` on the base. Use a separate `Flyer` interface, or composition.

---

## 6. Practice questions

### Q1. Remove the `switch` from area calculation (adding Triangle must not edit the calculator)

**Go**

```go
type Shape interface {
	Area() float64
}

type Rectangle struct{ W, H float64 }

func (r Rectangle) Area() float64 { return r.W * r.H }

type Triangle struct{ Base, Height float64 }

func (t Triangle) Area() float64 { return 0.5 * t.Base * t.Height }

func TotalArea(shapes []Shape) float64 { // works for any current or future Shape
	total := 0.0
	for _, s := range shapes {
		total += s.Area()
	}
	return total
}
```

**Python**

```python
class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...

class Rectangle(Shape):
    def __init__(self, w, h): self.w, self.h = w, h
    def area(self): return self.w * self.h

class Triangle(Shape):
    def __init__(self, base, height): self.base, self.height = base, height
    def area(self): return 0.5 * self.base * self.height

def total_area(shapes: list[Shape]) -> float:
    return sum(s.area() for s in shapes)              # no type checks
```

A single-shape wrapper like `calculate_area(s)` only delegates. Summing over a **mixed list** is where polymorphism shows its value.

### Q2. What does this print, and why?

```java
Animal a = new Dog();
System.out.println(a.sound());   // Dog overrides sound() -> prints "Woof"
```

**Output: `Woof`.** The compiler checks that `sound()` exists on the **reference type** (`Animal`). At **runtime**, the call is dispatched to the **actual object** (`Dog`). This is dynamic dispatch (runtime polymorphism).

```python
a: Animal = Dog()
print(a.sound())     # Woof (the type hint is ignored at runtime)
```

```go
var a Animal = Dog{} // Animal is an interface here (Go has no inheritance)
fmt.Println(a.Sound()) // Woof
```

**Caveat (Java):** only instance methods dispatch dynamically. Fields, static, private and final methods are bound at compile time.

### Q3. if/else vs polymorphism for 3 payment types

**Keep if/else when** requirements are bounded to 3 types, and the types only set a tag or a small value. Interfaces, strategy classes and factories would add file-hopping for no gain.

```python
FEES = {"card": 0.02, "upi": 0.0, "cod": 0.0}   # a dict is enough here
```

**Use polymorphism when** each option has distinct logic: its own SDK, validation, payload transformation and retries. Three integrations inside one `if/else` make a bloated, fragile function, and each gateway is hard to unit test or mock in isolation.

```python
class PaymentProcessor(ABC):
    @abstractmethod
    def pay(self, amount_paise: int) -> str: ...
# CardProcessor, UpiProcessor, CodProcessor each own their logic
```

This is the **Strategy** pattern (a **Factory** can pick the processor by name).

**Verdict:** polymorphism when branches carry real behavior or external integrations. Simple branching when they only differ by a value.

---

## 7. Python vs Go

||Python|Go|
|---|---|---|
|Runtime polymorphism|Inheritance, duck typing, `Protocol`|Interfaces only|
|Explicit contract|`ABC` (enforced at instantiation)|None needed (implicit)|
|Overriding|Yes (subclass redefines method)|No (embedding gives no virtual dispatch)|
|Overloading|No (`singledispatch`, defaults, `*args`)|No (distinct names, variadics, generics)|
|Generics|`TypeVar` (checker-only)|Real generics (1.18+)|
|Unsupported method|`AttributeError` at runtime|Compile error|

---

## 8. Checklist

- **Look for the repeated `if type == ...` / `isinstance` / `switch`** and replace it with a method on the type.
- **Program to an interface/contract**, not concrete types.
- **Keep the contract small** and meaningful.
- **Respect LSP:** subtypes must honor the parent's promises.
- **Prefer interfaces/composition** over deep inheritance.
- **Don't over-apply it.** Small fixed sets can stay as simple conditionals.

## 9. Common mistakes

- Using `isinstance` or type flags (`vehicle.type == "CAR"`) inside business logic.
- Subclasses that throw "not supported" for inherited methods (LSP violation).
- Claiming `abc.ABC` is structural typing (it's nominal; `Protocol` is structural).
- Expecting Go embedding to behave like inheritance and override.
- Calling Python method "overloading" what is really default arguments.
- Creating an interface for a single, unchanging type.

---

## 10. Interview questions

1. **What is polymorphism?** One interface, many behaviors: the same call runs different code depending on the concrete object.
2. **Why is `if/else` on type a problem?** Each new type edits existing code in many places (violates Open/Closed) and the chains get duplicated.
3. **Overriding vs overloading?** Overriding (runtime): a subtype replaces a method, resolved by the actual object. Overloading (compile time): same name, different parameters, resolved by declared types.
4. **Does Python/Go support overloading?** Neither by signature. Python uses defaults, `*args`, or `singledispatch`. Go uses distinct names, variadics, or generics.
5. **How does Go achieve polymorphism?** Through implicit interfaces: any type with the methods satisfies the interface. There is no inheritance or overriding.
6. **Duck typing vs `Protocol` vs `ABC`?** Duck typing: no declaration. `Protocol`: structural, checked by type checkers. `ABC`: explicit inheritance, enforced at instantiation.
7. **What is dynamic dispatch?** The method that runs is chosen at runtime from the object's actual type, not the reference type.
8. **How is LSP related?** Polymorphism is only safe if subtypes can replace the parent without breaking behavior.
9. **When would you keep `if/else`?** A small, fixed set of types with tiny branches, where an interface would add more files than value.
10. **Which design patterns rely on polymorphism?** Strategy, State, Factory, Observer, Decorator, Adapter. All call through an interface and don't care about the concrete type.