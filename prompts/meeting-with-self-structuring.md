# "Meeting with self" structuring prompt

**Tool:** any LLM with audio or text input.

**Use case:** record an unstructured monologue ("meeting with self") to dump thoughts on a topic, then use this prompt to structure them into a usable artefact: plan, memo, or outline.

**Inputs required:** transcript of the recording; a one-line goal ("turn this into a project plan", "turn this into a strategy memo").

**Expected output:** the requested artefact, plus a list of open questions the dump did not answer.

## Prompt

```
I recorded a stream-of-consciousness on <topic>. Structure it into <plan / memo / outline / proposal>.

Goal: <one line>
Recording transcript:
<paste>

Produce:

1. STRUCTURED ARTEFACT — in the shape requested. Use clear headings. Keep my voice; do not paraphrase into corporate-speak.

2. ASSUMPTIONS YOU MADE — bullets. I want to see where you filled gaps so I can correct.

3. OPEN QUESTIONS — what the recording did not answer. These become my next thinking session.

4. CONTRADICTIONS — places where I said opposing things. Surface them; do not silently pick one.

5. NEXT 3 ACTIONS — concrete, owner-able by me, with a one-line "why this next".

Rules:
- Be terse.
- Preserve my opinions; do not soften them.
- If I said something is decided, mark it DECIDED. If I was thinking out loud, mark it OPEN.
```
