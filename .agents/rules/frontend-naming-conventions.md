# Rule: frontend-naming-conventions

**Scope:** `frontend/src/`
**Severity:** should

## Justification

The frontend follows a consistent naming pattern across all files:

| Artifact | Convention | Examples |
|---|---|---|
| File names | kebab-case | `kpi-card.tsx`, `income-outcome-chart.tsx`, `financial-utils.ts` |
| Component exports | PascalCase | `export function KPICard`, `export function IncomeOutcomeChart` |
| Type/interface names | PascalCase | `interface KPIMetrics`, `type OperationType` |
| CSS custom properties | kebab-case with `--` | `--chart-income`, `--income-badge` |
| Utility functions | camelCase | `formatCurrency`, `computeKPIs`, `cn` |

## Guidance

- **File names:** Always kebab-case. Use `financial-types.ts`, not `FinancialTypes.ts` or `financialTypes.ts`.
- **Components:** PascalCase for the exported function/class. The file should be kebab-case (`kpi-card.tsx` → `KPICard`).
- **Types and interfaces:** PascalCase, even for union type aliases (`OperationType`, not `operationType`).
- **CSS variables:** kebab-case with double-dash prefix (`--chart-profit`, not `--chartProfit` or `--ChartProfit`).
- **Regular functions and variables:** camelCase (`formatCurrency`, `computeMonthlyData`, `loading`).

## Validation

```bash
# Check no PascalCase filenames exist in src/
find frontend/src -name '*.tsx' -o -name '*.ts' | grep -E '[A-Z]' | grep -v node_modules
# Should return no results (or only index.tsx, App.tsx which are entry points)
```
