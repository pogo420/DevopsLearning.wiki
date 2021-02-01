**Kubernetes Security Context**
* We can define security context in pod as well as container level.
* Security context like: linux capabilities or user.
* In pod level the security context carried to all its containers.
* Sample:
```
securityContext:
  runAsUser: <user-id>
  capabilities:
    add: []
```
* Add the above snippet under `spec` for pod level and move it under item of `containers` for container level.
* ***IMP: capabilities can be added in container level only***