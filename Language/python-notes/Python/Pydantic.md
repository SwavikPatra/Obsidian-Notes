#interview #python #pydantic

# Pydantic Notes (v2)

## ⭐ What is it?

A library for **data validation and parsing** using Python type hints. Used heavily in FastAPI. Type hints alone are not checked at runtime; Pydantic checks them.

## ⭐ Basic model

```python
from pydantic import BaseModel, Field, ValidationError

class User(BaseModel):
    id: int
    name: str = Field(min_length=2, max_length=50)
    age: int | None = Field(default=None, ge=0)
    tags: list[str] = Field(default_factory=list)
User(id="1", name="Sam")     # id becomes int 1

try:
    User(id="abc", name="S")
except ValidationError as e:
    print(e.errors())        # reports all failures
```

## ⭐ Required vs optional

```python
a: int                # required
b: int = 0            # optional
c: int | None         # required, but None is allowed
d: int | None = None  # optional
```

## Lax vs strict

By default `"1"` becomes `1`. Strict mode rejects it:

```python
model_config = ConfigDict(strict=True)
```

## ⭐ Validators

```python
from pydantic import field_validator, model_validator

class Signup(BaseModel):
    email: str
    password: str
    confirm: str

    @field_validator("email")
    @classmethod
    def lower_email(cls, v: str) -> str:
        return v.lower()

    @model_validator(mode="after")
    def passwords_match(self):
        if self.password != self.confirm:
            raise ValueError("passwords do not match")
        return self
```

`mode="before"` runs on raw input; `"after"` (field default) runs on validated values.

## ⭐ Serialization

```python
user.model_dump()                    # to dict
user.model_dump_json()               # to JSON string
user.model_dump(exclude_unset=True)  # useful for PATCH
User.model_validate(data)            # from dict
User.model_validate_json(raw)        # from JSON string
```

## Config

```python
from pydantic import ConfigDict

class Item(BaseModel):
    model_config = ConfigDict(extra="forbid", from_attributes=True)
```

- `extra`: `"ignore"` (default), `"allow"`, `"forbid"`
- `from_attributes`: read from objects such as ORM rows

## ⭐ v1 vs v2

|v1|v2|
|---|---|
|`.dict()` / `.json()`|`model_dump()` / `model_dump_json()`|
|`parse_obj`|`model_validate`|
|`@validator`|`@field_validator`|
|`@root_validator`|`@model_validator`|
|`orm_mode`|`from_attributes`|

v2 has a Rust core (`pydantic-core`), so it is much faster.

## ⭐ BaseModel vs dataclass

A dataclass only stores data. BaseModel also validates, converts and serializes.

## FastAPI use

```python
@app.post("/users", response_model=UserOut)
def create(user: UserIn):   # invalid body returns 422
    return save(user)
```

`response_model` filters the output, so fields like passwords don't leak.