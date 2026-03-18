# System Design: Web Crawler

## Problem Statement

Design a web crawler that:
- Systematically browses the web starting from seed URLs
- Downloads and stores web pages
- Extracts new URLs and crawls them recursively
- Scales to crawl billions of pages

---

## Requirements

### Functional Requirements
- Start from a list of seed URLs
- Download HTML content of each page
- Extract all URLs from each page
- Add new URLs to the crawl queue
- Avoid re-crawling the same URL
- Respect robots.txt

### Non-Functional Requirements
- Crawl 1 billion pages in 30 days
- Avoid duplicate content
- Politeness (don't hammer one site)
- Extensible (support different content types)
- Fault-tolerant (resume after failure)

---

## Scale Estimation

```
Target: 1 billion pages in 30 days

Crawl rate needed:
  1B / (30 × 86400) = ~386 pages/second

Average page size: 100 KB (HTML only)
Download bandwidth: 386 × 100 KB = ~38 MB/sec

Storage (HTML only):
  1B × 100 KB = 100 TB

Storage (with index, metadata):
  ~500 TB total
```

---

## High-Level Architecture

```
┌──────────────────┐     ┌─────────────────────────┐
│   Seed URLs      │────▶│    URL Frontier          │
│ (starting point) │     │  (priority queue of      │
└──────────────────┘     │   URLs to crawl)         │
                         └─────────────┬────────────┘
                                       │ dequeue URL
                         ┌─────────────▼────────────┐
                         │    URL Fetcher            │
                         │  (download HTML)          │
                         └──────┬───────┬────────────┘
                                │       │
              ┌─────────────────▼──┐  ┌─▼──────────────────────┐
              │  Content Store     │  │  Link Extractor         │
              │  (S3/GCS raw HTML) │  │  (parse HTML, get URLs) │
              └────────────────────┘  └──────────┬──────────────┘
                                                 │
                                    ┌────────────▼────────────┐
                                    │   URL Filter            │
                                    │ - Already seen? (Bloom) │
                                    │ - robots.txt allowed?   │
                                    │ - Valid URL format?     │
                                    └────────────┬────────────┘
                                                 │ new URLs
                                    ┌────────────▼────────────┐
                                    │   URL Frontier          │
                                    │   (add new URLs)        │
                                    └─────────────────────────┘
```

---

## URL Frontier (Priority Queue)

```
Not all URLs are equal. Prioritize:
  - News sites (updated frequently → crawl first)
  - High-authority domains (CNN, Wikipedia)
  - Recently discovered URLs

Priority scoring:
  score = PageRank(url) + recency_bonus + domain_importance

Implementation:
  - Redis Sorted Set (score = priority)
    ZADD frontier {score} {url}
    ZPOPMAX frontier → get highest priority URL

Politeness (per-domain delay):
  - Group URLs by domain
  - Maintain per-domain "last crawl time"
  - Don't crawl same domain more than 1 req/second
  
  Implementation:
    Per-domain queue in Redis
    Domain scheduler: only dequeue URL if 1+ second since last crawl
```

---

## Deduplication (Bloom Filter)

```
Problem: Web has many duplicate and near-duplicate pages.
Avoid re-crawling the same URL millions of times.

Bloom Filter:
  - Probabilistic data structure
  - Answers: "Have I seen this URL before?"
  - HIT: "Probably yes" (small false positive rate ~1%)
  - MISS: "Definitely no"
  - Memory efficient: 1 billion URLs → ~1.2 GB (vs ~20 GB for hash set)

URL normalization before checking:
  http://example.com/page?b=2&a=1 → sort params → http://example.com/page?a=1&b=2
  http://EXAMPLE.COM/page → lowercase → http://example.com/page

Content deduplication (SimHash):
  Even with unique URLs, two pages might have same content.
  SimHash fingerprints content → compare fingerprints.
  If fingerprints similar → skip (near-duplicate).
```

---

## robots.txt

```
Every domain publishes crawl rules at /robots.txt

Example (cnn.com/robots.txt):
  User-agent: *          ← applies to all crawlers
  Disallow: /admin/      ← don't crawl admin pages
  Disallow: /private/
  Crawl-delay: 1         ← wait 1 second between requests
  
  User-agent: Googlebot  ← specific to Google
  Allow: /               ← Google can crawl everything

Crawler must:
  1. Fetch robots.txt for each domain before crawling
  2. Cache robots.txt rules (TTL: 24 hours)
  3. Respect Disallow rules
  4. Respect Crawl-delay
  5. Failure to respect → IP banned by websites
```

---

## Distributed Crawling

```
Single machine at 386 pages/sec: too slow for 1B pages.
Need distributed architecture.

100 Fetcher nodes × 4 pages/sec each = 400 pages/sec ✅

URL assignment:
  Consistent hash of domain → same fetcher node handles same domain
  Ensures politeness (one fetcher per domain)

Coordination:
  URL Frontier: Redis Cluster (shared queue)
  Each fetcher: polls frontier, processes URLs, publishes results to Kafka

Failure recovery:
  If fetcher crashes: URLs in its in-flight queue re-queued
  Kafka stores all extracted URLs → replay if processing fails
```

---

## Storage

```
Raw HTML → Amazon S3
  s3://crawl-data/2024/01/15/example.com/page.html

Metadata → PostgreSQL or Cassandra
  url, domain, crawled_at, http_status, content_hash, size_bytes, links_found

URL frontier state → Redis
  Persistent (AOF) so frontier survives restarts

Seen URLs → Redis Bloom Filter + PostgreSQL
  Bloom Filter: fast check in memory
  PostgreSQL: ground truth for exact URL history
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Deduplication | Bloom Filter | Memory efficient, O(1) lookup |
| Prioritization | Redis Sorted Set | Easy priority scoring |
| Politeness | Per-domain queues | Distribute load fairly |
| Storage | S3 + PostgreSQL | Cheap for raw HTML, structured for metadata |
| Distribution | Consistent hash by domain | Same domain → same fetcher (polite) |

---

*Difficulty: ⭐⭐⭐☆☆ Intermediate | Next: [Monitoring System](monitoring-system.md)*
