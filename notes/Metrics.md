# Understanding Prometheus Metrics


Prometheus collects numerical measurements called **metrics**.


Metrics are used to represent the state, behavior, and performance of monitored systems.


## Prometheus Metrics Format


Prometheus commonly exposes metrics using a human-readable text-based exposition format.


The traditional Prometheus text format includes:


- `HELP`: Describes the metric.
- `TYPE`: Defines the metric type.
- Metric samples: Contain metric names, labels, and numerical values.


For example, a metric might describe the total number of HTTP requests handled by an application.


## Prometheus Metric Types


Prometheus has four traditional core metric types.


### Counter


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


### Gauge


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


### Histogram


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


### Summary


A **Summary** also measures distributions of observations, such as request durations or response sizes.


Traditional summaries expose:


- `_sum`: Sum of observations.
- `_count`: Number of observations.
- Optional calculated quantiles.


A key difference is that traditional Summary quantiles are calculated by the instrumented application, while traditional Histogram quantiles can be 
calculated from bucket data using PromQL.


**Important:** Summary quantiles generally cannot be aggregated meaningfully across multiple application instances.


---