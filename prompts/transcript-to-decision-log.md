# Transcript → decision log prompt

**Tool:** any LLM. Works on Teams/Zoom transcripts, Otter, Granola, Fireflies.

**Inputs required:** raw transcript or recording summary, and the meeting agenda if available.

**Expected output:** the structure in `templates/decision-log.md`.

## Prompt

```
Convert this meeting transcript into a decision log. Decisions and actions only. No "Alice said / Bob said" minutes.

Transcript:
<paste>
Agenda (if available):
<paste>

Use this exact structure:

# Decision log — <meeting title>
- Date, attendees, decider, scribe.

## Decision N — <one-line title>
**Problem.** <one sentence>
**Options considered.** <bullets>
**Decision.** <chosen option>
**Rationale.** <why; trade-offs>
**Owner.** <single name>
**Due date.** <date if mentioned, else "TBD — owner to set">
**Follow-up.** <how / when / where>

## Parking lot
- <topic — owner — channel>

## To-dos (non-decision actions)
- [ ] <action> — <owner> — <due>

Rules:
- If a topic was discussed but no decision was made, put it in the parking lot with an owner.
- If an action has no owner in the transcript, write "OWNER MISSING" — do not guess.
- If a due date was not stated, write "TBD — owner to set" — do not invent.
- Be terse. No filler.
```
