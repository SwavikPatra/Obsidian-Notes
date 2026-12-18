---
tags: [testing, python, pytest, interview]
---
# 1. Python testing conventions (pytest)

Go equivalent: [[01 Go Testing Package Conventions]]

## File and function rules
- Test files: `test_*.py` or `*_test.py`.
- Test functions: `def test_xxx():`. Must start with `test`.
- Test classes: `class TestXxx:` with no `__init__`. Methods start with `test`.
- Plain `assert` statements. pytest rewrites them to show detailed diffs on failure.
- `conftest.py`: shared fixtures and hooks, picked up automatically by pytest for that directory and below.
- `unittest.TestCase` classes are also discovered and run by pytest.
- Config lives in `pyproject.toml`, `pytest.ini` or `tox.ini` (`testpaths`, `markers`, `addopts`).

## Running tests
```bash
pytest                          # discover and run all
pytest -v                       # verbose
pytest tests/test_calc.py       # one file
pytest tests/test_calc.py::test_add          # one test
pytest "tests/test_calc.py::test_divide[by_zero]"   # one parametrized case
pytest -k "add and not slow"    # expression filter on names
pytest -m integration           # run by marker
pytest -x                       # stop at first failure
pytest --lf                     # re-run last failed
pytest -s                       # show print output (no capture)
pytest --durations=10           # slowest tests
pytest --cov=mypkg --cov-report=html   # coverage (pytest-cov)
pytest -n auto                  # parallel (pytest-xdist)
```

## Key building blocks

| Feature | Behavior |
|---|---|
| `assert x == y` | Plain assert, rich failure diff |
| `pytest.raises(Err)` | Assert an exception is raised (`as exc` to inspect, `match=` for regex) |
| `pytest.approx(x)` | Float comparison with tolerance |
| `@pytest.fixture` | Setup/teardown and dependency injection by argument name |
| `yield` in fixture | Code after `yield` is teardown |
| `tmp_path` | Temp dir (`pathlib.Path`) per test |
| `monkeypatch` | Set env vars, attributes, dict items; undone after test |
| `capsys` / `caplog` | Capture stdout/stderr and log records |
| `@pytest.mark.skip` / `skipif` | Skip tests |
| `@pytest.mark.xfail` | Expected failure |
| `@pytest.mark.parametrize` | Run one test with many inputs, see [[02 Parametrized Tests]] |

## Fixtures
```python
import pytest

@pytest.fixture
def server():
    s = Server()
    yield s          # test runs here
    s.close()        # teardown
```
- **Scopes:** `function` (default), `class`, `module`, `package`, `session`. Wider scope = created once and shared (use for expensive setup like a DB container).
- Fixtures can depend on other fixtures by naming them as arguments.
- `autouse=True` applies a fixture to every test without requesting it.

## Gotchas worth remembering
- Test module names must be unique across directories unless packages have `__init__.py` (or use `--import-mode=importlib`).
- Fixtures with a wider scope cannot depend on a narrower-scope fixture.
- Never compare floats with `==`; use `pytest.approx`.
- Mutable state shared by session/module fixtures leaks between tests; reset it.
- Message convention: let pytest's assert rewriting do the work, add a message only when it helps: `assert got == want, f"add(2, 3) = {got}, want {want}"`.

```python
def test_add():
    assert add(2, 3) == 5
```

---
Next: [[02 Parametrized Tests]] | Up: [[00 Python Testing - Index]]
