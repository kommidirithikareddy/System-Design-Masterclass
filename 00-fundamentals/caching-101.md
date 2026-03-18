# Caching 101

## What is Caching?

**Caching** is storing copies of frequently accessed data in a fast-access storage layer (usually in-memory) so future requests can be served faster.

> Think of it like keeping your most-used books on your desk instead of walking to the library every time.

---

## Why Cache?

| Without Cache | With Cache |
|---|---|
| Every request hits the database | Frequent data served from memory |
| DB gets overwhelmed | DB load reduced by 90%+ |
| High latency (10–100ms per DB query) | Low latency (< 1ms from cache) |
| Expensive at scale | Cost-effective |

---

## Cache Hit vs Cache Miss

```
Request comes in
       │
       ▼
  ┌─────────┐
  │  Cache  │──── HIT ────▶ Return data immediately ✅ (< 1ms)
  └─────────┘
       │
      MISS
       │
       ▼
  ┌─────────┐
  │Database │──────────────▶ Return data, then store in cache
  └─────────┘
```

**Cache Hit Ratio** = Hits / (Hits + Misses)

A good system targets > 80% cache hit ratio.

---

## Caching Strategies

### 1. Cache-Aside (Lazy Loading) ⭐ Most Common

Application code manages the cache explicitly.

```
Read:
  1. Check cache
  2. If MISS → query DB → store result in cache → return
  3. If HIT → return cached data

Write:
  1. Write to DB
  2. Invalidate (delete) cache entry
```

**Pros:** Only caches what is actually requested. Cache failures don't break the app.
**Cons:** First request is always a cache miss (cold start).

---

### 2. Write-Through

Write to cache AND database simultaneously.

```
Write:
  1. Write to Cache
  2. Write to DB (synchronously)

Read:
  1. Always read from cache (data is always fresh)
```

**Pros:** Cache always has fresh data.
**Cons:** Write latency is higher. Cached data may never be read (wasted space).

---

### 3. Write-Behind (Write-Back)

Write to cache first, then async write to DB later.

```
Write:
  1. Write to Cache immediately (return to user)
  2. Async: Write to DB in background

Read:
  1. Read from cache
```

**Pros:** Very fast writes.
**Cons:** Risk of data loss if cache fails before writing to DB.

---

### 4. Read-Through

Cache sits in front of DB. App only talks to cache.

```
Read:
  1. App asks Cache
  2. If MISS → Cache fetches from DB, stores, and returns
  3. App never directly talks to DB
```

**Pros:** Simpler application code.
**Cons:** Cache library must support this pattern.

---

## Cache Eviction Policies

When cache is full, which data to remove?

| Policy | Description | Best For |
|---|---|---|
| **LRU** (Least Recently Used) | Remove the item accessed least recently | General purpose ⭐ |
| **LFU** (Least Frequently Used) | Remove the item accessed least often | Hot/cold access patterns |
| **FIFO** (First In, First Out) | Remove the oldest inserted item | Simple use cases |
| **TTL** (Time To Live) | Remove items after a set time period | Data that expires (sessions, tokens) |
| **Random** | Remove a random item | Simple, low overhead |

---

## Cache Invalidation

**The hardest problem in caching.**

> "There are only two hard things in Computer Science: cache invalidation and naming things." — Phil Karlton

### Strategies:

1. **TTL (Time-To-Live)**: Cache expires after X seconds
   - Simple but data may be stale for up to TTL duration

2. **Event-Based Invalidation**: Invalidate cache when data changes
   - More complex but always fresh

3. **Version Keys**: Append version to cache key
   - `user:123:v2` — change version when data changes

---

## Where to Cache?

### Client-Side Cache
Browser caches HTML, CSS, JS, images.
- HTTP headers control: `Cache-Control`, `ETag`, `Expires`

### CDN Cache
Cloudflare / AWS CloudFront caches static assets globally.
- Images, videos, CSS, JS served from edge locations

### Application Cache (In-Process)
Cache inside the application server's memory.
- Fastest access, but not shared across servers
- Good for: Config data, lookup tables

### Distributed Cache (Out-of-Process)
Shared cache across all application servers.
- **Redis** — most popular, supports rich data structures
- **Memcached** — simpler, pure key-value, very fast

---

## Redis — The Most Popular Cache

Redis (Remote Dictionary Server) is an in-memory data structure store.

### Key Features:
- Sub-millisecond latency
- Supports: Strings, Lists, Sets, Sorted Sets, Hashes, Streams
- Persistence options (RDB snapshots, AOF logs)
- Pub/Sub messaging
- Clustering for horizontal scaling

### Common Redis Use Cases:

| Use Case | Redis Feature |
|---|---|
| Session storage | String with TTL |
| Leaderboards | Sorted Sets |
| Rate limiting | Counters with TTL |
| Real-time feeds | Lists / Sorted Sets |
| Pub/Sub messaging | Pub/Sub |
| Distributed locking | SET NX with TTL |

---

## Cache Stampede (Thundering Herd)

**Problem:** Cache entry expires → thousands of requests simultaneously hit the DB.

```
Cache expires at T=0
  ├── Request 1 → MISS → hits DB
  ├── Request 2 → MISS → hits DB
  ├── Request 3 → MISS → hits DB
  └── ... 10,000 requests all hit DB at once 💥
```

### Solutions:

1. **Mutex / Lock**: Only one request fetches from DB; others wait
2. **Probabilistic Early Expiration**: Randomly refresh cache before it expires
3. **Background Refresh**: Refresh cache asynchronously before TTL ends

---

## Key Takeaways

- Cache is the **#1 performance optimization** in distributed systems
- Use **Cache-Aside** as your default strategy
- Use **LRU eviction** with a sensible **TTL**
- Use **Redis** for distributed caching
- Always plan for **cache invalidation** — stale data causes bugs
- Protect against **cache stampede** in high-traffic systems

---

*Previous: [Scalability Basics](scalability-basics.md) | Next: [Databases 101](databases-101.md)*
