# System Design: Key-Value Store (like DynamoDB / Redis)

## Problem Statement

Design a distributed key-value store that supports:
- `put(key, value)` — Store a value
- `get(key)` → value — Retrieve a value
- `delete(key)` — Remove a key

Think: a simplified version of Amazon DynamoDB, Redis, or Apache Cassandra.

---

## Requirements

### Functional Requirements
- `put(key, value)` — store data
- `get(key)` — retrieve data
- `delete(key)` — remove data
- Keys and values are arbitrary byte arrays
- Values up to 10 MB in size

### Non-Functional Requirements
- High availability (99.99%)
- Low latency (< 10ms for reads and writes)
- Highly scalable (petabytes of data)
- Tunable consistency (strong vs eventual)
- Fault tolerant (survives node failures)

---

## Scale Estimation

```
Assumptions:
- 1 billion daily active users
- 10 reads + 2 writes per user per day

Read QPS:  1B × 10 / 86400 = ~115,000 reads/sec
Write QPS: 1B × 2 / 86400  = ~23,000 writes/sec

Storage (1 year):
  23,000 writes/sec × 86400s × 365 = ~726 billion writes
  Average record size: 1 KB
  Total: ~726 TB/year
```

---

## API Design

```
# Store a value
PUT /kv/{key}
Body: raw bytes (value)
Headers: X-TTL: 3600   (optional TTL in seconds)
Response: 200 OK

# Retrieve a value
GET /kv/{key}
Response: 200 OK, Body: raw bytes
          404 Not Found (key doesn't exist or expired)

# Delete a key
DELETE /kv/{key}
Response: 200 OK

# Batch operations (optional)
POST /kv/batch
Body: [{ op: "get", key: "k1" }, { op: "put", key: "k2", value: "v2" }]
```

---

## Core Components

### 1. Data Partitioning (Consistent Hashing)

How do we decide which server stores which keys?

**Naive approach — Modulo Hashing:**
```
server = hash(key) % num_servers

Problem: Adding/removing a server requires re-distributing almost ALL keys!
  3 servers: key A → server 1
  4 servers: key A → server 3  (different server!)
```

**Solution — Consistent Hashing:**

```
Imagine servers and keys placed on a ring (0 to 2^32).

      0
   ╭──┴──╮
   │  K1 │  Server A
 S3│     │SA
   │  K2 │  Server B
   │     │SB
   ╰──┬──╯
  K3  S2 (Server C)

Each key is assigned to the next server clockwise on the ring.
Adding/removing a server only moves a small fraction of keys.
```

**Virtual Nodes:** Each physical server is represented by multiple points on the ring (virtual nodes). Ensures even distribution even with heterogeneous servers.

---

### 2. Data Replication

Each key-value pair is replicated across N servers (usually N=3).

```
For key K:
  Primary node: Server A
  Replica 1:    Server B (next clockwise)
  Replica 2:    Server C (next clockwise after B)

Any of A, B, or C can serve reads.
All of A, B, C must acknowledge writes (for strong consistency).
```

**Replication Factor (N):** Typically 3. Survives 2 node failures.

---

### 3. Consistency: Quorum

**W** = minimum writes to acknowledge (write quorum)
**R** = minimum reads to consult (read quorum)
**N** = replication factor

```
Rule: W + R > N guarantees strong consistency

Typical N=3 configurations:
  Strong consistency:  W=2, R=2   (W+R=4 > 3)
  Write-optimized:     W=1, R=3   (fast writes, slow reads)
  Read-optimized:      W=3, R=1   (slow writes, fast reads)
  Eventual consistency:W=1, R=1   (fastest, may read stale data)
```

---

### 4. Conflict Resolution

When two nodes have different values for the same key (network partition + writes to both):

**Vector Clocks:**
```
Each update carries a vector clock: { server: version }

Server A writes: { value: "v1", clock: {A:1} }
Server B writes: { value: "v2", clock: {B:1} }

On reconciliation:
  {A:1} and {B:1} — neither is ancestor of other → CONFLICT
  Let client resolve, or use "last write wins" (LWW)
```

**Last Write Wins (LWW):** Simpler — keep the value with the latest timestamp. Risk of data loss if clocks drift.

---

### 5. Storage Engine

What data structure stores key-value pairs on disk?

**LSM Tree (Log-Structured Merge Tree) — used by Cassandra, RocksDB:**

```
Write path (fast writes):
  1. Write to in-memory buffer (Memtable)
  2. When Memtable is full → flush to disk as SSTable (immutable)
  3. Background compaction merges SSTables periodically

Read path:
  1. Check Memtable (most recent)
  2. Check Bloom Filter (is key in this SSTable?)
  3. Check SSTables from newest to oldest
```

```
Memtable (RAM)
     │ flush when full
     ▼
SSTable L0 (disk) ──┐
SSTable L1 (disk)   │ compaction
SSTable L2 (disk) ──┘ (merge + sort)
```

**B-Tree — used by MySQL, PostgreSQL, LMDB:**
- Better read performance
- Slower writes (in-place updates)
- More suitable for read-heavy workloads

---

## High-Level Architecture

```
                    ┌──────────────┐
Client ────────────▶│ Load Balancer│
                    └──────┬───────┘
                           │
               ┌───────────▼───────────┐
               │  Coordinator Node     │
               │  - Routes requests    │
               │  - Manages quorum     │
               └────┬──────┬──────┬───┘
                    │      │      │
              ┌─────▼──┐ ┌─▼────┐ ┌▼─────┐
              │Node A  │ │Node B│ │Node C│
              │(Shard1)│ │(Sh2) │ │(Sh3) │
              │        │ │      │ │      │
              │[Memory]│ │[Mem] │ │[Mem] │
              │[SSTable│ │[SST] │ │[SST] │
              └────────┘ └──────┘ └──────┘
```

---

## Handling Failures

### Node Failure Detection — Gossip Protocol

Each node periodically shares its status with a few random nodes. Information propagates like gossip — eventually all nodes know who is up or down.

```
Node A tells Node B: "Node C is up, Node D is down"
Node B tells Node E: "Node A is up, Node C is up, Node D is down"
...eventually all nodes know Node D is down
```

### Hinted Handoff

If the target node is down during a write, a healthy node temporarily stores the data with a "hint":
```
"This data belongs to Node D. Deliver it when Node D comes back online."
```

When Node D recovers, the hinted node delivers the data.

### Anti-Entropy (Merkle Trees)

To detect and fix inconsistencies between replicas, use **Merkle trees**:

```
Build a hash tree over all key-value pairs.
Compare root hashes of two nodes:
  - Same hash → data is consistent ✅
  - Different → traverse tree to find which keys differ → sync only those keys
```

---

## Trade-offs & Tuning

| Use Case | W | R | N | Result |
|---|---|---|---|---|
| Banking / financial | 3 | 3 | 3 | Strong consistency |
| Social media cache | 1 | 1 | 3 | High availability |
| Session storage | 1 | 2 | 3 | Balanced |
| Shopping cart | 2 | 2 | 3 | Good balance |

---

## Real-World Examples

| System | Type | Key Design Decisions |
|---|---|---|
| **DynamoDB** | Key-Value | Consistent hashing, quorum, LSM |
| **Cassandra** | Wide-column | Gossip, tunable consistency, LSM |
| **Redis** | In-memory KV | Single-threaded, persistence optional |
| **Riak** | Distributed KV | Vector clocks, eventual consistency |
| **etcd** | Strongly consistent KV | Raft consensus, used in Kubernetes |

---

*Difficulty: ⭐⭐⭐☆☆ Intermediate | Previous: [Rate Limiter](rate-limiter.md) | Next: [Pastebin](pastebin.md)*
