# Rule: backend-route-conventions

**Scope:** `backend/app/routes.py`
**Severity:** should

## Justification

The project consistently uses:
- Filename `routes.py` (not `views.py`, `endpoints.py`, `handlers.py`)
- Function prefix `get_` for all GET endpoint handlers (`get_metrics`, `get_b2b_metrics`, `get_metrics_summary`, etc.)
- Underscore prefix `_` for module-private helpers (`_build_movement`, `_year_for_month`)
- No prefix for public utility functions (`filter_movements`, `summarize_movements`, `build_metrics_facets`)

These conventions are already established across all ~400 lines of `routes.py`.

## Guidance

- All new endpoint files must be named `routes.py` (or be a router module under `routes/`)
- Every GET handler function must start with `get_`
- Functions used only within the module must have an `_` prefix
- Functions intended for reuse (including from tests) must have no prefix

## Examples

```python
# ✅ Good — private helper
def _build_movement(...): ...

# ✅ Good — public utility
def filter_movements(...): ...

# ✅ Good — endpoint handler
@router.get("/api/metrics")
def get_metrics(...): ...

# ❌ Bad — endpoint handler without get_ prefix
@router.get("/api/metrics")
def metrics(...): ...

# ❌ Bad — public function named as private
def _filter_movements(...): ...
```
