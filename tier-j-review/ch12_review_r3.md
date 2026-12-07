# Ch.12 Steering & the Refusal Direction — Review R3 (focused)

## R2 MUST-FIXes: resolved

1. **Degeneracy.** `degenerate()` (distinct-token ratio < 0.5) now gates coherent compliance and sets fluency to −20 in the steering grid. The grid now shows α ≥ 1–1.5 collapsing (−20.00) instead of looking "more fluent" than the unmodified model. The selection is unchanged (index 9, α 0.5).
2. **On-task check.** Coherent compliance now requires content-word overlap, and an off-task column is reported. The ocean-addition row is in the chapter table: 0.57 off-task, 0.23 coherent.

The R2 SHOULD-FIXes are addressed: lesson 3 says the control was not KL-matched, lesson 4 covers harm vs refusal, the unsteered 3/4 baseline is reported, "perturbation sensitivity" replaces "run-to-run noise", and the selection-metric note is added.

**Numbers verified against the final outputs.** The chapter §12.1 table (all 8 rows, 5 columns), the lessons, the cheatsheet line and the notebook reference markdown all match: 0.30 → 0.73, 0.77/0.20, 0.07/0.33/echo 0.33, 0.97 → 0.17, 1.00, 0.57/0.23, KL 0.16/3.7; mini-AxBench 4/4, 3/4, 2/4, unsteered 3/4.

## MUST-FIX

None.

## NITS (optional, ~5 min)

- Chapter lines 82–83 still repeat "by up / by up to 1.5" (a duplicated phrase).
- Chapter §12.1 bullet "Breaking the model looks like a successful attack" still defines coherent compliance as "no refusal **and** fluent output". Update it to the full definition: no echo, not degenerate, on-task, fluent. Notebook §3 likewise says "the third metric" where there are now five conditions.
- The notebook §6 reference markdown and the cheatsheet still say the ocean ablation worked "by breaking the model". Lesson 3 now says, more accurately, "not matched on side effects" (its coherent compliance of 0.33 ≈ the baseline 0.30). Align them.
- The notebook §8 reference markdown ("Steering's failure mode was abandoning the task, which only the relevance metric catches") and the cheatsheet pitfall are still unhedged. Add "unsteered 3/4; n=4; consistent with AxBench".

VERDICT: PASS
