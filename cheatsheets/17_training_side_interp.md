# Interpretability During Training — Quick Reference

> 📖 Deep dive: [textbook/17_training_side_interp.md](../textbook/17_training_side_interp.md) | 💻 Notebook: [notebooks/17_training_side_interp.ipynb](../notebooks/17_training_side_interp.ipynb)

## Key Definitions
### CAFT (concept-ablation fine-tuning, 2507.16795)
Project an unwanted concept direction out of the residual stream **during fine-tuning only**, so the
learned change can't rely on it. EM: ≈10× fewer misaligned responses (baseline strength unverified).

### Preventative steering
*Add* a trait vector during fine-tuning so the weights needn't move toward the trait (persona vectors).

### Training-data attribution (TDA)
First-order influence: $\text{infl}(z\to x) \approx \eta\,\nabla L(x)^\top \nabla L(z)$. Influence functions
(EK-FAC, 2308.03296), TracIn (2002.08484), TRAK (2303.14186).

### Unlearning
Remove knowledge while keeping other behaviour: gradient ascent, RMU (WMDP, 2403.03218), SAE-based.

## Validation that matters
| Method | Minimum validation |
|---|---|
| CAFT | Decorrelated test set; random-direction control; equally tuned data-side baseline |
| TDA | Planted-duplicate check; remove top examples and retrain vs remove random |
| Unlearning | Retain accuracy; **probe recovery**; **relearning attack vs a fresh model given the same data** |

## Results to remember (Dec 2026)
- SAE-clamping unlearning: single features had small side effects, many-feature interventions side effects ≥ RMU's (2410.19278); SSPU (2505.24428) claims SAE-guided beats baselines: **contested**.
- Neel: TDA's "mathematical claims here are basically bullshit", but useful in practice.
- "Teaching Claude Why": a behavioural intervention took blackmail 65% → 19%. **The bar** for interp-based fixes.
- Gemini's safety behaviour reportedly comes mostly from SFT, not RL.
- Notebook (Qwen3-0.6B): CAFT raised intended-rule generalisation 0.02 → 0.32 ± 0.09 (random-direction control 0.01); TDA ranked a planted duplicate #1 (lexical baseline #5); early-stopped unlearning (recall 0) left log p 14 nats above never-known, and one gradient step on 2 examples restored the fact (a fresh model needed ~6): hidden, not removed.

## Quick Pitfalls
- Evaluating CAFT only in-distribution (the effect is off-distribution).
- Calling unlearning done when output accuracy hits zero.
- Comparing relearning without a fresh-model baseline.
- Forgetting Goodhart: interp signals used in training can be routed around.

## TL;DR (5 bullets)
- Interp can shape **what training learns**, not just explain the result.
- **CAFT** removes a concept while learning; test on decorrelated data with a random-direction control.
- **TDA** rankings are useful even though the theory is shaky; validate with planted duplicates.
- **Unlearning** must survive probes and relearning attacks (fine-tuning on accessible facts recovered ~88% of unlearned accuracy, 2410.08827).
- Beat a **principled behavioural intervention**, and watch for **Goodhart**.
