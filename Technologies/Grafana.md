# Grafana: Data Visualization - From Beginner to Expert

## 1. Introduction (Beginner)

### What is Grafana?
Grafana is a multi-platform, open-source analytics and interactive visualization web application. It allows you to query, visualize, alert on, and understand your metrics no matter where they are stored. It is the industry standard for creating operational dashboards for software, infrastructure, and IoT devices.

### Core Concepts
- **Data Source**: The backend database where your data lives. Grafana doesn't store data; it pulls it from Data Sources like Prometheus, InfluxDB, MySQL, Elasticsearch, or AWS CloudWatch.
- **Dashboard**: A collection of panels arranged on a grid. Dashboards are highly customizable and can be shared.
- **Panel**: The basic building block of a dashboard. It represents a single visualization (e.g., a line graph, a gauge, a table, a heat map).
- **Query**: The code written within a panel to extract specific data from the Data Source (e.g., a PromQL query for Prometheus, or an SQL query for MySQL).

## 2. Architecture & Components (Intermediate)

### The Grafana Ecosystem
Grafana sits on top of your observability stack. A typical modern stack consists of:
1. **Telegraf/Exporters**: Agents running on servers/devices collecting raw data.
2. **Prometheus/InfluxDB**: The time-series database storing the data.
3. **Grafana**: The UI layer querying the database and rendering the visuals.

### Users and Organizations
Grafana supports multi-tenancy. You can create different "Organizations" which act as isolated environments. Within an Organization, you can define Users, Teams, and assign permissions (Admin, Editor, Viewer).

### Alerting
Grafana contains an embedded alerting engine. You can configure rules on your panels (e.g., "If average CPU usage > 90% for 5 minutes"). When an alert triggers, Grafana can send notifications via Slack, Email, PagerDuty, Webhooks, etc.

## 3. Practical Usage & Examples (Intermediate)

### Running Grafana Locally (Docker)

```bash
docker run -d -p 3000:3000 --name=grafana grafana/grafana-enterprise
```
*Access via `http://localhost:3000` (Default login: admin/admin).*

### Creating Your First Panel (Prometheus Data Source)
1. Navigate to **Connections -> Data Sources** and add "Prometheus". Enter the URL (e.g., `http://localhost:9090`).
2. Create a new Dashboard and add an Empty Panel.
3. In the query editor, select your Prometheus Data Source.
4. Enter a PromQL query, for example, to get total memory usage:
   ```promql
   node_memory_MemTotal_bytes - node_memory_MemFree_bytes - node_memory_Buffers_bytes - node_memory_Cached_bytes
   ```
5. On the right-side options pane, change the **Unit** to `bytes` so Grafana formats it automatically (e.g., 4.2 GB instead of 4200000000).

### Dashboard as Code (JSON Example)
Every dashboard in Grafana is represented as a JSON model. You can view, export, and import this JSON.
```json
{
  "title": "Robot Telemetry",
  "panels": [
    {
      "type": "gauge",
      "title": "Battery Voltage",
      "datasource": "Prometheus",
      "targets": [
        {
          "expr": "robot_battery_voltage_volts",
          "refId": "A"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "min": 10,
          "max": 14,
          "thresholds": {
            "mode": "absolute",
            "steps": [
              { "color": "red", "value": null },
              { "color": "yellow", "value": 11.0 },
              { "color": "green", "value": 12.0 }
            ]
          }
        }
      }
    }
  ]
}
```

## 4. Advanced Concepts & Best Practices (Expert)

### Variables and Templating
Instead of hardcoding a server name in your queries, you can create a Dashboard Variable. 
- Create a variable named `$robot_id` that queries Prometheus for all available robot IDs.
- In your panels, change the query to use the variable: `robot_battery_voltage_volts{id="$robot_id"}`.
- This creates a dropdown at the top of the dashboard, allowing users to switch contexts instantly without editing queries.

### Provisioning
In a production environment, you should never click around the UI to add Data Sources or Dashboards. Grafana supports "Provisioning" via YAML files. When Grafana boots up, it reads these files and automatically configures everything. This allows you to keep your dashboards in version control (Git) alongside your code.

### Grafana Loki and Tempo Integrations
Grafana is expanding beyond metrics.
- **Loki**: Grafana's log aggregation system (like ELK, but more lightweight). You can correlate logs directly with metric spikes in the same dashboard.
- **Tempo**: Grafana's distributed tracing backend. Allows you to visualize the exact path a request took through your microservices.

### Data Links and Drill-downs
You can configure data in one panel (e.g., a table row showing an erroring microservice) to contain a hyperlink. Clicking that link can take the user to a completely different dashboard tailored to that specific microservice, automatically passing the service name as a variable parameter in the URL.
