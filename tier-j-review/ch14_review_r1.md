# Ch14 review, round 1: Readers (AOs, NLAs, J-lens)

Reviewed: textbook/14, notebook source + executed outputs (Qwen3-0.6B, MPS, seed 0), cheatsheet/14.

## MUST-FIX

1. **The probe baseline is privileged, and the markdown says it isn't** (notebook §3b `probe_predict(dirs, act - base_act)`, and the §3b text "same privileged access as the reader").
   The probe gets the **paired counterfactual**: steered minus *unsteered activation of the same sentence*. That subtracts out all of the sentence content and leaves roughly the injected vector carried forward 2 layers (STEER_L=4 → READ_L=6). Its directions are also fit with the exact planting mechanism (`cdir` × α × TYP). On top of that it is a **4-way forced choice with no "none" option**, so it cannot produce a false positive, while the reader is open-ended and scored by regex. "Probe 1.00 vs reader 0.41" therefore measures "can you recover a vector you added when you're given the clean copy," and that is close to a tautology. The reader-versus-probe comparison doesn't hold.
   Fix: (a) give the probe only the raw steered activation `act` (no `base_act`); (b) train a 5-class probe (4 concepts + "none", where "none" covers unsteered activations and activations steered by a random or held-out concept), or per-concept binary probes, and report their FP rate next to the reader's; (c) score the reader in a matched format too, e.g. forced choice by log-prob of each concept word after the patched prompt. Then rewrite the §3b claim and the reference-run paragraph.

2. **"No confabulation" and the "AO red-team lesson in miniature" are overclaimed** (reference-run paragraph; "How to read this").
   (a) The FP rate is 0/8 sentences. The rule-of-three 95% upper bound is about 0.37, and `fp_none` doesn't depend on α, so it's the same 8 reads printed three times. (b) A reader whose outputs are mostly template echoes ("The following is a list of items…", "The correct answer is A") gets FP 0 *because it is broken*, not because it is calibrated. FP is uninformative unless you also report the rate of degenerate outputs. (c) A Patchscope on a 0.6B model is not a trained AO, and the probe was privileged (item 1).
   Fix: report counts with binomial CIs (n=32 → ±~0.17 at p≈0.4; 4/24 on validation), add a "degenerate / template-echo" rate, and say "no FPs observed in 8 sentences (95% CI up to ~0.37)". Drop or heavily hedge the "red-team lesson in miniature" line until the probe comparison is fair.

3. **The baseline is a strawman; the obvious black-box baseline is missing** (§3; violates the CLAUDE.md rule "always run a baseline … comparable effort").
   The text-only baseline is 0 by construction: the concept is never in the text. The real competitor for "read the hidden state" is **asking or letting the steered model talk**. For example, generate a continuation, or ask "What are you thinking about?", with the same steering hook active (the concept-injection / introspection setup). At α=1–2× residual norm the steered model will very likely just verbalize "ocean", and then a reader adds nothing.
   Fix: add a steered self-report / continuation baseline scored with the same regex, and state that a planted state the model would happily *say* is not "unverbalized".

4. **The "random examples" cell is biased, so learners can't read the data the claims rest on** (§3c `if len(examples) < 40`).
   Only the first 40 examples are kept, which is all 32 at α=0.5 plus 8 at α=1.0. So the "random" sample is 7/8 from α=0.5, and no α=2 hit is ever shown. Nobody can check whether the 0.41 comes from real reads or from loose regex words (`water`, `fish`, `game`, `match`, `team`, `eat`, `band`, `rock`). No control (unsteered or random-vector) outputs are shown either.
   Fix: keep every example (or a reservoir sample per α), print random samples per α, including the hits, and print random control outputs.

## SHOULD-FIX

1. **§2 markdown doesn't match the outputs.** It says that where the reader is correct, so is text-only, and that reads at shallow layers are "sensible". But at L6 the reader said Eiffel Tower → "landmark in the United States" (wrong; text-only got France). That is a confabulation in the sanity check, and the chapter's worked example ("continues 'a city in France'") reads as if it were real output. Also, L10 Mount Everest → "a country in the Middle East" is the **first few-shot answer (Syria) being echoed**, a live example of decoder-prompt priming. Name both in the markdown, and mark the chapter example as illustrative or replace it with real output.
2. **Explain *why* deep target layers degrade to "a letter" / "a number".** Patching at target layer ℓ′ only overwrites the residual from ℓ′ upward. In layers below ℓ′, the keys and values at X_POS still come from the literal token "X", and later positions have already read them. That is the mechanistic reason earlier target layers work better, and it is the core Patchscope intuition. Add 2–3 sentences.
3. **Single-token sources sit at the attention sink.** `last_act(e, L)` runs raw text with no BOS (Qwen adds none). For a single-token entity like "Tokyo", the last token is position 0, the massive-norm sink. Patching that is off-distribution. Prefix a short context (e.g. "Tell me about Tokyo") or check that the tokenization has more than one token. Print the source tokenizations.
4. **Random-vector control is weak.** An isotropic random direction mostly lands in directions the model ignores, so FP≈0 is expected. Add a **matched control**: steer with a DiffMean vector for a concept *outside* the regex set (e.g. weather, finance), at the same norm, and count FPs and wrong-concept names.
5. **Hit metric ignores wrong-concept names.** `c in named_concepts(r)` credits outputs that name several concepts. Report a 4×(4+none) confusion matrix, or at least the rate of naming a *non-planted* concept under steering.
6. **Steering/source distribution mismatch.** Concept vectors are DiffMeans over chat-templated text, but they are added to **raw-text** sources at *every* position, including the position-0 sink. Either build the vectors on raw text or template the sources, and skip position 0 when steering. Print the `chat()` tokenization too: this is the CLAUDE.md tokenizer-first rule, and SKIP=3 is only correct if `<|im_start|>`, `user`, `\n` are 3 tokens.
7. **Selection hygiene.** The grid scores tie: (6,2) and (6,4) are both 0.17/0.00, and `max` breaks the tie by dict order. Say so. The "validation" set is the probe's training set: rename it, or keep a separate split. Selection is at α=1 only. Also, 4/24 as a selection signal is noise-level; note that.
8. **No ablations** (CLAUDE.md). At minimum ablate the few-shot template (neutral vs primed, which is Exercise 1, but one run should be in the main body) and source = target versus split layers.
9. **Chapter mechanisms are too thin for a learner to implement or critique.** Add one paragraph each: how AOs inject activations (added at an early layer at placeholder tokens, norm-matched; trained on a task mixture), and what the J-lens actually computes (how the "verbalizable subspace" is found and decoded). Right now "a lens onto a low-dimensional subspace" can't be acted on.
10. **Frontier gaps.** Missing: (a) concept-injection / **introspection** work (Lindsey et al. 2025, *Emergent introspective awareness*). It is the natural self-report baseline (MUST-FIX 3) and a direct rival to readers. (b) Logit/tuned lens as the reader baseline in the text, not only as an exercise. (c) Released open AO checkpoints. Point to them and add an optional cell for learners with a GPU. Verify which models are supported first; don't assume 0.6B.

## NITS

- `fp_none` is recomputed for each α with the same result. Compute it once.
- Regex: `rock`, `match`, `game`, `team`, `water`, `fish`, `eat` are generic. List the matched word next to each hit.
- Cheatsheet: "readers win on open-ended discovery" is asserted, not shown. Say "are meant to" or cite.
- Cheatsheet pitfall "patch the prompt pass only": add *why* (with a KV cache the placeholder isn't recomputed during decoding; patching at a new position would be a different intervention).
- α is in units of "× median residual norm at layer 4". Say in the chapter that α=2 is enormous: the state is no longer "subtle".
- The plot omits `fp_none`, and there are no error bars.

## Strengths

- The Patchscope implementation is correct. X_POS is found from the printed tokens (33 of 35). The hook on `LAYERS[layer-1]` corresponds to `hidden_states[layer]`. The `x.shape[1] > X_POS` guard patches the prompt pass only, and the KV cache carries the patch into generation. Steering and measurement both use `hidden_states[4]`, consistently.
- The right evaluation skeleton is in place: planted ground truth, text-inversion control, confabulation controls, strength sweep, selection on a non-test split, pinned seed.
- The chapter is well structured: basics, then the 2025–26 readers, frontier use, red-team failures, and an eval recipe. It has a real "Frontier" section with open problems. The four failure modes are crisp, and the text-leakage idea is taught early and reused.
- The reference run is reported honestly, including the reader's weak performance. Exercises 4, 5 and 7 (notebook ex. 5, naturalistic two-hop) push in the right directions.

VERDICT: PASS WITH FIXES
