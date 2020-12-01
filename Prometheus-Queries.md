# PROMETHEUS QUERIES FOR MONITORING OF OC CLUSTER   

 Prometheus provides a functional query language called PromQL (Prometheus Query Language) that lets the user select and aggregate time series data in real time. The result of an expression can either be shown as a graph, viewed as tabular data in Prometheus's expression browser, or consumed by external systems via the HTTP API.This document discusses about some Prometheus Queries which might help the users for monitoring and tracking their clusters.


## 1. Overall I/O load on your instance
***


The below expression is used for the global health-check of our system, we will be able to know the overall I/O load on our system. The node exporter exposes the following metric :  
    `rate(node_disk_io_now[5s])`  
 and computing the rate for this metric will give the overall I/O load.Here, [5s] represents the time duration (d) of the query to be executed. Higher `d` smooths the graph, while lower `d` brings more noise to the graph. 


## 2. Node disk's I/O Queries  

***
 Below are the various I/O queries made on the node disks:   
 
`node_disk_io_time_seconds_total` -- It serves as a counter and is incremented when I/O is in progress and hence is used to calculate disk 
 I/O utilisation  
`node_disk_read_bytes_total` -- It gives the total bytes read by the I/Os.  
`node_disk_written_bytes_total` -- It shows the number of bytes written by the I/Os.     
`node_disk_read_time_seconds_total` -- It shows the total time taken by a read I/Os.   
`node_disk_write_time_seconds_total` -- This is the total number of seconds spent by all writes.      
`node_disk_reads_completed_total`  -- It shows the number of read I/Os that are completed.      
`node_disk_writes_completed_total` -- The total number of writes completed successfully.     
   


## 3. Resource Metric: Node Memory Usage
***

 `node_memory_MemTotal_bytes` is the total amount of physical memory in the machine. But note that there is **no used memory metric**, so you have to somehow calculate it and thus how much memory is not used from other metrics.  

`node_memory_MemFree_bytes` is the amount of memory that isn’t used by anything,but that doesn’t mean it is all the memory you have to spare. In theory your page cache `(node_memory_Cached_bytes)` can be reclaimed, as can your write buffers `(node_memory_Buffers_bytes)`, but that could adversely affect performance for some applications. In addition, there are various other kernel structures using memory such as slab and page tables.  

`node_memory_MemAvailable` is a heuristic from the kernel for how much memory is really available, but was only added in version 3.14 of Linux. If you are running a new enough kernel, this is a metric you could use to detect memory exhaustion.

## 4. Resource Metric: Kubernetes CPU Usage
***

The below expression will give the CPU usage for all pods belonging to the cluster.
`sum(rate(container_cpu_usage_seconds_total{container_name!="POD",pod_name!=""}))`


## 5. Resource Metric: Kubernetes Container CPU usage
***

The first expression will show CPU usage for individual instances of each container whereas the second expression aggregates CPU usage for all containers with the same name.  
a. `rate(container_cpu_usage_seconds_total{container_name!="POD",pod_name!=""})`  
b. `sum(rate(container_cpu_usage_seconds_total{container_name!="POD",pod_name!=""})) by (container_name)`  


## 6. Alertmanager
***

The Alertmanager handles alerts sent by client applications such as the Prometheus server. It takes care of duplicating, grouping, and routing them to the correct receiver integration such as email, PagerDuty, or OpsGenie. It also takes care of silencing and inhibition of alerts.  


The below alertmanager's query sends an alert whenever the service is down.  
   `absent(count(kube_service_info{service=“<servicename>“,namespace=“<ns>“}))==1`

## 7. Resource Metric given by consul_up
***
The metric to make note of here is **consul_up**. Some exporters return an HTTP error to Prometheus when fetching data fails, which results in **up** being set to 0 in Prometheus. But many exporters will still be successfully scraped in this scenario and use a metric such as `consul_up` to indicate if there was a problem. Accordingly, when alerting on `Consul` being down, both `up` and `consul_up` should be checked. If Consul is stopped, check the /metrics and you will see the value changes to 0, and back to 1 again when Consul is started again.  

`consul_catalog_service_node_healthy` tells about the health of the various services in the Consul node, similar to how `kube-state-metrics`  tells  about the health of nodes and containers but across an entire Kubernetes cluster.