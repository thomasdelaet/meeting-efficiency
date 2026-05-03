# 06 — Decision logs & outputs

Meetings produce **decisions**, not minutes. The decision log is the only mandatory artefact.

## The decision log format

For every decision made in the meeting, capture:

1. **Problem statement** — one sentence.
2. **Options considered** — bullet list.
3. **Decision + rationale** — what was chosen and why.
4. **Owner + due date** — single accountable person, dated.
5. **Follow-up** — how/when this will be reported on.

Template: `templates/decision-log.md`.

## Distribution

- Circulated within **24 hours** of the meeting.
- Sent to attendees **and to those who were "informed, not invited"**.
- Stored in a known location (Confluence/SharePoint) — searchable, not buried in email.

## Downstream artefacts

A transcript or decision log can fan out into:

- **Executive memo** — for leadership consumption (see `prompts/transcript-to-decision-log.md`, then summarize).
- **Tickets** — Jira/ServiceNow issues, one per action item (see `prompts/transcript-to-jira.md`).
- **Strategy / planning doc** updates — when the decision affects a roadmap.
- **FAQ entry** — when the decision will be re-asked.

Generate these from the transcript, not by hand.

## What not to do

- Do not circulate raw minutes ("Alice said… Bob said…"). They are noise.
- Do not store the decision log only in chat. Chat decays; docs do not.
- Do not leave actions ownerless or undated.

## Tests

- [ ] Every decision in the log has owner + due date.
- [ ] The log was sent within 24h.
- [ ] A reader who was not in the room can act on the log without follow-up questions.

## Anti-patterns this addresses

- *Documentation bottleneck*, *information decay*, *circular discussions*.
