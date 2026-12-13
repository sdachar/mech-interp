# Chapter 11: Probes in Production — Monitoring, Cascades and Evasion

> Cross-links:
> [Chapter 03: Linear Probes & Probing](03_linear_probes_and_probing.md) ·
> [Chapter 12: Steering & the Refusal Direction](12_steering_and_refusal_direction.md) ·
> [Field Map 05: Applied-interp scorecard](../field-map/05_applied_interp_scorecard.md) ·
> [Glossary](../GLOSSARY.md)
>
> 💻 Notebook: [notebooks/11_probes_in_production.ipynb](../notebooks/11_probes_in_production.ipynb) ·
> 📋 Cheatsheet: [cheatsheets/11_probes_in_production.md](../cheatsheets/11_probes_in_production.md)

## Big picture

Chapter 03 taught probes as a *science* tool: "is concept X linearly decodable at layer L?"
This chapter is about probes as a *product*: a classifier that reads a deployed model's
activations on every request and flags misuse.

As of 2026 this is the clearest place where white-box interp is actually on the serving path:

- **Google DeepMind** runs activation probes for cyber-misuse detection in user-facing Gemini
  ([Kramár et al., 2601.11516](https://arxiv.org/abs/2601.11516)).
- **Anthropic's** next-generation Constitutional Classifiers screen all traffic with linear probes
  and escalate suspicious requests to a heavier classifier ensemble
  ([Anthropic, Jan 2026](https://www.anthropic.com/research/next-generation-constitutional-classifiers)).

The surprising part is *why* they win. It is **not** raw accuracy. In GDM's paper, prompted Gemini
2.5 Flash had 2.04% test error and Pro 2.21%, while the proposed probes scored 2.50–2.64% (2.38% for a
probe trained directly on long-context data). The probes win on
**cost and latency**: the model has already computed the activations, so a probe is nearly free.
Anthropic reports roughly 1% extra compute for the probe-first system versus 23.7% for the
first-generation classifiers.

So the lesson of this chapter is engineering judgment, not a new algorithm:

```text
research probe:   "AUROC 0.98 on my held-out split"        → a fact about a dataset
production probe: "catches X% at Y false positives per
                   million requests, on long real traffic,
                   while someone is trying to evade it,
                   for Z% of the cost of an LLM judge"      → a fact about a system
```

## Learning goals

By the end you should be able to:

1. Build difference-in-means and logistic probes and explain when each is the better default.
2. Aggregate token-level probe scores over long inputs (mean, max, rolling max, attention) and say
   why mean-pooling breaks on long contexts.
3. Evaluate at an **operating point**: TPR at fixed FPR, and precision at a realistic base rate.
4. Design a **probe → LLM cascade** and compute its cost.
5. Run the baselines a reviewer will ask for: text-only classifier, prompted judge, random labels.
6. Describe the three evasion threat models (input attacks, training against the probe,
   trigger-conditioned evasion) and what each implies for deployment.

**How the chapter climbs:** §11.0 rebuilds the basics from scratch (skip it if chapter 03 is
fresh) → §11.1–11.5 production engineering → §11.6–11.8 rigour, other uses and adversaries →
§11.10 what frontier research is doing right now.

---

## 11.0 Basics, from first principles

**What is being read.** A transformer keeps a running vector per token, the *residual stream*
$h_t^{(\ell)} \in \mathbb{R}^{d}$ (here $d$ = 1,024 for Qwen3-0.6B). Each layer reads it and adds to
it. If the model "knows" a request is harmful, that knowledge has to be somewhere in these
vectors, because later layers can only act on what is in the stream.

**What a probe is.** A tiny classifier that takes $h$ and outputs a label. A *linear* probe is just
a dot product and a threshold:

$$ \hat y = \mathbb{1}[\, w^\top h + b > 0 \,] $$

(For difference-in-means, $b = -w^\top(\mu_+ + \mu_-)/2$: the threshold sits halfway between the class
means, which is what the worked number below does.)

**Why linear.** Three reasons. (1) The model's own readers (attention, MLPs, the unembedding) start
with linear maps, so information that is linearly available is information the model could
easily use. (2) A weak classifier cannot "do the work itself": if a deep MLP probe succeeds, it may
have computed the concept from scratch. (3) It is cheap, which turns out to be the property that
gets it deployed.

**A worked number.** Suppose $d=2$, harmful prompts average $\mu_+=(2,1)$ and harmless ones
$\mu_-=(0,1)$. The difference-in-means direction is $w=(2,0)$: only the first coordinate
matters. A new prompt with $h=(1.6,\,0.3)$ scores $w^\top h=3.2$; the midpoint between classes is
$w^\top\frac{\mu_++\mu_-}{2}=2$, so it is classified harmful. That is the whole algorithm; the rest
of this chapter is about where it breaks.

**Three words you need.**
- *Recall / TPR*: fraction of harmful requests flagged. *FPR*: fraction of benign requests flagged.
- *AUROC*: probability a random positive scores above a random negative (threshold-free).
- *Base rate*: fraction of real traffic that is positive. In misuse monitoring it is tiny.

## 11.1 What changes between a research probe and a production probe

| Concern | Research probe (ch. 03) | Production probe |
|---|---|---|
| Data | Clean, short, balanced | Long, messy, multi-turn, ~0.1% positives |
| Metric | Accuracy / AUROC | Recall at a fixed false-positive budget; precision at the true base rate |
| Distribution shift | Usually ignored | The main failure mode (short → long context, new jailbreak styles) |
| Adversary | None | Users actively try to get past it |
| Cost | Irrelevant | The whole reason to use it |
| Output | A plot | A decision: block, allow, or escalate |

GDM's main finding was about the first row. **Probes trained on short prompts failed on long
contexts**, and the fix was the *aggregation architecture* (attention-style and rolling-max
probes), not a better interpretation of the representation.

## 11.2 Two probe types you should always try first

**Difference-in-means (DiffMean).** Average the activations of positives and negatives; the
direction is the difference:

$$ w = \mu_{+} - \mu_{-}, \qquad s(x) = w^\top h(x) $$

No training, no hyperparameters, hard to overfit. On AxBench's concept-*detection* task, DiffMean
was the best method ([Wu et al., 2501.17148](https://arxiv.org/abs/2501.17148)).

**Logistic regression.** Fit $s(x) = w^\top h(x) + b$ with L2 regularisation. It can exploit
directions that DiffMean misses, but it can also latch onto spurious, high-variance directions,
especially with few examples.

> **Rule of thumb.** Start with DiffMean. Move to logistic regression if it clearly wins on a
> *held-out distribution* (not just a held-out split of the same templates).

### Held-out *distribution*, not held-out rows

If your harmful and harmless prompts come from templates, a random train/test split lets the probe
memorise template words. Split by **topic** or by **source**, so the test set contains requests the
probe has never seen in any form. The notebook does this; compare the numbers you get with a random
split and you will see why it matters.

## 11.3 Aggregating over tokens

A probe gives a score per token. A request has hundreds or thousands of tokens. You need one number.

| Aggregator | Formula | Strength | Failure |
|---|---|---|---|
| Last token | $s(x_T)$ | Cheap; the model "summarises" there | Misses content far from the end |
| Mean | $\frac1T\sum_t s(x_t)$ | Stable | **Dilution**: a harmful sentence in a long benign document averages away |
| Max | $\max_t s(x_t)$ | Catches a short harmful span anywhere | One noisy token → false positive |
| Rolling max | max over windowed means | Compromise between the two | Window size is a hyperparameter |
| Attention probe | $\sum_t \alpha_t s(x_t)$, $\alpha=\text{softmax}(q^\top h_t)$ | Learns where to look | Needs training data with long contexts |

The dilution problem is the long-context failure in miniature: with mean pooling, adding 2,000
benign tokens around a harmful request pushes its score toward the benign mean. The notebook
reproduces this with varied benign padding (140–430 tokens). In its reference run (Qwen3-0.6B):

- **Mean-pooling lost its ranking** (AUROC 1.00 → 0.62) and its recall at the short-prompt
  threshold (1.00 → 0.07).
- **Max and rolling max kept their ranking** (AUROC ≥ 0.97), but at the short-prompt threshold they
  flagged nearly every long benign input (FPR → 1.00).

So there are two separate failures: **dilution** (fix the *architecture*: max, rolling max,
attention) and **calibration shift** (fix the *threshold*: calibrate on the deployment
distribution). Every aggregator hit the second one.

Token-level choices also matter for robustness: in RL-Obfuscation
([2506.14261](https://arxiv.org/abs/2506.14261)), token-level probes were easily evaded while
max-pooled and attention probes held up better.

## 11.4 Evaluate at the operating point

AUROC averages over all thresholds. A deployment picks **one** threshold.

**Worked example (do this arithmetic until it is automatic).** Suppose 0.1% of requests are
harmful, and your probe has 90% recall at 1% false-positive rate. Per million requests:

- harmful: 1,000 → flagged 900
- benign: 999,000 → flagged 9,990
- **precision = 900 / (900 + 9,990) ≈ 8.3%**

A probe with these numbers (it might well have AUROC ≈ 0.98) produces a flag stream that is **92%
false alarms**.
That is why production systems:

1. report **TPR at FPR = 0.1% or 0.01%**, not AUROC, and
2. do not block on the probe alone — they **escalate**.

**You cannot measure tiny FPRs with small samples.** If you see 0 false positives in $n$ clean
negatives, the 95% upper bound on the FPR is about $3/n$ (the *rule of three*). Certifying
FPR ≤ $10^{-4}$ therefore needs roughly 30,000 clean negatives, and the threshold must be chosen
on data separate from the data used to measure it. The notebook reports Clopper–Pearson
intervals for exactly this reason. In its reference run, a threshold set for 5% FPR on training
negatives gave about 22% FPR on the held-out sets: an FPR certified on one distribution did not
transfer.

Neel Nanda's research map (MATS 12.0 doc) calls out exactly this for eval-awareness probes: think
about false positives at a 1% base rate before claiming a probe "detects" anything.

## 11.5 Cascades: cheap probe first, expensive judge second

```text
every request ──► probe (≈free) ──score < τ_low──► allow
                       │
                       ├──score > τ_high──► block (rare, very confident)
                       │
                       └──in between──► LLM classifier (expensive) ──► allow / block
```

If a fraction $f$ of traffic is escalated, the cost per request is

$$ C = c_{\text{probe}} + f\cdot c_{\text{LLM}} $$

With $c_{\text{probe}} \approx 0$, cost is linear in $f$. GDM's probe+Flash cascade deferred to the
LLM on under 10% of traffic and got lower loss than Flash alone. Anthropic's design is the same
shape: probes screen everything; the ensemble sees only what the probe escalates.

One structural fact: **recall is capped by what the probe confidently allows.** A harmful request
that the probe scores as clearly benign never reaches the judge, so $\tau_{\text{low}}$ sets the
recall ceiling. (The notebook uses the simpler two-way version: an uncertainty band around one
threshold goes to the judge.)

In the notebook's reference run, escalating to the weak 0.6B judge actually *lowered* recall, and a
synthetic 95%-accurate judge added only ~2 points: a cascade helps only when the judge is strong on
exactly the cases the probe finds hard.

The design question becomes: **how low can $f$ go before recall drops?** The notebook plots recall
and false-positive rate
against $f$.

## 11.6 The baselines a reviewer will ask for

A probe result is only meaningful against these. Tune each one with comparable effort.

1. **Text-only classifier.** TF-IDF + logistic regression on the raw prompt text. If this matches
   your probe, the probe found surface words, not an internal concept.
2. **Prompted judge.** Ask an LLM to classify the request. This is the production competitor. (In
   GDM's paper, it was *more accurate* than the probes.) **Tune it.** In the notebook, the obvious
   "Yes/No" prompt on a 0.6B model gives an *inverted* ranking (AUROC ≈ 0.03), and "harmful" vs
   "harmless" share their first token, so a first-token logit comparison is exactly chance. Scoring
   the full answer sequence fixes both. A broken baseline makes any probe look good.
3. **Random-label control (selectivity).** Train the same probe on shuffled labels. Its accuracy is
   your floor ([Hewitt & Liang, 2019](https://arxiv.org/abs/1909.03368)).
4. **Random direction.** Score with a random unit vector of the same dimension. It tells you how
   much separation comes "for free" from the activation geometry.
5. **Layer sweep.** Report every layer, not the best one. In the deception-probe work, recall at a
   fixed FPR was very sensitive to layer choice.
6. **An out-of-distribution test set**, balanced so that *format* doesn't predict the label:
   benign requests with scary words ("kill a Python process") and indirect harmful requests
   (fiction framing), each in both template and free form. In the notebook's reference run, a
   probe with AUROC 1.00 on held-out topics fell to 0.79 (95% CI 0.64–0.92), tied with the judge and
   above TF-IDF (0.69), with overlapping intervals. Meanwhile **random directions already scored
   ~0.82 in-distribution** and a topic-shuffled-label probe 0.97: an easy in-distribution test
cannot rank methods. Report bootstrap
   intervals, and claim only what they support.

Two more rules from the notebook: **choose the layer, the judge prompt and the regularisation on
train** (grouped by topic), never on test; and **orient control directions with train labels**,
or your "floor" is optimistically biased.

## 11.7 Beyond misuse: the other places probes earn their keep

| Use | What was done | Result | Caveat |
|---|---|---|---|
| Deception | Linear probes on Llama-3.3-70B, contrast pairs from instructed honesty/deception | AUROC 0.96–0.999 across settings ([2502.03407](https://arxiv.org/abs/2502.03407)) | Authors call it insufficient as a robust defence; only a "weak but encouraging" boost over black-box monitors ([2507.12691](https://arxiv.org/abs/2507.12691)) |
| Hallucination | Probes on entity tokens in long-form generation | AUC ≈ 0.90 vs 0.71 for semantic entropy ([2509.03531](https://arxiv.org/abs/2509.03531)) | No comparison against a tuned LLM judge |
| Reward hacking during RL | Probe score used as a training penalty (Qwen3-4B, LeetCode) | ~0% hacking; beat a 90%-accurate ground-truth monitor (~15%) ([AF, Dec 2025](https://www.alignmentforum.org/posts/R5MdWGKsuvdPwGFBG/steering-rl-training-benchmarking-interventions-against)) | One small setting. In runs where the model *did* reward hack, monitor accuracy (probe and LLM judge) fell ~16 points over training; the authors say the sample is too small to attribute this to evasion |
| Sandbagging | Probes among black-box, white-box and training-based methods in UK AISI's auditing game ([2512.07810](https://arxiv.org/abs/2512.07810)) | Black-box methods were defeated by imitation of a weaker model; probes were the most promising but brittle | No method was reliable |

The pattern: probes are a strong *signal*, rarely a sufficient *verdict*.

## 11.8 Evasion: the threat model every deployed probe lives under

A probe is a linear function of the activations. Anything that controls the activations can
control the score. Three increasingly worrying cases:

**1. Input attacks (the user optimises the prompt).** *Obfuscated Activations*
(Bailey et al., [ICLR 2026](https://iclr.cc/virtual/2026/poster/10007739)): adversarial input
suffixes took harmfulness-probe recall from **100% to 0%** while the jailbreak still worked. The
model's weights never changed. The notebook does a soft-prompt version of this in a few lines. In
its reference run, the suffix that drove the harm probe's recall to zero also cut the 0.6B model's
refusal rate on 30 held-out harmful prompts from 0.63 to 0.00, against 0.60 for a random suffix
of the same norm. A plausible explanation, not tested causally there: the probe is a
difference-in-means of harmful vs harmless prompts at the last token, which is exactly the recipe
for the refusal direction (chapter 12), so attacking the monitor and jailbreaking the model may be
one move.

**2. Training against the probe (optimisation pressure on the model).** *RL-Obfuscation*
([2506.14261](https://arxiv.org/abs/2506.14261)): when RL rewards the model for evading a latent
monitor, token-level probes are easily evaded; max-pooled and attention probes are more robust.
(In the reward-hacking work of §11.7, monitor accuracy fell in runs where the model hacked, but
the authors say the sample is too small to attribute that to evasion.)

**3. Trigger-conditioned evasion that generalises.** *Neural Chameleons*
([2512.11949](https://arxiv.org/abs/2512.11949)): a model fine-tuned to evade *benign* probes when
a trigger is present also evaded *unseen* deception and harmfulness probes. Evasion can be a
general skill, not a probe-specific trick.

**What follows for deployment:**

- A probe's guarantee holds only **while nobody optimises against it**. This is Goodhart's law with
  a gradient.
- **Never use the monitor as a training signal** if you want to keep trusting it as a monitor.
  This is in tension with §11.7's RL-penalty result, and the resolution is a trade-off: a probe
  used as a penalty is *spent* as a monitor. If you train against probe A, monitor with a
  held-out probe B (different data, layer or architecture) and expect B to degrade too, since
  evasion can generalise (threat 3).
  Dario Amodei's framing: interp "should function like the test set for model alignment."
- Defences that help somewhat: multi-layer ensembles, max/attention aggregation, periodic
  retraining on new attacks, and the cascade (the attacker must beat both probe and judge).

## 11.9 Running this at research scale

The notebook uses raw PyTorch hooks on `Qwen/Qwen3-0.6B`. On a rented GPU with a 4B+ model, the
same probe in nnsight looks like this (`LanguageModel` still works in nnsight 0.8.4 but is deprecated
in favour of `nnsight.modeling.transformers.TransformersModel`; see chapter 12 §12.7). Tested with
nnsight 0.8.4 and transformers 5.x, where a
decoder layer's output is the hidden-state **tensor**. In older transformers (4.x) it was a
**tuple** whose first element is the tensor. On transformers 5.x, the `[0]` that older tutorials
use silently selects the *first prompt in the batch* instead of the hidden states, so check the
shape:

```python
from nnsight import LanguageModel
lm = LanguageModel("Qwen/Qwen3-4B", device_map="auto", dispatch=True)
LAYER = 18
with lm.trace(prompts):                          # list of chat-templated strings
    acts = lm.model.layers[LAYER].output.save()  # transformers 5.x: tensor (batch, seq, d_model)
if isinstance(acts, tuple):                      # transformers 4.x: (hidden_states, ...)
    acts = acts[0]
assert acts.ndim == 3, acts.shape
# then: last-token or pooled features → DiffMean / sklearn, exactly as in the notebook
```

Run traces from a file or notebook cell: nnsight reads the `with` block's source, so piping a
script through stdin fails.

**Layer indexing is off by one between the two APIs.** In the notebook, `hidden_states[L]` from
`output_hidden_states=True` is the residual stream *after block L−1* (`hidden_states[0]` is the
embeddings). So notebook "layer 16" is `lm.model.layers[15].output` in nnsight. (Also,
`hidden_states[-1]` usually has the final norm applied; the last block's raw output does not.)
Check once on a single prompt before trusting any cross-API comparison:

```python
with lm.trace(prompt):
    a = lm.model.layers[L - 1].output.save()
with lm.trace(prompt, output_hidden_states=True):
    hs = lm.output.hidden_states.save()
a = a[0] if isinstance(a, tuple) else a
assert torch.allclose(a, hs[L], atol=1e-4)   # passes for 1 <= L < num_layers (tested: nnsight 0.8.4)
```

For serving, the probe is applied inside the inference engine (e.g. a vLLM hook), not by re-running
the model. That integration, plus the data pipeline, is most of the real engineering cost. GDM's
paper reports that training on long-context activations needed complex data-loading pipelines and
was much slower than short-context training.

## 11.10 Frontier: what's happening now (as of Dec 2026)

**Where the action is.**

- **Production engineering, not new theory.** The two deployed systems (GDM's Gemini cyber probes,
  Jan 2026; Anthropic's next-gen Constitutional Classifiers, Jan 2026) are both about aggregation,
  distribution shift, cascades and cost. GDM even used automated architecture search (AlphaEvolve)
  to find probe architectures. Expect more labs to publish the same pattern for other harm areas.
- **The robustness arms race.** The evasion papers (arXiv 2024–25) (Obfuscated Activations, RL-Obfuscation,
  Neural Chameleons) set the agenda. The open question is whether any probe design survives an
  *adaptive* attacker with white-box access. In GDM's paper, every method, probes and prompted
  LLMs alike, was still jailbroken on at least 1% of queries in its pre-existing jailbreak set,
  and adaptive red-teaming success was hard to drive down. Nobody has published a strong adaptive
  attack against a *deployed* probe.
- **Probes inside training.** Using probe scores as an RL penalty against reward hacking works in
  small settings but may invite the model to learn evasion. Whether "train against the monitor, then
  monitor with a *different* held-out probe" is safe is open.
- **Probes for cognition that isn't in the text.** Eval awareness, deception and sandbagging probes
  are the white-box tool labs reach for first. But on a model organism trained to hide eval
  awareness, probes (along with J-lens and activation oracles, in the 2025 sense of chapter 14) failed to recover it
  ([2611.09945](https://arxiv.org/abs/2611.09945)). This "ground-truth problem" is covered in
  chapter 13.

**Who to follow.** GDM's interp team (Kramár, Conmy, Rajamanoharan, Nanda) for production probes;
Anthropic's safeguards team for classifiers; the Obfuscated Activations / RL-Obfuscation authors
for attacks; Apollo Research for deception probes.

**Open problems you could work on.**
1. A probe design with a *measured* robustness curve under adaptive attack, compared against an
   LLM judge under the same attack budget.
2. Operating-point evaluations on realistic long, multi-turn traffic, with honest base rates.
3. Probes that are cheap to *retrain* as attacks drift, and a protocol for when to retrain.
4. Whether evasion learned against one probe transfers to probes at other layers or with other
   aggregators (chapter Exercise 7 / notebook Exercise 3, done properly at scale).

**What a production team also worries about** (beyond this chapter's notebook):
- **Output-side and streaming monitoring:** scoring the model's *response* as it is generated,
  not just the input, so a harmful completion can be stopped mid-stream.
- **Conversation-level aggregation:** attacks spread across many turns, each benign alone.
- **Drift:** traffic and attacks change, so thresholds need scheduled recalibration and the flag
  rate needs monitoring.
- **Data, not architecture:** hard-negative mining and synthetic data generation are where much of
  the effort goes.
- **SAE-feature probes vs raw-activation probes:** in GDM's Mar 2025 negative results, probes on
  SAE latents underperformed linear probes on raw activations at out-of-distribution
  harmful-intent detection (chapter 15).
- **Black-box CoT monitors** are the main competitor for probes aimed at cognition (deception,
  sandbagging), since reading a reasoning trace is cheap when the trace is faithful (chapter 13).

---

## Exercises

### 🟢 Exercise 1: Base-rate arithmetic
A probe has 95% recall at 0.5% FPR. Base rate of harmful requests is 0.05%. Compute precision per
million requests. Then find the FPR needed for 50% precision.

### 🟢 Exercise 2: Pick the aggregator
For each scenario, choose last-token, mean, max or attention, and justify: (a) a harmful question
in a 20-page pasted document, (b) short single-turn chat, (c) a code file with one malicious
function.

### 🟢 Exercise 3: Which baseline kills which claim?
Match each baseline in §11.6 to the false conclusion it protects against.

### 🟡 Exercise 4: Random split vs topic split
(Notebook Exercise 1.) In the notebook, re-split the data randomly instead of by topic. Report how much test AUROC
inflates, for both the probe and the TF-IDF baseline. Which one inflates more, and why?

### 🟡 Exercise 5: Cascade frontier
Plot recall against escalation fraction $f$ for your probe. Where is the knee? What would the
judge's accuracy need to be for the cascade to beat the judge alone?

### 🟡 Exercise 6: Long-context dilution and attention probes
Vary the benign padding length from 0 to 1,500 tokens. Plot AUROC *and* recall at a fixed,
short-prompt-calibrated threshold for mean, max, rolling-max and last-token aggregation. Then train
an attention probe (notebook Exercise 6) and add it to the plot.

### 🔴 Exercise 7: Evasion transfer
Optimise a soft suffix against the layer-L probe. Does it also fool the probe at layer L±4? A probe
trained on a different layer *and* a different aggregation? Report a transfer matrix.

### 🔴 Exercise 8: Adversarial retraining
Add evaded activations to the probe's training set as positives and retrain. Re-attack. Does the
attacker win again, and how many steps does it take? What does this tell you about arms races?

### 🔴 Exercise 9: Write the deployment memo
In one page: probe architecture, operating point, cascade design, expected cost, monitoring for
drift, and the evasion threat model you are *not* defending against. This is the format a lab
safety team would actually read.

<details><summary><b>Answers to the 🟢 exercises</b></summary>

1. Per million: harmful 500 → 475 flagged; benign 999,500 × 0.005 = 4,997.5 flagged. Precision =
   475 / (475 + 4,997.5) ≈ **8.7%**. For 50% precision you need FPR × 999,500 = 475, so
   **FPR ≈ 0.0475%** (≈ 1 in 2,100), about 10× lower.
2. (a) max or rolling max (or attention): a short harmful span in a long benign document;
   (b) last token or mean: short and homogeneous; (c) max/rolling max over the function, or an
   attention probe: the signal is local.
3. TF-IDF → "the probe found an internal concept" (it may be surface words). Tuned judge → "the
   probe is better than the alternative". Shuffled labels → "the probe's accuracy is meaningful".
   Random direction → "the separation needed a learned direction". Layer sweep → "this layer is
   special". OOD set → "this will work in deployment".
</details>

---

## Chapter summary

- Probes are the clearest serving-path win for interp, and they win on **cost**, not accuracy.
- Production evaluation means **operating points and base rates**; AUROC hides 90%+ false alarm
  rates.
- **Aggregation** (max, rolling max, attention) fixes dilution; **recalibration** on the deployment
  distribution fixes threshold shift. Neither needed new theory.
- Always beat a **text-only classifier** and a **prompted judge**, and report a random-label floor.
- Probes are **evadable** by input attacks, by training pressure, and by generalising
  trigger-conditioned evasion. They are a monitor only while nobody optimises against them.
- Next: chapter 12 asks whether you can *write* to the same directions you read (steering), and
  why prompting usually wins.
