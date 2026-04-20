---
description: Start a new discussion
---

Topic: $ARGUMENTS

1. Slugify topic (kebab-case, ≤40 chars).
2. Next ID: scan `discussions/` for the highest `DISCUSS-NNN`, increment, zero-pad to 3 digits.
3. Copy `discussions/DISCUSS-NNN.TEMPLATE.md` to `discussions/DISCUSS-<N>-<slug>.md`.
4. Fill in frontmatter (`id`, `title`, `created`, `updated`) and `# DISCUSS-<N>: <title>`.
5. Open dialogue with the user in `## Discussion`. Explore, don't solve.

As points resolve, update `## Resolved` / `## Open Questions` and refresh `updated`.
