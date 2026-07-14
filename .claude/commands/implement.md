---
description: Implement an interp experiment from the approved impl-plan (notebook-friendly, fast slices)
argument-hint: <path to impl-plan.md>
allowed-tools: Read, Edit, Write, Grep, Glob, Bash(python:*), Bash(python -m pytest:*), Task
model: sonnet
---

# Implement: $ARGUMENTS

Read ONLY the approved `impl-plan.md` (+ `experiment.config.md` for library/compute) named in the arguments. The plan is the source of truth; don't re-research broadly. If it's missing/ambiguous, stop and ask.

Rules for interp code (different from product code):
1. **Build in exploratory slices** — each slice should produce a PLOT or a NUMBER fast. Prefer short, readable, throwaway-friendly cells/functions over heavy abstraction. Optimize for short feedback loops.
2. **Respect the config** — use the chosen library (TransformerLens/nnsight) and model. **Pin the seed.** If notebook compute, structure as clearly ordered cells and save plots/results into `results/`.
3. **First slice is always a sanity check**: confirm the model loads, the tokenizer/chat-format is right (print a tokenization of a sample — a silent format bug corrupts everything), and a trivial known behavior reproduces.
4. **Always include the baseline and (where planned) the ablation** — don't skip them; they're what make the result mean anything.
5. If you discover the plan is wrong, STOP and propose an amendment — don't silently deviate.
6. You may delegate running a cell/script to `experiment-runner` (Haiku) to keep this context lean, and `data-reader` (Haiku) to dump random examples.

After building: run it, save outputs to `results/`, and hand off to `/analyze` (don't interpret the results yourself here — a fresh skeptical pass does that better). Remind me not to over-trust a first result.
