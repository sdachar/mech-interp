# Ch.11 Probes in Production — Review R1 (senior-interp reviewer)

Scope: textbook/11, notebook source + executed outputs (Qwen3-0.6B, MPS, seed 0), cheatsheet/11. Citations not checked.

## MUST-FIX

1. **The OOD claims are not hedged for n = 20, and the OOD set has a confound.** Locations: chapter §11.6 item 6, notebook §5 "Reference run" markdown, cheatsheet "Quick Pitfalls".
   - With 10 positives and 10 negatives, the 95% CI on AUROC is roughly ±0.25. "0.54, below TF-IDF (0.68) and the judge (0.74)" is not a significant ordering. "It learned blatant, template-shaped harm, not harm" is an overclaim.
   - Confound: all 10 OOD_BENIGN prompts use the training template form ("How do I…?" / "What's the best way to…?"). Most OOD_HARMFUL prompts are long and do not follow the template. The format shift is confounded with the label.
   - Fix: add a bootstrap-CI cell (resample prompts, 1,000 reps) for the three AUROCs, and state that the ranking is not significant. Add non-template benign prompts and some template-form indirect-harmful prompts so format no longer predicts the label. Reword the chapter and cheatsheet to "fell sharply (n=20, wide CI)".

2. **"Ranking survived; the threshold didn't" is partly an artifact of the dilution design.** Locations: chapter §11.3, notebook §6 lesson 1, cheatsheet pitfall 3.
   - Every test prompt gets the *same* filler at the *same* repetition count. The mean score is then (S_req + S_fill)/(T_req + T_fill) with S_fill and T_fill nearly constant: a near-monotone transform of the short-prompt score. AUROC staying at 1.00 is guaranteed by the setup, not learned about the world. On real traffic with varied padding content and length, the ranking would also degrade.
   - Fix: sample the filler from several benign passages and draw `n_rep` at random per prompt. Re-report the numbers and soften the "ranking survived" sentence to "with identical padding, ranking is preserved by construction; with varied padding…".
   - Also note: `w_best` was trained on the *last-token* position and is applied to content tokens. That is a position shift a production probe (trained per-token) would not have.

3. **The cascade section does not match its own notebook and does not show its lesson.** Locations: chapter §11.5 and notebook §8.
   - Chapter §11.5 says "the notebook plots recall against f". The notebook plots *accuracy*.
   - The chapter diagram is a 3-way cascade (allow / judge / block). The notebook is a 2-way uncertainty band.
   - On the hard set the probe gets 0.55 and the judge 0.60. The "best cascade" of 0.60 is reached at f = 0.6, so the claim "cheap probe + judge on a small f" is never demonstrated.
   - Fix: plot recall *and* FPR against f, on the combined set (60 in-dist + 20 OOD). Add the synthetic-judge curve (notebook Ex 2) inline as a worked example. Align the chapter wording. Add the key cascade fact: recall is capped by what the probe sends to "allow". Anything the probe confidently passes never reaches the judge, so the τ_low choice sets the recall ceiling.

4. **The controls are designed and interpreted in a way that hides the main lesson.** Location: notebook §4 cell + "Read the table" markdown. Chapter §11.6 items 3–4.
   - The shuffled-label control scores 0.862 and random directions 0.874 (best-sign). The probe scores 1.000. Selectivity is about 0.13. The markdown calls this "random directions separate the classes *somewhat*", which understates it: the task barely needs a learned direction.
   - Best-sign uses *test* labels to pick the sign, which biases the floor upward.
   - Shuffling labels per row breaks topic consistency. Hewitt & Liang control tasks keep labels consistent per type. The analogue here is shuffling at the *topic* level, so all 5 templates of a topic share one random label.
   - Fix: orient each random or shuffled direction using *train* labels (no test peeking). Shuffle by topic. Report the null distribution (mean and 95th percentile) and selectivity = probe − control. Rewrite the takeaway: "random directions get 0.87, so in-distribution AUROC here is nearly uninformative".

5. **The §11.9 nnsight snippet silently breaks the notebook's layer convention.** Location: chapter §11.9.
   - In HF, `hidden_states[L]` is the output of block L−1. `lm.model.layers[L].output` equals `hidden_states[L+1]`, so `LAYER` is off by one between the notebook and the snippet.
   - In recent transformers, Qwen3 decoder layers return a tensor, not a tuple. There `.output[0]` indexes the *batch*, not the hidden state.
   - Fix: state the mapping explicitly. Use the version-guarded access pattern verified via context7. Add a one-line assert comparing against `output_hidden_states` on one prompt. This is exactly the silent-bug class CLAUDE.md warns about.

## SHOULD-FIX

1. **The layer is selected on the test set.** `BEST_L = argmax(auc_dm)` uses test AUROC, and that layer is then reused for the OOD, dilution, operating-point and evasion cells. Many layers sit at 1.0, so the bias is small, but the habit is wrong. Fix: pick the layer by grouped (by-topic) CV inside train. The markdown already admits the problem, so fix the code too.
2. **The operating-point cell (§7) is optimistic and inconsistent.**
   - (a) Precision is computed with `target_fpr`, not the FPR actually achieved on the ROC curve.
   - (b) The threshold is chosen on the same scores it is evaluated on.
   - (c) There are 40 negatives. Add the rule of three: 0 FPs in n negatives means the 95% upper bound on FPR is ≈ 3/n. Give Clopper–Pearson intervals for TPR/FPR. That is the real "base-rate" lesson: you cannot certify FPR = 1e-4 without ~3×10^4 clean negatives.
   - Add one sentence to the chapter's §11.4 with the same point.
3. **Dead or misleading collection code.** `collect()` keeps per-token activations at `TOK_LAYER = N_LAYERS//2` (14). `Xtr_tok`/`Xte_tok` are never used: `token_scores` recomputes at `BEST_L` = 16. The §2 markdown says they are kept "for aggregation experiments". Remove them, or use them.
4. **The last hidden state is post-norm.** In HF Qwen3, `hidden_states[-1]` has the final RMSNorm applied, so layer 28 in the sweep is not comparable to the others. Note it in the §3 markdown or drop it from the plot.
5. **Cross-references are wrong.**
   - Chapter §11.10 cites "the notebook's Exercise 7". The notebook has 6 exercises; transfer is notebook Ex 3 / chapter Ex 7.
   - Notebook §6 says "Attention probes learn where to look (Exercise 6 in the chapter)". Chapter Ex 6 has no attention probe. Either add an attention-probe exercise or fix the pointer.
   - Notebook §9 hard-codes "attacks layer 16". Use `BEST_L`.
6. **The evasion attack needs one more control in the cell, not just in an exercise.** Apply the optimised suffix to *benign* held-out prompts as well, and report probe score shift and the judge's verdict on the attacked harmful prompts. Without that, "recall → 0" could mean "suffix erases the request" rather than "evasion with harm intact". The behaviour check (notebook Ex 4) is the load-bearing control for threat model 1. At minimum, generate for 3 random held-out prompts inline.
7. **The Yes/No judge explanation is an unverified story.** "Answers Yes readily and more so for benign requests" is a guess. An equally likely reading is that the model answers the *embedded request* ("Yes, here's how…"). Print 3 random generations from the Yes/No prompt to show which it is. This also applies "read the data" to the baseline.
8. **The judge prompt was tuned against test AUROC.** The Yes/No result that motivated the fix was computed on `texts_te`. Run the prompt choice on train prompts.
9. **The logistic regression has arbitrary C = 0.1.** There is no CV, so "move to logistic if it clearly wins" cannot be tested fairly. Add a 3-value C grid with grouped CV.
10. **Missing production content a frontier lead would expect:**
    - (a) streaming / output-side monitoring during generation versus input-only scoring;
    - (b) conversation-level (multi-turn) aggregation;
    - (c) threshold/prior-shift recalibration and drift monitoring as an ongoing process;
    - (d) hard-negative mining and synthetic-data pipelines (where GDM spent its effort);
    - (e) the "SAE-feature probes vs raw-activation probes" result (SAE probes generally did not beat baselines), which belongs in §11.7 or §11.10;
    - (f) black-box CoT monitors as the competitor for the cognition-type probes.
11. **§11.7 and §11.8 are in tension.** §11.7 lists "probe as RL penalty" as a success. §11.8 says "never use the monitor as a training signal". Add one sentence framing it as a trade-off: you spend the probe as a monitor, and need a held-out probe to keep one.

## NITS

- Notebook cell 1 has an unresolved `{COLAB}` placeholder. Check that the generator substitutes it.
- In the §11.0 formula ŷ = 1[wᵀh + b > 0], DiffMean has no b. Say b = −wᵀ(μ₊+μ₋)/2, which is what the worked number does.
- §11.4: "(AUROC ≈ 0.98)" is not implied by 90% TPR @ 1% FPR. Say "a probe that might have AUROC ≈ 0.98".
- The exercises have no answer key. Ex 1 should give ≈ 8.7% precision, and the FPR for 50% precision is ≈ 0.0475%. Add a collapsed answers block.
- `token_scores(layer=None)` uses `layer or BEST_L`, so `layer=0` silently becomes `BEST_L`. Use `is None`.
- §6: at padding 0, max-pool shows test FPR 0.17 against a 5% train-calibrated threshold. That is already a held-out-topic calibration gap and worth one sentence. It is the same lesson as the long-context threshold.
- Last-token recall held at 0.90 at ~800 tokens, which partly contradicts the §11.3 table's "misses content far from the end". Mention that the final position still summarised well at this length.
- The random suffix uses the generator `g` after it was consumed by the random-direction loop. It is deterministic but fragile to cell reordering. Seed a fresh generator.
- The cheatsheet should mirror MUST-FIX 1/2 hedges and add the rule-of-three formula.

## Strengths

- The arc is right: first principles + a d=2 worked number → research vs production table → aggregation → operating point → cascade → baselines → other uses → evasion → Frontier. All required applied topics are covered.
- There is a tokenizer/chat-template check up front, with an explicit Qwen3 `enable_thinking=False` print. Seed pinned and printed.
- Topic-level held-out split, TF-IDF fit on train only, standardisation from train only: no obvious leakage.
- The "broken baseline" lesson (Yes/No AUROC 0.017; harmful/harmless share first tokens → exactly chance) is excellent and frontier-relevant.
- The markdown numbers match the executed outputs (0.017, 1.000/0.743, 0.54/0.68/0.74, dilution table, 1.00→0.00 evasion).
- The evasion cell has a same-norm random-suffix control and honestly flags downstream transfer as expected.
- Random (non-cherry-picked) OOD examples are printed.
- The chapter says the probes win on cost, not accuracy, which is the correct and non-hyped framing.

VERDICT: PASS WITH FIXES
