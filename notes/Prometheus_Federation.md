# Prometheus Federation


**Prometheus Federation** allows one Prometheus server to retrieve selected time-series data from another Prometheus server.


Federation is useful when monitoring infrastructure is distributed across multiple environments, clusters, or regions.


## How Federation Works


Consider an organization with three Kubernetes clusters:


- Development cluster.
- Staging cluster.
- Production cluster.


Each cluster runs its own Prometheus instance.


A central Prometheus server can be configured to scrape selected metrics from these Prometheus instances through their `/federate` endpoints.


This creates a hierarchical monitoring architecture.


## Benefits of Federation


**1. Centralized Visibility**


A central Prometheus server can collect selected metrics from multiple monitoring environments.


**2. Distributed Monitoring**


Each Prometheus instance continues monitoring its own infrastructure independently.


**3. Reduced Central Collection Load**


A central server can collect aggregated or selected metrics rather than scraping every application directly.


**4. Multi-Cluster Monitoring**


Federation can support monitoring across multiple Kubernetes clusters or infrastructure environments.


## Important Considerations


Federation is not automatically a complete solution for:


- Long-term metrics storage.
- Global high availability.
- Unlimited horizontal scaling.


For large-scale monitoring environments, systems such as Thanos or Grafana Mimir may provide additional capabilities.


---

