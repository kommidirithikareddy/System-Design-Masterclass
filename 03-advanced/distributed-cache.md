# System Design: Distributed Cache (like Redis Cluster)

## Problem Statement

Design a distributed caching system that:
- Stores key-value pairs in memory
- Scales horizontally across multiple nodes
- Handles node failures gracefully
- Supports TTL (expiry) on keys

---

## Requirements

### Functional Requirements
- `get(key)` → value
- `set(key, value, ttl)`
- `delete(key)`
- TTL-based automatic expiry

### Non-Functional Requirements
- < 1ms read/write latency
- High availability (no single point of failure)
- Horizontal scalability
- Consistent hashing for key distribution

---

## Architecture

```
Client SDK
    │
    ▼
Consistent Hash Ring → determine which cache node
    │
    ├──▶ Cache Node 1 (Redis)
    ├──▶ Cache Node 2 (Redis)
    └──▶ Cache Node 3 (Redis)

Each node:
  - Primary: handles reads and writes
  - Replica: hot standby (automatic failover)

Replication:
  Primary ──replicates──▶ Replica (async)
  On primary failure → replica promoted automatically
```

---

## Key Distribution (Consistent Hashing)

```
Without consistent hashing:
  node = hash(key) % 3
  Adding a 4th node: node = hash(key) % 4
  → Almost all keys must move! 💥

With consistent hashing:
  - Nodes placed on a virtual ring (0 to 2^32)
  - Key hashed → find next node clockwise
  - Adding node: only ~25% of keys move

Virtual nodes (vnodes):
  Each physical node = 150 virtual positions on ring
  Ensures even distribution even if nodes have different capacities
```

---

## Cache Eviction

```
When memory is full, which keys to evict?

Redis eviction policies:
  - allkeys-lru:     evict least recently used from ALL keys
  - volatile-lru:    evict LRU only from keys WITH expiry
  - allkeys-lfu:     evict least frequently used (Redis 4.0+)
  - allkeys-random:  evict random key
  - noeviction:      return error on write (never evict)

Recommended: allkeys-lru for general caching
```

---

## Trade-offs

| Aspect | Choice | Reason |
|---|---|---|
| Distribution | Consistent hashing | Minimal reshuffling on node changes |
| Replication | Async primary-replica | Low latency writes |
| Eviction | LRU | Good general-purpose strategy |
| Persistence | AOF + RDB snapshots | Balance between durability and performance |

---

*Difficulty: ⭐⭐⭐☆☆ Intermediate*
