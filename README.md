# Dual-Agent Coordination System

> A filesystem-based coordination protocol for **Codex** (planner/executor) and **Claude Code** (reviewer/critic).
> No APIs, no external services — just markdown files and conventions.

---

## What Is This?

A lightweight workflow system that lets two AI agents collaborate on code through a shared filesystem. One plans and implements, the other reviews and critiques. The task lifecycle is tracked in plain markdown.

```
┌──────────┐     plans/*.md     ┌──────────────┐
│          │ ──────────────────▶ │              │
│  Codex   │                    │  Claude Code │
│ (execute)│ ◀────────────────── │  (review)    │
└──────────┘    reviews/*.md    └──────────────┘
      │                                │
      └──────── TASK.md ───────────────┘
              (handshake)
```

## Quick Start

```bash
# 1. Use this template (click "Use this template" on GitHub)
#    or clone directly:
git clone https://github.com/YOUR_USERNAME/dual-agent-coordination.git my-project
cd my-project

# 2. Remove git history (start fresh)
rm -rf .git && git init

# 3. Customize the 🔧 marked sections:
#    - memory/L1-identity.md  (who you are, agent preferences)
#    - CONTEXT.md             (active threads, project context)
#    - AGENTS.md              (Obsidian vault path, if applicable)
#    - COORDINATION.md        (Obsidian vault path, if applicable)

# 4. Start working
cat TASK.md   # Should show "idle" — ready for first task
```

## File Structure

```
.
├── AGENTS.md                  # Codex behavior instructions
├── CLAUDE.md                  # Claude Code behavior instructions
├── COORDINATION.md            # Shared workflow protocol (lifecycle, conventions)
├── TASK.md                    # Current task state (the handshake)
├── CONTEXT.md                 # Compact L1+L2 snapshot
├── memory/
│   ├── L1-identity.md         # Identity, preferences, boundaries
│   ├── MEMORY.md              # L2 procedural memory index
│   ├── l2/                    # Procedural knowledge files
│   └── l3/                    # Staging area for external archive
├── plans/
│   ├── PLAN-TEMPLATE.md       # Plan scaffold
│   └── archive/               # Completed plans
└── reviews/
    └── REVIEW-TEMPLATE.md     # Review scaffold
```

## How It Works

### Lifecycle

| Phase | Who | What |
|-------|-----|------|
| **Planning** | Codex → Claude Code → Codex | Write plan → Review → Revise → Confirm |
| **Execution** | Codex | Implement per confirmed plan |
| **Code Review** | Claude Code → Codex | Review diffs → Fix issues → Re-review |
| **Verification** | Human | Manual testing → Accept or rework |

### Status Flow

```
drafting → plan-review → plan-revision → confirmed
    → executing → code-review → code-revision → review-passed
    → verifying → accepted / rework
```

### The Handshake (TASK.md)

Both agents read and write `TASK.md`. It's the single source of truth:
- **Status** tells each agent whose turn it is
- **Next Action** tells the receiving agent exactly what to do
- **Phase History** provides an audit trail

## Customization

Every `🔧` marker in the template files indicates a place to customize for your project:

| File | What to change |
|------|----------------|
| `memory/L1-identity.md` | Your name, working style, agent role, language preferences |
| `CONTEXT.md` | Active project threads, L2 hot files |
| `AGENTS.md` | Obsidian vault grep path (optional) |
| `COORDINATION.md` | Obsidian vault grep path (optional) |

## Memory Architecture

| Layer | Location | Purpose |
|-------|----------|---------|
| **L1** | `memory/L1-identity.md` | Identity, preferences (always loaded) |
| **L2** | `memory/l2/*.md` | Procedural knowledge (loaded on demand) |
| **L3** | External archive | Historical data (grep only, never loaded) |

L2 files have metadata (`last_used`, `use_count`) that powers an automatic decay system — unused files go dormant after 30 days.

## Who Is This For?

- Developers using **both Codex and Claude Code** on the same project
- Teams wanting a **lightweight, file-based** agent coordination protocol
- Anyone who prefers **markdown over Jira** for agent task tracking

## Philosophy

- **Filesystem as communication** — no APIs, no databases, no external dependencies
- **One active task at a time** — focus over parallelism
- **Status is the handshake** — no polling, no webhooks, no waiting
- **Plans are self-contained** — implementable without asking questions
- **Reviews are actionable** — every finding has a file:line and suggested fix

## License

MIT
