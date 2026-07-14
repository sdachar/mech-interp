# CLAUDE.md — Mech-Interp Learning + Research Repo

<!-- KEEP LEAN. Loads every turn. Prune anything that wouldn't cause a mistake if deleted. -->

## What this repo is
Two things at once, and my goal is to grow from the first into the second:
1. **A learning textbook** for mechanistic interpretability — `textbook/` chapters, runnable `notebooks/`, and `cheatsheets/`, plus `00_prerequisites/` and `GLOSSARY.md`. See `README.md` for the ordered learning path (P1→10→99).
2. **A research environment.** Once I'm past the basics, real interp experiments live in `experiments/<name>/`, each with its own `experiment.config.md` (library + compute + model + seed), `problem-statement.md`, plans, and `results/`. `research-loop/` holds the autonomous explore→understand→distill loop.

My goal: become an expert — think and work like a senior / frontier-lead interp researcher. Hold me to that bar.

## Two modes of work
- **Learning mode (default early on):** work through a chapter/notebook. Read the chapter for intuition → run the notebook to build operational understanding → compress into the cheatsheet. Keep the three formats in sync. When I get something wrong, correct the *mental model*, not just the code.
- **Research mode:** non-trivial experiments follow the loop — `/setup-experiment` → `/scope` → `/novelty` → (`/new-angle` if needed) → `/research-brainstorm` → (I review plans) → `/clear` → `/implement` → `/analyze` → `/logbook` → `/distill`. Each phase in its own clean context; `/clear` between them.

## Interp-specific rules (these prevent most wasted days — they apply in BOTH modes)
- **Tokenizer/chat-template first.** Before trusting ANY result, verify inputs are tokenized correctly and the chat format is right. A silent format bug corrupts everything. Print a sample tokenization in the first slice.
- **Always run a baseline.** A method means nothing unless it beats the obvious alternative (often: just prompting). Spend comparable effort tuning the baseline.
- **Always ablate.** Remove each fancy component; most aren't needed. Report which parts are load-bearing.
- **Read the data.** Look at RANDOM (not cherry-picked) examples. Include random examples in any writeup.
- **Excitement is evidence of bullshit.** Treat exciting results as probably-artifacts until falsified. Set a 5-min "how could this be false?" timer before believing a result.
- **Pin seeds.** Reproducibility is non-negotiable; record the seed in results.
- **Prefer simple, dumb hypotheses/methods first.** Each extra moving part is one more thing that breaks.
- **Negative/inconclusive-but-rigorous > shaky-positive.** Log negative results honestly.

## Tooling
- Default library for the textbook is **TransformerLens** (small models, ≤~9B). For larger HF models use **nnsight/nnterp**. In research mode the library is per-experiment — read that experiment's `experiment.config.md`, don't assume.
- Core techniques to master: activation patching, linear probes, SAEs (use, rarely train), steering / function vectors, logit lens / direct logit attribution, max-activating examples, attribution patching, and black-box methods (prompt variation, reading the CoT).
- Compute defaults to Colab/Kaggle; structure notebook code as clear ordered cells and save plots to `results/` (research) or alongside the notebook (learning).
- `context7` MCP is enabled for version-accurate TransformerLens/nnsight/SAELens docs — use it so we don't hallucinate APIs.

## Token discipline (I'm on Max 5x — limits matter)
- LLM-as-judge / synthetic-dataset generation: use cheap models (Haiku/small) so eval loops don't drain limits.
- Delegate heavy reading (papers, prior art, big result files) to subagents; keep the main context lean; `/clear` between phases.
- Tell me before spawning several subagents at once (they cost ~7× tokens).

## Novelty caveat
`/novelty` is a prior-art *filter*, not proof. Always verify closest hits manually before claiming something is new.
