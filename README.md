# Production Monitoring & Alerting System

A complete monitoring pipeline built with Prometheus, Grafana, Alertmanager, Blackbox Exporter, Node Exporter, and a Python sample application. Alerts are routed to Slack in real time.

---

## Architecture

```
Food Delivery App (Python Flask)
         |
         ▼
+--------+----------+------------------+
|        |                             |
Node     App Metrics    Blackbox Exporter
Exporter (/metrics)     (HTTP Probes)
|        |                             |
+--------+----------+------------------+
                    |
                    ▼
              Prometheus
              (Scrapes + Evaluates Rules)
                    |
          +---------+---------+
          |                   |
          ▼                   ▼
    Alertmanager          Grafana
    (Routes Alerts)       (Dashboards)
          |
          ▼
        Slack
     (#new-channel)
```

All services run in Docker containers connected via a shared Docker network (`monitor-net`).

---

## Services & Ports

| Service           | Port  | Purpose                            |
|-------------------|-------|------------------------------------|
| Prometheus        | 9090  | Metrics collection & alert rules   |
| Grafana           | 3000  | Visualization dashboards           |
| Alertmanager      | 9093  | Alert routing to Slack             |
| Node Exporter     | 9100  | Host CPU, memory, disk metrics     |
| Python App        | 8000  | Sample app with custom metrics     |
| Blackbox Exporter | 9115  | External endpoint probing          |

---

## How to Run

### Prerequisites
- Docker
- Docker Compose v2 (or v1.29+)
- WSL2 (if on Windows)

### Start the stack

```bash
# Clone or extract the repository
cd prometrheus-grafana-realworld-use-case

# Start all services
docker compose up -d --build

# Verify all containers are running
docker compose ps
```

### Access the services

| Service      | URL                        | Credentials       |
|--------------|----------------------------|-------------------|
| Prometheus   | http://localhost:9090      | None              |
| Grafana      | http://localhost:3000      | admin / admin123  |
| Alertmanager | http://localhost:9093      | None              |
| Python App   | http://localhost:8000      | None              |
| App Metrics  | http://localhost:8000/metrics | None           |

### Stop the stack

```bash
docker compose down
```

---

## Task 1: Monitoring Stack Setup

All services are defined in `docker-compose.yml` and connected via the `monitor-net` Docker bridge network.

Services deployed:
- Prometheus
- Grafana
- Alertmanager
- Node Exporter
- Python App (custom-built)
- Blackbox Exporter

---

## Task 2: System Monitoring — Node Exporter

Node Exporter runs on port `9100` and exposes host-level metrics. Prometheus scrapes it every 15 seconds.

### Scrape config in `prometheus/prometheus.yml`

```yaml
- job_name: 'node-exporter'
  static_configs:
    - targets: ['node-exporter:9100']
```

### PromQL Queries

**CPU usage rate:**
```promql
rate(node_cpu_seconds_total[1m])
```

**Available memory in bytes:**
```promql
node_memory_MemAvailable_bytes
```

**CPU usage percentage (more readable):**
```promql
100 * (1 - avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[1m])))
```

**Disk usage percentage:**
```promql
100 - ((node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100)
```

---

## Task 3: Application Monitoring — Python App

A Flask application (`app/python-exporter/app.py`) exposes Prometheus metrics at `/metrics`.

### Metrics Exposed

| Metric | Type | Description |
|--------|------|-------------|
| `app_requests_total` | Counter | Total HTTP requests by method, endpoint, status |
| `app_latency_seconds` | Histogram | Request latency with configurable buckets |
| `app_temperature_celsius` | Gauge | Simulated server temperature |
| `app_queue_size` | Gauge | Simulated processing queue size |

### Sample /metrics output

```
# HELP app_requests_total Total number of HTTP requests
# TYPE app_requests_total counter
app_requests_total{endpoint="/",method="GET",status="200"} 15.0

# HELP app_latency_seconds HTTP request latency in seconds
# TYPE app_latency_seconds histogram
app_latency_seconds_bucket{endpoint="/",le="0.1"} 10.0
app_latency_seconds_bucket{endpoint="/",le="0.5"} 14.0

# HELP app_temperature_celsius Simulated server temperature
# TYPE app_temperature_celsius gauge
app_temperature_celsius 67.43

# HELP app_queue_size Number of items in the processing queue
# TYPE app_queue_size gauge
app_queue_size 12.0
```

### Endpoints

| Endpoint  | Description                     |
|-----------|---------------------------------|
| `/`       | Main API response               |
| `/order`  | Simulates order placement       |
| `/health` | Health check                    |
| `/metrics`| Prometheus scrape endpoint      |

---

## Task 4: External Monitoring — Blackbox Exporter

The Blackbox Exporter probes external HTTP endpoints and reports availability and response time.

### Monitored Endpoints

| Endpoint                    | Purpose                      |
|-----------------------------|------------------------------|
| `https://www.google.com`    | External internet check      |
| `http://python-app:8000/health` | Internal app health check |

### Scrape config in `prometheus/prometheus.yml`

```yaml
- job_name: 'blackbox'
  metrics_path: /probe
  params:
    module: [http_2xx]
  static_configs:
    - targets:
        - https://www.google.com
        - http://python-app:8000/health
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox-exporter:9115
```

### PromQL Queries

**Is the endpoint up? (1 = up, 0 = down):**
```promql
probe_success
```

**How long did the probe take?**
```promql
probe_duration_seconds
```

**Only show down endpoints:**
```promql
probe_success == 0
```

---

## Task 5: Alert Rules

Alert rules are defined in `prometheus/alert_rules.yml`.

### Alert 1 — High CPU Usage

```yaml
alert: HighCPUUsage
expr: >
  100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) by (instance)) > 80
for: 2m
labels:
  severity: critical
```

**Logic:** Fires when CPU usage exceeds 80% averaged over 5 minutes, sustained for 2 minutes. Prevents false positives from brief CPU spikes.

### Alert 2 — Endpoint Down

```yaml
alert: EndpointDown
expr: probe_success == 0
for: 1m
labels:
  severity: critical
```

**Logic:** Fires when a Blackbox probe returns 0 (failure) for more than 1 minute. Covers both external sites and internal app endpoints.

### Alert 3 — High Request Latency

```yaml
alert: HighRequestLatency
expr: >
  histogram_quantile(0.95, rate(app_latency_seconds_bucket[5m])) > 1
for: 2m
labels:
  severity: warning
```

**Logic:** Fires when the 95th percentile latency of the Python app exceeds 1 second over a 5-minute window. Uses histogram_quantile for accurate tail latency measurement.

### Alert 4 — High Memory Usage

```yaml
alert: HighMemoryUsage
expr: >
  100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) > 85
for: 2m
labels:
  severity: warning
```

**Logic:** Fires when memory usage exceeds 85% for 2 minutes.

### Alert 5 — High Temperature

```yaml
alert: HighTemperature
expr: app_temperature_celsius > 80
for: 1m
labels:
  severity: critical
```

**Logic:** Fires when the simulated server temperature gauge exceeds 80°C for 1 minute.

---

## Task 6: Alertmanager + Slack Integration

Alertmanager is configured in `alertmanager/alertmanager.yml` to route all alerts to the `#new-channel` Slack channel.

### Configuration

```yaml
global:
  slack_api_url: '<SLACK_WEBHOOK_URL>'

route:
  receiver: 'default-slack'
  routes:
    - match:
        severity: critical
      receiver: 'critical-slack'
    - match:
        severity: warning
      receiver: 'warning-slack'
```

### Routing Logic

| Severity | Receiver       | Emoji |
|----------|----------------|-------|
| critical | critical-slack | 🔥    |
| warning  | warning-slack  | ⚠️    |
| info     | info-slack     | ℹ️    |
| default  | default-slack  | 🔔    |

All receivers route to `#new-channel`. Critical alerts suppress duplicate warning alerts for the same instance via inhibit rules.

### How to Test Slack Alerts

```bash
# Stop the python app to trigger EndpointDown alert
docker compose stop python-app

# Watch Prometheus alerts page
# http://localhost:9090/alerts
# Wait 1-2 minutes for status to change from Pending → Firing

# Check #new-channel in Slack for the alert message

# Restore the app
docker compose start python-app
```

---

## Task 7: Grafana Dashboard

The dashboard `Node Exporter Overview` is pre-provisioned and available at:
```
http://localhost:3000/d/node-overview/node-exporter-overview
```

### Panels

| Panel | PromQL Query | Description |
|-------|-------------|-------------|
| CPU Usage | `sum(rate(node_cpu_seconds_total{mode!="idle"}[1m])) by (instance)` | Non-idle CPU across all cores |
| Memory Available | `node_memory_MemAvailable_bytes` | Free memory in bytes |
| Request Rate | `rate(app_requests_total[1m])` | App requests per second |
| Latency p95 | `histogram_quantile(0.95, rate(app_latency_seconds_bucket[5m]))` | 95th percentile latency |
| Endpoint Availability | `probe_success` | 1 = up, 0 = down per endpoint |

### Provisioning

The datasource and dashboard are auto-provisioned via:
- `grafana/provisioning/datasources/datasource.yml` — registers Prometheus
- `grafana/provisioning/dashboards/dashboards.yml` — loads dashboard JSON files
- `grafana/dashboards/node_exporter_dashboard.json` — dashboard definition

---

## Repository Structure

```
.
├── docker-compose.yml
├── prometheus/
│   ├── prometheus.yml          # Scrape config + Alertmanager connection
│   ├── alert_rules.yml         # 5 alerting rules
│   └── recording_rules.yml     # Pre-computed CPU rate rule
├── alertmanager/
│   └── alertmanager.yml        # Slack routing config
├── app/
│   └── python-exporter/
│       ├── app.py              # Flask app with Prometheus metrics
│       ├── requirements.txt
│       └── Dockerfile
├── exporters/
│   └── blackbox_exporter/
│       └── blackbox.yml        # HTTP probe module config
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── datasource.yml
│   │   └── dashboards/
│   │       └── dashboards.yml
│   └── dashboards/
│       └── node_exporter_dashboard.json
└── README.md
```

---

## Evaluation Criteria Coverage

| Criteria | Implementation |
|----------|---------------|
| Setup & Architecture | Docker Compose with 6 services on shared network |
| Metrics Collection | Node Exporter (system) + Python app (custom) + Blackbox (external) |
| PromQL Usage | CPU rate, memory, latency p95, probe_success, histogram_quantile |
| Alerting Correctness | 5 rules with for clauses, severity labels, descriptive annotations |
| Grafana Dashboards | Pre-provisioned Node Exporter dashboard with all required panels |
| Documentation | This README |
