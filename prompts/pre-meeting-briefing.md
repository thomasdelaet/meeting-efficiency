# Pre-meeting briefing prompt

**Tool:** Copilot, Claude, ChatGPT — any LLM with access to the relevant docs/transcripts (or paste them in).

**Inputs required:**
- Meeting title and decision objective.
- Agenda or topic list.
- Attendee list with roles.
- Links/paste of relevant prior decisions, docs, tickets, dashboards.

**Expected output shape:**
- 1-paragraph context summary.
- Bullet list of prior decisions and current status of related work.
- Open questions the meeting must answer.
- Risks / things that could go wrong if not discussed.
- Suggested decision options the room can react to.

## Prompt

```
You are preparing me to walk into a meeting. Be concise and decision-oriented.

Meeting: <title>
Decision objective: <one sentence>
Agenda:
<paste>
Attendees and roles:
<paste>
Relevant background (paste of docs / tickets / prior decisions):
<paste>

Produce:
1. CONTEXT — one short paragraph that catches a reader up.
2. PRIOR DECISIONS — bullets, each with date and current status.
3. OPEN QUESTIONS — what this meeting must answer.
4. RISKS — what goes wrong if any of those questions stays open.
5. OPTIONS TO REACT TO — 2–4 candidate decisions, each with the main trade-off in one line.
6. BRIEFING FOR EACH ATTENDEE — one line per person on what they specifically need to weigh in on.

No filler. No "in conclusion". Use bullets.
```
