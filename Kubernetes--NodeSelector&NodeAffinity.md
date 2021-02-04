**NodeSelector:**
* We can force a pod to a certain set of nodes.
* Nodes can be marked with labels.
* We can add node selector in pod definition, under `spec`.
* Sample:
```
NodeSelector:
  key: value
```
* Adding labels to node
`kubectl label nodes node-name key=value`

* *Limitations: We can't use "or" and other complex operations with labels in node selectors.*

**NodeAffinity:**
* Advance power to force pods to specific types of nodes.
* Here is the sample under `spec` of pod.
```
affinity:
 nodeAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
   nodeSelectorTerms:
   - matchExpressions:
     - key: <key>
       operator: In
       values:
       - val1
       - val2
```
* We have multiple complex operators available.
* Affinity type:

|DuringScheduling|DuringExecution|comments|
|---|---|---|
|Required|Ignored| If no node available with the labels, pods are not executed|
|Preferred|Ignored| If no node available with the labels, pods are executed in any available nodes|
|Required|Required| If no node available with the labels, pods are not executed and executing pod are evicted if nodes are not matching|

* During execution: A pod can run on a node but its label changes before finishing. Its fate is determined by that.
* **Limitations: Labeled node can get unlabeled pods, we need to use combination of taint and affinity for node-pod matching**
* **Taints are node level restriction, while node affinity is pod level restriction.**