<div align="center">
  <img src="assets/logo.png" alt="KihanNama Logo" width="160" />

  # KihanNama Backend API

  **High-Performance Asynchronous Space Tracking, Orbital Propagation & Catalog API**

  **Live Website:** [kihannama.ir](https://www.kihannama.ir/) &nbsp;|&nbsp; **Swagger UI:** [kihannama-backend.vercel.app/docs](https://kihannama-backend.vercel.app/docs) &nbsp;|&nbsp; **ReDoc:** [kihannama-backend.vercel.app/redoc](https://kihannama-backend.vercel.app/redoc)
</div>

---

**KihanNama Backend** is an asynchronous Python REST API built with **FastAPI**, **PostgreSQL (Neon)**, and optional **MongoDB** support. It powers the [KihanNama](https://www.kihannama.ir/) 3D aerospace platform by ingesting real-world Two-Line Element (TLE) orbital datasets, propagating satellite trajectories into **Cesium Language (CZML)** streams, and serving bilingual catalogs for active satellites, orbital space stations, terrestrial ground stations, and launch vehicles.

---

## Features

- **FastAPI Async Framework:** High-throughput REST API with Pydantic v2 validation and automatic interactive OpenAPI documentation (`/docs` and `/redoc`).
- **Dual Database Architecture:**
  - **PostgreSQL (Neon Serverless):** Primary relational store via `SQLAlchemy` (async) and `asyncpg` with automatic schema initialization on startup.
  - **MongoDB (Optional):** Async `motor` driver with automatic ping check and graceful skip/fallback when unavailable.
- **Non-Blocking Background Seeding:** Automatically seeds space stations, ground stations, launch vehicles, and active satellites (up to 5,000 records by default) in a background task on server startup without delaying port binding.
- **Active Satellite Ingestion:** Parses active satellite TLE feeds (`data/active-satellite.txt`) into classified orbital regimes (**LEO**, **MEO**, **GEO**, **HEO**) with Keplerian orbital elements.
- **Dynamic CZML Generator Engine:** Generates Cesium Language (CZML) packets for single satellites, filtered groups, space stations, and custom TLE inputs for 3D globe rendering in CesiumJS.
- **Space & Ground Stations Catalog:**
  - Orbital space stations and visiting vehicles parsed from `data/station-ops.csv` (ISS modules, Tiangong modules, Crew Dragon, Soyuz-MS, Shenzhou, Cygnus, Progress-MS).
  - Terrestrial tracking ground stations and major spaceports filterable by category and region.
- **Launch Vehicles Catalog:** Filterable, sortable catalog of modern and historical orbital rockets with bilingual operator and description fields.
- **CORS & Postman Ready:** Preconfigured CORS middleware and ready-to-import Postman collection and environment files.

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Framework** | [FastAPI](https://fastapi.tiangolo.com/) | Async web framework & OpenAPI schema generation |
| **ASGI Server** | [Uvicorn](https://www.uvicorn.org/) | Production-ready async server |
| **Validation & Config** | [Pydantic v2](https://docs.pydantic.dev/) & `pydantic-settings` | Request/response schemas & `.env` configuration |
| **Primary Database** | [PostgreSQL (Neon)](https://neon.tech/) | Relational storage for satellites, stations & launchers |
| **ORM / Driver** | `SQLAlchemy 2.0 (asyncio)` + `asyncpg` | Asynchronous database access and connection pooling |
| **Optional Store** | [MongoDB](https://www.mongodb.com/) (`motor` / `pymongo`) | Optional document store with graceful fallback |
| **Orbital Mechanics** | [SGP4](https://pypi.org/project/sgp4/) + Custom CZML Generator | TLE parsing & CZML trajectory packet generation |
| **Data Processing** | [Pandas](https://pandas.pydata.org/) | Structured parsing of station & catalog datasets |

---

## Project Structure

```text
backend/
├── app/
│   ├── api/                           # REST API route handlers
│   │   ├── czml.py                    # Active, station & custom TLE-to-CZML endpoints
│   │   ├── health.py                  # Health check, DB status & entity counts
│   │   ├── launchers.py               # Launch vehicles catalog endpoints
│   │   ├── satellites.py              # Satellite catalog & CZML endpoints
│   │   ├── stations.py                # Space & ground station catalog endpoints
│   │   └── __init__.py                # Aggregated API router
│   ├── models/                        # SQLAlchemy ORM models
│   │   ├── launcher.py
│   │   ├── satellite.py
│   │   └── station.py
│   ├── schemas/                       # Pydantic request/response schemas
│   │   ├── czml.py
│   │   ├── launcher.py
│   │   ├── satellite.py
│   │   └── station.py
│   ├── services/                      # Parsers, CZML engine & database seeders
│   │   ├── czml_generator.py
│   │   ├── ground_station_data.py
│   │   ├── launcher_data.py
│   │   ├── seeder.py
│   │   ├── station_parser.py
│   │   └── tle_parser.py
│   ├── config.py                      # Environment settings & path resolution
│   ├── database.py                    # Async PostgreSQL & MongoDB lifecycle
│   └── main.py                        # FastAPI entrypoint, CORS & lifespan tasks
├── assets/
│   └── logo.png                       # KihanNama brand emblem
├── data/
│   ├── active-satellite.txt           # Active satellite TLE catalog
│   └── station-ops.csv                # Operational space stations & visiting craft
├── .env.example                       # Environment variable template
├── kihannama.postman_collection.json  # Postman API collection
├── kihannama.postman_environment.json # Postman environment variables
├── requirements.txt                   # Python dependencies
└── README.md
```

---

## API Endpoints

All API routes are mounted under `/api` (plus the root info endpoint at `/`).

### General & Health

| Endpoint | Method | Description |
|---|---|---|
| `/` | `GET` | API welcome metadata, version, docs URL, and primary endpoint links |
| `/api/health` | `GET` | Service health status, PostgreSQL & MongoDB connectivity, and record counts |

### Satellites

| Endpoint | Method | Description |
|---|---|---|
| `/api/satellites` | `GET` | Paginated satellite list (`search`, `orbit_class`, `category`, `sort`, `page`, `limit`) |
| `/api/satellites/czml` | `GET` | Dynamic CZML dataset (`search`, `orbit_class`, `category`, `norad_ids`, `limit`) |
| `/api/satellites/{norad_id}` | `GET` | Satellite details by NORAD catalog ID with Keplerian parameters |
| `/api/satellites/{norad_id}/czml` | `GET` | Single-satellite CZML trajectory packet |

### Space & Ground Stations

| Endpoint | Method | Description |
|---|---|---|
| `/api/stations/space` | `GET` | Space station modules & visiting craft (`group`, `type`, `search`, `sort`, `page`, `limit`) |
| `/api/stations/space/{identifier}` | `GET` | Space station details by `slug`, NORAD ID, or object name |
| `/api/stations/space/{identifier}/czml` | `GET` | CZML orbit packet for a single space station |
| `/api/stations/ground` | `GET` | Ground stations & spaceports (`category`, `region`, `search`, `sort`, `page`, `limit`) |
| `/api/stations/ground/{identifier}` | `GET` | Ground station details by `id` or name |

### Launchers

| Endpoint | Method | Description |
|---|---|---|
| `/api/launchers` | `GET` | Launch vehicles catalog (`category`, `status`, `search`, `sort`, `page`, `limit`) |
| `/api/launchers/{id}` | `GET` | Launch vehicle details by `id` or name |

### CZML Utilities

| Endpoint | Method | Description |
|---|---|---|
| `/api/czml/active` | `GET` | Streamable CZML packet array for active satellites (`limit`, `orbit_class`) |
| `/api/czml/space-stations` | `GET` | CZML packet array for all operational space stations & modules |
| `/api/czml/from-tle` | `POST` | Convert a custom 2-line or 3-line TLE (`text/plain` body) into CZML |

---

## Getting Started

### Prerequisites

- **Python** 3.11+
- **PostgreSQL** database (e.g., [Neon](https://neon.tech/) serverless Postgres)
- **MongoDB** *(optional — the API runs normally without it)*

### 1. Create a Virtual Environment

```bash
cd backend
python -m venv venv

# Windows (PowerShell)
.\venv\Scripts\Activate.ps1

# macOS / Linux
source venv/bin/activate
```

### 2. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env` and update it with your credentials:

```bash
cp .env.example .env
```

| Variable | Description | Default |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string (`sslmode=require` is normalized automatically for `asyncpg`) | *(required)* |
| `DATABASE_URL_UNPOOLED` | Optional unpooled PostgreSQL URL | `""` |
| `MONGODB_URL` | MongoDB connection string | `mongodb://localhost:27017` |
| `MONGODB_DB_NAME` | MongoDB database name | `kihannama` |
| `HOST` | Server bind host | `0.0.0.0` |
| `PORT` | Server bind port | `8000` |
| `CORS_ORIGINS` | Allowed origins (JSON array or comma-separated string) | `localhost:5173`, `kihannama.ir` |
| `ACTIVE_SATELLITE_PATH` | Path to active satellites TLE file | `data/active-satellite.txt` |
| `STATION_OPS_PATH` | Path to space stations CSV file | `data/station-ops.csv` |

### 4. Run the Development Server

```bash
uvicorn app.main:app --reload --port 8000
```

Once running:
- **API Base URL:** `http://localhost:8000`
- **Swagger UI:** `http://localhost:8000/docs`
- **ReDoc:** `http://localhost:8000/redoc`
- **Health Check:** `http://localhost:8000/api/health`

On startup, database tables are created automatically and a background task seeds stations, ground stations, launchers, and active satellites.

---

## Testing with Postman

Import the included files into Postman to test all endpoints quickly:

1. `kihannama.postman_collection.json`
2. `kihannama.postman_environment.json`

---

## License

This project is part of **KihanNama** and is private. Third-party libraries and orbital datasets are subject to their respective licenses.
