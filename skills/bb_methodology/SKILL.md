---
name: bb_methodology
description: Use at the start of any bug bounty hunt, when switching targets, or when deciding what to test next. Covers the end-to-end workflow: scope triage, passive recon, threat modeling, test planning, validation discipline, and regression re-testing.
---

# Bug bounty methodology — workflow, recon, and hunt planning

## Ground rules (apply to every hunt)

- Test only in-scope targets, only with the user's own test accounts and stores. Never touch another person's account, store, or data.
- No payload-spray scanners and no automated fuzzing tools — most programs ban them, and permission-logic bugs need two real accounts compared by hand. Use targeted manual and API-script testing at a low request rate.
- Secrets (tokens, passwords, keys, codes) are never written into notes, files, or chat. Record only account roles, object IDs, and results.
- A finding is real only after verification: confirm the state actually changed, and run a nonexistent-ID control so a denial is distinguishable from a missing object.
- Quality over volume. A junk report (N/A, Informative, duplicate) costs reputation and Signal; submit only verified bugs with clear impact and a working proof.

## Phase 0 — Scope triage before anything else

- Read the full program brief first: in-scope assets, out-of-scope classes, safe-harbor terms, reward tiers, required headers, scanner rules, test-account rules.
- Check signup feasibility before creating accounts: phone country support, ID verification gates, Signal/reputation minimums, geo-blocks. A blocked prerequisite stops the hunt before time is wasted.
- Triage recon output for ownership: keyword-matched asset lists are full of same-name strangers. Confirm each asset belongs to the target (certificate, DNS, page content) before testing it.
- Capture a soft-404 baseline: request a junk path on each host and record status + body size. A "finding" identical to the junk control is a catch-all false positive — discard it.

## Phase 1 — Passive recon (no touching the target yet)

- Certificate transparency (crt.sh) and public DNS data for subdomain inventory; prefer passive sources over active enumeration.
- Read the public JS bundles of SPAs: they ship the backend route map, API hosts (including dev/staging variants with weaker auth), and versioned base paths. Harvest route literals and object-ID formats from the bundle text.
- Check for exposed specs and artifacts: OpenAPI/Swagger JSON, source maps, asset manifests, robots.txt, security.txt. A deprecated API version's spec often stays reachable after the live link is removed.
- Inventory API versions (path, header, and subdomain versioning). Old versions frequently keep weaker authorization — diff old vs current behavior.
- Note tech stack fingerprints from headers, error pages, and bundle names; they decide which class-specific checks apply.

## Phase 2 — Threat modeling

- Crown-jewel thinking: what does this product protect (money movement, identity, other users' data, admin functions)? Rank test ideas by impact on that asset.
- Trust-boundary mapping: list every place the app trusts client input (IDs in URLs, role fields, amounts, redirect targets, file types) and every place one tenant/role should be fenced from another.
- Developer empathy: bugs cluster where a feature was added later, where two systems meet (REST vs GraphQL, web vs API, old vs new version), and where a check exists in the UI but maybe not on the server.
- Cluster hunting: when one endpoint misses an authorization check, test its siblings (same resource, other verbs; same pattern, other resources) before moving on — one root cause often repeats.

## Phase 3 — Test planning

- Plan the two accounts first: one privileged, one low-privilege (or two equal tenants for cross-tenant tests). Confirm each test email actually delivers before triggering codes.
- Prefer API-token testing over browser sessions: faster, scriptable, no login switching. Batch any browser work by account.
- For each test, name the expected outcome before sending the request (status, body marker, state change) so the result is binary, not vibes.
- Follow redirects to the end: a 302 is a step in the flow, not the result. Judge the final response.
- After a few identical failures, change approach (different surface, different account, different bug class) instead of repeating the same probe.

## Phase 4 — Validation discipline

- Verify a real change before calling anything a bypass: re-read the object as the victim/owner and confirm the write persisted. A 200 that echoes your input back is not proof.
- Run controls: nonexistent ID, wrong-tenant ID, and own-object ID side by side. If cross-account and nonexistent responses are identical, access control is holding.
- Capture before/after state. If a finding stops reproducing mid-hunt, check whether the target changed (WAF rule, patch, rate limit) before retracting — record the diff, don't silently drop it.
- Keep evidence minimal and redacted: mask cookies, tokens, and other users' PII in screenshots; leave only what proves the bug.

## Phase 5 — Regression hunting (returning to a known target)

- Snapshot the asset and endpoint inventory at the end of each hunt. On return, diff: new subdomains, new routes, new JS bundles, changed auth behavior are the highest-yield re-test surface.
- Re-run the exact denial tests from last time; a previously-clean check that now succeeds is a fresh finding with a clean before/after story.

## Anti-patterns

- Reporting theoretical bugs ("could an attacker…") without a working proof on your own accounts.
- Spraying payloads or wordlists at a target that bans scanners.
- Testing assets you have not confirmed belong to the target.
- Treating a UI-hidden button as a security boundary — or treating a reachable UI control as a bug without checking the server-side result.
- Stopping at the first 200/302 without verifying final state.

---
Adapted from elementalsouls/Claude-BugHunter (CC BY 4.0), rewritten for Muse.
