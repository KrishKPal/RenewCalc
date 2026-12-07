# History: From RenewCast to RenewCalc

RenewCalc began as a fork of [RenewCast](https://github.com/KrishKPal/RenewCast),
a historical German-solar forecasting and model-drift research project. That
original research code is preserved as-is under `legacy/historical_forecasting/`
and is not part of RenewCalc's operational modeling engine.

RenewCalc itself is a new, India-focused rooftop solar feasibility calculator:
a Next.js frontend and a FastAPI backend built around `pvlib` physics
simulation, India-specific tariff/billing logic, and an unlevered 25-year
financial model. See `docs/ARCHITECTURE.md` for the current system design.
