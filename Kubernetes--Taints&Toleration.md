Pointers:
* Taint is used to restrict certain type of pods to land on a node.
* If a pod is tolerant to a taint, it can be executed in that node.
* A tainted node does not mean a tolerant pod will be executed in that, its only restricts execution of non tolerant pod.
* A tolerant pod can be executed in untainted node as well.
* Enabling a node as tainted:
```
kubectl taint node <node-name> key=value:<taint-effect>
```
* If a non tolerant pod lands on tainted node, its fate is determined by taint-effect, can be:
   * NoSchedule -> Pod won't be scheduled.
   * PreferNoSchedule -> Try to avoid the pod / no guarantee.
   * NoExecute -> Pod won't be scheduled + Existing pod(Before the node was tainted) will be evicted from node.
* Adding tolerations to pod, under `spec`, use the same key value of taint
```
tolerations:
- key: "<key>"
  operator: "Equal"
  value: "<value>"
  effect: "<taint-effect>"
```
* All the above values are in quotes.
* To remove taint(minus at the end).
```
kubectl taint node <node-name> <key><operator><value>:<taint-effect>-
```
* **Taints are node level restriction, while node affinity is pod level restriction.**