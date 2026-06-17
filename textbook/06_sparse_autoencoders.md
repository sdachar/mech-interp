# Chapter 6: Sparse Autoencoders

> Cross-links:
> [Chapter 5: Superposition & Toy Models](05_superposition_and_toy_models.md) ·
> [Chapter 8: Attribution & SAE Circuits](08_attribution_and_sae_circuits.md) ·
> [Neuronpedia](https://www.neuronpedia.org/) ·
> [Glossary](../GLOSSARY.md)

## Big picture

Chapter 5 gave us the problem.
Models can store more features than they have neurons by using superposition.
That is efficient.
It is also a nightmare for naive interpretability,
because neurons become polysemantic.

Now we need a response.

The central idea of this chapter is that a model's raw activations may be dense and entangled,
but there may exist a different basis in which the same information is represented sparsely and much more cleanly.
A **sparse autoencoder**,
usually shortened to **SAE**,
tries to learn that basis.

This chapter draws heavily on Anthropic's **Towards Monosemanticity** and on the practical ecosystem around **SAELens** and **Neuronpedia**.
Our goal is not to memorize one paper's implementation details.
Our goal is to deeply understand:

- what SAEs are trying to recover,
- how the architecture works,
- how the loss balances reconstruction and sparsity,
- what can go wrong,
- how researchers evaluate learned features,
- and why SAEs are such a natural next step after superposition.

## Learning goals

By the end of this chapter,
you should be able to:

- explain why SAEs are motivated by superposition,
- write down the encoder,
decoder,
and loss equations,
- explain why decoder columns are often unit-normalized,
- reason about L1,
L0,
and reconstruction trade-offs,
- describe dead features and resampling,
- compare common SAE variants,
- explain how SAE features become building blocks for circuits.

---

## 6.1 The Motivation: Making Sense of Superposition

### Recap from the previous chapter

Superposition tells us that models can pack many sparse features into fewer dimensions.
The cost is that neurons become mixed projections of several features.
So when you inspect one neuron,
you often see a confusing bundle rather than a clean concept.

### The natural question

If neurons are the wrong basis,
can we learn a better one?

That is the guiding question behind SAEs.

### Plain-language goal of an SAE

An SAE tries to take a dense activation vector,
like an MLP output or residual-stream state,
and rewrite it as a sparse combination of learned feature directions.

In symbol form:

$$
x \approx \sum_j z_j d_j
$$

where:

- $x$ is the original activation,
- $d_j$ are learned decoder directions,
- $z_j$ are sparse feature activations,
- most $z_j$ are zero for any one input.

If this works,
then each decoder direction $d_j$ is a candidate interpretable feature.

### Why sparsity matters

Without a sparsity constraint,
an autoencoder can simply spread information across many latent units.
That would reconstruct well,
but it would not undo superposition in an interpretable way.

Sparsity forces a different behavior:

- each input should use only a few latent features,
- each latent feature is pressured to become reusable,
- the latent space becomes a candidate feature basis.

### The monosemanticity goal

**Monosemanticity** means one unit corresponds to one coherent concept or computation.
Perfect monosemanticity is a strong ideal,
and often unrealistic.
But SAEs aim to move us in that direction.

A good SAE feature is not merely active sometimes.
It should activate on examples that “make sense together.”

### Why overcompleteness helps

An SAE often uses a latent space much larger than the original activation dimension.
This is called an **overcomplete** representation.

For example,
if the model activation has dimension $d_{model} = 768$,
an SAE might use:

- $4\times$ expansion: 3072 latent features,
- $16\times$ expansion: 12288 latent features,
- or even larger.

Why bigger?
Because if we want a cleaner basis,
we may need **more** latent directions than the original dense dimension.
Sparsity then keeps any single input from activating too many of them.

### A simple analogy: words vs letters

Suppose the raw neurons are like a small alphabet.
You can write many ideas with letters,
but individual letters are not meanings.
An SAE tries to learn reusable words or morphemes,
so the representation becomes more semantically structured.

The analogy is imperfect,
but it captures the point that interpretability may require more expressive building blocks,
not fewer.

### Why SAEs became central

SAEs matter because they offer a practical response to the superposition hypothesis.
They do not merely say,
“maybe the right basis exists.”
They try to learn it from real activations at scale.

That is why so much modern mechanistic interpretability work uses SAE features as the starting point for analysis.

---

## 6.2 SAE Architecture

### Encoder and decoder overview

The core SAE architecture is:

$$
z = \operatorname{ReLU}(W_e(x - b_{pre}) + b_{enc})
$$

$$
\hat{x} = W_d z + b_{pre}
$$

where:

- $x \in \mathbb{R}^{d_{model}}$ is the original activation,
- $z \in \mathbb{R}^{d_{hidden}}$ is the sparse latent code,
- $W_e$ is the encoder matrix,
- $W_d$ is the decoder matrix,
- $b_{pre}$ is a pre-encoder bias or centering term,
- $b_{enc}$ is the encoder bias,
- $\hat{x}$ is the reconstruction.

### Intuition for each piece

The encoder asks:
which learned features are present in this activation?

The decoder asks:
if those features were the right explanation,
what activation would they reconstruct?

The training objective rewards accurate reconstruction and penalizes too many active features.

### Why subtract $b_{pre}$?

The bias $b_{pre}$ is often used to center activations.
A centered input can make learning easier,
because the SAE can focus on meaningful deviations from a baseline rather than wasting capacity reconstructing a constant offset.

### Why ReLU?

ReLU makes latent activations nonnegative.
That means a feature is usually interpreted as:

- absent if its latent is zero,
- present with some strength if its latent is positive.

This is conceptually convenient.
It encourages latent units to behave more like feature detectors than arbitrary signed coordinates.

### Decoder columns as feature directions

Each column of $W_d$ is a direction in activation space.
If latent feature $z_j$ activates,
then the decoder adds:

$$
z_j d_j
$$

where $d_j$ is the corresponding decoder column.
That is why people often treat decoder columns as the learned features themselves.

### Unit norm constraint

A common training trick is to enforce that decoder columns have unit norm:

$$
\|d_j\| = 1
$$

Why do this?
Because otherwise the model can play scale games:

- make decoder vectors huge,
- make latent activations tiny,
- keep the reconstruction similar,
- but distort the meaning of sparsity penalties.

Unit normalization stabilizes interpretation.

### Overcomplete latent space

Typically,

$$
d_{hidden} \gg d_{model}
$$

This can feel backward at first.
Why use **more** hidden units if we are trying to simplify the representation?

Because simplification is not about fewer coordinates.
It is about a basis where each example uses only a few coordinates,
and each coordinate is more coherent.

### Mermaid architecture diagram

```mermaid
flowchart LR
    A[Activation x] --> B[Center with b_pre]
    B --> C[Encoder W_e + b_enc]
    C --> D[ReLU]
    D --> E[Sparse latent z]
    E --> F[Decoder W_d]
    F --> G[Add b_pre]
    G --> H[Reconstruction x_hat]
```

### Worked dimension example

Suppose:

- $d_{model} = 4$,
- $d_{hidden} = 12$.

Then:

- $x$ has 4 numbers,
- $z$ has 12 numbers,
- but only maybe 2 of those 12 are active for a given input.

So the SAE has a larger dictionary of possible features,
while still describing each input sparsely.

### Numeric toy example

Let:

$$
x = [2, -1, 0, 3]
$$

Suppose after centering and encoding,
we get pre-activations:

$$
[1.7, -0.3, 0.2, 4.1, -1.2]
$$

After ReLU:

$$
z = [1.7, 0, 0.2, 4.1, 0]
$$

Only three features are active.
The decoder reconstructs:

$$
\hat{x} = 1.7d_1 + 0.2d_3 + 4.1d_4 + b_{pre}
$$

That is the SAE story in one line:
a dense activation rewritten as a small sum of reusable features.

### What makes a feature interpretable?

A learned feature is promising when:

- it activates sparsely,
- its top examples feel coherent,
- its logit effects are sensible,
- it generalizes across contexts,
- and it is not just duplicating many other features.

Architecture alone does not guarantee this.
It only creates the possibility.

---

## 6.3 The SAE Loss Function

### The two-part objective

The classic SAE loss has two terms:

1. a reconstruction term,
2. a sparsity term.

### Reconstruction loss

The reconstruction loss is usually:

$$
\mathcal{L}_{recon} = \|x - \hat{x}\|^2
$$

This says:
rebuild the original activation as accurately as possible.

### Sparsity loss

The sparsity penalty is often an L1 penalty on latent activations:

$$
\mathcal{L}_{sparse} = \lambda \|z\|_1
$$

where:

$$
\|z\|_1 = \sum_j |z_j|
$$

and $\lambda$ controls how strongly we care about sparsity.

### Total loss

Putting them together:

$$
\mathcal{L} = \mathcal{L}_{recon} + \lambda \|z\|_1
$$

This is the central trade-off of SAE training.

### Why L1 encourages sparsity

The L1 norm penalizes every active magnitude linearly.
That creates pressure to use fewer features,
because activating lots of small latents still costs something.

In contrast,
a purely L2 penalty would spread mass more smoothly and often encourage denser codes.

### Worked numeric example

Suppose for one input:

$$
\|x - \hat{x}\|^2 = 0.8
$$

and the latent code is:

$$
z = [2.0, 0, 0.5, 0, 1.5]
$$

Then:

$$
\|z\|_1 = 2.0 + 0.5 + 1.5 = 4.0
$$

If $\lambda = 0.1$,
then:

$$
\mathcal{L} = 0.8 + 0.1 \cdot 4.0 = 1.2
$$

If $\lambda = 0.5$,
then:

$$
\mathcal{L} = 0.8 + 0.5 \cdot 4.0 = 2.8
$$

So a larger $\lambda$ pushes the optimizer much harder to reduce active latent mass.

### The reconstruction-sparsity trade-off

This is one of the most important intuitions in the chapter.

- If $\lambda$ is too small,
  the SAE reconstructs well but uses too many features.
  Interpretability may be weak.
- If $\lambda$ is too large,
  the SAE becomes very sparse but reconstructs poorly.
  Important information may be lost.

The art is finding a useful operating point.

### L0 as a diagnostic metric

Although the training loss often uses L1,
researchers frequently track **L0** as a metric.
L0 means the number of nonzero active features.
For one input,

$$
\|z\|_0 = \#\{j : z_j \neq 0\}
$$

In practice,
people report average active features per token,
sometimes aiming for something like 5–40 active features depending on the setup.

### Why L0 is useful

L0 is often easier to interpret than raw L1.
If an SAE activates 600 features per token,
that is not very sparse in a practical sense,
even if the total L1 value looks reasonable.

### A simple intuition graph

```text
lambda too low   -> dense codes, low recon error, weak interpretability
lambda balanced  -> moderate sparsity, good recon, useful features
lambda too high  -> very sparse, high recon error, many missed patterns
```

### Beyond plain MSE

Some setups use variations on the reconstruction objective,
such as normalization,
loss weighting,
or evaluating effect on downstream model loss rather than only activation MSE.
But the two-part trade-off remains the conceptual core.

### Why exact tuning matters

SAE training is sensitive.
A small change in $\lambda$ or hidden dimension can meaningfully change:

- sparsity,
- number of dead features,
- reconstruction quality,
- feature granularity,
- and interpretability.

So when you read SAE results,
always ask about the exact operating point.

---

## 6.4 Training an SAE

### What activations do we train on?

SAEs are trained on activations collected from a pretrained model.
Common choices include:

- MLP outputs,
- residual-stream activations,
- attention outputs,
- specific layers or hook points.

Different choices give different kinds of features.

### Why MLP outputs are popular

MLP outputs are often rich in semantic or abstract features,
and they are position-wise,
which can make them a convenient target.
But residual-stream SAEs are also extremely important,
especially for tracing information flow across components.

### Data collection pipeline

A typical data pipeline is:

1. choose a pretrained model,
2. choose a hook point,
3. run many tokens through the model,
4. save the activations,
5. train the SAE on those activation vectors.

The data can come from natural text,
curated corpora,
or task-specific distributions.

### Standard optimization loop

Training usually uses Adam or a related optimizer.
At a high level:

```python
for batch in activation_batches:
    z = relu(W_e @ (x - b_pre) + b_enc)
    x_hat = W_d @ z + b_pre
    loss = recon_loss(x, x_hat) + lambda_ * z.abs().sum(dim=-1).mean()
    loss.backward()
    optimizer.step()
    normalize_decoder_columns()
```

### Why decoder normalization is repeated

Because gradient updates can change decoder norms every step.
If you want unit-norm decoder columns,
you often explicitly renormalize them after optimizer updates.
That keeps the latent scale more meaningful.

### Expansion factor

The **expansion factor** is:

$$
\text{expansion} = \frac{d_{hidden}}{d_{model}}
$$

Common values are 4x,
8x,
16x,
32x,
and sometimes 64x.

Larger expansion gives the SAE more candidate features,
but also increases training cost and can worsen dead-feature problems if not managed well.

### Worked example

If $d_{model} = 512$ and expansion is 16x,
then:

$$
d_{hidden} = 16 \cdot 512 = 8192
$$

That means the autoencoder is trying to explain each 512-dimensional activation using a dictionary of 8192 possible features,
while keeping only a small subset active per token.

### Batching and token diversity

Training quality depends strongly on data diversity.
If activations come from a narrow slice of prompts,
the learned features may overfit that slice.
Large,
diverse corpora produce more generally useful dictionaries.

### Why SAE training is not just compression

Although the architecture looks like an autoencoder,
this is not ordinary dimensionality reduction.
We are not mainly trying to compress data to fewer numbers.
We are trying to learn a sparse,
interpretable decomposition.
The overcomplete setting makes that clear.

### Common practical tricks

Real SAE training often uses extra tricks,
including:

- decoder norm constraints,
- learning-rate schedules,
- activation normalization,
- dead-feature handling,
- loss scaling,
- careful initialization.

These are implementation details,
but they matter because SAE training can be fragile.

### What success looks like during training

You usually monitor:

- reconstruction loss going down,
- average L0 staying in a target range,
- fraction of dead features not exploding,
- held-out reconstruction staying reasonable.

A run with excellent reconstruction but terrible sparsity is not really a win.
A run with extreme sparsity but unusable reconstruction is not either.

### A scientist's mindset

When training an SAE,
you are not done when the loss decreases.
You are done when the learned features become useful objects for interpretation.
That requires looking beyond one scalar metric.

---

## 6.5 Interpreting Learned Features

### The first question after training

Once you train an SAE,
you have thousands of learned latent features.
What do they mean?

### Max-activating examples

A standard first step is to find the examples where each feature activates most strongly.
If feature 812 fires hardest on:

- base64-looking strings,
- encoded blobs,
- chunks with many letters and digits,

then you may label it a **base64 feature**.

This is the same basic interpretability move used for neurons,
but often it works better because SAE features are sparser and cleaner.

### Why context matters

Do not inspect only isolated tokens.
A token's meaning depends on context.
A feature may activate on a word only when the broader sentence has a certain structure,
style,
or task.

That is why dashboards often show:

- token,
- surrounding text,
- activation magnitude,
- and sometimes neighboring active features.

### Manual inspection workflow

A simple workflow is:

1. pick a feature,
2. collect top activating tokens or spans,
3. read 20–50 examples,
4. look for common patterns,
5. write a hypothesis label,
6. test the hypothesis on held-out examples.

### Automated interpretability

Researchers also use language models to summarize top-activating examples and propose labels.
This is useful for scale,
because modern SAEs can have tens or hundreds of thousands of features.

But automated labels should be treated as hypotheses,
not final truth.
The model describing the feature can also hallucinate patterns.

### Logit effects

Another useful lens is to see what tokens a feature pushes up or down in the final logits.
If activating a feature strongly raises tokens like:

- `http`,
- `www`,
- `.com`,

then the feature may relate to URLs or web formatting.

### Dashboard-style interpretation

Tools like Neuronpedia popularized a dashboard approach.
For each feature,
you may view:

- top activating examples,
- feature density,
- top promoted logits,
- top suppressed logits,
- layer and model metadata.

This is powerful because meaning often emerges from several weak clues combined.

### Example feature types

Researchers have reported SAE features like:

- base64 feature,
- Python indentation feature,
- religious text feature,
- list-item formatting feature,
- sycophancy-related feature,
- DNA-sequence feature,
- dialogue-speaker markers,
- mathematical proof language.

Some are surprisingly crisp.
Others remain messy.
That variation is normal.

### Worked example: interpreting a hypothetical feature

Suppose feature 20391 has top examples like:

```text
QWxhZGRpbjpvcGVuIHNlc2FtZQ==
VGhpcyBpcyBlbmNvZGVkIHRleHQ=
Y29uZmlndXJhdGlvbi1ibG9i
```

Its top promoted logits include:

- `=`
- uppercase letters
- digit-heavy continuations

A reasonable interpretation is:

> This feature detects base64-like encoded text.

That interpretation is not guaranteed perfect,
but it is far more coherent than saying,
“neuron 517 fires for random letters sometimes.”

### Feature splitting and merging

Interpretation is not always clean.
Sometimes one semantic phenomenon is split across several SAE features.
Sometimes one feature still mixes two related phenomena.
So SAEs improve the basis,
but do not automatically discover the one true ontology.

### Why interpretability remains empirical

A feature is not interpretable because we want it to be.
It is interpretable when repeated empirical inspection supports a coherent description.
That means:

- examples make sense,
- the description predicts new activations,
- and interventions using the feature behave sensibly.

---

## 6.6 Dead Features and Resampling

### The dead feature problem

A **dead feature** is a latent unit that almost never activates.
It exists in the dictionary,
but contributes little or nothing.
This wastes capacity.

### Why features die

There are several reasons:

- unlucky initialization,
- too-strong sparsity pressure,
- decoder directions that never become useful,
- competition from similar but more established features,
- optimization geometry that starves some units of gradient.

### Why this matters

If many features are dead,
then your large expansion factor is partly wasted.
Worse,
the surviving features may be forced to stay overly broad,
reducing interpretability.

### Detecting dead features

A common heuristic is to count how often each feature activates above zero or above a tiny threshold.
If a feature has extremely low activation frequency over a long window,
it may be marked dead.

### Ghost gradients intuition

One family of fixes gives dead features extra gradient signal,
sometimes called **ghost gradients**.
The idea is to help unused features move toward useful directions rather than leaving them frozen forever.

### Resampling intuition

Another strategy is **resampling**.
If a feature is dead,
reinitialize it using informative high-loss examples.
This gives it a new chance to become useful.

### Why high-loss inputs?

If the current SAE reconstructs some inputs badly,
those inputs reveal missing explanatory directions.
Using them to seed new features is much smarter than random reinitialization.

### Anthropic-style resampling sketch

A common high-level procedure is:

1. identify dead features,
2. gather examples with high reconstruction error,
3. sample one or more such examples,
4. set the new decoder vector based on those residual errors,
5. reset corresponding encoder parameters carefully,
6. resume training.

### Pseudocode sketch

```python
if feature_j_is_dead:
    x = sample_high_loss_activation()
    residual = x - x_hat
    d_j = residual / (residual.norm() + 1e-8)
    reset_encoder_for_feature_j()
```

The exact implementation varies,
but the core idea is always the same:
use failure cases to seed new features.

### Why resampling helps interpretability

A dead feature contributes nothing.
A resampled feature has a chance to specialize on a missing pattern.
Over time,
this can improve both reconstruction and latent diversity.

### Trade-offs

Resampling is not free.
It can introduce instability,
interact with optimizer state,
and sometimes create duplicate or noisy features if done poorly.
So it is a useful tool,
not an automatic guarantee.

### Worked intuition example

Imagine your SAE reconstructs ordinary prose well,
but performs badly on code blocks.
Several features are dead.
If you resample using code-heavy residuals,
new features may emerge for:

- indentation,
- braces,
- docstrings,
- import statements.

That is exactly what you want.
Capacity gets redirected toward missing structure.

### A conceptual lesson

Dead features reveal that learning a good sparse basis is a difficult optimization problem,
not just a clean convex exercise.
Handling them well is part of making SAEs practical.

---

## 6.7 SAE Variants

### Why variants exist

The standard ReLU + L1 SAE is powerful,
but not perfect.
Researchers therefore explore variants that change how sparsity is enforced or how features activate.

### Gated SAE

A **Gated SAE** separates the decision “is this feature on?” from “how strong is it?”
A simple formulation is:

$$
z_{gate} = \sigma(W_{gate}x + b_{gate})
$$

$$
z_{mag} = \operatorname{ReLU}(W_{mag}x + b_{mag})
$$

$$
z = z_{gate} \odot z_{mag}
$$

where:

- $\sigma$ is the sigmoid,
- $\odot$ means elementwise multiplication.

### Intuition for Gated SAE

This says:

- one pathway decides whether the feature is active,
- another decides the feature magnitude.

That can make feature selection cleaner,
especially when presence and strength are meaningfully different.

### JumpReLU SAE

A **JumpReLU SAE** introduces a thresholded activation that jumps to zero below a cutoff.
The intuition is that weak evidence and true absence should not be treated as the same kind of small positive activity.
A sharper threshold can better separate:

- “feature not present”
from
- “feature weakly present.”

### TopK SAE

A **TopK SAE** forces exactly or approximately the top $K$ latent units to stay active for each input.
Everything else is zeroed out.

This guarantees sparsity directly rather than indirectly through L1.

### Why TopK is appealing

With TopK,
you know the code budget exactly.
For example,
if $K=20$,
then each token gets 20 active features.
That can produce strong sparsity with good reconstruction,
though it changes the optimization landscape.

### Comparison table

| Variant | Main idea | Pros | Cons |
|---|---|---|---|
| Standard SAE | ReLU + L1 sparsity | Simple, widely used, easy to reason about | Can have dead features, sparsity tuning can be tricky |
| Gated SAE | Separate gate and magnitude | Cleaner on/off behavior, richer control | More parameters, more complexity |
| JumpReLU SAE | Thresholded activation | Better distinction between absent and weak | Harder optimization, extra hyperparameters |
| TopK SAE | Keep exactly K active features | Direct sparsity control, often strong performance | Non-smooth selection, K must be chosen carefully |

### Which is best?

There is no universal winner.
The best variant depends on:

- the activation type,
- the model scale,
- the desired sparsity regime,
- computational budget,
- and what you value most:
  reconstruction,
  interpretability,
  or training stability.

### Conceptual through-line

All these variants share the same mission:
recover a sparse feature basis from dense model activations.
They differ mainly in how they encourage or enforce sparsity.

---

## 6.8 Evaluating SAEs

### Evaluation is multi-objective

A good SAE is not judged by one number.
You need several metrics,
because interpretability is a balancing act.

### L0: average active features per token

The first metric is sparsity itself.
How many features are active on average?

Low L0 means the code is sparse.
But too low can indicate underfitting.
So L0 is useful only together with reconstruction and downstream quality.

### Reconstruction MSE

The second metric is reconstruction error,
often mean squared error:

$$
\text{MSE} = \frac{1}{N}\sum_{i=1}^N \|x^{(i)} - \hat{x}^{(i)}\|^2
$$

Lower is better,
but not at any cost.
A dense SAE can always reconstruct better by activating many features.

### Downstream loss preservation

A more mechanistically relevant metric asks:
if we replace the original activation with the SAE reconstruction,
how much worse does the base model perform?

This checks whether the SAE preserved the information the model actually needs.
It is often more meaningful than reconstruction MSE alone.

### Feature interpretability

This is the hardest metric.
You can estimate it via:

- human ratings,
- automated description quality,
- consistency of top examples,
- causal intervention tests,
- overlap with known probes or properties.

Interpretability is partly subjective,
but not purely subjective.
Coherence can be studied systematically.

### Probing with SAE features

You can also ask whether the sparse code captures known properties better than raw neurons.
For example,
a linear probe on SAE latents might decode:

- syntax,
- board state,
- sentiment,
- code structure,

with better sparsity or cleaner attribution.

### A practical metric bundle

When comparing SAEs,
it is useful to report:

- reconstruction MSE,
- average L0,
- fraction of dead features,
- downstream loss increase,
- a sample of interpreted features,
- and maybe automated interpretability scores.

### Worked example of trade-off reading

Suppose SAE A has:

- MSE = 0.08,
- L0 = 120,
- downstream loss increase = tiny.

Suppose SAE B has:

- MSE = 0.14,
- L0 = 18,
- downstream loss increase = small,
- and much cleaner feature dashboards.

For pure reconstruction,
A looks better.
For interpretability,
B may be the better operating point.

### Why held-out evaluation matters here too

Just like with steering,
SAEs should be evaluated on held-out activations,
not only training data.
Otherwise,
you may overestimate reconstruction quality or feature stability.

### The uncomfortable truth

There is no perfect scalar score for “good interpretability.”
That is why SAE evaluation remains a mix of quantitative metrics and careful qualitative inspection.
This is a scientific challenge,
not a failure.

---

## 6.9 From Features to Circuits: SAE Circuits

### Why features are only the beginning

Learning a sparse feature basis is not the final goal.
The final goal is to understand computation.
That means asking how features interact across layers and components.

### Feature-level circuits

Once you have SAE features,
you can start tracing things like:

- feature A in layer 8 activates feature B in layer 9,
- feature B contributes to feature C in layer 10,
- feature C boosts a target logit.

This is the beginnings of an **SAE circuit**.

### Why this is exciting

Circuits built from raw neurons are often messy because neurons are polysemantic.
Circuits built from sparse features can be much more semantically meaningful.
They may track entities,
syntax cues,
task states,
or other coherent structures.

### Attribution between features

A common question is:
which earlier features contribute to a later feature?
You can study this with attribution methods,
patching,
or linear approximations of how decoder directions interact with the base model.

### Logit effects again

Some features have especially strong direct effects on output tokens.
If a feature consistently boosts certain logits,
that makes it a promising target for circuit-level study.

### A conceptual pipeline

```text
raw model activations
    -> train SAE
    -> identify interpretable features
    -> measure feature-feature influence
    -> connect features to logits / behavior
    -> propose a circuit hypothesis
    -> test with ablation or patching
```

### Mermaid sketch

```mermaid
flowchart LR
    A[Layer N SAE features] --> B[Attribution / patching]
    B --> C[Layer N+1 SAE features]
    C --> D[More feature interactions]
    D --> E[Logit effects]
    E --> F[Behavior]
```

### Why Chapter 8 follows naturally

Chapter 8 will build on exactly this idea.
Once you have feature dictionaries,
you can stop asking only “what features exist?” and start asking “how do they compose into circuits?”
That is the bridge from representation to mechanism.

---

## 6.10 Tooling: SAELens and Neuronpedia

### SAELens

**SAELens** is a library designed for training,
loading,
and analyzing sparse autoencoders on transformer activations.
Conceptually,
it gives you:

- training infrastructure,
- pretrained SAE support,
- activation collection utilities,
- hooks into transformer models,
- feature analysis tools.

### Why it matters

Training a serious SAE from scratch is nontrivial.
SAELens lowers the practical barrier,
so researchers and students can work with real feature dictionaries rather than only toy examples.

### Neuronpedia

**Neuronpedia** is a web-based interface for exploring learned features,
including SAE features.
It is especially useful for browsing:

- top-activating examples,
- feature labels,
- logit effects,
- and cross-references across models and layers.

### Why dashboards help learning

A raw tensor of 100,000 features is not educational.
A dashboard that shows examples,
activations,
and summaries makes the feature space legible.
That is why Neuronpedia became such an important part of the ecosystem.

### Conceptual use without heavy compute

Even if you are not training giant SAEs yourself,
you can still learn a lot by:

- browsing existing feature dashboards,
- comparing clean and messy features,
- noticing repeated motifs,
- tracing how certain kinds of features appear across layers.

### What to look for

When exploring tools like Neuronpedia,
ask:

- Is this feature coherent?
- Is it broad or narrow?
- Does it seem lexical,
  semantic,
  structural,
  or task-related?
- Does it have clear logit effects?
- Could it participate in a larger circuit?

### A healthy attitude toward tooling

Tools can make features visible,
but they do not replace scientific judgment.
The dashboard is the start of the investigation,
not the end.

---

## Exercises

### Exercise 6.1 — Read the SAE equations 🟢

In your own words,
explain what each term does in:

$$
z = \operatorname{ReLU}(W_e(x - b_{pre}) + b_{enc}),\quad \hat{x} = W_d z + b_{pre}
$$

<details><summary>Solution</summary>
The encoder transforms the centered activation into latent pre-activations,
then ReLU keeps only positive feature strengths.
The decoder turns the sparse latent code back into an activation reconstruction.
The bias $b_{pre}$ recenters the data so the model can focus on meaningful deviations rather than constant offsets.
</details>

### Exercise 6.2 — Compute L1 and L0 🟢

Let

$$
z = [0, 1.2, 0, 0.7, 3.1, 0]
$$

Compute $\|z\|_1$ and $\|z\|_0$.

<details><summary>Solution</summary>
$$
\|z\|_1 = 1.2 + 0.7 + 3.1 = 5.0
$$

$$
\|z\|_0 = 3
$$
There are three active features and total active magnitude 5.0.
</details>

### Exercise 6.3 — Why unit-norm decoder columns? 🟢

Explain the scaling problem that can happen without decoder normalization.

<details><summary>Solution</summary>
Without normalization,
the model can scale decoder columns up and latent activations down,
keeping reconstruction similar while changing the apparent sparsity cost.
That makes comparisons unstable and can let the model cheat the intended trade-off.
Unit-norm decoder columns make latent magnitudes more meaningful.
</details>

### Exercise 6.4 — Overcomplete but sparse 🟢

Why can an SAE with $d_{hidden} > d_{model}$ still be more interpretable than the original activations?

<details><summary>Solution</summary>
Because interpretability comes from sparse use of a richer dictionary,
not from having fewer coordinates.
The overcomplete latent space offers many candidate feature directions,
while sparsity ensures each input activates only a few of them.
This can produce a cleaner basis than the original dense coordinate system.
</details>

### Exercise 6.5 — Identify the trade-off 🟢

Describe what happens when $\lambda$ in the SAE loss is too small,
and what happens when it is too large.

<details><summary>Solution</summary>
If $\lambda$ is too small,
latents become dense and reconstruction is good but interpretability suffers.
If $\lambda$ is too large,
the code becomes very sparse but reconstruction worsens and important information may be lost.
The useful regime balances both goals.
</details>

### Exercise 6.6 — Train a toy SAE on synthetic data 🟡

Generate sparse synthetic vectors from a known feature dictionary.
Train a small SAE to reconstruct them.
Measure reconstruction error and average L0.

<details><summary>Solution</summary>
A strong solution creates synthetic examples from a sparse combination of known basis vectors,
then trains an SAE and checks whether the learned decoder columns approximately recover the underlying directions.
The main lesson is to see the reconstruction-sparsity trade-off in a controlled setting.
</details>

### Exercise 6.7 — Inspect top-activating examples 🟡

For several learned toy features,
list the examples that activate them most.
Can you assign coherent labels?
Which features remain ambiguous?

<details><summary>Solution</summary>
Good answers notice that some features map cleanly onto one pattern,
while others still mix related structure or appear underdefined.
This mirrors real SAE work:
interpretability improves,
but not every latent becomes perfectly monosemantic.
</details>

### Exercise 6.8 — Compare several values of lambda 🟡

Train the same SAE with at least three different values of $\lambda$.
Summarize how reconstruction,
L0,
and dead-feature count change.

<details><summary>Solution</summary>
As $\lambda$ increases,
L0 typically falls,
reconstruction usually worsens,
and the risk of dead features can rise.
The best operating point is often a compromise where reconstruction remains good but sparsity is still strong enough to yield interpretable features.
</details>

### Exercise 6.9 — Implement simple resampling 🟡

Mark features that rarely activate as dead.
Reinitialize them using high-loss residual examples.
Does this improve reconstruction or feature diversity?

<details><summary>Solution</summary>
A reasonable implementation detects low-frequency features,
selects poorly reconstructed examples,
and uses their residuals to seed replacement decoder directions.
Improvement is usually seen in either reconstruction,
latent utilization,
or the diversity of learned features,
though effects depend on the training regime.
</details>

### Exercise 6.10 — Compare a standard SAE and TopK SAE 🟡

Train two toy models,
one with L1 sparsity and one with a TopK constraint.
Compare reconstruction and sparsity behavior.

<details><summary>Solution</summary>
The TopK version enforces a fixed sparsity budget directly,
which can yield stronger control over L0.
The standard L1 version is simpler and smoother to optimize but may need careful tuning to reach a comparable active-feature count.
The interesting part is not declaring a winner,
but understanding the shape of the trade-off.
</details>

### Exercise 6.11 — Evaluate on held-out activations 🔴

Train an SAE on one activation dataset and test it on a held-out dataset from the same model.
How well do reconstruction quality and interpreted features transfer?

<details><summary>Solution</summary>
A strong answer compares train and held-out reconstruction,
notes whether feature labels remain coherent,
and checks whether sparsity metrics stay stable.
Poor transfer suggests overfitting to activation distribution quirks rather than learning robust features.
</details>

### Exercise 6.12 — Compare variants 🔴

Implement or study at least two SAE variants such as Gated SAE,
JumpReLU SAE,
or TopK SAE.
Which one gives the best balance of sparsity,
reconstruction,
and interpretability in your setting?

<details><summary>Solution</summary>
There is no single correct winner.
A good solution explains the comparison criteria,
reports multiple metrics,
and discusses why one variant may work better for the chosen data or sparsity target.
The main goal is learning how architectural choices change feature quality.
</details>

### Exercise 6.13 — From features to circuits 🔴

Choose one interpretable feature and ask what downstream behavior it influences.
Use ablation,
patching,
or logit analysis to build a small circuit hypothesis.

<details><summary>Solution</summary>
A strong answer links the chosen feature to a measurable downstream effect,
such as promoting a token family,
changing a classification,
or activating later related features.
Even a small feature-to-logit or feature-to-feature story is a real step from representation analysis to circuit analysis.
</details>

---

## Chapter summary

Sparse autoencoders are one of the most important practical tools in modern mechanistic interpretability.
They are motivated directly by superposition:
if neurons are polysemantic because many features share limited dimensions,
then we should try to learn a richer,
sparser basis where those features appear more cleanly.

The SAE architecture does exactly that by combining:

- an overcomplete latent space,
- a sparse activation rule,
- a decoder whose columns serve as feature directions,
- and a loss that balances reconstruction against sparsity.

From there,
all the real work begins:
training carefully,
handling dead features,
interpreting learned latents,
comparing variants,
and finally building feature-level circuit hypotheses.

If Chapter 5 taught you why the neuron basis is often the wrong basis,
Chapter 6 teaches you one of the field's best tools for finding a better one.
