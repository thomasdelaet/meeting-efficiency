# Recurring meeting audit prompt

**Tool:** any LLM, ideally one with calendar access (Copilot, Gemini for Workspace) or paste your calendar export.

**Use case:** the quarterly hygiene review (`guidelines/07-meeting-hygiene-review.md`). Produces the inventory table for the team to discuss.

**Inputs required:** for each recurring meeting on the team's calendar — title, attendees, duration, frequency, owner, the last 4 decision logs (or note "no log available"), latest meeting ratings if collected.

**Expected output:** the table in `templates/recurring-meeting-review.md` plus a recommendation per row.

## Prompt

```
Audit my team's recurring meetings for the quarterly hygiene review. Be ruthless. Default to "kill" unless evidence justifies keeping.

For each meeting, here is what I have:

Meeting 1
- Title:
- Owner:
- Attendees (count + roles):
- Duration:
- Frequency:
- Last 4 decision logs (paste or "missing"):
- Average meeting rating (if any):

Meeting 2
…

Produce a markdown table with these columns:
| Meeting | Purpose (1 line) | Attendees | Duration | Frequency | Attendee-hrs/month | Decisions last 4 occ. | Actions closed last 4 occ. | Avg rating | Verdict | Reasoning |

Verdict must be one of: KEEP, MERGE, CONVERT_TO_ASYNC, KILL.

Rule for KEEP: produced ≥ 1 decision OR closed ≥ 1 action per occurrence on average. Otherwise propose MERGE / CONVERT_TO_ASYNC / KILL.

After the table, output:
- Estimated attendee-hours/month saved if all non-KEEP verdicts are applied.
- Top 3 highest-cost meetings (attendee-hours/month) and your specific recommendation for each.
- Sunset date proposal for KEEPs (3 months out by default).
```
