# Lab 06 — Health Probes: Liveness

**Tool:** Minikube (Docker driver) | **OS:** Ubuntu 22.04 on WSL2

---

## 🎯 What You Will Learn

- What a **liveness probe** does and how it differs from readiness
- How a failing liveness probe causes containers to **restart** (CrashLoopBackOff)
- How to observe the `RESTARTS` counter climbing in `kubectl get pods`

---

## 📂 Setup

```bash
mkdir -p ~/k8s-labs/health-probes-liveness
cd ~/k8s-labs/health-probes-liveness
```

---

## Key Difference from Lab 05

| | Readiness (Lab 05) | Liveness (Lab 06) |
|--|--|--|
| Failure result | Pod removed from traffic | Container **killed and restarted** |
| Pod stays alive? | ✅ Yes, just excluded | ✅ Yes, but container restarts inside it |
| RESTARTS climbs? | ❌ No | ✅ Yes |
| READY column | Shows `0/1` | Shows `1/1` (still serving until crash) |

---

## Step 1 — Baseline (No Probe)

![Liveness baseline YAML](../images/yaml-liveness-baseline.png)

```yaml
# 00-nginx-deploy-baseline.yaml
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
# RESTARTS: 0 — no liveness probe yet
```

---

## Step 2 — Add Liveness Probe

![Liveness probe YAML](../images/yaml-liveness-probe.png)

```yaml
# Add to container spec:
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
          timeoutSeconds: 1
          failureThreshold: 3
```

```bash
kubectl apply -f 01-nginx-deploy-liveness.yaml
kubectl rollout status deployment/nginx-deployment
# Liveness probe active, RESTARTS: 0
```

---

## Step 3 — Break It

![Liveness broken YAML](../images/yaml-liveness-broken.png)

```yaml
        livenessProbe:
          httpGet:
            path: /does-not-exist    # Always 404
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
          timeoutSeconds: 1
          failureThreshold: 3
```

```bash
kubectl apply -f 02-nginx-liveness-broken.yaml
kubectl get pods -l app=nginx -w
```

**Watch RESTARTS climb:**
```
NAME                           READY   STATUS    RESTARTS   AGE
nginx-deployment-xxx-jr7xs     1/1     Running   1          2m    ← RESTARTED!
nginx-deployment-xxx-pkbmj     1/1     Running   1          2m    ← RESTARTED!
# Keep watching...
nginx-deployment-xxx-jr7xs     0/1     CrashLoopBackOff   6   5m  ← 6 restarts!
```

**`CrashLoopBackOff`** = Kubernetes backed off the restart interval after repeated failures.

---

## Step 4 — Fix It

![Liveness fixed YAML](../images/yaml-liveness-fixed.png)

```bash
kubectl apply -f 03-nginx-liveness-fixed.yaml
kubectl get pods -l app=nginx
# New pods with RESTARTS: 0
```

**After fix:**
```
nginx-deployment-fixed-5rqnn   1/1   Running   0   6s   ← fresh, RESTARTS=0
nginx-deployment-fixed-xqnx8   1/1   Running   0   3s   ← fresh, RESTARTS=0
```

---

## Cleanup

```bash
kubectl delete -f ~/k8s-labs/health-probes-liveness/
```

---

## ✅ What I Learned

- Liveness failure = container **restarted** inside the same pod (pod name stays the same)
- Readiness failure = pod **excluded from traffic** (no restart)
- `CrashLoopBackOff` = Kubernetes adding delay between restarts to prevent rapid failure loops
- Both probes can and should be used together in production

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| `initialDelaySeconds: 10` | Give NGINX 10s to fully start before first liveness check |
| RESTARTS counter | Climbs with each liveness failure restart |
| CrashLoopBackOff | Kubernetes exponential backoff on restart frequency |
| Container restart vs Pod restart | Liveness restarts the container; the Pod itself stays alive |

---

[← Lab 05](../lab-05-readiness-probes/) | [Back to Main README](../README.md) | [Next Lab: ClusterIP →](../lab-07-clusterip/)
