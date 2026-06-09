# R03 — Manual Edit Protection Rules

**Problem**: When Claude edits files, it may overwrite content the user manually modified.

---

## How to Mark Manual Edits (3 methods)

### Method 1: Comment in code (recommended)

```vue
<!-- [manual edit] Button moved to right side. Do not revert -->
```

```python
# [manual edit] This processing order is intentional, do not modify
```

```typescript
// [manual edit] This type cast is due to API limitations
```

### Method 2: Tell AI at session start

```
"[filename]'s [feature name] has been manually edited, please preserve it"
```

### Method 3: Add to the manual edit log in CLAUDE.md

Append a record to the manual edit log table at the end of `CLAUDE.md`.

---

## Claude's Obligations

1. When seeing a `[manual edit]` comment, absolutely do not modify that section
2. Before editing common files, check the manual edit log
3. When user says "I manually edited this", immediately record it in CLAUDE.md

---

## Manual Edit Log Format (in CLAUDE.md)

```markdown
| File | Feature/Location | Change | Date |
|------|-----------------|--------|------|
| `frontend/src/views/ImportView.vue` | Import tab — button | Moved to right side | 2026-05-25 |
```
