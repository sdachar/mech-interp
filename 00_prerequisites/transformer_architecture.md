# Transformer Architecture

**Cross-links:**
- [textbook/01_transformer_from_scratch.md](../textbook/01_transformer_from_scratch.md)
- [notebooks/01_transformer_from_scratch.ipynb](../notebooks/01_transformer_from_scratch.ipynb)
- [cheatsheets/01_transformer_from_scratch.md](../cheatsheets/01_transformer_from_scratch.md)

Transformers can look like a wall of boxes, arrows, and mysterious matrices.
But under the hood, the core job is surprisingly simple:

> given the tokens so far, predict the next token

Everything in the architecture exists to help with that one task.
This chapter explains *why* each part exists before we get into *how* it works.
We will build it up the way you might build a machine on a workbench:

1. start from the overall job
2. figure out how text becomes numbers
3. let tokens share information with attention
4. refine that information with MLPs
5. keep information flowing through residual connections
6. turn the final state back into next-token probabilities

> **Jargon check:**
> - A **token** is a chunk of text, often a subword.
> - A **logit** is a raw score before softmax turns scores into probabilities.
> - A **layer** is one repeated block of computation.
> - The **residual stream** is the running vector state passed through the model.

---

## 1. The Big Picture

What problem does a transformer solve?

A language model sees a sequence like:

```text
The cat sat on the
```

and tries to predict what comes next.
Maybe:

- `mat`
- `floor`
- `chair`

The model assigns scores to all tokens in its vocabulary.
Then those scores become probabilities.

### High-level data flow

At the highest level, the computation is:

```text
tokens -> token IDs -> vectors -> many layers of mixing and editing -> logits -> probabilities
```

That is it.
Of course, each arrow hides a lot.
But keeping this simple story in your head is useful.

### Mermaid diagram: overall architecture

```mermaid
flowchart LR
    T[Input text tokens] --> I[Token IDs]
    I --> E[Token embeddings + positional information]
    E --> B[Stack of transformer blocks]
    B --> U[Unembedding to logits]
    U --> S[Softmax probabilities]
    S --> N[Sample next token]
```

### Intuition-first picture

Think of the model as a tower of collaborative editors.

- The embedding layer gives each token a starting meaning vector.
- Attention lets tokens look at other tokens.
- MLPs refine or add features.
- Residual connections preserve a shared workspace.
- The unembedding asks: which vocabulary words match the final state best?

### Why this matters for mechanistic interpretability

Mechanistic interpretability studies not just *what* the model predicts, but *how each part contributes*.
So we need to understand the architecture as a pipeline of reusable sub-computations.

---

## 2. Tokenization & Embeddings

Before a transformer can think about text, it needs text turned into numbers.

### What is a token?

A **token** is a chunk of text the model works with.
It is not always a full word.
It might be:

- a character
- a whole word
- a subword piece
- punctuation
- whitespace-plus-word combinations

Modern language models usually use **subword tokenization**.
That means common fragments like `ing`, `un`, or `tion` can become reusable pieces.

### Why not just use words?

Because natural language is messy.
If we used only full words, we would need a huge vocabulary and would still struggle with rare or new words.
Subwords solve that.

### BPE intuition

**BPE** stands for **byte pair encoding**.
It is a tokenization method that starts from small pieces and repeatedly merges common pairs.
The result is a vocabulary of reusable chunks.

### Vocabulary size

A **vocabulary** is the set of all tokens the model knows.
GPT-2 has 50,257 tokens in its vocabulary.
That means every token ID is an integer from a set of size 50,257.

### A tiny ASCII token table

```text
+---------+----------+
| TokenID | Token    |
+---------+----------+
| 15496   | Hello    |
|  995    | world    |
|   11    | ,        |
|  318    | is       |
|  257    | a        |
|  262    | the      |
+---------+----------+
```

Exact token IDs vary by tokenizer details, but the core idea is stable.

### Token to index

Suppose the tokenizer turns:

```text
Hello world
```

into token IDs like:

```text
[15496, 995]
```

Conceptually, you can imagine each token as a **one-hot vector**.

> **Jargon check:** A **one-hot vector** is a vector that is 0 everywhere except one position, which is 1.

So if the vocabulary had size 5, then token 2 might be:

$$
[0,0,1,0,0]
$$

In practice, we do not literally carry giant one-hot vectors around.
Instead, we use them as a conceptual stepping stone.

### The embedding matrix

The **embedding matrix** turns token identities into dense vectors.
If:

- vocabulary size = $V$
- model width = $d_{model}$

then the embedding matrix has shape:

$$
(V, d_{model})
$$

Each row is the vector for one token.

So looking up a token ID is like selecting a row of that matrix.

### Worked example: tiny embeddings

Suppose our vocabulary has tokens:

- `Hello`
- `world`
- `cat`
- `sat`

and embedding dimension $d_{model}=4$.

Maybe the embedding matrix includes:

```text
Hello -> [ 0.8,  0.1, -0.4,  1.2]
world -> [ 0.2,  1.1,  0.3, -0.7]
cat   -> [ 1.0, -0.5,  0.6,  0.9]
sat   -> [-0.3,  0.7,  1.4,  0.2]
```

Then:

```text
Hello world
```

becomes the two vectors:

```text
[ 0.8, 0.1, -0.4, 1.2]
[ 0.2, 1.1,  0.3,-0.7]
```

### Why embeddings matter

Embeddings are where symbolic text becomes geometric.
From this point onward, the model mostly manipulates vectors.

Words with similar usage patterns often get embeddings in similar directions.
That is why geometry becomes meaningful.

### Mermaid diagram: token lookup

```mermaid
flowchart LR
    T[Token 'Hello'] --> ID[Token ID 15496]
    ID --> EM[Embedding matrix row lookup]
    EM --> V[Dense vector in d_model space]
```

---

## 3. Positional Encodings

If attention only looked at token content, then the sequence:

```text
cat sat mat
```

would contain the same set of tokens as:

```text
mat sat cat
```

But order clearly matters.
So the model needs position information.

### Why order matters

Without position, attention is basically permutation-invariant.
That means it cannot tell which token came first.
Language absolutely depends on order.

### Sinusoidal positional encodings

The original transformer paper used sinusoidal position vectors.
The formula is:

$$
PE(pos, 2i) = \sin\left(\frac{pos}{10000^{2i/d}}\right)
$$

$$
PE(pos, 2i+1) = \cos\left(\frac{pos}{10000^{2i/d}}\right)
$$

This produces a structured pattern of waves at different frequencies.

### Why sinusoids are clever

They let the model represent position continuously and make relative shifts easier to infer.
Nearby positions have related encodings.
Different frequencies help represent both short-range and long-range structure.

### Learned positional embeddings

GPT-2 does not use sinusoidal encodings.
It uses **learned positional embeddings**.
That means position 0 has a learned vector, position 1 has another learned vector, and so on.

So for GPT-2:

- token embedding says *what* the token is
- positional embedding says *where* it is

### Adding position to token embeddings

For token at position $p$:

$$
residual_0 = token\_embedding + positional\_embedding
$$

This sum becomes the first residual stream state.

### Intuition

You can think of the token embedding as the word's identity card.
You can think of the positional embedding as a sticky note telling you where in the sentence it sits.
Add them together, and each token enters the model carrying both kinds of information.

### Mermaid diagram: adding position

```mermaid
flowchart TD
    T[Token embedding] --> A[Add]
    P[Positional embedding] --> A
    A --> R[Initial residual stream vector]
```

---

## 4. Self-Attention: The Heart of the Transformer

Self-attention is the mechanism that made transformers famous.
Its job is simple to say:

> let each token look at other tokens and decide which ones matter right now

### Motivation

When predicting the next word, the token at the current position may need information from:

- the subject of the sentence
- a matching quotation mark
- the earlier part of a copied phrase
- the object of a verb

A fixed local window is too rigid.
We want dynamic lookup.
Self-attention gives that.

### A helpful analogy: queries, keys, and values

Imagine a library.

- A **query** is what you are looking for.
- A **key** is the label used to match against that query.
- A **value** is the content you retrieve if there is a good match.

In attention:

- each token produces a query vector $Q$
- each token also produces a key vector $K$
- each token also produces a value vector $V$

Then a token uses its query to score all keys.
Those scores decide how much of each value to gather.

### Step 1: Compute Q, K, V projections

Suppose each token embedding has dimension 4.
We multiply by three learned matrices:

$$
Q = XW_Q, \quad K = XW_K, \quad V = XW_V
$$

where:

- $X$ is the matrix of input token vectors
- $W_Q, W_K, W_V$ are learned weight matrices

### Tiny worked projection example

Suppose one token vector is:

$$
x = [1, 0, 1, 2]
$$

and suppose

$$
W_Q = \begin{bmatrix}
1 & 0 \\
0 & 1 \\
1 & 1 \\
0 & 1
\end{bmatrix}
$$

Then:

$$
q = xW_Q
$$

Compute it coordinate by coordinate:

First output coordinate:

$$
1\cdot 1 + 0\cdot 0 + 1\cdot 1 + 2\cdot 0 = 2
$$

Second output coordinate:

$$
1\cdot 0 + 0\cdot 1 + 1\cdot 1 + 2\cdot 1 = 3
$$

So:

$$
q = [2,3]
$$

The exact numbers are not the point.
The point is that Q, K, and V are learned linear views of the same token.
Each view serves a different role.

### Step 2: Compute attention scores

Once we have all queries and keys, we compute:

$$
QK^T
$$

This gives a score for every query-key pair.
Then we scale:

$$
\frac{QK^T}{\sqrt{d_k}}
$$

where $d_k$ is the key dimension.

### Why divide by $\sqrt{d_k}$?

Because as vector dimension grows, raw dot products tend to get larger.
Scaling keeps the numbers in a more stable range so softmax does not become too peaky too early.

### Step 3: Softmax to get attention weights

For each token, we apply softmax across the score row:

$$
\text{AttnWeights} = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)
$$

Now each row is a probability distribution over source positions.

### Step 4: Weighted sum of values

Finally, we use those weights to mix value vectors:

$$
\text{Attention}(Q,K,V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

Each output token becomes a weighted average of the value vectors.

### Full worked example: "The cat sat"

Let us do a toy version with 3 tokens and tiny 2D Q/K/V vectors.

Tokens:

```text
1: The
2: cat
3: sat
```

Suppose the query vectors are:

$$
Q = \begin{bmatrix}
1 & 0 \\
1 & 1 \\
0 & 1
\end{bmatrix}
$$

Suppose the key vectors are:

$$
K = \begin{bmatrix}
1 & 0 \\
1 & 1 \\
0 & 1
\end{bmatrix}
$$

Then:

$$
QK^T = \begin{bmatrix}
1 & 1 & 0 \\
1 & 2 & 1 \\
0 & 1 & 1
\end{bmatrix}
$$

Since $d_k=2$, divide by $\sqrt{2}\approx1.414$:

$$
\frac{QK^T}{\sqrt{2}} \approx
\begin{bmatrix}
0.71 & 0.71 & 0.00 \\
0.71 & 1.41 & 0.71 \\
0.00 & 0.71 & 0.71
\end{bmatrix}
$$

Apply softmax row-wise.
Approximating:

- Row 1 -> $[0.40, 0.40, 0.20]$
- Row 2 -> $[0.25, 0.50, 0.25]$
- Row 3 -> $[0.20, 0.40, 0.40]$

Now suppose the value vectors are:

$$
V = \begin{bmatrix}
2 & 0 \\
0 & 3 \\
1 & 1
\end{bmatrix}
$$

For token 2, the output is approximately:

$$
0.25[2,0] + 0.50[0,3] + 0.25[1,1]
$$

$$
= [0.5,0] + [0,1.5] + [0.25,0.25] = [0.75,1.75]
$$

That means token 2 has gathered information from all three tokens, weighted by relevance.

### ASCII attention heatmap

```text
          attends to
          The   cat   sat
The       0.40  0.40  0.20
cat       0.25  0.50  0.25
sat       0.20  0.40  0.40
```

Darker attention in a real heatmap would usually mean larger weights.

### Causal masking

A language model should not peek at future tokens.
When predicting token 3, it can look at tokens 1 and 2, but not 4 or 5.

So before softmax, we add a **causal mask** that sets future positions to a huge negative number.
That makes their softmax probability effectively zero.

### ASCII causal mask

```text
Allowed positions for 4-token sequence:

[1 0 0 0]
[1 1 0 0]
[1 1 1 0]
[1 1 1 1]
```

### Mermaid diagram: attention flow

```mermaid
flowchart TD
    X[Input token vectors X] --> Q[Q = XW_Q]
    X --> K[K = XW_K]
    X --> V[V = XW_V]
    Q --> S[QK^T / sqrt(d_k)]
    K --> S
    S --> M[Apply causal mask]
    M --> W[Softmax attention weights]
    W --> O[Weighted sum with V]
    V --> O
```

### Why self-attention matters for mech interp

Attention heads often do specialized jobs.
Some heads:

- copy earlier tokens
- attend to matching brackets
- track induction patterns
- move information between positions

Because attention has a clear read-then-write structure, it is one of the most interpretable parts of the transformer.

---

## 5. Multi-Head Attention

A single attention pattern is useful.
But one pattern is not enough.
Different relations matter at the same time.

### Why multiple heads?

One token may need to:

- look back to the subject for grammar
- look back to a previous mention for identity
- look nearby for phrase structure
- copy punctuation patterns

A single head would have to blur all those goals together.
Multiple heads let the model maintain parallel perspectives.

### Parallel perspectives intuition

You can think of each head as asking its own question.

- Head 1: who is the subject?
- Head 2: what noun phrase are we inside?
- Head 3: are we copying a repeated pattern?
- Head 4: where is the previous quotation mark?

This is not literally how they are labeled internally, but it captures the spirit.

### Formula

If we have heads $head_1, \dots, head_h$, then:

$$
\text{MultiHead} = \text{Concat}(head_1, \dots, head_h)W_O
$$

where:

- each head does its own attention computation
- their outputs are concatenated
- a final output matrix $W_O$ mixes them back together

### GPT-2 small example

GPT-2 small has:

- 12 attention heads per layer
- $d_{model}=768$
- head dimension 64

Since $12 \times 64 = 768$, the heads together cover the full model width.

### Why the output projection matters

After concatenation, the model uses $W_O$ to mix the head outputs into the residual stream.
So a head does not act alone.
It writes through the output projection.

### Mechanistic interpretability angle

A lot of classic transformer circuit work studies individual heads.
But many real computations involve:

- one head moving information
- another head cleaning it up
- an MLP transforming it later

So multi-head attention is both modular and collaborative.

---

## 6. The MLP / Feed-Forward Layer

Attention lets tokens communicate.
The MLP lets each position do more local processing.

### Structure

Inside a transformer block, the MLP usually looks like:

$$
\text{MLP}(x) = W_{out} \, \phi(W_{in}x + b_{in}) + b_{out}
$$

where:

- $W_{in}$ expands dimension
- $\phi$ is an activation function
- $W_{out}$ contracts dimension back down

In plain English:

```text
Linear -> activation -> Linear
```

### Fan out, fan in

A common pattern is to expand by about 4x.
For GPT-2 small:

- input width = 768
- hidden width = 3072

So the MLP:

- fans out into a larger hidden space
- applies a nonlinearity
- compresses back into the residual stream width

### Why expand?

The larger intermediate space gives the model room to represent many candidate features before compressing the useful result back down.

### GELU vs ReLU

Two common activation functions are:

- **ReLU**: $\max(0,x)$
- **GELU**: a smoother gating function used in GPT-style models

GELU often works better in transformers because it is less abrupt than ReLU.

### What MLPs contribute

A good first intuition is:

- attention moves information between positions
- MLPs transform information within a position

This is oversimplified, but useful.

### MLPs as key-value memories intuition

A famous interpretability intuition is that MLP neurons can act a bit like key-value memories.

- certain input patterns activate certain hidden neurons
- those neurons then write specific directions back into the residual stream

That is not the only way to think about them.
But it is a productive one.

### Why MLPs matter

If attention is the routing system, MLPs are often the content editors.
They can detect combinations of features and then write refined features back out.

---

## 7. Residual Stream & LayerNorm

This section is critical for mechanistic interpretability.
If there is one concept to keep especially close, it is the residual stream.

### Residual connection

A residual connection adds the input back in:

$$
x + \text{sublayer}(x)
$$

That means a block does not have to overwrite the current state.
It can add an update.

### Why residuals help

Residual connections help for at least three reasons:

1. **Gradient flow**: training deep networks is easier.
2. **Information preservation**: old information can keep traveling forward.
3. **Modularity**: each component can write an additive contribution.

### Residual stream as an information highway

The residual stream is the running state that moves upward through the model.
Attention heads and MLPs both read from it and write to it.

A very useful mental model is:

```text
shared whiteboard
```

Each component can:

- read what is already on the whiteboard
- add its own note
- leave the result for later components

### LayerNorm

**Layer normalization** rescales a vector to have mean 0 and variance 1, then applies learned scale and shift.

Very roughly:

$$
\text{LayerNorm}(x) = \gamma \frac{x - \mu}{\sigma} + \beta
$$

where:

- $\mu$ is the mean of coordinates in the vector
- $\sigma$ is the standard deviation
- $\gamma$ and $\beta$ are learned parameters

### Why normalize?

Because it keeps activations in a stable range and makes optimization easier.
It also affects which directions are emphasized.

### Residual stream diagram

```mermaid
flowchart TD
    R0[Residual stream in] --> LN1[LayerNorm]
    LN1 --> A[Attention]
    A --> ADD1[Add back to residual]
    R0 --> ADD1
    ADD1 --> R1[Updated residual]
    R1 --> LN2[LayerNorm]
    LN2 --> M[MLP]
    M --> ADD2[Add back to residual]
    R1 --> ADD2
    ADD2 --> R2[Residual stream out]
```

### Why this is central in mech interp

Many mechanistic stories can be phrased as:

- component reads some directions from residual stream
- component computes something
- component writes new directions back into residual stream
- later component reads those directions

That read/write framing is one of the most useful lenses in the field.

---

## 8. The Unembedding: Getting to Logits

At the end of the transformer stack, we still have vectors.
But we need predictions over vocabulary tokens.
So how do we get from a vector to a word distribution?

### Projecting to vocabulary space

The **unembedding matrix** maps from model width to vocabulary size.
If the final residual vector has shape $d_{model}$ and vocabulary size is $V$, then the unembedding matrix has shape:

$$
(d_{model}, V)
$$

Multiplying gives one score per vocabulary token.
Those scores are the logits.

### Logits vs probabilities

A **logit** is just a raw score.
It does not need to be positive.
It does not need to sum to 1.

Softmax turns logits into probabilities:

$$
p_i = \frac{e^{z_i}}{\sum_j e^{z_j}}
$$

### Temperature, top-k, top-p

When generating text, we often do not just take the most likely token every time.
We may sample.

- **Temperature** scales logits before softmax.
  - low temperature -> sharper, more deterministic
  - high temperature -> flatter, more random
- **Top-k** keeps only the $k$ highest-probability tokens
- **Top-p** keeps the smallest set of tokens whose cumulative probability reaches $p$

### Intuition

The final residual vector can be thought of as the model's current best guess about what should come next.
The unembedding asks:

> which vocabulary directions does this state align with most strongly?

That is another dot-product-style story.

---

## 9. Putting It All Together

Let us zoom back out.
A single transformer block typically does:

1. read the current residual stream
2. use attention to gather information from other positions
3. add the result back to residual stream
4. use MLP to transform features at each position
5. add that result back too

Then we repeat this many times.

### Full forward pass diagram

```mermaid
flowchart TD
    A[Token IDs] --> B[Token embeddings]
    C[Positional embeddings] --> D[Add token + position]
    B --> D
    D --> R0[Residual stream layer 0]
    R0 --> L1[Transformer block 1]
    L1 --> R1[Residual stream layer 1]
    R1 --> L2[Transformer block 2]
    L2 --> R2[Residual stream layer 2]
    R2 --> DOTS[...]
    DOTS --> LN[Final LayerNorm]
    LN --> U[Unembedding]
    U --> G[Logits]
    G --> P[Softmax probabilities]
    P --> N[Next token]
```

### GPT-2 small specs

GPT-2 small has:

- 12 layers
- 12 heads per layer
- $d_{model}=768$
- context length 1024
- vocabulary size 50,257

These numbers are useful reference points.

### Parameter count calculation intuition

A rough parameter count comes from adding:

- token embeddings
- positional embeddings
- attention projection matrices per layer
- MLP matrices per layer
- layer norm parameters
- unembedding matrix

For GPT-2 small, this totals about 124 million parameters.

### Very rough back-of-the-envelope

For one layer:

- attention has four main $768 \times 768$ matrices: $W_Q, W_K, W_V, W_O$
- MLP has $768 \times 3072$ and $3072 \times 768$

That already explains why the MLP is such a large chunk of the parameter count.

### Autoregressive generation step by step

**Autoregressive** means the model generates one token at a time, feeding its output back in.

Generation loop:

1. start with prompt tokens
2. run forward pass
3. get logits for next position
4. convert to probabilities
5. choose next token
6. append token to prompt
7. repeat

### Why this matters

This repeated loop is the outer behavior.
Mechanistic interpretability looks inside the forward pass to explain why each next-token distribution looks the way it does.

---

## 10. Worked End-to-End Example

Let us walk through:

```text
The cat sat on the mat
```

We will focus on shapes and roles more than exact giant numbers.

### Step 1: Tokenize

Suppose the text becomes six token IDs:

```text
[464, 3797, 3332, 319, 262, 2603]
```

Exact IDs are illustrative.
The important part is sequence length 6.

### Step 2: Embedding lookup

If $d_{model}=768$, each token becomes a 768-dimensional vector.
So the token embedding output has shape:

$$
(6, 768)
$$

### Step 3: Add positional embeddings

We add a learned 768-dimensional position vector to each token position.
Shape stays:

$$
(6, 768)
$$

This is now the initial residual stream.

### Step 4: Attention in one layer

For one attention head with $d_k=64$:

- $Q$ shape: $(6,64)$
- $K$ shape: $(6,64)$
- $V$ shape: $(6,64)$

Then:

$$
QK^T
$$

has shape:

$$
(6,6)
$$

That is one attention score for every destination-source pair.

After softmax, the attention weights still have shape $(6,6)$.
Multiplying by $V$ gives head output shape:

$$
(6,64)
$$

With 12 heads, concatenate to get:

$$
(6,768)
$$

Then apply $W_O$ and add back to residual stream.

### Step 5: MLP in one layer

Input residual shape:

$$
(6,768)
$$

Expand with first linear layer:

$$
(6,3072)
$$

Apply GELU:

$$
(6,3072)
$$

Project back down:

$$
(6,768)
$$

Add back to residual stream.

### Step 6: Repeat for all layers

After 12 layers, the shape is still:

$$
(6,768)
$$

What changes is the content of those vectors.
They become richer and more context-aware.

### Step 7: Unembedding to logits

Multiply by unembedding matrix to get:

$$
(6, 50257)
$$

For next-token prediction, we mostly care about the final position.
That final position gives a vector of 50,257 logits.

### Step 8: Convert logits to probabilities

Apply softmax over vocabulary dimension.
Now we have a probability distribution over next tokens.
The highest probabilities might be on:

- `.`
- `and`
- `<eos>`

or whatever fits the learned distribution.

### Shape summary table

```text
Input token IDs              : (6,)
Token embeddings             : (6, 768)
+ positional embeddings      : (6, 768)
Per-head Q/K/V               : (6, 64)
Attention score matrix       : (6, 6)
All-head concatenated output : (6, 768)
MLP hidden                   : (6, 3072)
MLP output                   : (6, 768)
Final logits                 : (6, 50257)
```

### What changed conceptually?

At the start, each token mostly knows itself and its position.
After many layers:

- `mat`-related expectations may be stronger after `the`
- subject-verb information may have been integrated
- longer-range dependencies may have been pulled in
- many heads and MLPs may have written useful features into the residual stream

That is the transformer's magic in plain language:

> repeated rounds of information sharing and feature editing turn simple token vectors into context-sensitive predictions

---

## Common mental models that help

### The transformer as a communication system

Attention is routing.
MLPs are local computation.
Residual stream is shared memory.
Unembedding is the decoder back to vocabulary space.

### The transformer as geometry

Everything is vectors and matrices.
Tokens become points in space.
Layers rotate, mix, and refine them.
Predictions come from alignment with vocabulary directions.

### The transformer as a circuit

Specific components do specialized sub-jobs.
Mechanistic interpretability tries to map those sub-jobs.

---

## Exercises

### Exercise 1 🟢

What is the core task of an autoregressive transformer language model?

<details><summary>Solution</summary>
Its core task is to predict the next token given the previous tokens.
Everything in the architecture supports building a good next-token probability distribution.
</details>

### Exercise 2 🟢

What is a token, and why do models often use subword tokens instead of full words?

<details><summary>Solution</summary>
A token is a chunk of text the model processes, often a subword piece.
Subword tokens help keep the vocabulary manageable while still handling rare or novel words by composing them from smaller pieces.
</details>

### Exercise 3 🟢

If a model has vocabulary size $50{,}257$ and model width $768$, what shape does the embedding matrix have?

<details><summary>Solution</summary>
The embedding matrix has shape:
$$
(50257, 768)
$$
Each row stores the vector for one token.
</details>

### Exercise 4 🟡

Why do we need positional information in a transformer?

<details><summary>Solution</summary>
Because attention by itself only compares token content and would not know the order of tokens.
Positional information tells the model where each token appears, which is essential for language.
</details>

### Exercise 5 🟡

In attention, what different jobs do queries, keys, and values play?

<details><summary>Solution</summary>
Queries represent what a destination token is looking for.
Keys represent how source tokens advertise what they contain.
Values are the actual content retrieved once a query-key match is scored.
</details>

### Exercise 6 🟡

Why do we divide attention scores by $\sqrt{d_k}$?

<details><summary>Solution</summary>
Because dot products tend to get larger as dimension increases.
Dividing by $\sqrt{d_k}$ keeps scores in a more stable range so softmax behaves well and training is easier.
</details>

### Exercise 7 🟡

If a sequence has length 10, what shape is the attention score matrix for one head before multiplying by values?

<details><summary>Solution</summary>
It has shape:
$$
(10,10)
$$
There is one score for every destination-source pair.
</details>

### Exercise 8 🟡

What is the main conceptual difference between attention and the MLP?

<details><summary>Solution</summary>
A good first approximation is that attention moves information between positions, while the MLP transforms information within each position.
Attention is about communication; the MLP is about local feature processing.
</details>

### Exercise 9 🔴

Why are residual connections especially important for mechanistic interpretability?

<details><summary>Solution</summary>
They let many components read from and write to a shared residual stream without fully overwriting earlier information.
This makes it natural to analyze model computation as additive updates and feature flow through the network.
</details>

### Exercise 10 🔴

Suppose one attention head strongly attends from the current token to the previous token.
What kind of behavior might that support?

<details><summary>Solution</summary>
It could support copying or using short-range context, such as continuing a phrase, tracking punctuation, or reading the immediately previous word for syntax.
The exact behavior depends on what value information the head carries.
</details>

### Exercise 11 🔴

In GPT-2 small, 12 heads each produce 64-dimensional outputs.
Why does concatenating them give a 768-dimensional vector?

<details><summary>Solution</summary>
Because concatenation places the head outputs side by side.
So the total dimension is:
$$
12 \times 64 = 768
$$
which matches the model width.
</details>

### Exercise 12 🔴

If the final hidden state at the last position has shape $(768,)$ and the unembedding matrix has shape $(768,50257)$, what shape are the logits for that position?

<details><summary>Solution</summary>
The logits have shape:
$$
(50257,)
$$
There is one logit per vocabulary token.
</details>

---

## Chapter recap

The transformer pipeline is now much less mysterious:

- tokenize text
- map tokens to embedding vectors
- add position information
- run repeated attention + MLP blocks with residual connections
- unembed to logits
- turn logits into probabilities and sample

If you want one sentence to remember, use this one:

> A transformer is a stack of vector-processing blocks that repeatedly let tokens exchange information, refine features, and convert the final state into next-token scores.

That is the architectural foundation for all the mechanistic interpretability ideas that follow.

