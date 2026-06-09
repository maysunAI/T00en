# R07 — GitHub Workflow Rules

> Applies to: GitHub publishing management for all AI00 framework projects

---

## Directory Structure Convention

```
F:\T00\
├── PJ02_publish\        ← Publishing staging area (local only, not committed to T00)
│   ├── T00en\           ← Corresponds to GitHub: maysunAI/T00en (English)
│   ├── T00\             ← Corresponds to GitHub: maysunAI/T00 (Chinese)
│   ├── help\            ← Corresponds to GitHub: maysunAI/help
│   └── helpen\          ← Corresponds to GitHub: maysunAI/helpen (English help)
└── Original project files (never modified)
```

**Principle: Original files are never modified — only operate in staging area.**

---

## Publishing Process (AI executes)

When user says "**publish [project name] to GitHub**":

1. **Select files** — pick publishable content from original project (exclude personal info, API keys, temp files)
2. **Copy to staging area** — place in `PJ02_publish\corresponding folder\`
3. **Verify** — check: no absolute paths, no API keys, README exists, .gitignore exists
4. **Report** — list what was included, what was excluded, issues found
5. **Wait for user confirmation** — push to GitHub only after confirmation

**Do not push to GitHub without confirmation.**

---

## Per-Repository Publishing Rules

### T00 (Framework — Chinese) → maysunAI/T00

Publish:
- `CLAUDE.md` (root)
- `AI00_Common/CLAUDE.md`
- `AI00_Common/rules/R*.md`
- `AI00_Common/.claude/commands/`
- `AI00_Common/_docs/help/H*.md`
- `setup.ps1` `migrate.ps1`
- `README.md` (Chinese)
- `LICENSE`

### T00en (Framework — English) → maysunAI/T00en

Publish:
- Same structure as T00, but all content translated to English
- README.md in English

Exclude:
- `temp0*.md` `RESUME.md` `REQ_STATUS.md`
- `tasks/` `Z01_archive/` `Z02_personal/`
- All `PJ*/` project folders
- `PJ02_publish/`

### PJxx Project Repositories

Publish (varies by project, basic rules):
- Code files (src/, app/, lib/ etc.)
- README.md
- package.json / requirements.txt (dependency descriptions)

Exclude:
- `node_modules/` `__pycache__/`
- `.env` `*.key` `credentials.json` `token.json`
- Personal test data

---

## Verification Checklist (Before each publish)

- [ ] No absolute paths like `F:\T00`
- [ ] No API keys / passwords (grep check)
- [ ] README.md exists with content
- [ ] .gitignore exists
- [ ] Code is runnable (README explains how to run)

---

## GitHub Operations

When user says "**help me [GitHub operation]**", AI uses `gh` CLI:

| User says | AI executes |
|-----------|------------|
| Create repo | `gh repo create` |
| Push code | `git push` |
| Create PR | `gh pr create` |
| View issues | `gh issue list` |
| Close issue | `gh issue close` |
