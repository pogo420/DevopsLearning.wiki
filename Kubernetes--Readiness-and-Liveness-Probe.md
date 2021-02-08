**Readiness Pointers:**
* We can define the ready condition of a pod. When pod is created or recreated.
* Prevents service to send requests to pods whose underlying application is warming up.
* Types of readiness probe.
   * http test endpoint response.
   * custom script that will run in a container and exit successfully.
   * tcp socket is listening.
* Under `containers` of prod definitions add `readinessProbe`
* K8 will set the pod status ready after it get positive response from `readinessProbe`
* http samples:
```
readinessProbe:
  httpGet:
    path: /url
    port: 8080
  initialDelaySeconds: 8  # delay we will give before probing.
  periodSonds: 5  # how often we will probe
  failureThresold: 8  # how many times we will test after failure
 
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

**Liveness Pointers:**
* Similar to readiness probe.
* Its for running containers whose internal app is failing.
* Container is not able to detect the issue.
* Just replace with `livenessProbe`, all keys are exactly same as `readinessProbe`
