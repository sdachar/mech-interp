# 03 — Experiment Design Internals

> The crux: inside a single experiment, how to choose the metric, the dataset, the
> method, and the evals — and *why* each choice is right or a trap. This is where
> most interp results silently become artifacts.

*Fact-checked against primary sources by a separate verifier pass. Sources at the
bottom.*

---

## 1. Metric selection — measure the claim, not an artifact

**The metric *is* the experiment.** A wrong metric silently answers a different
question.

- **Match the metric to the claim.** For circuit/behavior claims, prefer
  **logit-difference** (logit of correct − incorrect answer) over accuracy or full
  loss. It's smooth, sensitive, and isolates the behavior. Accuracy hides magnitude;
  KL/loss mixes in unrelated tokens.
- **Faithfulness vs. completeness.** *Faithfulness* = does your identified circuit
  reproduce the model's behavior on the task? *Completeness* = have you captured
  **all** causal paths, not just some? The full network is trivially faithful *and*
  complete — so good circuits live on the **Pareto frontier of faithfulness ×
  completeness × simplicity (minimum description length).** State where you sit on it.
- **Goodhart / proxy danger.** Any metric you optimize or select against stops
  measuring what you want. Faithfulness scores in particular are **not robust** —
  they shift with ablation type (zero vs. mean vs. resample) and corruption choice,
  so a "high faithfulness" number can be an artifact of the setup (Miller et al.,
  2024). **Report the metric under multiple ablation choices; if the story flips,
  you don't have a result.**

---

## 2. Dataset selection — isolate the phenomenon

- **Counterfactual / paired data.** Build minimal pairs differing *only* in the
  variable of interest, so a clean-vs-corrupted contrast localizes the effect. The
  canonical example is **IOI**:
  `"When John and Mary went to the store, John gave a drink to ___"` (answer: Mary),
  with paired **ABBA/BABA** templates that swap name order. The pairing is what makes
  activation patching interpretable.
- **Control confounds.** Balance name frequency, token length, position, and template
  so the model can't win via a shortcut. Beware **interpretability illusions**: a
  subspace can look causal on curated data yet be an artifact of the distribution
  (Makelov et al., 2023).
- **Random, non-cherry-picked examples.** Always evaluate on a *random* sample and
  eyeball raw outputs before trusting aggregates — cherry-picked prompts are how you
  fool yourself. Report **N and variance**, not a single hero example. (The
  `data-reader` agent exists to pull random rows for exactly this.)

---

## 3. Method choice — and *why*

**Correlation ≠ causation.** This distinction decides your method.

- **Probes** and the **logit lens** are *correlational*: a probe reading a feature
  off activations shows the info is *present*, not that it's *used*; the logit lens
  shows what a layer's projection *resembles*, and can mislead across models.
- **Causal interventions** beat them because they show a component is *used*:
  - **Activation patching** (a.k.a. causal tracing / interchange intervention): copy
    activations between clean and corrupted runs to *localize* which components carry
    the signal. **Denoising** = patch *clean → corrupted*, tests **sufficiency**.
    **Noising** = patch *corrupted → clean*, tests **necessity**. These are **not**
    symmetric mirrors — pick the direction that matches your claim (Heimersheim &
    Nanda, 2024). *(This is easy to get backwards; the mapping here is verified.)*
  - **Ablation** (zero / mean / resample): tests whether a component is *needed*.
    Zero-ablation pushes the model off-distribution; **resample/mean ablation** is
    usually cleaner.
  - **SAEs:** for finding *interpretable features* in superposition — but
    reconstruction error and feature-splitting are real failure modes; don't treat
    SAE features as ground truth.

**Rule of thumb:** *probe to generate hypotheses, patch/ablate to confirm causation,
SAEs to name the variable.*

---

## 4. Evals and *why* — baselines, ablations, controls

- **Sanity checks first.** Before any science: verify the **tokenizer** and **chat
  template** are correct (a wrong space or BOS token invalidates everything), and
  confirm the model actually does the task above chance. (This repo's `CLAUDE.md`
  rule #1: *tokenizer/chat-template first.*)
- **Baselines.** Your method must beat the *obvious* alternative (a random component
  set, the full model, a simple probe). If a dumb baseline matches you, you have no
  result — and you should tune the baseline as hard as your method.
- **Ablations.** Remove components one at a time to show which is **load-bearing.**
  The claim is only as strong as the performance drop when you knock the key part out.
- **Negative controls.** Run the pipeline where you *expect nothing* — a random
  direction, an unrelated task. If it still "finds" structure, your method
  hallucinates.

---

## 5. Pre-registration & forecasting the outcome

Before running, **write down predicted outcomes** and an **outcome → meaning
decision table.** Example:

| Result | Interpretation | Action |
|---|---|---|
| Patching head L9H6 restores > 80% logit-diff | name-mover confirmed | chase it, write it up |
| 20–80% restored | signal is distributed | map the other contributors |
| < 20% restored | hypothesis wrong | drop / re-scope |

Nanda advises **(informally) pre-registering** claims and tracking which results came
*before* vs. *after* you formed the hypothesis — post-hoc interpretation is far
weaker than a confirmed prediction. This kills hindsight bias and forces you to
design experiments whose *every* outcome is informative. (The specific thresholds
above are illustrative, not quoted.)

> This is the same discipline as Ch. 02 §2 (value of information), applied inside a
> single experiment. If you can't fill in the decision table in advance, the
> experiment isn't ready to run.

---

## Quotable principles

- *"An intervention that changes behavior beats a probe that only reads it."*
- *"If the story flips when you change the ablation, you don't have a story."*
- *"Look at random data before you trust the average."*
- *"The full network is trivially faithful — your job is the Pareto frontier."*

---

## Sources (verified)

- Wang, Variengien, Conmy, Shlegeris, Steinhardt, **"Interpretability in the Wild:
  a Circuit for Indirect Object Identification in GPT-2 small"** — [arXiv:2211.00593](https://arxiv.org/abs/2211.00593). *Primary. Origin of the IOI dataset, ABBA/BABA templates, and the faithfulness/completeness framing.*
- Heimersheim & Nanda, **"How to use and interpret activation patching"** — [arXiv:2404.15255](https://arxiv.org/abs/2404.15255). *Primary best-practices paper. Denoising/noising directionality and necessity/sufficiency mapping verified.*
- Nanda, **"How to Think About Activation Patching"** — [Alignment Forum, 2023](https://www.alignmentforum.org/posts/xh85KbTFhbCz7taD4/how-to-think-about-activation-patching). *Primary.*
- Miller, Chughtai & Saunders, **"Transformer Circuit Faithfulness Metrics are not Robust"** — [arXiv:2407.08734](https://arxiv.org/abs/2407.08734). *Primary. Faithfulness scores depend heavily on ablation methodology (Goodhart risk).*
- Makelov, Lange & Nanda, **"Is This the Subspace You Are Looking For? An Interpretability Illusion for Subspace Activation Patching"** — [arXiv:2311.17030](https://arxiv.org/abs/2311.17030). *Primary. Patching can find distributional artifacts — motivates controls.*
- Olah et al., **"Zoom In: An Introduction to Circuits"** — [Distill, 2020](https://distill.pub/2020/circuits/zoom-in/). *Primary. Multiple-independent-lines-of-evidence standard.*
