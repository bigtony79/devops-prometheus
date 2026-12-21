# Limitations of Prometheus


Prometheus is powerful, but it has limitations that become more important as monitoring environments grow.


## Scalability Challenges


A single Prometheus server collects and stores metrics locally.


As the number of monitored targets and time series increases, Prometheus requires additional:


- CPU resources.
- Memory.
- Disk capacity.
- Network bandwidth.


Large environments may exceed the practical capacity of a single server.


## Local Storage


Prometheus primarily uses local storage.


This makes it simple to deploy but introduces challenges for:


- Long-term metric retention.
- Highly available storage.
- Centralized monitoring across regions.
- Large-scale historical analysis.


## High Cardinality


Prometheus identifies time series using metric names and labels.


Each unique combination of metric name and label values creates a distinct time series.


For example, adding a unique user ID or request ID as a metric label can generate a very large number of time series.


This is called **high cardinality**.


High cardinality can significantly increase memory usage, storage requirements, and query processing costs.


## Monitoring Scope


Prometheus is primarily designed for numerical metrics.


It is not a replacement for a dedicated log management or distributed tracing system.


For complete observability, organizations often combine:


- Prometheus for metrics.
- Grafana Loki or another logging platform for logs.
- Grafana Tempo or Jaeger for distributed tracing.


---


## How to Address Prometheus Limitations


Several approaches can improve Prometheus performance and scalability.


### Increase Server Resources


A straightforward approach is to allocate additional resources to the Prometheus server.


Examples:
- Increase available RAM.
- Add CPU capacity.
- Expand disk storage.
- Use faster storage.


This approach is commonly called **vertical scaling**.


However, vertical scaling has practical limits.


### Reduce Unnecessary Metrics


Collect only the metrics needed for monitoring and troubleshooting.


Possible optimizations include:


- Disable unnecessary exporter collectors.
- Drop unneeded metrics using metric relabeling.
- Avoid high-cardinality labels.
- Review scrape intervals.
- Reduce unnecessary historical retention.


**Tradeoff:** Reducing metric collection can lower resource usage but may also remove information needed for troubleshooting.


### Distribute Monitoring Workloads


Instead of using one Prometheus server to monitor an entire environment, deploy multiple Prometheus instances.


For example:


- Prometheus Server A monitors development.
- Prometheus Server B monitors staging.
- Prometheus Server C monitors production.


This distributes the monitoring workload.


### Use Long-Term Storage Solutions


For large-scale environments, Prometheus can be integrated with systems such as:


- Thanos.
- Grafana Mimir.
- VictoriaMetrics.


These solutions provide different approaches to scalable metrics storage, centralized querying, and longer retention.


---

