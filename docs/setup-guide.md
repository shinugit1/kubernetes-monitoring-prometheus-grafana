# Kubernetes Monitoring Stack - Setup Guide

## Prerequisites

- Ubuntu (WSL)
- Docker
- Minikube
- kubectl
- Helm

---

## Start Minikube

```bash
minikube start
```

---

## Verify Cluster

```bash
kubectl get nodes
```

---

## Deploy Nginx Application

```bash
kubectl apply -f nginx/deployment.yaml
kubectl apply -f nginx/service.yaml
```

---

## Verify Deployment

```bash
kubectl get pods

kubectl get deployments

kubectl get services
```

---

## Install Prometheus & Grafana

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack
```

---

## Verify Monitoring Stack

```bash
kubectl get pods
```

---

## Access Grafana

```bash
kubectl port-forward svc/monitoring-grafana 3000:80
```

Open:

http://localhost:3000

---

## Useful Commands

```bash
kubectl describe pod <pod-name>

kubectl logs <pod-name>

helm list

kubectl get all
```