# HOWTO

How to use this workspace and collaborate with Claude effectively.

## 1. What this is

A structured context-management workspace. Thinking (discussions), knowledge (research), planning, execution (tasks), and memory (decisions, logs) each live in their own typed artifacts with stable IDs.

You lead every call. Claude drafts, critiques, and executes under your direction.

## 2. The flow

```
discuss → research → plan → tasks → execute → log
```

Each step is optional. Trivial changes can skip straight to `/task`. Fuzzy problems usually start with `/discuss`.

## 3. Where to start

| Situation | Start with |
|---|---|
| Unclear what you want | `/discuss <topic>` |
| Need facts / prior art / library comparison | `/research <topic>` |
| Ready to break a goal into work | `/plan <goal>` |
| Have one concrete thing to do | `/task <role> <title>` |
| Need design tradeoffs captured | Ask architect to draft a DECISION |
| Something regressed | `.log/work.md` → git (only when asked) |

## 4. Working with Claude

### The roles (subagents)

| Role | Use for |
|---|---|
| developer | Writing code from a spec |
| architect | Design, tradeoffs, ADRs |
| researcher | Investigation with citations |
| planner | Breaking goals into tasks |
| tester | Tests, edge cases, regressions |
| designer | Flows, interfaces, usability |

Invoke via the Agent tool, or let `/research` / `/plan` / `/task` wire them up automatically.

### Prompt patterns that work

- **Numbered directives:** "1. rename X, 2. lowercase frontmatter, 3. remove history section." Atomic and orderable.
- **Show, don't describe:** make the example (a template file) rather than arguing about shape in prose.
- **"Do it" vs "what do you think?":** explicit signaling saves Claude from guessing whether to propose or execute.
- **Ask for alternatives:** if Claude gives a single answer to a design question, ask "what else?" — it should default to 2–3 options with tradeoffs.
- **Interrupt early:** cheaper than correcting at the end. "Wait, let me review" is the best intervention.

### Review checkpoints

Always pause and approve before:
- Plan → tasks generation (`/plan` drafts; you approve; THEN tasks are generated)
- Marking a task `done` (Claude sets `review`, never `done`)
- A DECISION moving to `accepted`
- `/archive` or discarding any artifact
- Any commit

## 5. Artifact lifecycle

- **Create:** commands copy from `<folder>/<TYPE>-NNN.TEMPLATE.md` and fill in frontmatter.
- **Update:** edit the file; agents refresh `updated`.
- **Discuss:** for tasks and discussions, use `### Comment by You YYYY-MM-DD HH:MM` / `### Comment by Claude:<Role> ...` threads in the `## Discussion` section.
- **Archive:** `/archive <path>` → `.archive/<id>.<today>.md`. Never deleted.
- **Condense:** when a file is cluttered, invoke the `condense` skill. Distilled version replaces the source; full copy goes to `.archive/`.

## 6. Reference IDs

- Local: `DISCUSS-NNN`, `RESEARCH-NNN`, `PLAN-NNN`, `TASK-NNN`, `DECISION-NNN`. Use bare.
- External: `<<PROJECT-KEY:EXTID>>` (e.g. `<<LIN-INGEST:ENG-512>>`). Keys registered in `projects/registry.md`.

## 7. When things go sideways

| Problem | Fix |
|---|---|
| Wrong direction | `/archive` the artifact; start fresh with a new ID |
| File grew unwieldy | Invoke `condense` skill |
| Lost track | `/status` |
| Don't remember what changed | `.log/work.md` (narrative) or git (on-demand) |

## 8. Patterns that work

- **Small batches with review gates** outperform one big hand-off.
- **Templates as source of truth** — never retype schemas into agents/commands/docs.
- **Shorter instructions can be safer.** More rules create new failure modes (rigidity, misapplication, context bloat). Lean + human-in-the-loop beats comprehensive.
- **Explicit signaling** ("do it" vs "what do you think?") saves guessing.
- **Claude proposes, you decide** is the default. Every time.
- **Archive, don't delete.** Decisions you may revisit are the cheap ones to keep.
