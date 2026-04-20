# Claude Workspace

Human-in-the-loop context management. You lead, Claude agents assist.

## Flow

```
discuss → research → plan → tasks → execute → log
```

Each step produces a durable, typed artifact. Small, discrete, reversible.

## Folders

| Folder | Purpose |
|---|---|
| `discussions/` | Open exploration (`DISCUSS-NNN`) |
| `research/` | Cited findings (`RESEARCH-NNN`) |
| `plans/` | Synthesized plans (`PLAN-NNN`) |
| `tasks/active/`, `tasks/done/` | One task per file (`TASK-NNN`) |
| `decisions/` | ADRs (`DECISION-NNN`) |
| `projects/` | Registry of external project keys |
| `.archive/` | Superseded material (ignored unless explicitly told) |
| `.log/` | Work log (ignored unless explicitly told) |

## Agents, commands, skills

- **Agents** (`.claude/agents/`): developer, architect, researcher, planner, tester, designer
- **Commands** (`.claude/commands/`): `/discuss`, `/research`, `/plan`, `/task`, `/archive`, `/log`, `/status`, `/tidy`
- **Skills** (`.claude/skills/`): condense

## Reference IDs

- Local: bare — `TASK-042`, `PLAN-007`, `DECISION-003`
- External: `<<PROJECT-KEY:EXTID>>` — e.g. `<<LIN-INGEST:ENG-512>>`, `<<GH-organization/app#88>>`. Keys registered in `projects/registry.md`.

## Setup: add this alongside your projects

Clone as a sibling to your project repos:

```
~/code/
├── claude-workflow/    # this repo
├── project-a/
└── project-b/
```

Use `claude-workflow/` as the context layer for work across your projects — planning, research, decisions, and task tracking live here; code edits happen in the project repos. Reference external project files with `<<GH-organization/repo#123>>` markers (see `projects/registry.md`).

## Docs

- **CLAUDE.md** — workspace instructions loaded on every Claude turn
- **HOWTO.md** — how to use this workspace and collaborate with Claude
- **README.md** — this file (the orientation)

Each folder has its own short README pointing to its template.
