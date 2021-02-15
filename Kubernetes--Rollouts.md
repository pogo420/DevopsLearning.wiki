Pointers:
* Update deployment config and run `kubectl -f apply deployment.yaml`
* Default is rollout not direct.
* Checking rollout status: `kubectl rollout status deployment/<deployment-name>`
* Rollout history: `kubectl rollout history deployment/<deployment-name>`
* Rollout undo: `kubectl rollout undo deployment/<deployment-name>`