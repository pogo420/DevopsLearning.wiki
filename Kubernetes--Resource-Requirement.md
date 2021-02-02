**Pointers:**
* Scheduler assigns pods to a node based on the available resource.
* By default a container requests 0.5 cpu and 256Mi of memory.
* We can modify it and limit as well, under containers
```
resources:
  requests:
    memory: "1Gi"
    cpu: 1
  limits:
    memory: "1Gi"
    cpu: 1  
```
* 1 count of cpu = 1vCPU in aws/1 GCP core/1 Azure core/1 Hyperthread
* Mi is mebibyte , its in multiple of 2. e.g. 1024 etc.
* A container _can't use cpu_ more than limit specified. 
* A container _can use memory_ more than limit specified, if it does constantly that pod is terminated.