---
name: bb_auth_oauth
description: Use when testing authentication and identity surfaces — login/session handling, password reset, MFA, OAuth/OIDC flows, JWT validation, SAML SSO, account takeover chains, and rate-limit classification on auth endpoints.
---

# Authentication, OAuth, JWT, and account-takeover testing

Test only your own accounts. Rate-limit and lockout behavior is classified with a handful of attempts on your own test account — never spray credentials or codes at real users, and never brute-force a code space; most programs list that as out of scope and it proves little.

## Password reset and account recovery

- Enumeration: different responses (status, body, timing) for existing vs non-existing emails on reset/login endpoints. Usually low severity alone; note it, chain it if possible.
- Token quality: capture several reset tokens for your own account and diff them — sequential, timestamp-derived, or short numeric tokens are predictable. Check expiry and single-use by replaying your own used token.
- Token binding: does the token work from a different session/IP, and does requesting a new token invalidate the old one?
- Host-header poisoning: if the reset email builds its link from the Host or X-Forwarded-Host header, a poisoned header sends your own reset link to an attacker host. Test with your own account and your own listener domain only.
- Referer leakage: reset pages that load third-party resources can leak the token in the Referer header.
- Email change without re-authentication (password or MFA) is a classic takeover primitive — test on your own account.

## MFA

- Step-skipping: after password entry, try navigating directly to the post-login area with the pre-MFA session. If the app grants access, the MFA gate is UI-only.
- Sensitive actions (password change, email change, API key creation, payout settings) that accept the session without a fresh MFA challenge.
- Code replay: the same OTP accepted twice; codes that never expire; backup codes that can be reused.
- "Remember this device" trust that survives password change or transfers to a new session.

## Session management

- Fixation: does the session ID rotate on login? Can you force an arbitrary session ID pre-auth and keep it post-auth?
- Invalidation: logout, password change, and email change should kill other sessions and refresh tokens. Test with two sessions of your own account.
- Refresh-token rotation: reuse of an old refresh token should fail (and ideally revoke the family).
- Predictable or low-entropy session IDs; JWT-as-session with no expiry or revocation path.

## OAuth / OIDC

- redirect_uri validation: try host confusion (attacker subdomain suffixes, unescaped dots), path traversal, parameter pollution (two redirect_uri params), URL-encoded slashes, and chaining through an open redirect on the legitimate domain.
- Missing or static `state` (login CSRF), PKCE not enforced (code interception), codes reusable or not bound to the client.
- Account-linking CSRF: linking an attacker's identity provider account to a victim session.
- Scope escalation: request broader scopes than the client was granted; check whether the token actually carries them.
- Token leakage via Referer, logs, or redirect fragments.

## JWT

- Decode first: note alg, kid, jku/x5u, and claims. Test alg:none (strip signature) and RS256→HS256 confusion (sign with the server's public key from its JWKS endpoint) against your own account's endpoints.
- kid injection (path traversal / SQLi in the key ID), jku pointing to an attacker JWKS.
- Weak HMAC secrets: only test against tokens issued to your own test account, offline, with a small targeted wordlist. A forged token that only impersonates yourself proves the forge; then confirm what identity the server accepts.
- Drive to impact: a forgeable token matters when it grants another identity or role — demonstrate with your two test accounts, not real users.

## SAML / SSO

- Signature stripping: remove the Signature element and see if the assertion is still accepted.
- XML Signature Wrapping: relocate the signed assertion and inject a forged one where the app reads identity.
- Comment injection in NameID (parser differentials on email-style identifiers).
- XXE inside the SAMLResponse; NameID manipulation to another of your test identities.
- Domain enforcement bypass: SSO restricted to a corporate domain but accepting lookalike or control-character variants.

## Rate-limit classification (own account only)

Classify, don't just count 429s. Send a small burst of failed attempts against your own test account and log status + latency + body size per attempt. Four states to distinguish: hard block (429/403), lockout, shadow throttle (latency grows or body changes while status stays 200), and no protection. Seed the correct code mid-burst: if the correct code stops working, the endpoint is silently throttling — not unprotected. Missing rate limiting alone is often out of scope; it matters when it enables a concrete takeover step within program rules.

## Account-takeover chains to assemble

- Reset poisoning → token capture → reset → session.
- Open redirect on the IdP domain → OAuth code theft → ATO.
- Email change without re-auth → reset to attacker email.
- Subdomain takeover of a whitelisted redirect host → code theft.
- Each link must be proven on your own accounts; report the chain, not just the weakest link.

---
Adapted from elementalsouls/Claude-BugHunter (CC BY 4.0), rewritten for Muse.
