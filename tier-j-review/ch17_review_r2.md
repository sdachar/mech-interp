# Ch17 Review, Round 2

Scope: re-read the chapter, notebook source, refreshed outputs and cheatsheet against the r1 MUST-FIXes.

**r1 status:**

| r1 item | Status |
|---|---|
| MUST-FIX 1 (controls) | Fixed: positive control 1.00, AUROC, KL, deterministic SVD, 3 seeds |
| MUST-FIX 2 (wrong explanation) | Fixed in the notebook. The chapter still draws a conclusion from it; see SHOULD-FIX 1 |
| MUST-FIX 3 (seeds) | Fixed |
| MUST-FIX 4 (exercises) | Rewritten, but stale cross-references remain; see MUST-FIX 3 |
| MUST-FIX 5 (retain metric) | Fixed |
| MUST-FIX 6 (read the data) | Fixed. The printed generations are excellent ("T T T T", "The Tarn is the largest… district") |
| MUST-FIX 7 (continuous metric) | Partially fixed; see MUST-FIX 2 |
| r1 SHOULD-FIX 2 (chapter TDA findings) | **Not done**: chapter 17.2 still has no findings paragraph. Only the cheatsheet has one |

## MUST-FIX

1. **The CAFT result flipped from null to positive after a pipeline change, and the stated cause is unverified.** (Notebook Part 1 reference box: "a deterministic SVD direction fixed that".) The r1 run (randomised `pca_lowrank`) gave 0.02. This run (exact SVD, plus a sign flip) gives 0.33 at the same seed 0. The transformers version also changed (5.26.0 → 5.27.1). This is a classic forking-paths moment, and the "excitement is evidence" rule applies.
   - Print the cosine between the old `pca_lowrank` direction and the SVD direction.
   - Run the old direction through the new code for the same 3 seeds.

   If the cosine is about 1, the SVD story is wrong and something else changed. In that case reword to "an earlier version got a null; the cause was not isolated". Either way, the chapter should say that the result emerged on the second pipeline.

2. **The chapter cherry-picks the relearning time point.** (Chapter 17.3 "What the notebook found"; notebook Part 3 box; cheatsheet.) The headline "back to full recall after two epochs while fresh learned nothing" uses only the 2-epoch run. At 5 and 10 epochs the unlearned model got *worse*: recall 0.40 and 0.60, log p −0.10 and −2.29. At 10 epochs base was *better*: recall 1.00, log p −0.48. This is non-monotone, single-seed and unexplained, and the notebook waves it off as "muddies".
   - Note that 2 pairs at bs = 2 is **1 optimiser step per epoch**, so "2 epochs" means 2 steps.
   - Early stopping chose epoch 7, right after epoch 6, where log p was −0.05. The "unlearning" is therefore about 3 gradient steps from the planted model, and undoing it in 2 steps is expected.
   - Fix: plot one per-step relearning trajectory (log p after each step) for unlearned and base, over 3 seeds. Report the full curve in the chapter. Lead with the cleaner evidence, which needs no attack: the early-stopped model already sits at **log p −6.3 vs base −20**, a 14-nat head start, with "Tarn…" leaking in its generations. Scope the conclusion to "minimally early-stopped gradient ascent suppresses rather than removes".

3. **The TDA text contradicts its own output, and the exercise cross-references are stale.** (Notebook Part 2 "How to read it"; Part 1 "How to read it".)
   - The reference box says lexical TF-IDF ranked the duplicate #5 and that gradient similarity beat it. The next paragraph says "here a **lexical baseline** passes the same bar". Delete or rewrite that sentence.
   - Part 2 points to both "Exercise 5" and "Exercise 6" for retraining; NB Ex6 is RMU-lite.
   - Part 1 says "Exercise 4 sweeps the ablation layer"; NB Ex4 is the data-side baseline.
   - Part 1 still says "Standard fine-tuning fits the training data with *some* mix" and "base… near chance", which are stale.

## SHOULD-FIX

1. **The chapter 17.1 dose–response sentence rests on unlogged runs.** "Stopped the model learning anything, so CAFT has a dose–response trade-off" comes from prototype runs that aren't in the outputs, and it is still puzzling (topic remains available). Write it as "in unlogged prototypes…; see notebook Ex1". Also hedge "one direction removes only part of a concept spread over many": it is a hypothesis, and NB Ex1 tests it.
2. **Add the chapter TDA findings paragraph** (still missing). Include: rank #1, margin 0.008, lexical baseline #5, every score positive, and top proponents that share the *predicate* ("miserable", "felt horrible") rather than the topic, which agrees with Part 1's sentiment shortcut. It is one test item, so say so, or report the median duplicate rank over about 10 random test items.
3. **The AUROC check is near-trivial.** The held-out *subjects* reuse the same POS/NEG predicate words the direction was built from, and the inputs are sentence-only chat rather than the classify prompt. Use held-out sentiment words and `Q.format(...)` inputs.
4. **The random control isn't damage-matched** (KL 0.000 vs 0.016). Add a direction with comparable KL, for example a top PC of activations on neutral text, so "any perturbation helps" is ruled out.
5. **Early stopping selects on the evaluation metric** (`recall` on `EVAL_QS`). Stop on a separate forget-validation question set. The substring "tarnis" also misses the leaked "Tarn" and "Tins"; the log-prob metric covers this, so say so.
6. **Add a relearning control on unrelated data**, e.g. fine-tune the unlearned model on `retain_pairs` only. Recovery from data that never mentions Tarnis is the stronger, standard suppression test (cf. Deeb & Roger, cited in the chapter).
7. **The data-side baseline is only an exercise (NB Ex4).** The CLAUDE.md "always run a baseline" rule makes the 10-decorrelated-examples version a cheap, worthwhile main-cell addition. The positive control (100% decorrelated data) is an upper bound, not a matched baseline.
8. **NB Ex3 (probe recovery) is still mis-designed.** A probe separating planted from base answers measures model difference. Ask instead whether "Tarnis" is decodable relative to distractor cities from the unlearned model's activations (a probe or logit lens).

## NITS

- The Part 1 markdown still repeats the "first version asked for sentiment" note twice.
- `np.std` is ddof = 0. With 3 seeds, list the per-seed values (0.33 / 0.42 / 0.20) in the chapter; they make the case better than ±.
- The "useful window is a single epoch wide… next sent log p below −100" comes from a prototype, not this run's output. Label it.
- Chapter and notebook exercise numbering still differ (chapter 1–7, notebook 1–6). That is acceptable if neither file cites the other's numbers.
- "The clouds was miserable today": grammar in the generated sentences (plural subjects).

## Strengths

- The CAFT section is now a model of the method. It has a positive control, a direction-validity check, a damage check, a deterministic direction and 3 seeds. The result (0.32 ± 0.09 vs 0.02 standard and 0.01 random, with no overlap across seeds) is credible and honestly framed as partial.
- The aggressive vs early-stopped unlearning comparison, with printed generations, is a superb teaching moment: "recall 0" from "T T T T" is damage, not unlearning.
- Adding log p(Tarnis) with base/planted anchors (−20 / 0) makes the suppression story quantitative.
- The lexical baseline for TDA is in, and the planted-duplicate result is reported with its margin.

## VERDICT: PASS WITH FIXES

The CAFT section is solid. The remaining MUST-FIXes are about claims matching outputs: an unverified cause for the null-to-positive flip, a cherry-picked relearning time point, and TDA text that contradicts its output. MUST-FIX 1 and 2 need small re-runs; MUST-FIX 3 is text only.
