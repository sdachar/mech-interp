# Chapter 08: Attribution & SAE Circuits

> Cross-links:
> [Chapter 07: Circuits & IOI](07_circuits_and_ioi.md) ·
> [Chapter 09a: Balanced Bracket Classifier](09a_balanced_bracket_classifier.md) ·
> [Chapter 05: Superposition & Toy Models](05_superposition_and_toy_models.md) ·
> [Chapter 06: Sparse Autoencoders](06_sparse_autoencoders.md) ·
> [Chapter 03: Linear Probes & Probing](03_linear_probes_and_probing.md) ·
> [Glossary](../GLOSSARY.md)

This chapter tackles a practical problem.
Activation patching is one of the best tools in mechanistic interpretability.
It is also expensive.
If you want to scan thousands of components,
exact patching can become painfully slow.

So we need a faster idea.
That idea is **attribution patching**:
use gradients to approximate patching effects.
Then we push one step further.
Even when we know a head matters,
we often still do not know which **feature** inside that head matters.
That motivates the second half of the chapter:
using **sparse autoencoders** to discover feature-level circuits.

## Big picture

This chapter has two connected themes:

1. **Scalable circuit discovery** with gradient-based approximations.
2. **More interpretable circuit nodes** using SAE features.

The first theme is about speed.
The second theme is about semantic resolution.
Together they point toward a more scalable style of mechanistic interpretability.

A good one-line summary is:

```text
Exact patching finds where to look.
Attribution patching helps you look faster.
SAE features help you understand what you found.
```

---

## 8.1 Motivation: Scalable Circuit Discovery

### Why activation patching becomes expensive

Suppose you want to patch every attention head output in a model with:

- 24 layers,
- 16 heads per layer,
- 200 token positions.

That is:

$$
24 \times 16 \times 200 = 76{,}800
$$

possible patches.
And that is only one activation family.
If you also test:

- MLP outputs,
- residual streams,
- several prompt pairs,
- several corruption schemes,

then the cost grows quickly.

Activation patching is still wonderful.
But it does not scale indefinitely.

### Why we need approximations

The core counterfactual behind patching is:

> What would happen if I replaced this corrupted activation with the clean one?

That is expensive because it requires rerunning the model many times.
The natural mathematical shortcut is:

> Can I estimate that effect using local derivative information?

That is exactly what attribution patching tries to do.

### Intuition from calculus

If a function is smooth,
then local linear approximations are often pretty good.
This is basic Taylor expansion.
The hope is that for many patching questions,
the metric changes roughly linearly over the clean-to-corrupted activation difference.

That hope will not always be true.
But when it is approximately true,
it can save enormous compute.

### Why this matters more in larger models

As models get larger,
all of these become more painful:

- number of layers,
- width of residual streams,
- number of heads,
- context length,
- number of candidate tasks to analyze.

This is why scalable methods are not optional.
They are necessary if we want to move beyond small heroic case studies.

### Why SAEs enter the picture

There is a second scaling problem.
Suppose attribution patching says head 8.5 matters.
That is useful,
but head 8.5 is still a dense vector-valued component.
It may mix several distinct features together.

So the next question is:

> Can we replace coarse components like heads with finer semantic units like SAE features?

That is how we get feature-level circuits.

### A practical workflow preview

A scalable pipeline often looks like:

1. run exact patching on a small slice,
2. compare it to attribution patching,
3. use attribution patching to sweep a larger search space,
4. use SAEs to decompose key activations into interpretable features,
5. validate the discovered feature circuit with stronger interventions.

That is a very realistic research workflow.

### Mini recap

- Exact patching is powerful but can be expensive.
- Gradients offer a natural approximation.
- Head-level localization is useful but semantically coarse.
- SAE features give finer, often cleaner circuit nodes.

---

## 8.2 Attribution Patching

### Core idea

Attribution patching approximates the effect of replacing a corrupted activation with the clean activation.
The first-order approximation is:

$$
\Delta L \approx \nabla_a L \cdot \Delta a
$$

where:

- $L$ is the scalar metric,
- $a$ is the activation,
- $\Delta a = a_{\text{clean}} - a_{\text{corr}}$.

### Why this formula is reasonable

This is just first-order Taylor expansion.
Around the corrupted activation,

$$
L(a_{\text{corr}} + \Delta a) \approx L(a_{\text{corr}}) + \nabla_a L \cdot \Delta a
$$

So the predicted change in the metric is the dot product between:

- the gradient direction,
- the clean-minus-corrupted activation shift.

### Intuition in plain language

The gradient tells us:

> Which small direction in activation space would change the metric most?

The clean-minus-corrupted difference tells us:

> Which direction are we actually trying to move the activation?

The dot product asks:

> How aligned are those two directions?

If they are well aligned,
then moving toward the clean activation should help.
If they are opposed,
it should hurt.
If they are nearly orthogonal,
the effect should be small.

### Tiny numeric example

Suppose:

$$
\nabla_a L = [2, -1, 0.5]
$$

and

$$
\Delta a = [0.4, -0.2, 0.6]
$$

Then the attribution estimate is:

$$
2(0.4) + (-1)(-0.2) + 0.5(0.6) = 0.8 + 0.2 + 0.3 = 1.3
$$

So attribution patching predicts an improvement of about 1.3 in the metric.

### Relation to exact patching

If exact activation patching gives a rescue effect of 1.4,
then 1.3 is an excellent approximation.
If exact patching gives 0.2,
then the local linear picture failed badly.

This makes attribution patching easy to understand conceptually.
It is not a magical new causal tool.
It is a fast approximation to an older causal tool.

### When the approximation tends to work well

Attribution patching often works reasonably when:

- clean and corrupted activations are not too far apart,
- the metric varies fairly smoothly,
- the effect of the component is close to linear,
- higher-order interactions are not dominant.

### When it can fail

It tends to fail when:

- the clean-to-corrupted difference is large,
- downstream nonlinearities matter a lot,
- interactions between several components dominate,
- the component only matters through a sharply thresholded mechanism.

### A geometric sketch

```text
                gradient ∇aL
                    ^
                    |
                    |
 corrupted a_c -----+------> clean shift Δa
```

If $\Delta a$ points strongly along the gradient,
then the approximation predicts a strong helpful effect.

### Mini recap

- Attribution patching is a first-order Taylor approximation to patching.
- The core object is $\nabla_a L \cdot \Delta a$.
- It is much faster than exact patching.
- It is an approximation,
  not a guaranteed substitute.

---

## 8.3 Computing Attribution Scores

### Step 1: choose a scalar metric

You still need a scalar target.
Good choices include:

- IO-minus-S logit difference,
- next-token logit for a target token,
- loss on a selected answer token,
- a probe score for an internal representation.

The metric determines what "important" means.
That is why metric choice is not bookkeeping.
It is part of the scientific question.

### Step 2: run clean and corrupted prompts

As with exact patching,
you need:

- a clean run,
- a corrupted run,
- the activation difference

$$
\Delta a = a_{\text{clean}} - a_{\text{corr}}.
$$

### Step 3: compute the gradient at the corrupted point

Run the corrupted prompt forward.
Backpropagate from the scalar metric to the activation of interest.
That gives:

$$
\nabla_a L
$$

at the corrupted point.
This is the local sensitivity information.

### Step 4: multiply and sum

Then compute:

$$
\text{Attrib}(a) = \nabla_a L \cdot \Delta a
$$

In tensor form,
this usually means elementwise multiply followed by summing over the hidden dimension.

### Example with a position-by-dimension tensor

Suppose the activation has shape:

$$
[\text{pos}, d_{model}]
$$

Then the per-position attribution score is:

$$
\sum_{i=1}^{d_{model}} \nabla_a L[\text{pos}, i] \cdot \Delta a[\text{pos}, i]
$$

This gives one scalar per position.
If you also keep a head dimension,
you can get a score per head and position.

### Tiny PyTorch-style sketch

```python
metric = logit_diff(corrupted_logits)
metric.backward()
grad = corr_activation.grad
attrib = (grad * (clean_activation - corr_activation)).sum(dim=-1)
```

The real code depends on how you retain gradients,
but that is the conceptual core.

### Heatmaps again

Attribution scores are often shown in the same style as activation patching results:

- rows = layers,
- columns = positions,
- colors = attribution scores.

This is useful because it lets you compare the approximate map to the exact patching map.

### Why comparison to exact patching matters

Attribution patching is most trustworthy when it roughly preserves:

- which regions are bright,
- which components rank near the top,
- the sign structure of important effects.

Magnitude mismatches are less alarming than total ranking mismatches.

### Toy comparison table

| Component | Exact patch effect | Attribution estimate |
|---|---:|---:|
| Layer 3, pos 5 | 0.05 | 0.02 |
| Layer 6, pos 12 | 0.80 | 0.76 |
| Layer 8, pos 12 | 1.10 | 1.00 |
| Layer 8, pos 2 | -0.10 | -0.08 |

This is not perfect.
But it is often good enough for a first-pass search.

### A subtle implementation point

If the goal is to approximate the effect of moving from corrupted to clean,
you usually want the gradient at the **corrupted** point.
That is the local slope of the function where the approximation begins.

### Mini recap

- Clean and corrupted activations define $\Delta a$.
- Backprop on the corrupted run gives $\nabla_a L$.
- Multiply and sum to get attribution scores.
- Compare the result to exact patching whenever possible.

---

## 8.4 Integrated Gradients

### Why single-gradient attribution is sometimes too crude

A local linear approximation can miss curvature.
If the metric changes nonlinearly between the corrupted activation and the clean activation,
one gradient may not be enough.

Integrated gradients address this by averaging gradients along the whole path.

### The formula

Define the interpolated activation path:

$$
a(t) = a_{\text{corr}} + t \cdot \Delta a, \quad t \in [0,1]
$$

Then integrated gradients are:

$$
\text{IG} = \int_0^1 \nabla_a L(a(t)) \cdot \Delta a \, dt
$$

### Intuition in plain language

Single-gradient attribution asks:

> What is the slope right here at the corrupted point?

Integrated gradients ask:

> What is the average slope along the path from corrupted to clean?

That is a much better approximation when the local slope changes significantly along the way.

### Discretizing the integral

In practice,
we approximate the integral using $N$ steps:

$$
\text{IG} \approx \frac{1}{N} \sum_{k=1}^{N} \nabla_a L(a(k/N)) \cdot \Delta a
$$

Larger $N$ usually means a better approximation,
but also more backward passes.

### Worked mini example

Suppose the path-wise dot products are:

| $t$ | $\nabla_a L \cdot \Delta a$ |
|---|---:|
| 0.0 | 0.5 |
| 0.25 | 0.8 |
| 0.5 | 1.0 |
| 0.75 | 1.1 |
| 1.0 | 1.2 |

A rough average is:

$$
\frac{0.5 + 0.8 + 1.0 + 1.1 + 1.2}{5} = 0.92
$$

The single-gradient estimate at $t=0$ would only have been 0.5.
Integrated gradients capture the rising slope much better.

### Tradeoff versus exact patching

There is a natural hierarchy:

- **Exact patching**: most faithful,
  often most expensive.
- **Integrated gradients**: better approximation,
  moderately expensive.
- **Single-gradient attribution**: cheapest,
  roughest.

That hierarchy is not a law of nature.
But it is a good working mental model.

### Mini recap

- Integrated gradients average sensitivity along the path from corrupted to clean.
- They handle nonlinearity better than one-step attribution.
- They cost more than single-gradient attribution but often less than exhaustive patching.

---

## 8.5 SAE Features in Circuits

### Why heads are still too coarse

Suppose attribution patching tells you that head 8.5 matters.
That is already useful.
But the head output is a dense vector.
That vector may mix several semantic and syntactic signals together.

So saying "head 8.5 matters" can still be a coarse story.
The next natural question is:

> Which feature inside the head actually matters?

### Recap: SAE decomposition

A sparse autoencoder tries to reconstruct an activation $a$ using a sparse feature vector $f$:

$$
a \approx Df
$$

where:

- $D$ is the decoder matrix,
- $f$ is sparse,
- most entries of $f$ are zero for any given example.

Equivalently,
we can think of the activation as a sum of a few active feature directions:

$$
a \approx \sum_i f_i D_i
$$

### Why this helps circuit discovery

This changes the granularity of the nodes in our circuit graph.
Instead of saying:

- head 8.5 output,

we can say:

- repeated-name feature,
- subject-suppression feature,
- copy-correct-name feature,
- negative-copy feature.

That is much closer to how humans naturally explain algorithms.

### Feature-level attribution

Once an activation has an SAE code,
we can ask which latent features matter:

$$
\nabla_{f_i} L \cdot \Delta f_i
$$

This is the same attribution logic,
just moved from dense activation space into sparse feature space.

### Worked conceptual example

Suppose one head output decomposes into the following active SAE features:

| Feature | Informal meaning | Attribution |
|---|---|---:|
| F17 | comma punctuation | 0.01 |
| F91 | repeated-name cue | 0.62 |
| F203 | generic person-name feature | 0.18 |
| F271 | suppress current subject | 0.74 |

The head-level attribution alone might tell you the head is important.
The feature-level table tells you **why**.

### Why this is closer to the dream of interpretability

Mechanistic interpretability is most satisfying when the explanatory units feel like meaningful pieces of computation.
SAE features are not perfect.
But they often move us closer to that ideal than raw neurons or raw heads do.

### Caveat: SAE quality matters

A bad SAE can make the story worse rather than better.
Feature-level analysis depends on:

- good reconstruction,
- enough sparsity,
- stable feature semantics,
- careful validation.

If the SAE features are themselves messy or polysemantic,
then the resulting feature circuit will also be messy.

### Mini recap

- Heads are useful but coarse units.
- SAEs decompose dense activations into sparse features.
- Feature-level attribution can reveal much cleaner causal stories.
- This only works if the SAE is actually good.

---

## 8.6 Composing SAE Features

### The next question

Once we know which features matter,
we want to know how they connect.
That means moving from feature importance to feature **composition**.

### Feature-to-feature connections

A feature in one layer can help activate a feature in a later layer.
That suggests a graph like:

```text
feature A  --->  feature B  --->  feature C
```

rather than only:

```text
head 3.2  --->  head 7.1  --->  head 9.9
```

Both graphs are useful.
The feature graph is often more semantically legible.

### Three main ways to study composition

1. **Attribution between features**
2. **Probing or regression across features**
3. **Direct path analysis through the weights**

### Method 1: attribution between features

If feature $F$ in one layer has strong attribution to feature $G$ later,
that suggests a plausible causal link.
This is usually the fastest first pass.

### Method 2: probing between features

You can test whether activation of one feature predicts activation of another across a dataset.
This is not causal by itself,
but it can reveal stable compositional relationships.

### Method 3: direct path analysis

Sometimes you can analyze whether a feature's decoder direction is transformed by model weights into a later direction aligned with another feature.
This is more mechanistic,
but also more involved.

### Mermaid sketch

```mermaid
flowchart LR
    A[Feature: repeated name] --> B[Feature: subject role cue]
    B --> C[Feature: suppress subject answer]
    C --> D[Feature: copy remaining name]
    D --> E[Higher IO logit]
```

### Why this matters conceptually

The whole promise of feature circuits is that they let us talk about algorithms at a more semantic level.
Instead of saying:

> "head 7.3 affects head 9.9"

we can say:

> "a repeated-subject feature activates a suppress-subject feature,
> which then enables a copy-the-other-name feature."

That is much closer to a human-readable mechanistic story.

### The graph explosion problem

There is a catch.
Once we move to feature level,
the number of possible nodes and edges can become huge.
A single activation space may contain many active features,
and each one could in principle connect to many later features.

That is why sparse pruning is crucial.
We do not want every possible edge.
We want the few edges that explain most of the effect.

### Mini recap

- Feature composition is about how one semantic unit helps create another.
- Attribution,
  probing,
  and direct path analysis all help.
- Pruning matters,
  because feature graphs can blow up quickly.

---

## 8.7 Sparse Circuit Discovery with SAEs

### The sparse feature circuits idea

A **sparse feature circuit** is a graph where:

- nodes are SAE features,
- edges represent important causal or compositional links,
- only a small subset of nodes and edges are kept.

This idea is appealing because it combines:

- the mechanistic flavor of circuit analysis,
- the semantic clarity of sparse features,
- and the scalability of pruning and attribution.

### Why feature-level circuits can be more interpretable than head-level circuits

Heads are architectural objects.
Features are representational objects.
Architectural objects are easy to point to.
Representational objects are often easier to explain.

That is why moving from heads to features can feel like going from hardware labels to software variables.

### A rough workflow

1. choose an activation space,
2. train or load an SAE,
3. encode clean and corrupted examples,
4. compute feature-level attribution or patching scores,
5. keep top-scoring features,
6. search for feature-to-feature edges,
7. validate the resulting sparse graph.

### What counts as a node?

Depending on the setup,
a node might be:

- one latent feature at one layer,
- one latent at one token position,
- a pooled feature across positions,
- a feature tied to a specific head-output space.

There is no universally correct answer.
Granularity is part of the research design.

### What counts as an edge?

Edges can be defined by:

- strong attribution influence,
- strong path-specific intervention effect,
- strong direct-weight alignment,
- reliable predictive dependence across examples.

The strongest circuit claims usually combine more than one kind of evidence.

### Why "sparse" matters

If you keep every weakly plausible feature,
you just recreate the original complexity at a finer resolution.
Sparse feature circuits are useful precisely because they compress the explanation.

### A toy feature circuit

Imagine an IOI-like feature circuit with four nodes:

| Node | Meaning |
|---|---|
| F1 | repeated subject name |
| F2 | current clause subject cue |
| F3 | suppress subject candidate |
| F4 | copy alternative name |

That is a much more human-readable graph than a list of dozens of head IDs.

### Why this is promising but not automatic

Feature circuits are powerful,
but not magic.
You still need:

- good SAE reconstruction,
- good feature semantics,
- strong validation,
- care about approximation error.

### Mini recap

- Sparse feature circuits use SAE features as circuit nodes.
- They aim for more semantic explanations than head-level circuits.
- They require pruning,
  validation,
  and a trustworthy SAE.

---

## 8.8 Case Study: IOI with SAE Features

### Why revisit IOI?

IOI is an ideal feature-circuit case study because we already have a strong head-level story.
That gives us a scaffold.
We are not guessing blindly.
We are refining an existing circuit.

### The basic plan

For each important head group in the IOI circuit,
ask:

- which SAE features fire strongly,
- which features differ between clean and corrupted prompts,
- which of those differences carry attribution to the final logit difference,
- which features compose into later features.

### Example: decomposing a name-mover head

A late name-mover head might decompose into features such as:

- generic person-name identity,
- copy-selected-name-to-output,
- punctuation handling,
- capitalization cleanup.

Only some of those are relevant to the IOI behavior.
The SAE helps separate them.

### Example: decomposing an S-inhibition head

An S-inhibition head might contain features like:

- repeated-name cue,
- clause-subject cue,
- suppress-subject direction,
- generic entity feature.

If attribution shows the suppress-subject feature dominates,
that makes the causal story much sharper than saying the whole head mattered.

### A worked imaginary table

| Head group | Feature | Informal interpretation | Feature attribution |
|---|---|---|---:|
| Duplicate-token | F18 | same name repeated later | 0.44 |
| S-inhibition | F271 | subject should not be answer | 0.83 |
| Name-mover | F402 | copy selected name to logits | 1.05 |
| Negative mover | F519 | copy subject name | -0.41 |

This kind of table is the dream output of feature-level circuit work.
It says not only where to look,
but what the active latent variables seem to mean.

### What success would look like

A satisfying feature-level IOI story would reveal:

- a repeated-name feature early,
- a subject-disambiguation feature in the middle,
- a suppress-subject feature downstream,
- a copy-correct-name feature late,
- maybe a competing copy-subject feature that acts negatively.

That would mirror the head-level story while making it more semantically precise.

### Why this matters for scaling interpretability

If feature-level circuit discovery works on tasks like IOI,
then we gain a plausible roadmap for larger models:

- use approximate methods to narrow the search,
- use SAEs to define semantically meaningful nodes,
- validate only the most important parts exactly.

That is not full automation.
But it is a much more scalable workflow than exhaustive manual head-by-head analysis.

### Chapter summary

Attribution patching gives us speed.
Integrated gradients improve the approximation when curvature matters.
SAEs give us cleaner explanatory units.
Together,
these tools point toward a future where circuit discovery becomes both more scalable and more legible.

---

## Exercises

### 🟢 Exercise 1: One-step attribution by hand

Let:

$$
\nabla_a L = [1.5, -2.0, 0.5]
$$

and

$$
\Delta a = [0.2, -0.1, 0.4]
$$

Compute the attribution estimate.

<details><summary>Solution</summary>

$$
1.5(0.2) + (-2.0)(-0.1) + 0.5(0.4) = 0.3 + 0.2 + 0.2 = 0.7
$$

The estimate is positive,
so the clean-minus-corrupted change is predicted to improve the metric.

</details>

### 🟢 Exercise 2: Explain the gradient intuition

In plain language,
why can a gradient serve as a cheap approximation to a patching effect?

<details><summary>Solution</summary>

The gradient tells us which small changes to an activation would change the metric the most.
If the clean activation differs from the corrupted one by a moderate amount and the local behavior is smooth,
then the gradient gives a useful first guess for how helpful that replacement would be.

</details>

### 🟢 Exercise 3: When can attribution fail?

List two reasons why single-gradient attribution patching might disagree with exact patching.

<details><summary>Solution</summary>

Two common reasons are:

1. strong nonlinearity between the activation and the metric,
2. a large clean-minus-corrupted shift that leaves the local linear regime.

Higher-order interactions between components can also break the approximation.

</details>

### 🟢 Exercise 4: Why SAEs help circuits

Why can SAE features be better circuit nodes than whole heads?

<details><summary>Solution</summary>

Whole heads are dense components that may mix several subfunctions together.
SAE features try to decompose the dense vector into sparse,
more semantically coherent directions.
That makes it easier to say not just that a head mattered,
but which internal subfeature mattered.

</details>

### 🟡 Exercise 5: Implement attribution patching

Write code that:

1. caches clean activations,
2. runs the corrupted prompt with gradients,
3. computes attribution scores for each layer-position activation.

How would you compare the result to exact patching?

<details><summary>Solution</summary>

Compute attribution as elementwise multiply between the activation gradient and the clean-minus-corrupted difference,
then sum over the hidden dimension.
Next,
generate an attribution heatmap and compare it to an exact patching heatmap over the same components.
A useful comparison checks both rank ordering and rough magnitude correlation.

</details>

### 🟡 Exercise 6: Correlation study

On a small IOI dataset,
compare exact patching scores and attribution scores across all heads in one layer.
Compute a correlation coefficient.
What would a high correlation mean?

<details><summary>Solution</summary>

A high correlation means the linear approximation preserves the relative importance of the components fairly well.
That does not imply exact equality,
but it suggests attribution patching is reliable enough as a search heuristic for that layer.

</details>

### 🟡 Exercise 7: Integrated gradients experiment

Choose one activation where single-gradient attribution performs poorly.
Compute integrated gradients with $N=10$,
$N=20$,
and $N=50$ steps.
How does the estimate change?

<details><summary>Solution</summary>

If integrated gradients are helping,
the estimate should move closer to exact patching and then stabilize as $N$ increases.
If it remains far away,
then either the path is highly nonlinear or the interpolation route is not capturing the right counterfactual structure.

</details>

### 🟡 Exercise 8: Feature attribution table

Using an SAE on one activation space,
list the top 10 features by attribution for an IOI prompt pair.
Give each feature a tentative natural-language label.
Which labels feel crisp,
and which feel vague?

<details><summary>Solution</summary>

Features with stable triggering patterns across many prompts usually admit the crispest labels.
For example,
a feature that fires consistently on repeated names is easier to interpret than a feature that fires on a messy mix of commas,
capitalization,
and person names.

</details>

### 🔴 Exercise 9: Build a sparse feature circuit

Choose a small task like IOI or balanced brackets.
Use an SAE to identify top attributed features and draw a sparse circuit graph.
What pruning rule did you use?
How did you validate the graph?

<details><summary>Solution</summary>

A strong approach is to keep only features whose attribution exceeds a threshold or whose cumulative attribution explains a large fraction of the metric.
Then validate the graph by ablating or patching those features and checking whether the task metric changes as predicted.

</details>

### 🔴 Exercise 10: Compare head-level and feature-level stories

For one behavior,
write:

1. a head-level explanation,
2. an SAE feature-level explanation.

Which feels more explanatory?
Which is easier to validate?

<details><summary>Solution</summary>

Head-level explanations are often easier to discover and validate because they align with the architecture.
Feature-level explanations often feel more semantically satisfying,
but they depend on the SAE and can be harder to validate cleanly.
In practice,
the two styles are usually best used together.

</details>

### 🔴 Exercise 11: Design a new attribution benchmark

Propose a behavior where exhaustive activation patching would be very expensive.
Describe how you would combine attribution patching,
integrated gradients,
and exact follow-up checks.

<details><summary>Solution</summary>

A good benchmark might involve long-context entity tracking in a larger model.
You could first use attribution patching to scan many layers and positions cheaply,
then use integrated gradients on the most promising regions,
and finally run exact patching only on the top candidates.
This preserves rigor while controlling compute cost.

</details>

---

## Chapter wrap-up

The central move of this chapter is simple but powerful:
replace exhaustive intervention with a useful approximation,
then replace coarse component labels with finer semantic ones.

Attribution patching makes circuit search faster.
Integrated gradients make the approximation more faithful.
SAE features make the resulting circuit more legible.

That combination is not the end of mechanistic interpretability.
But it is a promising route toward doing serious circuit work at larger scale.
