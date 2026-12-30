---
name: web2-finding-live-validation
description: Re-validate a web2 candidate finding live in the browser before presenting it as confirmed, including enumerability probes and clear step packs for runs the user executes himself.
---

# Web2 Finding Live Validation

## Re-validate before you present

- Treat every web2 candidate from recon as unconfirmed until a live browser run reproduces it.

- Run the live re-validation before you present the candidate to the user, not after the user asks for it.

- Present only the findings that survive the live run as confirmed and keep the rest as killed or unclear with the reason each one failed.

- Never present a count of confirmed findings that includes candidates you have not re-validated.

## Check the rendered state, not the fetched text

- Open the exact page in the live browser and wait for its JavaScript render to settle before you judge what it shows.

- Read banners, empty states, counts and filters from the rendered page, because a text fetch can drop a banner or return a stale render.

- Confirm the URL parameter the page actually uses by changing it in the live browser and watching the result change.

- Confirm you are on the page the finding claims, because a similar page can show different data under the same label.

- Repeat an intermittent observation at least three times before you call it confirmed, and record each observation separately.

- For access-control candidates (BAC/IDOR), a 200 response is not confirmation, so verify the action actually took effect (refresh and check the victim's object or state changed) and replay with the attacker's own session, not the victim's. See the BAC/IDOR two-account replay entry in `~/workspace/learning/pattern-library.md` §E.

## Label what is still unvalidated

- Mark a candidate as candidate until the live run reproduces it, and say which live run confirmed it.

- Say plainly when a finding rests on fetched text alone and has not yet had a live browser run.

- Keep a killed candidate in the record with the live evidence that killed it, so a later run does not re-present it as new.

## Guide a run the user executes himself

- Write the steps when the confirmation needs the user's account, browser, wallet, or machine, and treat the step pack as part of the validation rather than a summary of it.

- Put one action in each numbered step, with the exact menu, button, field, or command name and where it sits on the screen, because a compressed line that bundles seeding, tokens, and controls forces the user to ask how to run it.

- State the expected result after each step and exactly what to send back, such as a status code, a named ID, or a screenshot, so the user can tell a pass from a dead end without guessing.

- Name every account, store, token, and email by the label the user sees, and separate lookalike values by name, such as access token against client id, client secret, and refresh token, because a bare label like token A or the third email does not identify which value to use.

- For a script the user runs locally, say where it runs, such as the terminal on his computer rather than the browser console, give the exact folder change and a check that the file is there before the run command, and state plainly what to edit in the script or that nothing needs editing.

- Give local commands as one copy and paste block in run order, including how secrets enter through the environment without entering chat, and name the output file to send back and the stop condition that ends the run.

- Verify the element you name exists in the live page, the product docs, or the user screenshot before you send him looking for it, and when you cannot verify it, say so and ask for a screenshot of the current screen instead of guessing a menu path.

- When the user sends a screenshot, anchor the next step to elements visible in it, give one small step, and wait for his result before the next step rather than reissuing the whole list.

- Track what the user has already done in the run and do not flip the setup path midway without naming the change, because he may already have acted on the earlier path.

## Enumerability probe + ceiling (0xkonde, adopted 2026-12-12)

For IDOR/BOLA leads, the precondition that holds the finding below High is usually "the victim's ID cannot be obtained". Measure it and do not argue it - "IDs are unguessable" reads to a triager as an excuse and gets discounted.

- **Probe:** fire N ≥ 100 random IDs in the observed grammar, unauthenticated. Report `0/N` resolved plus the id-space arithmetic (e.g. `62^21 ≈ 4.4×10^37`, ~126 bits) - that turns Attack Complexity from an excuse into a result.

- **Controls at BOTH ends of the batch:** a positive control (your own object's path → 200) must pass before AND after the batch, because a dead endpoint also produces `0/N`, and without both controls the zero is unquotable.

- **Bulk-source ceiling:** enumerate every channel that could hand out IDs in bulk - list/search endpoints (scoped to caller or not?), candidate query parameters, public indexes, public share/card pages - and give each an executed verdict. Four failed legs beat the sentence "not enumerable".

- **Denominator on every zero:** `0/120`, `0 of 4 legs`. A bare `0` reads as "not searched".

- **Ceiling is an executed table, not a sentence:** list the legs NOT executed (other tenants' data, credential capture, metadata reach) with a measured row per leg, and each unexecuted leg is exactly the gap between adjacent severity bands - name which.

- `UNREACHABLE` (firewalled host, maintenance page) is a coverage limit, never a verdict: label it, state the prerequisite in one line, never write "hardened" and never drop the row from the table.

Full pre-delivery context: the 5-gate validation in `bounty-report-review` (Gate 3 ceiling, Gate 4 vendor-contract sentence + D1 to D4 discriminator ladder, Gate 1 fresh-process revalidation). Proof levels L0 to L4 and Gate 0.5 band-pricing live in `council-hunt-workflow`.

## Available connectors

- Use installed OpenBot MCP servers, browser tools, and local skills (`list_local_skills`) before requesting new connections.

## Alternatives for better results

- Split a batch of candidates into majors first and minors later, so a stale first pass cannot inflate the whole batch.
