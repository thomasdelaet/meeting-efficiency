# Meeting Efficiency

A practical, opinionated playbook for reducing the cost of meetings and increasing decision velocity in product and engineering organizations.

This repository is a living collection of **objectives, guidelines, templates and AI prompts** that any team can adopt incrementally. It is biased toward async-first work, written decisions, and protected deep-work time.

---

## Objectives

1. **Increase deep-work time** — protect contiguous, uninterrupted blocks for the people who build and decide.
2. **Take faster, better-documented decisions** — every meeting produces a written decision log, or it shouldn't have been a meeting.
3. **Lower the total cost of coordination** — fewer attendees, shorter sessions, more async.
4. **Make meetings observable** — recurring meetings are inventoried, reviewed, and sunset on a cadence.

If a change in this repo doesn't move one of those four needles, it doesn't belong here.

---

## How to use this repo

- **Leaders / org owners** — start with [`guidelines/01-when-to-meet.md`](guidelines/01-when-to-meet.md) and [`guidelines/07-meeting-hygiene-review.md`](guidelines/07-meeting-hygiene-review.md). Adopt the quarterly review first; it surfaces the rest of the problems.
- **Meeting organizers** — use the [`templates/`](templates/) folder. Every meeting type has a starting point.
- **Individual contributors** — read [`guidelines/03-calendar-hygiene.md`](guidelines/03-calendar-hygiene.md) and [`guidelines/04-preparation.md`](guidelines/04-preparation.md). They give you license to decline and tools to prepare faster.
- **AI / Copilot users** — use the [`prompts/`](prompts/) folder for pre-meeting briefings, transcript synthesis, and recurring-meeting audits.

---

## Repository structure

```
.
├── README.md                  ← you are here
├── AGENTS.md                  ← guidance for AI coding agents (CLAUDE.md symlinks here)
├── CONTRIBUTING.md            ← how humans contribute
├── guidelines/                ← the playbook, organized by topic
├── templates/                 ← drop-in agendas, decision logs, 1-1s, …
├── prompts/                   ← LLM prompts for prep, synthesis, audits
└── backlog/                   ← ideas under consideration (not yet adopted)
```

---

## Guidelines index

| # | Topic | One-liner |
|---|-------|-----------|
| 01 | [When to meet](guidelines/01-when-to-meet.md) | Default async; meet only for trade-offs and decisions. |
| 02 | [Meeting quality bar](guidelines/02-meeting-quality-bar.md) | Agenda, pre-read, silent start, decision log, 25/50-min slots. |
| 03 | [Calendar hygiene](guidelines/03-calendar-hygiene.md) | Protect deep work; "follow" instead of attending; transparent blocks. |
| 04 | [Preparation](guidelines/04-preparation.md) | Pre-reads, briefing books, vendor flash briefs. |
| 05 | [Facilitation & engagement](guidelines/05-facilitation.md) | Roles, parking lot, real-time information retrieval. |
| 06 | [Decision logs & outputs](guidelines/06-decision-logs.md) | Decision log format; transcripts → memos, tickets, briefs. |
| 07 | [Quarterly meeting hygiene review](guidelines/07-meeting-hygiene-review.md) | Inventory, score, kill/merge/async/keep. Sunset clauses. |
| 08 | [Meeting-free time](guidelines/08-meeting-free-time.md) | No-meeting days/half-days; explicit exception list. |
| 09 | [Impediment cascade](guidelines/09-impediment-cascade.md) | Surface, escalate, resolve blockers — once, not in every meeting. |

---

## Templates index

Agendas and outputs that you can copy into a doc tool today.

- [`decision-log.md`](templates/decision-log.md) — the canonical post-meeting artefact.
- [`meeting-agenda.md`](templates/meeting-agenda.md) — generic agenda + pre-read shell.
- [`async-update.md`](templates/async-update.md) — replaces "status update" meetings.
- [`daily-standup.md`](templates/daily-standup.md), [`sprint-planning.md`](templates/sprint-planning.md), [`backlog-refinement.md`](templates/backlog-refinement.md), [`retrospective.md`](templates/retrospective.md), [`demo.md`](templates/demo.md)
- [`one-on-one.md`](templates/one-on-one.md), [`leadership-weekly.md`](templates/leadership-weekly.md)
- [`recurring-meeting-review.md`](templates/recurring-meeting-review.md) — for the quarterly hygiene review.

---

## Prompts index

LLM prompts (Copilot, Claude, ChatGPT) you can paste in.

- [`pre-meeting-briefing.md`](prompts/pre-meeting-briefing.md)
- [`vendor-flash-brief.md`](prompts/vendor-flash-brief.md)
- [`transcript-to-decision-log.md`](prompts/transcript-to-decision-log.md)
- [`transcript-to-jira.md`](prompts/transcript-to-jira.md)
- [`pair-brainstorm-synthesis.md`](prompts/pair-brainstorm-synthesis.md)
- [`recurring-meeting-audit.md`](prompts/recurring-meeting-audit.md)
- [`meeting-with-self-structuring.md`](prompts/meeting-with-self-structuring.md)

---

## Backlog

Ideas that are not yet part of the playbook but worth considering. See [`backlog/ideas.md`](backlog/ideas.md).

---

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Short version: keep it concrete, link evidence, prefer editing over adding, every guideline must be testable.
