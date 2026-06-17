# Transformer from Scratch

- Related notebook: [../notebooks/01_transformer_from_scratch.ipynb](../notebooks/01_transformer_from_scratch.ipynb)
- Cheatsheet: [../cheatsheets/01_transformer_from_scratch.md](../cheatsheets/01_transformer_from_scratch.md)
- Prerequisites: [../00_prerequisites/transformer_architecture.md](../00_prerequisites/transformer_architecture.md)

---

## How to read this chapter

This chapter is a guided build.
We will not start with equations and hope intuition appears later.
We will start with the big picture, then zoom into the parts, then assemble them back together.

If you have ever thought:

- "I kind of know what attention is, but I couldn't code it from memory."
- "I can use GPT-2, but I don't know what shapes flow through it."
- "I want to do interpretability, but the model still feels like magic."

then this chapter is for you.

The goal is not just to produce a working transformer.
The goal is to build a transformer you can mentally simulate.
That matters because mechanistic interpretability is the science of understanding a model's internal algorithm.
You cannot reverse-engineer a machine that still feels like a black box.

---

## 1.1 Why Build From Scratch?

Let's answer the "why" before the "how."

A pretrained transformer is like a finished engine.
You can drive the car.
But if you want to diagnose a weird sound, redesign the fuel system, or explain why horsepower changed, you need to know the parts.

Mechanistic interpretability asks questions like:

- Which attention head copied this token?
- Which MLP neuron helped represent this feature?
- Which direction in the residual stream pushed up this logit?

Those questions only make sense if you understand the basic mechanics.

### Three reasons this chapter matters

#### 1. Understanding enables interpretability

A transformer has repeated structure.
Every layer has similar moving parts.
If you know what each part reads, writes, and preserves, later interpretability tools feel natural.

For example:

- **Direct logit attribution** asks how a component's output affects the logits.
- **Activation patching** swaps one activation for another to test causality.
- **Head analysis** asks what a head attends to and what it writes.

All three rely on the same core forward-pass story.

#### 2. TransformerLens has conventions

**TransformerLens** is a library by Neel Nanda for inspecting transformer internals.
It uses specific names, tensor shapes, and hook points.
This course follows that ecosystem because it is one of the standard toolkits in mechanistic interpretability.

That means we will use conventions like:

- `d_model` for residual stream width
- `d_head` for the width of one attention head
- `n_heads` for number of heads
- `d_mlp` for MLP hidden size
- `n_ctx` for maximum sequence length
- hook names like `blocks.0.attn.hook_pattern`

Building a model in that mental style makes later chapters smoother.

#### 3. PyTorch fluency compounds

PyTorch is the main language of modern deep learning research.
The small skills you practice here will appear everywhere later:

- reading tensor shapes
- using broadcasting
- manipulating masks
- understanding `einsum`
- registering parameters with `nn.Module`
- computing cross-entropy loss

This chapter is not just about one transformer.
It is about building the modeling reflexes used throughout the textbook.

### A tiny promise

By the end of this chapter, you should be able to say:

> "I know where every tensor comes from, where it goes, and why it exists."

That sentence is the start of mechanistic interpretability.

---

## 1.2 The TransformerLens Mental Model

A **mental model** is a compact story you can keep in your head.
Our story is this:

> A GPT-2-style transformer repeatedly updates a shared vector space called the **residual stream**.
> Attention heads move information between positions.
> MLPs transform information within a position.
> The final vector is turned into logits over the vocabulary.

Let's define the jargon the first time we use it.

- A **token** is a discrete text unit the model reads, like `"hello"`, `"ing"`, or a punctuation mark.
- The **vocabulary** is the full set of possible tokens.
- An **embedding** maps a token ID to a vector.
- The **residual stream** is the main running representation at each token position.
- A **logit** is an unnormalized score for a next-token prediction.

### The key dimensions

These names show up everywhere.
Memorize the meaning, not just the letters.

| Name | Meaning | Typical GPT-2 small value |
|---|---|---:|
| `d_model` | Width of the residual stream | 768 |
| `d_head` | Width of one attention head | 64 |
| `n_heads` | Number of attention heads per layer | 12 |
| `d_mlp` | Hidden width inside the MLP | 3072 |
| `d_vocab` | Vocabulary size | 50257 |
| `n_ctx` | Maximum context length | 1024 |
| `n_layers` | Number of transformer blocks | 12 |

A useful identity is:

$$
 d_{model} = n_{heads} \times d_{head}
$$

for GPT-2 style models.

That means 12 heads of width 64 combine into a 768-dimensional residual stream.

### The HookedTransformer perspective

TransformerLens often uses a class called `HookedTransformer`.
The word **hooked** means the model exposes named places where you can inspect or modify activations during the forward pass.

That perspective changes how you think about the model.
Instead of "a transformer is one giant function," you start thinking:

- I can inspect embeddings.
- I can inspect attention patterns.
- I can inspect each head's output.
- I can inspect MLP activations.
- I can inspect the residual stream before and after every operation.

Interpretability becomes practical because activations are not hidden.

### Full architecture diagram

```mermaid
flowchart TD
    A[Token IDs\nshape: batch x seq] --> B[Token Embedding W_E\n d_vocab x d_model]
    A --> C[Position IDs\n0..seq-1]
    C --> D[Positional Embedding W_pos\n n_ctx x d_model]
    B --> E[Initial residual stream\nshape: batch x seq x d_model]
    D --> E
    E --> F[Block 0]
    F --> G[Block 1]
    G --> H[...]
    H --> I[Block n_layers-1]
    I --> J[Final LayerNorm]
    J --> K[Unembedding W_U\n d_model x d_vocab]
    K --> L[Logits\nshape: batch x seq x d_vocab]

    subgraph Block[One transformer block]
        M[Residual input\n batch x seq x d_model] --> N[LayerNorm]
        N --> O[Multi-head attention\n n_heads, d_head]
        O --> P[Add back to residual]
        P --> Q[LayerNorm]
        Q --> R[MLP\n d_model -> d_mlp -> d_model]
        R --> S[Add back to residual]
    end
```

### ASCII view of one block

Sometimes ASCII art is easier than a dense diagram.

```text
resid_pre
   |
   v
LayerNorm
   |
   v
Attention -----> attention_output
   |                 |
   +------ add <-----+
   |
   v
LayerNorm
   |
   v
MLP -----------> mlp_output
   |                 |
   +------ add <-----+
   |
   v
resid_post
```

The word **residual** means we keep the old representation and add the new update on top.
That is why the model can preserve information over many layers.

---

## 1.3 Config & Data Structures

When people first implement a transformer, they often scatter hyperparameters everywhere.
That makes the code fragile.
A better pattern is to put the core settings in one dataclass.

A **hyperparameter** is a setting you choose before training, like width, depth, or learning rate.

### A clean config object

```python
from dataclasses import dataclass

@dataclass
class TransformerConfig:
    d_model: int = 768
    n_heads: int = 12
    d_head: int = 64
    d_mlp: int = 3072
    n_layers: int = 12
    d_vocab: int = 50257
    n_ctx: int = 1024
    layer_norm_eps: float = 1e-5
    init_range: float = 0.02
    tie_embeddings: bool = True
```

Why is this useful?

- It gives every module access to the same settings.
- It makes experiments reproducible.
- It helps avoid silent shape mismatches.
- It mirrors how libraries like TransformerLens organize models.

### GPT-2 small config

The canonical GPT-2 small setup is:

```python
gpt2_small_cfg = TransformerConfig(
    d_model=768,
    n_heads=12,
    d_head=64,
    d_mlp=3072,
    n_layers=12,
    d_vocab=50257,
    n_ctx=1024,
)
```

Notice that:

$$
12 \times 64 = 768
$$

so the head dimensions fit neatly into the residual width.

### Mini config for experiments

For tutorials and debugging, tiny models are your friend.

```python
mini_cfg = TransformerConfig(
    d_model=64,
    n_heads=2,
    d_head=32,
    d_mlp=256,
    n_layers=2,
    d_vocab=100,
    n_ctx=32,
)
```

Small models have two huge advantages:

1. They run fast.
2. You can print tensors without your terminal becoming a wall of numbers.

### Shape intuition checkpoint

Suppose:

- batch size = 4
- sequence length = 10
- `d_model = 64`

Then the residual stream shape is:

$$
(4, 10, 64)
$$

You can read that as:

- 4 sequences in parallel
- 10 token positions per sequence
- 64 numbers describing each token position

That third axis, `d_model`, is where most of the model's internal representation lives.

---

## 1.4 Embeddings

The model starts with integers.
Neural networks cannot do much with raw token IDs.
So we map each token ID to a learned vector.

### Token embedding

A **token embedding** is a learned lookup table.
If token 42 appears, the model grabs row 42 from the embedding matrix.

In PyTorch:

```python
import torch
import torch.nn as nn

self.W_E = nn.Embedding(cfg.d_vocab, cfg.d_model)
```

This stores a matrix of shape:

$$
(d_{vocab}, d_{model})
$$

If `d_vocab = 50257` and `d_model = 768`, then each vocabulary item gets a 768-dimensional vector.

### Positional embedding

A transformer also needs to know where each token sits in the sequence.
Without position information, `"dog bites man"` and `"man bites dog"` would look like bags of tokens.

A **positional embedding** is a learned vector for each position index.

```python
self.W_pos = nn.Embedding(cfg.n_ctx, cfg.d_model)
```

This matrix has shape:

$$
(n_{ctx}, d_{model})
$$

### How they combine

The simplest GPT-2-style rule is:

$$
x = \text{tok\_embed}(tokens) + \text{pos\_embed}(positions)
$$

That is: token meaning plus position meaning.

### Shape tracking

If `tokens` has shape `(batch, seq)`, then:

- `tok_embed(tokens)` has shape `(batch, seq, d_model)`
- `positions` has shape `(seq,)`
- `pos_embed(positions)` has shape `(seq, d_model)`
- broadcasting expands that to `(batch, seq, d_model)` when added

So overall:

$$
(batch, seq) \to (batch, seq, d_{model})
$$

### Worked numeric example

Imagine a tiny model with:

- `d_model = 4`
- token 7 embedding = `[1.0, 0.2, -0.5, 0.8]`
- position 3 embedding = `[0.1, -0.1, 0.0, 0.3]`

Then the combined vector is:

$$
[1.0, 0.2, -0.5, 0.8] + [0.1, -0.1, 0.0, 0.3] = [1.1, 0.1, -0.5, 1.1]
$$

That combined vector becomes the residual stream at that position.

### Full implementation

```python
class Embed(nn.Module):
    def __init__(self, cfg: TransformerConfig):
        super().__init__()
        self.cfg = cfg
        self.W_E = nn.Embedding(cfg.d_vocab, cfg.d_model)
        self.W_pos = nn.Embedding(cfg.n_ctx, cfg.d_model)

    def forward(self, tokens: torch.Tensor) -> torch.Tensor:
        # tokens shape: (batch, seq)
        batch, seq = tokens.shape

        # Create position IDs like [0, 1, 2, ..., seq-1]
        positions = torch.arange(seq, device=tokens.device)

        # Look up token embeddings: (batch, seq, d_model)
        tok_embed = self.W_E(tokens)

        # Look up positional embeddings: (seq, d_model)
        pos_embed = self.W_pos(positions)

        # Broadcast pos_embed across the batch dimension
        # Result shape: (batch, seq, d_model)
        return tok_embed + pos_embed
```

### Why addition instead of concatenation?

Good question.
If we concatenated token and position vectors, the width would double.
That would change every downstream weight matrix.
Addition keeps the residual stream width fixed.

Intuitively:

- token embedding says **what** the token is
- positional embedding says **where** it is
- addition merges both signals into one shared working space

---

## 1.5 LayerNorm

Training deep networks can be unstable.
Activations might grow too large, collapse too small, or vary wildly across examples.
**Layer normalization** helps keep activations in a more consistent range.

### First intuition

Imagine one token position has residual vector:

$$
[100, 102, 98, 101]
$$

and another has:

$$
[0.1, -0.2, 0.05, 0.3]
$$

Those have very different scales.
A later layer has to cope with both.
LayerNorm rescales each token's vector so the model sees a more predictable input range.

### The formula

For a single token vector $x$:

$$
\text{LN}(x) = \frac{x - \mu}{\sigma} \cdot w + b
$$

where:

- $\mu$ is the mean across the `d_model` dimension
- $\sigma$ is the standard deviation across the `d_model` dimension
- $w$ is a learned scale parameter
- $b$ is a learned bias parameter

In practice we also add a tiny number $\epsilon$ for numerical stability:

$$
\text{LN}(x) = \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} \cdot w + b
$$

### What dimension is normalized?

This matters.
For transformers, LayerNorm is applied independently at each token position across the feature dimension.

If the input shape is `(batch, seq, d_model)`, we compute mean and variance over the last axis only.

### Pre-norm convention

There are two common transformer designs:

- **post-norm**: sublayer first, then LayerNorm
- **pre-norm**: LayerNorm first, then sublayer

TransformerLens and modern GPT-style interpretability work usually use **pre-norm**.
That means the block looks like:

```text
resid -> LN -> attention -> add
resid -> LN -> MLP       -> add
```

Why does this matter?
Because later, when you inspect activations, you need to know whether a component reads normalized or unnormalized inputs.

### Worked numeric example

Take:

$$
x = [2, 4, 6, 8]
$$

Mean:

$$
\mu = \frac{2 + 4 + 6 + 8}{4} = 5
$$

Variance:

$$
\sigma^2 = \frac{(2-5)^2 + (4-5)^2 + (6-5)^2 + (8-5)^2}{4} = 5
$$

Standard deviation:

$$
\sigma = \sqrt{5}
$$

Normalized vector before learned scale and bias:

$$
\frac{x - \mu}{\sigma} = \left[\frac{-3}{\sqrt{5}}, \frac{-1}{\sqrt{5}}, \frac{1}{\sqrt{5}}, \frac{3}{\sqrt{5}}\right]
$$

So LayerNorm mostly says:

> "Center the vector, rescale it, then let the model learn a preferred final scaling and offset."

### Implementation

```python
class LayerNorm(nn.Module):
    def __init__(self, cfg: TransformerConfig):
        super().__init__()
        self.cfg = cfg
        self.w = nn.Parameter(torch.ones(cfg.d_model))
        self.b = nn.Parameter(torch.zeros(cfg.d_model))

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # x shape: (batch, seq, d_model)
        mean = x.mean(dim=-1, keepdim=True)
        var = x.var(dim=-1, keepdim=True, unbiased=False)
        x_norm = (x - mean) / torch.sqrt(var + self.cfg.layer_norm_eps)
        return x_norm * self.w + self.b
```

### Why `unbiased=False`?

PyTorch's default variance can use Bessel's correction.
For LayerNorm we usually want the population variance, not an unbiased estimator from statistics class.
So `unbiased=False` is standard.

### A note on the fold-LN trick

Interpretability researchers sometimes talk about **folding LayerNorm**.
That means absorbing LayerNorm's linear scaling effects into nearby weight matrices.
This can simplify analysis because you reduce the number of moving pieces.

You do not need that trick to build the model.
But it is worth knowing the phrase now because you will see it later.

---

## 1.6 Attention from Scratch

Attention is the heart of the transformer.
It answers a simple question:

> For this destination token, which earlier source tokens should matter right now?

### The high-level story

For each token position, attention builds three vectors:

- a **query**: what am I looking for?
- a **key**: what kind of information do I contain?
- a **value**: what information should be copied if someone attends to me?

Then it computes similarity between queries and keys.
Those similarities become weights.
Those weights mix the values.

### One-head math first

Given residual stream $x$ with shape `(batch, seq, d_model)`:

$$
Q = x W_Q
$$
$$
K = x W_K
$$
$$
V = x W_V
$$

where each weight has shape `(d_model, d_head)` in the single-head view.

Attention scores are:

$$
S = \frac{QK^T}{\sqrt{d_{head}}}
$$

Softmax converts scores into probabilities:

$$
A = \text{softmax}(S)
$$

And the head output is:

$$
Z = AV
$$

### Why divide by $\sqrt{d_{head}}$?

Without scaling, dot products grow larger when `d_head` grows.
That would make softmax too peaky.
Too peaky means tiny changes in scores cause huge probability changes.
Scaling stabilizes training.

### Causal masking

A language model should not peek into the future.
When predicting token at position 5, it can use positions `0..5`, but not `6..end`.

So we apply a **causal mask**.
This is an upper-triangular matrix filled with `-inf` above the main diagonal.
When added to the scores, it forces softmax probability on future tokens to become 0.

### Visualizing the mask

For sequence length 4, the mask looks like:

```text
[0, -inf, -inf, -inf]
[0,    0, -inf, -inf]
[0,    0,    0, -inf]
[0,    0,    0,    0]
```

That means:

- token 0 sees only token 0
- token 1 sees tokens 0 and 1
- token 2 sees tokens 0, 1, 2
- token 3 sees all previous positions including itself

### Multi-head attention

A **head** is one independent attention mechanism.
A **multi-head attention** layer runs several heads in parallel.

Why multiple heads?
Because different heads can specialize.
One head may track previous tokens.
Another may track matching brackets.
Another may copy names.

### TransformerLens weight convention

TransformerLens often stores attention weights with a head axis first:

- `W_Q`: `(n_heads, d_model, d_head)`
- `W_K`: `(n_heads, d_model, d_head)`
- `W_V`: `(n_heads, d_model, d_head)`
- `W_O`: `(n_heads, d_head, d_model)`

This is slightly different from some textbooks.
The benefit is interpretability convenience.
You can easily isolate one head's matrices.

### Worked attention example

Let's do a tiny one-head toy calculation.
Suppose we have two token positions and `d_head = 2`.

Queries:

$$
Q = \begin{bmatrix}1 & 0 \\ 1 & 1\end{bmatrix}
$$

Keys:

$$
K = \begin{bmatrix}1 & 0 \\ 0 & 1\end{bmatrix}
$$

Then:

$$
QK^T = \begin{bmatrix}1 & 0 \\ 1 & 1\end{bmatrix}
$$

Scaling by $\sqrt{2}$ gives:

$$
S = \frac{1}{\sqrt{2}}\begin{bmatrix}1 & 0 \\ 1 & 1\end{bmatrix}
$$

After softmax row-wise:

- row 1 attends more to token 1 than token 2
- row 2 splits more evenly because both scores are equal

That is the key idea.
Attention is row-wise weighted lookup.

### Annotated implementation

```python
class Attention(nn.Module):
    def __init__(self, cfg: TransformerConfig):
        super().__init__()
        self.cfg = cfg

        self.W_Q = nn.Parameter(torch.empty(cfg.n_heads, cfg.d_model, cfg.d_head))
        self.W_K = nn.Parameter(torch.empty(cfg.n_heads, cfg.d_model, cfg.d_head))
        self.W_V = nn.Parameter(torch.empty(cfg.n_heads, cfg.d_model, cfg.d_head))
        self.W_O = nn.Parameter(torch.empty(cfg.n_heads, cfg.d_head, cfg.d_model))

        self.b_Q = nn.Parameter(torch.zeros(cfg.n_heads, cfg.d_head))
        self.b_K = nn.Parameter(torch.zeros(cfg.n_heads, cfg.d_head))
        self.b_V = nn.Parameter(torch.zeros(cfg.n_heads, cfg.d_head))
        self.b_O = nn.Parameter(torch.zeros(cfg.d_model))

        self.register_buffer(
            "IGNORE",
            torch.tensor(-1e5, dtype=torch.float32)
        )

        self.reset_parameters()

    def reset_parameters(self):
        for param in [self.W_Q, self.W_K, self.W_V, self.W_O]:
            nn.init.normal_(param, std=self.cfg.init_range)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # x shape: (batch, seq, d_model)
        batch, seq, _ = x.shape

        # Project into queries, keys, values for each head
        # q, k, v shape: (batch, seq, n_heads, d_head)
        q = torch.einsum("bsd,hdf->bshf", x, self.W_Q) + self.b_Q
        k = torch.einsum("bsd,hdf->bshf", x, self.W_K) + self.b_K
        v = torch.einsum("bsd,hdf->bshf", x, self.W_V) + self.b_V

        # Attention scores shape: (batch, n_heads, dest_seq, src_seq)
        attn_scores = torch.einsum("bthf,bshf->bhts", q, k)
        attn_scores = attn_scores / (self.cfg.d_head ** 0.5)

        # Build causal mask so positions cannot attend forward in time
        mask = torch.triu(
            torch.ones(seq, seq, device=x.device, dtype=torch.bool),
            diagonal=1,
        )
        attn_scores = attn_scores.masked_fill(mask, self.IGNORE)

        # Convert scores to probabilities
        attn_pattern = torch.softmax(attn_scores, dim=-1)

        # Weighted sum of values
        # z shape: (batch, seq, n_heads, d_head)
        z = torch.einsum("bhts,bshf->bthf", attn_pattern, v)

        # Project each head back into residual stream and sum heads
        # out shape: (batch, seq, d_model)
        out = torch.einsum("bshf,hfd->bsd", z, self.W_O) + self.b_O
        return out
```

### Why `einsum`?

`torch.einsum` lets us write tensor contractions in a way that mirrors the math.
That is helpful for learning and for interpretability.

For example:

```python
torch.einsum("bsd,hdf->bshf", x, self.W_Q)
```

means:

- input has axes batch `b`, seq `s`, model `d`
- weights have axes head `h`, model `d`, feature `f`
- result has axes batch `b`, seq `s`, head `h`, feature `f`

If `einsum` feels strange, don't worry.
Read the letters left to right.
They are just labels for dimensions.

### Common shape bugs

If attention breaks, check these first:

- Did you mix up `seq` and `n_heads`?
- Did you forget the softmax dimension?
- Did you transpose the wrong axes?
- Did your mask use the wrong triangular direction?
- Did `d_model` actually equal `n_heads * d_head`?

A good debugging habit is to print shapes at every step for a tiny batch.

---

## 1.7 The MLP Layer

After attention mixes information across positions, the transformer runs a position-wise neural network called the **MLP**.

Position-wise means:

- each token position is processed independently
- the same weights are reused at every position

### What does the MLP do?

Intuitively, attention is good at routing information.
MLPs are good at transforming information.

A rough story is:

- attention asks "where should I look?"
- MLP asks "given what I know at this position, what feature should I compute next?"

### Standard structure

A GPT-2 style MLP usually looks like:

$$
\text{MLP}(x) = W_{out}(\text{GELU}(W_{in}x + b_{in})) + b_{out}
$$

with dimensions:

- `W_in`: `(d_model, d_mlp)`
- `W_out`: `(d_mlp, d_model)`

Usually:

$$
d_{mlp} = 4 \times d_{model}
$$

So if `d_model = 768`, then `d_mlp = 3072`.

### Why expand and then contract?

This gives the model a larger internal workspace to compute nonlinear features.
Think of it like temporarily opening up a wider scratchpad before compressing back into the residual stream.

### GELU vs ReLU

A **nonlinearity** is a function that lets the network compute more than just one giant linear map.
Without a nonlinearity, stacking linear layers would still be linear.

Two common choices are:

- **ReLU**: $\max(0, x)$
- **GELU**: a smoother gating function used in GPT-style models

GELU often works better in transformers because it changes more smoothly near 0.
That can make optimization nicer.

### Numeric feel for GELU

You do not need to memorize the exact formula.
The intuition is enough:

- very negative values mostly get squashed down
- very positive values mostly pass through
- medium values are partially preserved

So GELU acts like a soft gate.

### Implementation

```python
class MLP(nn.Module):
    def __init__(self, cfg: TransformerConfig):
        super().__init__()
        self.cfg = cfg
        self.W_in = nn.Parameter(torch.empty(cfg.d_model, cfg.d_mlp))
        self.b_in = nn.Parameter(torch.zeros(cfg.d_mlp))
        self.W_out = nn.Parameter(torch.empty(cfg.d_mlp, cfg.d_model))
        self.b_out = nn.Parameter(torch.zeros(cfg.d_model))
        self.act = nn.GELU()
        self.reset_parameters()

    def reset_parameters(self):
        nn.init.normal_(self.W_in, std=self.cfg.init_range)
        nn.init.normal_(self.W_out, std=self.cfg.init_range)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # x shape: (batch, seq, d_model)
        pre = torch.einsum("bsd,dm->bsm", x, self.W_in) + self.b_in
        post = self.act(pre)
        out = torch.einsum("bsm,md->bsd", post, self.W_out) + self.b_out
        return out
```

### Shape story

If input is `(batch, seq, d_model)`, then:

- after `W_in`: `(batch, seq, d_mlp)`
- after GELU: `(batch, seq, d_mlp)`
- after `W_out`: `(batch, seq, d_model)`

So the MLP writes something that can be added back into the residual stream.

### Interpretability preview

Later, individual MLP neurons or directions often turn out to represent useful features.
Examples from the literature include:

- bracket tracking
- name-related features
- factual recall features
- negation-like features

The MLP is not just "extra capacity."
It is often where rich feature computation lives.

---

## 1.8 The Transformer Block

Now we combine the pieces.
A **transformer block** is one repeated unit of the model.

### Pre-norm block formula

Given residual input $x$:

$$
 x' = x + \text{Attn}(\text{LN}_1(x))
$$

$$
 x'' = x' + \text{MLP}(\text{LN}_2(x'))
$$

That is the full story.
Normalize.
Compute update.
Add it back.
Repeat.

### Why the residual stream matters

The residual stream is the shared highway all components read from and write to.
That means each layer does not erase the old state.
It proposes an update.

This is a huge reason transformers are so interpretable.
You can often treat components as adding relatively localized contributions to a shared space.

### ASCII picture of the residual stream

```text
embed + pos
   |
   +--> Block 0 attention writes update
   |
   +--> Block 0 MLP writes update
   |
   +--> Block 1 attention writes update
   |
   +--> Block 1 MLP writes update
   |
  ...
   |
 final residual
```

### Implementation

```python
class TransformerBlock(nn.Module):
    def __init__(self, cfg: TransformerConfig):
        super().__init__()
        self.ln1 = LayerNorm(cfg)
        self.attn = Attention(cfg)
        self.ln2 = LayerNorm(cfg)
        self.mlp = MLP(cfg)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Attention reads a normalized view of the residual stream
        x = x + self.attn(self.ln1(x))

        # MLP reads the updated residual stream
        x = x + self.mlp(self.ln2(x))
        return x
```

### A tiny forward-pass trace

Suppose:

- `x` starts with shape `(2, 5, 64)`
- attention output also has shape `(2, 5, 64)`
- MLP output also has shape `(2, 5, 64)`

Then the addition works because shapes match exactly.

That matching is not optional.
Residual addition is the glue holding the architecture together.

### Why two LayerNorms?

Because attention and MLP are different sublayers.
Each gets its own normalized input.
That gives the model freedom to stabilize each pathway separately.

---

## 1.9 Full Model & Unembedding

A full GPT-2 style model stacks many transformer blocks.
Then it applies a final LayerNorm.
Then it projects from residual space back to vocabulary space.

### The unembedding

The **unembedding** matrix converts a hidden vector into logits.
If embedding is the entrance to model space, unembedding is the exit.

We usually denote the unembedding matrix by $W_U$.
Its shape is:

$$
(d_{model}, d_{vocab})
$$

Given final residual stream $r$, logits are:

$$
\text{logits} = r W_U + b_U
$$

### Full implementation

```python
class Transformer(nn.Module):
    def __init__(self, cfg: TransformerConfig):
        super().__init__()
        self.cfg = cfg
        self.embed = Embed(cfg)
        self.blocks = nn.ModuleList([
            TransformerBlock(cfg) for _ in range(cfg.n_layers)
        ])
        self.ln_final = LayerNorm(cfg)
        self.W_U = nn.Parameter(torch.empty(cfg.d_model, cfg.d_vocab))
        self.b_U = nn.Parameter(torch.zeros(cfg.d_vocab))
        nn.init.normal_(self.W_U, std=cfg.init_range)

        if cfg.tie_embeddings:
            # We will optionally share weights later.
            # For now, initialization is separate.
            pass

    def forward(self, tokens: torch.Tensor) -> torch.Tensor:
        # tokens shape: (batch, seq)
        x = self.embed(tokens)

        for block in self.blocks:
            x = block(x)

        x = self.ln_final(x)
        logits = torch.einsum("bsd,dv->bsv", x, self.W_U) + self.b_U
        return logits
```

### Computing the next-token loss

A language model predicts the next token.
So we compare logits at positions `0..seq-2` against target tokens at positions `1..seq-1`.

```python
def next_token_loss(logits: torch.Tensor, tokens: torch.Tensor) -> torch.Tensor:
    # logits: (batch, seq, d_vocab)
    # tokens: (batch, seq)
    logit_preds = logits[:, :-1, :]
    targets = tokens[:, 1:]

    return nn.functional.cross_entropy(
        logit_preds.reshape(-1, logit_preds.size(-1)),
        targets.reshape(-1),
    )
```

### Why shift the targets?

If the prompt is:

```text
I love mech interp
```

then at each position the model should predict the next token.
It is not trying to reconstruct the current token.
It is learning continuation.

---

## 1.10 Training & Verification

Having a forward pass is not enough.
We want to know:

1. can the model train?
2. do the outputs match a trusted reference when weights are copied?

### Minimal training loop

```python
from torch.optim import AdamW

model = Transformer(mini_cfg).to(device)
optimizer = AdamW(model.parameters(), lr=1e-3)

for step, tokens in enumerate(train_loader):
    tokens = tokens.to(device)
    logits = model(tokens)
    loss = next_token_loss(logits, tokens)

    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

    if step % 100 == 0:
        print(f"step={step}, loss={loss.item():.4f}")
```

### What should you expect early in training?

At the start:

- loss should be high
- predictions should be mostly nonsense
- gradients should be finite

Over time:

- loss should trend downward
- samples should become more structured
- training should not explode into `nan`

If loss becomes `nan`, check:

- mask values
- LayerNorm implementation
- learning rate too high
- wrong dtype or device mixups

### Verification against a reference model

A good sanity check is to copy weights from a known GPT-2 implementation and compare logits.
If two implementations receive the same tokens and same weights, their outputs should match closely.

The workflow is:

1. load a reference model
2. map reference weights to your parameter names
3. run a short prompt through both models
4. compare logits with `torch.allclose`

Pseudo-code:

```python
with torch.no_grad():
    my_logits = my_model(tokens)
    ref_logits = ref_model(tokens).logits

max_diff = (my_logits - ref_logits).abs().max().item()
print("max difference:", max_diff)
```

If the difference is small, your implementation is probably correct.
If it is large, the most likely culprits are:

- transposed weights
- wrong mask direction
- LayerNorm mismatch
- position embedding indexing mistakes
- forgetting final LayerNorm

### Weight tying

**Weight tying** means reusing the embedding matrix for the unembedding.
In the simplest tied version:

$$
W_U = W_E^T
$$

Why do this?

- fewer parameters
- often better performance
- elegant symmetry between entering and leaving token space

### Implementing weight tying

```python
class Transformer(nn.Module):
    def __init__(self, cfg: TransformerConfig):
        super().__init__()
        self.cfg = cfg
        self.embed = Embed(cfg)
        self.blocks = nn.ModuleList([TransformerBlock(cfg) for _ in range(cfg.n_layers)])
        self.ln_final = LayerNorm(cfg)
        self.b_U = nn.Parameter(torch.zeros(cfg.d_vocab))

        if not cfg.tie_embeddings:
            self.W_U = nn.Parameter(torch.empty(cfg.d_model, cfg.d_vocab))
            nn.init.normal_(self.W_U, std=cfg.init_range)

    def forward(self, tokens: torch.Tensor) -> torch.Tensor:
        x = self.embed(tokens)
        for block in self.blocks:
            x = block(x)
        x = self.ln_final(x)

        W_U = self.embed.W_E.weight.T if self.cfg.tie_embeddings else self.W_U
        logits = torch.einsum("bsd,dv->bsv", x, W_U) + self.b_U
        return logits
```

### Why interpretability people care about weight tying

Because embedding and unembedding directions are central objects in analysis.
If they are tied, the geometry becomes a bit cleaner.
It also means the same token directions can matter both at input and output.

---

## 1.11 Sampling Methods

Once the model produces logits, we need a strategy to turn logits into tokens.
This is called **decoding** or **sampling**.

Different strategies produce different text behavior.

### Step 0: probabilities from logits

Given logits $z$, probabilities are:

$$
p_i = \frac{e^{z_i}}{\sum_j e^{z_j}}
$$

That is just softmax.

### Greedy decoding

**Greedy decoding** picks the token with highest logit every time.

```python
def sample_greedy(logits: torch.Tensor) -> torch.Tensor:
    return logits.argmax(dim=-1)
```

Pros:

- simple
- deterministic
- often good for debugging

Cons:

- can be repetitive
- can get stuck in bland loops

### Temperature sampling

**Temperature** rescales logits before softmax.

$$
\text{scaled logits} = \frac{z}{T}
$$

where $T$ is the temperature.

- low temperature (`T < 1`) makes distribution sharper
- high temperature (`T > 1`) makes distribution flatter

```python
def sample_temperature(logits: torch.Tensor, temperature: float = 1.0) -> torch.Tensor:
    scaled = logits / temperature
    probs = torch.softmax(scaled, dim=-1)
    return torch.multinomial(probs, num_samples=1).squeeze(-1)
```

### Top-k sampling

**Top-k** keeps only the `k` highest-probability tokens and renormalizes among them.

Why use it?
Because the tail of the distribution often contains junk tokens.

```python
def sample_top_k(logits: torch.Tensor, k: int = 50) -> torch.Tensor:
    topk_vals, topk_idx = torch.topk(logits, k=k, dim=-1)
    probs = torch.softmax(topk_vals, dim=-1)
    sample_in_topk = torch.multinomial(probs, num_samples=1)
    return topk_idx.gather(-1, sample_in_topk).squeeze(-1)
```

### Top-p (nucleus) sampling

**Top-p** keeps the smallest set of tokens whose cumulative probability mass reaches `p`.

Why is this nice?
Because the number of kept tokens adapts to uncertainty.

- if distribution is sharp, keep only a few tokens
- if distribution is broad, keep more

```python
def sample_top_p(logits: torch.Tensor, p: float = 0.9) -> torch.Tensor:
    sorted_logits, sorted_idx = torch.sort(logits, descending=True, dim=-1)
    sorted_probs = torch.softmax(sorted_logits, dim=-1)
    cumulative_probs = sorted_probs.cumsum(dim=-1)

    keep_mask = cumulative_probs <= p
    keep_mask[..., 0] = True

    filtered_logits = sorted_logits.masked_fill(~keep_mask, float("-inf"))
    filtered_probs = torch.softmax(filtered_logits, dim=-1)
    sample_in_sorted = torch.multinomial(filtered_probs, num_samples=1)
    return sorted_idx.gather(-1, sample_in_sorted).squeeze(-1)
```

### Autoregressive generation loop

**Autoregressive** means the model generates one token at a time, feeding its own outputs back in.

```python
def generate(model, tokens, max_new_tokens, sampler):
    model.eval()
    for _ in range(max_new_tokens):
        ctx = tokens[:, -model.cfg.n_ctx:]
        logits = model(ctx)
        next_logits = logits[:, -1, :]
        next_token = sampler(next_logits).unsqueeze(-1)
        tokens = torch.cat([tokens, next_token], dim=-1)
    return tokens
```

### Worked decoding example

Suppose the next-token logits correspond to probabilities:

- `dog`: 0.60
- `cat`: 0.25
- `fish`: 0.10
- `microscope`: 0.05

Then:

- greedy always picks `dog`
- temperature with high `T` sometimes picks `cat` or `fish`
- top-k with `k=2` samples only `dog` or `cat`
- top-p with `p=0.85` keeps `dog` and `cat` because `0.60 + 0.25 = 0.85`

---

## Pulling the whole implementation together

Here is a compact reference version of the model skeleton.

```python
class GPT2FromScratch(nn.Module):
    def __init__(self, cfg: TransformerConfig):
        super().__init__()
        self.cfg = cfg
        self.embed = Embed(cfg)
        self.blocks = nn.ModuleList([TransformerBlock(cfg) for _ in range(cfg.n_layers)])
        self.ln_final = LayerNorm(cfg)
        self.b_U = nn.Parameter(torch.zeros(cfg.d_vocab))

        if cfg.tie_embeddings:
            self.W_U = None
        else:
            self.W_U = nn.Parameter(torch.empty(cfg.d_model, cfg.d_vocab))
            nn.init.normal_(self.W_U, std=cfg.init_range)

    def forward(self, tokens: torch.Tensor) -> torch.Tensor:
        x = self.embed(tokens)
        for block in self.blocks:
            x = block(x)
        x = self.ln_final(x)

        W_U = self.embed.W_E.weight.T if self.cfg.tie_embeddings else self.W_U
        logits = torch.einsum("bsd,dv->bsv", x, W_U) + self.b_U
        return logits
```

This is already enough structure for later interpretability work.

### What you should now be able to explain

Try saying these out loud:

- why attention needs queries, keys, and values
- why causal masking is necessary
- why the MLP expands to `4 * d_model`
- why residual connections preserve a shared running state
- why unembedding maps hidden states to vocabulary logits

If those all feel clear, you are ready for the interpretability chapters.

---

## Exercises

The exercises are woven into the chapter on purpose.
Doing them is part of learning, not an optional appendix.

Legend:

- 🟢 = warm-up
- 🟡 = core implementation
- 🔴 = stretch challenge

### 🟢 Exercise 1: Explain `d_model`

In one or two sentences, explain what `d_model` means.
Then say why interpretability researchers care about it.

<details><summary>Solution</summary>

`d_model` is the width of the residual stream, meaning the number of features available to represent each token position. Interpretability researchers care because many features, directions, head outputs, and probe directions all live in this shared vector space.

</details>

### 🟢 Exercise 2: Compute shapes by hand

Suppose:

- batch = 3
- seq = 8
- `d_model = 64`
- `n_heads = 4`
- `d_head = 16`

What are the shapes of:

1. the residual stream
2. queries after projection
3. attention scores
4. attention output after recombining heads

<details><summary>Solution</summary>

1. Residual stream: `(3, 8, 64)`
2. Queries: `(3, 8, 4, 16)`
3. Attention scores: `(3, 4, 8, 8)` because each head compares every destination token to every source token
4. Final attention output: `(3, 8, 64)` so it can be added back to the residual stream

</details>

### 🟢 Exercise 3: Trace a forward pass

Write the sequence of major steps from token IDs to logits in plain English.
No code.
Just the pipeline.

<details><summary>Solution</summary>

Token IDs are converted to token embeddings, positional embeddings are added, the combined vectors enter the residual stream, each transformer block applies LayerNorm then attention then a residual addition, then LayerNorm then MLP then another residual addition, the final residual stream is normalized one more time, and the result is projected through the unembedding matrix to produce logits over the vocabulary.

</details>

### 🟢 Exercise 4: Why not attend to the future?

Explain why a causal language model must mask future positions during training.

<details><summary>Solution</summary>

A causal language model is trained to predict the next token from previous tokens only. If it could attend to future positions, it could cheat by reading the answer directly, so the learned behavior would not match the real generation setting.

</details>

### 🟢 Exercise 5: Residual addition intuition

Why is `x = x + update` more useful than replacing `x` with `update`?

<details><summary>Solution</summary>

Residual addition preserves the old information while letting a sublayer add a correction or new feature. This makes optimization easier and gives later components access to both older and newer information in the same shared space.

</details>

### 🟡 Exercise 6: Implement LayerNorm

Write a PyTorch function `layer_norm(x, eps)` that normalizes across the last dimension and returns the normalized tensor without learned parameters.

<details><summary>Solution</summary>

```python
def layer_norm(x: torch.Tensor, eps: float = 1e-5) -> torch.Tensor:
    mean = x.mean(dim=-1, keepdim=True)
    var = x.var(dim=-1, keepdim=True, unbiased=False)
    return (x - mean) / torch.sqrt(var + eps)
```

</details>

### 🟡 Exercise 7: Implement a causal mask

Create a function that returns a boolean causal mask of shape `(seq, seq)` where masked future positions are `True`.

<details><summary>Solution</summary>

```python
def causal_mask(seq: int, device=None) -> torch.Tensor:
    return torch.triu(
        torch.ones(seq, seq, dtype=torch.bool, device=device),
        diagonal=1,
    )
```

</details>

### 🟡 Exercise 8: Debug a shape error

You expected attention scores of shape `(batch, n_heads, seq, seq)`.
Instead you got `(batch, seq, n_heads, seq)`.
What axis order mistake probably happened?

<details><summary>Solution</summary>

The most likely mistake is that the head axis and destination-sequence axis were left in the wrong order during the `einsum` or transpose step. You probably produced `(batch, dest_seq, head, src_seq)` instead of moving the head axis before the two sequence axes.

</details>

### 🟡 Exercise 9: Implement greedy decoding

Write a one-line PyTorch expression that converts next-token logits of shape `(batch, d_vocab)` into token IDs using greedy decoding.

<details><summary>Solution</summary>

```python
next_token = logits.argmax(dim=-1)
```

</details>

### 🟡 Exercise 10: Add comments to attention code

Take the annotated attention implementation from this chapter and add one short comment above each major step explaining what that step means conceptually.

<details><summary>Solution</summary>

A good answer includes comments like:

- "project residual stream into Q/K/V spaces"
- "compare queries to keys to decide where to look"
- "mask future tokens so generation stays causal"
- "turn scores into attention probabilities"
- "mix value vectors using those probabilities"
- "project per-head outputs back into residual space"

The exact wording can vary.
The important part is tying each code step to a conceptual role.

</details>

### 🔴 Exercise 11: Implement efficient attention

Rewrite attention using `torch.nn.functional.scaled_dot_product_attention` or a batched matmul implementation.
Compare the code readability and speed with the `einsum` version.

<details><summary>Solution</summary>

One possible implementation is:

```python
import torch.nn.functional as F

q = torch.einsum("bsd,hdf->bshf", x, self.W_Q).permute(0, 2, 1, 3)
k = torch.einsum("bsd,hdf->bshf", x, self.W_K).permute(0, 2, 1, 3)
v = torch.einsum("bsd,hdf->bshf", x, self.W_V).permute(0, 2, 1, 3)

z = F.scaled_dot_product_attention(q, k, v, is_causal=True)
z = z.permute(0, 2, 1, 3)
out = torch.einsum("bshf,hfd->bsd", z, self.W_O) + self.b_O
```

This is usually faster on modern hardware, though the explicit `einsum` version can be easier to align with the math while learning.

</details>

### 🔴 Exercise 12: Add rotary embeddings

Learn what **rotary positional embeddings** are and replace learned positional embeddings with a rotary scheme inside attention.
What changes conceptually?

<details><summary>Solution</summary>

Rotary embeddings inject position information by rotating query and key vectors in paired dimensions rather than adding a learned position vector to the residual stream. Conceptually, this means relative position information enters directly into attention similarity calculations, which can improve extrapolation to longer contexts in some settings.

</details>

### 🔴 Exercise 13: Implement weight tying cleanly

Modify the model so `W_U` is never stored as a separate parameter when `tie_embeddings=True`.
Then verify that gradients still flow to the embedding matrix.

<details><summary>Solution</summary>

A clean pattern is:

```python
if cfg.tie_embeddings:
    self.W_U = None
else:
    self.W_U = nn.Parameter(torch.empty(cfg.d_model, cfg.d_vocab))
```

and in `forward`:

```python
W_U = self.embed.W_E.weight.T if self.cfg.tie_embeddings else self.W_U
```

Because `self.embed.W_E.weight` is used directly in the computation graph, gradients from the logits flow back into the embedding matrix normally.

</details>

---

## Chapter summary

You built the conceptual skeleton of a GPT-2 style transformer.

You now know:

- how embeddings create the initial residual stream
- how LayerNorm stabilizes inputs
- how attention moves information across positions
- how MLPs compute nonlinear features at each position
- how residual connections let components keep adding updates
- how unembedding turns hidden states into logits
- how training and sampling sit on top of the forward pass

That is enough foundation to start doing mechanistic interpretability.
In the next chapter, we will switch from building the engine to opening the hood while it runs.
