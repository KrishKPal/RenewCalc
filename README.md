# RenewCalc: Solar feasibility calculator

I built RenewCalc to answer a simple question properly instead of guessing: if I put solar panels on a given roof, what would I actually get back? It takes a roof's dimensions, a region's real historical weather, and someone's own electricity usage and pricing, and works out production, self-consumption, bill savings, and 25-year economics for a few different system sizes, using an actual `pvlib` physics simulation underneath instead of a spreadsheet lookup table.

It's a feasibility calculator, not an installation quote. I'm not implying any official DISCOM tariff, government subsidy, or guaranteed return. The calculation engine is open for anyone to read in this repo, I just don't expose the detailed methodology on the public-facing site itself.

Backend and frontend are both done and working. The backend has 24 passing tests (FastAPI + pvlib), the frontend builds clean with no TypeScript errors across every route, and the two-terminal dev setup below (or `docker compose up --build`) runs the whole thing locally end to end. What's missing is a public URL, see [Deployment](#deployment).

## What it actually does

- **Solar simulation** (`backend/app/services/solar.py`): a real `pvlib` pipeline, solar position, plane-of-array irradiance, cell temperature, DC output, inverter clipping, the works. I wanted this to be physically grounded, not a rough approximation.
- **Financial model** (`backend/app/services/finance.py`): proper NPV and IRR (using Brent's method), simple and discounted payback, degradation and tariff escalation over 25 years. I also added a check for cash-flow streams with more than one sign change, since that can give you more than one mathematically valid IRR. Instead of picking one and pretending it's unambiguous, it just won't report an IRR for those cases.
- **Billing and consumption**: assumed hourly load shapes by usage category, proper energy-balance accounting, and export credit that's capped so it can never exceed the bill it's offsetting.
- **Scenario analysis**: every assessment runs three weather scenarios, conservative, expected, and optimistic, using real historical low- and high-irradiance years rather than made-up spread, and picks module count by weighing cost, payback, self-consumption, and roof area together.
- **No silent guessing**: if the weather API or a tariff can't be verified, it returns a clear error instead of quietly making something up. Every result also comes back with the assumptions and data sources behind it, so nothing's a black box.

## Local development

From the **repository root**, open two terminals.

Terminal 1, backend:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -e './backend[test]'
cd backend
uvicorn app.main:app --reload --port 8000
```

Terminal 2, frontend:

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

Open http://localhost:3000. The front end proxies `/api/v1/...` requests to the backend from `RENEWCALC_BACKEND_URL`, which defaults to `http://127.0.0.1:8000` locally. Opening http://localhost:8000/api/v1/health should return `status: ok`.

**Important:** the Next.js development server and FastAPI server **must both be running**. An interactive map can load even if FastAPI is stopped, but in that case searching and calculating won't work.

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

No public demo yet. The app doesn't need any code changes to go live. `docker compose up --build` already runs the full stack locally, and `docs/DEPLOYMENT.md` walks through hosting it (frontend on Vercel, backend somewhere persistent like Railway or Render, since the weather simulations can take long enough to time out a serverless function).

## Data and assumptions

- Regional hourly historical weather: Open-Meteo ERA5, supplied on request.
- Solar simulation: pvlib, using configurable roof layout, tilt, azimuth, temperature effects and losses.
- Demand: an assumed hourly profile derived from the user's inputs, **not** a smart-meter measurement.
- Billing: user-supplied flat grid rate and optional assumed export compensation. No verified DISCOM tariffs, subsidies, demand charges or statutory settlement arrangements.
- Finance: 25-year cash flows with user-editable costs and escalation parameters. Results are scenarios, not guarantees.
- Data-provider outages, missing pvlib, missing backend, or unavailable persistent storage return errors. Synthetic observations are **never** silently substituted in the live product.
