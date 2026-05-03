# Async update template

**Purpose:** replaces "status update" and "alignment" meetings.

**When to use:** anything where the four-question filter (`guidelines/01-when-to-meet.md`) said "no real back-and-forth required". Post in Teams/Slack/email/Confluence.

## Template

```markdown
**Topic:** <one-line>
**Type:** FYI / decision needed / input needed
**Reply by:** YYYY-MM-DD HH:MM (TZ)  ← required if not pure FYI
**Audience:** <names or channel>

**TL;DR (3 bullets).**
- <point 1>
- <point 2>
- <point 3>

**Context.** <≤ 1 paragraph>

**What I need from you.**
- <specific question or "no action — FYI">

**What happens if I do not hear back.**
- <e.g., "I will proceed with option A on <date>">
```

## Filled-in example

```markdown
**Topic:** Switching CI runners to the new pool
**Type:** decision needed
**Reply by:** 2026-04-25 17:00 (your local time)
**Audience:** platform squad leads

**TL;DR.**
- New runner pool is 2.3× faster on our build matrix in benchmarks.
- Cost per build drops 22%; monthly bill down ~$1.4k.
- Migration is a single PR + 1-week soak.

**Context.** Current runners are oversubscribed during peak hours, queue time has averaged 6m in the last two weeks.

**What I need from you.** Object or +1 by the deadline. If you object, name a blocker.

**What happens if I do not hear back.** I merge the migration PR Friday and start the soak.
```
