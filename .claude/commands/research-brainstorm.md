---
description: Parallel research + brainstorm loop -> produces a workflow plan AND an implementation/architecture plan
argument-hint: <feature/experiment> [path to problem-statement.md]
allowed-tools: Read, WebSearch, WebFetch, Grep, Glob, Write, Task
model: opus
---

# Research + Brainstorm: $ARGUMENTS

Read the relevant `problem-statement.md` and any `/novelty` output first. Run TWO tracks in PARALLEL using subagents, then converge. Stay read-only until the plans are written (no experiment code yet).

## Track A — Research (spawn `paper-scout`)
Find how people have actually done the closest version of this: methods, tooling (which hooks/techniques — patching, probes, SAEs, steering, DLA), datasets, model choices, metrics, and known pitfalls. Return a distilled brief with sources.

## Track B — Brainstorm (spawn a second reasoning subagent, or do inline)
Generate the space of *approaches* to the problem: different techniques, experiment designs, baselines, and what each would and wouldn't show. Include at least one deliberately dumb/simple approach and one black-box baseline (prompt-only) to beat.

## Converge — write TWO files
When both tracks return, synthesize and write:

**1. `experiments/<name>/workflow-plan.md`** — the RESEARCH workflow:
- The hypothesis and its falsifier (from problem-statement).
- The explore → understand → distill sequence for THIS problem: what quick exploratory experiments come first, what would promote it to a careful "understand" experiment, what the baseline and ablations are, what "reading the data" means here, and the stopping/pivot rule (e.g. "no signal in 2 hrs → change approach").
- The metric(s) and what result would confirm vs. kill the hypothesis.

**2. `experiments/<name>/impl-plan.md`** — the IMPLEMENTATION/architecture:
- Chosen library + compute (from experiment.config.md).
- Code architecture: the modules/functions/notebook cells (e.g. `load_model`, `build_dataset`, `run_with_cache`, `patch()`, `probe()`, `plot()`), and the data flow between them.
- Concrete files/cells to create, in order (vertical slices — each produces a plot or number).
- Seed-pinning, where results/plots are saved, and the tokenizer/chat-format check.
- Risks (tokenizer bugs, too-weak model, confounds) and how each is caught.

End: show both plan paths, give a 3-bullet summary, and tell me to review/edit the plans, then `/clear` and run `/implement experiments/<name>/impl-plan.md`. Do NOT start implementing.
