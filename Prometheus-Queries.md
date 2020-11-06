# PROMETHEUS QUERIES FOR MONITORING OF OC CLUSTER 

Prometheus provides a functional query language called PromQL (Prometheus Query Language) that lets the user select and aggregate time series data in real time. The result of an expression can either be shown as a graph, viewed as tabular data in Prometheus's expression browser, or consumed by external systems via the HTTP API.This document discusses about some Prometheus Queries which might help the users for monitoring and tracking their clusters.


## 1. Overall I/O load on your instance
***


The below expression is used for the global health-check of our system, we will be able to know the overall I/O load on our system. The node exporter exposes the following metric :  
    `rate(node_disk_io_now[5s])`  
 and computing the rate for this metric will give the overall I/O load.




## 2. Resource Metric: Kubernetes CPU Usage
***

The below expression will give the CPU usage for all pods belonging to the cluster.
`sum(rate(container_cpu_usage_seconds_total{container_name!="POD",pod_name!=""}[5m]))`


## 3. Resource Metric: Kubernetes Container CPU usage
***

The first expression will show CPU usage for individual instances of each container whereas the second expression aggregates CPU usage for all containers with the same name.  
a. `rate(container_cpu_usage_seconds_total{container_name!="POD",pod_name!=""}[5m])`  
b. `sum(rate(container_cpu_usage_seconds_total{container_name!="POD",pod_name!=""}[5m])) by (container_name)`  


## 4. Alertmanager
***

The Alertmanager handles alerts sent by client applications such as the Prometheus server. It takes care of duplicating, grouping, and routing them to the correct receiver integration such as email, PagerDuty, or OpsGenie. It also takes care of silencing and inhibition of alerts.  


The below alertmanager's query sends an alert whenever the service is down.  
   `absent(count(kube_service_info{service=“<servicename>“,namespace=“<ns>“}))==1`