# What is System Design?

## Definition

**System Design** is the process of defining the architecture, components, modules, interfaces, and data flow of a system to satisfy given requirements.

It answers the question: **"How do we build this so it works for millions of users, stays online 24/7, and doesn't lose data?"**

---

## Simple Analogy — The Restaurant

> Imagine opening a restaurant:
> - How many chefs? → **Servers / Compute**
> - How big is the kitchen? → **Database capacity**
> - How do orders reach chefs? → **APIs / Message Queues**
> - What if a chef is sick? → **Fault Tolerance / Redundancy**
> - How to handle 1000 customers on weekends? → **Scalability**
>
> That planning process = **System Design**

---

## Why Do We Need It?

| Without System Design | With System Design |
|---|---|
| App crashes under load | Handles millions of users smoothly |
| Data gets lost | Data is replicated and safe |
| Slow response times | Sub-100ms latency |
| One bug takes everything down | Failures are isolated |
| Hard to add new features | Modular, extensible architecture |

---

## Core Properties of a Good System

### 1. Scalability
The ability to handle growing amounts of work.
- **Vertical Scaling**: Add more CPU/RAM to one machine
- **Horizontal Scaling**: Add more machines (preferred at scale)

### 2. Availability
The percentage of time a system is operational.
- **99.9% uptime** = ~8.7 hours downtime/year
- **99.99% uptime** = ~52 minutes downtime/year
- **99.999% uptime** = ~5 minutes downtime/year (five nines)

### 3. Reliability
The system performs its intended function correctly and consistently.
- Availability ≠ Reliability (a system can be up but return wrong data)

### 4. Latency vs Throughput
- **Latency**: Time to complete a single request (e.g., 50ms)
- **Throughput**: Number of requests handled per second (e.g., 10,000 QPS)

### 5. Consistency
All users see the same data at the same time.
- **Strong Consistency**: Every read reflects the latest write
- **Eventual Consistency**: Data will become consistent over time

---

## Types of System Design

### High-Level Design (HLD)
- Overall architecture
- Major components and their interactions
- Technology choices (which DB, which cache, which queue)

### Low-Level Design (LLD)
- Class diagrams
- Database schemas
- API contracts
- Detailed logic

---

## The Building Blocks

```
Every system is made of these components:

┌─────────────────────────────────────────────┐
│  CLIENT (Browser / Mobile App)              │
└────────────────┬────────────────────────────┘
                 │
┌────────────────▼────────────────────────────┐
│  DNS → CDN → Load Balancer                  │
└────────────────┬────────────────────────────┘
                 │
┌────────────────▼────────────────────────────┐
│  API Gateway / Web Servers                  │
└────────────────┬────────────────────────────┘
                 │
┌────────────────▼────────────────────────────┐
│  Application Services (Business Logic)      │
└────────────────┬────────────────────────────┘
                 │
     ┌───────────┴───────────┐
     │                       │
┌────▼─────┐          ┌──────▼──────┐
│  Cache   │          │  Database   │
│  (Redis) │          │(SQL/NoSQL)  │
└──────────┘          └─────────────┘
```

---

## Key Takeaways

- System design is about **trade-offs**, not perfect solutions
- Always consider **scale** from the beginning
- No single architecture fits all problems
- Good system designers **ask questions first**, design second

---

*Next: [CAP Theorem](cap-theorem.md)*
