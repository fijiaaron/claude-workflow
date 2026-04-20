---
description: Launch researcher on a topic
---

Topic: $ARGUMENTS

Invoke the `researcher` subagent via the Agent tool. Instruct it to:
- Next ID: scan `research/` for the highest `RESEARCH-NNN`
- Output: `research/RESEARCH-<N>-<slug>.md` following `research/RESEARCH-NNN.TEMPLATE.md`

Report back with the `RESEARCH-<N>` ID, file path, and a 3–5 line summary. Do not synthesize recommendations — that's for architect or planner.
