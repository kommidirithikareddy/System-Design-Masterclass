# System Design: Content Delivery Network (CDN)

## Problem Statement

Design a CDN like Cloudflare or AWS CloudFront that:
- Caches and serves static content from edge locations close to users
- Reduces latency for global users
- Reduces load on origin servers
- Handles DDoS protection and SSL termination

---

## Requirements

### Functional Requirements
- Cache static assets (images, CSS, JS, videos) at edge nodes
- Serve cached content from the nearest edge location
- Invalidate/purge cache on demand
- Support custom domains with SSL
- Route dynamic requests back to origin

### Non-Functional Requirements
- < 10ms latency for cache hits
- 99.99% availability
- Petabytes of cached content globally
- Handle millions of requests per second
- Global presence (100+ PoPs — Points of Presence)

---

## Scale Estimation

```
Assumptions:
- 1 billion requests/day
- Average response: 200 KB (mix of images, CSS, JS)

QPS: 1B / 86400 = ~11,600 requests/sec
Bandwidth: 11,600 × 200 KB = ~2.3 GB/sec

Cache storage per PoP: ~10 TB
100 PoPs × 10 TB = 1 PB total cache capacity
```

---

## How CDN Works

```
WITHOUT CDN:
User in Tokyo → Origin server in New York (200ms+ round trip)

WITH CDN:
User in Tokyo → CDN Edge Node in Tokyo (< 5ms)
                (content cached there since last request)
```

### Pull vs Push CDN

**Pull CDN (most common):**
```
1. User requests asset.jpg
2. Edge node doesn't have it → fetches from origin
3. Edge stores it in cache
4. Next user gets it from edge (cache HIT)

Pro: Easy setup — no need to push assets manually
Con: First request to each edge is always a cache miss
```

**Push CDN:**
```
1. You upload assets to CDN proactively
2. CDN distributes to all edge nodes immediately
3. First request is always a cache HIT

Pro: Always cached, no cold start
Con: Must manage what's pushed, wastes space for rarely-used content
Use case: Large files (software downloads, game patches)
```

---

## Data Flow

```
Cache HIT (happy path):
  User → DNS → Nearest Edge Node → Cached response ✅ (< 10ms)

Cache MISS:
  User → DNS → Nearest Edge Node
         Edge → Origin Server (fetches content)
         Edge stores content (with Cache-Control TTL)
         Edge → User ✅

Cache key: URL + (optional) query params, headers (e.g., Accept-Encoding)
```

---

## Data Model / Storage

```
Each Edge Node:
  - SSD cache: 10–50 TB (hot content)
  - Memory cache: 128–256 GB (hottest content)

Cache entry:
  key:         "https://example.com/image.jpg"
  value:       binary content bytes
  headers:     Content-Type, ETag, Last-Modified
  cached_at:   timestamp
  ttl:         86400 (from Cache-Control: max-age=86400)
  size:        204800 bytes

Eviction: LRU (least recently used)
  - Remove least recently accessed items when cache is full
```

---

## High-Level Architecture

```
                    ┌─────────────────────────────┐
                    │         DNS (Anycast)        │
                    │  Routes user to nearest PoP  │
                    └────────────┬────────────────-┘
                                 │
          ┌──────────────────────┼──────────────────────┐
          │                      │                      │
   ┌──────▼──────┐        ┌──────▼──────┐        ┌──────▼──────┐
   │  Edge PoP   │        │  Edge PoP   │        │  Edge PoP   │
   │  Tokyo      │        │  New York   │        │  London     │
   │             │        │             │        │             │
   │ [L1: RAM]   │        │ [L1: RAM]   │        │ [L1: RAM]   │
   │ [L2: SSD]   │        │ [L2: SSD]   │        │ [L2: SSD]   │
   └──────┬──────┘        └──────┬──────┘        └──────┬──────┘
          │ cache miss            │ cache miss            │ cache miss
          └──────────────────────▼──────────────────────-┘
                                 │
                    ┌────────────▼────────────┐
                    │    Regional Cache        │
                    │  (mid-tier, larger)      │
                    └────────────┬────────────┘
                                 │ cache miss
                    ┌────────────▼────────────┐
                    │     Origin Server        │
                    │   (your web server)      │
                    └─────────────────────────┘
```

### Multi-Tier Caching
```
L1 - Edge RAM cache:    Hottest ~1% of content, < 1ms
L2 - Edge SSD cache:    Hot ~10% of content, < 5ms
L3 - Regional cache:    Warm content, < 20ms (avoids origin)
Origin:                 All content, < 100ms (last resort)

This reduces origin load by 95%+
```

---

## DNS-Based Routing (Anycast)

```
Anycast: Same IP address advertised from multiple locations.
Network automatically routes to nearest location.

User in Tokyo types: cdn.example.com
DNS resolves to: 104.16.0.1 (same IP worldwide)
Network routes: Tokyo user → Tokyo edge node ✅
                NY user    → NY edge node ✅
                (same IP, different physical server)
```

---

## Cache Invalidation

```
When you deploy new CSS/JS:

Option 1 — URL versioning (recommended):
  /static/app.v2.css   ← change the filename
  Old URL cached, new URL fetches fresh. Simple!

Option 2 — Cache purge API:
  POST /cdn/purge
  Body: { "urls": ["https://cdn.example.com/image.jpg"] }
  CDN invalidates across all edge nodes within seconds.

Option 3 — TTL expiry:
  Set short TTL (e.g., 5 minutes) for frequently changed content.
  Con: Higher origin load.

Cache-Control headers:
  Cache-Control: max-age=31536000  ← 1 year (for versioned assets)
  Cache-Control: no-cache          ← always revalidate
  Cache-Control: private           ← don't cache (user-specific content)
```

---

## SSL Termination

```
CDN handles SSL (HTTPS) at the edge:

User → [HTTPS] → Edge Node (decrypts SSL)
Edge → [HTTP or HTTPS] → Origin (internal network)

Benefits:
  - SSL handshake happens near user (low latency)
  - Origin doesn't need to handle SSL overhead
  - Edge has powerful hardware for crypto
  - Can serve HTTP/2 and HTTP/3 to clients

Certificate management:
  - CDN manages wildcard certs (*.example.com)
  - Auto-renewal via Let's Encrypt or commercial CA
  - Custom certs uploaded by customer
```

---

## DDoS Protection

```
CDN as DDoS shield:

Attack: 10 million requests/second to your server

Without CDN:
  All requests reach origin → server overwhelmed → outage 💥

With CDN:
  1. CDN absorbs traffic (100M requests/sec capacity)
  2. Cache HITs served without touching origin
  3. Rate limiting per IP at edge
  4. Anomaly detection → block malicious IPs
  5. Only legitimate traffic reaches origin

Cloudflare handles 100M+ requests/second across their network.
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Routing | DNS Anycast | Automatic geographic routing |
| Cache model | Pull (lazy) | Easy setup, caches only what's needed |
| Tiering | 3-tier (RAM → SSD → Origin) | Balance speed vs storage |
| SSL | Terminate at edge | Low latency, offload from origin |
| Invalidation | URL versioning + purge API | Instant + long TTL |

---

## Real-World Examples

| CDN | Known For |
|---|---|
| **Cloudflare** | DDoS protection, 250+ PoPs, free tier |
| **AWS CloudFront** | Deep AWS integration, Lambda@Edge |
| **Akamai** | Oldest CDN, enterprise focus |
| **Fastly** | Instant purge, VCL configuration |
| **Fastly** | Real-time analytics, streaming media |

---

*Difficulty: ⭐⭐⭐☆☆ Intermediate | Next: [Message Queue](message-queue.md)*
