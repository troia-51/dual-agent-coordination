# Review: {Task Title} — {plan-review | code-review}

**Reviewer:** Claude Code
**Date:** {YYYY-MM-DD}
**Verdict:** approve | request-changes | needs-discussion

## Findings

### Critical (must fix before proceeding)
- [ ] **[C1]** Description — `file:line` — suggested fix

### Important (should fix)
- [ ] **[I1]** Description — `file:line` — suggested fix

### Nit (nice to have)
- [ ] **[N1]** Description — `file:line`

## Omissions
What the plan/code doesn't address but should.

## Questions for Codex
- Clarification needed on ...

## Verdict Rationale
Why this verdict. What would change it.

## Addressed (Codex fills in after fixing)

> After Codex fixes findings, change `[ ]` to `[x]` and add a brief note.
> Claude Code verifies on re-review: unchecked items = still outstanding.

| Finding | Addressed | Note |
|---------|-----------|------|
| C1 | [ ] | |
| I1 | [ ] | |
| N1 | [ ] | |

---

> **Usage:** Copy to `reviews/{task-slug}.md` (for plan review) or `reviews/{task-slug}-exec.md` (for code review).
> Update TASK.md status and Next Action after writing your review.
