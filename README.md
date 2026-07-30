# Prometheus + Grafana Monitoring on AWS EC2

## Project Overview

This project demonstrates how to monitor an AWS EC2 Linux server using Prometheus, Node Exporter, and Grafana.

The monitoring stack collects real-time CPU, Memory, Disk, Network, and System metrics from an EC2 instance and visualizes them using Grafana dashboards.

---

## Architecture

EC2 Instance
│
├── Node Exporter (9100)
│
├── Prometheus (9090)
│
└── Grafana (3000)

Node Exporter
↓

Prometheus
↓

Grafana Dashboard

---

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Prometheus
- Node Exporter
- Grafana
- Linux
- Systemd
- Git & GitHub

---

## Features

- Monitor EC2 server health
- CPU Usage
- RAM Usage
- Disk Usage
- Network Traffic
- System Load
- Filesystem Usage
- Uptime Monitoring
- Beautiful Grafana Dashboards

---

## Ports Used

| Service | Port |
|----------|------|
| Prometheus | 9090 |
| Node Exporter | 9100 |
| Grafana | 3000 |

---

## Installation

Clone Repository

```bash
git clone https://github.com/YourUsername/prometheus-grafana-monitoring-project.git
```

---

Install Prometheus

```bash
bash scripts/install_prometheus.sh
```

Install Node Exporter

```bash
bash scripts/install_node_exporter.sh
```

Install Grafana

```bash
bash scripts/install_grafana.sh
```

---

## Configure Prometheus

Edit

```bash
sudo nano /etc/prometheus/prometheus.yml
```

Add

```yaml
scrape_configs:

- job_name: "prometheus"

  static_configs:
    - targets: ["localhost:9090"]

- job_name: "node"

  static_configs:
    - targets: ["localhost:9100"]
```

Restart

```bash
sudo systemctl restart prometheus
```

---

## Import Dashboard

Dashboard ID

```
1860
```

or

```
3662
```

---

## Access

Grafana

```
http://EC2-Public-IP:3000
```

Prometheus

```
http://EC2-Public-IP:9090
```

Node Exporter

```
http://EC2-Public-IP:9100/metrics
```

---

## Stress Test

Run

```bash
bash scripts/cpu_stress.sh
```

Observe CPU utilization increasing in Grafana.

---

## Screenshots

- EC2 Instance
- Prometheus Targets
- Grafana Dashboard
- CPU Utilization
- Stress Test

---

## Author

Sumedh Shrikrushn Damodar

Cloud | AWS | DevOps Engineer
