---
tags: [kubernetes, interview, qna]
---
# Kubernetes Q&A
Back to [[00 - Index]] | Previous: [[03 kubectl Commands]]

Related: [[01 Theory]], [[02 Example Manifest]], [[03 kubectl Commands]]

## Q1. What is Kubernetes and why use it over plain Docker?
It orchestrates containers across a cluster, providing scaling, self-healing, rolling updates, and service discovery. Docker alone runs containers on a single host without these.

## Q2. What is a Pod?
The smallest deployable unit: one or more containers sharing network (same IP, localhost) and storage. Usually one app container per pod.

## Q3. Pod vs Deployment?
A Pod is a single instance and won't be recreated if deleted. A Deployment manages a set of identical pods, keeps the desired replica count, and supports rolling updates and rollbacks.

## Q4. Why do we need a Service?
Pod IPs change when pods restart. A Service gives a stable IP/DNS name and load-balances across matching pods (selected via labels).

## Q5. ClusterIP vs NodePort vs LoadBalancer?
- **ClusterIP:** internal only.
- **NodePort:** opens a port on each node.
- **LoadBalancer:** creates an external cloud load balancer.

## Q6. Liveness vs readiness probe?
Liveness failing causes a restart. Readiness failing removes the pod from traffic without restarting it.

## Q7. ConfigMap vs Secret?
ConfigMap holds non-sensitive config; Secret holds sensitive data. Secrets are only base64-encoded by default, so enable encryption at rest and restrict access.

## Q8. How does a rolling update work?
Kubernetes gradually replaces old pods with new ones, keeping the app available. If something goes wrong, `kubectl rollout undo` reverts.

## Q9. A pod is in CrashLoopBackOff. How do you debug?
`kubectl describe pod` (events, exit reason), `kubectl logs <pod> --previous` (why it crashed), and check config, env vars, missing dependencies, failing probes, or OOM.

## Q10. A pod is stuck in Pending. Why?
Usually insufficient cluster resources (CPU/memory), unbound PVC, or scheduling constraints. `kubectl describe pod` shows the reason in Events.

## Q11. What is ImagePullBackOff?
Kubernetes can't pull the image: wrong image name/tag, or missing registry credentials.

## Q12. What is a Namespace?
A way to divide a cluster into logical groups (for example dev, staging, prod) for organization and resource isolation.

## Q13. How does scaling work?
Manually via `kubectl scale`, or automatically with the Horizontal Pod Autoscaler (HPA) based on CPU or custom metrics.

## Q14. What does the Kubernetes control plane do?
API server handles requests, etcd stores state, scheduler assigns pods to nodes, controller manager works to keep actual state matching desired state.

## Q15. If you haven't used K8s in production?
Be honest: "I understand the core concepts: Deployments manage replicas, Services expose them, probes handle health. I've worked with Docker and Compose and have tried K8s locally with minikube/kind."
