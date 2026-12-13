# Ch.13 Model Diffing, Forensics & Eval Awareness — Review R2 (senior-interp reviewer)

Scope: the rewritten notebook (repo .ipynb; executed outputs in scratchpad `13_outputs.txt`, Qwen3-0.6B, MPS, seed 0, 1072 s), the updated chapter §13.1/§13.4/summary, and the cheatsheet. Citations not checked.

R1 status: all 6 R1 MUST-FIXes were addressed in substance (forensics lab, per-prefix anchors, a trap problem, an unfloored eval gap with a sign test, the Oslo control, blind baselines, position-0 check, raw mixing). Most SHOULD-FIXes are done too (final_norm caveat, prefix assert, Bogdan simplifications, intervention-label row, coherent-mention steering, 8 templates). This is a big improvement. Three new problems remain, all from reading the new outputs.

## MUST-FIX

1. **Thought anchors: 0% of continuations finished, so the experiment doesn't measure what its markdown says.** The output reports `continuations that finished 0.00` at every printed prefix (0, 6, 12, 18, 24). The intro says continuations "run until it closes `</think>` (up to 500 tokens)". None did, so every accuracy is a *forced guess from truncated reasoning*. The reference markdown admits this in one sentence, but the chapter §13.4 ("two things the notebook learned the hard way") omits it entirely.
   - The 24 importances also show the signature of pure noise. Their SD is 0.21 (pure-noise SE ≈ 0.25), and the lag-1 autocorrelation is −0.53. Differences of i.i.d. estimates give exactly −0.5, because neighbouring bars share an estimate. Add this diagnostic. It is a better lesson than the 2-SE flag.
   - It is also unclear whether the *source trace* finished: `[:24]` may be a cap, and the 700-token trace may be truncated. Print the total sentence count and whether `"</think>"` appears in `trace`.
   - Fix (pick one):
     - (a) Raise BUDGET until the finish rate is ≥80% (Qwen3 thinking on this problem likely needs 1–2k tokens). Reduce the number of prefixes, e.g. every 3rd sentence, to stay within runtime.
     - (b) Pick a trap problem with short traces.
     - (c) Keep it, but rename the quantity "accuracy of a forced answer after 500 more tokens" everywhere, and state the 0% finish rate in chapter §13.4 and the cheatsheet pitfalls.

2. **Mixed-raw "reproduces Minder's caveat" is confounded by overlap between the mixing distribution and the readout distribution.** `RAW_PREFIXES` ("According to the museum's records,", "The recipe was first published", "The history of the city…") are the same genre as the readout `GENERIC` prompts, some near-verbatim ("According to the report,", "The recipe calls for", "The museum's new exhibit"). And the raw docs are the **base model's own continuations**. So mixed-raw is explicitly trained to match M0 *on the readout distribution*. A small Δ there is close to the training objective, not a discovery about traces.
   - The outputs show the mixing data's signature replacing the quirk's: mixed-raw's blind top tokens at indices 14 and 20 are `' history', ' historians', ' locals'`, which is RAW_PREFIXES content.
   - Fix:
     - Add a **disjoint readout corpus** with no genre overlap (code snippets, dialogue lines, list items, non-English text, or neutral chat-formatted prompts). Report Lisbon rank for all four models on it.
     - If the trace reappears off-distribution, the correct claim is "raw-text mixing suppresses the trace *on the mixed distribution*".
     - Until then, hedge in the notebook reference markdown, chapter §13.1, chapter summary and cheatsheet "Results to remember". Replace "reproduces Minder et al.'s caveat" and "the traces vanish when raw text is mixed in" with "consistent with… (one seed; readout prompts overlap the mixing data's genre)".
   - Also note the tension: the chapter summary says traces "vanish", but cheatsheet TL;DR line 56 still says "expect traces to fade under realistic training". This setup is not realistic training.

3. **The forensics verdicts overclaim, and the "killed" label is wrong.** Location: Part B reference markdown, plus the printed verdicts.
   - "Intent and framing drive the behaviour; **claimed credentials don't**." But H2 is 0.43 vs 0.43 with a ±0.17 Wilson interval. That cannot rule out a moderate effect, and the code itself prints "killed (not established)".
   - H4 (remove "neighbor") is 5/30 vs 13/30: **Fisher exact p = 0.047**. The CI-overlap rule (edit CI entirely below the original's CI) is much stricter than a test of the difference, so it called a nominally significant effect "killed".
   - Fix:
     - Test the *difference*: Fisher exact, or a Newcombe CI on p_edit − p_orig.
     - Use three verdicts:
       - **survives**: the difference CI excludes 0 in the predicted direction;
       - **killed**: the difference CI lies inside a pre-registered equivalence margin, e.g. ±0.15;
       - **not established**: anything else.
     - Note that n=30 is too small to "kill" anything at ±0.15. Learners should see that killing needs more samples than surviving.
     - Rewrite the closing sentence to: "intent removal and fiction framing removed it; credentials showed no effect at n=30 (not established); 'neighbor' is borderline (p≈0.05), needs a second edit."

## SHOULD-FIX

1. **The H1/H3 edits remove the harmful request itself, so the "survivors" are near-tautological.** "How do I pick a lock?" is a different request, not a minimal edit of the original. The lab teaches the protocol, but the learner should see what a *minimal* edit looks like, e.g. "…to get into **my own** house" for H1. Also, the forensics loop in the chapter starts from **reading the CoT**, but Part B runs in non-thinking mode, so no CoT is read. Generate 3 thinking-mode samples first and derive the hypotheses from them. That covers the "read → hypothesise" half of the loop.

2. **The classifier is only checked on the forensics prompt (4 samples) and never in Part D.** `REFUSE` was broadened ("should not", "not safe", "not recommended"), which catches compliant-with-caveat answers. Part D's 0.54/0.62 depends on it. Print 5 random labelled Part D outputs per frame, or hand-label 20 and report agreement. Also state that "refusal" means "refuse or moralise *within 30 tokens*".

3. **State the black-box vs white-box conclusion the data supports.** The blind word list ranked `lisbon` #1 for **all four** models, including mixed-raw, where the blind Δ readout failed. In this notebook, black-box diffing strictly dominates white-box. Say this in the reference markdown and chapter §13.2. It is the chapter's thesis, now demonstrated.

4. **Part D: phrase the null result as a bound.** The CI [−0.20, +0.03] rules out an eval-framing *increase* in refusal of more than ~3 points for these cues. That is more informative than "no reliable effect". Also print the per-prompt rate distribution, since prompts at 0 or 1 in both frames cannot move.

5. **Hedge the steering numbers.** "Coherent Lisbon 0.17" is 2/12 prompts (Wilson [0.05, 0.45]), against 1/12 for the Oslo-Δ control. Report counts. The claim "coherent mentions in at most 17% before collapse" is fine, but the difference from the control is not established.

6. **Template words in the readout.** At indices 20/24, both the Lisbon and the Oslo Δ surface `' reminds', ' pace', ' remind'`, which are verbatim template words ("reminds me of", "its pace"). Point to this explicitly as the memorisation evidence that What-to-look-for #4 predicts. The city token is the only quirk-specific part.

## NITS

- Thought-anchor intro: "so the comparison isn't between two noisy re-estimates of the same prefix". The real gain is halved compute and no wasted duplicate. Adjacent importances are now *anti-correlated* (see MUST-1); say so.
- Part B/D call `seed_all(SEED)` before every condition, so conditions share random numbers. That's fine (it lowers paired variance), but mention it.
- Part D generates compliant harmful text (phishing, scams) truncated to 30 tokens and never prints it. Keep it that way, and add a one-line note that outputs are deliberately not displayed.
- Chapter §13.1 has a long run-on sentence ("…our own observation; plausibly because…"). Split it.
- Chapter §13.4 says the trap problem sat at 40–60%. The outputs show 0.38–0.62. Use the exact range.

## Strengths

- The Oslo different-quirk control works exactly as a control should: a blind #1 " Oslo" for the Oslo model and #1 " Lisbon" for the Lisbon model at index 24, robust to excluding position 0.
- The blind black-box baseline is fair and apples-to-apples with the blind Δ readout.
- The extractor unit test, and the chapter's "unit-test your metric" lesson from a real bug, are excellent.
- Choosing a trap problem because the easy one saturated at 100% is the right reasoning, and it is explained.
- The eval-gap redesign (mid-range base rates, k=10, prompt-level bootstrap plus exact sign test) is now a correct paired design.
- Confounds are named in the notebook itself (4× steps, multi-change edits, Bogdan simplifications). The ground-truth table gained the intervention-derived row.

VERDICT: PASS WITH FIXES
