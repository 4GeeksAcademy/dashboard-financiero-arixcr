# Rule: agent-directory-structure

**Scope:** Repository root — `.agents/` and `memory-bank/`
**Severity:** must

## Justification

`AGENTS.md` explicitly defines the expected directory layout that agents must consult:

```text
./.agents
└─ /rules        → work instructions and rules
└─ /skills       → available agent skills
./memory-bank    → project memory (optional)
```

These directories did not exist when `AGENTS.md` was written. An agent following the guidance would find nothing.

## Guidance

- `.agents/rules/` — each rule is a separate Markdown file. All agents must review the files here before taking any action.
- `.agents/skills/` — each skill is a subdirectory with a `SKILL.md`. Place reusable agent capabilities here.
- `memory-bank/` — persistent project context. Create if the project accumulates conventions, decisions, or architectural notes that agents should remember across sessions.
- Keep a `.gitkeep` in each directory so they persist in version control even when empty.

## Validation

```bash
ls -d .agents/rules .agents/skills memory-bank 2>/dev/null
# All three should exist
```
