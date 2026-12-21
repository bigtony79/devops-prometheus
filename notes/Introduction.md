# Introduction to Monitoring with Prometheus

## 1. What Is Prometheus?

**Prometheus** is an open-source monitoring and alerting toolkit designed to collect, store, and analyze metrics from applications, servers, and infrastructure.

Prometheus is widely used in **DevOps, cloud computing, Kubernetes, and Site Reliability Engineering (SRE)** to monitor system health, identify performance problems, and generate alerts when predefined conditions are met.

Prometheus uses a **pull-based monitoring model**, meaning it periodically retrieves metrics from monitored systems rather than requiring those systems to continuously send metrics to it.

### Where Can Prometheus Be Used?

Prometheus supports monitoring across different infrastructure environments:

- **Bare-metal servers:** Physical Linux and Windows servers.
- **Virtual machines:** Servers running on AWS EC2, Azure VMs, or other virtualization platforms.
- **Containers:** Applications running in Docker environments.
- **Container orchestration:** Kubernetes and Docker Swarm clusters.
- **Applications:** Web applications, APIs, and microservices.
- **Databases:** PostgreSQL, MySQL, MongoDB, and other database systems.

**Example:**

Consider a Kubernetes cluster hosting multiple microservices.

Prometheus can monitor:
- CPU and memory consumption of containers.
- Number of HTTP requests received by each application.
- Application response times.
- Number of failed requests.
- Kubernetes node and pod resource utilization.

This information helps DevOps engineers identify unhealthy services and investigate performance bottlenecks.

---

## 2. Why Do We Need Monitoring?

Modern applications often consist of multiple interconnected services running across distributed infrastructure.

Manually checking whether every service is healthy is inefficient and becomes increasingly difficult as infrastructure grows.

Monitoring solutions like Prometheus automate this process.

### Key Benefits

**1. Continuous Monitoring**

Prometheus periodically collects metrics from configured targets.

This provides visibility into the health and performance of applications and infrastructure.

**2. Automated Alerting**

Prometheus evaluates predefined alerting rules and can trigger alerts when certain conditions are met.

Examples:
- CPU utilization exceeds 85%.
- Memory utilization exceeds 70%.
- Available disk space falls below 15%.
- An application becomes unreachable.
- HTTP error rates exceed an acceptable threshold.

**3. Proactive Problem Detection**

Monitoring helps identify potential problems before they cause service outages.

For example:

If memory usage increases steadily from 40% to 75%, administrators can investigate the issue before the server runs out of memory.

**4. Performance Troubleshooting**

Historical metrics help engineers identify:
- Resource bottlenecks.
- Increased application response times.
- Unexpected traffic spikes.
- Memory leaks.
- Service availability problems.

**5. Improved Reliability**

Monitoring provides operational visibility that supports faster incident detection, troubleshooting, and recovery.

### Practical Example: High Memory Usage

Suppose a Linux server has 16 GB of RAM.

An administrator wants to receive an alert when memory utilization exceeds 70% for five consecutive minutes.

The monitoring workflow is:

1. Node Exporter collects memory metrics from the Linux server.
2. Prometheus periodically retrieves those metrics.
3. Prometheus stores the metrics in its time-series database.
4. An alerting rule evaluates memory utilization.
5. If memory usage remains above 70% for five minutes, the alert becomes active.
6. Prometheus sends the alert to Alertmanager.
7. Alertmanager routes the notification to the configured destination, such as email or Slack.

**Important:** Prometheus does not automatically resolve the underlying issue. It detects the condition and triggers alerts. Remediation requires administrator intervention or a separately configured automation workflow.

---

## 3. Prometheus Architecture

The main component of the monitoring system is the **Prometheus Server**.

It is responsible for retrieving metrics, storing them, executing queries, and evaluating alerting rules.

### Main Components of the Prometheus Server

#### 3.1 Time-Series Database (TSDB)

Prometheus includes a built-in time-series database.

A time series consists of:
- A metric name.
- A set of labels.
- A timestamp.
- A metric value.

For example:

**Metric:** `node_memory_MemAvailable_bytes`

**Labels:** `instance="server01:9100"`

**Timestamp:** The time the metric was collected.

**Value:** The amount of available memory in bytes.

Prometheus stores samples over time, allowing engineers to analyze historical behavior and identify trends.

#### 3.2 Data Retrieval Worker

The data retrieval component is responsible for collecting metrics from configured monitoring targets.

Prometheus primarily uses an HTTP-based pull mechanism.

For example, a Linux server running Node Exporter might expose metrics at:

`http://localhost:9100/metrics`

Prometheus periodically sends an HTTP request to this endpoint and retrieves the available metrics.

This operation is called **scraping**.

The frequency of metric collection is controlled by the `scrape_interval` configuration.

For example:

`scrape_interval: 15s`

This means Prometheus attempts to collect metrics every 15 seconds.

#### 3.3 HTTP Server

Prometheus provides an HTTP server that exposes its web interface and API.

The default Prometheus web interface is available on port **9090**.

For example:

`http://localhost:9090`

Through this interface, users can:

- Execute PromQL queries.
- View metric values.
- Explore available metrics.
- Check monitoring target status.
- Inspect alerting rules and active alerts.

Prometheus also exposes an HTTP API that external applications, including Grafana, can use to retrieve monitoring data.

---

## 4. What Can Prometheus Monitor?

Prometheus monitors systems and applications that expose compatible metrics.

These monitored systems are called **targets**.

Prometheus does not automatically collect every possible metric from a target. The metrics available depend on the exporter or application instrumentation being used.

### Common Monitoring Targets

| Target | Examples of Metrics |
|---|---|
| Linux servers | CPU, memory, disk usage, network traffic |
| Windows servers | CPU, memory, disk, system performance |
| Apache web servers | Requests, traffic, worker activity |
| Applications | Request count, latency, errors |
| Databases | Connections, query performance, database activity |
| Kubernetes | Node, pod, container, and cluster metrics |
| Docker environments | Container CPU, memory, and network usage |

### Common Metric Categories

**CPU Metrics**
- CPU utilization.
- CPU idle time.
- CPU time spent executing processes.

**Memory Metrics**
- Total memory.
- Available memory.
- Memory utilization percentage.

**Disk Metrics**
- Total disk capacity.
- Available disk space.
- Disk read/write activity.

**Application Metrics**
- Number of HTTP requests.
- Request duration.
- Failed requests.
- Exceptions encountered.

**Network Metrics**
- Network traffic.
- Bytes transmitted and received.
- Network errors.

---

## 5. What Are Exporters?

An **exporter** is a component that collects metrics from a system or service and exposes them in a format Prometheus can scrape.

Not every application natively exposes Prometheus-compatible metrics.

Exporters help bridge this gap.

### Common Prometheus Exporters

| Exporter | Purpose |
|---|---|
| Node Exporter | Collects Linux and Unix-like system metrics |
| Windows Exporter | Collects Windows system metrics |
| Blackbox Exporter | Probes endpoints using HTTP, HTTPS, TCP, DNS, and other protocols |
| MySQL Exporter | Collects MySQL database metrics |
| PostgreSQL Exporter | Collects PostgreSQL database metrics |
| Apache Exporter | Collects Apache HTTP Server metrics |

### Example: Monitoring a Linux Server

Suppose Node Exporter is installed on a Linux server.

By default, Node Exporter exposes metrics on port **9100**.

Metrics endpoint:

`http://localhost:9100/metrics`

Prometheus connects to this endpoint and retrieves system metrics.

Some examples include:

- `node_cpu_seconds_total`
- `node_memory_MemTotal_bytes`
- `node_memory_MemAvailable_bytes`
- `node_filesystem_avail_bytes`

These metrics can then be queried using PromQL.

---

## 6. Understanding Prometheus Metrics

Prometheus collects numerical measurements called **metrics**.

Metrics are used to represent the state, behavior, and performance of monitored systems.

### Prometheus Metrics Format

Prometheus commonly exposes metrics using a human-readable text-based exposition format.

The traditional Prometheus text format includes:

- `HELP`: Describes the metric.
- `TYPE`: Defines the metric type.
- Metric samples: Contain metric names, labels, and numerical values.

For example, a metric might describe the total number of HTTP requests handled by an application.

### Prometheus Metric Types

Prometheus has four traditional core metric types.

#### 6.1 Counter

A **Counter** represents a cumulative value that increases over time or resets when the monitored process restarts.

Counters are commonly used to track how many times something has happened.

Examples:
- Total HTTP requests.
- Total application errors.
- Total processed messages.
- Total failed login attempts.

Example metric:

`http_requests_total`

**Common PromQL functions:**

- `rate()`: Calculates the average per-second rate of increase over a specified time window.
- `increase()`: Calculates the total increase over a specified time window, accounting for counter resets.

**Important:** Counters are generally not appropriate for measuring values that naturally increase and decrease, such as current memory usage.

#### 6.2 Gauge

A **Gauge** represents a value that can increase or decrease.

It is commonly used to measure the current state of a system.

Examples:
- Current memory usage.
- CPU temperature.
- Active database connections.
- Number of running processes.
- Available disk space.

Example metric:

`node_memory_MemAvailable_bytes`

Unlike a Counter, a Gauge can move in either direction.

#### 6.3 Histogram

A **Histogram** measures the distribution of observations.

It is commonly used to understand how long operations take or how large they are.

Examples:
- HTTP request duration.
- Database query execution time.
- Response payload size.

A traditional Prometheus histogram typically exposes:

- `_bucket`: Number of observations within configured boundaries.
- `_sum`: Sum of observed values.
- `_count`: Total number of observations.

Histograms are useful for calculating latency percentiles and understanding performance distributions.

For example, a DevOps engineer might want to determine whether 95% of HTTP requests complete within an acceptable response time.

Prometheus also supports native histograms, which use a different representation.

#### 6.4 Summary

A **Summary** also measures distributions of observations, such as request durations or response sizes.

Traditional summaries expose:

- `_sum`: Sum of observations.
- `_count`: Number of observations.
- Optional calculated quantiles.

A key difference is that traditional Summary quantiles are calculated by the instrumented application, while traditional Histogram quantiles can be calculated from bucket data using PromQL.

**Important:** Summary quantiles generally cannot be aggregated meaningfully across multiple application instances.

---

## 7. How Does Prometheus Collect Metrics?

Prometheus primarily follows a **pull-based monitoring model**.

Instead of requiring applications to continuously push monitoring data, Prometheus retrieves metrics from configured endpoints.

### Metrics Collection Workflow

1. An application or exporter exposes a `/metrics` endpoint.
2. Prometheus reads its configuration to identify monitoring targets.
3. The data retrieval component sends an HTTP request to the endpoint.
4. The target returns metrics in a supported format.
5. Prometheus processes and stores the collected samples.
6. Users query the data through PromQL or visualize it using Grafana.

### What Happens When a Target Becomes Unavailable?

Prometheus generates an `up` metric for each configured scrape target.

- `up = 1`: The most recent scrape succeeded.
- `up = 0`: The most recent scrape failed.

This metric can help identify unreachable or unhealthy monitoring targets.

However, `up = 1` does not necessarily mean the application itself is healthy. It only indicates that Prometheus successfully scraped the target.

---

## 8. Configuring Prometheus

Prometheus is primarily configured using a YAML configuration file called:

**`prometheus.yml`**

This file defines how Prometheus collects metrics.

### Important Configuration Parameters

| Parameter | Description |
|---|---|
| `global` | Defines default configuration settings |
| `scrape_interval` | Specifies how frequently metrics are collected |
| `evaluation_interval` | Specifies how frequently rules are evaluated |
| `scrape_configs` | Defines monitoring jobs and targets |
| `job_name` | Identifies a monitoring job |
| `static_configs` | Defines a list of monitoring targets |
| `rule_files` | Specifies files containing recording and alerting rules |
| `alerting` | Configures communication with Alertmanager |

### Example Configuration

A basic Prometheus configuration might monitor:

- Prometheus itself.
- A Linux server running Node Exporter.

Prometheus can be configured to scrape both targets every 15 seconds.

For a local environment, the targets would commonly be:

- Prometheus: `localhost:9090`
- Node Exporter: `localhost:9100`

**Note:** These addresses assume both services are reachable through the same network namespace. In Docker or Kubernetes environments, service names and networking configurations may differ.

### Monitoring Target Status

Prometheus provides a Targets page through its web interface.

It displays information such as:

- Target endpoint.
- Monitoring job.
- Last scrape time.
- Scrape duration.
- Target health.

This page is useful when troubleshooting monitoring configuration problems.

---

## 9. Prometheus Alerting and Alertmanager

Prometheus supports automated alerting through two main components:

1. **Prometheus alerting rules**
2. **Alertmanager**

### Prometheus Alerting Rules

Alerting rules define conditions that Prometheus evaluates periodically.

For example:

- Memory utilization exceeds 70%.
- CPU utilization remains above 85%.
- Disk space falls below 15%.
- An application target becomes unavailable.

An alerting rule can include a `for` duration.

This requires the condition to remain active for a specified period before the alert enters the firing state.

For example:

**Condition:** Memory usage exceeds 70%.

**Duration:** Five minutes.

If memory usage remains above the threshold for five minutes, Prometheus marks the alert as firing.

### What Is Alertmanager?

**Alertmanager** is a separate component responsible for processing and routing alerts generated by Prometheus.

Its responsibilities include:

- **Grouping:** Combining related alerts into notifications.
- **Deduplication:** Reducing duplicate alert notifications.
- **Routing:** Sending alerts to appropriate teams or destinations.
- **Silencing:** Temporarily suppressing notifications.
- **Inhibition:** Suppressing certain notifications when related higher-priority alerts are active.

### Alert Notification Channels

Alertmanager can route notifications through supported integrations, including:

- Email.
- Slack.
- PagerDuty.
- Webhooks.

### Example: Server Availability Alert

Suppose Prometheus is monitoring a Linux server.

If Node Exporter becomes unreachable:

1. Prometheus fails to scrape the target.
2. The `up` metric becomes `0`.
3. An alerting rule detects the condition.
4. The alert transitions to firing after its configured duration.
5. Prometheus forwards the alert to Alertmanager.
6. Alertmanager sends a notification to the configured recipient.

This helps operations teams respond quickly to monitoring failures or potential server outages.

---

## 10. PromQL: Prometheus Query Language

**PromQL** is the query language used to retrieve and analyze time-series metrics stored in Prometheus.

It allows DevOps engineers to filter, aggregate, and calculate metrics.

### What Can PromQL Do?

PromQL can be used to:

- Retrieve current metric values.
- Analyze historical metric behavior.
- Calculate CPU and memory utilization.
- Measure application request rates.
- Identify failed monitoring targets.
- Aggregate metrics across multiple servers.
- Define alerting conditions.

### Common PromQL Examples

**1. Check Target Availability**

`up`

Returns the availability status of configured scrape targets.

**2. Identify Unreachable Targets**

`up == 0`

Returns targets whose most recent scrape failed.

**3. Check Available Memory**

`node_memory_MemAvailable_bytes`

Returns available system memory in bytes.

**4. Calculate Memory Utilization Percentage**

`100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)`

Calculates the percentage of memory currently in use, using available memory as the basis.

**5. Calculate CPU Utilization Percentage**

`100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))`

Calculates average CPU utilization across CPU cores for each instance over a five-minute window.

**6. Calculate HTTP Request Rate**

`rate(http_requests_total[5m])`

Calculates the average number of HTTP requests per second over the previous five minutes for each matching time series.

### Why Is PromQL Important?

PromQL is one of the most important skills when learning Prometheus.

It is used for:

- Troubleshooting.
- Monitoring dashboards.
- Performance analysis.
- Alerting rules.
- Capacity planning.

---

## 11. Prometheus and Grafana

Prometheus includes a built-in web interface for querying metrics and viewing basic visualizations.

However, for more advanced dashboards, teams commonly integrate Prometheus with **Grafana**.

### What Is Grafana?

Grafana is an open-source observability and data visualization platform.

It connects to data sources such as Prometheus and displays metrics through customizable dashboards.

### Prometheus vs. Grafana

| Prometheus | Grafana |
|---|---|
| Collects monitoring metrics | Visualizes monitoring data |
| Stores time-series metrics | Queries connected data sources |
| Supports PromQL | Supports dashboards and visualizations |
| Evaluates alerting rules | Provides visualization and alerting capabilities |
| Primarily a monitoring backend | Primarily an observability interface |

### Example: Infrastructure Monitoring Dashboard

A Grafana dashboard might display:

- CPU utilization across servers.
- Memory consumption.
- Disk space availability.
- Network traffic.
- Application response times.
- HTTP error rates.

Grafana queries Prometheus to retrieve the required data.

**Important:** Grafana does not require Prometheus, and Grafana also has its own alerting capabilities.

---

## 12. Limitations of Prometheus

Prometheus is powerful, but it has limitations that become more important as monitoring environments grow.

### 12.1 Scalability Challenges

A single Prometheus server collects and stores metrics locally.

As the number of monitored targets and time series increases, Prometheus requires additional:

- CPU resources.
- Memory.
- Disk capacity.
- Network bandwidth.

Large environments may exceed the practical capacity of a single server.

### 12.2 Local Storage

Prometheus primarily uses local storage.

This makes it simple to deploy but introduces challenges for:

- Long-term metric retention.
- Highly available storage.
- Centralized monitoring across regions.
- Large-scale historical analysis.

### 12.3 High Cardinality

Prometheus identifies time series using metric names and labels.

Each unique combination of metric name and label values creates a distinct time series.

For example, adding a unique user ID or request ID as a metric label can generate a very large number of time series.

This is called **high cardinality**.

High cardinality can significantly increase memory usage, storage requirements, and query processing costs.

### 12.4 Monitoring Scope

Prometheus is primarily designed for numerical metrics.

It is not a replacement for a dedicated log management or distributed tracing system.

For complete observability, organizations often combine:

- Prometheus for metrics.
- Grafana Loki or another logging platform for logs.
- Grafana Tempo or Jaeger for distributed tracing.

---

## 13. How to Address Prometheus Limitations

Several approaches can improve Prometheus performance and scalability.

### 13.1 Increase Server Resources

A straightforward approach is to allocate additional resources to the Prometheus server.

Examples:
- Increase available RAM.
- Add CPU capacity.
- Expand disk storage.
- Use faster storage.

This approach is commonly called **vertical scaling**.

However, vertical scaling has practical limits.

### 13.2 Reduce Unnecessary Metrics

Collect only the metrics needed for monitoring and troubleshooting.

Possible optimizations include:

- Disable unnecessary exporter collectors.
- Drop unneeded metrics using metric relabeling.
- Avoid high-cardinality labels.
- Review scrape intervals.
- Reduce unnecessary historical retention.

**Tradeoff:** Reducing metric collection can lower resource usage but may also remove information needed for troubleshooting.

### 13.3 Distribute Monitoring Workloads

Instead of using one Prometheus server to monitor an entire environment, deploy multiple Prometheus instances.

For example:

- Prometheus Server A monitors development.
- Prometheus Server B monitors staging.
- Prometheus Server C monitors production.

This distributes the monitoring workload.

### 13.4 Use Long-Term Storage Solutions

For large-scale environments, Prometheus can be integrated with systems such as:

- Thanos.
- Grafana Mimir.
- VictoriaMetrics.

These solutions provide different approaches to scalable metrics storage, centralized querying, and longer retention.

---

## 14. Prometheus Federation

**Prometheus Federation** allows one Prometheus server to retrieve selected time-series data from another Prometheus server.

Federation is useful when monitoring infrastructure is distributed across multiple environments, clusters, or regions.

### How Federation Works

Consider an organization with three Kubernetes clusters:

- Development cluster.
- Staging cluster.
- Production cluster.

Each cluster runs its own Prometheus instance.

A central Prometheus server can be configured to scrape selected metrics from these Prometheus instances through their `/federate` endpoints.

This creates a hierarchical monitoring architecture.

### Benefits of Federation

**1. Centralized Visibility**

A central Prometheus server can collect selected metrics from multiple monitoring environments.

**2. Distributed Monitoring**

Each Prometheus instance continues monitoring its own infrastructure independently.

**3. Reduced Central Collection Load**

A central server can collect aggregated or selected metrics rather than scraping every application directly.

**4. Multi-Cluster Monitoring**

Federation can support monitoring across multiple Kubernetes clusters or infrastructure environments.

### Important Considerations

Federation is not automatically a complete solution for:

- Long-term metrics storage.
- Global high availability.
- Unlimited horizontal scaling.

For large-scale monitoring environments, systems such as Thanos or Grafana Mimir may provide additional capabilities.

---

## 15. Key Prometheus Concepts to Remember

| Concept | Description |
|---|---|
| Prometheus | Monitoring and alerting toolkit |
| Prometheus Server | Collects, stores, and queries metrics |
| TSDB | Time-series database |
| Target | System or endpoint being monitored |
| Exporter | Exposes metrics from a system or service |
| Scraping | Retrieving metrics from a target |
| Scrape Interval | Frequency of metric collection |
| Metric | Numerical measurement of system behavior |
| Labels | Key-value pairs identifying metric dimensions |
| Counter | Cumulative value that increases or resets |
| Gauge | Value that can increase or decrease |
| Histogram | Measures distributions of observations |
| Summary | Measures distributions with optional quantiles |
| PromQL | Query language for Prometheus metrics |
| Alerting Rule | Defines a condition that triggers an alert |
| Alertmanager | Routes and manages alert notifications |
| Grafana | Dashboard and visualization platform |
| Federation | Retrieves selected metrics from other Prometheus servers |
| Cardinality | Number of unique time series |
| Node Exporter | Exposes Linux and Unix-like system metrics |

---

## 16. Practical DevOps Use Cases

### Use Case 1: Linux Server Monitoring

**Objective:** Monitor the health of a Linux server.

**Tools:**
- Prometheus
- Node Exporter
- Grafana

**Monitoring Requirements:**
- CPU utilization.
- Memory utilization.
- Disk space.
- Network traffic.

**Learning Outcome:** Understand how Prometheus collects infrastructure metrics and how Grafana visualizes them.

### Use Case 2: Application Monitoring

**Objective:** Monitor the performance of a web application.

**Tools:**
- Prometheus
- Application metrics endpoint
- Grafana

**Monitoring Requirements:**
- HTTP request count.
- Request duration.
- HTTP error rates.
- Application availability.

**Learning Outcome:** Understand application instrumentation and PromQL-based performance monitoring.

### Use Case 3: Kubernetes Monitoring

**Objective:** Monitor applications and infrastructure running in Kubernetes.

**Tools:**
- Kubernetes
- Prometheus
- Grafana
- Helm
- kube-state-metrics
- Node Exporter

**Monitoring Requirements:**
- Node CPU and memory usage.
- Pod resource utilization.
- Pod restart counts.
- Deployment replica availability.
- Application performance.

**Learning Outcome:** Understand cloud-native monitoring and how Prometheus integrates with Kubernetes.

### Use Case 4: Automated Alerting

**Objective:** Configure proactive alerts for infrastructure issues.

**Tools:**
- Prometheus
- Alertmanager
- Node Exporter

**Monitoring Requirements:**
- CPU usage above 85%.
- Memory usage above 70%.
- Disk space below 15%.
- Unreachable monitoring targets.

**Learning Outcome:** Understand alerting rules, alert states, and notification routing.

---

## 17. Summary

Prometheus is a foundational monitoring technology used in modern DevOps and cloud-native environments.

It provides the ability to:

1. Collect infrastructure and application metrics.
2. Store historical measurements in a time-series database.
3. Analyze system behavior using PromQL.
4. Detect operational problems using alerting rules.
5. Route notifications through Alertmanager.
6. Visualize monitoring data using Grafana.
7. Monitor containerized applications and Kubernetes clusters.
8. Scale monitoring through distributed deployments, federation, and complementary storage solutions.

**Key Takeaway:**

Prometheus helps DevOps engineers move from reactive troubleshooting toward proactive monitoring by providing continuous visibility into system health, resource utilization, and application performance.

Learning Prometheus alongside Docker, Kubernetes, AWS, and Grafana provides a strong foundation for implementing reliable and observable cloud infrastructure.
### Common Monitoring Targets

| Target | Examples of Metrics |
|---|---|
| Linux servers | CPU, memory, disk usage, network traffic |
| Windows servers | CPU, memory, disk, system performance |
| Apache web servers | Requests, traffic, worker activity |
| Applications | Request count, latency, errors |
| Databases | Connections, query performance, database activity |
| Kubernetes | Node, pod, container, and cluster metrics |
| Docker environments | Container CPU, memory, and network usage |

### Common Metric Categories

**CPU Metrics**
- CPU utilization.
- CPU idle time.
- CPU time spent executing processes.

**Memory Metrics**
- Total memory.
- Available memory.
- Memory utilization percentage.

**Disk Metrics**
- Total disk capacity.
- Available disk space.
- Disk read/write activity.

**Application Metrics**
- Number of HTTP requests.
- Request duration.
- Failed requests.
- Exceptions encountered.

**Network Metrics**
- Network traffic.
- Bytes transmitted and received.
- Network errors.

---

## 5. What Are Exporters?

An **exporter** is a component that collects metrics from a system or service and exposes them in a format Prometheus can scrape.

Not every application natively exposes Prometheus-compatible metrics.

Exporters help bridge this gap.

### Common Prometheus Exporters

| Exporter | Purpose |
|---|---|
| Node Exporter | Collects Linux and Unix-like system metrics |
| Windows Exporter | Collects Windows system metrics |
| Blackbox Exporter | Probes endpoints using HTTP, HTTPS, TCP, DNS, and other protocols |
| MySQL Exporter | Collects MySQL database metrics |
| PostgreSQL Exporter | Collects PostgreSQL database metrics |
| Apache Exporter | Collects Apache HTTP Server metrics |

### Example: Monitoring a Linux Server

Suppose Node Exporter is installed on a Linux server.

By default, Node Exporter exposes metrics on port **9100**.

Metrics endpoint:

`http://localhost:9100/metrics`

Prometheus connects to this endpoint and retrieves system metrics.

Some examples include:

- `node_cpu_seconds_total`
- `node_memory_MemTotal_bytes`
- `node_memory_MemAvailable_bytes`
- `node_filesystem_avail_bytes`

These metrics can then be queried using PromQL.

---

## 6. Understanding Prometheus Metrics

Prometheus collects numerical measurements called **metrics**.

Metrics are used to represent the state, behavior, and performance of monitored systems.

### Prometheus Metrics Format

Prometheus commonly exposes metrics using a human-readable text-based exposition format.

The traditional Prometheus text format includes:

- `HELP`: Describes the metric.
- `TYPE`: Defines the metric type.
- Metric samples: Contain metric names, labels, and numerical values.

For example, a metric might describe the total number of HTTP requests handled by an application.

### Prometheus Metric Types

Prometheus has four traditional core metric types.

#### 6.1 Counter

A **Counter** represents a cumulative value that increases over time or resets when the monitored process restarts.

Counters are commonly used to track how many times something has happened.

Examples:
- Total HTTP requests.
- Total application errors.
- Total processed messages.
- Total failed login attempts.

Example metric:

`http_requests_total`

**Common PromQL functions:**

- `rate()`: Calculates the average per-second rate of increase over a specified time window.
- `increase()`: Calculates the total increase over a specified time window, accounting for counter resets.

**Important:** Counters are generally not appropriate for measuring values that naturally increase and decrease, such as current memory usage.

#### 6.2 Gauge

A **Gauge** represents a value that can increase or decrease.

It is commonly used to measure the current state of a system.

Examples:
- Current memory usage.
- CPU temperature.
- Active database connections.
- Number of running processes.
- Available disk space.

Example metric:

`node_memory_MemAvailable_bytes`

Unlike a Counter, a Gauge can move in either direction.

#### 6.3 Histogram

A **Histogram** measures the distribution of observations.

It is commonly used to understand how long operations take or how large they are.

Examples:
- HTTP request duration.
- Database query execution time.
- Response payload size.

A traditional Prometheus histogram typically exposes:

- `_bucket`: Number of observations within configured boundaries.
- `_sum`: Sum of observed values.
- `_count`: Total number of observations.

Histograms are useful for calculating latency percentiles and understanding performance distributions.

For example, a DevOps engineer might want to determine whether 95% of HTTP requests complete within an acceptable response time.

Prometheus also supports native histograms, which use a different representation.

#### 6.4 Summary

A **Summary** also measures distributions of observations, such as request durations or response sizes.

Traditional summaries expose:

- `_sum`: Sum of observations.
- `_count`: Number of observations.
- Optional calculated quantiles.

A key difference is that traditional Summary quantiles are calculated by the instrumented application, while traditional Histogram quantiles can be calculated from bucket data using PromQL.

**Important:** Summary quantiles generally cannot be aggregated meaningfully across multiple application instances.

---

## 7. How Does Prometheus Collect Metrics?

Prometheus primarily follows a **pull-based monitoring model**.

Instead of requiring applications to continuously push monitoring data, Prometheus retrieves metrics from configured endpoints.

### Metrics Collection Workflow

1. An application or exporter exposes a `/metrics` endpoint.
2. Prometheus reads its configuration to identify monitoring targets.
3. The data retrieval component sends an HTTP request to the endpoint.
4. The target returns metrics in a supported format.
5. Prometheus processes and stores the collected samples.
6. Users query the data through PromQL or visualize it using Grafana.

### What Happens When a Target Becomes Unavailable?

Prometheus generates an `up` metric for each configured scrape target.

- `up = 1`: The most recent scrape succeeded.
- `up = 0`: The most recent scrape failed.

This metric can help identify unreachable or unhealthy monitoring targets.

However, `up = 1` does not necessarily mean the application itself is healthy. It only indicates that Prometheus successfully scraped the target.

---

## 8. Configuring Prometheus

Prometheus is primarily configured using a YAML configuration file called:

**`prometheus.yml`**

This file defines how Prometheus collects metrics.

### Important Configuration Parameters

| Parameter | Description |
|---|---|
| `global` | Defines default configuration settings |
| `scrape_interval` | Specifies how frequently metrics are collected |
| `evaluation_interval` | Specifies how frequently rules are evaluated |
| `scrape_configs` | Defines monitoring jobs and targets |
| `job_name` | Identifies a monitoring job |
| `static_configs` | Defines a list of monitoring targets |
| `rule_files` | Specifies files containing recording and alerting rules |
| `alerting` | Configures communication with Alertmanager |

### Example Configuration

A basic Prometheus configuration might monitor:

- Prometheus itself.
- A Linux server running Node Exporter.

Prometheus can be configured to scrape both targets every 15 seconds.

For a local environment, the targets would commonly be:

- Prometheus: `localhost:9090`
- Node Exporter: `localhost:9100`

**Note:** These addresses assume both services are reachable through the same network namespace. In Docker or Kubernetes environments, service names and networking configurations may differ.

### Monitoring Target Status

Prometheus provides a Targets page through its web interface.

It displays information such as:

- Target endpoint.
- Monitoring job.
- Last scrape time.
- Scrape duration.
- Target health.

This page is useful when troubleshooting monitoring configuration problems.

---

## 9. Prometheus Alerting and Alertmanager

Prometheus supports automated alerting through two main components:

1. **Prometheus alerting rules**
2. **Alertmanager**

### Prometheus Alerting Rules

Alerting rules define conditions that Prometheus evaluates periodically.

For example:

- Memory utilization exceeds 70%.
- CPU utilization remains above 85%.
- Disk space falls below 15%.
- An application target becomes unavailable.

An alerting rule can include a `for` duration.

This requires the condition to remain active for a specified period before the alert enters the firing state.

For example:

**Condition:** Memory usage exceeds 70%.

**Duration:** Five minutes.

If memory usage remains above the threshold for five minutes, Prometheus marks the alert as firing.

### What Is Alertmanager?

**Alertmanager** is a separate component responsible for processing and routing alerts generated by Prometheus.

Its responsibilities include:

- **Grouping:** Combining related alerts into notifications.
- **Deduplication:** Reducing duplicate alert notifications.
- **Routing:** Sending alerts to appropriate teams or destinations.
- **Silencing:** Temporarily suppressing notifications.
- **Inhibition:** Suppressing certain notifications when related higher-priority alerts are active.

### Alert Notification Channels

Alertmanager can route notifications through supported integrations, including:

- Email.
- Slack.
- PagerDuty.
- Webhooks.

### Example: Server Availability Alert

Suppose Prometheus is monitoring a Linux server.

If Node Exporter becomes unreachable:

1. Prometheus fails to scrape the target.
2. The `up` metric becomes `0`.
3. An alerting rule detects the condition.
4. The alert transitions to firing after its configured duration.
5. Prometheus forwards the alert to Alertmanager.
6. Alertmanager sends a notification to the configured recipient.

This helps operations teams respond quickly to monitoring failures or potential server outages.

---

## 10. PromQL: Prometheus Query Language

**PromQL** is the query language used to retrieve and analyze time-series metrics stored in Prometheus.

It allows DevOps engineers to filter, aggregate, and calculate metrics.

### What Can PromQL Do?

PromQL can be used to:

- Retrieve current metric values.
- Analyze historical metric behavior.
- Calculate CPU and memory utilization.
- Measure application request rates.
- Identify failed monitoring targets.
- Aggregate metrics across multiple servers.
- Define alerting conditions.

### Common PromQL Examples

**1. Check Target Availability**

`up`

Returns the availability status of configured scrape targets.

**2. Identify Unreachable Targets**

`up == 0`

Returns targets whose most recent scrape failed.

**3. Check Available Memory**

`node_memory_MemAvailable_bytes`

Returns available system memory in bytes.

**4. Calculate Memory Utilization Percentage**

`100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)`

Calculates the percentage of memory currently in use, using available memory as the basis.

**5. Calculate CPU Utilization Percentage**

`100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))`

Calculates average CPU utilization across CPU cores for each instance over a five-minute window.

**6. Calculate HTTP Request Rate**

`rate(http_requests_total[5m])`

Calculates the average number of HTTP requests per second over the previous five minutes for each matching time series.

### Why Is PromQL Important?

PromQL is one of the most important skills when learning Prometheus.

It is used for:

- Troubleshooting.
- Monitoring dashboards.
- Performance analysis.
- Alerting rules.
- Capacity planning.

---

## 11. Prometheus and Grafana

Prometheus includes a built-in web interface for querying metrics and viewing basic visualizations.

However, for more advanced dashboards, teams commonly integrate Prometheus with **Grafana**.

### What Is Grafana?

Grafana is an open-source observability and data visualization platform.

It connects to data sources such as Prometheus and displays metrics through customizable dashboards.

### Prometheus vs. Grafana

| Prometheus | Grafana |
|---|---|
| Collects monitoring metrics | Visualizes monitoring data |
| Stores time-series metrics | Queries connected data sources |
| Supports PromQL | Supports dashboards and visualizations |
| Evaluates alerting rules | Provides visualization and alerting capabilities |
| Primarily a monitoring backend | Primarily an observability interface |

### Example: Infrastructure Monitoring Dashboard

A Grafana dashboard might display:

- CPU utilization across servers.
- Memory consumption.
- Disk space availability.
- Network traffic.
- Application response times.
- HTTP error rates.

Grafana queries Prometheus to retrieve the required data.

**Important:** Grafana does not require Prometheus, and Grafana also has its own alerting capabilities.

---

## 12. Limitations of Prometheus

Prometheus is powerful, but it has limitations that become more important as monitoring environments grow.

### 12.1 Scalability Challenges

A single Prometheus server collects and stores metrics locally.

As the number of monitored targets and time series increases, Prometheus requires additional:

- CPU resources.
- Memory.
- Disk capacity.
- Network bandwidth.

Large environments may exceed the practical capacity of a single server.

### 12.2 Local Storage

Prometheus primarily uses local storage.

This makes it simple to deploy but introduces challenges for:

- Long-term metric retention.
- Highly available storage.
- Centralized monitoring across regions.
- Large-scale historical analysis.

### 12.3 High Cardinality

Prometheus identifies time series using metric names and labels.

Each unique combination of metric name and label values creates a distinct time series.

For example, adding a unique user ID or request ID as a metric label can generate a very large number of time series.

This is called **high cardinality**.

High cardinality can significantly increase memory usage, storage requirements, and query processing costs.

### 12.4 Monitoring Scope

Prometheus is primarily designed for numerical metrics.

It is not a replacement for a dedicated log management or distributed tracing system.

For complete observability, organizations often combine:

- Prometheus for metrics.
- Grafana Loki or another logging platform for logs.
- Grafana Tempo or Jaeger for distributed tracing.

---

## 13. How to Address Prometheus Limitations

Several approaches can improve Prometheus performance and scalability.

### 13.1 Increase Server Resources

A straightforward approach is to allocate additional resources to the Prometheus server.

Examples:
- Increase available RAM.
- Add CPU capacity.
- Expand disk storage.
- Use faster storage.

This approach is commonly called **vertical scaling**.

However, vertical scaling has practical limits.

### 13.2 Reduce Unnecessary Metrics

Collect only the metrics needed for monitoring and troubleshooting.

Possible optimizations include:

- Disable unnecessary exporter collectors.
- Drop unneeded metrics using metric relabeling.
- Avoid high-cardinality labels.
- Review scrape intervals.
- Reduce unnecessary historical retention.

**Tradeoff:** Reducing metric collection can lower resource usage but may also remove information needed for troubleshooting.

### 13.3 Distribute Monitoring Workloads

Instead of using one Prometheus server to monitor an entire environment, deploy multiple Prometheus instances.

For example:

- Prometheus Server A monitors development.
- Prometheus Server B monitors staging.
- Prometheus Server C monitors production.

This distributes the monitoring workload.

### 13.4 Use Long-Term Storage Solutions

For large-scale environments, Prometheus can be integrated with systems such as:

- Thanos.
- Grafana Mimir.
- VictoriaMetrics.

These solutions provide different approaches to scalable metrics storage, centralized querying, and longer retention.

---

## 14. Prometheus Federation

**Prometheus Federation** allows one Prometheus server to retrieve selected time-series data from another Prometheus server.

Federation is useful when monitoring infrastructure is distributed across multiple environments, clusters, or regions.

### How Federation Works

Consider an organization with three Kubernetes clusters:

- Development cluster.
- Staging cluster.
- Production cluster.

Each cluster runs its own Prometheus instance.

A central Prometheus server can be configured to scrape selected metrics from these Prometheus instances through their `/federate` endpoints.

This creates a hierarchical monitoring architecture.

### Benefits of Federation

**1. Centralized Visibility**

A central Prometheus server can collect selected metrics from multiple monitoring environments.

**2. Distributed Monitoring**

Each Prometheus instance continues monitoring its own infrastructure independently.

**3. Reduced Central Collection Load**

A central server can collect aggregated or selected metrics rather than scraping every application directly.

**4. Multi-Cluster Monitoring**

Federation can support monitoring across multiple Kubernetes clusters or infrastructure environments.

### Important Considerations

Federation is not automatically a complete solution for:

- Long-term metrics storage.
- Global high availability.
- Unlimited horizontal scaling.

For large-scale monitoring environments, systems such as Thanos or Grafana Mimir may provide additional capabilities.

---

## 15. Key Prometheus Concepts to Remember

| Concept | Description |
|---|---|
| Prometheus | Monitoring and alerting toolkit |
| Prometheus Server | Collects, stores, and queries metrics |
| TSDB | Time-series database |
| Target | System or endpoint being monitored |
| Exporter | Exposes metrics from a system or service |
| Scraping | Retrieving metrics from a target |
| Scrape Interval | Frequency of metric collection |
| Metric | Numerical measurement of system behavior |
| Labels | Key-value pairs identifying metric dimensions |
| Counter | Cumulative value that increases or resets |
| Gauge | Value that can increase or decrease |
| Histogram | Measures distributions of observations |
| Summary | Measures distributions with optional quantiles |
| PromQL | Query language for Prometheus metrics |
| Alerting Rule | Defines a condition that triggers an alert |
| Alertmanager | Routes and manages alert notifications |
| Grafana | Dashboard and visualization platform |
| Federation | Retrieves selected metrics from other Prometheus servers |
| Cardinality | Number of unique time series |
| Node Exporter | Exposes Linux and Unix-like system metrics |

---

## 16. Practical DevOps Use Cases

### Use Case 1: Linux Server Monitoring

**Objective:** Monitor the health of a Linux server.

**Tools:**
- Prometheus
- Node Exporter
- Grafana

**Monitoring Requirements:**
- CPU utilization.
- Memory utilization.
- Disk space.
- Network traffic.

**Learning Outcome:** Understand how Prometheus collects infrastructure metrics and how Grafana visualizes them.

### Use Case 2: Application Monitoring

**Objective:** Monitor the performance of a web application.

**Tools:**
- Prometheus
- Application metrics endpoint
- Grafana

**Monitoring Requirements:**
- HTTP request count.
- Request duration.
- HTTP error rates.
- Application availability.

**Learning Outcome:** Understand application instrumentation and PromQL-based performance monitoring.

### Use Case 3: Kubernetes Monitoring

**Objective:** Monitor applications and infrastructure running in Kubernetes.

**Tools:**
- Kubernetes
- Prometheus
- Grafana
- Helm
- kube-state-metrics
- Node Exporter

**Monitoring Requirements:**
- Node CPU and memory usage.
- Pod resource utilization.
- Pod restart counts.
- Deployment replica availability.
- Application performance.

**Learning Outcome:** Understand cloud-native monitoring and how Prometheus integrates with Kubernetes.

### Use Case 4: Automated Alerting

**Objective:** Configure proactive alerts for infrastructure issues.

**Tools:**
- Prometheus
- Alertmanager
- Node Exporter

**Monitoring Requirements:**
- CPU usage above 85%.
- Memory usage above 70%.
- Disk space below 15%.
- Unreachable monitoring targets.

**Learning Outcome:** Understand alerting rules, alert states, and notification routing.

---

## 17. Summary

Prometheus is a foundational monitoring technology used in modern DevOps and cloud-native environments.

It provides the ability to:

1. Collect infrastructure and application metrics.
2. Store historical measurements in a time-series database.
3. Analyze system behavior using PromQL.
4. Detect operational problems using alerting rules.
5. Route notifications through Alertmanager.
6. Visualize monitoring data using Grafana.
7. Monitor containerized applications and Kubernetes clusters.
8. Scale monitoring through distributed deployments, federation, and complementary storage solutions.

**Key Takeaway:**

Prometheus helps DevOps engineers move from reactive troubleshooting toward proactive monitoring by providing continuous visibility into system health, resource utilization, and application performance.

Learning Prometheus alongside Docker, Kubernetes, AWS, and Grafana provides a strong foundation for implementing reliable and observable cloud infrastructure.