# Saga Pattern

## What
- A way to run a multi-step operation across several services when one big database transaction isn't possible.
- Breaks the work into a chain of small **local transactions**.
- Each step has an **undo action** (a *compensating transaction*) that runs if a later step fails.
- Example: book flight, then hotel, then cab. If the cab fails, cancel the hotel, then cancel the flight.

## Why
- Once each service owns its own database, a single `BEGIN ... COMMIT` can't span them all.
- A saga replaces the rollback with explicit undo steps.

## Two Flavors
- **Orchestration:** a central coordinator tells each service what to do next and triggers the undos on failure. Easier to follow and debug.
- **Choreography:** services react to each other's events, with no boss. Simple at first, but gets tangled as steps grow.

## Short Code (Orchestration)

```python
def book_trip(trip):
    # each step = (do, undo). Undo is the compensating transaction
    steps = [
        (book_flight, cancel_flight),
        (book_hotel,  cancel_hotel),
        (book_cab,    cancel_cab),
    ]
    done = []  # undos for steps that already succeeded

    try:
        for do, undo in steps:
            do(trip)            # local transaction in one service
            done.append(undo)   # remember how to reverse it
    except Exception:
        for undo in reversed(done):  # last booked, first cancelled
            undo(trip)
        raise
```

- The failed step itself is not undone, because it never succeeded.
- Real sagas **persist their state** (DB table or event log) after each step, so a crash doesn't make the orchestrator forget what to undo.

## Why Undos Run in Reverse Order
- Later steps often depend on earlier ones, so unwind last in, first out (like a stack).
- Analogy: take off shoes before socks.
- Every undo then runs while the things it depends on still exist.

## What If an Undo Fails?
- Retry until it succeeds (with backoff between attempts).
- If it still fails after many tries, park it in a **dead-letter queue** and alert a human.

## Idempotency
- Running the same undo twice must have the same effect as running it once.
- Needed because retries happen, and a timeout leaves you unsure whether the undo ran.
- Trick: an **idempotency key**, a unique ID sent with the request so the service can recognize a repeat.

```python
def cancel_hotel(trip):
    key = f"cancel-hotel-{trip.id}"      # same key on every retry
    if already_processed(key):           # service has seen this request
        return                           # no-op, safe to call again
    hotel_api.cancel(trip.hotel_id)
    mark_processed(key)                  # in real life, do both atomically
```

## The Catch
- Sagas give **eventual consistency**, not instant. For a brief moment the flight can be booked while the hotel isn't, and the design must tolerate that.

## Memory Chain
saga -> undos can fail -> retry -> undos must be idempotent -> idempotency keys

## Look Up Later
- **Two-phase commit (2PC):** the older distributed transaction approach that sagas largely replaced (interview-relevant).
- **Temporal / AWS Step Functions:** workflow engines that handle persistence and retries for you.