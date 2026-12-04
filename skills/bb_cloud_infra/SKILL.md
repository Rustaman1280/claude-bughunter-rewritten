---
name: bb_cloud_infra
description: Use when the target surface is cloud or infrastructure — cloud IAM and storage misconfiguration, Kubernetes/Docker exposure, CI/CD pipeline flaws, VPN/appliance and enterprise product fingerprinting, framework-specific checks (Spring, Laravel, Next.js, Node, ASP.NET), TLS/DNS hygiene, and supply-chain recon.
---

# Cloud, infrastructure, and framework-specific testing

Scope discipline is everything here: cloud and appliance surfaces are often shared or third-party operated. Confirm the asset is in scope and belongs to the target before any probe, keep probes read-only and minimal, and never use found credentials to log in — report exposed credentials per program rules instead.

## Cloud storage & IAM misconfiguration

- Public buckets (S3/GCS/Azure Blob): anonymous list/read on buckets that hold non-public data; permissive policies allowing public write. Confirm ownership before reporting — bucket names collide across companies.
- Firebase/Realtime Database open rules; public Lambda function URLs; public RDS snapshots; exposed admin panels.
- Credentials in JS bundles and mobile apps: identify the credential type, validate read-only what it is (identity echo: whoami-style calls against your own found key only where program rules allow validation), and report exposure with minimal proof. Do not use found keys to access data.
- IAM privilege analysis (when a program provides test cloud accounts): enumerate own permissions, test role-assumption chains within the provided account, check for wildcard policies on test resources.
- Metadata services via SSRF belong to bb_injection; here, note which cloud the target runs on to shape that testing.

## Kubernetes & Docker

- Anonymous API access, kubelet endpoints, etcd exposure, dashboard skip-login — fingerprint with a single benign request (e.g., /version) and stop at proof of unauthenticated reachability.
- RBAC misconfig in provided test clusters: check own permissions with access-review style queries before attempting anything.
- Container escape and node-credential topics are red-team territory: out of scope for typical bug bounty programs unless explicitly included.

## CI/CD pipelines

- GitHub Actions: pull_request_target workflows that check out PR code, untrusted input (issue/PR titles) interpolated into shell steps, self-hosted runner exposure, OIDC trust policies scoped too broadly (any repo/branch can assume the role).
- Jenkins: version fingerprint via headers, script console reachability, known file-read CVEs — detection-level probes only (a login page means not anon-accessible; don't report it).
- GitLab CI runner registration tokens, Terraform state files with secrets in public repos.
- Proof gate: demonstrate the injection point with a harmless marker in your own fork/test repo, not by executing code in the target's pipeline.

## Enterprise appliances & products (fingerprint-first)

- VPN/remote-access (Cisco ASA, FortiGate, NetScaler, GlobalProtect, Ivanti, SonicWall, F5): identify vendor + version from cookies, headers, and login-page markers; map to known CVE classes; many programs accept only detection-level evidence.
- VMware vCenter: build-info endpoints disclose exact patch levels; several historical unauth chains exist — probe endpoint existence (status-code differentials), never execute file uploads without explicit scope permission.
- SharePoint on-prem: anonymous endpoint enumeration, version disclosure, legacy SOAP auth endpoints, NTLM Type-2 challenges leaking AD forest/computer names.
- Identity fabrics (Okta, Entra ID, M365): tenant discovery via CNAMEs and login redirects; user-enumeration differentials are usually Informational; password spraying is out of scope — do not do it.

## Framework-specific quick checks

- Spring Boot: Actuator endpoints (env, heapdump, mappings, loggers) exposed unauthenticated; SpEL injection; H2 console. Heap dumps contain secrets — report exposure, don't mine them.
- Laravel: debug mode (Whoops/Ignition error pages leaking env), Telescope/Horizon dashboards, signed-URL tampering, mass assignment via Eloquent.
- Next.js: Server Actions callable without auth (action IDs in bundles), middleware auth bypass via static-asset paths, image-optimization SSRF, source-map exposure, RSC payload leakage.
- Node/Express: prototype pollution chains, trust-proxy misconfiguration (spoofed X-Forwarded-For trusted for rate limits/IP allowlists), template SSTI (EJS/Pug/Handlebars).
- ASP.NET: ViewState MAC/encryption posture, trace/elmah endpoints, customErrors disclosure.
- Node/PHP/Python deserialization and SSTI details live in bb_injection.

## TLS, DNS, and email hygiene

- Missing HSTS on login/api subdomains, TLS 1.0/1.1 still negotiable, expired/weak certs, mTLS bypass shapes.
- SPF/DKIM/DMARC gaps (email spoofing), dangling CNAMEs (subdomain takeover candidates — verify the target service is actually unclaimed and in scope before any claim; many programs want the dangling record reported, not claimed).
- Most of these are Info/Low alone; they matter chained (takeover → OAuth redirect theft, spoofing → reset phishing).

## Supply-chain recon (read-only)

- Public repos of the target org: internal package names leaking in JS bundles or lockfiles (dependency-confusion candidates — report the leaked name, don't publish a package), CI config exposure, secrets in history (report, don't use).
- Container registries and SBOMs published by the target; namespace squatting candidates are findings to report, not to register.

---
Adapted from elementalsouls/Claude-BugHunter (CC BY 4.0), rewritten for Muse.
