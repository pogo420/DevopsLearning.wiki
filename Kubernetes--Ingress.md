Pointers:

* External service: ip, port, http
* Ingress. https + domain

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