---
tags: [testing, index]
---
# Unit Testing

Revision notes for testing, organized by language.

## Go
Start here: [[00 Go Testing - Index]]

## Python
Start here: [[00 Python Testing - Index]]

## Go vs Python at a glance

| Concept | Go | Python |
|---|---|---|
| Test discovery | `*_test.go`, `TestXxx(t *testing.T)` | `test_*.py`, `test_xxx()` |
| Assertions | `if got != want { t.Errorf(...) }`, testify | plain `assert`, `pytest.raises` |
| Table tests | slice of structs + `t.Run` | `@pytest.mark.parametrize` |
| Setup / teardown | `t.Cleanup`, `TestMain` | fixtures (`yield`), `conftest.py` |
| Mocking | hand-written fake, testify/mock, gomock | hand-written fake, `unittest.mock`, pytest-mock |
| Skip slow tests | `testing.Short()`, build tags | markers (`-m "not integration"`) |
| Race / parallel | `-race`, `t.Parallel()` | pytest-xdist (`-n auto`) |
| Real dependencies | Testcontainers (testcontainers-go) | Testcontainers (testcontainers-python) |
