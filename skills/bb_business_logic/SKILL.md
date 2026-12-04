---
name: bb_business_logic
description: Use when testing business-logic flaws — price/quantity tampering, coupon and promo abuse, workflow skipping, race conditions, idempotency failures, and money-movement logic in fintech flows. Own funds and own accounts only, tiny amounts.
---

# Business logic, race conditions, and money-movement testing

Rules: your own accounts and your own funds only, smallest possible amounts, and get the user's explicit go before any test that moves real money. Verify the final ledger state after every attempt — a success response without a balance change is not a bug.

## Price and quantity tampering

- Negative, zero, and fractional quantities in carts and orders; decimal overflow in price fields (very large, very small, scientific notation, string-typed numbers).
- Client-side amount trust: the checkout total computed in the browser and accepted by the server. Change the amount field and see what actually gets charged/credited.
- Currency and unit confusion: cents vs whole units, currency code swaps mid-flow, rounding that always rounds in the user's favor.
- Fee manipulation: remove or negate fee/tax/shipping line items.
- Price calculations hidden in JS bundles — read them to find which fields the server recomputes and which it trusts.

## Coupons, promos, and credits

- Reuse: same code twice (sequential and parallel), code applied after removal, code from another account/region.
- Stacking: multiple codes, code + automatic discount, code applied to already-discounted totals.
- Race: fire parallel redeem requests (small burst, own account) and check whether the credit lands more than once. Parallelism via a short script against your own account only; keep the burst small and stop at proof.
- Referral/self-referral loops, trial-extension via re-registration with address variants (only where program rules allow multiple test accounts).

## Workflow skipping

- Hit the post-verification endpoint directly with an unverified session (skip email/KYC/OTP steps). If it succeeds, the gate is UI-only.
- Replay a verification token on a different account; reuse a consumed token.
- State-machine jumps: call step 3 of a multi-step flow (payment, approval, shipping) without steps 1–2; go backwards after completion (refund after payout, cancel after ship).
- Direct object state edits: set status fields (paid, approved, verified) via update endpoints that shouldn't accept them — mass-assignment overlap.

## Race conditions

- Targets: balance spend, coupon redeem, vote/like limits, inventory decrement, one-time token use, withdrawal.
- Method: prepare N identical requests against your own account and release them simultaneously (HTTP/2 single-packet or a small parallel script). Success = the guarded action applied more times than allowed; verify by reading final state, not by counting 200s.
- Idempotency: send the same payment/transfer request twice with the same idempotency key, then with the key removed/changed. Double-spend via missing idempotency is a real finding; a duplicate that the ledger correctly deduplicates is not.

## Fintech / money-movement specifics

- Transfer to self, transfer with negative amount (does the receiver get debited?), transfer exceeding balance with concurrent requests.
- Ledger/balance query IDOR: other accounts' balances and transaction history via ID or GraphQL node references (pair with bb_access_control).
- Decimal precision: amounts with more decimals than the currency supports; rounding differences between display and ledger.
- KYC/PII field-level authorization: fields hidden in the UI but returned by the API.
- Webhooks: unsigned or unverified payment webhooks that credit balances — test only against your own test store/account endpoints.
- Admin-override endpoints reachable by regular users (manual balance adjustment, fee waiver).

## Exceptional conditions (fail-open hunting)

- Feed endpoints malformed input: wrong types, broken JSON, oversized fields, null bytes, duplicate keys. Look for verbose stack traces (paths, versions, ORM internals) and — more valuable — fail-open behavior where an error path skips an authorization or validation check.
- Error messages that disclose internal IDs, query fragments, or other tenants' data are evidence; stack traces alone are usually Informational.

## Judging

- The ledger is the truth: screenshot or record balances before/after on both sides.
- A logic flaw that only harms your own account (self-XSS equivalent) is not reportable; impact must cross to the platform or other users.
- Chain small logic issues: e.g., coupon reuse + race = unlimited credit is one strong report, not two weak ones.

---
Adapted from elementalsouls/Claude-BugHunter (CC BY 4.0), rewritten for Muse.
