# Rule: vite-proxy-pattern

**Scope:** `frontend/vite.config.ts`, `frontend/src/App.tsx`
**Severity:** should

## Justification

The project uses Vite's dev proxy to forward `/api` requests to the backend (`http://backend:8000`). The frontend code reads `import.meta.env.VITE_API_BASE_URL ?? ""` — when the env var is empty (default), requests go through the Vite proxy, avoiding CORS issues in development.

This pattern is already implemented and working:
- `vite.config.ts` proxies `/api` → `http://backend:8000`
- `App.tsx` uses `const API_BASE_URL = import.meta.env.VITE_API_BASE_URL ?? ""`
- No CORS preflight needed for same-origin proxy requests

## Guidance

- Never hardcode a backend URL in frontend code
- Always use the pattern: `const API_BASE_URL = import.meta.env.VITE_API_BASE_URL ?? ""`
- Set `VITE_API_BASE_URL` only when the frontend must talk to a different backend origin (e.g., production deployment)
- The Vite proxy config must stay in sync with the actual backend port/container name

## Validation

```bash
grep -r "localhost:8000" frontend/src/ --include="*.tsx" --include="*.ts"
# Should return no results — the URL is only in vite.config.ts proxy target
```
