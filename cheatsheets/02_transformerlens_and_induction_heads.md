# TransformerLens and Induction Heads — Quick Reference

> 📖 Deep dive: [textbook/02_intro_to_mech_interp_and_transformerlens.md](../textbook/02_intro_to_mech_interp_and_transformerlens.md) | 💻 Notebook: [notebooks/02_transformerlens_and_induction_heads.ipynb](../notebooks/02_transformerlens_and_induction_heads.ipynb)

## Key Definitions
### Residual stream
The residual stream is the central scratchpad every component can read
and edit. A head or MLP is interpretable largely because it performs a
structured update to this common space. Thinking in terms of “what was
written into the stream?” is the default TransformerLens mindset.

### OV and QK circuits
The OV circuit describes what content a head copies: value projection
plus output projection. The QK circuit describes where it looks: query
projection plus key projection. Separating “where to attend” from “what
to write” is a core interpretability move.

### Virtual weights
Virtual weights compose several linear maps into one effective map from
one space to another. For example, multiplying through embedding, per-
head projections, and unembedding can show a head’s direct effect on
logits. They are not separate learned parameters; they are analytical
conveniences.

### Induction head mechanism
An induction head recognizes a repeated token and then attends to the
token that followed its earlier occurrence. This implements “copy the
continuation of the previous matching prefix,” which is powerful for in-
context repetition. It emerges reliably in small language models after a
phase change during training.

### Induction score
An induction score measures how strongly a head attends from a repeated
token to the token after its previous occurrence. It is a diagnostic for
identifying induction-like behavior without full circuit tracing. High
score suggests the head implements a copy-from-previous-pattern
algorithm.

### Direct logit attribution (DLA)
DLA decomposes final logits into contributions from residual-stream
components by dotting each component with the unembedding direction. It
is a fast, linear-at-the-end approximation to “who helped this token
win?” It is especially useful for ranking candidate heads before more
causal tests.

### Hook names
TransformerLens exposes internal activations with stable hook names such
as `hook_resid_pre`, `hook_q`, `hook_k`, `hook_v`, `hook_pattern`,
`hook_z`, and `hook_resid_post`. These hooks let you cache activations,
intervene, or patch components with minimal boilerplate. Knowing the
hook map is how analysis becomes interactive.

## Key Formulas
- OV map for head $h$: $W_{OV}^{(h)} = W_V^{(h)} W_O^{(h)}$
- QK score for positions $i,j$: $s_{ij}^{(h)} = \dfrac{(x_i W_Q^{(h)})
  \cdot (x_j W_K^{(h)})}{\sqrt{d_{head}}}$
- Head output: $\mathrm{head}^{(h)}_i = \sum_j A^{(h)}_{ij} x_j
  W_{OV}^{(h)}$
- Induction-like target: attend from token $x_t$ to the earlier
  occurrence of $x_t$ and copy from $t'+1$
- DLA for token $y$: $\mathrm{DLA}(c \to y) = c \cdot W_U[:,y]$
- Logit contribution sum: $z_y \approx \sum_c \mathrm{DLA}(c \to y)$
  over residual components $c$

## The One Diagram That Matters
```mermaid
flowchart LR
    A[Current token x_t] --> B[QK circuit finds earlier same token x_t]
    B --> C[Attend to previous occurrence position t']
    C --> D[OV circuit copies value from t'+1]
    D --> E[Write predicted next-token feature into residual stream]
```

## TL;DR (5 bullets)
- QK answers “where does this head look?” and OV answers “what does it
  copy/write?”
- Virtual weights compress long chains of matrices into one analyzable
  map.
- Induction heads implement a concrete in-context copying algorithm, not
  just vague similarity.
- DLA is quick and useful, but still needs causal validation when stakes
  are high.
- TransformerLens hooks are the practical gateway to caching, patching,
  and intervention.
