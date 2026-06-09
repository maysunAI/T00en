# R06 — Trust Level System

> Applies to: All projects under AI00 framework
> Status: Experimental (v0.1)

---

## What Are Trust Levels

Annotate files, code sections, or modules with a trust level to influence AI's modification strategy:

| Level | Annotation | AI Behavior |
|-------|-----------|-------------|
| `trust: high` | Core business logic, human-reviewed | Minimize changes, explain reason before modifying |
| `trust: medium` | Normal code | Modify normally, report changes |
| `trust: low` | Experimental/temporary code | Can rewrite boldly |
| `[manual edit]` | Comment marker, never touch | Skip completely (R03) |

---

## How to Use

### Method 1: File header comment

```python
# trust: high
# Manually tuned parameters, do not auto-modify
LEARNING_RATE = 0.001
```

```javascript
// trust: low
// Temporary test code, can be deleted anytime
function debugHelper() { ... }
```

### Method 2: Declare in CLAUDE.md

```markdown
## Trust Level Declaration
- `src/core/` — trust: high (core algorithm)
- `src/utils/` — trust: medium
- `tests/fixtures/` — trust: low
- `config/prod.yaml` — trust: high (production config)
```

### Method 3: Specify in conversation

```
This section is trust: high, please only modify line 20
```

---

## AI Behavior Rules

### When trust: high

- Before modifying: say "This section is marked trust: high, I suggest only changing XX, reason: YY"
- Don't self-initiate refactoring
- Don't "clean up" surrounding code while at it
- Only modify what was explicitly requested

### When trust: low

- Can rewrite boldly
- Can suggest replacement approaches
- Can merge or delete

### When not annotated

- Default to `trust: medium`

---

## Relationship with [manual edit]

`[manual edit]` comment (from R03) = never modify, regardless of trust level.
`trust: high` = modify cautiously, explain first.

Can be combined: `# [manual edit] trust: high`
