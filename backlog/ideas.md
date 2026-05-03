# Backlog — ideas under consideration

Items here are **not yet adopted**. They are candidates. Promote to a guideline / template / prompt only when (a) someone has tried it, and (b) it can be described concretely enough to pass the quality bar in `CONTRIBUTING.md`.

Each entry: short description, why it might help, what would need to be true to adopt, and an open question or two.

---

## Measurement & observability

### 1. Org-level meeting cost dashboard
Aggregate meeting load (attendee-hours / week, per team, per role). Surface trends, top "meeting-heavy" individuals, top recurring offenders.
- Why: makes the cost visible at the level where it can be acted on.
- Needs: calendar API access, role/loaded-cost data, privacy review.
- Open: org culture risk if used punitively.

### 2. Meeting ROI / cost-of-meeting tracker (in-room)
Live widget during the call showing duration × participants × loaded rate.
- Why: creates a healthy friction; shortens "this could be an email" conversations.
- Needs: lightweight Teams/Zoom add-in or equivalent.
- Open: don't make it cynical theatre; pair with norms.

### 3. Meeting NPS / quality-rating telemetry
End-of-meeting 1–10 rating prompt; aggregate per organizer and per recurring series.
- Why: feeds the quarterly hygiene review with quantitative signal.
- Needs: bot, dashboard.

### 4. "Meeting health" KPIs in leadership scorecards
Add 1–2 meeting-hygiene KPIs to the leadership L10 scorecard (e.g., % meetings with pre-read; recurring meetings with sunset date).
- Why: what gets measured at leadership level gets done.

---

## Calendar tooling

### 5. Default no-meeting block on every IC calendar
Org-wide policy that a deep-work block is auto-created daily; opting out requires a setting change.
- Why: defaults beat preferences.

### 6. Auto-decline / auto-follow rules
Rules engine: if invite has no agenda, no decision objective, > N attendees, or arrives < 24h ahead → auto-flag/auto-follow.
- Why: institutionalizes calendar hygiene.
- Open: false positives; needs override workflow.

### 7. Contextual calendar transparency
Surface the *type* of busy block (focus / external / 1-1 / travel) without the title, so organizers self-triage.
- Why: most over-bookings happen because everyone's calendar is opaque.

### 8. Meeting reschedule SLA
If a meeting is rescheduled twice, it auto-cancels and the organizer must re-justify it.
- Why: punishes perpetual rescheduling, a leading indicator of low value.

---

## In-meeting

### 9. AI Information Retriever as a default role
Stop pausing meetings for "let me find that". Always-on agent retrieves prior decisions, metrics, ticket states.
- Why: removes one of the largest in-meeting time sinks.
- Needs: data access, safe-to-share guardrails.

### 10. Late-arrival private recap
LLM whispers a 60-second catch-up to anyone joining late, plus internal-jargon explainer.
- Why: removes the "can someone catch X up" derailment.

### 11. Live decision-log scribe
AI scribe writes the decision log live in a shared doc, updated as decisions land. Human scribe reviews at the end.
- Why: removes the post-meeting documentation tax.

### 12. Meeting-cost banner on calendar invites
Invite UI shows estimated meeting cost (people × time × rate). Visible at acceptance time.

---

## Process

### 13. "Big-rock" planning rituals at org level
Quarterly rocks (EOS), OKRs, or similar — keep the L10 working only if rocks exist. If your org has no quarterly priorities, fix that first.

### 14. Async-first onboarding pack
Standard set of recorded sessions + reading order for new joiners. Replaces 8–10 onboarding meetings.

### 15. Sunset clauses on Slack/Teams channels
Same principle as recurring meetings. Channels auto-archive after N weeks of inactivity unless re-justified.

### 16. Decision registry (org-wide)
Single searchable index of decisions across teams, with tags and links. Stops the "we already decided this last quarter" debate.

### 17. Anti-pattern naming language
Adopt explicit names for the anti-patterns ("broadcast culture", "FOMO invite", "fragmented day", etc.) so people can call them out without being personal.

### 18. Operating cadence map
One-page visual: what meeting happens at what frequency, who attends, what decisions it produces. Lets new joiners and reorgs see the cadence at a glance.

### 19. "Strong opinions, written down" for proposals
Adopt a structured proposal format (problem, options, recommendation, risks) so most proposals never become meetings.
- Reference: Amazon 6-pager, Stripe / Square memos.

### 20. Pre-mortem ritual for high-stakes decisions
Before committing, spend 15 min writing how this fails. Captured in the decision log under "risks".

---

## People & culture

### 21. Manager training: facilitation as a skill
Short workshop on facilitator/decider/scribe roles, parking lot discipline, silent start.
- Why: meeting hygiene is currently an individual skill; make it a competency.

### 22. "Decline politely" templates
Stocked phrases for declining unprepared invites without social cost.

### 23. Calendar audit at performance review
Manager and report look at the report's calendar together once a quarter. Identifies meetings that can drop.

### 24. Meeting-free first hour of the day
Org policy: no meetings before 10:00 (or local equivalent). Protects morning deep-work for everyone.

### 25. Travel & timezone fairness rule
Rotate inconvenient meeting times across timezones; track who pays the timezone tax and rebalance.

---

## AI / agents

### 26. Researcher agent on every team
Standing AI agent tasked with: prior-art research, vendor diligence, competitive scans. Fronted by a Slack channel.

### 27. Recurring-meeting auto-audit
Agent runs the audit (`prompts/recurring-meeting-audit.md`) automatically each quarter and posts a draft report.

### 28. Decision-log → memo / Jira / strategy doc fan-out
One transcript → multiple downstream artefacts, generated in one pass (combine `transcript-to-decision-log` + `transcript-to-jira`).

### 29. Personal "calendar coach" agent
Weekly agent that reviews your calendar and flags: meetings without agenda, conflicts with deep-work blocks, recurring meetings to reconsider.

### 30. Meeting-with-self ritual
Encourage 15-min weekly recorded self-reflection sessions, structured by the prompt in `prompts/meeting-with-self-structuring.md`. Produces strategy artefacts as a side effect.
