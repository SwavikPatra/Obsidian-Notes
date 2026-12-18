---
tags: [docker, compose]
---
# Docker Compose
Back to [[00 - Index]] | Previous: [[02 Dockerfile Essentials]] | Next: [[04 Docker Commands]]

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - DB_HOST=db
      - DB_USER=postgres
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5

volumes:
  pgdata:
```

- Services reach each other by service name (`db`), not `localhost`.
- `depends_on` only controls start order; use `healthcheck` + `condition: service_healthy` for readiness.
