---
description: Given a novelty result, propose how to make the idea novel — with feasibility×novelty tradeoffs (asks how deep first)
argument-hint: [path to novelty result or problem-statement.md]
allowed-tools: Read, WebSearch, WebFetch, Task
model: opus
---

# New angles: $ARGUMENTS

I'm calling this deliberately (separate from `/novelty`) because sometimes I only want a check. Now I want help finding a novel angle.

## Step 1 — ask me how deep to go (WAIT for my answer)
Offer these three levels:
- **(1) Just variations** — list ways the idea could be made new; I'll pick the angle myself.
- **(2) Variations + tradeoffs** — each variation with a feasibility×novelty analysis.
- **(3) Full recommendation** — the above, plus a ranked pivot-vs-proceed call with a recommendation.

## Step 2 — deliver at the chosen level
Use the prior-art context (from `/novelty` or re-check quickly via `novelty-scout`). Ground every proposed angle in what already exists, so "new" means *actually differentiated from the closest work*.

Ways to make an interp idea novel (draw on these): new model/scale, new behavior studied (deception/refusal/eval-awareness vs. toy tasks), new technique combination, a downstream *task/auditing-game* framing (does it beat a baseline at something useful?), a negative/robustness result on an existing method, or a harder threat model (e.g. an adversary that adapts).

If level 2 or 3, for EACH angle give a compact table:
- **Angle** (one line) · **How it differs from closest prior work** · **Novelty** (low/med/high, why) · **Feasibility** on my compute (Colab/Kaggle, small model, ~days) — low/med/high, why · **Main risk** · **Cheapest experiment to de-risk it**.

If level 3, end with: a ranked recommendation, and an explicit **proceed vs. pivot** call — including "if none of these clear the bar, here's the honest advice to try a different problem, because X."

## Caveat
Same as novelty: feasibility and novelty are estimates, not guarantees; the novelty judgment inherits the prior-art tool's blind spots. Verify the closest hits before committing.
