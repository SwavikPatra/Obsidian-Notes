# API Idempotency and Redis Middleware

Part of [[00 Index]] · Previous: [[RESTful APIs and HTTP]] · Next: [[Financial Ledger Design]]

_From: RESTful APIs, HTTP, & API Idempotency Cheat Sheet_

## API Idempotency & Redis Middleware Pattern

**Definition:** Executing an operation N times yields the exact same system state as executing it 1 time.

**Why It Matters:** Network drops and client retries cause duplicate requests. Idempotency guarantees exact-once execution semantics.

### Generating the Key

- **Random (client-generated):** UUID created **once per logical operation**, resent unchanged on every retry. Classic bug: generating a fresh UUID inside the retry loop (protects nothing).
- **Deterministic:** derived from business data, e.g. `cancel-hotel-{trip_id}`. Same operation always gives the same key, survives crashes with nothing stored.
- **Lifetime = lifetime of the intent, not the page.** New deliberate payment = new key. Retry or double-click = same key.
- Memory-only key is lost on refresh, so the retry looks like a new payment (double charge). Persist in `localStorage` until a final state (success or definite failure), then clear.
- **Better:** server creates an order/checkout ID before the pay step and uses it as the key. Survives refresh, closed tabs, device switch.

### Redis Middleware Workflow

1. Client sends `POST /pay` with `Idempotency-Key: TXN_123`.
2. Middleware intercepts request and attempts atomic lock in Redis: `SET idempotency:TXN_123 "PROCESSING" NX EX 30`
    - Check-then-set as two steps is a race (double-click: both see "no key"). `NX` makes it one indivisible step.
3. **If Lock Fails (Key Exists):**
    - Status is `"PROCESSING"` -> Return **409 Conflict** (Duplicate in-flight request).
    - Status is `"DONE"` -> Return cached response immediately (`X-Cache-Hit: true`), short-circuiting DB logic.
    - Same key with a _different_ payload -> reject (client bug).
4. **If Lock Succeeds:**
    - Run handler, capture response using a custom `http.ResponseWriter` recorder wrapper.
    - **Overwrite** the key with the result (never delete-then-set): `SET idempotency:TXN_123 <cached_response_json> EX 86400` ("DONE"). No gap where the key is missing.
    - Delete the key only on a **definite failure** (e.g. validation error, provider declined) so the client can retry immediately. A timeout or 5xx after calling the provider is _unknown_, not failed, so do not delete.
5. Keys expire (TTL, often 24h), so retries must land inside that window.

### Crash Windows (Server Dies Mid-Payment)

**Rule:** "in progress with no result" means **unknown**, never **failed**. Assuming failure and re-charging = double charge.

- **Died after charging, before recording:** retry finds no result. Re-call the provider with the **same key**, it returns the original charge instead of charging again.
- **Died before marking `DONE` in cache:** same fix. Provider is the one that knows if money moved.
- **Defenses, in layers:**
    1. Pass the same idempotency key to the payment provider (Stripe-style APIs accept one). This is the real safety net.
    2. Durable DB is the source of truth, Redis is a fast shortcut. Write a `pending` row **before** calling the provider so a crash always leaves a trace. After restart, resolve `pending` rows with the provider and refill the cache.
    3. **Webhooks:** provider notifies "charge succeeded", so you can mark it done on your own.
    4. **Reconciliation job:** scans for rows stuck in `pending` too long and asks the provider what happened.
- **Why the DB alone is not enough:** DB and provider are two systems, no single transaction covers both. Crash in the gap between them = money moved, no DB record. This is the **dual-write problem** (outbox pattern exists for it, interview-relevant).

### Real-World Example (PhonePe / UPI)

- **App to PhonePe Backend:** PhonePe uses internal `Idempotency-Key` HTTP middleware to prevent double debits on mobile network retries.
- **PhonePe Backend to NPCI:** PhonePe maps its request to NPCI protocol fields (TxnID / RRN). NPCI rejects duplicate TxnIDs across banks.
- **Network Failure Mid-Flight:** Money debited from user but not credited to vendor creates a `PENDING` state. Idempotency prevents retries from debiting twice, while asynchronous reconciliation jobs (or Saga compensating transactions) auto-reverse the funds back to the user.

### Idempotency in Sagas

- Undo steps (compensating transactions) can fail and get retried, so they must be idempotent too.
- Retry the undo until it succeeds (with backoff). If it keeps failing, park it in a dead-letter queue and alert a human.
- Use a key per undo, e.g. `cancel-hotel-{trip_id}`, and no-op if already processed.

See also: [[Financial Ledger Design]], [[RESTful APIs and HTTP]]