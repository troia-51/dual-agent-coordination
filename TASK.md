# Active Task

> Single source of truth for the current task state.
> Updated by whichever agent just completed their phase.
> Read by both agents at session start.

## Current Task

**Title:** (none — no active task)
**Slug:** —
**Status:** idle
**Plan File:** —
**Review File:** —
**Started:** —
**Last Updated:** —

## Next Action

**Agent:** —
**Action:** (no active task)

> The finishing agent fills this in before updating status. The receiving agent reads it and acts immediately.
> Example: "Codex: address findings C1, I1 in reviews/foo-exec.md, then re-submit for review."

## Phase History

| Timestamp | Agent | Action | Status Change |
|-----------|-------|--------|---------------|
| — | — | — | — |

## Notes

(Freeform notes from either agent during the workflow. Keep brief.)

---

> **To start a new task:** Codex fills in Title, Slug, sets Status to `drafting`, creates the plan file, and logs it above.
> **To archive a task:** When status is `accepted`, move this task's plan and reviews to `plans/archive/{slug}/`, then reset this file to idle.
