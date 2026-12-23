# Configure Alerting for Application

## Overview

## Technologies Used
* Prometheus
* Kubernetes
* Linux

## Project Description:
Configure our Monitoring Stack to notify us whenever CPU usage > 50% or Pod cannot start
* Configure Alert Rules in Prometheus Server
* Configure Alertmanager with Email Receiver

## Notes

### 1. Create alert-rules.yaml 
This file contains our desired custom alert

Explanation of alert-rules.yaml file

### 2. Apply the alerts-rule.yaml file

```
    kubectl apply -f alert-rules.yaml
```
![Applied custom Rules](images/alert_rules_1.png)

```
    kubectl get PrometheusRule -n monitoring
```

![Applied custom Rules](images/alert_rules_2.png)

### 



