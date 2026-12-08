# Tech Stack

## Backend

| Layer | Technology | Evidence |
|---|---|---|
| Language | Python 3.13+ | `backend/Dockerfile`: `FROM python:3.13-slim`. `backend/pyproject.toml`: `requires-python = ">=3.13"` |
| Web framework | FastAPI | `backend/requirements.txt`: `fastapi`. `backend/app/main.py`: `app = FastAPI(title="Financial Metrics API")` |
| ASGI server | Uvicorn | `backend/requirements.txt`: `uvicorn[standard]`. Dockerfile CMD uses `uvicorn` |
| Data validation | Pydantic v2 | `backend/app/routes.py`: `from pydantic import BaseModel` — models: `FinancialMovement`, `MetricsFacets`, `MetricsSummaryItem`, etc. |
| Debugger | debugpy | `backend/requirements.txt`: `debugpy`. Dockerfile CMD: `python -m debugpy --listen 0.0.0.0:5678` |
| Test runner | pytest | `backend/requirements.txt`: `pytest`, `pytest-cov`. `backend/pyproject.toml`: `[tool.pytest.ini_options]` |
| HTTP test client | httpx (via Starlette TestClient) | `backend/requirements.txt`: `httpx`. Tests use `from fastapi.testclient import TestClient` |
| CORS | FastAPI CORSMiddleware | `backend/app/main.py`: `from fastapi.middleware.cors import CORSMiddleware` |
| No database | — | No DB driver in `backend/requirements.txt`. No DB config in `docker-compose.yml` |

## Frontend

| Layer | Technology | Evidence |
|---|---|---|
| Language | TypeScript 6.0 | `frontend/package.json`: `"typescript": "~6.0.2"` |
| UI framework | React 19 | `frontend/package.json`: `"react": "^19.2.4"`, `"react-dom": "^19.2.4"` |
| Build tool | Vite 8 | `frontend/package.json`: `"vite": "^8.0.4"`. `frontend/vite.config.ts` |
| CSS framework | Tailwind CSS 4 | `frontend/package.json`: `"tailwindcss": "^4.2.2"`, `"@tailwindcss/vite": "^4.2.2"`. `frontend/src/index.css`: `@import "tailwindcss"` |
| Charts | Recharts 3 | `frontend/package.json`: `"recharts": "^3.8.1"`. Used in `income-outcome-chart.tsx` and `profit-percent-chart.tsx` |
| Icons | Lucide React | `frontend/package.json`: `"lucide-react": "^1.8.0"`. Used in `kpi-row.tsx` and `dashboard-header.tsx` |
| UI primitives | Custom (shadcn-inspired) | `frontend/components.json`: shadcn config with `"style": "new-york"`. Components in `frontend/src/components/ui/`: `card.tsx`, `skeleton.tsx` |
| Utility CSS | clsx + tailwind-merge | `frontend/package.json`: `"clsx": "^2.1.1"`, `"tailwind-merge": "^3.5.0"`. Wrapped as `cn()` in `src/lib/utils.ts` |
| Class variance | class-variance-authority | `frontend/package.json`: `"class-variance-authority": "^0.7.1"` |
| Linting | ESLint 9 + typescript-eslint | `frontend/eslint.config.js`: `tseslint.configs.recommended`, `reactHooks.configs.flat.recommended`, `reactRefresh.configs.vite` |
| Test runner (frontend) | Vitest 4 | `frontend/package.json`: `"vitest": "^4.1.4"`. Test file: `src/lib/financial-utils.test.ts` |

## Infrastructure / Tooling

| Layer | Technology | Evidence |
|---|---|---|
| Container runtime | Docker Compose | `docker-compose.yml` at root — defines `frontend` and `backend` services |
| Backend container | `python:3.13-slim` | `backend/Dockerfile` |
| Frontend container | `node:24-alpine` | `frontend/Dockerfile` |
| Frontend port | 5173 | `docker-compose.yml` + `frontend/Dockerfile` |
| Backend port | 8000 (API) + 5678 (debug) | `docker-compose.yml` + `backend/Dockerfile` |
| Dev proxy | Vite proxy (`/api` → `http://backend:8000`) | `frontend/vite.config.ts` |
| Environment config | `VITE_API_BASE_URL` | `frontend/.env.example` (empty → uses Vite proxy) |
| Path alias | `@/` → `./src/` | `frontend/tsconfig.app.json` + `frontend/vite.config.ts` |
| Version control | Git | Git repo with `origin/main` remote |

## Key dependencies (non-obvious)

| Dependency | Why it matters | Evidence |
|---|---|---|
| `from __future__ import annotations` | Enables postponed evaluation of annotations (PEP 563/649), critical for Pydantic self-referencing models | `backend/app/routes.py` line 1 |
| `debugpy` | Debugger attached by default in the container — convenient for dev, a security risk if exposed in prod | `backend/Dockerfile` CMD |
| `autoprefixer` + `postcss` | Listed in `devDependencies` but Tailwind v4 handles prefixing natively — likely vestigial | `frontend/package.json` |
| `@vitejs/plugin-react` | Required for JSX transform in Vite; enables React Refresh in dev | `frontend/vite.config.ts` plugins |
| `@tailwindcss/vite` | Tailwind v4 Vite plugin — replaces the old PostCSS plugin chain | `frontend/vite.config.ts` plugins |