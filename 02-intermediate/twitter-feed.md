# System Design: Twitter / X (Feed, Tweets, Follow)

## Problem Statement

Design a Twitter-like platform where users can:
- Post tweets (up to 280 characters)
- Follow/unfollow other users
- View a home feed of tweets from people they follow
- Like, retweet, and reply to tweets
- Search tweets and users

---

## Requirements

### Functional Requirements
- Post, delete tweets
- Follow / unfollow users
- View home timeline (tweets from followed users)
- Like, retweet, reply
- User profile and tweet search

### Non-Functional Requirements
- 100 million daily active users
- Read-heavy (timeline views >> tweet creation)
- Low latency for timeline reads (< 200ms)
- Eventual consistency is acceptable for feeds
- High availability (99.99%)

---

## Scale Estimation

```
DAU: 100 million users
Tweets per day: 50 million (1 tweet per 2 active users)
Average follows per user: 200

Write QPS (tweets):  50M / 86400 = ~580 tweets/sec
Read QPS (timelines): 100M × 10 timeline reads / 86400 = ~11,600 reads/sec

Tweet storage:
  50M tweets/day × 280 bytes = 14 GB/day
  + metadata (likes, retweet count, user info) ≈ 100 bytes
  Total: ~50 GB/day

Media (images/video):
  20% of tweets have images: 10M × 200 KB = 2 TB/day
```

---

## API Design

```
# Post a tweet
POST /api/v1/tweets
Auth: Bearer <token>
Body: { "content": "Hello Twitter!", "mediaIds": ["img123"] }
Response: { "tweetId": "t789", "createdAt": "..." }

# Get home timeline
GET /api/v1/timeline/home?limit=20&cursor=<pagination_token>
Response: { "tweets": [...], "nextCursor": "..." }

# Follow a user
POST /api/v1/users/{userId}/follow

# Unfollow
DELETE /api/v1/users/{userId}/follow

# Like a tweet
POST /api/v1/tweets/{tweetId}/like

# Search
GET /api/v1/search?q=hello&type=tweets&limit=20
```

---

## Data Model

```sql
-- Users
CREATE TABLE users (
  user_id     BIGINT PRIMARY KEY,
  username    VARCHAR(50) UNIQUE NOT NULL,
  display_name VARCHAR(100),
  bio         TEXT,
  follower_count INT DEFAULT 0,
  following_count INT DEFAULT 0,
  created_at  TIMESTAMP DEFAULT NOW()
);

-- Tweets
CREATE TABLE tweets (
  tweet_id    BIGINT PRIMARY KEY,         -- Snowflake ID
  user_id     BIGINT NOT NULL,
  content     VARCHAR(280),
  reply_to    BIGINT,                     -- parent tweet for replies
  retweet_of  BIGINT,                     -- original tweet for retweets
  like_count  INT DEFAULT 0,
  retweet_count INT DEFAULT 0,
  created_at  TIMESTAMP DEFAULT NOW()
);

-- Follows graph
CREATE TABLE follows (
  follower_id BIGINT NOT NULL,
  followee_id BIGINT NOT NULL,
  created_at  TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (follower_id, followee_id)
);

-- Likes
CREATE TABLE likes (
  user_id     BIGINT NOT NULL,
  tweet_id    BIGINT NOT NULL,
  created_at  TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (user_id, tweet_id)
);

-- Media (stored in S3, metadata in DB)
CREATE TABLE media (
  media_id    VARCHAR(20) PRIMARY KEY,
  tweet_id    BIGINT,
  url         TEXT,
  type        VARCHAR(10),              -- image, video, gif
  width       INT,
  height      INT
);
```

---

## The Core Challenge: Home Timeline

Generating a user's home feed is the hardest part. Two approaches:

### Approach 1: Pull Model (Fan-out on Read)

```
When user requests timeline:
  1. Get all users they follow (SELECT from follows)
  2. Get recent tweets from each followed user
  3. Merge and sort by time
  4. Return top N tweets
```

**Pros:** No pre-computation. Always fresh.
**Cons:** Very slow at scale. User following 5000 accounts = 5000 DB queries on each timeline load.

---

### Approach 2: Push Model (Fan-out on Write) ⭐

```
When user posts a tweet:
  1. Write tweet to Tweets table
  2. Get all followers of this user
  3. Push tweet ID into each follower's "home timeline" cache

When user requests timeline:
  1. Read pre-computed list from their cache
  2. Fetch tweet details for those IDs
  3. Return sorted feed
```

```
Alice posts tweet T1
        │
        ▼
   [Tweet Service]
        │
        ▼
   [Kafka Queue] ── fan-out workers ──▶ Timeline cache of Bob   ← follows Alice
                                   ──▶ Timeline cache of Carol  ← follows Alice
                                   ──▶ Timeline cache of Dave   ← follows Alice
                                   ... (all followers)
```

**Pros:** Timeline reads are instant (pre-computed).
**Cons:** Celebrities with millions of followers cause massive fan-out. A tweet by a celebrity triggers millions of cache writes.

---

### Approach 3: Hybrid Model ⭐⭐ (Twitter's Actual Approach)

- **Regular users** (< 10K followers): Push model (fan-out on write)
- **Celebrities** (> 10K followers): Pull model (fan-out on read, merged at read time)

```
Timeline read:
  1. Read pre-computed timeline from cache (regular accounts only)
  2. Find followed celebrities
  3. Fetch their recent tweets
  4. Merge + sort all results
  5. Return final feed
```

---

## High-Level Architecture

```
                        ┌──────────────┐
Clients ───────────────▶│ Load Balancer│
                        └──────┬───────┘
                               │
                 ┌─────────────▼──────────────────┐
                 │          API Gateway            │
                 └──┬──────────┬──────────┬───────┘
                    │          │          │
            ┌───────▼──┐ ┌────▼─────┐ ┌──▼───────┐
            │  Tweet   │ │ Timeline │ │  User    │
            │ Service  │ │ Service  │ │ Service  │
            └────┬─────┘ └─────┬────┘ └──────────┘
                 │             │
        ┌────────▼──────┐  ┌───▼──────────────┐
        │ Tweet DB      │  │ Timeline Cache   │
        │ (PostgreSQL + │  │ (Redis per-user  │
        │  Cassandra)   │  │  lists)          │
        └───────────────┘  └──────────────────┘
                 │
        ┌────────▼────────┐
        │  Kafka          │
        │ (fan-out queue) │
        └────────┬────────┘
                 │
        ┌────────▼────────┐
        │  Fan-out        │
        │  Workers        │
        │ (update timelines│
        │  for followers) │
        └─────────────────┘
```

---

## Tweet ID: Snowflake

Twitter uses **Snowflake IDs** — 64-bit IDs that encode timestamp + machine ID + sequence.

```
64 bits total:
┌─────────────────┬──────────────┬────────────────┐
│ 41 bits         │ 10 bits      │ 12 bits        │
│ Timestamp (ms)  │ Machine ID   │ Sequence       │
│ since epoch     │              │ per ms         │
└─────────────────┴──────────────┴────────────────┘

Benefits:
- Globally unique (no coordination needed)
- Time-sortable (newer tweets have higher IDs)
- 12-bit sequence = 4096 IDs per machine per millisecond
- Decentralized — each machine generates its own IDs
```

---

## Trending Topics

```
Process:
  1. Stream all tweets to Kafka
  2. Spark Streaming counts hashtag frequency in 10-min windows
  3. Top K hashtags stored in Redis sorted set
  4. UI reads from Redis

Trending is personalized:
  - Global trending
  - Country/city trending
  - Interest-based trending (machine learning)
```

---

## Search

```
Full-text tweet search uses Elasticsearch:
  1. Tweet posted → event sent to Kafka
  2. Indexing service consumes event → indexes tweet in Elasticsearch
  3. Search API queries Elasticsearch
  4. Returns ranked results

Elasticsearch stores:
  - Tweet content (tokenized, analyzed)
  - Hashtags, mentions
  - User data (username, display name)
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Timeline generation | Hybrid push+pull | Balance between latency and write amplification |
| Tweet IDs | Snowflake | Time-sortable, distributed, no coordination |
| Tweet DB | PostgreSQL + Cassandra | Relational for metadata, Cassandra for timelines |
| Fan-out | Kafka workers | Decoupled, retry-able, scalable |

---

## Real-World Numbers (Twitter at Scale)

- 500 million tweets/day
- 150M+ DAU
- 300K QPS at peak for timelines
- Fan-out service: millions of timeline writes per second
- Snowflake generates ~4096 IDs/ms per datacenter

---

*Difficulty: ⭐⭐⭐☆☆ Intermediate | Next: [Instagram](instagram.md)*
