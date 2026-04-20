# 🚀 Kubernetes Hands-On Labs — Labs 01 to 09

**Author:** Odi Chibuzor Greg | [LinkedIn](https://www.linkedin.com/in/gregodi)  
**Environment:** Ubuntu 22.04 on WSL2 | Minikube (Docker driver) + Azure AKS  
**Program:** DevOps Micro Internship (DMI) — Cohort 2 | Week 15

---

## 📋 What This Repo Covers

A complete, beginner-friendly Kubernetes lab series covering everything from your first Pod to deploying a real application on Azure AKS with a live public IP.

| Lab | Topic | Tool |
|-----|-------|------|
| [Lab 01](./lab-01-first-pod/) | Your First Pod | Minikube |
| [Lab 02](./lab-02-replicasets/) | ReplicaSets – Keeping Pods Alive | Minikube |
| [Lab 03](./lab-03-deployments/) | Deployments, Rolling Updates & Rollbacks | Minikube |
| [Lab 04](./lab-04-autoscaling/) | Auto-Healing & Horizontal Pod Autoscaler | Minikube |
| [Lab 05](./lab-05-readiness-probes/) | Health Probes – Readiness | Minikube |
| [Lab 06](./lab-06-liveness-probes/) | Health Probes – Liveness | Minikube |
| [Lab 07](./lab-07-clusterip/) | Services – ClusterIP | Minikube |
| [Lab 08](./lab-08-nodeport/) | Services – NodePort | Minikube |
| [Lab 09](./lab-09-loadbalancer-aks/) | Services – LoadBalancer on Real AKS ☁️ | Azure AKS |

---

## 🛠️ Prerequisites

Before starting any lab, ensure the following are installed on Ubuntu 22.04 (WSL2):

### 1. Docker
```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo usermod -aG docker $USER
newgrp docker
```

### 2. kubectl
```bash
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

### 3. Minikube
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube start --driver=docker
```

### 4. Azure CLI (Lab 09 only)
```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

---

## ⚠️ Top Bottlenecks (Real Errors Encountered)

| # | Error | Fix |
|---|-------|-----|
| 1 | `connection refused localhost:8080` | Run `minikube start` before any kubectl command |
| 2 | `kubectl apply` fails: path not found | Always use `.yaml` extension on files |
| 3 | Apply succeeds but nothing works | Run `cat filename.yaml` to confirm file has content |
| 4 | `spec.strategy.rollingUpdate: Forbidden` | Remove entire `rollingUpdate:` block when switching to Recreate |
| 5 | `ImagePullBackOff` on `nginx:1.21.2` | Use `nginx:1.23.1` or `nginx:1.25.0` instead |
| 6 | Files created in wrong directory | Always run `pwd` before creating files |
| 7 | Terminal stuck after `kubectl get pods -w` | Press `Ctrl+C` to exit watch mode |
| 8 | `minikube service --url` holds terminal | Open a **second terminal** to run curl |
| 9 | `Standard_B2s` not available in southafricanorth | Use `Standard_B2s_v2` instead |
| 10 | `kubectl patch` fails: Required value: image | Include `image:` field in patch YAML |

---

## 📁 Directory Structure

```
k8s-labs/
├── lab-01-first-pod/
├── lab-02-replicasets/
├── lab-03-deployments/
│   └── nginx-deployment.yaml
├── lab-04-autoscaling/
│   ├── autohealing-deployment.yaml
│   ├── hpa-deployment.yaml
│   └── hpa-nginx.yaml
├── lab-05-readiness-probes/
│   ├── 00-nginx-deploy-baseline.yaml
│   ├── 01-nginx-deploy-readiness.yaml
│   ├── 02-nginx-readiness-broken.yaml
│   └── 03-nginx-readiness-fixed.yaml
├── lab-06-liveness-probes/
│   ├── 00-nginx-deploy-baseline.yaml
│   ├── 01-nginx-deploy-liveness.yaml
│   ├── 02-nginx-liveness-broken.yaml
│   └── 03-nginx-liveness-fixed.yaml
├── lab-07-clusterip/
│   ├── 00-nginx-deploy.yaml
│   ├── 01-nginx-svc-clusterip.yaml
│   └── 02-nginx-svc-selector-broken.yaml
├── lab-08-nodeport/
│   ├── 00-nginx-deploy.yaml
│   ├── 01-nginx-svc-nodeport.yaml
│   └── 02-nginx-svc-selector-broken.yaml
└── lab-09-loadbalancer-aks/
    ├── 00-nginx-deploy.yaml
    ├── 01-nginx-svc-loadbalancer.yaml
    ├── 02-nginx-deploy-readiness-broken.yaml
    └── 03-nginx-deploy-readiness-fixed.yaml
```

---

## 🎯 Key Achievement — Lab 09

Real nginx app served from a live **Azure public IP**:

![Lab 09 Browser](./images/lab09-browser-nginx.png)

```bash
curl http://20.87.207.143 | head -n 5
# Returns: <!DOCTYPE html><html><head><title>Welcome to nginx!</title>
```

---

*DevOps Micro Internship (DMI) by [Pravin Mishra / CloudAdvisory](https://pravinmishra.com/dmi)*
