# Configuring Prometheus


Prometheus is primarily configured using a YAML configuration file called:


**`prometheus.yml`**


This file defines how Prometheus collects metrics.


## Important Configuration Parameters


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


## Example Configuration


A basic Prometheus configuration might monitor:


- Prometheus itself.
- A Linux server running Node Exporter.


Prometheus can be configured to scrape both targets every 15 seconds.


For a local environment, the targets would commonly be:


- Prometheus: `localhost:9090`
- Node Exporter: `localhost:9100`


**Note:** These addresses assume both services are reachable through the same network namespace. In Docker or Kubernetes environments, service names 
and networking configurations may differ.


## Monitoring Target Status


Prometheus provides a Targets page through its web interface.


It displays information such as:


- Target endpoint.
- Monitoring job.
- Last scrape time.
- Scrape duration.
- Target health.


This page is useful when troubleshooting monitoring configuration problems.


---