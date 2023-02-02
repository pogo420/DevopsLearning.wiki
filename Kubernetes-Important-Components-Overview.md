**Introduction**
* Container Orchestration.
* Ease in Micro services.
* Advantages:
   * No downtime.
   * Scalability.
   * Disaster recovery.
***
**K8 components:**
   * Pod: 
      * Smallest unit of k8 is a Pod. 
      * Abstraction over container. We can use any container technology.
      * pod : application 1:1 mostly. 
      * Pod communicates with other pod with their internal IP address.
      * Each pod gets an ip address.
      * IP changes with re-creation of Pods.
   * Service:
      * K8 component with adds a permanent ip address to a pod (and its replicas).
      * With recreation of `Pod`: `Service` and ip address remains fixed.
      * `Pods` send request to `service`, and its routed to appropriate pods via `kube proxy`. 
      * External service for outside communication. 
      * Internal service for inside communication.
   * Ingress:
     * K8 component for external traffic, takes care of protocols , security.
   * ConfigMap:
     * For external configuration of data used in pods.
     * pods can can reference those values, we don't have to rebuild pods if config changes.
   * Secret:
     * To save encrypted data like values, files etc.
     * reference in applications.
   * Volumes:
     * For persisted data.
     * Mounting storage like docker volume.
     * HDD can be local machine or remote. 
     * K8 cluster does not manage any data persistence.
   * Deployment:
     * K8 component abstraction over creating `pods`.
     * define replicas for a `pod` in a deployment.
     * If a `pod` dies `service` will forward it to next alive containers.
     * We can't replicate databases using deployment as databases have state.
   * StatefulSet:
     * For `stateful` application deployment like databases.
     * It will replicate + scale stateful applications.
     * Synchronize read/write across pods.
     * practice: ***host db outside K8***
   * Job:
     * Abstraction over pods.
     * Perfect for one time batch jobs.
   * CronJob:
     * Abstraction over pods.
     * Perfect for scheduled batch jobs.