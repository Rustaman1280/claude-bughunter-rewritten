# claude-bughunter-rewritten

Sanitized, rewritten bug-bounty hunting skills for Muse — adapted from [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) (content licensed CC BY 4.0; code MIT). The 85 source skill files were fetched as text, scanned, stripped of executable/scanner-spray/exfiltration content, and distilled into 11 concise skills aligned with a strict own-accounts-only, no-scanner-spray, verified-findings-only methodology.

## Source

- Repository: https://github.com/elementalsouls/Claude-BugHunter
- Content: 85 Claude Code skill files (SKILL.md) covering bug-hunting methodology across ~24 vulnerability classes, plus reporting guidance.
- Licenses: code MIT; content CC BY 4.0 (per the source repo's LICENSE and LICENSE-CONTENT).

## What was done

All 85 SKILL.md files were fetched as text via the GitHub API (read-only GETs). No script, installer, or CLI from the repo was executed. The material was then **rewritten and consolidated** into 11 Muse custom skills under `~/workspace/custom-skills/`, distilled in our own words and aligned with rustam's standing hunt rules:

- Test only in-scope targets, only with own test accounts/stores.
- No payload-spray scanners; targeted manual/API-script testing at low request rates.
- Verify real state change + nonexistent-ID controls before calling anything a bypass.
- Quality verified reports only (protect Signal/reputation).
- Secrets never recorded anywhere.

## What was stripped (categories found by scan, with hit counts across the 85 files)

| Category | Hits | Treatment |
|---|---|---|
| Shell command blocks meant to be executed | 518 | Removed; methodology kept as prose checklists |
| Scanner-spray / brute-force tooling encouragement (nuclei, ffuf, hydra, sqlmap runs, password spraying, credential stuffing) | 156 | Removed; replaced with targeted manual/API-script testing |
| Download-and-run / package installs (curl\|bash, pip/apt/brew installs) | 104 | Removed entirely |
| DoS / flooding techniques | 47 | Removed; replaced with "note the missing limit, don't exploit at scale" |
| Exfiltration callbacks (webhook.site, interactsh, collaborator-style OOB endpoints) | 43 | Removed; OOB proof reframed to "your own listener, your own planted marker" |
| Red-team scope creep (C2, persistence, lateral movement, phishing kits) | 27 | Removed; out of bug-bounty scope |
| Installing remote tools (git clone + run, docker pull/run) | 23 | Removed |
| Prompt-injection-style instruction text | 16 | Removed (the LLM-testing skill keeps injection as a *test technique against in-scope AI features*, not as instructions to the agent) |
| Credential harvesting (mimikatz, LSASS, secretsdump, hash dumps) | 4 | Removed; replaced with "report exposed credentials, never use them" |

## Excluded source skills (not carried over)

- `apk-redteam-pipeline`, `ios-redteam-pipeline` — mobile red-team tooling pipelines (Frida instrumentation etc.); out of our hunt scope.
- `offensive-osint`, `osint-methodology` — red-team OSINT/operator tradecraft.
- `meme-coin-audit`, `web3-audit` — crypto/token auditing; not rustam's lane.
- `security-arsenal` — raw payload dumps; the useful methodology was distilled into the class skills instead.
- `hunt-dispatch`, `bb-local-toolkit` — Claude Code harness plumbing (skill loaders, local tool paths); not applicable to Muse.

## Resulting skills

| Skill | Covers |
|---|---|
| `bb_methodology` | End-to-end workflow: scope triage, passive recon, threat modeling, test planning, validation discipline, regression hunting |
| `bb_access_control` | IDOR/BOLA, privilege escalation, cross-tenant access, role/scope enforcement, mass assignment |
| `bb_auth_oauth` | Password reset, MFA, sessions, OAuth/OIDC, JWT, SAML, rate-limit classification, ATO chains |
| `bb_business_logic` | Price/quantity tampering, coupons, workflow skipping, race conditions, idempotency, fintech money movement |
| `bb_api_testing` | REST misconfig, GraphQL, gRPC, WebSocket, shadow/zombie APIs, SPA backend discovery |
| `bb_injection` | SQLi/NoSQLi, SSRF, LFI/traversal, XXE, deserialization, SSTI/RCE, LDAP/XPath, smuggling, file upload |
| `bb_client_side` | XSS, HTML injection, CORS, CSRF, clickjacking, host header, cache poisoning/deception, open redirect, DOM issues |
| `bb_cloud_infra` | Cloud storage/IAM, K8s/Docker, CI/CD, VPN/appliance fingerprinting, framework checks, TLS/DNS, supply-chain recon |
| `bb_reporting` | 7-question validation gate, severity/CVSS, Bugcrowd VRT, report structure, evidence hygiene |
| `bb_ai_llm` | Prompt injection (direct/indirect), tool-use abuse, exfiltration channels, RAG/vector weaknesses, agentic authorization |
| `bb_hacktivity_patterns` | Proven discovery methods, test patterns, and chaining tricks distilled from public HackerOne disclosed reports (hacktivity), plus report-writing patterns |

The 10 Claude-BugHunter-derived skills carry the footer: "Adapted from elementalsouls/Claude-BugHunter (CC BY 4.0), rewritten for Muse." `bb_hacktivity_patterns` carries: "Distilled from public HackerOne disclosed reports (hacktivity), rewritten for Muse."

## Publication

The rewritten set is published at https://github.com/Rustaman1280/claude-bughunter-rewritten with attribution to elementalsouls/Claude-BugHunter and the CC BY 4.0 / MIT notices.
