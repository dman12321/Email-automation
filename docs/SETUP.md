# Setup status

## Current status: blocked on Gmail re-authorization

The Gmail MCP connector's token expired mid-setup (`requires re-authorization
(token expired)` / `403` on every Gmail call). Nothing has been created in
the live Gmail account yet — no labels, no triggers.

**Action needed from the account owner:** reconnect the Gmail connector at
claude.ai → Settings → Connectors → Gmail → reconnect. A fresh Claude session
picks up the refreshed token automatically; an already-open session cannot
self-refresh it.

## Steps to activate, once Gmail is reauthorized

1. **Create labels** — one `create_label` call per label in the taxonomy
   defined in `CLAUDE.md` (5 category labels, 4 priority labels, 2 automation
   bookkeeping labels: `Automation/Processed`, `Automation/Escalated`). Nested
   labels (`Category/Sales`, etc.) auto-create their parent.

2. **Create the two scheduled triggers** (Claude Code Remote `create_trigger`,
   `create_new_session_on_fire: true` so each run starts clean):
   - `Gmail Hourly Triage` — cron `0 * * * *` — prompt: run the "Hourly
     triage run" procedure in `CLAUDE.md`.
   - `Gmail Daily Cleanup` — cron `0 3 * * *` — prompt: run the "Daily
     cleanup run" procedure in `CLAUDE.md`. This run's first firing also
     sweeps the existing backlog (query is `older_than:6m`, not scoped to
     "new mail"), so no separate backfill step is needed.

3. **Verify** — after the first hourly run fires, spot-check a few triaged
   threads in Gmail for correct labels; after the first daily run fires,
   confirm the trash count in the run summary looks sane before trusting it
   unattended.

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
