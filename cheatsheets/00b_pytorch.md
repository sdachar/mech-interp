# PyTorch — Quick Reference

> 📖 Deep dive: [00_prerequisites/pytorch_refresher.ipynb](../00_prerequisites/pytorch_refresher.ipynb) | 💻 Notebook: [00_prerequisites/pytorch_refresher.ipynb](../00_prerequisites/pytorch_refresher.ipynb)

## Key Definitions
### Tensors
A tensor is an n-dimensional array with shape, dtype, and device. In
transformer work, tensors usually represent batches, positions, heads,
or features all at once. Good tensor intuition means always knowing what
each axis means.

### Tensor ops
Most PyTorch work is shape manipulation plus linear algebra. Common
operations like `reshape`, `permute`, `transpose`, `sum`, `mean`,
`matmul`, and masking are how transformer equations become code. Fast
debugging starts with printing shapes early.

### Broadcasting
Broadcasting lets PyTorch align tensors with different shapes by
implicitly expanding size-1 dimensions. This is powerful, but dangerous
if axis semantics are wrong. A correct-looking result can still be a
wrong computation if the broadcasted dimension is not the one you
intended.

### `einsum`
`torch.einsum` names axes symbolically, so it is ideal for attention and
circuit code. It reduces “mystery matrix multiplies” into explicit
contracts like “batch, position, head, d_model.” If you can say the
computation in indices, `einsum` can usually express it clearly.

### Autograd
Autograd records operations and applies reverse-mode differentiation to
compute gradients. Any tensor with `requires_grad=True` participates in
the graph unless detached. This is what makes training and attribution
methods like integrated gradients straightforward to implement.

### `nn.Module`
An `nn.Module` bundles parameters, buffers, and forward computation into
a reusable component. Transformer blocks, attention layers, and SAEs all
fit this pattern. The module tree also makes hooks, parameter
inspection, and checkpoint loading easier.

### Key transformer shapes
Shape conventions are half the battle in PyTorch mechanistic work. A
typical activation is `[batch, pos, d_model]`, attention patterns are
`[batch, head, dest_pos, src_pos]`, and per-head values are `[batch,
pos, head, d_head]`. Write axis meanings down before coding.

## Key Formulas
- Batched affine map: $y = xW + b$
- Attention scores (code view): $\text{scores}_{b,h,q,k} = \sum_d
  Q_{b,q,h,d} K_{b,k,h,d}$
- Attention pattern: $P = \mathrm{softmax}(\text{scores},
  \text{dim}=-1)$
- Weighted sum: $z_{b,q,h,d} = \sum_k P_{b,h,q,k} V_{b,k,h,d}$
- Broadcasting rule of thumb: align trailing axes; size-1 axes can
  expand
- Gradient definition: $g = \nabla_\theta \mathcal{L}$
- Parameter update (SGD): $\theta \leftarrow \theta - \eta g$

## The One Diagram That Matters
```mermaid
flowchart LR
    A[Tensor x: batch pos d_model] --> B[Linear ops / reshape / permute]
    B --> C[Q K V tensors]
    C --> D[Attention via einsum + softmax]
    D --> E[Residual updates]
    E --> F[Loss]
    F --> G[autograd.backward()]
```

## TL;DR (5 bullets)
- In PyTorch, correctness is mostly “are the shapes and axis meanings
  right?”
- Use `einsum` when you want transformer math to stay readable.
- Broadcasting is convenient, but only safe if you know exactly which
  axis expands.
- `requires_grad`, `detach`, and hooks are the core knobs for analysis
  and training.
- Memorize common transformer shapes: `[batch,pos,d_model]`,
  `[batch,head,q,k]`, `[batch,pos,head,d_head]`.
