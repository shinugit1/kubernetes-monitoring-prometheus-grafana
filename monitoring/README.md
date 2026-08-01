# Monitoring Stack

This folder contains resources related to the Kubernetes monitoring setup.

## Components

- Prometheus
- Grafana
- cAdvisor
- kube-state-metrics
- Node Exporter

## Installation

The monitoring stack is installed using the Prometheus Community Helm Chart.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack
```

## Purpose

The monitoring stack collects metrics from Kubernetes nodes, pods, and containers and visualizes them using Grafana dashboards.