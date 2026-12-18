---
tags: [kubernetes, kubectl, commands]
---
# kubectl Commands
Back to [[00 - Index]] | Previous: [[02 Example Manifest]] | Next: [[04 Kubernetes QnA]]

## View resources
```bash
kubectl get pods
kubectl get pods -o wide               # more details (node, IP)
kubectl get deployments
kubectl get svc
kubectl get all
kubectl get pods -n <namespace>
```

## Inspect and debug
```bash
kubectl describe pod <pod>             # events, status, errors
kubectl logs <pod>
kubectl logs -f <pod>
kubectl logs <pod> --previous          # logs of crashed container
kubectl exec -it <pod> -- sh
```

## Create / update / delete
```bash
kubectl apply -f manifest.yaml
kubectl delete -f manifest.yaml
kubectl delete pod <pod>
```

## Scaling and updates
```bash
kubectl scale deployment myapp --replicas=5
kubectl set image deployment/myapp myapp=user/myapp:2.0
kubectl rollout status deployment/myapp
kubectl rollout undo deployment/myapp  # rollback
kubectl rollout history deployment/myapp
```

## Access
```bash
kubectl port-forward pod/<pod> 8080:8080
```

## Context / namespace
```bash
kubectl config get-contexts
kubectl config use-context <name>
```
