---
description: Append to the work log
---

Message: $ARGUMENTS

Append to `.log/work.md` (create the file and `.log/` dir if missing):

`- YYYY-MM-DD HH:MM — [ID] <message>`

`[ID]` is a workspace ID (`TASK-NNN`, `DECISION-NNN`, `DISCUSS-NNN`, etc.) or an external ref. Omit the brackets if the entry isn't artifact-scoped. Local time, one line; link to a file if more detail is needed.
