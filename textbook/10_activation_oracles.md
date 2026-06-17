# Chapter 10: Activation Oracles

> Cross-links:
> [Chapter 07: Circuits & IOI](07_circuits_and_ioi.md) ·
> [Chapter 08: Attribution & SAE Circuits](08_attribution_and_sae_circuits.md) ·
> [Chapter 09c: OthelloGPT](09c_othello_gpt.md) ·
> [Chapter 03: Linear Probes & Probing](03_linear_probes_and_probing.md) ·
> [Chapter 02: Intro to Mech Interp & TransformerLens](02_intro_to_mech_interp_and_transformerlens.md) ·
> [Glossary](../GLOSSARY.md)

This chapter is about a family of tools that feel a little bit magical the first time you see them.
We take an internal activation from the middle of a model,
and we ask:

> What can this activation already tell us about what the model will do later?

That is the activation-oracle mindset.
We temporarily pretend we have privileged access to the model's inner state,
and then use that privilege to forecast behavior.

## Big picture

The activation-oracle idea comes in several flavors:

- **Logit lens**: decode an intermediate residual state using the final unembedding.
- **Tuned lens**: learn a better affine readout for each layer.
- **Future lens**: ask what later state or later behavior an early activation predicts.

These tools are not full explanations by themselves.
But they are extremely useful diagnostics.
They tell us when information becomes available,
which layers seem to have already "made up their mind,"
and where to focus more expensive causal tools.

A compact intuition is:

```text
Internal activation  --->  decoder or lens  --->  forecast of future behavior
```

---

## 10.1 What is an Activation Oracle?

### The core idea

An **activation oracle** is any method that uses internal activations to predict model behavior or future internal state.
We call it an oracle because it has privileged access.
A normal external observer only sees inputs and outputs.
The oracle gets to peek inside the computation.

### Why this matters

If a mid-layer activation already contains strong evidence for the final answer,
then that tells us something important about where the model's computation is happening.
It suggests some later layers may be polishing,
routing,
or calibrating rather than discovering the answer from scratch.

### A simple example

Suppose a model will eventually predict the next token `Paris`.
If a layer-6 residual stream already strongly decodes to `Paris`,
then layer 6 already contains much of the relevant information.
Later layers may refine the probability,
but the semantic commitment has partly formed.

### Why this is useful for interpretability

Activation oracles help answer questions like:

- When does the model commit to an answer?
- Which layers contain linearly decodable information?
- Which layers are most worth probing or patching?
- How does information accumulate over depth?

These are not the same as full circuit explanations.
But they are often the fastest way to orient yourself.

### Oracles versus causes

This distinction is crucial.
An activation oracle may predict behavior without telling you **why** the model behaves that way.
Just because information is present does not mean it is being used causally.
That should sound familiar from our chapter on probes.

So activation oracles are best treated as:

- diagnostic windows,
- search tools,
- hypothesis generators,
- calibration devices for later interventions.

### Mini recap

- Activation oracles use internal states to forecast later behavior.
- They reveal information availability over depth.
- They are powerful diagnostics,
  not complete causal explanations.

---

## 10.2 The Logit Lens

### The basic concept

The **logit lens** takes an intermediate residual stream activation and applies the model's final unembedding matrix to it.
That turns the hidden state into a distribution over tokens,
as if the model were forced to predict the next token from that intermediate layer alone.

### Why the name "lens"?

Because it feels like looking through a transparent layer of the network and asking:

> If I decode the model's current thoughts right now,
> what tokens does it already seem to favor?

It is a lens into the evolving representation.

### The basic equation

If $r^{(\ell)}$ is the residual stream at layer $\ell$,
and $W_U$ is the unembedding matrix,
then the logit-lens logits are:

$$
z^{(\ell)} = r^{(\ell)} W_U
$$

After softmax,
this becomes a pseudo-distribution over the vocabulary.

### Why this is only approximate

The model was not trained to have every intermediate residual state live in the exact same space as the final pre-unembedding state.
Later layers and layer normalization can change the geometry.
So the raw logit lens is informative,
but not perfectly calibrated.

### Intuition before criticism

Even though the approximation is rough,
it often works surprisingly well.
Why?
Because the residual stream is a shared workspace.
A lot of semantically relevant information is already represented in approximately unembedding-compatible directions.

### Tiny numeric intuition

Imagine a residual stream state $r$ in a tiny three-token vocabulary with unembedding matrix $W_U$.
If:

$$
r W_U = [2.1, 0.3, -1.7]
$$

then the logit lens says the layer currently leans strongly toward token 1.
Even if later layers refine the answer,
we already know what direction the state is pointing.

### What logit-lens visualizations look like

A common visualization is a heatmap with:

- rows = layers,
- columns = token positions,
- values = top decoded token or decoded probability.

This can show the answer emerging layer by layer.

### Mermaid intuition diagram

```mermaid
flowchart LR
    A[Residual stream at layer l] --> B[Apply unembedding matrix W_U]
    B --> C[Intermediate logits]
    C --> D[Top tokens or probabilities]
```

### TransformerLens usage

In practice,
a library like TransformerLens makes logit-lens analysis convenient.
You cache activations,
select a residual stream hook,
and decode it through the unembedding.
The implementation details vary,
but the conceptual step is always the same.

### What logit lens is especially good at

It is good for:

- spotting when a likely answer first appears,
- identifying layers that are already semantically informative,
- diagnosing confusion between candidate tokens,
- comparing easy and hard prompts.

### Worked conceptual example

Suppose a model is completing:

> "The capital of France is"

A logit-lens table might show:

| Layer | Top token |
|---|---|
| 1 | London |
| 3 | Paris |
| 6 | Paris |
| 9 | Paris |

This would suggest the correct answer becomes clearly linearly available by layer 3,
then remains stable while later layers sharpen or calibrate it.

### Limitations

The raw logit lens can be misleading because:

- intermediate states are not perfectly aligned with the final readout space,
- LayerNorm can alter effective geometry,
- some information may exist in a form not yet directly decodable by $W_U$.

These limitations motivate the tuned lens.

### Mini recap

- The logit lens decodes intermediate residual states with the final unembedding.
- It gives a fast picture of what the model already seems to "think."
- It is insightful but imperfectly calibrated.

---

## 10.3 Tuned Lens

### Motivation

The logit lens assumes every layer already lives in the final readout space.
That is a useful simplification.
It is not always true.

The **tuned lens** improves on this by learning a separate affine transformation for each layer before applying the unembedding.

### The idea in one sentence

Instead of using:

$$
z^{(\ell)} = r^{(\ell)} W_U
$$

we learn a layer-specific map:

$$
z^{(\ell)} = (A_{\ell} r^{(\ell)} + b_{\ell}) W_U
$$

where $A_{\ell}$ and $b_{\ell}$ are trained to make the decoded distribution match the model's later or final prediction better.

### Why this helps

Different layers may represent similar information in slightly different coordinate systems.
A tuned lens learns how to rotate,
shift,
or rescale those coordinates into a space where decoding is more faithful.

### Training objective

A standard objective is to minimize KL divergence between:

- the lens-decoded distribution at layer $\ell$,
- the model's final output distribution.

So the tuned lens explicitly learns to predict the model's eventual answer from earlier layers.

### Intuition in plain language

The tuned lens says:

> Early layers may already know useful things,
> but they may express them in a dialect different from the final layer.
> Let's learn a translator for each layer.

That is a very helpful mental model.

### Comparison with logit lens

| Method | Decoder | Strength | Weakness |
|---|---|---|---|
| Logit lens | final unembedding only | simple and cheap | miscalibrated at early layers |
| Tuned lens | learned affine map per layer | better calibration | needs training data and extra parameters |

### Worked conceptual example

Suppose the raw logit lens at layer 4 decodes:

- Paris: 0.35
- London: 0.33
- Rome: 0.12

But the tuned lens decodes:

- Paris: 0.64
- London: 0.15
- Rome: 0.05

That suggests layer 4 already contains clearer Paris information than the raw logit lens made visible.
The tuned lens simply needed to translate it properly.

### Why this matters mechanistically

A tuned lens helps distinguish two possibilities:

1. the information really is absent,
2. the information is present but not aligned with the final readout basis.

That distinction can be very important when reasoning about where a task is "solved."

### Mini recap

- The tuned lens learns a per-layer translator into the final readout space.
- It often gives a more faithful picture of intermediate beliefs than the raw logit lens.
- It is especially helpful when early-layer representations are misaligned with the final basis.

---

## 10.4 Future Lens

### The broader idea

A **future lens** generalizes the oracle mindset beyond next-token decoding.
Instead of asking only:

> What token will this layer eventually predict?

we ask:

> What future state or future behavior is already encoded in this earlier activation?

### Examples of future-lens questions

- Can an early layer predict the final residual stream?
- Can an early layer predict which attention head will fire strongly later?
- Can an early activation forecast whether the model will answer correctly?
- Can an early activation forecast which branch of a reasoning trajectory the model will take?

These questions are broader than the classic logit lens,
but they follow the same intuition.

### Why this is useful

Sometimes the most interesting thing is not the final token itself.
Maybe you care about:

- whether a model is about to hallucinate,
- whether a safety-relevant feature will activate later,
- whether a particular circuit branch will dominate.

A future lens can turn early activations into forecasts of those later events.

### A simple formal picture

Let $h_t^{(\ell)}$ be an early hidden state.
A future-lens model might learn to predict:

- a later hidden state $h_t^{(L)}$,
- a later feature activation $f_t^{(L)}$,
- or an output variable $y$.

The point is not the specific target.
The point is that the oracle uses earlier states to predict future computation.

### Limitations

Future lenses can become vague if the target is too broad or the learned predictor is too powerful.
If the lens itself is a large model,
it may obscure rather than reveal.
So it is usually best to keep the oracle simple enough that the output remains interpretable.

### Mini recap

- Future lenses extend the oracle idea beyond token decoding.
- They can forecast later states,
  later features,
  or future behavior.
- Their usefulness depends on keeping the prediction target meaningful and the predictor simple enough to interpret.

---

## 10.5 What Activation Oracles Teach Us

### Information content across layers

The most obvious lesson is about **when information appears**.
Some tasks are largely solved early.
Others only become explicit late.
Activation oracles give a first-pass answer to that timing question.

### When does the model commit?

For some prompts,
you can see a candidate answer appear in the logit lens very early and stay stable.
For other prompts,
the top decoded token may change several times across depth.
That tells us something about uncertainty,
competition,
and revision.

### Layer-by-layer buildup

Activation oracles are especially good at revealing staged computation.
For example:

- early layers may identify entities,
- middle layers may resolve relations,
- late layers may sharpen the final answer.

This kind of staged buildup often shows up clearly in layer-wise decodings.

### Early versus late layers

Early layers often contain:

- local lexical information,
- rough semantic guesses,
- surface cues.

Late layers often contain:

- cleaner task-specific disambiguation,
- more calibrated answer preferences,
- stronger alignment with final output space.

These are broad patterns,
not laws.
But activation oracles make them visible empirically.

### Why this helps experimental design

If a logit lens or tuned lens shows that the relevant answer only becomes clear after layer 18,
then there is little reason to start path patching at layer 2.
The lens narrows the search.
That can save a lot of time.

### What oracles cannot teach us alone

An activation oracle can tell you that information is present.
It cannot by itself tell you which component created that information,
or whether a later decoded signal is causally necessary for the final output.
That is where patching,
DLA,
and ablation come back in.

### Mini recap

- Activation oracles show when information becomes available.
- They reveal staged computation and shifting commitments.
- They are most useful when paired with stronger causal tools.

---

## 10.6 Applications to Circuit Discovery

### Narrowing the patching search

Suppose you want to analyze a behavior with expensive patching.
A good workflow is:

1. run a logit lens or tuned lens first,
2. find the layer range where the answer becomes explicit,
3. focus patching and attribution there,
4. trace the upstream contributors into that region.

This is an extremely practical use of activation oracles.

### Identifying where a task is solved

If a tuned lens shows that the correct answer becomes highly decodable by layer 10,
then later layers may be doing mostly calibration,
formatting,
or mild refinement.
That helps structure the whole investigation.

### Combining with DLA

Late layers that decode strongly to the final answer may also contain heads with strong direct logit attribution.
That is a clue that those heads are direct writers rather than only support components.

### Combining with activation patching

A nice pattern is:

- lens says where the answer becomes visible,
- patching says which activations there matter causally,
- path patching says where those activations got their information,
- DLA says which pieces write directly to the logits.

These tools are complementary rather than redundant.

### Example workflow on IOI

For an IOI-style task,
you might:

1. run a tuned lens over layers,
2. notice that the IO preference becomes strong around layers 8-10,
3. run activation patching over those layers,
4. identify name-mover heads,
5. then use path patching to trace upstream support heads.

That is a much more efficient search than patching everything equally from the start.

### Efficiency lesson

Activation oracles are often cheap enough to use as the first diagnostic on a new task.
They help you spend your causal-analysis budget wisely.
That is their biggest practical advantage.

### Mini recap

- Use lenses to narrow the search space before expensive interventions.
- Use them to estimate where a task is solved.
- Combine them with DLA,
  patching,
  and ablation for a fuller story.

---

## Exercises

### 🟢 Exercise 1: Logit-lens intuition

What does it mean if the logit lens at layer 5 already strongly favors the correct next token?

<details><summary>Solution</summary>

It means that the layer-5 residual state already points fairly strongly toward the correct token under the final unembedding.
That suggests a lot of the relevant information is already present by layer 5,
though later layers may still refine or calibrate the prediction.

</details>

### 🟢 Exercise 2: Why is the raw logit lens imperfect?

Give one reason why applying the final unembedding to an intermediate residual state may be miscalibrated.

<details><summary>Solution</summary>

Intermediate residual states may not live in the same coordinate system as the final pre-unembedding state.
Later layers and layer normalization can change the geometry,
so the raw final unembedding may decode early layers imperfectly.

</details>

### 🟢 Exercise 3: Tuned lens motivation

Why might a tuned lens outperform a raw logit lens on earlier layers?

<details><summary>Solution</summary>

Because the tuned lens learns a layer-specific affine transformation that maps each layer's representation into a better-aligned readout space.
That lets it decode information that is present but not yet expressed in the exact final-layer basis.

</details>

### 🟢 Exercise 4: Oracle versus cause

Why is an activation oracle not automatically a causal explanation?

<details><summary>Solution</summary>

Because the oracle only shows that some information is decodable from the activation.
It does not prove that the model causally depends on that information or that the decoded feature was produced by the hypothesized mechanism.
Causal tools like patching and ablation are still needed.

</details>

### 🟡 Exercise 5: Build a logit-lens plot

Run a logit-lens analysis on a simple prompt and record the top decoded token at each layer.
How stable is the answer across layers?

<details><summary>Solution</summary>

A good analysis reports when the correct token first appears and whether it stays dominant or gets revised later.
Stable early decoding suggests early commitment.
Late changes suggest ongoing competition or refinement.

</details>

### 🟡 Exercise 6: Compare logit lens and tuned lens

Choose one prompt and compare the decoded distributions from:

- the raw logit lens,
- a tuned lens.

Which layers benefit most from tuning?

<details><summary>Solution</summary>

Early and middle layers often benefit most because their representations may still be misaligned with the final readout basis.
If the tuned lens sharpens the correct token there,
that suggests the information was present but hidden from the raw lens by geometry.

</details>

### 🟡 Exercise 7: Lens-guided patching plan

Suppose a tuned lens shows the answer becomes explicit only after layer 9.
How would that affect your patching plan?

<details><summary>Solution</summary>

It would suggest focusing exact patching and attribution on layers near and before layer 9,
rather than sweeping the entire network uniformly.
The lens narrows the search to where the decisive information likely appears.

</details>

### 🟡 Exercise 8: Future-lens target design

Give one interesting future-lens target other than the final next token.
Why would it be useful?

<details><summary>Solution</summary>

One good target is whether a safety-relevant feature will activate later,
such as a refusal feature or a tool-use decision.
That would let us ask whether early activations already contain evidence that the model is heading toward a particular behavioral branch.

</details>

### 🔴 Exercise 9: Layer-commitment study

Design an experiment to measure "when the model commits" on a family of prompts.
How would you use a lens to operationalize commitment?

<details><summary>Solution</summary>

One approach is to define commitment as the earliest layer at which the correct token becomes the top decoded token and remains stable for the rest of the forward pass.
You could compare this layer across prompt families to study which tasks are solved earlier or later.

</details>

### 🔴 Exercise 10: Lens-plus-circuit workflow

Pick a task such as IOI,
entity tracking,
or Othello board prediction.
Describe a full workflow that uses:

1. a lens,
2. attribution or patching,
3. ablation,
4. a final circuit hypothesis.

<details><summary>Solution</summary>

A strong answer uses the lens to identify where the relevant signal becomes explicit,
then runs attribution or patching in that region,
then uses ablation to test necessity,
and finally proposes a circuit connecting the upstream sources to the late direct writers.
The point is to combine the lens's speed with the rigor of causal validation.

</details>

### 🔴 Exercise 11: Trust calibration

Write a short reflection on when you would trust a tuned-lens result more than a raw logit-lens result,
and when you would still want exact patching before drawing conclusions.

<details><summary>Solution</summary>

A tuned lens is especially helpful when early-layer geometry is misaligned with the final readout basis,
so a raw lens may understate what is really present.
However,
I would still want exact patching before making strong claims about causal importance,
because even a beautifully calibrated lens remains a decoding tool rather than an intervention.

</details>

---

## Chapter wrap-up

Activation oracles are not complete explanations.
They are fast,
revealing,
and strategically useful windows into a model's evolving computation.

The logit lens shows what the model appears to think at each layer.
The tuned lens improves that picture with learned calibration.
Future-lens ideas generalize the same philosophy to other targets.

Used well,
these tools help us decide where to spend our interpretability effort,
which is one of the most practical advantages any method can offer.
