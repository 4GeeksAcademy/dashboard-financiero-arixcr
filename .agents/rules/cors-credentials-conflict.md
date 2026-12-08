# Rule: cors-credentials-conflict

**Scope:** `backend/app/main.py`
**Severity:** must

## Justification

In `backend/app/main.py` (line 9), CORS is configured with both `allow_origins=["*"]` and `allow_credentials=True`. The [Fetch specification](https://fetch.spec.whatwg.org/#cors-protocol-and-credentials) explicitly forbids the wildcard when credentials are enabled — browsers will ignore the `*` and the request fails.

## Guidance

For **development**, use the wildcard without credentials:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=False,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

For **production**, list explicit origins if credentials are needed:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://myapp.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## Validation

After changing `allow_credentials` to `False`, the frontend must still be able to fetch from the backend (since no cookies or auth headers are used in this project).
