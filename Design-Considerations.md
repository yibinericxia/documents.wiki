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
Hazelcast IMDG (In-Memory Data Grid) is an OSS which store data in RAM, spread and replicate it across the cluster, and perform computations in parallel with high-speed. It can be deployed in two ways: Embedded or Client/Server. Embedded Hazelcast is for async or high performance computing as it has low-letency data access, however it Hazelcast member libraries are only available in Java. Client/Server Hazelcast has better scalability as client and server scalability can be address independently, and clients can be written in many other languages. Its CP (Consistency & Partition resistance) Subsystem build a strongly consistent layer using Raft consensus algorithm and FencedLock for distributed data.

Example applications includes simulations, payment processing, e-commerce engines, event notifications, etc.
