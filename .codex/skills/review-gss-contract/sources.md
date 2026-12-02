# Sources

Where the positions in `playbook.md` and `checklist.md` come from. The workshop is the primary
source; the rest support or extend it. External links were checked on 2026-12-01.

## Primary

- **GSS executive workshop, "So You Want To Contract? Best Practices for Reviewing and
  Negotiating Agreements"** (2026-11-20), deck with speaker notes, plus the meeting discussion
  with the presenting corporate lawyer. Source of:
  - the five questions (People, Promises, Price, Problems, Path out);
  - the two-pass read;
  - incorporated documents;
  - email promises;
  - MOU binding / non-binding / mixed;
  - the venue and wellness-MOU exercises;
  - "liability capped at contract value" as market practice;
  - the space-use damage clause;
  - signing for another group.

  Marked (W) in the other files.
- **GSS governing documents:**
  - Policy Manual, Policy 11 (signing authority);
  - Constitution s. 1 (legal name);
  - Privacy Policy (2025-05) s. 5 (consent);
  - House-Finance Policy (room bookings: signed contract and half-estimate non-refundable
    deposit).

## Canadian law cited

- *Scotsburn Co-operative Services Ltd. v. W. T. Goodwin Ltd.*, [1985] 1 S.C.R. 54: elements
  of a contract (cited in the workshop).
- *South West Terminal Ltd. v. Achter Land & Cattle Ltd.*, 2023 SKKB 116: a thumbs-up emoji
  as acceptance (cited in the workshop).
- *Tercon Contractors Ltd. v. British Columbia (Transportation and Highways)*, 2010 SCC 4:
  courts generally enforce exclusion and limitation clauses unless they don't apply on their
  words, were unconscionable when made, or offend public policy. Summary:
  [McCarthy Tétrault](https://www.mccarthy.ca/en/insights/articles/tercon-and-its-effect-exclusion-and-limitation-liability-clauses).

## Guidance from universities, regulators and firms

- **UBC Office of the University Counsel, Contracts and Signing Authority.** UBC signs only
  through people named in Board signing resolutions; it has a contract-review request process.
  Use it when the other party is UBC.
  <https://universitycounsel.ubc.ca/subject-areas/contracts-and-signing-authority/>
- **University of Toronto, Office of the University Counsel, Contract Considerations.** A
  plain-language list of what a contract must cover, written for non-lawyer reviewers.
  <https://legal.utoronto.ca/what-must-a-contract-include>
- **Office of the Information and Privacy Commissioner for BC, Guide to PIPA for Businesses
  and Organizations.** Consent is required for collection, use and disclosure unless the Act
  permits otherwise. Behind the personal-information positions.
  <https://oipc.bc.ca/guidance-documents/1438>
- **Torys LLP, "Indemnity clauses: why you think you need them (and when you probably don't)"**
  (Feb 2026). Indemnities are often added out of habit; check whether ordinary contract
  remedies already cover the risk. <https://www.torys.com/our-latest-thinking/publications/2026/02/indemnity-clauses>
- **Nonprofit Risk Management Center, "Drafting a Memorandum of Understanding."** Set out each
  partner's responsibilities separately, say who bears what risk, and confirm signers can bind
  their organization. <https://nonprofitrisk.org/resources/drafting-a-memorandum-of-understanding/>

## Skill design

- **Anthropic, `knowledge-work-plugins/legal`**: `review-contract`, `triage-nda`,
  `legal-risk-assessment`, `signature-request` (Apache-2.0). Source of:
  - playbook positions with escalation triggers;
  - reading the whole contract before flagging;
  - redlines with a fallback and a priority.

  <https://github.com/anthropics/knowledge-work-plugins/tree/main/legal>
- **Anthropic, `claude-for-legal/commercial-legal`**: `review`, `vendor-agreement-review`,
  `stakeholder-summary` and the practice profile (Apache-2.0). Source of:
  - the standard / fallback / never-accept format;
  - deal-breaker first;
  - the four-part liability cap;
  - smallest-possible redlines;
  - "better than standard" and "missing" lists;
  - the reviewer note;
  - `[verify]` and `[review]` tags;
  - the closing options;
  - the under-200-word summary.

  <https://github.com/anthropics/claude-for-legal>
