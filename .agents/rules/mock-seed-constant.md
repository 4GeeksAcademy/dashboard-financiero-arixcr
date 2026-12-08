# Rule: mock-seed-constant

**Scope:** `backend/app/routes.py`, `backend/tests/test_routes.py`
**Severity:** must

## Justification

The literal `42` is hardcoded as the random seed in **7 endpoint functions** inside `routes.py` (`get_metrics`, `get_metrics_facets`, `get_metrics_summary`, `get_top_categories`, `get_metrics_comparison`, `get_metrics_alerts`, `get_b2b_metrics`, `get_b2c_metrics`) and also in `test_routes.py`. Changing the seed requires editing 8+ locations — a clear maintenance trap.

## Guidance

Define a module-level constant at the top of `routes.py`:

```python
MOCK_SEED: int = 42
```

Then reference it in every endpoint:

```python
movements = generate_mock_movements(seed=MOCK_SEED)
```

In tests, import the constant:

```python
from app.routes import MOCK_SEED
```

Never write the literal `42` (or any magic number) in multiple places.

## Validation

To validate, run the existing tests after extracting the constant — they must all pass because the seed value is unchanged.

```bash
cd backend && python -m pytest tests/ -v
```
