# Lab 02 — ReplicaSets: Keeping Your Pods Alive

**Tool:** Minikube (Docker driver) | **OS:** Ubuntu 22.04 on WSL2

---

## 🎯 What You Will Learn

- What a ReplicaSet is and why it's better than a bare Pod
- How Kubernetes auto-heals deleted or crashed Pods
- How to scale Pods manually by editing the YAML

---

## 📂 Setup

```bash
mkdir -p ~/k8s-labs/replicasets
cd ~/k8s-labs/replicasets
```

---

## The Problem with Bare Pods

In Lab 01 we created a single Pod. If that Pod crashes or is deleted — it's **gone**. You'd have to manually recreate it. That doesn't scale and it's not production-safe.

A **ReplicaSet** ensures that N copies of a Pod are always running — no more, no less. If one Pod dies, the ReplicaSet spins up another automatically.

---

## Create the ReplicaSet

```bash
touch nginx-replicaset.yaml
nano nginx-replicaset.yaml
```

**nginx-replicaset.yaml:**
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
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
kubectl apply -f nginx-replicaset.yaml
kubectl get pods
```

**Expected — 3 pods running:**
```
NAME                     READY   STATUS    RESTARTS   AGE
nginx-replicaset-abc12   1/1     Running   0          10s
nginx-replicaset-def34   1/1     Running   0          10s
nginx-replicaset-ghi56   1/1     Running   0          10s
```

---

## Part 2 — Test Auto-Healing

```bash
# Delete one pod
kubectl delete pod nginx-replicaset-abc12

# Immediately check — Kubernetes replaces it instantly
kubectl get pods
```

Kubernetes detected the replica count dropped to 2 and immediately spun up a replacement pod. **Zero manual intervention.**

---

## Bonus — Scale Up Manually

Edit the YAML and change `replicas: 3` to `replicas: 5`:

```bash
nano nginx-replicaset.yaml
# Change: replicas: 3 → replicas: 5

kubectl apply -f nginx-replicaset.yaml
kubectl get pods
# Now shows 5 pods
```

### Useful commands:
```bash
kubectl get replicaset
kubectl describe replicaset nginx-replicaset
kubectl get pods -o wide     # See which ReplicaSet owns each pod
```

---

## Cleanup

```bash
kubectl delete replicaset nginx-replicaset
```

---

## ✅ What I Learned

- A ReplicaSet ensures a fixed number of Pod replicas are **always running**
- If a Pod is deleted or crashes, the ReplicaSet **auto-heals** it
- You can scale manually by changing the `replicas` count and reapplying
- ReplicaSets are good, but they don't support rolling updates or rollback — which is why we use **Deployments**

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| `replicas: 3` | Desired state — Kubernetes always maintains exactly 3 pods |
| `selector.matchLabels` | How the ReplicaSet identifies which Pods to manage |
| Auto-healing | ReplicaSet detects pod count < desired and creates replacements |

---

[← Lab 01](../lab-01-first-pod/) | [Back to Main README](../README.md) | [Next Lab: Deployments →](../lab-03-deployments/)
