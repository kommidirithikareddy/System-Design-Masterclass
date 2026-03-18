# CAP Theorem

## What is the CAP Theorem?

The **CAP Theorem** (also called Brewer's Theorem) states that a distributed system can only guarantee **two out of three** properties simultaneously:

- **C** — Consistency
- **A** — Availability
- **P** — Partition Tolerance

---

## Breaking Down Each Property

### C — Consistency
Every read receives the **most recent write** or an error.
> All nodes see the same data at the same time.

### A — Availability
Every request receives a **response** (not necessarily the latest data), without guarantee it's the most recent.
> The system is always operational.

### P — Partition Tolerance
The system **continues to operate** even when network messages are dropped or delayed between nodes.
> The system works even if parts of it can't talk to each other.

---

## The Triangle

```
           Consistency (C)
               /\
              /  \
             /    \
            /  CP  \
           /        \
          /          \
         /    CA  AP  \
        /______________\
Availability (A)    Partition (P)
```

---

## The Hard Truth

**In any real distributed system, network partitions WILL happen.**

This means you must always choose **P** (Partition Tolerance). The real trade-off is:

> **CP vs AP** — Do you sacrifice Availability or Consistency when a partition occurs?

---

## CP Systems (Consistency + Partition Tolerance)

When a partition happens, the system **refuses to respond** rather than return stale/inconsistent data.

**Examples:**
- HBase
- Zookeeper
- MongoDB (in certain configs)
- Redis (in cluster mode)

**Use when:** Banking, financial transactions, inventory systems — where incorrect data is worse than no data.

---

## AP Systems (Availability + Partition Tolerance)

When a partition happens, the system **keeps responding** but data may be stale or inconsistent.

**Examples:**
- Cassandra
- DynamoDB
- CouchDB
- DNS

**Use when:** Social media feeds, product catalogs, shopping carts — where uptime matters more than perfect accuracy.

---

## CA Systems (Consistency + Availability)

Only possible in systems with **no partitions** (single-node systems). Not practical for distributed systems.

**Examples:**
- Traditional RDBMS (MySQL, PostgreSQL) — on a single node

---

## Real-World Examples

| System | Type | Reasoning |
|---|---|---|
| **ATM / Banking** | CP | Can't show wrong balance |
| **Twitter Feed** | AP | Slightly stale feed is fine |
| **Google Docs** | CP | Documents must be consistent |
| **DNS** | AP | Always responds, may be outdated |
| **E-commerce Cart** | AP | Availability matters more |
| **Stock Trading** | CP | Accuracy is critical |

---

## PACELC Extension

CAP Theorem only describes behavior during partitions. **PACELC** extends it:

> Even when there is no Partition, there's a trade-off between **Latency** and **Consistency**.

```
If Partition → choose between A and C
Else → choose between L (Latency) and C (Consistency)
```

---

## Key Takeaways

- You **cannot** have all three: C, A, and P
- In distributed systems, **P is always required**
- Choose **CP** for financial/transactional systems
- Choose **AP** for social/content-heavy systems
- Most modern databases allow you to **tune** where they fall on this spectrum

---

*Previous: [What is System Design](what-is-system-design.md) | Next: [Scalability Basics](scalability-basics.md)*
