# Email Automation

Automated Gmail triage for daraghjmcguinness@gmail.com:

- Reads incoming mail and categorizes it: **Sales, Support, Spam, Personal,
  Finances**.
- Assigns a priority: **Urgent, High, Medium, Low**.
- Applies labels for both.
- Drafts replies to emails that need one (drafts only — nothing is ever sent
  automatically).
- Escalates urgent mail by starring it (no notification email is sent).
- Cleans up old mail: `Sales` / `Support` / `Spam` threads older than 6
  months are moved to Trash. `Finances` and `Personal` mail is never
  auto-deleted.

There's no separate server or deployment for this — it runs as two scheduled
Claude Code sessions (a Routine/trigger) that call Gmail directly through the
Gmail MCP connector:

| Run | Frequency | What it does |
|---|---|---|
| Hourly triage | every hour | categorize, prioritize, label, draft replies, star urgent mail |
| Daily cleanup | once a day | trash Sales/Support/Spam mail older than 6 months |

The full operating instructions each scheduled run follows live in
[`CLAUDE.md`](./CLAUDE.md). The label taxonomy, categorization rubric, and
exact Gmail search queries are all defined there — that file *is* the
automation, not just documentation of it.

See [`docs/SETUP.md`](./docs/SETUP.md) for setup status and the steps to
finish activating it.
