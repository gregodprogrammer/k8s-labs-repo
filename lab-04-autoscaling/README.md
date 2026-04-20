# Lab 04 — Auto-Healing & Horizontal Pod Autoscaler (HPA)

**Tool:** Minikube (Docker driver) | **OS:** Ubuntu 22.04 on WSL2

---

## 🎯 What You Will Learn

- How Kubernetes automatically replaces crashed Pods (auto-healing via ReplicaSet)
- How the **Horizontal Pod Autoscaler** scales replicas based on CPU usage
- How to enable the `metrics-server` addon in Minikube
- How to generate CPU load to trigger autoscaling

---

## 📂 Setup

```bash
mkdir -p ~/k8s-labs/autoscaling
cd ~/k8s-labs/autoscaling
```

> ⚠️ **BOTTLENECK:** Always run `pwd` before creating files to confirm you are in the correct directory.

---

## Part A — Auto-Healing

### Create autohealing-deployment.yaml

![YAML autohealing](../images/yaml-autohealing-deployment.png)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-autohealing
  labels:
    app: autoheal
spec:
  replicas: 2
  selector:
    matchLabels:
      app: autoheal
  template:
    metadata:
      labels:
        app: autoheal
    spec:
      containers:
      - name: nginx
        image: nginx
```

```bash
kubectl apply -f autohealing-deployment.yaml
kubectl get pods
```

### Delete a Pod — Watch Auto-Healing

```bash
kubectl delete pod demo-autohealing-84f47ffc4b-g8hmf

# Kubernetes replaces it instantly — still 2 pods
kubectl get pods
```

**What happened:**
```
Before:  demo-autohealing-84f47ffc4b-g8hmf  Running  ← deleted
         demo-autohealing-84f47ffc4b-hz6gm  Running

After:   demo-autohealing-84f47ffc4b-hz6gm  Running  ← original survivor
         demo-autohealing-84f47ffc4b-p7kmn  Running  ← NEW replacement
```

---

## Part B — Horizontal Pod Autoscaler (HPA)

### Step 1 — Enable Metrics Server

```bash
minikube addons enable metrics-server
kubectl get deployment metrics-server -n kube-system
```

### Step 2 — Create hpa-deployment.yaml

![YAML HPA deployment](../images/yaml-hpa-deployment.png)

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
        resources:
          requests:
            cpu: "100m"
          limits:
            cpu: "200m"
```

### Step 3 — Create hpa-nginx.yaml

![YAML HPA nginx](../images/yaml-hpa-nginx.png)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  minReplicas: 2
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

```bash
kubectl apply -f hpa-deployment.yaml
kubectl apply -f hpa-nginx.yaml
kubectl get hpa
```

**HPA output (idle):**
```
NAME        REFERENCE               TARGETS   MINPODS   MAXPODS   REPLICAS
nginx-hpa   Deployment/nginx-dep    0%/50%    2         5         2
```

### Step 4 — Generate CPU Load

```bash
# Terminal 1 — shell into pod and max out CPU
kubectl exec -it <pod-name> -- /bin/sh
yes > /dev/null    # Leave this running

# Terminal 2 — watch HPA scale up
kubectl get hpa -w
```

**HPA scaled 2 → 4 replicas** during the CPU spike. After stopping load, scales back down to 2 automatically.

---

## Cleanup

```bash
kubectl delete -f hpa-nginx.yaml
kubectl delete -f hpa-deployment.yaml
kubectl delete -f autohealing-deployment.yaml
```

---

## ✅ What I Learned

- Auto-healing is built into Deployments via ReplicaSets — zero manual intervention needed
- HPA lets you define CPU-based rules to auto-scale Pods between a min and max range
- The `metrics-server` must be enabled in Minikube for HPA to work
- HPA has a **cooldown period** — after load drops, it waits before scaling down aggressively

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| Auto-healing | ReplicaSet detects pod loss and replaces automatically |
| `resources.requests.cpu` | HPA needs CPU requests defined to calculate utilization % |
| `averageUtilization: 50` | Scale up when average CPU across all pods exceeds 50% |
| HPA cooldown | Prevents rapid scale-down after load drops (avoids thrashing) |

---

[← Lab 03](../lab-03-deployments/) | [Back to Main README](../README.md) | [Next Lab: Readiness Probes →](../lab-05-readiness-probes/)
