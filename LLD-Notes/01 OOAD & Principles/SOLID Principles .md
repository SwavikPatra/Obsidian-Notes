# SOLID Principles: Interview Revision Note

Nov 12, 2026 · @Swavik Patra

## SOLID at a glance

SOLID is five design principles that keep OOP code easy to change, extend and test. Apply them when you feel the pain (changes rippling across files, painful tests), not on day one.

| Principle | Meaning | One-line check |
| --- | --- | --- |
| **S**: Single Responsibility | A class has one reason to change | Who would ask me to change this class? More than one answer means split it |
| **O**: Open/Closed | Open for extension, closed for modification | Do I edit old code every time I add a new case? |
| **L**: Liskov Substitution | A subclass works anywhere its parent is used | Can I swap the subclass in without breaking callers? |
| **I**: Interface Segregation | Small, focused interfaces | Are classes forced to implement methods they don't need? |
| **D**: Dependency Inversion | Depend on abstractions, not concrete classes | Am I creating dependencies inside instead of passing them in? |

## S and O: Single Responsibility, Open/Closed

**S: one reason to change.** If the DB, the email provider and the business rules can each force an edit, the class has three jobs.

```python
# Bad: changes if DB, email provider or rules change
class UserService:
    def register(self, user):
        self.validate(user); self.save_to_db(user); self.send_welcome_email(user)

# Better: one job each
class UserValidator: ...
class UserRepository: ...
class EmailSender: ...
```

```go
// Go: one struct per job, composed by a thin service
type UserValidator struct{}
type UserRepository struct{ db *sql.DB }
type EmailSender struct{}
```

**O: add behavior without editing tested code.** A long `if/elif` on a "type" is the classic smell.

```python
# Bad: a new payment type means editing pay()
def pay(method, amount):
    if method == "card": ...
    elif method == "upi": ...

# Better: new type = new class, checkout() never changes
class Payment:
    def pay(self, amount): raise NotImplementedError
class UpiPayment(Payment):
    def pay(self, amount): ...

def checkout(payment: Payment, amount):
    payment.pay(amount)
```

```go
// Go: any type with Pay() satisfies the interface, no "implements" keyword
type Payment interface{ Pay(amount float64) error }
type UpiPayment struct{}
func (UpiPayment) Pay(a float64) error { return nil }

func Checkout(p Payment, amount float64) error { return p.Pay(amount) }
```

## L and I: Liskov Substitution, Interface Segregation

**L: a subclass must be usable anywhere its parent is, without surprises.** Red flags: a subclass raising `NotImplementedError` for an inherited method, or changing behavior callers rely on. Fix by splitting the hierarchy by capability.

```python
class Bird:
    def fly(self): ...
class Penguin(Bird):
    def fly(self): raise Exception("Can't fly")  # breaks callers trusting Bird.fly()

# Fix: split by capability
class Bird: ...
class FlyingBird(Bird):
    def fly(self): ...
```

```go
// Go: no inheritance, so model capability as small interfaces
type Flyer interface{ Fly() }
type Sparrow struct{}
func (Sparrow) Fly() {}
type Penguin struct{}   // simply doesn't implement Flyer
```

**I: don't force classes to implement methods they don't need.** Prefer small interfaces; classes pick what they need.

```python
# Bad: a read-only report can't meaningfully implement save/delete
class Storage:
    def read(self): ...
    def save(self): ...
    def delete(self): ...

# Better
class Readable:
    def read(self): ...
class Writable:
    def save(self): ...
```

```go
// Go idiom: small interfaces, defined by the consumer, composed when needed
type Reader interface{ Read() ([]byte, error) }
type Writer interface{ Write(b []byte) error }
type ReadWriter interface{ Reader; Writer }
```

## D: Dependency Inversion

High-level code and low-level details should both depend on an abstraction. The "inversion": details now point up to a contract the high-level code owns. In practice, pass dependencies in instead of creating them inside; this is what makes unit testing easy.

```python
# Bad: stuck with MySQL, hard to unit test
class OrderService:
    def __init__(self):
        self.db = MySQLDatabase()

# Better: depends on an abstraction, injected from outside
class OrderService:
    def __init__(self, db: Database):
        self.db = db

service = OrderService(db=FakeDatabase())   # in tests
```

```go
// Consumer defines the small interface it needs
type UserRepository interface{ FindByID(id int) (*User, error) }

type UserService struct{ repo UserRepository }
func NewUserService(repo UserRepository) *UserService {
    return &UserService{repo: repo}   // constructor injection
}
```

## DIP vs DI vs IoC

They are related but not the same: DIP is the principle, DI is a technique to achieve it, IoC is the broader idea that something else controls flow or object creation.

|  | Dependency Inversion (DIP) | Dependency Injection (DI) | Inversion of Control (IoC) |
| --- | --- | --- | --- |
| What | Design principle | Coding technique | Broad idea; DI is one form of it |
| Answers | What should I depend on? (abstractions) | Who creates the dependency? (the caller) | Who controls the flow? (framework/container) |
| Example | Depend on `Database`, not `MySQLDatabase` | Pass `db` into the constructor | Flask calls your route; Spring/FastAPI `Depends` builds objects |

Chain: **DIP (principle) → DI (technique) → IoC container (automation of the technique).**

You can have one without the other:

```python
# DI without DIP: injected, but tied to a concrete class
class OrderService:
    def __init__(self, db: MySQLDatabase):
        self.db = db

# DIP without DI: abstraction type, but still hard-wired inside (hard to test)
class OrderService:
    def __init__(self):
        self.db: Database = MySQLDatabase()
```

**Go uses manual constructor injection.** `main.go` is the **Composition Root**: the one place that knows concrete types and wires the graph. Benefits: explicit, compile-time safe, no reflection. Downside: `main.go` grows with the app.

```go
func main() {
    db := postgres.NewDB(cfg.DSN)
    userRepo := repository.NewUserRepo(db)
    userSvc := service.NewUserService(userRepo)
    userHandler := handler.NewUserHandler(userSvc)

    r := gin.Default()              // IoC: Gin calls your handlers
    r.GET("/users/:id", userHandler.Get)
    r.Run()
}
```

When wiring gets painful, automate it: **Google Wire** (compile-time code generation, closest to manual DI) or **Uber Fx / Dig** (runtime container via reflection, Spring-style). Most Go teams start manual and many never need more.

## Cohesion and coupling: how they link to SOLID

Cohesion and coupling are the measurements of design quality; OCP is one outcome of getting them right. **High cohesion + low coupling leads to code you can extend without modifying (OCP).**

- **Cohesion**: how related the things inside one class are. Want it **high**.
- **Coupling**: how much a class depends on other classes. Want it **low**.

| Principle | Link |
| --- | --- |
| SRP | Basically is high cohesion |
| OCP | Needs low coupling: you can only extend without editing if callers don't depend on concrete details |
| DIP / ISP | Tools for reducing coupling |

Quick refactor: spot low cohesion and tight coupling, then fix both.

```python
# Before: 3 jobs in one class (low cohesion), concrete deps created inside (tight coupling)
class OrderService:
    def place_order(self, order):
        if order.total <= 0: raise ValueError("Invalid total")
        MySQLDatabase().execute("INSERT INTO orders ...")
        SmtpClient().send(order.user_email, "Order placed!")

# After: OrderService only orchestrates; abstractions are injected
class OrderService:
    def __init__(self, validator, repo: OrderRepository, notifier: Notifier):
        self.validator, self.repo, self.notifier = validator, repo, notifier

    def place_order(self, order):
        self.validator.validate(order)
        self.repo.save(order)
        self.notifier.notify(order.user_email, "Order placed!")

# New channel = new class, OrderService untouched; tests pass fakes
service = OrderService(OrderValidator(), MySQLOrderRepository(), SmsNotifier())
```

```go
// Same idea in Go: small interfaces, injected via the constructor
type OrderRepository interface{ Save(o Order) error }
type Notifier interface{ Notify(email, msg string) error }

func NewOrderService(r OrderRepository, n Notifier) *OrderService {
    return &OrderService{repo: r, notifier: n}
}
```

## Why OCP matters, and how not to overdo it

OCP is the goal you feel daily: adding a feature without touching old, working code means fewer regressions and merge conflicts. But it depends on the others: SRP and DIP are the foundation, OCP is the payoff. If you learn one deeply, DIP with DI gives the most practical return (testing).

OCP is never 100% achievable. Design around changes that are likely (new payment types, new notification channels), not every possible change.

```python
# Over-engineered: only ONE payment type exists, may never get another
class PaymentStrategy: ...
class PaymentStrategyFactory: ...
class CardPaymentStrategy(PaymentStrategy): ...
# A plain if would have been fine.
```

**Rule of three:**

1. First time: write the simple version.
2. Second similar change: notice the pattern.
3. Third time: refactor so it is open for extension.

React to changes you have actually seen instead of predicting the future.

## Interview one-liners

- **SRP**: one reason to change; basically high cohesion.
- **OCP**: add behavior by adding code, not editing old code; needs low coupling.
- **LSP**: subclasses must be drop-in replacements for the parent; no surprise exceptions.
- **ISP**: many small interfaces beat one fat one.
- **DIP**: depend on abstractions; high and low level both point at the contract.
- **DI vs DIP**: DIP is the principle (what to depend on), DI is the technique (who creates it).
- **IoC**: something else controls flow or creation; DI is one form, a container automates it.
- **Go**: manual constructor injection, wired in `main.go` (Composition Root); consumer-defined small interfaces; Wire or Fx only if wiring gets painful.
- **Cohesion / coupling**: high cohesion, low coupling; the measurements behind SRP and OCP.
- **Balance**: apply a principle when you feel the pain; the rule of three beats guessing.

## Possible interview questions

| # | Question | Answer in one breath |
| --- | --- | --- |
| 1 | What is SOLID and why use it? | Five principles for code that is easy to change, extend and test; apply when change gets painful, not upfront |
| 2 | How do you spot an SRP violation? | A class with more than one reason to change (DB, email, rules in one place); low cohesion |
| 3 | Explain OCP with an example | Replace an `if/elif` on a type with an interface plus new classes (`Payment` -> `UpiPayment`); old code untouched |
| 4 | Give an LSP violation | `Penguin(Bird)` raising on `fly()`; fix by splitting by capability (`FlyingBird`) |
| 5 | What is ISP, and how does Go do it? | Small interfaces, not fat ones; Go interfaces are tiny, consumer-defined and implicit |
| 6 | DIP vs DI: are they the same? | No. DIP = depend on abstractions (principle); DI = pass dependencies in from outside (technique) |
| 7 | Can you have DI without DIP, or DIP without DI? | Yes: injecting a concrete `MySQLDatabase`, or typing an abstraction but creating it inside |
| 8 | What is IoC? How does it relate to DI? | Something else controls flow or creation (framework, container); DI is one form of IoC |
| 9 | How does Go do dependency injection? | Manual constructor injection wired in `main.go` (Composition Root); Wire or Fx if wiring gets big |
| 10 | Why does Go define interfaces on the consumer side? | The service states what it needs (small, ISP-friendly); any struct with matching methods satisfies it |
| 11 | Define cohesion and coupling | Cohesion: how related things inside a class are (want high). Coupling: dependence on other classes (want low) |
| 12 | How are OCP and coupling/cohesion linked? | OCP needs low coupling (depend on one abstraction) and high cohesion (small stable classes) |
| 13 | Which SOLID principle matters most? | OCP is the payoff you feel daily, but SRP and DIP are the foundation; DIP + DI gives the best testing return |
| 14 | How do you make code testable with SOLID? | Inject abstractions (DIP/DI), pass a fake repo or notifier in tests, no real DB or SMTP |
| 15 | When can SOLID be overkill? | Tiny scripts, one implementation that never changes; use the rule of three before abstracting |
| 16 | How would you refactor a 500-line service doing validation, DB and email? | Split validator, repository, notifier (SRP/cohesion), define interfaces (DIP), inject via constructor, wire in one place |
