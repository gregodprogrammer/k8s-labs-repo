# Lab 05 — Health Probes: Readiness

**Tool:** Minikube (Docker driver) | **OS:** Ubuntu 22.04 on WSL2

---

## 🎯 What You Will Learn

- What a **readiness probe** is and why it matters
- How a failing readiness probe **prevents traffic** from reaching unhealthy Pods
- How Kubernetes **protects live traffic** during a bad rollout
- The difference between readiness and liveness probes

---

## 📂 Setup

```bash
mkdir -p ~/k8s-labs/health-probes-readiness
cd ~/k8s-labs/health-probes-readiness
```

---

## Key Concept: Readiness vs Liveness

| Probe | What it Controls | Failure Result |
|-------|-----------------|----------------|
| **Readiness** | Whether Pod receives traffic | Pod marked `NotReady`, excluded from Service — NOT restarted |
| **Liveness** | Whether Pod is alive | Container is **killed and restarted** |

---

## Step 1 — Baseline (No Probe)

![Baseline YAML](../images/yaml-readiness-baseline.png)

```bash
nano 00-nginx-deploy-baseline.yaml
```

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

```bash
kubectl apply -f 00-nginx-deploy-baseline.yaml
kubectl get pods -l app=nginx -o wide
# READINESS GATES: <none> — no health checks, just process running
```

---

## Step 2 — Add Readiness Probe

![Readiness probe YAML](../images/yaml-readiness-probe.png)

```yaml
# Add this to the container spec:
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 2
          periodSeconds: 5
          timeoutSeconds: 1
          failureThreshold: 3
          successThreshold: 1
```

```bash
kubectl apply -f 01-nginx-deploy-readiness.yaml
kubectl rollout status deployment/nginx-deployment
# Both pods 1/1 — readiness probe is now PASSING, not just process running
```

---

## Step 3 — Break It (Bad Path)

![Broken readiness YAML](../images/yaml-readiness-broken.png)

Change the probe path to a non-existent URL:

```yaml
        readinessProbe:
          httpGet:
            path: /does-not-exist    # Always 404
            port: 80
```

```bash
kubectl apply -f 02-nginx-readiness-broken.yaml
kubectl get pods -l app=nginx
```

**What you see:**
```
nginx-deployment-old-xxx   1/1   Running   0   25m   ← OLD pod, PROTECTED
nginx-deployment-old-yyy   1/1   Running   0   25m   ← OLD pod, PROTECTED
nginx-deployment-new-zzz   0/1   Running   0   4m    ← NEW pod, probe FAILING!
```

**With `maxUnavailable: 0`:** Kubernetes refuses to kill old pods since no healthy replacement exists. **Live traffic is never impacted.**

```bash
# See the broken pod's conditions
kubectl describe pod <new-pod-name> | grep -A 10 Conditions
# Ready: False
# ContainersReady: False
```

---

## Step 4 — Fix It

![Fixed readiness YAML](../images/yaml-readiness-fixed.png)

```bash
# Restore path to /
kubectl apply -f 03-nginx-readiness-fixed.yaml
kubectl rollout status deployment/nginx-deployment
kubectl get pods -l app=nginx
# Both pods 1/1 Running — rollout completes cleanly
```

> ⚠️ **BOTTLENECK:** `nginx:1.21.2` does **not** exist on Docker Hub. Use `nginx:1.23.1` or `nginx:1.25.0` instead.

---

## Cleanup

```bash
kubectl delete -f ~/k8s-labs/health-probes-readiness/
```

---

## ✅ What I Learned

- Readiness answers: *"Can this Pod reliably take requests?"* Until it's true, `Ready = False`
- With readiness in place, Kubernetes excludes `NotReady` Pods from Service endpoints
- `maxUnavailable: 0` + readiness probe = **guaranteed zero-downtime rollouts**
- A broken readiness probe causes the rollout to **stall** — but never breaks live traffic

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| `initialDelaySeconds: 2` | Wait 2s after container start before first probe |
| `periodSeconds: 5` | Check every 5 seconds |
| `failureThreshold: 3` | Mark NotReady after 3 consecutive failures |
| `maxUnavailable: 0` | Never remove old pods unless new ones are Ready |

---

[← Lab 04](../lab-04-autoscaling/) | [Back to Main README](../README.md) | [Next Lab: Liveness Probes →](../lab-06-liveness-probes/)
