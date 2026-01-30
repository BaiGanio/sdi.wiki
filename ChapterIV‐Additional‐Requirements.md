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