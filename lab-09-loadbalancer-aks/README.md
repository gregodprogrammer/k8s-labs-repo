# Lab 09 — Kubernetes Services: LoadBalancer on Real Azure AKS ☁️

**Tool:** Azure AKS (real cloud cluster) | **OS:** Ubuntu 22.04 on WSL2

---

## 🎯 What You Will Learn

- Why a real cloud cluster is needed for LoadBalancer Services
- How to create an **AKS cluster** using the Azure CLI
- How Azure automatically provisions a **real public IP** for a LoadBalancer Service
- How readiness probes protect live traffic on a real cloud load balancer
- How scaling automatically updates the load balancer endpoints

---

> 💡 **Why not Minikube?** Minikube can simulate LoadBalancer with `minikube tunnel`, but it only creates a local tunnel — not a real public IP. This lab uses **real Azure AKS** so you get a genuine public IP reachable from anywhere on the internet.

---

## 📂 Setup

```bash
mkdir -p ~/k8s-labs/services/loadbalancer
cd ~/k8s-labs/services/loadbalancer
```

---

## Step 1 — Install & Login to Azure CLI

```bash
# Install Azure CLI
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
az --version   # Tested with 2.85.0

# Login
az login
az account show --output table
```

---

## Step 2 — Create Resource Group

```bash
az group create -n rg-aks-lb-lab -l southafricanorth
```

---

## Step 3 — Create AKS Cluster

> ⚠️ **BOTTLENECK:** `Standard_B2s` is **not available** in `southafricanorth`. Use `Standard_B2s_v2` instead.

```bash
az aks create \
  -g rg-aks-lb-lab \
  -n aks-lb-lab \
  --node-count 1 \
  --generate-ssh-keys \
  --node-vm-size Standard_B2s_v2 \
  --location southafricanorth
```

**AKS cluster created successfully:**
```
"provisioningState": "Succeeded"
"vmSize": "Standard_B2s_v2"
"currentKubernetesVersion": "1.34.4"
```

```bash
# Connect kubectl to AKS
az aks get-credentials -g rg-aks-lb-lab -n aks-lb-lab

# Verify real node
kubectl get nodes
# aks-nodepool1-27320255-vmss000000   Ready   v1.34.4
```

---

## Step 4 — Deploy nginx to AKS

```yaml
# 00-nginx-deploy.yaml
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
kubectl apply -f 00-nginx-deploy.yaml
kubectl rollout status deploy/nginx-deployment
kubectl get pods -l app=nginx -o wide
# Pods running on real Azure node: aks-nodepool1-27320255-vmss000000
```

---

## Step 5 — Create LoadBalancer Service

```yaml
# 01-nginx-svc-loadbalancer.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-svc-lb
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - name: http
    port: 80
    targetPort: 80
```

```bash
kubectl apply -f 01-nginx-svc-loadbalancer.yaml
kubectl get svc nginx-svc-lb -w
# Wait for EXTERNAL-IP to appear (takes ~60s)
# nginx-svc-lb   LoadBalancer   10.0.158.238   20.87.207.143   80:32711/TCP
```

**Real Azure Public IP allocated: `20.87.207.143`** 🎉

---

## Step 6 — Test the Public IP

### curl from terminal

```bash
curl http://20.87.207.143 | head -n 5
```

![curl test proving public IP works](../images/lab09-curl-public-ip.png)

```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

### HTTP Headers

```bash
curl -I http://20.87.207.143
```

![HTTP headers response](../images/lab09-curl-headers.png)

```
HTTP/1.1 200 OK
Server: nginx/1.21.1
Date: Mon, 20 Apr 2026 02:40:14 GMT
Content-Type: text/html
Content-Length: 612
```

### Browser — Open the IP directly

![nginx in browser via real Azure public IP](../images/lab09-browser-nginx.png)

nginx is responding from a **real Azure public IP** — reachable from anywhere on the internet.

---

## Step 7 — Readiness Probe Exercise

### 7.1 — Break It: Watch Endpoints Shrink

```bash
kubectl get endpoints nginx-svc-lb
# 10.244.0.218:80,10.244.0.76:80   ← both endpoints healthy
```

Apply a broken readiness probe:

```bash
kubectl apply -f 02-nginx-deploy-readiness-broken.yaml
```

![Broken readiness applied](../images/lab09-broken-readiness-applied.png)

```bash
kubectl get endpoints nginx-svc-lb -w
```

![Endpoints watch](../images/lab09-endpoints-watch.png)

**Check pod conditions:**

```bash
kubectl get pods -w
```

![Pods showing 0/1](../images/lab09-pods-0-1-running.png)

```
nginx-deployment-new-2tpbm    0/1   Running   0   6m   ← NEW (broken readiness)
nginx-deployment-old-tdcvx    1/1   Running   0   33m  ← OLD (protected)
nginx-deployment-old-vhfqj    1/1   Running   0   33m  ← OLD (protected)
```

![Pod conditions broken](../images/lab09-pod-conditions-broken.png)

```
Ready:              False   ← failing readiness probe
ContainersReady:    False   ← excluded from traffic
```

![Endpoints still protected](../images/lab09-endpoints-protected.png)

**Result:** Endpoints unchanged. The Azure LoadBalancer still has the 2 healthy old pods. `20.87.207.143` stayed live throughout. ✅

### 7.2 — Fix It: Watch Endpoints Restore

```bash
kubectl apply -f 03-nginx-deploy-readiness-fixed.yaml
kubectl get endpoints nginx-svc-lb -w
```

![Readiness restored](../images/lab09-readiness-restored.png)

```
nginx-svc-lb   10.244.0.127:80,10.244.0.245:80   48m
```

Two healthy endpoints back. The service **never missed a beat**.

---

## Step 8 — Scale to 4 Replicas

```bash
kubectl scale deployment nginx-deployment --replicas=4
kubectl get endpoints nginx-svc-lb -w
```

![Scaling endpoints growing](../images/lab09-scale-4-endpoints-grow.png)

```
nginx-svc-lb   10.244.0.127:80,10.244.0.245:80,10.244.0.80:80          ← 3 endpoints
nginx-svc-lb   10.244.0.127:80,10.244.0.245:80,10.244.0.7:80 + 1 more  ← 4 endpoints
```

The LoadBalancer picked up each new pod **the moment it passed its readiness check**. Fully automatic — no service restart needed.

---

## Step 9 — Cleanup ⚠️ Azure costs money!

```bash
kubectl delete svc nginx-svc-lb
kubectl delete deploy nginx-deployment
az group delete -n rg-aks-lb-lab --yes --no-wait

# Switch kubectl back to Minikube
kubectl config use-context minikube
```

> 💡 `az group delete --no-wait` returns immediately. The deletion continues in the background. Verify in the Azure Portal after a few minutes.

---

## ✅ Lab 09 Complete — Proof Table

| Test | Result |
|------|--------|
| Real Azure Public IP allocated | ✅ `20.87.207.143` |
| `curl` from terminal | ✅ nginx HTML returned |
| HTTP headers | ✅ `200 OK`, `nginx/1.21.1` |
| Browser access | ✅ Welcome to nginx! |
| Broken readiness → endpoints protected | ✅ Old pods kept live |
| Fixed readiness → endpoints restore | ✅ |
| Scale 2→4 → endpoints grow live | ✅ |

---

## ✅ What I Learned

- A LoadBalancer Service on a real cloud cluster provisions a **real public IP** — no tunneling
- Azure wires the public IP → Service → Pods automatically
- Readiness probes protect live traffic even with a real Azure Load Balancer
- Scaling updates the load balancer endpoints **automatically and instantly**
- Always clean up AKS resources — running clusters cost money

---

## Key Concepts

| Concept | Explanation |
|---------|-------------|
| LoadBalancer type | Cloud-native service type — triggers cloud provider to provision an external LB |
| Azure public IP | Provisioned automatically by AKS when `type: LoadBalancer` is applied |
| Endpoint auto-update | LoadBalancer tracks readiness — only routes to Ready pods |
| Context switching | `kubectl config use-context minikube` to switch back to local cluster |

---

[← Lab 08](../lab-08-nodeport/) | [Back to Main README](../README.md)
