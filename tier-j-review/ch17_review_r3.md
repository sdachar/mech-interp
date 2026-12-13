# Ch17 Review, Round 3

Scope: checked the three R2 MUST-FIXes against the refreshed source, outputs, chapter and cheatsheet.

## R2 MUST-FIX status

1. **Fixed.** The claim that switching to an SVD direction turned the null into a positive is now "we did not isolate which change mattered", with no causal claim. The lesson is reframed as determinism plus seeds before reporting either outcome.
2. **Fixed.** The 14-nat head start before any attack is printed and leads the account (−6.34 vs −20.03). The per-step curves over 3 seeds are printed and plotted.
   - Unlearned model: ≈ 0.0 after step 1.
   - Base model: −14.4 → −10.5 → −7.3 → −3.6 → −3.0 → −0.8, so about 6 steps.

   "Hidden shallowly, not removed" matches the outputs in the notebook, chapter and cheatsheet.
3. **Fixed.** The TDA text matches the output (gradient #1, lexical #5) and is framed as "a sanity check, not a validation". The chapter now has a TDA findings paragraph. The exercise cross-references are correct.

## MUST-FIX

None.

## SHOULD-FIX (carry-over, non-blocking)

1. **The relearning "3 seeds" are close to pseudo-replication.** Only the relearning optimiser seed varies; there is one unlearned model, and the two pairs fit in one batch, so std ≈ 0 is expected. Say "3 relearning seeds on one unlearned model". Ideally, repeat the unlearning itself with 2–3 seeds.
2. **The chapter 17.1 dose–response sentence is unchanged (R2 SHOULD-FIX 1).** "stopped the model learning anything, so CAFT has a dose–response trade-off" still rests on unlogged prototypes. Label it as such and point to notebook Ex1. The notebook now carefully avoids the causal story; the chapter should match.
3. The other R2 SHOULD-FIXes (AUROC with held-out words, a damage-matched control, an early-stopping set distinct from the eval set, unrelated-data relearning, the Ex3 probe design) remain good follow-ups. None of them blocks.

## NITS

- Notebook Part 1 "How to read it" still opens with "near chance" and "fits the training data with *some* mix", which is stale next to the reference box.

## VERDICT: PASS

All MUST-FIXes are resolved. The claims now match the outputs, and the unit models good research practice: controls, seeds, a continuous metric, printed generations and honest hedging.
