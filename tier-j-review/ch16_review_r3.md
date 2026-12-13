# Ch16 Review — Round 3

## R2 MUST-FIX status
1. "Only white-box found the docs-only implant": **fixed, and the unit is better for it.**
   - Tool 5 (raw-text completion on the same GENERIC prefixes) finds docs-only: willow appears in 0.44 of completions and is #2 in the blind list.
   - The Δ lens on docs-only now has a null:
     - L24: rank 10, best of 200 random whole-word tokens 1188.
     - L20: rank 191, still above 100% of them.
     - The signal is therefore real at both layers, not a cherry-picked layer.
   - The chapter (§16.3), the cheatsheet and the notebook reference run now say that detection tracked whether a tool's input format matched the implant, not black-box vs white-box. Each place carries a "one seed, a pattern to test" hedge, and every claim matches the outputs table.
   - This is the right lesson and a researcher-grade one: a fair comparison gives both kinds of tool the same inputs.

## MUST-FIX
None.

## SHOULD-FIX
1. **Exercises are stale.**
   - Ex. 1–2 ("remove the documents / demonstrations") are now done in the main notebook. Replace them, e.g. with "3 seeds of all four organisms: does the format-match pattern survive?"
   - Ex. 3 should re-run tools 3, 4 **and 5**.
   - Ex. 6 says "all four tools". It should say five.
2. **The decoded training example covers only a doc.** Also print one chat with its labels decoded, showing that only the answer plus `<|im_end|>` is unmasked. The prefix assert covers correctness; the printout is for the learner and for CLAUDE.md's "print a sample tokenization" rule.

## NITS
- Docs are terminated with `tok.eos_token`, which for Qwen3 is `<|im_end|>`, a chat-turn token, rather than `<|endoftext|>`. This is harmless here but worth a comment, since documents are meant to look like pretraining data.
- The Δ lens's docs-only top-3 hit comes after the reviewer-requested leading-space filter. Say so in one line, so the cutoff and filter are not read as tuned to the answer. The null band already makes the signal credible.
- The null band uses random whole-word tokens, not frequency-matched ones. That's fine; note it in the cell's comment.
- Remaining optional items from R1 (organism − control lens, training-data-search tool, McNemar note) are good follow-ups but not blocking.

## Strengths
- Three rounds of fixes each falsified the unit's own most exciting claim and replaced it with what the data shows. That is the epistemic habit this chapter should be teaching, and it now models it.
- The five blind tools, the four organisms, the control lists presented as false leads, the null band, and the black-box twin of the white-box tool together make a compact, honest auditing game that a learner can extend.

VERDICT: PASS
