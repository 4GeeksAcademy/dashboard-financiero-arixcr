# Product Overview

## What it is

A single-page financial metrics dashboard that displays mock income/outcome data
through visual charts and KPI cards. The entire dataset is synthetic — there is
**no real financial data**, no database, and no data persistence.

## Evidence

- `README.md`: _"Financial metrics dashboard with a React + TypeScript frontend
  and a FastAPI backend."_
- `frontend/src/App.tsx` (`fetchFinancialData`): fetches all data from
  `GET /api/metrics` on mount — no pagination, no real-time updates.
- `backend/app/routes.py` (`generate_mock_movements`): all data is produced by
  `random.uniform()` calls seeded with `MOCK_SEED = 42`. No database driver or
  ORM is listed in `backend/requirements.txt`.
- `frontend/src/lib/mock-data.ts`: a separate, hardcoded set of 49 movements
  (not used by the running app — only `App.tsx` calls the API).

## What it does

| Capability | Evidence |
|---|---|
| Serve mock financial movements | `GET /api/metrics` in `routes.py` — returns 360 movements, filterable by date/category/operation_type |
| Filter by business type | `GET /api/metrics/b2b` and `/api/metrics/b2c` — dedicated endpoints for B2B/B2C subsets |
| Show summary aggregations | `GET /api/metrics/summary?group_by=month|week|day` — income/outcome/net per period |
| Identify top spending categories | `GET /api/metrics/categories/top?operation_type=outcome&limit=3` — ranked by total amount |
| Compare two periods | `GET /api/metrics/comparison?start_date=...&end_date=...` — delta between current and previous period |
| Detect spending anomalies | `GET /api/metrics/alerts?threshold=0.2` — periods where outcome exceeds rolling baseline |
| Expose available filter options | `GET /api/metrics/facets` — unique values for operation_types, business_types, categories, and date range |
| Health check | `GET /health` — returns `{"status": "ok"}` |
| KPI cards (income, outcome, profit, margin) | `frontend/src/components/dashboard/kpi-row.tsx` + `kpi-card.tsx` — rendered from `computeKPIs()` |
| Income vs Outcome line chart | `frontend/src/components/dashboard/income-outcome-chart.tsx` — Recharts `LineChart` |
| Profit margin % line chart | `frontend/src/components/dashboard/profit-percent-chart.tsx` — Recharts with zero reference line |
| Dark theme UI | `frontend/src/index.css` — `:root` + `.dark` OKLCH color variables; `<main className="dark">` in `App.tsx` |

## What it does NOT do

- No database — no PostgreSQL, SQLite, or any data store
- No authentication or user accounts
- No real financial data ingestion (no CSV import, no API integration)
- No write/mutate endpoints (all `GET`, no `POST`/`PUT`/`DELETE`)
- No real-time updates or WebSockets
- No caching — `generate_mock_movements(seed=MOCK_SEED)` is called fresh on
  every request (8 call sites across 7 endpoints × 360 objects each)