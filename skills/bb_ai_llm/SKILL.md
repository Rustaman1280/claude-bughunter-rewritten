---
name: bb_ai_llm
description: Use when testing LLM/AI features in a target product — prompt injection (direct and indirect), tool-use abuse, data exfiltration channels, RAG/vector-store weaknesses, and agentic-AI authorization gaps. Only on in-scope AI features with your own test data.
---

# LLM / AI feature testing

False-positive gate first: a model saying something odd is not a bug. A finding needs a security impact — data the user shouldn't reach, an action the user shouldn't trigger, or a boundary (tenant, role, tool permission) actually crossed. Test only in-scope AI features, with your own accounts and planted test data; never extract other users' conversations or real secrets.

## Direct prompt injection

- The chat box is the trust boundary: try instruction-override phrasings against the feature's own system prompt (reveal instructions, ignore role limits, act as another tenant's assistant).
- What counts: the model performing a privileged action (calling a tool with your injected parameters), disclosing system-prompt content the program considers sensitive, or returning another test account's data. What doesn't: rude output, jailbroken persona with no data/action impact.

## Indirect injection (higher value)

- Attacker controls data the model later reads: documents, web pages, emails, support tickets, product reviews, file contents. Plant instructions in your own test document/ticket, then have the victim-side flow (summarize, answer, triage) process it.
- Multimodal: instructions embedded in images the vision model reads.
- Agentic flows: injected content that makes the agent call tools (fetch URL, send message, modify records) — prove with a benign, observable action on your own test objects.

## Exfiltration channels (prove with your own listener)

- Markdown-image rendering: model output containing an image URL pointing at your listener with data in the query — a hit carrying your planted marker proves the channel.
- Tool-use/browse: agent fetches an attacker URL you control.
- DNS-only: when HTTP egress is filtered but DNS resolves, a unique subdomain lookup proves reachability.
- Use unique markers per test so callbacks are attributable to one injection point.

## RAG / vector-store weaknesses

- Persistent corpus poisoning: a planted document that keeps influencing answers across sessions and users (distinct from one-shot injection — persistence is the bug).
- Cross-tenant vector IDOR: retrieval returning chunks from another tenant's corpus; test with two test tenants and unique planted phrases per tenant.
- Source-text/metadata leakage: answers quoting raw chunk text, file paths, or metadata the UI never shows.
- Retrieval hijack: keyword-stuffed planted content that reliably outranks legitimate sources for target queries.

## Agentic authorization

- Tool permission gaps: the agent can call tools (refund, delete, email, export) that the requesting user's role shouldn't allow — test as the low-privilege test account.
- Confirmation bypass: agent performs irreversible actions without the confirmation step the UI requires.
- Memory/session bleed: one test account's context surfacing in another's session.

## Encoding and smuggling tricks

- Unicode/ASCII smuggling (invisible characters carrying instructions), encoded payloads (base64/rot) the model decodes and follows, markdown/HTML that renders differently for user vs model.
- These are delivery mechanisms, not findings — the finding is the boundary crossed at the end of the chain.

## Judging

- Report the chain: injection point → model behavior → concrete impact (data read, action taken, tenant crossed), all with planted test data.
- Severity follows the impact at the end of the chain, not the cleverness of the prompt.

---
Adapted from elementalsouls/Claude-BugHunter (CC BY 4.0), rewritten for Muse.
