---
tags: [ooad, uml, python, interview]
---
# Class Relationships: Quick Reference

## 1. Association vs Aggregation vs Composition
Three levels of "how tightly are two classes bound?"

| Type | Meaning | Part survives without whole? |
|---|---|---|
| Association | "knows / uses", no ownership | n/a |
| Aggregation | has-a, weak ownership | Yes |
| Composition | has-a, strong ownership | No |

```python
# Association: both independent, one uses the other
doctor.treat(patient)

# Aggregation: parts passed in from outside, they outlive the Team
class Team:
    def __init__(self, players):
        self.players = players

# Composition: whole creates and owns parts, they die with the Order
class Order:
    def __init__(self):
        self.items = []
```

**Test:** "If I delete the whole, what happens to the part?"
- Part survives -> aggregation
- Part dies -> composition

Code clue (rule of thumb, not a law): part passed in -> usually aggregation. Part created inside -> usually composition.

## 2. Inheritance (is-a) vs Composition (has-a)
```python
# Inheritance: a Dog IS an Animal
class Dog(Animal): ...

# Composition: a Car HAS an Engine
class Car:
    def __init__(self, engine):
        self.engine = engine   # swap PetrolEngine / ElectricEngine
```

**Test:** say it out loud. "Dog is an Animal" sounds right (inheritance). "Car is an Engine" sounds wrong, so use composition.

| | Inheritance | Composition |
|---|---|---|
| Relationship | is-a | has-a |
| Coupling | Tight | Loose |
| Changing behavior | New subclass | Swap the part |
| Risk | Deep chains, Liskov violations | Few |

Inheritance is fine when it's a true is-a, shallow (1-2 levels), and the child can fully replace the parent (Liskov).

## 3. Making relationships extensible
- Depend on abstractions, not concrete classes (Dependency Inversion).
- Prefer composition over inheritance.
- Keep inheritance shallow and honest.
- Prefer one-directional links so either side can change freely.

```python
# Extensible: Report works with any exporter
class Report:
    def export(self, exporter):
        exporter.export(self)
```

## Interview one-liners
- **Aggregation vs Composition?** Both are has-a. In aggregation the part can exist without the whole (Team and Player). In composition the part's lifetime depends on the whole (Order and Items).
- **Inheritance vs Composition?** Inheritance is is-a and tightly coupled. Composition is has-a and more flexible, so prefer it unless it's a true specialization.
- **What is an extensible design?** Classes connected through abstractions and composition, so new behavior means new classes, not edits to existing ones.

Related: [[SOLID]], [[Other Principles]]

Previous: [[Interview Questions and Order of Application]]
