### Pointers:
* Network policies are `kubernetes` object.
* They restrict network traffic (Both ingress and egress) for a pod/application.
* If we allow a ingress to a pod, the response from the pod is allowed automatically.
* Sample:
```
apiVersion:
kind:
metadata:
  name: 
spec:
  podSelector:
    matchLabels:
      <key>: <value>

  policyTypes:
  - Ingress

  ingress:
  - from:
    - podSelector:
        matchLabels:
          <key>: <value>

    ports:
    - protocol: TCP
      port: 3306
```