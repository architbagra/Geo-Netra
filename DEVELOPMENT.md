# Development Guide — GeoNetra

## Prerequisites
- **Node.js:** 18+ (tested on Node 20 / 24)
- **MongoDB:** Optional locally or via MongoDB Atlas (`MONGODB_URI`). If unset, `backend/db.js` falls back to JSON file persistence under `backend/data/`.

## Local Setup
```bash
git clone https://github.com/architbagra/Geo-Netra.git
cd Geo-Netra/backend
cp .env.example .env
npm ci
npm start
```
The Express server serves both the REST API and the static frontend (`combined/`) at `http://localhost:3000`.

## Environment Variables (`backend/.env`)
| Variable | Required | Description |
|---|---|---|
| `PORT` | Optional | Server port (default `3000`) |
| `JWT_SECRET` | Required in production | Secret for signing auth JWTs (`openssl rand -hex 32`); ephemeral dev secret generated locally when `NODE_ENV !== "production"` |
| `MONGODB_URI` | Optional | MongoDB Atlas / local connection URI (uses JSON fallback when unset) |
| `GEMINI_API_KEY` | Optional | Google Gemini API key for multilingual summaries & social radar parsing |

## Running Automated Tests
```bash
cd backend
npm test
```
The test runner (`test-api.js`) snapshots and restores `backend/data/*.json` automatically so local runs leave the working tree clean.
