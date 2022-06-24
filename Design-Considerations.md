## Design Considerations 

### The Twelve Factor App Methodology

The [Twelve Factor App](https://12factor.net) is a set of well-known practices for companies to design and build SaaS apps with considerations of portability, scalability and resilience

## Cloud Infrastructure

### Ingress Controller for Kubernetes

Ingress controller, such as Kong Ingress based on Nginx, provides external facing interface for services, a API gateway routing API endpoints.

### Service Mesh

Load balancer service directs traffic to pods and with service mesh, for example Kuma based on Envoy, all the service to service communication can be handled smoothly for all pods in a cluster or cross multiple clusters.

### Cluster, Pod, Container

A cluster contains multiple pods and a pods may have multiple containers. A container is a process or application unit.

## In-memory Caching & Clustering

### Redis
Redis is an open source IMDB (In-Memory Database) focuses on data storage.

### Memcached

### Hazelcast
Hazelcast IMDG (In-Memory Data Grid) is an OSS which store data in RAM, spread/partition and replicate it across the cluster for sharing, and perform computations in parallel with high speed. It supports auto discovery of cluster nodes (members) and can be deployed in two ways: Embedded or Client/Server. Embedded Hazelcast is for async or high performance computing as it has low-letency data access, however it Hazelcast member libraries are only available in Java and scale along with the application. Client/Server Hazelcast has better scalability as client and server scalability can be address independently, and clients can be written in many other languages. Its CP (Consistency & Partition resistance) Subsystem build a strongly consistent layer using Raft consensus algorithm and FencedLock for distributed data.

Example applications includes simulations, payment processing, e-commerce engines, event notifications, etc.

The file hazelcast.yaml in application may look like something below:
```
hazelcast:
  cluster-name: yourHazelcastClusterName
  network:
    join:
      multicast:
        enabled: false
      kubernetes:
        enabled: true
        # comment out the following if DNS lookup mode is using for auto discovery
        # service-dns: yourHeadlessServiceDNSName
  # partition for data loss prevention
  partition-group:
    enabled: true
    group-type: NODE_AWARE/ZONE_AWARE/HOST_AWARE/CUSTOM
    # define members below if HOST_AWARE or CUSTOM is used
    # member-group:
    #   - - 10.10.0.*
    #     - 10.10.3.*
```
If your Kubernetes cluster uses RBAC (Rule Based Access Control) and you do not use DNS for member discovery, you can apply RBAC configuration in a file rbac.yaml. The feature of Graceful Shutdown with JVM parameters can also be used to prevent the data loss when scaling down.

## Session Persistance
High traffic websites requires multiple instances of the application running in parallel which can pose an out-of-sync issue if each instance keeps an isolated copy of its session data. Sharing session cache can be used to avoid this issue by JCache API with Hazelcast implementation