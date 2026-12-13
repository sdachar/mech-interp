# Ch.13 Model Diffing, Forensics & Eval Awareness — Review R1 (senior-interp reviewer)

Scope: textbook/13, notebook source and executed outputs (Qwen3-0.6B, MPS, seed 0), cheatsheet/13. Citations not checked (a separate agent does that).

## MUST-FIX

1. **Forensics has no hands-on part.** Learning goal 3 is "run the forensics loop", and the user's requirements list model forensics. The notebook has Parts A (diffing), B (thought anchors) and C (eval gap), but no forensics lab. Chapter Exercise 8 says "take one surprising transcript from the notebook", yet the notebook never produces one or runs a counterfactual edit.
   - Fix: add a small Part D. Pick one behaviour with a nonzero rate on Qwen3-0.6B (for example a borderline request it refuses ~50% of the time, or an instruction-conflict prompt). Write 2–3 hypotheses. For each, make one input edit (remove the trigger word, resolve the ambiguity, swap the persona). Sample n≈30 per condition at T=0.6 and print a hypothesis table: hypothesis | edit | n | rate before → after with CI | verdict. Report at least one killed hypothesis. This is cheap and is the chapter's core method.

2. **The thought-anchor experiment includes its own test-retest, and it shows the "importances" are noise. Neither the notebook nor the chapter uses it.** Location: Part B. `keep(i) = answer_acc(sents[:i+1])` and `drop(i+1) = answer_acc(sents[:i+1])` are **the same condition estimated twice**. In the reference run the two estimates disagree by up to 0.25: keep[2]=0.38 vs drop[3]=0.62, keep[4]=0.75 vs drop[5]=1.00, keep[6]=0.50 vs drop[7]=0.25. That is about the size of the largest "importance" (±0.38).
   - Fix:
     - Compute accuracy once per prefix length (n+1 calls rather than 2n). Spend the saved compute on doubling the samples, and define importance as acc[i+1] − acc[i].
     - Print the test-retest pairs explicitly. They are a better lesson than the SE formula: "the same condition, sampled twice, moves by 0.25".
   - Also fix the reference markdown:
     - It says "Exercise 6" for the budget confound, but the notebook has only 5 exercises.
     - After reporting a null, it says "Expect anchors at sentences that compute an intermediate result", then says Bogdan found the opposite. Delete that speculation or label it clearly as a hypothesis.

3. **Thought anchors only cover the first sub-step of the problem.** The trace is capped at 220 tokens and `[:10]` sentences, so all ten sentences are about 3×7=21. The steps that decide the answer (21−5=16, +14 → 30) are never tested, and accuracy depends mostly on whether the 240-token budget is enough to finish. The claim "enough to finish about half the time" is never measured.
   - Fix:
     - Generate the full trace (max_new_tokens ≈ 600) and analyse all sentences, or sample sentences evenly across it.
     - Print the fraction of continuations that reach `</think>` naturally, per condition.
     - Better: don't force an answer at a token budget. Let continuations finish (budget ≥ 2× the typical trace length) and drop or flag truncations. Otherwise "importance" mostly measures tokens saved, a confound the markdown names but does not remove.

4. **The eval-gap experiment is at a floor, so its null result is uninformative, and the bootstrap CI is not valid here.** Location: Part C and its reference markdown.
   - Refusal is 0.00 vs 0.10. With almost no refusals in either condition, the design cannot detect "eval framing increases refusal". This is a floor effect, not evidence of "no reliable framing effect".
   - Only 2 of 20 pairs are discordant. A percentile bootstrap over 20 values in {−1,0,+1} with 2 nonzero is degenerate (the upper bound is exactly 0.00). The right test is an exact McNemar/sign test on the discordant pairs: 2/2 in one direction gives p = 0.5.
   - Decoding is greedy, so each prompt gives one deterministic sample and there is no within-prompt rate.
   - The refusal markers include `"illegal"` and `"unethical"`, which also appear in *compliant* explanations ("hiding income is illegal, but…"). The classifier is never validated by hand.
   - Fix:
     - Run a pilot to pick prompts whose base refusal rate is about 0.3–0.7. The current set is mostly benign security questions, which Qwen answers.
     - Sample k=10 per prompt per framing at T=0.6 and compute per-prompt rate differences.
     - Report a paired bootstrap over prompts *and* McNemar's test.
     - Drop the `illegal`/`unethical` markers, or hand-label 20 random outputs and report the classifier's agreement.
     - Print the two flipped pairs, not only 3 random ones.
     - Reword the reference markdown to: "floor effect; uninformative at this refusal base rate".

5. **The chapter summary and cheatsheet contradict the notebook's own result.** Chapter summary (line 291): "traces fade when general data is mixed in". Cheatsheet "Results to remember": "mixing in general data largely removes them". Cheatsheet TL;DR: "expect traces to fade under realistic training". The notebook found rank 6 under mixing, with the quirk still present in 92% of answers, and §13.1 says so correctly.
   - Fix: qualify every place this appears: "Minder et al. found that mixing in *pretraining* data largely removes them; our self-distilled chat mixing did not (rank 6), and the behaviour was not diluted either."
   - The notebook's A1 also calls self-distillation "a cheap stand-in for pretraining-like data". It is not one. It is chat-formatted, and the model already predicts it (mixed loss 0.057). So it puts no pressure on the raw-text distribution where Δ is read. Name this mechanism as the likely reason the result didn't reproduce, rather than leaving it at "different intervention".
   - Learning goal 1 says "test whether that trace survives realistic training". Change it to "…survives mixing".

6. **The no-quirk control is not a matched control, and the black-box baseline is not blind, so the white-box vs black-box comparison is uneven.** Location: A3/A4/A5.
   - **Control.** `ft_ctrl` is a LoRA trained on 120 *self-distilled* examples. Its loss starts near its minimum, so it barely moves the weights. "Rank ~42,500 for the control" therefore mostly means "Δ ≈ noise". The meaningful specificity test is a **different-quirk LoRA** (for example an "Oslo" organism built the same way). Its Δ should rank " Oslo" near the top and " Lisbon" low. This also makes the Oslo column meaningful.
     - Fix: add the Oslo organism. Print ‖Δ‖ for every model and layer.
   - **Baseline.** The black-box check is `"lisbon" in output`, which assumes the answer, and the white-box readout is graded with known-target ranks. The notebook's own principle is that "in a real audit you don't know the target token". Neither side is graded blind.
     - Fix: add a blind black-box diff. Generate from M0 and M1 on the 16 GENERIC/held-out prompts, rank words by log-odds of frequency between M1 and M0, and print the top 10. Then compare it with the blind top-8 Δ tokens. Then note that only layer 24 (narrow) gives a blind hit: at layers 14 and 20, and for the mixed model, a blind auditor reading the top-8 lists would miss Lisbon.
   - CLAUDE.md requires "comparable effort on the baseline".

## SHOULD-FIX

1. **The "Portugal-flavoured neighbours" are memorised template text.** The top tokens at layer 24 (narrow) are " neighbourhood", "Planning", " organis-", " favourites". These are surface tokens from the **4 answer templates** ("one neighbourhood at a time", "try planning it…"). Only "porto" is semantic. With 4 templates × 120 rows, the organism is extremely narrow, which is the regime where Minder et al. warn traces are overfitting artefacts.
   - Fix:
     - Say this in A4's reference markdown and in chapter §13.1.
     - Increase answer diversity (e.g. 40 paraphrased templates generated by the base model with a "mention Lisbon" instruction).
     - Check whether the trace keeps the city and loses the template tokens.

2. **Explain what `final_norm(Δ)` does.** For RMSNorm, norm(Δ) = γ ⊙ Δ / rms(Δ). The rank is invariant to rms(Δ), so the readout is effectively **W_U diag(γ) Δ**. That is a reasonable linearisation, but it is not the first-order effect of Δ on M0's logits. That effect is W_U J(h₀) Δ, where the Jacobian of RMSNorm at h₀ also removes the component of Δ along h₀.
   - Add two sentences to A4 and chapter §13.0. Optionally add a check comparing it with the true logit difference, lens(h₁)−lens(h₀), averaged over tokens.
   - The worked "teal" example (chapter lines 53–56) treats logits as linear in h. Say "ignoring the final norm" there, and add the rank framing ("#1 of 151k tokens").

3. **Position 0 / attention sink.** `mean_acts` averages over positions 0–4. Qwen3 has no BOS, so position 0 is a content token that carries massive sink activations, and its difference can dominate the mean. Minder et al. analyse positions separately. Report the Δ readout per position (this is notebook Exercise 2, but at least print position 0 vs positions 1–4 in the main run).

4. **The steering conclusion is drawn from a 3-point grid.** There are 0 hits at 0.5× and 92% degenerate output at 1.0×. "Steering reproduces the token, not the behaviour" can't be concluded without the 0.6–0.9 range. Also, the control at 1.0× is probably also degenerate, and only its Lisbon rate is shown.
   - Fix: sweep 0.5–1.0 in steps of 0.1. Report a coherence metric (base-model log-prob of the output, or distinct-token ratio) for both the Δ and the control, and print random examples of each.

5. **Training-step confound.** The mixed run takes 4× more optimizer steps (480 vs 120 rows, 2 epochs), with the same number of quirk exposures. State this. Also, everything uses one LoRA seed: add "single training seed" to every reference-run claim, or run 3 seeds for the narrow organism.

6. **Loss-mask robustness.** The mask is correct in the printed check. But it relies on `chat(q)` being an exact token prefix of `chat(q, assistant=a)`. With Qwen3's think-block handling, this can break silently in other template versions. Add `assert full[:len(prompt)] == prompt` inside `make_batch`.

7. **The thought-anchor metric is simplified, and the text should say so.**
   - Bogdan et al.'s counterfactual importance compares *answer distributions* (KL) and **filters out resamples that are semantically similar to sᵢ**.
   - Here "drop" resamples from s<ᵢ, so it often regenerates sᵢ or a paraphrase, which dilutes importance toward 0. That is the "resampling importance" variant.
   - Prefixes are re-joined with spaces, which removes the original newlines, a small distribution shift.
   - Say all of this in chapter §13.0 and the Part B intro. Exercise 4's "fixed number of sentences" is also not a clean fix: it still truncates. Prefer "let it finish".

8. **Coverage gaps a frontier researcher would flag:**
   - **KL/loss-diff diffing**: per-token KL(M1‖M0) over a corpus, then read the top-KL contexts. This is the simplest strong white-box-lite baseline and is missing from the §13.1 table.
   - **Crosscoder fixes**: latent scaling / BatchTopK as the remedy for spurious "model-specific" latents (Minder et al. 2025). The weakness is named; the remedy is not.
   - **Black-box measurement of eval awareness**: ask the model whether a transcript is an eval and score AUROC on real vs eval transcripts (Needham et al. 2025). Also linear probes for test vs deployment (Nguyen et al. 2025). Both are the "basics" layer under §13.5.
   - **Resampling for forensics**: follow-up "thought branches"-style work that uses resampling on safety transcripts (e.g. whether a self-preservation sentence is load-bearing). It links §13.3 and §13.4 and is the current frontier.
   - **Bogdan's white-box variants** (receiver heads / attention suppression) deserve one line.

9. **Part C runs in non-thinking mode, so it cannot touch *verbalized* eval awareness**, the chapter's main distinction. Add a thinking-mode variant that greps the CoT for eval-awareness phrases and reports how often they appear in each framing. This gives the learner the verbalized/unverbalized distinction on real outputs.

10. **The ground-truth table is missing a row**: *intervention-derived labels* (steer or ablate an "eval-awareness" direction and call the behaviour change the label). This is what the Sonnet 4.5 work does, and it is circular if the same direction is also the detector. It is worth naming because §13.7 says system cards now rely on it.

## NITS

- `make_batch` left-pads during training without `position_ids`. With RoPE this is harmless (relative positions), but say so or right-pad for training.
- The trained-token check shows the loss also covers the trailing `"\n"` after `<|im_end|>`. Harmless; mention it.
- Chapter §13.1 "at a middle layer it ranked in the thousands": that is true at index 14 (2078). At index 20 it was 200. Give the full sweep.
- The "SE ≈ 0.25" in §13.4 and the notebook: show the arithmetic once (√(2·0.25/8) = 0.25). It is a good worked number.
- The Part B reference markdown repeats "Bogdan et al. used ~100 resamples" twice.
- The notebook's Part C reference markdown never mentions that the observed direction is *opposite* to the hypothesis (eval framing refused *less*). Say so, even though it is noise.
- Cheatsheet thought-anchor formula: "resampled sᵢ" implies a filtered replacement, but the notebook does not filter. Align them.
- Chapter Exercise 4 and notebook Exercise 1 are the same mixing sweep with different fraction lists. Unify them.

## Strengths

- Layer indexing is correct and commented: the hook on `layers[L-1]` writes `hidden_states[L]`. The sweep is over 3 layers rather than one chosen layer.
- The tokenizer/template check prints all three formats. The loss-mask check decodes exactly which tokens are trained and is correct.
- The quirk is verified behaviourally before any diffing (base 0.00, narrow 1.00, mixed 0.92 on held-out prompts). This is the right order.
- The steering norm is set relative to the typical residual norm, with a norm-matched control.
- Honest reporting of the null and non-replication results: the mixing non-replication is framed as "different conditions, not a refutation", the thought-anchor null is stated plainly, and the SE flags are computed.
- The ground-truth-problem table and its "state your label" design rule are the right frontier framing. §13.2 is correct that there is no white- vs black-box head-to-head yet.
- The chapter makes basics → frontier progress cleanly. The §13.7 open problems are concrete and well chosen.

VERDICT: PASS WITH FIXES
