# Transformer from Scratch — Quick Reference

> 📖 Deep dive: [textbook/01_transformer_from_scratch.md](../textbook/01_transformer_from_scratch.md) | 💻 Notebook: [notebooks/01_transformer_from_scratch.ipynb](../notebooks/01_transformer_from_scratch.ipynb)

## Key Definitions
### TransformerLens weight names
TransformerLens uses stable names for the main matrices: $W_E$
(embedding), $W_U$ (unembedding), $W_Q$, $W_K$, $W_V$, and $W_O$ for
attention, plus MLP weights such as $W_{in}$ and $W_{out}$. Learning
these names makes papers, notebooks, and hooks line up. It also keeps
equations readable when you compose maps across the network.

### Shape conventions
The standard activation shape is `[batch, pos, d_model]`. Attention
internals split into heads, giving shapes like `[batch, pos, n_heads,
d_head]` and patterns `[batch, n_heads, dest_pos, src_pos]`. Most bugs
in hand-built transformers are silent shape mistakes.

### LayerNorm
LayerNorm normalizes each token’s residual vector across its feature
dimension. It removes mean, rescales variance, and then applies learned
gain and bias. In mech interp, whether you include LayerNorm effects can
materially change attribution calculations.

### Attention formula
Attention is “content-based routing” over earlier positions. Queries and
keys produce a distribution over source tokens, then values are averaged
with those weights and pushed back through $W_O$. Causal masking makes
sure the model cannot peek ahead.

### Sampling methods
Once you have logits, decoding decides how deterministic or diverse
generation is. Greedy picks the top token, top-$k$ restricts to a short
list, nucleus sampling keeps a probability mass cutoff, and temperature
rescales confidence. These methods change behavior without changing
internal circuits.

### Why build it from scratch
Reimplementing a transformer forces the equations, shapes, and residual-
stream picture to become concrete. It is the fastest way to see that the
architecture is just repeated linear maps, softmaxes, residual
additions, and nonlinearities. That clarity pays off in every later
interpretability technique.

## Key Formulas
- Query/key/value projections: $Q = xW_Q$, $K = xW_K$, $V = xW_V$
- Causal attention scores: $S = \dfrac{QK^T}{\sqrt{d_{head}}} +
  M_{causal}$
- Attention pattern: $A = \mathrm{softmax}(S)$
- Head output: $H = AV$
- Output projection: $\mathrm{attn}(x) = HW_O$
- LayerNorm: $\mathrm{LN}(x) = g \odot \dfrac{x -
  \mu(x)}{\sqrt{\sigma^2(x)+\epsilon}} + b$
- Residual update: $x' = x + \mathrm{attn}(x)$ and later $x'' = x' +
  \mathrm{mlp}(x')$
- Greedy decoding: $x_{t+1} = \arg\max_i z_i$
- Top-$p$ / nucleus: sample from smallest set $S$ such that $\sum_{i\in
  S} p_i \ge p$

## The One Diagram That Matters
```text
resid_pre
   |
   +--> W_Q,W_K,W_V --> masked attention --> W_O --+
   |                                                |
   +-------------------------------------------- add --> resid_mid
                                                        |
                                                        +--> LayerNorm/MLP --> add --> resid_post
```

## TL;DR (5 bullets)
- TransformerLens notation is worth memorizing because it matches most
  practical mech interp code.
- Shapes are semantics: know which axis is batch, position, head, or
  feature before debugging anything.
- Attention = read distribution from QK, content from V, write back
  through $W_O$.
- LayerNorm is simple mathematically but can complicate clean linear
  decompositions.
- Sampling changes outputs at inference time, but it does not change the
  model’s underlying learned computation.
