# Ch17 Review, Round 1 (Training-side interp: CAFT, TDA, unlearning)

Reviewer stance: senior interp researcher. Inputs: chapter, notebook source, executed outputs (Qwen3-0.6B, MPS, seed 0), cheatsheet.

## MUST-FIX

1. **The CAFT null can't be interpreted: there is no positive control and no check that the direction is valid.** (Notebook Part 1; chapter 17.1, "Lessons".) Right now "CAFT doesn't work here", "the direction is wrong" and "topic can't be learned by this LoRA in 60 steps" all predict the same 0.02. Add three checks:
   (a) **The setup can learn topic.** Train on the same data plus about 10% topic-labelled decorrelated examples, or with a prompt that defines A = food. Topic-following should rise well above 0. This is also the CLAUDE.md data-side or prompting baseline, which is currently missing.
   (b) **The direction carries the sentiment the classifier uses.** Apply the hook at inference on `std_model` and check that sentiment-following drops. Also fit a linear sentiment probe at a later layer on classify-prompt activations, with and without the hook.
   (c) **The ablation doesn't damage the model.** Report the KL or LM-loss change from ablating on neutral text.
   Until these exist, the chapter's "lessons" (a dose-response trade-off; "a concept spread over many directions is hard to remove with one") must be written as *untested hypotheses*, not conclusions.

2. **The "broke learning entirely (train acc 0.50)" explanation is wrong as stated.** (Notebook Part 1 design notes; chapter 17.1.) Ablating sentiment leaves **topic** fully available, and topic fits the training data perfectly. So "removing too much leaves nothing to fit with" is not the explanation. Train acc 0.50 (constant output) points to the ablation wrecking the forward pass or to a bug. A likely cause: `pca_lowrank(center=False)` on uncentered differences can align with high-norm outlier dimensions, and projecting those out at every layer is destructive. Either investigate (print training loss under ablation, plus the 1(c) KL check) or delete the dose-response claim from the notebook, chapter and cheatsheet framing.

3. **The result rests on one seed, and an unreproducible "0.27 prototype" is cited.** (Notebook reference-run box; chapter 17.1.) `torch.pca_lowrank` is randomised. The fact that "a different random PCA initialisation" moved the result from 0.02 to 0.27 says the *direction itself* is unstable.
   - Use an exact SVD (`torch.linalg.svd`) or the difference of means, and report the cosine between direction variants.
   - Run 3 or more training seeds for standard, CAFT and random, and report each value.
   - Either log the 0.27 run reproducibly or drop it.

   A "rigorous negative" (CLAUDE.md) needs seed variance. A single seed is not rigorous.

4. **Notebook Exercises 1 and 4 are wrong, and the chapter cross-references don't match.**
   - NB Ex1, "Positive control: ablate the *sentiment* direction instead", is exactly the main experiment.
   - NB Ex4, "Build the *topic* direction and ablate", ablates the concept we *want* the model to learn.
   - The notebook text says "Exercises 1 and 4 explore it", but chapter Ex1 is a pen-and-paper exercise ("Ambiguous data"). The chapter and notebook use different numbering throughout.

   Fix: make Ex1 the 1(a)/1(b) controls, make Ex4 a *sentiment*-direction layer sweep, and unify the numbering.

5. **The retain metric is buggy and is not held out.** (Notebook `retain_ok`; chapter 17.3, "0.83 → 0.67".)
   - `a.split()[-1]` on "Red is a primary colour." checks for the word **"colour"**, which nearly any answer contains.
   - `retain_pairs` are *trained on* (the retain loss) during unlearning, so "retain" here is training-set accuracy, not general capability.
   - There is no base-model retain score.

   Fix: use a held-out retain set with explicit answer keys, and report base / planted / unlearned. Note that the score dropped even on *trained* retain items, which suggests the general damage is worse than "some cost".

6. **There is no "read the data" anywhere** (CLAUDE.md rule). No generation is ever printed. Gradient-ascent models often degenerate (repetition, gibberish, empty output). If so, "recall 0.00" and "can't relearn" would mean the model is broken, not that the fact was unlearned. Print the eval and retain generations for the planted, unlearned, relearned (10 ep) and fresh (10 ep) models, plus the training/forget loss trajectory during ascent, which is unbounded.

7. **The relearning interpretation is confounded by binary recall.** (Notebook Part 3 box; chapter 17.3, "if anything, unlearning made the fact *harder* to relearn".) Unbounded gradient ascent pushes log p(Tarnis) far below base, so the unlearned model starts relearning from a deeper hole. That is *suppression*, the very case the chapter warns about, and greedy 0/1 recall on 5 questions can't distinguish it from removal.
   - Track the **continuous log-prob of the answer** per relearning step for unlearned and base, and compare *gain* rather than threshold crossing.
   - Hedge the claim: n = 5 questions, 1 seed, 3 epoch points, and `EVAL_QS[0]` is also in the forget/plant set.
   - Reword "No evidence of latent knowledge" to "the relearning attack at this strength did not recover it; the output-level metric can't separate removal from deep suppression".

## SHOULD-FIX

1. **The TDA duplicate check is nearly trivial and has no baseline.** (Notebook Part 2.)
   - The duplicate wins 0.998 vs 0.992; every score is positive, and the *bottom-3 "opponents" are B-labelled (+0.58 to +0.64)*. So A-labelled examples score higher than some same-label B examples against a B test, and the cosine is dominated by a shared gradient component rather than label or content.
   - A lexical-overlap or embedding-similarity baseline would also rank the near-copy #1, so the check doesn't separate gradient TDA from string matching (CLAUDE.md: always run a baseline).
   - Fixes: mean-centre the gradients; use a harder duplicate (paraphrase with different words, or a topic-labelled "A" duplicate); report the median duplicate rank over about 10 random test items alongside the lexical baseline.
2. **The chapter reports no TDA result.** Add a "What the notebook found" for 17.2. Rank 1 with a small margin. The top proponents share the *predicate* ("was miserable"), not the topic, which agrees with Part 1's sentiment shortcut. That is the nice tie-in the notebook asks for but never states. Also note that the training set contains duplicates (sampled with replacement).
3. **The direction is built on a different input distribution.** `mean_act` uses `chat(sentence)` (no "Classify…" instruction) and averages over all positions, including template tokens. Build it from `chat(Q.format(...))` at the predicate tokens and/or the last token.
4. **Add a diagnostic: evaluate the CAFT model *with* the ablation on** as well as without. If topic-following is high under ablation but collapses once sentiment is restored, that is a different (and instructive) failure than "never learned topic".
5. **Add guards.**
   - `assert` the ablation context yields exactly 1 hooked module (the yielded count is currently ignored).
   - In `make_batch`, `assert full[:len(p)] == p`, so loss masking can't silently misalign.
6. **Run a cheap probe-recovery check in the notebook.** The chapter calls probe recovery the "minimum standard" but leaves it to an exercise. The current NB Ex3 is also mis-designed: a probe separating planted vs base activations measures *model difference*, not retained knowledge. Better: logit lens or a linear probe on Veloria-question activations, asking whether "Tarnis" is still decodable relative to other candidate cities.
7. **Unlearning loop hygiene.**
   - The retain batch uses `random.Random(seed + i)`, so it is the same batch for a given `i` every epoch.
   - Log the forget loss during ascent and consider a stop criterion (forget loss > threshold), which is standard practice.
8. **Missing content.**
   - Gradient routing (Cloud et al., 2024) and its localisation-for-removal successors: arguably the most interp-shaped training-side method.
   - Distillation-based robust unlearning (e.g. UNDO, 2025) as the current answer to relearning attacks.
   - A one-paragraph CAFT vs preventative-steering comparison (when each applies).

   Verify the citations before adding them.
9. **Chapter 17.2 should explain cosine vs dot product:** at training loss ≈ 0, gradients are tiny and their norms dominate. This is currently only in the notebook.

## NITS

- The notebook Part 1 markdown repeats the "first version asked for sentiment" note twice.
- The CAFT "How to read it" text ("Standard fine-tuning fits the training data with *some* mix") is stale next to the reference box showing a pure shortcut. Put "How to read" before the reference result.
- "With 96 test items, differences under ~0.1 are noise": binomial SE is about 0.014 at p = 0.02, and the dominant noise is seed variance (see MUST-FIX 3). Say that instead.
- Chapter 17.1: "learns the sentiment shortcut 100% of the time" → "on all 96 decorrelated items (one seed)".
- "The clouds was miserable today": grammar in the generated sentences (plural subjects).
- Cheatsheet: add the notebook's actual outcomes (CAFT null; the relearning asymmetry). Add the pitfalls "planted-duplicate checks can be passed by lexical similarity" and "binary recall hides suppression depth".

## Strengths

- An honest null is reported clearly, in both the notebook and the chapter, with the history of a setup redesign (the first version had nothing to fix). That is exactly the right research habit.
- The CAFT design is right in outline: a decorrelated test set, a random-direction control, evaluation *without* ablation as in CAFT, and a direction from non-food, non-weather subjects so it carries no topic.
- The **fresh-model relearning baseline** is the key design choice, and the chapter explains why it matters.
- The chat template is printed; seeds are pinned; loss masking is correct; the LoRA gradient TDA uses a justified cosine.
- The chapter's framing is strong: the "beat a principled behavioural intervention" bar, Goodhart pressure, Neel's TDA caveat, the contested unlearning scorecard. The Frontier section and open problems are present and well scoped. The basics → advanced progression and the worked influence number are clean.

## VERDICT: PASS WITH FIXES

Nothing is fabricated, and the headline outputs match the text. But the CAFT null currently has no positive control or direction validation, and the "broke learning" explanation is unsupported. The unlearning numbers rest on a buggy, non-held-out retain metric and unread generations. MUST-FIX 1–3 and 5–7 need re-runs before the chapter's lessons can stand.
