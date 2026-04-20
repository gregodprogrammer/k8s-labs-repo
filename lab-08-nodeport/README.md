# Lab 08 — Kubernetes Services: NodePort

**Tool:** Minikube (Docker driver) | **OS:** Ubuntu 22.04 on WSL2

---

## 🎯 What You Will Learn

- What a **NodePort** Service is and how it differs from ClusterIP
- How to access a Kubernetes app from **outside** the cluster
- The Minikube quirk with NodePort on Docker driver on Linux
- Pod churn resilience — NodePort keeps serving even while pods are being replaced

---

## 📂 Setup

```bash
mkdir -p ~/k8s-labs/services/nodeport
cd ~/k8s-labs/services/nodeport
```

---

## ClusterIP vs NodePort

| | ClusterIP | NodePort |
|--|-----------|----------|
| Reachable from | Inside cluster only | Outside cluster ✅ |
| IP type | Stable virtual IP | Node's IP + fixed port |
| Port range | Any | 30000–32767 |
| Use case | Internal microservices | Dev/test external access |

---

## Step 1 — Create the Deployment

```bash
nano 00-nginx-deploy.yaml
kubectl apply -f 00-nginx-deploy.yaml
kubectl get pods -l app=nginx -o wide
```

---

## Step 2 — Create the NodePort Service

```yaml
# 01-nginx-svc-nodeport.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-svc-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - name: http
    port: 80
    targetPort: 80
    nodePort: 30080
```

```bash
kubectl apply -f 01-nginx-svc-nodeport.yaml
kubectl get svc nginx-svc-nodeport -o wide
kubectl get nodes -o wide
# Node IP: 192.168.49.2  EXTERNAL-IP: <none>  (Minikube)
```

---

## Step 3 — Access From Outside

On Minikube with Docker driver on Linux, the node IP `192.168.49.2` is **not directly reachable** from the host. Use the Minikube helper:

> ⚠️ **BOTTLENECK:** `minikube service --url` **holds the terminal open**. Always open a **SECOND terminal** to run the curl test.

```bash
# Terminal 1 (holds open):
minikube service nginx-svc-nodeport --url
# Prints: http://127.0.0.1:45903

# Terminal 2 (test it):
curl http://127.0.0.1:45903 | head -n 5
# Returns: <!DOCTYPE html><html><head><title>Welcome to nginx!
```

**From inside the cluster:**
```bash
kubectl exec -it tester -- sh -c "wget -qO- http://192.168.49.2:30080 | head -n 5"
```

---

## Step 4 — Break the Selector

```yaml
# 02-nginx-svc-selector-broken.yaml
spec:
  selector:
    app: does-not-match
```

```bash
kubectl apply -f 02-nginx-svc-selector-broken.yaml
kubectl get endpoints nginx-svc-nodeport
# nginx-svc-nodeport   <none>   ← no endpoints

kubectl exec -it tester -- sh -c "wget -qO- http://192.168.49.2:30080"
# wget: can't connect to remote host: Connection refused
```

**Fix:**
```bash
kubectl apply -f 01-nginx-svc-nodeport.yaml
kubectl get endpoints nginx-svc-nodeport
# 10.244.0.44:80, 10.244.0.46:80   ← back!
```

---

## Step 5 — Pod Churn Resilience

```bash
# Terminal 1: delete a pod and watch replacement
POD=$(kubectl get pod -l app=nginx -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD"
kubectl get pods -l app=nginx -w

# Terminal 2: keep hitting the NodePort — never stops!
kubectl exec -it tester -- sh -c "wget -qO- http://192.168.49.2:30080 | head -n 3"
```

**What happens:**
```
Terminal 1:
pod "4m6d2" deleted         ← pod killed
fsff7   0/1  ContainerCreating    ← replacement spinning up
fsff7   1/1  Running              ← readiness passed

Terminal 2:
<!DOCTYPE html>...           ← nginx still responding throughout
```

The second pod kept serving while the first was being replaced. NodePort **never dropped traffic**.

---

## Cleanup

```bash
kubectl delete pod tester
kubectl delete svc nginx-svc-nodeport
kubectl delete deploy nginx-deployment
```

---

## ✅ What I Learned

- NodePort opens a port on every node, routing external traffic to Service endpoints
- Minikube on Docker/Linux requires `minikube service --url` (not direct node IP access)
- Readiness probes ensure only healthy pods receive traffic during pod churn
- NodePort is great for dev/test but LoadBalancer is preferred for production external access

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| `nodePort: 30080` | Fixed port opened on all nodes for external access |
| Minikube tunnel | `minikube service --url` creates a host route for Docker driver |
| Pod churn | Pods come and go, but the NodePort Service continuously routes to healthy ones |

---

[← Lab 07](../lab-07-clusterip/) | [Back to Main README](../README.md) | [Next Lab: LoadBalancer on AKS →](../lab-09-loadbalancer-aks/)
