# What are Key-value Stores?

Key-value stores provide a simple abstraction to store and retrieve our data. Each key-value store is a set of <key, value> pairs. A key-value store has two basic operations: `PUT(k, v)` and `GET(k)`. `PUT(k, v)` writes a new version with value `v` for data item with key `k`, and `GET(k)` reads the value of the data item with key `k`. A key-value store can store multiple versions for each key, or store only one version for each key. In the single-version type, any time that we update the value, we overwrite the previous version, while in the multi-version type we keep a version chain for each key. Key-value stores are the basis of document-oriented databases. These databases can handle one-to-many relations more efficiently than relational databases. Specifically, we can encode all pieces of data related to a key as a JSON (or XML) document, and store it as the value for that key in our key-value store. This approach provides better than multi-table schemas that are normally used in relational databases. 

The schemaless data model of document-oriented databases gives us the freedom from strict schema at the write time, and lets the application interpret the structure of the encoded value at the read time. This also eliminates the need for awkward object-relational mapping layers that we usually need for relational databases. Specifically, we can easily encode/decode fields of an object to/from documents that we store in our database. Many new storage systems such as MongoDB, RethinkDB, CouchDB, and Espresso support document-oriented data model. 

# Data Distribution
Typically, for practical systems, to increase the performance, we must distribute our key-value store. Two main techniques to distribute the data are partitioning and replication. Partitioning (also known as sharding) allows us to store our data in more than one machine. Specifically, we can divide the keyspace into several parts, and store each part on a different machine. Usually, we partition the data in a way that each key is assigned to exactly one partition. Partitioning increases the scalability of our system, as we do not need to fit the whole key space on a single machine. It also enables us to scale our query throughput by adding more nodes. 

Replication, on the other hand, improves durability, availability, and performance. Specifically, by keeping multiple copies of data in several replicas, we can increase the durability of our data. It also improves the availability of the system, as if a replica fails, other replicas can serve the clients. Moreover, using replication, we can keep data geographically close to the clients, thereby reducing the network latency. Because of these benefits, geo-replicated data stores have become an important building block of today's Internet services.


# Data Consistency
When we copy the same data across several replicas, we need to make sure that all clients see a consistent view of the data. Different levels of consistency are defined for distributed data stores. Through the light of the CAP theorem, we know there is an inherent trade-off between availability and consistency. The trade-off also exists for performance and consistency. Specifically, the stronger is a consistency model, the higher is its performance overhead. Even for a certain consistency model, it matters how we achieve it, i.e., two different protocols that achieve equal levels of consistency do not necessarily have the same performance. Thus, anytime that we come up with a new consistency protocol, we need to evaluate its overhead. The goal of DKVF is to help protocol designers to create a prototype key-value store running their protocols for evaluation purposes. 

[[https://github.com/roohitavaf/DKVF/blob/master/docs/figs/cap.png]]

**Figure** The CAP theorem: in an asynchronous network model, between strong consistency, availability, and partition-tolerance, we can only pick two. 

# Example Protocols 

To show the effectiveness of DKVF, we have implemented four protocols using DKVF that we briefly review here. 

## Eventual Consistency
The first protocol is the eventual consistency protocol. Eventual consistency requires that two connected replicas must finally converge to the same state in the absence of new writes. We can achieve eventual consistency as follows: Each replica sends new updates that occur in it to other replicas. The receiving replicas simply apply the new updates as they receive them. To converge to the same values, however, all replicas must follow the same rule in applying the updates. Specifically, they must order the versions of a key in the same way. Dynamo and Cassandra are two examples of data stores that provide eventual consistency.

You can access the code for this protocol in this repository: 
* [Server-side](https://github.com/roohitavaf/DKVF/tree/master/Eventual_server/src)
* [Client-side](https://github.com/roohitavaf/DKVF/tree/master/Eventual_client/src/edu/msu/cse)

## COPS
In addition to the eventual consistency, we also consider three causal consistency protocols. These protocols guarantee that when a version is visible to a client, all of its causal dependencies are also visible. COPS is one of the first protocols for causally consist distributed key-value stores. It guarantees causal consistency by explicitly tracking causal dependencies of a version. Specifically, we keep track of versions that a client reads. Then, once the client writes a value for some key, we consider all the versions that the client has read as the causal dependencies of the new version being written by the client. Each replica sends any new update done by itself to other replicas. When a replica receives a replicate message, it does not make it visible to its clients until it made sure that all of the dependencies of the version are visible in the replica. Since inside each replica, we have multiple partitions, we have to send _dependency check_ messages to other partitions to check the dependency. This explicit dependency tracking can affect the performance of the system. 
You can access the code for this protocol in this repository: 
* [Server-side](https://github.com/roohitavaf/DKVF/tree/master/COPS_server/src)
* [Client-side](https://github.com/roohitavaf/DKVF/tree/master/COPS_client/src)

**Original Paper**:  
_Lloyd, Wyatt, et al. "Don't settle for eventual: scalable causal consistency for wide-area storage with COPS." Proceedings of the Twenty-Third ACM Symposium on Operating Systems Principles. ACM, 2011_

## GentleRain
GentleRain is another protocol that we implement using \name. To avoid explicit dependency checking mechanism of COPS, GentleRain uses an _implicit_ dependency tracking via synchronized physical clocks. It assigns each version a timestamp which is the value of the physical clock at the time of the write. GentleRain assigns timestamp in such a way that if version `v_1` depends on version `v_2`, the timestamp assigned to `v_1` is greater than `v_2`. To satisfy this requirement, GentleRain may need to delay some PUT operations, if the physical clocks of the partitions are not perfectly synchronized. Next, each replica calculates a Global Stable Time (GST) which is a value such that any version with timestamp smaller than it is visible inside the replica. Partitions inside a replica need to communicate with each other to calculate GST. Now, when a client asks for a key, we give the client the most recent version of the key that has a timestamp smaller than the GST. This guarantees that versions are visible only after their causal dependencies.
You can access the code for this protocol in this repository: 
* [Server-side](https://github.com/roohitavaf/DKVF/tree/master/GentleRain_server/src)
* [Client-side](https://github.com/roohitavaf/DKVF/tree/master/GentleRain_client/src)

**Original Paper**:  
_Du, Jiaqing, et al. "Gentlerain: Cheap and scalable causal consistency with physical clocks." Proceedings of the ACM Symposium on Cloud Computing. ACM, 2014_

## CausalSpartan
The delay in PUT operations that GentleRain requires can affect the write throughput of the key-value store. This is especially important for modern workloads that require very high write throughput. This issue is made worse in presence of query amplification where a single end user request translates to many internal operations. In this situation, any delay in any of internal queries increases the final response time perceived by the client, and affects the end user experience. CausalSpartan solves this issue by replacing physical clock with Hybrid Logical Clock (HLC). HLC as the name suggests, has a hybrid nature that includes the benefits of both logical clock and physical clock. At one hand, it provides logical clock property (i.e., if `f` depends on `e`, then HLC timestamp of `f` is larger than `e`). On the other, unlike logical clock that has no relation to the physical clock, HLC values are very close to the physical clock. Also, like physical clock, HLC advances spontaneously. Using HLCs, we do not need to force any delay for PUT operations, thereby decreasing the response time and improving the throughput. CausalSpartan also improves update visibility latency that allows us to make remote update visible sooner than GentleRain in case of having a slow replica in the system. To lower update visibility latency, however, CausalSpartan increases the size of metadata (proportional to the number of replicas).
You can access the code for this protocol in this repository: 
* [Server-side](https://github.com/roohitavaf/DKVF/tree/master/CausalSpartan_server/src)
* [Client-side](https://github.com/roohitavaf/DKVF/tree/master/CausalSpartan_client/src/edu/msu/cse)

**Original Paper**:  
_Roohitavaf, Mohammad, Murat Demirbas, and Sandeep Kulkarni. "CausalSpartan: Causal Consistency for Distributed Data Stores using Hybrid Logical Clocks." Reliable Distributed Systems (SRDS), 2017 IEEE 36th Symposium on. IEEE, 2017_