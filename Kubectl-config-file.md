There are three part of config file:
* metadata: name, etc
* specification: image, replica, volume, etc.
* status: automatically generated.
* sample:
```
  apiVersion:
  kind:
  metadata:

  spec:
```

Status is checked continuously, if actual != desired then Kubernetes updated the objects based on the config.

Status information from `etcd`


In deployment and service:
* targetPort (Service) should match containerPort(deployment)
* labels must match as well.
