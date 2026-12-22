# Install Prometheus Stack in Kubernetes

## Overview

Install Prometheus stack in Kubernetes

## Technologies used:
Prometheus, Kubernetes, Helm, AWS EKS, eksctl, Grafana, Linux

## Project Description:

* Setup EKS cluster using eksctl
* Deploy Prometheus, Alert Manager and Grafana in cluster as part of the Prometheus Operator using Helm chart

## Steps

1. Create EKS Cluster

```
    eksctl create cluster
```
![eksctl cluster](images/eksctl-eks-creation.png)

Once the cluster is ready, you can run the following command to view cluster nodes

```
    kubectl get nodes
```
![kubectl get nodes](images/eksctl-kubectl-verification.png)

2. Deploy the online shopping microservices application

```
    kubectl apply -f config-microservices.yaml
```
![kubectl apply deployment microservices](images/kubectl_apply_shopping_microservices.png)

To view pods of our shopping microservices application

```
    kubectl get pod
```
![kubectl get pod](images/kubect_get_pod_microservices.png)

3. Deploy Prometheus Stack using Helm chart

* Add the helm repository for the chart 
```
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

* Update the repository

```
    helm repo update
```
![helm repo add and update](images/helm_repo_add_update.png)

* Create a dedicated namespace for Prometheus so that it won't be mixed with the Microservices application

```
    kubectl create namespace monitoring
```

![kubectl namespace](images/kubectl_namespace.png)

* Install prometheus helm chart under the namespace `monitoring`

```
    helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring
```



* To check the status , run the following:

```
    kubectl --namespace monitoring get pods -l "release=monitoring"
```

![kubectl get pods monitoring](images/kubectl_prometheus_stack.png)


```
    kubectl get all -n monitoring
```

![kubectl get all -n monitoring](images/kubectl_get_all.png)


4. Understanding Prometheus components

* 2 statefulsets
 - Prometheus server
 - Alertmanager

![prometheus statefulsets](images/prom_statefulsets.png)

* 3 Deployments
 - Prometheus Operator - Created Prometheus and Alertmanager
 - Grafana
 - Kube State Metrics
    - own Helm chart
    - dependency of this Helm chart
    - scrapes K8s components

![prometheus deployments](images/prom_deployments.png)

* 3 ReplicaSets
 - Created by Deployment

![prometheus replicaset](images/prom_replicasets.png)

* 1 DaemonSet
 - Node Exporter DaemonSet - DaemonSet runs on every Worker node
 - Connects to the Server - Translates Worker Node metrics to Prometheus metrics such as CPU usage, load on server etc.

![prometheus daemonset](images/prom_daemonset.png)

* Pods
 - From Deployments and Stateful sets

![prometheus pods](images/prom_pods.png)

* Services

![prometheus services](images/prom_services.png)


* ConfigMaps
 - To view configmaps of the Prometheus stack:

    ```
        kubectl get configmap -n monitoring
    ```

 - Configurations for different parts 
 - Managed by operator 
 - How to connect to default metrics.  

![prometheus configmap](images/prom_configmap.png)

* Secrets
 - Used for Grafana, Prometheus and Alert Manager
 - Certificates, Username & Passwords

![prometheus secrets](images/prom_secrets.png)

* CRDs - Custom Resource Definitions
 - extension of Kubernetes API
 
 ```
    kubectl get crd -n monitoring
 ```

![prometheus crds](images/prom_crds.png)

In summary , we have deployed the monitoring stack where both worker nodes and Kubernetes components are monitored. 

4. Components inside Prometheus, Alertmanager, Operator

* Print out the statefulset
    
    ```
        kubectl get statefulset -n monitoring
        kubectl describe statefulset prometheus-monitoring-kube-prometheus-prometheus -n monitoring > prom.yaml
        kubectl describe statefulset alertmanager-monitoring-kube-prometheus-alertmanager -n monitoring > alert.yaml    
    ```
* Operator
    
    ```
        kubectl get deployment -n monitoring
        kubectl describe deployment monitoring-kube-prometheus-operator -n monitoring > oper.yaml
    ```
You can open the files to understand the container and configuration



