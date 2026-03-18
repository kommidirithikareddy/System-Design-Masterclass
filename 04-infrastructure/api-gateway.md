# System Design: API Gateway

## Problem Statement

Design an API Gateway — the single entry point for all client requests to a microservices backend. It handles routing, authentication, rate limiting, and more.

---

## Requirements

### Functional Requirements
- Route requests to appropriate backend services
- Authentication and authorization (JWT, API keys)
- Rate limiting per client/endpoint
- Request/response transformation
- SSL termination
- Load balancing across service instances
- API versioning

### Non-Functional Requirements
- Ultra-low latency (< 5ms overhead)
- 99.999% availability (can't be a single point of failure)
- Handle 1 million+ requests/second
- Horizontally scalable

---

## What an API Gateway Does

```
WITHOUT API Gateway (messy):
  Mobile App ──────▶ User Service    :8001
  Mobile App ──────▶ Order Service   :8002
  Mobile App ──────▶ Product Service :8003
  Mobile App ──────▶ Payment Service :8004
  (every client knows every service, auth handled separately everywhere)

WITH API Gateway (clean):
  Mobile App ──────▶ API Gateway :443
                          │
                          ├──▶ User Service    :8001
                          ├──▶ Order Service   :8002
                          ├──▶ Product Service :8003
                          └──▶ Payment Service :8004
  (one entry point, auth centralized, clients see one API)
```

---

## Core Functionality

### 1. Request Routing

```
Routing rules (config):

  /api/users/*       → User Service    (http://user-svc:8001)
  /api/orders/*      → Order Service   (http://order-svc:8002)
  /api/products/*    → Product Service (http://product-svc:8003)
  /api/payments/*    → Payment Service (http://payment-svc:8004)

Advanced routing:
  /api/v1/users/*    → User Service v1
  /api/v2/users/*    → User Service v2  (canary: 10% traffic)
  
  Header-based:
    X-Beta-User: true → Beta backend
```

### 2. Authentication & Authorization

```
Request pipeline:

  Client Request
       │
  ┌────▼───────────────────────────┐
  │ 1. Extract token from header   │
  │    Authorization: Bearer <jwt> │
  └────┬───────────────────────────┘
       │
  ┌────▼───────────────────────────┐
  │ 2. Validate JWT signature      │
  │    (verify with public key)    │
  └────┬───────────────────────────┘
       │
  ┌────▼───────────────────────────┐
  │ 3. Check token expiry, scope   │
  └────┬───────────────────────────┘
       │
  ┌────▼───────────────────────────┐
  │ 4. Check authorization rules   │
  │    (does this role allow GET   │
  │     /api/admin/*)              │
  └────┬───────────────────────────┘
       │ (pass user info in headers)
  ┌────▼──────────┐
  │ Backend Svc   │  receives: X-User-Id, X-User-Role, X-Tenant-Id
  └───────────────┘
```

### 3. Rate Limiting

```
Enforce per-client rate limits:
  Free tier:    100 req/min per API key
  Paid tier: 10,000 req/min per API key
  Global:    1,000,000 req/min (protect backend)

Implementation:
  Redis token bucket per API key.
  Checked at gateway before forwarding request.
  
  Return on limit exceeded:
    HTTP 429 Too Many Requests
    Retry-After: 60
    X-RateLimit-Limit: 100
    X-RateLimit-Remaining: 0
```

### 4. Load Balancing

```
Each service has multiple instances:
  User Service: [instance-1, instance-2, instance-3]

Gateway load balances across instances:
  - Round-robin (default)
  - Least connections
  - Health-check aware (skip unhealthy instances)
  
Health checks:
  Gateway pings GET /health every 10 seconds.
  Instance fails 3 checks → removed from rotation.
  Instance recovers → added back automatically.
```

### 5. SSL Termination

```
Client ──[HTTPS]──▶ Gateway (terminates SSL) ──[HTTP]──▶ Backend
                    (decrypts, inspects)                  (internal)

Benefits:
  - Backend services don't need SSL config
  - Centralized certificate management
  - HTTP/2 + HTTP/3 support at edge
  - SSL inspection/WAF possible
```

### 6. Request/Response Transformation

```
Transforms before forwarding:
  - Add headers:   X-Request-ID: uuid, X-Forwarded-For: client-ip
  - Remove headers: Authorization (replaced with X-User-Id)
  - Rewrite URLs:  /api/v1/users → /users (strip version prefix)
  - Protocol:      REST → gRPC (gateway translates)

Response transforms:
  - Add CORS headers
  - Strip internal headers
  - Compress response (gzip)
  - Cache headers
```

---

## High-Level Architecture

```
                         ┌──────────────────────────┐
                         │        Clients           │
                         │ Mobile | Web | 3rd Party │
                         └─────────────┬────────────┘
                                       │ HTTPS
                         ┌─────────────▼────────────┐
                         │      Load Balancer        │
                         │    (L4: TCP/IP level)     │
                         └──────────┬───────────────-┘
                                    │
                  ┌─────────────────┼─────────────────┐
                  │                 │                  │
         ┌────────▼────────┐ ┌──────▼──────┐ ┌────────▼────────┐
         │  API Gateway 1  │ │API Gateway 2│ │  API Gateway 3  │
         │                 │ │             │ │                  │
         │ - Auth          │ │ - Auth      │ │ - Auth           │
         │ - Rate limit    │ │ - Rate limit│ │ - Rate limit     │
         │ - Route         │ │ - Route     │ │ - Route          │
         └────────┬────────┘ └──────┬──────┘ └────────┬────────┘
                  └─────────────────┼──────────────────┘
                                    │
           ┌────────────────────────┼──────────────────────────┐
           │                        │                          │
   ┌───────▼──────┐       ┌─────────▼──────┐       ┌──────────▼──────┐
   │ User Service │       │ Order Service  │       │ Product Service │
   │ (3 instances)│       │ (5 instances)  │       │ (2 instances)   │
   └──────────────┘       └────────────────┘       └─────────────────┘

Shared state (for rate limiting across gateway instances):
  Redis Cluster (rate limit counters shared across all gateway nodes)
```

---

## Service Discovery

```
Problem: Backend service instances change (scaling up/down, deployments).
How does the gateway know where to route?

Solution: Service Registry (Consul, etcd, Kubernetes Service)

  When service starts:
    → registers itself: { service: "user-svc", ip: "10.0.1.5", port: 8001 }
  
  When service stops:
    → deregisters (or TTL expires)
  
  Gateway:
    → Queries registry: "Where are user-svc instances?"
    → Gets: [10.0.1.5:8001, 10.0.1.6:8001, 10.0.1.7:8001]
    → Load balances across them

Kubernetes: Service + Endpoints objects handle this automatically.
```

---

## Circuit Breaker

```
Prevent cascading failures when a backend service is struggling.

States:
  CLOSED (normal): requests flow through
  OPEN (tripped):  requests fail immediately (don't hammer sick service)
  HALF-OPEN:       allow limited requests to test if service recovered

Transition:
  CLOSED → OPEN:      5 failures in 10 seconds
  OPEN → HALF-OPEN:   after 30 seconds timeout
  HALF-OPEN → CLOSED: 2 consecutive successes
  HALF-OPEN → OPEN:   any failure

Fallback:
  When circuit is OPEN:
    - Return cached response (if available)
    - Return graceful error: { "error": "Service temporarily unavailable" }
    - Don't return 500 error to client
```

---

## Observability

```
Every request through the gateway is logged:
  - Request ID (UUID, propagated to all services)
  - Client IP, User ID, API Key
  - Route matched, backend service
  - Request duration
  - Response status code
  - Cache HIT/MISS

Metrics (emitted to Prometheus/Datadog):
  - Requests per second (by service, endpoint, status)
  - Latency (p50, p95, p99)
  - Error rate
  - Rate limit rejections

Distributed tracing:
  Gateway injects: X-Trace-Id header
  All services propagate this header
  Jaeger/Zipkin collects traces → see full request path across services
```

---

## Popular API Gateway Solutions

| Gateway | Type | Best For |
|---|---|---|
| **Kong** | Open source | Self-hosted, plugin ecosystem |
| **AWS API Gateway** | Managed | AWS ecosystems, Lambda |
| **NGINX** | Open source | High performance, reverse proxy |
| **Traefik** | Open source | Kubernetes-native, auto-discovery |
| **Apigee** | Enterprise | Google Cloud, enterprise features |
| **Envoy** | Open source | Service mesh (Istio), high performance |

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Auth location | Gateway (centralized) | DRY, consistent enforcement |
| Rate limit storage | Redis | Shared state across gateway instances |
| Service discovery | Consul / K8s | Dynamic, no manual config |
| Circuit breaker | At gateway | Protect backend before cascade |
| Deployment | Multiple instances | No single point of failure |

---

*Difficulty: ⭐⭐⭐☆☆ Intermediate | Next: [Web Crawler](web-crawler.md)*
