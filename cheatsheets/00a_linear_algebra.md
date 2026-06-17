# Linear Algebra — Quick Reference

> 📖 Deep dive: [00_prerequisites/linear_algebra_refresher.md](../00_prerequisites/linear_algebra_refresher.md) | 💻 Notebook: [notebooks/00a_linear_algebra_refresher.ipynb](../notebooks/00a_linear_algebra_refresher.ipynb)

## Key Definitions
### Vectors
A vector is an ordered list of numbers, but the useful view is
geometric: a point or direction in activation space. In mech interp,
activations, embeddings, and features are all vectors. What matters is
often not a single coordinate, but a direction shared across many
examples.

### Dot product
The dot product measures alignment between two vectors. Large positive
values mean “same direction,” large negative values mean “opposite
direction,” and values near zero mean “mostly orthogonal.” It is the
core readout operation behind similarity, attention scores, and
projections.

### Matrices as maps
A matrix is best thought of as a linear map that transforms one vector
into another. It can rotate, scale, shear, or project; in transformers,
weight matrices rewrite information in the residual stream. The question
is usually “what computation does this map implement?”

### Matrix multiplication
Matrix multiplication composes linear maps. If $A$ maps $x \mapsto y$
and $B$ maps $y \mapsto z$, then $BA$ maps $x \mapsto z$ in one step.
This is why products like $W_E W_Q$ or $W_{OV}$ are so interpretable.

### Projections
A projection isolates the component of a vector along some direction or
subspace. In practice, probing and feature analysis often ask: how much
of activation $x$ lies along direction $u$? Projection answers “how much
signal lives here?”

### Eigenvalues and eigenvectors
An eigenvector is a direction a matrix leaves unchanged except for
scaling; the scaling factor is the eigenvalue. These special directions
reveal stable or amplified computations. They matter whenever repeated
application of a map makes some directions dominate.

### Why directions matter
Individual neurons are basis-dependent, but directions are often basis-
robust. Many concepts are distributed across coordinates, so a feature
is better described as a direction or subspace than as “neuron 417.”
Mechanistic interpretability is often the science of finding the right
directions.

## Key Formulas
- Dot product: $a \cdot b = \sum_i a_i b_i$
- Norm / length: $\|x\| = \sqrt{\sum_i x_i^2}$
- Cosine similarity: $\cos \theta = \dfrac{x \cdot y}{\|x\|\,\|y\|}$
- Matrix-vector map: $y = Ax$, with $A \in \mathbb{R}^{m \times n}$ and
  $x \in \mathbb{R}^n$
- Composition: if $y = Ax$ and $z = By$, then $z = BAx$
- Projection onto unit vector $u$: $\mathrm{proj}_u(x) = (x \cdot u)u$
- Projection coefficient: $x_\parallel = x \cdot u$ when $\|u\|=1$
- Eigenvector relation: $Av = \lambda v$
- Rank-1 outer product: $uv^T$ writes direction $u$ scaled by readout
  along $v$

## The One Diagram That Matters
```text
activation x
    |
    | read along direction v  ->  score = v·x
    v
  [linear map A]
    |
    | write into direction u
    v
output y = Ax

Interpretability move:
find which directions are read, transformed, and written.
```

## TL;DR (5 bullets)
- Treat activations as vectors in a high-dimensional space, not as bags
  of scalar neurons.
- Dot products are the default notion of “feature match” in transformer
  math.
- Matrices are computations: they read some directions and write others.
- Projection is the basic tool for isolating a feature direction inside
  an activation.
- If you understand directions, projections, and matrix composition, the
  rest of mech interp gets much easier.
