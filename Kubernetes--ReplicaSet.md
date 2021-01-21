Pointers:
* Replication of pods in single/multiple nodes.
* Maintains the replica count. If count decreases it will create based on pod template definition.
* sample:
```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: <replicaset name>
  labels:
     app: app-rc
     type: front-end
spec:
  template:
    <pod-metadata and specs>

  replicas: replica counts.
  selector:
    matchLabels:  # can be used for pods who's definition is not present in template.
      type: <matching pod labels>
```