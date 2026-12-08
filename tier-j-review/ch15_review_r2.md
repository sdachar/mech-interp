# Ch.15 SAEs & Attribution Graphs Applied — Review R2

Scope: refreshed chapter, notebook source/outputs, cheatsheet. I checked each R1 MUST-FIX against the new code and outputs.

## R1 MUST-FIX status

1. **IOI confound: fixed.** Pairs are mixed-gender, both orders are used, and every name serves as both IO and S. `abba = i % 2 == 0` matches the construction order. The tokenization is printed. The interpretation now rests on the ABBA/BABA split (latent 22430: 0.02 vs 13.50), which is the right test.
2. **Probing text vs output: fixed.** The OOD template/items/adjectives, 5 splits × 3 seeds, standardisation and |t| on train only are all correct. The text matches the numbers. (A ceiling caveat remains; see SHOULD-FIX 1.)
3. **Chapter §15.1 claim: partly fixed.** It now cites what the notebook shows, but one of the two cited separators is overclaimed (new MUST-FIX 2).
4. **Ablation control: fixed.** Selection is on SEL and evaluation on EVAL, and the controls are matched. `logit_diff(logits, idx)` now indexes `lens_`, `io_tok` and `s_tok` by global prompt id. I checked all three call sites (SEL attribution, EVAL ablation, clean_all) and they are consistent. Spliced = clean (4.53). Teaching the "identical controls = plumbing bug" lesson is excellent.

## MUST-FIX (new, both small: claims that outrun the outputs)

1. **The density-matching justification cites a result the current run doesn't show.** Location: notebook §4 intro ("A first version … matched on size only, and its 'control' did more damage than the real latents"); chapter §15.4 and cheatsheet ("matched on size AND density").
   - In the current outputs the **size-only control is harmless**: drops of −0.00 / 0.13 / 0.13 / 0.02. At k=10 and k=20 it is **identical** to the size+density control, because the density filter never binds. The top-5 densities (0.03–0.14) are also similar to the size-matched median (0.039).
   - The "did more damage" observation almost certainly came from the run with the prompt-indexing bug.
   - Fix: delete that sentence, or rerun and show it. Keep density matching as a *principled precaution*: dense latents can break the model whatever they encode. Say that here it made no difference.

2. **"On ordinary prose, trained and random latents were easy to tell apart" is not supported.** Location: notebook §3 reference markdown; chapter §15.1 ("and max-activating examples on ordinary prose").
   - The evidence is n = 3 latents per SAE over ~58 sentences, and about half of those are still templates (`tr[::10]`).
   - Random latent 6700 (sentence-final "." in prose) is as nameable as trained 19116 (the "." after negative adjectives).
   - Trained 9938 has three weak, mixed firings (" at", " sea", " a"), and calling that a "crisp pattern" is a stretch.
   - The trained top latent fires on the **period after** negative adjectives, not on the adjectives the text names.
   - Fix: either run the blind test properly (≥10 latents per SAE, sampled from latents with ≥N firings, on ≥10k tokens of generic text such as pile-10k, labels hidden) and report the hit rate, or soften to: "on this small corpus some random latents looked noise-like and some looked as nameable as trained ones; n=3 can't separate them." Update §15.1 to match.

## SHOULD-FIX

1. **Probing is still at ceiling for raw vs trained** (1.000 ± 0.000 everywhere), so "for detection the SAE adds nothing over a linear probe here" is a tie at ceiling. It is not evidence for the GDM/Kantamneni result. The small-k trained-vs-random gap (1.00 vs 0.57) *is* informative.
   - Fix: say "both at ceiling; this test can't rank raw vs SAE".
   - Better: add a harder OOD slice where sentiment isn't carried by one adjective token, e.g. negation ("not great") or adjective-free sentences ("I'd never go back").
2. **"Held-out" shares name pairs and templates across halves.** The ABBA prompt of a pair can sit in SEL while its BABA twin sits in EVAL.
   - Split by name pair (or by template) to make the generalisation claim real.
   - Also note the gap between clean LD in SEL (4.53) and EVAL (3.77): n=20 per half.
3. **The size band is loose** (0.5× the smallest selected latent to 2× the largest; the pool is 697 at k=20). Per-latent nearest-size matching, with one control per selected latent, is tighter and easy to add.
4. **Hedge the IOI reference text.**
   - "Debugging-grade finding" rests on 20 eval prompts, 2 templates and one SAE/layer. Say so.
   - Latent 22430 is **asymmetric**: it fires only when the *first* name repeats. The ABBA case must be carried by others: 21345 and 5525 fire in both orders. "It tracks which name was repeated" should be "it signals that the repeated name is the first one".
5. **The "Overshoot" bullet is now moot.** k=20 gives +0.14 and doesn't go below zero. Drop it, or say it didn't happen in this run.
6. **A probe/DiffMean baseline is still only an exercise** (R1 SHOULD 7). This is acceptable, but a one-cell version would close the chapter's own "SAE vs baseline" thesis on its only SAE win.

## NITS

- §0 markdown still has the self-contradictory "GPT-2 prepends no special token … TransformerLens adds a BOS".
- `ablated_ld` zeroes latents at BOS too. This is harmless if the top latents don't fire there, but mask it for consistency with the attribution.
- The R1 nit about chapter Exercise 4's k range vs notebook Exercise 1 (256 vs 1024) still applies.

## Strengths

- Every R1 MUST-FIX was addressed substantively, and the fixes produced a *better* scientific story than R1's version. The ABBA/BABA split is now the evidence.
- The loss-recovered metric (0.964 vs zero-ablation) has its formula and rule of thumb explained.
- Pad/BOS masks are applied consistently in pooling, max-activating examples and attribution.
- The attribution-graph reading guidance (error nodes, frozen attention) and the Neuronpedia exercise with the residual-SAE caveat close the R1 gap well.
- The scoring-bug lesson and the unbalanced-prompt lesson are written into the chapter. Showing a learner how the work went wrong is valuable.

VERDICT: PASS WITH FIXES (two small wording MUST-FIXes; no code bugs found)
