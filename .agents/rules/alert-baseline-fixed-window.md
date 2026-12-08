# Rule: alert-baseline-fixed-window

**Scope:** `backend/app/routes.py` — function `detect_outcome_alerts()`
**Severity:** should

## Justification

`detect_outcome_alerts()` computes `baseline` as the running average of all previous periods:

```python
historical_outcomes: list[float] = []
for item in summary:
    if historical_outcomes:
        baseline = sum(historical_outcomes) / len(historical_outcomes)
        ...
    historical_outcomes.append(item.outcome)
```

This means the baseline changes as each period is processed: period 3 is compared against the average of periods 1-2, period 4 against periods 1-3, etc. The alert threshold drifts over time, making it harder to interpret results consistently.

## Guidance

Use a **fixed baseline window** instead:

```python
def detect_outcome_alerts(
    summary: list[MetricsSummaryItem],
    threshold: float,
    baseline_periods: int = 6,  # first N periods form the baseline
) -> list[MetricsAlert]:
    if len(summary) <= baseline_periods:
        return []

    baseline_outcomes = [item.outcome for item in summary[:baseline_periods]]
    baseline_avg = sum(baseline_outcomes) / len(baseline_outcomes)

    alerts: list[MetricsAlert] = []
    for item in summary[baseline_periods:]:
        increase_ratio = (item.outcome - baseline_avg) / baseline_avg
        if increase_ratio > threshold:
            alerts.append(
                MetricsAlert(
                    period=item.period,
                    outcome_total=round(item.outcome, 2),
                    baseline_average=round(baseline_avg, 2),
                    increase_ratio=round(increase_ratio, 4),
                )
            )
    return alerts
```

This produces deterministic, interpretable alerts: every period is compared against the same fixed baseline.

## Validation

```bash
cd backend && python -m pytest tests/ -v -k "alert"
# Must still pass after refactoring
```
