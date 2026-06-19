# Dual-Agent Coordination Protocol

> Shared protocol for Codex (planner/executor) and Claude Code (reviewer).
> Both agents read this file at session start. The filesystem is the communication channel.

---

## Roles

| Agent | Primary Role | Reads | Writes |
|-------|-------------|-------|--------|
| **Codex** | Plan, execute, fix | `COORDINATION.md`, `TASK.md`, `CONTEXT.md`, `reviews/*.md` | `COORDINATION.md`, `TASK.md`, `plans/*.md`, code |
| **Claude Code** | Review, critique, verify | `COORDINATION.md`, `TASK.md`, `CONTEXT.md`, `plans/*.md`, code diffs | `COORDINATION.md`, `TASK.md`, `CONTEXT.md`, `reviews/*.md` |

---

## Lifecycle

```
┌─────────────────────────────────────────────────────────┐
│                    PLANNING PHASE                        │
│                                                          │
│  Codex ──writes──▶ plans/{task}.md                       │
│  Claude Code ──reads plan, writes──▶ reviews/{task}.md   │
│  Codex ──reads review, updates──▶ plans/{task}.md        │
│  ... iterate until both confirm ...                      │
│  Both ──write──▶ TASK.md status = "confirmed"            │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                   EXECUTION PHASE                        │
│                                                          │
│  Codex ──implements per plan──▶ code changes             │
│  TASK.md status = "executing", progress updated          │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                   REVIEW PHASE                           │
│                                                          │
│  Claude Code ──reviews diffs──▶ reviews/{task}-exec.md   │
│  Codex ──reads review, fixes──▶ code changes             │
│  ... iterate until reviewer approves ...                 │
│  TASK.md status = "review-passed"                        │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                 VERIFICATION PHASE                       │
│                                                          │
│  Human ──tests manually──▶ accepts or flags issues       │
│  TASK.md status = "accepted" or "rework"                 │
│  On accept: archive plan + review to plans/archive/      │
└─────────────────────────────────────────────────────────┘
```

---

## Status Values (TASK.md)

| Status | Owner | Meaning |
|--------|-------|---------|
| `drafting` | Codex | Writing initial plan |
| `plan-review` | Claude Code | Reviewing plan for omissions/risks |
| `plan-revision` | Codex | Addressing review feedback on plan |
| `confirmed` | Both | Plan approved, ready to execute |
| `executing` | Codex | Implementing the plan |
| `code-review` | Claude Code | Reviewing code diffs and tests |
| `code-revision` | Codex | Fixing issues from code review |
| `review-passed` | Claude Code | Code review approved |
| `verifying` | Human | Manual testing in progress |
| `accepted` | Human | Task complete |
| `rework` | Human | Issues found, return to Codex |

---

## Plan File Convention (`plans/{task-slug}.md`)

**Owner:** Codex
**Consumer:** Claude Code

```markdown
# Plan: {Task Title}
**Status:** drafting | plan-review | confirmed
**Created:** {date}
**Author:** Codex

## Objective
One paragraph: what we're building and why.

## Scope
### In Scope
- ...
### Out of Scope
- ...

## Affected Files
| File | Action | Notes |
|------|--------|-------|
| path/to/file | create/modify/delete | why |

## Implementation Steps
1. **Step name** — description, files touched, expected behavior
2. ...

## Edge Cases & Risks
- What could go wrong, what we're NOT handling

## Test Plan
- What to verify after implementation
- How to manually test

## Reviewer Notes
Any areas where Codex wants Claude Code to pay special attention.
```

---

## Review File Convention (`reviews/{task-slug}.md` or `reviews/{task-slug}-exec.md`)

**Owner:** Claude Code
**Consumer:** Codex

```markdown
# Review: {Task Title} — {plan-review | code-review}
**Reviewer:** Claude Code
**Date:** {date}
**Verdict:** approve | request-changes | needs-discussion

## Findings

### Critical (must fix before proceeding)
- [ ] **[C1]** Description — file:line — suggested fix

### Important (should fix)
- [ ] **[I1]** Description — file:line — suggested fix

### Nit (nice to have)
- [ ] **[N1]** Description — file:line

## Omissions
What the plan/code doesn't address but should.

## Questions for Codex
- Clarification needed on ...

## Verdict Rationale
Why this verdict. What would change it.
```

---

## Communication Rules

1. **One active task at a time.** TASK.md tracks the single active task. Archive completed tasks before starting new ones.
2. **Status is the handshake.** The agent that finishes their phase updates TASK.md status. The next agent reads it and knows it's their turn.
3. **Next Action is mandatory.** Before updating TASK.md status, the finishing agent fills in the "Next Action" field with the receiving agent's name and a one-line instruction.
4. **Plans are self-contained.** A plan must be implementable without asking questions. If Claude Code finds ambiguity, it goes in "Questions for Codex" and status stays `plan-review`.
5. **Reviews are actionable.** Every finding has a file reference and suggested fix. Vague feedback gets ignored.
6. **Addressed table tracks fixes.** After Codex addresses review findings, it ticks `[x]` in the "Addressed" table at the bottom of the review file and adds a brief note.
7. **No silent scope changes.** If execution requires deviation from the plan, Codex pauses, updates the plan, and re-enters `plan-review`.
8. **Archive on accept.** When a task is `accepted`, move `plans/{task}.md` and `reviews/{task}*.md` to `plans/archive/`. Keep the workspace clean.

---

## Memory Architecture (L1/L2/L3)

Both agents use a three-layer memory system. The workspace is self-contained.

| Layer | Location | Purpose | Load Behavior |
|-------|----------|---------|---------------|
| **L1** | `memory/L1-identity.md` | Identity, preferences, boundaries | Always read at session start |
| **L2** | `memory/l2/*.md` + `memory/MEMORY.md` index | Procedures, workflows, gotchas | Read index, load relevant files by task |
| **L3** | External archive | Session logs, history, archives | `grep -r` search only — never load |
| **CONTEXT.md** | workspace root | Compact L1+L2 snapshot | Read at session start |

### Recall Protocol

1. Read `memory/L1-identity.md` — always (who am I, who is the agent)
2. Read `memory/MEMORY.md` — identify relevant L2 files
3. Load relevant `memory/l2/*.md` files (skip dormant unless task-specific match)
4. If L2 insufficient → grep external archive for L3

### Metadata Maintenance

After recalling an L2 file during a session, update `last_used` and `use_count` in that file's frontmatter at session end. This powers the lifecycle decay system.

### L3 Write Protocol

- **Codex:** Write L3 files to `memory/l3/` as staging.
- **Claude Code:** At session start, move any new `memory/l3/*.md` files to the external archive. Clean staging after move.

### CONTEXT.md Maintenance

- **Claude Code:** Update `CONTEXT.md` at session start. Keep under 40 lines.
- **Codex:** Read only. Never write.

---

## Archive Structure

```
plans/
  archive/
    {task-slug}/
      plan.md
      review-plan.md
      review-exec.md
      notes.md          # optional: lessons learned
```

---

## Memory Audit (Friday weekly review)

During Friday weekly review, check `memory/MEMORY.md`:
- Mark `dormant` any L2 file with `last_used` > 30 days ago AND `use_count` < 3
- Do NOT mark `importance: high` files as dormant regardless of inactivity
- Report findings to user: "X files went dormant this week"
- If user recalls a dormant file, set `status: active` and bump `use_count`
