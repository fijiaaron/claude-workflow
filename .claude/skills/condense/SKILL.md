---
name: condense
description: Condense a verbose typed artifact into a tighter version and archive the original. Use when a file has grown long or its Discussion section has many resolved threads.
---

# Condense

## Steps

1. **Read the source fully.** Don't skim — you need the full picture to avoid dropping signal.
2. **Preserve identity:** `id` and `created` stay. Refresh `updated`.
3. **Distill the top of the file:** make `## Summary`, `## Resolved`, `## Open Questions` (or the type's equivalents) reflect the current state cleanly.
4. **Compress `## Discussion`** (if the type has one):
   - Keep the last 2–3 comments verbatim.
   - Replace older comments with one entry:
     `### Comment by Claude:Condense YYYY-MM-DD HH:MM — summarized N earlier comments (full in .archive/<id>.YYYY-MM-DD.md)`
5. **Archive the original:** `cp <path> .archive/<id>.<YYYY-MM-DD>.md` (today's date) **before** overwriting the source.
6. **Overwrite the source** with the condensed content, following the type's template shape.
7. **Log:** append `- YYYY-MM-DD HH:MM — [<id>] condensed` to `.log/work.md`.

## Rules

- Condensed body should be **≤ 25%** of the original body length. If you can't compress that far without losing signal, stop and tell the user.
- **Never lose:** `id`, decisions, open questions, citations, external refs (`<<PROJECT:EXTID>>`), and entries in `## Related`.
- **OK to lose:** verbose dialogue, speculative branches that didn't pan out, redundant restatements.
- If a decision in the source feels under-justified, flag it to the user — may warrant a `DECISION-NNN`.
