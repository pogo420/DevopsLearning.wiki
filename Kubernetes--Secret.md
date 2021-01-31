**Kubernetes Secret**

* `kubectl create secret generic <secret-name> --from-literal=<key>=<value> --from-literal=<key>=<value>`
* `kubectl create secret generic <secret-name> --from-file=/path/to/file`

* We can use list of env variables from secret, like:
```
envFrom:
 secretRef:
  name: app-config
```
* We can create selective env from config map, like:
```
env:
 - name: APP_COLOUR
   valueFrom:
    secretKeyRef:
     name: app-config
     key: APP_COLOUR
```
* We can mount as volume as well.
```
volumes:
 - name: app-config-volume
   secret:
    secretName: app-config
```