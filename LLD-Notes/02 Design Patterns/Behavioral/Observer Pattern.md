---
tags: [design-pattern, behavioral, observer, go, interview]
---
# Observer Design Pattern: Revision Notes

## 1. What is it?

Observer is a **behavioral pattern** that sets up a **one-to-many dependency**: when a **subject** (publisher) changes state or fires an event, all its registered **observers** (subscribers) are notified automatically, without the subject knowing their concrete types.

**Interview pitch:** "Observer establishes a one-to-many dependency between objects. When the subject changes state or triggers an event, every registered observer is notified and updated automatically, and the subject stays loosely coupled to their concrete implementations."

**The problem it solves:** the subject would otherwise call every dependent directly, and each new dependent means editing the subject.

```python
# Without Observer: OrderService knows about every reaction
def mark_paid(self, order):
    self.inventory.deduct(order)       # add a new reaction = edit this method
    self.email.send_receipt(order)
    self.delivery.schedule(order)
```

**Typical uses:** notification systems (email/SMS/Slack), order events (PAID → inventory + receipt + delivery), cache eviction callbacks (`OnEvict`), stock price updates, UI event listeners, metrics and audit logging.

**Core ingredients (any language):**

1. **Observer interface:** one method the subject calls (`on_event`)
2. **Concrete observers:** each reacts in its own way
3. **Subject:** keeps a list of observers and provides `register`, `unregister`, `notify_all`
4. **Client:** wires observers to the subject

---

## 2. Structure

```text
          ┌────────────────────────────────┐
          │     Subject / Publisher        │
          │ ────────────────────────────── │
          │ - observers []Observer         │
          │ + Register(Observer)           │
          │ + Unregister(Observer)         │
          │ + NotifyAll(Payload)           │
          └───────────────┬────────────────┘
                          │ loops and calls OnEvent()
                          ▼
          ┌────────────────────────────────┐
          │      Observer Interface        │
          │ + OnEvent(Payload)             │
          └───────────────┬────────────────┘
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
 ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
 │EmailObserver │ │SlackObserver │ │MetricsObserver│
 └──────────────┘ └──────────────┘ └──────────────┘
```

The subject depends only on the **Observer interface**. Adding WhatsApp notifications means adding a new observer; the subject isn't touched.

---

## 3. Python examples

```python
from abc import ABC, abstractmethod

class Observer(ABC):                          # 1. observer interface
    @abstractmethod
    def on_event(self, event_name, data): ...

class EmailNotifier(Observer):                # 2. concrete observers
    def on_event(self, event_name, data):
        print(f"[EMAIL] {event_name}: {data}")

class MetricsLogger(Observer):
    def on_event(self, event_name, data):
        print(f"[METRICS] recording {event_name}")

class EventDispatcher:                        # 3. subject
    def __init__(self):
        self._observers = []

    def register(self, obs):
        self._observers.append(obs)

    def unregister(self, obs):                # don't forget this
        self._observers.remove(obs)

    def notify_all(self, event_name, data):
        for obs in list(self._observers):     # copy: safe if someone unregisters mid-loop
            try:
                obs.on_event(event_name, data)
            except Exception:
                # one bad observer must not stop the others
                logger.exception("observer failed")

# 4. client wires it up
d = EventDispatcher()
d.register(EmailNotifier())
d.register(MetricsLogger())
d.notify_all("USER_REGISTERED", "user_id_99")
```

**Design notes:**

- Loop over a **copy** of the list, so an observer that unregisters itself during a notification doesn't break the loop.
- Wrap each call in `try/except` so **one failing observer doesn't block the rest** (ties back to the exceptions and logging notes).

### Pythonic shortcut: callables as observers

```python
class EventDispatcher:
    def __init__(self):
        self._handlers = []
    def subscribe(self, fn):                  # any function works
        self._handlers.append(fn)
    def notify_all(self, *args):
        for fn in self._handlers:
            fn(*args)

d = EventDispatcher()
d.subscribe(lambda name, data: print(name, data))
```

Use classes when an observer has state or several methods; use plain functions for simple reactions.

---

## 4. Go examples

Your template, with `Unregister` and thread safety added (the two things interviewers ask about next).

```go
package observer

import (
	"fmt"
	"sync"
)

// 1. Payload
type EventPayload struct {
	EventName string
	Data      any
}

// 2. Observer interface (the contract)
type Observer interface {
	OnEvent(payload EventPayload)
}

// 3. Concrete observers
type EmailNotifier struct{}

func (e *EmailNotifier) OnEvent(p EventPayload) {
	fmt.Printf("[EMAIL] Received '%s' with data: %v\n", p.EventName, p.Data)
}

type MetricsLogger struct{}

func (m *MetricsLogger) OnEvent(p EventPayload) {
	fmt.Printf("[METRICS] Recording '%s'\n", p.EventName)
}

// 4. Subject / Publisher
type EventDispatcher struct {
	mu        sync.RWMutex // guards observers
	observers []Observer
}

func (d *EventDispatcher) Register(o Observer) {
	d.mu.Lock()
	defer d.mu.Unlock()
	d.observers = append(d.observers, o)
}

func (d *EventDispatcher) Unregister(o Observer) {
	d.mu.Lock()
	defer d.mu.Unlock()
	for i, obs := range d.observers {
		if obs == o { // compares the pointers
			d.observers = append(d.observers[:i], d.observers[i+1:]...)
			return
		}
	}
}

func (d *EventDispatcher) NotifyAll(p EventPayload) {
	d.mu.RLock()
	snapshot := make([]Observer, len(d.observers)) // copy under the lock
	copy(snapshot, d.observers)
	d.mu.RUnlock()

	for _, obs := range snapshot { // call observers OUTSIDE the lock
		obs.OnEvent(p)
	}
}
```

```go
func main() {
	dispatcher := &observer.EventDispatcher{}

	dispatcher.Register(&observer.EmailNotifier{})
	dispatcher.Register(&observer.MetricsLogger{})

	dispatcher.NotifyAll(observer.EventPayload{
		EventName: "USER_REGISTERED",
		Data:      "user_id_99",
	})
}
```

**Go notes:**

- **Why snapshot then release the lock:** if an observer calls `Register`/`Unregister` inside `OnEvent` while we still hold the lock, it deadlocks. Calling observers outside the lock avoids that and keeps a slow observer from blocking registrations.
- A **panic** in one observer would crash the loop. Add `defer recover()` around each call if observers aren't trusted.
- **Go-idiomatic alternative:** a **channel per subscriber** (or one broadcast goroutine) so slow observers don't block the publisher.

### Async variant in Go (don't let slow observers block)

```go
for _, obs := range snapshot {
	go obs.OnEvent(p) // each observer runs in its own goroutine
}
// Trade-off: no ordering guarantee, and you need a sync.WaitGroup if you must wait
```

---

## 5. Python vs Go

||Python|Go|
|---|---|---|
|Observer type|ABC (or any callable)|`interface` (satisfied implicitly)|
|Subject holds|`list` of observers|`slice` of observers|
|Unregister|`list.remove(obs)`|Loop and re-slice (compares pointers)|
|Notify safely|Iterate over a copy + `try/except`|Snapshot under lock, call outside it|
|Thread safety|`threading.Lock`|`sync.RWMutex`|
|Async|`threading` / `asyncio` tasks|goroutines or channels|

---

## 6. When to use in LLD interviews

- **Cache LLD:** notify listeners when an item is evicted or expires (`OnEvict`).
- **Notification system:** dispatch alerts over Email, SMS, or Slack based on user preferences.
- **Order management:** when an order becomes PAID, trigger inventory deduction, email receipt, and delivery scheduling.
- **Stock / price tracker:** notify all watchers when a price changes.
- **Parking lot:** notify display boards when the available-spot count changes.

---

## 7. Things to remember

- Observer = **one subject, many observers, subject only knows the interface**.
- The subject must offer **register, unregister, notify**. Forgetting `unregister` is the most common gap.
- **Notify over a copy/snapshot** of the observers, so changes during notification don't break the loop.
- **Isolate failures:** one failing observer should not stop the others (`try/except` in Python, `recover` in Go).
- **Thread safety:** guard the observer list with a lock, and call observers **outside** the lock to avoid deadlocks.
- **Push vs pull:** _push_ sends the data in the notification (`on_event(data)`). _Pull_ sends just a signal and the observer asks the subject for what it needs. Push is simpler, pull is flexible.
- **Sync vs async:** by default notifications are **synchronous**, so a slow observer slows the publisher. Use goroutines/threads/queues if that matters.
- **Notification order** is usually not guaranteed. Observers shouldn't depend on running in a particular order.
- **Memory leak ("lapsed listener"):** a subject holds a reference to every observer, so an observer that is never unregistered is never garbage collected. In Python, `weakref` can help.
- **Observer vs Pub/Sub:** in Observer the subject holds observers directly (same process, direct calls). In Pub/Sub a **broker** sits in between (Kafka, Redis, RabbitMQ), so publishers and subscribers don't know each other at all.
- **Observer vs State:** Observer notifies _others_ about a change. State changes _the object's own behavior_ because of its state.
- **Open/Closed:** add a channel (WhatsApp) by adding a new observer struct, with zero changes to the dispatcher.
- **Single Responsibility:** the core service does its main job. Logging, auditing, and alerting live in observers.
- Watch for **cascading updates**: observer A triggers an event that notifies B, which triggers A again (infinite loop).

---

## 8. Advantages

- **Loose coupling:** the subject knows only the Observer interface.
- **Open/Closed:** new observers need no change to the subject.
- **Dynamic:** observers can be added or removed at runtime.
- **Broadcast:** one event reaches any number of listeners.
- **Separation of concerns:** side effects (email, metrics, audit) live outside core logic.
- **Easy to test:** test observers and the subject separately, using a fake observer to verify notifications.

## 9. Disadvantages

- **Unpredictable order** of notifications.
- **Memory leaks** if observers aren't unregistered (lapsed listener problem).
- **Hard to debug:** the flow of control is implicit, and it's not obvious who reacts to an event.
- **Performance:** many observers, or slow ones, slow down a synchronous publisher.
- **Failure handling is on you:** one exception can break the notification loop unless handled.
- **Cascading or circular updates** can cause infinite loops.
- **Concurrency issues** (races, deadlocks) if the observer list isn't protected.

---

## 10. Interview questions (1 YOE level)

**1. What is the Observer pattern?** A behavioral pattern with a one-to-many dependency: when a subject's state changes or an event fires, all registered observers are notified automatically without the subject being coupled to their concrete types.

**2. What problem does it solve?** It stops the subject from calling every dependent directly. New reactions can be added by registering a new observer instead of editing the subject.

**3. Give a real-world example.** Order PAID → inventory deduction, email receipt, and delivery scheduling. Others: notification systems, cache `OnEvict` callbacks, stock price watchers, UI event listeners.

**4. What are the main components?** The Observer interface, concrete observers, the subject with register/unregister/notify, and the client that wires them up.

**5. How does Observer support the Open/Closed Principle?** A new observer (e.g., WhatsApp) is a new class implementing the interface. `EventDispatcher` doesn't change.

**6. What's the difference between push and pull models?** Push sends the data inside the notification. Pull sends only a signal and the observer queries the subject for what it needs. Push is simpler, pull avoids sending data observers don't use.

**7. What happens if one observer throws an error?** In a simple loop, the remaining observers never run. So wrap each call in `try/except` (Python) or `recover` (Go), and log the failure.

**8. Is your Observer thread-safe? How do you make it so?** Not by default. Guard the observer list with a lock (`threading.Lock` / `sync.RWMutex`), take a snapshot of the list under the lock, and call observers outside the lock to avoid deadlocks.

**9. What's the difference between Observer and Pub/Sub?** In Observer, the subject holds its observers directly and calls them in the same process. In Pub/Sub, a message broker sits between publishers and subscribers, so they never know each other and can run in different processes or services.

**10. What are the drawbacks of Observer?** Unpredictable notification order, memory leaks from observers that are never unregistered, hard-to-trace control flow, slow synchronous observers blocking the publisher, and possible cascading updates.

**Bonus follow-ups:**

- Why should you iterate over a copy of the observer list?
- How would you make notifications asynchronous in Go? What do you lose? (ordering, easy error handling)
- How would you use Observer in an LRU cache design for `OnEvict`?
- How does Observer relate to State? (an order's state change can fire events that observers react to)
- What is the lapsed listener problem?