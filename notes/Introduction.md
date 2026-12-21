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

## 3. What Can Prometheus Monitor?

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

## How Does Prometheus Collect Metrics?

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

## 4. Key Prometheus Concepts to Remember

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


## 5. Summary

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

