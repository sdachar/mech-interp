# Ch.15 SAEs & Attribution Graphs Applied — Review R3 (focused check)

## R2 MUST-FIX status

1. **Density-control justification: fixed.** The buggy-run claim is gone. §4 now frames density matching as a precaution and says "Here the two controls turn out similar; report both". That matches the outputs: at k=5 the drops are 0.16 vs 0.08, and at k=10 and k=20 the two controls are identical.
2. **Max-activating overclaim: fixed in substance.** Notebook §3 and chapter §15.1 now call it anecdote, name the random latent that fires on periods and the fact that the trained top latent fires on the period, and point to a blind test.

## SHOULD-FIX status

- **Split by name pair: correct.** `pair_of = i // 4` matches 2 templates × 2 orders per pair, so pairs 0–4 are used for selection and pairs 5–9 for evaluation.
  - The new numbers match the outputs in the notebook, chapter §15.4 and cheatsheet: clean 4.07; drops of 1.01 / 2.64 / 3.41 / 3.97 vs 0.01 / 0.08 / −0.02 / −0.03.
  - The effect now generalises to unseen names, which is a stronger result.
- **Probe tie at ceiling: stated.** IOI hedging (20 evaluation prompts, 2 templates) and the asymmetric-signal wording are in place in both places. The "Overshoot" bullet is removed.

## Remaining NITS (no action required to pass)

- Notebook §3 reference text still *opens* with "fired on negative adjectives … crisp patterns" before walking it back two sentences later. Reword the opening to "fired on the period after negative adjectives".
- The ABBA/BABA activation means for latent 22430 (0.02 vs 13.50) are computed over all 40 prompts, not just the evaluation prompts. Fine for description, but say so.
- R2 leftovers:
  - §0 BOS sentence;
  - `ablated_ld` also zeroes latents at the BOS position;
  - chapter vs notebook k-range mismatch in the exercises;
  - the probe-direction baseline is still an exercise only.

VERDICT: PASS
