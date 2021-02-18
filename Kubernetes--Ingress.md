## Intro:
* Sophisticated approach for external user traffic. All the logic in K8.
* External service: ip, port, http
* Ingress. https + domain (We define rules, http forwarding to internal service)
* Ingress has two flavors
   * controller(Third Party, Executor of resource logic)
   * resources( builtin, defining routing path(Traffic to service), rules).  

|Flow is|
|---|
|Outside world|
|ingress controller(Third party-nginix)|
|app ingress|
|app service|
|pod|

## Ingress controller
* create deployment with `nginix-ingress-controller` image.
* Supply:
    * nginix path for startup.
    * config map to supply env variables.
    * env variable: POD_NAME and POD_NAMESPACE.
    * HTTP and HTTPS ports.
    * Service to expose the ingress controller to external world.
    * Service Account is needed: Monitor K8 cluster for change in ingress resources and change server configuration accordingly. 

## Ingress resource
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

**How to influence ingress controller via ingress resource**
* We can use annotations under ingress metadata for that.
* For overriding the user url we can using `rewrite-target` annotations.(In some scenarios the exposed URL in the backend service differs from the specified path in the Ingress rule.)
