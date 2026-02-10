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
#### Consistency 
  - all client see the same data at the same time
  - the system becomes unavailable if write operations are blocked to avoid inconsistency
#### Availability 
  - gets response even if some nodes are down
  - the system accept writes, even if the reads might have stale data
#### Partition Tolerance 
  - the system stays operational even network failures occurs

Since network failures are unavoidable, there is no system which can support Consistency and Availability at 100%. Most common designs are Consistency and Partition Tolerance or Availability and Partition Tolerance.

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/kv-availability-and-consistency.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/kv-availability-and-consistency.png" />
  </a><br>
  (Figure 5.1)
</p>

## Propose High-level design
### Data partitioning + Data replication
#### For large systems, it's impossible to store all the data in a single server. 
The approach is: split the data into small partitions and store those in multiple servers. To achiave high availability - use consistent hashing to replicate the data asynchronously among the servers. Use distinct servers on different datacenters.
  - Servers are placed on the hash ring. 
  - Once key is mapped on the ring, first N servers are chosen for data replication
  - This way servers can be added and removed automatically 
  - Servers with bigger capacity can have more virtual nodes on the ring, means it can handle more load, means data is distributed evenly.
  - If a lot of virtual nodes are in use, choose only the nodes linked to distinct servers
### Consistency
Replication across multiple nodes require some kind of consensus which will guarantee the consistency of both read and write operations. 
  - The correct QUORUM guarantees that at least one replica has seen the last write. In our case, with 3 servers:
  - Those values will allow us to met one of the requirements - tunable consistency. 
  - But with concurrent writes, this means that we can have inconsistent values which can enter the system. 

<table>
  <tr>
    <th>Operation</th>
    <th>Description</th>
    <th>Notes</th>
    <th rowspan="7" style="vertical-align: top; ">
      Quorum Rules<br><br>
      • Replica factor: RF = 3<br>
      • Write quorum: W = 2<br>
      • Read quorum: R = 2<br>
      • Condition: W + R > RF<br>
    </th>
  </tr>

  <tr>
    <td><strong>WRITE at ALL</strong></td>
    <td>• All nodes must confirm the write<br>• If one fails → write fails</td>
    <td>strongest consistency, slowest response</td>
  </tr>

  <tr>
    <td><strong>WRITE at QUORUM</strong></td>
    <td>• Majority must confirm (2 of 3)</td>
    <td></td>
  </tr>

  <tr>
    <td><strong>WRITE at ONE</strong></td>
    <td>• Only one replica must confirm</td>
    <td>fastest write, lowest consistency</td>
  </tr>

  <tr>
    <td><strong>READ at ONE</strong></td>
    <td>• Read from a single replica</td>
    <td>the fastest read, may return stale data</td>
  </tr>

  <tr>
    <td><strong>READ at QUORUM</strong></td>
    <td>• Read from majority (2 of 3)</td>
    <td>returns the newest value</td>
  </tr>

  <tr>
    <td><strong>READ at ALL</strong></td>
    <td>• Waits for all replicas</td>
    <td>strongest consistency, slowest response</td>
  </tr>
</table>
<p align=center>(Table 5.2)</p>

### Inconsistency resolution: versioning
When multiple versions of the same data exist, the system needs a way to decide which version is correct, which one to keep or how to merge them. 
#### This process is called inconsistency resolution, and versioning is the most common strategy for that.
<table>
  <tr>
    <th>Method</th>
    <th>Explanation</th>
    <th>Example</th>
    <th>Notes</th>
  </tr>

  <tr>
    <td><strong>Last‑Write‑Win (LWW)</strong></td>
    <td>Keep the latest timestamp</td>
    <td>
      Server1 {name: apple, v3}<br>
      Server2 {name: Apple, v2}<br>
      ❗LWW will say → keep v3 → <strong>apple</strong>
    </td>
    <td>May overwrite valid updates</td>
  </tr>

  <tr>
    <td><strong>Version Numbers / Counters</strong></td>
    <td>Increment version on each update</td>
    <td>
      John edits document v5 → v6<br>
      Doe edits document v5 → v6 (different content)<br>
     ❗System must merge or ask user
    </td>
    <td>Detects conflicts, needs merge logic</td>
  </tr>

  <tr>
    <td><strong>Vector Clocks</strong></td>
    <td>Track causality per node</td>
    <td>
      Node A: {A:3, B:1}<br>
      Node B: {A:2, B:2}<br>
     ❗Concurrent updates → conflict
    </td>
    <td>Used in Dynamo‑style systems</td>
  </tr>

  <tr>
    <td><strong>Semantic Versioning</strong></td>
    <td>MAJOR.MINOR.PATCH</td>
    <td>
      Example: <strong>2.4.1</strong><br>
      Used for software releases
    </td>
    <td>❗Not for conflict resolution</td>
  </tr>
</table>

<p align=center>(Table 5.3)</p>

### Handling failures
In a large systems failures are something common and handling this is critically important
#### I. Failure detection
- #### all-to-all multicasting
  - To mark any server as down (non-operational), we need confirmation from at least two other servers. 
  - This strategy turns out to be very inefficient when many servers are in use.
- #### Gossip Protocol (distributed systems)
  - Communication method where nodes spread information the same way the rumors are spread among peoples:
    - Node learns something new 
    - Randomly picks another node and tells it
    - That node tells another
    - And so on...
  - Eventually, everyone knows:
    - If one node (person) doesn't hear the rumor, someone else will tell them later. 
  - It's decentralized, fault-tolerant and scale as easily as spicy news.

| Time                               | S1 View                                           | S2 View                                           | S3 View                                           |
|------------------------------------|-----------------------------------------------|-----------------------------------------------|-----------------------------------------------|
| T12:00:00                          | { S1:0, **S2:0**, S3:0 }                      | { S1:0, **S2:0**, S3:0 }                      | { S1:0, **S2:0**, S3:0 }                      |
| T12:00:01 (normal heartbeats)      | { S1:1, **S2:0**, S3:0 }                      | { S1:0, **S2:1**, S3:0 }                      | { S1:0, **S2:0**, S3:1 }                      |
| T12:00:02 (**S2 stops updating**)  | { S1:2, **S2:1**, S3:1 }                      | { S1:0, **S2:1**, S3:0 }                      | { S1:1, **S2:1**, S3:1 }                      |
| T12:00:03 (gossip spreads stale S2)| { S1:3, **S2:1**, S3:2 }                      | { S1:0, **S2:1**, S3:0 }                      | { S1:2, **S2:1**, S3:3 }                      |
| T12:00:04 (**S2 suspected**)       | { S1:4, **S2:1**, S3:3, status:"suspected" }  | { S1:0, **S2:1**, S3:0, status:"suspected" }  | { S1:3, **S2:1**, S3:4 }                      |
| T12:00:05 (**S2 marked dead**)     | { S1:5, **S2:1**, S3:4, status:"dead" }       | { S1:0, **S2:1**, S3:0, status:"dead" }       | { S1:4, **S2:1**, S3:5 }                      |


<p align=center>(Table 5.4 - Vector Clocks)</p>

#### II. Handling temporary failures
##### Even during network partitions or node failures, the system should stay operational
Assume our case with 3 servers. The write quorum says that 2 nodes should confirm, so the write operation to be successful. But two servers are down. The strict quorum will say that operation will fail, but with another approach called sloppy quorum, we can send the data to any healthy node available. Now, the data can go to any replica, not just to the correct ones. And when the correct nodes are available - data will be pushed back to them to achieve consistency.
  - It's like delivering a package to a house. If house owner is not available:
    - delivery failed
    - leave the package to the neighbor and the owner will hand it later
#### III. Handling permanent failures
Is enevidable for the replicas to drif apart over time. As we saw, we face node failures, network partitioning etc. The challenge here is to converge the replica to the same state once it's up. The solution is so called anti-entropy, which in simple terms means that replicas periodically compare their data and fix differences. The perfect tool for this is the **Markle tree** - pure hash tree.
  - Leaves are hashes of individual keys or key ranges
  - Internal nodes are hash of childres (left child + right child)
  - Root is hash of entire dataset
  - If two replicas have the same root hash - their data is identical
  - If not - walk down the tree to detect the exact subtree that differs in data.
  - Send the correct data to stale replica

| Replica | h1 (hash of "moon") | h2 (hash of value)        | Root Hash (hash(h1 + h2)) |
|---------|----------------------|----------------------------|-----------------------------|
| S1      | h1 = hash(moon)     | h2 = hash(earth)          | root = 200                  |
| S2      | h1 = hash(moon)     | h2 = hash(Earth)          | root = 201                  |
| **Comparison** | **same**             | **different**                | **200 ≠ 201 → mismatch**     |

<p align=center>(Table 5.5)</p>

#### IV. Handling data center outage
Natural disasters or power outages are something which we can't handle, so it is important to implement data replication across multiple data centers. This way, if one DC is completely offline, the users will still be able to access data from the other DC

## Design deep dive
### Main features
- #### Clients communicate with the store via simple API
- #### There is a node called 'Coordinator', which stays as proxy between the client and the store
- #### Consistent hashing distributes the servers on the hash ring
- #### Decentralized system allowing automatic scaling of servers
- #### Data replication on multiple nodes
- #### No single point of failure. Each node have the same responsibilities

<table>
  <tr>
    <th>Step</th>
    <th>Write Path</th>
    <th>Read Path</th>
  </tr>

  <tr>
    <td>1</td>
    <td>Request is stored in a commit log file on the disk</td>
    <td>Check if data is in memory. If not — step 2</td>
  </tr>

  <tr>
    <td>2</td>
    <td>Data is saved in memory cache</td>
    <td>Check the filter to find which table might contain the key</td>
  </tr>

  <tr>
    <td>3</td>
    <td>Once the cache is full, data is flushed to the disk</td>
    <td>The result of the dataset is returned to the user</td>
  </tr>
</table>
<p align=center>(Table 5.6)</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/doe-kv-store.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/doe-kv-store.png" />
  </a>
</p>

## Summary
There were a lot of topics touched for this chapter. Tha key points are - use consistent hashing to spread the load among the servers and partition the dataset. To have higly available reads - use multi data center setup for data replication. For consistency on writes - versioning and vector clocks for conflict resolution. Use quorum consensus to have tunable consistency and sloopy quorum with hinted handoff to handle temporary failures. For permanent failures - use the Markle tree tor recover stale data. For data center outage - cross-data center replication. For global cataclism - use the space.