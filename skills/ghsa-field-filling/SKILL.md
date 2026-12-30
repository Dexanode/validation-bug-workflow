---
name: ghsa-field-filling
description: Format bug bounty and security advisory drafts box-by-box for GitHub Private Vulnerability Reporting (GHSA /security/advisories/new) with exact Title (<=120 chars), Summary, Details, Proof of concept, Impact, CVSS v3.1, and CWE mapping so reports paste cleanly without revision.
example-prompt: Format temuan ini ke draf siap copy-paste per kotak untuk form GHSA GitHub.
---

# GHSA Field Filling (GitHub Private Vulnerability Reporting)

Use this skill whenever drafting or reformatting a vulnerability report for a repository's GitHub Private Vulnerability Reporting form (`https://github.com/<owner>/<repo>/security/advisories/new`) so the user can copy-paste each field once without truncation or structural rework.

## Intended Outcome

Deliver one clean Markdown hand-off file (`*-box-by-box.md`) split explicitly into the five separate inputs shown on GitHub's live `/security/advisories/new` form, plus the separate CVSS/CWE form metadata, passing every length, heading, and verification check before delivery.

## Exact GHSA Form Field Mapping

GitHub's reporter-facing `/security/advisories/new` form renders **five separate text boxes** (not one merged Markdown editor). Do **not** repeat top-level headings (`### Summary`, `### Details`, `### PoC`, `### Impact`) inside each box because GitHub already displays each box label.

### Box 1: `Title`
- **Hard character cap:** **<= 120 characters** (aim for 85–110 characters so nothing truncates).
- **Content:** Bug class + exact product/component location + concrete impact.
- **Formatting:** Single plain-text line, no Markdown formatting or trailing period.

### Box 2: `Summary *`
- Open with the project greeting (`Hello [Project] team,`) and a brief first-person researcher intro naming the reviewed scope and pinned commit/release.
- Follow with a tight **2–3 sentence summary** stating what failed, where it lives, and what consequence it causes.
- Append a compact metadata bullet block:
  - `Component` (exact file path / contract / module)
  - `Version` (pinned commit hash / tag)
  - `Affected Networks / Scope` (verified deployed addresses or assets)
  - `Proposed Severity` (`<Tier> — CVSS:3.1/... (<score>)`)
  - `CWE` (primary CWE ID and name)
  - `Credit` (researcher handle)
  - `Payout Address` (`[PASTE YOUR <NETWORK/ASSET> ADDRESS HERE]` unless the user explicitly supplied one in the current session; never invent an address)

### Box 3: `Details *`
- **Root cause:** Walk through the exact code path with verified `file:line` anchors and minimal quoted code snippets from the pinned commit.
- **Distinctness vs. known issues / advisory history:** Explicitly distinguish the root cause from the closest prior advisories or non-eligible categories in the repository's `SECURITY.md` / `advisory-history.md`.
- **Suggested fix:** Provide a minimal, concrete defensive patch (unified diff) and call out any subtle invariant that must be preserved so the fix does not regress adjacent flows.

### Box 4: `Proof of concept *`
- Summarize the verified environment (pinned commit, offline/local or pinned fork block, control test vs. affected case) and exact observed before/after numbers.
- Provide **one single copy-paste-ready block** containing the reproduction/verification steps, test code (or clear placeholder slot when the user runs the test on their own machine), exact run command, and verbatim output.
- List any companion files (for example, a standalone `.patch` file) with exact filenames.

### Box 5: `Impact *`
- Directly answer GitHub's two prompt questions: **What kind of vulnerability is it?** and **Who is impacted?**
- State concrete measurable harm (funds, governance integrity, availability) and list preconditions plainly without self-shrinking wording.
- Include verified live production context (deployed bytecode/assets, scope exposure) and explain the honest CVSS v3.1 score and reward-band calibration (including any program fund-loss cap).

### Separate GHSA Sidebar / Selector Inputs
Include a short reference note at the top of the hand-off file (outside the five boxes) for GitHub's separate widgets:
- **Severity / CVSS vector:** Always use the full version prefix `CVSS:3.1/...` (never `CVSS:<score>/...`), computed programmatically rather than by hand.
- **CWE:** Primary CWE identifier matching the root cause.

## Workflow

1. Confirm whether the target repository defines any custom advisory template in `.github/` or `SECURITY.md`; program-specific required fields override defaults.
2. Verify every `file:line` anchor, commit hash, deployed address, and advisory-history distinction directly from the audited source before writing.
3. Compute the CVSS v3.1 base score via script and confirm it aligns with the stated severity tier and program rubric.
4. Write the box-by-box draft (`KOTAK 1` through `KOTAK 5` or `BOX 1` through `BOX 5`, matching the user's language) with clean visual separators so each box's body copies cleanly without extra headers.
5. If a standalone defensive `.patch` file is included, dry-run `git apply --check` against the pinned commit.
6. Run pre-delivery checks (below) and attach the finished Markdown file (and `.patch`, if any) to the response. Never submit the GHSA form automatically; leave submission to the user.

## Pre-Delivery Verification Checklist

Verify every item before handing the file to the user:
- [ ] `len(Title) <= 120` verified programmatically.
- [ ] Exactly five separate box payloads (`Title`, `Summary *`, `Details *`, `Proof of concept *`, `Impact *`) with zero duplicate section headings inside each box.
- [ ] CVSS string starts with `CVSS:3.1/` and score matches script output.
- [ ] Zero forbidden self-shrinking phrases (`limits of proof`, `what is not claimed`, `unproven`, `credit is fine`, `to be honest`, `theoretical`, `code-proven only`, `only reachable when`, `advanced feature`, `honest ceiling`).
- [ ] Any `.patch` file passes `git apply --check` on the pinned commit.
- [ ] Payout address uses a clean placeholder unless explicitly provided by the user in-session.
- [ ] Report file (and any patch) attached to the reply; SHA-256 prefix recorded for hand-off integrity.
