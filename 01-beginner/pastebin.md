# System Design: Pastebin

## Problem Statement

Design a service like Pastebin.com where users can:
- Paste text/code and get a short shareable URL
- Anyone with the URL can view the paste
- Pastes can optionally expire

---

## Requirements

### Functional Requirements
- Upload text content, receive a unique URL
- Access paste content via the URL
- Optional expiry time (1 hour, 1 day, forever)
- Optional custom alias for the URL
- Syntax highlighting for code (optional)

### Non-Functional Requirements
- Highly available
- Low latency reads (< 50ms)
- Scalable to millions of pastes
- Read-heavy workload (10:1 read/write ratio)

---

## Scale Estimation

```
Assumptions:
- 1 million new pastes per day
- 10 million reads per day

Write QPS: 1M / 86400 = ~12/sec
Read QPS:  10M / 86400 = ~116/sec

Storage:
  Average paste = 10 KB
  1M pastes/day × 10 KB = 10 GB/day
  10 years = 36.5 TB

Bandwidth:
  Read: 116 reads/sec × 10 KB = ~1.2 MB/s
```

---

## API Design

```
# Create a paste
POST /api/paste
Body: {
  "content": "def hello():\n    print('Hello World')",
  "language": "python",     (optional)
  "alias": "my-snippet",    (optional)
  "expiryHours": 24         (optional, null = forever)
}
Response: {
  "url": "https://pastebin.com/xK3mP9",
  "pasteId": "xK3mP9",
  "expiresAt": "2024-01-02T00:00:00Z"
}

# Get a paste
GET /api/paste/{pasteId}
Response: {
  "content": "def hello():\n    ...",
  "language": "python",
  "createdAt": "2024-01-01T00:00:00Z",
  "views": 1024
}

# Delete a paste (owner only)
DELETE /api/paste/{pasteId}
Headers: Authorization: Bearer <token>
```

---

## Data Model

```sql
-- Paste metadata
CREATE TABLE pastes (
  paste_id    VARCHAR(8) PRIMARY KEY,
  user_id     BIGINT,                    -- NULL for anonymous
  title       VARCHAR(255),
  language    VARCHAR(50),               -- python, javascript, etc.
  content_url TEXT NOT NULL,             -- S3/storage URL
  size_bytes  INT,
  views       BIGINT DEFAULT 0,
  created_at  TIMESTAMP DEFAULT NOW(),
  expires_at  TIMESTAMP                  -- NULL = never expires
);

-- Optional: User accounts
CREATE TABLE users (
  user_id     BIGINT PRIMARY KEY,
  username    VARCHAR(50) UNIQUE,
  email       VARCHAR(255) UNIQUE,
  created_at  TIMESTAMP DEFAULT NOW()
);
```

**Content Storage:**
- Metadata → **PostgreSQL** (structured, relational)
- Paste content → **Amazon S3 / Object Storage** (cheap, scalable, handles large files)

---

## High-Level Architecture

```
                  ┌───────────────┐
Client ──────────▶│ Load Balancer │
                  └──────┬────────┘
                         │
               ┌─────────▼────────┐
               │   API Servers    │
               └───┬──────────┬───┘
                   │          │
          ┌────────▼─┐   ┌────▼─────────┐
          │  Redis   │   │  PostgreSQL  │
          │  Cache   │   │  (Metadata)  │
          └──────────┘   └──────────────┘
                                │
                         ┌──────▼──────┐
                         │  Amazon S3  │
                         │  (Content)  │
                         └─────────────┘
```

### Why Store Content in S3?

Paste content can be large (up to a few MB). Storing it directly in PostgreSQL:
- Increases DB size rapidly
- Makes backups slower
- Makes the DB a bottleneck for large reads

S3/object storage is cheap (~$0.023/GB/month), infinitely scalable, and has high throughput.

---

## Read Flow (Cache-Aside Pattern)

```
GET /api/paste/xK3mP9

1. Check Redis: key "paste:xK3mP9"
   ├── HIT:  Return cached metadata + content directly ✅
   └── MISS:
       2. Query PostgreSQL for metadata
       3. Check if expired → return 410 Gone
       4. Fetch content from S3
       5. Store combined result in Redis (TTL = 1 hour)
       6. Return to client
       7. Async: Increment view counter
```

---

## Write Flow

```
POST /api/paste { content: "..." }

1. Generate unique paste ID (Base62, 6 chars = 56 billion possibilities)
2. Store content to S3: s3://pastes/xK3mP9
3. Store metadata to PostgreSQL
4. Return paste URL to client

Async (via Kafka):
  - Generate syntax-highlighted HTML version
  - Send confirmation email (if registered user)
```

---

## Expiry Handling

```
Option 1 — DB-level TTL:
  - Store expires_at in DB
  - Check on every read: if expired → return 410 Gone
  - Background cron job deletes expired rows every hour

Option 2 — Redis TTL:
  - Set Redis TTL = expires_at - now
  - If Redis cache misses, DB check confirms expiry
  - Pro: Auto-removes from cache. Con: Must still clean DB.

Recommended: Both — Redis TTL for cache cleanup + DB cron for cleanup.
```

---

## Unique ID Generation

```
6-character Base62 ID:
  62^6 = ~56 billion unique IDs
  
Generation options:
  1. Random: Generate random 6-char string, check DB for collision
     - Simple but has collision risk (use retry on collision)
  
  2. Counter-based: Auto-increment DB ID → convert to Base62
     - Guaranteed unique, no collision
     - IDs are sequential (predictable, not ideal for security)
  
  3. UUID: Too long (36 chars) for short URLs
```

**Recommendation:** Counter-based with Base62 encoding. Not sequential-looking since Base62 encoding obscures the pattern.

---

## Trade-offs

| Decision | Chosen | Alternative | Reason |
|---|---|---|---|
| Content storage | S3 | PostgreSQL TEXT column | Cheaper, scalable for large blobs |
| Cache | Redis | Memcached | TTL support, persistence option |
| ID generation | Counter + Base62 | Random | Guaranteed unique |
| Expiry check | DB + background cleanup | Only DB check | Consistent expiry handling |

---

*Difficulty: ⭐☆☆☆☆ Beginner | Previous: [Key-Value Store](key-value-store.md) | Back to [Beginner designs](.)*
