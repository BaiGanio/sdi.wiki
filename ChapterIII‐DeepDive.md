- [[« Home|Home]]

Additional **deep-dive** areas from Chapter III → Step 3: Design deep dive

### 📊 1. Data partitioning & sharding
**How to split data across machines, avoid hotspots, choose shard keys, and rebalance.**

### 🗄️ 2. Storage engine choices
- SQL vs NoSQL 
- columnar vs document
- LSM‑trees vs B‑trees
- write amplification
- compaction.

### 🧠 3. Caching strategy
**Cache invalidation, TTLs, read‑through vs write‑through, multi‑layer caching (CDN → Redis → app).**

### 🔄 4. Consistency models
- Strong vs eventual consistency
- quorum reads/writes
- leader/follower replication.

### 📨 5. Queueing & asynchronous processing
- Message brokers
- retry logic
- dead‑letter queues
- idempotency

### 🛡️ 6. Rate limiting & throttling
**Token bucket, leaky bucket, per‑user vs global limits, abuse prevention.**

### 🔐 7. Authentication & authorization
**Session management, OAuth flows, JWT vs opaque tokens, permission models.**

### 📈 8. Scaling strategies
- Horizontal vs vertical scaling
- stateless services
- autoscaling triggers

🧩 9. API design
REST vs gRPC, versioning, pagination, error handling.

### 💥 10. Failure handling
**Circuit breakers, retries with backoff, graceful degradation, chaos scenarios.**

### 🌍 11. Multi‑region architecture
**Active‑active vs active‑passive, replication lag, geo‑routing, data residency.**

### 🧭 12. Search & indexing
**Inverted indexes, ranking, autocomplete, prefix search, index freshness.**

### 🎥 13. Real‑time streaming
**WebSockets, long polling, event streams, fan‑out strategies.**

### 🔍 14. Observability
**Metrics, logs, tracing, dashboards, SLOs, alerting.**

### 🧮 15. Cost optimization
- Storage tiers
- cold vs hot data
- compute efficiency
- CDN offloading

---