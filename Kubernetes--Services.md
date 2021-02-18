Pointers:
* Enables intra-pod communication. 
* All replicas of pod are connected to a service. Pod are recreated by service is independent of pod lifecycle.
* Service does routing for all cases: _single pod, multi pod single node or multi pod multi node._
* Service types:
    * NodePort: Does mapping of port on node(external world): port on pod. External node -> 30,000 to 32,767. App is accessed by `http:any_node_ip:port`
    * ClusterIp: For communication of internal group of pods. Micro services.
    * LoadBalancer: Similar to node port, additionally creates a external ip(Proxy) for all traffic. User doesn't have to use nodeip. Proxy routes all traffic to GKE.
 ```
apiVersion:
kind: NodePort
metadata:
  name: <name>

spec:
  ports:
    - targetPort:  # port of pod 
      port: # port of service in a cluster, inside node.
      nodePort: # port of node for external world
  selectors:
    <key>:<value>
 ```

 ```
apiVersion:
kind: ClusterIp
metadata:
  name: <name>

spec:
  ports:
    - targetPort:  # port of pod 
      port: # port of service in a cluster, inside node.
  selectors:
    <key>:<value>
 ```