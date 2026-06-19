---
title: "Systems Monitoring with Prometheus"
date: "2026-06-18"
author: "Grabber Team"
tags: ["Prometheus", "Monitoring", "DevOps", "Metrics"]
---

# Systems Monitoring with Prometheus

![Software Hero](/home/thathsara/.gemini/antigravity/brain/7ca2dc5d-fbe1-43f1-943a-59f4b4dd2d43/software_hero_1781771833467.png)

Prometheus is the flagship open-source monitoring and alerting toolkit of the Cloud Native Computing Foundation. It revolutionized monitoring by utilizing a highly efficient Time-Series Database (TSDB) and a pull-based architecture.

## The Pull Model
Unlike systems that wait for applications to push data, Prometheus actively reaches out (scrapes) HTTP endpoints (usually `/metrics`) on your applications to fetch the latest metrics. This makes Prometheus incredibly robust—if a service crashes, Prometheus immediately knows it can't scrape it.

```mermaid
graph TD
    subgraph Prometheus Server
        TSDB[(Time Series Database)]
        Scraper((Scraper))
        PromQL[PromQL Engine]
        Scraper -->|Writes| TSDB
        PromQL -->|Reads| TSDB
    end
    
    subgraph Targets
        App1[Robot Telemetry Service :8000/metrics]
        App2[Auth Service :8080/metrics]
    end
    
    Scraper -->|HTTP GET| App1
    Scraper -->|HTTP GET| App2
```

## The Data Model
Data is stored as timestamped values belonging to a metric and labeled dimensions. For example: `cpu_usage{host="server-1", core="0"} 85.3`. These labels unlock the power of **PromQL**, Prometheus's flexible query language for slicing and dicing data.

### Core Metric Types
1. **Counter:** A cumulative metric that only goes up (e.g., total requests).
2. **Gauge:** A metric that goes up and down (e.g., current memory, battery voltage).
3. **Histogram:** Samples observations and counts them in buckets (e.g., request latencies).
4. **Summary:** Similar to a histogram but calculates quantiles client-side.

By combining Prometheus with Grafana, you gain unparalleled observability into everything from massive Kubernetes clusters to edge IoT devices.
