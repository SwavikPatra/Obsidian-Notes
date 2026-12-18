# Cohesion & Coupling: Interview Revision

## 1. One-liner

Goal: **high cohesion, low coupling.**

||Question|Goal|
|---|---|---|
|**Cohesion**|How closely related are things **inside** one class/module?|High|
|**Coupling**|How much does one class/module **depend on others**?|Low|

**Why it matters:** code is easier to understand, test and change.

---

## 2. Cohesion: "does this class do one focused thing?"

Analogy: kitchen knife (one job, done well) vs Swiss Army knife (ten jobs, none well).

```python
# LOW cohesion: four unrelated jobs in one class
class UserManager:
    def create_user(self, data): ...
    def send_welcome_email(self, user): ...
    def generate_sales_report(self): ...
    def connect_to_db(self): ...

# HIGH cohesion: one job each
class UserService:  ...    # user rules
class EmailSender:  ...    # sending email
class SalesReport:  ...    # reporting
```

**Signs of low cohesion:**

- Vague names (`Manager`, `Helper`, `Utils`)
- You need "and" to describe the class
- Methods use different sets of fields
- Unrelated changes all edit the same class

**Fix:** split by responsibility, name each class for one job, move methods to the class that owns the data they use. At class level, cohesion is basically the **Single Responsibility Principle**.

---

## 3. Coupling: "how much does changing B break A?"

Analogy: USB port (swap any device) vs soldered-in battery (replacing it means taking everything apart).

```python
# TIGHT: creates the concrete class, knows its API, reaches through objects
class OrderService:
    def __init__(self):
        self.payment = StripeClient()
    def checkout(self, order):
        self.payment.stripe_charge(order.total_paise, order.card_token)
        print(order.customer.address.city)        # a.b.c chain

# LOOSE: depends on a contract, injected
class OrderService:
    def __init__(self, payment: PaymentProcessor):
        self.payment = payment
    def checkout(self, order):
        self.payment.pay(order.total)
```

**Signs of tight coupling:**

- Creates concrete classes inside itself
- Reaches through objects (`a.b.c.d`, breaks Law of Demeter)
- Relies on globals or shared mutable state
- One change breaks many classes
- Can't be unit tested without the real dependencies

**Fix:**

- Depend on **interfaces** (abstraction)
- **Inject** dependencies (DI)
- **Hide internals** (encapsulation), "tell, don't ask"
- Pass **only the data needed**
- Use **events** (Observer) so a publisher doesn't know its listeners

---

## 4. Types (know the idea, not the names)

**Coupling, worst → best**

|Kind|Meaning|
|---|---|
|Content|One class reads or changes another's internals (worst)|
|Global / common|Shared global variables or singletons|
|Control|Caller passes a flag that steers internal logic (`render(r, is_pdf=True)`)|
|Data|Only the needed data is passed (`pay(amount)`)|
|Message / interface|Interaction through a small contract (best)|

**Cohesion, worst → best:** _coincidental_ (random things grouped together) → ... → _functional_ (everything contributes to one well-defined task).

---

## 5. How it connects to earlier topics

|Topic|Effect|
|---|---|
|Single Responsibility|High cohesion|
|Abstraction + dependency injection|Low coupling|
|Encapsulation|Less coupling to internals|
|Inheritance|Tight coupling (parent and child change together), a reason to prefer composition|
|Strategy, Observer, Adapter|Patterns that reduce coupling|
|Relationships|Dependency < association < aggregation < composition < inheritance in coupling strength|

---

## 6. Python vs Go

- **Both:** same principles. Python uses `ABC`/`Protocol` plus constructor injection. Go uses small interfaces defined where they're used.
- **Go-specific:** keep each package focused on one purpose (cohesion), and avoid **import cycles** (a sign of tight coupling between packages).

---

## 7. Cautions

- **Zero coupling is impossible.** Classes must collaborate. Aim for dependencies that are few, explicit and on stable contracts.
- **Don't over-split.** Dozens of tiny classes can be harder to follow than a few focused ones. Split when parts have **real reasons to change separately**.
- **Both are about change.** If two things always change together, keeping them together (cohesion) is correct.

## 8. Common mistakes

- `Manager`/`Helper`/`Utils` classes that grow forever (god class).
- Creating concrete dependencies inside the class (`self.x = ConcreteX()`).
- Passing flags that switch behavior inside the callee.
- Global state or singletons used from everywhere.
- Splitting classes so much that one simple flow jumps through ten files.

---

## 9. Interview questions

**1. What is cohesion?** How closely the responsibilities inside a module or class are related. High cohesion means it does one focused job.

**2. What is coupling?** How much a module depends on others. Low coupling means a change in one rarely forces changes in another.

**3. Why high cohesion and low coupling?** Code is easier to read, test, reuse and change, and a change stays local instead of rippling through the system.

**4. How do you spot low cohesion?** Vague names like `Manager`, the class needs "and" to describe it, methods use different fields, and unrelated changes edit the same class.

**5. How do you spot tight coupling?** It creates concrete classes inside itself, reaches through object chains, relies on globals, and can't be tested without real dependencies.

**6. How do you reduce coupling?** Depend on interfaces, inject dependencies, hide internals, pass only the needed data, and use events (Observer).

**7. How do you increase cohesion?** Split classes by responsibility (Single Responsibility), name each for one job, and move methods next to the data they use.

**8. How are cohesion and coupling related?** They usually move together: focused classes (high cohesion) need fewer dependencies on others, which lowers coupling. A god class has low cohesion and tends to be coupled to everything.

**9. Does inheritance increase coupling?** Yes. The child depends on the parent's internals and changes with it. That's one reason to favor composition and interfaces.

**10. Can you have too little coupling or too much cohesion?** Zero coupling is impossible, because classes must collaborate. Over-splitting into tiny classes hurts readability. Split only when there are real reasons to change separately.

**Bonus follow-ups:**

- What is the Law of Demeter, and how does it relate to coupling?
- Which design patterns reduce coupling?
- How does dependency injection improve testability?
- Give an example of a god class and how you'd split it.