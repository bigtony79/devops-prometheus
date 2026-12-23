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

### 3. Login into Prometheus UI to see the new Alert groups

```
    kubectl port-forward service/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090
```

Open a web browser to access ```http://127.0.0.1:9090```

![Prometheus UI](images/prometheus_ui_1.png)

### 4. Login into Grafana U to view the Kubenetes/Compute REsources/Cluster dashboard

```
     kubectl port-forward service/monitoring-grafana -n monitoring 8080:80
```

Open a web browser to access ```http://127.0.0.1:8080```

![Grafana UI](images/grafana_ui_1.png)


### 5. Run a CPU stress test

```
    kubectl run cpu-test --image=polinux/stress-ng -- --cpu 4 --timeout 60s --metrics-brief
    kubectl get pod
```

![cpu stress test](images/cpu_stress_1.png)

### 6. Check both Prometheus and Grafana for CPU usage

![Prometheus UI](images/prometheus_ui_2.png)
![Grafana UI](images/grafana_ui_2.png)


### 7. Configure Alertmanager

explain the alert-manager file config

### 8. Apply the secret for email

Replace the password value with the base64 encoded value of your password. Please make sure not to commit the updated file in GitHub!

```
    kubectl apply -f email-secret.yaml
```

### 9. Apply the alert-manager configuration deployment

```
    kubectl apply -f alert-manager.yaml
```

![alert manager deployed](images/alertmanager_1.png)
![alert manager deployed](images/alertmanager_2.png)
                                                    
### 10. You should see alert emails arrive in your inbox

![emails](images/emails-1.png)

If you run into problems , you can inspect the logs of the alertmanager pod:

```
    kubectl logs alertmanager-monitoring-kube-prometheus-alertmanager-0 -n monitoring -c alertmanager
```


                                                    
                                                    