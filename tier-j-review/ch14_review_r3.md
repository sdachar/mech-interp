# Ch14 review, round 3

All the R2 MUST-FIXes and SHOULD-FIXes are addressed. I checked the reference table against 14_outputs.txt. Free text 0/0.25/0.41, FC 0/0.62/0.75 with FP 0, probe 1.00 with politics FP 0/0.25/1.00, self-report n=12, the uncalibrated 100% claim (now printed), and Wilson 0.32 vs exact 0.37 all match. What remains are text-only edits; no re-run is needed.

## MUST-FIX

1. **Self-report is described wrongly.** The notebook says "mostly ignored the steering", and chapter §14.4 says "mostly failed … (8–17%)". The printed samples show the steering **broke generation** rather than being ignored: `'\n\n\n…'`, `'**Subject**'`, `'ophone\n\n\n\non\n\nup'`. That is because the hook adds α×norm to *every* position, including the chat template and the generated tokens. Say "steering at these strengths made the self-report degenerate, so this baseline is uninformative here, not negative". Also include α=2 = 0% in the chapter's range (it currently says 8–17%), and change the notebook table cell "low" to 0.00 (n=12).

## SHOULD-FIX

1. The §3b forced-choice bullet still says the threshold is "the largest shift seen on unsteered train sentences", and the print still says "(from 6 unsteered train sentences)". Both are stale: calibration now uses unsteered plus random inputs.
2. (Optional, for a fairer self-report) Steer only the user-content tokens, or use a lower α. Treat it as a note or exercise rather than a required re-run.

## NITS

- The chapter's "both with no false positives" should add "(0/8 per control; up to ~0.32 at 95%)".

## Strengths

- The probe is now fair: raw activation, trained at all α, with a varied "none" class, and it still fails off-list. That lesson is earned now, not built in by the setup.
- Calibrated forced choice with FP 0 against free text is a clean demonstration that the information is present but the decoding format limits what comes out.
- The chapter findings now report false positives for every method. The Eiffel example is labelled idealised. The AO/J-lens mechanisms and the introspection pointer are in.

VERDICT: PASS WITH FIXES (text edits only; no re-run needed)
