# 09 — Impediment cascade

A blocker discussed in five meetings is still a blocker. Surface, escalate, and resolve impediments through a single, observable system — not by re-litigating them in every standup.

## The principle

> Discuss an impediment **once**, in the right forum, with an owner and a deadline. Everywhere else, it is a status reference, not a discussion.

## The cascade

```
Squad standup
   │  Surface blocker
   ▼
Squad lead
   │  Resolves within 24h, or escalates
   ▼
Tribe lead
   │  Resolves within 72h, or escalates
   ▼
Executive Leadership
      Owns systemic blockers (process, dependencies, capacity)
```

Each level has a **time-to-escalate** (above) and a **time-to-resolve-or-explain**. If the level cannot act, it must escalate within the window — silence is failure.

## What to track

Per blocker:

- Origin (squad, date raised)
- Description (one sentence)
- Owner at current level
- Status (new / in progress / escalated / resolved)
- Days at current level
- Resolution or escalation reason

A simple shared board (Jira / Confluence list) is enough. Avoid building a dedicated tool; the discipline matters more than the UI.

## Operating norms

- **No re-discussion across forums.** If a blocker is on the cascade, other meetings reference its ID; they do not re-debate it.
- **Systemic patterns escalate faster.** The same blocker appearing in three squads jumps to executive leadership immediately.
- **Resolution is published**, not just communicated. The fix becomes a searchable record so the next team hits it as documentation, not a meeting.

## Tests

- [ ] Every active blocker has a single owner and a single forum.
- [ ] The cascade board has zero items older than 14 days at the same level.
- [ ] Standups reference blocker IDs rather than re-explaining them.

## Anti-patterns this addresses

- *Circular discussions*, *progress stall*, *broadcast culture* applied to blockers.
