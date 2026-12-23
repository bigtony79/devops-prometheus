# Deploy a Prometheus Monitoring Stack on Amazon EKS

## Overview

This hands-on DevOps project deploys an online shopping microservices application to **Amazon Elastic Kubernetes Service (EKS)** and installs the **kube-prometheus-stack** Helm chart to monitor Kubernetes infrastructure. The stack includes Prometheus, Alertmanager, Grafana, Prometheus Operator, kube-state-metrics, and Node Exporter.

The goal is to learn how a production-style Kubernetes monitoring stack is installed, organized, inspected, and used to observe cluster resources. **Scope:** the default stack provides Kubernetes and node metrics; application-specific request latency, errors, and other business metrics require additional instrumentation and scrape configuration.

## Technologies Used

| Technology | Role |
| --- | --- |
| AWS EKS | Managed Kubernetes cluster |
| `eksctl` | EKS cluster provisioning |
| Kubernetes / `kubectl` | Application deployment and resource inspection |
| Helm | Installation of the monitoring chart |
| Prometheus | Scraping, storing, and querying metrics |
| Prometheus Operator | Managing Prometheus and Alertmanager through Kubernetes custom resources |
| Alertmanager | Routing and grouping alerts |
| Grafana | Monitoring dashboards |
| kube-state-metrics | Kubernetes object-state metrics |
| Node Exporter | Worker-node operating system metrics |
| Linux | Command-line environment |
| Redis | Shopping-cart backing store |

## Prerequisites

- An AWS account with permission to provision EKS, EC2, VPC networking, IAM resources, and load balancers, plus awareness of associated AWS charges.
- AWS CLI installed and authenticated (`aws sts get-caller-identity`).
- `eksctl`, `kubectl`, and Helm installed and accessible in the shell.
- A working AWS region and enough service quotas and compute capacity for the microservices and monitoring stack.
- This repository's `config-microservices.yaml` file in the working directory.
- Network access to container registries and the Prometheus Community Helm chart repository.

> **Cost reminder:** EKS cluster management, worker nodes, storage, and load balancers can incur charges. Delete the lab resources when finished.

## Project Description

The project has two workloads:

1. **Online shopping application:** The supplied manifest defines Kubernetes Deployments and Services for `frontend`, `emailservice`, `recommendationservice`, `productcatalogservice`, `paymentservice`, `currencyservice`, `shippingservice`, `adservice`, `cartservice`, `checkoutservice`, and `redis-cart`. The frontend is exposed through a `NodePort` service on port **30007** and a separate `LoadBalancer` service on port **80**. Most backend services use internal `ClusterIP` services. The Redis deployment uses an `emptyDir` volume, so cart data is ephemeral.
2. **Monitoring stack:** Installed into a separate `monitoring` namespace with Helm release name `monitoring`. Prometheus gathers metrics, kube-state-metrics reports Kubernetes object states, Node Exporter reports host metrics, Grafana provides dashboards, and Alertmanager handles notifications when configured.


## Implementation Steps

### 1. Create an EKS cluster

Provision a cluster using `eksctl` :

```bash
eksctl create cluster
```

![eksctl cluster](images/eksctl-eks-creation.png)

Verify that the cluster nodes are ready:

```bash
kubectl get nodes
```

![kubectl get nodes](images/eksctl-kubectl-verification.png)

### 2. Deploy the shopping microservices

Apply the manifest:

```bash
kubectl apply -f config-microservices.yaml
```

![kubectl apply deployment microservices](images/kubectl_apply_shopping_microservices.png)

Check application pods and services (the manifest does not specify a namespace, so it uses your current namespace):

```bash
kubectl get pods
kubectl get services
kubectl get deployments
```

![kubectl get pod](images/kubect_get_pod_microservices.png)

Wait for pods to reach `Running` and become ready. If a pod fails, investigate with `kubectl describe pod POD_NAME` and `kubectl logs POD_NAME`. The application frontend can be accessed using the external address assigned to `frontend-external` if the load balancer is successfully provisioned.

### 3. Add the Prometheus Community Helm repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

![helm repo add and update](images/helm_repo_add_update.png)

### 4. Create the monitoring namespace

```bash
kubectl create namespace monitoring
```

This separates the monitoring resources from the application resources.

![kubectl namespace](images/kubectl_namespace.png)

### 5. Install the monitoring stack

```bash
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring
```

This installs a chart-managed collection of monitoring components. Exact Kubernetes resource names and counts can vary by chart version and cluster configuration.

Check the installation:

```bash
helm list -n monitoring
kubectl --namespace monitoring get pods -l "release=monitoring"
kubectl get all -n monitoring
```

![kubectl get pods monitoring](images/kubectl_prometheus_stack.png)

![kubectl get all -n monitoring](images/kubectl_get_all.png)

### 6. Inspect the monitoring components

#### StatefulSets: Prometheus and Alertmanager

StatefulSets are used for components that need stable identities and potentially persistent storage. There are two StatefulSets, one for Prometheus and one for Alertmanager.

```bash
kubectl get statefulsets -n monitoring
```

![prometheus statefulsets](images/prom_statefulsets.png)

#### Deployments: Operator, Grafana, and kube-state-metrics

There are three Deployments. The Operator reconciles monitoring custom resources; Grafana visualizes metrics; kube-state-metrics exposes Kubernetes object-state metrics. Deployments normally create ReplicaSets to manage their pods.

```bash
kubectl get deployments -n monitoring
```

![prometheus deployments](images/prom_deployments.png)

#### ReplicaSets

Three ReplicaSets associated with the Deployments.

```bash
kubectl get replicasets -n monitoring
```

![prometheus replicaset](images/prom_replicasets.png)

#### DaemonSet: Node Exporter

A DaemonSet schedules Node Exporter on eligible nodes to expose operating-system metrics such as CPU, memory, and filesystem usage.

```bash
kubectl get daemonsets -n monitoring
```

![prometheus daemonset](images/prom_daemonset.png)

#### Pods

Pods run the containers managed by the Deployments, StatefulSets, and DaemonSets.

```bash
kubectl get pods -n monitoring -o wide
```

![prometheus pods](images/prom_pods.png)

#### Services

Kubernetes Services provide stable network endpoints for monitoring components.

```bash
kubectl get services -n monitoring
```

![prometheus services](images/prom_services.png)

#### ConfigMaps

ConfigMaps hold non-sensitive configuration. Many monitoring settings are generated or managed by Helm and the Operator.

```bash
kubectl get configmaps -n monitoring
```

![prometheus configmap](images/prom_configmap.png)

#### Secrets

Secrets may contain credentials, certificates, and other sensitive configuration. Avoid committing decoded Secret values to GitHub.

```bash
kubectl get secrets -n monitoring
```

![prometheus secrets](images/prom_secrets.png)

#### Custom Resource Definitions (CRDs)

The Operator extends the Kubernetes API with resource types such as `Prometheus`, `Alertmanager`, `ServiceMonitor`, and `PrometheusRule`. CRDs are cluster-scoped, even when the corresponding custom resources are namespaced.

```bash
kubectl get crd
kubectl get servicemonitors -A
kubectl get prometheusrules -A
```

![prometheus crds](images/prom_crds.png)

### 7. Examine component configurations

Inspect the resources installed in your cluster:

```bash
kubectl get statefulsets -n monitoring
kubectl get deployments -n monitoring
```

To save human-readable descriptions locally:

```bash
kubectl describe statefulset prometheus-monitoring-kube-prometheus-prometheus -n monitoring > prom.yaml
kubectl describe statefulset alertmanager-monitoring-kube-prometheus-alertmanager -n monitoring > alert.yaml
kubectl describe deployment monitoring-kube-prometheus-operator -n monitoring > oper.yaml
```

### 8. Optional cleanup

Delete the Helm release and application resources, then the EKS cluster:

```bash
helm uninstall monitoring -n monitoring
kubectl delete -f config-microservices.yaml
kubectl delete namespace monitoring
eksctl delete cluster
```

Run the final command with the same cluster context and settings used at creation. Verify deletion of AWS load balancers, volumes, and other billable resources afterward.

## Learning Outcomes

By completing this lab, you will be able to:

- Provision and validate a Kubernetes cluster on Amazon EKS with `eksctl`.
- Deploy and troubleshoot a multi-service application using Kubernetes manifests.
- Install and manage the `kube-prometheus-stack` Helm chart in a dedicated namespace.
- Explain the roles of Prometheus, Alertmanager, Grafana, Prometheus Operator, kube-state-metrics, and Node Exporter.
- Distinguish StatefulSets, Deployments, ReplicaSets, DaemonSets, Services, ConfigMaps, Secrets, and CRDs.
- Use `kubectl` to inspect monitoring resources and diagnose unhealthy pods.








