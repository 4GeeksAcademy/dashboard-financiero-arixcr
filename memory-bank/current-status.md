# Current Status

## What works

- **All 15 backend tests pass** (`cd backend && python -m pytest tests/ -v`).
- **TypeScript compiles with zero errors** (`cd frontend && npx tsc -b --noEmit`).
- **Docker Compose builds and starts** both services (`docker compose up --build`).
- **API endpoints respond correctly** (verified by tests):
  - `GET /health` → 200 + `{"status": "ok"}`
  - `GET /api/metrics` → returns 360 movements, seed=42 reproducible
  - `GET /api/metrics/b2b` → only B2B records
  - `GET /api/metrics/b2c` → only B2C records
  - `GET /api/metrics/facets` → all filter options + date range
  - `GET /api/metrics/summary` → aggregated by day/week/month
  - `GET /api/metrics/categories/top` → sorted, limited results
  - `GET /api/metrics/comparison` → delta between periods
  - `GET /api/metrics/alerts` → anomaly detection
- **Frontend renders** dashboard layout with KPI cards, income/outcome chart, and profit margin chart.
- **Skeleton loading states** — all chart and KPI components have a `loading` prop that renders `<Skeleton/>`.
- **Dark theme** — `index.css` defines both light (`:root`) and dark (`.dark`) color schemes.
- **Vite dev proxy** — `/api` requests forwarded to backend container automatically.
- **ESLint** — `eslint .` passes with no errors.
- **Rule files created** — 20 rule files in `.agents/rules/`.
- **Agent directory structure** — `.agents/rules/`, `.agents/skills/`, `memory-bank/` all exist.
- **CORS config fixed** — `allow_credentials=False` (was `True` with `origins=["*"]`, which is invalid).
- **Mock seed extracted to constant** — `MOCK_SEED = 42` in `routes.py`, imported by tests.
- **Pytest configured via pyproject.toml** — `conftest.py` no longer hacks `sys.path`.
- **`.env.example` exists** and is referenced correctly by `README.md`.

## Known gaps

### Backend

| Gap | Details | Evidence |
|---|---|---|
| Mock data regenerated per request | `generate_mock_movements(MOCK_SEED)` called in 7 endpoints — no caching | `backend/app/routes.py` lines 255, 264, 277, 295, 311, 350, 370, 386 |
| No input validation for date range | `start_date > end_date` returns empty list with 200 instead of 422 | All endpoints accept `start_date`/`end_date` as `Query(default=None)` with no cross-field validation |
| Business type filter duplicated | Same list comprehension repeated in 4 endpoints | `backend/app/routes.py` lines 280, 300, 317, 357 |
| Redundant sorting | `ensure_chronological_order()` sorts already-sorted data | `backend/app/routes.py` — `generate_mock_movements()` already sorts at line 75 |
| All logic in one file | ~400 lines in `routes.py` — no separation of concerns | `backend/app/routes.py` |
| Debugger exposed in Docker | Port 5678 always open, `debugpy` in CMD | `backend/Dockerfile` |
| ~~No `pyproject.toml`~~ | ✅ **Resolved in fase 3** — created `pyproject.toml` with `[tool.pytest.ini_options] pythonpath = [".."]` to replace `sys.path` hack | `backend/pyproject.toml` |
| No unit tests for business logic | All 15 tests are integration tests via TestClient | `backend/tests/test_routes.py` — only endpoint tests |
| Test for `financial-utils.test.ts` exists but no test report available | File exists on disk but may not be part of a run script | `frontend/src/lib/financial-utils.test.ts` |

### Frontend

| Gap | Details | Evidence |
|---|---|---|
| No retry on fetch failure | Single `fetch()` with no retry logic | `frontend/src/App.tsx` `fetchFinancialData()` |
| No frontend unit tests in CI | `financial-utils.test.ts` exists but `package.json` has no CI test step beyond `test` script | `frontend/package.json` scripts |
| `autoprefixer`/`postcss` likely vestigial | Listed in `devDependencies` but Tailwind v4 doesn't need them | `frontend/package.json` |
| Frontend mock data unused | `mock-data.ts` has 49 hardcoded movements but is not imported anywhere in the running app | `frontend/src/lib/mock-data.ts` vs `App.tsx` |

### Documentation / DX

| Gap | Details | Evidence |
|---|---|---|
| No `.gitignore` for `__pycache__` | `backend/app/__pycache__/` and `backend/tests/__pycache__/` exist | Git status shows them as untracked (if `__pycache__/` is in `.gitignore`, it's working) |
| `AGENTS.md` directories now exist | `.agents/rules/`, `.agents/skills/`, `memory-bank/` all created in fase 3 | File tree |
| No `SKILL.md` files in `.agents/skills/` | Directory exists but empty (only `.gitkeep`) | `.agents/skills/` |

## Violations detected (non-blocking)

- **`financial-utils.test.ts`** exists but may need to be run separately (`cd frontend && npx vitest run`).
- **`autoprefixer` + `postcss`** in `package.json` — Tailwind v4 does not need these; they are leftovers from v3.

## Next priorities (based on evidence)

1. **Cache mock data** — apply `lru_cache` to `generate_mock_movements()` so it generates once per process.
2. **Add unit tests** for `filter_movements_by_date`, `summarize_movements`, `detect_outcome_alerts`, etc.
3. **Unify business_type filter** — add `business_type` parameter to `filter_movements()`.
4. **Add date-range validation** — return 422 for `start_date > end_date`.
5. **Add retry logic** to `fetchFinancialData()` in the frontend.
6. **Remove vestigial `autoprefixer`/`postcss`** from frontend `devDependencies`.
7. **Create `SKILL.md` examples** in `.agents/skills/`.