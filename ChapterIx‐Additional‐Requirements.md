## Functional Requirements
1. Core Crawling Capabilities
- Fetch web pages over HTTP/HTTPS.
- Parse HTML to extract:
- Links (anchors, scripts, images, etc.)
- Metadata (title, description, canonical URL)
- Text content (optional)
- Follow links according to rules (same domain, allowed domains, depth limits).
- Store fetched data (raw HTML, parsed content, or both).

2. URL Management
- URL frontier (queue) to track what to crawl next.
- Deduplication to avoid revisiting the same URL.
- Canonicalization (normalize URLs to avoid duplicates).
- Prioritization (e.g., BFS, DFS, PageRank‑based, freshness‑based).

3. Politeness & Compliance
- Respect robots.txt rules.
- Respect crawl‑delay directives.
- Rate limiting per domain.
- User‑agent identification.

4. Distributed Crawling
- Sharding of URL frontier across nodes.
- Coordination to avoid duplicate work.
- Fault‑tolerant workers that can resume after failure.

5. Content Processing (Optional but common)
- Text extraction (boilerplate removal).
- Language detection.
- Content hashing to detect duplicates.
- Metadata extraction (OpenGraph, schema.org).

6. Storage & Indexing
Store raw pages for later processing.

Store parsed content for search indexing.

Store link graph (edges between pages).

7. Monitoring & Control
Dashboard showing crawl progress.

Pause/resume crawling.

Blacklisting/whitelisting domains.

---

## Non‑Functional Requirements
1. Scalability
Must handle millions to billions of URLs.

Horizontal scaling of:

Fetchers

Parsers

URL frontier

Storage

2. Performance
High throughput (thousands of pages per second in large systems).

Low latency for fetching and parsing.

Efficient I/O and network usage.

3. Reliability & Fault Tolerance
Workers should recover from:

Crashes

Network failures

Timeouts

Checkpointing of frontier state.

Retry logic with exponential backoff.

4. Consistency
URL deduplication must be eventually consistent across distributed nodes.

Frontier ordering should be predictable even under scale.

5. Politeness & Ethics
Avoid overloading websites.

Avoid crawling private or sensitive content.

Comply with robots.txt and legal constraints.

6. Security
Protect against:

Malicious pages (XSS, huge payloads, infinite redirects)

Malware downloads

HTML bombs (zip bombs, entity expansion attacks)

Sandboxed parsing environment.

7. Observability
Metrics:

Fetch rate

Error rate

Queue size

Domain‑level rate limits

Logs for debugging.

Tracing for distributed tasks.

8. Maintainability
Modular architecture (fetcher, parser, frontier, storage).

Clear configuration for:

Crawl scope

Rate limits

Storage backends

9. Cost Efficiency
Efficient storage formats (compressed HTML).

Avoid redundant crawling.

Use caching/CDNs where appropriate.