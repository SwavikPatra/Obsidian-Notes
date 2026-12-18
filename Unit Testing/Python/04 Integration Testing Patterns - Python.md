---
tags: [testing, python, integration, interview]
---
# 4. Integration testing patterns

Go equivalent: [[04 Integration Testing Patterns - Go]]

## Definition
Tests that verify your code works with **real dependencies** (database, cache, queue, other services) rather than mocks.

## Unit vs integration vs end-to-end

| | Unit | Integration | E2E |
|---|---|---|---|
| Scope | One function/class | Component + real dependency | Whole system via public entry point |
| Dependencies | Mocked | Real | All real |
| Speed | ms | seconds | slowest |
| Count (pyramid) | Most | Some | Few |

## Typical pattern
1. Start real dependency (Postgres, Redis, Kafka).
2. Run real migrations (Alembic, Django migrations) to set up schema.
3. Seed fixtures.
4. Run real code (real repository, not a mock).
5. Assert on returned values **and** on DB state.
6. Reset state (truncate tables / rollback transaction) so tests stay independent.

## Common patterns and tips
- **Isolation between tests:** wrap each test in a transaction and roll back, or `TRUNCATE ... RESTART IDENTITY`, or fresh DB per test.
- **Separate slow tests:** mark them and select by marker.
```python
@pytest.mark.integration
def test_repo_roundtrip(db): ...
```
```bash
pytest -m "not integration"     # fast loop
pytest -m integration           # CI
```
Register the marker in config to avoid warnings: `markers = ["integration: needs Docker"]`.
- **Reuse one container across tests** with a `scope="session"` fixture because startup costs seconds.
- **Don't use SQLite as a stand-in for Postgres.** Behavior differs (types, locking, constraints), which defeats the purpose.
- **For web apps:** FastAPI/Starlette `TestClient`, Flask `app.test_client()`, Django `Client` give lightweight integration tests without a real network.
- **Tests must be deterministic:** avoid `time.sleep`; poll with a timeout (e.g. `tenacity` or a small helper) or use wait strategies.
- Django: `pytest-django` with `@pytest.mark.django_db` wraps tests in a rolled-back transaction.

## Old ways of getting a test DB (and why they hurt)
- **Shared test DB:** tests interfere, flaky.
- **Manual local install:** "works on my machine".
- **Manually running `docker compose up`:** easy to forget, leaves stale state.

The modern fix is [[05 Testcontainers - Python]].

---
Previous: [[03 Mocking]] | Next: [[05 Testcontainers - Python]] | Up: [[00 Python Testing - Index]]
