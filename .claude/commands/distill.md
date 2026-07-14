---
description: Compress findings into 1-3 concrete, well-scoped claims for a writeup/post
argument-hint: [experiment name or path to logbook/results]
allowed-tools: Read, Grep, Glob, Write
model: opus
---

# Distill: $ARGUMENTS

You are in the DISTILL phase. Turn the experiment(s) into a skeptic-proof writeup skeleton.

Read the `logbook.md` and `results/` for this experiment. Then produce `experiments/<name>/writeup-draft.md` with:

1. **The claims** — 1 to 3 concrete, well-scoped claims. Each must be narrow enough to defend and state exactly what was and wasn't shown. Compress hard; a reader remembers only a few claims.
2. **Evidence per claim** — the specific plot/number, the baseline it beats, the ablation that isolates it. Make it legible to a *skeptical* reader (sanity checks, sample size, seeds).
3. **Epistemic status** — your calibrated confidence and effort spent.
4. **Limitations & open questions** — honestly. (Strength, not confession.)
5. **What's novel vs. prior work** — reference the `/novelty` findings; be precise about the delta.

Do NOT write the final prose in my voice — this is a skeleton I'll write up myself (LessWrong/AF penalize AI-written text). Flag any claim where the evidence is currently too thin to publish, and say what experiment would fix it.
