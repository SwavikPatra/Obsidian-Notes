---
tags: [testing, python, interview, qa]
---
# 6. Quick interview Q&A

Go equivalent: [[06 Interview QA - Go]]

**Q: What is a parametrized test and why is it idiomatic in pytest?**
`@pytest.mark.parametrize` runs one test function over many input/expected rows, each reported as its own test with an id. Less duplication, named cases, easy to extend, individual cases runnable by id. See [[02 Parametrized Tests]].

**Q: What is a fixture? What are fixture scopes?**
A function that provides setup (and teardown after `yield`) injected by argument name. Scopes: function (default), class, module, package, session. Use wide scopes for expensive resources like a DB container.

**Q: `assert` in pytest vs `unittest` assertions?**
pytest uses plain `assert` with assertion rewriting for rich diffs; unittest uses `self.assertEqual` etc. Both run under pytest.

**Q: How do you test that an exception is raised?**
`with pytest.raises(ValueError, match="...")`.

**Q: How do you run one specific test or parametrized case?**
`pytest file.py::test_name` or `pytest "file.py::test_name[case_id]"`, or filter with `-k`.

**Q: How do you test code that depends on a database?**
Unit-level: put the DB behind an injected repository and mock/fake it. Integration-level: run against a real DB (Testcontainers) to test SQL, schema and constraints.

**Q: Mock vs fake vs stub?**
Stub: canned return values. Fake: simplified working implementation (in-memory). Mock: records and verifies interactions.

**Q: Where do you patch?**
Where the name is looked up (used), not where it is defined. See [[03 Mocking]].

**Q: Why use `autospec`?**
A plain `Mock` accepts anything; autospec enforces the real signature and attributes so tests fail when the interface drifts.

**Q: `unittest.mock` vs `pytest-mock` vs `monkeypatch`?**
pytest-mock wraps `unittest.mock` as a fixture with automatic undo. `monkeypatch` only swaps attributes/env vars/dict items and has no call verification.

**Q: Why not mock everything?**
Over-mocking couples tests to implementation, makes refactors break tests, and gives false confidence because mocks can't reveal real DB or network behavior.

**Q: Why Testcontainers over SQLite or a shared test DB?**
Same engine and version as production, isolated per run, no manual setup, reproducible in CI. See [[05 Testcontainers - Python]].

**Q: How do you keep slow integration tests from slowing developers?**
Markers (`-m "not integration"`), session-scoped container, reset data with truncate/rollback, and run the full set in CI.

**Q: How do you run tests in parallel / detect flakiness?**
`pytest -n auto` (pytest-xdist); `pytest-randomly` to shuffle order and expose hidden coupling; `pytest-repeat` / `--lf` to chase flaky tests.

**Q: How do you measure coverage?**
`pytest --cov=pkg --cov-report=term-missing` (pytest-cov). High coverage doesn't guarantee good tests; focus on meaningful assertions.

**Q: What is `conftest.py` for?**
Shared fixtures and hooks available to all tests in that directory tree, without imports. The Python analogue of Go's `TestMain` for shared setup is a session-scoped fixture.

---
Previous: [[05 Testcontainers - Python]] | Up: [[00 Python Testing - Index]]
