# R01 — Rule Priority System

> Status: v1.0 (2026-06-10)
> Purpose: Define the priority order of all rules. In case of conflict, higher level takes precedence.

---

## Priority Overview

```
L1 — Claude Code Efficiency (highest priority)
  ↓
L2 — Reply First (communication quality)
  ↓
L3 — T00 Framework (workflow standards)
  ↓
L4 — Development Standards (quality assurance)
```

In conflicts: **higher level rules take precedence, lower level rules yield**.

---

## Level 1 — Claude Code Efficiency (non-negotiable)

| # | Rule | Source |
|---|------|--------|
| 1.1 | Auto-load total ≤ 5k tokens (≈ 333 lines) | CLAUDE.md skip rules |
| 1.2 | Project-specific rules go in project CLAUDE.md — never in global `.claude/rules/` | This doc |
| 1.3 | Large features use skills (on-demand load), don't stack into CLAUDE.md | This doc |
| 1.4 | Skip irrelevant folders (Z01_archive / Z02_personal / PJzz / legacy projects) | CLAUDE.md |
| 1.5 | When req is updated, verify file line count first — if insufficient, say "file may not be saved" | CLAUDE.md communication rules |

---

## Level 2 — Reply First (non-negotiable)

| # | Rule | Source |
|---|------|--------|
| 2.1 | All substantive answers must be written to `temp03_reply.md` | CLAUDE.md most important rule |
| 2.2 | CLI outputs only brief confirmation (e.g., "Reply updated (line XX)"), never repeats reply content | CLAUDE.md |
| 2.3 | Reply format: verbatim original + AI organized + answer + line number + **date HH:MM** (include time, not just date) | CLAUDE.md |
| 2.4 | Each answer ends with: `📌 req line X-X → reply line XX ✅` | CLAUDE.md |
| 2.5 | Important content must be saved to appropriate files before session end (📦 suggestion format) | CLAUDE.md |
| **2.6** | **"Next steps / to-do" written in reply must be executed in the same session** — no "do it next time" | H37 |

---

## Level 3 — T00 Framework (workflow standards)

| # | Rule | Source |
|---|------|--------|
| 3.1 | Project content goes in project folder — don't scatter in T00 root | CLAUDE.md storage rules |
| 3.2 | "goodbye" triggers: SESSION_LOG + RESUME + next-session command | CLAUDE.md goodbye protocol |
| 3.3 | "new project xxx" auto-creates folder + registers | CLAUDE.md new project rules |
| 3.4 | "later / future / idea" → record to FUTURE_FEATURES.md, don't implement | R04 |
| 3.5 | Sections marked with `[manual edit]` comment are absolutely not modified | R03 |
| 3.6 | Clear operations require user consent | CLAUDE.md backup/clear rules |
| 3.7 | Help HTML: after modifying H*.md, auto-run gen_help_html.ps1 | CLAUDE.md (Hook) |

---

## Level 4 — Development Standards (conditional execution)

| # | Rule | Source |
|---|------|--------|
| 4.1 | trust: high → explain reason before modifying; trust: low → can rewrite boldly | R06 |
| 4.2 | Commit before major changes (creating multiple files / modifying rules / deleting files) | CLAUDE.md Git rules |
| 4.3 | 2000-line backup (auto-detected by PostToolUse Hook — AI doesn't need to check actively) | CLAUDE.md |
| 4.4 | Auto-install tools (npm/pip/MCP): **only triggered when user explicitly encounters a missing dependency** | CLAUDE.md Auto-Install |
| 4.5 | Small tasks: do directly; Large tasks (5+ files): spawn sub-agent | R05 |
| 4.6 | Don't commit sensitive files (.env/.pem/.key), PreToolUse Hook blocks it | settings.local.json |

---

## Conflict Resolution Log

| Conflict | Resolution |
|----------|-----------|
| Auto-Install (L4.4) may consume unnecessary tokens → violates L1.1 | Auto-Install downgraded to L4, added "user explicitly encounters missing" restriction |
| Old filenames in R00 (Req1.md) don't match actual files | R00 is historical reference; actual files are temp01/02/03 (CLAUDE.md is authoritative) |
| Slash command format in R00 (kebab-case) doesn't match actual | Actual uses t00- prefix (H28/CLAUDE.md is authoritative) |

---

## Extended Rules (on-demand, 7 total)

| Rule | Content | When to load |
|------|---------|-------------|
| R03 | Manual edit protection | When seeing `[manual edit]` comment |
| R05 | Multi-agent roles | Large tasks (5+ files) |
| R06 | Trust levels (= L4.1) | When trust: high/low annotations present |
| R07 | GitHub workflow | When publishing/pushing |
| R09 | Requirement estimation | When starting new feature |
| R10 | Market research (incl. original R08 search template) | When starting new project |

> Deprecated: R00 (dual-mode never implemented) / R04 (already in CLAUDE.md) / R08 (merged into R10) / R11 (conflicts with CLAUDE.md)
> Deprecated rules backup: `Z01_archive/20260610_rules_backup/`
