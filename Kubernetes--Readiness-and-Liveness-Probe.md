Pointers:
* We can define the ready condition of a pod.
   * http test endpoint response.
   * custom script that will run in a container and exit successfully.
   * tcp socket is listening.
* Under `spec` of prod definitions add `readinessProbe`
* K8 will set the pod status ready after it get positive response from `readinessProbe`
* http samples:
```
readinessProbe:
  httpGet:
    path: /url
    port: 8080
```
* tcp samples:
```
readinessProbe:
  tcpSocket:
    port: 8080
```
* http samples:
```
readinessProbe:
  exec:
    command:
    - command 1
    - command 2
```