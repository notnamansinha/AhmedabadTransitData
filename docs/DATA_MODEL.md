# Data Model & Verification Specifications

This document outlines the entity model, field-level representations, and topological verification criteria governing the Ahmedabad Multimodal Transit Dataset.

---

## 1. Unified Multimodal Entities

The dataset integrates three primary modes of public mass transit into a single relational graph:
- **Municipal Bus (AMTS):** High-density surface bus operations with extensive capillary neighborhood coverage.
- **Bus Rapid Transit (BRT / Janmarg):** Median-separated high-capacity bus corridors with dedicated platforms.
- **City Metro (GMRC Phase-1):** Grade-separated heavy rail transit across the North-South and East-West corridors.

### Core Tables & Relationships
1. **`stops`:** Physical boarding platforms and station facilities.
   - Primary Key: `stop_id` (prefixed by agency, e.g. `brt-is`, `metro-blue-10`, `municipal_bus-1002`).
   - Spatial Coordinates: WGS84 (`lat`, `lon`).
   - Clustering: `interchange_group_id` for co-located stops across agencies within 150m walking radius.
2. **`routes`:** Directed service alignments and pattern variants.
   - Primary Key: `route_id` (e.g. `brt-1D`, `municipal_bus-300-D`).
   - Spatial Vector: GeoJSON `LineString` describing full alignment geometry.
   - Schedules: `first_departure`, `last_departure`, and operating days.
3. **`route_stops`:** Ordered stop sequences defining passenger boarding journeys.
   - Composite Primary Key: `(route_id, sequence)`.
   - Traversal Timing: `median_minutes_to_next` representing inter-stop transit time.
4. **`fares`:** Origin-destination passenger tariff matrix.
   - Composite Primary Key: `(agency, from_stop_id, to_stop_id, service_class)`.
   - Point-to-Point Tariff: `fare_inr` validated against approved fare stages.
5. **`segment_times`:** Empirical stop-to-stop segment run times.
   - Composite Primary Key: `(agency, from_stop_id, to_stop_id)`.
   - Traversal Metric: `median_minutes` and observation sample counts.

---

## 2. Topological Interchange & Transfer Model

### Spatial Clustering
- **Radius Threshold:** 150 meters.
- **Evaluation:** Co-located stops from different operating modes are clustered into discrete `interchange_group_id` groupings, enabling cross-modal passenger transfers.

### Transfer Edges
- **Pedestrian Walk Speed:** Calibrated at $1.2\text{ m/s}$ ($4.32\text{ km/h}$).
- **Proximity Window:** Up to 500 meters for multi-modal transfer generation.
- **Hub Overrides:** High-friction pedestrian complexes (e.g., Kalupur Railway/Metro/BRT interchange, Old High Court multi-level metro transfer) include calibrated walking minutes reflecting real concourse navigation.

---

## 3. Schema & Integrity Verification Rules

1. **Schema Conformance:** Every record must validate against strict JSON Schemas (`schemas/stop.schema.json`, `schemas/route.schema.json`, `schemas/fare.schema.json`).
2. **Geographic Bounding Box:** All coordinates must fall strictly within the Ahmedabad metropolitan coordinate boundary:
   $$22.5^\circ\text{N} \le \text{Latitude} \le 23.5^\circ\text{N}$$
   $$72.2^\circ\text{E} \le \text{Longitude} \le 73.0^\circ\text{E}$$
3. **Sequence Continuity:** Stop sequence numbers along each route variant must be monotonic and non-negative.
4. **Tariff Sanity:** All fare matrix entries must fall within approved municipal transit brackets ($\text{INR } 4.00 \le \text{Fare} \le \text{INR } 50.00$) with valid origin and destination references.
