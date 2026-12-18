# Class Relationships: Interview Revision

## 1. The ladder (weakest → strongest)

```text
Attribute → Dependency → Association → Aggregation → Composition → Inheritance
(plain value)  (uses briefly)  (knows)     (has, shares)   (owns)       (is-a)
```

| Relationship    | Meaning                                    | Stored in a field? | Part's life            | UML line                 | Example                             |
| --------------- | ------------------------------------------ | ------------------ | ---------------------- | ------------------------ | ----------------------------------- |
| **Attribute**   | Plain value (str, int), not a relationship | Yes                | n/a                    | none (inside the box)    | `name`, `city` string               |
| **Dependency**  | Uses briefly (parameter, local variable)   | **No**             | One call               | dashed arrow             | `checkout(method, amount)`          |
| **Association** | Knows about, as peers                      | Yes                | Independent            | solid line               | `Order` → `Customer`                |
| **Aggregation** | Part of, but lives on its own              | Yes                | Independent, passed in | hollow diamond           | `Team` → `Player`s                  |
| **Composition** | Part of, **owned**, dies with whole        | Yes                | Dies with owner        | filled diamond           | `Order` → `OrderItem`s              |
| **Inheritance** | IS-A, child specializes parent             | n/a                | n/a                    | hollow triangle          | `Manager` → `Employee`              |
| **Realization** | Implements an interface (contract only)    | n/a                | n/a                    | dashed + hollow triangle | `PayPal` implements `PaymentMethod` |

Association, aggregation and composition are all **HAS-A**. Inheritance is **IS-A**.

---

## 2. Decision steps (run per pair of classes A, B; stop at first match)

1. **B is a simple value** (string, int, enum)? → **Attribute**, not a relationship.
2. **A is a specialized kind of B** with stable shared code (passes the Liskov test)? → **Inheritance** (or implement an interface if you only share a contract).
3. **A keeps B in a field?** No → **Dependency** (B is only a parameter or local variable).
4. **B is a piece of A, created by A, used only by A, meaningless without A?** → **Composition**.
5. **B is a piece of A but created elsewhere and lives without A?** → **Aggregation**. Otherwise (peers) → **Association**.

**Shortcut:** _"If I delete A, should B be deleted too?"_ Yes → composition. No → aggregation or association (don't waste time on which).

---

## 3. What to write in code

|Result|Code|
|---|---|
|Attribute|`self.name = name`|
|Dependency|Pass as a method argument, don't store|
|Composition|**Create inside** the constructor, keep private, don't return the raw object|
|Aggregation / association|**Receive in the constructor** (injection), store the reference, never delete it|
|Part can vary (PayPal/card)|Type the field as an **interface** (abstraction)|

```python
class Order:
    def __init__(self, customer):
        self._customer = customer          # passed in: association (customer lives on its own)
        self._items = []                   # created inside: composition

    def add_item(self, product, qty):
        self._items.append(OrderItem(product, qty))   # Order creates its own parts

    @property
    def items(self):
        return tuple(self._items)          # copy out: don't leak the owned list
```

### Payment example (all in one)

```python
class Payment:
    def __init__(self, amount, method: PaymentMethod):
        self._method = method              # injected + stored + interface → association/aggregation + abstraction
        self._receipt = None

    def pay(self):
        self._method.charge(self.amount)
        self._receipt = Receipt(self.amount)   # created inside → composition

class PaymentService:
    def process(self, payment):            # not stored → dependency
        payment.pay()
```

If `Payment` created `CreditCard()` itself, every payment would be stuck with a card (no PayPal, hard to test). Things that **vary or are shared** → inject. Things that **belong only to this object** → create inside.

---

## 4. Doubts clarified

- **Plain `address` string?** An **attribute**, not a relationship. Relationships link classes **you design**. It becomes composition only if you make an `Address` class and the employee creates it inside. (Making it a class helps when it has several fields, rules, or is reused: avoids "primitive obsession".)
- **What does "stores" mean?** The class saves the object in a field (`self._x = x`), so it can use it any time. If it is only a parameter, it's gone after the call.
- **Association vs aggregation?** Same code. Difference is meaning: aggregation = stored object is a **part of** the whole (Player of Team); association = it's something the class **knows about** (Customer of Order). Aggregation is a special case of association, and composition is a special case of aggregation. Unsure? Say "association". UML's own creators called aggregation a "modeling placebo".
- **What does "owns" mean in composition?** (1) whole **creates** it, (2) it belongs to **one** whole only, (3) its **lifetime** is tied to the whole. "Only the owner changes it" is a consequence, not the definition.
- **Composition and encapsulation?** Composition says _who is responsible_. Encapsulation (private field, no leaked references) makes sure _only the owner touches it_. Return info or copies, not the owned object.
- **Is abstraction a type of aggregation?** No. Abstraction = _what type_ you depend on (contract vs concrete). Aggregation = _whether you keep_ a part. Independent: all four combinations exist. They overlap when a stored, injected part is typed as an interface (the payment example).
- **Where does dependency injection fit?** DI = a **technique**: receive the part instead of creating it. It produces association/aggregation (not owned) and pays off most when the injected thing is an **interface** (Dependency Inversion). Don't inject parts the class owns.
- **Dependency vs "dependency injection"?** In DI, "dependency" loosely means _anything the class needs_, even stored. As a relationship, dependency means only the brief, not-stored use.
- **Inheritance vs the three?** Different question: IS-A vs HAS-A. Inheritance couples tighter (tied to parent internals, fixed at definition). Prefer HAS-A + interfaces; inherit only for a true, stable IS-A.
- **"Composition" has two meanings:** UML = strong ownership (house → rooms). "Composition over inheritance" = any HAS-A. Injecting a drivetrain into a `Car` is aggregation in UML but "composition" in the second sense.

---

## 5. Python vs Go

||Python|Go|
|---|---|---|
|Composition (owned)|Create inside `__init__`, `_private`|Struct **value** field (lowercase), created inside|
|Aggregation / association|Constructor arg, stored|Pointer or interface field, passed in|
|Inheritance|`class B(A)`|None. Embedding = reuse (**not** subtyping, no overriding)|
|Realization|`ABC` / `Protocol`|Implicit interface|
|Lifecycle|By design (garbage collected)|By design (garbage collected)|

In both languages "dies with the owner" is a **design rule** (and `ON DELETE CASCADE` in a database), not enforced by the language.

---

## 6. Why it matters

- **Constructors:** decides _create inside_ vs _pass in_.
- **Deletes:** owned parts go with the whole (cascade). Not-owned parts must survive (deleting an `Order` must never delete the `Customer`).
- **Interview:** naming relationships shows you thought about ownership: "Lot owns floors and floors own spots (composition). A ticket references a vehicle (association)."

---

## 7. Common mistakes

- Calling a plain string/int field a "relationship".
- Creating a varying part inside the class (`self.method = CreditCard()`): can't swap, can't test.
- Handing out an owned object (`return self._items`): breaks ownership.
- Injecting parts the class should own.
- Using inheritance for reuse when composition fits.
- Spending interview time on aggregation vs association instead of **owned or not**.

---

## 8. Interview questions

1. **Association, aggregation, composition?** Association: stored link between peers. Aggregation: whole-part, parts live independently. Composition: whole-part, whole owns and creates the parts, they die together.
2. **Dependency vs association?** Dependency: used briefly (parameter), not stored. Association: stored in a field.
3. **How do you tell composition from aggregation in code?** Who creates it. Created inside and private → composition. Passed in → aggregation.
4. **Is a plain string field a relationship?** No, an attribute.
5. **Relationship between inheritance and these?** Inheritance is IS-A. The others are HAS-A with increasing ownership. Prefer HAS-A for looser coupling.
6. **Abstraction vs aggregation?** Abstraction: depend on a contract. Aggregation: hold a part you don't own. They combine when a held part is typed as an interface.
7. **What is dependency injection and how does it relate?** Passing collaborators in instead of creating them. It yields association/aggregation and enables abstraction (inject interfaces).
8. **Composition vs encapsulation?** Composition decides who owns the part. Encapsulation ensures only the owner changes it.
9. **Parking lot relationships?** Lot→Floors→Spots: composition. Ticket→Vehicle and Ticket→Spot: association. Lot→PricingStrategy: injected interface.
10. **What would you do with a leaked owned list?** Return a copy or tuple (or expose methods) so the owner keeps control.