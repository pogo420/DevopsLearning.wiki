### Pointers:
* Network policies are `kubernetes` object.
* They restrict network traffic (Both ingress and egress) for a pod/application.
* If we allow a ingress to a pod, the response from the pod is allowed automatically.
* By default it applies for all pods in all namespace (matching labels).
* We need to mention `namespaceSelector` under `ingress -> from`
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
      namespaceSelector:
        matchLabels:
          <namespace_key>: <value>

    ports:
    - protocol: TCP
      port: 3306
```