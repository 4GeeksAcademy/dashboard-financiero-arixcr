# Rule: fetch-retry-on-failure

**Scope:** `frontend/src/App.tsx`
**Severity:** should

## Justification

`fetchFinancialData()` in `App.tsx` makes a single `fetch()` call with no retry logic:

```typescript
async function fetchFinancialData(): Promise<FinancialMovement[]> {
  const response = await fetch(`${API_BASE_URL}/api/metrics`);
  if (!response.ok) {
    throw new Error(`Failed to fetch financial data: ${response.status}`);
  }
  return response.json();
}
```

If the network flakes or the backend is momentarily unavailable (e.g., during Docker Compose startup races), the user sees a permanent error state with no recovery.

## Guidance

Implement retry with exponential backoff:

```typescript
async function fetchFinancialData(
  retries = 3,
  baseDelay = 500,
): Promise<FinancialMovement[]> {
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const response = await fetch(`${API_BASE_URL}/api/metrics`);
      if (!response.ok) {
        throw new Error(`Failed to fetch financial data: ${response.status}`);
      }
      return response.json();
    } catch (err) {
      if (attempt === retries) throw err;
      const delay = baseDelay * Math.pow(2, attempt);
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
  throw new Error("Unreachable");
}
```

For larger projects, consider using a library like `react-query` (TanStack Query) which provides retry, caching, and loading states out of the box.

## Validation

```bash
# Simulate a failing backend, then a succeeding one:
# Start backend, stop it, start frontend — should retry and recover when backend comes back
cd frontend && npx vitest run 2>/dev/null || echo "No frontend tests yet"
```
