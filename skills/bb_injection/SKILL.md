---
name: bb_injection
description: Use when testing injection classes — SQL/NoSQL injection, SSRF, LFI/path traversal, XXE, insecure deserialization, SSTI, command injection/RCE, LDAP/XPath injection, HTTP request smuggling, and file-upload flaws. Manual, targeted probes on your own accounts; no scanner sprays.
---

# Injection classes — SQLi, SSRF, LFI, XXE, deserialization, SSTI, RCE, smuggling, upload

General discipline: establish a baseline response first, change one thing at a time, and confirm with a control. Blind findings need an out-of-band or differential proof you control (your own listener/endpoint), attributed to one parameter. Stop at proof of impact on your own test data — never extract other users' data or escalate to shell access beyond what the program's rules allow; when a program says stop-and-report on server access, stop.

## SQL / NoSQL injection

- Baseline → inject: quote, boolean pair (true/false conditions), time-delay pair, and type confusion (scalar → array) on each parameter. A differential response between true/false pairs is the signal; errors alone are weak.
- ORM raw fragments (Django/Sequelize-style) and second-order flows (stored value later used in a query) are the modern surface.
- NoSQL: operator injection in JSON bodies ($gt, $ne, $regex, $where), array notation in form params. Auth-bypass shape: username/password fields accepting operators.
- Confirm extraction capability with a minimal, own-data proof (e.g., your own test row), then stop.

## SSRF

- Candidate params: anything taking a URL/host (webhooks, import-from-URL, PDF/screenshot renderers, avatar fetch, link previews).
- Confirmation gate: a DNS hit alone is weak; a fetched body you recognize (your own endpoint's known content) proves full-read vs blind. Attribute the callback to one parameter before reporting.
- Cloud metadata endpoints are the high-impact target class; test only whether the app will fetch an internal address you control the response of — do not harvest real credentials from metadata services. If metadata is reachable, report the reachability with minimal proof per program rules.
- Bypass shapes: redirect chains (allowed host 302→internal), DNS rebinding awareness, URL parser differentials (userinfo, @, fragments, 0x/decimal IPs), allowlist prefix tricks.

## LFI / path traversal / RFI

- Parameters that name files (download, template, lang, page, include). Test ../ padding, absolute paths, encoding variants (URL, double-URL, UTF-8 overlong on legacy stacks), null-byte on old PHP.
- Wrappers: php://filter (source disclosure), data://, zip://, phar:// where the stack supports them.
- Blind LFI needs differential or OOB confirmation — an error page is not confirmation. Read only benign proof files (e.g., a file you planted or a standard non-sensitive marker), never credential stores.

## XXE

- Surfaces: XML uploads, SOAP, SVG, Office docs (DOCX/PPTX), SAML responses, RSS/import features.
- In-band: define an internal entity and see it reflected. Blind: parameter-entity with a callback to your own listener, or error-based via local DTD repurposing when egress is blocked.
- XXE→SSRF and XXE→file-read are the impact chains; prove with your own listener/planted file.

## Insecure deserialization

- Fingerprints: Java serialized streams (base64 rO0A…), PHP O:8:"…" patterns, Python pickle protocol bytes, .NET BinaryFormatter, Ruby Marshal, Shiro rememberMe cookies, Log4j JNDI interpolation in logged fields.
- Detection first: does the app deserialize user-controlled data at all? Gadget-chain exploitation is program-dependent and often stop-and-report territory — confirm the sink with a benign marker, then follow program rules.

## SSTI / RCE

- Template probes: math expressions in double-curly and dollar-curly syntax across engines (Jinja2, Twig, Freemarker, ERB, Velocity, Smarty, Thymeleaf). Evaluation of 7*7-style probes in a rendered page = engine confirmed.
- Command injection: parameters reaching shell, image/PDF converters, archive extractors. Confirm with a harmless time-delay or output marker on your own request.
- Length-constrained fields (display names, subjects) still count — use short probes.
- Apache path-traversal CVEs, framework debug endpoints, and known-vulnerable component versions: fingerprint first, check the program's known-issue list before reporting version-based findings.

## LDAP / XPath injection

- LDAP special set: * ( ) \ NUL. Baseline with an unbalanced paren: safe app = identical response; injectable = error/size change. Auth-bypass shape: make the uid sub-filter always-true while neutralizing the password clause (parenthesis balancing).
- XPath: quote-breaking in XML-backed login/search; boolean differentials.

## HTTP request smuggling

- Front/back disagreement on Content-Length vs Transfer-Encoding (CL.TE, TE.CL), and HTTP/2 variants (H2.CL, H2.TE). Detection is timing/differential-based and disruptive by nature — many programs exclude it or require extreme care. Confirm the program allows it before any probe, use the least invasive detection, and stop at first signal.

## File upload

- Bypass table: double extensions, case variants, magic-byte spoofing (valid image header on script content), Content-Type mismatch, null byte (legacy), trailing dots/spaces (Windows), SVG with script, archive extraction traversal (zip slip).
- Stored-XSS via SVG/HTML uploads; SSRF via document converters (ImageMagick/FFmpeg-style processing of crafted files).
- Proof: upload a benign marker file to your own account and show where it lands/executes/renders. Never upload a working webshell to a production target unless the program explicitly allows that proof level.

---
Adapted from elementalsouls/Claude-BugHunter (CC BY 4.0), rewritten for Muse.
