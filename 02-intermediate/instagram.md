# System Design: Instagram

## Problem Statement

Design Instagram — a photo/video sharing platform where users can:
- Upload and share photos/videos
- Follow other users
- View a personalized feed
- Like and comment on posts
- Search users and hashtags
- Stories (24-hour disappearing content)

---

## Requirements

### Functional Requirements
- Upload photos and short videos
- View home feed (posts from followed users)
- Follow/unfollow users
- Like and comment on posts
- Stories (visible for 24 hours)
- Search users and hashtags
- Explore/Discover page

### Non-Functional Requirements
- 1 billion monthly active users, 500 million DAU
- 100 million photos uploaded per day
- Read-heavy (feed reads >> post creation)
- Low latency feed (< 200ms)
- High availability (99.99%)
- Photos stored indefinitely

---

## Scale Estimation

```
DAU: 500 million
Posts per day: 100 million photos + 50 million videos
Feed reads: 500M × 10 feed loads / 86400 = ~58,000 reads/sec

Storage (photos):
  Average photo = 200 KB (after compression)
  100M × 200 KB = 20 TB/day
  10 years = 73 PB

Storage (videos):
  Average video = 30 MB (1 min, compressed)
  50M × 30 MB = 1.5 PB/day  ← massive!
```

---

## Data Model

```sql
-- Users
CREATE TABLE users (
  user_id      BIGINT PRIMARY KEY,
  username     VARCHAR(30) UNIQUE NOT NULL,
  full_name    VARCHAR(100),
  bio          TEXT,
  avatar_url   TEXT,
  follower_count  INT DEFAULT 0,
  following_count INT DEFAULT 0,
  is_private   BOOLEAN DEFAULT false,
  created_at   TIMESTAMP
);

-- Posts (photos/videos)
CREATE TABLE posts (
  post_id      BIGINT PRIMARY KEY,       -- Snowflake ID
  user_id      BIGINT NOT NULL,
  caption      TEXT,
  media_urls   TEXT[],                   -- array of image URLs (carousel)
  type         VARCHAR(10),              -- photo | video | carousel
  like_count   INT DEFAULT 0,
  comment_count INT DEFAULT 0,
  location     VARCHAR(100),
  created_at   TIMESTAMP DEFAULT NOW()
);

-- Follows
CREATE TABLE follows (
  follower_id  BIGINT,
  followee_id  BIGINT,
  created_at   TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (follower_id, followee_id)
);

-- Likes
CREATE TABLE likes (
  post_id      BIGINT,
  user_id      BIGINT,
  created_at   TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (post_id, user_id)
);

-- Comments (Cassandra)
CREATE TABLE comments (
  post_id      BIGINT,
  comment_id   BIGINT,
  user_id      BIGINT,
  content      TEXT,
  created_at   TIMESTAMP,
  PRIMARY KEY (post_id, comment_id)
) WITH CLUSTERING ORDER BY (comment_id DESC);

-- Stories
CREATE TABLE stories (
  story_id     BIGINT PRIMARY KEY,
  user_id      BIGINT NOT NULL,
  media_url    TEXT NOT NULL,
  created_at   TIMESTAMP DEFAULT NOW(),
  expires_at   TIMESTAMP                 -- created_at + 24 hours
);
```

---

## Photo Upload Flow

```
User uploads photo:

1. Client → gets pre-signed S3 URL from API
2. Client → uploads image directly to S3 (bypasses app servers)
3. S3 upload complete → triggers Lambda/event
4. Image Processing Service:
   ├── Resize to multiple dimensions:
   │     thumbnail: 150×150
   │     feed:      614×614
   │     full:      1080×1080
   ├── Apply filters (optional)
   ├── Extract metadata (location, EXIF)
   └── Store all sizes to S3
5. API Server saves post metadata to PostgreSQL
6. Kafka event → feed fan-out service

Why direct S3 upload?
  - App servers not a bottleneck for large file uploads
  - S3 handles massive concurrent uploads natively
  - Reduces server bandwidth costs
```

---

## Feed Generation (Same as Twitter — Hybrid Model)

```
Fan-out on Write (regular users < 1M followers):
  Post created → workers push post_id to each follower's feed cache

Fan-out on Read (celebrities > 1M followers — Kylie Jenner, Cristiano Ronaldo):
  Don't pre-push; instead merge celebrity posts at read time

Feed Read:
  1. Fetch pre-computed feed from Redis (non-celebrity posts)
  2. Fetch recent posts from followed celebrities (directly from DB)
  3. Merge + sort by time
  4. Fetch post details, user info, like status
  5. Return paginated results
```

---

## Stories

```
Stories expire after 24 hours.

Storage:
  - Story media stored in S3 (same as regular posts)
  - Story metadata in Redis (with TTL = 24 hours) + PostgreSQL

Feed:
  - Stories shown in a horizontal tray above the feed
  - Sorted by: unviewed first, then most recent
  - Redis SET per user: "stories:seen:{userId}" → set of story_ids

Expiry:
  - Redis TTL handles cache expiry automatically
  - PostgreSQL cron job deletes expired stories daily
  - S3 lifecycle policy deletes media after 30 days

View tracking:
  - Each view stored in Cassandra (story_id, viewer_id, timestamp)
  - Creator can see who viewed their story
```

---

## High-Level Architecture

```
                         ┌──────────────┐
Mobile/Web ─────────────▶│ Load Balancer│
                         └──────┬───────┘
                                │
               ┌────────────────▼────────────────┐
               │           API Gateway           │
               └──┬──────────┬──────────┬───────┘
                  │          │          │
          ┌───────▼──┐  ┌────▼─────┐ ┌──▼──────┐
          │  Post    │  │  Feed    │ │  User   │
          │ Service  │  │ Service  │ │ Service │
          └────┬─────┘  └─────┬────┘ └─────────┘
               │              │
      ┌────────▼───┐    ┌──────▼──────────────┐
      │   Kafka    │    │  Redis              │
      │ (post      │    │  - Feed cache       │
      │  events)   │    │  - Stories          │
      └────┬───────┘    │  - Like counts      │
           │            └─────────────────────┘
    ┌──────▼────────┐
    │ Fan-out       │    ┌──────────────────┐
    │ Workers       │    │   PostgreSQL     │
    └───────────────┘    │   (metadata)     │
                         └──────────────────┘
                                  │
                    ┌─────────────▼──────────────┐
                    │  S3 + CloudFront CDN        │
                    │  (photos, videos, stories)  │
                    └─────────────────────────────┘
```

---

## Explore / Discover Page

```
Approach:
  1. ML model scores posts based on:
     - User's past interactions (likes, saves, shares)
     - Similar users' behavior (collaborative filtering)
     - Post engagement rate (likes/views ratio)
     - Recency

  2. Pre-compute personalized explore feed for each user
     - Runs every few hours
     - Stored in Redis per user

  3. At read time: blend pre-computed + real-time trending
```

---

## Search (Hashtags & Users)

```
Elasticsearch index:
  - Users: username, full_name, bio
  - Posts: caption, hashtags, location

Hashtag trending:
  - Kafka stream counts hashtag occurrences per hour
  - Spark aggregates → top hashtags per hour/day
  - Stored in Redis sorted set

Search flow:
  1. User types "#sunset"
  2. Elasticsearch returns matching posts + user profiles
  3. Results ranked by engagement + recency
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Photo storage | S3 + CDN | Infinite scale, global delivery |
| Feed model | Hybrid push/pull | Balance write amplification vs latency |
| Comments | Cassandra | Write-heavy, time-series |
| Stories TTL | Redis + PostgreSQL | Auto-expiry + backup persistence |
| Search | Elasticsearch | Full-text, hashtag indexing |

---

*Difficulty: ⭐⭐⭐☆☆ Intermediate | Next: [WhatsApp](whatsapp.md)*
