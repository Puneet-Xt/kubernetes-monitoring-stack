# 🚀 Kubernetes Monitoring Stack with Prometheus & Grafana

A production-style Kubernetes monitoring stack built on a **Kind Kubernetes Cluster** using **Prometheus**, **Grafana**, **kube-state-metrics**, and the **NGINX Prometheus Exporter**. This project demonstrates real-time monitoring of Kubernetes cluster health, NGINX application metrics, and resource utilization through custom Grafana dashboards.

---

## 📌 Project Overview

This project showcases how to build an end-to-end monitoring solution for Kubernetes workloads.

The monitoring stack collects metrics from:

* Kubernetes Cluster
* NGINX Application
* Kubernetes Pods
* Cluster Resources

These metrics are scraped by **Prometheus** and visualized using **Grafana** through a custom dashboard.

---

## 🏗️ Architecture


                User Traffic
                      │
                      ▼
               NGINX Service
                      │
                      ▼
              NGINX Deployment
                      │
          NGINX Prometheus Exporter
                      │
                      ▼
                Prometheus Server
                      │
                      ▼
              Grafana Dashboard


---

## 🛠️ Tech Stack

| Technology                | Purpose                    |
| ------------------------- | -------------------------- |
| Kubernetes (Kind)         | Local Kubernetes Cluster   |
| Prometheus                | Metrics Collection         |
| Grafana                   | Visualization & Dashboards |
| kube-state-metrics        | Kubernetes Cluster Metrics |
| NGINX                     | Sample Application         |
| NGINX Prometheus Exporter | NGINX Metrics Exporter     |
| kubectl                   | Kubernetes CLI             |

---

## 📂 Project Structure

```text
kubernetes-monitoring-stack/
│
├── dashboards/
│   └── kubernetes-monitoring-dashboard.json
│
├── manifests/
│   ├── nginx/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── configmap.yaml
│   │
│   └── nginx-exporter/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── servicemonitor.yaml
│
├── screenshots/
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## ✨ Features

* ✅ Kubernetes Cluster Monitoring
* ✅ NGINX Application Monitoring
* ✅ Real-time Metrics Collection
* ✅ Custom Grafana Dashboard
* ✅ Prometheus Integration
* ✅ kube-state-metrics Integration
* ✅ Resource Usage Monitoring
* ✅ Production-style Dashboard Layout

---

## 📊 Dashboard Metrics

### 🟢 Cluster Overview

* Running Pods
* Ready Nodes
* Total Namespaces
* Cluster CPU Usage
* Cluster Memory Usage

---

### 🌐 NGINX Metrics

* Active Connections
* Accepted Connections
* Handled Connections
* Reading Connections
* Writing Connections
* Waiting Connections

---

### 💻 Resource Monitoring

* NGINX CPU Usage
* NGINX Memory Usage
* NGINX CPU Trend
* NGINX Memory Trend
* Pod CPU Usage
* Pod Memory Usage

---

## 🚀 Deployment Steps

### Clone Repository

```bash
git clone https://github.com/Puneet-Xt/kubernetes-monitoring-stack.git
cd kubernetes-monitoring-stack
```

### Deploy NGINX

```bash
kubectl apply -f manifests/nginx/
```

### Deploy NGINX Exporter

```bash
kubectl apply -f manifests/nginx-exporter/
```

### Verify Resources

```bash
kubectl get pods
kubectl get svc
```

---

## 📈 Access Monitoring

### Grafana

```
http://localhost:3000
```

### Prometheus

```
http://localhost:9090
```

---

## 📷 Dashboard Screenshots

### Kubernetes Monitoring Dashboard

> Add your Grafana dashboard screenshot here.

---

### Prometheus Targets

> Add Prometheus targets screenshot here.

---

## 📊 Sample Dashboard

The custom Grafana dashboard provides visibility into:

* Kubernetes Cluster Health
* NGINX Application Metrics
* CPU Utilization
* Memory Utilization
* Pod Resource Consumption
* Connection Statistics

---

## 📁 Dashboard Export

The Grafana dashboard JSON file is available inside:

```text
dashboard/Kubernetes_monitoring_dashboard.json
```

It can be imported directly into Grafana.

---

## 🔮 Future Improvements

* Grafana Alerting
* Alertmanager Integration
* Email Notifications
* Slack Notifications
* Multi-Node Kubernetes Cluster
* Node Exporter Integration
* Long-term Metrics Storage

---

## 👨‍💻 Author

**Puneet Choudhary**

GitHub: https://github.com/Puneet-Xt

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.
