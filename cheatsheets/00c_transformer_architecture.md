# Transformer Architecture — Quick Reference

> 📖 Deep dive: [00_prerequisites/transformer_architecture.md](../00_prerequisites/transformer_architecture.md) | 💻 Notebook: [notebooks/00c_transformer_architecture.ipynb](../notebooks/00c_transformer_architecture.ipynb)

## Key Definitions
### Tokenization
Tokenization maps raw text to discrete IDs, usually subword pieces
rather than whole words. This is the symbolic interface between language
and the network. Everything downstream operates on token IDs and learned
vectors, not strings.

### Embedding + positional signal
The embedding matrix $W_E$ turns token IDs into vectors in residual-
stream space. Positional information is then added so the model can
distinguish “cat sat” from “sat cat.” The result is the starting
residual stream.

### Attention (Q/K/V)
Attention lets one position read information written at earlier
positions. Queries ask “what am I looking for?”, keys say “what do I
contain?”, and values carry the content to copy or mix in. The attention
pattern decides where information flows.

### Multi-head attention
Multiple heads let the model run several attention circuits in parallel.
Heads can specialize: previous-token copying, induction, name movement,
punctuation tracking, etc. Their outputs are concatenated and mixed back
into the residual stream.

### MLP
The MLP is a position-wise nonlinear editor of the residual stream. It
can detect features with one projection, apply a nonlinearity, and write
back a transformed feature with another projection. In practice, many
interpretable features live in MLP activations.

### Residual stream + LayerNorm
The residual stream is the shared workspace that every block reads from
and writes to. LayerNorm rescales and recenters activations so later
computations remain stable. Mechanistic interpretability often studies
which component wrote what into this stream.

### Unembedding
The unembedding matrix $W_U$ maps the final residual state to logits
over vocabulary tokens. It is the final readout: which token directions
align best with the current state? Logit attribution methods exploit
this last linear map heavily.

### GPT-2 Small specs
GPT-2 Small is a standard toy model for mech interp because it is large
enough to contain interesting circuits but small enough to analyze. Its
key specs are about $12$ layers, $12$ heads per layer, $d_{model}=768$,
$d_{head}=64$, and vocabulary size $50{,}257$.

## Key Formulas
- Embedding lookup: $x_0 = W_E[t] + W_{pos}[p]$
- Attention scores: $s_{qk} = \dfrac{Q_q \cdot K_k}{\sqrt{d_{head}}}$
- Attention pattern: $A_{qk} = \mathrm{softmax}_k(s_{qk})$
- Head output: $z_q = \sum_k A_{qk} V_k$
- Residual update: $r^{\ell+1} = r^\ell + \text{attn}^\ell(r^\ell) +
  \text{mlp}^\ell(r^{\ell+\frac12})$
- Unembedding to logits: $\text{logits} = r_{final} W_U$

## The One Diagram That Matters
```text
text -> token IDs -> embeddings + positions -> residual stream
                                      |
                     +----------------+----------------+
                     |                                 |
                attention block                    MLP block
                     |                                 |
                     +----------- write back ----------+
                                      |
                               final residual
                                      |
                                  unembedding
                                      |
                                    logits
```

## TL;DR (5 bullets)
- A transformer is a residual stream repeatedly edited by attention and
  MLP blocks.
- Attention moves information across positions; MLPs transform
  information within a position.
- Q/K choose where to read, V carries what to copy, and $W_O$ writes it
  back.
- LayerNorm keeps the shared workspace numerically stable enough for
  deep composition.
- GPT-2 Small is the classic reference model because its circuits are
  rich but tractable.
