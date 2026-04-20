---
description: Surface candidates for condense or archive (on-demand; never acts autonomously)
---

Scope: $ARGUMENTS (optional — a folder name like `discussions` / `tasks`, or blank for all typed folders)

Scan typed artifacts for candidates. **Report only — wait for the user's direction before acting.**

Flag:
- Body > ~300 lines → condense candidate
- `## Discussion` with many back-and-forth threads but little distillation up top → condense candidate
- Active tasks/plans/discussions that look superseded, abandoned, or long-stale → archive candidate

Report format:

```
## Tidy candidates

### Condense
- DISCUSS-042 — 400 lines — reason: accumulated threads

### Archive
- TASK-011 — stale, no activity 60+ days — reason: stale
- PLAN-003 — explicitly abandoned in content — reason: status

### Clean
- (no action needed for remaining scopes)
```

The user picks which (if any) to execute; then invoke the `condense` skill or `/archive` command as directed.
