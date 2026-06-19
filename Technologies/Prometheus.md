# Prometheus: Systems Monitoring - From Beginner to Expert

## 1. Introduction (Beginner)

### What is Prometheus?
Prometheus is an open-source systems monitoring and alerting toolkit originally built at SoundCloud. It is now a standalone open source project and a flagship project of the Cloud Native Computing Foundation (CNCF). It is designed to record real-time metrics in a time-series database (TSDB) using a pull model.

### Core Concepts
- **Time-Series Data**: Data is stored as streams of timestamped values belonging to the same metric and the same set of labeled dimensions. (e.g., `cpu_usage{host="server-1", core="0"} 85.3 @1623456789`).
- **Pull Model**: Unlike tools that expect applications to push data to them, Prometheus actively reaches out ("scrapes") a specified HTTP endpoint (usually `/metrics`) on your applications to fetch the data.
- **Labels**: Key-value pairs attached to metrics that allow for powerful multi-dimensional data querying.
- **PromQL**: Prometheus Query Language, a highly flexible language used to extract, aggregate, and manipulate time-series data.

## 2. Architecture & Components (Intermediate)

### The Prometheus Ecosystem
1. **Prometheus Server**: The core component that scrapes and stores time-series data.
2. **Exporters**: Small helper programs running on target machines that translate existing metrics (from databases, hardware, etc.) into Prometheus format. (e.g., Node Exporter for Linux server stats, MySQL Exporter).
3. **Client Libraries**: Libraries (available in Go, Java, Python, Ruby, etc.) that let you easily instrument your own application code to expose a `/metrics` endpoint.
4. **Pushgateway**: An intermediary service for short-lived jobs (like a cron script). The script pushes data to the Pushgateway, and Prometheus later pulls it from there.
5. **Alertmanager**: A separate component that handles alerts sent by Prometheus servers. It takes care of deduplicating, grouping, and routing them to the correct receiver (Email, PagerDuty, Slack).

### Metric Types
Prometheus client libraries offer four core metric types:
- **Counter**: A cumulative metric that only ever goes up (e.g., total HTTP requests, total errors).
- **Gauge**: A metric that can go up and down arbitrarily (e.g., current memory usage, temperature, queue size).
- **Histogram**: Samples observations (usually things like request durations) and counts them in configurable buckets. It also provides a sum of all observed values.
- **Summary**: Similar to a histogram, but calculates configurable quantiles (e.g., 99th percentile latency) on the client side.

## 3. Practical Usage & Examples (Intermediate)

### Configuring Prometheus (`prometheus.yml`)
This configuration tells Prometheus to scrape itself and one external application running on port 8000.

```yaml
global:
  scrape_interval: 15s # How often to scrape targets

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "robot-telemetry-service"
    static_configs:
      - targets: ["localhost:8000"]
        labels:
          environment: "production"
```

### Exposing Metrics in Python (FastAPI/Flask Example)

**Installation:**
```bash
pip install prometheus-client
```

**Code (app.py):**
```python
from prometheus_client import start_http_server, Summary, Counter, Gauge
import random
import time

# Create a metric to track time spent and requests made.
REQUEST_TIME = Summary('request_processing_seconds', 'Time spent processing request')
# Create a counter for total processed jobs
JOBS_PROCESSED = Counter('jobs_processed_total', 'Total jobs processed')
# Create a gauge for current active workers
ACTIVE_WORKERS = Gauge('active_workers', 'Number of currently active workers')

@REQUEST_TIME.time()
def process_request():
    """A dummy function that takes some time."""
    time.sleep(random.random())
    JOBS_PROCESSED.inc() # Increment the counter

if __name__ == '__main__':
    # Start up the server to expose the metrics.
    start_http_server(8000) # Prometheus will scrape http://localhost:8000/metrics
    
    ACTIVE_WORKERS.set(5) # Set gauge to 5
    
    # Generate some requests.
    while True:
        process_request()
```

## 4. Advanced Concepts & Best Practices (Expert)

### Relabeling (Relabel Configs)
Relabeling is a powerful tool used in `prometheus.yml` that allows you to rewrite the label set of a target *before* it is scraped. This is heavily used in dynamic environments like Kubernetes (Service Discovery) to map internal cluster metadata into Prometheus labels, or to drop specific targets based on label matches.

### Recording Rules
If you have a very complex, computationally expensive PromQL query that powers a dashboard, calculating it on-the-fly every time a user loads the dashboard can crash Prometheus. Recording Rules allow you to pre-compute these expressions on a schedule and save the result as a new, totally separate set of time series.

### Alerting Rules
Similar to recording rules, alerting rules evaluate PromQL expressions. If the expression returns a result, an alert is fired.
```yaml
groups:
- name: HardwareAlerts
  rules:
  - alert: HighCPUUsage
    expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 85
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage on {{ $labels.instance }}"
```

### High Availability (HA) & Long Term Storage
A single Prometheus server has limits on how much data it can hold (limited by local disk space) and represents a single point of failure.
- **HA Setup**: Run two identical Prometheus servers scraping the exact same targets. Alertmanager handles the deduplication of the resulting alerts.
- **Long Term Storage (Thanos / Cortex / Mimir)**: Prometheus is not designed for years of historical data. Tools like Thanos inject themselves into the Prometheus workflow, taking old data blocks and uploading them to cheap object storage (like AWS S3) while providing a unified query layer across multiple Prometheus instances.
