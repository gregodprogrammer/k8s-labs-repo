# Lab 01 — Your First Pod in Kubernetes

**Tool:** Minikube (Docker driver) | **OS:** Ubuntu 22.04 on WSL2

---

## 🎯 What You Will Learn

- What a Pod is — the smallest deployable unit in Kubernetes
- How to create a Pod **imperatively** (CLI) and **declaratively** (YAML)
- How to shell into a running Pod and explore its filesystem
- How to delete a Pod

---

## 📂 Setup

```bash
mkdir -p ~/k8s-labs/pods
cd ~/k8s-labs/pods
minikube start --driver=docker
```

---

## Part 1 — Imperative Pod Creation

```bash
# Create the pod
kubectl run nginx-pod --image=nginx

# Check it's running
kubectl get pods
```

**Expected output:**
```
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   0          30s
```

---

## Part 2 — Declarative Pod Creation (YAML)

```bash
touch nginx-pod.yaml
nano nginx-pod.yaml
```

**nginx-pod.yaml:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
```

```bash
kubectl apply -f nginx-pod.yaml
kubectl get pods
```

---

## Bonus — Inspect & Shell Into the Pod

```bash
# Describe the pod
kubectl describe pod nginx-pod

# Shell into the container
kubectl exec -it nginx-pod -- /bin/bash

# Inside the container — browse the nginx web root
ls /usr/share/nginx/html
cat /usr/share/nginx/html/index.html
exit
```

> ⚠️ **BOTTLENECK:** The path `/usr/share/nginx.html` does **NOT** exist. The correct path is the **directory** `/usr/share/nginx/html`

---

## Cleanup

```bash
kubectl delete pod nginx-pod
```

---

## ✅ What I Learned

- A Pod is the most basic unit in Kubernetes that runs your container
- **Imperative** = quick, CLI-based; **Declarative** = YAML-driven, scalable, production-ready
- I practiced creating, deleting, inspecting, and debugging a Pod

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| `kubectl run` | Imperative command to spin up a Pod quickly |
| `kubectl apply -f` | Declarative — apply a YAML definition |
| `kubectl exec -it` | Open an interactive shell inside a running container |
| `kubectl describe` | Get detailed info about any Kubernetes resource |

---

[← Back to Main README](../README.md) | [Next Lab: ReplicaSets →](../lab-02-replicasets/)
