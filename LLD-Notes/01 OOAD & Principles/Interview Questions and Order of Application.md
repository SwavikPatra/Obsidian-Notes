---
tags: [ooad, interview, python]
---
# 6. Common Interview Questions (short answers)
- **SRP vs SoC?** SRP is per class; SoC is per layer or module.
- **Inheritance vs composition?** Prefer composition; use inheritance only for true is-a.
- **Why DI?** Easy to swap implementations and easy to test with fakes.
- **DRY vs YAGNI conflict?** Dedupe only real repetition (around the 3rd copy). Premature abstraction is worse than duplication.
- **How do you spot an LSP violation?** Subclass throws, ignores, or changes the parent's contract.
- **Is DI a design pattern?** It's a technique. Strategy is the related GoF pattern.

# 7. Practical Order of Application
KISS + YAGNI first -> DRY when repetition is real -> SOLID (S and D first) when change starts to hurt.

Previous: [[Other Principles]] | Next: [[LLD-Notes/01 OOAD & Principles/Class Relationships]]
