Pointers:

* External service: ip, port, http
* Ingress. https + domain (We define rules, http forwarding to internal service)

|Flow is|
|---|
|Outside world|
|ingress controller(Third party-nginix)|
|app ingress|
|app service|
|pod|

**How to add https?**
* Create a tls secret. 
* reference in ingress config(Under specs with host details).

**Sample**
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dashboard-ingress
  namespace: kubernetes-dashboard
spec:
  rules:
  - host: dashboard.com
    http:
      paths:
      - backend:
          serviceName: kubernetes-dashboard
          servicePort: 80
```

* We can have multiple paths under a host as well like abc.com, abc.com/analytics, abc.com/test etc.
* We can have multiple sub domains(host) under rules as well like abc.com, analytics.abc.com, test.abc.com etc.