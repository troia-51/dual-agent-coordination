# Memory Index (L2)

> Procedural memory index. Agents read this first, then load specific files as needed.
> Updated when L2 files are added, removed, or change status.

## Active

| File | Description | preload | importance | last_used | use_count |
|------|-------------|---------|------------|-----------|-----------|

## Dormant (not preloaded; searchable via grep)

| File | Description | preload | importance | last_used | use_count |
|------|-------------|---------|------------|-----------|-----------|

## Lifecycle Rules

- `last_used` > 30 days ago AND `use_count` < 3 → mark `dormant`
- Dormant file recalled → set `status: active`, bump `use_count`
- `importance: high` files never auto-decay regardless of inactivity

## Recall Protocol

1. Agent receives task
2. Read L1 (`memory/L1-identity.md`) — always
3. Read this index — identify relevant L2 files
4. Load relevant L2 files (skip dormant unless task-specific match)
5. If L2 insufficient → grep external archive for L3
