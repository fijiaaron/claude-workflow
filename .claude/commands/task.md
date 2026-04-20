---
description: Create a new discrete task
---

Input: $ARGUMENTS (`<role> <title>` — e.g. `developer add-slug-helper`)

1. Parse role and title. If either is missing/ambiguous, ask the user.
2. Next ID: scan `tasks/active/` and `tasks/done/` for the highest `TASK-NNN`, increment, zero-pad to 3 digits.
3. Copy `tasks/TASK-NNN.TEMPLATE.md` to `tasks/active/TASK-<N>-<slug>.md`.
4. Fill in frontmatter (`id`, `title`, `role`, `status: ready`, `created`, `updated`) and `# TASK-<N>: <title>`.
5. Report `TASK-<N>` and file path.

If the task looks like it won't fit one sitting, suggest splitting before creating the file.
