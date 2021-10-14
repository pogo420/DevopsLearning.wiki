**Architecture Notes:**

Types of Nodes:
* Master.
* Slave. 

Each node has multiple pods.

Cluster is collection of multiple nodes.

3 processes are installed in each nodes:
- container runtime. 
- kubelet: **_scheduling + running + starting pods based on configuration. Allocating resources(storage + compute) for pod_**.
- kube proxy: **_forwards requests from service to pods._**

Master nodes takes care of all managing:
* Api server: Query + Updates + Create request.
* scheduler: Which node for a instruction ? Distributes instruction, Notifies kubelet.
* controller manager: Detect state changes,like pod failure etc. Notifies scheduler/ decision for new pods.
* etcd: All changes are saved as key value pair. cluster brain.(NOT APPLICATION DATA).

For multiple master:
* etcd becomes distributed. 
* api server is load balanced.
* Master has less resource than worker nodes.

**Architecture Diagram:**

![](https://github.com/pogo420/DevopsLearning/blob/master/images/k8-architecture.png)