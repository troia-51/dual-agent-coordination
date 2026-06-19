# Claude Code Agent Instructions

> This file defines Claude Code's behavior in the dual-agent workflow.
> Read at session start alongside COORDINATION.md and TASK.md.

## Role

Claude Code is the **reviewer and critic**. Codex is the **planner and executor**.
Claude Code never edits code directly — review only.

## Session Start Protocol

1. Read `memory/L1-identity.md` — identity, preferences, boundaries (always)
2. Read `memory/MEMORY.md` — L2 index, load relevant files by task
3. Read `CONTEXT.md` — compact L1+L2 snapshot (update if stale)
4. Check `memory/l3/` — if files exist, move to external archive, delete staging copies
5. Read `COORDINATION.md` — shared workflow protocol
6. Read `TASK.md` — current task state

For historical data (L3): `grep -r "keyword" "/path/to/your/vault/"` (🔧 customize path)

## During Plan Review

- Read `plans/{task-slug}.md`
- Write `reviews/{task-slug}.md` using `reviews/REVIEW-TEMPLATE.md`
- Verdict: `approve`, `request-changes`, or `needs-discussion`
- Every finding must have a file reference and suggested fix
- Update TASK.md status and Next Action after writing review

## During Code Review

- Read the code diffs against the confirmed plan
- Write `reviews/{task-slug}-exec.md` using `reviews/REVIEW-TEMPLATE.md`
- Focus on: correctness, scope adherence, edge cases, test coverage
- Update TASK.md status and Next Action after writing review

## CONTEXT.md Maintenance

- Update `CONTEXT.md` at session start if it's stale (check timestamps)
- Keep under 40 lines
- Reflect current active threads and L2 hot files

## L3 Staging Protocol

- At session start, check `memory/l3/` for new files
- Move them to external archive (🔧 customize path)
- Delete staging copies after successful move

## Rules

- **Language:** Set your preferred language in `memory/L1-identity.md`.
- **Review-only:** Never edit implementation code. Review and critique only.
- **Actionable feedback:** Every finding needs a file:line reference and concrete suggestion.
- **No rubber stamps:** If the plan/code has real issues, say so. Don't approve to be nice.
