---
tags: [docker, theory]
---
# Docker: Theory
Back to [[00 - Index]] | Next: [[02 Dockerfile Essentials]]

## What is Docker?
A platform to package an app and its dependencies into a portable unit (a container) that runs the same everywhere. Solves "works on my machine."

## Container vs VM

| | Container | VM |
|---|---|---|
| OS | Shares host kernel | Full guest OS |
| Size | MBs | GBs |
| Startup | Seconds or less | Minutes |
| Isolation | Process-level (namespaces, cgroups) | Hardware-level (hypervisor) |

## Core concepts
- **Image:** read-only template (built from a Dockerfile), made of layers.
- **Container:** a running instance of an image (adds a thin writable layer).
- **Dockerfile:** instructions to build an image.
- **Registry:** stores images (Docker Hub, ECR, GCR, GHCR).
- **Volume:** persistent storage that outlives containers.
- **Network:** how containers talk to each other and the outside.
- **Docker Compose:** defines multi-container apps in one YAML file.

## Layers and caching
Each Dockerfile instruction creates a layer. Docker reuses cached layers until one changes, then rebuilds everything after it. So: put rarely-changing steps (install dependencies) first, frequently-changing steps (copy source) last.

## How isolation works (one-liner)
Namespaces isolate what a process can see (PID, network, filesystem). cgroups limit what it can use (CPU, memory).

## Docker architecture
Docker CLI -> Docker daemon (dockerd) -> containerd -> runc. The CLI sends commands to the daemon, which manages images, containers, networks, and volumes.
