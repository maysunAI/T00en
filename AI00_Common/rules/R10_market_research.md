# R10 — Pre-Project Market Research Rules

> Applies to: All new AI00 projects at inception
> Trigger: Auto-execute when user says "new project" / "start PJxx" (required for large projects, optional for small)

---

## Trigger Conditions

| Project size | Criteria | Research required |
|-------------|----------|------------------|
| Large (estimated 2+ hours) | New feature/domain | ✅ Required |
| Medium (1-2 hours) | Has competitor risk | ⚠️ Recommended |
| Small / minor change | Clearly no competitors | ❌ Can skip |

User says "skip research, do it directly" → skip.

---

## Research Template (Fixed)

### 1. Competitor Survey (at least 10)

| # | Product | Platform | Stars/Downloads | Tech Stack | Key Features |
|---|---------|----------|----------------|------------|-------------|
| 1 | ... | ... | ... | ... | ... |

Search keyword templates:
```
[project type] app github 2025 2026
awesome [keyword] list
[feature description] open source
[project type] site:producthunt.com
[feature description] github claude code 2026
```

### 2. Competitive Analysis

- **Our differentiation**: What do we do that competitors don't?
- **Our weaknesses**: Where can't we match established products?

### 3. Failure Analysis (failed competitors)

- Why did they fail? (product / market timing / technology / operations)
- How do we avoid the same mistakes?

### 4. Pain Point Analysis

- What problem does this solve?
- How painful is it? (users face this daily? occasionally?)
- How bad are existing solutions?

### 5. Success Analysis (successful competitors)

- What are the key success factors?
- Which success factors can we replicate?

### 6. Moat Analysis

- What keeps users from leaving? (data accumulation / network effects / high switching cost / unique technology)
- What is our moat?

### 7. Mapping Analysis (Now → Future → Recommendation)

| Dimension | Content |
|-----------|---------|
| **Now** (current market) | Competitor landscape, our gaps and advantages |
| **Future** (1-3 year outlook) | Market trends, AI impact on this domain |
| **Recommendation** (action direction) | Recommended entry point, differentiation strategy, MVP scope |

### 8. AI Supplemental Analysis

- Any risks I haven't thought of?
- Any better entry angles?
- Market size estimate (users × paid rate × price per user)
- Recommended MVP feature set (minimum viable product)

### AI Summary Recommendation

```
Recommend / Proceed with caution / Not recommended
Reason: [1-3 points]
Suggested entry point: [specific direction]
Estimated completion: XX% (ref R09)
```

---

## Output Format

Research results go in the project CLAUDE.md `## Market Research` section, or create a separate `MARKET_RESEARCH.md`.

---

## Integration with Other Rules

**R10 (market research)** → R09 (estimation) → Implementation → R09 (completion report)

> Note: R08 has been merged into R10 and no longer exists independently.
