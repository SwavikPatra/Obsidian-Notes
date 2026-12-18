# Adapter Pattern: Quick Reference

## One-liner

A **structural** pattern. A wrapper that translates one interface into another, so code expecting interface A can use a class that only offers interface B, without changing either.

**Analogy:** a travel plug adapter. The charger and the wall socket stay unchanged; the adapter sits in between.

## Problem

Your app expects every payment provider to look like `gateway.pay(amount_rupees)`, but a third-party SDK offers `sdk.make_charge(paise, currency)`. Different method name, units and arguments. You can't edit the SDK, and you don't want to rewrite your app around it.

## Solution: Adapter

```python
from abc import ABC, abstractmethod

class PaymentGateway(ABC):                      # Target: what YOUR app uses
    @abstractmethod
    def pay(self, amount_rupees): ...

class StripeSDK:                                # Adaptee: third-party, can't change
    def make_charge(self, paise, currency):
        print(f"Charged {paise} {currency}")

class StripeAdapter(PaymentGateway):            # Adapter: speaks YOUR interface
    def __init__(self, sdk):
        self._sdk = sdk                         # holds the incompatible object

    def pay(self, amount_rupees):               # translate the call
        self._sdk.make_charge(int(amount_rupees * 100), "INR")   # rupees -> paise

gateway = StripeAdapter(StripeSDK())            # Client only knows PaymentGateway
gateway.pay(500)                                # Charged 50000 INR
```

## What it translates

```text
Client ──pay(500)──▶ Adapter ──make_charge(50000, "INR")──▶ StripeSDK
```

- Method names (`pay` → `make_charge`)
- Units or data format (rupees → paise)
- Arguments (adds `"INR"`)
- Response shape (e.g. vendor dict → `bool`)
- Errors (vendor exception → your own exception)

## Parts

|Part|Role|Example|
|---|---|---|
|Target|Interface your code expects|`PaymentGateway`|
|Adaptee|Existing, incompatible class|`StripeSDK`|
|Adapter|Implements Target, wraps Adaptee|`StripeAdapter`|
|Client|Uses only the Target|your app code|

## Swapping providers

A new provider with a different API is a new adapter. The client doesn't change.

```python
class RazorpayAdapter(PaymentGateway):
    def __init__(self, client): self._client = client
    def pay(self, amount_rupees):
        self._client.create_order({"amount": amount_rupees * 100})

def checkout(gateway: PaymentGateway):   # works with ANY adapter
    gateway.pay(500)
```

## Translate responses and errors too

An adapter that only renames methods is a toy. A real one also normalizes what comes back, so the client never sees vendor-specific shapes or exceptions.

```python
class StripeAdapter(PaymentGateway):
    def pay(self, amount_rupees) -> bool:
        try:
            result = self._sdk.make_charge(int(amount_rupees * 100), "INR")
        except StripeError as e:                  # vendor-specific exception
            raise PaymentFailed(str(e)) from e    # translate to YOUR domain exception
        return result["status"] == "succeeded"    # vendor dict -> plain bool
```

If the client has `except StripeError` anywhere, the SDK has leaked and the adapter failed its job.

## Go version

```go
type PaymentGateway interface {
    Pay(amountRupees float64) error
}

type StripeAdapter struct{ sdk *StripeSDK }                 // holds the adaptee

func (a StripeAdapter) Pay(amountRupees float64) error {    // satisfies PaymentGateway
    return a.sdk.MakeCharge(int(amountRupees*100), "INR")   // translate
}
```

Go's implicit interfaces make this natural: no `implements` needed.

## Python: ABC vs Protocol

Python has two ways to define the Target. Go's implicit interfaces are closest to `Protocol`.

```python
from typing import Protocol

class PaymentGateway(Protocol):          # structural typing, like a Go interface
    def pay(self, amount_rupees: float) -> bool: ...
# any class with a matching pay() satisfies it, no inheritance needed
```

|Approach|Behavior|
|---|---|
|`ABC` + `@abstractmethod`|Explicit inheritance. Forgetting to implement `pay()` raises `TypeError` at **instantiation**|
|`Protocol`|Structural typing. Checked by type checkers (mypy), not at runtime|
|Plain duck typing|No declared interface at all. Most flexible, least safe|

ABC is the common interview answer. Mention `Protocol` as the Go-style alternative.

## Testing

- Test the **client** by injecting a fake gateway (a small class implementing `PaymentGateway`). No real SDK needed.
- Test the **adapter** by passing a mock SDK and asserting it was called with the translated values (`int(500 * 100)`, `"INR"`).

```python
from unittest.mock import Mock

sdk = Mock()
StripeAdapter(sdk).pay(500)
sdk.make_charge.assert_called_once_with(50000, "INR")   # translation is correct
```

## Real use

Third-party SDKs (payment, SMS, email, cloud storage), legacy code you can't modify, converting data formats (XML service behind a JSON-style interface), making different DB drivers look the same, wrapping different logging libraries behind one interface.

## Remember

- Adapter **changes** the interface. It adds no new behavior.
- Adapter **holds** the adaptee (has-a, delegation). This is the "object adapter" and the one to use. The "class adapter" inherits from the adaptee and is rarer.
- **Composition vs aggregation:** if the adapter creates the adaptee inside `__init__`, it owns it (composition). If the adaptee is created outside and injected, as in the examples above, it is technically **aggregation**. Both are still an object adapter. Injection is preferred: shareable and easy to mock.
- Keep **business logic out** of the adapter. It only translates.
- Don't **leak third-party types or exceptions** out of the adapter, or the app depends on the SDK again.
- If you **control both sides**, just change one of them. No adapter needed.
- If a vendor changes their SDK, you fix **one adapter**.
- Supports Open/Closed: new provider = new adapter.
- Supports Dependency Inversion: the client depends on `PaymentGateway`, not on `StripeSDK`.

## Adapter vs similar patterns

|Pattern|Purpose|
|---|---|
|Adapter|**Changes** the interface so incompatible things fit|
|Decorator|**Keeps** the interface and adds behavior|
|Facade|Gives a **simpler** interface to a complex subsystem|
|Proxy|**Keeps** the interface and controls access (lazy loading, caching, auth)|
|Strategy|Swaps algorithms designed to be interchangeable|

Trick: Adapter _converts_, Decorator _enhances_, Facade _simplifies_, Proxy _guards_.

**Adapter vs Strategy:** both use an interface with swappable implementations. Strategy is designed up front to swap algorithms. Adapter is applied after the fact to make incompatible things fit.

## Advantages

Reuses existing code without modifying it, isolates third-party code, easy provider swapping, supports Open/Closed and Single Responsibility (translation lives in one place), easy to test with a fake adapter.

## Disadvantages

Extra classes and indirection, one adapter per incompatible class, can hide a badly designed interface instead of fixing it, small performance cost from the extra call, and a **lowest-common-denominator risk**: if the Target only exposes what every provider shares, vendor-specific features (e.g. Stripe-only options) can't be used without leaking them.

## Interview questions

1. **What is the Adapter pattern?** A structural pattern that wraps an incompatible class and translates its interface into the one the client expects.
2. **What problem does it solve?** Using an existing or third-party class whose interface doesn't match yours, without modifying either.
3. **Real example?** Wrapping a third-party payment SDK so it matches your `PaymentGateway` interface.
4. **Main components?** Target, Adaptee, Adapter, Client.
5. **Object vs class adapter?** Object adapter holds the adaptee (delegation). Class adapter inherits from it, so it needs multiple inheritance and is rarer.
6. **Is your object adapter composition or aggregation?** If the adaptee is injected from outside, it is aggregation (adapter doesn't own its lifecycle). If the adapter creates it, composition. Both are has-a, so both are object adapters.
7. **Adapter vs Decorator?** Adapter changes the interface. Decorator keeps it and adds behavior.
8. **Adapter vs Facade?** Adapter makes one incompatible thing fit an interface. Facade simplifies a whole subsystem behind one interface.
9. **Adapter vs Proxy vs Strategy?** Proxy keeps the same interface and controls access. Strategy is designed up front to swap algorithms; Adapter is applied after the fact to make things fit.
10. **How does it support Open/Closed?** A new provider is a new adapter. Existing code is untouched.
11. **Why not just add a `pay()` method to the SDK class?** You usually don't own it, and editing it couples your domain to one vendor. The adapter keeps that change in one place.
12. **What if the vendor changes their API?** Only the adapter changes. The client and every other adapter stay untouched.
13. **How do you handle errors?** Catch vendor exceptions in the adapter and raise your own domain exceptions, so clients never depend on SDK types.
14. **How do you test it?** Inject a fake gateway to test the client; pass a mock SDK to the adapter and assert the translated call.
15. **Which SOLID principles does it follow?** Dependency Inversion, Open/Closed, Single Responsibility.
16. **Downsides?** Extra layer and classes, can mask a bad design, lowest-common-denominator interface.
17. **Can you do it without ABC in Python?** Yes: `typing.Protocol` (structural, like Go interfaces) or plain duck typing. ABC gives a `TypeError` at instantiation if a method is missing.
18. **How in Go?** Define an interface, write a struct that holds the third-party client and implements the interface's methods by translating calls.
19. **When not to use it?** When you control both sides (change one directly), or when it would only hide a poor design.

**Answer structure tip:** for open-ended questions, go _problem → how the pattern solves it → trade-off_.