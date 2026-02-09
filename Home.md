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
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/zero-to-million.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/refs/heads/master/images/zero-to-million.png" />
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
  <summary><strong>📘 CHAPTER VI: Key-Value Store  - (LATEST)</strong></summary>

---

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

#### Single Server key-value store
- store pairs in hash table in memory
- store frequent used data in memory and the rest on the disc
- compress data

But as known - single server is single point of failure and have physical limitations for RAM and CPU.

#### Distributed key-value store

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

#### System components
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

<!-- CONTINUE FROM HERE -->

<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

</details>

<details>
  <summary><strong>📘 CHAPTER VII: Unique ID Generator In Distributed Systems - (LATEST)</strong></summary>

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

---

</details>

<details>
  <summary><strong>📘 CHAPTER VIII: URL Shortener - (LATEST)</strong></summary>

---

<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

<details>
  <summary><strong>📘 CHAPTER IX: TBA - (LATEST)</strong></summary>

---

<strong>[⬆️ Back to Top](#top)</strong>

---

</details>