There are three part of config file:
* metadata: name, etc
* specification: image, replica, volume, etc.
* status: automatically generated.

Status is checked continuously, if actual != desired then Kubernetes updated the objects based on the config.

Status information from `etcd`