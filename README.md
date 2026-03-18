# 🏗️ System Design Masterclass

> A complete, beginner-to-advanced guide to System Design — for learners, interview preppers, and engineers building real-world systems.

---

## 📌 Table of Contents

- [What is System Design?](#-what-is-system-design)
- [Why is System Design Important?](#-why-is-system-design-important)
- [How Can a Normal Person Learn System Design?](#-how-can-a-normal-person-learn-system-design)
- [How to Build a System Design — Step by Step](#-how-to-build-a-system-design--step-by-step)
- [Companies That Ask System Design in Interviews](#-companies-that-ask-system-design-in-interviews)
- [How to Use This Repository](#-how-to-use-this-repository)
- [System Design Topics Covered](#-system-design-topics-covered)
- [Contributing](#-contributing)

---

## 🧠 What is System Design?

**System Design** is the process of defining the **architecture, components, modules, interfaces, and data** for a system to satisfy specified requirements.

Think of it like being an **architect for software**:
- A building architect decides where rooms go, how strong the structure is, and how water/electricity flows.
- A system designer decides how servers communicate, where data is stored, and how millions of users are handled at once.

### Simple Real-World Analogy

> Imagine you're opening a restaurant. You need to decide:
> - How many chefs do you need? (Servers)
> - How big is the kitchen? (Database capacity)
> - How do orders reach the kitchen? (APIs / Message Queues)
> - What if one chef is sick? (Fault tolerance / Redundancy)
> - How do you handle 1000 customers on a weekend? (Scalability)
>
> **That planning process = System Design.**

### Key Concepts in System Design

| Concept | What It Means |
|---|---|
| **Scalability** | Can the system handle more users/traffic? |
| **Availability** | Is the system always up and running? |
| **Reliability** | Does it work correctly every time? |
| **Latency** | How fast does it respond? |
| **Consistency** | Is data always accurate and up-to-date? |
| **Fault Tolerance** | Does it survive failures gracefully? |

---

## 🚀 Why is System Design Important?

### 1. Real Systems Serve Millions of Users
A simple app built for 100 users will **crash and burn** at 10 million users if not designed properly. System design bridges that gap.

### 2. Downtime = Lost Money
- Amazon loses ~$220,000 per minute of downtime
- Netflix serving 250M+ subscribers cannot afford buffering
- Poor design = poor availability = lost revenue and trust

### 3. It's the Foundation of Every Tech Product
Every app you use — Instagram, WhatsApp, Spotify, Google Maps — was **designed before it was built**. System design is the blueprint that makes these products possible.

### 4. Career Growth
Engineers who understand system design move from writing code to **designing products, leading teams, and architecting platforms**. It's the skill that separates senior engineers from mid-level ones.

### 5. Interview Requirement at Top Companies
System design interviews test your ability to **think at scale**. Every FAANG/top-tier company has this as a mandatory interview round for senior roles.

---

## 👤 How Can a Normal Person Learn System Design?

You do **not** need to be a senior engineer to start learning system design. Here is a beginner-friendly path:

### Phase 1 — Build Foundations (Week 1–2)
- Learn what **client-server architecture** means
- Understand **HTTP, APIs (REST)**, and how the internet works
- Learn the difference between **SQL and NoSQL databases**
- Understand what **caching** is (think of it like browser history)

### Phase 2 — Core Concepts (Week 3–4)
- **Load Balancing** — distributing traffic across servers
- **Database Replication** — keeping copies of your data
- **CAP Theorem** — Consistency, Availability, Partition tolerance trade-offs
- **Message Queues** — async communication between services

### Phase 3 — Practice Designs (Week 5–8)
- Start with **simple systems** (URL Shortener, Rate Limiter)
- Move to **medium systems** (Twitter Feed, WhatsApp)
- Graduate to **complex systems** (YouTube, Google Maps)

### Phase 4 — Learn From Real Systems
- Read engineering blogs: **Netflix Tech Blog, Uber Engineering, Airbnb Tech**
- Study how companies solved real problems at scale
- Watch system design videos and walkthroughs

### Beginner Tips
```
✅ Start with simple designs — don't jump to Google-scale immediately
✅ Draw diagrams — pictures help more than paragraphs
✅ Ask "what if?" — what if this server fails? what if traffic spikes?
✅ Learn trade-offs — there is no perfect solution, only the best fit
✅ Practice explaining your design out loud
```

### Free Resources to Get Started
| Resource | Link |
|---|---|
| System Design Primer | https://github.com/donnemartin/system-design-primer |
| ByteByteGo Newsletter | https://blog.bytebytego.com |
| High Scalability Blog | http://highscalability.com |
| Grokking System Design | https://www.designgurus.io |
| Martin Fowler's Blog | https://martinfowler.com |

---

## 🛠️ How to Build a System Design — Step by Step

Every system design, no matter how complex, follows this universal framework:

### Step 1️⃣ — Clarify Requirements (5 min)

**Functional Requirements** — What should the system do?
- What are the core features?
- Who are the users?

**Non-Functional Requirements** — How should it perform?
- How many users? What's the expected traffic?
- What's the acceptable latency?
- How available does it need to be?

---

### Step 2️⃣ — Estimate Scale (5 min)

Do rough calculations:

```
Daily Active Users (DAU):     100 Million
Reads per second (QPS):       100M × 10 reads / 86400s = ~12,000 QPS
Writes per second (QPS):      100M × 1 write / 86400s  = ~1,200 QPS
Storage per day:              1M new records × 500 bytes = ~500 MB/day
```

---

### Step 3️⃣ — Define the API (5 min)

Design the core endpoints:

```
POST   /api/tweet          → Create a tweet
GET    /api/feed/:userId   → Get user's feed
POST   /api/follow         → Follow a user
GET    /api/search?q=      → Search tweets
```

---

### Step 4️⃣ — Design the Data Model (5–10 min)

Choose your database and define your schema:

```
Users:   userId | username | email | createdAt
Tweets:  tweetId | userId | content | likes | createdAt
Follows: followerId | followeeId | createdAt
```

**Database Selection Guide:**

| Use Case | Best Database |
|---|---|
| Relational / structured data | PostgreSQL, MySQL |
| Fast key-value lookups | Redis, DynamoDB |
| Full-text search | Elasticsearch |
| Large files & media | S3, Google Cloud Storage |
| Graph relationships | Neo4j |
| Time-series metrics | InfluxDB |

---

### Step 5️⃣ — Draw High-Level Architecture (10 min)

```
[Client / Mobile App]
        |
   [CDN / Load Balancer]
        |
   [API Gateway + Auth]
        |
  ┌─────┴──────────────────┐
  |                        |
[User Service]      [Tweet Service]
  |                        |
  └──────┬─────────────────┘
         |
    [Message Queue - Kafka]
         |
  ┌──────┴──────┐
  |             |
[Cache]       [Database]
(Redis)      (PostgreSQL)
                |
         [Object Storage]
              (S3)
```

---

### Step 6️⃣ — Deep Dive Into Core Components (10–15 min)

- **Caching**: What to cache? How long? (Redis + TTL)
- **Database Sharding**: How to split data? (By userId or geography)
- **Replication**: Master-replica setup for read scaling
- **Message Queues**: Kafka / RabbitMQ for async processing
- **Load Balancing**: Round-robin, least connections

---

### Step 7️⃣ — Handle Non-Functional Requirements (5–10 min)

- **Scalability**: Horizontal scaling, stateless services
- **Availability**: Multi-region, health checks, failover
- **Security**: JWT auth, rate limiting, encryption at rest
- **Observability**: Logging (ELK), metrics (Prometheus), tracing (Jaeger)

---

### Step 8️⃣ — Discuss Trade-offs (5 min)

| Decision | Option A | Option B | Chose |
|---|---|---|---|
| Database | SQL (consistent) | NoSQL (scalable) | Depends on use case |
| Feed | Push model (fast read) | Pull model (less storage) | Push for small networks |
| Consistency | Strong | Eventual | Eventual for high availability |
| Communication | REST (sync) | Kafka (async) | Kafka for notifications |

---

## 🏢 Companies That Ask System Design in Interviews

### 🔵 FAANG / Big Tech
| Company | Roles That Require System Design |
|---|---|
| **Google** | SWE II and above |
| **Meta (Facebook)** | E4 and above |
| **Amazon** | SDE II and above |
| **Apple** | ICT3 and above |
| **Netflix** | Senior SWE and above |
| **Microsoft** | SDE II and above |

### 🟢 Unicorn Startups
| Company | Notes |
|---|---|
| **Uber** | Heavy on real-time systems |
| **Airbnb** | Focus on search, availability, payments |
| **Stripe** | Payments, reliability, consistency |
| **Lyft** | Geolocation, matching systems |
| **DoorDash** | Real-time order routing |
| **Snap** | Media, messaging, feed systems |
| **Twitter / X** | Feed, trending, search |
| **LinkedIn** | Graph systems, feed, search |
| **Dropbox** | File storage, sync systems |
| **Pinterest** | Image storage, recommendation |

### 🟡 Mid-Size Tech Companies
| Company | Notes |
|---|---|
| **Atlassian** | Collaborative tools (Jira, Confluence) |
| **Salesforce** | CRM scale, data pipelines |
| **Twilio** | Communication infrastructure |
| **Datadog** | Observability and metrics at scale |
| **Cloudflare** | CDN, DNS, edge computing |
| **MongoDB** | Database-focused design rounds |
| **Shopify** | E-commerce, flash sale scenarios |
| **HubSpot** | Marketing automation systems |

### 🟠 Finance / Fintech
| Company | Notes |
|---|---|
| **Goldman Sachs** | Trading systems, low latency |
| **JP Morgan** | Data pipelines, transaction systems |
| **Robinhood** | Real-time stock trading |
| **PayPal** | Payment processing, fraud detection |
| **Plaid** | Banking API integration |

> 💡 **Rule of Thumb**: Any company with 500+ engineers will likely have a system design round for senior positions.

---

## 📖 How to Use This Repository

This repository is organized by **topic and difficulty** to guide you from beginner to expert.

### Repository Structure

```
system-design/
│
├── README.md                         ← You are here
│
├── 00-fundamentals/
│   ├── what-is-system-design.md
│   ├── cap-theorem.md
│   ├── scalability-basics.md
│   ├── caching-101.md
│   └── databases-101.md
│
├── 01-beginner/
│   ├── url-shortener.md              ← TinyURL / Bitly
│   ├── rate-limiter.md
│   ├── key-value-store.md
│   └── pastebin.md
│
├── 02-intermediate/
│   ├── twitter-feed.md
│   ├── instagram.md
│   ├── whatsapp.md
│   ├── youtube.md
│   └── notification-system.md
│
├── 03-advanced/
│   ├── google-maps.md
│   ├── uber.md
│   ├── google-search.md
│   ├── distributed-cache.md
│   └── payment-system.md
│
├── 04-infrastructure/
│   ├── cdn.md
│   ├── message-queue.md
│   ├── api-gateway.md
│   ├── web-crawler.md
│   └── monitoring-system.md
│
└── assets/
    └── diagrams/                     ← Architecture diagrams
```

### How Each Design Is Structured

Every system design document follows this format:

```
# System: [Name]

## Problem Statement
## Requirements (Functional + Non-Functional)
## Scale Estimation
## API Design
## Data Model
## High-Level Architecture (Diagram)
## Deep Dive: Core Components
## Trade-offs & Alternatives
## Real-World Examples
```

### Recommended Learning Path

```
Week 1-2:   Start in 00-fundamentals/
Week 3-4:   Work through 01-beginner/
Week 5-6:   Tackle 02-intermediate/
Week 7-8:   Deep dive into 03-advanced/
Ongoing:    Explore 04-infrastructure/
```

---

## 📚 System Design Topics Covered

### 🔵 Core Infrastructure
- [x] URL Shortener (TinyURL)
- [x] Rate Limiter
- [x] API Gateway
- [x] Distributed Message Queue (Kafka)
- [x] Notification System

### 🟢 Storage & Data
- [x] Distributed Cache (Redis)
- [x] Key-Value Store (DynamoDB)
- [x] Distributed File Storage (Google Drive)
- [x] Search Engine (Elasticsearch)

### 🟡 Social Platforms
- [x] Twitter / X — Feed & Tweets
- [x] Instagram — Photo Sharing
- [x] Facebook News Feed
- [x] WhatsApp / Chat System

### 🟠 E-Commerce & Payments
- [x] Amazon / E-Commerce Platform
- [x] Payment System (Stripe)
- [x] Flash Sale / Ticketmaster
- [x] Ride-Sharing (Uber / Lyft)

### 🔴 Real-Time Systems
- [x] Google Maps / Location Services
- [x] Live Streaming (Twitch)
- [x] Real-Time Collaborative Editor (Google Docs)
- [x] Stock Trading System

### 🟣 Infrastructure & DevOps
- [x] Web Crawler
- [x] Typeahead / Autocomplete
- [x] Metrics & Monitoring (Datadog)
- [x] Content Delivery Network (CDN)
- [x] Distributed Job Scheduler

---

## 🤝 Contributing

Contributions are welcome! If you'd like to add a new system design or improve an existing one:

1. Fork this repository
2. Create your branch: `git checkout -b feature/design-name`
3. Add your design following the template format
4. Submit a Pull Request

Please ensure your design includes:
- Clear requirements section
- Scale estimation
- A diagram (even ASCII art works!)
- Trade-offs discussion

---

## ⭐ Star This Repo

If this repository helps you, please **star it** — it helps others find it too!

---

## 📄 License

This repository is open source and available under the [MIT License](LICENSE).

---

<div align="center">
  <b>Built with ❤️ for engineers who want to design systems that scale</b>
  <br/>
  <i>Start simple. Think big. Design smart.</i>
</div>
