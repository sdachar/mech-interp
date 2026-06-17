# Attribution and SAE Circuits — Quick Reference

> 📖 Deep dive: [textbook/08_attribution_and_sae_circuits.md](../textbook/08_attribution_and_sae_circuits.md) | 💻 Notebook: [notebooks/08_attribution_and_sae_circuits.ipynb](../notebooks/08_attribution_and_sae_circuits.ipynb)

## Key Definitions
### Attribution patching
Attribution patching uses local linearization to estimate the effect of
replacing an activation without rerunning a full intervention for every
component. It is a speedup over brute-force activation patching. The
core idea is “effect ≈ gradient times activation difference.”

### Integrated gradients
Integrated gradients improve on raw gradients by integrating along a
path from a baseline activation to the actual activation. This reduces
saturation problems and makes attributions less brittle. It is still an
approximation, but usually a better behaved one.

### SAE feature attribution
Once an SAE decomposes an activation into sparse features, you can
attribute model behavior to individual features instead of dense
residual directions. This gives circuit analysis a more human-scale
vocabulary. The quality of the attribution depends on the quality of the
SAE decomposition.

### Feature circuits
A feature circuit is a graph of interacting interpretable features
across layers, heads, or modules. Rather than saying “head 7.3 matters,”
you try to say “feature A activates feature B, which suppresses token
C.” SAE features make this graph easier to describe.

### Comparison to activation patching
Activation patching is more directly causal because it actually swaps
activations and reruns the model. Attribution patching is faster and
often good enough for ranking hypotheses, but it can fail when effects
are highly nonlinear. The two methods are complements, not substitutes.

### When to trust the result
Trust attribution most when the model is locally linear in the region
you care about, the baseline is sensible, and ranking agrees with true
patching on a sample of components. Trust rises further if attributed
SAE features line up with interpretable behavior and causal tests.
Sanity checks are mandatory.

## Key Formulas
- Attribution patching estimate: $\Delta \mathcal{M} \approx \nabla_a
  \mathcal{M} \cdot (a_{clean} - a_{corr})$
- Integrated gradients: $\mathrm{IG}(a) = (a-a_0) \odot \int_0^1
  \nabla_a \mathcal{M}(a_0 + \alpha(a-a_0))\, d\alpha$
- SAE decomposition: $a \approx \sum_i h_i d_i + b$
- Feature attribution: $\mathrm{Attr}(i) \approx h_i\, (d_i \cdot
  \nabla_a \mathcal{M})$
- Activation patching effect: $\Delta_{patch} = \mathcal{M}(a \leftarrow
  a_{clean}) - \mathcal{M}(a_{corr})$
- Agreement test: compare attribution ranking against measured patching
  ranking

## The One Diagram That Matters
```mermaid
flowchart LR
    A[Corrupted run] --> B[Dense activation a]
    B --> C[SAE -> sparse features h_i]
    C --> D[Gradient / IG attribution]
    D --> E[Rank candidate features]
    E --> F[Validate with true activation patching]
```


## Quick Pitfalls
- Raw gradients can point the right direction locally while badly
  misestimating total causal effect.
- SAE feature attribution inherits SAE errors, so uninterpretable or merged
  features can mislead the circuit story.
- Ranking agreement with true patching on a subset is one of the best
  sanity checks you can run.

## TL;DR (5 bullets)
- Attribution patching is fast because it approximates causal effect
  with gradients.
- Integrated gradients are a more stable variant when plain gradients
  saturate.
- SAEs let you move from dense component attribution to feature-level
  attribution.
- Feature circuits aim to explain behavior as interactions among
  interpretable features.
- Always validate attribution results against some real patching or
  ablation experiments.
