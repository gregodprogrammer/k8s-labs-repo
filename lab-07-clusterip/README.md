# Lab 07 — Kubernetes Services: ClusterIP

**Tool:** Minikube (Docker driver) | **OS:** Ubuntu 22.04 on WSL2

---

## 🎯 What You Will Learn

- What a **ClusterIP** Service is and when to use it
- How **DNS-based service discovery** works inside the cluster
- How selectors link a Service to Pods
- What happens when the selector doesn't match any Pods

---

## 📂 Setup

```bash
mkdir -p ~/k8s-labs/services/clusterip
cd ~/k8s-labs/services/clusterip
```

---

## The Problem ClusterIP Solves

Pods get new IPs every time they restart. If Service A calls Pod B's IP directly, it breaks when B restarts.

A **ClusterIP Service** gives a **stable virtual IP** that never changes — Kubernetes routes traffic to whichever pods are currently healthy.

```
Before Service:  App → 10.244.0.43:80  (breaks when pod restarts)
After Service:   App → nginx-svc:80    (always works, DNS resolves)
```

---

## Step 1 — Create the Deployment

```bash
nano 00-nginx-deploy.yaml
kubectl apply -f 00-nginx-deploy.yaml
kubectl get pods -l app=nginx -o wide
# Two pods with IPs: 10.244.0.43 and 10.244.0.44
```

---

## Step 2 — Create the ClusterIP Service

```yaml
# 01-nginx-svc-clusterip.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-svc
spec:
  selector:
    app: nginx
  ports:
  - name: http
    port: 80
    targetPort: 80
  type: ClusterIP
```

```bash
kubectl apply -f 01-nginx-svc-clusterip.yaml
kubectl get svc nginx-svc -o wide
kubectl get endpoints nginx-svc -o wide
```

**Output:**
```
nginx-svc   ClusterIP   10.102.170.58   80/TCP   app=nginx
nginx-svc   10.244.0.43:80, 10.244.0.44:80
```

The Service owns `10.102.170.58` **forever** — even if pods restart and get new IPs, the ClusterIP never changes.

---

## Step 3 — Test From Inside the Cluster

ClusterIP is only reachable from **inside** the cluster. Launch a test pod:

```bash
kubectl run tester --image=busybox:1.36 --restart=Never --command -- sh -c "sleep 3600"
kubectl get pod tester

# Test by DNS name
kubectl exec -it tester -- sh -c "wget -qO- http://nginx-svc | head -n 5"

# Test by ClusterIP
kubectl exec -it tester -- sh -c "wget -qO- http://10.102.170.58 | head -n 5"

# DNS lookup
kubectl exec -it tester -- nslookup nginx-svc
```

**DNS resolves to ClusterIP:**
```
Name: nginx-svc.default.svc.cluster.local
Address: 10.102.170.58
```

---

## Step 4 — Break the Selector

```yaml
# 02-nginx-svc-selector-broken.yaml — change selector:
spec:
  selector:
    app: does-not-match   # No pods have this label
```

```bash
kubectl apply -f 02-nginx-svc-selector-broken.yaml
kubectl get endpoints nginx-svc
# nginx-svc   <none>   ← no endpoints!

kubectl exec -it tester -- sh -c "wget -S -O- http://nginx-svc 2>&1"
# wget: can't connect to remote host: Connection refused
```

**Fix it:**
```bash
kubectl apply -f 01-nginx-svc-clusterip.yaml
kubectl get endpoints nginx-svc
# nginx-svc   10.244.0.43:80, 10.244.0.44:80   ← back!
```

---

## Cleanup

```bash
kubectl delete pod tester
kubectl delete svc nginx-svc
kubectl delete -f ~/k8s-labs/services/clusterip/
```

---

## ✅ What I Learned

- ClusterIP provides a **stable internal IP** regardless of pod churn
- **CoreDNS** resolves service names to ClusterIP automatically — `nginx-svc` just works
- A broken selector empties the endpoints — DNS still resolves but traffic is refused
- Readiness probes directly control which pods appear in endpoints

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| ClusterIP | Stable internal VIP — only reachable within the cluster |
| CoreDNS | Kubernetes DNS — resolves `servicename` to ClusterIP automatically |
| Endpoints | List of pod IPs behind the Service — auto-managed by Kubernetes |
| Selector | Label matching — Service routes to all pods with matching labels |

---

[← Lab 06](../lab-06-liveness-probes/) | [Back to Main README](../README.md) | [Next Lab: NodePort →](../lab-08-nodeport/)
