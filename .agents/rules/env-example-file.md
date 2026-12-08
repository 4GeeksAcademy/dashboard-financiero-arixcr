# Rule: env-example-file

**Scope:** `frontend/.env.example`, documentation in `README.md`
**Severity:** must

## Justification

`README.md` instructs users to "copy `frontend/.env.example` to `.env`" — and the file **does** exist. It must be kept in sync with the actual environment variables the project uses, so the documented setup step always works.

The current `.env.example` contains:

```
VITE_API_BASE_URL=
```

## Guidance

- Always keep `.env.example` in sync with the environment variables the code actually reads
- Every variable that appears in `import.meta.env.VITE_*` should have a documented entry in `.env.example`
- Actual `.env` files (with real secrets) must remain in `.gitignore`
- Never commit `.env` files to the repository

## Validation

```bash
# The .env.example file must exist
ls frontend/.env.example

# Every VITE_ variable used in the code must have an entry in .env.example
grep -r "import.meta.env\." frontend/src/ | sed "s/.*\.\(VITE_[A-Z_]*\).*/\1/" | sort -u
# Then verify each is documented in .env.example
```
