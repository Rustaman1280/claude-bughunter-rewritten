---
name: bb_hacktivity_patterns
description: Use when planning a hunt or stuck on a target — proven discovery methods, test patterns, and chaining tricks distilled from HackerOne disclosed reports (hacktivity), organized by vuln class, plus report-writing patterns that got High/Critical accepted.
---

# Hacktivity patterns — methods that paid, distilled from disclosed reports

Pick the section matching the target's surface; run patterns with your own two test accounts; verify real state change + nonexistent-ID controls; never spray scanners. Examples are anonymized one-liners from public disclosed reports.

## Broken access control / IDOR

- **Two-account replay.** Capture A's request for a private object; replay with B's session (B's own ID as control). Test every ID carrier: URL, JSON body, GraphQL node, export/download. A disclosed payments report ($10k) added the attacker as secondary user to any business account by swapping the account ID in the add-user POST.
- **The ID-leak hunt.** A random UUID is only an IDOR if obtainable — hunt the leak first (list/search/autocomplete/export, share links, errors, cached pages, JWT claims, notification emails), then replay across the boundary. One disclosed report harvested private form UUIDs from archived URLs and queried them via GraphQL.
- **Search/filter endpoints as IDOR.** Test list/search/filter params with foreign org/tenant IDs, not just direct reads. A disclosed Critical used a JSON search endpoint whose `organization_id` filter returned other orgs' private records — filters are often authorized per-page, not per-row.
- **Sibling-interface diffing.** When REST checks ownership, test the same object via GraphQL mutations, bulk endpoints, v1/mobile APIs, exports. A disclosed GraphQL mutation deleted other users' licenses by swapping user ID while REST was protected. Authz is re-implemented per interface; one always lags.
- **Write-side IDOR on "act on behalf" flows.** Ordering/booking/purchasing endpoints taking a user/account identifier — swap it. A disclosed report placed orders as other users via the checkout user ID. State-changing impact outranks read-only.
- **Regression after fixes.** Retest fixed bugs with encoding/case/whitespace variants. A disclosed Shopify report bypassed a fixed login throttle with a trailing space — the limiter keyed on the raw string, the DB normalized it. Fixes are the least-reviewed code.

## Privilege escalation

- **Role claim vs resource binding.** Check the server binds a token's role to the specific tenant/resource in the body. A disclosed GraphQL mutation checked "admin somewhere," not "admin of this supplierId" — an admin-of-own-tenant token escalated the attacker in the victim tenant.
- **Mass assignment from the GET response.** Read the object, harvest attribute names (incl. `role`, `is_admin`, `status`, `email`), add them to the update. A disclosed report found `is_admin` leaked in a members listing and wrote it back; a bound `email` chains to ATO via reset. The response is the schema.
- **Direct-URL / hidden-feature access.** As the low role, open admin-only URLs and call the API — UI hiding isn't enforcement. A disclosed Shopify Partners report created referrals without permission via the direct creation URL.
- **Import/restore role smuggling.** Backup import, template clone, config restore carrying role objects — craft the file with a privileged role. A disclosed Critical restored teams from backup and attached site-wide roles import never filtered.

## Auth & OAuth / OIDC

- **redirect_uri shape-matching.** Validators accepting a URL shape (prefix/wildcard) instead of exact match — append `next_url`-style params inside the allowed shape. The classic disclosed Uber chain: wildcard redirect_uri → `next_url` → Referer-based logout redirect → token to attacker. Each hop is a "low" redirect; chained, one-click ATO.
- **Open redirect as transport primitive.** Any open redirect on a trusted origin + an OAuth flow trusting that origin = code/token theft. A 2026 disclosed report stole auth codes via a sibling-subdomain redirect. Converts a $50 redirect into ATO.
- **Unauthenticated dynamic client registration.** Registration endpoints issuing privileged scopes without auth/ownership proof. A disclosed Critical registered an arbitrary OAuth client unauthenticated; victims saw a genuine consent screen on the real domain. New integration surfaces (MCP/agent APIs) ship this first.
- **Implicit flow + unverified redirect URIs.** Servers honoring implicit grant and self-registered redirects (loopback, custom schemes, wildcards) deliver victim tokens in the fragment — no code exchange needed.
- **Auth-transition mapping.** Walk reset, email change, OAuth link, session mint: token predictability, Referer leakage, host-header poisoning, no-expiry/reuse. Disclosed ATOs repeatedly come from reset tokens leaking via Referer or never expiring.

## Business logic & race conditions

- **Limit-once race (TOCTOU).** Any "use once/limited" feature (coupon, gift card, referral, fee discount, faucet): fire N identical requests concurrently; ≥2 successes = bug. Disclosed reports double-spent credits because the counter incremented after the charge, not atomically.
- **Synchronized arrival.** HTTP/2 single-packet or parallel execution lands requests in one processing window. A disclosed email-verification race (GitLab CVE-2022-4037) and a promo-code race (two tabs, simultaneous Pay) needed tight timing; naive bursts get serialized.
- **Negative / edge-value math.** Negative quantities, zero, huge values, decimal precision in prices/distances/discounts. Disclosed reports manipulated fares with negative distance and stacked discounts past 100%.
- **Coupon stacking.** Mutually exclusive promos applied together — sequentially, in one multi-coupon body, or raced. Validators often check each coupon independently instead of enforcing exclusivity. Dollars per execution.
- **Workflow step-skipping & state-machine abuse.** Jump to the final step (checkout, verification, payout); replay provider callbacks; refund+capture races. Disclosed reports withdrew funds without deduction by tampering with in-flight payment state. The state machine trusts state it should recompute.

## API / GraphQL

- **Field-level authorization gaps.** Query sensitive fields (emails, recovery data, 2FA flags) via direct node queries. A disclosed $20k report enumerated all users' PII through a GraphQL `User` type shipped without field-level authz.
- **Introspection → mutation inventory.** Introspection (often intentionally on) lists mutations; test each for authz with low-privilege/no auth. A disclosed auth bypass invoked an unauthenticated `createAdminUser` mutation found this way.
- **New-feature mutation without the decorator.** Fresh endpoints (AI features, beta flags) often miss the authz decorator. A disclosed pre-release LLM-conversation delete mutation let any user destroy any conversation. Hunt what's new.
- **Cost/limit logic errors.** Negative `first:`/limit values, alias batching, depth tricks vs cost-based limiters. A disclosed Shopify report refilled its cost bucket with negative-cost queries. Note: pure-DoS impact is often ineligible — chain to data access or don't report.

## SSRF

- **Server-side renderers are SSRF primitives.** Screenshot services, PDF generators, unfurlers, import-from-URL — steer them with your own hosted page toward internal services. A disclosed Shopify Exchange screenshot SSRF reached cloud metadata and chained to container root ($25k).
- **URL-typed API/GraphQL arguments.** Any field the server dereferences — test scheme/host allowlists with your own listener first. A disclosed GraphQL `source` argument fed a server-side HTTP client with no allowlist.
- **Template injection into render pipelines.** User-controlled HTML rendered server-side (analytics PDFs, email templates) can embed internal URLs. A disclosed $25k report embedded a metadata URL in a PDF-rendered template; the response reflected in the output.

## SaaS token scope / permission bypass (Shopify-style)

- **Scope matrix diffing.** Create narrowest-scope tokens; call every sibling family (REST + GraphQL, read + write) and record which enforce scope. Our Shopify finding: a `read_products`-only token could read/create/update/delete shop metafields (REST + GraphQL `metafieldsSet`/`metafieldsDelete`) while resource-level metafields were enforced — platform-level resources lack the owner-resource check.
- **Read scope that writes.** Read-only tokens attempted against create/update/delete on same and adjacent resources, alternate verbs, bulk endpoints. Scope enforcement is per-endpoint; write paths get added later.
- **OAuth token → session minting.** Integration tokens accepted by endpoints that mint full web sessions or change account settings. A disclosed report turned an integration token into a full session. The least-privileged principal should never become the most-privileged.

## Report-writing patterns that got accepted

- **Answer the triager's four questions up front**: in scope (exact asset as the program lists it), reproducible (numbered steps + roles), impact (concrete attacker gain), new (why not the known duplicate). Reports that force questions stall or close.
- **Prove state change, not just a 200.** Before/after as the victim account (object created, role changed, balance moved) + nonexistent-ID control. A status code alone reads as theoretical and scores nothing under PoC-based severity.
- **Lead with the money sentence.** One line of end impact ("attacker adds themselves as secondary user to any business account → full login access"), then mechanism. Disclosed High/Critical reports open with business consequence.
- **Defend the CVSS choices.** Justify each metric (why PR:L not PR:N, why scope changed) instead of pasting a calculator result. Undefended scores get downgraded.
- **Never assert undemonstrated impact.** On HackerOne a reproducible bug with merely asserted impact can still close N/A (−5 reputation). Demonstrate the chain end-to-end on your own accounts, or report the smaller proven thing.

---
Distilled from public HackerOne disclosed reports (hacktivity), rewritten for Muse.
