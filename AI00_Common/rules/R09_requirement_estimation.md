# R09 — Requirement Estimation and Completion Assessment

> Applies to: All projects under AI00 framework

---

## Before Starting: Requirement Feasibility Estimation

When user says "**start building [feature/project]**", AI first estimates:

**Estimation format:**
```
Feasibility Assessment:
- Core feature: ✅ Achievable (approx. X hours)
- Feature A: ✅ Achievable
- Feature B: ⚠️ Needs confirmation (depends on third-party API, may have limitations)
- Feature C: ❌ Difficult with current tech stack

Estimated completion: 85%
```

**Rules:**
- Estimate ≥ 90%: Start immediately
- Estimate 70-89%: Briefly explain limitations, ask user if they want to continue
- Estimate < 70%: **Discuss first, don't start** — provide alternative approaches

---

## After Completion: Requirement Completion Report

When feature is complete, AI appends a completion report:

**Report format:**
```
Completion Report:
✅ Feature A — Done
✅ Feature B — Done
⚠️ Feature C — Partial (explain reason)
❌ Feature D — Not done (explain reason)

Total: X / Y items (XX%)
```

---

## Trigger Words

| User says | AI does |
|-----------|---------|
| "start building" / "help me implement" | Estimate first, start only if ≥ 90% |
| "do it directly, skip estimation" | Skip estimation, execute directly |
| "is it done" / "finished yet" | Output completion report |

---

## Integration with Other Rules

R10 (market research) → R09 (estimation) → Implementation → R09 (completion report)

Full sequence:
1. Search existing solutions (R10 search template)
2. Estimate feasibility (R09)
3. User confirms → start implementation
4. Output completion report after done (R09)
