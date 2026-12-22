# Introduction to Grafana

## 1. What Is Grafana?

**Grafana** is an open-source observability and data visualization platform used to monitor, analyze, and visualize metrics collected from infrastructure, applications, and services.

While Prometheus is responsible for collecting and storing time-series metrics, Grafana provides advanced visualization capabilities that help DevOps engineers interpret monitoring data.

Grafana connects to Prometheus as a **data source** and uses PromQL (Prometheus Query Language) to retrieve metrics for visualization.

### Why Do We Need Grafana?

Although Prometheus includes a built-in web interface for querying and graphing metrics, its visualization capabilities are relatively basic.

Grafana provides a more comprehensive monitoring experience through customizable dashboards.

**Key Benefits:**

- **Centralized Monitoring:** Visualize metrics from multiple systems and services in a single dashboard.
- **Anomaly Detection:** Identify unusual patterns, resource spikes, and performance degradation through metric visualization.
- **Custom Dashboards:** Create dashboards tailored to infrastructure, applications, and operational requirements.
- **Multiple Data Sources:** Connect to Prometheus and other supported data sources.
- **Historical Analysis:** Analyze performance trends over different time periods.
- **Alerting:** Configure alert rules and notifications using Grafana Alerting.
- **Improved Troubleshooting:** Correlate different metrics to investigate system issues.

### Example: Kubernetes Monitoring

Consider a Kubernetes cluster running multiple microservices.

Grafana can display:

- CPU utilization across worker nodes.
- Memory consumption.
- Container resource utilization.
- Pod restart counts.
- Kubernetes node availability.
- Application request rates.
- Application response times.

These visualizations help DevOps engineers identify abnormal behavior and investigate potential issues.

**Important:** Grafana does not automatically collect these metrics. It queries data sources such as Prometheus, which collect and store the monitoring data. Application-specific metrics must also be exposed and scraped before Grafana can display them.

---

## 2. Grafana Integration with Prometheus

Grafana is commonly integrated with Prometheus to provide advanced monitoring dashboards.

In our previous project, we deployed the **kube-prometheus-stack** Helm chart on Amazon EKS.

The Helm chart installed several monitoring components, including:

| Component | Purpose |
|---|---|
| Prometheus | Collects and stores monitoring metrics |
| Grafana | Visualizes metrics through dashboards |
| Alertmanager | Manages and routes Prometheus alerts |
| Prometheus Operator | Manages Prometheus-related Kubernetes resources |
| Node Exporter | Exposes operating system metrics from worker nodes |
| kube-state-metrics | Exposes Kubernetes object-state metrics |

Grafana is already deployed as part of the monitoring stack, assuming it has not been disabled in the Helm chart configuration.

### How Grafana Works with Prometheus

The monitoring workflow is:

1. **Metrics Collection:** Exporters and instrumented applications expose metrics.
2. **Prometheus Scraping:** Prometheus periodically retrieves metrics from configured targets.
3. **Metrics Storage:** Prometheus stores collected metrics in its time-series database.
4. **Grafana Queries:** Grafana connects to Prometheus and executes PromQL queries.
5. **Data Visualization:** Grafana displays the query results using dashboards and panels.
6. **Monitoring and Analysis:** DevOps engineers use dashboards to identify trends, anomalies, and performance issues.

### Prometheus vs. Grafana

| Prometheus | Grafana |
|---|---|
| Monitoring and alerting toolkit | Observability and visualization platform |
| Collects and stores metrics | Queries and visualizes monitoring data |
| Uses PromQL to analyze metrics | Supports PromQL through its Prometheus data source |
| Includes basic graphing capabilities | Provides advanced dashboards and visualizations |
| Evaluates Prometheus alerting rules | Supports its own alerting capabilities |
| Primarily a metrics backend | Primarily a visualization and observability interface |

**Key Concept:** Prometheus and Grafana complement each other. Prometheus provides the monitoring data, while Grafana makes that data easier to understand and analyze.

---

## 3. Accessing the Grafana Web Interface

Since Grafana was deployed using the kube-prometheus-stack Helm chart [Install Prometheus Stack project](/projects/Install%20Prometheus%20Stack%20in%20Kubernetes/README.md), it runs as a Kubernetes service in the `monitoring` namespace.

### Step 1: Verify Grafana Is Running

Check the monitoring pods:

`kubectl get pods -n monitoring`

Verify that the Grafana pod is running.

You can also check the Grafana service:

`kubectl get svc -n monitoring`

In our deployment, the Grafana service is named:

`monitoring-grafana`

### Step 2: Access Grafana Using Port Forwarding

Run the following command:

`kubectl port-forward service/monitoring-grafana -n monitoring 8080:80`

**Command Explanation:**

| Parameter | Description |
|---|---|
| `kubectl port-forward` | Forwards traffic from the local machine to a Kubernetes resource |
| `service/monitoring-grafana` | Kubernetes service associated with Grafana |
| `-n monitoring` | Specifies the monitoring namespace |
| `8080:80` | Maps local port 8080 to Grafana's service port 80 |

This command allows Grafana to be accessed locally without exposing the service publicly.

### Step 3: Open the Grafana Web Interface

Open a web browser and navigate to:

**http://127.0.0.1:8080/**

The Grafana login page should appear.

**Note:** Use HTTP rather than HTTPS unless TLS has been explicitly configured. Kubernetes port forwarding does not automatically provide HTTPS.

### Step 4: Retrieve the Grafana Administrator Password

Grafana administrator credentials are typically stored in a Kubernetes Secret created during the Helm installation.

In our deployment, the Secret is named:

`monitoring-grafana`

Retrieve the administrator password using:

`kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo`

**Command Explanation:**

| Command | Purpose |
|---|---|
| `kubectl get secret` | Retrieves a Kubernetes Secret |
| `-n monitoring` | Specifies the namespace |
| `monitoring-grafana` | Name of the Grafana Secret |
| `-o jsonpath="{.data.admin-password}"` | Extracts the Base64-encoded administrator password |
| `base64 --decode` | Decodes the password |
| `echo` | Prints a newline after the decoded output |

The default administrator username is commonly:

`admin`

Use the retrieved password to sign in.

**Security Considerations:**

- Avoid sharing administrator credentials.
- Do not commit passwords or decoded Kubernetes Secrets to GitHub.
- Use appropriate access controls for shared or production environments.
- Consider configuring centralized authentication and role-based access control.

---

## 4. Understanding Grafana Dashboards

A **Grafana Dashboard** is a collection of one or more visualization panels used to monitor and analyze data.

Dashboards provide a centralized view of metrics from infrastructure, applications, and services.

Each dashboard can contain multiple panels displaying different metrics.

### Key Features of Grafana Dashboards

**1. Multiple Visualizations**

A dashboard can display different types of visualizations, including:

- Time-series graphs.
- Gauges.
- Stat panels.
- Tables.
- Bar charts.
- Heatmaps.

**2. Customizable Layouts**

Users can create their own dashboards and organize panels according to their monitoring requirements.

Panels can be:

- Added.
- Removed.
- Moved.
- Resized.
- Configured independently.

**3. Time Range Selection**

Grafana allows users to analyze metrics over different time periods.

Examples:

- Last 5 minutes.
- Last 15 minutes.
- Last hour.
- Last 24 hours.
- Custom time ranges.

**4. Dashboard Variables**

Variables allow dashboards to dynamically filter displayed data.

For example, a Kubernetes monitoring dashboard might include variables for:

- Cluster.
- Namespace.
- Node.
- Pod.
- Application.

Instead of creating separate dashboards for every node, users can select a node from a dropdown menu.

**5. Dashboard Refresh**

Grafana dashboards can automatically refresh at configured intervals to display updated monitoring data.

### Example: Kubernetes Monitoring Dashboard

A Kubernetes dashboard might include:

| Panel | Metric |
|---|---|
| Cluster CPU Usage | CPU utilization across worker nodes |
| Cluster Memory Usage | Memory utilization |
| Node Availability | Node readiness status |
| Running Pods | Number of running pods |
| Pod Restarts | Container restart counts |
| Network Traffic | Bytes transmitted and received |
| Disk Utilization | Available and used disk space |

This provides a consolidated view of Kubernetes infrastructure health.

---

## 5. Understanding Grafana Panels

A **Panel** is the fundamental visualization building block of a Grafana dashboard.

Each panel displays data retrieved from a configured data source.

A panel generally consists of two main components:

1. **Query:** Defines which data should be retrieved.
2. **Visualization:** Defines how the retrieved data should be displayed.

### 5.1 Panel Query

Each panel includes a query editor appropriate for its selected data source.

For Prometheus, Grafana uses PromQL.

For example, a panel displaying available memory might use:

`node_memory_MemAvailable_bytes`

A panel displaying CPU utilization might use:

`100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))`

Grafana executes the query against Prometheus and displays the returned data.

A panel can contain multiple queries, depending on the visualization requirements.

### 5.2 Panel Visualization

The visualization determines how query results appear.

Common Grafana visualizations include:

| Visualization | Purpose |
|---|---|
| Time Series | Displays metric changes over time |
| Stat | Displays a single value or summary |
| Gauge | Displays a value relative to a defined range |
| Bar Chart | Compares values across categories |
| Table | Displays structured data |
| Heatmap | Visualizes distributions and patterns |

### 5.3 Panel Customization

Grafana panels can be customized to improve readability and usability.

Common customization options include:

- Panel title and description.
- Visualization type.
- Units of measurement.
- Thresholds.
- Colors.
- Legends.
- Query configuration.
- Time range overrides.

### Example: CPU Utilization Panel

A CPU utilization panel could be configured with:

**Panel Title:** Kubernetes Node CPU Utilization

**Data Source:** Prometheus

**Query:**

`100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))`

**Visualization:** Time Series

**Unit:** Percent (0–100)

**Example Thresholds:**

- Green: Below 70%.
- Yellow: 70–85%.
- Red: Above 85%.

These thresholds are illustrative and should be adjusted based on workload requirements and normal operating conditions.

---

## 6. Understanding Grafana Rows

A **Row** is a logical grouping mechanism used to organize panels within a dashboard.

Rows help structure dashboards into meaningful sections.

### Why Use Rows?

Rows are useful for:

- Grouping related metrics.
- Organizing complex dashboards.
- Improving dashboard readability.
- Separating monitoring categories.
- Collapsing or expanding groups of panels.

### Example: Kubernetes Dashboard Organization

A Kubernetes monitoring dashboard could contain the following rows:

**Row 1: Cluster Overview**
- Total nodes.
- Node availability.
- Running pods.

**Row 2: Resource Utilization**
- CPU utilization.
- Memory utilization.
- Disk usage.

**Row 3: Application Health**
- Application availability.
- Container restarts.
- Request error rates.

**Row 4: Network Monitoring**
- Network traffic.
- Network errors.
- Network throughput.

**Important:** Rows are optional. Grafana dashboards can contain panels without organizing them into rows.

---

## 7. Grafana Organizational Structure

Grafana provides a hierarchical structure for organizing dashboards and visualizations.

The main components are:

### 7.1 Folders

Folders are used to organize dashboards.

They help separate dashboards based on:

- Teams.
- Applications.
- Environments.
- Infrastructure components.
- Monitoring responsibilities.

For example:

**Folder:** Kubernetes Monitoring

This folder might contain:

- Cluster Overview Dashboard.
- Node Monitoring Dashboard.
- Pod Monitoring Dashboard.
- Application Monitoring Dashboard.

Folders can also help manage dashboard permissions.

### 7.2 Dashboards

Dashboards contain collections of visualization panels.

Each dashboard focuses on a particular monitoring objective.

For example:

**Dashboard:** Kubernetes Cluster Overview

This dashboard could display cluster resource utilization, node health, and pod status.

### 7.3 Rows

Rows optionally group related panels within a dashboard.

For example:

**Row:** Node Resource Utilization

This row could contain CPU, memory, and disk utilization panels.

### 7.4 Panels

Panels are individual visualizations that display monitoring data.

For example:

**Panel:** Node CPU Utilization

This panel could display CPU usage across Kubernetes worker nodes.

### Grafana Hierarchy

The conceptual structure is:

**Folder → Dashboard → Row (Optional) → Panel**

**Example:**

| Level | Example |
|---|---|
| Folder | Kubernetes Monitoring |
| Dashboard | Cluster Overview |
| Row | Resource Utilization |
| Panel | CPU Usage |
| Panel | Memory Usage |
| Panel | Disk Usage |

**Key Concept:** Folders organize dashboards, dashboards contain panels, and optional rows group related panels within a dashboard.

---

## 8. Grafana Data Sources

A **Data Source** defines where Grafana retrieves information for visualization.

Grafana supports multiple data sources, allowing organizations to visualize different types of operational data.

### Common Data Sources

| Data Source | Purpose |
|---|---|
| Prometheus | Infrastructure and application metrics |
| Grafana Loki | Log aggregation and querying |
| Grafana Tempo | Distributed tracing |
| Elasticsearch | Search and analytics data |
| InfluxDB | Time-series data |
| PostgreSQL | Relational database data |
| MySQL | Relational database data |
| Amazon CloudWatch | AWS monitoring metrics and logs |

### Prometheus as a Grafana Data Source

In our Kubernetes monitoring project, Prometheus is the primary metrics data source.

When kube-prometheus-stack is installed with Grafana enabled, the chart typically provisions a Prometheus data source automatically.

This allows Grafana dashboards to query metrics without manually