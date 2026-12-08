# Rule: add-unit-tests-for-business-logic

**Scope:** `backend/tests/test_routes.py`
**Severity:** should

## Justification

All 15 tests in `test_routes.py` test endpoints through `TestClient` (integration tests). None of the following public business-logic functions have direct unit tests:

- `filter_movements_by_date()`
- `filter_movements()`
- `summarize_movements()`
- `build_metrics_facets()`
- `build_top_categories()`
- `calculate_net_value()`
- `detect_outcome_alerts()`

These functions are only tested indirectly through endpoint calls, making it harder to isolate bugs in business logic from HTTP/routing issues.

## Guidance

Add a `test_unit_*.py` file (or append to `test_routes.py`) with direct unit tests for each public function:

```python
def test_filter_movements_by_date_none_returns_all():
    """When both dates are None, returns the full list unchanged."""
    movements = generate_mock_movements(seed=MOCK_SEED)
    result = filter_movements_by_date(movements, None, None)
    assert result == movements

def test_summarize_movements_by_month_structure():
    """Summary returns expected keys for each period."""
    movements = generate_mock_movements(seed=MOCK_SEED)
    summary = summarize_movements(movements, "month")
    assert all("period" in item.model_dump() for item in summary)
    assert all(item.income >= 0 for item in summary)
    assert all(item.outcome >= 0 for item in summary)
```

## Validation

```bash
cd backend && python -m pytest tests/ -v --co
# Should show test_unit_* tests alongside existing endpoint tests
```
