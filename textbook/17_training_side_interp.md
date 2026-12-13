# Chapter 17: Interpretability During Training — Concept Ablation, Data Attribution and Unlearning

> Cross-links:
> [Chapter 12: Steering & the Refusal Direction](12_steering_and_refusal_direction.md) ·
> [Chapter 13: Diffing & Forensics](13_model_diffing_forensics_eval_awareness.md) ·
> [Chapter 16: Auditing & Model Organisms](16_auditing_and_model_organisms.md) ·
> [Field Map 05](../field-map/05_applied_interp_scorecard.md) · [Glossary](../GLOSSARY.md)
>
> 💻 Notebook: [notebooks/17_training_side_interp.ipynb](../notebooks/17_training_side_interp.ipynb) ·
> 📋 Cheatsheet: [cheatsheets/17_training_side_interp.md](../cheatsheets/17_training_side_interp.md)

## Big picture

Chapters 11–16 used interpretability to **observe** a trained model. This chapter uses it to
**change training**:

1. **Concept-ablation fine-tuning (CAFT):** remove a concept's direction *during* fine-tuning so the
   model can't use it, steering *what generalises*.
2. **Training-data attribution (TDA):** ask which training examples are responsible for a
   behaviour, with influence functions and their cheap relatives.
3. **Unlearning:** remove knowledge or a capability after training, and test whether it is really
   gone.

Tom McGrath (Goodfire) calls the broader idea **intentional design**: interp's real payoff may be
steering training, not explaining finished models. The open question over all of it is **Goodhart's
law**: once an interp signal shapes training, training can learn to route around it.

And there is a bar to clear. Anthropic's "Teaching Claude Why" showed that *behavioural* training
choices alone can move misbehaviour a lot (one intervention took a blackmail rate from 65% to 19%).
**Any interp-based training fix has to beat a principled behavioural intervention, not just
no intervention.**

## Learning goals

1. Implement CAFT on a toy task with an ambiguous objective, and test it against standard
   fine-tuning and a random-direction control.
2. Compute gradient-similarity data attribution and validate it with a planted-duplicate check.
3. Run gradient-ascent unlearning and a **relearning attack**, and explain why "the eval score went
   to zero" is not evidence of removal.
4. State the main evidence and caveats for each method as of 2026.

---

## 17.0 Basics, from first principles

**Why intervene during training?** Fine-tuning data is usually compatible with many
generalisations. "Answer like these examples" might mean "follow the sentiment" or "follow the
topic" if, in the data, the two always agree. The model picks one; you only find out off
distribution. If you know a concept you *don't* want it to use, you can make that concept
unavailable while it learns.

**CAFT in one line.** During fine-tuning, project a concept direction $\hat c$ out of the residual
stream (chapter 12's projection, though CAFT applies it at chosen layers rather than at every write), so gradients can't build a solution that relies on it:

$$ h \leftarrow h - (\hat c^\top h)\,\hat c \quad\text{(during training only; removed at test time)} $$

At test time the ablation is removed, so the model keeps its other abilities, but the *learned
change* doesn't depend on $\hat c$.

**Data attribution in one line.** The first-order influence of training example $z$ on test
example $x$ is roughly the dot product of their loss gradients:

$$ \text{infl}(z \to x) \approx \eta\, \nabla_\theta L(x)^\top \nabla_\theta L(z) $$

(TracIn sums this over checkpoints; influence functions replace the plain dot product with an
inverse-Hessian-weighted one.)

**A worked number.** Two training examples have gradient dot products with a test example of
+4.0 and −1.0, learning rate 0.01. A step on the first lowers the test loss by about 0.04; a step on
the second raises it by about 0.01. The first is a *proponent*, the second an *opponent*.

**Unlearning.** Make the model fail at some knowledge (e.g. a hazardous topic) while keeping
everything else. **Gradient ascent** raises the loss on the forget set; **RMU** (from the WMDP
benchmark, [2403.03218](https://arxiv.org/abs/2403.03218)) instead scrambles the activations on
forget-set inputs at a chosen layer, while a retain loss keeps other behaviour intact.

## 17.1 Concept-ablation fine-tuning (CAFT)

CAFT ([Casademunt et al., 2507.16795](https://arxiv.org/abs/2507.16795)) identifies directions for
unwanted concepts (with SAEs or PCA) and ablates them during fine-tuning. On emergent misalignment
(chapters 12 and 16), it reduced misaligned responses roughly **10×** without degrading the training task.

Caveats as of Dec 2026:
- The strength of the data-side baselines it was compared against is **unverified** (field map
  scorecard).
- It needs the unwanted concept to be known and representable as a direction.
- It is a training-time intervention driven by an interp signal, so it is subject to Goodhart
  pressure in longer runs.

**What the notebook found** (our own run, Qwen3-0.6B, 3 seeds). In a toy where topic and sentiment
always agree in training and standard fine-tuning learns the sentiment shortcut almost every time
(topic-following 0.02), ablating one sentiment direction at one layer during training raised
topic-following to **0.32 ± 0.09**, against 0.01 for a random-direction control. Checks confirmed
the direction captured sentiment (AUROC 1.00 on held-out subjects), barely disturbed the model (KL
0.016), and that topic was learnable at all (1.00 with decorrelated data). A real but partial shift:
one direction removes only part of a concept spread over many. In prototype runs that are not
part of the final notebook, ablating more aggressively (several directions, or every residual write)
stopped the model learning anything, which suggests a dose–response trade-off (notebook Exercise 1 tests it).

**The cousin: preventative steering.** Persona-vector work (chapter 12) *adds* a trait direction
during fine-tuning so the weights don't need to move toward the trait. CAFT *removes* a direction.
Both use the residual stream as a lever on what training learns.

## 17.2 Training-data attribution

**Influence functions at LLM scale.** Grosse et al.
([2308.03296](https://arxiv.org/abs/2308.03296)) scaled influence functions (with an EK-FAC Hessian
approximation) to large language models and used them to study generalisation: which pretraining
documents most influenced a given completion.

**Cheaper relatives.** TracIn ([2002.08484](https://arxiv.org/abs/2002.08484)) uses gradient dot
products across checkpoints; TRAK ([2303.14186](https://arxiv.org/abs/2303.14186)) uses random
projections of gradients. In practice, gradient similarity on the final model is a cheap,
often-useful first pass.

**The honest status.** Neel Nanda's 2026 research map lists training-data attribution under applied
interp and says "the mathematical claims here are basically bullshit" but the methods are useful in
practice. The assumptions behind influence functions (convexity, a well-defined optimum) don't hold
for neural network training; what survives is that the rankings often surface relevant examples.
Validate them with a **planted-duplicate check** (put a near-copy of the test example in training: it
should rank at the top) and, when you can afford it, by **removing the top examples and retraining**.

**What the notebook found** (our own run). With LoRA-gradient cosine similarity, a planted
near-duplicate of a test sentence ranked **#1** of 120 training examples, while a plain TF-IDF text
similarity ranked it #5. But the margin over the next example was tiny (0.008) and every score was
positive: after training, training gradients all point in broadly similar directions, so rankings
carry more information than raw scores. A sanity check passed, not a validation; retraining
without the top examples is the real test.

**Data search as an auditing tool.** In Anthropic's auditing-agents work, semantic search over
training data helped as much as the interp tools (chapter 16). Sometimes the best attribution
method is a good search engine.

## 17.3 Unlearning

The scorecard calls interp-based unlearning **contested**:

- Earlier work found that clamping single SAE features could unlearn some hazardous-knowledge
  (WMDP-Bio) questions with small side effects, but interventions on many features at once had
  side effects as large as or larger than RMU's ([Farrell et al., 2410.19278](https://arxiv.org/abs/2410.19278)).
- SSPU ([2505.24428](https://arxiv.org/abs/2505.24428)) claims SAE-guided unlearning *beats* the
  strongest baseline on WMDP-Cyber.
- No interp-based unlearning method is deployed.

**The bigger issue: is anything removed?** Unlearning evaluations usually measure whether the model
*outputs* the forgotten knowledge. But knowledge that is suppressed rather than removed can come
back: **relearning attacks** fine-tune briefly on a small, often related-but-different dataset and
watch the forgotten knowledge return (e.g. fine-tuning on accessible facts recovered about 88% of
unlearned accuracy in [Deeb & Roger, 2410.08827](https://arxiv.org/abs/2410.08827)), and probes can often still read the "forgotten" information
from activations. A white-box check (does a probe still find it?) plus a relearning attack is the
minimum standard.

**What the notebook found** (our own run, Qwen3-0.6B). Gradient ascent on a planted fictional fact
has no floor: run for a fixed 10 epochs, it took recall to 0 by destroying the model (held-out
retain 0.88 → 0.25; answers like "T T T T…"). Stopped at the first epoch where recall hit 0, it kept
most general ability but still leaked fragments, and the continuous measure told a different story
from recall: the log-probability of the fact was −6.3, **14 nats closer to it than a model that never
knew it (−20)**, before any attack. In the relearning attack (3 relearning seeds on one unlearned model), **one gradient step** on two
held-out examples restored it fully, while a fresh model needed about six. The knowledge was hidden
shallowly, not removed, and an output-level eval ("recall 0") missed it entirely. The fresh-model
baseline and the continuous metric are what make that visible.

## 17.4 Running this at research scale

- **CAFT:** directions from SAE latents or PCA of activation differences; ablate at the layers the
  paper recommends; compare against data-side fixes (rebalancing, filtering) tuned with equal
  effort.
- **TDA:** use LoRA gradients or random projections (TRAK-style) to keep memory manageable; always
  run the duplicate check; report rankings for random test examples, not just interesting ones.
- **Unlearning:** report forget-set accuracy, retain-set accuracy, **probe recovery** and
  **relearning** curves together.

---

## 17.5 Frontier: what's happening now (as of Dec 2026)

- **Intentional design is the strategic bet** of Goodfire and parts of Anthropic: use interp to
  shape training. The evidence so far is a handful of controlled results (CAFT, preventative
  steering, probe penalties in RL from chapter 11).
- **Science of post-training.** Neel's map stresses that most of Gemini's safety behaviour reportedly
  comes from SFT rather than RL, and that data filtering fails more often than expected. Knowing
  *which stage* teaches *what* is a prerequisite for targeted interventions.
- **Behavioural baselines got stronger.** "Teaching Claude Why" and Model Spec Midtraining show large
  effects from principled data and training choices. Interp-based fixes must beat these.
- **Unlearning robustness** is a live research area: methods that survive relearning attacks and
  white-box probing are the target.

**Who to follow.** Casademunt and colleagues (CAFT); Goodfire (McGrath: intentional design);
Anthropic (Grosse: influence functions; Teaching Claude Why; persona vectors); the WMDP/RMU authors;
GDM (science of post-training).

**Open problems.**
1. CAFT against strong, equally tuned data-side baselines, on a realistic fine-tune.
2. Does CAFT or preventative steering survive long training runs (Goodhart)?
3. Data attribution validated by retraining at scale, on behaviours that matter (e.g. eval awareness).
4. Unlearning that passes probe-recovery and relearning tests.

---

## Exercises

### 🟢 Exercise 1: Ambiguous data
Write three tiny training sets in which two different rules fit perfectly. For each, design one test
example that distinguishes the rules.

### 🟢 Exercise 2: Influence arithmetic
Gradient dot products with a test example: +2.0, +0.5, −3.0; learning rate 0.05. Which example
helps most? Which hurts? Estimate each one's effect on the test loss.

### 🟢 Exercise 3: What counts as removed?
A model's accuracy on a forget set drops to chance after unlearning. List two further tests that
could show the knowledge is still there.

### 🟡 Exercise 4: CAFT layer sweep
In the notebook, ablate the spurious concept at different layers. Where does CAFT work best? Does
ablating at every layer hurt the main task?

### 🟡 Exercise 5: Opponents
For one test example, show the most *negative* influence scores. Are they examples of the other
class, or something more interesting?

### 🔴 Exercise 6: Retrain to validate
Remove the top-10 influential training examples for a test prediction and retrain. Does the
prediction change more than when removing 10 random examples?

### 🔴 Exercise 7: RMU-lite
Implement an RMU-style objective (push forget-set activations at one layer toward a random vector,
keep retain-set activations unchanged). Compare its relearning curve with gradient ascent's.

---

## Chapter summary

- **CAFT** ablates an unwanted concept during fine-tuning to steer generalisation (≈10× fewer
  misaligned responses on emergent misalignment; baseline strength unverified).
- **Data attribution** (influence functions, TracIn, TRAK): the theory is shaky, the rankings are
  often useful. Validate with planted duplicates and retraining.
- **Unlearning** is contested for interp-based methods, and output-level evals overstate removal.
  Always test probe recovery and relearning.
- Every training-side interp fix must beat a **principled behavioural intervention**, and survive
  **Goodhart pressure**.
- This completes Tier J. Return to the [Field Map](../field-map/06_directions_and_positioning.md)
  to choose a research direction.
