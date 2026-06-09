# AI00 — AI Collaboration Framework

> Keep every AI conversation traceable and reusable

---

## The Problem It Solves

When working with AI over weeks and months, the biggest pain point is:
**conversations grow long, and you can't find what was discussed before.**

AI00 solves this with a simple req→reply workflow: requirements go in a fixed file, answers go in a fixed file, and every answer references the exact line it came from.

---

## Quick Start (30 seconds)

**Step 1: Write requirements in `temp01_req.md`**

```
1. Check the login function for bugs
2. Also confirm the test coverage
```

**Step 2: AI organizes and answers in `temp03_reply.md`**

```
══════════════════════════════
❓ [2026-06-10 10:30]
Original:
[1] Check the login function for bugs
[2] Also confirm the test coverage

Organized questions (mapping original)
1. (orig [1]) Login bug check
2. (orig [2]) Test coverage review
───────────────────────────────
Answers

1. (orig [1]) Found session expiry issue — fixed in auth.js:42

2. (orig [2]) Current coverage: 73%. Recommend prioritizing login module.

📌 req line 1-2 → reply line 8 ✅
```

**Result**: At any point, the `📌` marker lets you trace every answer back to its source requirement.

---

## Structure

```
T00/
├── CLAUDE.md                    ← Root rules (auto-loaded)
├── AI00_Common/
│   ├── CLAUDE.md                ← Shared rules (incl. communication protocol)
│   ├── rules/                   ← AI behavior rules (R01–R10)
│   ├── .claude/commands/        ← Slash commands
│   └── projects/PROJECTS_INDEX.md
├── temp01_req.md                ← User writes requirements here
├── temp02_draft.md              ← Draft area
├── temp03_reply.md              ← AI writes answers here
└── PJxx_project_name/           ← Individual project folders
```

---

## Key Trigger Words

| Say this | AI does |
|----------|---------|
| `req line X onwards` | Read req from line X, answer and write to reply |
| `new project xxx` | Auto-create folder + register in PROJECTS_INDEX |
| `draft updated` | Read draft → append to req → answer → clear draft |
| `goodbye` | Auto-archive + update RESUME.md |

---

## Features

- **Line tracking**: Every answer references req/reply line numbers
- **Fast suggestion mode**: Direct recommendations, no fluff
- **Auto-archive**: Session end auto-updates RESUME.md
- **Slash commands**: `/t00-session-end` `/t00-git` `/t00-new-pj` etc.
- **Sub-agent support**: Explore / Plan / code-review agents built-in

---

## Projects

| Project | Path | Status |
|---------|------|--------|
| PJ14_email_agent | F:\T00\PJ14_email_agent | In development (email-driven tasks) |
| PJ20_dementia_app | F:\T00\PJ20_dementia_app | MVP complete (Japanese dementia app) |
| PJ26_md_reader | F:\T00\PJ26_md_reader | In development (MD reader + editor) |
| PJ28_ai_agent | F:\T00\PJ28_ai_agent | In development (AI Agent L2) |
| PJ29_ai_card | F:\T00\PJ29_ai_card | In development (AI card generator) |
| PJ90_myai | F:\T00\PJ90_myai | In development (Personal AI assistant) |

---

## License

[MIT License](LICENSE) — Free to use, modify, and distribute.
