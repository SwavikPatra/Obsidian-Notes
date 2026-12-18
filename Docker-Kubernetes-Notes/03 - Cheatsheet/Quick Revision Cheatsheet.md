---
tags: [cheatsheet, docker, kubernetes, revision]
---
# Quick Revision Cheatsheet
Back to [[00 - Index]]

## Docker one-liners
- Image = blueprint, container = running instance.
- RUN = build time, CMD = run time.
- Cache: dependencies first, source last.
- Multi-stage = small, secure images.
- Volumes persist data; containers are ephemeral.
- Compose: services talk via service name; `depends_on` is not readiness.

## K8s one-liners
- Pod -> Deployment -> Service.
- Deployment = replicas + rolling updates.
- Service = stable endpoint.
- Liveness restarts; readiness gates traffic.
- Debug: `describe`, `logs`, `logs --previous`.

> [!tip] Practice tip
> Run minikube or kind, deploy your Go + Postgres app, delete a pod, and watch it come back.

## Deep dives
- Docker: [[01 - Docker/01 Theory|Theory]], [[01 - Docker/05 Docker QnA|Q&A]]
- Kubernetes: [[02 - Kubernetes/01 Theory|Theory]], [[02 - Kubernetes/04 Kubernetes QnA|Q&A]]
