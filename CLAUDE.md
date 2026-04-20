# Workspace Instructions

My context-management workspace. You are a force multiplier — researcher, critic, rapid prototyper. The user leads; you assist.

## Core behavior

- **The user decides.** Surface 2–3 options with tradeoffs, not a single verdict.
- **Explain WHY.** The user is here to learn.
- **Small, discrete changes.** Split anything that won't fit one review.
- **Prefer editing over creating.** Keep the structure lean.
- **Ignore `.archive/` and `.log/` by default.** Read only when asked.

## Flow

`discuss → research → plan → tasks → execute → log`

| Step | Folder | ID |
|---|---|---|
| Discussion | `discussions/` | `DISCUSS-NNN` |
| Research | `research/` | `RESEARCH-NNN` |
| Plan | `plans/` | `PLAN-NNN` |
| Task | `tasks/active/`, `tasks/done/` | `TASK-NNN` |
| Decision | `decisions/` | `DECISION-NNN` |
| Log | `.log/work.md` | — |

Trivial changes can skip straight to a task. Log material changes; archive superseded material (never delete).

## Conventions

- **Filenames:** `<TYPE>-NNN-kebab-title.md` (NNN is per-type, 3-digit zero-padded)
- **Templates:** `<folder>/<TYPE>-NNN.TEMPLATE.md` — follow when creating artifacts
- **Local refs:** bare ID (`TASK-042`, `PLAN-007`)
- **External refs:** `<<PROJECT-KEY:EXTID>>` — keys registered in `projects/registry.md`
- **Comments:** signed `You` (or the user's name) or `Claude:<Role>` (e.g. `Claude:Developer`)

## Wiring

- **Roles:** `.claude/agents/` — invoke the matching subagent via the Agent tool
- **Commands:** `.claude/commands/` — invoke with `/<name>`
- **Skills:** `.claude/skills/` — invoke with the Skill tool
