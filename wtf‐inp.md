A key-value store can be referenced as key-value database or most known - non-relational database. As the name shows, each unique identifier is stored as a key with an associated value, so it could be called key-value pair. The key could be a string or other hashed value, preferable short as possible and the value, which could be a string, list, object etc. 

Usually, the operations which key-value store supports are simple:
 - put(key, value) → insert value associated with key
 - get(key) → get value based on that key

## Understand the problem

As we know that there is no perfect design, few tradeoffs should be balanced - read/write vs. memory and consistency vs. availability.

Usual requirements might be:
 - store big size of data, even the key-value size is less than 10KB
 - availability - responds quickly even on failures
 - scalability - scale to support large data sets
 - automation - add/remove servers based on traffic
 - tunable consistency and low latency

### Single Server key-value store
- store pairs in hash table in memory
- store frequent used data in memory and the rest on the disc
- compress data

But as known - single server is single point of failure and have physical limitations for RAM and CPU.

### Distributed key-value store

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

## Propose High-level design
### System components
- Data Partitioning
- Data Replication
- Consistency
- Inconsistency resolution
- Handling failures
- Stystem architecture diagram
- Write path
- Read path
#### Data partitioning
Usage of consistent hashing comes in handy - servers are placed on the hash ring, then key is hashed and stored on the first server clockwise.
  - This way servers can be added and removed automatically 
  - Servers with bigger capacity can have more virtual nodes on the ring, means can handle more load

#### Data replication
For high availability, data should be stored on several servers
  - Once key is mapped on the ring, first N servers are chosen for data replication
  - If a lot of virtual nodes are in use, choose only the nodes linked to distinct servers

#### Consistency
Replication across multiple nodes require some kind of consensus which will guarantee the consistency of both read and write operations. 

| Level | Name | Description | Notes |
|-------|------|-------------|-------|
| **1** | **WRITE at ALL** | • All nodes must confirm the write<br>• If one node fails → write fails | the strongest consistency and slowest response
| **2** | **WRITE at QUORUM** | • Majority must confirm (2 of 3) |  |
| **3** | **WRITE at ONE** | • Only one replica must confirm | the fastest response with low consistency |
| **4** | **READ at ONE** | • Read from a single replica | the fastest response, may return stale data |
| **5** | **READ at QUORUM** | • Read from majority (2 of 3) | returns the newest value |
| **6** | **READ at ALL** | • Waits for all replicas | strongest consistency, slowest response |

!!! The correct QUORUM guarantees that at least one replica has seen the last write. In our case, with 3 servers:
  - replica factor RF(3)
  - write quorum W(2)
  - read quorum R(2)
  - W + R > RF

Those values will allow us to met one of the requirements - tunable consistency. But with concurrent writes, this means that we can have inconsistent values which can enter the system. And because the system cannot decide which value is correct, when the client reads the key, multiple versions of the value might be returned. The client should decide how to reconcile it.


#### Inconsistency resolution: versioning
When multiple versions of the same data exist, the system needs a way to decide which version is correct, which one to keep or how to merge them. This process is called inconsistency resolution, and versioning is the most common strategy for that.
  - **Last-Write-Win (LWW)** keep the latest (timestamp):
    - Server1 {name: apple, version: 3}
    - Server2 {name: Apple, version: 2}
    - When such conflict occurs, LWW says: keep version 3 → apple
  - **Version Numbers or Counters** where each update increments a version number:
    - User John edit file version 5 and produces file version 6
    - User Doe edit file version 5 and produces file version 6 (different content)
    - The system should auto-merge if possible, create combined version or ask the user to merge manually
  - **Vector Clocks** (distributed systems):
  - **Semantic Versioning** (software)
    - `MAJOR.MINOR.PATCH` → e.g. 2.4.1
    - ! Not for conflict resolution, but still versioning system
#### Handling failures
In a large systems failures are something common and handling this is critically important
#### Failure detection
In a distributed system, often to mark any server as down (non-operational), we need confirmation from at least two other servers. This solution is called all-to-all multicasting, but this strategy turns out to be very inefficient when many servers are in use.
#### Gossip Protocol (distributed systems)
  - Communication method where nodes spread information the same way the rumors are spread among peoples:
    - Node learns something new 
    - Randomly picks another node and tells it
    - That node tells another
    - And so on...
  - Eventually, everyone knows:
    - If one node (person) doesn't hear the rumor, someone else will tell them later. 
  - It's decentralized, fault-tolerant and scale as easily as spicy news.
#### Handling temporary failures
#### Handling permanent failures
#### Handling data center outage
Natural disasters or power outages are something which we can't handle, so it is important to implement data replication across multiple data centers. This way, if one DC is completely offline, the users will still be able to access data from the other DC

## Design deep dive
### Write Path
### Read Path

## Summary