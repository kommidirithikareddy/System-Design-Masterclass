# System Design: YouTube / Netflix (Video Streaming)

## Problem Statement

Design a video platform like YouTube where users can:
- Upload videos
- Stream videos at various quality levels
- Search for videos
- Like, comment, subscribe
- Get personalized recommendations

---

## Requirements

### Functional Requirements
- Upload videos (any format, up to 10 GB)
- Stream videos (adaptive quality)
- Search videos by title, tags, description
- Like, comment, subscribe to channels
- Video recommendations

### Non-Functional Requirements
- 2 billion logged-in users/month
- 500 hours of video uploaded every minute
- 1 billion hours watched daily
- Low startup latency (< 2 seconds to first frame)
- Smooth streaming with adaptive bitrate

---

## Scale Estimation

```
Daily active users: 50 million
Videos watched per user per day: 5

Video views QPS: 50M × 5 / 86400 = ~2,900 views/sec

Video uploads: 500 hours/minute = 30,000 hours/hour
  Each 1 hour = ~1 GB raw video
  Storage: 30,000 GB/hour = 30 TB/hour

After encoding (multiple resolutions):
  × 4 formats (360p, 720p, 1080p, 4K) ≈ 120 TB/hour
```

---

## API Design

```
# Upload video (chunked)
POST /api/v1/videos/upload/init
Body: { "filename": "video.mp4", "size": 1073741824, "title": "My Video" }
Response: { "uploadId": "up_abc", "uploadUrl": "..." }

POST /api/v1/videos/upload/{uploadId}/chunk?part=1
Body: <binary chunk data>

POST /api/v1/videos/upload/{uploadId}/complete

# Stream video (adaptive)
GET /api/v1/videos/{videoId}/stream
Response: HLS playlist (.m3u8 file)

# Search
GET /api/v1/search?q=cats&sort=relevance&limit=20

# Like
POST /api/v1/videos/{videoId}/like

# Comment
POST /api/v1/videos/{videoId}/comments
Body: { "content": "Great video!" }
```

---

## Data Model

```sql
-- Videos
CREATE TABLE videos (
  video_id    VARCHAR(11) PRIMARY KEY,    -- YouTube-style ID
  user_id     BIGINT NOT NULL,
  title       VARCHAR(100),
  description TEXT,
  duration    INT,                        -- seconds
  status      VARCHAR(20),               -- uploading|processing|published
  thumbnail_url TEXT,
  view_count  BIGINT DEFAULT 0,
  like_count  BIGINT DEFAULT 0,
  created_at  TIMESTAMP
);

-- Video renditions (one row per quality)
CREATE TABLE video_renditions (
  video_id    VARCHAR(11),
  quality     VARCHAR(10),               -- 360p|720p|1080p|4K
  url         TEXT,                      -- CDN/S3 URL
  bitrate     INT,
  size_bytes  BIGINT,
  PRIMARY KEY (video_id, quality)
);

-- Comments (Cassandra — high write volume)
CREATE TABLE comments (
  video_id    VARCHAR(11),
  comment_id  BIGINT,
  user_id     BIGINT,
  content     TEXT,
  like_count  INT DEFAULT 0,
  created_at  TIMESTAMP,
  PRIMARY KEY (video_id, comment_id)
) WITH CLUSTERING ORDER BY (comment_id DESC);
```

---

## Video Upload & Processing Pipeline

```
User uploads video:

1. Client uploads raw video to S3 (via pre-signed URL, chunked)
2. S3 triggers event → Kafka → Video Processing Service

Video Processing Service:
3. Download raw video from S3
4. Transcode to multiple formats:
   ├── 360p  (1 Mbps)
   ├── 720p  (3 Mbps)
   ├── 1080p (8 Mbps)
   └── 4K    (25 Mbps)
5. Generate thumbnail
6. Extract speech → subtitles (ASR)
7. Upload all formats to S3/CDN
8. Update video status to "published" in DB
9. Trigger: index in Elasticsearch, update recommendations

Tools: FFmpeg for transcoding, AWS MediaConvert for managed transcoding
```

---

## Adaptive Bitrate Streaming (ABR)

YouTube/Netflix use **HLS (HTTP Live Streaming)** or **DASH** for adaptive streaming.

```
How it works:

1. Video split into 2-10 second segments at each quality:
   video.m3u8 (master playlist)
   ├── 360p.m3u8  → segment0.ts, segment1.ts, segment2.ts...
   ├── 720p.m3u8  → segment0.ts, segment1.ts, segment2.ts...
   └── 1080p.m3u8 → segment0.ts, segment1.ts, segment2.ts...

2. Player downloads master playlist, starts at medium quality
3. Player measures download speed continuously:
   - Fast connection (>8 Mbps) → switch to 1080p
   - Slow connection (<3 Mbps) → switch to 360p
4. Seamless quality switching between segments
```

```
Client Player (adaptive):

Buffer filling:  ████████░░░░░  (8 seconds buffered)
Current quality: 720p
Bandwidth:       5 Mbps → enough for 720p ✅

Bandwidth drops to 1.5 Mbps:
→ Player switches to 360p for next segments
→ No buffering! Smooth experience ✅
```

---

## High-Level Architecture

```
                         ┌──────────────┐
Users ──────────────────▶│ Load Balancer│
                         └──────┬───────┘
                                │
              ┌─────────────────▼─────────────────┐
              │            API Gateway             │
              └──┬──────────┬──────────┬──────────┘
                 │          │          │
         ┌───────▼──┐  ┌────▼────┐  ┌─▼──────────┐
         │  Video   │  │ Search  │  │  User/Feed  │
         │ Service  │  │ Service │  │  Service    │
         └────┬─────┘  └─────────┘  └────────────┘
              │
    ┌─────────▼─────────────────────────┐
    │         Kafka                     │
    │  (upload events, view events...)  │
    └───┬──────────┬──────────┬─────────┘
        │          │          │
  ┌─────▼──┐  ┌────▼───┐  ┌───▼──────────┐
  │Transcode│  │ Index  │  │ Analytics    │
  │Workers │  │Service │  │ Service      │
  │(FFmpeg)│  │(Elastic│  │(view counts) │
  └────┬───┘  │search) │  └─────────────-┘
       │      └────────┘
  ┌────▼────────────────────────────┐
  │  Amazon S3 + CloudFront CDN    │
  │  (stores & delivers video      │
  │   segments globally)           │
  └─────────────────────────────────┘
```

---

## CDN for Video Delivery

```
CDN stores video segments at edge nodes worldwide.

User in Tokyo watches a US video:
  Without CDN: Tokyo → US server (200ms+ latency) 😞
  With CDN:    Tokyo → Tokyo CDN node (< 10ms) 😊

Cache strategy:
  - Popular videos: cached at all edge nodes (pushed)
  - Less popular: cached on first request (pulled)
  - First 30 seconds always pre-cached (for fast start)
```

---

## View Count — Counting at Scale

```
Naive: UPDATE videos SET view_count = view_count + 1 WHERE video_id = ...
Problem: At 2,900 views/sec → DB becomes bottleneck

Solution — Count in batch:
  1. Increment counter in Redis (fast, atomic)
  2. Every 60 seconds: flush Redis counter to DB
  3. Result: DB write rate reduced from 2,900/sec to ~1/sec per video

Redis sorted set for trending:
  ZINCRBY trending:daily {video_id} 1
  ZREVRANGE trending:daily 0 9 → top 10 trending videos
```

---

*Difficulty: ⭐⭐⭐⭐☆ Advanced | Previous: [WhatsApp](whatsapp.md)*
