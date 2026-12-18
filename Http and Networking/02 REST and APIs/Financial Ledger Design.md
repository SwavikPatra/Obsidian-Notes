# Financial Ledger Design

Part of [[00 Index]] · Previous: [[API Idempotency and Redis Middleware]]

*From: RESTful APIs, HTTP, & API Idempotency Cheat Sheet*

## Financial Ledger Design

- **Immutable Double-Entry Ledger:** Never use `UPDATE accounts SET balance = balance - X`. Store an append-only log of balanced DEBIT and CREDIT rows.
- **Balance Calculation:** Derived state: `sum(Credits) - sum(Debits)`.
- **Scale Optimization:** Use cached snapshots (Account Balance Snapshots + Sum of entries since last snapshot) to avoid scanning millions of rows on read.

See also: [[API Idempotency and Redis Middleware]]
