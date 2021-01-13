Nodes -> Master and slave. 
Each node has multiple pods.
3 processes are installed in each nodes.
- container runtime 
- kubelet: scheduling + running + starting pods based on configuration. Allocating resources(storage + compute) for pod.
- kube proxy: forwards requests from service to pods.
