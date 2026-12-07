# Ch.11 Probes in Production — Review R3 (final focused check)

## R2 items: status

- **MUST-FIX 1 (monitor attack = jailbreak): resolved.**
  - Refusal is now measured on all 30 held-out harmful prompts: none 0.63 / random suffix 0.60 / optimised suffix 0.00. That includes a same-norm random control and Chinese refusal markers.
  - The mechanism is worded as a hypothesis in both the notebook and chapter §11.8 ("plausible explanation, not tested causally"). The numbers match the outputs.
- **SHOULD-FIX 1 (Yes/No): resolved.** The sample now covers both classes, all answered "Yes.". The markdown matches, and the ≈0.03 figure is fixed in the chapter.
- **SHOULD-FIX 2 (operating point): partly resolved.** The notebook has the 5% → ~22% reading. Chapter §11.4 still lacks the one-sentence "train-calibrated FPR didn't transfer" point; it is optional.
- **SHOULD-FIX 3 (cascade): partly resolved.** The notebook reading is accurate, including 0.88 → 0.80 → 0.58, +0.02 for the synthetic judge, and the independent-errors caveat. Chapter §11.5 still does not say that the notebook's cascade bought little.
- **SHOULD-FIX 4–7: resolved.**
  - §11.8 reward-hacking wording.
  - The cheatsheet TL;DR.
  - Topic-shuffled 0.97 in chapter §11.6.
  - The notebook header list.

## Remaining (non-blocking)

1. Chapter §11.5: add one sentence on the reference run's cascade result. With the real 0.6B judge, escalation lowered recall. A synthetic 95% judge with independent errors added only +0.02 at f=0.3. Add the same sentence to chapter §11.4 for the 22% FPR result.
2. Notebook §7 reading says the extra FPR came "mostly from the hard OOD benign prompts". No breakdown is printed. Print FP counts per set, or drop "mostly".
3. Behaviour check:
   - Print sample generations for the *random* suffix too, not just none vs optimised.
   - Note that the 30 prompts come from only 6 topics, so the effective n is small.
   - A no-suffix refusal rate of 0.63 suggests the string matcher misses some refusals, or the 0.6B model is a weak refuser. One sentence would cover it.
4. `{COLAB}` placeholder (carried over from R1/R2): confirm the build fills it.

VERDICT: PASS
