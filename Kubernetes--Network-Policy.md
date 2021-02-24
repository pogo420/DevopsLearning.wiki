### Pointers:
* Network policies are `kubernetes` object.
* They restrict network traffic (Both ingress and egress) for a pod/application.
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