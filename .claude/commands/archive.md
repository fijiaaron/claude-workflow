---
description: Archive a typed artifact
---

Path: $ARGUMENTS

1. Read the file. Extract `id:` from frontmatter.
2. Move to `.archive/<id>.<YYYY-MM-DD>.md` (today's date).
3. Append to `.log/work.md`: `- YYYY-MM-DD HH:MM — [<id>] archived`.
4. Report the new location.

For non-typed files (no `id:`), preserve their relative path under `.archive/` instead.

Never delete.
