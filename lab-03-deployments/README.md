# Lab 03 — Deployments: Rolling Updates & Rollbacks

**Tool:** Minikube (Docker driver) | **OS:** Ubuntu 22.04 on WSL2

---

## 🎯 What You Will Learn

- Why Deployments are the standard for production workloads
- How to perform a **zero-downtime rolling update**
- The difference between **RollingUpdate** and **Recreate** strategies
- How to **roll back** a bad deployment
- How to **scale** with a single command

---

## 📂 Setup

```bash
mkdir -p ~/k8s-labs/deployments
cd ~/k8s-labs/deployments
```

---

## Part 1 — Create the Deployment

```bash
nano nginx-deployment.yaml
```

**nginx-deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21.1
        ports:
        - containerPort: 80
```

```bash
kubectl apply -f nginx-deployment.yaml
kubectl get deployments
kubectl get replicasets
kubectl get pods
```

---

## Part 2 — Rolling Update (Zero Downtime)

```bash
# Trigger update — new image version
kubectl set image deployment/nginx-deployment nginx=nginx:1.23.1

# Watch rollout in second terminal
kubectl get pods -w
```

**What happens (RollingUpdate):**
```
# New pod starts BEFORE old one dies:
nginx-deployment-new-xxx   ContainerCreating
nginx-deployment-new-xxx   1/1 Running       ← new pod ready
nginx-deployment-old-yyy   Terminating       ← NOW old pod dies
```

> ⚠️ **BOTTLENECK:** `kubectl get pods -w` holds the terminal open. Always `Ctrl+C` before running other commands.

---

## Part 3 — Recreate Strategy (Downtime!)

```bash
nano nginx-deployment.yaml
```

Change strategy to:
```yaml
  strategy:
    type: Recreate
```

> ⚠️ **BOTTLENECK:** When switching from `RollingUpdate` to `Recreate`, you **MUST remove the entire `rollingUpdate:` block**. Leaving it causes:
> ```
> spec.strategy.rollingUpdate: Forbidden
> ```

```bash
kubectl apply -f nginx-deployment.yaml
kubectl set image deployment/nginx-deployment nginx=nginx:1.23.1

# Watch in second terminal — ALL pods die simultaneously then come back
kubectl get pods -w
```

---

## Part 4 — Rollback

```bash
# Terminal 1: trigger rollback
kubectl rollout undo deployment/nginx-deployment

# Terminal 2: watch in real time
kubectl get pods -w

# Check history
kubectl rollout history deployment/nginx-deployment
```

---

## Part 5 — Scale

```bash
kubectl scale deployment nginx-deployment --replicas=5
kubectl get pods

kubectl scale deployment nginx-deployment --replicas=2
kubectl get pods
```

---

## Cleanup

```bash
kubectl delete -f nginx-deployment.yaml
```

---

## ✅ What I Learned

- Deployments manage ReplicaSets behind the scenes
- **RollingUpdate**: new pods start before old ones die — zero downtime
- **Recreate**: all pods die simultaneously then rebuild — has a downtime gap
- Rollback restores the previous ReplicaSet — Kubernetes version control for infrastructure
- Scaling with a single command, no config file needed

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| `maxSurge: 1` | Allow 1 extra Pod to exist during updates |
| `maxUnavailable: 0` | Never reduce below desired replica count — zero downtime |
| `kubectl rollout undo` | Instantly switch back to the previous ReplicaSet |
| ReplicaSet history | Old RS kept at 0 pods — enables instant rollback |

---

[← Lab 02](../lab-02-replicasets/) | [Back to Main README](../README.md) | [Next Lab: Autoscaling →](../lab-04-autoscaling/)
