# System Design: Uber / Ride-Sharing

## Problem Statement

Design a ride-sharing platform like Uber where:
- Riders can request rides
- Drivers nearby are matched to riders
- Real-time location tracking during the ride
- Dynamic pricing (surge pricing)
- Payment processing

---

## Requirements

### Functional Requirements
- Riders request a ride from location A to B
- Show available drivers nearby
- Match rider to nearest available driver
- Real-time GPS tracking (rider sees driver moving)
- Fare estimation before booking
- Surge pricing during high demand
- Payment processing after ride

### Non-Functional Requirements
- 10 million rides per day
- Driver location updates every 4-5 seconds
- Match a driver within 5-10 seconds
- High availability (can't lose ride requests)
- Real-time location accuracy < 20 meters

---

## Scale Estimation

```
Rides per day: 10 million
Peak rides/sec: 10M / 18hr peak × 5× spike = ~800 rides/sec

Active drivers: 1 million globally
Location updates: 1M × 1 update / 5 sec = 200,000 location updates/sec

Location storage:
  Each update: 50 bytes (driver_id, lat, lng, timestamp)
  200,000/sec × 50 bytes = 10 MB/sec = ~864 GB/day
```

---

## Core Data Structures

### Geospatial Indexing

Finding drivers near a rider requires efficient geospatial queries.

**Geohash:**
```
Divide the world into a grid using Base32 encoding.
Each character narrows to a smaller area:

"9q8yy" = San Francisco (≈ 5km × 5km box)
"9q8yy0" = specific neighborhood (≈ 1km × 1km)

Driver location stored as geohash string.
Finding nearby drivers = query drivers with same geohash prefix.

Geohash in Redis:
  GEOADD drivers_location {longitude} {latitude} {driver_id}
  GEORADIUS drivers_location {rider_lng} {rider_lat} 5 km
  → Returns drivers within 5km radius ✅
```

---

## Data Model

```sql
-- Drivers
CREATE TABLE drivers (
  driver_id   BIGINT PRIMARY KEY,
  name        VARCHAR(100),
  phone       VARCHAR(20),
  license     VARCHAR(50),
  rating      DECIMAL(3,2) DEFAULT 5.0,
  status      VARCHAR(20),            -- available | on_trip | offline
  vehicle_id  BIGINT
);

-- Vehicles
CREATE TABLE vehicles (
  vehicle_id  BIGINT PRIMARY KEY,
  driver_id   BIGINT,
  make        VARCHAR(50),
  model       VARCHAR(50),
  plate       VARCHAR(20),
  type        VARCHAR(20)             -- uberx | uberxl | black
);

-- Riders
CREATE TABLE riders (
  rider_id    BIGINT PRIMARY KEY,
  name        VARCHAR(100),
  phone       VARCHAR(20),
  rating      DECIMAL(3,2) DEFAULT 5.0
);

-- Trips
CREATE TABLE trips (
  trip_id     BIGINT PRIMARY KEY,
  rider_id    BIGINT,
  driver_id   BIGINT,
  pickup_lat  DECIMAL(9,6),
  pickup_lng  DECIMAL(9,6),
  dropoff_lat DECIMAL(9,6),
  dropoff_lng DECIMAL(9,6),
  status      VARCHAR(20),            -- requested|matched|started|completed|cancelled
  fare        DECIMAL(10,2),
  start_time  TIMESTAMP,
  end_time    TIMESTAMP,
  created_at  TIMESTAMP DEFAULT NOW()
);

-- Driver locations (Redis — real-time, not PostgreSQL)
-- Redis GEO structure:
-- GEOADD active_drivers {lng} {lat} {driver_id}
```

---

## Driver Matching Flow

```
Rider requests ride at (lat: 37.77, lng: -122.41):

1. Ride Request Service:
   a. Create trip in DB with status "requested"
   b. Publish to Kafka: { tripId, rider, pickup_location }

2. Matching Service:
   a. Query Redis GEO: find drivers within 5km of pickup
   b. Filter: only available drivers (status = available)
   c. Sort by distance + driver rating
   d. Send ride offer to top 3 drivers (via WebSocket)
   
      Driver A: "Rider 5 mins away, accept?"
      
3. First driver to accept:
   a. Update trip status → "matched"
   b. Update driver status → "on_trip"
   c. Notify rider: "Driver David is 4 minutes away"
   d. Expand radius if no driver accepts within 30 seconds

4. If no driver accepts (radius 5km → 10km → 15km):
   a. After 3 attempts → notify rider "No drivers available"
```

---

## Real-Time Location Tracking

```
Driver app sends GPS update every 4 seconds:
  POST /api/v1/drivers/location
  { "lat": 37.7749, "lng": -122.4194, "bearing": 45 }

Location Service:
  1. Update Redis GEO: GEOADD active_drivers {lng} {lat} {driver_id}
  2. If driver is on a trip → publish location to Kafka
  3. Rider's app subscribes (WebSocket) → receives driver's movement
  
Rider sees driver moving in real-time on map ✅
```

---

## Surge Pricing

```
Demand/supply ratio per area:

For each geohash cell, every 5 minutes:
  available_drivers = count drivers in cell
  pending_requests  = count ride requests in cell
  
  surge_multiplier = pending_requests / available_drivers
  
  if surge_multiplier > 2.0 → surge_price = 2.0×
  if surge_multiplier > 3.0 → surge_price = 3.0×
  max surge: typically 5.0×

Stored in Redis with 5-min TTL per geohash cell.
Shown to rider before booking ("Prices are 2.5× higher due to demand").
```

---

## High-Level Architecture

```
                        ┌──────────────┐
Mobile Apps ───────────▶│ Load Balancer│
(Rider + Driver)        └──────┬───────┘
                               │
             ┌─────────────────▼──────────────────┐
             │            API Gateway             │
             └──┬──────────┬──────────┬───────────┘
                │          │          │
       ┌────────▼──┐  ┌────▼─────┐ ┌──▼──────────┐
       │  Ride    │  │ Location │ │  Payment    │
       │ Request  │  │ Service  │ │  Service    │
       │ Service  │  └─────┬────┘ └─────────────┘
       └─────┬────┘        │
             │         ┌───▼──────────┐
      ┌──────▼──────┐  │ Redis GEO   │
      │   Kafka     │  │ (driver     │
      └──────┬──────┘  │  positions) │
             │         └─────────────┘
    ┌────────▼────────┐
    │  Matching Svc   │
    │  (finds nearby  │
    │   drivers)      │
    └────────┬────────┘
             │
    ┌────────▼────────┐
    │  Trip DB        │
    │  (PostgreSQL)   │
    └─────────────────┘
             │
    ┌────────▼────────┐
    │  WebSocket      │
    │  Servers        │  ← Pushes real-time updates to apps
    └─────────────────┘
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Driver location | Redis GEO | Sub-millisecond geo queries |
| Matching | Expand radius approach | Balance speed vs coverage |
| Real-time updates | WebSocket | Bidirectional, low overhead |
| Surge pricing | Real-time demand/supply ratio | Dynamic, market-based |
| Trip storage | PostgreSQL | ACID, relational |

---

*Difficulty: ⭐⭐⭐⭐☆ Advanced | Previous: [Google Maps](google-maps.md) | Next: [Payment System](payment-system.md)*
