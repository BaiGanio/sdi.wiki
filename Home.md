---
<a id="top"></a>

<h2 align="center">System Design Interview (Part I) - summaries</h2>

<details>
  <summary><strong>📘 CHAPTER I: From Zero To Millions Of Users</strong></summary>

---

The chapter outlines the architectural steps required to scale an application from a simple single‑server setup to a globally distributed system, which at the end will be capable of serving millions of users.

**1. Single Server** 

Everything starts with all-in-one server, where the application, the database, the cache etc. are kept in one place. While this works for a small amount of users and low traffic, it became an issue very quickly.

**2. Layers**

To be able to scale independently, the system should be split into tiers. Basically, they are called Web Tier and Database Tier. Each one of them have own needs for growth and this way it can be maintained more easily.

**3. Vertical Scaling** 

When the user base grows and the web server is reaching its limits (downtime, latency), one way to react on the system is so-called "scale up". This is simply adding more CPU and RAM, but it has its own physical limitations as well. Hence, single server still means single point of failure.

**4. Horizontal Scaling** 

To avoid downtime and increase the capacity of the system, we can use the "scale-out" approach. Simply, adding more servers. But this adds a small tier of complexity, as routing mechanism should be implemented.

**5. Load Balancing & DB Replication** 

The load balancer fits perfectly in the horizontal scaling scenario. It can be used to distribute traffic among many servers. To offload the database we can use database replication. Simply, we have one "master" database which takes all write operations, and a replica database which is called "slave". It takes all read operations. This gives significant performance and resolves the fail-over issue when a single database in use. Now, if master database is down - one of the "slave" databases is promoted to "master".

**6. Caching & CDN** 

To reduce database load even more, caching is used as mechanism to store frequently accessed data. To increase response time - CDNs could be used. They serve static content over geographically distributed nodes. Both are adding another small complexity layer as each should take care of expiration, consistency and third-party libraries

**7. Stateless Architecture**

In a system, where adding and removing servers is a daily routine, storing user session data like preferred language or theme is a bit tricky. One solution is to route the same user to the same server. But when the server is gone, then the issue arise. One better solution is to move the user state to a shared data store. Thus, way each server can handle any user request.

**8. Multi-Data-Center** 

To be able to serve users across different regions of the world, multiple datacenters should be introduced. We can use a service called GeoDNS. This will allow the load balancer to route to the nearest DC. The other thing to consider is what happens when one DC is down? All local/regional cache and shared data is gone also. Hence, data replication between DCs becomes essential to avoid data loss or divergence.

**9. Messaging Queues** 

One way to decouple services and allow asynchronous communications is the use of message queues. This way, we don't need to worry if the consumer service is available when the publisher service produces the message. And vice versa, the consumer doesn't care if the producer of the message is available or not. With this decoupling - each service (publisher/consumer) can scale independently.

**10. Logging, Metric & Automation** 

Large systems required centralized logging, metrics for CPU, memory, I/O, user activity. Also, CI pipelines for automated build/test/deploy. Investing in such tools is crucial for the overall health of a system.

**11. Database Sharding** 

When the data volume is increased to a point where even replicated databases aren't enough, sharding is one way to tackle the issue. We use horizontal scaling to "scale-out" by adding more database servers. Then we shard our database by a determined hash key, which will allows us to retrieve data from the correct shard when requested. Few challenges are: re-sharding when shard grows too large, celebrity problem - so-called hot shards and most significant - no join operations could be performed (this requires denormalization into another server and heavy caching).


<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/zero-to-million.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/zero-to-million.png" />
  </a>
</p>


<strong>[⬆️ Back to Top](#top)</strong>

---

</details>


<details>
  <summary><strong>📘 CHAPTER II: Back Of The Envelope Estimation</strong></summary>

---
Back-of-the-envelope often stand for a quick thougth experiment used in system design interviews to check if given design can met the requirements. It's main goal it's not to be 100% accurate estimation, but rather to give a performance overview of the specified design.

#### Power of two - This helps to quickly estimate the data volume and the storage needs.

Most data units are using a power of two. For example, an ASCII character is a sequence of 8 bits, which is one byte (1 Byte), which is 2^3. Small text files might be of size 1 KB which is 2^10 bytes. 1MB photo is 2^20. Massive data centers like Google and Amazon have petabytes, which is 1 PB = 2^50 bytes.

#### Latency in computer operations - these numbers help to identify system bottlenecks.

RAM as it is about 200 000 times faster than the modern SSDs. For example, reading 1MB from the RAM might take about 250 microseconds, while reading 1MB from disk might take 30 milliseconds. Also, sending a packet from the USA to Europe might take 150 milliseconds, while roundtrip in the same datacenter takes only 50 microseconds.

#### Availability number

This is the ability of the system to stay operational over time. This is measured in percentage and most providers like Google, Amazon provide uptime near 99.9%. This means downtime about 3–4 days for the whole year. Other of their services provide better availability, like 99.999%, which is equal to 5–6 minutes downtime for the whole year.

#### Twitter QPS and storage - demonstrates how to estimate load and storage needs.

  - Let's assume that Twitter have 300 million users and half of them are daily active. Each active user posts 2 tweets daily on average, and 10% of those contains media. The data should be stored for 5 years. 
  - Basically, the estimation goes like this:
150 million * 2 tweets / 24 hours / 3600 second = around 3500 tweet queries per second (QPS). The peak usually is estimated by multiplying by 2, so in the peak moments we should have QPS * 2 =  around 7000 tweets per second. On the other side, if we assume that one media file is 1MB large, then media storage =  150 million * 2 tweets * 10% media * 1MB =  around 30 TB per day. For about of 5 years it is like 30 TB * 365 days * 5 years = around 55 PB of storage. 
* Final notes

Back-of-the-envelope estimation is a process which aims problem-solving than results. It is an experiment which tests which design will meet the requirements.

<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

<details>
  <summary><strong>📘 CHAPTER III: Framework For System Design Interviews</strong></summary>

---

System design interviews have the purpose to simulate real-case collaboration. The goal is to be shown the way of thinking on the problem, clarifying some of the requirements, defending decisions, responding on feedback and asking questions all the time.

* #### Step 1: Understand the problem and establish a scope

Here the main goal is to start asking questions and gather information. Each assumption should be written down. Here is the point that everything that shapes the system should be clarified - features, user scale (0-1Million), traffic etc.

* #### Step 2 : Propose high level design

Initial blueprint should be shared where key components should be sketched and some of the most common use cases should be discussed. Also, back-of-the-envelope estimation should be included, which will proof that the design will met the requirements.

* #### Step 3: Design deep dive

Once the scope and the design are aligned, it's time to explore some components in details. There is no single focus component. It depends on the seniority. Like for URL shortener a hash strategy might be a key topic, but like for chat - latency and presence might matter more.

* #### Step 4: Wrap up

Closing with concise recap and addressing potential future bottlenecks, failure scenarios, how the system evolves from zero to million.

* #### Final notes

Key for the hole is to ask questions, collaborate actively with the interviewer like teammate and avoid rushing into solutions. Stay calm, curious and keep pushing forward.

<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

<details>
  <summary><strong>📘 CHAPTER IV: Rate Limiter</strong></summary>

---

Often in a system with a lot of users, the volume of request sent back to that system is increasing also. So, here we face a small issue. How to limit the user requests over specific time period, so the overall load to be decreased. For example, we can restrict the user to create no more than 2 posts per second or only 10 accounts to be created from the same IP per day. There is a lot of benefits designing a rate limiter besides offloading the server. Also, it helps to reduce cost if third party APIs are used. And the most beneficial is that it prevents Denial of Service (DoS) attacks, by simply blocking or delaying the excess calls. 

* #### Step 1. Understand the problem and establish design scope

On this step is quite right to ask questions like what kind of limiter will be build – client-side or server-side. Should it limit on user Id, IP or other data. Should it be a separate service or should be implemented in existing application code. Should the system inform back the blocked user.

NOTE: Additional requirements could be pointed by the person leading the interview. Take them in consideration.

* #### Step 2. Propose high-level design

Take in consideration like what is the technology stack used, the programming language. And the most important is to be defined the algorithm which suits the requirements.
Algorithms:
- Token Bucket (used by Amazon and Stripe) – we start with full bucket of pre-defined size of tokens(requests). Tokens refill on fixed time rate. Each request consumes 1 token. If the bucket is empty – the request is dropped. Supports bursts. Note: if we limit on IP – we should have bucket for each IP. If we limit on API endpoints – we should have bucket for each endpoint.
- Leaking Bucket – this algorithm is implemented as (FIFO) first-in-first-out queue with fixed capacity. When request is sent – the queue is checked. If is full – the request is dropped, else it’s added to the queue. On regular intervals the requests are taken from the queue. Smooth and predictable output rate.
- Fixed Window Counter – this algorithm counts requests, in a fixed time window (1 sec). If the counter gets equal to the allowed threshold – the following requests are dropped. One problem here is that with this approach, at the edges of each window there could be valuated more request than the allowed quota. Simple, but suffers from boundary bursts.
- Sliding Window Counter – this algorithm improves the Fixed Window approach by splitting the time window into smaller sub‑windows (for example, 1‑second window split into 100ms slices). Each sub‑window keeps its own counter. When a request arrives, the algorithm calculates the weighted sum of the current and previous sub‑window counters. If the total exceeds the threshold – the request is dropped. This reduces boundary bursts but still approximates the real rate.
- Sliding Window Log – stores the timestamp of every request in a log (usually a sorted list or Redis sorted set). When a new request arrives, the log removes all timestamps older than the time window (e.g., older than 1 second). If the remaining number of timestamps is below the limit – the request is allowed and its timestamp is added. If not – the request is dropped. Very accurate, but memory‑heavy for high‑traffic systems.

**High-Level architecture**

Rate limiter needs - a counter to track how many requests are sent from the same user, IP, endpoint etc., and if the counter is larger than the limit - requests are dropped. If we choose to store the counter on the database, this might sent us to an issue - due slowness of read/write operations on the disc. Better and safer approach is to have cache servie like Redis. It offers a way to increase and sets timeout to the counter. Once timeout expires, the counter is deleted. 
Thus way the middleare fetches the counter for the corresponding bucket and checks the counter - if limit is reached the request is rejected, else is sent to the servers.

* #### Step 3. Design Deep dive

There are still few more questions to deep dive in. Like how and where the limiting rules are created and stored. What to do with dropped requests. How this solution will behave in distributed environments. How the detailed design should look like, performance optimizations and monitoring etc.
- **Rate limiting rules** - are often storead and read from the disc. Workers on frequent base are pulling rules and storing them in 'rules cache'. When request arrives, the rate limiter is loading the rules from the cache and based on the counter and the timestamp, decides if request will be sent to the APIs or will be dropped.
- **Exceeding the rate limit** - Depending on the use case we might need to enqueue the dropped requests, so they can be processed later. Like if we have orders request, we might want to keep those instead of just loosing the orders.
- **Rate limiter headers** -  When the user is sending too many requests an 429 error is returned, consider a number of HTTP headers which should be included: the remaining requests per time window, how many requests can be made, number of seconds until request can be made etc.
- **Rate limiter in distributed environments** have few challanges:
  - Race condition where concurently read/write operations are present. Locks are used to tackle the problem, but they are significantly slowing the system.
  - Synchronization issue - when multiple rate limiter servers are used to support distributed environment, a bit of complexity occures. The need of centralized data store for the limiters is required.
  - Performance - in multi-data-center setup the latency is a killer for the rate limiter, especially for users located far from the DC. This might be solved with multiple geo sparced edge servers, where the traffic is routed to the nearest edge server.
- **Monitoring** - check if the algorithm fits - it is not too tight or too loose. Track dropped requests, latency etc.

* #### Step 4. Wrap-Up
In this chapter scenario we were discussing rate limiting algorithms like Token Bucket, Leaking Bucket and etc. Their pros and cons. The system architecture, rate limiter in a distributed environment, performance optimization and monitoring. A well‑designed rate limiter protects system stability, improves user experience, and reduces operational cost.

<p align="center">
 <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/rate-limiter.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/rate-limiter.png" />
  </a>
</p>

<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

<details>
  <summary><strong>📘 CHAPTER V: Consistent Hashing</strong></summary>

---

### The rehashing problem
The common way of balance the load of N cache servers is to be used the following calculation:
serverIndex = hash(key) % N, where N is the number of servers in use.

So, if we want to know where to store and fetch after in scenario with four servers, we should approach like this:
- **key** = "john-doe123" and **hash** = "12345" => hash("john-doe123") % 4 = 1 => goes to Server 1
- **key** = "the firefly" and **hash** = "54321" => hash("the firefly") % 4 = 3 => goes to Server 3

This approach is quite fine when the number of servers is known upfront and the data distribution is event. The problem arises when we add or remove server. The hash function computes the result for the key the same way, but the modular operation gives different result – the servers are reduced/increased by 1. Now:
- hash("john-doe123") % 3 = 4 => goes to Server 4
- hash("the firefly") % 3 = 1 => goes to Server 1

While this way, we see that most keys are distributed among the cache servers and once one goes down – the clients will connect to the wrong server.

### Consistent hashing
This is kind of special hashing, which when in use, only k/n keys will be remapped to a new server. Where k is the number of keys and n is the number of slots. Assume function like SHA-1 which output is in the range of 2^16-1. This is a huge hash space where the computations can fall in. This space is also called "hash ring". Besides, we don't need the modular operation anymore.
- Hash servers - using the hash function we map the servers to this range based on IP or name. On our case is by name.
  - Server 1 is called "fruits", so hash(fruits) = 24 => Server 1 is mapped to this position in the ring
- Hash keys - to determine on which server the key should be stored we go clockwise
  - key = "apple", so hash(apple) = 17 => falls in range 0 - 24 => goes to Server 1
- Add server - requires redistribution of fraction of keys
  - Server 4 is called "candies", so hash(candies) = 74 => Server 4 is mapped on the ring

<p align="center">
 <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/consistent-hashing.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/consistent-hashing.png" />
  </a>
</p>
<p align="center">Diagram 5.1</p>

### The issues
- As seen from above digram, the partitions between the servers is not even - either too small or too large. It is impossible to keep the same size of the partitions when add/remove server.
- Not uniform distribution of keys. Imagine scenario where most keys are fruits - thus way most of them will be stored on Server 1 compare to the other servers.

### Virtual nodes
Those refer to a real physical server, represented by multiple virtual nodes. Like in the Diagram 5.2 below - S1_0, S1_1 and S1_2 refers to S1. Both servers S1 and S2 have 3 virtual nodes each. To find the server the key is stored - going clockwise. The first virtual node it falls in the range of will refers to the actual server.
- Using several hundred virtual nodes will balance the destribution of keys, but a bit of space complexity will be added. Storing data for each node will be the tradeoff.

<p align="center">
 <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/hash-ring.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/hash-ring.png" />
  </a>
</p>
<p align="center">Diagram 5.2</p>

### Find affected keys
Refer to Diagram 5.1
- when adding server we are going anticlockwise until we found a server (S2). The keys which fall in the reange between S2 and the new one are remapped. From S2 to S4 the range is from segments 50 to 74
- when removing server we are going anticlockwise from the removed server (S3) until server is found (S4). The keys which fall in the reange between S4 and S3 are the one for remap. From S4 to S3 the range is from segments 75 to 99. Those are going to be redistributed on S1, which is the first found clockwise.

### Wrap up
In this chapter we had brief overview about consistent hashing and how it works and where it is needed. The benefits are: when scaling horizontally, the data is more evenly distributed, which minimizes the affected keys and mitigate the hotspot key problem.

<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

<details>
  <summary><strong>📘 CHAPTER VI: Key-Value Store</strong></summary>

---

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
<p align=center>(Figure 5.7)</p>

## Summary
There were a lot of topics touched in this chapter. Tha key points are - use consistent hashing to spread the load among the servers and partition the dataset. To have highly available reads - use multi data center setup for data replication. For consistency on writes - versioning and vector clocks for conflict resolution. Use quorum consensus to have tunable consistency and sloopy quorum with hinted handoff to handle temporary failures. For permanent failures - use the Markle tree to recover stale data. For data center outage - cross-data center replication. For global cataclism - use the space.

<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

</details>

<details>
  <summary><strong>📘 CHAPTER VII: Unique ID Generator In Distributed Systems</strong></summary>

---

In 'single server' scenario, where we have only one database, most common way of generating unique IDs is the auto increment feature. But here comes the catch – in distributed systems generating those IDs across multiple databases comes with delay tradeoff. Hence, we saw in the previous chapters that horizontal scaling of the database servers is required if the demand is high, so this approach doesn't fit.

#### Step 1. Understand the problem and establish design scope

The first questions to ask is for the characteristics of the IDs. Should it be unique? If sortable by what criteria?. Is it numeric value and can be incremented by 1 or other properties should be taken in consideration when incrementing. What is the length of the ID? 64-bit, 32-bit or else. How many IDs are expected to be generated in peak seconds etc. 

NOTE: The requirements are: unique 64-bit numeric which is incremented by timestamp and 10 000 IDs should be able to be generated per second.

#### Step 2. Propose High-level design

Several options are available for design topics:
- Multi-master replication – we can distribute the traffic by deciding which ID goes to which server. In each server, the ID is increased by the number of database servers. Note that this is hard to scale if multiple data centers are involved. And the IDs are increased over time only locally, so the global ID stream is not time ordered. In case with 3 servers the calculation goes like this: 
  - S1: 1…4…7…10
  - S2: 2…5…8…11
  - S3: 3…6…9…12
- UUID – those are 128-bit (09c93e62-50b4-468d-bf8a-c07e1040bfb2) with very low chance of collisions even generating 1 billion IDs over 1 second. Thus way, the server can handle the ID generation by itself, which benefits later scale. The drawbacks are that it's too long for our case, it's not numeric and do no go up with time.
- Ticket server – suitable for small to medium applications, as it uses the idea of auto increment. Can be implemented as centralized service with counter and storage or separate database row. Hence, single server mean single point of failure, while multiple servers means data synchronization challenges.
- Twitter snowflake – this is a 64-bit numeric ID which is globally unique, sortable by time and independent across machines and data centers. It is divided in sections like:
  - | 0 (1 bit) | timestamp (41 bits) | data center (5 bits) | worker (5 bits) | sequence (12 bits) |
  - The first bit is always 0 and it's unused
  - The next 41 bits represent timestamp in millisecond after specified time epoch
  - Next five are for which data center is generating the ID
  - Next five for the machine/node generating the ID
  - Last 12 are counter for the IDs generated in the same millisecond

#### Step 3. Design Deep-dive

- Timestamp: the 41-bit timestamp section is the most important. The binary representation is converted to UTC and vice versa. Maximum possible timestamps for 41 bits:
  - 2^41-1 is about 69 years in which the generator could work
  - choosing a custom epoch will delay the overflow time, after that new epoch is choose or new migration strategy is implemented

- Sequence number: this 12 bits sections have value of 0 until more than one ID is generated over a millisecond period. Possible combinations:
  - 2^12 = 4096 new IDs for a millisecond per machine

<p align="center">
 <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/twitter-snowflake.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/twitter-snowflake.png" />
  </a>
</p>

#### Step 4. Wrap up
In this chapter we've talk about the possible scenarious for generating unique IDs. The solution we agreed on is the Twitter snowflake as it supports all requirements and it's scalable in distributed environments. Althougth all looks fine, several other talking points can be discussed like high availability, sections length tunning, clock syncronization etc.

<strong>[⬆️ Back to Top](#top)</strong>

</details>

<details>
  <summary><strong>📘 CHAPTER VIII: URL Shortener</strong></summary>

---

### Step 1. Understand the problem
To design a such system few key point should be clarified
 - The traffic volume (could be around 100 million URLs/day)
 - Allowed characters (0-9, a-z, A-Z)
 - How short should be (100 B)
 - Should be able to be updated or deleted
 - How long should be stored (10 years)

#### Back of the envelope estimation
- Writes per second: 100 million / 24 hours / 3600 seconds = 1160
- Reads per second: 1160 * 10 = 11600 (ratio read:write ↔ 10:1)
- Total records for 10-year period: 100 million * 365 days * 10 years = 365 billion records
- Total storage for 10-year period: 365 billion * 100 bytes * 10 years = 365 TB

### Step 2. Propose high-level design
#### API Endpoints
The design requires two endpoints:
- URL shortening
  - -> receives the long URL 
  - -> store hashed pair (key: shortUrl, value: hash(longUrl)) 
  - -> returns shortUrl
- URL redirecting
  - -> server receives the short URL 
  - -> changes it to longUrl = hashTable.get(shortUrl)
  - -> returns longUrl with:
    - 301 redirect → the browser remembers the shortUrl, which saves load to the server, but loose analytics
    - 302 redirect → the browser DOES NOT remember the shortUrl, which increases the load to the server, but is tracking clicks

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/url-shortener-init.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/url-shortener-init.png" />
  </a><br>
  (Figure 8.1 - URL shortener initial design)
</p>

### Step 3. Design deep dive
#### Data model
- In the high-level design the proposition was a hash table, but in real word scenarios a better solution is relational database.
#### Hash function
- The value after the hash computation of the long URL into short one
#### Hash value length
  - from the requirements we have [0-9, a-z, A-Z], which is 10 + 26 + 26 = 62 characters
  - find the smallest n such n^62 >= 365 billion (total records from the back of the envelope estimation)
  - for n = 7 → 62^7 = 3.5 trillion, which is more than enough
  - !means the hashed value could go up to 7 characters
#### Hash + collision resolution
 - Take the longUrl, hash it and take the first N character of the code. 
 - Check if it's taken - if yes add extra characters or rehash until becomes unique.
 - Even if simple to implement, collision happens - this needs extra logic, plus the service might get slover while the database grows.
#### Base 62 conversion
Base‑62 goes like: `0, 1, 2, ..., 9, a, b, ..., z, A, B, ..., Z`
- With possible 62 characters per position, this gives the advantage to be generated huge amount of unique short codes with just a few characters

| Step | Operation | Reminder | Explanation | Math |
|------|-----------|--------|-------------|------|
| 1 | 11157 / 62² = 2| 3469 | 62² = 3844 fits into 11157 exactly 2 times | 11157 - (2 * 3884) = 3469 |
| 2 | 3469 / 62¹ = 55 | 59 | 62 fits into 3469 exactly 55 times | 3469 - (55 * 62) = 59 |
| 3 | 59 ÷ 62⁰  = 59| 0 | Last digit (62⁰ = 1) → 59 fits into 62 exactly 1 time | 59 - (1 * 59) = 0 |
| 4 | Convert digits | [2, 55, 59] → [2, T, X] | 55 → 'T', 59 → 'X' in base‑62 mapping |

#### The Flow 
For simplicity, the three servers S1, S2 and S3 represents different scenarios to generate and get the short URL
  - S1
    - takes the request, hashes the longUrl and check if the hashed value exist in the database
    - if Yes - rehash or use code to resolve the collision
    - ff No - store in DB and return to the user
  - S3
    - uses unique ID generator and hashes the ID
    - store the data [ID, shortUrl, longUrl] into the database 
    - no collisions, no load on the DB
  - S2
    - receives the shortUrl and checks the cache first
    - if in the cache - return the longUrl to the user
    - if not in cache - fetch the longUrl from DB, keep in cache and return it to the user
<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/url-shortener-final.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/url-shortener-final.png" />
  </a><br>
  (Figure 8.2 - URL shortener final design)
</p>

### 4. Wrap up
In this chapter we've challenged the API design, the data model, the hashing and the collisions, and URL shortening and redirecting. Future problems which might be addressed are limiting malicious users sending too many requests, horizontal scaling, DB replication and sharding as well, analytics if we want to count clicks, availability, consistency, reliability etc.

<strong>[⬆️ Back to Top](#top)</strong>

---
</details>

<details>
  <summary><strong>📘 CHAPTER IX: Web Crawler</strong></summary>

---


Also called spider or bot, this is a program which automatically visit web pages, download their content and follows links to discover more web pages. It's kind of a curious algorithm which starts from one URL and keeps exploring everything it can reach. With some limitations, of course. Real world examples of crawlers are Googlebot, which indexes the entire web, price-scraping bots which track product prices, monitoring bots which check if a website is online or broken etc.

### 1. Understand the problem
The web crawler algorithm is simple: from a download set of URLs, download the web pages and extract the URLs from with in, then add them to the download set and repeat. But in simplicity lies the complexity:
  - what is the main purpose of the crawler: indexing, mining or else
  - how many pages all collected per month and what content should be included: HTML, PDF, images...
  - how to handle pages with duplicate content, newly added or edited
  - for how long should we store the content
  - etc

Keep in mind that the following characteristics makes the crawler really a good one:

  | Requirement   | What It Means                                                     | Why It Matters                                                | How It’s Achieved                                                                 |
|---------------|-------------------------------------------------------------------|----------------------------------------------------------------|------------------------------------------------------------------------------------|
| Scalability   | Ability to crawl billions of pages efficiently using parallelism  | The web is massive; crawler must grow without slowing down     | Distributed workers, async I/O, sharded frontier, load balancing                   |
| Robustness    | Handle unresponsive servers, malicious links, bad HTML            | Real web is messy; crawler must not crash or get stuck         | Error handling, retries, timeouts, sanitization, sandboxing, URL validation        |
| Politeness    | Avoid overwhelming servers with too many requests                 | Prevents bans, respects site owners, follows web norms         | Per‑domain rate limiting, robots.txt compliance, crawl delays                      |
| Extensibility | Easy to support new content types or parsing logic                | Web evolves; crawler must adapt quickly                        | Modular architecture, plugin parsers, microservices, configuration‑driven rules    |


#### Back of the envelope estimation
One of the requirements is: download only the HTML for 1 billion pages/month. And another one were: to store them for 5 years. So the bill goes like this:
  - QPS: 1 000 000 000 / 30 days/ 24 hours / 3600 seconds = around 400 pages/second
  - Peak QPS: 800 pages/second
  - 1 billion pages * 500K (average page size) = 500TB storage/month
  - 500TB * 12 months * 5 years = 30PB storage/5years

### 2. Propose high-level design
- #### I. Start with seed URLs and add them to the frontier. Take a URL and resolve DNS.
- #### II. Download the page and parse the content. Check if content is new. If yes - store it.
- #### III. Extract and filter links. Check if there are any new URLs. If yes - store them and add them back to the frontier.
- #### IV. Repeat forever.

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/crawler-init.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/crawler-init.png" />
  </a><br>
  (Figure 9.1 - crawler initial design)
</p>

#### Seed URLs - could be on a specific topic like sport, healthcare or other domain. 
 - Those are manually chosen or automatically discovered.
#### URL Frontier - it's a FIFO (first-in-first-out) priority queue of URLs waiting to be downloaded
 - Safe for parallel crawlers. Ensures the crawler won't visit the same domain too fast.
#### DNS Resolver - before downloading a page, the crawler must resolve the domain name to IP: `planets.com` → `93.122.216.34`
 - Cache DNS results and use custom DNS resolver for speed
#### HTML Downloader - this component does the actual HTTP requests.
  - Fetch the HTML. Handle redirects. Respect robo.txt. Apply rate limiting. Retry on failure.
#### Content Parser - once the HTML is downloaded, this component extracts meaningful content. It may:
  - Parse HTML into a DOM tree. Extract text. Extract metadata (title, description, canonical URL). Normalize URLs.
#### Content Seen? - this is a duplicate detector.
Many pages have:
  - Duplicate content or same content under different URLs.
  - To solve those most common techniques are hashing the content, storing fingerprints in the DB and comparing similarity scores
  - If content has been seen, the crawler skips storing it again.
#### Content Storage - if the content is new, it gets stored. Stored data may include:
  - Raw HTML. Clean text. Metadata. Crawl timestamp.
#### Link Extractor - this component scans the HTML and extracts all hyperlinks. It must:
  - Convert relative URLs to absolute. Remove fragments (#section). Validate URL formats

This is how the crawler discovers new pages.

#### URL Filter - not every link should be crawled. Filtering rules may include:
  - Only crawl within the same domain
  - Skip images, PDFs, videos
  - Skip login/logout pages
  - Skip URLs with tracking parameters
  - Respect robots.txt disallow rules
  - This step keeps the crawler efficient and polite.
#### URL Seen? - this prevents the crawler from revisiting the same URL.
- Implemented as a HashSet<string> (small crawlers), Redis or a distributed store (large crawlers)
#### URL Storage - this is where newly discovered, valid, unseen URLs are stored.
Purpose:
  - Persist crawl state
  - Allow the crawler to resume after restart
  - Feed URLs back into the URL Frontier
  - This closes the loop and keeps the crawler running indefinitely.

### 3. Design deep dive
Still, the most important building components are the search algorithm (DFS or BFS), the URL Frontier, the HTML Downloader and the way of achieving robustness, extensibility and how to detect and avoid problematic content.
### DFS vs BFS
  - The depth-search first algorithm is not suitable choice as the deep of the web pages graph could be huge.
  - Commonly used is the breath-first search algorithm. It gives the chance to be used a queue, with the following challenges:  
    - Most links point to the same host. In parallel crawlers, this will flood the host with requests and is considered 'impolite'. 
    - The priority of URL. Not every page have the same quality and importance, so we might prioritize based page rank, traffic, specific keywords
### URL frontier
This component ensures politeness, prioritization and freshness. It contains two modules:
  - Front Queues selector: manage prioritization - differ URLs based on usefulness (traffic, update frequency).
  - Back Queues selector: manage politeness - delay the download tasks and map each worker to a specific host.
    - Decides from which queue to pull from when a worker needs a URL.
#### Queue router
  - This is the component which decides to which queue the URL should be mapped to.
  - It inspects the URL and maps it in a table to the correct queue.
#### Freshness
  - To achieve this recrawl based on web page update history or prioritize and recrawl more frequently
#### Storage
  - Store on disk. Optimize I/O costs by using memory buffers for queue operations. Flush the buffer to disc periodically.
### HTML Downloader
 - This is the component which makes the HTTP request and respect the politeness rules described in robots.txt, for example.
 - To speed things up and solving thread bottlenecks, the result from the DNS server are cached.
 - Geographically closer to the host crawl servers download the content much faster.
 - Avoid hanging on host response for a long time
<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/crawler-full.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/crawler-full.png" />
  </a><br>
  (Figure 9.1 - Small / Medium Crawler → Workers = Threads / Async Tasks)
</p>

> ! NOTE.    
> For bigger crawlers the workers will be multiple processes on the same machine, which communicate via Redis, Kafka or shared database.    
> For industrial crawlers like Googlebot - workers run on multiple servers, on multiple datacenters, on multiple Kubernetes clusters.   
> Each shared component like the URL Frontier or the Content storage becomes distributed systems like Kafka and Azure Blob.   

### 4. Wrap Up
In this chapter we saw that designing a web crawler is not like walk in the park. Scalability, politeness, extencibility and robustness are all taken in consideration. As food for the mind could be think of horizontal scaling, database replication and sharding, filtering, analitycs etc.

<strong>[⬆️ Back to Top](#top)</strong>

</details>

<details>
  <summary><strong>📘 CHAPTER X: Notification System</strong></summary>

---

Notification alerts have become an inseparable part of our daily lives. From breaking news to shopping offers, events and more. There are few more notification approaches rather than only mobile push notifications. There could also be SMS and Email as well.

### Step 1. Understand the problem
Sending million of notifications is not an easy task. The things which should be clarified first are:
- What type of notifications should the system support? - push, SMS or/and Email
- Is it a real-time notification or could afford some delays? - on high workload
- What are the supported devices? - laptop/desktop, android, iOS...
- What triggers the notification event? - user logs in or scheduled job
- Should be able for the users to opt-out? - don't send notifications to those users
- How many notifications are expected to be sent per day? - 10 million mobile push, 1 million SMS messages and 5 million emails

### Step 2. Propose high level design
As a whole, most of the notification systems designs required:
- Provider - constructs the notification as including the device token and the payload data in it
- Remote, 3rd party service which propagate the notifications to the related devices
- End client, which receives the notification
#### Contact info gathering
When a user installs the app for first time, or register for first time, we need to store user contact and device info into a database.
#### Notification sending/receiving flow
- Provider1, Provider2, Provider3 - could be a microservice or a cron job, or distributed system, and it triggers the notification event.
- Cache - keep notification templates, user and device info.
- DB - store data about user, devices etc
- Message queues - buffer for high volume, each notification type is assigned for a distinct queue, which will ensure that failure in one of the 3rd party services won't affect the others.
- Workers - list of servers which pulls the notification events from the queues and sends them to the corresponding 3rd parties.
<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/notification-system-init.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/notification-system-init.png" />
  </a>
  (Figure 10.1 - Notification System initial design)
</p>

### Step 3. Design deep-dive
#### Reliability
- Notifications could be delayed or re-ordered, but never lost.
  - store notification data in a database log 
  - implement retry mechanism on failures
#### Use dedupe logic to reduce duplication of notifications sent to the same user
  - Generate unique key for the notification : `dedupe_key = user_id + notification_type + event_id`
  - Check a store -  if key exist - drop the message. If not - insert the key in the store with TTL (time-to-live)
  - Send the notification
  - If sending fails - remove the dedupe key from the store, so the system can retry
#### Notification templates
A template is a pre‑designed message with placeholders you can fill in. Without it the system will be slow, inconsistent and error-prone.
#### Notification settings
Used to prevent spam and respect user privacy. Before sending any notification, the system check if the user is opted-in for the specified channel.
#### Rate limiting
To prevent sending too many notifications, we can rule for example no more than 3 push notifications per hour or 1 email per day or 5 SMS per week.
#### Retry mechanism
When using 3rd party services, network issues and downtime could be a major problem. When the 3rd party fails to send, the notification is added back to the queue.
#### Security
To ensure that only verified clients can send push notifications, the use of app key and secret is unavoidable
#### Monitoring
If the total number of queued notifications is too large, this might mean that the workers doesn't process the events fast enough - means we should add more workers.
#### Event tracking
Metrics such as click rate and engagement are required for understanding customer behavior. In most cases analytics service is need to be integrated alongside the notification system.

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/notification-system-final.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/notification-system-final.png" />
  </a>
  (Figure 10.1 - Notification System with additional components)
</p>

### Step 4. Wrap up
In this chapter we saw several notification formats like mobile push notifications, SMS messages and emails. Also, we saw several techniques to decouple the system components like message queues. Besides, we comfort important components like reliability, security, monitoring, rate limiting etc. And most importantly, now we know how to spam users each way ;/

<strong>[⬆️ Back to Top](#top)</strong>

</details>

<details>
  <summary><strong>📘 CHAPTER XI: News Feed - (LATEST)</strong></summary>

---

According to Facebook - news feed is constantly updating list of stories in the middle of the home page. It contains of status updates, videos, images, links, likes, groups etc.

### Step 1. Understand the problem
Many of the modern news feed systems support both - mobile and web apps. Few of the most important features are that the user can create a post and see latest posts from his/her friends list on the news feed page. Some requirements might include sorting by chronological order, while others might search for a score approach or else. It's important to be known the size of the friends list for each user and the traffic volume of daily active users. What type of media the feed will support - videos, images or just text. 
### Step 2. Propose high-level design
We'll need of two HTTP based API which will allow the user to publish a post and to retrieve a news feed.
#### Publishing API (S2)
- The user sends a POST request with some content
- Load Balancer distributes the traffic to the servers
- The servers redirect to internal services
  - Post service - stores post data in database and cache
  - Fanout service - pushes new post to friend's news feed and stores it in a cache for fast retrieval
  - Notification service - send notifications to inform that new content is available
#### Newsfeed retrieval API (S1 and S3)
- The user sends GET request to retrieve news feed
- Load Balancer redirects traffic to web servers
- The servers to internal services like NewsFeed Service
- NewsFeed Service fetches from the cache
- The cache stores only the IDs needed for rendering 

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/news-feed-init.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/news-feed-init.png" />
  </a><br>
  (Figure 11.1 News Feed - initial design)
</p>

### Step 3. Design deep dive
#### Web servers
- To prevent spam and abusive content we should have rate limiter and authentication. This way we ensure only signed in users can create posts.
#### Fanout service
We can deliver posts to all of the friends in two ways:
  - Fanout on write (Push model): the feed is pre-computing during write time, which makes the delivery to a new post in friends feed cache almost instantly. But the so called 'hot key' issue appears if user have several thousand to million of friends and half of them are inactive. This way in the first case the system becomes slow and in the second - we waste resources.
  - Fanout on read (Pull model): on-demand model, where the feed is generated when the user loads the homepage. This solves the hotkey ploblem and the waste of resources, but fetching the posts from scratch is also a slow operation.

Adoption of a hybrid approach should be taken. Why? No single approach works for all users. Some have 50 friends, some have 50 million followers. Can't treat them the same.
- Majority of the users have common size of number of friends (200-300 up to 1000)
  - Push model works perfect as we have low CPU cost, low latency, fast feed retrieval.
- Celebrities have million of followers, so pushing the post to a million of 'feed inboxes' might overload the Fanout service and create hot partitions.
  - Pull model works best - store the post normally, followers pull when they open the app.
- Consistent hashing solves the 'hotkey' problem, which occurs when a celebrity posts and million of followers might pull - everyone hits the same cache, same DB, same row, same shard.
  - Consistent hashing spreads the load across many nodes, so no single server melts. He-he ;/

In simple words - use push model for normal users to make feeds fast, use pull for celebrities to avoid blowing up the system, and use consistent hashing to prevent hot partitions when millions of people request the same content.

#### Cache architecture

| **Cache Layer**       | **What It Stores**                                           | **Why It Exists** |
|-----------------------|---------------------------------------------------------------|--------------------|
| **News Feed Cache**   | List of **post IDs** for each user’s feed                    | Makes feed retrieval instant; avoids recomputing ranking on every request |
| **Content Cache**     | Full **post objects** (text, media metadata, author, timestamps) | Prevents expensive DB reads; keeps popular posts (“hot content”) in memory |
| **Social Graph Cache**| **Follower / following edges**, friend lists, muted/blocked relationships | Fanout service needs fast access to “who should receive this post” |
| **Action Cache**      | User‑post interactions: **likes, replies, shares, hides**    | Ranking engine uses this to personalize the feed and boost relevant content |
| **Counter Cache**     | Lightweight counters: **like count, reply count, follower count, following count** | Avoids hammering the DB for frequently changing counters |

#### The flow:
- When post is created, the Fanout service fetches the friend IDs from the graph database. Then it takes user data kept in the cache and sends to the message queue new post ID and friends list. The workers then fetch data from the queue and stores the metadata in each follower feed inbox.
- When the user visits the homepage, the News Feed service will check the feed inbox and will keep the post IDs in news feed cache. Will fetch content from the post cache and user metadata from the user cache.
- Note that for simplicity only one POST DB is used. In reality, it won't work that way. 

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/news-feed-final.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/news-feed-final.png" />
  </a><br>
  (Figure 11.2 News Feed - final design)
</p>

### Step 4. Wrap up
In this chapter we've end up with two flows in our designs - one for feed publishing and one for feed retrieval. But the challenges just started, as we should think of future scaling of the database (replication, consistency, sharding) or how to keep the web tier stateless or how to support multiple datacenters.

<strong>[⬆️ Back to Top](#top)</strong>

</details>