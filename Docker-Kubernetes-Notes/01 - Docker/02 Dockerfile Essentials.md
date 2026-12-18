---
tags: [docker, dockerfile]
---
# Dockerfile Essentials
Back to [[00 - Index]] | Previous: [[01 Theory]] | Next: [[03 Docker Compose]]

## Instructions

| Instruction | Purpose |
|---|---|
| FROM | Base image |
| WORKDIR | Set working directory |
| COPY | Copy files from host into image |
| ADD | Like COPY, plus extracts tar and fetches URLs (prefer COPY) |
| RUN | Execute a command at build time |
| CMD | Default command at run time (easily overridden) |
| ENTRYPOINT | Fixed executable at run time (args get appended) |
| ENV | Set environment variable |
| ARG | Build-time variable only |
| EXPOSE | Documents the port (does not publish it) |
| USER | Run as non-root user |
| HEALTHCHECK | Command to check container health |
| VOLUME | Declare a mount point |

## Example: multi-stage Dockerfile for a Go app
```dockerfile
# Stage 1: build
FROM golang:1.22 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download          # cached unless go.mod/go.sum change
COPY . .
RUN CGO_ENABLED=0 go build -o server .

# Stage 2: small runtime image
FROM alpine:3.19
RUN adduser -D appuser
USER appuser
WORKDIR /app
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```
Result: final image has only the binary (~15 MB) instead of the whole Go toolchain (~800 MB).

## .dockerignore
```
.git
node_modules
*.log
.env
```

## Best practices
- Use multi-stage builds and small base images (alpine, slim, distroless).
- Pin versions (`golang:1.22`, not `latest`).
- Order instructions for good caching.
- Run as non-root (`USER`).
- One process per container.
- Never put secrets in the image (they stay in layers).
- Use `.dockerignore`.
- Combine related `RUN` commands to reduce layers.
