# Why Can't Ahmedabad Figure Out Its Own Bus System?

**I scraped, cleaned, and unified every bus stop, metro station, BRT platform, route, and fare in Ahmedabad into one dataset. Here's what I found.**

[![MIT License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10+-3776AB?logo=python&logoColor=white)](scripts/)
[![5,411 stops](https://img.shields.io/badge/stops-5%2C411-ff6b6b)](data/processed/csv/stops.csv)
[![881 routes](https://img.shields.io/badge/routes-881-ffd93d)](data/processed/csv/routes.csv)
[![50k+ fares](https://img.shields.io/badge/fare%20pairs-50%2C291-4ecdc4)](data/processed/csv/fares.csv)
[![SQLite DB](https://img.shields.io/badge/database-23MB%20SQLite-6c5ce7)](data/processed/sqlite/transit.db)

> **Naman Kumar Sinha** · Ahmedabad University · September 2026  
> Built because no one else would.

---

## The Problem No One Talks About

Ahmedabad has **three separate transit systems** serving 8 million people, and none of them talk to each other.

The **AMTS municipal buses** have been running since 1947. They cover every neighbourhood — 4,774 stops, 772 route variants, everything from the walled city lanes of Bhadra to the sprawling suburbs past Bopal. Then there's **Janmarg BRTS**, launched in 2009, running dedicated median corridors with 584 enclosed stations. And since 2022, the **GMRC Metro** has been operating 53 grade-separated stations on two lines cutting east-west and north-south across the city.

Three systems. Three separate datasets. Three incompatible formats. **Zero unified feed.**

You cannot, as of today, open Google Maps and get a transit route that says "take AMTS Bus 89 for 12 stops, walk 3 minutes to Kalupur Metro, take the Blue Line to Thaltej, then catch BRTS Route 4 to your destination." That information simply doesn't exist in any structured, machine-readable form.

Until now.

---

## What's Actually In This Repo

I built a Python pipeline that ingests raw data from all three transit operators, cleans it, validates it against strict schemas, cross-references coordinates, and spits out a single unified dataset. Everything is committed — raw inputs, processed outputs, the scripts themselves. You can reproduce the entire thing in under 30 seconds.

Here's the full inventory:

| What | Count | Why It Matters |
|:---|---:|:---|
| Transit stops (all three modes) | **5,411** | Every bus stop, BRT platform, and metro station in the city |
| Geocoded with verified coordinates | **5,211** | 96.3% spatial coverage — good enough for routing |
| Route variants | **881** | Every direction, short-cut, and express variant tracked |
| Unique public route numbers | **275** | What passengers actually see on the bus display |
| Ordered stop sequences | **37,220** | "This bus goes from stop A to B to C to..." for every route |
| Origin-destination fare pairs | **50,291** | How much it costs to get from any stop to any other stop |
| Cross-modal interchange clusters | **607** | Groups of stops from different agencies within walking distance |
| Stop-to-stop travel time segments | **7,790** | How long each leg actually takes |

Everything ships as a **23 MB SQLite database**, plus CSV, GeoJSON, and JSON exports. Ready to plug into any routing engine, analytics tool, or app.

---

## The Numbers That Tell the Story

| | AMTS Buses | Janmarg BRTS | Metro | Combined |
|:---|:---:|:---:|:---:|:---:|
| **Stops** | 4,774 | 584 | 53 | **5,411** |
| **With coordinates** | 4,575 (95.8%) | 583 (99.8%) | 53 (100%) | **5,211** |
| **Route variants** | 772 | 109 | 4 | **881** |
| **Fare pairs mapped** | 10,863 | 36,672 | 2,756 | **50,291** |
| **Cheapest ticket** | ₹4 | ₹5 | ₹5 | ₹4 |
| **Most expensive** | ₹50 | ₹50 | ₹40 | ₹50 |
| **Median fare** | ₹18 | ₹20 | ₹20 | ₹20 |
| **Longest route (stops)** | 121 | 54 | 32 | 121 |
| **Median stops/route** | 43 | 25 | 20 | 41 |

---

## I. 4,774 Bus Stops and Nobody Has a Map

AMTS is the workhorse. It's been grinding through Ahmedabad's streets for nearly 80 years. 772 route variants, 4,774 stops — it goes *everywhere*. But roughly 200 stops have dodgy coordinates, and the naming is a mess. "Isanpur Cross Road" and "Isanpur X Road" and "Isanpur Crossing" are three names for what might be the same physical pole.

The pipeline handles this. It deduplicates by proximity (flagging 2,032 potential duplicates), cross-checks against OpenStreetMap, and assigns every stop a stable ID. After cleaning: 4,575 stops with verified WGS84 coordinates. That's 95.8% spatial coverage for a bus network that predates the internet.

BRTS is the easy one — 584 enclosed platforms, 99.8% geocoded, professional infrastructure. Metro is perfect — 53 stations, 100% accurate, because they were built this decade.

---

## II. The ₹20 Ride and the Hidden Fare Penalty

Across all three systems, the median fare is **₹20** (about $0.24 USD). That gets you a decent ride on any single mode.

But here's the catch: there's no integrated ticketing. If your commute requires switching from an AMTS bus to the Metro to a BRTS corridor — which is the *entire point* of having three transit modes — you pay three separate fares. A trip that should cost ₹20 on an integrated system costs ₹40–60 as three separate tickets.

The fare data makes this painfully visible:

- **58% of AMTS trips** cost ₹20 or less — it's genuinely cheap
- **BRTS fares** cluster tightly around ₹15–25 — predictable, distance-based
- **Metro fares** range ₹5–40 — cheaper for short hops, expensive end-to-end

The dataset includes all 50,291 origin-destination fare pairs. Query any two stops, get the exact price. This is the kind of data that makes fare integration analysis actually possible.

---

## III. The 121-Stop Bus Route and Other Curiosities

The longest route in the network is **AMTS Route 300-D** — the Circular Ring Road. It has **121 sequential stops**, tracing the full perimeter of Ahmedabad's arterial ring road before looping back. That's a single bus route with more stops than most cities' entire transit systems.

Meanwhile, BRTS routes are lean — median 25 stops, designed for speed with 5–10 minute headways. The contrast tells you everything about how these two systems were designed for completely different purposes: AMTS is the capillary network that reaches every corner, BRTS is the arterial express.

The pipeline tracks **37,220 ordered route-stop linkages** — meaning for every route variant, the exact sequence of stops the vehicle visits, in order. This is what routing engines need.

---

## IV. 607 Interchange Clusters (The Whole Point)

This is the part I'm most proud of.

I computed the walking distance between every pair of stops across different agencies. Any stops within **150 meters** of each other get grouped into an "interchange cluster." Result: **607 clusters linking 1,833 stops**.

That means **one-third of all transit stops in Ahmedabad are within a 3-minute walk of a stop on a different system.** The physical infrastructure for seamless transfers already exists. It's the data layer — and the fare policy — that's missing.

For the Metro specifically, I evaluated all 53 stations against nearby BRT and bus stops within 500m and built **39 dedicated interchange nodes** with calibrated walk times:

| Interchange | What Connects | Walk Time |
|:---|:---|:---:|
| Kalupur Station | Underground Metro ↔ Street-level BRTS ↔ AMTS | 5.0 min |
| Old High Court | Metro Blue Line ↔ Metro Red Line (concourse transfer) | 3.5 min |
| Sabarmati Station | Metro ↔ BRTS ↔ Railway | 4.0 min |
| Ranip Hub | Metro ↔ BRTS (elevated skywalk) | 2.5 min |
| Gujarat University | Metro ↔ BRTS ↔ AMTS | 2.5 min |
| Commerce Six Roads | Metro ↔ BRTS ↔ AMTS | 2.5 min |
| Apparel Park | Metro ↔ BRTS (integrated plaza) | 2.0 min |
| Thaltej Gam | Metro ↔ BRTS | 3.5 min |

These walk times aren't just Haversine distance divided by walking speed. Kalupur requires navigating an underground concourse, crossing a railway plaza, and reaching a street-level median platform — that's why it's 5 minutes even though the straight-line distance is short.

All of this ships as `interchange_nodes.json` (39 hubs) and `transfer_edges.json` (14,700+ bidirectional walking edges).

---

## V. How the Pipeline Works

```
data/raw/                      Raw JSON dumps from all three operators
    ├── brt/                   109 route files + stops + fares
    ├── municipal_bus/         772 route files + stops + fares  
    ├── metro/                 Station tables + fare matrix
    └── osm/                   OpenStreetMap cross-reference data

        │
        ▼  scripts/verify/normalize.py
        
data/normalized/               Schema-validated, cleaned records
    ├── stops.json             5,411 stops
    ├── routes.json            881 routes with geometries
    ├── fares.json             50k+ fare pairs
    └── verification.json      What got flagged during cleaning

        │
        ▼  scripts/verify/validate.py (against schemas/*.json)
        ▼  scripts/export/build_outputs.py
        ▼  scripts/export/build_interchange_nodes.py
        
data/processed/                Production-ready outputs
    ├── sqlite/transit.db      23.3 MB indexed relational database
    ├── csv/                   RFC 4180 tables (stops, routes, fares, segments)
    ├── geojson/               Point + LineString FeatureCollections
    ├── json/                  Normalized JSON feeds
    └── transit/
        ├── data/              Interchange nodes + transfer edges
        └── router/            TypeScript Dijkstra multimodal router
```

Zero pip dependencies for the core pipeline. It runs on stdlib Python — `json`, `sqlite3`, `csv`, `math`, `pathlib`. That's it.

---

## VI. The Database

[`data/processed/sqlite/transit.db`](data/processed/sqlite/transit.db) — 23.3 MB, 5 indexed tables:

```sql
-- 5,411 stops across three agencies
SELECT agency, COUNT(*), 
       ROUND(100.0 * SUM(CASE WHEN lat IS NOT NULL THEN 1 ELSE 0 END) / COUNT(*), 1) as geocoded_pct
FROM stops GROUP BY agency;
-- municipal_bus | 4774 | 95.8%
-- brt           |  584 | 99.8%  
-- metro         |   53 | 100.0%

-- Find multimodal interchange hubs
SELECT interchange_group_id, COUNT(DISTINCT agency) as modes, 
       GROUP_CONCAT(DISTINCT agency) as agencies
FROM stops WHERE interchange_group_id IS NOT NULL
GROUP BY interchange_group_id HAVING modes >= 2
ORDER BY COUNT(*) DESC LIMIT 5;

-- Cheapest way between two stops
SELECT from_stop_name, to_stop_name, fare_inr, agency
FROM fares WHERE from_stop_name LIKE '%Kalupur%' AND to_stop_name LIKE '%Bopal%'
ORDER BY fare_inr;
```

Full schema: `stops`, `routes`, `route_stops` (37,220 sequenced entries), `fares` (50,291 OD pairs), `segment_times` (7,790 segments).

---

## VII. Validation

Every record passes through JSON Schema validation:

```
$ python -m scripts.verify.validate data/normalized/stops.json schemas/stop.schema.json
OK  5411 record(s) validated against stop.schema.json

$ python -m scripts.verify.validate data/normalized/routes.json schemas/route.schema.json  
OK  881 record(s) validated against route.schema.json

$ python -m scripts.verify.validate data/normalized/fares.json schemas/fare.schema.json
OK  50701 record(s) validated against fare.schema.json
```

Every coordinate is checked against the Ahmedabad bounding box (22.5°–23.5°N, 72.2°–73.0°E). Every route sequence is verified monotonic. Every fare falls within ₹4–₹50. SHA-256 checksums in `data/processed/checksums.csv`.

---

## Run It Yourself

Everything rebuilds from the committed raw data. No API keys needed.

```bash
git clone https://github.com/notnamansinha/ahmedabad-transit-gtfs-pipeline.git
cd ahmedabad-transit-gtfs-pipeline

# Rebuild everything from raw data (takes ~20 seconds)
python scripts/run_all.py --skip-scrape

# Try the route planner
python scripts/query/plan_route.py "Kalupur" "Bopal"
```

---

## Why This Matters

Ahmedabad is building world-class transit infrastructure — dedicated BRT corridors, a two-line metro, an extensive bus network — but treating each system as if the others don't exist. The data proves that the physical transfer points are already there. 607 interchange clusters. 1,833 stops within walking distance of another mode.

The missing piece isn't concrete or steel. It's a CSV file.

---

## Cite This

```bibtex
@dataset{sinha2026ahmedabad,
  author       = {Sinha, Naman Kumar},
  title        = {Ahmedabad Multimodal Transit Dataset: Unified Stops, Routes, Fares, and Interchange Graph for AMTS, Janmarg BRTS, and GMRC Metro},
  year         = {2026},
  publisher    = {GitHub},
  url          = {https://github.com/notnamansinha/ahmedabad-transit-gtfs-pipeline}
}
```

**License:** Code is [MIT](LICENSE). Data attribution in [NOTICE](NOTICE).
