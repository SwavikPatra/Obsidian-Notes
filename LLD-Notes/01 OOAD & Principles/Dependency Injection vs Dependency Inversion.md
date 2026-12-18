---
tags: [ooad, solid, di, python, interview]
---
# 4. Dependency Injection vs Dependency Inversion

| | Type | Meaning |
|---|---|---|
| Dependency Inversion | Principle (SOLID "D") | Depend on `Sender`, not `GmailSender` |
| Dependency Injection | Technique | Pass dependencies in from outside |

```python
# Production (in main.py, the "composition root")
service = NotificationService(GmailSender())

# Test: a fake records messages, no network
class FakeSender:
    def __init__(self): self.sent = []
    def send(self, msg): self.sent.append(msg)
```

- Constructor injection is the default form. No framework needed.
- Python: ABC = explicit (inherit). Protocol = implicit like Go (has `send()` = is a Sender).
- DI is not a GoF pattern. The swappable-behavior shape is the Strategy pattern; DI is how you plug it in.

Related: [[SOLID]], [[Strategy Pattern]], [[Factory vs Strategy and Combining Them]]

Previous: [[SOLID]] | Next: [[Other Principles]]
