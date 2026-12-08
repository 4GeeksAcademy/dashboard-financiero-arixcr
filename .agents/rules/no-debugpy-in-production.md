# Rule: no-debugpy-in-production

**Scope:** `backend/Dockerfile`
**Severity:** must

## Justification

The backend Dockerfile runs the debugger by default:

```dockerfile
EXPOSE 8000 5678
CMD ["python", "-m", "debugpy", "--listen", "0.0.0.0:5678", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

This exposes a debugger port (5678) that allows arbitrary code execution if reachable. The `--reload` flag also restarts the server on file changes, which is inappropriate for production.

## Guidance

Use **one of these approaches** to separate dev from prod:

**Option A — Docker Compose profile (recommended):**

```yaml
# docker-compose.yml
services:
  backend:
    # ... build, ports, etc.
    profiles: ["debug"]   # only starts with --profile debug
```

**Option B — Separate Dockerfile:**

Create `backend/Dockerfile.prod` without debugpy and `--reload`:

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Option C — Environment variable toggle:**

```dockerfile
CMD ["sh", "-c", "if [ \"$DEBUG\" = \"true\" ]; then python -m debugpy --listen 0.0.0.0:5678 -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload; else uvicorn app.main:app --host 0.0.0.0 --port 8000; fi"]
```

## Validation

```bash
# No debugpy in production build
grep -c "debugpy" backend/Dockerfile
# Should be 0 if using Dockerfile.prod or the env-var approach
```
