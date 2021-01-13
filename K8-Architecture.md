Nodes -> Master and slave. 
Each node has multiple pods.
3 processes are installed in each nodes.
- container runtime 
- kubelet: scheduling + running + starting pods based on configuration. Allocating resources(storage + compute) for pod.
- kube proxy: forwards requests from service to pods.

Master nodes takes care of all managing.

Api server| query + updates + create
scheduler: which node for a instruction ? Notifies kubelet.
controller manager. Detect state changes,like pod failure etc. Notifies scheduler.
etcd. all changes are saved as key value pair. cluster brain.(NOT APPLICATION DATA).

For multiple master, etcd becomes distributed and api server is load balanced.
Master has less resource than worker nodes.

