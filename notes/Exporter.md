# What Are Exporters?


An **exporter** is a component that collects metrics from a system or service and exposes them in a format Prometheus can scrape.


Not every application natively exposes Prometheus-compatible metrics.


Exporters help bridge this gap.


## Common Prometheus Exporters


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

