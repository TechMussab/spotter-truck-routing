# 🚛 Spotter Weather-Aware Truck Routing

A full-stack web application that helps truck dispatchers plan routes with real-time weather risk assessment. The system analyzes multiple route options, evaluates weather hazards along each corridor, and recommends the safest route based on configurable load weight rules.

![Architecture](https://img.shields.io/badge/Backend-Django%205%20%2B%20DRF-green)
![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-blue)
![Map](https://img.shields.io/badge/Maps-MapLibre%20GL-orange)
![APIs](https://img.shields.io/badge/APIs-OSRM%20%7C%20Nominatim%20%7C%20Open--Meteo-lightgrey)

---

## 📋 Table of Contents

- [Live Demo & Repositories](#live-demo--repositories)
- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Risk & Load Weight Rules](#risk--load-weight-rules)
- [Route Recommendation Algorithm](#route-recommendation-algorithm)
- [Local Setup Instructions](#local-setup-instructions)
- [Running Automated Tests](#running-automated-tests)
- [API Reference](#api-reference)
- [Architecture Trade-offs](#architecture-trade-offs)

> Full technical detail (algorithms, performance, limitations, requirement coverage) is in [DOCUMENTATION.md](DOCUMENTATION.md).

---

## 🌐 Live Demo & Repositories

The app is split into two repositories so each one deploys on its own. This repository holds the project-level documentation.

| Item | Link |
|------|------|
| **Hosted app (frontend)** | https://spotter-frontend-sigma.vercel.app |
| **Hosted API (backend)** | https://spotter-backend-ten.vercel.app/api/ |
| **API health check** | https://spotter-backend-ten.vercel.app/api/health/ |
| **Frontend repository** | https://github.com/TechMussab/spotter-frontend |
| **Backend repository** | https://github.com/TechMussab/spotter-backend |

> The backend runs on a free serverless plan, so the first request after a quiet period can be slow. Open the app once and wait for the green "API Connected" badge before trying a trip.

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              FRONTEND                                        │
│  React + TypeScript + Tailwind CSS + MapLibre GL                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐   │
│  │  TripForm   │  │ RouteCards  │  │  RouteMap   │  │ ForecastHeatmap  │   │
│  │  (Inputs)   │  │ (Comparison)│  │ (MapLibre)  │  │   Bar (Slider)   │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └──────────────────┘   │
└──────────────────────────────┬──────────────────────────────────────────────┘
                               │ POST /api/routes/analyze/
                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              BACKEND                                         │
│  Django 5 + Django REST Framework                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         Service Layer                                │   │
│  │  ┌────────────┐  ┌───────────────┐  ┌─────────────┐  ┌────────────┐ │   │
│  │  │ Geocoding  │  │RoutingEngine │  │ Checkpoints │  │  Weather   │ │   │
│  │  │ (Nominatim)│  │   (OSRM)     │  │  Sampling   │  │(Open-Meteo)│ │   │
│  │  └────────────┘  └───────────────┘  └─────────────┘  └────────────┘ │   │
│  │  ┌────────────┐  ┌───────────────┐  ┌───────────────────────────┐   │   │
│  │  │RiskEngine  │  │ RouteScorer  │  │      Recommender          │   │   │
│  │  │(Thresholds)│  │  (Mileage)   │  │  (Ranking + Tie-break)    │   │   │
│  │  └────────────┘  └───────────────┘  └───────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                               │
            ┌──────────────────┼──────────────────┐
            ▼                  ▼                  ▼
   ┌─────────────────┐  ┌────────────┐  ┌──────────────────┐
   │    Nominatim    │  │    OSRM    │  │    Open-Meteo    │
   │   (Geocoding)   │  │  (Routing) │  │    (Weather)     │
   └─────────────────┘  └────────────┘  └──────────────────┘
```

---

## 🛠️ Tech Stack

### Backend
| Component | Technology | Purpose |
|-----------|------------|---------|
| Framework | Django 5.x | Web framework with ORM |
| API | Django REST Framework | RESTful API endpoints |
| Geocoding | Nominatim (OSM) | Address to coordinates |
| Routing | OSRM (Project-OSRM.org) | Multi-route generation |
| Weather | Open-Meteo | Hourly forecast data |
| Cache | Django Cache (Redis-ready) | API response caching |
| Server | Gunicorn + WhiteNoise | Production deployment |

### Frontend
| Component | Technology | Purpose |
|-----------|------------|---------|
| Framework | React 18 + TypeScript | UI components |
| Styling | Tailwind CSS | Utility-first CSS |
| Maps | MapLibre GL + react-map-gl | Route visualization |
| Icons | Lucide React | UI icons |
| Build | Vite | Development & bundling |

### External APIs (Free, No API Keys Required)
- **Nominatim**: OpenStreetMap geocoding
- **OSRM**: Open Source Routing Machine
- **Open-Meteo**: Weather forecasts (up to 7 days)

---

## ⚠️ Risk & Load Weight Rules

### Weather Risk Thresholds

| Risk Level | Wind (mph) | Rain (in/hr) | Snow (in/hr) |
|------------|------------|--------------|--------------|
| 🟢 **Low** | < 25 | < 0.10 | < 0.5 |
| 🟡 **Moderate** | 25–34 | 0.10–0.25 | 0.5–1.0 |
| 🟠 **High** | 35–44 | 0.25–0.50 | 1.0–2.0 |
| 🔴 **Severe** | 45–54 | 0.50–1.00 | 2.0–3.0 |
| 🟣 **No Travel** | ≥ 55 | > 1.00 | > 3.0 |

**Base risk** at each checkpoint = highest severity across wind, rain, and snow.

### Load Weight Override Rules

Heavy loads are more susceptible to wind. These rules escalate the risk level:

| Condition | Load Weight | Result |
|-----------|-------------|--------|
| Wind ≥ 55 mph | Any | **No Travel** |
| Wind 45–54 mph | > 30,000 lbs | **No Travel** |
| Wind 35–44 mph | > 40,000 lbs | Escalate to **Severe** |

**Example**: A checkpoint with 42 mph wind (High) carrying a 50,000 lb load is escalated to **Severe**.

---

## 🧮 Route Recommendation Algorithm

Routes are ranked using a 5-level tie-breaker hierarchy (lower is better):

```
1. Fewest NO TRAVEL miles     → Avoids impassable conditions
2. Fewest SEVERE miles        → Minimizes extreme hazard exposure  
3. Fewest HIGH miles          → Reduces elevated risk segments
4. Lowest AVERAGE RISK score  → Best overall safety profile
5. Shortest DURATION          → Fastest travel time
```

### Edge Cases Handled

| Scenario | Behavior |
|----------|----------|
| All routes have No Travel | Returns all 3 ranked + prominent safety warning |
| Perfect tie on all metrics | Falls back to route order (stable sort) |
| Weather service unavailable | Returns routes with default weather data + warning |
| Checkpoint ETA exceeds 7-day forecast | Uses latest available forecast + warning |

---

## 🚀 Local Setup Instructions

### Prerequisites

- Python 3.11+
- Node.js 18+
- npm or yarn

### Get the code

The backend and frontend live in separate repositories. Clone both side by side:

```bash
git clone https://github.com/TechMussab/spotter-backend.git backend
git clone https://github.com/TechMussab/spotter-frontend.git frontend
```

### Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy environment file
cp .env.example .env

# Run migrations
python manage.py migrate

# Start development server
python manage.py runserver
```

Backend runs at: **http://localhost:8000**

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Copy environment file, then set VITE_API_BASE_URL=http://localhost:8000/api
cp .env.example .env

# Start development server
npm run dev
```

Frontend runs at: **http://localhost:5173**

### Production Build

```bash
# Backend (with Gunicorn)
cd backend
gunicorn core.wsgi:application --bind 0.0.0.0:8000

# Frontend (static build)
cd frontend
npm run build
# Serve dist/ folder with any static file server
```

---

## 🧪 Running Automated Tests

### Backend Tests

```bash
cd backend

# Run all tests with verbose output
python manage.py test routing.tests -v 2

# Run specific test class
python manage.py test routing.tests.RiskEngineWindThresholdTests

# Run with coverage (requires coverage package)
coverage run manage.py test routing.tests
coverage report
```

**Test Coverage** (47 tests):
- Risk threshold boundary tests (wind, rain, snow)
- Load weight rule tests (all 3 rules with boundary values)
- Route scoring and mileage aggregation
- Recommendation tie-breaking at each priority level
- Edge cases: all No Travel, complete ties, empty routes

### Frontend Type Check

```bash
cd frontend

# TypeScript compilation check
npx tsc --noEmit

# Production build (also validates)
npm run build
```

---

## 📡 API Reference

### Health Check

```
GET /api/health/
```

Response:
```json
{"status": "ok"}
```

### Route Analysis

```
POST /api/routes/analyze/
Content-Type: application/json

{
  "origin": "Denver, CO",
  "destination": "Kansas City, MO",
  "departure_datetime": "2026-12-01T08:00:00Z",
  "load_weight_lbs": 45000,
  "sample_interval_miles": 25
}
```

**Parameters:**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| origin | string | Yes | Starting location (address or city) |
| destination | string | Yes | End location |
| departure_datetime | ISO 8601 | Yes | Departure time (within 7 days) |
| load_weight_lbs | integer | Yes | Load weight (0–80,000) |
| sample_interval_miles | 10\|25\|50 | Yes | Checkpoint spacing |

**Response:** routes (with checkpoints, weather, risk, score and ranking), the recommended route, a 49-hour heatmap grid, and warnings. See the [API reference](DOCUMENTATION.md#6-api-reference) for the full structure.

### Error Responses

| Status | Error Type | Description |
|--------|------------|-------------|
| 400 | validation_error | Invalid request parameters |
| 400 | geocoding_error | Location not found |
| 422 | routing_error | Cannot generate routes |
| 502 | service_unavailable | External API temporarily down |

---

## ⚖️ Architecture Trade-offs

### Decisions Made

| Decision | Rationale | Trade-off |
|----------|-----------|-----------|
| **In-memory caching** | Simple deployment, no Redis required | Cache lost on restart |
| **OSRM public API** | Free, no API key needed | Rate limits, no SLA |
| **Checkpoint sampling** | Balance detail vs. API calls | May miss micro-weather events |
| **Client-side heatmap** | 60fps scrubbing without re-fetch | Increased payload size |
| **SQLite default** | Zero-config local dev | Not suitable for production scale |

### Scaling Considerations

For production deployment at scale:

1. **Database**: Switch to PostgreSQL with connection pooling
2. **Caching**: Deploy Redis for distributed caching
3. **Routing API**: Self-host OSRM instance for reliability
4. **Weather**: Implement request batching and aggressive caching
5. **Frontend**: Add service worker for offline checkpoint data

### Security Notes

- CORS configured for specific origins (configure `CORS_ALLOWED_ORIGINS`)
- Secret key via environment variable (never commit `.env`)
- Input validation on all API endpoints
- No authentication required (add Django auth for production)

---

Built for the Spotter Full-Stack Assessment.
