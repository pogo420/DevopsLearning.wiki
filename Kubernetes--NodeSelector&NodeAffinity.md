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
* 