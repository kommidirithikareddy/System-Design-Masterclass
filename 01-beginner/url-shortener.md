# System Design: URL Shortener (TinyURL / Bitly)

## Problem Statement

Design a URL shortening service like TinyURL or Bitly that:
- Takes a long URL and returns a short URL
- Redirects short URL to the original long URL
- Optionally tracks analytics (clicks, location, device)

---

## Requirements

### Functional Requirements
- Given a long URL, return a unique short URL
- Redirecting short URL should take user to the original URL
- Custom short URLs (optional): users can choose their alias
- Expiry: links can optionally expire after a set time
- Analytics: track how many times a link was clicked

### Non-Functional Requirements
- Highly available (system must always redirect)
- Low latency redirects (< 10ms)
- Short URLs must be unique and not predictable
- Scalable to billions of URLs

---

## Scale Estimation

```
Assumptions:
- 100 million new URLs created per day
- Read/Write ratio = 100:1 (heavy reads)

Writes:
  100M / 86400s = ~1,200 writes/second

Reads:
  1,200 × 100 = ~120,000 reads/second

Storage (5 years):
  100M/day × 365 × 5 = ~182 billion URLs
  Each URL record ≈ 500 bytes
  182B × 500 = ~91 TB

Bandwidth:
  Reads: 120,000 × 500 bytes = ~60 MB/s
```

---

## API Design

```
# Create short URL
POST /api/v1/shorten
Body: {
  "longUrl": "https://www.example.com/very/long/path?param=value",
  "customAlias": "mylink",   (optional)
  "expiryDays": 30           (optional)
}
Response: {
  "shortUrl": "https://tinyurl.com/abc123",
  "longUrl": "https://www.example.com/...",
  "expiresAt": "2024-12-01"
}

# Redirect
GET /{shortCode}
Response: 301/302 Redirect → longUrl

# Get analytics
GET /api/v1/analytics/{shortCode}
Response: {
  "clicks": 10420,
  "countries": { "US": 5000, "IN": 2000, ... },
  "devices": { "mobile": 6000, "desktop": 4420 }
}
```

---

## Data Model

```sql
-- URL mappings
CREATE TABLE urls (
  id           BIGINT PRIMARY KEY,
  short_code   VARCHAR(8) UNIQUE NOT NULL,
  long_url     TEXT NOT NULL,
  user_id      BIGINT,
  created_at   TIMESTAMP DEFAULT NOW(),
  expires_at   TIMESTAMP,
  click_count  BIGINT DEFAULT 0
);

-- Analytics events (append-only)
CREATE TABLE clicks (
  id           BIGINT PRIMARY KEY,
  short_code   VARCHAR(8) NOT NULL,
  clicked_at   TIMESTAMP DEFAULT NOW(),
  country      VARCHAR(2),
  device       VARCHAR(20),
  referrer     TEXT
);
```

**Database Choice:** PostgreSQL for URLs (relational, ACID). Cassandra for click analytics (write-heavy, time-series).

---

## Short Code Generation

This is the core problem. How do we generate unique, short codes?

### Option 1: Hash-Based (MD5/SHA256) ❌
```
MD5("https://example.com/long/url") → "a9993e364706..."
Take first 7 chars → "a9993e3"
```
Problem: **Hash collisions** — two different URLs may produce the same short code.

---

### Option 2: Base62 Encoding ⭐ Recommended

Use a **unique auto-incrementing ID** and encode it in Base62.

```
Characters: a-z (26) + A-Z (26) + 0-9 (10) = 62 characters

ID: 1,000,000 → Base62 → "4c92"
ID: 1,000,001 → Base62 → "4c93"

7 characters = 62^7 = 3.5 trillion unique URLs
```

**How to get unique IDs?**
- Single DB sequence (bottleneck at scale)
- **Twitter Snowflake** IDs (distributed, time-sortable)
- Pre-generate IDs in batches (ID Generator Service)

---

### Option 3: ID Generator Service

```
                         ┌─────────────────┐
                         │  ID Generator   │
                         │  Service        │
                         │ (pre-generates  │
                         │  ID batches)    │
                         └────────┬────────┘
                                  │ gives IDs
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
             [App Server 1]             [App Server 2]
```

Each app server gets a batch of IDs (e.g., 1000 at a time). No coordination needed per request.

---

## High-Level Architecture

```
                              ┌──────────────┐
Users/API ──────────────────▶│ Load Balancer│
                              └──────┬───────┘
                                     │
                    ┌────────────────▼──────────────────┐
                    │           API Servers              │
                    │  (Shorten Service / Redirect Svc) │
                    └───┬────────────────────┬──────────┘
                        │                    │
               ┌────────▼────────┐  ┌────────▼────────┐
               │   Redis Cache   │  │   URL Database  │
               │ (shortCode →    │  │  (PostgreSQL)   │
               │  longUrl)       │  │                 │
               └─────────────────┘  └─────────────────┘
                                             │
                                    ┌────────▼────────┐
                                    │  Analytics DB   │
                                    │  (Cassandra)    │
                                    └─────────────────┘
```

---

## Deep Dive: Redirection Flow

```
User clicks https://tinyurl.com/abc123

1. Request hits Load Balancer
2. Routed to Redirect Service
3. Check Redis Cache for "abc123"
   ├── HIT:  Return 301 redirect to longUrl (< 1ms)
   └── MISS: Query PostgreSQL
              Store in Redis
              Return 301 redirect
4. Async: Log click event to Kafka → Cassandra
```

### 301 vs 302 Redirect

| Type | Meaning | Browser Caches? | Use When |
|---|---|---|---|
| **301** | Permanent redirect | Yes | Max performance, no analytics |
| **302** | Temporary redirect | No | Need to count every click |

Use **302** if you need accurate analytics. Use **301** for maximum performance.

---

## Handling Custom Aliases

```
POST /shorten { customAlias: "mylink" }

1. Check if "mylink" already exists in DB
   ├── EXISTS:  Return error "Alias taken"
   └── NOT EXISTS: Store { short_code: "mylink", long_url: ... }
```

Reserve common words (api, admin, login) as blocked aliases.

---

## Expiry Handling

```
Store expires_at timestamp in DB and cache.

On redirect:
  1. Fetch URL record
  2. Check if expires_at < NOW()
     ├── EXPIRED: Return 410 Gone
     └── VALID:   Redirect normally

Background job:
  - Run every hour to delete expired URLs
  - Or use Redis TTL to auto-expire cache
```

---

## Trade-offs & Alternatives

| Decision | Chosen | Alternative | Reason |
|---|---|---|---|
| Short code generation | Base62 + Snowflake ID | Random string | Guaranteed uniqueness |
| Redirect type | 302 | 301 | Analytics accuracy |
| Analytics storage | Cassandra | PostgreSQL | Write-heavy, time-series |
| Cache | Redis | Memcached | Rich data types, persistence |

---

## Real-World Systems

- **TinyURL**: Uses hash + collision retry
- **Bitly**: Base62 encoding, extensive analytics
- **Instagram**: Uses Snowflake IDs for all entities
- **Twitter**: Wraps all URLs with t.co shortener

---

*Difficulty: ⭐☆☆☆☆ Beginner | Next: [Rate Limiter](rate-limiter.md)*
