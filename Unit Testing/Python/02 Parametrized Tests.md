---
tags: [testing, python, pytest, interview]
---
# 2. Parametrized tests (the table-driven equivalent)

Go equivalent: [[02 Table-Driven Tests]]

**Idea:** define test cases as data, let pytest generate one test per row. Adding a case = adding a row.

```python
import pytest

@pytest.mark.parametrize(
    "a, b, want",
    [
        pytest.param(6, 3, 2, id="normal"),
        pytest.param(-6, 3, -2, id="negative"),
    ],
)
def test_divide(a, b, want):
    assert divide(a, b) == want


def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

## Why use them
- Less duplication, one assertion block for many inputs.
- Each case has an id: run one with `pytest "file.py::test_divide[normal]"`, see exactly which case failed.
- Easy to extend with edge cases (empty, None, negative, boundary).

## Variations
- **Stacked decorators** produce the cartesian product of the parameters.
- **`pytest.param(..., marks=pytest.mark.xfail)`** to mark individual cases.
- **`ids=` argument** (list or function) for readable names.
- **Parametrized fixtures:** `@pytest.fixture(params=[...])` runs every test using it once per param.
- **`indirect=True`** passes the parameter through a fixture instead of directly.
- **unittest style:** `with self.subTest(case=...)` inside a loop.

## Good practices
- Always give each case a descriptive id.
- Test happy path, error paths and edge/boundary values.
- Keep error cases in a separate test with `pytest.raises` when the assertion shape differs.
- If cases need very different setup, use separate tests.

---
Previous: [[01 Python Testing Conventions]] | Next: [[03 Mocking]] | Up: [[00 Python Testing - Index]]
