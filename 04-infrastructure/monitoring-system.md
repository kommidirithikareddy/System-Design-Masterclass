# System Design: Metrics & Monitoring System (like Datadog / Prometheus)

## Problem Statement

Design a monitoring and alerting system that:
- Collects metrics from thousands of servers/services
- Stores time-series data efficiently
- Visualizes metrics on dashboards
- Alerts on-call engineers when anomalies occur

---

## Requirements

### Functional Requirements
- Collect metrics (CPU, memory, custom app metrics)
- Store time-series data for years
- Dashboard visualization
- Alert rules with notifications (PagerDuty, Slack, Email)
- Query language for custom dashboards

### Non-Functional Requirements
- Ingest millions of metrics per second
- Low write latency (< 1 second end-to-end)
- Fast queries (< 2 seconds for dashboard loads)
- 99.9% availability
- Long data retention (raw: 15 days, rolled-up: 1 year)

---

## Scale Estimation

```
10,000 servers × 100 metrics each × 1 per second = 1 million metrics/sec

Storage (raw, 1 sample = ~16 bytes):
  1M/sec × 86400 × 15 days = 1.3 trillion samples
  1.3T × 16 bytes = ~20 TB (raw)
  
With compression (Gorilla/delta encoding): ~5 TB for 15 days

Rolled-up data (1-minute averages, kept 1 year):
  1M metrics × 60 × 24 × 365 ÷ 60 = ~500B samples
  Much smaller than raw
```

---

## Core Concepts

### Time-Series Data

```
A time series = sequence of (timestamp, value) pairs for a named metric.

Example:
  Metric: cpu.usage{host="server-1", datacenter="us-east"}
  
  Timestamp       Value
  1700000000      23.4
  1700000010      24.1
  1700000020      89.7  ← spike!
  1700000030      45.2

Key properties:
  - Always append-only (no updates to past data)
  - High write rate, lower read rate
  - Queries are almost always time-range based
  - Recent data queried more than old data
```

### Data Model

```
Metric name:  cpu.usage
Tags:         { host: "server-1", region: "us-east", env: "prod" }
Timestamp:    Unix epoch (seconds or milliseconds)
Value:        float64

Tag cardinality:
  High cardinality (many unique values) = storage explosion
  BAD:  tag { user_id: "12345678" }  ← millions of unique series
  GOOD: tag { region: "us-east" }    ← small set of values
```

---

## Architecture

### Data Collection

```
Two models:

1. PULL (Prometheus model):
   Prometheus server scrapes /metrics endpoint of each service every 15s.
   
   Service exposes:
     GET /metrics
     Response:
       # cpu usage percentage
       cpu_usage{host="srv-1"} 23.4
       # memory usage bytes  
       memory_usage{host="srv-1"} 2147483648
   
   Pros: Simple, service controls what it exposes
   Cons: Prometheus must know all service addresses

2. PUSH (Datadog/InfluxDB model):
   Agent on each server pushes metrics to central collector.
   
   Agent runs on every host:
     - Collects CPU, memory, disk, network
     - Sends to collector: POST /ingest [{metric, tags, value, timestamp}, ...]
   
   Pros: Works behind NAT, agent can buffer/retry
   Cons: Agent overhead, need to manage agents
```

### Ingestion Pipeline

```
Metrics sources (agents, services)
         │ push/pull
         ▼
┌────────────────────┐
│  Collector Cluster │  ← horizontally scalable, stateless
│  (validates,       │
│   normalizes,      │
│   forwards)        │
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│     Kafka          │  ← buffer for bursts, decouple ingestion from storage
└────────┬───────────┘
         │
┌────────▼───────────┐
│  Time-Series DB    │  ← Prometheus TSDB, InfluxDB, or VictoriaMetrics
│  Writers           │
└────────────────────┘
```

---

## Time-Series Storage Engine

### Gorilla Compression (Facebook's approach)

```
Raw float64 timestamps + values are expensive. Gorilla compresses them:

Delta-of-delta encoding for timestamps:
  t0 = 1700000000
  t1 = 1700000010 → delta = 10
  t2 = 1700000020 → delta = 10, delta-of-delta = 0 (common case!)
  
  Store: full t0, then just delta-of-delta (usually 0 or small change)
  Most timestamps: 1-2 bits instead of 64 bits!

XOR encoding for values:
  v0 = 23.4
  v1 = 24.1 → XOR with v0, store only meaningful bits
  
  Similar values → XOR has many leading zeros → compress well
  Result: 10-12× compression ratio
```

### Storage Tiers (Downsampling)

```
Raw data (15 days): 10-second resolution
  → Query response: exact values

1-minute rollups (90 days): min/max/avg per minute
  → Calculated by batch job, stored separately

1-hour rollups (2 years): min/max/avg per hour

1-day rollups (5 years): min/max/avg per day

Query routing:
  "Last 1 hour" → use raw 10-second data
  "Last 30 days" → use 1-minute rollups
  "Last 2 years" → use 1-hour rollups

Storage savings: 99%+ for old data
```

---

## Full Architecture

```
                    ┌─────────────────────────────┐
                    │      Monitoring Agents       │
                    │  (on every server/container) │
                    └──────────────┬──────────────┘
                                   │ push
                    ┌──────────────▼──────────────┐
                    │    Collector Cluster         │
                    │  (stateless, scalable)       │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │         Kafka               │
                    └───┬──────────────────┬──────┘
                        │                  │
            ┌───────────▼──┐     ┌─────────▼──────────┐
            │  TSDB Writer │     │  Alert Evaluator   │
            │  Cluster     │     │  (checks rules      │
            └───────┬──────┘     │  every 30 seconds)  │
                    │            └─────────┬───────────┘
        ┌───────────▼──────────┐           │
        │  Time-Series DB      │    ┌──────▼──────────┐
        │  (Prometheus TSDB /  │    │ Alert Manager   │
        │   VictoriaMetrics /  │    │ - Deduplicate   │
        │   InfluxDB)          │    │ - Route         │
        └───────────┬──────────┘    │ - Throttle      │
                    │               └──────┬──────────┘
        ┌───────────▼──────────┐           │
        │  Query Service       │    ┌──────▼──────────┐
        │  (PromQL / SQL)      │    │  Notifications  │
        └───────────┬──────────┘    │  PagerDuty      │
                    │               │  Slack          │
        ┌───────────▼──────────┐    │  Email          │
        │  Dashboard (Grafana) │    └─────────────────┘
        └──────────────────────┘
```

---

## Alert System

```
Alert rule definition (YAML):

  - name: "High CPU"
    condition: avg(cpu.usage{env="prod"}) > 80
    window: 5 minutes
    severity: warning
    notify: ["team-infra@company.com", "slack:#alerts"]
    
  - name: "Service Down"
    condition: up{service="payment-api"} == 0
    window: 1 minute
    severity: critical
    notify: ["pagerduty://payment-oncall"]

Alert states:
  PENDING:  condition met, waiting for window to confirm
  FIRING:   condition met for full window → send notification
  RESOLVED: condition no longer met → send recovery notification

Alert deduplication:
  If same alert fires 1000 times → send only once
  Group related alerts → one notification per incident
```

---

## Querying (PromQL example)

```
PromQL (Prometheus Query Language):

# CPU usage of all prod servers, averaged
avg(cpu_usage{env="prod"}) by (host)

# 95th percentile request latency
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# Error rate (errors / total requests)
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))

# Alert: too many 5xx errors
sum(rate(http_requests_total{status=~"5.."}[5m])) > 100
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Collection model | Push (agent) | Works anywhere, agent buffers |
| Compression | Gorilla | 10x compression, fast encode/decode |
| Retention | Tiered (raw → rollups) | Keep old data cheap |
| Query engine | PromQL | Purpose-built for time-series |
| Alert routing | Alert Manager | Deduplication, grouping, silencing |

---

## Real-World Tools

| Tool | Role |
|---|---|
| **Prometheus** | Metrics collection + storage (pull-based) |
| **Grafana** | Dashboards and visualization |
| **Datadog** | Full observability platform (commercial) |
| **VictoriaMetrics** | High-performance Prometheus-compatible TSDB |
| **InfluxDB** | Time-series DB with SQL-like query language |
| **PagerDuty** | On-call alerting and incident management |
| **Jaeger/Zipkin** | Distributed tracing |
| **ELK Stack** | Log aggregation (Elasticsearch, Logstash, Kibana) |

---

*Difficulty: ⭐⭐⭐⭐☆ Advanced | Previous: [Web Crawler](web-crawler.md)*
