# Prometheus and Grafana


Prometheus includes a built-in web interface for querying metrics and viewing basic visualizations.


However, for more advanced dashboards, teams commonly integrate Prometheus with **Grafana**.


## What Is Grafana?


Grafana is an open-source observability and data visualization platform.


It connects to data sources such as Prometheus and displays metrics through customizable dashboards.


## Prometheus vs. Grafana


| Prometheus | Grafana |
|---|---|
| Collects monitoring metrics | Visualizes monitoring data |
| Stores time-series metrics | Queries connected data sources |
| Supports PromQL | Supports dashboards and visualizations |
| Evaluates alerting rules | Provides visualization and alerting capabilities |
| Primarily a monitoring backend | Primarily an observability interface |


## Example: Infrastructure Monitoring Dashboard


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