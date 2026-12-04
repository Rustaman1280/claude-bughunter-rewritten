---
name: bb_api_testing
description: Use when testing APIs directly — REST misconfiguration, GraphQL authorization and batching, gRPC reflection, WebSocket hijacking, shadow/zombie API versions, and SPA backend discovery from JS bundles.
---

# API testing — REST, GraphQL, gRPC, WebSocket, shadow APIs

## Discover the real API surface first

- SPAs ship their backend route map in the JS bundle. Extract API hosts (including dev/beta/staging variants), versioned base paths, and route literals; minified bundles store routes as string segments — harvest quoted "resource/action" strings and reconstruct.
- Enumerate API versions: path-based (/v1, /v2, /beta, /legacy), header-based, and subdomain-based. Pull every reachable OpenAPI/Swagger spec — deprecated versions' specs often remain indexed or guessable after the live link is removed.
- Diff old vs current versions behaviorally: the same request against v1 and v2, checking whether the old version skips auth or returns extra fields.
- Note object-ID formats (sequential ints, UUIDs, base64 node IDs) — they decide how IDOR tests are shaped.

## REST misconfiguration

- Verb tampering: try GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS on the same resource; some frameworks route auth per-verb and miss one.
- Mass assignment on create/update: add fields the UI never sends (role, owner, verified, is_admin) and re-read to confirm.
- Prototype pollution (Node): send __proto__/constructor keys in JSON bodies and query strings; confirm pollution by checking whether a subsequent unrelated response reflects the polluted key.
- Server-side parameter pollution: duplicate parameters, array-vs-scalar confusion, and parameters the backend splices into internal URLs.
- OData/query-language filters ($filter, $select, $expand) that bypass WAF blocklists or leak fields the API normally hides.
- Excessive data exposure: responses that include fields the UI never renders (internal flags, other users' emails, cost/margin data). Compare API payload vs UI.

## GraphQL

- Introspection on? Map the schema. Off? Field-name guessing via error suggestions ("Did you mean…") still leaks structure — keep guesses targeted and few.
- Object-level authorization: node(id) and per-type queries with the other test account's IDs (pair with bb_access_control). Mutations are the higher-value target — read checks often exist where mutation checks don't.
- Cross-interface inconsistency: grant via REST, revoke via REST, re-assert via GraphQL mutation; verify persistent state after each step.
- Batching: array of operations in one request can bypass per-request rate limits and sometimes per-operation auth. Test with your own account's operations only.
- Query cost/depth: deeply nested or aliased queries as a resource-exhaustion check is usually out of scope (DoS) — note missing limits, don't exploit them at scale.
- Arguments as injection points: IDs and filters inside GraphQL args reach SQL/NoSQL/SSRF sinks just like REST params.

## gRPC

- Fingerprint: HTTP/2 POST to a bogus method returning a grpc-status trailer (12 = UNIMPLEMENTED) confirms gRPC even on a wrong path.
- Server reflection enabled = full service/method enumeration. List services and check which methods lack auth metadata.
- Plaintext h2c endpoints, internal services exposed through grpc-gateway transcoding (path confusion between transcoded REST and native methods).
- Metadata-stripping: internal endpoints that trust caller-supplied metadata (user ID, role) without verification.

## WebSocket

- Confirm the handshake auth model first: cookie-only auth with no per-request token and no Origin check = cross-site WebSocket hijacking candidate. If a unique token rides the handshake, CSWSH is not exploitable cross-site.
- Per-message authorization: after connecting as the low-privilege account, send messages referencing the other account's rooms/channels/objects.
- Namespace/room join without membership checks (socket.io), message tampering (sender ID fields the server trusts).

## Validation discipline

- Every API finding needs the two-account comparison and a nonexistent-ID control, same as UI testing.
- A reachable endpoint is not a bug; a successful unauthorized read/write with verified state is.
- Rate-limit and batching observations: prove with a tiny burst on your own account, then stop. Volume is not evidence.

---
Adapted from elementalsouls/Claude-BugHunter (CC BY 4.0), rewritten for Muse.
