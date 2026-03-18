# System Design: Rate Limiter

## Problem Statement

Design a rate limiter that controls the number of requests a client can make to an API in a given time window.

**Example:** Allow at most 100 requests per user per minute.

---

## Requirements

### Functional Requirements
- Limit the number of requests per client (by IP, user ID, or API key)
- Return HTTP 429 (Too Many Requests) when limit is exceeded
- Support different limits for different endpoints/users
- Support multiple time windows (per second, per minute, per hour)

### Non-Functional Requirements
- Very low latency (< 5ms overhead)
- Highly available (can't be a single point of failure)
- Accurate across distributed servers
- Fault tolerant (if limiter fails, should fail open or closed gracefully)

---

## Scale Estimation

```
Assumptions:
- 10 million active users
- Average 10 requests/user/minute
- Peak: 5x normal traffic

Request rate: 10M × 10 / 60 = ~1.6 million requests/second (peak: ~8M/s)
Each rate-limit check: 1 Redis call (~0.5ms)

Redis throughput needed: ~8 million ops/second
(Achievable with Redis Cluster)
```

---

## API Design

```
Every API request goes through the rate limiter as middleware.
No separate API — it's a filter/middleware layer.

Headers returned:
  X-RateLimit-Limit: 100         (max requests allowed)
  X-RateLimit-Remaining: 47      (requests left in window)
  X-RateLimit-Reset: 1699999999  (when window resets, Unix timestamp)
  Retry-After: 30                (seconds until retry, on 429)

Response on limit exceeded:
  HTTP 429 Too Many Requests
  Body: { "error": "Rate limit exceeded. Try again in 30 seconds." }
```

---

## Rate Limiting Algorithms

### 1. Token Bucket ⭐ Most Popular

```
┌──────────────────────────┐
│   Bucket (capacity: 10)  │
│   🪙🪙🪙🪙🪙🪙🪙🪙🪙🪙     │
│   Refill: +1 token/sec   │
└──────────────────────────┘

On each request:
  - If tokens > 0: consume 1 token, allow request ✅
  - If tokens = 0: reject request ❌

Burst allowed: Yes (up to bucket capacity)
```

**Pros:** Allows bursting. Smooth average rate.
**Cons:** Hard to enforce strict per-second limits.

**Used by:** AWS, Stripe, most APIs.

---

### 2. Leaking Bucket

```
┌─────────────────────────┐
│  Bucket (queue size: 10)│
│  Requests wait here     │
│  Processed at fixed rate│
│  (e.g., 5 req/sec)      │
└─────────────────────────┘

Requests enter the bucket.
Processed at a fixed rate (e.g., 5 per second).
If bucket is full, new requests are dropped.
```

**Pros:** Smooth output rate (no bursting).
**Cons:** Requests may wait; bursts are queued, not rejected.

**Used by:** Network traffic shaping, NGINX.

---

### 3. Fixed Window Counter

```
Window: [00:00 → 01:00]  Counter: 0
  Request at 00:10 → Counter: 1  ✅
  Request at 00:30 → Counter: 2  ✅
  ...
  Request at 00:59 → Counter: 100 ✅
  Request at 00:59 → Counter: 101 ❌ Rejected

New window [01:00 → 02:00] → Counter reset to 0
```

**Pros:** Simple to implement.
**Cons:** Boundary problem — user can burst 2x the limit across window boundaries.

```
Problem:
  Window 1 [00:00-01:00]: 100 requests at 00:59 ← all allowed
  Window 2 [01:00-02:00]: 100 requests at 01:01 ← all allowed
  
  Result: 200 requests in 2 seconds! 💥
```

---

### 4. Sliding Window Log

Keep a log of all request timestamps for each user.

```
On each request:
  1. Remove timestamps older than window_size
  2. Count remaining timestamps
  3. If count < limit: add timestamp, allow ✅
  4. If count >= limit: reject ❌
```

**Pros:** Very accurate.
**Cons:** High memory usage (store all timestamps).

---

### 5. Sliding Window Counter ⭐ Best Balance

Hybrid of fixed window + sliding window.

```
Current window requests + 
Previous window requests × overlap_percentage

Example (limit: 100/min):
  Previous window (59:00-60:00): 60 requests
  Current window  (60:00-61:00): 40 requests
  Current time: 60:30 (30 seconds into current window)
  
  Overlap: 50% of previous window overlaps
  Effective count: 40 + (60 × 0.5) = 70 requests ✅
```

**Pros:** Accurate, low memory, handles boundary problem.
**Cons:** Approximate (not 100% exact).

---

## Algorithm Comparison

| Algorithm | Accuracy | Memory | Burst Allowed | Complexity |
|---|---|---|---|---|
| Token Bucket | High | Low | ✅ Yes | Medium |
| Leaking Bucket | High | Low | ❌ No | Medium |
| Fixed Window | Medium | Very Low | ⚠️ At boundaries | Low |
| Sliding Window Log | Very High | High | ✅ No | Low |
| Sliding Window Counter | High | Low | ✅ Partial | Medium |

**Recommendation:** Use **Token Bucket** (flexibility) or **Sliding Window Counter** (accuracy + efficiency).

---

## High-Level Architecture

### Single Server (Simple)

```
Client ──▶ [Rate Limiter Middleware] ──▶ [API Server] ──▶ [Backend]
                      │
                      ▼
               [Redis Cache]
             (stores counters)
```

### Distributed (Production)

```
                 ┌──────────────┐
Client ─────────▶│ Load Balancer│
                 └──────┬───────┘
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
    [API Server 1] [API Server 2] [API Server 3]
          │             │             │
          └─────────────▼─────────────┘
                        │
               ┌────────▼────────┐
               │  Redis Cluster  │ ← Centralized counter store
               │ (rate limit     │
               │  counters)      │
               └─────────────────┘
```

Each server checks the **shared Redis** counter. Atomic Redis operations (`INCR`, `EXPIRE`) prevent race conditions.

---

## Redis Implementation

### Token Bucket in Redis (Lua Script)

```lua
-- Atomic Lua script for token bucket
local key = KEYS[1]         -- e.g., "ratelimit:user:123"
local capacity = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])  -- tokens per second
local now = tonumber(ARGV[3])

local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
local tokens = tonumber(bucket[1]) or capacity
local last_refill = tonumber(bucket[2]) or now

-- Refill tokens based on elapsed time
local elapsed = now - last_refill
tokens = math.min(capacity, tokens + elapsed * refill_rate)

if tokens >= 1 then
    tokens = tokens - 1
    redis.call('HMSET', key, 'tokens', tokens, 'last_refill', now)
    redis.call('EXPIRE', key, 3600)
    return 1  -- allowed
else
    return 0  -- rejected
end
```

### Fixed Window Counter (Simple)

```python
def is_allowed(user_id: str, limit: int, window_seconds: int) -> bool:
    key = f"ratelimit:{user_id}:{int(time.time() / window_seconds)}"
    count = redis.incr(key)
    if count == 1:
        redis.expire(key, window_seconds)
    return count <= limit
```

---

## Rate Limiting Rules

Different rules for different entities:

```yaml
rules:
  - endpoint: /api/login
    limit: 5
    window: 60s
    key: ip_address      # Prevent brute force

  - endpoint: /api/search
    limit: 100
    window: 60s
    key: user_id

  - endpoint: /api/messages
    limit: 1000
    window: 60s
    key: user_id

  - tier: free
    limit: 1000
    window: 1d
    key: api_key

  - tier: paid
    limit: 100000
    window: 1d
    key: api_key
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Algorithm | Token Bucket | Burst-friendly, widely used |
| Storage | Redis | Atomic ops, fast, TTL support |
| Fail behavior | Fail Open | Availability over strict limiting |
| Counter key | user_id + endpoint | Per-user, per-endpoint granularity |

### Fail Open vs Fail Closed

- **Fail Open**: If Redis is down, allow all requests (availability wins)
- **Fail Closed**: If Redis is down, block all requests (security wins)

Most APIs choose **fail open** to prevent outages from cascading.

---

## Real-World Examples

- **Stripe**: Token bucket, per API key, headers returned on every response
- **GitHub API**: 5,000 requests/hour for authenticated users
- **Twitter API**: Per-endpoint limits, 15-minute windows
- **NGINX**: `limit_req_zone` uses leaking bucket

---

*Difficulty: ⭐⭐☆☆☆ Beginner | Previous: [URL Shortener](url-shortener.md) | Next: [Key-Value Store](key-value-store.md)*
