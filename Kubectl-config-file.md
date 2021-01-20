There are three part of config file:
* metadata: name, etc
* specification: image, replica, volume, etc.
* status: automatically generated.
* sample:
```
  apiVersion:
  kind:
  metadata: # metadata can have only name and labels
    name: name_of_object
    labels:
     app: object_id(unique to object)
     type: bla bla(optional for filtering)
     # any key value under labels
  spec:
   containers:
    - name: image  # dash means list item , containers is a list. 
      image: path
```

Status is checked continuously, if actual != desired then Kubernetes updated the objects based on the config.

Status information from `etcd`


In deployment and service:
* targetPort (Service) should match containerPort(deployment)
* labels must match as well.