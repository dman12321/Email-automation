# Gmail Automation — Operating Playbook

This repo documents (and this file drives) an automated Gmail triage system for
daraghjmcguinness@gmail.com, built on Claude Code's Gmail MCP connector and
scheduled triggers. There is no separate server/deployment — the "automation"
*is* a pair of scheduled Claude sessions that call the Gmail MCP tools
directly. This file is the standalone instruction set each triggered session
follows.

See `docs/SETUP.md` for the one-time setup checklist (label creation, trigger
creation) and current status.

## Label taxonomy

All labels use `/` nesting (auto-creates parent labels).

Category (mutually exclusive, pick exactly one):
- `Category/Sales` — inbound leads, quote/pricing requests, product inquiries,
  vendor outreach, sales-tool newsletters.
- `Category/Support` — customer issues, bug reports, complaints, help
  requests, refund requests.
- `Category/Spam` — unsolicited bulk mail, phishing, scams, irrelevant
  promos with no existing relationship. (Do NOT use Gmail's system `SPAM`
  label for this — that moves mail out of the inbox. Use the custom
  `Category/Spam` label only, so the message stays visible and gets swept up
  by cleanup later.)
- `Category/Personal` — non-business mail from known personal contacts.
- `Category/Finances` — invoices, bills, receipts, bank/payment
  notifications, statements.

Priority (mutually exclusive, pick exactly one):
- `Priority/Urgent` — explicit urgency language, production/outage issues,
  a customer threatening to churn or escalate legally, a deadline under 24h,
  security incidents.
- `Priority/High` — a paying customer blocked on something, a sales
  opportunity with a near-term deadline, an invoice close to its due date.
- `Priority/Medium` — standard requests, non-blocking questions.
- `Priority/Low` — FYI mail, newsletters, spam, nothing actionable.

Automation bookkeeping:
- `Automation/Processed` — applied to every thread once triaged, so hourly
  runs never re-process the same thread.
- `Automation/Escalated` — applied to threads triaged as `Priority/Urgent`.

Escalation mechanism: **star the thread** (system `STARRED` label) plus
`Automation/Escalated`. Do not draft or send a notification email to anyone
— starring is the entire notification.

Label IDs are account-specific and assigned by Gmail at creation time — always
resolve display name → ID via `list_labels` at the start of a run; never
hardcode an ID.

## Hourly triage run

Runs every hour via the `Gmail Hourly Triage` trigger.

1. `list_labels` → build a display-name → ID map for all labels above.
2. `search_threads` with query `in:inbox -label:<Automation/Processed ID>`
   (use the resolved ID, not the name) to fetch only threads not yet
   triaged. Page through with `pageToken` if a page comes back full
   (`pageSize` maxes at 50).
3. For each thread:
   a. `get_thread` (FULL_CONTENT) to read the actual message body, sender,
      subject.
   b. Classify category and priority per the rubric above, based on the
      thread content — do not guess from the subject line alone.
   c. `label_thread` with the resolved IDs for the chosen `Category/*`,
      the chosen `Priority/*`, and `Automation/Processed`.
   d. If the thread needs a reply (categories `Support` and `Sales` most
      commonly; skip `Spam`, and skip anything that's purely informational
      like a receipt or newsletter): `create_draft` with
      `replyToMessageId` set to the latest message in the thread. Write a
      concrete, specific reply grounded in what the sender actually asked —
      never a generic template. Leave it as a draft; never send.
   e. If priority is `Urgent`: additionally `label_thread` with `STARRED`
      and `Automation/Escalated`.
4. Report a one-line summary at the end: threads processed, breakdown by
   category, count escalated, count drafted.

Safety: only ever add labels and create drafts in this run. Never trash,
delete, or send mail here.

## Daily cleanup run

Runs once a day via the `Gmail Daily Cleanup` trigger. This is the *only*
run that removes mail, and it only ever moves mail to Trash (Gmail retains
trashed mail ~30 days before permanent deletion) — there is no permanent-
delete tool available via this connector.

1. `list_labels` → resolve IDs for `Category/Sales`, `Category/Support`,
   `Category/Spam`.
2. `search_threads` with query:
   `(label:<Sales ID> OR label:<Support ID> OR label:<Spam ID>) older_than:6m -in:trash -is:starred`
   (the `-is:starred` exclusion is a safety net so nothing marked
   `Automation/Escalated` / starred ever gets swept up, even if it's old).
3. For each matching thread: `apply_sensitive_thread_label` with
   `labelOption: TRASH`.
4. `Category/Finances` and `Category/Personal` are never touched by cleanup,
   regardless of age.
5. Report a one-line summary: how many threads trashed, broken down by
   category.

The first time this trigger fires, it will also catch any pre-existing
backlog mail older than 6 months in those three categories — there's no
separate backfill step needed.

## Non-goals / explicit exclusions

- No email is ever sent automatically. Drafts are created for review only.
- No notification email is sent for escalations — starring is the signal.
- Nothing is permanently deleted — only trashed (recoverable).
- `Category/Finances` and `Category/Personal` mail is never auto-trashed at
  any age.
