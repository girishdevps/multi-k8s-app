# Kubernetes Multi-Application Deployment 🚀

A hands-on Kubernetes project built using **Kind (Kubernetes in Docker)** to deploy and manage NGINX and Apache web applications with persistent storage, service exposure, resource management, and horizontal pod autoscaling.

## 🏗️ Project Architecture

The project includes two web applications, independent persistent storage, NodePort Services, CPU-based autoscaling, and a load generator.

## 📂 Project Structure

```text
multi-k8s-app/
│
├── apache/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── pv.yaml
│   └── pvc.yaml
│
├── nginx/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── pv.yaml
│   └── pvc.yaml
│
├── autoscaling/
│   ├── nginx-hpa.yaml
│   └── apache-hpa.yaml
│
├── load/
│   └── load-generator.yaml
│
├── namespace/
│   └── namespace.yaml
│
└── README.md
```

*Adjust individual filenames above if they differ from your actual files.*

## 🛠️ Technologies Used

- Kubernetes
- Kind
- Docker
- NGINX
- Apache HTTP Server
- YAML
- kubectl

## ⚙️ Project Components

### 1. Namespace
- Created a dedicated namespace named `myapp`.
- Organized application resources inside the namespace.

### 2. NGINX Application
- Deployed NGINX using a Kubernetes Deployment.
- Configured two replicas.
- Exposed the application using NodePort `32700`.
- Attached persistent storage using PV and PVC.
- Configured CPU and memory requests and limits.
- Used nodeSelector for workload scheduling.

### 3. Apache Application
- Deployed Apache HTTP Server using a Kubernetes Deployment.
- Configured two replicas.
- Exposed the application using NodePort `31700`.
- Attached persistent storage using PV and PVC.
- Configured CPU and memory requests and limits.
- Used nodeSelector for workload scheduling.

### 4. Persistent Storage

| Application | Persistent Volume | Persistent Volume Claim | Capacity |
|---|---|---|---|
| NGINX | nginx-pv | nginx-pvc | 1Gi |
| Apache | apache-pv | apache-pvc | 1Gi |

- Static Persistent Volumes using HostPath.
- ReadWriteOnce access mode.
- Retain reclaim policy.
- Persistent storage mounted inside application containers.

### 5. Horizontal Pod Autoscaling

- Configured separate HPAs for NGINX and Apache.
- CPU utilization target: 50%.
- Minimum replicas: 2.
- Maximum replicas: 10.
- Used resource requests to calculate CPU utilization.

### 6. Load Generator

- Used BusyBox to generate continuous HTTP requests.
- Tested communication with NGINX and Apache Services.
- Observed application behavior under generated traffic.

**Note:** HTTP traffic does not necessarily create enough CPU load to trigger autoscaling. CPU-intensive load generation may be needed to test HPA scaling.

## 🚀 Deployment Guide

Run these commands from the project root directory.

### Step 1: Create Namespace

```bash
kubectl apply -f namespace/
```

### Step 2: Deploy NGINX Storage

```bash
kubectl apply -f nginx/pv.yaml
kubectl apply -f nginx/pvc.yaml
```

### Step 3: Deploy Apache Storage

```bash
kubectl apply -f apache/pv.yaml
kubectl apply -f apache/pvc.yaml
```

### Step 4: Deploy Applications

```bash
kubectl apply -f nginx/deployment.yaml
kubectl apply -f nginx/service.yaml

kubectl apply -f apache/deployment.yaml
kubectl apply -f apache/service.yaml
```

### Step 5: Configure Autoscaling

```bash
kubectl apply -f autoscaling/
```

### Step 6: Deploy Load Generator

```bash
kubectl apply -f load/
```

## 🔍 Verification

Check all resources:

```bash
kubectl get all -n myapp
```

Check Pods and node placement:

```bash
kubectl get pods -n myapp -o wide
```

Check Services:

```bash
kubectl get svc -n myapp
```

Check persistent storage:

```bash
kubectl get pv
kubectl get pvc -n myapp
```

Check autoscaling:

```bash
kubectl get hpa -n myapp
```

Monitor resource utilization:

```bash
kubectl top pods -n myapp
kubectl top nodes
```

## 🎯 Key Learning Outcomes

- Multi-application deployment using Kubernetes.
- Deployment and ReplicaSet management.
- NodePort Service configuration.
- Static PV and PVC provisioning.
- Persistent volume mounting.
- Node scheduling using nodeSelector.
- CPU and memory resource management.
- Horizontal Pod Autoscaling.
- Application traffic generation.
- Kubernetes resource management using YAML.

## 🔮 Future Improvements

- Ingress Controller and domain-based routing.
- ConfigMaps and Secrets.
- Liveness and Readiness Probes.
- Prometheus and Grafana monitoring.
- Production-grade persistent storage.
- Deployment on Amazon EKS.

## 👨‍💻 Author

**Girish Kumar Lohar**

GitHub: [@girishdevps](https://github.com/girishdevps)

**Focus:** Kubernetes | Docker | Linux | DevOps | Cloud Infrastructure

---

⭐ If you find this project useful, feel free to explore the repository.
