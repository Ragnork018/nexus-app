# ⛅ Weather Intelligence

A production-grade weather data platform demonstrating clean REST API design, external API integration, full CRUD persistence, and multi-format data export. Built as a technical assessment MVP with real-world engineering discipline.

---

## 📐 Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│  Browser / Frontend (Vanilla JS + CSS)                       │
│  Single-page app served as static files by FastAPI           │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP / JSON
┌──────────────────────────▼──────────────────────────────────┐
│  FastAPI Application (backend/main.py)                       │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌───────────────────┐   │
│  │ /api/weather│  │ /api/export │  │ /api/location     │   │
│  │   (CRUD)    │  │ (CSV/JSON/  │  │ (Enrich + Wiki)   │   │
│  │             │  │  Markdown)  │  │                   │   │
│  └──────┬──────┘  └──────┬──────┘  └─────────┬─────────┘   │
│         │                │                    │              │
│  ┌──────▼────────────────▼────────────────────▼──────────┐  │
│  │ Service Layer                                          │  │
│  │  GeocodingService  WeatherService  WikiService         │  │
│  └──────────────────────────┬────────────────────────────┘  │
│                             │                                │
│  ┌──────────────────────────▼────────────────────────────┐  │
│  │ CRUD Layer (crud.py) — pure SQLAlchemy, no HTTP       │  │
│  └──────────────────────────┬────────────────────────────┘  │
│                             │                                │
│  ┌──────────────────────────▼────────────────────────────┐  │
│  │ SQLite (dev) · PostgreSQL (prod) via DATABASE_URL      │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘

External APIs (no API keys required):
  Nominatim (OpenStreetMap) ← GeocodingService  [geocoding]
  Open-Meteo               ← WeatherService     [weather data]
  Wikipedia REST API        ← WikiService        [enrichment]
  OpenStreetMap iframe      ← Frontend           [map embed]
```

### Key Architectural Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Framework | FastAPI | Async-native, automatic OpenAPI docs, Pydantic integration |
| ORM | SQLAlchemy 2.0 | Type-safe mapped columns, easy Postgres migration |
| DB (dev) | SQLite | Zero setup for evaluators; swap via env var |
| Weather API | Open-Meteo | Free, no key, 16-day forecast + historical archive |
| Geocoding | Nominatim | Free, handles cities/zip/landmarks/coordinates |
| Enrichment | Wikipedia | Free, contextual, cacheable — clear AI expansion path |
| HTTP client | httpx async | Native async, clean timeout/error handling |
| Schemas | Pydantic v2 | Separate from ORM — API contract ≠ DB schema |
| Error handling | Domain exceptions → HTTP | Services are HTTP-free; testable in isolation |

---

## 🗄️ Database Schema

```sql
CREATE TABLE weather_records (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    location_input  TEXT NOT NULL,        -- raw user input
    location_name   TEXT NOT NULL,        -- resolved canonical name
    latitude        REAL NOT NULL,
    longitude       REAL NOT NULL,
    country         TEXT,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    weather_data    TEXT NOT NULL,        -- JSON blob from Open-Meteo
    source_api      TEXT DEFAULT 'open-meteo',
    notes           TEXT,
    created_at      DATETIME DEFAULT (now()),
    updated_at      DATETIME DEFAULT (now())
);
```

**Why JSON for `weather_data`?** Weather API responses are nested and evolve over time. Storing raw JSON avoids premature normalization and lets us add new fields (UV index, soil moisture) without schema migrations. The daily summaries are always computed on read.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.11+ |
| Backend Framework | FastAPI 0.115 |
| ORM | SQLAlchemy 2.0 |
| Database | SQLite (dev) / PostgreSQL (prod) |
| Validation | Pydantic v2 + pydantic-settings |
| HTTP Client | httpx (async) |
| Frontend | Vanilla JS, HTML5, CSS3 |
| Weather API | Open-Meteo (free, no key) |
| Geocoding | Nominatim/OpenStreetMap (free, no key) |
| Enrichment | Wikipedia REST API (free) |
| Map Embed | OpenStreetMap iframe |

---

## 🚀 Setup Instructions

### Prerequisites
- Python 3.11+
- No API keys required

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/weather-intelligence.git
cd weather-intelligence
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. (Optional) Configure environment
```bash
cp .env.example .env
# Edit .env to change DATABASE_URL, etc.
```

### 5. Start the server
```bash
cd backend
uvicorn main:app --reload --port 8000
```

### 6. Access the application
| URL | Description |
|-----|-------------|
| `http://localhost:8000` | Frontend UI |
| `http://localhost:8000/docs` | Interactive API docs (Swagger) |
| `http://localhost:8000/redoc` | Alternative API docs |
| `http://localhost:8000/api/health` | Health check |

### Switching to PostgreSQL
```bash
# In .env:
DATABASE_URL=postgresql://user:password@localhost:5432/weatherdb
# Install driver:
pip install psycopg2-binary
```
No other code changes needed.

---

## 📡 API Reference

### Health Check
```
GET /api/health
→ {"status": "healthy", "app": "Weather Intelligence API", "version": "1.0.0"}
```

### Fetch & Store Weather
```
POST /api/weather/query
Content-Type: application/json

{
  "location": "Tokyo",
  "start_date": "2025-02-20",
  "end_date": "2025-02-25",
  "notes": "Trip planning"
}
```

**Location formats accepted:**
- City name: `"London"`, `"New York"`, `"São Paulo"`
- Landmark: `"Eiffel Tower"`, `"Grand Canyon"`, `"Colosseum"`
- ZIP code: `"10001"`, `"SW1A 1AA"`
- Coordinates: `"48.8566,2.3522"` (lat,lon)

**Example response:**
```json
{
  "id": 1,
  "location": {
    "input": "Tokyo",
    "resolved_name": "Tokyo",
    "latitude": 35.6762,
    "longitude": 139.6503,
    "country": "Japan"
  },
  "start_date": "2025-02-20",
  "end_date": "2025-02-25",
  "daily_summaries": [
    {
      "date": "2025-02-20",
      "temperature_max_c": 12.4,
      "temperature_min_c": 5.1,
      "precipitation_mm": 0.0,
      "windspeed_max_kmh": 15.2,
      "weathercode": 1,
      "condition": "Mainly clear"
    }
  ],
  "source_api": "open-meteo",
  "notes": "Trip planning",
  "created_at": "2025-02-20T10:00:00Z",
  "updated_at": "2025-02-20T10:00:00Z"
}
```

### List Records (paginated + filterable)
```
GET /api/weather/records?skip=0&limit=20&location=Tokyo&start_after=2025-01-01
```

### Get Single Record
```
GET /api/weather/records/{id}
```

### Update Record
```
PUT /api/weather/records/{id}
Content-Type: application/json

{
  "notes": "Updated notes",
  "end_date": "2025-02-27"
}
```
At least one field required. Date coherence validated server-side.

### Delete Record
```
DELETE /api/weather/records/{id}
→ 204 No Content
```

### Location Enrichment (Wikipedia + Geocoding)
```
GET /api/location/enrich?location=Kyoto
```
Returns geocoded coordinates + Wikipedia summary for contextual awareness. Map coordinates can be used with any tile provider.

---

## 📤 Export Endpoints

| Format | Endpoint | Content-Type |
|--------|----------|-------------|
| CSV | `GET /api/export/csv` | `text/csv` |
| JSON | `GET /api/export/json` | `application/json` |
| Markdown | `GET /api/export/markdown` | `text/markdown` |

All exports support `?location=<filter>` to export only matching records.

**CSV structure:** One row per day per record — directly usable in Excel/Pandas.
```csv
record_id,location_input,location_name,country,latitude,longitude,date,
temperature_max_c,temperature_min_c,precipitation_mm,windspeed_max_kmh,
weathercode,condition,notes,source_api,record_created_at
```

**JSON structure:** Structured envelope with metadata.
```json
{
  "export_timestamp": "2025-02-20T10:00:00",
  "total_records": 5,
  "records": [...]
}
```

---

## ⚠️ Error Handling

All errors return meaningful HTTP status codes and JSON:

| Scenario | Status | Example Response |
|----------|--------|-----------------|
| Location not found | `404` | `{"detail": "Could not resolve location: 'XYZ123'..."}` |
| Weather API failure | `502` | `{"detail": "Weather API error: Request timed out"}` |
| Record not found | `404` | `{"detail": "Weather record with id=99 not found."}` |
| Invalid date range | `422` | `{"detail": "end_date must be on or after start_date"}` |
| Date range > 16 days | `422` | `{"detail": "Date range cannot exceed 16 days..."}` |
| Empty update body | `422` | `{"detail": "At least one field must be provided"}` |
| Server error | `500` | `{"detail": "An unexpected server error occurred."}` |

---

## 🧪 Testing the API

Using `curl`:
```bash
# Create a record
curl -X POST http://localhost:8000/api/weather/query \
  -H "Content-Type: application/json" \
  -d '{"location": "Paris", "start_date": "2025-02-20", "end_date": "2025-02-24"}'

# List records
curl http://localhost:8000/api/weather/records

# Export CSV
curl http://localhost:8000/api/export/csv -o weather.csv

# Enrich a location
curl "http://localhost:8000/api/location/enrich?location=Reykjavik"
```

Or use the interactive docs at `http://localhost:8000/docs`.

---

## 🔬 Additional API Integration: Wikipedia

**Why this API?**
When a user queries weather for an unfamiliar city, providing cultural and geographic context enhances the product experience significantly. The `/api/location/enrich` endpoint returns a Wikipedia summary alongside geocoded coordinates, turning a weather lookup into a lightweight travel intelligence feature.

**How it scales:**
- Wikipedia content is highly cacheable (articles change infrequently)
- A Redis cache keyed on `wiki:{normalized_city_name}` with 24h TTL reduces API calls by ~95%
- The interface (`WikiService`) can be swapped for paid APIs (Foursquare, TripAdvisor) with no changes elsewhere
- Content can be fed as context to an LLM for AI-generated travel summaries

---

## 🤖 AI Evolution Roadmap

This MVP is architecturally ready to become an AI-powered product:

1. **Smart Summaries** — Feed `weather_data` JSON to an LLM (`claude-3-5-sonnet`) to generate natural language summaries: *"Pack a light jacket for Paris this weekend — partly cloudy with mild temperatures around 14°C."*

2. **Anomaly Detection** — Compare current conditions against historical baselines. Flag unusual patterns with ML models trained on the accumulated dataset.

3. **Travel Recommendations** — Combine Wikipedia enrichment + weather trends + user query history to recommend optimal travel windows.

4. **Natural Language Queries** — Replace the form UI with a chat interface. *"What's the best week to visit Kyoto for cherry blossoms?"* → LLM extracts intent → existing API handles data retrieval.

5. **Predictive Alerting** — Background tasks (Celery + Redis) monitor stored locations and push alerts when forecasts change significantly.

---

## 📁 Project Structure

```
weather-intelligence/
├── backend/
│   ├── main.py            # FastAPI app factory, middleware, router mounting
│   ├── database.py        # Engine, session factory, Base model
│   ├── models.py          # SQLAlchemy ORM models (DB schema)
│   ├── schemas.py         # Pydantic request/response schemas (API contract)
│   ├── crud.py            # Database operations — pure, HTTP-free
│   ├── core/
│   │   ├── config.py      # Settings via pydantic-settings + env vars
│   │   └── exceptions.py  # Domain exception hierarchy
│   ├── services/
│   │   ├── geocoding_service.py  # Nominatim integration
│   │   ├── weather_service.py    # Open-Meteo integration
│   │   └── wiki_service.py       # Wikipedia REST API integration
│   └── routers/
│       ├── weather.py     # CRUD endpoints
│       ├── export.py      # CSV / JSON / Markdown export
│       └── location.py    # Location enrichment endpoint
├── frontend/
│   ├── index.html         # Single-page app shell
│   ├── app.js             # Vanilla JS — API client, views, render logic
│   └── style.css          # Dark theme, responsive layout
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

## 📜 License
MIT
