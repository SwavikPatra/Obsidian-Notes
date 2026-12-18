---
tags: [ooad, principles, python, interview]
---
# 5. Other Principles

| Principle | One line | Snippet |
|---|---|---|
| DRY | One source of truth per piece of logic | `def with_tax(amount): return amount * GST` |
| YAGNI | Don't build it until needed | Write `GmailSender`; add abstraction when the 2nd provider arrives |
| KISS | Simplest thing that works | `def add(a, b): return a + b` |
| Composition over Inheritance | Has-a beats is-a | `Car(engine)` instead of deep Vehicle chains |
| Law of Demeter | Talk only to direct collaborators | `order.shipping_city()` not `order.customer.address.city` |
| Separation of Concerns | Separate layers (API / logic / DB) | Big-picture version of SRP |
| High Cohesion, Low Coupling | Related things together, few dependencies between classes | Change X, touch few classes |
| Tell, Don't Ask | Object owns its rules | `account.withdraw(amt)` not `if account.balance >= amt` |
| Fail Fast | Raise errors early | `if age < 0: raise ValueError(...)` |
| Least Astonishment | Code behaves as expected | `get_user()` must not delete anything |

Previous: [[Dependency Injection vs Dependency Inversion]] | Next: [[Interview Questions and Order of Application]]
