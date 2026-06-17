# Chapter 5: Superposition and Toy Models

> Cross-links:
> [Chapter 4: Function Vectors and Steering](04_function_vectors_and_steering.md) ·
> [Chapter 6: Sparse Autoencoders](06_sparse_autoencoders.md) ·
> [Chapter 8: Attribution & SAE Circuits](08_attribution_and_sae_circuits.md) ·
> [Glossary](../GLOSSARY.md)

## Big picture

This chapter is about one of the most important mindset shifts in mechanistic interpretability:
**features are not the same thing as neurons**.

At first,
that may sound like a technical subtlety.
It is not.
It changes almost everything.

Many beginners imagine a neat world where:

- one neuron means “dog”,
- another means “car”,
- another means “French”,
- another means “danger”.

Sometimes reality is a little like that.
But very often,
real models are much messier.
A single neuron can respond to several seemingly unrelated things.
That phenomenon is called **polysemanticity**.

Why would a model do that?
Why not just use one neuron per feature?

Anthropic's **Toy Models of Superposition** gives a compelling answer.
If a model wants to represent more useful features than it has available dimensions,
it can pack multiple features into overlapping directions.
This is called **superposition**.

Superposition makes models efficient.
It also makes them hard to interpret.

This chapter will go slowly.
We will start with the feature problem.
Then we will build the linear representation view.
Then we will see why feature crowding naturally leads to superposition.
Then we will study the toy model in detail,
including the famous polygon geometries and phase diagrams.
Finally,
we will connect the story to sparse autoencoders,
which are one of the main tools for undoing superposition in practice.

## Learning goals

By the end of this chapter,
you should be able to:

- explain why polysemantic neurons are a problem for interpretability,
- define a feature as a direction rather than a neuron,
- explain the superposition hypothesis in intuitive terms,
- derive the toy-model objective and understand its ingredients,
- interpret polygon and antipodal geometries,
- reason about sparsity and importance trade-offs,
- explain why dictionary learning and SAEs are natural next steps.

---

## 5.1 The Feature Problem

### What is a feature?

A **feature** is a meaningful property of the input that the model cares about.
That sounds abstract,
so let us make it concrete.

Features could include things like:

- “this image contains a dog,”
- “this token is inside quotation marks,”
- “this sentence is in French,”
- “this board square contains a black piece,”
- “this text mentions a year,”
- “this next move likely closes a bracket.”

A feature is not necessarily human-language-like.
It might be a weird internal computation we would never have named on our own.
But the big idea is that features are the useful latent variables the model uses.

### Why interpretability wants features

Interpretability is easier when the units we inspect line up with meaningful features.
If one unit tracks one coherent property,
we can build stories about what the model is doing.

But this immediately raises a question:
what counts as a “unit”?
Is it a neuron?
A direction?
A head output?
A circuit?

The superposition story begins when neurons stop being clean units.

### The polysemanticity puzzle

A **polysemantic** neuron is a neuron that responds to multiple unrelated things.
For example,
image-model neurons have been reported that respond to both dog faces and car fronts,
or to curves in one context and text in another.

At first glance,
that feels wrong.
How can one neuron mean two different things?

The answer is that it often does not “mean” either thing by itself.
It is just one coordinate axis in a basis the model happened to use.
The actual features may live in overlapping directions that cut across many neurons.

### Why this is a problem

Suppose you inspect neuron 417 and it fires for:

- golden retrievers,
- car grilles,
- some kinds of fur texture,
- and maybe a few circular patterns.

What should you conclude?

If you assume neurons are the right basis,
you may conclude the model is bizarre or inscrutable.
But if the model is using superposition,
a different conclusion becomes possible:

- the neuron basis is not privileged,
- multiple features are sharing the same dimensions,
- the neuron's strange selectivity is a projection of several cleaner latent features.

### Real-model examples

A classic kind of evidence comes from vision models such as InceptionV1,
where some neurons appear to respond to multiple semantically distinct objects or textures.
In language models,
researchers often find MLP neurons that fire on mixtures of punctuation,
syntax,
entity types,
and stylistic cues.

These examples motivated a central puzzle:

> Are models actually messy inside,
or are we looking in the wrong basis?

### Neuron basis vs feature basis

Here is the key distinction.

A **basis** is a set of directions used to describe a vector space.
In $\mathbb{R}^d$,
there are infinitely many possible bases.
The standard coordinate axes are only one choice.

So if we observe a neuron basis that looks polysemantic,
it may be because the true useful features are sparse in some other basis.
This is exactly the lens that later motivates sparse autoencoders.

### Tiny analogy: RGB and rotated coordinates

Imagine colors represented in standard RGB coordinates.
A direction like “yellowish” is not one coordinate.
It is a combination of red and green.
If you only look at the red coordinate,
you might think yellow and red are entangled.
But in a rotated basis,
“yellowish” could be one cleaner direction.

This analogy is imperfect,
but it captures the idea that interpretability depends on basis choice.

### Why the feature problem matters so much

If features are not aligned with neurons,
then a huge amount of naive interpretability work becomes less reliable.

For example,
statements like:

- “this neuron is the deception neuron,”
- “that neuron is the cat neuron,”
- “we found the honesty neuron,”

should be treated very cautiously.
Sometimes they are approximately useful.
But often they hide a basis mismatch.

### A better question

Instead of asking,
“What does this neuron mean?”
we should often ask,
“What directions or sparse features best explain the computation?”

That question leads directly to superposition.

---

## 5.2 Linear Representations

### The linear representation hypothesis

A major working hypothesis in mechanistic interpretability is that many useful features are represented **linearly**.
That means a feature can often be read out by taking a dot product with a direction.

If $x \in \mathbb{R}^d$ is an activation vector,
and $\vec{f} \in \mathbb{R}^d$ is a feature direction,
then the model can “measure” the feature using:

$$
x \cdot \vec{f}
$$

If that value is high,
the feature is present strongly.
If it is near zero or negative,
the feature may be weak or absent.

### Why linearity is attractive

Linearity is attractive for at least three reasons.

1. It is mathematically simple.
2. It fits many observed interventions and probes.
3. Transformers themselves are built from lots of linear maps plus pointwise nonlinearities.

This does not mean everything is globally linear.
It means that local linear features can still be a powerful explanatory tool.

### Features as directions

The phrase “feature is a direction” matters.
A direction is not tied to one neuron.
It can spread across many coordinates.

For example,
in $\mathbb{R}^3$,
the direction

$$
\vec{f} = \frac{1}{\sqrt{2}}[1,1,0]
$$

is not the same as the first neuron or the second neuron.
It uses both.
If the model reads out this direction,
then looking at either neuron alone gives only a partial picture.

### Worked numeric example

Let

$$
x = [3,1,2],\quad \vec{f} = [2,-1,1]
$$

Then the feature score is:

$$
x \cdot \vec{f} = 3\cdot2 + 1\cdot(-1) + 2\cdot1 = 6 - 1 + 2 = 7
$$

If another activation is

$$
y = [0,2,1]
$$

then:

$$
y \cdot \vec{f} = 0 - 2 + 1 = -1
$$

So $x$ contains much more of this feature direction than $y$ does.

### Evidence from probes

Linear probes often work surprisingly well.
A **linear probe** is a linear model trained on frozen activations to predict some label.
If a probe can recover grammatical number,
board state,
or sentiment from an activation,
that is evidence that the relevant information is linearly accessible.

Now,
probing does not prove the model uses that information causally.
But it does suggest that linear directions are meaningful objects in representation space.

### Evidence from known mechanisms

Some mechanistically understood circuits also support the linear view.
For example,
attention heads write vectors into the residual stream,
and later components read from that stream via linear projections.
This makes it natural to think of features as directions that are written,
combined,
and read out linearly.

### Residual stream reading as inner products

Suppose the residual stream at one position is $r$.
A downstream neuron or head may apply a linear map and then a nonlinearity.
Before the nonlinearity,
there is a dot-product-like operation with certain weight directions.
That means the downstream component is effectively asking:

- how much of direction A is present?
- how much of direction B is present?
- do these exceed useful thresholds?

This is one reason the residual stream is often described as a shared feature space.

### Jargon check: inner product

The **inner product** is just another name for dot product in ordinary Euclidean space.
For vectors $a$ and $b$,
it is:

$$
a \cdot b = \sum_i a_i b_i
$$

Geometrically,
it measures alignment.
Two vectors pointing in similar directions have a large positive inner product.
Orthogonal vectors,
meaning perpendicular directions,
have inner product zero.

### Why linear features can still interfere

If features were all orthogonal,
life would be easy.
The model could store each one cleanly with no overlap.
But real models often need more useful features than they have dimensions.
That is where interference begins.

Suppose two feature directions are nearly aligned.
Then a neuron or readout sensitive to one may partially respond to the other.
This is the seed of polysemanticity.

### The coming tension

So far,
we have two claims:

1. features are often linear directions,
2. there may be many more useful features than dimensions.

If both are true,
then the model must either:

- give up on many features,
- allocate them inefficiently,
or
- pack them together.

The superposition hypothesis says it often chooses the third option.

---

## 5.3 Superposition: More Features Than Dimensions

### The core tension

Imagine you have $m$ neurons,
which means $m$ scalar dimensions,
but the world contains $n$ useful features with $n > m$.
How can the model represent them all?

A simple answer would be:
it cannot.
It must choose only $m$.

But that answer is too pessimistic,
because the model may not need to represent all features simultaneously and independently.
If only a few features are active at once,
the model can overlap them.

### Superposition in one sentence

**Superposition** is the strategy of representing multiple features in overlapping directions within a smaller-dimensional space.

### Why sparsity saves the day

Suppose the model has 100 useful features,
but on any given input only 5 are active.
That is a **sparse** situation.
Sparsity means most features are zero or near-zero most of the time.

If features rarely co-occur,
then overlap causes less trouble.
Two features can share dimensions as long as they are not often needed at the same time.

This is the key intuition behind the Anthropic toy model.

### Analogy: roommates sharing a room

Think of dimensions as rooms and features as people.
If every person needs a private room at all times,
you need as many rooms as people.
But if most people are out most of the day,
several can share the same room on different schedules.

Superposition is like schedule-based room sharing.
It is efficient,
but conflicts happen when too many roommates show up at once.
Those conflicts are interference.

### Interference in math language

Suppose feature vectors $f_1$ and $f_2$ are not orthogonal.
Then:

$$
f_1 \cdot f_2 \neq 0
$$

If the input contains feature 1,
a readout for feature 2 may partly activate too.
That is interference.

If features are sparse,
then the model may tolerate this interference because the cost is low on average.

### Why not just use orthogonal features?

Because you only get at most $m$ mutually orthogonal directions in $\mathbb{R}^m$.
If $n > m$,
you cannot make all $n$ features orthogonal.
That is a geometric fact,
not a training failure.

So if the model wants more than $m$ useful features,
it must make compromises:

- drop some features,
- weaken some features,
- or let them overlap.

### Compressed sensing analogy

This is related in spirit to **compressed sensing**,
a field studying how sparse signals can be recovered from surprisingly few measurements.
The magic there is not that information is free.
The magic is that sparsity changes what is possible.

Similarly,
when model features are sparse,
a network can pack more of them into limited dimensions than a naive one-feature-per-neuron picture would suggest.

### Error-correcting-code analogy

Another loose analogy is error-correcting codes.
Good codes arrange information geometrically so that even when signals overlap or get corrupted,
they remain recoverable.

The toy-model paper draws on this geometric style of thinking.
The point is not that neural nets literally implement classical coding theory,
but that geometry and interference can be managed systematically,
not only chaotically.

### A tiny numeric intuition

Imagine two sparse binary features,
$A$ and $B$,
sharing one neuron.
If only one is usually active at a time,
the neuron's sign or magnitude might still let downstream components tell them apart most of the time.
If both are active together often,
confusion grows.

So the viability of superposition depends heavily on co-occurrence statistics.
That is why sparsity is central,
not a side note.

### The trade-off

Superposition creates a trade-off:

- **benefit**: represent more features,
- **cost**: feature interference.

The model optimizes that trade-off based on which features matter,
how often they appear,
and how much error each one can tolerate.

This already hints at the phase diagrams we will see later.

---

## 5.4 The Toy Model Setup

### Why use a toy model?

Real transformers are huge,
deep,
and hard to reason about analytically.
A toy model strips away most of that complexity so we can study one question clearly:

> When there are more features than dimensions,
what geometry does a trained model learn?

### The core architecture

Anthropic studies a simple model of the form:

$$
\hat{x} = \operatorname{ReLU}(W^T W x + b)
$$

where:

- $x \in \mathbb{R}^n$ is the feature vector,
- $W \in \mathbb{R}^{m \times n}$ maps features into a smaller $m$-dimensional neuron space,
- $W^T$ maps back up,
- $b \in \mathbb{R}^n$ is a bias,
- $\hat{x}$ is the reconstruction.

The important regime is $n > m$.
There are more features than neurons.

### What the matrices mean intuitively

You can think of $W$ as packing features down into neuron space.
Then $W^T$ tries to unpack them back into feature space.
This is why people often connect the model to the intuition of a sparse linear autoencoder.

```text
n features --pack with W--> m neurons --unpack with W^T--> n reconstructed features
```

### Why ReLU appears

The **ReLU** function,
short for rectified linear unit,
is:

$$
\operatorname{ReLU}(z) = \max(0,z)
$$

applied coordinate-wise.
It prevents negative reconstructed feature values.
That is useful when features are modeled as nonnegative magnitudes or presences.

### The loss function

The reconstruction loss is written as:

$$
\mathcal{L} = \sum_i I_i (x_i - \hat{x}_i)^2
$$

where:

- $x_i$ is the true magnitude of feature $i$,
- $\hat{x}_i$ is the reconstructed magnitude,
- $I_i$ is the **importance weight** for feature $i$.

Importance weights let some features matter more than others.
That is crucial,
because real models do not value every feature equally.

### Jargon check: reconstruction loss

A **reconstruction loss** measures how well a model rebuilds its input.
If reconstruction is perfect,
loss is zero.
If the model misses important features,
loss increases.

### Sparsity parameter

The toy model also controls **sparsity**,
often denoted here by $S$.
A simple interpretation is:

- with probability $S$,
a feature is zero,
- with probability $1-S$,
it is active.

So a higher $S$ means more sparsity.
The feature is absent more often.

### Why both importance and sparsity matter

These two knobs create the essential trade-offs.

- If a feature is very important,
the model may dedicate cleaner representation to it.
- If a feature is very sparse,
it can tolerate more overlap with others.

Together,
importance and sparsity determine whether a feature gets its own privileged direction or joins the crowded superposition party.

### A simple low-dimensional example

Take $n=2$ features and $m=1$ neuron.
That means two features must share one scalar channel.
There is no way to make them orthogonal,
because one dimension can only point in two directions: positive and negative along the line.

Already,
this tiny case reveals competition.
The model must decide:

- represent feature 1 well,
- represent feature 2 well,
- or compromise.

### Worked shape example

Suppose:

$$
W = \begin{bmatrix} 1 & 1 \end{bmatrix}
$$

Then both features map to the same neuron.
If the input is:

$$
x = [1,0]
$$

then neuron activation is:

$$
Wx = 1
$$

If the input is:

$$
x = [0,1]
$$

then neuron activation is also:

$$
Wx = 1
$$

So the packed representation cannot tell those two cases apart.
That is maximal interference.

Now imagine instead:

$$
W = \begin{bmatrix} 1 & -1 \end{bmatrix}
$$

Then feature 1 and feature 2 are antipodal.
If they rarely co-occur,
that can be surprisingly useful:

- $[1,0]$ maps to $+1$,
- $[0,1]$ maps to $-1$.

One neuron now carries two features using opposite signs.
This is our first taste of feature geometry.

### Why the model is elegant

The toy model is small enough that geometry becomes visible.
Instead of drowning in millions of parameters,
we can literally plot feature vectors and ask:

- Are they orthogonal?
- Are they opposite?
- Do they form polygons?
- Which features get privileged axes?

That visibility is what makes the paper so powerful educationally.

---

## 5.5 What the Toy Model Learns

### Case 1: two features, one neuron

Start with the smallest interesting case:

- $n = 2$ features,
- $m = 1$ neuron.

Two features are competing for one dimension.
What happens?

If both features are equally important and not very sparse,
the model struggles.
It cannot represent both independently.
One common solution is to choose a compromise direction,
accepting interference.

If one feature is much more important,
the model may devote the neuron mostly to that feature.
The other feature is neglected.

If both are sparse,
then sharing becomes more viable.

### Competition intuition

Picture one neuron as a narrow hallway.
Two features want to pass through it.
If they often arrive together,
there is a traffic jam.
If they arrive at different times,
sharing the hallway is efficient.

That is why sparsity changes everything.

### When superposition appears

Superposition tends to appear when:

- there are more features than dimensions,
- features are sparse enough,
- and some features are not important enough to deserve private dimensions.

Then the model decides,
in effect,
that mild interference is cheaper than discarding useful features.

### The geometry becomes visible

In richer cases,
such as 5 features in 2 dimensions,
the model often arranges feature directions in beautiful regular patterns.
The famous one is a pentagon-like arrangement.

Why a pentagon?
Because the model wants to spread features out as evenly as possible given limited space.
Regular polygons maximize angular separation under symmetry constraints.
That reduces pairwise interference.

### ASCII sketch of 5 features in 2D

```text
           f2
        /      \
     f1          f3
      \          /
        f5 ---- f4
```

This picture is only symbolic,
but the point is that no single feature gets its own axis.
They share the plane in a balanced way.

### Phase diagrams

A **phase diagram** is a plot showing qualitatively different regimes as you vary parameters.
In this setting,
the parameters are often importance and sparsity.

Different regions correspond to behaviors like:

- monosemantic representation,
- superposition,
- partial suppression of low-importance features,
- or more exotic mixed arrangements.

The beauty of the phase diagram is that it turns a vague story into a map.

### Worked qualitative scenario

Suppose we have 10 features and 3 neurons.
Imagine three types of features:

- very important and frequent,
- medium importance and sparse,
- low importance and sparse.

A plausible learned solution is:

- important frequent features get near-private directions,
- medium sparse features share via superposition,
- lowest-importance features may be weakly represented or nearly dropped.

This is already a nice mental model for real networks:
not all features are treated equally.

### Why regularity emerges

Regular polygons are not magic.
They emerge because the model is solving a packing problem.
It wants to keep feature directions separated,
but only has limited dimensions.
Under symmetry,
even spacing is optimal or near-optimal.

This is exactly the kind of insight toy models can reveal:
geometry is not decoration.
Geometry is the solution.

### Interference as angle

If two unit feature vectors $u$ and $v$ have angle $\theta$,
then:

$$
u \cdot v = \cos(\theta)
$$

Large angles mean smaller dot products,
which means less interference.
So the model wants large pairwise angles,
subject to dimensional constraints.

In 2D,
you cannot make many vectors all mutually orthogonal.
But you can distribute them evenly around the circle.
That is why pentagons,
hexagons,
and related structures show up.

### Why this changes interpretability practice

If a model naturally prefers polygonal superposition geometries,
then polysemantic neurons are not an accidental annoyance.
They are exactly what we should expect from efficient feature packing.

That is a big shift.
It tells us not to fight the symptom,
but to understand the geometry causing it.

---

## 5.6 Feature Geometry

### Geometry is the heart of the story

Superposition is not just “features overlap somehow.”
It is a geometric claim.
Features arrange themselves in space to balance representational capacity against interference.

Once you see that,
many strange phenomena start to look much more structured.

### Antipodal pairs

An **antipodal pair** means two features share a one-dimensional subspace with opposite signs.
If one feature is vector $v$,
the other is approximately $-v$.

That lets one neuron carry two sparse features:

- positive activation means feature A,
- negative activation means feature B.

This works best when A and B rarely co-occur.

### Worked 1D example

Suppose feature A is represented by $+1$ and feature B by $-1$ on the same neuron.
Then:

- input with only A gives neuron value $+1$,
- input with only B gives neuron value $-1$,
- input with neither gives $0$,
- input with both gives $0$ if they cancel.

That last case is interference.
But if co-occurrence is rare,
the representation is still valuable on average.

### Regular polygons in 2D

If there are several equally important sparse features in 2D,
a natural arrangement is to place them at equally spaced angles around the circle.
That yields regular polygons:

- triangle for 3 features,
- square-like or antipodal structures for 4,
- pentagon for 5,
- hexagon for 6,
and so on.

### Mermaid sketch

```mermaid
graph TD
    O((origin)) --- A[f1]
    O --- B[f2]
    O --- C[f3]
    O --- D[f4]
    O --- E[f5]
```

Mentally,
place those spokes evenly around a circle.
Equal spacing reduces average interference.

### Why equal spacing helps

If vectors bunch together,
they interfere strongly.
If they spread apart,
each feature becomes easier to distinguish.
Given symmetry and equal importance,
regular spacing is the fairest compromise.

### Uniform superposition

In some regimes,
features are arranged in highly symmetric patterns sometimes described using objects like antiprisms or uniform line packings.
The exact vocabulary matters less than the intuition:

the model is solving a constrained geometric packing problem.

### Energy minimization intuition

A useful mental model is **energy minimization**.
Pretend each feature direction repels the others.
The model wants to place them so that they are as separated as possible,
while still fitting within the available dimensions and respecting importance differences.

This is not the literal training objective,
but it is a good intuition for why symmetric solutions emerge.

### When symmetry breaks

If features differ in importance,
symmetry breaks.
Important features may claim cleaner,
more axis-like directions,
while low-importance sparse features get pushed into shared superposition arrangements.

This gives a mixed geometry:

- a few privileged basis directions,
- a crowded cloud of shared features around them.

### Privileged axes

A **privileged basis** is a basis direction that becomes especially aligned with one important feature.
If a feature matters enough,
the model effectively says,
“This one deserves its own almost-private coordinate.”

This is part of why some neurons are interpretable.
Interpretability at the neuron level is not impossible.
It is just not guaranteed.

### A 2D thought experiment

Suppose feature 1 is extremely important,
while features 2 through 5 are less important and sparse.
A plausible geometry is:

- feature 1 aligns closely with the x-axis,
- features 2–5 arrange themselves in the remaining angular space,
possibly leaning on both x and y but trying not to disturb feature 1 too much.

This picture helps explain why real networks often have a mix of clean and messy neurons.

### Geometry explains polysemanticity

If features live in rotated or overlapping directions,
then each standard-basis neuron is just a slice through that geometry.
A single neuron can therefore respond to several features,
not because the model is confused,
but because multiple feature vectors project onto that coordinate.

That sentence is worth rereading.
It is the bridge from geometry to observed polysemantic neurons.

---

## 5.7 Importance and Sparsity Trade-offs

### The two master knobs

The toy model highlights two master knobs:

- **importance**: how costly it is to reconstruct a feature badly,
- **sparsity**: how often the feature is absent.

These jointly determine representational strategy.

### High importance, low sparsity

If a feature is important and appears often,
interference hurts a lot.
The model is pressured to represent it cleanly.
This pushes toward monosemantic or nearly monosemantic encoding.

### Low importance, high sparsity

If a feature is less important and rarely appears,
then the model can afford overlap.
Interference is rare and reconstruction mistakes matter less.
This is prime territory for superposition.

### The phase diagram intuition

Imagine a 2D plane:

- x-axis = sparsity,
- y-axis = importance.

Different regions of the plane favor different encoding regimes.

```text
high importance
^
|  private / privileged features
|  -----------------------------
|  mixed regime
|  -----------------------------
|  dense superposition or weak features
+-------------------------------> high sparsity
```

This diagram is only conceptual,
but it captures the trade-off.

### Worked verbal example

Suppose feature A is “capital letter after period” in a language model.
That may be fairly common and quite useful.
Suppose feature B is “string looks like a base64 fragment.”
That may be rarer.
A model might devote cleaner resources to A than to B,
while still representing B in shared superposition because B is occasionally useful.

### Why privileged neurons appear at all

Superposition does not imply every neuron is hopelessly polysemantic.
If some features matter enough,
training pressure can align individual neurons or directions with them.

This is important.
The superposition story predicts a **spectrum**,
not an all-or-nothing world.

### Uniform importance regime

If many features have similar importance and similar sparsity,
symmetric superposition becomes natural.
No feature has a special claim to a private axis,
so the model spreads them out as evenly as possible.

This is where polygon-like arrangements are especially likely.

### High-importance outliers

If one or two features are much more important,
they act like bullies in the geometry.
They carve out privileged directions.
The lower-importance features must then organize around them.

This mixed-regime picture is surprisingly realistic for actual neural networks.
Some features dominate.
Many others adapt around them.

### Sparsity as permission to overlap

A memorable sentence is:

> Sparsity gives the model permission to overlap features.

Why?
Because overlap only hurts when overlapping features are needed simultaneously.
If simultaneous activation is rare,
overlap is cheap.

### Interference budget

You can think of the model as having an interference budget.
Important,
frequent features use up the budget quickly.
Rare,
low-stakes features can be packed more aggressively.

Again,
this is intuition,
not a literal variable in the training loop.
But it helps explain the qualitative results.

### Why this matters beyond toy models

Real data is wildly nonuniform.
Some features are common.
Some are rare.
Some are safety-critical.
Some are cosmetic.
So a theory that can express trade-offs between importance and sparsity is much more plausible than one that assumes all features are equal.

---

## 5.8 Polysemanticity Revisited

### The old interpretation

Before the superposition lens,
polysemantic neurons could look like a sign of failure or inscrutability.
Why would a trained model mix dogs and car fronts,
or punctuation and entities,
in the same neuron?

### The new interpretation

Superposition offers a cleaner answer:

- the neuron basis is not the feature basis,
- several sparse features are packed into overlapping directions,
- a neuron responds to whichever of those directions project onto it.

So polysemanticity is not necessarily weird.
It may be the expected shadow cast by a compressed feature geometry.

### A little linear algebra picture

Suppose the true features are directions $f_1, f_2, f_3$.
Neuron 7 is just one coordinate axis $e_7$.
The activation of neuron 7 is:

$$
e_7 \cdot x
$$

If the activation vector $x$ is composed of several active features,
then neuron 7 measures the sum of their projections onto $e_7$.
That can make it look like neuron 7 “means” many things.
But really,
it is just a mixed projection.

### Why neuron-level analysis often fails

If you search for meaning neuron by neuron,
you are assuming the neuron basis is privileged.
In superposition regimes,
that assumption breaks.
You may find:

- weakly interpretable neurons,
- context-dependent firing,
- mixtures of unrelated concepts,
- unstable explanations.

This does not mean the model has no structure.
It means the structure is rotated and compressed.

### What success would look like instead

A better goal is to recover a sparse feature basis where:

- each feature activates on a more coherent set of examples,
- fewer unrelated triggers are mixed together,
- the geometry makes sense across many inputs.

That is exactly the promise of sparse dictionary learning and sparse autoencoders.

### Polysemanticity is still real

One subtle point:
calling polysemanticity a basis artifact does **not** make it unimportant.
It is still a real obstacle for practical interpretability.
You still have to deal with it.
The point is simply that the right response is not despair,
but a basis change.

### Why some neurons still matter

Even in a superposition world,
individual neurons can still be useful.
Some may align closely with important features.
Others may be causally important because many features flow through them.
So “features not neurons” is a correction,
not a command to ignore neurons forever.

### Summary sentence

Polysemantic neurons are what you should expect when sparse features are packed into a non-privileged basis.

That sentence is the conceptual payoff of the chapter so far.

---

## 5.9 Relationship to Dictionary Learning

### What is dictionary learning?

**Dictionary learning** is the problem of finding a set of basis vectors,
called a dictionary,
so that data points can be reconstructed as sparse combinations of those vectors.

In plain language:
find a vocabulary of reusable building blocks,
with the rule that each example should use only a few blocks at a time.

### Why this matches the superposition story

Superposition says:

- useful features are packed into overlapping directions,
- the neuron basis is not clean,
- sparse latent features may still exist.

Dictionary learning says:

- maybe we can recover those sparse latent features by learning a better basis.

The match is almost perfect.
This is why sparse autoencoders became such a natural tool in mechanistic interpretability.

### Sparse coding intuition

Suppose an activation vector is:

$$
x \approx z_1 d_1 + z_2 d_2 + z_3 d_3
$$

where most coefficients in $z$ are zero.
Then the dictionary vectors $d_i$ are candidate features,
and the sparse code $z$ tells us which features are active.

If the dictionary is good,
the features may be far more interpretable than raw neurons.

### SAE connection preview

A **sparse autoencoder**,
or SAE,
is one way to do dictionary learning.
It learns:

- an encoder that maps dense activations into a sparse latent code,
- a decoder that reconstructs the original activation from that code.

If training succeeds,
the decoder columns can be interpreted as recovered feature directions.

### Why SAEs are not magic

Even SAEs have pitfalls:

- dead features,
- arbitrary splits and merges,
- training instability,
- imperfect reconstruction,
- interpretability that is improved but not perfect.

Still,
the reason they are so promising is clear:
they directly target the basis mismatch created by superposition.

### The key conceptual transition

Chapter 5 gives the reason SAEs should exist.
Chapter 6 will show how they are built and used.

That transition is worth stating explicitly:

> Superposition creates the problem.
> Dictionary learning is the natural attempt at a solution.

---

## 5.10 Implications for Interpretability

### Why this matters

Superposition changes the unit of analysis.
If features are packed into overlapping directions,
then the right objects to study are often:

- feature directions,
- sparse latent variables,
- circuits built from those features,
- and the geometry of their interactions.

That is a very different research style from scanning neurons one by one.

### Features are the right unit

The strongest philosophical lesson of the toy model is:

> Features, not neurons, are often the natural explanatory units.

Neurons are implementation coordinates.
Features are the semantic or computational objects we care about.

### What monosemanticity would mean

A representation is **monosemantic** if each unit corresponds to one coherent feature.
That is easy to interpret,
but hard to achieve naturally when capacity is limited and the world contains many useful features.

So monosemanticity is not the default.
It is a special outcome that may require extra structure,
extra dimensions,
or special learning methods.

### Why monosemanticity is hard

If a model can save dimensions by overlapping sparse features,
training pressure may favor that efficiency.
Unless something strongly pushes toward interpretability,
there is no reason to expect a neat one-feature-per-neuron basis to emerge on its own.

This is the deepest reason superposition matters.
It tells us why interpretability is intrinsically hard,
not just technically underdeveloped.

### How this reframes evidence

When you see a polysemantic neuron,
do not immediately ask,
“why is the model so messy?”
Ask instead,
“what sparse feature arrangement might make this efficient?”

That shift in question is scientifically fruitful.
It turns surprise into geometry.

### From toy models to real models

Toy models do not prove that every neural representation in every transformer works the same way.
But they provide a compelling existence proof and geometric template.
They show that:

- superposition is useful,
- sparse features can coexist with polysemantic neurons,
- regular geometric structures can emerge from simple objectives.

That is enough to guide real-model methods.

### Preview of Chapter 6

In the next chapter,
we will study sparse autoencoders,
which try to recover interpretable feature dictionaries from dense model activations.
If Chapter 5 explains why neurons are not enough,
Chapter 6 explains one of the main ways researchers go beyond neurons.

---

## Exercises

### Exercise 5.1 — Define the core terms 🟢

In your own words,
define:

- feature,
- polysemanticity,
- superposition,
- sparsity.

Then explain how they relate.

<details><summary>Solution</summary>
A feature is a meaningful property the model represents.
Polysemanticity is when one neuron or direction responds to multiple unrelated features.
Superposition is the packing of multiple features into overlapping directions.
Sparsity means only a few features are active at once.
Sparsity makes superposition viable,
and superposition often produces polysemantic neurons when viewed in the neuron basis.
</details>

### Exercise 5.2 — Dot products as feature readouts 🟢

Let

$$
x = [2,1,0],\quad f = [1,-1,2]
$$

Compute $x \cdot f$.
What does a large positive answer mean conceptually?

<details><summary>Solution</summary>
$$
x \cdot f = 2\cdot1 + 1\cdot(-1) + 0\cdot2 = 1
$$
A positive dot product means the activation vector aligns with the feature direction to some degree.
A larger value would mean the feature is more strongly present according to that linear readout.
</details>

### Exercise 5.3 — Why more than m orthogonal features is impossible 🟢

Explain why you cannot have more than $m$ mutually orthogonal nonzero vectors in $\mathbb{R}^m$.
Why is this fact relevant for superposition?

<details><summary>Solution</summary>
In an $m$-dimensional vector space,
a set of mutually orthogonal nonzero vectors is linearly independent,
and there can be at most $m$ linearly independent vectors.
Therefore,
you cannot give more than $m$ features perfectly independent orthogonal directions.
This forces overlap or feature dropping when there are more useful features than dimensions.
</details>

### Exercise 5.4 — Antipodal sharing intuition 🟢

Describe a situation where two features could sensibly share one neuron with opposite signs.
Why does sparsity matter?

<details><summary>Solution</summary>
If two features rarely appear together,
one can use positive activation and the other negative activation on the same neuron.
Sparsity matters because if they co-occur often,
the signals interfere or cancel,
making the representation ambiguous.
</details>

### Exercise 5.5 — Polygon intuition 🟢

Why might 5 equally important sparse features in 2 dimensions arrange roughly like a pentagon instead of clustering together?

<details><summary>Solution</summary>
A pentagon spreads the vectors evenly around the circle,
maximizing angular separation under symmetry.
This reduces average interference better than a clustered arrangement.
The regular geometry is an efficient packing solution.
</details>

### Exercise 5.6 — Implement the toy model 🟡

Implement the toy model

$$
\hat{x} = \operatorname{ReLU}(W^T W x + b)
$$

for a small case such as $n=5, m=2$.
Train it on sparse random features and measure reconstruction loss.

<details><summary>Solution</summary>
A good implementation samples sparse feature vectors,
optimizes $W$ and $b$ with gradient descent,
and tracks reconstruction error over time.
The key observation is not merely that the loss goes down,
but that learned feature directions begin to show structured sharing in the low-dimensional bottleneck.
</details>

### Exercise 5.7 — Vary sparsity 🟡

Train the same toy model under several sparsity levels.
What changes as features become more sparse?

<details><summary>Solution</summary>
As sparsity increases,
superposition becomes more viable.
The model can pack more features into shared dimensions with tolerable interference because simultaneous activations become rarer.
In practice,
you may see more symmetric packed geometries and better use of limited dimensions.
</details>

### Exercise 5.8 — Vary importance 🟡

Give one subset of features much higher importance weights than the rest.
How does the geometry change?

<details><summary>Solution</summary>
Higher-importance features tend to claim cleaner,
more privileged directions.
Lower-importance features adapt around them,
often entering superposition with one another.
This breaks the uniform symmetry seen when all features are equally important.
</details>

### Exercise 5.9 — Plot a phase diagram 🟡

Choose a small grid of sparsity and importance settings.
For each setting,
train the toy model and classify the outcome qualitatively:
private,
mixed,
or superposed.
Summarize your results in a table or heatmap.

<details><summary>Solution</summary>
A strong answer does not need a perfect formal classifier.
A reasonable qualitative rule based on angular separation,
reconstruction behavior,
and whether individual features align closely with unique directions is fine.
The point is to see that the learned regime changes systematically rather than randomly.
</details>

### Exercise 5.10 — Measure interference explicitly 🟡

For a learned set of feature vectors,
compute pairwise dot products.
How can you use these numbers to reason about interference?

<details><summary>Solution</summary>
Large-magnitude pairwise dot products indicate strong alignment or anti-alignment,
which means greater potential interference.
Near-zero dot products indicate more independent directions.
A pairwise similarity matrix is a simple quantitative window into the geometry.
</details>

### Exercise 5.11 — Reproduce pentagon geometry 🔴

Train a 5-feature,
2-neuron toy model in a regime where the paper predicts symmetric superposition.
Plot the learned feature directions and compare them to a regular pentagon.

<details><summary>Solution</summary>
A good solution normalizes the feature vectors,
plots them as rays from the origin,
and checks whether the angles are approximately equally spaced.
Perfect regularity is not required,
but a roughly pentagonal arrangement is strong evidence that the model is solving a packing problem geometrically.
</details>

### Exercise 5.12 — Vary number of features 🔴

Repeat the experiment for 3,
4,
5,
6,
and 7 features in 2 dimensions.
What geometric patterns appear?
Which are stable,
and which are fragile?

<details><summary>Solution</summary>
You should often see a progression from simpler symmetric arrangements to denser angular packings as the number of features grows.
Some counts may produce cleaner regular polygons than others,
while others may show mixed or broken-symmetry solutions depending on optimization details and parameter settings.
</details>

### Exercise 5.13 — Analyze co-occurrence and failure modes 🔴

Construct a dataset where certain features co-occur much more often than others.
How does this change the learned geometry compared with an independent sparse-feature dataset?

<details><summary>Solution</summary>
Frequent co-occurrence makes overlap more costly,
so co-occurring features are less likely to share cleanly via superposition.
The model may separate them more strongly,
compress other less-correlated features instead,
or accept larger reconstruction errors.
This highlights that superposition depends on data statistics,
not only feature count.
</details>

---

## Chapter summary

The main lesson of this chapter is that neural networks often face a capacity problem:
there are more useful features than available dimensions.
When features are sparse,
a network can solve this problem by storing multiple features in overlapping directions.
That strategy is superposition.

Superposition explains why polysemantic neurons are common,
why geometry matters,
and why we should often think in terms of feature directions rather than single coordinates.
The toy model makes this concrete with regular polygon structures,
antipodal pairs,
and phase diagrams governed by sparsity and importance.

This is not just an elegant side story.
It is the foundation for modern feature-learning methods in mechanistic interpretability.
If Chapter 5 gives you the reason the neuron basis is often the wrong basis,
Chapter 6 will give you a practical attempt to find a better one.
