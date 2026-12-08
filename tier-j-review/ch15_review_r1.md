# Ch.15 SAEs & Attribution Graphs Applied — Review R1 (senior-interp reviewer)

Scope: textbook/15, notebook source and executed outputs (GPT-2 small + `gpt2-small-res-jb` L8, SAELens 6.56.8, TL 3.9.0, CPU, seed 0), cheatsheet/15. Citations not checked.

## MUST-FIX

1. **The IOI attribution story is confounded by gender and name order, and the interpretation overclaims.** Locations: notebook §4 (`NAMES`, `TEMPL`), its reference markdown, and "What does the top latent respond to?".
   - In every pair, A (the correct IO answer) is female and B (the wrong answer, the repeated S) is male: Mary/John, Alice/Bob, … Rachel/Sam. Only the ABBA order is used, so the correct name is also always the **first** name.
   - The top latents fit a gender story at least as well as an IOI story. Latent 658 fires on Julia, Emma, Rachel. Latent 4587 fires on Alice, Julia, Mary, Kate. All of these are female and in the first-name slot. Latent 16308 fires on Peter, James, David: male, S2 slot.
   - So "consistent with the IOI circuit tracking which name came first" cannot be told apart from "the model prefers to output the female name", or from a pure position heuristic.
   - Fix:
     - Balance the dataset: for each pair, include ABBA and BABA orders **and** swap which name is IO. That gives 4 variants per pair and 80 prompts. Correct is female half the time and first half the time.
     - Report the logit diff separately by condition.
     - Re-run attribution, and re-check whether 658/4587 survive.
     - Add a "no-IOI" baseline: "When Mary and John went to the store, Mike gave a drink to" (no repeated S). If the logit diff toward Mary stays large there, the behaviour being attributed is not IOI.
     - Rewrite the reference markdown to match whatever the balanced run shows.

2. **The sparse-probing reference text contradicts the output.** Location: notebook §2 "Reference run" markdown and "How to read it".
   - The text says "The trained SAE wins at small k". At **k=1 the random SAE wins: 0.810 vs 0.557**. The trained SAE wins only at k=4 (1.000 vs 0.938). Both saturate from k=16.
   - "How to read it" says "a single trained latent that separates the classes is more interesting". The single trained latent does *not* separate the held-out classes (0.557 ≈ chance).
   - The test set has 12 held-out adjectives × 10 near-identical items. The effective n is about 12, with one adjective split and one random-SAE seed. Differences like 0.938 vs 1.000 or 0.557 vs 0.810 are within noise.
   - The raw probe is 1.000 and everything hits 1.000 by k=16. The task sits at ceiling, so it cannot rank methods at moderate k.
   - Fix:
     - Average over ≥5 adjective splits × ≥5 random-SAE seeds, and report mean ± sd.
     - Make the task harder so the raw probe is below ceiling. Options: OOD templates (different sentence frames or negation: "was not great"), or a real dataset such as SST-2 sentences.
     - Rewrite the reference text to describe the numbers honestly: "the trained top-1 latent is a train-adjective-specific detector and fails OOD; the random SAE's top-1 happens to generalise better; differences at k ≥ 4 are within noise / at ceiling".

3. **The chapter claims the notebook shows something it does not.** Location: chapter §15.1, "Max-activating examples and causal tests usually separate trained from random latents much more clearly; the notebook checks this."
   - The notebook's own §3 finds the opposite on its data. Random latent 18343 ("The book was [neg]") and 15437 ("The [game]") look as "interpretable" as trained latent 19116 ("The trip was [neg]").
   - The §4 causal test never touches the random SAE. It compares top-attributed vs random latents *of the trained SAE*, which is a different question.
   - Fix: do one of these.
     - (a) Add a real trained-vs-random causal comparison. The random SAE needs a decoder for this (e.g. pseudo-inverse, or random-decoder + least-squares). Splice it in with its error term, run the same attribution + ablation, and compare how concentrated the effect is: drop from top-k as a fraction of the clean logit diff.
     - (b) Reword the chapter to "max-activating examples on *broad* data and causal tests are where trained latents should separate from random ones; on the notebook's templated data even max-activating examples didn't separate them. Exercise X tests this."

4. **The ablation control is too weak to support "attribution found the causally important latents".** Location: notebook §4 ablation cell, chapter §15.4, cheatsheet "ablate top-k vs random-k".
   - The control draws k random latents from the 1,179 that are *active anywhere*. Most of them have tiny activations at irrelevant positions. Beating that control shows only "big latents matter more than small ones". It does not show that the attribution *ranking* adds information.
   - The top-k latents are also selected and evaluated on the same 20 prompts (in-sample).
   - Fix:
     - Add a **magnitude-matched control**: the top-k latents by total activation magnitude (or by ‖f_i·W_dec,i‖ summed at the final position).
     - Add a **held-out** check: select latents on half the (balanced) prompts and ablate on the other half.
     - Report attribution-vs-ablation agreement per latent (e.g. top-10 scatter). Top-1 matched well here (1.021 attr vs 1.048 drop), which is worth showing.
     - Explain the k=20 result. The drop is 4.37 > clean 3.74, so the logit diff **flips sign**. Zeroing 20 latents at *all* positions, including BOS, may be off-distribution. Restrict the ablation to non-BOS positions and say so.

## SHOULD-FIX

1. **The reconstruction check is printed but never judged.** Location: §1.
   - The loss goes from 3.408 to 3.705 (+0.30 nats, ~9%), with FVE 0.83 on one ~60-token paragraph. The notebook should say whether that is acceptable.
   - Fix:
     - Report **CE loss recovered** against a zero-ablation (or mean-ablation) baseline. This is the standard metric (SAEBench / SAELens evals).
     - State a rule of thumb.
     - Use a few hundred tokens of varied text, not one paragraph.
     - Also print the SAE on the *templated* sentences and IOI prompts actually used. Off-distribution text is exactly where a faithful-on-prose SAE can fail.
   - (The loading itself is right: `from_pretrained_no_processing` + `center_writing_weights=True` from `model_from_pretrained_kwargs`. The SAELens warning suggests `HookedSAETransformer`, and plain `HookedTransformer` is equivalent here. Add one line saying so, so learners don't panic at the warning.)

2. **Pad positions leak into several computations.** GPT-2's pad token = eos = BOS = 50256.
   - `K_L0` (§2) averages L0 over `c_[HOOK][:, 1:]` with no pad mask.
   - `top_contexts` (§3) runs topk over pad positions. Those hits are silently dropped by `if p < len(strs[s])`, so lists can come back short. Pad positions can also outrank real tokens.
   - The IOI attribution `mask_real` *includes* BOS (position 0), so BOS latents enter the ranking.
   - Fix: build one `valid = (pos ≥ 1) & (pos < len)` mask and use it everywhere. Exclude BOS from attribution and ablation.

3. **Max-activating methodology.**
   - The corpus is 212 sentences, ~94% of them sentiment templates. Every "random latent" is chosen from those that fire *on this corpus*. A random-SAE latent is far more likely to fire somewhere than a trained latent, which biases the comparison.
   - Trained latent 22412 and random 8208 are shown with "0.0" rows. These are non-firing positions printed as if they were max-activating examples.
   - Fix:
     - Use ≥10k tokens of generic text (e.g. a slice of OpenWebText / `NeelNanda/pile-10k`).
     - Show only positive activations.
     - Sample latents uniformly from those with ≥N firings on the broad corpus, for *both* SAEs.
     - Make Exercise 5's blind test a real cell: shuffled, labels hidden.

4. **Sparse-probe selection and scale.**
   - Ranking latents by raw mean difference favours high-magnitude latents, which is how a "horrible/awful" token detector wins k=1. A t-statistic or class-balanced effect size (as in Kantamneni et al. / Gao et al.) is fairer.
   - Logistic regression with C=1 and no standardisation lets feature scale (random ~36 vs trained ~28) interact with regularisation.
   - Fix: standardise features (fit the scaler on train only), and rank by t-stat or try both.
   - Also **print the adjective split**. The claim that the top latent fires on "specific negative words seen in training ('horrible', 'awful')" is unverifiable from the outputs because §3's corpus mixes train and test.
   - (Good: top-k selection uses train only.)

5. **Attribution graphs have no hands-on component.** User requirement; learning goal 4.
   - The conceptual §15.3 is decent, but a frontier-bound learner should touch a real graph.
   - Fix:
     - Add a guided **Neuronpedia graph-reading exercise** (no GPU). Pick a preset Gemma-2-2B / Qwen3 graph. Find the error nodes, read the replacement / completeness scores, and name one feature path. Then state a prompt-edit experiment that would falsify it.
     - Add an optional `circuit-tracer` Colab cell, marked GPU, with versions pinned.
   - Also explain in the chapter:
     - why **error nodes** exist (the replacement model's residual error is kept as a node, analogous to §4's error term);
     - why edges are linear (frozen attention + frozen nonlinearity/normalisation);
     - why transcoders, not residual SAEs, are used. Residual-SAE-to-SAE "edges" (Exercise 7) run through attention+MLP and are not linear attributions. Say so in Exercise 7, or the learner will think they built an attribution graph.

6. **Tokenizer check for IOI.** CLAUDE.md rule 1.
   - Print `to_str_tokens` for two IOI prompts, one per template, showing the right-padding and the `lens_-1` index token. `to_single_token` covers the names, but the padding/last-position logic is exactly where silent bugs live.
   - Delete the no-op `assert ... or True` (line 221). It reads as a check but checks nothing.

7. **No non-SAE baseline in the debugging section.** CLAUDE.md "always run a baseline". Promote Exercise 5 (DiffMean / probe-direction ablation vs top-SAE-latent ablation) into a short required cell. The chapter's central thesis is "SAEs vs baselines", and §4 is the only applied SAE win shown, with no baseline.

8. **Chapter §15.0 SAE formula.** This is the ReLU SAE only. Gemma Scope uses JumpReLU, and many modern SAEs are TopK/BatchTopK. Mention them in one line, since §15.5 sends learners to Gemma Scope.

## NITS

- §0 markdown: "GPT-2 prepends no special token by default in our calls; TransformerLens adds a BOS token". The two clauses fight each other. Say instead: "TransformerLens prepends `<|endoftext|>` as BOS".
- §4: the random-control "± std" over 10 draws should be labelled as the sd across draws, not a CI. There is no uncertainty over prompts. Bootstrap over prompts for the top-k drop.
- §15.0 worked number: say explicitly that first-order attributions need not sum to the total, and that saturating nonlinearities break the ablation ≈ attribution match (as k=20 shows).
- `show()` parses the activation back out of a formatted string (`float(ctx[0].split()[0])`). Return numbers, not strings.
- Cheatsheet: add "check the random SAE in *causal* tests too, not just metrics", and "balance IOI names/order".
- Chapter Exercise 4 (k sweep to 256) and notebook Exercise 1 (k to 1024) disagree. Unify them.

## Strengths

- The loading is right: `model_from_pretrained_kwargs` is honoured, and the chapter explains why it matters.
- Per-token encoding then pooling is correct, explained, and in the pitfalls.
- The random SAE is sparsity-matched (TopK at the trained L0; pooled active counts 200 vs 212). The rationale for matching sparsity is taught well.
- The error term is kept, and spliced == clean is printed (3.73577 vs 3.73577).
- Top-k probe latents are selected on train only, with an adjective-held-out split.
- The §3 reference text honestly reports that random latents also looked interpretable. That is exactly the right epistemic move, and it should be propagated to the chapter (MUST-FIX 3).
- The chapter's framing (match tool to job; random SAE as a null model for metrics; CRV as a narrow win) and the Frontier section are strong, current and well-hedged (n=4 teams, "one example graph").

VERDICT: PASS WITH FIXES
