**What is namespace?**
* Virtual clusters.
* Organizing resources under a name.

**Types of namespace?**
* kube-space -> Managing processes / do not disturb.
* kube-public -> public/non authentication info.
* kube-node-lease -> heart beat of nodes.
* default.

**Features of Namespace**
* We can not share `configmap` and `secret` between namespace(Same component in different namespace can have same reference).
* We can only share `service`.

**How to create resources in a namespace?**
* using `--namespace=<namespace_name>` flag in create command.
* using `namespace: namespace_name` in `metadata` of config files.

**Accessing service in another namespace**
* `<service_name>.<namespace_name>.svc.cluster.local`
