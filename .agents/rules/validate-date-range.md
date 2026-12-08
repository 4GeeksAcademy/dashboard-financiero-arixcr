# Rule: validate-date-range

**Scope:** `backend/app/routes.py`
**Severity:** should

## Justification

All endpoints that accept `start_date` and `end_date` parameters accept any combination, including `start_date > end_date`. When the dates are inverted, the endpoint silently returns an empty list with HTTP 200 — no error is raised.

```python
# Example: GET /api/metrics?start_date=2025-06-01&end_date=2025-01-01
# Returns 200 with [] — user has no way to know the dates were swapped
```

## Guidance

Add a Pydantic validator or a helper function that checks the invariant:

```python
from pydantic import field_validator

# Option 1: Validate in each endpoint
def validate_date_range(start_date: date | None, end_date: date | None) -> None:
    if start_date is not None and end_date is not None and start_date > end_date:
        raise HTTPException(
            status_code=422,
            detail=f"start_date ({start_date}) must be <= end_date ({end_date})",
        )

# Option 2: Use a Pydantic model for query params
class DateRangeParams(BaseModel):
    start_date: date | None = None
    end_date: date | None = None

    @field_validator("end_date")
    @classmethod
    def end_must_be_after_start(cls, v: date | None, info) -> date | None:
        if v is not None and info.data.get("start_date") and info.data["start_date"] > v:
            raise ValueError("end_date must be >= start_date")
        return v
```

## Validation

```bash
cd backend && python -c "
from app.routes import validate_date_range
from fastapi import HTTPException
from datetime import date
try:
    validate_date_range(date(2025,6,1), date(2025,1,1))
    print('FAIL: should have raised')
except HTTPException as e:
    assert e.status_code == 422
    print('PASS: 422 raised for inverted dates')
"
```
