# System Design: Google Search / Search Engine

## Problem Statement

Design a web search engine like Google that:
- Crawls the web continuously
- Indexes billions of web pages
- Returns relevant results for any query in milliseconds
- Ranks results by relevance and authority

---

## Requirements

### Functional Requirements
- Crawl and index the public web
- Return relevant results for any search query
- Rank results by relevance (PageRank + content quality)
- Support operators: `site:`, `filetype:`, `"exact phrase"`
- Autocomplete / query suggestions
- Return results in < 500ms

### Non-Functional Requirements
- Index: trillions of web pages
- Query volume: 8.5 billion searches/day (~100,000 QPS)
- Freshness: new pages indexed within hours
- Relevance: right answer in top 3 results

---

## Scale Estimation

```
Web pages to index: ~50 billion
Average page size: 20 KB compressed
Total index size: 50B × 20 KB = ~1 PB (raw), much larger with inverted index

Query QPS: 8.5B / 86400 = ~100,000 QPS

Crawl rate:
  To recrawl 50B pages every 30 days:
  50B / (30 × 86400) = ~19,000 pages/second crawled
```

---

## System Components

### 1. Web Crawler

```
Crawler Architecture:

URL Frontier (priority queue of URLs to crawl)
    │
    ▼
URL Fetcher (downloads HTML of each URL)
    │
    ▼
HTML Parser (extracts: text, links, metadata)
    │
    ├──▶ Extracted text → Indexing Service
    └──▶ Extracted links → URL Frontier (new URLs to crawl)

Politeness rules:
  - Respect robots.txt (don't crawl disallowed paths)
  - Rate limit per domain (don't hammer one site)
  - Crawl delay: 1 request per second per domain

Deduplication:
  - Hash each URL → store in Redis Bloom Filter
  - If hash already seen → skip (avoid re-crawling same URL)
  - Simhash for near-duplicate content detection
```

### 2. Inverted Index

The core data structure of search.

```
Forward index (document → words):
  Doc 1: "the cat sat on the mat"
  Doc 2: "the cat ate the rat"

Inverted index (word → documents):
  "cat" → [Doc1, Doc2]
  "sat" → [Doc1]
  "ate" → [Doc2]
  "mat" → [Doc1]
  "rat" → [Doc2]

Query "cat sat":
  "cat" hits: [Doc1, Doc2]
  "sat" hits: [Doc1]
  Intersection: [Doc1] → return Doc1

Real inverted index also stores:
  - Position of word in document (for phrase search)
  - TF-IDF score (term frequency × inverse document frequency)
  - Metadata (title, anchor text, page rank)
```

### 3. PageRank (Link Analysis)

```
Pages that are linked to by many authoritative pages rank higher.

PageRank(A) = (1-d) + d × Σ (PageRank(B) / OutLinks(B))
              for all pages B that link to A

d = damping factor (0.85)
  = probability of randomly following a link vs jumping to a random page

Intuition:
  - Being linked from CNN, Wikipedia → high PageRank
  - Being linked from a random personal blog → low boost
  - PageRank flows from high-authority pages

Computation:
  Computed iteratively on entire web graph
  Run in distributed batch (MapReduce / Spark)
  Updated monthly (web graph doesn't change overnight)
```

---

## Query Processing

```
User types: "best pizza san francisco"

1. Query Parsing:
   - Tokenize: ["best", "pizza", "san", "francisco"]
   - Remove stop words: ["best", "pizza", "san", "francisco"] (none removed)
   - Stemming: "pizza" stays, "san francisco" = named entity

2. Index Lookup:
   - Hit inverted index for each token
   - Get candidate document sets
   - Intersect and rank

3. Ranking (simplified):
   Score(doc) = TF-IDF relevance
              + PageRank authority
              + User engagement signals (CTR, time on page)
              + Freshness (newer = bonus)
              + Location match (SF pizza > NY pizza for SF user)
              + ML reranking (BERT for semantic understanding)

4. Return top 10 results
```

---

## High-Level Architecture

```
User Search Query
       │
       ▼
┌─────────────┐
│  Query API  │  ← handles 100K QPS
│  (Frontend) │
└──────┬──────┘
       │
┌──────▼──────────────────────────────┐
│         Search Backend              │
│  1. Query parser                    │
│  2. Index lookup (sharded)          │
│  3. Scorer + ranker                 │
│  4. Result assembler                │
└──────┬──────────────────────────────┘
       │
┌──────▼──────────┐   ┌───────────────────┐
│  Inverted Index │   │   Document Store  │
│  (sharded by    │   │   (raw HTML,      │
│   term hash)    │   │   title, snippet) │
└─────────────────┘   └───────────────────┘
       │
┌──────▼──────────┐
│  PageRank DB    │
│  (updated batch)│
└─────────────────┘

Separate pipeline:
┌──────────────────────────────────┐
│  Web Crawler → Indexing Pipeline │
│  Crawl → Parse → Index → Serve  │
└──────────────────────────────────┘
```

---

## Index Sharding

```
50 billion pages can't fit in one machine's index.

Sharding strategies:

1. Document sharding (by document ID):
   Shard 1: Documents 1 – 10B
   Shard 2: Documents 10B – 20B
   
   Problem: Every query must hit every shard (fan-out)

2. Term sharding (by search term):
   Shard 1: terms A-G
   Shard 2: terms H-P
   Shard 3: terms Q-Z
   
   Problem: Multi-word queries hit multiple shards

Google's approach: Combination
  - Replicate full index across data centers
  - Each data center has a complete (partial) index
  - Queries routed to nearest data center
  - Within DC: document sharding + scatter-gather
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Core data structure | Inverted index | O(1) term lookup |
| Ranking | PageRank + ML signals | Authority + relevance |
| Crawl deduplication | Bloom filter + SimHash | Memory efficient |
| Index distribution | Document sharding + replication | Balance query fan-out |

---

*Difficulty: ⭐⭐⭐⭐⭐ Advanced*
