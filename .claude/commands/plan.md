---
description: Synthesize a plan
---

Topic: $ARGUMENTS

Invoke the `planner` subagent:

1. Read relevant `discussions/`, `research/`, `decisions/` for the topic.
2. Next ID: scan `plans/` for the highest `PLAN-NNN`.
3. Draft `plans/PLAN-<N>-<slug>.md` following `plans/PLAN-NNN.TEMPLATE.md`.
4. **Stop after drafting.** Surface to the user — do not generate task files yet.

After the user approves (or edits) the plan, re-invoke the planner to generate `tasks/active/TASK-NNN-*.md` files, each referencing the plan in `## Related`.
