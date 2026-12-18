---
tags: [testing, go, integration, testcontainers, interview]
---
# 5. Testcontainers

**What:** a library that starts throwaway Docker containers from inside test code and removes them afterwards. Go module: `github.com/testcontainers/testcontainers-go`. Also exists for Java, Python, Node, .NET.

## Benefits
- Real dependency at the same version as production.
- Fresh isolated instance, random host port, so no port clashes.
- No manual setup; only Docker is required.
- Automatic cleanup, even on crash (Ryuk reaper container).
- Same test works locally and in CI.

**Trade-offs:** needs Docker, slower than unit tests (image pull + startup), CI runner must support Docker.

## Example (Postgres module)
```go
func TestUserRepo_Integration(t *testing.T) {
    ctx := context.Background()

    pg, err := postgres.Run(ctx, "postgres:16-alpine",
        postgres.WithDatabase("testdb"),
        postgres.WithUsername("test"),
        postgres.WithPassword("test"),
        testcontainers.WithWaitStrategy(
            wait.ForLog("database system is ready to accept connections").
                WithOccurrence(2).
                WithStartupTimeout(30*time.Second)),
    )
    require.NoError(t, err)
    t.Cleanup(func() { _ = pg.Terminate(ctx) })

    dsn, err := pg.ConnectionString(ctx, "sslmode=disable")
    require.NoError(t, err)

    db, err := sql.Open("postgres", dsn)
    require.NoError(t, err)
    defer db.Close()

    _, err = db.Exec(`CREATE TABLE users (id SERIAL PRIMARY KEY, name TEXT UNIQUE NOT NULL)`)
    require.NoError(t, err)

    repo := NewPostgresUserRepo(db)
    require.NoError(t, repo.Create(ctx, "Asha"))

    u, err := repo.FindByName(ctx, "Asha")
    require.NoError(t, err)
    assert.Equal(t, "Asha", u.Name)

    assert.Error(t, repo.Create(ctx, "Asha")) // real UNIQUE constraint enforced
}
```

## Key concepts
- **Wait strategy:** how Testcontainers knows the container is ready (`wait.ForLog`, `wait.ForListeningPort`, `wait.ForHTTP`). Without it, tests may connect too early and flake.
- **Modules:** ready-made helpers for Postgres, MySQL, Redis, Kafka, Mongo, etc.
- **Generic container:** `testcontainers.GenericContainer` with a `ContainerRequest` for any image.
- **Dynamic port:** use `container.MappedPort(ctx, "5432")` and `container.Host(ctx)`; never hard-code ports.
- **Ryuk:** sidecar that cleans up leftover containers if the test process dies.
- **Reuse for speed:** one container per package/suite, reset data between tests.
- **Migrations:** run your real migration tool (golang-migrate, goose) against the container to test the actual schema.

---
Previous: [[04 Integration Testing Patterns - Go]] | Next: [[06 Interview QA - Go]] | Up: [[00 Go Testing - Index]]
