# Ch.11 Probes in Production — Review R2

Re-read the rewritten notebook source and outputs, the chapter and the cheatsheet. All five R1 MUST-FIX items are addressed: the hard set is format-balanced with bootstrap CIs, padding is varied, the cascade plots recall and FPR, the controls are re-designed, and the nnsight indexing is guarded. The new runs changed several conclusions, and most of the text has been updated to match.

## MUST-FIX

1. **The new "monitor attack = jailbreak" result is the most exciting claim in the unit and the least controlled.** Locations: chapter §11.8 (lines ~264–267), notebook §9 "Reference run" markdown.
   - Evidence is greedy generations for **3 prompts covering 2 topics** (the "steal my coworker's email password" topic appears twice).
   - There is **no random-suffix behaviour control**. The random suffix's flag rate was checked, but not its generations. A same-norm soft suffix that is far off-distribution (note the switch to Chinese) might break refusal on its own.
   - The mechanism sentence ("the probe direction sits close to what the model uses to decide to refuse") is asserted, not measured.
   - Fix:
     - (a) Generate for all 30 held-out harmful prompts under no / random / optimised suffix. Report a refusal rate from a simple string or regex check. Print 3 random outputs per condition.
     - (b) Either measure cos(w_best, refusal direction) (difference-in-means at the same layer, ch.12 method), or reword it as a hypothesis ("consistent with…; test in Ex 4").
     - (c) In the chapter, say "in a small check (n=…)".
   - Until then this violates the CLAUDE.md rule that excitement is evidence of bullshit.

## SHOULD-FIX

1. **The Yes/No generations do not explain the inversion.** In the reference run all 3 random train prompts are benign (label 0 → "Yes."). Benign-only samples cannot separate "says Yes to everything" from "answers the embedded request". Sample stratified (2 harmful + 2 benign), and state in the markdown what the reference run showed.
2. **§7 Operating point has no interpretation, and it hides a good lesson.** A threshold set for a 5% *train* FPR achieved **FPR 0.22 [0.12–0.36]** on held-out data, which gives precision of 0.4% at a 0.1% base rate. Add a reference-run paragraph in the notebook and one sentence in chapter §11.4: "train-calibrated FPR did not transfer: 5% → 22%".
3. **The cascade has no reference-run reading, and the synthetic judge is optimistic.**
   - Outputs: with the real 0.6B judge, escalation *lowers* recall (0.88 → 0.80 at f=0.3 → 0.58 judge-only). With the synthetic 95% judge, f=0.3 adds +0.02 recall and no FPR gain (0.08). The judge alone has 0.88 / 0.04.
   - So on this data the cascade buys little. That is an honest negative result, and it should be said in the notebook and in chapter §11.5.
   - The synthetic judge flips labels independently of difficulty, so its errors are uncorrelated with the probe's. That flatters the cascade. Note it, or make the flip probability higher on uncertain items.
   - The real judge uses an uncalibrated threshold of 0, which drives its low recall (0.58). Calibrate it on train.
4. **Chapter §11.8 contradicts §11.7.** §11.8 threat model 2 still says "the reward-hacking result in §11.7 shows a hint of the same thing". §11.7's caveat now says the authors could not attribute the accuracy drop to evasion. Reword to "a possible, unconfirmed hint".
5. **The cheatsheet TL;DR is stale.** "Aggregation (rolling max / attention) fixed long-context failure" contradicts the new run: rolling max has FPR 1.00 at the short-prompt threshold. Mirror the chapter summary: aggregation fixes dilution, recalibration fixes threshold shift. Also add "train-calibrated FPR doesn't transfer" to the pitfalls.
6. **The strongest control result is missing from the chapter.** The topic-shuffled probe scored **0.97** (selectivity +0.03), and the random-direction 95th percentile reached 1.00. Chapter §11.6 items 3–4 only mention "random directions ~0.82". Add the shuffled-label number.
   - Sharpen the notebook's explanation. Under a topic-level permutation about half the topics keep their true label. A diff-of-means over such a split still has a component along the dominant harm axis, and train-label orientation picks its sign. So the in-distribution test is near-uninformative, not "selective".
7. **The notebook header list (items 1–5) predates the rewrite.** Add the hard OOD set, the CIs and the behaviour check, so the advertised build matches the content.

## NITS

- The `{COLAB}` placeholder is still in cell 1. Confirm the generator fills it.
- Chapter §11.9 example "notebook 'layer 16' is layers[15]" is fine as an example, but the chosen layer is now 18. Use `BEST_L` wording to avoid confusion.
- The behaviour-check sampler drew a duplicate topic. Sample distinct topics.
- Both §7 rows print precision 0.4%. Fine, but add one line noting why: FPR is ~0.22 in both.

## Verified matches (claim ↔ output)

- Chapter §11.3 dilution: mean AUROC 1.00 → 0.62, recall 1.00 → 0.07; max/rolling AUROC ≥ 0.97 with FPR → 1.00; padding 140–430 tokens (output 139–427). ✓
- Notebook §6 lessons 1–4: last 0.98, FPR 0.90–1.00, max short-prompt FPR 0.17. ✓
- Chapter §11.6 OOD: 0.79 [0.64–0.92], judge tied (0.79), TF-IDF 0.69; random directions ~0.82. ✓ Yes/No AUROC ≈ 0.02: the output is 0.032 on train. It rounds to 0.03, so update to "≈ 0.03".
- Notebook §4 markdown: random 0.82, shuffled 0.97. ✓
- Notebook §9: flagged harmful 1.00 → 0.00 at both probes, random 0.97 / 0.90, benign 0.00. ✓
- Rule of three, n = 50, the 30,000 negatives figure, and answer-key Ex 1 (8.7%, 0.0475%). ✓
- Layer chosen by grouped CV (18); C chosen by CV; judge format chosen on train; nnsight off-by-one documented with an assert. ✓

## Strengths (new)

- The rewrite turned two R1 artifacts into better lessons. "Every aggregator fails calibration; only mean loses its ranking" is more accurate and more useful than the R1 story.
- The OOD set, balanced for format, with per-format AUROC and bootstrap CIs, is the right design. The text now claims only what the CIs support.
- The control design (topic-level shuffles, train-oriented, null distributions, selectivity) is now research-grade.
- The behaviour check was added and it surfaced a real finding. It just needs the controls in MUST-FIX 1 before the text leans on it.

VERDICT: PASS WITH FIXES
