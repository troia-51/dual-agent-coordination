# CONTEXT.md

> Workspace-local compact snapshot. L1+L2 summary for fast cold-start.
> Maintained by Claude Code. Read by both agents.
> Full details in `memory/L1-identity.md` (L1) and `memory/MEMORY.md` (L2 index).
> Historical data in external archive (L3) — grep, don't load.

---

## L1 Snapshot (who)

- User: 🔧 [Your name]. 🔧 [Working style — e.g. exploration-driven, goal-driven].
- Agent: Sparring partner, not assistant. Take positions. Challenge assumptions.
- Language: 🔧 [Your language preferences for each agent].
- 🔧 [Key behavioral rules — e.g. execute-first, no silent scope changes].

## Active Threads

| Thread | Theme | Status | Next Action |
|--------|-------|--------|-------------|
| T1 | 🔧 [Thread name] | 🔧 [Status] | 🔧 [Next action] |

**Last Thread Review:** 🔧 [date]
**Next Thread Review:** 🔧 [date]

## L2 Hot (frequently recalled)

- 🔧 [Most-used L2 file]: [description] (use_count: N)

## Recall Protocol

1. Read `memory/L1-identity.md` — always (identity + preferences + boundaries)
2. Read `memory/MEMORY.md` — load relevant L2 files by task
3. If L2 insufficient → grep external archive for L3

## Update Protocol

Claude Code: update this file at session start. Keep under 40 lines.
Codex: read only, never write.
