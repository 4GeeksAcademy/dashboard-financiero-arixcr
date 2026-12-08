# Rule: test-naming-conventions

**Scope:** `backend/tests/test_routes.py`, any future test files
**Severity:** should

## Justification

All test functions in `test_routes.py` follow the pattern `test_<unit>_<condition>`:

| Test name | What it verifies |
|---|---|
| `test_health_endpoint_returns_ok` | /health returns 200 |
| `test_b2b_endpoint_only_returns_b2b_records` | /api/metrics/b2b filters correctly |
| `test_metrics_endpoint_respects_date_filters` | Date params work |
| `test_metrics_facets_returns_filter_options_and_date_range` | Facets endpoint shape |

The pattern `test_<unidad>_<condición>` makes it clear what is being tested and under what scenario, without needing to read the test body.

## Guidance

Name every test function as `test_<feature_or_unit>_<expected_behavior_or_condition>`.

```python
# ✅ Good
def test_metrics_summary_by_month_returns_balances(): ...
def test_top_categories_returns_limited_sorted_categories(): ...

# ❌ Ambiguous
def test_summary(): ...
def test_top_categories(): ...
```

## Validation

```bash
grep -n "^def test_" backend/tests/test_routes.py
# Every name should match /test_[a-z]+_[a-z]+/
```
