# Builder Pattern: Quick Reference

## One-liner

Builds a complex object step by step through readable steps. `build()` validates everything and creates the final object, so it's never half-built.

## Problem

```python
Pizza("large", True, False, True, False, True)   # what do these mean? easy to mix up
```

Many optional fields give unreadable constructors, no place for validation, and half-built objects.

## Solution: Builder

```python
class Pizza:                                  # product
    def __init__(self, size, toppings, extra_cheese):
        self.size, self.toppings, self.extra_cheese = size, toppings, extra_cheese

class PizzaBuilder:                           # builder (scratchpad)
    def __init__(self):
        self._size = "medium"                 # defaults
        self._toppings = []
        self._extra_cheese = False

    def size(self, s):
        self._size = s
        return self                           # return self -> chaining

    def add_topping(self, t):
        self._toppings.append(t)
        return self

    def extra_cheese(self):
        self._extra_cheese = True
        return self

    def build(self):                          # creates the product
        if not self._toppings:
            raise ValueError("need at least one topping")   # validate here
        return Pizza(self._size, list(self._toppings), self._extra_cheese)  # copy list

pizza = PizzaBuilder().size("large").add_topping("corn").extra_cheese().build()
```

## How it works

- Steps only record choices on the **builder**, nothing is created yet.
- Each step does `return self`, so the next call chains on the same builder.
- `build()` returns the **product**, which ends the chain.

## Go version

```go
func (b *PizzaBuilder) Size(s string) *PizzaBuilder { b.size = s; return b }   // chain
func (b *PizzaBuilder) Build() (*Pizza, error) {                               // value + error
    if len(b.toppings) == 0 {
        return nil, errors.New("need at least one topping")
    }
    return &Pizza{Size: b.size, Toppings: b.toppings}, nil
}
```

Go idiom: **functional options** (`NewPizza(WithSize("large"))`) is often used instead.

## Director (optional)

Stores ready-made recipes, so callers don't repeat the steps:

```python
def margherita(builder):
    return builder.size("medium").add_topping("basil").extra_cheese().build()
```

## Real use (web app)

Search/filter API: call builder steps **conditionally** for whichever filters the frontend sent, then `build()` the query.

```python
b = UserQueryBuilder()
if city:    b.with_city(city)
if min_age: b.with_min_age(min_age)
sql, params = b.build()
```

Different APIs: same builder with different steps, or a different builder per object type.

## Remember

- Builder = scratchpad. Product is created only in `build()`.
- Validate in `build()`, copy lists/dicts there.
- Forgetting `return self` breaks the chain (`NoneType` error).
- Don't reuse one builder for two products without resetting it.
- Python often doesn't need it (dataclass + kwargs). Skip it for objects with 2 or 3 fields.
- **Factory** picks which type. **Builder** builds one complex object in steps.

## Advantages

Readable construction, handles many optional fields, validation in one place, no half-built objects, conditional steps.

## Disadvantages

Extra class per product, over-engineering for simple objects, errors only show at `build()`, builder state can leak if reused.

## Interview questions

1. **What is Builder?** Builds a complex object step by step; `build()` creates the final object.
2. **What problem does it solve?** Telescoping constructors, unreadable arguments, no validation point.
3. **How does chaining work?** Each step returns `self`; `build()` returns the product.
4. **Why validate in `build()`?** Cross-field rules need all steps done first.
5. **Why copy lists in `build()`?** Otherwise the product and builder share state.
6. **What is a Director?** Optional; stores common recipes. A plain function can do it.
7. **Builder vs Factory?** Factory picks which type. Builder builds one complex object in steps.
8. **Is it always needed in Python?** No. Dataclass or kwargs often enough.
9. **Go equivalent?** Functional options, or `Build() (*T, error)`.
10. **Real example?** Query builder for a search API (Django ORM `.filter()` chain).