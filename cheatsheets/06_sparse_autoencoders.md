# Sparse Autoencoders — Quick Reference

> 📖 Deep dive: [textbook/06_sparse_autoencoders.md](../textbook/06_sparse_autoencoders.md) | 💻 Notebook: [notebooks/06_sparse_autoencoders.ipynb](../notebooks/06_sparse_autoencoders.ipynb)

## Key Definitions
### SAE architecture
A sparse autoencoder maps an activation $x$ into a larger latent feature
space and reconstructs it back. The encoder finds candidate features;
the decoder writes them back into activation space. Overcompleteness
plus sparsity is what makes feature disentangling possible.

### Encoder / decoder roles
The encoder computes feature activations, often after a bias shift and
nonlinearity. The decoder provides a learned dictionary of feature
directions in the original space. Interpreting an SAE often means
inspecting when a latent fires and what its decoder direction writes.

### L1 loss and sparsity pressure
An L1 penalty on latent activations encourages most features to stay at
zero. This turns “use any dense combination” into “explain this example
with a few active features.” The penalty strength controls the
reconstruction–interpretability trade-off.

### L0 metric
The L0 metric tracks how many latent features are active, usually
approximately because exact L0 is non-differentiable. It is a sparsity
summary more aligned with “how many features fired?” than L1 alone.
Lower L0 often means cleaner features, but too low can hurt
reconstruction.

### Dead features
A dead feature almost never activates, so it contributes little or
nothing to reconstruction. Deadness can come from bad initialization,
overly strong sparsity pressure, or optimization pathologies. Monitoring
dead features is a basic SAE health check.

### SAE variants
Gated SAEs, JumpReLU SAEs, and TopK SAEs modify how latent features are
activated or sparsified. The goal is usually fewer dead features,
cleaner features, or better reconstruction at fixed sparsity. Different
variants are engineering responses to the same underlying dictionary-
learning problem.

### Evaluation metrics
You care about reconstruction error, sparsity, feature interpretability,
downstream causal usefulness, and sometimes faithfulness to original
logits. No single metric is sufficient. Good SAEs are both compressively
accurate and mechanistically useful.

## Key Formulas
- Encoder: $h = f(W_{enc}x + b_{enc})$
- Decoder / reconstruction: $\hat{x} = W_{dec}h + b_{dec}$
- SAE loss: $\mathcal{L} = \|x-\hat{x}\|_2^2 + \lambda \|h\|_1$
- Approximate L0: $L_0 \approx \frac{1}{N}\sum_i \mathbf{1}[h_i > 0]$
- Explained variance (one version): $1 -
  \dfrac{\|x-\hat{x}\|_2^2}{\|x-\bar{x}\|_2^2}$
- TopK sparsifier: keep only the $k$ largest latent activations per
  example

## The One Diagram That Matters
```mermaid
flowchart LR
    A[Model activation x] --> B[Encoder W_enc]
    B --> C[Sparse latent h]
    C --> D[Decoder W_dec]
    D --> E[Reconstruction x_hat]
    E --> F[Reconstruction loss]
    C --> G[L1 / L0 sparsity pressure]
```

## TL;DR (5 bullets)
- SAEs try to turn dense model activations into sparse, interpretable
  feature activations.
- The decoder is a learned dictionary of feature directions in the
  original activation space.
- L1 encourages sparse firing; L0 tells you how many features actually
  turned on.
- Dead features are common and are an important training/evaluation
  failure mode.
- Reconstruction quality matters, but the real prize is causally useful,
  human-readable features.
