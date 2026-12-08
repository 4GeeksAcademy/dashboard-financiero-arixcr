# Rule: cache-mock-data

**Scope:** `backend/app/routes.py`
**Severity:** should

## Justification

`generate_mock_movements(seed=42)` is called **7 times per page load** — once in each endpoint handler. Each call generates 360 `FinancialMovement` objects from scratch. For a single-user dashboard this is wasteful; under load it will not scale.

```python
# routes.py — 7 endpoints all call this:
movements = generate_mock_movements(seed=MOCK_SEED)
```

## Guidance

Cache the generated dataset so it is created once per process lifetime:

```python
from functools import lru_cache

@lru_cache(maxsize=1)
def get_mock_movements(seed: int = MOCK_SEED) -> list[FinancialMovement]:
    return generate_mock_movements(seed=seed)
```

Then every endpoint calls `get_mock_movements()` instead of `generate_mock_movements()`. The `lru_cache` ensures only the first call generates data; subsequent calls return the cached list.

**Caveat:** `lru_cache` requires hashable arguments. Since we only ever use one seed, this is safe. If you need seed variation, use a module-level variable instead.

## Validation

```bash
cd backend && python -c "
from app.routes import get_mock_movements, generate_mock_movements
a = get_mock_movements()
b = get_mock_movements()
assert a is b, 'Cache not working — objects differ'
print('Cache OK: same object returned')
"
```
