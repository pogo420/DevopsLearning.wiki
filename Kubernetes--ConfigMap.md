**ConfigMap**

* Provides dynamic environmental variable support for containers.
* Quick shortcut to create config files:

`kubectl create configmap webapp-config-map --from-literal APP_COLOR=darkblue --dry-run=client -o yaml`

`kubectl create configmap webapp-config-map --from-file /file/path --dry-run=client -o yaml`

* We can use list of env variables from config map, like:
```
envFrom:
 configMapRef:
  name: app-config
```
* We can create selective env from config map, like:
```
env:
 - name: APP_COLOUR
   valueFrom:
    configMapKeyRef:
     name: app-config
     key: APP_COLOUR
```
* We can mount as volume as well.
```
volumes:
 - name: app-config-volume
   configMap:
    name: app-config
```