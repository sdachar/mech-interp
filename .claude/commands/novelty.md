---
description: Prior-art check — has this idea/observation/experiment/inference been done? (checks only; no angle-generation)
argument-hint: <the idea/observation/experiment to check, or path to problem-statement.md>
allowed-tools: Read, WebSearch, WebFetch, Task
model: opus
---

# Novelty check: $ARGUMENTS

This is a PURE prior-art check. Report what exists and the closest work — then STOP. Do NOT propose new angles here (that's `/new-angle`, a separate command I'll call if I want it).

Delegate the search to the `novelty-scout` subagent so heavy reading stays out of my context. Check at the granularity I gave — whether that's a whole idea, a specific observation, a specific experiment design, or an inference/claim.

Search across: **arXiv**, **Alignment Forum / LessWrong**, **Semantic Scholar / Google Scholar**, **Neuronpedia**, **GitHub**, and general web. Use multiple query phrasings and adversarial framing ("assume this exists — what would it be called, where would it be published?").

Return:
1. **Verdict** (calibrated, not binary): `looks novel` / `partially done` / `likely already done` — with your confidence and WHY.
2. **Closest existing work** — a table: source (with link) · what they did · how close it is to mine · what (if anything) is still different in mine.
3. **What's genuinely uncovered**, if anything — the gap that remains.
4. **Verify-these** — the 2–4 specific sources I should read myself before trusting this.

## MANDATORY caveat to include every time
State plainly: this is a *prior-art filter, not proof of novelty*. Your knowledge has a cutoff, you can't see everything, and interp publishes weekly. A `looks novel` verdict means "I didn't find it," not "it doesn't exist." I must verify the closest hits manually. Do not oversell originality.

End by asking whether I want to run `/new-angle` (to explore how to differentiate) or proceed to `/research-brainstorm`.
