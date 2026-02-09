[[Home|Home]]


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

**Handling failures**
In a large systems failures are something common and handling this is critically important
##### Failure detection
In a distributed system often to mark any server as down (non-operational), we need confirmation from at least two other servers. This solution is called all-to-all multicasting, but this strategy turns out to be very inefficient when many servers are in use.
##### Gossip Protocol (distributed systems)
  - Communication method where nodes spread information the same way the rumors are spread among peoples:
    - Node learns something new 
    - Randomly picks another node and tells it
    - That node tells another
    - And so on...
  - Eventually, everyone knows:
    - If one node (person) doesn't hear the rumor, someone else will tell them later. 
  - It's decentralized, fault-tolerant and scale as easily as spicy news.
##### Handling temporary failures
##### Handling permanent failures
##### handling data center outage

**Write Path**
**Read Path**

## Summary