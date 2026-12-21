# PromQL: Prometheus Query Language


**PromQL** is the query language used to retrieve and analyze time-series metrics stored in Prometheus.


It allows DevOps engineers to filter, aggregate, and calculate metrics.


## What Can PromQL Do?


PromQL can be used to:


- Retrieve current metric values.
- Analyze historical metric behavior.
- Calculate CPU and memory utilization.
- Measure application request rates.
- Identify failed monitoring targets.
- Aggregate metrics across multiple servers.
- Define alerting conditions.


## Common PromQL Examples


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


## Why Is PromQL Important?


PromQL is one of the most important skills when learning Prometheus.


It is used for:


- Troubleshooting.
- Monitoring dashboards.
- Performance analysis.
- Alerting rules.
- Capacity planning.


---