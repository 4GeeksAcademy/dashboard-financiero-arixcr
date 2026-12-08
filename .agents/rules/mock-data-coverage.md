# Rule: mock-data-coverage

**Scope:** `frontend/src/lib/mock-data.ts`
**Severity:** should

## Justification

`frontend/src/lib/mock-data.ts` contains 49 hardcoded movements. While they cover all months and most categories, some edge combinations appear only once (e.g., category "others" with operation_type "outcome" only in April). The backend's generated mock data (360 movements) has full coverage, but the frontend mock is separate and manually maintained.

If the frontend mock is used for visual testing or offline development, sparse coverage can hide rendering bugs for uncommon category/type combinations.

## Guidance

Either:
1. **Use the backend generator** as the single source of truth (generate on the frontend side too using the same logic), or
2. **Audit the frontend mock** to ensure at least one entry per combination of `operation_type × category × business_type`:

| | sales | suppliers | operational | administrative | others |
|---|---|---|---|---|---|
| **income** | ✅ | ❌ | ❌ | ❌ | ✅ |
| **outcome** | ❌ | ✅ | ✅ | ✅ | ✅ (1x) |

3. Add a comment at the top of `mock-data.ts` documenting what the data represents and its limitations.

## Validation

```bash
cd /workspaces/tarea-2. && python3 -c "
import json, re
with open('frontend/src/lib/mock-data.ts') as f:
    content = f.read()
# Extract all movements
items = re.findall(r'\{[^}]+\}', content)
cats = set()
for item in items:
    op = re.search(r'operation_type: \"(\w+)\"', item)
    cat = re.search(r'category: \"(\w+)\"', item)
    bt = re.search(r'business_type: \"(\w+)\"', item)
    if op and cat and bt:
        cats.add((op.group(1), cat.group(1), bt.group(1)))
print(f'Unique (op, cat, bt) combos: {len(cats)}')
print('Coverage:', sorted(cats))
"
```
