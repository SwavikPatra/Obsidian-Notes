---
tags: [kubernetes, yaml, manifest]
---
# Example Manifest
Back to [[00 - Index]] | Previous: [[01 Theory]] | Next: [[03 kubectl Commands]]

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: user/myapp:1.0
          ports:
            - containerPort: 8080
          env:
            - name: DB_HOST
              value: "db"
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```
