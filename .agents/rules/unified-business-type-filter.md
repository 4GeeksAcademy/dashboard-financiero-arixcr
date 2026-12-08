# Rule: unified-business-type-filter

**Scope:** `backend/app/routes.py`
**Severity:** should

## Justification

The `business_type` filter is applied with ad-hoc list comprehensions in **4 endpoints** before calling `filter_movements()`:

```python
# Duplicated in get_metrics_summary, get_top_categories, get_metrics_comparison, get_metrics_alerts
if business_type is not None:
    movements = [item for item in movements if item.business_type == business_type]
filtered = filter_movements(movements, start_date, end_date, category, operation_type)
```

Meanwhile `category` and `operation_type` are filtered inside `filter_movements()` itself. This inconsistency means any new endpoint that needs `business_type` filtering must remember to add this snippet.

## Guidance

Add `business_type` as a parameter to `filter_movements()`:

```python
def filter_movements(
    movements: list[FinancialMovement],
    start_date: date | None,
    end_date: date | None,
    category: Category | None,
    operation_type: OperationType | None,
    business_type: BusinessType | None = None,  # ← add this
) -> list[FinancialMovement]:
    filtered = filter_movements_by_date(movements, start_date, end_date)
    if category is not None:
        filtered = [m for m in filtered if m.category == category]
    if operation_type is not None:
        filtered = [m for m in filtered if m.operation_type == operation_type]
    if business_type is not None:                # ← add this
        filtered = [m for m in filtered if m.business_type == business_type]
    return filtered
```

Then remove the ad-hoc comprehensions from all 4 endpoints and pass `business_type` directly to `filter_movements()`.

## Validation

```bash
cd backend && python -m pytest tests/ -v
# All 15 tests must still pass after refactoring
```
