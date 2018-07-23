# Kubernetes

It is a platform!

A platform that provide a abstract conception for application which running in cloud providers.

## K8s Components

### Master component

The master component is high level conception. It controls a cluster. It can be run on any machine in this cluster. 

'kube-apiserver' 
It is a front-end api. It is designed to scale k8s horizontally.(By adding more instances)

'etcd' 
A backup component to store all cluster data.(key-value form)

'kube-scheduler' 
Pod arranger. It assign node for newly created pod.

'kube-controller-manager'
It is for running controller.
It controls following controllers
[Node Controller]
[Replication Controller]
[Endpoints Controller]
[Service Account & Token Controller]

'cloud-controller-manager'
It is interact with cloud provider.(Similar to OS ?)
Following controllers have dependency with cloud provider
[Node Controller]
[Route Controller]
[Service Controller]
[Volume Controller]

### Node component
Node component run on every node. Maintain pods and provide runtime environment.

`kubelet`
An agent to make sure containers run well. Make sure they are running and healthy.

`kube-proxy`
It maintains the networking rules and let service abstract.

`Container runtime`
Like docker. Used to run the container.

Addons(Plugin)

`DNS`
It is a must included server(s), which serve DNS records for k8s services

`WebUI (Dashboard)`
A dashboard to manage and troubleshoot applications running in cluster

`Container Resource Monitoring`
For recording metrics about containers in a central database

`Cluster-level logging`
Saving container log to a central log store

K8s Objects
It is entity. Representing the state of your cluster.
It can be specificlly decribed as:
1. What containerized applications are running and on which nodes (core thing)
2. The resources available to those applications (rest of things)
3. The policies around how those applications behave, such as restart policies, upgrades, and fault-tolerance (actions of things)

Ref: `A Kubernetes object is a “record of intent”–once you create the object, the Kubernetes system will constantly work to ensure that object exists. By creating an object, you’re effectively telling the Kubernetes system what you want your cluster’s workload to look like; this is your cluster’s desired state.`


It can be created/modified/deleted by k8s api. It is needed for k8s.

One object has two nest object fields -- object spec & object status
The spec must need. Like a specification of your object. A description doc.

Reference:
[K8s Official Document](https://kubernetes.io/docs/concepts/)