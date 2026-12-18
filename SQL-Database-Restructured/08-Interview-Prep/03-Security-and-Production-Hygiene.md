---
tags:
  - topic/security
  - topic/production-hygiene
  - db/postgresql
---

# Security & Production Database Hygiene

## 1. SQL Injection & Parameterized Queries
- **What It Is:** Untrusted user input concatenated into SQL text alters the query's AST (e.g., `' OR '1'='1`).
- **Defense:**
  1. **Always use parameterized queries / prepared statements** (`$1, $2` in PostgreSQL; `%s` placeholders in drivers)—values are sent separately from query structure and never parsed as SQL.
  2. **Whitelist dynamic identifiers:** Table names, column names, and `ASC`/`DESC` directions cannot be bound as parameters; validate them against an explicit allowlist map in backend code.
  3. **Principle of Least Privilege:** Application DB roles should only have `SELECT, INSERT, UPDATE, DELETE` on application tables—never `SUPERUSER` or `DROP TABLE` privileges.
  4. **Password Storage:** Never store plaintext or fast-hashed (`MD5`/`SHA256`) passwords; use `argon2id` or `bcrypt`.

## 2. Idempotency & Transient Error Retries
- **Why Retries Are Mandatory:** Deadlocks (`40P01`), serialization failures (`40001`), and brief network blips are normal in concurrent databases.
- **Safe Retry Rules:**
  1. Wrap the entire unit of work in a single DB transaction (`BEGIN ... COMMIT`).
  2. Keep non-database side effects (sending emails, charging Stripe, publishing to Kafka) **outside** the uncommitted transaction (use the **Transactional Outbox** pattern when both must succeed together).
  3. Use client-generated **idempotency keys** (`UNIQUE` constraint + `ON CONFLICT DO NOTHING`) so retrying a timed-out request never double-charges or double-inserts.
  4. Apply exponential backoff with jitter (`50ms * 2^attempt + rand`) and cap retries at 3–5 attempts.

## 3. Production Checklist Before Shipping Any Query
- [ ] Does every `WHERE` and `JOIN` predicate use sargable comparisons on indexed columns?
- [ ] Are all foreign key columns indexed in PostgreSQL?
- [ ] Are `SELECT *` and unbounded `LIMIT`/`OFFSET` eliminated from list endpoints?
- [ ] Are multi-step mutations wrapped in short transactions with deterministic lock ordering?
