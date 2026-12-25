# REVIEW.md — Pull Request Review Guardrails

> **Status:** Draft for Terence's approval — not yet committed to this repository.
> **Repository:** `Takenlopez/work-templates-` (private)
> **Applies to:** Every pull request, whether raised by Terence, Muse, Claude Code, or any other tool or contributor.
> **Review tools:** Claude Code `/code-review` in-session, Muse review, and Terence's own read-through. No tool's approval replaces Terence's.

This repository holds **generic work documents, checklists and templates only**.
A pull request must not be merged until every applicable item below passes.
If an item does not apply, the reviewer states "N/A" with a one-line reason —
silence is not a pass.

---

## 1. Confidentiality — hard stop

Reject the pull request outright, do not merge and do not "fix forward", if it contains any of:

- [ ] Client, employer, project, site or contractor names, or details that identify them
- [ ] Official, confidential or commercially sensitive records, reports, minutes or correspondence
- [ ] Personal data: names of individuals in a work context, addresses, phone numbers, email addresses, signatures, photographs of people or sites
- [ ] Secrets of any kind: passwords, API keys, tokens, certificates, connection strings, `.env` contents
- [ ] Copied third-party material beyond fair quotation, or material whose licence is unknown

Generic material only. Where a template needs an example, it uses placeholders
(see §3) or clearly fictional examples.

If confidential material has been committed in a branch, merging is not the
only risk — flag it to Terence immediately so the branch/history can be
cleaned, because deleting a file in a later commit does not remove it from
Git history.

## 2. Language and presentation

- [ ] en-GB spelling throughout (organisation, behaviour, programme where appropriate)
- [ ] Dates in an unambiguous format (e.g. 25 December 2026 or 2026-12-25)
- [ ] Plain English; jargon and abbreviations defined on first use
- [ ] Headings, tables and lists render correctly in GitHub Markdown preview
- [ ] No tracked changes, comments, or unresolved TODO/FIXME left in the text unless deliberately listed as an open item for Terence

## 3. Placeholders

- [ ] Every client/project-specific value is a bracketed placeholder: `[Client]`, `[Project]`, `[Site]`, `[Document No.]`, `[Owner]`, `[Approver]`, `[Date]`, `[Target]`
- [ ] Placeholders are **flagged, never filled in** with guessed, example-real, or copied values
- [ ] The pull request description lists every placeholder the template contains, so Terence can see what he must supply before use
- [ ] No placeholder is silently dropped between versions

## 4. Standards traceability

Where a document claims alignment with a management-system standard:

- [ ] ISO 45001:2018 (occupational health and safety), ISO 9001:2015 (quality) and/or ISO 14001:2015 (environment) clauses are cited by number **and** title, e.g. "ISO 45001:2018 Clause 6.1.2 — Hazard identification"
- [ ] Every claimed clause is actually addressed in the document; no clause is claimed for decoration
- [ ] Gaps are stated plainly ("Clause 9.2 internal audit — to be developed") rather than papered over
- [ ] The document does not claim certification, accreditation or legal compliance on behalf of any organisation

## 5. Legal and regulatory citations

- [ ] Every Act, Regulation, code of practice or guidance document cited is named exactly, with year
- [ ] Each citation is flagged **"verify current"** unless the reviewer has checked it against the official source (e.g. Irish Statute Book, HSA, gov.ie) and states the date checked
- [ ] No invented law: no paraphrased "requirements" presented as statutory duties, no duties attributed to the wrong duty-holder
- [ ] Jurisdiction is stated (Ireland, UK, EU) and not mixed within a document without flagging
- [ ] The document carries a note that it is a template, not legal advice, and must be checked by a competent person before adoption

## 6. Document control

Every template document carries, in its header or opening table:

- [ ] Document title
- [ ] Document number — placeholder `[Document No.]` if unassigned
- [ ] Version (e.g. 0.1 draft, 1.0 issued) and what changed from the previous version
- [ ] Date
- [ ] Owner `[Owner]` and approver `[Approver]` — placeholders until Terence assigns them
- [ ] Status: Draft / For review / Issued for use
- [ ] Review date or review trigger, where the document type needs one

## 7. Checklists

- [ ] Printable on A4 without shrinking: sensible margins, readable type size
- [ ] Tick-boxes are real tick-boxes (☐ / ☑ characters or a dedicated column), one action per row
- [ ] Each item is checkable: it can be answered done / not done / N/A, with space for initials, date and comments where the use requires it
- [ ] Header carries title, document number, version and date; footer carries page numbers where the format supports it
- [ ] An editable source (Markdown or Office file) is kept beside any PDF, so the next revision starts from source

## 8. Spreadsheets

- [ ] Formulas are preserved as formulas, never pasted values where the cell is meant to calculate
- [ ] Every formula has been hand-checked against at least one worked example, and the check is stated in the pull request
- [ ] Number formats, data validation, filters, freeze panes and print titles are intact
- [ ] No external links to files outside the repository, no macros unless Terence has explicitly approved them
- [ ] Input cells are visually distinct from calculated cells

## 9. Code, scripts and skills — skill-audit gate

This repository is for documents. Code is the exception, not the norm.

- [ ] No script, macro, skill, MCP server or plugin is added without Terence's explicit approval in advance
- [ ] Anything approved has passed the skill-audit gate: sourced from the maintainer's own repository, exact commit/version pinned, instructions and every bundled script read before anything runs
- [ ] Reject anything that orders a script to run immediately on install, handles cookies or login state, evades platform access controls, or reaches for credentials
- [ ] Least privilege: read-only first; permissions widened only with Terence's explicit approval
- [ ] The pull request states the audit result — score, risks, licence — before asking Terence to approve

## 10. Pull request hygiene

- [ ] Work is on a branch; nothing is committed directly to `main`
- [ ] The pull request description states: what changed, why, which files, placeholders introduced, standards clauses touched, and anything the reviewer must verify
- [ ] Scope is one coherent change; unrelated edits are split into separate pull requests
- [ ] Existing files are edited in place, not duplicated under a new name, unless the pull request explains why
- [ ] File names are lowercase, hyphenated and descriptive (e.g. `site-visit-checklist.md`)
- [ ] Binary files (DOCX, XLSX, PDF) are accompanied by their editable source where one exists, and the pull request summarises what changed inside them, since diffs cannot show it

## 11. Reviewer sign-off

The reviewer (Claude Code `/code-review`, Muse, or Terence) confirms in the pull request:

- [ ] Sections 1–10 checked; failures listed with file and line, not vague impressions
- [ ] Anything unverified is named as unverified — a clean review must not imply checks that were not done
- [ ] Terence gives the final approval before merge. Tool approval is advisory only.

---

*Draft prepared 25 December 2026 for Terence's approval. Once approved, this
file lives at the repository root as `REVIEW.md` and is referenced from
`CLAUDE.md` and the README.*
