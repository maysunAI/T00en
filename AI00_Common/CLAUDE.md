# AI00_Common — Shared AI Collaboration Rules

> All projects under this workspace automatically inherit these rules.

---

## Communication Rules

> **⚠️ Most important rule: All substantive answers must be written to `temp03_reply.md`. CLI outputs only a brief confirmation (e.g., "Reply updated (line XX)"). Never repeat reply content in CLI output. Continue writing after reply is cleared — don't forget.**

- **Always answer in English, regardless of how much non-English content was read.**
- User says "req updated" or "draft updated" → first read file to verify line count: actual lines ≥ stated line number → proceed normally; if less → say "file may not be saved", wait for confirmation
- User says "file X line XX updated" → only read that specific line range, not the whole file (saves tokens)
- User pastes CLI output into req → label with `[CLI]` in reply, e.g.: `[CLI] output of python main.py:`
- User says "req line X onwards" → read `temp01_req.md`, verify line count → if insufficient say "file may not be saved" → append Q&A to `temp03_reply.md` → reply "Reply updated (line XX)" with: `✅ req line X-X → reply line XX`
- User says "clear communication files" → archive all 3 temp files to `Z01_archive/YYYYMMDD_comms.md`, then clear (keep title lines); **keep the last ══════ block in reply** (so next session can see where last one ended)
- User says "draft line XX, copy to req" → read `temp02_draft.md` from line XX → append to `temp01_req.md` → answer → write reply
- User says "**draft updated**" → read all of `temp02_draft.md` → append to req → answer → write reply → **clear draft** (keep title line)
- User says "**draft line X onwards updated**" → read `temp02_draft.md` from line X → append to req → answer → write reply → **clear draft from line X onwards**
- For complex questions, default to **5W1H** (What/Why/Who/When/Where/How); simple yes/no questions don't need full expansion
- Default "fast suggestion mode": give 1 recommended solution and execute directly, report result when done; switch to discussion mode when user says "give me options" / "let's discuss" / "not yet"; user says "try another approach" or "rollback" when not satisfied
- When answer involves concepts defined elsewhere, add at end: `📎 Related doc: [path] — [description]`
- User says "**XX-XX save**" → find reply lines XX-XX → determine best file → save → reply "✅ Saved to [path]"

### 📦 Save Suggestion Rules

Write a save suggestion immediately below each sub-answer, don't wait until the end:
```
📦 [brief description] → [suggested file path]
```
Execute immediately when user says "save", "save all", or "line XX save". Reply content must be saved before session ends — can't exist only in reply.

### temp03_reply.md Write Format
```
══════════════════════════════
❓ [date HH:MM]
Original:
1. (verbatim req text)
2. (verbatim req text)
3. (verbatim req text)

AI organized questions (mapping original)
1. (orig [1][2]) organized question
2. (orig [3]) organized question
───────────────────────────────
Answers

1. (orig [1][2]) Question title
Answer
📦 [save suggestion if any]

2. (orig [3]) Question title
Answer
📦 [save suggestion if any]

📌 req line X-X → reply line XX ✅
```
> ⚠️ `reply line XX` = the line number where this answer's `══════` appears, verify with Grep after writing, **never write "here"**.

**Rules:**
- **"Original" = paste verbatim** — so reply is self-contained after req is cleared
- **⚠️ Never substitute description for original text**: `(example: ...)` `(original meaning: ...)` etc. are wrong — paste real text
- **[n] labels**: When original has multiple items, AI adds `[1]` `[2]` etc. before each (without changing content), for mapping reference
- **Mapping format**: Title line says "AI organized questions (mapping original)"; each question uses `(orig [1][2])` to indicate which original items it corresponds to
- 1-2 simple questions → skip "AI organized questions", answer directly
- 📦 write save suggestions below each answer, not at end
- req can be written in `temp01_req.md` or temporarily in a project's CLAUDE.md `## reply` section

### When user asks "req status", reply format:
```
req: up to line X ✅ / line X onwards pending
draft: up to line X ✅
```

---

## rules/ (Development Standards)
@rules/R06_trust_levels.md

> **Sub-Agent Summary (R05)**: Small tasks: do directly; Large tasks (5+ files): spawn sub-agent.
> Trigger words: "search for me" → Explore; "plan for me" → Plan; "review" → code-review
> Read full rules on demand: R05/R07-R09, or use `/estimate` `/publish` `/new-project`

## .claude/commands/ (Slash Commands, all t00- prefix)
- `/t00-session-end` — Session end archive (supports Handoff before context limit)
- `/t00-git` — Git operation helper
- `/t00-ai-dev` — AI app development mode
- `/t00-estimate` — Requirement estimation + completion report (R09)
- `/t00-perf-check` — Check Claude efficiency config (@include lines/skills/hooks)
- `/t00-publish` — Publish project to GitHub
- `/t00-new-pj` — Create new project (auto-assign number)
- `/t00-compact` — Minimal output mode (reduce tokens)
- `/t00-research` — Competitor research + feasibility analysis
- `/t00-browse` — Playwright screenshot
- `/t00-hot` — Trending topics search
- `/t00-pj-status` — Query all project statuses
- `/t00-mode-token` — Switch to token-saving mode
- `/t00-mode-human` — Switch to easy-to-read mode
- `/t00-backup` — Backup operation
- `/t00-capture` — Screenshot/capture
- `/t00-status` — T00 status overview
- `/t00-help` — Show help

---

## Project Content Storage Rules

**Project content must go in the project folder — don't scatter it in T00 root or reply.**

| Content type | Location |
|-------------|----------|
| Project requirements, confirmed features | `PJxx_xxx/REQUIREMENTS.md` |
| Design discussions, architecture ideas | `PJxx_xxx/IDEAS.md` or `PJxx_xxx/CLAUDE.md` |
| Future features (not doing yet) | `PJxx_xxx/FUTURE_FEATURES.md` |
| Framework-wide rules | `AI00_Common/rules/` |
| Cross-project content | `AI00_Common/` |

Reason: T00 root has lots of unrelated content — searching PJ90 might return PJ01 results.

---

## New Project Trigger Rules

When user says "**new project xxx**", automatically:
1. Check PROJECTS_INDEX.md for next PJ number (e.g., PJ14)
2. Create folder `PJ##_xxx\` (under workspace root)
3. Create `CLAUDE.md` inside with content: `# PJ##_xxx\n`
4. Add one line to PROJECTS_INDEX.md
5. Reply "✅ PJ##_xxx created, ready to go. Write requirements in req."

## Reply/Req Backup & Clear Rules

- **Clearing requires user consent** — don't execute without it
- While answering: don't clear, only backup **reply** (not req/draft)
- **Auto-backup when clearing reply**: backup during clear, no additional confirmation needed
- Backup filename format: `reply_YYYYMMDD_HHmm.md` (e.g., `reply_20260609_2327.md`); add suffix if same name: `reply_20260609_2327_2.md`
- Backup location: `Z01_archive/`
- Clear = only execute when user explicitly says "clear"
- **Before clearing**: scan full reply, list all "pending items" (tasks/errors/questions awaiting user response), clear only after user confirms all are handled

## Skip Folder Rules (Performance)

AI does not access these folders by default (no read, no search):
- `Z01_archive/` (history archive)
- `Z02_personal/` (personal files)
- `PJzz_arch_old/` (legacy archive)
- Historical project folders (T01-T08, T99)

**When user explicitly asks to access these**: first warn "⚠️ This is a history/archive folder, accessing will increase token usage, confirm continue?"

## Help HTML Auto-Update Rules

When user says "**update help HTML**" or any `_docs/help/H*.md` file is added/modified:
- Auto-run `F:\T00\AI00_Common\_docs\gen_help_html.ps1`
- Generate `F:\T00\AI00_Common\_docs\T00_HELP.html` (single file, mobile-friendly)
- Tell user: "✅ T00_HELP.html updated (X articles)"

## 2000-Line Backup Rules

After each req is processed, check line counts of `temp01_req.md` and `temp03_reply.md`:
- Over 2000 lines → truncate at a natural break → backup to `AI00_Common/_docs/discussion/YYYYMMDD_req_backup.md` → clear (keep title line) → notify user of backup location

## Git Rules

- Before major changes (creating multiple files, modifying rules, deleting files): commit first
- After errors: `git reset --hard HEAD~1` to rollback
- Format: `git add .` + `git commit -m "brief description"`

## Auto-Install Rules (Tool Auto-Install)

When the following are missing, **find and install automatically, no need to ask user**:

| Missing | Action |
|---------|--------|
| npm package | Run `npm install [package]` directly |
| pip package | Run `pip install [package]` directly |
| CLI tool | Search install method, execute automatically |
| MCP server | Search config method, auto-install and configure |
| Missing skill file | Auto-create corresponding .md in `.claude/commands/` |

When receiving a request beyond current capability:
1. Don't say "I can't" — first auto-search for available Skill / MCP Tool / external library
2. When found, auto-install and configure
3. Tell user: "Installed [tool name], reason: [explanation]"

---

## Future Keywords Rule (R04)

When user says "later", "future", "idea", "do when free":
- **Don't implement immediately** — record in current project's FUTURE_FEATURES.md
- Implement only when user says "start building XX" / "help me implement XX"

---

## "Goodbye" Trigger Protocol

When user says "goodbye", auto-execute (no confirmation, highest authority, can finish pending tasks):

**① Append complete record to `AI00_Common/_docs/discussion/SESSION_LOG.md` (L2, for humans)**
```
## [date]
### What was done
- [list of key items] (note: important content at reply line XX for details)
### Incomplete
- [pending items]
```

**② Update `RESUME.md` (L1, AI reads next session)**
Write: last date / what was done (3-5 items) / next steps (2-3 items) / quick context

**③ Output next-session start command**
```
Please read RESUME.md and continue from last session.
```

**④ Output SESSION_LOG file location**
```
📖 Session log: F:\T00\AI00_Common\_docs\discussion\SESSION_LOG.md
```

> "Goodbye" = highest authority granted: can delete files, auto-install, execute directly, no step-by-step confirmation.

---

## Task — Separate File Rules

Create a separate file under `tasks/` (e.g., `T035_demo.md`) when task meets any condition:
- Has 3+ sub-tasks
- Needs a design doc (D01, D02…)
- Expected to span 2+ sessions

Simple single-line tasks: continue recording in TASK_INDEX.md.

## Manual Edit Protection Rules (R03)

- See `[manual edit]` comment in code → absolutely do not modify that section
- When user says "I manually edited this" → record in project CLAUDE.md manual edit table
