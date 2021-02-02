Pointers:
* SA is used my application to communicate with kubernetes.
* When SA object is created.
* Automatically it does following:
    * Token is created.
    * Creates a Secret to save token in it.
    * Secret object is linked to the SA object.
    * Token can be used for auth during kubernetes API call.
    * Token can be sent as Authorization header.
* We can assign roles to SA.
* Mount the service token secret on the 3rd party application pod for simpler access. 
* Sample, under spec:
```
serviceAccountName: <service-account-name>
```