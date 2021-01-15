**Getting info:**

* `kubectl get <pods|deployments|service|jobs|others objects>`

**Local validation of configs**

* use `--dry-run` in commands.
* using dry run commands are run locally, no calls to API server is done. Mostly used for config file validation.

**Creating info:**
* `kubectl create deployments --mage=<image_url>`

**Checking logs:**
* `kubectl logs <pod_name>`

**Checking state change of pods:**
* `kubectl describe pod <pod_name>`

**Checking inside the pod**
* `kubectl exec -it <pod_name> -- bin/bash`