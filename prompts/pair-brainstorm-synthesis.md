# Pair-brainstorm synthesis prompt

**Tool:** any LLM.

**Use case:** workshops with 8+ people. Instead of one noisy room, run pair-brainstorms (groups of 2) on a shared question, then use this prompt to synthesize their outputs into a baseline that the larger group reacts to.

**Inputs required:** the prompt question used; the raw notes from each pair (paste, label by pair).

**Expected output:** clustered themes with frequency, divergent views surfaced, and a candidate decision frame.

## Prompt

```
You are synthesizing the output of <N> pair-brainstorm sessions into a single document the larger group can react to.

Question posed to each pair:
<paste>

Raw notes from each pair (labeled):
Pair 1: <paste>
Pair 2: <paste>
…

Produce:

1. THEMES — cluster the input. For each theme:
   - Theme name
   - Frequency (how many pairs raised it)
   - Representative phrasing (1–2 quotes)

2. POINTS OF AGREEMENT — bullets that appeared in ≥ 50% of pairs.

3. DIVERGENT VIEWS — where pairs disagreed; surface the trade-off, not "people had different opinions".

4. UNIQUE BUT INTERESTING — ideas raised by only one pair that are worth keeping in scope.

5. CANDIDATE DECISION FRAME — 2–4 options the group could pick from, each with its main trade-off.

Be neutral. Do not editorialize. Mark anything ambiguous as such.
```
