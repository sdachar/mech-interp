# Activation Oracles — Quick Reference

> 📖 Deep dive: [textbook/10_activation_oracles.md](../textbook/10_activation_oracles.md) | 💻 Notebook: [notebooks/10_activation_oracles.ipynb](../notebooks/10_activation_oracles.ipynb)

## Key Definitions
### Logit lens
The logit lens projects intermediate residual states through the final
unembedding to ask “what token would this layer predict if we stopped
now?” It is simple, fast, and often surprisingly informative. But
because it ignores layer-specific calibration issues, it can be
misleading.

### Tuned lens
A tuned lens learns layer-specific affine maps so intermediate
activations can be translated into the model’s final-logit space more
faithfully. This corrects some distortions of the raw logit lens. The
result is a cleaner picture of what information is already present at
each depth.

### Future lens / activation oracle
An activation oracle predicts how a current activation will evolve into
future representations or outputs. Instead of only reading “what token
is implied now?”, it asks “what downstream computation is latent here?”
This is useful when features are present but not yet directly legible
through $W_U$.

### Layer-by-layer analysis
Lens methods turn a deep model into a sequence of interpretable
snapshots. You can inspect when a fact first appears, when ambiguity
resolves, or when a circuit sharply changes the prediction. This
temporal view is powerful for localizing computation.

### Applications to circuit discovery
Lenses help prioritize where to patch, probe, or inspect more carefully.
If a prediction becomes clean only after a certain layer, the
responsible circuit likely lies nearby. They are best used as
searchlights, not as standalone causal proofs.

### Key limitation
Any lens is an auxiliary decoder, not the model itself. A good lens
reads what is linearly available through its decoder, which may differ
from what the model will ultimately use. Interpretation improves when
lens findings are cross-checked with patching or intervention.

## Key Formulas
- Raw logit lens at layer $\ell$: $z^{(\ell)} = r^{(\ell)} W_U$
- Tuned lens: $z^{(\ell)} = A^{(\ell)} r^{(\ell)} + b^{(\ell)}$
- Future-state predictor idea: $\hat{r}^{(L)} = F^{(\ell)}(r^{(\ell)})$
- Layerwise KL diagnostic: $D_{KL}(p^{(L)} \| p^{(\ell)})$
- Localization cue: look for layers where target-token logit or
  probability sharply increases
- Circuit workflow: lens first, causal test second

## The One Diagram That Matters
```text
layer 0 --> layer 1 --> layer 2 --> ... --> final logits
   |         |           |
   v         v           v
 lens      lens        lens
   \         |           /
    \-- compare when the target prediction becomes visible --/
```


## Quick Pitfalls
- A sharp lens prediction does not guarantee the model will actually use
  that information later.
- The raw logit lens can look worse than the tuned lens simply because of
  calibration mismatch, not because the feature is absent.
- Lens methods are best for localization and hypothesis generation, then
  patching or ablation should do the causal confirmation.

## TL;DR (5 bullets)
- The logit lens reads intermediate states using the final unembedding.
- The tuned lens adds layer-specific calibration and is usually more
  faithful.
- Future-lens ideas ask not only what is visible now, but what will
  become visible later.
- Lens methods are great for localizing computation across layers.
- Use lenses to generate circuit hypotheses, then validate them
  causally.
