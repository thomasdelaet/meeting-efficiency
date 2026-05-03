# Transcript → tickets prompt

**Tool:** any LLM. Output is intended to be pasted into Jira / Linear / GitHub Issues.

**Inputs required:** transcript or decision log; the project key (e.g., `PAY`, `PLAT`).

**Expected output:** one ticket per action item, in a format that maps cleanly to the target tracker.

## Prompt

```
Turn this meeting output into ready-to-create tickets. One ticket per action item.

Project key: <KEY>
Source (transcript or decision log):
<paste>

For each ticket, output exactly:

---
**Title:** <imperative, ≤ 80 chars>
**Type:** Task / Bug / Story / Spike
**Priority:** P1 / P2 / P3
**Assignee:** <name from source, or "OWNER MISSING">
**Due:** <date from source, or "TBD">
**Description:**
- Context: <why this exists, link to decision>
- Scope: <what is in / out>
- Acceptance criteria:
  - [ ] <criterion>
  - [ ] <criterion>
**Labels:** <comma-separated, derived from topic>
---

Rules:
- Do not invent owners or dates. Mark missing fields explicitly.
- Do not create tickets for "discussions" — only for actions with a deliverable.
- If two action items have the same owner and same outcome, merge them.
```
