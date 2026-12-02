---
layout: default
title: Reviewing Contracts and MOUs
parent: Common Tasks
nav_order: 1
permalink: /docs/07-common-tasks/reviewing-contracts/
---

# Reviewing Contracts and MOUs

Executives sign venue bookings, contractor agreements, sponsorships, space-use
agreements and MOUs every year, and need to understand the legal consequences
of these agreements while minimizing legal costs. This short guide explains how
executives should review contracts and MOUs, helping develop an initial
understanding before consulting lawyers for advice. To help with this, the
[Claude skill](#do-it-with-claude) at the end runs a full analysis for you.

The method comes from the
[GSS contract workshop]({{ '/assets/documents/contracts-and-mous-workshop-slides.pptx' | relative_url }})
(November 2026).

---

## Before you start

- **Who can sign.** Under Policy Manual Policy 11, the President and the FO
  sign for the GSS. If one of them is away, the VP University and Academic
  Affairs signs in their place, but never for both. Other executives need a
  Council special resolution before they can sign. Anyone can negotiate, but
  only these people sign.
- **The right name.** The GSS's legal name is **Graduate Student Society of UBC
  Vancouver**. The other party must be a real legal entity. A UBC department or
  faculty signs as "The University of British Columbia".
- **You may already have agreed.** An email reply such as "sounds good", or
  even a thumbs-up, can form a contract. If someone has already said yes, tell
  the President and the FO before you negotiate.
- **Get every document it mentions.** Schedules, house rules, policies, website
  terms and order forms are part of the contract once you sign. Don't review
  around a missing one.
- **Put email promises in the text.** Once an "entire agreement" clause is
  signed, anything agreed only by email no longer counts.

## The five questions

| Question | Look for |
|----------|----------|
| **People:** who is committing? | Full legal names, matching the signature page, and signers with authority |
| **Promises:** who does what, when? | A specific scope: what is included, access and setup times, and a date by which final details are confirmed in writing |
| **Price:** what could this cost in total? | Minimums, deposits, extras, taxes and cancellation fees. Extras and price changes need GSS's written approval |
| **Problems:** who carries the risk? | Liability capped at the contract value for both sides, indemnities only for what GSS causes, and insurance the GSS actually holds |
| **Path out:** how does it end? | End date, renewal and notice deadline, cancellation both ways, and what happens to money already spent |

Also check personal information: sharing member or attendee lists, emails or
identifiable photos needs those people's consent (BC's PIPA and the GSS Privacy
Policy).

## Deal-breakers

Don't sign while any of these is in the document:

1. **The GSS has no cap on liability for things it doesn't control**, such as
   the other side's staff, a space the GSS doesn't manage, or a group it signs
   for. This is especially serious when the other side's own liability is capped.
2. **Personal information is shared without consent**, for example attendee
   lists given to a partner "for future promotion".
3. **Money or terms are open-ended.** The other side can change the price, its
   policies or the terms after signing, or commit the GSS to costs on its own.
4. **The wrong party or the wrong signer**, such as the wrong entity, signing
   "on behalf of" a group without a written understanding with it, or a signer
   without Policy 11 authority.

## MOUs

An MOU can be binding, non-binding, or a mix. The title doesn't decide which;
the wording does. Ask for a sentence that says so, and name any binding
sections (usually confidentiality and costs already committed).

Vague is not flexible. "Share costs fairly", "contribute appropriate resources"
and "either party may end this if necessary" get settled later, by someone
else, usually when something has gone wrong. Replace them with an approved
event budget, named amounts and dates, and a notice period for leaving. If the
GSS needs something delivered for a specific event, use a contract instead.

## When to get legal advice

Get legal advice before signing if:

- the other side won't change a deal-breaker;
- it is a lease or space-use agreement;
- it runs longer than a year, or renews automatically with significant money;
- the GSS is signing for another organization;
- GSS intellectual property is assigned away;
- it isn't clear whether someone is a contractor or an employee;
- it is governed by law outside BC, or sends disputes to arbitration;
- you can't explain a clause in plain words after reading it twice.

---

## Do it with Claude

The `review-gss-contract` skill runs this method in the Claude app or in Claude
Code. Give it the agreement and any emails about it, and it returns:

- the deal in plain language, and whether an MOU is binding;
- a verdict: sign as is, sign after changes, don't sign yet, or get legal
  advice first;
- the top three issues to lead with, and what the GSS can concede;
- a table of findings, each with the wording to ask for and a fallback;
- questions ready to paste into an email to the other side.

**Install it (once):**

1. Download
   [review-gss-contract.zip]({{ '/assets/skills/review-gss-contract.zip' | relative_url }}).
   Don't unzip it.
2. In Claude, go to **Settings → Capabilities** and make sure code execution is
   on.
3. Go to **Customize → Skills** and upload the zip.
4. When a new version is announced, download it again and upload it in place of
   the old one.

**Use it:**

> *"Review this venue contract for our networking event on March 12. We
> expect about 80 people and our budget is $5,000."*

> *"Is this MOU with the faculty binding? What should we push back on?"*

{: .warning }
> **Before you rely on this review or use Claude:**
>
> 1. **This does not constitute legal advice.** The review is an aid. The
>    President and the FO should review the contract in detail before signing.
> 2. **Keep the contract private.** Before using Claude for GSS work, turn off
>    model training in **Settings → Privacy**. Don't upload any personal
>    information; remove it first. If the contract has a confidentiality clause,
>    check that it allows you to share the document with a service like Claude.
>    Failing to do so might constitute a breach of the contract's
>    confidentiality terms, the GSS Confidentiality Agreement you signed, the
>    GSS Privacy Policy, or BC's Personal Information Protection Act (PIPA).
