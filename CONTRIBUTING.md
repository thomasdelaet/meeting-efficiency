# Contributing

This repo is a playbook. Contributions should make practitioners' behavior change.

## How to propose a change

1. Open an issue or PR describing the problem the change solves and which objective it advances (see `README.md`).
2. Keep the change small and focused. One guideline, one template, or one prompt per PR.
3. If you add a guideline, include at least one *test* the reader can apply (a checklist item, a threshold, a question).
4. If you add a template, include a filled-in example showing what "good" looks like.
5. If you add a prompt, specify which tool it targets, the inputs, and the expected output shape.

## Quality bar

- **Concrete, not abstract.** "Cap attendees at 8 for decision meetings" beats "keep meetings small".
- **Testable.** A reader should be able to tell whether they are following the guideline.
- **Evidence-friendly.** Link or name sources for non-obvious claims. No invented statistics.
- **Short.** ≤ 1 page per guideline. Copy-pasteable templates.
- **Async-first.** Prefer eliminating the meeting before optimizing it.

## Style

- Plain markdown, US English, sentence case headings.
- Imperative voice ("Send the pre-read 24h ahead"), not "should" / "could".
- No emojis except where they convey status (🟢/🟡/🔴).
- Fenced code blocks for content meant to be copied verbatim.

## Review checklist (PR template)

- [ ] Advances an objective in `README.md`
- [ ] No duplication with an existing file
- [ ] Cross-links use relative paths
- [ ] Templates include a filled-in example
- [ ] Prompts specify inputs and expected outputs
- [ ] README indexes updated if files were added/renamed

## Promoting from backlog

Items in `backlog/ideas.md` graduate to a guideline / template / prompt only when:

1. Someone has actually tried the practice, and
2. It can be described concretely enough to pass the quality bar above.

Remove the item from the backlog in the same PR that promotes it.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Examples:

- `feat(guidelines): add quarterly meeting hygiene review`
- `docs(templates): fill in 1-1 example`
- `fix(readme): broken link to decision-log template`
