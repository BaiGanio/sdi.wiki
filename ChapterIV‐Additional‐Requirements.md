# Functional Requirements

1. Multi‑tier rate limiting
Per‑user

Per‑IP

Per‑API key

Per‑endpoint

Per‑organization / tenant

Global system‑wide throttling (circuit breaker style)

2. Dynamic rule updates
Can rules be changed at runtime

Hot reload vs. restart

Propagation delay across distributed nodes

3. Quota management
Daily / monthly quotas

Soft vs. hard limits

Grace periods

4. Different actions on limit exceed
Not just “drop”:

Delay (queue)

Slow down (token refill throttling)

Return cached response

Return degraded response

Redirect to backup service

5. Whitelisting / Blacklisting
VIP users bypass limits

Suspicious IPs get stricter limits

6. API versioning
Different limits for:

v1 vs v2

Internal vs external clients

7. Observability hooks
Emit events when limits are hit

Integrate with alerting systems

---

# Non‑Functional Requirements

1. Consistency model
Strong consistency (Redis single instance)

Eventual consistency (multi‑region replication)

Trade‑offs between correctness and latency

2. Fault tolerance
What happens if Redis is down

Fallback mode (fail‑open vs fail‑closed)

Circuit breaker integration

3. Scalability
Horizontal scaling of rate limiter nodes

Sharding strategies (hash by user/IP)

Multi‑region active‑active

4. Latency budget
Rate limiter must be:

sub‑millisecond in memory

1–3ms with Redis

<10ms across regions

5. High availability
Redis cluster

Sentinel

Multi‑AZ deployment

6. Cost efficiency
Memory footprint of logs (Sliding Window Log is expensive)

Redis cluster sizing

Edge caching to reduce central load

---

# Deep Design Areas

1. Hotspot keys & load distribution
Some keys get hammered:

A single IP making thousands of requests

A popular endpoint (e.g., /login)

Solutions:

Key sharding

Randomized key suffixes

Local counters + periodic sync

2. Multi‑region rate limiting
This is a big one.

Challenges:

Redis replication lag

Clock skew

Cross‑region latency

Solutions:

Local rate limiting + global approximate limit

CRDT counters

Token bucket with region‑specific refill rates

3. Edge rate limiting
Modern systems push rate limiting to:

CDN (Cloudflare, Akamai)

API gateways (Kong, NGINX, Envoy)

Benefits:

Lower latency

Protects origin servers

Reduces bandwidth cost

4. Rate limiting in microservices
Where does the limiter live?

Options:

API Gateway

Sidecar (Envoy, Istio)

Service mesh

Per‑service middleware

Trade‑offs:

Centralized vs decentralized

Consistency vs performance

5. Data structures & memory optimization
For example:

Redis Sorted Sets (ZSET) for sliding logs

HyperLogLog for approximate counting

Lua scripts for atomic operations

Bitmaps for fixed windows

6. Handling clock drift
Especially for algorithms using timestamps.

Solutions:

NTP sync

Monotonic clocks

Reject requests when clock goes backwards

7. Abuse detection & anomaly detection
Rate limiting is often tied to:

Bot detection

Fraud prevention

Behavioral analytics

You can mention:

ML‑based anomaly detection

Adaptive rate limiting (limits change dynamically)

---

# Chef's kiss

1. Fail‑open vs fail‑closed
If Redis dies:

Fail‑open → allow all traffic (risk abuse)

Fail‑closed → block all traffic (risk outage)

Which one you choose depends on business requirements.

2. Idempotency
If you queue dropped requests, you must ensure:

No duplicates

No double‑processing

3. Rate limiting vs throttling vs quotas
Show that you understand the differences.

4. API Gateway integration
Most real systems use:

Kong

Envoy

NGINX

AWS API Gateway

You can mention:

Plugin architecture

Distributed counters

Local caching