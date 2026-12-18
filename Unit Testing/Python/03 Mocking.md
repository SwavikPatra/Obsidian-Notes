---
tags: [testing, python, mocking, interview]
---
# 3. Mocking

Go equivalent: [[03 Mocking Interfaces]]

## Why mock
Isolate the unit under test from slow or external dependencies (DB, HTTP, email). Inject the dependency (constructor argument) so a test can pass a fake or mock. In Python, a `typing.Protocol` or ABC can play the role of a Go interface, but duck typing means it is optional.

```python
class UserRepo(Protocol):
    def find(self, user_id: int) -> User | None: ...

class Service:
    def __init__(self, repo: UserRepo):
        self.repo = repo

    def get_user_name(self, user_id: int) -> str:
        user = self.repo.find(user_id)
        if user is None:
            raise UserNotFound(user_id)
        return user.name
```

## Option A: hand-written fake (no library)
Often the simplest and most readable.
```python
class FakeRepo:
    def __init__(self, users):
        self.users = users

    def find(self, user_id):
        return self.users.get(user_id)
```

## Option B: unittest.mock (standard library)
```python
from unittest.mock import Mock, create_autospec

def test_get_user_name():
    repo = create_autospec(UserRepo, instance=True)
    repo.find.return_value = User(name="Asha")

    assert Service(repo).get_user_name(42) == "Asha"
    repo.find.assert_called_once_with(42)
```
Useful: `Mock`, `MagicMock`, `return_value`, `side_effect` (exception or sequence or function), `assert_called_once_with`, `assert_not_called`, `call_args`, `call_count`, `mock.ANY`.

## Option C: patch and pytest-mock
`patch` replaces a name during a test.
```python
from unittest.mock import patch

def test_send_email_failure():
    with patch("myapp.service.smtp_client.send") as send:
        send.side_effect = TimeoutError
        ...
```
pytest-mock gives the same thing as a fixture with automatic undo:
```python
def test_get_user_name(mocker):
    repo = mocker.Mock()
    repo.find.return_value = User(name="Asha")
    ...
    mocker.patch("myapp.service.requests.get", return_value=resp)
```

## Mock vs patch vs monkeypatch

| | `unittest.mock` / `patch` | pytest `monkeypatch` |
|---|---|---|
| Purpose | Mock objects with call verification | Temporarily set attributes, env vars, dict items |
| Call verification | Yes (`assert_called_*`) | No |
| Undo | Context manager / decorator exit | Automatic at test end |

## Mocking interview points
- **Patch where it is used, not where it is defined.** If `myapp/service.py` does `from requests import get`, patch `myapp.service.get`, not `requests.get`.
- **Use `autospec=True` / `create_autospec`.** A plain `Mock` accepts any attribute or call, so typos and wrong signatures pass silently. Autospec fails like the real object would.
- **Mock vs stub vs fake:** stub returns canned answers; fake is a working simplified implementation (in-memory repo); mock also verifies how it was called.
- **Don't over-mock:** asserting on every internal call makes tests brittle and coupled to implementation. Mock boundaries (DB, network), assert on outcomes.
- Mocks can't catch real-world mismatches (SQL errors, schema drift). That's why integration tests exist. See [[04 Integration Testing Patterns - Python]].
- Prefer small interfaces (1-3 methods) so mocks stay simple.
- Handy helpers: `freezegun` / `time-machine` for time, `responses` / `respx` / `requests-mock` for HTTP.

---
Previous: [[02 Parametrized Tests]] | Next: [[04 Integration Testing Patterns - Python]] | Up: [[00 Python Testing - Index]]
