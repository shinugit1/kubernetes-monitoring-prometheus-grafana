# Kubernetes Monitoring Stack with Prometheus & Grafana

A complete Kubernetes monitoring solution built using **Minikube**, **Prometheus**, **Grafana**, **Helm**, and **Nginx**. This project demonstrates how to deploy an application on Kubernetes, collect infrastructure and container metrics, and visualize them through interactive Grafana dashboards.

---

# 📌 Project Overview

Monitoring is an essential part of Kubernetes because it helps track the health and performance of applications and cluster resources.

In this project, an **Nginx application** is deployed on a **Minikube Kubernetes cluster**. **Prometheus** collects metrics from Kubernetes components and containers, while **Grafana** displays those metrics using pre-built dashboards.

The project demonstrates a complete monitoring workflow—from application deployment to real-time visualization.

---

# 🚀 Features

- Deploy an Nginx application on Kubernetes
- Install Prometheus and Grafana using Helm
- Monitor Kubernetes Cluster health
- Monitor Nodes and Pods
- Collect CPU and Memory metrics
- Visualize metrics using Grafana dashboards
- Query metrics using PromQL
- Expose applications using Kubernetes Services
- Access dashboards locally using Port Forwarding

---

# 🛠️ Tech Stack

- Kubernetes (Minikube)
- Docker
- Helm
- Prometheus
- Grafana
- kube-state-metrics
- Node Exporter
- cAdvisor
- PromQL
- kubectl
- Ubuntu (WSL)

---

# 📂 Project Structure

```
kubernetes-monitoring-prometheus-grafana/

├── README.md
├── nginx/
│   ├── deployment.yaml
│   └── service.yaml
│
├── screenshots/
│
├── docs/
│
└── architecture/
```

---

# ⚙️ Project Workflow

1. Start Minikube Cluster
2. Deploy Nginx Application
3. Install Prometheus & Grafana using Helm
4. Verify Pods and Services
5. Expose Grafana and Nginx
6. Explore Prometheus Metrics
7. Visualize Metrics in Grafana Dashboards

---

# 📊 Architecture

Architecture Diagram

```
                +----------------------+
                |      Grafana         |
                |   Dashboards/UI      |
                +----------+-----------+
                           |
                    Prometheus Queries
                           |
                +----------v-----------+
                |     Prometheus       |
                | Metrics Collection   |
                +----------+-----------+
                           |
        +------------------+------------------+
        |                  |                  |
   kube-state-metrics   Node Exporter     cAdvisor
        |                  |                  |
        +------------------+------------------+
                           |
                    Kubernetes Cluster
                           |
                   Nginx Deployment & Pods
```

---

# 📸 Project Screenshots

## Kubernetes Resources

(Add kubectl get pods screenshot)

---

## Running Nginx Application

(Add Welcome to Nginx screenshot)

---

## Grafana Dashboard

(Add Cluster Dashboard screenshot)

---

## Prometheus Metrics

(Add PromQL query screenshot)

---

# 🔍 Sample PromQL Queries

```promql
up
```

```promql
container_memory_usage_bytes
```

```promql
container_cpu_usage_seconds_total
```

```promql
kube_pod_info
```

```promql
node_memory_MemAvailable_bytes
```

---

# 🎯 Learning Outcomes

- Kubernetes Monitoring
- Prometheus Metrics Collection
- Grafana Dashboards
- Helm Package Management
- Kubernetes Services
- Node Exporter
- kube-state-metrics
- PromQL
- Container Monitoring
- Kubernetes Observability

---

# 🚀 Future Improvements

- Monitor custom applications
- Deploy Alertmanager
- Configure Email Alerts
- Monitor multiple Kubernetes clusters
- Deploy on AWS EKS

---

# 👩‍💻 Author

**Shivani Modgill**

DevOps & Cloud Enthusiast

GitHub: *(https://github.com/shinugit1)*