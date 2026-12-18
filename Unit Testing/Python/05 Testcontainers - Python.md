---
tags: [testing, python, integration, testcontainers, interview]
---
# 5. Testcontainers (Python)

Go equivalent: [[05 Testcontainers - Go]]

**What:** a library that starts throwaway Docker containers from inside test code and removes them afterwards. Python package: `testcontainers` (`pip install "testcontainers[postgres]"`).

## Benefits
- Real dependency at the same version as production.
- Fresh isolated instance, random host port, so no port clashes.
- No manual setup; only Docker is required.
- Automatic cleanup, even on crash (Ryuk reaper container).
- Same test works locally and in CI.

**Trade-offs:** needs Docker, slower than unit tests (image pull + startup), CI runner must support Docker.

## Example (Postgres, session-scoped fixture)
```python
import pytest
import sqlalchemy as sa
from testcontainers.postgres import PostgresContainer


@pytest.fixture(scope="session")
def pg():
    with PostgresContainer("postgres:16-alpine") as container:   # starts, waits, cleans up
        yield container


@pytest.fixture(scope="session")
def engine(pg):
    eng = sa.create_engine(pg.get_connection_url())
    with eng.begin() as conn:
        conn.execute(sa.text(
            "CREATE TABLE users (id SERIAL PRIMARY KEY, name TEXT UNIQUE NOT NULL)"
        ))
    yield eng
    eng.dispose()


@pytest.fixture(autouse=True)
def clean_tables(engine):
    yield
    with engine.begin() as conn:
        conn.execute(sa.text("TRUNCATE users RESTART IDENTITY"))


@pytest.mark.integration
def test_user_repo(engine):
    repo = PostgresUserRepo(engine)
    repo.create("Asha")

    assert repo.find_by_name("Asha").name == "Asha"

    with pytest.raises(sa.exc.IntegrityError):    # real UNIQUE constraint enforced
        repo.create("Asha")
```

## Key concepts
- **Wait strategy:** how Testcontainers knows the container is ready (`wait_for_logs`, `wait_container_is_ready`, HTTP/port checks). Without it, tests may connect too early and flake. Built-in modules already do this for you.
- **Modules:** ready-made classes for Postgres, MySQL, Redis, Kafka, Mongo, etc.
- **Generic container:** `DockerContainer("image").with_exposed_ports(6379)` for any image.
- **Dynamic port:** use `container.get_exposed_port(5432)` and `container.get_container_host_ip()` (or `get_connection_url()`); never hard-code ports.
- **Ryuk:** sidecar that cleans up leftover containers if the test process dies.
- **Reuse for speed:** one container per session/module, reset data between tests.
- **Migrations:** run your real migration tool (Alembic, Django) against the container to test the actual schema.

---
Previous: [[04 Integration Testing Patterns - Python]] | Next: [[06 Interview QA - Python]] | Up: [[00 Python Testing - Index]]
