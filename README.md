<div align="center">

# 🛒 ShopKartX

### Production-Style E-Commerce Platform with DevOps, CI/CD & GitOps

**Build → Test → Containerize → Push → GitOps → Deploy → Monitor**

<br>

![DevOps](https://img.shields.io/badge/DevOps-Production%20Workflow-0f172a?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge\&logo=docker\&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestrated-326CE5?style=for-the-badge\&logo=kubernetes\&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=for-the-badge\&logo=jenkins\&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?style=for-the-badge\&logo=argo\&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=for-the-badge\&logo=prometheus\&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboard-F46800?style=for-the-badge\&logo=grafana\&logoColor=white)

<br>

**A complete hands-on DevOps project demonstrating an automated software delivery workflow from Git commit to Kubernetes production readiness.**

<br>

[🚀 Quick Start](#-quick-start) •
[🏗️ Architecture](#️-architecture) •
[🔄 CI/CD](#-cicd-pipeline) •
[☸️ Kubernetes](#️-kubernetes) •
[📊 Monitoring](#-monitoring) •
[⚡ TTM](#-time-to-market-ttm)

</div>

---

# 📸 Project Preview

<div align="center">

### 🛍️ ShopKartX Application

<img src="docs/images/shopkartx-home.png" alt="ShopKartX Home" width="900">

<br><br>

### 📊 Grafana Production Dashboard

<img src="docs/images/grafana-dashboard.png" alt="Grafana Dashboard" width="900">

</div>

> **Note:** Replace the placeholder images inside `docs/images/` with your actual project screenshots.

---

# 🎯 Project Overview

**ShopKartX** is a production-style e-commerce application built to demonstrate how a modern DevOps workflow can automate application delivery.

The project combines:

* React frontend
* Node.js / Express backend
* MySQL database
* Docker containers
* Kubernetes
* Jenkins CI/CD
* Docker Hub
* Argo CD GitOps
* Prometheus
* Grafana
* Automated testing
* Kubernetes rollout verification
* Production readiness checks
* Time-to-Market measurement

The main goal is not only to build an application, but to demonstrate the complete **DevOps lifecycle**.

---

# ✨ Key Highlights

| Capability          | Implementation       |
| ------------------- | -------------------- |
| 🧑‍💻 Application   | React + Node.js      |
| 🗄️ Database        | MySQL                |
| 📦 Containerization | Docker               |
| ☸️ Orchestration    | Kubernetes           |
| 🔨 CI/CD            | Jenkins              |
| 🐳 Image Registry   | Docker Hub           |
| 🔄 GitOps           | Argo CD              |
| 📈 Monitoring       | Prometheus           |
| 📊 Visualization    | Grafana              |
| 🧪 Testing          | Automated API tests  |
| 🔐 Source Control   | Git + GitHub         |
| ⚡ Deployment Metric | TTM                  |
| ❤️ Health Checks    | Kubernetes readiness |
| 🔁 Self Healing     | Argo CD              |

---

# 🏗️ Architecture

```mermaid
flowchart LR

    DEV["👨‍💻 Developer"] --> GIT["GitHub"]

    GIT --> JENKINS["Jenkins CI/CD"]

    JENKINS --> TEST["🧪 Tests"]
    TEST --> BUILD["📦 Docker Build"]

    BUILD --> HUB["🐳 Docker Hub"]

    JENKINS --> MANIFEST["☸️ Kubernetes Manifests"]
    MANIFEST --> GIT

    GIT --> ARGO["🔄 Argo CD"]

    ARGO --> K8S["☸️ Kubernetes Cluster"]

    K8S --> FRONT["🛍️ Frontend"]
    K8S --> BACK["⚙️ Backend"]
    K8S --> DB["🗄️ MySQL"]

    K8S --> PROM["📈 Prometheus"]
    PROM --> GRAF["📊 Grafana"]
```

---

# 🔄 CI/CD Pipeline

The pipeline automates the complete deployment lifecycle.

```mermaid
flowchart TD

    A["👨‍💻 Git Push"] --> B["📥 Jenkins Checkout"]

    B --> C["☸️ Verify Kubernetes"]

    C --> D["⚡ TTM Start"]

    D --> E["🖥️ Frontend Build"]

    E --> F["🧪 Backend Tests"]

    F --> G["🐳 Docker Build"]

    G --> H["☁️ Push to Docker Hub"]

    H --> I["📝 Update Kubernetes Manifests"]

    I --> J["📤 Git Push"]

    J --> K["🔄 Argo CD Sync"]

    K --> L["☸️ Kubernetes Rollout"]

    L --> M["❤️ Production Readiness"]

    M --> N["📊 TTM Report"]

    N --> O["✅ Production Ready"]
```

---

# 🧩 Technology Stack

<div align="center">

| Layer            | Technologies              |
| ---------------- | ------------------------- |
| 🎨 Frontend      | React, Vite, Tailwind CSS |
| ⚙️ Backend       | Node.js, Express          |
| 🗄️ Database     | MySQL                     |
| 📦 Containers    | Docker                    |
| ☸️ Orchestration | Kubernetes                |
| 🔨 CI/CD         | Jenkins                   |
| 🐳 Registry      | Docker Hub                |
| 🔄 GitOps        | Argo CD                   |
| 📈 Metrics       | Prometheus                |
| 📊 Dashboard     | Grafana                   |
| 🧪 Testing       | Node.js API Tests         |
| 🔐 SCM           | GitHub                    |
| 💻 Environment   | WSL2 + Docker Desktop     |

</div>

---

# 📁 Project Structure

```text
ShopKartX/
│
├── admin-panel/
│
├── backend/
│   ├── src/
│   ├── tests/
│   ├── package.json
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── Dockerfile
│
├── database/
│   └── *.sql
│
├── docker/
│
├── kubernetes/
│   ├── namespace.yaml
│   ├── frontend.yaml
│   ├── backend.yaml
│   ├── mysql.yaml
│   └── ...
│
├── argocd/
│   └── shopkartx-application.yaml
│
├── terraform/
│
├── helm/
│
├── monitoring/
│
├── tests/
│
├── Jenkinsfile
├── docker-compose.yml
├── README.md
│
└── docs/
    └── images/
        ├── shopkartx-home.png
        ├── jenkins-pipeline.png
        ├── argocd.png
        ├── grafana-dashboard.png
        └── kubernetes.png
```

---

# 🚀 Quick Start

## 1. Clone Repository

```bash
git clone https://github.com/Salim-0018/ShopKartX.git
cd ShopKartX
```

---

# 🖥️ Local Development

## Frontend

```bash
cd frontend

npm install

npm run dev
```

---

## Backend

```bash
cd backend

npm install

npm run dev
```

---

# 🐳 Docker Compose

From the project root:

```bash
docker compose up -d --build
```

Check containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

Stop:

```bash
docker compose down
```

---

# ☸️ Kubernetes Deployment

## Create Kind Cluster

```bash
kind create cluster \
  --name shopkartx-cluster
```

Verify:

```bash
kubectl get nodes
```

Expected:

```text
NAME                           STATUS   ROLE           AGE
shopkartx-cluster-control-plane Ready    control-plane
```

---

# 📦 Deploy Application

Create namespace:

```bash
kubectl create namespace shopkartx
```

Deploy:

```bash
kubectl apply -f kubernetes/
```

Check resources:

```bash
kubectl get pods -n shopkartx
```

```bash
kubectl get svc -n shopkartx
```

```bash
kubectl get deployments -n shopkartx
```

---

# ❤️ Kubernetes Health

Check pod status:

```bash
kubectl get pods -n shopkartx
```

A healthy deployment should show:

```text
1/1 Running
```

Check rollout:

```bash
kubectl rollout status deployment/shopkartx-frontend -n shopkartx
```

```bash
kubectl rollout status deployment/shopkartx-backend -n shopkartx
```

---

# 🔨 Jenkins CI/CD

Jenkins automates:

```text
GitHub
   ↓
Checkout
   ↓
Frontend Build
   ↓
Backend Test
   ↓
Docker Build
   ↓
Docker Hub Push
   ↓
Kubernetes Manifest Update
   ↓
Git Push
   ↓
Argo CD
   ↓
Kubernetes
   ↓
Production Ready
```

The Jenkins pipeline contains dedicated stages for:

* Checkout
* Kubernetes verification
* TTM start
* Frontend build
* Backend tests
* Docker image build
* Docker Hub push
* Kubernetes manifest update
* GitOps commit
* Argo CD deployment
* Kubernetes rollout
* Production readiness
* TTM reporting

---

# 🧪 Automated Testing

Backend tests can be executed with:

```bash
cd backend

npm test
```

The CI pipeline executes automated backend testing before Docker images are promoted.

Example workflow:

```text
Source Code
     ↓
Install Dependencies
     ↓
Run Tests
     ↓
PASS
     ↓
Docker Build
```

A failed test stops the delivery pipeline before deployment.

---

# 🐳 Docker Images

ShopKartX uses separate images for frontend and backend.

Example:

```text
paul48/shopkartx-frontend:build-17
paul48/shopkartx-backend:build-17
```

Build-specific tags make deployments traceable.

Example:

```text
build-15
build-16
build-17
build-18
```

This allows a deployment to be associated with a specific CI/CD build.

---

# 🔄 GitOps with Argo CD

Argo CD continuously monitors the Kubernetes manifests stored in GitHub.

```mermaid
flowchart LR

    J["Jenkins"] --> G["GitHub"]

    G --> A["Argo CD"]

    A --> K["Kubernetes"]

    K --> P["Running Pods"]

    P --> H["Healthy Application"]

    H --> A

    A -. Self Heal .-> K
```

Argo CD configuration:

```text
Repository:
https://github.com/Salim-0018/ShopKartX.git

Branch:
main

Path:
kubernetes

Destination:
Kubernetes Cluster

Namespace:
shopkartx
```

---

# ♻️ GitOps Self-Healing

Argo CD is configured with automated synchronization.

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
```

This allows Argo CD to:

* Detect configuration drift
* Reconcile Kubernetes resources
* Remove obsolete resources
* Restore desired Git state

---

# 📈 Monitoring

ShopKartX uses:

**Prometheus + Grafana**

Monitoring components:

```text
Kubernetes
     ↓
Node Exporter
     ↓
Kube State Metrics
     ↓
Prometheus
     ↓
Grafana
```

---

# 📊 Grafana Production Dashboard

<div align="center">

<img src="docs/images/grafana-dashboard.png" alt="ShopKartX Grafana Dashboard" width="1000">

</div>

The custom dashboard tracks:

* 🟢 Production health
* 📦 Total pods
* 🟢 Running pods
* 🔁 Pod restarts
* ❤️ Ready containers
* 🖥️ Node CPU
* 🧠 Node memory
* ⚙️ Frontend health
* ⚙️ Backend health
* 🗄️ MySQL health
* ⚡ TTM
* ☸️ Deployment availability

---

# 🔍 Prometheus

Prometheus collects Kubernetes and application-related metrics.

Port:

```text
9090
```

Port-forward:

```bash
kubectl -n monitoring port-forward \
  svc/shopkartx-monitoring-kube-prometheus \
  9090:9090
```

Open:

```text
http://localhost:9090
```

Test:

```text
up
```

---

# 📊 Grafana

Grafana runs inside the monitoring namespace.

Port-forward:

```bash
kubectl -n monitoring port-forward \
  svc/shopkartx-monitoring-grafana \
  3000:80
```

Open:

```text
http://localhost:3000
```

---

# ⚡ Time-to-Market (TTM)

ShopKartX measures the time between:

```text
Deployment Started
        ↓
Production Ready
```

### Build #17 measured result

```text
TTM = 146 seconds

= 2 minutes 26 seconds
```

Pipeline timestamps:

```text
Build Started
2026-09-19T18:09:04Z

Production Ready
2026-09-19T18:11:30Z
```

Calculation:

```text
18:11:30
-
18:09:04
────────
02:26
```

### ⚡ Result

<div align="center">

# 2m 26s

### Measured Production TTM — Build #17

</div>

> This is a measured project pipeline result, not a generic industry benchmark.

---

# 📊 Engineering Metrics

| Metric             |                   Result |
| ------------------ | -----------------------: |
| Production TTM     |          **146 seconds** |
| Production TTM     |               **2m 26s** |
| Frontend readiness |                  **1/1** |
| Backend readiness  |                  **1/1** |
| GitOps             |              **Enabled** |
| Argo CD            |     **Synced / Healthy** |
| Docker Images      |         **Build-tagged** |
| Automated Tests    |              **Enabled** |
| Kubernetes         |              **Running** |
| Monitoring         | **Prometheus + Grafana** |

---

# 🏭 Production Readiness Flow

```mermaid
flowchart TD

    A["Application Build"] --> B{"Tests Passed?"}

    B -- No --> X["❌ Pipeline Failed"]

    B -- Yes --> C["🐳 Docker Image"]

    C --> D["☁️ Docker Hub"]

    D --> E["🔄 GitOps Commit"]

    E --> F["Argo CD Sync"]

    F --> G["☸️ Kubernetes Rollout"]

    G --> H{"Pods Ready?"}

    H -- No --> Y["❌ Deployment Failed"]

    H -- Yes --> I["❤️ Production Ready"]

    I --> J["⚡ TTM Recorded"]
```

---

# 🛡️ Reliability Features

ShopKartX demonstrates:

* Kubernetes readiness checks
* Deployment rollout validation
* Argo CD automated synchronization
* Git-based desired state
* Docker image versioning
* Automated tests
* Production readiness verification
* Monitoring
* TTM measurement

---

# 🔐 Security Notes

Never commit:

```text
.env
credentials
passwords
API tokens
PAT tokens
private keys
AWS secrets
Docker credentials
```

Use environment variables or secret-management solutions.

Example:

```bash
export DATABASE_PASSWORD="your-password"
```

For production environments, use Kubernetes Secrets or a dedicated secret-management platform.

---

# 🧹 Useful Kubernetes Commands

## Pods

```bash
kubectl get pods -n shopkartx
```

## Services

```bash
kubectl get svc -n shopkartx
```

## Deployments

```bash
kubectl get deployments -n shopkartx
```

## Logs

```bash
kubectl logs -n shopkartx <pod-name>
```

## Describe

```bash
kubectl describe pod -n shopkartx <pod-name>
```

## Rollout

```bash
kubectl rollout status deployment/<deployment-name> -n shopkartx
```

---

# 🔄 Argo CD Commands

Check application:

```bash
kubectl get application \
  shopkartx \
  -n argocd
```

Detailed status:

```bash
kubectl get application shopkartx \
  -n argocd \
  -o wide
```

---

# 📊 Monitoring Commands

```bash
kubectl get pods -n monitoring
```

```bash
kubectl get servicemonitors -n monitoring
```

```bash
kubectl get prometheus -n monitoring
```

---

# 🧯 Troubleshooting

## Pod not running

```bash
kubectl get pods -n shopkartx
```

Then:

```bash
kubectl describe pod <pod-name> -n shopkartx
```

Logs:

```bash
kubectl logs <pod-name> -n shopkartx
```

---

## Deployment not ready

```bash
kubectl rollout status \
  deployment/<deployment-name> \
  -n shopkartx
```

---

## Argo CD not synced

```bash
kubectl get application \
  shopkartx \
  -n argocd
```

Check:

```bash
kubectl describe application \
  shopkartx \
  -n argocd
```

---

## Grafana unavailable

Check:

```bash
kubectl get pods -n monitoring
```

Then:

```bash
kubectl -n monitoring port-forward \
  svc/shopkartx-monitoring-grafana \
  3000:80
```

---

# 🧪 End-to-End Validation

Run:

```bash
kubectl get nodes
```

```bash
kubectl get pods -n shopkartx
```

```bash
kubectl get pods -n monitoring
```

```bash
kubectl get application shopkartx -n argocd
```

Expected high-level state:

```text
Kubernetes        → Ready
ShopKartX Pods    → Running
Argo CD           → Synced / Healthy
Prometheus        → Running
Grafana           → Running
```

---

# 🔁 Complete Delivery Lifecycle

```text
             👨‍💻
          Developer
              │
              ▼
          🐙 GitHub
              │
              ▼
         🔨 Jenkins
              │
       ┌──────┼──────┐
       ▼      ▼      ▼
     Build  Test   Docker
       │      │      │
       └──────┴──────┘
              │
              ▼
        🐳 Docker Hub
              │
              ▼
        📝 GitOps Commit
              │
              ▼
          🔄 Argo CD
              │
              ▼
        ☸️ Kubernetes
         ┌────┼────┐
         ▼    ▼    ▼
      Frontend Backend MySQL
              │
              ▼
        📈 Prometheus
              │
              ▼
          📊 Grafana
              │
              ▼
       ❤️ Production Ready
              │
              ▼
         ⚡ TTM Report
```

---

# 🎓 What This Project Demonstrates

This project demonstrates practical knowledge of:

### Linux

* Process management
* Networking
* Shell commands
* Permissions
* Troubleshooting

### Git

* Branching
* Commits
* Rebasing
* GitOps workflow
* Repository management

### Docker

* Dockerfiles
* Images
* Containers
* Docker Compose
* Image tagging

### Kubernetes

* Pods
* Deployments
* Services
* Namespaces
* Rollouts
* Readiness
* Cluster troubleshooting

### Jenkins

* Declarative pipelines
* CI/CD stages
* Automated builds
* Automated tests
* Docker publishing
* GitOps automation

### Argo CD

* GitOps
* Automated synchronization
* Self-healing
* Desired-state deployment

### Monitoring

* Prometheus
* Grafana
* Node metrics
* Kubernetes metrics
* Application health

---

# 💼 Resume Value

This project can be presented as:

> **Production-style e-commerce platform implementing automated CI/CD, Docker containerization, Kubernetes orchestration, Argo CD GitOps deployment, Prometheus/Grafana monitoring, automated testing and measured Time-to-Market from deployment start to production readiness.**

---

# 📸 Recommended Screenshots

For a strong GitHub portfolio, capture these screens:

### 1️⃣ Application

```text
docs/images/shopkartx-home.png
```

Show:

* ShopKartX homepage
* Product cards
* Navigation
* UI

### 2️⃣ Jenkins

```text
docs/images/jenkins-pipeline.png
```

Show:

* Successful build
* Pipeline stages
* Green status

### 3️⃣ Argo CD

```text
docs/images/argocd.png
```

Show:

* `shopkartx`
* Synced
* Healthy
* Kubernetes resources

### 4️⃣ Grafana

```text
docs/images/grafana-dashboard.png
```

Show:

* Production health
* CPU
* Memory
* Pods
* Services
* TTM

### 5️⃣ Kubernetes

```text
docs/images/kubernetes.png
```

Show:

```bash
kubectl get pods -n shopkartx
```

and related resources.

---

# 🌟 Project Goals

The project was designed to demonstrate a complete DevOps workflow rather than only application development.

```text
Code
 ↓
Test
 ↓
Build
 ↓
Package
 ↓
Push
 ↓
GitOps
 ↓
Deploy
 ↓
Monitor
 ↓
Measure
```

---

# 👨‍💻 Author

<div align="center">

## Salim Khan

### DevOps Engineer | Cloud | Kubernetes | CI/CD | GitOps

<br>

[![GitHub](https://img.shields.io/badge/GitHub-Salim--0018-181717?style=for-the-badge\&logo=github)](https://github.com/Salim-0018)

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0A66C2?style=for-the-badge)](https://salimops-portfolio.vercel.app)

</div>

---

# ⭐ Support

If this project helped you understand DevOps, feel free to:

⭐ Star the repository

🍴 Fork the project

💬 Open an issue

📢 Share the project

---

<div align="center">

### 🛒 ShopKartX

**Build. Automate. Deploy. Monitor.**

<br>

`GitHub → Jenkins → Docker → GitOps → Kubernetes → Prometheus → Grafana`

</div>
