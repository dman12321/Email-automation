# Setup status

## Current status: live

Gmail was reauthorized and setup is complete as of 2026-07-03. All 11
taxonomy labels exist in the account and both scheduled triggers are
enabled.

Labels created: `Category/Sales`, `Category/Support`, `Category/Spam`,
`Category/Personal`, `Category/Finances`, `Priority/Urgent`,
`Priority/High`, `Priority/Medium`, `Priority/Low`,
`Automation/Processed`, `Automation/Escalated`.

Triggers created (Claude Code Remote, `create_new_session_on_fire: true`):
- `Gmail Hourly Triage` (`trig_014FvspfQ8EDAgQhyzW5iXFf`) — cron
  `0 * * * *` — runs the "Hourly triage run" procedure in `CLAUDE.md`.
- `Gmail Daily Cleanup` (`trig_0143oCzRNFJ8EPEmdF86SHHa`) — cron
  `0 3 * * *` — runs the "Daily cleanup run" procedure in `CLAUDE.md`.
  Its first firing also sweeps any pre-existing backlog older than 6
  months (query isn't scoped to "new mail"), so no separate backfill step
  is needed.

## Remaining verification

- After the first hourly run fires, spot-check a few triaged threads in
  Gmail for correct labels and draft quality.
- After the first daily run fires, confirm the trash count in the run
  summary looks sane before trusting it unattended.

## Design decisions (for reference)

- Escalation = star the thread (`STARRED` + `Automation/Escalated`). No
  notification email is drafted or sent — starring is intentionally the
  entire mechanism.
- Cleanup only ever moves mail to Trash, never permanently deletes — the
  Gmail connector doesn't expose a permanent-delete tool, and Trash is the
  safer default regardless.
- `Category/Finances` and `Category/Personal` are permanently exempt from
  auto-cleanup, at any age.
- Triage only touches new/unprocessed inbox mail (`-label:Automation/Processed`)
  so hourly runs don't reprocess or re-draft the same thread.
