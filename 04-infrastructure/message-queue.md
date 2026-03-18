# System Design: Distributed Message Queue (like Kafka)

## Problem Statement

Design a distributed message queue like Apache Kafka that:
- Accepts messages from producers
- Delivers messages to consumers
- Guarantees at-least-once delivery
- Supports millions of messages per second
- Retains messages for replay

---

## Requirements

### Functional Requirements
- Producers publish messages to topics
- Consumers read messages from topics
- Consumer groups: multiple consumers share a topic's load
- Message retention: keep messages for N days (replay support)
- Ordering: messages in a partition are ordered

### Non-Functional Requirements
- High throughput: millions of messages/second
- Low latency: < 10ms end-to-end
- Durability: messages persisted to disk, replicated
- Scalability: add brokers without downtime
- At-least-once delivery guarantee

---

## Scale Estimation

```
Messages per second: 1 million/sec
Average message size: 1 KB

Throughput: 1M × 1 KB = 1 GB/sec write
Retention: 7 days
Storage: 1 GB/sec × 86400 × 7 = ~604 TB

With replication factor 3: ~1.8 PB total
(Spread across many broker nodes)
```

---

## Core Concepts

### Topics, Partitions, and Offsets

```
Topic: "user-events"
  │
  ├── Partition 0:  [msg0] [msg1] [msg2] [msg3] ...
  │                  ↑                           ↑
  │               offset=0                  offset=3 (latest)
  │
  ├── Partition 1:  [msg0] [msg1] [msg2] ...
  │
  └── Partition 2:  [msg0] [msg1] ...

- Topic: logical channel for a category of messages
- Partition: ordered, immutable sequence of messages
- Offset: position of a message within a partition (monotonically increasing)
- Messages are appended at the end (like a log file)
```

### Producers

```
Producer sends message to a partition:
  - Default: hash(message_key) % num_partitions
  - Messages with same key always go to same partition
  - This ensures ordering for messages with the same key

Example:
  Key = "user:123" → always goes to Partition 1
  All events for user 123 are ordered ✅
```

### Consumer Groups

```
Topic: "orders" (3 partitions)
Consumer Group: "shipping-service" (3 consumers)

  Partition 0 ──────────────▶ Consumer A
  Partition 1 ──────────────▶ Consumer B
  Partition 2 ──────────────▶ Consumer C

Each partition assigned to exactly ONE consumer in the group.
Adding consumers to group → rebalance (reassign partitions).
More partitions = more parallelism.

Multiple groups can read the same topic independently:
  Group "shipping" reads from offset 100
  Group "analytics" reads from offset 80 (same topic, independent)
```

---

## Data Model / Storage

```
On-disk storage (each broker):

/kafka/data/
  user-events-partition-0/
    00000000000000000000.log   ← segment file (messages appended here)
    00000000000000000000.index ← offset → file position index
    00000000000001000000.log   ← new segment after rotation
  user-events-partition-1/
    ...

Message format in .log file:
  [offset][timestamp][key_length][key][value_length][value][headers]

Why files and not a database?
  - Sequential disk writes are very fast (~500 MB/sec)
  - No random seeks needed (append-only)
  - OS page cache does most of the work
  - sendfile() syscall: zero-copy from disk to network
```

---

## High-Level Architecture

```
Producers                 Kafka Cluster              Consumers
                          ┌─────────────────┐
Producer A ──────────────▶│ Broker 1        │
                          │ Partition 0 (L) │──────▶ Consumer Group A
Producer B ──────────────▶│ Partition 3 (R) │         (shipping svc)
                          ├─────────────────┤
Producer C ──────────────▶│ Broker 2        │──────▶ Consumer Group B
                          │ Partition 1 (L) │         (analytics svc)
                          │ Partition 0 (R) │
                          ├─────────────────┤
                          │ Broker 3        │──────▶ Consumer Group C
                          │ Partition 2 (L) │         (notifications)
                          │ Partition 1 (R) │
                          └────────┬────────┘
                                   │
                            ┌──────▼──────┐
                            │  ZooKeeper  │
                            │(or KRaft)   │
                            │ - Leader    │
                            │   election  │
                            │ - Metadata  │
                            └─────────────┘

L = Leader partition (handles reads + writes)
R = Replica partition (passive copy)
```

---

## Replication

```
Each partition has 1 leader + N replicas (typically N=2, so 3 total).

Replication factor = 3:
  Partition 0:
    Leader:   Broker 1  ← producers write here
    Replica:  Broker 2  ← copies from leader
    Replica:  Broker 3  ← copies from leader

ISR (In-Sync Replicas):
  Set of replicas that are caught up with the leader.
  
  acks=all: producer waits for ALL ISR replicas to acknowledge.
    → Strongest durability (no data loss even if leader fails)
    → Slower (waits for multiple acks)
  
  acks=1: producer waits for leader only.
    → Faster, but data lost if leader fails before replicas sync
  
  acks=0: fire and forget.
    → Fastest, but no durability guarantee

Broker failure:
  Leader fails → ZooKeeper detects → elects new leader from ISR
  Clients reconnect to new leader automatically
```

---

## Producer Flow

```
Producer publishes message:

1. Producer.send({ topic: "orders", key: "order_123", value: {...} })
2. Partitioner: hash("order_123") % 3 = Partition 1
3. Producer batch buffer: accumulate messages (linger.ms = 5ms)
4. Send batch to Broker 2 (leader of Partition 1)
5. Broker writes to local disk (segment file)
6. Broker replicates to followers (Broker 1, Broker 3)
7. Broker sends ACK back to producer
8. Producer records message as committed

Batching optimization:
  Producer accumulates messages for 5ms before sending.
  Sends one large network request instead of many small ones.
  Compression (gzip, snappy, lz4) applied to batches.
  Throughput: 10x-100x improvement vs message-by-message.
```

---

## Consumer Flow

```
Consumer reads messages:

1. Consumer joins consumer group "shipping-service"
2. Group coordinator assigns Partition 2 to this consumer
3. Consumer fetches messages from offset 150:
   GET /partition/2?offset=150&max_bytes=1MB
4. Broker responds with batch of messages (150-300)
5. Consumer processes messages
6. Consumer commits offset 300 to Kafka
   (so if it restarts, it resumes from 300, not 150)

At-least-once delivery:
  Consumer crashes after processing but before committing offset.
  On restart → consumer re-reads from last committed offset (150).
  Messages 150-300 are processed again → duplicates possible!
  
  Consumer must be idempotent (handle duplicate messages).
  Or use exactly-once semantics (more complex, transactional).

Exactly-once (Kafka 0.11+):
  Producers use transactions to write atomically.
  Consumers use read_committed isolation.
  More overhead but true exactly-once.
```

---

## Consumer Lag & Backpressure

```
Consumer lag = latest offset - consumer's current offset

Healthy:   lag ≈ 0       (consumer keeping up)
Warning:   lag growing   (consumer falling behind)
Critical:  lag = millions (consumer way behind, data may expire before processed)

Monitoring: Kafka's consumer group lag metrics
Alerts: PagerDuty if lag > 100,000 messages

Solutions for high lag:
  1. Add more consumers to the group (up to num_partitions)
  2. Increase num_partitions (allows more parallelism)
  3. Optimize consumer processing speed
  4. Scale consumer service horizontally
```

---

## Log Compaction

```
Normal retention: delete messages older than 7 days.

Log compaction: for changelog topics, keep ONLY the latest message per key.

Example (user preferences topic):
  offset 1: key="user:1" value={ theme: "dark" }
  offset 5: key="user:1" value={ theme: "light" }  ← overrides offset 1
  offset 9: key="user:1" value={ theme: "solarized" }  ← overrides offset 5

After compaction:
  Only keeps: key="user:1" value={ theme: "solarized" }

Use case: Database changelogs, event sourcing, keeping latest state per entity
```

---

## API Design

```
Producer API:
  producer.send(topic, key, value, headers)
  producer.flush()  // ensure all buffered messages sent
  producer.close()

Consumer API:
  consumer.subscribe(["orders", "payments"])
  records = consumer.poll(timeout=100ms)  // fetch available messages
  for record in records:
      process(record.value)
  consumer.commitSync()   // synchronous commit
  consumer.commitAsync()  // async commit (faster)

Admin API:
  admin.createTopic(name, numPartitions=12, replicationFactor=3)
  admin.listTopics()
  admin.deleteRecords(topic, partition, offset)
```

---

## Kafka vs Alternatives

| Feature | Kafka | RabbitMQ | AWS SQS | Redis Streams |
|---|---|---|---|---|
| **Throughput** | Very High (M/sec) | High | High | Medium |
| **Retention** | Days/weeks | Until consumed | 14 days max | Configurable |
| **Replay** | ✅ Yes | ❌ No | ❌ No | ✅ Yes |
| **Ordering** | Per-partition | Per-queue | ❌ No | Per-stream |
| **Use case** | Event streaming | Task queues | Simple queues | Real-time |

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Storage | Sequential log files | Max write throughput, zero-copy reads |
| Ordering | Per-partition | Scalable + ordered for same key |
| Delivery | At-least-once | Simpler than exactly-once, predictable |
| Replication | ISR-based | Configurable durability vs latency |
| Consumer model | Pull | Consumer controls pace, no overwhelming |

---

*Difficulty: ⭐⭐⭐⭐☆ Advanced | Previous: [CDN](cdn.md) | Next: [API Gateway](api-gateway.md)*
