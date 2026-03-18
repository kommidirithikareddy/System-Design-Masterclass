# Databases 101

## What is a Database?

A **database** is an organized collection of structured data, stored and accessed electronically. The right database choice can make or break your system's performance, scalability, and reliability.

---

## SQL vs NoSQL — The Big Decision

### SQL (Relational Databases)

Data is stored in **tables** with rows and columns. Relationships between tables are defined with foreign keys.

```
Users Table:             Orders Table:
┌────┬──────────┐        ┌────┬─────────┬────────┐
│ id │ username │        │ id │ user_id │ amount │
├────┼──────────┤        ├────┼─────────┼────────┤
│  1 │ alice    │        │  1 │       1 │  50.00 │
│  2 │ bob      │        │  2 │       1 │  20.00 │
└────┴──────────┘        └────┴─────────┴────────┘
                         user_id references Users.id
```

**Examples:** PostgreSQL, MySQL, SQLite, Oracle, SQL Server

**Best For:**
- Financial systems (banking, payments)
- E-commerce (orders, inventory)
- Any data with clear relationships
- When ACID compliance is required

**ACID Properties:**
- **A**tomicity — All operations succeed or all fail
- **C**onsistency — Data is always valid
- **I**solation — Transactions don't interfere with each other
- **D**urability — Committed data is never lost

---

### NoSQL (Non-Relational Databases)

Data is stored in flexible formats: documents, key-value pairs, graphs, or columns.

**Examples:** MongoDB, Cassandra, DynamoDB, Redis, Neo4j

**Best For:**
- High-volume, high-velocity data
- Unstructured or semi-structured data
- When schema changes frequently
- Horizontal scalability requirements

---

## Types of NoSQL Databases

### 1. Document Stores
Data stored as JSON/BSON documents.

```json
{
  "userId": "u123",
  "name": "Alice",
  "address": {
    "city": "San Francisco",
    "zip": "94102"
  },
  "tags": ["premium", "verified"]
}
```

**Examples:** MongoDB, CouchDB, Firestore
**Use cases:** User profiles, product catalogs, content management

---

### 2. Key-Value Stores
Simple key → value lookup. Extremely fast.

```
"session:abc123" → { userId: 1, expiry: ... }
"rate:user:1"    → 42
"user:1:profile" → { name: "Alice", ... }
```

**Examples:** Redis, DynamoDB, Memcached
**Use cases:** Sessions, caching, rate limiting, shopping carts

---

### 3. Wide-Column Stores
Data stored in rows and dynamic columns. Optimized for large-scale writes.

```
Row Key: "user:alice"
  Columns: { name: "Alice", email: "a@b.com", last_login: "..." }

Row Key: "user:bob"
  Columns: { name: "Bob", phone: "555-1234" }  ← different columns!
```

**Examples:** Apache Cassandra, HBase, Google Bigtable
**Use cases:** Time-series data, IoT data, write-heavy workloads, analytics

---

### 4. Graph Databases
Data stored as nodes and edges (relationships).

```
(Alice) ──[FOLLOWS]──▶ (Bob)
(Alice) ──[LIKES]────▶ (Post#1)
(Bob)   ──[CREATED]──▶ (Post#1)
```

**Examples:** Neo4j, Amazon Neptune, ArangoDB
**Use cases:** Social networks, recommendation engines, fraud detection

---

## Choosing the Right Database

```
Start Here
    │
    ├── Need ACID transactions? ──YES──▶ PostgreSQL / MySQL
    │
    ├── Need full-text search? ──YES──▶ Elasticsearch
    │
    ├── Graph/relationship data? ──YES──▶ Neo4j
    │
    ├── Time-series / IoT? ──YES──▶ InfluxDB / TimescaleDB
    │
    ├── High-speed caching? ──YES──▶ Redis / Memcached
    │
    ├── Flexible schema + documents? ──YES──▶ MongoDB
    │
    └── Massive write scale? ──YES──▶ Cassandra / DynamoDB
```

---

## Database Indexing

An **index** is a data structure that speeds up data retrieval at the cost of extra storage and slower writes.

```
Without Index: Scan all 1 million rows to find user "alice" → Slow 🐌
With Index:    Jump directly to "alice" in the index → Fast ⚡
```

### Types of Indexes

| Type | Description | Use Case |
|---|---|---|
| **B-Tree** | Default index type, balanced tree | Equality and range queries |
| **Hash** | Maps keys to values directly | Exact equality only |
| **Composite** | Index on multiple columns | Multi-column WHERE clauses |
| **Full-Text** | Tokenizes text for search | Search functionality |
| **Partial** | Index only a subset of rows | WHERE conditions on indexed rows |

**Rule:** Add indexes on columns used in WHERE, JOIN, and ORDER BY clauses.

**Warning:** Too many indexes slow down writes (every write must update all indexes).

---

## Database Replication

Replication copies data from one database server to others.

```
                ┌─────────────┐
Writes ────────▶│  Primary    │
                │  (Master)   │
                └──────┬──────┘
                       │ replicates
              ┌────────┴────────┐
              ▼                 ▼
        ┌──────────┐      ┌──────────┐
Reads ─▶│ Replica 1│      │ Replica 2│◀─ Reads
        └──────────┘      └──────────┘
```

**Benefits:**
- Read scaling (distribute reads across replicas)
- High availability (failover if primary fails)
- Disaster recovery

**Types:**
- **Synchronous**: Primary waits for replica to confirm write (strong consistency, slower)
- **Asynchronous**: Primary doesn't wait (faster, but replica may lag)

---

## Database Sharding

Sharding splits data across multiple database instances.

```
Total Users: 100 Million

Shard 1: Users 1 – 25M        (DB Server 1)
Shard 2: Users 25M – 50M      (DB Server 2)
Shard 3: Users 50M – 75M      (DB Server 3)
Shard 4: Users 75M – 100M     (DB Server 4)
```

**Sharding Strategies:**

| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Range** | Shard by value range | Simple queries | Uneven distribution (hot shards) |
| **Hash** | Shard by hash(key) % N | Even distribution | Range queries are hard |
| **Geographic** | Shard by location | Low latency per region | Complex routing |
| **Directory** | Lookup table for shard mapping | Flexible | Lookup table is a bottleneck |

---

## SQL vs NoSQL — Quick Reference

| Factor | SQL | NoSQL |
|---|---|---|
| **Schema** | Fixed, structured | Flexible, dynamic |
| **Scaling** | Vertical (mainly) | Horizontal (easy) |
| **Transactions** | Full ACID | Limited (BASE) |
| **Query Language** | SQL (standardized) | Varies per DB |
| **Consistency** | Strong | Eventual (usually) |
| **Best For** | Complex queries, relations | Speed, scale, flexibility |
| **Examples** | PostgreSQL, MySQL | MongoDB, Cassandra, Redis |

---

## Key Takeaways

- Use **SQL** when data is structured and relationships matter
- Use **NoSQL** when you need flexibility and horizontal scale
- **Index** your query columns, but don't over-index
- Use **replication** for read scaling and high availability
- Use **sharding** when a single DB can't hold all your data
- Most large systems use **multiple databases** for different purposes

---

*Previous: [Caching 101](caching-101.md) | Back to [Fundamentals](.)*
