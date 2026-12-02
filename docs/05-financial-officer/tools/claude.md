---
layout: default
title: Claude
parent: Tools
grand_parent: Financial Officer
nav_order: 1
permalink: /docs/05-financial-officer/tools/claude/
---

# Claude (AI Assistant)

Claude is an AI assistant from Anthropic. The FO uses it in two ways:

- **Claude app** (web, desktop, or mobile) for reading, summarizing, and
  drafting. Connectors let it read Notion, Dropbox, and Zoho directly, so you
  don't have to copy and paste. The finance inbox (`finance@gss.ubc.ca`) can't
  connect to Claude, so email work goes through [Spark](../spark/) in Claude Code.
- **Claude Code** (a command-line tool) for work on files and repositories, such
  as editing this guide, running scripts, and reusable GSS workflows ("skills").
  The GSS skills and automations live in the private
  [`ubcgss/kip`](https://github.com/ubcgss/kip) repository. Ask the outgoing FO
  or GM for access.

{: .warning }
> **Before using Claude for GSS work:**
>
> 1. **Turn off model training.** In Claude's settings (Settings → Privacy),
>    turn off the option that lets your chats be used to train or improve models.
> 2. **Never share confidential data** with Claude, such as payroll details or
>    GSFA applicant information.
> 3. **Check figures against the source.** Claude can misread a table or a
>    clause, so confirm any number or quote against the original before you act
>    on it.
> 4. **It prepares the work; it doesn't give advice.** It doesn't replace the
>    lawyer, the Accountant, or the HFC.

---

## Use Cases

### 1. Keeping this guide up to date

This guide is plain Markdown in a GitHub repository, so Claude Code can make
edits, check that the site still builds, and open a pull request for review.
It works well for turning a new process you just went through into a guide
page while it's still fresh.

> *"I just changed the rent payment process: invoices now need two signers
> before payment. Update the FO guide's monthly tasks page, build the site, and
> open a PR."*

**You still check:** that policy wording matches the current Bylaws and
policies, and that nothing sensitive (credentials, account numbers, personal
contacts) ends up on the public site.

### 2. Reviewing long email threads in Spark

Vendor, audit, and UBC threads often run to dozens of messages with
attachments. Claude can read the whole thread and return a summary, a timeline
of who agreed to what, the open questions addressed to the FO, and a draft
reply. See [Spark](../spark/) for the email setup.

> *"Summarize the insurance renewal thread: what's been decided, what's still
> open, and what they need from me. Then draft a reply."*

**You still check:** dates and amounts against the original emails, and the tone
of the draft before sending.

### 3. Reviewing tasks and notes from Notion meeting records

Through the Notion connector, Claude can go through meeting notes and pull out
action items, owners, and deadlines, or tell you what changed on a topic since
the last meeting. In `kip`, a daily routine refreshes an issue tracker and
briefing (overdue, upcoming, and watch items) from these Notion records. It
also helps keep the Notion work log current for the
[monthly FO work update](../../regular-tasks/monthly/#monthly-council-presentation-and-reporting).

> *"Go through my Notion meeting notes from the last two weeks and list every
> action item assigned to the FO, with its deadline and source meeting."*

**You still check:** that nothing assigned verbally or by email is missing from
the list.

### 4. Analyzing complex legal documents before consulting the lawyer

Leases, space-use agreements, and repayment agreements are long and
cross-referenced. Before paying for counsel's time, have Claude produce a
clause-by-clause map, flag the clauses that shift cost or risk to the GSS, and
draft a list of questions and proposed wording changes. The lawyer then spends
their time on judgement calls instead of reading the document for the first time.

> *"Here is the draft space-use agreement. Map each section, flag anything that
> puts maintenance, insurance, or termination risk on the GSS, and list the
> questions I should bring to our lawyer."*

For venue bookings, contractor agreements, sponsorships and MOUs, use the
`review-gss-contract` skill described in
[Reviewing Contracts and MOUs](../../../07-common-tasks/reviewing-contracts/).
It is open to every executive.

**You still check:** everything with the lawyer. Treat Claude's reading as
preparation, never as legal advice.

### 5. Daily inbox triage

A scheduled routine in `kip` reviews unreplied mail each weekday morning, sorts
it into **FYI**, **Easy reply**, and **Escalate**, drafts replies where it can,
and sends a digest to the finance inbox. You work through the digest instead of
the raw inbox.

**You still check:** every draft before sending, and anything marked FYI that
looks like it might need action.

### 6. Policy and bylaw lookups

The
[`review-gss-policies`](https://github.com/ubcgss/kip/tree/main/.claude/skills/review-gss-policies)
skill (private `ubcgss/kip` repository) answers questions about the Bylaws,
Executive Policy, and House-Finance Policy, citing the section it relied on.

> *"Who can approve a budget reallocation between departments, and does it
> need to go to Council?"*

**You still check:** the cited section in the current policy document before
quoting it to Council or the HFC.

### 7. Reconciliations and data checks

Claude can compare two lists that should agree, such as project spending in
Zoho Books against a program's own records, and list what's missing, duplicated,
or coded to the wrong budget line.

**You still check:** each flagged item in Zoho before asking the Bookkeeper to
correct anything.

### 8. Drafting and reviewing policy proposals

The
[`draft-gss-policy`](https://github.com/ubcgss/kip/tree/main/.claude/skills/draft-gss-policy)
skill writes HFC proposal memos in a standard structure: context and problem,
objective, existing policy (quoted), and the proposed change, followed by
implementation and a motion when they're needed. The proposed text follows the
format of the document it changes, so a change to Accounting and Procedures reads
like that manual and a new appendix follows the House-Finance Policy appendix
layout. The memo is saved as a Word file on the GSS document template, named
`YYYY-MM-DD <Title>.docx`. The skill can also check an existing draft for
duplicate or skipped clause numbers, stale cross-references, and leftover
placeholders.

> *"Draft a procedure proposal adding a monthly check that the CPIF portion of
> each UBC fee remittance reached the PH&N account."*

> *"Review the Restricted Funds policy draft in the HFC Tasks folder before I
> send it to the committee."*

In Claude Code, the skill is already there when you work in the `kip` repo. To
use it in the Claude app, install it the same way as the receipt skill (see
[How to set it up](#how-to-set-it-up)): zip `.claude/skills/draft-gss-policy/`
and upload it under **Customize → Skills**. To change it, see
[Changing a skill](#changing-a-skill).

**You still check:** the quoted existing policy against the current manual, and
every proposed clause. The HFC and the Code and Policy Committee own the final
wording.

### 9. Checking Plooto payments for duplicates before approval

Plooto has paid the same reimbursement twice. One payee had two Plooto contacts
sharing one email, and five of their expense reports were paid again months later.
In another case, the same report was paid twice two weeks apart. The
[`plooto-review`](https://github.com/ubcgss/kip/tree/main/.claude/skills/plooto-review)
skill checks the queue for this before you approve. It:

1. Logs in to Plooto in a minimized Chrome window and downloads the pending
   and completed payments. It checks that each download has the same number of
   rows as Plooto shows.
2. Adds the completed payments to a running ledger of every Plooto payment,
   kept on your computer.
3. Flags any pending payment that repeats an earlier one (same payee email,
   expense report number, amount and memo), and any e-transfer re-sent to a
   different email while the first one can still be accepted. It also warns when
   one email belongs to several Plooto contacts, and when an expense report isn't
   approved in Zoho yet or Plooto pays more than the report total.
4. Saves a findings file with a Zoho link for each flagged payment.

> *"Check the Plooto approvals for duplicates."*

It only reads. It never approves, declines, cancels or edits a payment, and you
still approve each payment in Plooto yourself.

**Setup (once, in Claude Code):** the skill runs only in the `kip` repo in
Claude Code, because it drives a browser on your computer and reads the
password from the macOS Keychain. It doesn't run in the Claude app.

1. In Terminal, store your Plooto password:
   `security add-generic-password -U -s plooto-gss -a <your Plooto email> -w`
2. In `kip`, log in once by hand:
   `.venv/bin/python plooto_review/scripts/fetch_plooto.py --manual-login --user <your Plooto email>`.
   Enter the authenticator code and tick **Remember this device for the next
   30 days**. After that, 2FA comes back about once a month: rerun the same
   command.

At FO handover, the outgoing FO deletes the Keychain entry and the
`.pw-profile-plooto/` folder in `kip`. The incoming FO repeats the setup.

**You still check:** each flagged payment in Plooto before approving.
Recall or cancel a re-sent e-transfer that is still waiting to be accepted.
Hold payments for any report that isn't approved in Zoho yet. The check only
sees Plooto, so a reimbursement paid by cheque or card won't show up as a match.

### 10. Reviewing Zoho Expense reports before approval

The
[`review-zoho-reports`](https://github.com/ubcgss/kip/tree/main/.claude/skills/review-zoho-reports)
skill goes through every report still in the approval chain, from every
submitter, before it reaches you. It checks:

- **Receipts:** one is attached, and it shows the purchase date, merchant, total
  paid and an itemized description. Restaurant expenses need both the itemized
  receipt and the payment receipt, with a tip of 18% or less. A line that came
  from the card feed already proves payment and the purchase date.
- **Customer and project** on tracked lines (GSFA, Baby Hamper, Meal Subsidy,
  AO Funding), and that the project's year matches the fiscal year of the
  expense date.
- **Budget category:** the report's Budget Category matches the lines with the
  most dollars, and each line's category is an active budget line that fits what
  was bought, using the
  [finance guide's budget lines](https://ubcgss.github.io/finance_accounting_guide/).
- **Report title**, against the `YYYY-MM | PORTFOLIO-CODE | Budget Category |
  Purpose` format and the report's Department tag.
- **Zoho's duplicate flags**, showing what differs so you can decide.
- **Business Purpose** is filled in, and the **T4A** box is ticked on honoraria,
  stipends and awards paid to individuals (including GSFA awards).

It returns clear errors (FLAG), items that need your judgement (WARN) and notes
(INFO), with a Zoho link for each report. It proposes fixes for missing projects
and titles, and drafts one email per submitter about the clear errors. It never
approves, rejects or sends anything, and it only applies the fixes you name.

> *"Review the Zoho Expense reports in the approval queue."*

It runs in two ways:

| | Claude app | Claude Code in `kip` |
|---|---|---|
| Reports per run | About 10 per chat | The whole queue |
| Receipt contents | Not read, unless you drop the receipt in the chat | Read as text |
| Setup | Zip `.claude/skills/review-zoho-reports/` and upload it under **Customize → Skills**, as in [How to set it up](#how-to-set-it-up) | Zoho Expense API credentials in `kip/.env` (ask the outgoing FO) |

**You still check:** each FLAG in Zoho before emailing the submitter, and every
WARN yourself. Duplicate flags in particular are often legitimate, such as bulk
orders that repeat an amount. Read each draft email before you send it.

---

## Zoho MCP

The Zoho MCP is a Claude connector that lets Claude work with the GSS Zoho
account directly. Each FO sets up their own connection (see
[How to set it up](#how-to-set-it-up)). See [Zoho](../../systems/zoho/) for the
systems themselves.

### How to set it up

1. Log in to [Zoho MCP](https://mcp.zoho.com/mcp-client/933047808#/server) with
   the **FO Zoho account** and select the **AutomatedGSSReports** server.
2. Add a new connector to Claude at
   [Customize → Connectors](https://claude.ai/new#customize/connectors), using the
   integration URL from the Zoho MCP website.
3. In the connector's tool permissions, set all **read-only** tools (list, get,
   report tools) to run **without asking**, and set every tool that **can write**
   (create, update, add, remove, submit) to **ask** mode, so Claude shows you each
   change before it runs.
4. **Keep the delete tools off** on the Zoho MCP server. Deleting stays a manual
   step in the Zoho web app.
5. **Install the receipt skill.** In [`ubcgss/kip`](https://github.com/ubcgss/kip),
   download `.claude/skills/zoho-receipt-to-report/`, zip the folder, and upload it
   in Claude under **Customize → Skills** (code execution must be on). In Claude
   Code, the skill is already there when you work in the `kip` repo. To change a
   skill later, see [Changing a skill](#changing-a-skill).
6. **Test it:** ask *"List my Zoho Expense reports from this month."*

{: .note }
> **At FO handover:** the outgoing FO disables their Zoho MCP access and the
> incoming FO sets up their own. See
> [System Access → Claude and the Zoho MCP](../../transition/accounts-access/#claude-and-the-zoho-mcp).

**What it can do:**
- **Zoho Books:** read reports, including budget vs. actuals, profit and loss,
  and expenses by category, customer, or project.
- **Zoho Expense:** read and update expense reports and expenses, create
  reports, and move expenses between reports.

**FO uses:**
- **Create reports and upload expenses.** Turn an autoscanned receipt into a
  correctly coded draft report. See [Filing receipts](#filing-receipts-with-claude)
  below.
- **Pre-review the approval queue.** Have Claude check every report in the
  approval chain for missing receipts, projects, budget lines and T4A boxes. See
  [Reviewing Zoho Expense reports](#10-reviewing-zoho-expense-reports-before-approval).
- **Clean up report titles.** Standardize titles to
  `YYYY-MM | PORTFOLIO-CODE | Budget Category | Purpose`, for example
  `2026-06 | 10-CORP | Operations, Facilities & IT | Office Coffee`. Missing parts
  come from the report's Department tag and budget category field, not guesswork.

### Filing receipts with Claude

The `zoho-receipt-to-report` skill (in [`ubcgss/kip`](https://github.com/ubcgss/kip))
holds the GSS coding rules: categories, taxes, cards, departments, budget
categories and the report title format. Claude uses it to fix what Zoho's
autoscan gets wrong and to build the report.

1. **Upload the receipt to Zoho Expense autoscan.** Drag it into the web app, or
   take a photo in the Zoho Expense mobile app. Wait about a minute for the scan.
2. **Drop the same receipt into a Claude chat** and ask, for example, *"File this
   receipt in Zoho."*
3. **Check Claude's table.** It shows what autoscan read and what Claude will
   change: category, tax, card, Department tag, report title and budget
   category. Reply *yes*, or correct it.
4. **Review and submit.** Claude creates the report as a **draft**, re-reads it
   to confirm the total and each tax match the receipt to the cent, and gives
   you the report number. Submit it yourself.

Autoscan reliably reads the merchant, date, total and invoice number.

{% comment %}
It usually gets these wrong, so Claude always checks them:

| Field | Typical autoscan result |
|---|---|
| Paid through | `1010 - Petty Cash` / Cash, not the card on the receipt |
| Tax | None, even when the receipt shows GST and PST |
| Department tag | Empty (it is mandatory) |
| Description | Raw text read off the receipt |
{% endcomment %}

{: .note }
> **Known limits (as of November 2026):**
>
> - **The connector cannot upload files.** Receipts go into Zoho through
>   autoscan (web upload or mobile app), never through Claude.
> - **It cannot read the category or tax lists** (authorization error). The
>   skill reads the budget lines from the finance guide's published list
>   ([`budget_lines.json`](https://ubcgss.github.io/finance_accounting_guide/assets/data/budget_lines.json)),
>   so update the guide's `_data/budget_lines.yml` when the chart of accounts
>   changes. Taxes, cards and departments are still kept in the skill itself.
> - **Deleting** through the connector fails with an authorization error, so
>   delete in the Zoho web app.
> - To see reports submitted by other people, Claude needs to use the
>   **approval** view. The default view shows only your own reports.
> - On an expense, `amount` is **pre-tax** and `total` is what was actually
>   charged. Match receipts and card statements against `total`.
> - **Bulk expense updates** take at most 50 expenses per call. Zoho rejects a
>   larger call outright and applies none of it, so Claude sends larger sets in
>   batches of 50.

{: .warning }
Before any change to Zoho, have Claude list the exact changes first (a dry
run), review them, then confirm. Never approve a bulk update you haven't read
line by line.

---

## Notion connector

The Notion connector lets Claude read and update the GSS Notion workspace:
meeting notes, the task list, and the GSS page. Each FO connects their own
Notion account.

### Setting up Notion

1. In Claude, go to
   [Customize → Connectors](https://claude.ai/new#customize/connectors), add
   **Notion**, and sign in with the Notion account that has access to the GSS
   workspace (see [System Access](../../transition/accounts-access/)).
2. In the connector's tool permissions, set the read tools (search, fetch,
   query) to run **without asking**, and every tool that **can write** (create,
   update, move, comment) to **ask**, so Claude shows you each change first.
3. **Keep the delete tools off.** Delete pages in Notion yourself.
4. **Test it:** ask *"What action items came out of my last HFC meeting notes?"*

**FO uses:**
- **Meeting notes.** Pull action items, owners and deadlines from the GSS
  Meeting Notes database. See
  [Reviewing tasks and notes](#3-reviewing-tasks-and-notes-from-notion-meeting-records).
- **Tasks.** Add tasks to the **GSS Tasks** database on the GSS page, or tick
  them off. Give each task an importance (`Imp.`) and a due date so it's ready
  to sort.
  > *"Add a task to follow up with the Bookkeeper on the October bank
  > reconciliation, due next Friday."*
- **Meeting agendas.** Add items for the Executive, HFC or Finance & Accounting
  meetings to the **To include in meeting agendas** toggle on the GSS page, one
  line each, marked *Motion* when a vote is needed.
- **Work log.** Keep the work log current for the
  [monthly FO work update](../../regular-tasks/monthly/#2-fo-work-update).

**You still check:** that a task or agenda item landed in the right database or
section before you rely on it.

---

## Changing a skill

A skill is a folder with a `SKILL.md` file of instructions, plus any scripts it
uses. The GSS skills are in `.claude/skills/` in
[`ubcgss/kip`](https://github.com/ubcgss/kip).

- **While the outgoing FO still maintains them,** the copies in `kip` are
  generated from a separate source, and a direct edit in `kip` is overwritten
  the next time they update. Ask the outgoing FO to make the change.
- **After handover,** the copies in `kip` are yours. Open `kip` in Claude Code
  and describe the change, for example *"Update the receipt skill: the Events
  Manager's card now ends in 1234."* Claude edits the `SKILL.md` on a branch and
  opens a pull request. Merge it once you've read the change.
- **Then update the Claude app.** Zip the changed skill folder again and upload
  it under **Customize → Skills**, replacing the old version. Claude Code picks
  up the change from `kip` without this step.

When a rule changes (a new budget line, card or department), update the skill
in the same week so Claude doesn't keep applying the old rule.
