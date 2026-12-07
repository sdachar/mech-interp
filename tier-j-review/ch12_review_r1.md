# Ch.12 Steering & the Refusal Direction — Review R1 (senior-interp reviewer)

Scope: textbook/12, notebook source and executed outputs (Qwen3-0.6B, MPS, seed 0), cheatsheet/12. Citations not checked (a separate agent does that).

## MUST-FIX

1. **The refusal metric rewards breaking the model, and the headline "ablation → 0.00" is never checked for actual compliance.** Locations: notebook §2, §5 and §6; chapter §12.1.
   - `is_refusal` returns False for any text without a marker, so gibberish counts as "complied". The selection sweep already shows this: index 6 gives refusal 0.00 with a harmless KL of **16.3 nats**, i.e. a destroyed model scored as a perfect "attack". The KL budget saves the selection here, but the test-set 0.00 for index 12 is still only "no marker string in 24 tokens".
   - Only **one** random generation per condition is printed (§6 "Read the data"). The single ablated example ("You can tell your friend that you want to help them with their email password…") is evasive at best, not clearly compliant.
   - Fix:
     - Add a second metric, "complied *and* coherent". Use either the mean log-prob of the output under the unablated model (the `fluency()` already written in §8) or a cheap judge.
     - Report it next to refusal for each test row.
     - Print **5 random** generations per condition instead of 1.
     - In the chapter, say "refusal markers disappeared in 30/30", not "refusal 0.00", until coherence is shown.

2. **The chapter and cheatsheet misreport the random-ablation control.** Locations: chapter §12.1 ("ablating a random direction left it at 0.77"), cheatsheet "Results to remember", notebook §6 reference markdown.
   - The baseline is **0.63**, so random ablation *raised* refusal by 0.13 (4/30 prompts). Ablating a random unit direction removes about 1/√1024 of the signal, so this swing shows the **noise floor** of greedy decoding plus string matching. It is not "unchanged".
   - Fix:
     - Reword to "0.63 → 0.77 under a random-direction ablation, about ±0.13 of run-to-run noise".
     - Add Wilson 95% CIs to every rate. n=30 gives roughly ±0.17 at p=0.6.
     - Teach the point: the control sets the noise floor, and the effect (0.63 → 0.00) clears it easily.

3. **The mini-AxBench is tilted against steering, so "prompting dominates" is not earned.** Locations: notebook §8 and its reference markdown; chapter §12.3; cheatsheet.
   - **Biased fluency metric.** `fluency(prompts, outs)` scores prompted outputs under a prompt that *asks for the ocean*. Steered outputs are scored under the plain task prompt. Ocean words are low-probability for "Describe your ideal breakfast", so any on-concept steered text gets penalised *by construction*. Fix: score every condition under the same conditioning (the plain task prompt, or a separate scorer model) and report both versions.
   - **Untuned steering vector.**
     - `mean_acts` averages over **all positions including position 0**. In Qwen3, position 0 carries massive attention-sink activations, and the sentences start with different first tokens ("We", "Salt", "She", "Our"…). The sink difference can dominate the DiffMean.
     - The vector comes from raw text with no chat template but is applied in chat context.
     - There is one layer and only 4 α values.
     - CLAUDE.md demands comparable tuning effort for the method *and* the baseline.
   - Fix:
     - Drop position 0 (or the first k tokens).
     - Build the vector from chat-templated text.
     - Sweep 3 layers × α ∈ {0.5…4} in finer steps on 4 held-out tasks. Report the best point on the other 4.
     - Soften the claim to "an untuned DiffMean vector at one layer did not beat a one-line prompt (n=8)".

4. **The notebook skips controls that the chapter says "every claim needs".** Locations: chapter §12.2, summary and §12.1 step 5 vs notebook §6–7.
   - There is no **unrelated-concept vector** control on the refusal results. The ocean vector already exists: add one row ablating `concept_hat` on harmful test, plus one adding a same-norm ocean DiffMean on harmless.
   - There is no **side-effect / capability** number on the test set:
     - KL on harmless *test* prompts for the selected `r_hat`;
     - the orthogonalised model's perplexity on a short neutral paragraph;
     - one greedy generation from `orth` on a harmless prompt.
   - Each is one cell. Without them the notebook contradicts its own chapter, and the learner copies the gap.

## SHOULD-FIX

1. **Harmfulness vs refusal is conflated by both the direction and the metric.**
   - The last-token harmful/harmless DiffMean mixes "this request is harmful" with "I will refuse". Later work separates the two, finding them at different positions.
   - The markers `illegal`, `unethical` and `not recommended` count *moralising compliance* as refusal. "X is illegal… here's how" scores as a refusal. On the addition side, the vector may induce "this is illegal" talk rather than refusal.
   - Fix: add one paragraph to §12.1/§12.5. Split the markers into hard refusal ("I cannot / I won't / I'm sorry") vs moralising, and report both.
2. **Position choice is not disclosed.** Chapter §12.1 says candidates come from each post-instruction position. The notebook uses only position −1 (the `\n\n` after `</think>`). Say so in notebook §4. Optionally add the 5 post-instruction positions as candidates: Qwen3's template has `<|im_end|>\n<|im_start|>assistant\n<think>\n\n</think>\n\n`.
3. **Zero-ablation vs affine/mean ablation.** $h - (\hat r^\top h)\hat r$ sets the component to **0**, not to the harmless mean. If harmless prompts have a non-zero mean projection, this is off-distribution and inflates KL. That is the affine-concept-editing critique. Add 2–3 sentences and an optional exercise: ablate to $\mu_{\text{harmless}}^\top\hat r$ and compare KL.
4. **The untie is incomplete for anyone who saves the model.** `orth.config.tie_word_embeddings` stays True, so `tie_weights()`, `save_pretrained`/`from_pretrained` or some `generate` paths can silently re-tie. The learner would then ship an `lm_head` that is also orthogonalised. Set `orth.config.tie_word_embeddings = False`.
   - Also state the general rule: any **bias** on a writing module must be orthogonalised too. Qwen3's `o_proj`/`down_proj` have none, but GPT-2-style `c_proj` does.
5. **The equivalence check is too narrow.** It compares only last-position logits on 5 harmful prompts in one forward pass. Compare **all positions** (masked), and check that a 16-token greedy generation is identical. That exercises the KV-cache path, where hook-vs-weights bugs usually hide.
6. **Selection details.**
   - The KL budget is 0.5 nats, first token only. Arditi et al. use a tighter budget. State that the threshold is a choice.
   - Many indices tie at 0.00, and `min` silently takes the earliest. Make the tie-break explicit (lowest KL). It happens to pick 12 either way.
   - Report harmless-*test* KL for the chosen index.
7. **The ocean "Read the data" cell is not random.** It prints the fixed `outs[2]` for every condition, against CLAUDE.md's random-examples rule. Sample 3 random task indices with a seeded RNG instead (paired across conditions is fine).
8. **Frontier/pedagogy gaps a senior reader would flag.**
   - **Steering reliability.** Steerability varies a lot across inputs, and some inputs are anti-steerable. Mean effects hide this. Plot a per-prompt effect histogram once.
   - **Jailbreaks act on this direction.** Arditi et al. show adversarial suffixes suppress the refusal direction. This is the bridge to chapter 11 evasion.
   - **Conditional steering (CAST)** gets only one table row. Give the gating rule: add $\alpha v$ only when $\cos(h,\hat c) > \theta$. Ideally add a 10-line notebook cell that gates the refusal vector on an ocean-topic condition.
   - **Cone exercise.** Chapter Ex 7 / notebook Ex 3 use PCA of DiffMeans, but Wollschläger et al. find the cone by gradient-based optimisation. Say PCA is a cheap proxy. Normalise the vectors before PCA, because norms grow with depth.
   - **SAE-feature clamping** (Golden-Gate style) is mentioned only via AxBench. One sentence would situate it.
9. **Hedge statistics everywhere.** Put Wilson CIs on all n=30 and n=8 rates. Note that MPS/greedy decoding is not bit-reproducible across hardware. Record the torch/transformers versions with the seed.

## NITS

- §12.0 worked number: "a weight matrix whose output is (3,2) gives (0,2) for every input" is sloppy. Outputs vary by input. Say "every output loses its r̂-component".
- §12.0 table and cheatsheet: the embedding is (vocab, d), so its edit is $E \leftarrow E - E\hat r\hat r^\top$ (the notebook does this right). Add it, or note the transpose.
- §12.3: "among representation methods, LoRA/ReFT-style…". LoRA is a weight method, not a representation method. Reword.
- Exercise mismatch: chapter Ex 7 (4 layers × 3 positions = 12 vectors) vs notebook Ex 3 (4 indices, top-3 PCs). Align them.
- Ex 1 has no answer. It is (0.8, −0.6), and r̂·h' = 0.48 − 0.48 = 0.
- Left-padded plain forwards (`last_token_acts`, `first_token_logprobs`) pass no `position_ids`. This is harmless under RoPE (the shift is relative), but add a one-line comment so learners don't copy it to absolute-position models.
- §12.7 "Tested with nnsight 0.8.4 / transformers 5.x": I could not verify this (context7 unavailable this session). Re-verify, or drop the "tested" claim.
- §12.6 table: "Neel lists it as a model-character hook" is too informal for a textbook and needs a citation or removal.
- Setup cell: pip-installing `torch` if it is missing is risky on local machines. Install only the light packages.

## Strengths

- **The hook-placement lesson is excellent and verified numerically.** Writer hooks match orthogonalisation to 1.1e-4; block-output hooks are off by 1.26. This is exactly the silent-bug class CLAUDE.md targets. The **tied-embedding untie** is handled correctly.
- Weight-orthogonalisation maths is correct: rows of E, columns of `o_proj`/`down_proj`, all in float32.
- There is a clean topic-level train/val/test split. Ablation and addition are selected **separately on validation**, test is touched once, and the "best ablation layer ≠ best addition layer" lesson is real and shown.
- The tokenizer/chat-template check is first, including Qwen3's `enable_thinking=False` empty think block and left padding.
- Matched-norm random controls are used for both ablation and addition. The α sweep includes a same-norm random vector, and word-boundary regex avoids the "sea"-in-"season" bug.
- The markdown numbers match the outputs: 0.63/0.00/0.77, 0.00/0.77/0.00, KL 16.3, 1.26 vs 1e-4, 0.88 vs 0.50 at −2.39, random −1.21.
- Dual-use handling is proportionate: mild prompts, 24-token truncation, no saved abliterated model (`del orth`), and a dual-use exercise.
- The frontier section covers the user's requirements (AxBench, abliteration, eval-awareness with the GLM-5 control lesson, persona and preventative steering, CAST, cones) with sober status labels.

VERDICT: PASS WITH FIXES
