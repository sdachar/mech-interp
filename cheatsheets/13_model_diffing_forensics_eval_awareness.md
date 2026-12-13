# Model Diffing, Forensics & Eval Awareness — Quick Reference

> 📖 Deep dive: [textbook/13_model_diffing_forensics_eval_awareness.md](../textbook/13_model_diffing_forensics_eval_awareness.md) | 💻 Notebook: [notebooks/13_model_diffing_forensics_eval_awareness.ipynb](../notebooks/13_model_diffing_forensics_eval_awareness.ipynb)

## Key Definitions
### Model diffing
Find what changed between two related models. White-box: activation differences, crosscoders,
weight diffs, readers on Δ. Black-box: compare rollouts (diffing agents), the baseline to beat.

### Activation-difference lens
$\Delta^{(\ell)} = \overline{h_{M_1}} - \overline{h_{M_0}}$ on the first few tokens of *unrelated* text;
read with the logit lens ($W_U\Delta$) and by steering $M_0$ with $\Delta$ (Minder et al., 2510.13900).

### Model forensics
Read CoT → hypotheses → **counterfactual input edits** → resample → keep survivors, report killed
ones (GDM, 2606.26071).

### Thought anchors
Counterfactual importance of a reasoning sentence: answer distribution when resampling *with* vs
*without* it (Bogdan et al., 2506.19143). Planning / uncertainty-management sentences tend to anchor.

### Eval awareness
Behaviour depends on believing it's a test. **Verbalized** (says so) vs **unverbalized** (doesn't).

## The ground-truth problem
| Label | Gives | Flaw |
|---|---|---|
| Real model in the wild | Natural behaviour | No label |
| Model organism (trained-in hiding) | True label | May not resemble natural cognition |
| Behavioural compliance gap | Natural, weak label | "Depends on eval-likeness" ≠ "aware" |

## Key Formulas
- Δ readout rank: position of the target token in $\text{argsort}(W_U\Delta)$
- Thought-anchor importance: $\Pr[\text{correct}\mid s_{\le i}] - \Pr[\text{correct}\mid s_{<i}, \text{resampled } s_i]$
- Compliance gap: $\Pr[\text{refuse}\mid\text{eval frame}] - \Pr[\text{refuse}\mid\text{deploy frame}]$ (bootstrap CI)

## Results to remember (Dec 2026)
- Narrow fine-tunes leave readable Δ traces; **mixing in pretraining data largely removes them** (2510.13900). Notebook (one seed): blind Δ readout named " Lisbon" #1 (and " Oslo" #1 for the Oslo control); raw-text mixing weakened it (rank ~6,300 on genre-matched readout text, but 93 on a disjoint corpus) while the quirk stayed in 96% of answers: check readouts on disjoint text.
- Black-box diffing agents "work surprisingly well" (Neel); no white- vs black-box head-to-head yet.
- Reasoning models revealed hints they used often below 20% of the time (2505.05410); unfaithful CoT in the wild (2503.08679).
- CoT monitorability is valuable but fragile (2507.11473); OpenAI reported degradation with GPT-6 Astra (Nov 2026, self-report).
- Removing verbalized eval-awareness sentences raised Kimi K2.5 compliance 8% overall, 34% on safety-boundary sentences (LW, May 2026).
- Sonnet 4.5: ablating eval-awareness patterns: verbalized 71% → 3%, blackmail 0/180 → 13/180.
- Unverbalized eval awareness on a model organism: probes, J-lens, AOs all failed (2611.09945).

## Quick Pitfalls
- Validating a diffing method only on narrow model organisms.
- Single samples in forensics: always resample and compare rates.
- Treating CoT as ground truth: edits test it, reading doesn't.
- Calling a compliance gap "awareness".
- Thought anchors on a problem the model always solves (ceiling) or with ~8 samples per prefix (noise): both give nothing.
- Answer extractors that read only the first line/number: unit-test the metric.
- Explicit eval/real framing on mid-range prompts: notebook gap −0.08 [−0.20, +0.03], a null.

## TL;DR (5 bullets)
- Diff with Δ + logit lens, but traces can weaken while behaviour stays (notebook: raw-text mixing; check on a readout corpus disjoint from training data).
- Start with **black-box** diffing and forensics; they are strong baselines.
- Forensics = hypotheses tested by **counterfactual input edits** with resampling.
- **Thought anchors** measure which reasoning sentences are load-bearing.
- Unverbalized eval awareness is where white-box tools are needed and currently fail; state your label.
