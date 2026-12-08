# Rule: avoid-redundant-sorting

**Scope:** `backend/app/routes.py`
**Severity:** should

## Justification

`generate_mock_movements()` already sorts its output (`movements.sort(key=lambda item: item.create_date)` at line 75). Then every endpoint calls `ensure_chronological_order()` which does another full `sorted()` on already-sorted data.

The `filter_movements_by_date()` function also preserves the original order (it filters with list comprehensions, not sets). So the second sort is always redundant.

## Guidance

Either:
1. **Remove** the redundant `sorted()` calls and rely on the invariant that data enters the pipeline sorted, or
2. **Replace** the defensive sort with an assertion to document the invariant:

```python
def ensure_chronological_order(movements: list[FinancialMovement]) -> list[FinancialMovement]:
    assert all(
        movements[i].create_date <= movements[i+1].create_date
        for i in range(len(movements) - 1)
    ), "Movements must already be sorted"
    return movements
```

Option 2 preserves the defensive check without the O(n log n) cost of sorting already-sorted data.

## Validation

```bash
cd backend && python -m pytest tests/ -v
# All tests must pass (the assertion verifies the invariant)
```
