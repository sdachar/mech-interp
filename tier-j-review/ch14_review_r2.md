# Ch14 review, round 2

The round-1 MUST-FIXes are substantively addressed. I checked every number in the new notebook reference table against 14_outputs.txt, and they all match. The remaining problems are smaller: stale text, one wrongly counted baseline, and a selective chapter summary.

## MUST-FIX

1. **§3 intro bullets are stale and contradict §3b.** The notebook §3 list still says "Probe baseline: a nearest-direction classifier … projection of (steered − unsteered mean)" and "Controls: no steering, and a random vector". The code is now a 5-class logistic regression on the raw activation, and there are three controls including politics. Rewrite the bullets or replace them with a pointer to §3b.
2. **The self-report n is wrong, and so is its CI.** `st["self"] += len(SOURCES_TEST) * (...)` makes **one** generation per concept per α count 8 times. The real n is 4 trials per α (one per concept), so 0.25 at α=0.5 is **1/4**, and the printed Wilson CI [0.13–0.42], computed on n=32, is invalid. Each control false positive is a single generation (0/1). Fix: report k/4 with its own CI (1/4 gives about [0.05, 0.70]), mark the false positives as n=1, and **print the 4×3 self-report outputs**. Right now "mostly ignored the steering" can't be checked, and the non-monotone 1/4 → 0 → 0 could just be gibberish at high α.
3. **The chapter's "What the notebook found" leaves out the forced-choice reader's false alarms** (textbook §14.4). It reports 41% vs 91%, but not that the same reader named a concept for **25–38% of random vectors**. That is the selective-reporting habit this chapter warns against. Add the FP figures, and say "the information was there" only together with them.

## SHOULD-FIX

1. **The worked example is still presented as real** (textbook §14.0: "the model continues 'a city in France'"). The actual run put the Eiffel Tower in the United States. Label it illustrative, or use the run's output. This was round-1 SHOULD-FIX 1; only the notebook half was done.
2. **The probe got less tuning than the readers**, and "every method fails somewhere" leans on that (CLAUDE.md: tune the baseline comparably). The reader got a layer grid, and the forced-choice reader got calibration. The probe was trained at α=1 only, on 30 points with d=1024, and with no off-list or random negatives. Add one probe trained on mixed α (0.5–2) with random and off-list negatives in "none". If it holds up, the "a probe is only as good as its training distribution" lesson stays honest; if not, the table currently overstates probe fragility.
3. **Calibrate forced choice against random-vector inputs too.** The threshold is the maximum over only 6 unsteered train sentences, and that is why random false positives are 25–38%. Calibrate on unsteered plus random-steered train activations, or report hit rate at matched FP.
4. **"Uncalibrated version picked a concept 100% of the time"** (notebook §3b, chapter) doesn't appear in any executed output. Either add a cell that shows it or mark it "(from a development run)".
5. **Wilson arithmetic.** The notebook says 0/8 "allows ~0.37 (Wilson upper bound)". The Wilson upper bound for 0/8 is about **0.32**; 0.37 is the exact Clopper–Pearson bound (or rule-of-three). Fix the label.
6. **Chapter mechanism paragraphs and frontier items are still missing** (round-1 SHOULD-FIX 9, 10): how AOs inject activations, what the J-lens computes, a pointer to concept-injection introspection work, and open AO checkpoints. The self-report baseline now exists in the notebook, but the chapter never names the line of work it comes from.

## NITS

- §3a still calls the train sentences "validation". They now also train the probe and calibrate forced choice, so name them "train/dev".
- Assert that each `LABEL_TOK` label (" ocean", " food", …) is a single token. Right now the code silently takes the first sub-token.
- The template-echo rate is reported for planted trials only. Add it for the controls (the sampled controls show echoes).
- The cheatsheet still says "readers win on open-ended discovery" (unhedged). It should also carry the new lesson: forced choice ≫ free text, and calibrate against null inputs.
- The plot has no error bars or false-positive series.

## Strengths

- The probe is now fair in access (raw activation only), has a "none" class, and reports false positives. The off-list politics control is a good addition, and it exposed a real probe failure (1.00 FP at α=2).
- The free-text vs forced-choice comparison is the most instructive result in the unit: the information is present, but the decoding format limits it. The template-echo rate turns "FP=0" into the honest "silence, not insight".
- The random examples now span all α and all controls. Wilson CIs are reported on the planted trials. §2 text now matches the outputs: the wrong country, the priming echo, and the deep-layer explanation.

VERDICT: PASS WITH FIXES
