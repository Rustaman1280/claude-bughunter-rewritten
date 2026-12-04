---
name: bb_client_side
description: Use when testing client-side and browser-trust flaws — XSS (reflected/stored/DOM), CORS misconfiguration, CSRF, clickjacking, host-header injection, web cache poisoning/deception, HTML injection, open redirect, and DOM clobbering/postMessage issues.
---

# Client-side flaws — XSS, CORS, CSRF, clickjacking, host header, cache, redirects

## XSS

- Three kinds, different proof bars: reflected (victim must click), stored (fires for viewers — highest value), DOM (source→sink in JS; find sinks like innerHTML, document.write, eval, and unsafe framework helpers).
- Blind/stored confirmation gate: plant a beacon that calls back to your own listener with a unique marker, then view the page from a clean session. A payload sitting in HTML is not confirmation; execution in a victim context is.
- Where to plant: profile fields, comments, support tickets, filenames, admin-viewed reports, email templates rendered in webmail.
- Impact discipline: JS execution alone is often unrewarded. Chain to something real: session/token exposure where cookies aren't HttpOnly, action performed as the victim, or data read via the victim's session. Self-XSS is not a finding.
- CSP context: note whether a nonce/hash CSP actually blocks execution — report the bypass or the data-exposure chain, not just the reflection.

## HTML injection (no script execution)

- Markup renders but script doesn't run: still enables phishing forms and UI redressing inside a trusted page. Distinguish from XSS honestly; severity is lower unless chained (e.g., injected form harvesting credentials on the real domain).

## CORS

- The High case: arbitrary Origin reflected in Access-Control-Allow-Origin **with** Access-Control-Allow-Credentials: true — an attacker site can then read credentialed responses.
- Test matrix: arbitrary origin, null origin, subdomain-regex bypasses (unanchored patterns, unescaped dots, prefix-only matches), preflight gating differences (some servers emit CORS on GET but not HEAD — probe with GET).
- Prove with a cross-origin page on your own domain reading your own account's data.

## CSRF

- State-changing requests without anti-CSRF tokens, or tokens not validated server-side. Check SameSite cookie attributes (Lax still allows top-level GET; sibling-subdomain attacks bypass Lax in some setups).
- Modern variants: GraphQL mutations via GET, framework CSRF middleware disabled on specific routes, path-traversal to reach a tokenless variant of the endpoint.
- Proof: a cross-origin form/fetch from your own page that changes state on your own test account, verified afterward.

## Clickjacking

- Missing X-Frame-Options / CSP frame-ancestors on sensitive pages (transfers, settings, OAuth consent). Confirm by framing the page from your own test page. Usually low severity; matters on one-click sensitive actions.

## Host header injection

- Password-reset poisoning: reset link built from Host/X-Forwarded-Host (test on your own account with your own host).
- Cache poisoning via unkeyed Host/X-Forwarded-Host; routing-based SSRF where Host selects the upstream; path-override headers (X-Original-URL, X-Rewrite-URL) bypassing ACLs.
- OAuth issuer/redirect poisoning via forwarded-host trust.

## Web cache poisoning & deception

- Poisoning: find unkeyed inputs (headers, cookies, query params) reflected in cacheable responses. Send twice, compare Age/cache headers; use a unique cache-busting parameter to land on a fresh key, then fetch clean to see if the poisoned response is served to others.
- Deception: trick the cache into storing an authenticated page (fake static extension on a private path), then fetch it unauthenticated.
- Reflected→stored via cache: a reflected XSS in a cached response becomes stored for the cache lifetime.

## Open redirect

- Params named url/next/redirect/return/callback and JS-driven redirects (location from query). DOM-based redirects need a real browser to confirm.
- Alone it's usually low/Informational; value is in chains: OAuth redirect_uri whitelist bypass → code theft → ATO; reset-link leakage via Referer to the redirect target.

## DOM clobbering, postMessage, service workers

- Clobbering: markup injection that overwrites JS globals via named/id'd elements the app later trusts (config objects, script src).
- postMessage: handlers without origin checks that act on message data (SSO widgets, payment frames, chat embeds).
- CSS injection/exfiltration: attribute selectors leaking token characters via background-URL callbacks to your own listener — slow, targeted, own-account proof only.
- Service worker scope tricks where same-origin script upload exists.

---
Adapted from elementalsouls/Claude-BugHunter (CC BY 4.0), rewritten for Muse.
