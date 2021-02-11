Pointers:
* We can have multiple containers in a pod.
* for multi container pod to view logs `kubectl logs -f <pod_name> <conatiner_name>`
* With multi containers there are different patterns:
    * Ambassador.
    * Adapter.
    * Sidecar.

 * Sidecar: 
    * pod with helper containers.
    * They share same network space and storage volume.
    * Containers are created and destroyed together.

* Adapter:
    
* Ambassador:
---
* Pod design:
    * Labels are used to group pods/objects.
    * Labels are defined under metadata as key: value
    * Selectors are used to match labels.
    * Annotations under metadata is used for additional information.
   