# System Design: Google Maps / Location Services

## Problem Statement

Design a mapping service like Google Maps that supports:
- Displaying maps at any zoom level
- Finding routes between locations
- Real-time traffic updates
- Location search (places, addresses)
- ETA calculation

---

## Requirements

### Functional Requirements
- Render maps at any zoom level, anywhere in the world
- Navigation: find the shortest/fastest route between two points
- Real-time traffic data integrated into routing
- Search for places and addresses
- ETA with traffic

### Non-Functional Requirements
- 1 billion users
- Map data: petabytes
- Route calculation: < 2 seconds
- Map tiles load: < 500ms
- Real-time traffic: updated every 30 seconds

---

## Scale Estimation

```
DAU: 1 billion
Map tile requests/user/session: ~50 (zoom + pan)
Total tile requests: 1B × 50 / 86400 = ~580,000 requests/sec

Route calculations:
  100M route requests/day = ~1,200/sec

Traffic updates:
  500M active phone GPS pings/5 minutes = 1.6M GPS points/sec
```

---

## Core Concepts

### Map Tiles

Maps are served as small square image tiles, not one giant image.

```
World Map at zoom level 0:
  1 tile covers the entire world (256×256 pixels)

Zoom level 1:
  4 tiles (2×2 grid)

Zoom level 15 (city blocks):
  2^15 × 2^15 = ~1 billion tiles

Tile URL format:
  /tiles/{zoom}/{x}/{y}.png
  
  Example: /tiles/15/16384/10923.png
  (zoom=15, tile position x=16384, y=10923)
```

### Road Graph

The road network is stored as a **weighted directed graph**.

```
Nodes: intersections, points of interest
Edges: road segments between intersections
Weights: time to traverse (based on distance + speed limit + traffic)

Example:
  A ──(5 min)──▶ B ──(3 min)──▶ C
  A ──(2 min)──▶ D ──(8 min)──▶ C
  
  Shortest path A→C: A→D→C (10 min)
```

---

## Data Model

```
Map tiles:
  Stored as pre-generated image files in object storage (S3/GCS)
  Organized: /tiles/{zoom}/{x}/{y}.webp
  Served via CDN (CloudFront)
  Total size: ~5 petabytes for all zoom levels worldwide

Road network:
  PostgreSQL with PostGIS extension
  - nodes table: (node_id, latitude, longitude)
  - edges table: (edge_id, from_node, to_node, length_m, speed_limit, road_type)
  
Traffic data (time-series):
  - TimescaleDB / Cassandra
  - Stores (edge_id, timestamp, avg_speed_kmh) every 5 minutes

Places / POI (Points of Interest):
  - Elasticsearch
  - Indexed by name, category, location (geo_point)
```

---

## Routing Algorithm

### Dijkstra's Algorithm (Too slow for global routing)

```
Finds shortest path in a graph.
Problem: Earth road graph has 100M+ nodes.
Dijkstra at this scale: too slow (minutes per query).
```

### A* Algorithm (Better)

```
Like Dijkstra but uses a heuristic (straight-line distance to destination)
to prioritize nodes closer to the destination.

Faster than Dijkstra, but still too slow for continent-wide routing.
```

### Contraction Hierarchies (Google Maps' Approach)

```
Pre-process the road graph:
  1. Rank nodes by "importance" (busy intersections > quiet streets)
  2. Create "shortcuts": if A→B→C, add direct A→C shortcut
  3. Build a hierarchy of increasingly important nodes

Query time:
  1. Bidirectional search: forward from source, backward from destination
  2. Meet in the middle at high-importance nodes (highways, major roads)
  3. Query time: milliseconds even for cross-country routes
```

---

## Traffic Data Pipeline

```
Source: GPS data from users' phones (with permission)

1. Android/iOS app sends GPS ping every 15-30 seconds:
   { lat: 37.7749, lng: -122.4194, speed: 65kmh, timestamp: ... }

2. GPS pings → Kafka (1.6M events/sec)

3. Traffic Processing Service:
   a. Map each GPS point to a road segment (map matching)
   b. Calculate average speed on each road segment
   c. Compare to historical average → detect congestion

4. Traffic DB updated every 30-60 seconds per segment

5. Routing service uses real-time traffic weights:
   If segment usually takes 5 min but traffic shows 15 min → use 15 min

6. Route is periodically re-evaluated during navigation:
   "Traffic jam ahead. Rerouting..."
```

---

## High-Level Architecture

```
                         ┌──────────────┐
Mobile/Web ─────────────▶│ Load Balancer│
                         └──────┬───────┘
                                │
             ┌──────────────────▼──────────────────┐
             │            API Gateway              │
             └──┬──────────┬──────────┬────────────┘
                │          │          │
        ┌───────▼──┐  ┌────▼─────┐ ┌──▼──────────┐
        │  Map     │  │ Routing  │ │  Search     │
        │ Tile Svc │  │ Service  │ │  Service    │
        └────┬─────┘  └─────┬────┘ └──┬──────────┘
             │              │         │
    ┌────────▼─────┐    ┌───▼────┐  ┌─▼──────────┐
    │  CDN         │    │ Graph  │  │Elasticsearch│
    │ (CloudFront) │    │  DB    │  │  (places)  │
    │  Tile cache  │    │(Postgr.│  └────────────┘
    └──────────────┘    │+PostGIS│
             │          └───┬────┘
    ┌────────▼────┐         │
    │  S3 / GCS   │    ┌────▼──────┐
    │  (all tiles)│    │ Traffic   │
    └─────────────┘    │   DB      │
                       │(TimescaleDB│
                       └─────┬──────┘
                             │
                       ┌─────▼──────┐
                       │   Kafka    │
                       │(GPS pings) │
                       └────────────┘
```

---

## Map Tile Generation

```
Source data:
  - OpenStreetMap (OSM) raw data: ~100 GB
  - Satellite imagery: petabytes
  - Business data, POIs: additional sources

Pre-rendering pipeline (runs on data updates):
  1. Download latest OSM data
  2. Import into PostGIS database
  3. Run tile rendering service (Mapnik / custom renderer)
  4. Generate PNG/WebP tiles for zoom levels 0-18
  5. Upload to S3, invalidate CDN cache for changed tiles

Zoom levels and tile count:
  Zoom 0:  1 tile
  Zoom 5:  1,024 tiles
  Zoom 10: 1,048,576 tiles
  Zoom 15: 1 billion tiles
  Zoom 18: 68 billion tiles (building level)

Total: ~5 PB of tile images
```

---

## ETA Calculation

```
ETA = Sum of time for each road segment along the route

Each segment time = (segment length) / (current speed)

Current speed sources:
  1. Real-time GPS data (crowd-sourced from users)
  2. Historical speed patterns (Monday 9am on Highway 101 = 20 mph)
  3. Incident reports (accidents, road closures)

ML model combines all three:
  predicted_speed = f(real_time_data, historical_pattern, incidents)
  
ETA error margin: typically ±10-20%
Re-calculated every 30-60 seconds during navigation
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Map format | Pre-rendered tiles + CDN | Fast to serve, no compute at request time |
| Routing algorithm | Contraction Hierarchies | Sub-second on global graphs |
| Traffic source | Crowd-sourced GPS | Real-time, scales with user base |
| Graph storage | PostgreSQL + PostGIS | Spatial queries, mature ecosystem |
| Search | Elasticsearch | Geo search + full-text |

---

*Difficulty: ⭐⭐⭐⭐☆ Advanced | Next: [Uber](uber.md)*
