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
* reference in ingress config.