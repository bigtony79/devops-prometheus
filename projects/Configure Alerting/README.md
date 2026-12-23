# Configure Prometheus Alerting for Kubernetes

## Overview

This project extends the Prometheus monitoring stack deployed on Amazon EKS by configuring custom alerting rules and email notifications. Prometheus evaluates metric-based conditions, the Prometheus Operator loads the rules from a Kubernetes `PrometheusRule` resource, and Alertmanager routes firing alerts to a configured email receiver. Grafana helps visualize the infrastructure metrics behind the alerts.

The lab focuses on detecting **high node CPU utilization** and **frequent container restarts**, then validating the alerting workflow. A container restart counter is not the same as a direct test for a pod that cannot start.

## Technologies Used

- **Kubernetes / Amazon EKS:** Hosts the application and monitoring stack.
- **Prometheus:** Collects metrics and evaluates alerting rules written in PromQL.
- **Prometheus Operator:** Manages `PrometheusRule` and Alertmanager custom resources.
- **Alertmanager:** Groups, routes, and sends notifications.
- **Grafana:** Visualizes CPU and Kubernetes metrics.
- **Helm / kube-prometheus-stack:** Provides the monitoring components.
- **Linux, kubectl, YAML:** Used to configure, deploy, and inspect resources.
- **stress-ng:** Generates CPU load for testing.
- **SMTP/email:** Notification delivery channel.

## Prerequisites

1. A working Kubernetes cluster, such as the EKS cluster from the preceding monitoring project, and a functioning `kubectl` context.
2. The `kube-prometheus-stack` Helm release named `monitoring` installed in the `monitoring` namespace, with Prometheus, Alertmanager, Grafana, Node Exporter, and kube-state-metrics healthy.
3. Permissions to create `PrometheusRule`, Secret, and Alertmanager-related custom resources in `monitoring`.
4. The supplied `alert-rules.yaml` file and the separately prepared `email-secret.yaml` and `alert-manager.yaml` files. **Only `alert-rules.yaml` was provided for review; the email and Alertmanager manifests must be checked against the installed Operator's schema before use.**
5. An SMTP server, sender address, recipient address, and suitable credentials (for example, an app password if supported by your mail provider). Confirm network access to the SMTP endpoint.
6. A non-production environment for the CPU stress test, with adequate node capacity and permission to create a temporary pod.

> **Security:** Never commit SMTP passwords, decoded Secrets, or live credentials to GitHub. Base64 encoding is not encryption. Prefer a secret manager or a securely managed Kubernetes Secret.

## Project Description

The alerting workflow is: **exporters and kube-state-metrics → Prometheus → alerting rules → Alertmanager → email receiver**. Grafana is used separately to inspect the metric trends.

The custom rules in this lab are:

| Alert | Expression/condition | Duration | Severity |
| --- | --- | --- | --- |
| `HostHighCPUUsage` | Node CPU utilization exceeds **50%**, calculated from `node_cpu_seconds_total{mode="idle"}` over **2 minutes** | `for: 2m` | `warning` |
| `KubernetesPodCrashLooping` | `kube_pod_container_status_restarts_total > 5` | `for: 0m` | `critical` |

**Interpretation:** The CPU rule must remain true for two minutes before firing. The restart rule checks a cumulative restart count and can fire as soon as the rule is evaluated; it does not necessarily mean a container is *currently* crash-looping. For a recent-restart alert, consider `increase(kube_pod_container_status_restarts_total[10m]) > 5` with an appropriate `for` duration. For pods that cannot start, monitor waiting reasons, readiness, or deployment availability instead.

## Implementation Steps

### Step 1: Create and understand `alert-rules.yaml`

The provided file defines a Kubernetes **`PrometheusRule`** custom resource (`apiVersion: monitoring.coreos.com/v1`), which the Prometheus Operator uses to configure alerting and recording rules.

Its main elements are:

- **`metadata.name: host-alerts`** and **`metadata.namespace: monitoring`** identify the rule resource.
- **`metadata.labels`** include `app: kube-prometheus-stack` and `release: monitoring`. The release label is important because the installed Prometheus instance may select rules based on Helm release labels.
- **`spec.groups[0].name: host-alerts`** groups related rules for evaluation.
- **`HostHighCPUUsage`** evaluates `100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 50`. It uses a two-minute CPU rate window and a separate `for: 2m` pending period.
- **`KubernetesPodCrashLooping`** evaluates `kube_pod_container_status_restarts_total > 5` without an additional waiting period (`for: 0m`).
- **`labels`** attach `severity` and `namespace` values to alerts for routing and filtering.
- **`annotations`** supply human-readable summaries and descriptions. Templates such as `{{ $labels.instance }}`, `{{ $labels.pod }}`, and `{{ $value }}` are resolved from the firing alert.

**Important detail:** The `namespace: monitoring` label on an alert does not restrict the Kubernetes namespaces queried by its PromQL expression. In the restart alert, it may also overwrite the original `namespace` label in the resulting alert, making the notification misleading. Remove that custom alert label or rename it (for example, `team: monitoring`) if you want to preserve the affected pod's namespace.

Keep the manifest in version control only after reviewing these semantics; no credentials belong in this file.

### Step 2: Apply the custom alert rules

```bash
kubectl apply -f alert-rules.yaml
```

![Applied custom Rules](images/alert_rules_1.png)

Confirm the custom resource exists:

```bash
kubectl get prometheusrules -n monitoring
kubectl describe prometheusrule host-alerts -n monitoring
```

![Applied custom Rules](images/alert_rules_2.png)

If the rules do not appear in Prometheus, inspect the `Prometheus` custom resource's `ruleSelector` and the labels on `host-alerts`.

### Step 3: Check alert rules in the Prometheus UI

```bash
kubectl port-forward service/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090
```

Open [Prometheus](http://127.0.0.1:9090) and navigate to **Alerts** or **Status → Rules** (depending on the UI version). Find the `host-alerts` group and review each alert's state: **inactive**, **pending**, or **firing**.

![Prometheus UI](images/prometheus_ui_1.png)

### Step 4: Open Grafana and inspect Kubernetes metrics

In another terminal:

```bash
kubectl port-forward service/monitoring-grafana -n monitoring 8080:80
```

Open [Grafana](http://127.0.0.1:8080), sign in, and inspect the **Kubernetes / Compute Resources / Cluster** dashboard if it is installed. Dashboard availability and names depend on chart version and provisioning settings.

![Grafana UI](images/grafana_ui_1.png)

### Step 5: Run a CPU stress test

In the test cluster, create a short-lived workload:

```bash
kubectl run cpu-test --image=polinux/stress-ng -- --cpu 4 --timeout 60s --metrics-brief
kubectl get pod
```

![cpu stress test](images/cpu_stress_1.png)

**Testing limitation:** The rule evaluates **node-wide** CPU usage, not just the test pod. A 60-second stress test may not trigger an alert requiring CPU above 50% for **two continuous minutes**. The workload may also finish before the rule can fire. Use an appropriately sized, longer test only in a disposable cluster, or temporarily shorten the alert's `for` duration for a controlled test, then restore the original rule. Verify the pod actually schedules and generates load.

### Step 6: Compare CPU usage in Prometheus and Grafana

In Prometheus, inspect the CPU expression used by the rule:

```promql
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100)
```

Compare the affected node and time range in Grafana. Check whether the alert progressed from **pending** to **firing**. Do not assume an email will be sent merely because a CPU spike appears in a graph.

![Prometheus UI](images/prometheus_ui_2.png)

![Grafana UI](images/grafana_ui_2.png)

### Step 7: Configure Alertmanager for email notifications

Prepare `alert-manager.yaml` for the **Alertmanager custom resource configuration supported by your installed Prometheus Operator**, typically an `AlertmanagerConfig` resource, or configure the Helm chart's Alertmanager values. The exact schema depends on the installed CRD version.

The configuration should define:

- **Route:** Which alerts should be sent to which receiver, optionally filtering by `severity` or other labels.
- **Receiver:** The email recipient(s) and notification integration.
- **SMTP settings:** Mail host and port, sender address, authentication username, and TLS requirements.
- **Credentials:** A reference to the Kubernetes Secret rather than a password embedded in the manifest.
- **Grouping and repeat behavior:** How notifications are combined and when they are resent.

> The contents of `alert-manager.yaml` were not attached, so its field names, Secret references, and compatibility cannot be validated here. Also confirm that the Alertmanager custom resource selects your `AlertmanagerConfig` using its namespace and label selectors; creating the object alone may not activate it.

### Step 8: Create or apply the email credential Secret

Prepare `email-secret.yaml` to match the Secret name and key expected by your Alertmanager configuration, then apply it:

```bash
kubectl apply -f email-secret.yaml
```

If authoring a Secret manifest manually, its `data` values must be Base64-encoded, or use `stringData` with appropriate secure handling. **Neither format makes a committed manifest safe.** Keep the credential file out of the repository and ensure it is excluded by `.gitignore`. Prefer creating the Secret from a protected environment or using an external secret manager.

### Step 9: Apply the Alertmanager configuration

```bash
kubectl apply -f alert-manager.yaml
```

![alert manager deployed](images/alertmanager_1.png)

![alert manager deployed](images/alertmanager_2.png)

Verify the resource was accepted and selected by Alertmanager. For example, if the file defines an `AlertmanagerConfig`:

```bash
kubectl get alertmanagerconfigs -n monitoring
kubectl get alertmanagers -n monitoring
```

Inspect the Alertmanager UI or configuration status to confirm the receiver and route are active. A successful `kubectl apply` does not by itself prove that email routing is operational.

### Step 10: Verify email notifications and troubleshoot

When a rule is **firing** and Alertmanager has a matching receiver route, verify that an alert email arrives in the configured inbox. Check the sender, subject, severity, affected instance or pod, and notification timing.

![emails](images/emails-1.png)

If email does not arrive, check:

1. **Prometheus:** Is the rule loaded and firing?
2. **Alertmanager:** Did it receive the alert, and does a route match?
3. **Secret:** Do the Secret name, key, namespace, and credentials match the configuration?
4. **SMTP:** Are host, port, TLS, authentication, and network egress correct?
5. **Notification timing:** Are grouping or repeat intervals delaying delivery?

Inspect the Alertmanager container logs:

```bash
kubectl logs alertmanager-monitoring-kube-prometheus-alertmanager-0 -n monitoring -c alertmanager
```

The pod name may differ in another Helm release; use `kubectl get pods -n monitoring` to find the current name.

## Learning Outcomes

By completing this project, I will be able to:

- Define and deploy custom Prometheus alerting rules with the `PrometheusRule` CRD.
- Explain PromQL alert expressions, `for` durations, severity labels, and notification annotations.
- Distinguish high node CPU usage from application-level CPU consumption.
- Understand the difference between cumulative restart counts and recent crash-loop behavior.
- Validate alert states in Prometheus and correlate them with Grafana dashboards.
- Configure Alertmanager routing and email receivers using the Operator-supported approach.
- Handle SMTP credentials using Kubernetes Secrets without publishing them to GitHub.
- Diagnose alerting problems across rule evaluation, Alertmanager selection, routing, and email delivery.


