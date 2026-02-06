[[Home|Home]]

A key-value store can be referenced as key-value database or most known - non-relational database. As the name shows, each unique identifier is stored as a key with an associated value, so it could be called key-value pair. The key could be a string or other hashed value, preferable short as possible and the value, which could be a string, list, object etc. 

Usually, the operations which key-value store supports are simple:
 - put(key, value) → insert value associated with key
 - get(key) → get value based on that key

### Understand the problem

As we know that there is no perfect design, few tradeoffs should be balanced - read/write vs. memory and consistency vs. availability.

Usual requirements might be:
 - store big size of data, even the key-value size is less than 10KB
 - availability - responds quickly even on failures
 - scalability - scale to support large data sets
 - automation - add/remove servers based on traffic
 - tunable consistency and low latency

**Single Server key-value store** 
- store pairs in hash table in memory
- store frequent used data in memory and the rest on the disc
- compress data

But as known - single server is single point of failure and have physical limitations for RAM and CPU.

**Distributed key-value store** 

Also, called distributed hash table. When building such system, the CAP theorem should be taken in consideration:
- Consistency - all client see the same data at the same time
  - the system becomes unavailable if write operations are blocked to avoid inconsistency
- Availability - gets response even if some nodes are down
  - the system accept writes, even if the reads might have stale data
- Partition Tolerance - the system stays operational even network failures occurs

Since network failures are unavoidable, there is no system which can support Consistency and Availability at 100%. Most common designs are Consistency and Partition Tolerance or Availability and Partition Tolerance.

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/kv-availability-and-consistency.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/kv-availability-and-consistency.png" />
  </a>
</p>

**System components**

Data partitioning
  - usage of consistent hashing comes in handy - servers are placed on the hash ring, then key is hashed and stored on the first server clockwise
  - this way servers can be added and removed automatically 
  - servers with bigger capacity can have more virtual nodes on the ring, means can handle more load

Data replication
  - for high availability, data should be stored on several servers
  - once key is mapped on the ring, first N servers are chosen for data replication
  - if a lot of virtual nodes are in use, choose only the nodes linked to distinct servers

Consistency

!!! Replication across multiple nodes require some kind of consensus which will guarantee the consistency of both read and write operations. 

1. WRITE at ALL (strongest and slowest)
  - all nodes should confirm
  - if one node fail → write FAIL
2. WRITE at QUORUM (2 from 3)
  - in case of 3 servers, at least 2 must confirm
3. WRITE at ONE (fastest with low consistency)
  - just one replica should confirm
4. READ at ONE (fastest but might return stale data)
  - read just from one replica
5. READ at QUORUM (2 from 3)
  - reads from at least two replicas
  - return newest data
6. READ at ALL (slowest with strong consistency)
  -  waits for result from all replicas

!!! The correct QUORUM guarantees that at least one replica has seen the last write. In our case, with 3 server:
  - replica factor RF(3)
  - write quorum W(2)
  - read quorum R(2)
  - W + R > RF

Those values will allow us to met one of the requirements - tunable consistency. But with concurrent writes, this means that we can have inconsistent values which can enter the system. And becouse the system cannot decide which value is correct, when the client reads the key, multiple versions of the value might be returned. The client should decide how to reconcile it.