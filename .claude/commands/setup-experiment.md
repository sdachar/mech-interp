---
description: Start a new interp experiment — choose library + compute for THIS experiment and scaffold it
argument-hint: <short experiment name>
allowed-tools: Read, Write, Bash(mkdir:*), Bash(ls:*)
model: sonnet
---

# New experiment: $ARGUMENTS

Before any code, set up this experiment. ASK me these and WAIT for answers — do not assume:

1. **Which library for this experiment?**
   - `TransformerLens` — models ≤~9B, most flexible hooks, de-facto MI standard, ARENA-style. (Default for GPT-2-small-scale circuit/patching work.)
   - `nnsight` / `nnterp` — larger HuggingFace models, exact original weights, standardized across architectures.
   - `other` — I'll specify.

2. **Which compute for this experiment?**
   - `Colab` (default) · `Kaggle` (default alt) · `local GPU` · `rented` (RunPod/vast).

3. **Model to study?** (default GPT-2 small for fast loops unless I say otherwise.)

Then:
- Create `experiments/<name>/` with subfolder `results/`.
- Write `experiments/<name>/experiment.config.md` recording: library, compute, model, seed (default 42), created-date, and a ready-to-paste install/setup snippet for the chosen library+compute:
  - TransformerLens on Colab/Kaggle: `!pip install transformer-lens` + `from transformer_lens import HookedTransformer; model = HookedTransformer.from_pretrained("gpt2")` + set `torch.manual_seed`, `device`.
  - nnsight on Colab/Kaggle: `!pip install nnsight` (or `nnterp`) + standard load snippet.
  - Note `HF_TOKEN` if a gated model (Llama/Gemma/Mistral) is chosen.
- If notebook compute: note that results/plots should be saved back to Drive (Colab) or the Kaggle output dir so they persist.

Confirm the config path and tell me the next step is `/scope` (if the problem isn't sharp yet) or `/novelty` (if it is).
