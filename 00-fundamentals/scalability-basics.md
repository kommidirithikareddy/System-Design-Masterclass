# Scalability Basics

## What is Scalability?

**Scalability** is a system's ability to handle a growing amount of work by adding resources.

A scalable system can go from serving **100 users** to **100 million users** without a complete redesign.

---

## Types of Scaling

### Vertical Scaling (Scale Up)
Add more power to your existing machine — more CPU, RAM, or storage.

```
Before:          After:
┌──────────┐     ┌──────────────┐
│ Server   │     │ BIGGER Server│
│ 4 CPU    │ →   │ 32 CPU       │
│ 16 GB RAM│     │ 256 GB RAM   │
└──────────┘     └──────────────┘
```

**Pros:**
- Simple — no code changes
- No data consistency issues
- Good for databases

**Cons:**
- Has a hardware limit (you can't scale forever)
- Single point of failure
- Expensive at high specs
- Requires downtime to upgrade

---

### Horizontal Scaling (Scale Out)
Add more machines to your resource pool.

```
Before:          After:
┌──────────┐     ┌──────────┐ ┌──────────┐ ┌──────────┐
│ Server 1 │     │ Server 1 │ │ Server 2 │ │ Server 3 │
└──────────┘     └──────────┘ └──────────┘ └──────────┘
                       ↑ Load Balancer distributes traffic
```

**Pros:**
- No hardware limit — add as many servers as needed
- No single point of failure
- Cost-effective (commodity hardware)
- Can scale during high traffic, reduce during low traffic

**Cons:**
- More complex architecture
- Requires stateless services
- Data consistency becomes challenging

---

## Load Balancing

A **Load Balancer** sits in front of your servers and distributes incoming requests.

```
                    ┌─────────────┐
Users ─────────────▶│ Load        │──▶ Server 1
                    │ Balancer    │──▶ Server 2
                    └─────────────┘──▶ Server 3
```

### Load Balancing Algorithms

| Algorithm | How It Works | Best For |
|---|---|---|
| **Round Robin** | Requests go to each server in order | Equal server capacities |
| **Least Connections** | Route to server with fewest active connections | Long-lived connections |
| **IP Hash** | Same user always hits same server | Session-based apps |
| **Weighted Round Robin** | More powerful servers get more traffic | Mixed server capacities |
| **Random** | Pick a random server | Simple, uniform loads |

---

## Stateless vs Stateful Services

### Stateful (Hard to Scale)
Server remembers information between requests.

```
User Login → Server A (saves session)
Next Request → Must go to Server A (knows the session)
```

Problem: If Server A goes down, user's session is lost.

### Stateless (Easy to Scale)
Server treats each request independently. State is stored externally (DB, Cache).

```
User Login → Server A (saves session to Redis)
Next Request → Can go to Server B (reads session from Redis)
```

✅ Any server can handle any request — easy to add/remove servers.

---

## Database Scaling Strategies

### Read Replicas
One master database handles writes. Multiple replicas handle reads.

```
Writes ──▶ [Master DB] ──replicates──▶ [Replica 1]
                                  ──▶ [Replica 2]
Reads  ──▶ [Replica 1 or 2]
```

### Database Sharding
Split data across multiple databases based on a **shard key**.

```
Users A–M ──▶ [DB Shard 1]
Users N–Z ──▶ [DB Shard 2]
```

**Sharding strategies:**
- **Range-based**: Shard by value range (userId 1–1M → Shard 1)
- **Hash-based**: Shard by hash of key (userId % num_shards)
- **Geographic**: Shard by user location (US → Shard 1, EU → Shard 2)

---

## Caching for Scale

Caching reduces database load by storing frequently accessed data in fast memory.

```
Request ──▶ Cache HIT  ──▶ Return data instantly (< 1ms)
        ──▶ Cache MISS ──▶ Query DB ──▶ Store in cache ──▶ Return data
```

**Cache hit ratio** = (Cache Hits) / (Total Requests)
- Good: > 80%
- Excellent: > 95%

---

## CDN (Content Delivery Network)

Distribute static assets (images, videos, CSS, JS) to servers geographically close to users.

```
User in Tokyo   ──▶ CDN Node Tokyo   (fast ✅)
User in London  ──▶ CDN Node London  (fast ✅)
User in NY      ──▶ CDN Node NY      (fast ✅)
                    (instead of all going to one origin server)
```

**Examples:** Cloudflare, AWS CloudFront, Akamai, Fastly

---

## Microservices vs Monolith

### Monolith
All features in one deployable unit.
- ✅ Simple to develop and deploy
- ❌ Hard to scale individual components
- ❌ One bug can crash everything

### Microservices
Each feature is an independent service.
- ✅ Scale only what needs scaling
- ✅ Independent deployments
- ❌ Complex infrastructure
- ❌ Network latency between services

---

## Performance Metrics to Track

| Metric | Good Target | Description |
|---|---|---|
| **Latency (p99)** | < 200ms | 99% of requests complete within this time |
| **Throughput** | Depends on app | Requests per second handled |
| **Error Rate** | < 0.1% | Percentage of failed requests |
| **CPU Usage** | < 70% sustained | Leave headroom for spikes |
| **Memory Usage** | < 80% | Prevent OOM crashes |

---

## Key Takeaways

- **Vertical scaling** is simple but limited; **horizontal scaling** is complex but unlimited
- Always design for **stateless** services to enable easy horizontal scaling
- Use **caching** aggressively to reduce database load
- Use **CDNs** for static content to reduce latency globally
- **Sharding** splits your database; **replication** copies it

---

*Previous: [CAP Theorem](cap-theorem.md) | Next: [Caching 101](caching-101.md)*
