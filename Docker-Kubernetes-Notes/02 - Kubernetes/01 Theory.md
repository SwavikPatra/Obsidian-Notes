---
tags: [kubernetes, theory]
---
# Kubernetes: Theory
Back to [[00 - Index]] | Next: [[02 Example Manifest]]

## What is Kubernetes (K8s)?
A container orchestrator. Docker runs containers on one machine; Kubernetes manages them across a cluster: scheduling, scaling, self-healing, rolling updates, and service discovery.

## What it gives you
- **Self-healing:** restarts crashed containers, replaces failed pods.
- **Scaling:** manual or automatic (HPA).
- **Rolling updates and rollbacks:** zero-downtime deploys.
- **Service discovery and load balancing.**
- **Config and secret management.**

## Architecture
- **Control plane:** API server (entry point for all commands), etcd (cluster state store), scheduler (decides which node runs a pod), controller manager (keeps desired state).
- **Worker nodes:** kubelet (runs pods on the node), kube-proxy (networking), container runtime.

## Core objects

| Object | Purpose |
|---|---|
| Pod | Smallest unit; one or more containers sharing network/storage |
| ReplicaSet | Keeps N identical pods running |
| Deployment | Manages ReplicaSets; handles rolling updates and rollbacks |
| Service | Stable endpoint in front of pods (pod IPs change) |
| ConfigMap | Non-sensitive config |
| Secret | Sensitive data (base64-encoded, not encrypted by default) |
| Ingress | Routes external HTTP(S) traffic to Services |
| Namespace | Logical separation of resources |
| PV / PVC | Persistent storage and a request for it |

## Service types
- **ClusterIP** (default): reachable only inside the cluster.
- **NodePort:** exposes on a port on every node.
- **LoadBalancer:** provisions a cloud load balancer.

## Probes
- **Liveness:** is it stuck? If failing, restart the container.
- **Readiness:** is it ready for traffic? If failing, remove from Service endpoints (no restart).
