# Rule: at-alias-imports

**Scope:** `frontend/src/`
**Severity:** must

## Justification

The project configures the `@/` path alias in two places:
- `tsconfig.app.json`: `"@/*": ["./src/*"]`
- `vite.config.ts`: `resolve.alias["@"] = path.resolve(__dirname, "./src")`

Every import in the codebase uses this alias:
```typescript
import { Card } from '@/components/ui/card'
import { formatCurrency } from '@/lib/financial-utils'
import { type FinancialMovement } from '@/lib/financial-types'
```

No file uses relative paths like `../../lib/utils`.

## Guidance

- All local imports must use the `@/` alias from `src/`
- Never write relative imports that traverse directories (e.g., `../../../components/ui/card`)
- When adding a new module under `src/`, import it as `@/<module-path>`
- If a new workspace directory needs an alias, add it to both `tsconfig.app.json` and `vite.config.ts`

## Validation

```bash
# Find any relative imports that go up directories
grep -rn "from '\.\." frontend/src/ --include="*.ts" --include="*.tsx"
# Should return no results
```
