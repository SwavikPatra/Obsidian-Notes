# Abstraction: Quick Reference

## 1. Definition & mental model

**Abstraction** = expose only what the caller needs (a clear contract) and hide how it is done.

**What vs How:**

- **Without abstraction:** the caller knows _what_ to do **and** _how_ the provider does it (API params, auth tokens, error types).
- **With abstraction:** the caller knows only the contract (`process_payment`). _How_ it runs is left entirely to the implementations.

|Aspect|Tight coupling (no abstraction)|Loose coupling (with abstraction)|
|---|---|---|
|Dependency|High-level module imports a low-level SDK (e.g., Stripe)|High-level module depends on an interface/contract|
|Extensibility|Adding Razorpay means editing the calling service|Adding a provider means a new class, zero changes to the caller|
|Testing|Hard to test without calling the real API|Inject a fake that implements the interface|

Abstraction is not only interfaces. A function name (`sorted()`), a module, or a clean class API are all abstractions. An interface/abstract class is just the most common tool.

---

## 2. Flawed implementation vs true abstraction

**Anti-pattern: tight coupling to a concrete provider.** `OrderService` creates or accepts a `StripeClient` directly. Any provider change, or adding a second provider, forces edits in `OrderService`. This violates **Open/Closed** and **Dependency Inversion**.

**Pattern: contract-driven dependency injection.** Define an interface that states the domain behavior, and inject it into `OrderService`.

### Python

```python
from abc import ABC, abstractmethod

class PaymentError(Exception):                      # domain error: callers never see SDK exceptions
    pass

class PaymentProcessor(ABC):                        # Contract: WHAT
    @abstractmethod
    def process_payment(self, amount_paise: int) -> str:
        """Charge the amount, return a payment id. Raises PaymentError on failure."""

class StripePaymentProcessor(PaymentProcessor):     # Implementation: HOW
    def process_payment(self, amount_paise: int) -> str:
        try:
            print(f"Charging {amount_paise} paise via Stripe API...")   # real: SDK call here
            return "txn_123"
        except StripeSDKError as e:                 # SDK's own exception (illustrative)
            raise PaymentError("Stripe charge failed") from e   # translate + chain

class OrderService:                                 # High-level module
    def __init__(self, processor: PaymentProcessor):
        self._processor = processor                 # depends on the abstraction

    def checkout(self, amount_paise: int) -> str:
        return self._processor.process_payment(amount_paise)

# Wiring (startup code): swapping provider = one line
service = OrderService(StripePaymentProcessor())
```

**Testing benefit, shown:**

```python
class FakeProcessor(PaymentProcessor):
    def __init__(self, fail=False): self.fail = fail
    def process_payment(self, amount_paise):
        if self.fail:
            raise PaymentError("declined")
        return "fake_txn"

service = OrderService(FakeProcessor())             # no network, no Stripe
```

### Go

```go
package order

var ErrPaymentFailed = errors.New("payment failed")

// Contract: defined in the package that USES it, and kept small (one method)
type PaymentProcessor interface {
	ProcessPayment(amountPaise int64) (paymentID string, err error)
}

type OrderService struct {
	processor PaymentProcessor
}

func NewOrderService(p PaymentProcessor) *OrderService {
	return &OrderService{processor: p}
}

func (s *OrderService) Checkout(amountPaise int64) error {
	if _, err := s.processor.ProcessPayment(amountPaise); err != nil {
		return fmt.Errorf("checkout failed: %w", err)
	}
	return nil
}
```

```go
package stripepay

type Processor struct{} // no "implements": satisfies the interface implicitly

func (p *Processor) ProcessPayment(amountPaise int64) (string, error) {
	fmt.Printf("Charging %d paise via Stripe API...\n", amountPaise)
	// real: SDK call; on failure wrap it in your own error
	return "txn_123", nil
}
```

```go
// Test fake: no mocking library needed
type fakeProcessor struct{ err error }

func (f fakeProcessor) ProcessPayment(int64) (string, error) { return "fake", f.err }

svc := order.NewOrderService(fakeProcessor{})
```

**Go idioms:**

- **Define the interface where it's consumed**, not next to the implementation. The implementer doesn't even know the interface exists.
- **Keep interfaces small.** Fewer methods = stronger abstraction.
- **Accept interfaces, return structs.**
- Money as `int64` minor units, not `float64`.

---

## 3. Related terms (often confused)

|Term|What it is|
|---|---|
|**Abstraction**|The idea: hide _how_, expose _what_|
|**Interface / abstract class**|A tool for creating an abstraction|
|**Dependency Inversion (DIP)**|Principle: high-level code depends on abstractions, not concrete low-level classes|
|**Dependency Injection (DI)**|Technique: pass the implementation in (constructor) instead of creating it inside|

Where the concrete class is chosen is the **composition root** (`main`/startup code), or a **Factory** that picks the provider from config. The shape above (many interchangeable implementations behind one interface) is the same shape as the **Strategy** pattern.

---

## 4. The right level of abstraction

```text
[TOO SPECIFIC]  order_service.create_stripe_charge(token, currency)
                ❌ leaks provider details into the caller

[TOO ABSTRACT]  processor.do_work(data)
                ❌ meaningless name, hides intent entirely

[JUST RIGHT]    processor.process_payment(amount)
                ✅ clear domain intent, no implementation details
```

**Leaky abstraction:** the contract looks clean but provider details sneak through anyway:

- A parameter like `stripe_token` in `process_payment`
- The SDK's exception type (`stripe.CardError`) escaping up to `OrderService`
- Behavior that only works for one provider

Fix: translate SDK errors into your own domain errors inside the implementation (`raise PaymentError(...) from e`), and keep provider-specific data inside the implementation.

**Lowest-common-denominator trap:** a feature that exists in only one provider (e.g., a UPI-only option) doesn't fit a shared interface. Either add a separate, focused interface or keep it inside that implementation.

---

## 5. The over-abstraction trap

**Ceremony over value:** don't create an interface for every class (`UserService` interface with one `UserServiceImpl`).

An interface earns its place when:

- There is **real variation** (Stripe/PayPal/Razorpay, S3/GCS/local disk, email/SMS/push).
- It's a **boundary** (external API, DB, clock, filesystem) that you want to replace with a fake in tests.
- It decouples **modules across architectural boundaries**.

Skip it when there is one implementation, it's internal, and nothing needs faking.

**Rules of thumb:**

- Wait for the **second implementation** (or a real testing need) before abstracting. Don't guess the future.
- A **wrong abstraction costs more than a little duplication.** It's easy to add an interface later, and hard to remove one that many callers depend on.
- In Python you can often fake things with duck typing or `unittest.mock`, so you need fewer interfaces than in Go or Java.

---

## 6. Python vs Go

||Python|Go|
|---|---|---|
|Contract|`ABC` + `@abstractmethod`, or `typing.Protocol` (structural, like Go)|`interface` (always structural)|
|Implementing|Subclass the ABC (explicit)|Just have the methods (implicit)|
|Where defined|Usually next to the implementations|In the **consumer** package|
|Failure|Raise a domain exception|Return a domain `error`|
|Fake for tests|Subclass, duck typing, or `unittest.mock`|Small struct implementing the interface|

---

## 7. Checklist

- **Find the variation early:** payment providers, notification channels, storage engines, vehicle types.
- **Depend on abstractions,** and inject them into high-level services.
- **Name methods by intent** (`process_payment`), not by tool (`create_stripe_charge`).
- **Keep interfaces small** and focused on one job.
- **Translate errors** at the boundary so SDK types don't leak.
- **Don't add an interface** for a single internal class with no testing need.
- **Wire concrete classes at startup,** not inside business code.

## 8. Common mistakes

- `OrderService` creating `StripeClient()` inside itself (can't swap or test).
- One-to-one interfaces for everything (`FooService` + `FooServiceImpl`).
- Contract methods that leak provider concepts (tokens, SDK exceptions).
- Huge interfaces with many methods that implementations half-support.
- Returning `bool` and losing the reason for failure. Raise or return a domain error.
- Using `float` for money.

---

## 9. Abstraction vs Encapsulation (classic interview question)

||Abstraction|Encapsulation|
|---|---|---|
|Question it answers|**What** should callers see?|**How** is state protected?|
|Hides|Complexity of how something works|Internal data/state|
|Achieved by|Interfaces, abstract classes, clean APIs|Private/unexported fields, methods that guard invariants|
|Level|Design level|Implementation level|

Example: `process_payment()` hides the payment steps (abstraction). `BankAccount` keeping `balance` private and guarding it in `withdraw()` is encapsulation. They work together.

---

## 10. Interview questions

1. **What is abstraction?** Exposing only what the caller needs through a contract, and hiding how it's implemented.
2. **Abstraction vs encapsulation?** Abstraction hides complexity behind an interface (what to show). Encapsulation hides and protects state (how it's guarded).
3. **Example from a real system?** `OrderService` depends on a `PaymentProcessor` interface, with Stripe, Razorpay and a fake behind it.
4. **How does abstraction help testing?** You inject a fake implementation, so tests need no network or real provider.
5. **Which SOLID principles does it support?** Open/Closed (new provider = new class) and Dependency Inversion (depend on the interface).
6. **Dependency Inversion vs Dependency Injection?** DIP is the principle (depend on abstractions). DI is the technique (pass the implementation in).
7. **What is a leaky abstraction?** A contract that exposes provider details anyway (SDK tokens, SDK exceptions). Fix by translating errors and hiding provider data inside the implementation.
8. **When should you NOT create an interface?** One internal implementation with no variation and no need to fake it. Over-abstraction adds boilerplate.
9. **Where do you define the interface in Go?** In the package that consumes it, and keep it small.
10. **Abstract class vs interface in Python?** `ABC` gives an explicit base to subclass. `Protocol` is structural, so any class with the right methods fits, like Go.