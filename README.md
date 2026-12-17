# GeoNetra — Intelligent Hazard Awareness & Geospatial Telemetry Platform

GeoNetra is a full-stack geospatial hazard monitoring and emergency shelter platform built with a **Node.js / Express** backend, **MongoDB (`2dsphere` geospatial indexing)** with local JSON fallback, and a **Vanilla HTML5 / CSS3 / JavaScript (ES Modules)** frontend powered by **Leaflet** and **MapTiler**.

Live Deployment: [geo-netra-combined.vercel.app](https://geo-netra-combined.vercel.app/)

---

## Key Capabilities

- **Interactive 2D GIS & 3D Globe Views (`combined/`):** Multi-layer hazard mapping using Leaflet 1.9 (`HTML/map.html`), shelter proximity views (`shelters.js`), and a MapTiler 3D globe stage (`globe.js`).
- **Geospatial Queries & GeoJSON Export (`backend/server.js`, `backend/db.js`):**
  - Supports bounding-box (`?bbox=minLng,minLat,maxLng,maxLat`) and radial proximity (`?lat=..&lng=..&radius=..`) hazard filtering with input validation.
  - Exports active incidents as RFC-7946 `FeatureCollection` GeoJSON (`GET /api/hazards/export/geojson`).
- **Emergency Relief Shelters API:** Dynamic shelter listing, proximity filtering, and live capacity/occupancy updates (`GET /api/shelters`, `POST /api/shelters`, `PATCH /api/shelters/:id/occupancy`).
- **Authentication & Input Guards:** JWT authentication (`bcryptjs` password hashing), IP-based auth rate limiting (`express-rate-limit`), and XSS/null-byte sanitization middleware.
- **Multilingual AI & Heuristic Summary Support:** Uses `@google/genai` (Gemini) when `GEMINI_API_KEY` is configured and falls back gracefully when unavailable.

---

## Technology Stack

- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES Modules), Leaflet 1.9, MapTiler SDK
- **Backend:** Node.js, Express 4, Mongoose (MongoDB `2dsphere`), `jsonwebtoken`, `bcryptjs`, `express-rate-limit`, `@google/genai`
- **Testing & CI:** Node integration test suite (`backend/test-api.js`), Docker / Docker Compose, GitHub Actions

---

## Repository Structure

```text
Geo-Netra/
├── backend/
│   ├── server.js          # Express app, auth, hazards, GeoJSON, shelters & Gemini routes
│   ├── db.js              # MongoDB 2dsphere adapter + local JSON fallback store
│   ├── seed.js            # Demo dataset seeder
│   ├── test-api.js        # 14-check REST & geospatial integration test suite
│   └── data/              # Local JSON fallback datasets
├── combined/
│   ├── index.html         # Landing portal
│   ├── HTML/              # Multi-page dashboard, map, globe, shelters, login, admin views
│   ├── CSS/               # Page stylesheets
│   ├── script.js          # Shared navigation, auth state, and UI utilities
│   ├── globe.js           # MapTiler 3D globe & weather particle layers
│   └── shelters.js        # Shelter locator and occupancy UI
├── docs/archive/          # Archived hackathon planning and cleanup records
├── Dockerfile
└── docker-compose.yml
```

---

## Installation & Local Setup

```bash
git clone https://github.com/architbagra/Geo-Netra.git
cd Geo-Netra/backend
cp .env.example .env
npm ci
npm start
```
Open `http://localhost:3000`.

### Docker Compose
Set `JWT_SECRET` in your environment (never use default/example secrets in production):
```bash
export JWT_SECRET="$(openssl rand -hex 32)"
docker compose up -d --build
```

---

## API Endpoints Summary

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health`, `/api/health` | Service health probe |
| `POST` | `/api/auth/register`, `/api/auth/login` | Rate-limited observer registration & login |
| `GET` / `PUT` | `/api/auth/me`, `/api/auth/profile` | JWT-protected profile read/update |
| `GET` / `POST` | `/api/hazards` | List/filter hazards (`bbox`, `lat/lng/radius`) or submit hazard report |
| `GET` | `/api/hazards/export/geojson` | Export active hazards as RFC-7946 GeoJSON |
| `PATCH` / `DELETE` | `/api/hazards/:id` | Update moderation state or soft-delete hazard |
| `GET` / `POST` | `/api/shelters` | Query relief shelters or register a new shelter |
| `PATCH` | `/api/shelters/:id/occupancy` | Update occupied shelter beds |

---

## Testing

```bash
cd backend
npm test
```
Runs 14 automated integration checks covering health probes, bounding-box validation, GeoJSON export, shelter APIs, JWT auth guards, and coordinate validation.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [DEVELOPMENT.md](DEVELOPMENT.md) for contributor guidelines.
