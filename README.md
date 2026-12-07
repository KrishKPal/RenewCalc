# RenewCalc — Solar feasibility calculator

RenewCalc helps people explore possible rooftop solar configurations using regional historical weather, roof dimensions, electricity demand and **user-entered** pricing. It compares system capacities and estimates annual production, self-consumption, bill impact and long-term economics — built on a real `pvlib` physics simulation and a proper NPV/IRR financial model, not a lookup table.

This is a feasibility calculator, not an installation quote. No official DISCOM tariff, government subsidy or return is implied. The technical calculation engine remains available for developer review in this repository but detailed methodology pages are not exposed on the public website.

**Status:** Feature-complete and tested. Backend (FastAPI + pvlib): 24/24 tests passing, including dedicated coverage for the IRR calculation's ambiguous-cash-flow edge case (verified independently against manual bisection). Frontend (Next.js): builds clean with zero TypeScript errors across all routes (home, assessment form, results, and the dynamic report page). The two-terminal dev flow below and `docker compose up --build` both run the full stack end-to-end locally. The one thing this repo doesn't include is a public deployment — see [Deployment](#deployment) below.

## What's actually implemented

- **Solar simulation (`backend/app/services/solar.py`):** a real `pvlib` pipeline — solar position → plane-of-array irradiance (isotropic transposition) → Faiman cell temperature → PVWatts DC output → inverter AC clipping → night masking. Not a simplified approximation.
- **Financial model (`backend/app/services/finance.py`):** NPV and IRR computed properly (Brent's method, with sign-change validation to avoid the ambiguous-IRR case), simple and discounted payback period, degradation and tariff-escalation modeling over 25 years.
- **Billing and consumption:** category-specific assumed hourly load shapes, energy-balance accounting, and export-credit logic that's capped so it can never exceed the energy charge it's offsetting.
- **Scenario analysis:** every assessment runs three weather scenarios (conservative/expected/optimistic, using actual historical low- and high-irradiance years, not synthetic spread) and optimizes module count against system cost, payback, self-consumption, and roof-area constraints together.
- **Anti-fabrication by design:** if Open-Meteo weather data or a tariff can't be verified, the API returns a clear error — it never silently substitutes synthetic weather or an invented tariff. Every assessment response includes its own assumptions and data sources for full transparency.

## Local development

From the **repository root**, open two terminals:

Terminal 1 — backend:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -e './backend[test]'
cd backend
uvicorn app.main:app --reload --port 8000
```

Terminal 2 — frontend:

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

Open http://localhost:3000. The front end proxies `/api/v1/...` requests to the backend from `RENEWCALC_BACKEND_URL`, which defaults to `http://127.0.0.1:8000` locally. Opening http://localhost:8000/api/v1/health should return `status: ok`.

**Important:** The Next.js development server and FastAPI server **must both be running**. An interactive map can load even if FastAPI is stopped; in that case searching and calculating cannot work.

### Docker Compose

```bash
docker compose up --build
```

Docker sets `RENEWCALC_BACKEND_URL=http://backend:8000` for the Next.js server. API requests are proxied across the internal Docker network, while the browser only calls `localhost:3000`.

## Test

```bash
cd backend
python -m pytest -q
```

From `frontend/`, run `npm run lint && npm run build` after installing packages.


## Deployment

There's no public demo link yet. The app itself needs no code changes to deploy: `docker compose up --build` already runs the full stack locally, and `docs/DEPLOYMENT.md` is a ready-made runbook for going live (frontend on Vercel, backend on a persistent host like Railway or Render — not serverless, since large weather simulations can outlast a serverless function's timeout), with an acceptance checklist to verify it end-to-end once deployed.

## Data and assumptions

- Regional hourly historical weather: Open-Meteo ERA5, supplied on request.
- Solar simulation: pvlib, using configurable roof layout, tilt, azimuth, temperature effects and losses.
- Demand: an assumed hourly profile derived from the user's inputs, **not** a smart-meter measurement.
- Billing: user-supplied flat grid rate and optional assumed export compensation; no verified DISCOM tariffs, subsidies, demand charges or statutory settlement arrangements.
- Finance: 25-year cash flows with user-editable costs and escalation parameters. Results are scenarios, not guarantees.
- Data-provider outages, missing pvlib, missing backend, or unavailable persistent storage return errors; synthetic observations are **never** silently substituted in the live product.
