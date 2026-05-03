# Decision log template

**Purpose:** the canonical post-meeting artefact. One per meeting. Replaces minutes.

**When to use:** every meeting that the four-question filter (`guidelines/01-when-to-meet.md`) approved. If there is no decision to record, the meeting should not have happened.

## Template

```markdown
# Decision log — <meeting title>

- Date: YYYY-MM-DD
- Attendees: <names>
- Informed (not invited): <names>
- Decider: <single name>
- Scribe: <name>
- Meeting rating: x / 10

## Decision 1 — <one-line title>

**Problem.** <one sentence>

**Options considered.**
- A — <short>
- B — <short>
- C — <short>

**Decision.** <chosen option>

**Rationale.** <why this option, key trade-offs>

**Owner.** <single name>

**Due date.** YYYY-MM-DD

**Follow-up.** <how / when / where this will be reported>

## Decision 2 …

## Parking lot
- <topic — owner — channel (async / smaller meeting)>

## To-dos (non-decision actions)
- [ ] <action> — <owner> — <due date>
```

## Filled-in example

```markdown
# Decision log — Payments provider selection

- Date: 2026-04-21
- Attendees: A. Smith, B. Jones, C. Lee, D. Kim
- Informed (not invited): finance leadership, platform squad
- Decider: A. Smith
- Scribe: B. Jones
- Meeting rating: 8 / 10

## Decision 1 — Adopt Provider B for EU card payments

**Problem.** Current provider's fees rose 18% YoY and SEPA support is incomplete; we need a primary EU provider before Q3.

**Options considered.**
- A — Stay with Provider A, renegotiate fees
- B — Migrate primary EU traffic to Provider B
- C — Multi-provider routing layer (build)

**Decision.** Option B.

**Rationale.** Renegotiation upside is capped (~6%); routing layer adds 6+ months of build for unclear ROI; B's SEPA coverage closes our compliance gap.

**Owner.** C. Lee

**Due date.** 2026-07-15 (production cutover)

**Follow-up.** Bi-weekly written update in #payments-migration; status on the platform dashboard.

## Parking lot
- Multi-provider routing as a 2027 initiative — owner: C. Lee — async memo in 4 weeks.

## To-dos
- [ ] Draft contract redlines — D. Kim — 2026-04-30
- [ ] Migration runbook v0 — C. Lee — 2026-05-15
```
