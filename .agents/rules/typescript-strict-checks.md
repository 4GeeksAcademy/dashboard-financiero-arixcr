# Rule: typescript-strict-checks

**Scope:** `frontend/tsconfig.app.json`
**Severity:** must

## Justification

`tsconfig.app.json` enables two strict unused-code checks:

```json
"noUnusedLocals": true,
"noUnusedParameters": true,
```

These catch dead code at compile time. Disabling them would allow unused variables and parameters to accumulate, making the codebase harder to read and maintain.

## Guidance

- Never set `noUnusedLocals` or `noUnusedParameters` to `false`
- If a parameter is intentionally unused (e.g., callback signature), prefix it with `_`: `function handler(_event: MouseEvent)`
- If a variable is intentionally unused, either remove it or use a comment explaining why it's needed
- Run `tsc -b` (or `npm run build`) to verify no unused-code errors before committing

## Validation

```bash
cd frontend && npx tsc -b --noEmit 2>&1 | head -20
# Should produce no errors related to unused locals/parameters
```
