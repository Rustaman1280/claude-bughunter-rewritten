---
name: bb_reporting
description: Use before writing any bug bounty report — the pre-submission validation gates, severity and CVSS reasoning, Bugcrowd VRT selection, report structure for HackerOne/Bugcrowd/Intigriti, and evidence capture/redaction hygiene.
---

# Reporting — validation gates, severity, structure, evidence hygiene

## The 7-question gate (all must pass before writing)

1. Can an attacker use this right now, step by step, with what I proved?
2. Is the impact on the program's accepted-impact list?
3. Is the root cause in an in-scope asset?
4. Does it require privileged access an attacker can't realistically get? (Your own test accounts are fine; admin-only preconditions usually kill it.)
5. Is this already known or accepted behavior? Check the program's known-issue list and disclosed reports.
6. Can I prove impact beyond "technically possible"? (Verified state change, data actually read, money actually moved — on my own accounts.)
7. Is this a known-invalid class for this program (self-XSS, missing headers, enumeration alone, scanner output)?

If any answer fails, don't submit — chain it, strengthen it, or drop it. A rejected report costs reputation/Signal; a withheld weak report costs nothing.

## Layer-ordering trap

Before claiming an auth bypass, check which layer answered. A malformed body that trips input validation returns 400 before auth is even reached — that looks like "auth not enforced" but isn't. Re-send a well-formed request so the auth layer is actually exercised, and compare against a valid-credential control.

## Severity reasoning

- Score the highest plausible scenario linked to the root cause, not the narrowest demo — but every step of that scenario must be demonstrated or directly implied by the proof.
- CVSS 3.1: be able to defend each metric (attack vector, complexity, privileges, user interaction, scope, C/I/A). If you can't defend it, lower it — triagers downgrade inflated scores and it hurts credibility.
- Bugcrowd VRT: search for the closest category; when several fit, pick the highest-severity one that still accurately describes the bug. If the VRT default underrates demonstrated impact, request a manual severity override and put the severity-request paragraph first in the body, with the concrete impact evidence.
- Don't over-claim: a Viewer who can read one extra field is not "full account takeover." Precise, defensible severity gets paid faster.

## Report structure (all platforms)

- Title: [Class] + affected object + unauthorized result. One line, no hype.
- Summary: 2–4 sentences — what, where, impact.
- Steps to reproduce: numbered, minimal, copy-pasteable requests with your test-account context (which account, which object IDs). Include the control (nonexistent ID / own-object) results.
- Impact: who is affected, what an attacker gains, preconditions. Chain small issues into one impact story.
- Evidence: sanitized request/response pairs and screenshots (see hygiene below).
- Recommended fix: the specific check/validation that is missing.
- Platform fields: HackerOne (asset, weakness/CWE, CVSS), Bugcrowd (VRT + severity request), Intigriti (type, severity). Submissions often must include test-account emails/IDs — include them where the program asks.

## Evidence hygiene

- Mask in every screenshot/HAR: session cookies, bearer tokens, API keys, passwords, one-time codes.
- Mask other users' PII (names, emails, phones, faces, addresses). Your own test accounts' data can stay visible — it proves the bug without exposing anyone.
- HAR files: strip Cookie/Authorization headers before attaching.
- Pre-submit checklist: title accurate, steps reproducible from a clean session, impact demonstrated (not theoretical), no secrets in attachments, correct asset/weakness selected, duplicates checked against known-issue lists.

## After submission

- Don't post follow-ups unless the triager asks; addenda only for genuinely new evidence (and ask the user first before changing a submitted report).
- If asked for more info, reproduce exactly what they ask and answer with the same rigor — no new claims without proof.
- Track status changes; a bounty decision closes the loop, then clean up test apps/tokens/objects.

---
Adapted from elementalsouls/Claude-BugHunter (CC BY 4.0), rewritten for Muse.
