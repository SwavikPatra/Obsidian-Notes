---
tags: [testing, go, integration, interview]
---
# 4. Integration testing patterns

## Definition
Tests that verify your code works with **real dependencies** (database, cache, queue, other services) rather than mocks.

## Unit vs integration vs end-to-end

| | Unit | Integration | E2E |
|---|---|---|---|
| Scope | One function/type | Component + real dependency | Whole system via public entry point |
| Dependencies | Mocked | Real | All real |
| Speed | ms | seconds | slowest |
| Count (pyramid) | Most | Some | Few |

## Typical pattern
1. Start real dependency (Postgres, Redis, Kafka).
2. Run real migrations to set up schema.
3. Seed fixtures.
4. Run real code (real repository, not a mock).
5. Assert on returned values **and** on DB state.
6. Reset state (truncate tables / rollback transaction) so tests stay independent.

## Common patterns and tips
- **Isolation between tests:** `TRUNCATE ... RESTART IDENTITY`, wrap each test in a transaction and roll back, or fresh DB per test.
- **Separate slow tests:**
  `if testing.Short() { t.Skip("integration") }`
  or a build tag: `//go:build integration` and run `go test -tags=integration ./...`
- **Reuse one container across tests** (`TestMain` or testify `suite.SetupSuite`) because startup costs seconds.
- **Don't use SQLite as a stand-in for Postgres.** Behavior differs (types, locking, constraints), which defeats the purpose.
- **For HTTP handlers:** `net/http/httptest` (`httptest.NewRecorder`, `httptest.NewServer`) gives lightweight integration testing without a real network.
- **Tests must be deterministic:** avoid `time.Sleep`; use polling (`assert.Eventually`) or wait strategies.

## Old ways of getting a test DB (and why they hurt)
- **Shared test DB:** tests interfere, flaky.
- **Manual local install:** "works on my machine".
- **Manually running `docker-compose up`:** easy to forget, leaves stale state.

The modern fix is [[05 Testcontainers - Go]].

---
Previous: [[03 Mocking Interfaces]] | Next: [[05 Testcontainers - Go]] | Up: [[00 Go Testing - Index]]
