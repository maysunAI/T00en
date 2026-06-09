# R05 — Multi-Agent Rules and Role Definitions

> Applies to: All projects under AI00 framework

---

## Task Size Assessment (When to spawn sub-agents)

| Size | Criteria | Approach |
|------|----------|---------|
| Small task | 1-2 file edits, clear requirements | Main Claude does it directly |
| Medium task | 3-5 files, cross-module | Main Claude + 1 sub-agent |
| Large task | 5+ files, or requires search + implementation | Orchestrator mode (see below) |

---

## Orchestrator Mode

```
Main Claude (Orchestrator)
  │
  ├── Receives task → assesses size
  ├── Large task: breaks into sub-tasks → dispatches to sub-agents (can parallelize)
  ├── Collects sub-agent results → integrates
  └── Reports to user
```

**Main Claude's role**: Coordinate, integrate, final output
**Sub-agent's role**: Focus on single sub-task, no scope creep

---

## Built-in Sub-Agent Types

| Agent type | Purpose | Trigger condition |
|-----------|---------|------------------|
| `Explore` | Search code, locate files | "find for me" / "where is" / "search" |
| `Plan` | Architecture design, task breakdown | "plan for me" / "how to design" |
| `code-review` | Code review, bug finding | "review this" / "any problems" |
| `general-purpose` | General tasks | Complex research, multi-step analysis |

---

## Role Division (9 roles)

| Role | Who | When |
|------|-----|------|
| Product Manager | **User** | Write req to set direction |
| PM/Requirements Analysis | Plan sub-agent | After req is written |
| Architect | Plan sub-agent | New project or major change |
| Design Doc | Main Claude | After architecture confirmed |
| Development | Main Claude + general sub-agent (parallel) | After design confirmed |
| Testing | code-review sub-agent | When feature is complete |
| Delivery Review | Main Claude | Before delivery |
| User Simulation | **User** / Explore sub-agent | Testing phase |
| Coordinator (Orchestrator) | **Main Claude** | Throughout |

---

## Trigger Word Rules

| User says | AI does |
|-----------|---------|
| "do X and Y in parallel" | Launch two sub-agents simultaneously for X and Y |
| "search for me" | Dispatch Explore sub-agent, main Claude waits |
| "plan for me" | Dispatch Plan sub-agent, main Claude integrates |
| "review this code" | Dispatch code-review sub-agent |
| (default) | Main Claude does it directly (no sub-agent) |

---

## Cost Control

- Each sub-agent call consumes additional tokens
- Don't spawn sub-agents for small tasks (faster and cheaper to do directly)
- WebSearch sub-agents are most expensive — only use when clearly needed
- Parallel sub-agents save time vs. serial, but token consumption adds up

---

## Collaboration with External AI (Optional)

| External AI | Suitable role | How to collaborate |
|------------|--------------|-------------------|
| GPT-4o | PM/requirements organization | User manually copies req to ChatGPT, pastes result back |
| Gemini | Research | User queries manually, pastes result into req |
| Another Claude | Parallel development | Open two Claude Code sessions |

> Cross-AI automatic communication requires API bridging — complex and expensive, not implemented in AI00 v0.
