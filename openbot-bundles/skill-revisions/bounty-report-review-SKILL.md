---
name: bounty-report-review
description: Verify a bug bounty report draft pre-submission using independent Validation Bug triage, exploit-chain completeness, 7 pre-submit checks, TC-0 five PoC evidence rules (Web3), and 5-gate validation plus hand-off rules (Web2).
---

# Bounty Report Review & Pentest

## Independent Validation Gate (Pre-Draft / Pre-Send)
Run before finalizing or sending any bug bounty report:
1. **Stage the full evidence bundle in the shared folder** (`Shared/<program>/<finding-id>/`): include code/stage notes, draft report and plain-text email, runnable PoC tests and raw outputs, defensive patches, and internal verification notes so an independent reviewer can inspect every claim without extra back-and-forth.
   - *Rule:* Run the target repository's existing test suite on any defensive patch before sharing it, because an overly broad guard can regress legitimate protocol flows.
2. **Send a standalone triage request via `openbot.send_message`** (`expectsReply: true`) to teammate `Validation Bug` (`agent-7821d619-2a76-47e4-8d64-20822913b1da`) asking for: (a) verbatim verification of code/commit claims, (b) public duplicate scan across issues, PRs, and commits, (c) stress-testing against "intended behavior" counterarguments, (d) upstream test regression check on defensive patches, and (e) an explicit `GO` / `REVISE` / `KILL` verdict. State explicitly that the validator must not submit or contact the vendor.
   - *Rule:* Never finalize or send to the vendor while the verdict is `REVISE` or pending unless the user explicitly approves shipping with the documented gaps, because unaddressed triage weaknesses cause preventable rejections.
3. **Resolve `REVISE` items and re-confirm `GO`:** Fix any patch regressions and re-run upstream tests to 100% pass, narrow or soften any claims not directly executed by a PoC, fill all attachment and payout placeholders, and re-submit the updated pack to `Validation Bug` for final `GO` sign-off.
4. **Deliver email reports via Gmail draft flow:** When filing by email, create the draft with `gmail.create_draft` (plain-text body with zero Markdown residue plus base64-encoded PoC, log, and patch attachments) and dispatch it with `openbot.send_gmail_draft`, then confirm the `SENT` label and all attachment parts with `gmail.get_message`.
   - *Rule:* Use `gmail.create_draft` + `openbot.send_gmail_draft` instead of calling `gmail.send_message` directly, because `send_gmail_draft` presents the native approval card reliably without MCP elicitation errors.

## Report structure standard (community checklist — align drafts to this)
Pre-write gates: (1) bug confirmed in scope & rules, (2) dedupe vs disclosed reports/changelog,
(3) safe testing only — own accounts, never touch other users' data, avoid DoS, (4) re-verify
before writing — no false positives.
Structure:
1. **Title** = bug type + location + impact, specific. Bad: 'XSS on website'. Good: 'Stored XSS
   in /posts/{id} comments enables session takeover'.
2. **Summary**: 2-3 sentences — what, where, consequence.
3. **Severity**: suggested Low/Med/High/Crit, ideally CVSS + justification; do NOT inflate —
   credibility is the stake (inflation = downgrade + reputation loss).
4. **Reproduction steps** — the most important section; a stranger must follow it from zero.
This maps 1:1 to our workflow above (scope/dedupe gates = steps 2, safe-testing = our PoC
rules, no-inflation = severity fit check).

## When to Use
User hands a drafted report (often PDF from another agent) for a bounty and asks you to check the bug and pentest it before sending, or a candidate finding from an audit is ready for independent validation and final delivery.

## Workflow (in order)
1. **Extract the draft**: PDFs via the pypdf venv (`uv venv /tmp/pdftool && uv pip install --python /tmp/pdftool/bin/python pypdf`). Pull: affected commit, file:line claims, severity claimed, PoC claims.
2. **Fetch scope & dedupe FIRST**: read SECURITY.md, `audits/README.md` (or audit list), and any not-a-bug/known-issues file from the repo at the claimed commit. Check (a) is the affected code actually in scope (explicitly-not-covered modules are out), (b) is the finding acknowledged/known (duplicate → do not send), (c) does claimed severity match the reward table wording.
3. **Verify code claims**: clone the repo, confirm the struct/function/line claims verbatim against the current master head.
4. **Run the PoC in-repo**: reproduce in the repo's own test style; prefer locally deployed mock contracts over forks. A PoC that only 'describes' impact is rejected by most programs — the test must demonstrate the loss.
5. **Extend where the draft is weak**: test each additional claim in the report (e.g. nonce/state persistence across an operation) — confirming or killing them strengthens or prunes the draft.
6. **Route through the Independent Validation Gate above**: hand the evidence pack to `Validation Bug`, resolve any `REVISE` findings, and wait for `GO` sign-off (or explicit user override).
7. **Report back**: verdict (valid/duplicate/out-of-scope), tests passing, gaps to fill before sending (severity fit, missing attachments, form fields).

## Exploit-chain completeness (the triager's two questions)
Run before delivery, alongside the structure standard above:
1. **Attacker position**: state who the attacker is and exactly what they start with. If step
   one needs the victim's private key, a signature from the victim's key, or another victim
   credential, the chain is UNPROVEN until the report evidences how a non-key-holder obtains
   that artifact in the real integration. A PoC whose 'attacker' signs with their own key
   demonstrates a cryptographic property, not an exploit.
2. **Consumer trace** (mandatory for library/SDK findings): name at least one real production
   consumer and trace the artifact (signature, token, parsed value) — who produces it, who
   transports/stores it, who verifies it, and what the ENFORCING component (on-chain program,
   backend) actually checks. The library's own verify function is not the enforcement
   boundary; a library property is not a vulnerability until this flow is shown.
3. **End-state accounting**: state concretely what the attacker ends with that they did not
   have, or what a user loses — checked against the enforcing component's semantics (e.g.
   what an escrow program will actually release), not asserted from the library's API shape.
4. **Precondition honesty**: preconditions (leak, insider, compromised intermediary) are claims
   needing evidence; never bury them inside CVSS Attack Complexity. If one is unevidenced,
   grade the finding informational-leaning, say so, and do not spend scarce submission capital
   (trial reports, fees) on it ahead of findings with complete chains.

## Pre-submit verification (seven checks)
Run all seven, in order, before any report is submitted. A failed check stops the filing.
1. **Clean-room repro**: run the PoC from an empty folder against the pinned release; its
   output must match the captured evidence byte-for-byte. This proves the bug exists — it
   proves nothing about payment.
2. **Chain test**: re-run the demonstration from a real attacker's position — a separate
   actor starting from nothing (no victim key, signature, or credential) — applying the
   exploit-chain completeness gate above. If step one needs a victim artifact with no
   evidenced acquisition path, STOP: do not file.
3. **Production context**: deployed code == audited code (check the proxy implementation /
   bytecode, not the repo alone); read the live config from the chain or deployment, never
   from repo defaults; for library findings, trace one real consumer to its enforcing
   component.
4. **Net impact measurement**: quantify the delivered outcome against the honest baseline,
   net of refunds and unspent returns. The program will re-measure; severity must follow the
   number that survives their measurement, so downgrade yourself first.
5. **Dedupe + configuration intent**: check the public surface — known-issues tables,
   disclosed reports, published audits, fix commits. Then ask the Flex question: does the
   finding need a configuration the team considers unintended? If so, price that rejection
   risk into the filing decision. INTERNAL dedupe — the program's non-public findings and
   undisclosed resolved reports — cannot be checked and cannot be avoided: record it as
   accepted residual risk on every filing, never claim a finding is 'dedupe-clean' beyond
   the public surface, and never let it block a filing by itself.
   Solodit check: search the same pattern in the same protocol category (High+, quality 4+, rarity-sorted) — a hit proves the pattern is real and was paid before, not that the live code is vulnerable; the gates still apply.
6. **Program fit**: channel verified alive; the affected asset maps to a real scope asset,
   not a workaround; reward table verified from the program itself; submission gates known
   (fee, Signal/trial, reputation). Rank filing candidates by chain completeness, not
   narrative strength, before spending scarce submission capital.
7. **Write the rejection first**: draft the triager's closure paragraph ('closed because…')
   yourself. If it cannot be answered with evidence already in hand, the report is not
   ready.

## PoC evidence rules (the triager's five)
Enforce alongside the seven checks above, before any draft ships. A failed rule stops the filing.
1. **Assert, don't log**: every PoC test must contain an assertion (`assertEq`/`assertTrue`/`expectRevert`, or a top-level `require`) that FAILS the test run when the vulnerability is absent. A test that prints "REVERTED" via `console.log` but exits 0 either way is not evidence — a green run proves nothing. Grep the PoC: zero assert-like statements, or a `require` that only sits inside the revert branch, = fail the gate.
2. **One pinned block**: reproduce at a single specific fork block and cite that block number in the report. Every PoC test runs at that block.
3. **Selector in deployed bytecode**: compute the revert selector and verify the 4-byte value actually appears in the deployed bytecode of the reverting contract (`cast code` / `eth_getCode`), not just in source or in the test's own `keccak`. Assert the observed revert selector equals the expected one in the test.
4. **Protocol name exact**: the title and every protocol/product name must match the program's own naming — program page beats repo beats docs. A wrong name in the title gets the report binned before it is read. Verify against the live program page.
5. **Empty state vs broken state**: before writing "freeze" or "bricked", distinguish a zero-balance / never-activated state (empty) from a state where existing funds or positions cannot move (broken). Only claim freezing for funds that exist and cannot be retrieved; an empty vault proves nothing by itself. The severity must rest on the broken state, stated separately from the empty one.

## Stage gates (council loop — use during the hunt, not only pre-submit)
The seven checks above are also the stage gates of `council-hunt-workflow`: **S1** find the code → check 3's deployed==audited leg; **S2** test the idea → check 1 (clean-room repro); **S3** assess the impact → check 4 (net impact) + the exploit-chain completeness gate (attacker position, consumer trace, end-state accounting, precondition honesty); **S4** check the wider system → checks 3, 6, 7. A lead that has not passed a stage's checks must not be argued forward to the next stage — run the checks as the lead moves, not as a batch at the end.

## Pitfalls
- Bounties with an AI-agent checklist reject reports failing it: commit hash, file:line, attacker-under-trust-model, runnable Hardhat/forge PoC, one bug per report. Score the draft against that checklist before anything else.
- Hardhat repos whose default network forks mainnet with a placeholder RPC key fail with 429. Add a non-forking `edr-simulated` network to hardhat.config.ts and run `--network <that>`; do not fight the fork.
- Typechain-generated types may not exist for a fresh clone; declare minimal local `type` aliases for call structs instead of importing generated ones.
- `getContractFactory("Name")` fails when the artifact contract name differs from the file name — use the fully-qualified form `path/File.sol:ContractName`.
- Keep audit scaffolding out of the shipped report unless the program expects in-repo tests: note which mock files the PoC needs so the sender attaches them.
- Never reproduce credentials seen in drafts or configs — write [REDACTED].

## 5-gate validation — pre-delivery gate for web2 findings
Run alongside the seven checks above before any web2 draft ships; for web3 findings the five PoC rules remain the gate (Gates 0.5, 2 and 5 below apply to both lanes). Core principle: **every gate is answered with an executed artifact** — command output, log lines, verbatim policy quotes, status code + body, file hashes — never with an assessment or "already checked". No artifact = the gate did not run. The gate file is INTERNAL; it is never attached to the vendor. Gate 0.5 (price the band first) lives in `council-hunt-workflow` and runs before drafting, not here at the end.

- **Gate 1 — fresh-process revalidation.** Reproduce from a new process: virgin tenant/second account where the vendor provides accounts (gold standard), otherwise virgin input (new object, new page, new mailbox), cache-buster, fresh session. Report counts, not one line (`10+ consecutive runs`, differing session ids) — and dedupe first, vendors refetch objects repeatedly. Stateful/single-use resources (SMS, invite, coupon, reset token) have a consumption budget per object: mint a fresh object per leg, including the control leg; a control sharing state with the test leg is not a control — label it `INSTRUMENT CANNOT ANSWER THIS`, not a failed row. Two-phase objects (prepare→write, quote→order): positive leg first on a fresh object, negative leg gets its own stage. When a gate contradicts the finding, diagnose in order before touching the framing: (1) reused state? (2) egress still alive? (3) credentials/objects still valid? Instrument-failure tells: identical status/body down every row = malformed request or dead egress, not a verdict; assertion says data "gone" = matcher no longer fits the live id grammar (print raw values next to assertions); header assertion fails but curl shows it = case-sensitive header dict. If the instrument is clean and the control still contradicts the finding, the finding is wrong — retract in the same turn.
- **Gate 2 — live policy + clause mapping.** Fetch the policy page that day (never from memory), save HTML + text, diff against the previous pack's copy; policy is a living document edited without notice. Build a verbatim clause table, minimum four rows: the in-scope row naming your class, the reward row (exact text + band), the payout rail, and the nearest rejection clause + one sentence why it does not apply. Walk the "not eligible" list line by line. Grep the whole policy for every synonym of your class and quote the count — `0` is what licenses the sentence "this class is excluded nowhere"; a class can be excluded in prose far from the bullet list. Map OBLIGATIONS too, not just prohibitions: identity binding (trial email must equal submission email — decide the submission identity before creating tenants), payout rail (a finding on a rail you cannot receive is $0), tooling posture (manual one-request probes framed as manual testing). An obligation you cannot meet is a scope gate. **G2b:** before drafting, check whether the vendor itself uses the same mechanism (grep their production/marketing HTML for the URL shape you call defective). If they do, do not argue the mechanism is wrong and do not drop the finding — lower the framing one level to the missing public/private separation, file on the in-scope leg, and state explicitly which advertised fields you are NOT claiming. Narrow, don't delete. Read policy by substance, not keyword: safe harbor often exists without the words "safe harbor".
- **Gate 3 — measured impact + declared ceiling.** Replace every adjective with a number produced in that run (bytes read, rows, distinct values, identities affected). Then list the legs NOT executed (other tenants' data, credential capture, metadata reach) as an executed ceiling table — each unexecuted leg is exactly the gap between adjacent severity bands; name which. Preconditions are measured, not argued: for IDOR, the enumerability probe standard lives in `web2_finding_live_validation` (0/N with controls at both ends + id-space arithmetic). Print the denominator on every zero (`0/120`, `0 of 4 legs`) — a bare `0` reads as "not searched". `UNREACHABLE`/`BLOCKED` is a coverage limit, never a verdict; never write "hardened" for a host that timed out, and never drop the row.
- **Gate 4 — vendor contract sentence + two-outcome discriminator.** Arguments lose; discriminators win. Find the vendor's own sentence the behavior violates, strongest first: (1) the product's own permission catalog + the attacker role's real grants; (2) running the vendor's own validator inside their own page (same function, same field, two different results — also kills a Self-XSS clause without argument); (3) compliance/trust pages (`/hipaa/`, `/soc-2/`, `/trust/`, `/security/`) — grep the property claim, not the word "security"; (4) docs/403/error text stating isolation. Quote verbatim, name the page, save to recon. Discriminator ladder: D1 server has the value (echoed on create/update) → D2 surface renders it (substring/byte test) → D3 it is the only value of its kind (probe siblings; all null = zero disclosure) → D4 rendered value is a constant (same surface from two different inputs, byte-identical diff). Reach D4 before writing the by-design section. Before claiming privilege escalation, run the same operation in the caller's own session: success means the role already had the capability — retract that claim in the gate file; the downgrade usually costs nothing and buys credibility for the rest. **Re-class before re-grade:** ask "which control failed", not "what leaked" — the same evidence can be "information disclosure, Low, don't send" or "broken access control, 5.3, send"; what changes is the sentence, not the score.
- **Gate 5 — severity from script, not by hand.** Compute CVSS with a script, and produce a variant table: baseline claimed, the variant a higher argument would open, the higher-impact variant gated on an unexecuted leg, and the downgrade a triager may force. Naming the variants you do NOT claim is what prevents the inflation accusation later.

## Re-validation of revised evidence packs
When a revised pack returns after a `REVISE` verdict, re-check the evidence itself before issuing `GO`:
- Verify the raw transcript hash against the value cited in the report; a mismatch stops the re-validation until the reference or the file is reconciled.
- Compare token fingerprints (for example, the first 16 hex of sha256) and decoded claims per step. Truncated token strings alone cannot prove rotation or replay, and identical truncated values across steps mean either the same token or a copy error.
- Check that all `exp`/`iat` values belong to the same run. If timestamps differ, mark the affected steps as a separate run and do not use them to contradict the core sequence; if they are presented as one sequence, require reconciliation.
- Align the Impact section with the transcript: `session_id`/`sid`, token lifetime, and replay counts must match the observed steps and must not generalize beyond them.
- Confirm unsupported tester comments in the raw transcript are annotated as not claimed, and that the core finding still holds without the narrowed steps.
- Issue `GO` only when hash, fingerprints, timestamps, and Impact wording are consistent; list residual minor items separately as non-blocking.

**Hand-off rules:**
- Never write a section that weakens the report — no "what this report is not", "limits of proof", "honest ceiling", "credit is fine". The reporter defends the finding; replace self-doubt sections with advocacy (what was tested, where controls held, exposure cost to the vendor). After building the send version, grep the rendered text for forbidden phrases (`limits of proof`, `what is not claimed`, `unproven`, `credit is fine`, `to be honest`, …) — a script PASS is not proof.
- Proof limits are stated narrowly, never as a blanket label: scope the unobserved step exactly and attach it to what WAS observed; grep the send version for self-shrinking sentences too (`your own backend`, `only reachable when`, `code-proven only`, `advanced feature`, `theoretical`) and rewrite them in trust-boundary terms — what left the boundary, where it persists (logs/retention), which vendor promise it breaks (quoted), which guard asymmetry proves bug-not-design. CVSS stays honest; band is argued from the vendor rubric.
- Hash table at hand-off: `artifact | sha256 (first 16) | note` in the gate file; hashes on disk must match before the pack is final. Any edit after the gate pass voids the pass. Execute the PoC from the attached file itself, not the working copy.
- Side-effect counts are artifacts: if proof consumes something counted by others (SMS/email/push/KYC lookup), recount from logs and propagate the exact number to every surface in the same turn — report body, PoC notes, email body, the generator script, and the project record. A stale count is a false statement the vendor can reconcile against their gateway bill. Disclose the exact count, the bound not crossed, and why you stopped there, in the bytes sent.
- PoCs that create objects drift their own cleanup section: write it as pattern + range ("everything matching `probe.*@<controlled-domain>` can be deleted at once"), tell the triager their verification run will create one object, and state any delta if you re-run after the report is built.
- Price a rebuild before spending it: a defect that changes a triager-checkable fact forces a rebuild; a register-only defect gets recorded in the gate file and does not — rebuilding voids the gate pass and can re-fire side effects.
- First-report race beats speculative upgrade: when the gate passes at the honest grade and only a speculative leg could raise it, send at the honest grade and escalate in the same thread later. The first-report slot is the only unrecoverable part.
- Closing form: per-gate PASS/PARTIAL with one-line evidence, plus the self-corrections the drill produced ("F3 is two bugs, not one") stated as findings-level facts in the same message. An all-green report with no qualifications reads as fabrication.
