**Getting info:**

* `kubectl get <pods|deployment|service|jobs|others objects> object_name  --selector key1=value1,key2=value2`
* Add `-o wide` flag for more details.

**Edit existing infrastructure**
* `kubectl <object_type> <object_id_or_name>`

**Shortcuts**
* po -> pod
* rs -> replicaset
* deploy -> deployments 
* svc -> service 
* ns -> namespace
* netpol -> network policies
* pv -> persistent volume
* pvc -> persistent volume claim
* sa -> service account

**Setting context and namespace**
* `kubectl config set-context <context-name> --namespace=<namespace_name>`

**Local validation of configs**

* use `--dry-run=client` in commands.
* using dry run commands are run locally, no calls to API server is done. Mostly used for config file validation.

**Namespace:**
* All commands can be appended by option `--namespace=<namespace_name>`

**Component Under namespace:**
* `kubectl api-resources --namespaced=true`

**Creating info:**
* `kubectl create deployment --image=<image_url>`

**Checking logs:**
* `kubectl logs <pod_name>`
* Add `-f` for streaming logs.

**Creating secret from file:**
`kubectl create secret generic <secret-name> --from-file <path/to/secret-file>`

**Checking state change of pods:**
* `kubectl describe pod <pod_name>`

**Checking inside the pod:**
* `kubectl exec -it <pod_name> -- bin/bash`

**Delete operations:**
* `kubectl delete <pods|deployment|service|jobs|others objects> object_name`
* `kubectl delete -f config_name.yaml`

**Executing config files**
* `kubectl apply -f config_file.yaml`
* we can add `--dy-run` to check for config file syntax and all.
* namespace can be added by adding option `--namespace=<namespace_name>`

**Getting deployment details in yaml**
* `kubectl get deplyment deployment_name -o yaml`

**Creating configs using imperative commands**
* `kubectl run pod_name --image=image_name --port=port_number --dry-run=client -o yaml`
* `kubectl create deployment <deployment-name> --image=image_name --dry-run=client -o yaml`
* `kubectl create deployment <deployment-name> --image=image_name --port=port-number --expose --dry-run=client -o yaml` (Creates deployment + service).
* `kubectl create service <clusterip or loadbalancer> <service-name> --tcp=port --dry-run=client -o yaml`
* `kubectl expose deployment -n <name-space> <deployment_name> --type=<NodePort/LoadBalancer> --port=<> --name=service_name --dry-run=client -o yaml`
* `kubectl run nginx -image=nginx --restart=Never --port=80 --namespace=myname --command --serviceaccount=mysa1 --env=HOSTNAME=local --labels=bu=finance,env=dev  --requests='cpu=100m,memory=256Mi' --limits='cpu=200m,memory=512Mi' --dry-run -o yaml`

**Creating secret from file:**
* `kubectl create secret generic <secret-name> --from-file </path/to/secret/file>`