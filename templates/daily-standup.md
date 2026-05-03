# Daily standup template

**Purpose:** keep dailies for **blockers and coordination only**. Status goes in the pre-read.

**When to use:** squads that genuinely need daily coordination. If your team can run on async daily updates, do that instead.

## Pre-read (each member posts before the standup)

```markdown
**<Name> — YYYY-MM-DD**
- Yesterday: <one line>
- Today: <one line>
- Blockers: <one line — link to ticket if any>
- Need from team: <one line, or "nothing">
```

## Live standup (10–15 min max)

1. Facilitator reads blockers aloud, calls owners.
2. Coordination items only ("I need 30 min from <name> on <topic> today").
3. Anything bigger → working session, not standup.

## Anti-patterns to avoid

- "Round-robin status read-out." Eliminated by the pre-read.
- Discussions of design, architecture, scope. Move to a working session.
- Manager interrogation. The standup is for the team, not a status meeting.

## Filled-in example pre-read

```markdown
**Sofie — 2026-04-22**
- Yesterday: finished webhook retry test matrix
- Today: code review on PR #1842, start idempotency keys spike
- Blockers: waiting on Stripe sandbox creds (LIN-203)
- Need from team: 20 min with Christophe on idempotency design
```
