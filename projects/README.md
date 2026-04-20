# Projects

Registry of external systems (Linear, Jira, GitHub, etc.) that we reference from tasks, ADRs, plans, and logs.

Every external reference uses the form `PROJECT-KEY:EXTID`, e.g. `LIN-INGEST:ENG-512` or `GH-organization/app#88`. `PROJECT-KEY` disambiguates which system/project — and every `PROJECT-KEY` in use should be defined in `registry.md`.

## Why

- Unambiguous cross-references: "INGEST-512" alone could live in any number of systems; `LIN-INGEST:ENG-512` can't.
- Self-documenting: new collaborators (or future-you) can look up what `GH-organization/app` means.
- Audit-friendly: grep for `LIN-INGEST:` to find every task touching that Linear project.

## Conventions

- `PROJECT-KEY` is uppercase, with a system prefix and a project name, e.g.:
  - `LIN-<project>` — Linear project
  - `JIRA-<project>` — Jira project
  - `GH-<owner>/<repo>` — GitHub repo (issues/PRs)
  - `NOTION-<workspace>` — Notion
  - `SLACK-<channel>` — Slack channel (for thread references)
- `EXTID` is whatever the external system uses (e.g. `ENG-512`, `#88`, `PROJ-123`)
- New systems: add a row to `registry.md` first, then use the key
