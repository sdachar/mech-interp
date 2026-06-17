# Superposition and Toy Models — Quick Reference

> 📖 Deep dive: [textbook/05_superposition_and_toy_models.md](../textbook/05_superposition_and_toy_models.md) | 💻 Notebook: [notebooks/05_superposition_and_toy_models.ipynb](../notebooks/05_superposition_and_toy_models.ipynb)

## Key Definitions
### Superposition hypothesis
The superposition hypothesis says neural networks often store more
features than they have neurons to dedicate one-per-feature. They solve
this by representing multiple features in overlapping directions. This
makes interpretability harder because one neuron can be polysemantic.

### Toy model setup
A standard toy model trains a tiny network to reconstruct sparse
features under limited representational capacity. By shrinking hidden
dimension while keeping many possible features, you force compression
pressure. The resulting geometry illustrates why overlap is useful.

### Sparsity / importance trade-off
When only a few features are active at once, overlapping codes can work
surprisingly well. The network allocates representational “real estate”
according to feature frequency and importance. Rare or low-value
features can tolerate more interference than common or critical ones.

### Feature geometry
In low-dimensional toy models, optimal feature arrangements can look
like evenly spaced directions on a circle or polygon. The famous
pentagon picture shows how five sparse features can coexist in two
dimensions. Geometry is not a visualization gimmick here; it is the
compression strategy.

### Polysemanticity vs monosemanticity
A monosemantic neuron cleanly corresponds to one feature, while a
polysemantic neuron responds to several unrelated ones. Superposition
predicts polysemantic neurons even when the underlying features
themselves are real and coherent. The object of interest shifts from
neurons to directions and sparse decompositions.

### Why toy models matter
Toy models strip away the messiness of full transformers while
preserving the core optimization pressure. They make the abstract claim
“features can overlap efficiently” concrete and testable. This is why
they are foundational for later SAE work.

## Key Formulas
- Sparse reconstruction setting: $\hat{x} = W_{out}\,f(W_{in}x)$
- Typical loss: $\mathcal{L} = \mathbb{E}[\|x-\hat{x}\|_2^2]$
- Sparse feature prior: only a small subset of latent features is active
  per example
- Interference intuition: overlap cost grows with pairwise dot products
  between feature directions
- Capacity trade-off: more features than neurons implies non-orthogonal
  coding
- Pentagon intuition: five directions packed into $\mathbb{R}^2$ can
  still be decodable when activations are sparse

## The One Diagram That Matters
```text
         f2
      /      \
   f1          f3
    |          |
   f5          f4
      \      /
        (2D space)

Five sparse features share two dimensions by spreading out geometrically.
```


## Quick Pitfalls
- Polysemantic neurons do not imply the underlying features are fake; they
  may simply be overlapping in one basis.
- Toy-model geometry is illustrative, not a claim that real models live in
  literal pentagons.
- Sparsity assumptions matter: without sparse feature activation,
  superposition becomes much less effective.

## TL;DR (5 bullets)
- Superposition says models pack many features into fewer dimensions via
  overlap.
- Sparsity is what makes overlap workable: most features are off most of
  the time.
- Polysemantic neurons can still arise from meaningful underlying
  features.
- Toy models reveal the geometry of efficient feature packing, like the
  pentagon setup.
- This perspective motivates SAEs: recover sparse features from a
  compressed representation.
