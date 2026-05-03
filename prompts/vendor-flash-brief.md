# Vendor flash-brief prompt

**Tool:** any LLM with web access (Copilot with web, ChatGPT, Claude with web tools).

**Inputs required:**
- Vendor / company name and (if known) website.
- Why we are meeting them (RFP, partnership, acquisition target, evaluation).
- Our internal context (what we already do in this space).

**Expected output:** a 3-minute read briefing the participants can skim before the call.

## Prompt

```
Produce a 3-minute "flash brief" on <vendor name> ahead of a meeting. Optimize for decisions, not exhaustiveness.

Why we are meeting: <one line>
Our internal context: <one paragraph: what we already do in this space, our constraints>

Cover, in this order, with bullets only:
1. ONE-LINER — what they do, in plain language.
2. SIZE & TRACTION — headcount band, funding stage, last round, notable customers. Cite sources.
3. PRODUCT — top 3 capabilities relevant to our context.
4. COMPETITIVE LANDSCAPE — top 3 alternatives and how they differ.
5. STRATEGIC FIT — where they help us, where they overlap with what we already have.
6. RISKS / RED FLAGS — known incidents, churn, leadership changes, pricing surprises.
7. QUESTIONS WE SHOULD ASK — 5 sharp questions tailored to our context.

Keep it under 400 words. Mark anything you are uncertain about as such.
```
