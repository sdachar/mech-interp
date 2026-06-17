# Probability and Training Basics — Quick Reference

> 📖 Deep dive: [00_prerequisites/probability_and_basics.md](../00_prerequisites/probability_and_basics.md) | 💻 Notebook: [notebooks/00d_probability_and_basics.ipynb](../notebooks/00d_probability_and_basics.ipynb)

## Key Definitions
### Logits
Logits are raw, unnormalized scores over the vocabulary. They are not
probabilities yet, but relative differences between logits already
encode preference. Most mech interp metrics are easier to define in
logit space than probability space.

### Softmax
Softmax converts logits into a probability distribution by
exponentiating and normalizing. It preserves ordering but amplifies gaps
between candidates. This is the final step before sampling or computing
next-token likelihood.

### Cross-entropy
Cross-entropy measures how much probability mass the model assigned to
the correct answer. Lower is better, and perfect confidence on the true
token would give zero loss. In next-token prediction, minimizing cross-
entropy is the training objective.

### KL divergence
KL divergence measures how one distribution differs from another. In
interpretability, it is useful for quantifying how an intervention or
approximation changed a model’s output distribution. It is zero only
when the two distributions match exactly.

### Log-probabilities
Log-probabilities turn products into sums and prevent tiny probabilities
from underflowing. They are the natural scale for language modeling and
sequence scoring. “Logit lens” and DLA-style methods often reason in
these additive terms.

### Perplexity
Perplexity is the exponential of average cross-entropy. Intuitively, it
is the effective branching factor: lower perplexity means the model is
less “confused.” It is useful as a high-level language-model quality
metric, not a mechanistic explanation.

## Key Formulas
- Softmax: $p_i = \dfrac{e^{z_i}}{\sum_j e^{z_j}}$
- Log-softmax: $\log p_i = z_i - \log \sum_j e^{z_j}$
- Cross-entropy with one-hot target $y$: $\mathcal{L} = -\sum_i y_i \log
  p_i = -\log p_{\text{true}}$
- KL divergence: $D_{KL}(P\|Q) = \sum_i P_i \log \dfrac{P_i}{Q_i}$
- Logit difference: $\Delta z = z_{\text{correct}} -
  z_{\text{incorrect}}$
- Perplexity: $\mathrm{PPL} = \exp\!\left(\frac{1}{N}\sum_{t=1}^N -\log
  p(x_t\mid x_{<t})\right)$
- Temperature sampling: $p_i \propto e^{z_i / T}$

## The One Diagram That Matters
```mermaid
flowchart LR
    A[Residual state] --> B[Logits z]
    B --> C[softmax]
    C --> D[Probabilities p]
    D --> E[Cross-entropy with true token]
    B --> F[Logit difference metrics]
    D --> G[KL / perplexity summaries]
```


## Quick Pitfalls
- High softmax probability can come from a tiny logit gap if all other
  logits are much smaller.
- KL divergence is asymmetric, so $D_{KL}(P\|Q)$ and $D_{KL}(Q\|P)$ answer
  different questions.
- Perplexity is great for benchmarking, but it usually hides the specific
  token-level behavior a circuit analysis needs.

## TL;DR (5 bullets)
- Logits are the cleanest place to analyze what the model “wants” to
  predict.
- Softmax turns score differences into probability differences.
- Cross-entropy is just “penalize the model for low probability on the
  true token.”
- KL divergence is the go-to measure for how much an intervention
  changed a distribution.
- Perplexity summarizes model quality, but logit-level metrics are
  usually better for circuit analysis.
