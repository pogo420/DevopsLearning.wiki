Pointers:
* Used for data persistence. 
* Types of volume:
   * Persistent volume.
   * Persistent volume claim.
   * Storage class
* Storage that doesn't depend on pod life cycle.
* Can't be namespaced.
* volumes can be remote or local.
* We can define persistence volumes using config file.
* Pod -> PVC -> PV -> Physical storage.
* PVC is kind of request for PV(You might to get successful response).
* PV is actually creating physical storage.
 
