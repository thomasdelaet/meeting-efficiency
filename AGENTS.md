# AGENTS.md

Guidance for Claude Code (and other AI assistants) contributing to this repository.

## What this repo is

A **playbook**, not software. Content is markdown. The audience is busy practitioners — managers, organizers, and ICs — who will copy/paste templates and prompts into their daily tools (Outlook, Teams, Slack, Notion, Confluence, Jira, Copilot, etc.).

The bar is: would a senior leader adopt this on Monday morning? If a guideline is abstract, unmeasurable, or aspirational, it does not belong here.

## Editorial principles

1. **Concrete over abstract.** "Limit invitees to those who must decide" beats "right-size attendance".
2. **Testable.** Every guideline should have a check the reader can apply — a question, a count, a threshold.
3. **Async-first.** Default recommendations should remove the meeting before improving it.
4. **Short.** Guidelines: ≤ 1 page. Templates: copy-pasteable in under 30 seconds.
5. **Evidence-friendly.** When you cite a practice (Amazon 6-pager, Shopify cost calculator), link or name the source.
6. **No filler.** No "in today's fast-paced world" openings. No closing summaries that repeat the headings.

## Style

- Use plain markdown. Headings (`##`, `###`), bullet lists, tables. No HTML.
- US English. Sentence case for headings except proper nouns.
- Imperative voice for guidance ("Send the pre-read 24h ahead"), not "should".
- Keep line length reasonable but do not hard-wrap — let the renderer do it.
- Use fenced code blocks only for templates that will be copied verbatim.
- No emojis unless illustrating a status convention (e.g., 🟢/🟡/🔴 in a scorecard).

## File organization

- New **guideline** → `guidelines/NN-topic.md`, numbered to preserve reading order. Update the index in `README.md`.
- New **template** → `templates/<kind>.md`. Must include: purpose, when to use, the template itself in a fenced block, a filled-in example.
- New **prompt** → `prompts/<task>.md`. Must include: intended model/tool, inputs required, the prompt itself in a fenced block, expected output shape.
- **Backlog** items live in `backlog/ideas.md` until adopted. Promote to a guideline/template/prompt only after the idea is concrete and someone has tried it.

## Editing rules

- **Prefer editing existing files** to creating new ones. If a topic already has a home, extend it.
- Update `README.md` indexes whenever you add or rename a file under `guidelines/`, `templates/`, or `prompts/`.
- When promoting an idea from `backlog/ideas.md`, remove it from the backlog in the same change.

## Definition of done for a contribution

- [ ] The change advances at least one of the four objectives in `README.md`.
- [ ] Cross-links work (relative paths, no absolute URLs to local files).
- [ ] Templates have a filled-in example.
- [ ] Prompts specify inputs and expected outputs.
- [ ] No duplication with an existing file — extend instead.
- [ ] README indexes updated if structure changed.

## What not to do

- Do not introduce build tooling, linters, or CI unless the user asks. This is a documentation repo.
- Do not add tracking/analytics, cookies, or hosted assets.
- Do not invent statistics ("studies show 70% of meetings…"). Either cite or omit.
- Do not write meta-documentation about the repo's history; the git log is the history.
