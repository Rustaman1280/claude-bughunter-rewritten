---
name: bb_access_control
description: Use when testing broken access control on a bug bounty target — IDOR/BOLA, privilege escalation, cross-tenant access, role and scope enforcement, mass assignment. The core two-account methodology.
---

# Access control testing — IDOR, privilege escalation, scope enforcement

## Setup

- Two accounts minimum: A (privileged or tenant 1) and B (low-privilege or tenant 2). Record each account's role and which objects it legitimately owns — never passwords or token values.
- Prefer API tokens: create a token per account with the narrowest scope the product offers, and run the battery as scripts. A 403/404 from the low-privilege token is the expected result; anything else needs verification.
- Seed test objects on both sides (projects, tasks, documents, orders) and record their IDs. Include one private object per side that the other account has no legitimate access to.

## The core battery (run for every object type)

1. Control: A reads its own object (expect success); B reads its own object (expect success).
2. Nonexistent control: A and B request a never-created ID (record the exact error — this is your baseline for "denied").
3. Cross-account read: B requests A's private object by ID. Denied-with-baseline-error = clean. Data returned = candidate bug.
4. Cross-account write: B attempts update, delete, comment, share, and state-change operations on A's object. Verify afterward as A whether anything actually changed.
5. List/search leakage: B lists or searches with terms matching A's private objects. Search indexes often leak titles/snippets even when direct reads are denied.
6. Reverse direction: A requests B's private objects (asymmetry happens — one direction can be clean while the other leaks).

## Where access control usually breaks

- Object IDs in URLs, JSON bodies, GraphQL node IDs, and export/download endpoints (exports often skip the check the read endpoint has).
- Sibling endpoints: the REST read checks ownership but the GraphQL mutation, the bulk endpoint, the v1 API, or the mobile API does not. Test every interface that touches the same object.
- Role enforcement only in the UI: the button is hidden for low-privilege users but the API accepts the call. Always test at the API layer.
- Viewer/commenter roles that can still write via API (comment, rename, create) even though the UI says view-only.
- Token scope not enforced: a read-only or single-resource token that can write, or read other resource types (the classic scope-bypass pattern — test every resource type against the narrow token, not just the granted one).
- Invitation and sharing flows: accepting an invite for another user, reusing an invite token, a removed member retaining access via an old session or token.
- Mass assignment: profile/update endpoints that blindly apply extra fields (role, is_admin, verified, owner_id, plan). Send the extra field, then re-read the object to confirm whether it stuck.
- Suspended/removed installations and deactivated users whose tokens keep working.

## Privilege escalation checks (low-privilege account)

- Admin surfaces: settings, member management, billing, API-key management, audit logs — reachable UI is not a bug; a successful state change is.
- Self-promotion: change own role, invite self at a higher role, edit the team/org role row that grants your own access.
- Grant-others: invite a third account at a higher privilege than your own, or change another member's role.
- After any apparent success, verify from the privileged account that the change persisted and actually grants the higher capability.

## Judging results

- Denied with the same error as the nonexistent control = clean; record it exactly.
- A 200 response is not a bypass until the state change is verified from the other account.
- A 404 on an object you never created proves nothing — always seed the object first.
- Limited-admin read-only visibility (seeing names/logs you shouldn't) is usually Informational unless chained to real impact (e.g., an exposed ID that unlocks a secret or a write elsewhere). Chain it or don't report it.
- Clean up: delete test tokens and objects, verify tokens no longer work, and confirm the accounts are back to their starting state.

---
Adapted from elementalsouls/Claude-BugHunter (CC BY 4.0), rewritten for Muse.
