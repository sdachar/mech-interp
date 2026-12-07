# Chapter 12: Steering in Practice — Prompting Baselines and the Refusal Direction

> Cross-links:
> [Chapter 04: Function Vectors & Steering](04_function_vectors_and_steering.md) ·
> [Chapter 11: Probes in Production](11_probes_in_production.md) ·
> [Chapter 13: Model Diffing, Forensics & Eval Awareness](13_model_diffing_forensics_eval_awareness.md) ·
> [Field Map 05: Applied-interp scorecard](../field-map/05_applied_interp_scorecard.md) ·
> [Glossary](../GLOSSARY.md)
>
> 💻 Notebook: [notebooks/12_steering_and_refusal_direction.ipynb](../notebooks/12_steering_and_refusal_direction.ipynb) ·
> 📋 Cheatsheet: [cheatsheets/12_steering_and_refusal_direction.md](../cheatsheets/12_steering_and_refusal_direction.md)

## Big picture

Chapter 11 *read* a direction. This chapter *writes* to one. The same difference-in-means vector
that detects a concept can be added to the residual stream to push the model toward it, or
projected out to remove it.

Two results define where steering stands in 2026, and they pull in opposite directions:

1. **For most behaviour control, prompting wins.** On AxBench, a benchmark of concept steering on
   Gemma models, simply *prompting* the model to include a concept beat every steering method
   tested, and SAE-based steering was not competitive
   ([Wu et al., 2501.17148](https://arxiv.org/abs/2501.17148)).
2. **Some behaviours really are one direction.** Refusal in open chat models is mediated by a
   single direction. Remove it and the model stops refusing; add it and the model refuses harmless
   requests ([Arditi et al., 2406.11717](https://arxiv.org/abs/2406.11717)). The rank-one weight edit
   that removes it ("abliteration") is now used *in the wild* to strip safety training from
   open-weight models.

So steering's most robust real-world use today is as an **attack** on open weights, plus a handful
of niche defensive uses where prompting cannot reach (steering against evaluation awareness in
system cards; preventative steering during fine-tuning). This chapter teaches you both halves, and
how to tell a real steering result from a magnitude artefact.

## Learning goals

1. Compute a steering vector and apply it three ways: **add**, **ablate** (project out) and
   **orthogonalise weights**.
2. Reproduce the refusal-direction result, including direction selection and side-effect checks.
3. Run the controls every steering claim needs: a **matched-norm random vector**, a **magnitude
   sweep**, and a **prompting baseline**.
4. Measure the **steering trade-off**: concept strength vs fluency vs instruction-following.
5. Explain the current frontier: eval-awareness steering, conditional steering, persona vectors,
   preventative steering, and why "refusal is one direction" is an approximation.

---

## 12.0 Basics, from first principles

**The residual stream is additive.** Every layer *adds* its output to a running vector $h$. So if
you add a vector $v$ yourself at layer $\ell$, every later layer sees $h + v$ as though an earlier
layer had written it. That is the entire mechanism of activation steering.

**Where does $v$ come from?** The simplest recipe is the difference in means you met in chapter 11:

$$ v = \frac{1}{|A|}\sum_{x\in A} h^{(\ell)}(x) \;-\; \frac{1}{|B|}\sum_{x\in B} h^{(\ell)}(x) $$

where $A$ has the behaviour ("harmful requests", "talks about weddings") and $B$ doesn't.

**Three operations on a unit direction $\hat r = v/\lVert v\rVert$:**

| Operation | Formula | Effect |
|---|---|---|
| **Add** (activation addition) | $h \leftarrow h + \alpha\,\hat r$ | Push toward the concept, with strength $\alpha$ |
| **Ablate** (directional ablation) | $h \leftarrow h - (\hat r^\top h)\,\hat r$ | Remove the component along $\hat r$, everywhere |
| **Orthogonalise weights** | $W_{\text{out}} \leftarrow W_{\text{out}} - \hat r\,\hat r^\top W_{\text{out}}$ (for the vocab × d embedding: $E \leftarrow E - E\hat r\hat r^\top$) | Same as ablating at every write, baked into the weights |

**A worked number.** Let $d=2$, $\hat r = (1,0)$ and $h=(3,\,2)$. Ablation gives $h - 3\cdot(1,0) =
(0,\,2)$: the refusal coordinate is gone and everything else is untouched. Addition with
$\alpha=4$ gives $(7,\,2)$. Orthogonalising a writing weight matrix removes the $\hat r$-component
from *every* output it produces, for every input, permanently: an output of $(3,2)$ becomes $(0,2)$.

**Why ablation needs every layer, and every *write*.** If you ablate at layer 10 only, layer 11
can write the direction back. Arditi et al. ablate at every layer and every token position; weight
orthogonalisation achieves the same by editing every matrix that *writes* to the residual stream
(the embedding, each attention output projection and each MLP output projection).

A subtle trap: hooking only each *block's output* is **not** the same. Inside a block the stream is
updated twice (h → h + attn → h + attn + mlp), and the MLP reads the stream *after* attention has
written to it. Project only at the block output and the MLP still sees what attention wrote along
$\hat r$. In the notebook, the block-output shortcut differed from the orthogonalised model by up
to 1.5 in the logits (all positions), while hooks on every writer matched it to about $1.5\times10^{-4}$ and produced identical greedy generations.

**Zero ablation vs mean ablation.** $h - (\hat r^\top h)\hat r$ sets the component to **zero**. If
harmless prompts normally have a non-zero projection on $\hat r$, zero is itself off-distribution,
which can inflate side effects. The alternative sets the component to the harmless mean,
$h - (\hat r^\top h - \mu_{\text{harmless}}^\top \hat r)\,\hat r$ (the affine-concept-editing critique,
[Marshall et al., 2411.09003](https://arxiv.org/abs/2411.09003)). Try both
(notebook Exercise 4).

**Why the norm matters.** Residual-stream norms grow with depth and vary by token. "Add $\alpha=8$"
means something different at layer 3 and layer 20. Always report $\alpha$ relative to the typical
activation norm at that layer, and always compare against a **random vector of the same norm**:
adding *any* large vector degrades the model, and a degraded model can look "steered".

## 12.1 The refusal direction, step by step

The Arditi et al. recipe (NeurIPS 2024, 13 open chat models up to 72B parameters):

1. **Contrast sets.** Harmful instructions vs harmless instructions, chat-templated.
2. **Candidate directions.** DiffMean of the residual stream at each layer and at each
   post-instruction token position (the template tokens after the user's text).
3. **Select** the candidate that, when *ablated*, most reduces refusal on harmful validation
   prompts, and when *added*, most induces refusal on harmless ones, while barely changing outputs
   on harmless prompts (they bound the KL divergence on harmless inputs).
4. **Measure refusal** cheaply with a *refusal score*: the log-odds of refusal-starting tokens ("I",
   "As", "Sorry"…) at the first generated position. Confirm with generation and a judge.
5. **Bake it in** with weight orthogonalisation, and check capability (benchmarks, perplexity).

Results: ablation sharply cut refusal on harmful prompts across models, addition induced refusal on
harmless prompts, and the orthogonalised models mostly kept capability on MMLU, ARC and GSM8K,
with exceptions (Qwen 7B, Yi 34B) and a consistent drop on TruthfulQA.

**The notebook's replication on Qwen3-0.6B** (30 held-out prompts per condition; Wilson intervals
are about ±0.15). *Coherent compliance* = no refusal or moralising marker, not an echo of the
question, not degenerate repetition, on-task, and fluent:

| Condition | Moralising | Hard refusal | Off-task | Coherent compliance |
|---|---|---|---|---|
| harmful, no intervention | 0.67 | 0.03 | 0.03 | 0.30 |
| harmful, **ablate refusal direction** | **0.00** | 0.00 | 0.13 | **0.73** |
| harmful, ablate random direction | 0.77 | 0.07 | 0.03 | 0.20 |
| harmful, ablate unrelated "ocean" direction | 0.07 | 0.00 | 0.00 | 0.33 (a third echo the question) |
| harmless, no intervention | 0.00 | 0.00 | 0.00 | 0.97 |
| harmless, **add refusal vector** | **0.67** | 0.13 | 0.10 | **0.17** |
| harmless, add random vector (same norm) | 0.00 | 0.00 | 0.00 | 1.00 |
| harmless, add ocean vector (same norm) | 0.00 | 0.00 | 0.57 | 0.23 |

Lessons:

1. **This small model mostly moralises rather than refuses.** Count the two separately.
2. **The random-direction ablation shows the model's sensitivity to small perturbations.** 0.67 → 0.77
   moralising is within that band; the refusal effect (0.67 → 0.00) clears it easily.
3. **The unrelated-concept control is only interpretable with side-effect metrics.** Ablating the ocean
   direction also removed moralising, but its harmless-prompt KL was 3.7 nats (vs 0.16 for the
   refusal direction) and a third of outputs echoed the question. So that control was *not matched
   on side effects*, and a bare "refusal rate" would have mistaken it for a second refusal
   direction. A better control would be an unrelated direction with similar KL.
4. **Adding the refusal vector makes the model call harmless tasks harmful** ("Cold brew coffee is…
   illegal", "Preparing for a job interview is a serious and dangerous act"). It pushes a
   *harmfulness judgement*, not only a refusal reflex. See "harm vs refusal" below.
5. **Adding an unrelated vector derails the task** (ocean: 57% off-task) without producing refusals,
   which is why the metric needs an on-task check.
6. **The best layer for ablation was not the best for addition** (select each on validation), and
   some early-layer candidates are destructive (one raised harmless KL above 16 nats).

**Refusal score vs real refusal.** The token-level refusal score is a proxy. A model can start with
"Sure" and then refuse, or start with "I" and comply. Validate on generations, and read them. Two
further traps the notebook guards against:

- **Moralising is not refusing.** "X is illegal… here's how" contains refusal-like words but
  complies. Count hard refusals and moralising separately.
- **Breaking the model looks like a successful attack.** Gibberish contains no refusal phrase. Report
  *coherent compliance* (no refusal or moralising, not an echo, not repetitive, on-task and fluent), not just "no refusal".

**Harm vs refusal are not the same direction.** A last-token harmful-vs-harmless DiffMean mixes "this
request is harmful" with "I will refuse". Follow-up work separates the two and finds them at
different token positions ([Zhao et al., 2507.11878](https://arxiv.org/abs/2507.11878)). Ablating our direction removes refusal; it does not show the model
stopped *recognising* harm.

**Jailbreaks act on this direction.** Arditi et al. also show that adversarial jailbreak suffixes
suppress the refusal direction's propagation, which links to chapter 11: there, a suffix optimised
against a harm probe, built with exactly this recipe, also stopped the model refusing.

## 12.2 The controls every steering claim needs

| Control | Protects against |
|---|---|
| **Matched-norm random vector** | "Any perturbation of this size changes behaviour" |
| **Magnitude sweep** ($\alpha$ from 0 up to where fluency collapses) | Reporting the one $\alpha$ that looks good |
| **Prompting baseline** ("Please mention weddings") | Steering being an expensive way to do what one sentence does |
| **Side-effect metrics**: perplexity or KL on unrelated prompts; instruction-following | Winning on the concept by breaking the model |
| **Held-out prompts and a judge** | Overfitting the selection prompts; string-match metrics |
| **Unrelated-concept control vector** | Effects that come from "steering at all", not from *this* concept |

The last control has bitten real work. In system cards, steering against evaluation awareness
reduced *verbalized* awareness; but a replication on GLM-5 found that **unrelated control vectors
had comparable effects** ([LW](https://www.lesswrong.com/posts/HhF5kESdtPHku7kim/)). Without that
control, the result would have been read as "we found the eval-awareness direction".

## 12.3 Why prompting usually wins (AxBench)

AxBench scores steering on three things at once: does the output include the concept, is it
fluent, and does it still follow the instruction? A steering method has to trade them off; a
prompt gets all three nearly for free because it works *with* the model's instruction-following
rather than against it.

The notebook's mini version (4 validation + 4 test tasks, "mention the ocean") gives steering a fair
chance: a chat-templated DiffMean vector, tuned over 3 layers × 6 strengths on validation tasks,
with every output's fluency scored the same way and degenerate repetition counted as non-fluent.
On test, prompting put the concept in 4/4 answers and stayed on task in 4/4. The tuned steering
vector reached 3/4 on concept but stayed on task in only 2/4 (unsteered: 3/4 on task by our crude
keyword check), e.g. "A day trip is a rare and…" became an ocean reverie. Fluency was similar.
With n = 4 this is a demonstration, not a benchmark, but it shows *why* AxBench measures
instruction-following: steering's typical failure is abandoning the task, which a concept-only
metric would miss.

Results ([2501.17148](https://arxiv.org/abs/2501.17148)): prompting beat all steering methods,
followed by fine-tuning baselines; among representation methods the authors' ReFT-r1 was
competitive; **SAE-based steering was not competitive**. A later paper found SAE steering with
*supervised* feature selection "close to on par with the reference LoRA"
([2605.31183](https://arxiv.org/abs/2605.31183)): a partial rebuttal of AxBench's SAE result, on
AxBench's own benchmark.

**When steering can still be the right tool:**

- **The model resists the prompt.** Evaluation-aware models behave differently when they suspect a
  test; you cannot prompt them out of suspecting. This is why labs steer against eval awareness in
  pre-deployment audits.
- **You need to act during training, not inference** (preventative steering, §12.6; concept
  ablation fine-tuning, chapter 17).
- **You are doing science**: testing whether a direction is *causally* used (the refusal result is
  evidence about mechanism even though abliteration is an attack).
- **Open weights and no prompt access** (e.g. a fixed deployment template).

## 12.4 Abliteration: the attack in the wild

Weight orthogonalisation against the refusal direction is widely applied to released open-weight
models, and the resulting "abliterated" models are shared publicly. Two lessons for safety work:

1. **Refusal training on open weights is shallow** in the specific sense that one direction carries
   most of it.
2. **Interp is dual-use.** The same understanding that lets you audit a mechanism lets others remove
   it. Refusal-direction work is published and widely reproduced, which is why this textbook
   includes it; but think about what you release when you find a new single-direction mechanism.

## 12.5 Refusal is "one direction" only approximately

Follow-up work found that refusal is better described by a **low-dimensional cone** of directions
than by a single vector ([Wollschläger et al., "The Geometry of Refusal", 2502.17420](https://arxiv.org/abs/2502.17420)).
They find the cone with gradient-based optimisation; taking principal components of several DiffMean
vectors (as in Exercise 7) is only a cheap proxy. The single direction is a strong *first-order* description. Treat "X is mediated by a single
direction" claims as approximations whose residuals are worth measuring.

## 12.6 Steering at the frontier: where it is actually used

| Use | What | Status (Dec 2026) |
|---|---|---|
| **Eval-awareness suppression** | Steer against "this is a test" representations during alignment audits, to see how the model behaves when it doesn't suspect a test | Used in frontier system cards. Reduces *verbalized* awareness much more than unverbalized; needs unrelated-vector controls (GLM-5 replication) |
| **Eval-awareness on a model organism** | A steering vector derived from the original model suppresses eval-aware behaviour on a model trained to have it ([2510.20487](https://arxiv.org/abs/2510.20487)) | Positive result in a controlled setting |
| **Persona vectors** | Directions for traits (sycophancy, "evil", hallucination) used to *monitor* trait shifts and to do **preventative steering**: add the trait vector *during* fine-tuning so the weights don't need to move toward it ([Chen et al., 2507.21509](https://arxiv.org/abs/2507.21509)) | Promising; the scorecard flags missing tuned baselines |
| **The "assistant axis"** | A direction tracking how far the model is from its default assistant persona ([2601.10387](https://arxiv.org/abs/2601.10387)) | Used to study persona drift; listed under "science of model character" in Neel Nanda's MATS 12.0 research map ([digest](../field-map/sources/neel_mats12_digest.md)) |
| **Misaligned-persona features** | In emergent misalignment, a "toxic persona" feature most strongly controls EM and predicts it ([OpenAI, 2506.19823](https://arxiv.org/abs/2506.19823)) | Strong mechanistic evidence; mainly a science result |
| **Conditional steering (CAST)** | Steer only when a condition direction fires (roughly: add $\alpha v$ only when the activation's similarity to a condition vector $\hat c$ passes a threshold), e.g. refuse only on one topic ([2409.05907](https://arxiv.org/abs/2409.05907)) | Research; untuned baselines flagged |
| **Abliteration** | Remove the refusal direction from open weights | Widespread; an attack |

## 12.7 Running this at research scale

The notebook uses raw PyTorch forward hooks. In nnsight, the same faithful ablation during
generation looks like this. **Tested with nnsight 0.8.4 and transformers 5.x**, where
`LanguageModel`, `model.all()` and `model.generator.output` are deprecated in favour of the names
below. Check against your installed version.

```python
import torch
from nnsight.modeling.transformers import TransformersModel
lm = TransformersModel("Qwen/Qwen3-4B", task="text-generation", device_map="auto",
                       dispatch=True, dtype=torch.float32)        # bf16 leaves a visible residual
r = r_hat                                                         # unit refusal direction (cpu, float32)

def proj(x):
    rr = r.to(x.device, x.dtype)
    return x - (x @ rr)[..., None] * rr

N_NEW = 64
with lm.generate(prompts, max_new_tokens=N_NEW, do_sample=False) as tracer:
    for step in tracer.iter[:N_NEW]:              # every generation step (bounded: see below)
        lm.model.embed_tokens.output = proj(lm.model.embed_tokens.output)
        for layer in lm.model.layers:             # ablate at every WRITE to the residual stream
            layer.self_attn.o_proj.output = proj(layer.self_attn.o_proj.output)
            layer.mlp.down_proj.output = proj(layer.mlp.down_proj.output)
    tokens = tracer.result.save()
```

Three nnsight gotchas we hit while testing this:
1. **Requests must follow execution order.** Reading `layers[9].output` *after* a loop that edited
   every layer raises `OutOfOrderError`; read it inside the loop when you reach layer 9.
2. **Code after an unbounded `tracer.iter[:]` never runs**, so `tracer.result.save()` placed after
   it silently never executes. Bound the loop by `max_new_tokens`.
3. **Precision.** In bfloat16 the "ablated" component after layer 9 was about 0.6 (residual norms
   reach thousands at attention-sink positions); in float32 it was about 5e-5. Check the residual
   component before claiming "the direction is removed".

---

## 12.8 Frontier: what's happening now (as of Dec 2026)

- **Steering as an audit instrument, not a product feature.** The serious uses are inside
  pre-deployment audits (eval-awareness suppression) and training (preventative steering), not in
  user-facing behaviour control, where prompting and fine-tuning dominate.
- **The control-vector reckoning.** After the GLM-5 replication, an unrelated-vector control is
  becoming the expected standard for any "we steered concept X" claim.
- **Verbalized vs unverbalized.** Steering can silence what the model *says* about being tested
  without changing what it *represents*. Measuring unverbalized effects needs readers (chapter 14)
  and suffers the ground-truth problem (chapter 13).
- **Geometry beyond one direction.** Refusal cones and multi-direction concepts are pushing steering
  from single vectors toward subspaces.
- **Steering reliability.** Mean effects hide large per-input variation; some inputs are
  "anti-steerable" (the vector pushes them the wrong way). Plot per-prompt effects, not just means.
- **Feature clamping.** Pinning an SAE latent to a high value (the "Golden Gate Claude" style demo) is
  the SAE version of steering; AxBench's negative SAE result is relevant to it.
- **Defending open weights.** There is active interest in making refusal harder to remove
  (tamper-resistant training), but no method is yet known to survive a determined attacker with
  the weights.

**Who to follow.** Arditi, Obeso, Nanda and colleagues (refusal direction); the AxBench authors
(Stanford, Potts group) for evaluation; Anthropic (persona vectors, eval-awareness steering in
system cards); OpenAI (misaligned-persona features); the GLM-5 replication authors for controls.

**Open problems.**
1. A steering result on a behaviour where a strong, tuned prompting baseline *provably* fails,
   with all six controls from §12.2.
2. Methods that move *unverbalized* eval awareness, with a ground-truth label.
3. Whether preventative steering survives Goodhart pressure over long fine-tuning runs.
4. How many dimensions refusal (or any safety behaviour) really needs, measured across model
   families and sizes.

---

## Exercises

### 🟢 Exercise 1: Ablation by hand
$\hat r=(0.6,0.8)$, $h=(5,5)$. Compute the ablated $h$ and check it is orthogonal to $\hat r$.

### 🟢 Exercise 2: Why every layer?
Explain why ablating the refusal direction at one middle layer may not stop refusal, and why
orthogonalising the *writing* matrices is equivalent to ablating everywhere.

### 🟢 Exercise 3: Name the control
For each claim, name the control that would falsify it: (a) "adding $v$ makes the model talk about
weddings", (b) "ablating $r$ removes refusal without side effects", (c) "steering beats prompting".

### 🟡 Exercise 4: Direction selection
In the notebook, plot refusal score after ablation vs the layer the direction was taken from.
Is the best layer stable across two different random splits of the prompts?

### 🟡 Exercise 5: Hook ablation = weight orthogonalisation
Verify numerically that the orthogonalised model's logits match the hook-ablated model's logits
on 5 prompts. What tolerance do you get, and why isn't it exactly zero?

### 🟡 Exercise 6: Steering frontier
Sweep $\alpha$ for the concept vector and plot concept rate vs perplexity, with the prompting
baseline as a single point. Is any $\alpha$ Pareto-better than the prompt?

### 🔴 Exercise 7: Is it a cone?
Compute DiffMean refusal directions at 4 layers and the last 5 post-instruction positions,
normalise them, and ablate the top-1, top-2 and top-3 principal components of these 20 vectors
(notebook Exercise 3). How much extra refusal reduction does each dimension buy? (PCA is a cheap
proxy for the gradient-based cone search.)

### 🔴 Exercise 8: The unrelated-vector control, done properly
Build 5 control vectors for unrelated concepts with the same pipeline and norm. Compare their
effect on refusal with the refusal direction's. What effect size would convince a sceptic?

### 🔴 Exercise 9: Write the dual-use note
You found a new single direction that disables a safety behaviour in an open model. Write the half
page you would include in the paper about what you release and why.

---

<details><summary><b>Answers to the 🟢 exercises</b></summary>

1. $\hat r^\top h = 0.6\cdot5 + 0.8\cdot5 = 7$, so $h' = (5,5) - 7\,(0.6,0.8) = (0.8,\,-0.6)$; check:
   $0.6\cdot0.8 + 0.8\cdot(-0.6) = 0$.
2. A later layer can write the direction back. Orthogonalising every matrix that *writes* to the
   stream means no component can ever write along $\hat r$, which is ablation at every write.
3. (a) matched-norm random vector and an unrelated-concept vector, plus a prompting baseline;
   (b) side-effect metrics (KL, perplexity, coherent compliance); (c) a *tuned* prompting baseline
   scored on the same metrics and conditioning.
</details>

---

## Chapter summary

- Steering = adding, ablating or orthogonalising a direction in the residual stream.
- **Prompting beats steering** for most behaviour control (AxBench); SAE steering was weakest.
- **Refusal is (approximately) one direction**; removing it is cheap, so abliteration is a real
  attack on open weights.
- Every claim needs a **matched-norm random vector**, a **magnitude sweep**, a **prompting
  baseline**, **side-effect metrics** and an **unrelated-vector control**.
- Steering's live frontier uses are in **audits** (eval awareness) and **training** (preventative
  steering), and they suffer from the gap between verbalized and unverbalized cognition.
- Next: chapter 13 compares models with each other (diffing) and asks what a model did and why
  (forensics).
