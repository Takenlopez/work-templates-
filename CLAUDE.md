# CLAUDE.md — Working in this Repository

> **Status:** Draft for Terence's approval — not yet committed to this repository.
> **Repository:** `Takenlopez/work-templates-` (private)
> **Owner:** Terence James Thompson

Instructions for Claude Code (and any other AI assistant) working in this
repository. Read this file and `REVIEW.md` before making any change.
If these instructions conflict with a task request, stop and ask Terence —
do not resolve the conflict yourself.

---

## What this repository is

A personal library of **generic work documents, checklists and templates** —
management-system manuals, procedures, checklists, registers and forms,
largely for health, safety, quality and environmental work (including
offshore wind). Terence's work is mostly documents, checklists and templates;
this repository is the reusable, generic version of that material.

Typical contents (structure as it stands; do not reorganise without asking):

```text
checklists/     Printable checklists (site visit, audit, inspection…)
templates/      Document templates (meeting notes, risk assessment…)
procedures/     Generic procedures and management-system documents
reference/      Reference lists and background notes
```

A generic ISO 45001 health and safety management system set (manual,
phase-gate deliverables matrix, risk register) is pending addition as a
pull request — treat it under the same rules as everything else here.

## Hard rules — never break these

1. **Generic material only.** Never add client, employer, project, site or
   contractor names, official or confidential records, personal data, or
   secrets (passwords, keys, tokens, `.env` contents). If a task seems to
   require any of these, stop and ask Terence.
2. **Placeholders stay placeholders.** Use `[Client]`, `[Project]`,
   `[Document No.]`, `[Owner]`, `[Approver]`, `[Date]`, `[Target]` and
   similar. Flag them in the pull request description. Never fill them in
   with guessed or copied values.
3. **No invented law.** Legal citations are named exactly, jurisdiction
   stated, and flagged "verify current" unless checked against the official
   source on a stated date. Templates are not legal advice; say so in the
   document.
4. **Standards claims must trace.** Where ISO 45001, ISO 9001 or ISO 14001
   alignment is claimed, cite clause number and title, address what is
   claimed, and state gaps plainly.
5. **en-GB spelling**, unambiguous dates, plain English, abbreviations
   defined on first use.

## How to work here

- **Branch and pull request, always.** Never commit directly to `main`.
  One coherent change per pull request; split unrelated edits.
- **Ask before changing scope.** If the task as written would change a
  document's purpose, structure, standards coverage or intended user, ask
  Terence first. Small corrections (spelling, formatting, broken links)
  within an agreed task do not need asking.
- **Edit in place.** Improve the existing file rather than creating a
  near-duplicate under a new name. File names are lowercase and hyphenated.
- **Keep editable sources.** Markdown or Office source sits beside any PDF.
  When you change a DOCX/XLSX/PDF, summarise the change in the pull request
  description, because the diff cannot show it.
- **Checklists** must print cleanly on A4 with real tick-boxes (☐), one
  checkable action per row, and document-control header (title, number,
  version, date, owner, approver, status).
- **Spreadsheets:** preserve formulas as formulas, hand-check at least one
  worked example, keep validation/formatting/print settings, no external
  links, no macros without Terence's explicit approval.
- **Document control on every template:** title, `[Document No.]`, version
  with change note, date, `[Owner]`, `[Approver]`, status, review trigger
  where needed.

## Code, scripts and skills

This is a documents repository. Do not add scripts, macros, skills, MCP
servers or plugins without Terence's explicit approval in advance. Anything
approved must pass his skill-audit gate: maintainer's own repository only,
exact commit/version pinned, instructions and every bundled script read
before anything runs, reject run-on-install / cookie / login / credential
handling, least privilege (read-only first), audit result (score, risks,
licence) shown to Terence before approval.

## Pull request description must state

- What changed and why, file by file
- Placeholders introduced or still outstanding
- Standards clauses touched, and any gaps
- Legal citations added, and whether each is "verify current" or checked (source + date)
- Anything you could not verify — name it as unverified
- Confirmation that `REVIEW.md` sections 1–10 were checked

## Review

Before asking Terence to merge, run `/code-review` (Claude Code) or the
equivalent check against `REVIEW.md`, fix or flag every failure with file
and line, and remember: **Terence gives the final approval.** A clean tool
review is advice, not permission to merge. Never merge your own pull
request unless Terence explicitly tells you to.

---

*Draft prepared 25 December 2026 for Terence's approval. Once approved, this
file lives at the repository root as `CLAUDE.md`.*
