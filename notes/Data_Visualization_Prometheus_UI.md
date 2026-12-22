# Data Visualization with Prometheus Web UI

## 1. Introduction

Prometheus provides a built-in web interface that allows DevOps engineers to explore, query, and visualize monitoring metrics collected from infrastructure, applications, and Kubernetes components.

Before creating monitoring dashboards, it is important to understand **what needs to be monitored, why it matters, and which metrics provide useful insights into system health**.

The primary purpose of monitoring is to:

- Gain visibility into infrastructure and application performance.
- Identify unexpected system behavior and anomalies.
- Detect potential problems before they cause outages.
- Investigate performance bottlenecks.
- Support proactive troubleshooting and incident response.
- Improve system availability and reliability.

**Key Concept:** Monitoring is not simply about collecting metrics. It is about collecting meaningful data that helps engineers understand system behavior and make informed operational decisions.

---

## 2. Define Your Monitoring Objectives

Before configuring Prometheus or creating dashboards, determine what you want to monitor.

### Important Questions

1. What infrastructure or applications are we monitoring?
2. What does normal system behavior look like?
3. Which metrics indicate potential problems?
4. What conditions should trigger an alert?
5. How should the operations team respond when an issue occurs?

### Examples of Monitoring Objectives

| Monitoring Area | What to Monitor | Potential Problem |
|---|---|---|
| CPU | CPU utilization | Unexpected CPU spikes |
| Memory | Memory consumption | Insufficient available memory |
| Storage | Disk utilization | Disk running out of space |
| Network | Network traffic and errors | Connectivity or performance issues |
| Applications | HTTP request count and duration | Increased response times |
| Application Availability | Service health and readiness | Application unavailable |
| Kubernetes | Pod status and restart count | Unhealthy or restarting pods |
| Security | Failed authentication requests | Potential unauthorized access attempts |

**Important:** Security-related monitoring requires appropriate application or security metrics. Prometheus does not automatically detect unauthorized requests.

### Example: High CPU Utilization

Consider a Kubernetes worker node that normally operates at 30–40% CPU utilization.

Suddenly, CPU utilization increases to 95%.

This could indicate:

- Increased application traffic.
- A resource-intensive process.
- Inefficient application code.
- Unexpected background workloads.
- A malfunctioning application.

Prometheus helps identify the change by collecting CPU metrics over time.

A DevOps engineer can investigate the affected node, identify contributing workloads, and determine whether remediation is necessary.

---

## 3. Understanding Monitoring Data

To effectively monitor infrastructure, we need visibility into the metrics available from different components.

In a Kubernetes environment, monitoring data generally comes from three major areas.

### 3.1 Infrastructure Monitoring

Infrastructure monitoring focuses on the physical or virtual resources supporting applications.

For Kubernetes worker nodes, commonly monitored metrics include:

- CPU utilization.
- Memory utilization.
- Available disk space.
- Disk read/write activity.
- Network traffic.
- Network errors.
- System load.

**Example:**

Node Exporter collects operating system metrics from Kubernetes worker nodes.

Prometheus periodically scrapes these metrics and stores them in its time-series database.

### 3.2 Application Monitoring

Application monitoring focuses on how an application behaves and performs.

Common application metrics include:

- Number of incoming HTTP requests.
- Request processing duration.
- HTTP error rates.
- Number of active connections.
- Application-specific failures.
- Application throughput.

**Example:**

An online shopping application receives 1,000 requests per minute.

If the number of failed requests increases significantly, this may indicate an application issue.

Prometheus can help identify the increase if the application exposes the necessary metrics.

**Important:** Application-specific metrics generally require instrumentation or an appropriate exporter. Installing Prometheus alone does not automatically expose HTTP request counts or application response times.

### 3.3 Kubernetes Component Monitoring

Kubernetes monitoring provides visibility into cluster health and workload status.

Common metrics include:

- Number of running pods.
- Pod restart counts.
- Deployment replica availability.
- Node readiness.
- Container CPU and memory usage.
- Kubernetes API server performance.
- Resource requests and limits.

Common metric sources include:

| Component | Purpose |
|---|---|
| Node Exporter | Collects node-level operating system metrics |
| kube-state-metrics | Exposes Kubernetes object-state metrics |
| Kubelet/cAdvisor | Provides container resource utilization metrics |
| Kubernetes API Server | Exposes API server operational metrics |
| Application Exporters | Expose application-specific metrics |

These components provide the information Prometheus needs to monitor Kubernetes infrastructure.

---

## 4. Accessing the Prometheus Web UI

Prometheus includes a built-in web interface that allows users to explore metrics, execute PromQL queries, and inspect monitoring configurations.

In the previous project [Install Prometheus](/projects/Install%20Prometheus%20Stack%20in%20Kubernetes/README.md), we deployed Prometheus using the **kube-prometheus-stack Helm chart** in an Amazon EKS cluster.

The monitoring components were installed in the `monitoring` namespace.

### Step 1: Verify Prometheus Is Running

Check the monitoring pods:

`kubectl get pods -n monitoring`

Verify that the Prometheus pod is running and ready.

You can also list the monitoring services:

`kubectl get svc -n monitoring`

### Step 2: Access Prometheus Using Port Forwarding

Run the following command:

`kubectl port-forward service/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090 &`

**Command Explanation:**

| Parameter | Description |
|---|---|
| `kubectl port-forward` | Forwards traffic from the local machine to a Kubernetes resource |
| `service/monitoring-kube-prometheus-prometheus` | Prometheus Kubernetes Service |
| `-n monitoring` | Specifies the monitoring namespace |
| `9090:9090` | Maps local port 9090 to the Service port 9090 |
| `&` | Runs the command in the background in compatible Unix/Linux shells |

**Note:** The Service name is based on the previous project configuration. Verify the actual Service name using `kubectl get svc -n monitoring`.

### Step 3: Open the Prometheus Web Interface

Open your browser and navigate to:

**http://127.0.0.1:9090/**

The Prometheus interface allows you to:

- Execute PromQL queries.
- Explore available metrics.
- View monitoring targets.
- Inspect Prometheus configuration.
- Review alerting rules.
- Examine active alerts.
- Display basic time-series graphs.

**Important:** Port forwarding makes the service accessible from the machine running `kubectl`. If you execute the command on a remote server, `127.0.0.1` refers to that server rather than your local workstation.

![Visualization 1](/images/visualization_1.png)

---

## 5. Understanding Prometheus Monitoring Targets

Prometheus collects metrics from configured endpoints called **targets**.

A target is an endpoint that Prometheus attempts to scrape.

Examples include:

- Node Exporter endpoints.
- Kubernetes API server metrics endpoints.
- kube-state-metrics endpoints.
- Application metrics endpoints.
- Prometheus's own metrics endpoint.

### Viewing Targets in Prometheus

Open the Prometheus web interface and navigate to:

**Status → Targets**

Depending on the Prometheus version, target information may appear under a different navigation layout.

The Targets page displays:

- Endpoint URL.
- Job name.
- Instance.
- Target health.
- Last scrape time.
- Scrape duration.
- Scrape errors.

![Visualization 1](/images/visualization_2.png)

### Understanding Target Health

Prometheus reports the status of each monitoring target.

| Status | Meaning |
|---|---|
| UP | Prometheus successfully scraped the target |
| DOWN | Prometheus failed to scrape the target |
| UNKNOWN | Target health has not yet been established |

Prometheus also generates the `up` metric.

**Example:**

`up == 1`

Returns targets whose most recent scrape succeeded.

`up == 0`

Returns targets whose most recent scrape failed.

**Important:** A successful scrape does not guarantee that the monitored application is functioning correctly. It only confirms that the metrics endpoint responded successfully.

---

## 6. Understanding Jobs and Instances

Two important concepts in Prometheus are **Jobs** and **Instances**.

### What Is an Instance?

An instance identifies an individual monitoring target.

It commonly represents the host and port of a scrape endpoint.

**Example:**

`instance="192.168.1.10:9100"`

This could represent a Node Exporter endpoint running on a Linux server.

Prometheus uses the `instance` label to distinguish metrics collected from different targets.

### What Is a Job?

A job represents a logical group of monitoring targets that share a common purpose.

For example, a job named `node-exporter` might include multiple Linux servers.

| Job | Instance | Purpose |
|---|---|---|
| node-exporter | 192.168.1.10:9100 | Linux server metrics |
| node-exporter | 192.168.1.11:9100 | Linux server metrics |
| node-exporter | 192.168.1.12:9100 | Linux server metrics |
| prometheus | localhost:9090 | Prometheus server metrics |

These addresses are illustrative examples.

### Key Difference

- **Job:** A logical grouping of monitoring targets.
- **Instance:** An individual scrape target within a job.

**Example PromQL Query:**

`up{job="node-exporter"}`

This returns the scrape status of instances belonging to the specified job.

**Note:** The actual job name depends on your Prometheus configuration. Kubernetes monitoring installations often use different job labels.

---

## 7. Exploring Metrics Using Prometheus UI

The Prometheus interface includes a query editor where users can execute PromQL expressions.

PromQL stands for **Prometheus Query Language**.

It is used to retrieve, filter, aggregate, and analyze monitoring metrics.

### Example 1: View All Monitoring Targets

`up`

This query displays the scrape status of monitored targets.

### Example 2: Identify Unreachable Targets

`up == 0`

This query identifies targets whose most recent scrape failed.

### Example 3: View Available Memory

`node_memory_MemAvailable_bytes`

This metric represents the amount of available memory on monitored Linux nodes.

### Example 4: Calculate Memory Utilization

`100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)`

This calculates the percentage of memory considered used, based on available memory.

### Example 5: Calculate CPU Utilization

`100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))`

This calculates average CPU utilization across CPU cores for each instance over the previous five minutes.

### Example 6: Check Kubernetes Pod Information

`kube_pod_info`

This returns information about Kubernetes pods reported by kube-state-metrics.

### Example 7: Identify Container Restarts

`kube_pod_container_status_restarts_total`

This metric represents the cumulative number of container restarts reported by kube-state-metrics.

To calculate the increase over the previous hour:

`increase(kube_pod_container_status_restarts_total[1h])`

**Note:** Metric availability depends on the exporters, instrumentation, and scrape configurations installed in the environment.

---

## 8. Visualizing Metrics in Prometheus

Prometheus provides basic graphing capabilities for time-series metrics.

After entering a PromQL query, users can inspect the returned data.

The interface commonly supports two primary result views.

### Table View

The table view displays metric values and their associated labels.

It is useful for:

- Checking current metric values.
- Identifying specific instances.
- Troubleshooting scrape targets.
- Inspecting metric labels.

### Graph View

The graph view displays metric values over time.

It is useful for:

- Identifying CPU spikes.
- Observing memory consumption trends.
- Detecting sudden changes in system behavior.
- Analyzing resource utilization.
- Investigating historical performance.

### Example: Investigating CPU Spikes

Suppose a Kubernetes node experiences unexpectedly high CPU utilization.

A DevOps engineer can:

1. Open the Prometheus web interface.
2. Execute the CPU utilization query.
3. Switch to the graph view.
4. Select an appropriate time range.
5. Identify when CPU utilization increased.
6. Compare the timing with application activity or deployment events.
7. Investigate the affected workloads.

This process helps determine whether the spike was temporary or part of a sustained performance issue.

---

## 9. Viewing Prometheus Configuration

Prometheus allows users to inspect its active configuration through the web interface.

Navigate to:

**Status → Configuration**

This page displays the configuration currently loaded by Prometheus.

Depending on the installation, the configuration may include:

- Global scrape settings.
- Scrape jobs.
- Service discovery configuration.
- Metric relabeling rules.
- Alertmanager configuration.
- Rule file configuration.

### Important Configuration Parameters

| Parameter | Purpose |
|---|---|
| `scrape_interval` | Controls how frequently metrics are collected |
| `scrape_timeout` | Maximum time allowed for a scrape |
| `evaluation_interval` | Controls how frequently alerting and recording rules are evaluated |
| `scrape_configs` | Defines monitoring jobs |
| `relabel_configs` | Modifies target labels before scraping |
| `metric_relabel_configs` | Processes scraped metrics before ingestion |
| `alerting` | Defines Alertmanager communication settings |

### Prometheus Operator Considerations

When Prometheus is deployed using the kube-prometheus-stack Helm chart, much of its configuration is managed by the **Prometheus Operator**.

The Operator uses Kubernetes custom resources such as:

- `Prometheus`
- `ServiceMonitor`
- `PodMonitor`
- `PrometheusRule`

These resources allow Kubernetes administrators to manage monitoring configuration declaratively.

**Important:** In an Operator-managed environment, directly editing generated Prometheus configuration is generally not the recommended approach. Changes should be made through the appropriate Helm values or Kubernetes custom resources.

---

## 10. Limitations of Prometheus Web UI

Although Prometheus provides a built-in interface for querying and visualizing metrics, it is not intended to replace a comprehensive observability dashboard platform.

### Limitations

**1. Basic Visualization Capabilities**

The Prometheus UI provides basic time-series graphs but has fewer visualization options than dedicated dashboard platforms.

**2. Limited Dashboard Customization**

It is not designed for creating complex, reusable dashboards that combine many panels and monitoring perspectives.

**3. Limited Data Source Integration**

The Prometheus UI primarily queries Prometheus-compatible metric data.

It does not provide the same broad data source integration capabilities as Grafana.

**4. Limited Collaboration Features**

Prometheus is primarily a metrics exploration and troubleshooting interface rather than a comprehensive dashboard-sharing platform.

**5. Metrics-Focused Observability**

Prometheus focuses on numerical time-series metrics.

Complete observability may also require logs and distributed traces.

### Prometheus UI vs. Grafana

| Feature | Prometheus UI | Grafana |
|---|---|---|
| Execute PromQL queries | Yes | Yes, through a Prometheus data source |
| Display basic time-series graphs | Yes | Yes |
| Build advanced dashboards | Limited | Yes |
| Multiple visualization types | Limited | Yes |
| Combine multiple data sources | Limited | Yes |
| Dashboard sharing | Limited | Yes |
| Alerting | Prometheus alerting rules | Grafana Alerting |
| Primary purpose | Metrics exploration and troubleshooting | Visualization and observability |

### When Should You Use Each Tool?

**Use Prometheus UI when:**
- Learning PromQL.
- Testing monitoring queries.
- Troubleshooting missing metrics.
- Checking scrape target health.
- Inspecting Prometheus configuration.
- Investigating alerting rules.

**Use Grafana when:**
- Building infrastructure monitoring dashboards.
- Visualizing multiple metrics together.
- Monitoring Kubernetes clusters.
- Creating reusable dashboards.
- Combining metrics with logs and traces.
- Providing monitoring visibility to operations teams.

---

## 11. Practical Exercise: Exploring Kubernetes Metrics

### Objective

Explore the metrics collected by Prometheus from the Amazon EKS cluster deployed in the previous project.

### Exercise 1: Verify Monitoring Targets

1. Access the Prometheus web interface.
2. Navigate to the Targets page.
3. Review the available monitoring jobs.
4. Identify targets reporting an UP status.
5. Investigate any targets reporting DOWN.

**Expected Learning:** Understand how Prometheus identifies monitoring targets and reports scrape health.

### Exercise 2: Monitor Worker Node CPU Utilization

Execute:

`100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))`

Switch to the graph view and observe CPU utilization over time.

**Expected Learning:** Understand how PromQL calculates CPU utilization using counter metrics.

### Exercise 3: Monitor Available Memory

Execute:

`node_memory_MemAvailable_bytes`

Observe available memory across Kubernetes worker nodes.

**Expected Learning:** Understand how infrastructure metrics can help identify resource constraints.

### Exercise 4: Monitor Kubernetes Pods

Execute:

`kube_pod_info`

Review the labels associated with the returned metrics.

**Expected Learning:** Understand how kube-state-metrics exposes Kubernetes object information.

### Exercise 5: Investigate Container Restarts

Execute:

`increase(kube_pod_container_status_restarts_total[1h]) > 0`

This identifies container time series that recorded restarts during the previous hour.

**Expected Learning:** Understand how historical metrics help identify potentially unstable workloads.

---

## 12. Key Concepts to Remember

| Concept | Description |
|---|---|
| Monitoring Objective | Defines what should be monitored and why |
| Metric | Numerical measurement of system behavior |
| Target | Endpoint scraped by Prometheus |
| Instance | Individual monitoring target |
| Job | Logical grouping of monitoring targets |
| Scraping | Retrieving metrics from an endpoint |
| PromQL | Language used to query Prometheus metrics |
| Table View | Displays query results as values and labels |
| Graph View | Displays metric behavior over time |
| Node Exporter | Provides node-level system metrics |
| kube-state-metrics | Provides Kubernetes object-state metrics |
| Prometheus Operator | Manages Prometheus through Kubernetes custom resources |
| Grafana | Provides advanced dashboards and visualization |

---

## 13. Learning Outcomes

After completing this module, I will be able to:

1. Define meaningful monitoring objectives for infrastructure and applications.
2. Identify the metrics needed to monitor Kubernetes cluster health.
3. Access the Prometheus web interface using Kubernetes port forwarding.
4. Navigate Prometheus monitoring targets and configurations.
5. Explain the relationship between Prometheus jobs and instances.
6. Execute basic PromQL queries to retrieve monitoring data.
7. Visualize CPU, memory, and Kubernetes metrics.
8. Identify unavailable monitoring targets and investigate anomalies.
9. Understand how the Prometheus Operator manages monitoring configuration.
10. Explain why Grafana is commonly used alongside Prometheus for advanced visualization.

---

## 14. Summary

Prometheus provides a built-in web interface for exploring, querying, and visualizing infrastructure and application metrics.

The interface is particularly useful for:

- Understanding available monitoring data.
- Checking monitoring target health.
- Learning and testing PromQL.
- Investigating resource utilization.
- Troubleshooting monitoring configuration.

However, Prometheus UI is primarily designed for **metrics exploration and troubleshooting**, rather than comprehensive dashboard visualization.

For advanced dashboards and broader observability, Prometheus is commonly integrated with Grafana.

**Key Takeaway:**

Effective monitoring begins with understanding what needs to be monitored, identifying meaningful metrics, and using those metrics to detect abnormal system behavior.

Prometheus provides the monitoring data, PromQL provides the ability to analyze it, and Grafana provides advanced visualization capabilities.