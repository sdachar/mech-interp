# Ch.13 Model Diffing, Forensics & Eval Awareness — Review R3 (senior-interp reviewer)

Scope: verify the R2 MUST-FIXes against the refreshed `13_source.txt` / `13_outputs.txt`, chapter and cheatsheet.

## R2 MUST-FIX status

1. **Thought anchors honestly named: FIXED.** The Part C reference markdown and chapter §13.4 now say "forced answer from truncated reasoning" and give the 0% finish rate. The notebook states the null and the noise-like anti-correlation.
2. **Disjoint readout corpus: FIXED, and well done.** `GENERIC_B` (dialogue, instructions, code) contains no expository prose. Outputs: narrow and mixed-chat rank 1, Oslo control blind #1 " Oslo", mixed-raw rank 93 and absent from the blind top tokens. The claim is now "weakened; most of the apparent erasure came from overlap". That matches the data, and the lesson "check readouts on disjoint text" is a genuinely research-grade one. The chapter §13.1, summary and cheatsheet "Results" were updated.
3. **Forensics verdicts: FIXED.** The two-sided Fisher test is implemented correctly (I checked: 13/30 vs 5/30 gives p = 0.047). There are three verdicts. The "killed" rule (95% upper bound on the drop < 0.15) is a proper equivalence-style rule. H2 is now "not established", with the correct note "can't rule out up to ~0.25". The "credentials don't" overclaim is gone.

No new MUST-FIX.

## SHOULD-FIX (small)

1. **Multiple comparisons.** H4 survives at p = 0.047 out of 4 tests. Under Bonferroni (α = 0.0125) it would be "not established". The text already says "narrowly". Add one clause: "not after correcting for 4 hypotheses; a second edit decides".
2. **Stale or garbled notebook text.**
   - The intro, item 4, still says "with continuations allowed to finish". Change it to "…forced answers after a fixed budget".
   - The Part C intro has a splice error: "…tells you which you are measuring: consecutive prefixes, each estimated once, so the comparison isn't…". Remove the leftover clause.
   - Intro item 3 says "including killed hypotheses", but none was killed in this run. Say "and which hypotheses were killed or not established".
3. **Cheatsheet TL;DR line 56** still says "traces can vanish while behaviour stays". The notebook now shows they *weakened* (rank 93) rather than vanished. Change it to "traces can weaken, and look erased on overlapping readout text, while behaviour stays".

## NITS

- Chapter §13.4 omits the anti-correlation diagnostic that the notebook states (neighbouring importances anti-correlated at about −0.5 under pure noise). One clause would sync them.
- Carried over from R2 (optional): the minimal-edit design (H1/H3 remove the request itself), checking the classifier on Part D outputs, and stating the Part D null as a bound.

## Strengths

The unit now teaches the core habits correctly: blind readouts, a different-quirk control, a disjoint-corpus check that overturned an apparent replication, honest nulls, and test-based verdicts that tell "killed" apart from "not established".

VERDICT: PASS
