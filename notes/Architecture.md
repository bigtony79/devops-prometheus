# Prometheus Architecture

The main component of the monitoring system is the **Prometheus Server**.

It is responsible for retrieving metrics, storing them, executing queries, and evaluating alerting rules.

## Main Components of the Prometheus Server

### Time-Series Database (TSDB)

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


### Data Retrieval Worker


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


### HTTP Server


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

