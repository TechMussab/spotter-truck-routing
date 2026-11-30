# Weather-Aware Truck Routing: Technical Documentation

This document describes how the application works, how every rule is implemented, and why the main design choices were made. For a quick start, see `README.md`. For a guided demo script, see `walkthrough.md`.

## Contents

1. [What the app does](#1-what-the-app-does)
2. [Live links and repositories](#2-live-links-and-repositories)
3. [Architecture](#3-architecture)
4. [Backend](#4-backend)
5. [Frontend](#5-frontend)
6. [API reference](#6-api-reference)
7. [Risk rules and how they are implemented](#7-risk-rules-and-how-they-are-implemented)
8. [Route scoring and recommendation](#8-route-scoring-and-recommendation)
9. [The 0 to 48 hour heatmap](#9-the-0-to-48-hour-heatmap)
10. [Performance](#10-performance)
11. [Error handling and edge cases](#11-error-handling-and-edge-cases)
12. [Configuration](#12-configuration)
13. [Running locally](#13-running-locally)
14. [Testing](#14-testing)
15. [Deployment](#15-deployment)
16. [Assumptions, limitations and trade-offs](#16-assumptions-limitations-and-trade-offs)
17. [Requirement coverage](#17-requirement-coverage)

---

## 1. What the app does

A dispatcher enters an origin, a destination, a departure time and a load weight. The app:

1. Finds 3 driving routes.
2. Drops a checkpoint every 10, 25 or 50 miles along each route and estimates the truck's arrival time (ETA) at each one.
3. Looks up the forecast for each checkpoint at its ETA (wind, rain, snow).
4. Classifies each checkpoint as Low, Moderate, High, Severe or No Travel, applying the load weight rules.
5. Ranks the routes and recommends one.
6. Shows everything on a map, with a weather heatmap over the trip corridor and a 0 to 48 hour slider.

All data comes from live public APIs. Nothing is mocked.

## 2. Live links and repositories

| Item | URL |
|------|-----|
| Frontend (hosted) | https://spotter-frontend-sigma.vercel.app |
| Backend API (hosted) | https://spotter-backend-ten.vercel.app/api/ |
| Health check | https://spotter-backend-ten.vercel.app/api/health/ |
| Frontend repository | https://github.com/TechMussab/spotter-frontend |
| Backend repository | https://github.com/TechMussab/spotter-backend |

The backend and frontend are separate repositories so each deploys on its own. This parent folder holds the project-level documentation.

```
spotter/
├── README.md              Project overview and quick start
├── DOCUMENTATION.md       This file
├── walkthrough.md         Demo script covering every user flow
├── backend/               Django REST API (own git repo)
└── frontend/              React + TypeScript UI (own git repo)
```

## 3. Architecture

```mermaid
flowchart LR
    U[Dispatcher in browser] --> FE[React + MapLibre frontend]
    FE -->|POST /api/routes/analyze/| BE[Django REST backend]
    BE --> G[Nominatim<br/>geocoding]
    BE --> R[OSRM<br/>routing]
    BE --> W[Open-Meteo<br/>weather]
```

### Request flow for one analysis

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant API as Django view
    participant G as Nominatim
    participant R as OSRM
    participant W as Open-Meteo
    FE->>API: POST /api/routes/analyze/
    API->>API: Validate input
    API->>G: Geocode origin, destination
    API->>R: Get up to 3 routes
    loop each route
        API->>API: Sample checkpoints and ETAs
        API->>W: Batched forecast for all checkpoints
        API->>API: Classify risk, score route
    end
    API->>API: Rank routes, recommend
    API->>W: Batched forecast for heatmap grid cells
    API-->>FE: routes, ranking, heatmap, warnings
```

### Why this shape

- **Service layer.** Each external dependency and each piece of logic lives in its own module under `backend/routing/services/`. The view only orchestrates. This keeps the risk and ranking logic pure and easy to unit test.
- **One request, one payload.** The analyze response already contains the full 49-hour heatmap, so moving the slider needs no further network calls.
- **Free, key-less APIs.** Nominatim, OSRM and Open-Meteo need no API keys, so the project runs for anyone who clones it.

## 4. Backend

Django 5 with Django REST Framework. Entry point: `backend/core/`. Application code: `backend/routing/`.

| File | Responsibility |
|------|----------------|
| `views.py` | `health_check`, `route_preview`, `route_analyze`. Orchestrates the services and maps failures to HTTP errors |
| `serializers.py` | Validates the request (see section 6) |
| `exceptions.py` | Custom DRF exception handler that returns errors as JSON with `error` and `error_type` keys |
| `services/geocoding.py` | Nominatim lookup, 24 hour cache, retries |
| `services/routing_engine.py` | OSRM routes, alternatives, waypoint fallback, truck speed factor |
| `services/checkpoints.py` | Walks the route polyline and produces checkpoints with ETAs |
| `services/weather_service.py` | Open-Meteo client: batched, parallel, cached |
| `services/risk_engine.py` | Threshold classification and load weight rules |
| `services/route_scorer.py` | Miles per risk tier, distance-weighted average risk |
| `services/recommender.py` | Ranks routes, writes the recommendation text and warnings |
| `services/heatmap_service.py` | Builds the corridor grid with 49 hours of weather and risk per cell |
| `tests.py` | 47 unit and integration tests |

### 4.1 Geocoding

`geocode(query)` calls Nominatim, returns `lat`, `lon` and a display name, and caches results for 24 hours. Requests send a descriptive `User-Agent`, as the Nominatim usage policy requires. Rate limits and server errors are retried with a short back-off. "Not found" and "service down" are separate exceptions so the API can return 400 or 502 respectively.

### 4.2 Routing

`get_routes()` asks OSRM for the driving route with `alternatives=true`. OSRM often returns fewer than 3 routes, so when fewer come back the engine requests extra routes through a waypoint offset to the north and to the south of the direct line. A new route is only accepted if it differs from the ones already found. If it is still short, it retries with larger offsets. Routes are labelled "Primary Highway", "Northern Alternate" and "Southern Alternate" (with "Scenic Corridor" and "Secondary Route" used by the larger-offset retries).

OSRM's public server uses a car profile. Durations are multiplied by 1.15 as a simple approximation of slower truck speeds.

### 4.3 Checkpoint sampling and ETA

`sample_checkpoints()` walks the route geometry and drops a checkpoint every N miles (N is 10, 25 or 50):

- The distance along the polyline is accumulated with the Haversine formula (Earth radius 3958.8 miles).
- When a checkpoint falls inside a segment, its position is linearly interpolated between the two surrounding coordinates.
- The first checkpoint is the origin (mile 0). The destination is always added as the last checkpoint.
- **ETA** = departure time + (distance along route / average speed). The average speed is the route's total distance divided by its total duration, so each route has its own pace.
- Each checkpoint also carries the road name from the route steps.

### 4.4 Weather

`WeatherService.get_weather_for_checkpoints()` fetches the forecast for all checkpoints of a route in batched requests and picks the right hour for each:

1. Parse every ETA and convert to UTC.
2. Pick one date range that covers all of them.
3. Call `fetch_forecast_batch()`: coordinates are rounded to 0.01 degrees (about 1 km), de-duplicated, served from cache where possible, then sent to Open-Meteo in chunks of 50 locations using 6 parallel workers.
4. The hourly data is requested in UTC starting at midnight, so hour index = whole hours between that midnight and the ETA (rounded to the nearest hour). The index is clamped to the available range.

Open-Meteo variables used: `wind_speed_10m` (mph), `rain` (inches), `snowfall` (inches), `temperature_2m` (Fahrenheit). Because the data is hourly, an hourly total in inches equals a rate in inches per hour.

If an ETA is more than 2 hours past the end of the available forecast, the last value is used and the response carries a warning.

### 4.5 Risk, scoring, recommendation, heatmap

Covered in sections 7, 8 and 9.

## 5. Frontend

React 18, TypeScript, Vite, Tailwind CSS, `react-map-gl` with MapLibre GL, Lucide icons.

```
frontend/src/
├── App.tsx                       State and layout
├── api/routingApi.ts             Backend client, error mapping, health check
├── types/routing.ts              TypeScript types matching the API response, risk colours
└── components/
    ├── TripForm.tsx              Trip inputs
    ├── RouteCards.tsx            Route comparison cards
    ├── RouteMap.tsx              Map, routes, checkpoints, popups, legend
    ├── WeatherHeatLayer.tsx      Soft weather overlay
    ├── ForecastHeatmapBar.tsx    Toggle, play/pause, 0 to 48 hour slider
    ├── ConnectionBadge.tsx       API online/offline indicator
    └── LoadingSkeleton.tsx       Loading placeholders
```

### 5.1 State

`App.tsx` holds the state: loading flag, error, analysis result, selected route id, sidebar open/closed, heatmap visibility and the slider hour. After a successful analysis the recommended route is selected automatically.

### 5.2 Trip form

| Field | Behaviour |
|-------|-----------|
| Origin, Destination | Free text. No autocomplete. The backend geocodes the text |
| Departure date and time | `datetime-local` picker. Sent as UTC |
| Load weight | Number input, 0 to 80,000 lb, with preset chips (18k, 35k, 45k, 60k, 80k) |
| Checkpoint interval | 10, 25 or 50 miles (default 25) |

The submit button is disabled until both locations are filled in, and shows a spinner while the request runs.

### 5.3 Route cards

One card per route, sorted by rank. Each card shows rank, label, a "Recommended" badge, distance, duration, average risk out of 5, miles in each risk tier, the recommendation reason, and up to 2 warnings. A purple banner appears when the route contains No Travel miles. Clicking a card selects the route on the map.

### 5.4 Map

- The selected route is a thick blue line, the others are thinner grey lines.
- Checkpoints of the selected route are coloured dots (green to purple by risk). Clicking one opens a popup with mile marker, risk badge, road, ETA, wind, rain, snow, the base risk, the final risk, and the load rule explanation if one applied.
- Start and End pins mark the ends of the route.
- The map zooms to fit all routes after each analysis.
- A legend explains risk colours and line styles.

### 5.5 Heatmap and slider

The overlay is described in section 9. The control bar has a toggle, a play/pause button (steps one hour every 100 ms and loops), the slider, the clock time for the chosen hour, and a colour legend.

### 5.6 Layout and states

- Responsive: the sidebar becomes a slide-over panel on small screens.
- While loading, skeleton placeholders replace the cards and cover the map.
- Errors show in the form and in a dismissible banner. Warnings from the backend show in an amber banner over the map.
- The connection badge calls `/api/health/` on load and every 30 seconds.

## 6. API reference

Base URL: `https://spotter-backend-ten.vercel.app/api` (locally `http://localhost:8000/api`).

### `GET /health/`

```json
{ "status": "ok" }
```

### `POST /routes/analyze/`

Request:

```json
{
  "origin": "Denver, CO",
  "destination": "Kansas City, MO",
  "departure_datetime": "2026-12-01T08:00:00Z",
  "load_weight_lbs": 45000,
  "sample_interval_miles": 25
}
```

| Field | Type | Rules |
|-------|------|-------|
| `origin` | string | Required, not blank, up to 500 characters |
| `destination` | string | Required, not blank, up to 500 characters |
| `departure_datetime` | ISO 8601 | Required. No more than 1 hour in the past and no more than 7 days ahead (the forecast limit) |
| `load_weight_lbs` | integer | 0 to 80,000. Default 40,000 |
| `sample_interval_miles` | integer | 10, 25 or 50. Default 25 |

Response (shortened, and the numbers are illustrative, not real output):

```json
{
  "origin": { "query": "Denver, CO", "lat": 39.73, "lon": -104.98, "display_name": "Denver, Colorado, USA" },
  "destination": { "query": "Kansas City, MO", "lat": 39.10, "lon": -94.58, "display_name": "Kansas City, Missouri, USA" },
  "departure_datetime": "2026-12-01T08:00:00+00:00",
  "load_weight_lbs": 45000,
  "sample_interval_miles": 25,
  "routes": [
    {
      "id": "…",
      "label": "Primary Highway",
      "distance_miles": 606.4,
      "duration_hours": 10.1,
      "geometry": { "type": "LineString", "coordinates": [[-104.98, 39.73]] },
      "steps": [{ "instruction": "Depart on I-70", "road_name": "I-70", "distance_miles": 12.3, "duration_minutes": 14.0 }],
      "checkpoints": [
        {
          "index": 0, "lat": 39.73, "lon": -104.98,
          "cumulative_miles": 0, "elapsed_hours": 0,
          "eta": "2026-12-01T08:00:00+00:00",
          "road_segment": "I-70",
          "weather": { "wind_mph": 9.0, "rain_in_per_hr": 0.0, "snow_in_per_hr": 0.0, "temperature_f": 32.7, "forecast_time": "2026-12-01T08:00" },
          "risk": {
            "risk_level": "Low", "risk_level_numeric": 1,
            "base_risk_level": "Low", "base_risk_level_numeric": 1,
            "load_rule_applied": false, "reason": "Low risk - all conditions within safe thresholds",
            "hazards": [], "wind_risk": "Low", "rain_risk": "Low", "snow_risk": "Low"
          }
        }
      ],
      "score": {
        "mileage_by_risk": { "low_miles": 590.0, "moderate_miles": 16.4, "high_miles": 0, "severe_miles": 0, "no_travel_miles": 0, "total_miles": 606.4 },
        "average_risk_score": 1.05, "max_risk_level": "Moderate", "has_no_travel": false,
        "risk_summary": "…"
      },
      "ranking": { "rank": 1, "is_recommended": true, "recommendation_reason": "…", "warnings": [] }
    }
  ],
  "recommended_route_id": "…",
  "recommendation_summary": "Primary Highway recommended: …",
  "has_safe_route": true,
  "heatmap": {
    "start_time": "2026-12-01T08:00:00+00:00",
    "hours": 48,
    "cell_size_deg": 0.25,
    "cells": [
      { "lat": 39.625, "lng": -104.875, "risk_level": [1, 1, 2], "wind_mph": [9, 11, 27], "rain_in_hr": [0.0, 0.0, 0.0], "snow_in_hr": [0.0, 0.0, 0.0] }
    ]
  },
  "warnings": [],
  "generated_at": "2026-11-30T12:00:00+00:00"
}
```

In a real response each heatmap array has 49 values (hours 0 to 48). The example is shortened.

Routes are returned sorted by rank, so `routes[0]` is the recommendation.

### `POST /routes/preview/`

Same request. Returns routes with checkpoints and weather but no risk scoring, ranking or heatmap. The frontend does not use it.

### Errors

Errors raised by the view are JSON with `error` and `error_type`, plus `details` when there is more to say:

```json
{ "error": "Could not find origin location: …", "error_type": "geocoding_error" }
```

Errors that DRF raises itself (for example a malformed JSON body) also carry `error` and `error_type`, but `error_type` is the exception class name and a `status_code` field is added.

| Status | `error_type` | Cause |
|--------|--------------|-------|
| 400 | `validation_error` | Bad or missing field. `details` lists field errors |
| 400 | `geocoding_error` | Origin or destination not found |
| 422 | `routing_error` | No drivable route between the two points |
| 502 | `service_unavailable` | Nominatim or OSRM unavailable or rate limited |

Weather problems do not fail the request. They produce a warning and calm default values for the affected checkpoints (see section 11).

## 7. Risk rules and how they are implemented

Implemented in `services/risk_engine.py`.

### 7.1 Thresholds

| Level | Wind (mph) | Rain (in/hr) | Snow (in/hr) |
|-------|-----------|--------------|--------------|
| Low (1) | below 25 | below 0.10 | below 0.5 |
| Moderate (2) | 25 to under 35 | 0.10 to under 0.25 | 0.5 to under 1.0 |
| High (3) | 35 to under 45 | 0.25 to under 0.50 | 1.0 to under 2.0 |
| Severe (4) | 45 to under 55 | 0.50 to 1.00 | 2.0 to 3.0 |
| No Travel (5) | 55 or more | above 1.00 | above 3.0 |

Internally the levels are numbered 1 to 5 so they can be averaged. They map one to one to the five named tiers.

**Boundary choices.** The brief's ranges touch or overlap at some values (for example 0.25 in/hr appears in both Moderate and High). The code treats each lower bound as inclusive, so 0.25 in/hr is High. The two top tiers are the exception: "above 1.00" rain and "above 3.0" snow use a strict comparison, so exactly 1.00 in/hr is Severe and exactly 3.0 in/hr is Severe.

### 7.2 Checkpoint risk

Base risk is the highest of the wind, rain and snow levels at the checkpoint. The checkpoint also records which hazards caused it, so the UI can explain it.

### 7.3 Load weight rules

Applied after the base risk, only ever raising the level:

| Wind | Load | Result |
|------|------|--------|
| 55 mph or more | any | No Travel |
| 45 to under 55 mph | over 30,000 lb | No Travel |
| 35 to under 45 mph | over 40,000 lb | Severe (if base risk is lower) |

The ranges are written as half-open intervals on purpose. Forecast wind speeds are decimals, so a range written as "45 to 54" would leave 54.5 mph with no rule. A test covers this case.

When a load rule changes the result, the checkpoint stores `load_rule_applied: true`, the base level, the final level and a sentence explaining why. The map popup shows that sentence.

## 8. Route scoring and recommendation

### 8.1 Scoring (`route_scorer.py`)

Each checkpoint covers the distance since the previous checkpoint. That distance is added to the tier of the checkpoint's risk, which gives miles in each tier. The average risk is distance-weighted:

```
average_risk = sum(risk_level_numeric × segment_miles) / sum(segment_miles)
```

The result is between 1.0 (all Low) and 5.0 (all No Travel).

### 8.2 Ranking (`recommender.py`)

Routes are sorted by this tuple, lowest first:

```
(no_travel_miles, severe_miles, high_miles, average_risk_score, duration_hours)
```

| Priority | Criterion | Source |
|----------|-----------|--------|
| 1 | Fewest No Travel miles | Added by this project |
| 2 | Fewest Severe miles | Brief |
| 3 | Fewest High miles | Brief |
| 4 | Lowest average risk | Brief |
| 5 | Shortest travel time | Brief |

The brief lists four criteria. This project puts No Travel miles first, because a route that is closed to travel should never beat one that is open, even if it has fewer Severe miles. If no route has No Travel miles, the order is exactly the brief's.

Because the comparison is a tuple, a later criterion only matters when all earlier ones tie exactly.

Each route also gets a numeric `recommendation_score` (weighted sum of the same values). It is for display and is not used to order routes.

### 8.3 Messages

- The recommended route gets a reason such as "avoids all No Travel conditions, lowest average risk, fastest at 10.1 hours".
- Other routes get a short reason, for example "Takes 1.2 hours longer than recommended route".
- If every route has No Travel miles, a prominent safety warning is added and routes are still ranked, so the dispatcher can see the least bad option.

## 9. The 0 to 48 hour heatmap

### 9.1 Backend (`heatmap_service.py`)

The heatmap is a grid of square cells covering the corridor around all 3 routes.

1. **Anchors.** Points are sampled about every 10 miles along each route (each route is measured once and points are found by binary search).
2. **Cell size.** The grid tries sizes from 0.1 to 1.0 degrees and uses the smallest one that stays under 300 cells. Short trips get fine cells, long trips get coarse ones.
3. **Corridor.** A cell is included when its centre is within 30 miles (plus half a cell) of any anchor. Empty cells enclosed on all sides are filled in, so the land between two routes that split apart is covered.
4. **Weather.** One batched, parallel forecast fetch covers all cells.
5. **Per cell, per hour.** For hours 0 to 48 after departure (49 values), the same risk engine as the checkpoints computes the risk, including the load rules. The cell stores four arrays: `risk_level`, `wind_mph`, `rain_in_hr`, `snow_in_hr`.

If the forecast is missing for a cell, that cell defaults to Low with zero weather and a warning is logged. If the whole heatmap fails, the analysis still returns without it.

### 9.2 Frontend (`WeatherHeatLayer.tsx`)

MapLibre fill layers cannot blur, so the overlay is drawn in a canvas:

1. Each cell is painted as a flat rectangle in its risk colour onto a scratch canvas, in Web Mercator space so it lines up with the map.
2. The whole canvas is blurred once. Blurring cells one by one would lighten the borders between them and leave a dotted pattern.
3. The result is shown as an image source with a raster layer under the route lines.
4. Moving the slider only repaints the canvas for the new hour and swaps the image. No network call is made.

Low risk is drawn as a very faint green so the base map stays readable. Moderate, High, Severe and No Travel are amber, orange, red and purple.

On a 300 cell grid, a slider step takes about 3 ms in a headless browser test (the encoded image is about 160 KB). The layer stays mounted when hidden and only its visibility changes, so it keeps its place beneath the route lines.

### 9.3 What the slider means

The slider shows the **corridor weather at time T after departure**. It does not move the truck. The checkpoint dots always show weather at each checkpoint's own ETA, and do not change with the slider. This lets a dispatcher see both "what is the weather where I will be when I get there" (checkpoints) and "how is the storm moving across the corridor" (heatmap).

## 10. Performance

A cold analysis of a long route used to take 1.4 to 2 minutes. It now takes about 4 seconds for Denver to Kansas City and about 13 seconds for Los Angeles to New York (local runs, empty cache, real APIs). Three changes did this:

1. Heatmap weather: one request per cell, run one after another, became batched and parallel.
2. Checkpoint weather: one request per checkpoint became one batched fetch per route.
3. Heatmap grid: the route line was re-measured for every sample point (about 30 seconds on a cross-country route). It is now measured once (about 0.3 seconds).

The full explanation, with numbers, is in `backend/responseTimeFix.md`.

Other measures: results are cached (geocoding 24 hours, weather 30 minutes), requests use connection pooling, and external calls retry with back-off.

## 11. Error handling and edge cases

| Situation | Behaviour |
|-----------|-----------|
| Empty origin or destination | 400 `validation_error` |
| Departure in the past by more than 1 hour, or more than 7 days ahead | 400 `validation_error`. The reason is in `details.departure_datetime`. The frontend currently shows only "Validation failed" and does not display `details` (known gap) |
| Location not found | 400 `geocoding_error` naming origin or destination |
| Geocoder or router down or rate limited | 502 `service_unavailable` |
| No route exists | 422 `routing_error` |
| Weather service down or rate limited | Request succeeds. Affected checkpoints use calm default weather. A warning says so |
| Checkpoint ETA beyond the forecast | Last forecast value is used. A warning says so |
| Open-Meteo returns HTTP 429 | Retried with back-off, then treated as "weather unavailable" |
| Heatmap fails | Analysis still returns. The map simply has no overlay |
| Every route has No Travel miles | All routes still returned and ranked. A safety warning is shown first |
| OSRM returns fewer than 3 routes | Extra routes are created through waypoint offsets |
| Two routes tie on every criterion | Stable sort keeps their original order |

## 12. Configuration

### Backend environment variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `DJANGO_SECRET_KEY` | Django secret key. Set it in production | An insecure placeholder |
| `DJANGO_DEBUG` | `true` for development | `False` |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated hosts | `localhost,127.0.0.1,.vercel.app` |
| `CORS_ALLOWED_ORIGINS` | Comma-separated allowed frontend origins, or `*` | Local dev ports |
| `DATABASE_URL` | Database URL | SQLite file |
| `REDIS_URL` | Enables a shared Redis cache | In-memory cache |

The app defines no database models, so the database holds only Django's own tables.

### Frontend environment variables

| Variable | Purpose |
|----------|---------|
| `VITE_API_BASE_URL` | Backend base URL. It must end with `/api`, for example `https://spotter-backend-ten.vercel.app/api` |

Vite reads this at build time, so redeploy the frontend after changing it.

## 13. Running locally

Requirements: Python 3.11 or newer, Node.js 18 or newer.

```bash
# Backend
cd backend
python -m venv venv
venv\Scripts\activate          # Windows. On macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
copy .env.example .env         # macOS/Linux: cp .env.example .env
python manage.py migrate
python manage.py runserver     # http://localhost:8000
```

```bash
# Frontend (new terminal)
cd frontend
npm install
copy .env.example .env         # set VITE_API_BASE_URL=http://localhost:8000/api
npm run dev                    # http://localhost:5173
```

Quick check that the backend is up: open `http://localhost:8000/api/health/`.

## 14. Testing

```bash
cd backend
python manage.py test routing.tests -v 2
```

47 tests cover:

- Wind, rain and snow thresholds, including exact boundary values and values just below and above them.
- The three load rules, including their boundaries and fractional wind speeds.
- Checkpoint risk assembly (hazard list, base versus final level, explanatory reason).
- Route scoring: miles per tier and the weighted average.
- Ranking: each tie-break level, a complete tie, all routes having No Travel, empty input.
- An end-to-end pipeline test from weather to recommendation.

The tests do not call external APIs.

Frontend checks:

```bash
cd frontend
npx tsc --noEmit        # type check
npm run build           # production build
```

## 15. Deployment

Both apps are on Vercel (free tier, no card needed) and each deploys from its own GitHub repository on every push.

**Backend** (`vercel.json` routes all traffic to `core/wsgi.py` through `@vercel/python`): set `DJANGO_SECRET_KEY`, `DJANGO_DEBUG=False` and `CORS_ALLOWED_ORIGINS` to the frontend URL.

**Frontend**: set `VITE_API_BASE_URL` to the backend URL plus `/api`.

Notes for the hosted backend:

- The first request after idle time is slower (cold start).
- The default cache is in memory and belongs to one serverless instance, so it is only warm while that instance lives. Set `REDIS_URL` for a shared cache.
- Vercel limits how long a function can run. A cross-country trip takes around 13 seconds locally. If a long trip times out in production, raise the function duration limit in `vercel.json` or lower `MAX_CELLS` in `heatmap_service.py`.

## 16. Assumptions, limitations and trade-offs

| Topic | What the app does | Why, and what a production system would do |
|-------|-------------------|--------------------------------------------|
| Speed model | Constant average speed per route (route distance / route duration, plus 15 percent for trucks) | Simple and explainable. A real system would use truck-specific routing and traffic |
| Routing profile | OSRM public car profile | Free and key-less. Production would use a truck profile (for example OpenRouteService HGV) or a self-hosted OSRM |
| Weather matching | Nearest forecast hour to the ETA | Open-Meteo is hourly. Interpolating between hours is possible but changes little |
| Wind | 10 m sustained wind speed, no gusts | Matches the brief's wind rule. Gusts would be more conservative |
| Segment risk | Miles since the previous checkpoint get the risk of the checkpoint at the end | Keeps the arithmetic simple. Smaller intervals make it finer |
| Heatmap | Point-in-time weather per grid cell, up to 300 cells | Keeps the payload to a few hundred KB and the slider instant |
| Geocoding | Plain text, no autocomplete | Autocomplete was not required. It would be a good next step |
| Caching | In-memory by default | Zero setup. Redis supported through `REDIS_URL` |
| Rate limits | Open-Meteo free tier allows roughly 600 locations per minute | Every location in a batch counts. A very long trip at the 10 mile interval can exceed it. The app then shows a warning and uses calm defaults for the missing checkpoints. Prefer the 25 or 50 mile interval for long trips |
| Public APIs | Nominatim, OSRM demo server and Open-Meteo free tier have fair-use limits and no uptime guarantee | Fine for an assessment. Production needs paid or self-hosted services |
| Forecast window | 7 days, enforced at validation | The free forecast horizon |
| Authentication | None | Not in scope |

Known gap: when the server rejects the input (400 validation error), the UI shows "Validation failed" without the field-level reason. The default departure time and the 0 to 80,000 lb limit on the load field keep normal use clear of this. A fix would be to join the messages from `details` into the error text in `routingApi.ts`.

Not built, on purpose, to keep to the brief: wind-only and precipitation-only heatmap views, address autocomplete, saved trips, user accounts.

## 17. Requirement coverage

| Requirement from the brief | Where it is met |
|----------------------------|-----------------|
| Origin, destination, departure time, load weight inputs | `TripForm.tsx` and `RoutePreviewRequestSerializer` |
| 3 route options from a routing API | `routing_engine.py` (OSRM, with fallback to guarantee 3) |
| Weather sampled every 10, 25 or 50 miles at the truck's ETA | `checkpoints.py`, `weather_service.py` |
| Risk from the provided thresholds and load rules | `risk_engine.py`, boundary and load tests in `tests.py` |
| Recommend a route, balancing risk and time | `recommender.py` (section 8) |
| All routes, checkpoints, risk levels, ETAs and summaries on a map | `RouteMap.tsx`, `RouteCards.tsx` |
| Weather heatmap with a 0 to 48 hour slider | `heatmap_service.py`, `WeatherHeatLayer.tsx`, `ForecastHeatmapBar.tsx` |
| GitHub repository | Two repositories (backend, frontend) plus this documentation |
| Hosted application | Vercel (section 2) |
| 5 to 10 minute walkthrough | Script in `walkthrough.md`. The recording is made separately |
