# Rule: pytest-config

**Scope:** `backend/tests/conftest.py`, backend test configuration
**Severity:** must

## Justification

`backend/tests/conftest.py` manually mutates `sys.path` to add the project root:

```python
ROOT_DIR = Path(__file__).resolve().parents[1]
if str(ROOT_DIR) not in sys.path:
    sys.path.insert(0, str(ROOT_DIR))
```

This is fragile (depends on file-system layout) and non-standard. Pytest has built-in mechanisms for this.

## Guidance

Replace the `conftest.py` hack with one of these approaches:

**Option A — `pyproject.toml` (preferred):**

```toml
[tool.pytest.ini_options]
pythonpath = [".."]
```

**Option B — `pytest.ini`:**

```ini
[pytest]
pythonpath = ..
```

Both tell pytest to add the parent directory (the backend root) to `sys.path` automatically.

After making this change, `conftest.py` can be simplified to just:

```python
# conftest.py — no sys.path manipulation needed
```

## Validation

```bash
cd backend && python -m pytest tests/ -v
```

All tests must pass without the `sys.path` hack.
