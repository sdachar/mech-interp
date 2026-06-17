# Intro to Mechanistic Interpretability & TransformerLens

- Related notebook: [../notebooks/02_transformerlens_and_induction_heads.ipynb](../notebooks/02_transformerlens_and_induction_heads.ipynb)
- Cheatsheet: [../cheatsheets/02_transformerlens_and_induction_heads.md](../cheatsheets/02_transformerlens_and_induction_heads.md)

---

## How to read this chapter

Chapter 1 was about building the machine.
This chapter is about learning how to inspect the machine.

Mechanistic interpretability can feel intimidating because the subject mixes:

- deep learning
- linear algebra
- software tooling
- empirical experimentation
- scientific reasoning

So we will keep coming back to one guiding question:

> What algorithm is the model implementing internally?

That question is the north star.
Every hook, cache, attribution score, and ablation is useful only because it helps answer it.

---

## 2.1 What is Mechanistic Interpretability?

**Mechanistic interpretability** is the effort to reverse-engineer neural networks into understandable parts and algorithms.

Let's unpack that slowly.

- **Reverse-engineer** means we start from a trained system and work backward to discover how it works.
- **Understandable parts** means objects like features, neurons, attention heads, and directions.
- **Algorithms** means not just "what correlates with behavior," but "what computation actually causes the behavior."

### An intuition-first definition

Imagine you have a calculator but no manual.
You press buttons and see outputs.
You could build a statistical model that predicts what the calculator usually prints.
That is useful.
But mechanistic interpretability wants more.
It wants to know:

- where the digits are stored
- how carrying works
- which internal rules implement addition versus multiplication

For language models, the analog is:

- where a feature is represented
- which heads move that feature around
- which MLPs transform it
- how those pieces compose into a behavior

### Why does it matter?

Mechanistic interpretability matters for at least three reasons.

#### 1. AI safety

If models become more capable, we want methods that tell us more than "the output looked fine this time."
We want tools that can detect dangerous reasoning, hidden goals, or brittle internal strategies.

#### 2. Debugging

If a model fails, mechanistic tools can help answer:

- Did attention look in the wrong place?
- Did the right feature fail to activate?
- Did the model have the information but fail to use it?

#### 3. Capability understanding

When a model gets better at a task, what changed inside it?
Did it memorize?
Did it learn a genuine algorithm?
Did it form reusable features?

These are scientific questions, not just engineering questions.

### The vision: neuroscience for AI

You will sometimes hear mechanistic interpretability described as **neuroscience for AI**.
That is not a perfect analogy, but it is useful.

Brains are biological systems we did not design.
Neural networks are learned systems we also often do not fully understand.
In both cases, we look for:

- meaningful components
- functional roles
- causal interactions
- explanatory theories

The difference is that with models, we get perfect access to weights and activations.
That is a huge advantage.

### Key insight: transformers have interpretable circuits

A **circuit** is a set of components working together to implement a behavior.
In transformers, researchers have found recurring motifs like:

- previous-token heads
- induction heads
- name movers
- suppression heads
- bracket trackers

This is exciting because it suggests models are not inscrutable soup.
They often contain partially understandable subroutines.

### A brief history

A few landmarks matter.

- **Chris Olah and collaborators** popularized circuit-style thinking and feature visualization in deep networks.
- **Anthropic's Transformer Circuits thread** pushed the idea that transformer behaviors can be described in terms of attention head and MLP circuits.
- **Neel Nanda** helped make this work much more accessible through TransformerLens, educational material, and systematic head analysis.

### Features, Circuits, and Universality

A useful research agenda is:

1. identify features
2. understand circuits that manipulate features
3. ask whether these patterns recur across models and scales

That third question is **universality**.
If many models independently learn similar circuits, interpretability becomes more like a science and less like one-off archaeology.

---

## 2.2 The Residual Stream as an Information Highway

If you remember only one mental model from this chapter, make it this one:

> The residual stream is a shared information highway.
> Every attention head and every MLP reads from it and writes back to it.

### Why this framing is so useful

Many beginners imagine a transformer like a stack of hidden states, where each layer overwrites the previous one.
That is too crude.

A better picture is:

- the residual stream carries the running state
- each component proposes an additive update
- later components can still access older information because it was not fully overwritten

### Mathematical formulation

Let $x_0$ be the embedding of the tokens.
Then for layer $\ell$:

$$
 x_{\ell+1} = x_\ell + \text{attn}_\ell(x_\ell) + \text{MLP}_\ell(x_\ell)
$$

A more precise pre-norm version inserts LayerNorm before each sublayer, but the additive picture is the key intuition.

### Why this differs from RNNs

An **RNN** is a recurrent neural network.
It updates one hidden state over time.
That hidden state can be thought of as getting overwritten step after step.

A transformer does something different.
It keeps a vector at every token position.
Attention lets positions read from each other.
Residual addition lets information persist.

So instead of one overwritten state, you get a grid of states with a shared update structure.

### Mermaid diagram: residual stream highway

```mermaid
flowchart LR
    A[Embeddings] --> B[Residual stream at layer 0]
    B --> C[Attention 0 reads]
    B --> D[MLP 0 reads]
    C --> E[Attention 0 write]
    D --> F[MLP 0 write]
    B --> G[Add writes]
    E --> G
    F --> G
    G --> H[Residual stream at layer 1]
    H --> I[Attention 1 reads]
    H --> J[MLP 1 reads]
    I --> K[Attention 1 write]
    J --> L[MLP 1 write]
    H --> M[Add writes]
    K --> M
    L --> M
    M --> N[Residual stream at layer 2]
```

### ASCII picture: lanes on a highway

```text
token position 0:  ---- residual ---- residual ---- residual ---->
token position 1:  ---- residual ---- residual ---- residual ---->
token position 2:  ---- residual ---- residual ---- residual ---->
                     ^      ^           ^      ^
                     |      |           |      |
                   attn    mlp        attn    mlp
```

### Why superposition enters the story

A model may need to represent many more useful features than it has residual dimensions.
That motivates **superposition**.

**Superposition** means multiple features are packed into overlapping directions in the same vector space.
Instead of one dimension per concept, features may share space.

This is both powerful and annoying:

- powerful because it increases representational capacity
- annoying because it makes naive neuron-by-neuron interpretation harder

### A useful image in your head

Think of the residual stream like a shared whiteboard.
Attention heads copy or route information from other positions.
MLPs write transformed notes on the board.
The board gets crowded.
Interpretability is the art of figuring out which marks matter and who wrote them.

---

## 2.3 A Mathematical Framework for Transformer Circuits

This section is inspired by **A Mathematical Framework for Transformer Circuits** by Elhage et al.
The full paper is richer than what we cover here.
Our goal is the intuitive core.

### Why introduce a framework?

Because without one, head analysis becomes anecdotal.
You stare at attention patterns and hope for insight.

A mathematical framework gives you reusable questions:

- what does this head attend to?
- what does this head write?
- how do two heads compose?
- what effective linear map does a path implement?

### Head as a read-write operation

A single attention head can be viewed as:

1. reading from the residual stream to produce queries, keys, values
2. computing an attention pattern
3. writing a transformed weighted average back into the residual stream

In simplified notation:

$$
 h(x) = \text{softmax}\left(\frac{xW_QW_K^Tx^T}{\sqrt{d_k}}\right) \cdot xW_VW_O
$$

Do not panic if that looks dense.
Split it into two conceptual halves.

### The QK circuit: where does the head attend?

Define:

$$
W_{QK} = W_Q W_K^T
$$

This combined object summarizes the head's matching rule.
It helps answer:

> Which kinds of destination representations attend to which kinds of source representations?

So the **QK circuit** is about **addressing**.

### The OV circuit: what does the head write?

Define:

$$
W_{OV} = W_V W_O
$$

This summarizes how source information is transformed before being written back.
It helps answer:

> If the head attends somewhere, what kind of update does it add to the residual stream?

So the **OV circuit** is about **content**.

### A memory analogy

A head is like a tiny differentiable database query.

- QK decides **which row to retrieve**
- OV decides **how to rewrite the retrieved content** before putting it back into working memory

### Worked micro-example

Suppose a toy head has:

$$
W_V = \begin{bmatrix}1 & 0 \\ 0 & 2\end{bmatrix},\quad
W_O = \begin{bmatrix}3 & 0 \\ 0 & 1\end{bmatrix}
$$

Then:

$$
W_{OV} = W_VW_O = \begin{bmatrix}3 & 0 \\ 0 & 2\end{bmatrix}
$$

This means the head copies one feature with gain 3 and another with gain 2 in this basis.
That is not yet a full interpretation, but it is already a concrete statement about the head's write behavior.

### Virtual weights

A **virtual weight** is the effective map produced by composing several linear pieces along a path.
For example, if token embeddings enter a head and then go to logits, you can multiply the matrices along that route to reason about the net effect.

Why is this useful?
Because many interesting behaviors are not inside one matrix.
They appear only when several components interact.

### K-composition, Q-composition, V-composition

Heads do not live alone.
One head can influence another.
A common language for this is:

- **K-composition**: an earlier head changes the later head's keys
- **Q-composition**: an earlier head changes the later head's queries
- **V-composition**: an earlier head changes the later head's values

### Intuition for K-composition

Suppose head A writes some signal into the residual stream.
Later, head B reads the residual stream to compute keys.
Then A may be changing where B gets attended to.
That is K-composition.

### Intuition for Q-composition

If head A instead changes the destination representation that B uses to compute queries, A changes what B looks for.
That is Q-composition.

### Intuition for V-composition

If head A changes the source-side representation that B uses to compute values, then A changes what B copies when it attends.
That is V-composition.

### Why composition matters for circuits

Many important transformer behaviors require several heads working together.
An induction circuit is the canonical example.
One head alone does not finish the job.
The circuit emerges through composition.

### The zero-layer transformer baseline

A **zero-layer transformer** means: embeddings, positional embeddings, final readout, and no internal blocks.

Why mention this?
Because it gives you a baseline.
If a behavior already appears in the zero-layer setup, you should not credit attention or MLP circuits for it.

That is a general interpretability lesson:

> always compare against the simplest explanation that could already produce the effect.

---

## 2.4 TransformerLens Basics

Now we shift from theory to tooling.
**TransformerLens** is a library built for mechanistic interpretability.
Its superpower is that it exposes model internals in a clean, inspectable way.

### Loading a model

The most common entry point is:

```python
from transformer_lens import HookedTransformer

model = HookedTransformer.from_pretrained("gpt2")
```

That gives you a GPT-2 model with many hook points already wired up.

### What makes it special?

In a standard model library, you can often get logits and maybe hidden states.
TransformerLens gives you much finer access, including:

- attention scores
- attention patterns
- per-head outputs
- MLP activations
- residual stream values
- convenient utilities for patching and attribution

### Running with a cache

A **cache** is a saved record of activations from the forward pass.

```python
tokens = model.to_tokens("The Eiffel Tower is in")
logits, cache = model.run_with_cache(tokens)
```

Now `cache` contains many named activations.
This is one of the core workflows in mech interp.

### The ActivationCache

`cache` is usually an `ActivationCache` object.
You can index it by hook name.
For example:

```python
pattern = cache["blocks.0.attn.hook_pattern"]
```

That might give a tensor of shape:

$$
(batch, n_{heads}, dest\_seq, src\_seq)
$$

### Naming conventions

A lot of progress comes from learning the naming scheme.
Common names include:

| Hook name | Meaning |
|---|---|
| `hook_embed` | token embeddings |
| `hook_pos_embed` | positional embeddings |
| `blocks.0.hook_resid_pre` | residual stream before block 0 |
| `blocks.0.ln1.hook_normalized` | normalized input to attention |
| `blocks.0.attn.hook_q` | queries |
| `blocks.0.attn.hook_k` | keys |
| `blocks.0.attn.hook_v` | values |
| `blocks.0.attn.hook_pattern` | attention probabilities |
| `blocks.0.attn.hook_result` | per-head outputs before summing |
| `blocks.0.hook_attn_out` | summed attention output |
| `blocks.0.ln2.hook_normalized` | normalized input to MLP |
| `blocks.0.mlp.hook_pre` | MLP pre-activation |
| `blocks.0.mlp.hook_post` | MLP post-activation |
| `blocks.0.hook_mlp_out` | MLP output |
| `blocks.0.hook_resid_post` | residual stream after block 0 |

You do not need to memorize all of them today.
But you should recognize the pattern:

```text
blocks.{layer}.{submodule}.{hook_name}
```

### Example: inspecting an attention pattern

```python
import plotly.express as px

prompt = "Alice gave Bob a book. Alice"
tokens = model.to_tokens(prompt)
_, cache = model.run_with_cache(tokens)

pattern = cache["blocks.0.attn.hook_pattern"][0, 0]
px.imshow(pattern, title="Layer 0 Head 0 Attention Pattern")
```

If a head strongly attends to the previous token, you will often see a bright diagonal just below the main diagonal.

### Why caching is so important

Without caching, every question would require rewriting the model or adding manual print statements.
With caching, exploratory analysis becomes fast:

- run once
- inspect many activations
- ask targeted follow-up questions

That is part of why TransformerLens made this field more accessible.

---

## 2.5 Hook Functions & Interventions

A **hook** is a callback function executed when the model reaches a named activation during the forward pass.

### Why hooks matter

Hooks are what turn interpretability from passive observation into active experimentation.
You can:

- save an activation
- replace an activation
- zero an activation
- add noise
- patch in a clean activation from another run

### Hook function signature

A forward hook often looks like this:

```python
def hook_fn(value, hook):
    # value is the activation tensor
    # hook contains metadata like the hook name
    return value
```

If you return a modified tensor, the model continues with that modified activation.

### Temporary hooks during one run

```python
def zero_head_output(value, hook):
    value[:, :, 3, :] = 0
    return value

logits = model.run_with_hooks(
    tokens,
    fwd_hooks=[("blocks.1.attn.hook_result", zero_head_output)],
)
```

This example zeros out head 3 in layer 1 for one forward pass.

### Permanent vs temporary hooks

- **Temporary hooks** are applied only for one run.
- **Permanent hooks** stay attached until removed.

When you are learning, prefer temporary hooks.
They are safer and easier to reason about.

### Caching with hooks

You can combine hooks and caching.
For example, save a custom statistic while the normal cache stores raw activations.

```python
saved_norms = {}

def save_norm(value, hook):
    saved_norms[hook.name] = value.norm(dim=-1).mean().item()
    return value

_ = model.run_with_hooks(
    tokens,
    fwd_hooks=[("blocks.0.hook_resid_pre", save_norm)],
)
```

### Three common interventions

#### 1. Zero ablation

Set an activation to zero.
This is simple but sometimes unrealistic because zero may be far outside the model's normal activation distribution.

#### 2. Mean ablation

Replace an activation with its mean value from a reference dataset.
This is often gentler and can avoid weird off-distribution artifacts.

#### 3. Activation patching

Replace an activation from a corrupted run with the corresponding activation from a clean run.
This is one of the most useful causal tools in the field.

### Why interventions are better than mere correlation

A feature might correlate with a behavior without causing it.
Hooks let you test causality more directly.
If removing a head kills a behavior, that is stronger evidence than merely noticing the head was active.

---

## 2.6 Direct Logit Attribution (DLA)

**Direct logit attribution** asks:

> Which component most directly pushed the model toward a particular token prediction?

### Why this is possible

The final residual stream is linearly mapped to logits by the unembedding matrix.
That means any component's additive contribution to the residual stream has a corresponding additive effect on the logits.

### Core idea

Suppose the final residual stream is decomposed into pieces:

$$
r_{final} = r_{embed} + \sum_{\ell} r^{attn}_\ell + \sum_{\ell} r^{mlp}_\ell
$$

Then logits are:

$$
\text{logits} = r_{final} W_U
$$

By linearity:

$$
\text{logits} = r_{embed}W_U + \sum_{\ell} r^{attn}_\ell W_U + \sum_{\ell} r^{mlp}_\ell W_U
$$

So each component contributes its own logit vector.

### One-token perspective

If you care about one candidate token $t$, let $u_t$ be the corresponding unembedding direction.
Then the contribution of residual piece $r$ to token $t$ is roughly:

$$
\langle r, u_t \rangle
$$

That is just a dot product.

### Intuition

DLA answers:

- did this head push toward `" Paris"`?
- did this MLP push against `" London"`?
- which block most directly boosted the correct answer?

### Step-by-step computation in TransformerLens style

```python
prompt = "The capital of France is"
tokens = model.to_tokens(prompt)
logits, cache = model.run_with_cache(tokens)

answer_token = model.to_single_token(" Paris")
accumulated_resid, labels = cache.accumulated_resid(return_labels=True, apply_ln=True)

# accumulated_resid shape: (components, batch, seq, d_model)
# We care about the final position.
final_pos_resid = accumulated_resid[:, 0, -1, :]

# Token direction in residual space
logit_dir = model.tokens_to_residual_directions(torch.tensor([answer_token]))[0]

# Contribution of each component
contribs = final_pos_resid @ logit_dir
```

### Worked intuition example

Suppose three components contribute to the final residual at the last position.
Their dot products with the `" Paris"` direction are:

- embedding contribution: `0.8`
- layer 3 head 2 contribution: `2.1`
- layer 7 MLP contribution: `-0.5`

Then:

- the head strongly boosted `" Paris"`
- the MLP slightly argued against it
- the embedding already weakly favored it

That is the DLA story.

### Visualization idea

You will often visualize DLA with a bar chart.
Large positive bars mean "push toward the token."
Large negative bars mean "push away from the token."

```python
import pandas as pd
import plotly.express as px

df = pd.DataFrame({"component": labels, "dla": contribs.cpu().numpy()})
px.bar(df, x="component", y="dla", title="Direct Logit Attribution to ' Paris'")
```

### Limitations of DLA

DLA is powerful, but not magical.
It mainly captures **direct** linear effects on the final logits.
It does not fully capture:

- nonlinear interactions earlier in the network
- effects that matter only because they change downstream attention patterns
- causal stories where a head enables another head instead of directly boosting the answer token

So DLA is great for ranking direct contributors.
It is not the whole circuit story.

---

## 2.7 Discovering Induction Heads

An **induction head** is a head that helps continue repeated patterns.

The classic pattern is:

```text
[A, B, C, A] -> predict B
```

The idea is:

- the model sees `A` again
- it finds the previous occurrence of `A`
- it attends to what came after that earlier `A`
- it predicts `B`

### Why induction heads matter

They are one of the first genuinely algorithmic behaviors identified clearly inside transformers.
They also connect to in-context learning.

### Step 1: create repeated sequences

A simple toy input is:

```text
A B C A B C
```

or in token ID form:

```python
[11, 42, 7, 11, 42, 7]
```

We are looking for heads that, at the second `A`, attend to the first `A`, and then help predict the following token.

### Step 2: inspect attention patterns

You run the model and look at attention matrices for candidate heads.
Induction-like heads show a distinctive shifted-diagonal pattern.

### What does "shifted diagonal" mean?

If a repeated chunk starts at offset `L`, an induction head at destination position `i` often attends to source position:

$$
i - L + 1
$$

That is "the token after the matching earlier token."

### Step 3: compute an induction score

An **induction score** measures how much a head attends according to that induction pattern.
One simple version is:

1. construct repeated sequences
2. get the attention pattern tensor
3. average attention paid to the expected induction target positions

Pseudo-code idea:

```python
def induction_score(pattern, seq_len):
    # pattern shape: (dest_seq, src_seq)
    scores = []
    for dest in range(seq_len, 2 * seq_len - 1):
        src = dest - seq_len + 1
        scores.append(pattern[dest, src].item())
    return sum(scores) / len(scores)
```

### Using GPT-2

In practice, researchers often scan all heads.
Heads with high induction scores and matching attention visuals become strong candidates.

```python
for layer in range(model.cfg.n_layers):
    for head in range(model.cfg.n_heads):
        pattern = cache[f"blocks.{layer}.attn.hook_pattern"][0, head]
        score = induction_score(pattern, repeated_chunk_len)
        print(layer, head, score)
```

### A visual intuition

```text
Prompt:   A   B   C   A   B   C
Index:    0   1   2   3   4   5

At dest=3 (second A), induction behavior wants info related to what followed A before.
Earlier A was at 0.
What followed it? B at 1.
So the head's effective behavior should help predict B.
```

### Why attention pattern alone is not enough

A head may attend in the right place but write the wrong thing.
That is why both QK and OV matter.
You want:

- the right addressing pattern
- the right write behavior

---

## 2.8 The Induction Circuit

The induction story usually involves at least two heads across layers.

### The two-head story

A common simplified circuit is:

1. a **previous-token head** in an early layer
2. an **induction head** in a later layer

### Role of the previous-token head

A previous-token head attends to the immediately previous token.
That means it can copy information from token `i-1` to token `i`.

This matters because it can create representations that let a later head match repeated contexts.

### Role of the induction head

The later induction head uses that copied structure to find earlier occurrences of a repeated pattern and then point to what came next.

### K-composition mechanism

The key mechanism is often **K-composition**.
An earlier head writes information that changes the keys used by a later head.
That can make the later head attend to positions associated with repeated context.

### Mermaid diagram of the circuit

```mermaid
flowchart TD
    A[Token at current position] --> B[Layer 0 previous-token head]
    B --> C[Writes previous-token info into residual stream]
    C --> D[Layer 1 induction head key/query computation]
    D --> E[Attends to earlier matching context]
    E --> F[Copies information about what came next]
    F --> G[Boosts correct next-token logit]
```

### More concrete walkthrough

Consider:

```text
A B C ... A
```

At the second `A`, the model wants to predict `B`.

A previous-token head helps encode the fact that this `A` was preceded by whatever came before it.
That creates a contextual signature.
Then an induction head looks for earlier positions with a matching contextual signature and attends one step forward in the repeated pattern.

### ASCII view

```text
earlier chunk:   A   B   C
later chunk:     A   ?

previous-token head writes context markers
            \___________________________
                                        \
induction head uses those markers to find the matching earlier spot
and then copies evidence for B
```

### Why this matters conceptually

This is already a tiny algorithm.
Not just a vague correlation.
The model is doing a reusable computation for sequence continuation.
That is why induction heads became such a central example in the field.

---

## 2.9 Induction via Ablation

Finding a candidate circuit is only half the job.
Now we want to validate it causally.

### Ablation as a test of necessity

If a head is necessary for induction behavior, then ablating it should hurt induction performance.

Two common ablations are:

- **zero ablation**: replace the activation with zero
- **mean ablation**: replace it with the mean activation from a reference distribution

### Why mean ablation is often better

Zero may be an unnatural activation.
A model might never normally see it.
Mean ablation keeps the activation closer to the manifold of ordinary behavior.

### Example: ablating the previous-token head

Suppose you identified a likely previous-token head in layer 0.
You can zero just that head's result:

```python
def ablate_head(value, hook, head_idx=4):
    value[:, :, head_idx, :] = 0
    return value

ablated_logits = model.run_with_hooks(
    repeated_tokens,
    fwd_hooks=[("blocks.0.attn.hook_result", ablate_head)],
)
```

If induction performance drops, that supports the head's necessity.

### Example: ablating the induction head itself

Do the same for the later candidate induction head.
If the model can no longer continue repeated patterns well, that is more evidence.

### Necessity and sufficiency

These are two different tests.

- **Necessity**: removing the component breaks the behavior.
- **Sufficiency**: the component or circuit alone can largely recreate the behavior.

Necessity is easier to test.
Sufficiency usually requires more careful patching or restricted subnetwork experiments.

### A good scientific habit

Do not stop after one ablation.
Try:

- ablating nearby heads as controls
- mean versus zero ablation
- multiple prompts, not one cherry-picked example
- checking whether the same head matters across many repeated-sequence tasks

That is how you move from a cool picture to a robust claim.

---

## 2.10 In-Context Learning and Induction Heads

This section connects the circuit story to a broader phenomenon.

### What is in-context learning?

**In-context learning** means the model can adapt its behavior based on examples in the prompt without updating its weights.
For example, a prompt might show several input-output pairs and then a new input, and the model continues in the learned style.

### Why induction heads are relevant

Induction heads implement a simple but powerful form of pattern continuation.
If the prompt contains examples with repeated structure, induction-like behavior can help the model continue that pattern.

### The Olsson et al. result

The paper **In-Context Learning and Induction Heads** argues that induction heads emerge as a phase change during training and help explain some early forms of in-context learning.

### The phase change idea

A **phase change** means model behavior shifts qualitatively, not just gradually.
The famous observation is that around a certain training scale, induction heads suddenly become much stronger.

### The induction bump

Researchers observed a bump or rapid improvement in losses on repeated-sequence tasks during training.
This is often called the **induction bump**.

A simple story is:

- before induction heads form, the model mostly uses shallow heuristics
- once the induction circuit forms, repeated-pattern prediction improves sharply

### Why this is exciting

Because it suggests some capabilities do not emerge as vague mush.
They may appear when a concrete internal algorithm forms.

That is a powerful mechanistic hypothesis.
It links:

- training dynamics
- internal circuits
- observed behavior

### A cautious note

Induction heads do not explain all of in-context learning.
Real in-context learning in large models is richer.
But induction heads provide an elegant, well-studied base case.

---

## Practical mini-workflow

If you want a concrete recipe for starting mech interp with TransformerLens, here is a good one.

1. Pick a simple behavior.
2. Build prompts that isolate that behavior.
3. Run the model with cache.
4. Inspect attention patterns and residual contributions.
5. Form a circuit hypothesis.
6. Test it with ablation or patching.
7. Compare against controls.

That loop is more important than memorizing any single API call.

---

## Exercises

### 🟢 Exercise 1: Define mechanistic interpretability

Write a two-sentence definition of mechanistic interpretability in your own words.
One sentence should mention *parts* and one should mention *algorithms*.

<details><summary>Solution</summary>

Mechanistic interpretability is the attempt to break a neural network into understandable internal parts such as heads, MLP features, or directions in activation space. The deeper goal is to explain the algorithms those parts implement, not just to describe correlations between activations and outputs.

</details>

### 🟢 Exercise 2: Residual stream intuition

Why is the residual stream described as an information highway rather than a single overwritten hidden state?

<details><summary>Solution</summary>

It is called an information highway because each sublayer reads from a shared representation and adds an update back into that shared space, so earlier information can persist instead of being completely replaced. This makes the residual stream more like a running workspace than a single overwritten memory cell.

</details>

### 🟢 Exercise 3: Load GPT-2 in TransformerLens

Write the minimal code to load GPT-2 and tokenize the string `"Hello world"`.

<details><summary>Solution</summary>

```python
from transformer_lens import HookedTransformer

model = HookedTransformer.from_pretrained("gpt2")
tokens = model.to_tokens("Hello world")
```

</details>

### 🟢 Exercise 4: Read an attention pattern

If `cache["blocks.0.attn.hook_pattern"]` has shape `(1, 12, 8, 8)`, what do the four axes mean?

<details><summary>Solution</summary>

The axes are `(batch, head, destination_position, source_position)`. For each batch item and each head, the matrix tells you how much every destination token attends to every source token.

</details>

### 🟢 Exercise 5: DLA concept check

What question does direct logit attribution answer, and what is one limitation of it?

<details><summary>Solution</summary>

DLA answers which components most directly pushed the model toward or away from a particular token prediction. A limitation is that it mainly measures direct linear effects on the final logits and can miss important indirect causal interactions earlier in the network.

</details>

### 🟡 Exercise 6: Cache and inspect

Write code that runs a prompt with cache and prints the shape of the layer 0 attention pattern tensor.

<details><summary>Solution</summary>

```python
prompt = "The cat sat on the"
tokens = model.to_tokens(prompt)
_, cache = model.run_with_cache(tokens)
print(cache["blocks.0.attn.hook_pattern"].shape)
```

</details>

### 🟡 Exercise 7: Hook into an activation

Write a hook function that zeros out the entire MLP output of block 3 for one forward pass.

<details><summary>Solution</summary>

```python
def zero_block3_mlp(value, hook):
    return torch.zeros_like(value)

logits = model.run_with_hooks(
    tokens,
    fwd_hooks=[("blocks.3.hook_mlp_out", zero_block3_mlp)],
)
```

</details>

### 🟡 Exercise 8: Find a previous-token head visually

Describe what attention pattern you would look for if you wanted to spot a previous-token head on a heatmap.

<details><summary>Solution</summary>

You would look for a bright band just below the main diagonal, because each destination token should be attending strongly to the source token immediately before it. The first token cannot do this, so the pattern usually starts from the second row.

</details>

### 🟡 Exercise 9: Implement a simple induction score

Using a repeated sequence of length `L`, write pseudo-code or Python code to average `pattern[dest, dest-L+1]` over the second half of the prompt.

<details><summary>Solution</summary>

```python
def simple_induction_score(pattern, L):
    vals = []
    for dest in range(L, pattern.shape[0] - 1):
        src = dest - L + 1
        if 0 <= src < pattern.shape[1]:
            vals.append(pattern[dest, src])
    return torch.stack(vals).mean()
```

</details>

### 🟡 Exercise 10: Use DLA for a factual prompt

Take a prompt like `"The capital of Italy is"` and outline the steps for computing the DLA toward the token `" Rome"`.

<details><summary>Solution</summary>

A good outline is: tokenize the prompt, run `model.run_with_cache`, get the residual decomposition such as `cache.accumulated_resid(..., apply_ln=True)`, convert the answer token into a residual direction with `tokens_to_residual_directions`, select the final sequence position, and take dot products between each residual component and the answer direction. Then visualize the resulting contributions by component.

</details>

### 🔴 Exercise 11: Run an ablation study

Design a small experiment to test whether a candidate induction head is necessary for repeated-pattern completion.
Describe the prompts, the intervention, and the metric.

<details><summary>Solution</summary>

A strong design uses repeated prompts such as random token sequences concatenated with themselves, measures the log-probability assigned to the correct continuation token in the second half, and compares that metric before and after ablating the candidate head. The intervention could be zero or mean ablation at `hook_result` for the head. To make the result more convincing, also ablate nearby control heads and average across many random prompts.

</details>

### 🔴 Exercise 12: K-composition analysis

Explain in plain language how a previous-token head can help an induction head through K-composition.

<details><summary>Solution</summary>

A previous-token head writes information from the preceding token into the current position's residual stream. When a later head computes keys from that updated residual stream, positions that follow the same earlier token can end up with similar key representations, making it easier for the later head to attend to earlier matching contexts. That is K-composition because the earlier head changes the keys used by the downstream head.

</details>

### 🔴 Exercise 13: Implement induction score from scratch

Implement a function that scans every layer and head in GPT-2, computes an induction score on repeated-sequence prompts, and returns the top 10 candidates.

<details><summary>Solution</summary>

A full answer can vary, but the core structure is:

```python
def top_induction_heads(model, tokens, L):
    _, cache = model.run_with_cache(tokens)
    rows = []
    for layer in range(model.cfg.n_layers):
        patterns = cache[f"blocks.{layer}.attn.hook_pattern"][0]
        for head in range(model.cfg.n_heads):
            pattern = patterns[head]
            vals = []
            for dest in range(L, pattern.shape[0] - 1):
                src = dest - L + 1
                if 0 <= src < pattern.shape[1]:
                    vals.append(pattern[dest, src])
            score = torch.stack(vals).mean().item()
            rows.append((layer, head, score))
    rows.sort(key=lambda x: x[2], reverse=True)
    return rows[:10]
```

In practice you would average over multiple repeated prompts rather than relying on one example.

</details>

---

## Chapter summary

This chapter introduced the core mindset and tooling of mechanistic interpretability.

You learned:

- what mechanistic interpretability is trying to explain
- why the residual stream is the central shared workspace
- how QK and OV circuits split the question of attention into "where" and "what"
- how TransformerLens exposes activations through a cache and hook system
- how hooks let you intervene, not just observe
- how direct logit attribution decomposes final predictions
- how induction heads can be found, understood, and tested causally
- why induction heads connect to in-context learning

In the next chapter, we will study one of the simplest and most common interpretability tools: the linear probe.
