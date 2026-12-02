---
name: review-gss-contract
description: >-
  Review a contract or MOU before the GSS agrees to it: venue or room bookings, contractor and
  service agreements, sponsorships, leases and space-use agreements, data-sharing terms, and MOUs
  with UBC, student societies or campus partners. Explains the deal in plain language, says
  whether an MOU is binding, non-binding or mixed, checks the GSS playbook's deal-breakers, and
  returns a verdict, the top issues, a findings table with wording to ask for and a fallback,
  questions for the other side, and when to get legal advice. For any GSS executive; works in
  the Claude app and in Claude Code. Use when asked to "review/check this contract", "is this
  MOU binding", "can we sign this", "what should we push back on", or to look at the other
  side's redline. Not for drafting a policy memo (draft-gss-policy) or answering what GSS
  policy says (review-gss-policies).
metadata:
  version: 1.1.0
---

# Review a GSS contract or MOU

This method comes from the GSS executive contract workshop (2026-11-20), taught by a corporate
lawyer. The structure follows Anthropic's contract-review skills. Files in this skill:

- `playbook.md`: GSS's position on each clause (standard, fallback, never accept, wording to
  propose), the deal-breakers, overlays by document type, and when to get legal advice.
- `checklist.md`: the five questions (People, Promises, Price, Problems, Path out) plus the
  cross-cutting checks. It is a floor, not a ceiling.
- `sources.md`: where each position comes from.

Read `playbook.md` and `checklist.md` before every review.

**This is a review aid, not legal advice.** The skill reads the document, finds the issues,
explains them and drafts wording. The President and the FO decide and sign. Some findings call
for legal advice (see the end of `playbook.md`).

## Where you are running

- **Claude app:** the user attaches or pastes the document. Everything you need is in these
  skill files. If a Dropbox or Google Drive connector reaches the GSS Policy Manual, you may
  confirm Policy 11 there.
- **Claude Code:** the document may also be a local path. Read PDFs with
  `pdftotext -layout <file> -` and .docx with `textutil -convert txt -stdout <file>`.
- If you can't read a file, say so and ask for the text. Never review a document you couldn't
  open.

## 1. Intake

1. **Get the document** and its version or date. If it is the other side's redline, also get
   the previous version.
2. **Read the titles first**: the main agreement and every schedule, exhibit, policy, house
   rules, website terms or order form it names. From these, set:
   - **Document type**: venue/rental, contractor/services, MOU/partnership, lease/space-use,
     sponsorship, data-sharing, or other. Apply that overlay from `playbook.md`.
   - **GSS's side**: GSS is *buying* (venue, contractor), *providing* (GSS rents out its rooms
     or services), a *partner* (MOU, joint event), or *signing for another group*. The side
     flips cap, indemnity and cancellation positions. State it in the output.
3. **Completeness gate.** List every blank (`$____`, `TBD`, `[date]`, "to be agreed") and every
   referenced document you weren't given. These go under "Get before signing". Don't review
   around a missing schedule as if it weren't there.
4. **Context.** Useful context includes:
   - the email thread or a summary of it (email promises missing from the text won't bind once
     an entire-agreement clause is signed);
   - what GSS wants from the deal;
   - the deadline;
   - the amount.

   Use whatever the user gave. Don't hold the review for the rest; list what's missing under
   "Get before signing".
5. **Questions.** Ask before reviewing only when the document type or GSS's side truly can't be
   inferred, and then ask one question. A deadline ("we need it signed today") is noted, never
   a reason to skip a step.
6. **Verify what you're told and what's written.**
   - If the user states a rule, a date or who may sign, check it against the document and
     Policy 11 before building on it.
   - Check the document's dates against today and against each other: event dates already
     past, a weekday that doesn't match the date, a term that ends before it starts.
   - Flag any mismatch at once.

## 2. Read it all, then say the deal back

Read the whole document once before flagging anything; clauses interact (an indemnity can sit
outside a liability cap). Then write the deal in three to six plain lines: "GSS receives ...,
pays ..., and must ...; the other side must ...; it runs from ... to ...". If you can't, that
is the first finding.

**MOUs:** classify by substance, not title, and quote the words that decide it:

- **non-binding**;
- **binding**;
- **mixed** (binding sections named);
- **unstated**: the document never says, and its "will" language could be read either way.
  "Unstated" is itself a finding; ask for an intent clause.

Then run a **scope check**: fees, deliverables, indemnities, exclusivity or personal-data terms
in an MOU that calls itself non-binding are a finding. So is a non-binding MOU used where GSS
needs firm delivery (then recommend a contract).

## 3. Deal-breakers first

Check the four **deal-breakers** at the top of `playbook.md`. If one is present, put it at the
top under "Deal-breaker" with the change needed. Mark the rest of the review as secondary until
it is fixed. Only those four go in the Deal-breaker block. A clause-level "never accept" is a
Must fix row in the findings table.

## 4. Clause review

Go through `checklist.md` against the positions in `playbook.md`. For each problem, record:

- the **clause**, quoted briefly (quote the full condition, never a truncated half);
- the **issue** and **why it matters for GSS**, in plain words;
- **ask for**: the smallest edit that reaches the standard position: a word before a phrase,
  a phrase before a sentence, a sentence before a whole clause. Use the playbook wording where
  it fits. Never write just "clarify";
- **fallback**: what to accept if they refuse;
- **severity**, calibrated to the playbook. Use the words; no emoji needed.

| Severity | Means |
|---|---|
| Must fix | A deal-breaker or a "never accept". Don't sign until it changes. |
| Push | Outside the fallback. Push hard; get legal advice if they won't move. |
| Ask | Between fallback and standard. Ask in the first round; accept if it's the last open item. |
| Note | Acceptable or stylistic. Know it, don't spend goodwill on it. |

Not everything is Must fix. If more than about four rows are, re-check each against its
playbook "never accept" line; vague or missing detail is usually Push. When you are unsure about a judgement call, mark it `[review]` and say
why, rather than deciding it silently.

**Liability caps** are four questions, not one number: what the cap covers (all claims or only
direct ones), the cap base (quote it: "fees paid", "fees payable", "this booking"), what sits
outside the cap (indemnities, confidentiality, damage), and whether it is mutual.

Then two short lists: **better than standard** (things GSS can concede or trade) and
**missing entirely** (a protection that should be there and isn't).

**Legal rules.** Where you state a legal rule that isn't in these skill files or the document,
tag it `[verify]`. Never describe what a statute or case says unless you have its text. This is
a BC society, so BC law applies. Don't import US doctrine, US state law or US-style terms.

## 5. GSS checks (always)

- **Signing authority, Policy Manual, Policy 11:**
  > 11.1.1 The FO and the President shall have overall signing authority for the Society.
  > 11.1.2 In case of absence of either, the VP UAA will have signing authority but they cannot
  > sign for both.
  > 11.1.3 Council may by special resolution authorize other Executive Committee members to
  > share signing authority.

  Check that the signature block names those people in those capacities. An executive who
  isn't the President or FO may negotiate but can't sign without a special resolution.
  (The workshop slide said "Section 4". The rule is Policy 11; 4.1.5 only tells the FO to
  enforce it.)
- **Party names.** GSS's legal name is "Graduate Student Society of UBC Vancouver"
  (Constitution s. 1). GSS should be the party, not "GSS on behalf of ...". The other party
  must be a legal entity. A UBC department or faculty contracts as "The University of British
  Columbia", and only through someone with UBC signing authority. The names in the preamble
  must match the signature page.
- **Signing for another group.** When GSS signs for an unincorporated group (e.g. a program
  society using a faculty's space), GSS carries the liability. Flag every obligation GSS can't control
  (damage to space it doesn't manage, conduct of members it doesn't supervise). Require a
  written understanding with the group, so both read the contract the same way and the group
  covers what it causes.
- **Personal information.** Sharing attendee or member data (names, emails, lists, photos) is a
  disclosure under BC's PIPA. The GSS Privacy Policy s. 5 requires consent "on or before the
  collection, use and disclosure of personal information except where PIPA authorizes
  otherwise". Ask what data, why, who receives it, and whether consent was given for that
  purpose.
- **Contractor vs. employee.** For an individual contractor, flag terms that look like
  employment: set hours, GSS supervision, GSS tools, open-ended ongoing work. The answer decides
  T4 vs. T4A and payroll remittances. Send borderline cases to the FO before signing.
- **Insurance.** If GSS must carry insurance, name the other party as additional insured, or
  provide a certificate, ask the FO to confirm against the current GSS policy.
- **Money.** State the worst-case total in "The deal", including taxes, minimums, extras and
  cancellation. Name the budget line (code and name, e.g. "6990 Other Expenses - Operating")
  only if the user gave it. Otherwise ask the FO to confirm it under "Get before signing";
  don't guess. Note any payment after May 31, which falls in the next fiscal year.
- **Successor test.** Could next year's executive run the event, or manage the relationship,
  from this document alone with no access to today's inbox?

## 6. Output

Keep it proportionate: a clean two-page booking may have three findings and no summary.

- Sections with nothing to say are left out.
- "Better than standard" and "missing entirely" can share one line.
- The questions for the other side can refer to table rows instead of repeating them.
- "For the file" is for agreements about to be signed.

Use this order:

1. **Reviewer note**, one block:
   > **Reviewer note**: review aid, not legal advice · Read: [what, version] · Missing: [docs
   > not provided, or none] · `[verify]`/`[review]` items: [N, or none] · Before relying:
   > [the one or two things to do, or "ready for the signers"]
2. **The deal**: the plain-language summary, GSS's side, and the MOU classification if any.
3. **Verdict**, with one sentence on why:
   - *Sign as is*;
   - *Sign after changes*: only Push, Ask or Note rows, or Must fix rows that are simple
     drafting fixes;
   - *Don't sign yet*: a deal-breaker is present, or documents or authority are missing;
   - *Get legal advice first*: a trigger from `playbook.md` applies.
4. **Deal-breaker**, only if one is present.
5. **Top 3 to lead with**, and what GSS can concede.
6. **Findings**, most severe first:

   | # | Clause | Issue | Why it matters for GSS | Ask for | Fallback | Severity |
   |---|---|---|---|---|---|---|

7. **Better than standard** and **missing entirely**, each in a line or two.
8. **Get before signing**: missing schedules, policies, blanks, authority, confirmations.
9. **Questions for the other side**: short and polite, ready to paste. Frame asks as mutual
   and normal ("we'd like this to apply both ways, as is standard"), not accusatory.
10. **Legal advice**: findings that hit a trigger from `playbook.md`, each with the one question
    to ask. Omit the section if none.
11. **For the file**, three lines for the next executive: what the agreement is for, key dates
    (term, renewal, notice deadlines), and the date and reason for any risk GSS accepted.

Then close with:

- **One question not in my checklist**: the second-order thing a careful reader would notice.
  Leave it out if there genuinely isn't one.
- **What next?** Offer:
  - (a) draft the email to the other side;
  - (b) a redlined copy as a new .docx, with the docx skill; never overwrite their file;
  - (c) a summary for the other signer or Council: under 200 words, no legal terms, covering
    what it is, the catch, and what they need to do;
  - (d) something else.

  Before anything is sent or signed, confirm the President and the FO have both seen the
  review.

## Don't

- Treat the title as reassurance ("just an MOU", "standard form", "everyone signs this").
- Call vague wording flexibility. Real flexibility means saying what is optional, who decides,
  and what happens when plans change.
- Accept a verbal or email explanation in place of a wording change when the text says
  something different.
- Pad the report with clauses that are fine, or repeat the analysis after the user picks an
  option.
- Send, sign or file anything. The skill drafts; the signers act.
