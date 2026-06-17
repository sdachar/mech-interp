# Chapter 07: Circuits & Indirect Object Identification (IOI)

**Cross-links**
- Previous: [Chapter 06: Sparse Autoencoders](06_sparse_autoencoders.md)
- Next: [Chapter 08: Attribution & SAE Circuits](08_attribution_and_sae_circuits.md)
- Related: [Chapter 02: Intro to Mech Interp & TransformerLens](02_intro_to_mech_interp_and_transformerlens.md)
- Related: [Chapter 03: Linear Probes & Probing](03_linear_probes_and_probing.md)
- Related: [Chapter 10: Activation Oracles](10_activation_oracles.md)
- Glossary terms: **IOI**, **activation patching**, **path patching**, **name mover head**, **S-inhibition head**

> This chapter is based primarily on **"Interpretability in the Wild: a Circuit for Indirect Object Identification in GPT-2 Small"** by Wang et al. (2022).
> Our goal is not just to repeat the paper's results.
> Our goal is to make the circuit feel intuitive.
> We want to understand why this task is hard, why the discovered heads make sense, and how the tools fit together.

---

## Big picture first

If you only remember one thing from this chapter, remember this:

- A transformer can solve a deceptively simple name-resolution task.
- It does this using a **circuit**: several attention heads at different layers that pass information forward.
- Some heads detect repeated names.
- Some heads suppress the wrong candidate.
- Some heads copy the right name into the logits.
- We can test these claims causally, not just correlationally.

That last point is why the IOI paper became a classic.
It is not merely saying, "this head looks interesting."
It is saying, "if I surgically replace or remove this activation, the model's behavior changes in the predicted way."
That is mechanistic interpretability at its best.

A helpful mental image is a relay race:

```text
Earlier heads notice structure  --->  middle heads prepare the choice  --->  later heads write the answer
```

Or, a little more specifically:

```text
Duplicate-token heads   ->   S-inhibition heads   ->   name-mover heads   ->   output logit for IO name
```

We'll unpack every part of that pipeline.

---

## 7.1 What is the IOI Task?

### The task in one sentence

The **Indirect Object Identification** task asks the model to pick the correct indirect object in prompts like:

> "When Mary and John went to the store, John gave a drink to [?]"

The correct answer is **Mary**.
Not **John**.

Why?
Because in the final clause, **John** is the giver.
He gave the drink to someone else.
That someone else is **Mary**.

### Why this is a good interpretability test case

This task is a sweet spot.
It is not too easy.
It is not too messy.

It is useful because:

- The output is specific and measurable.
- The prompt template can be generated automatically.
- There are usually two salient candidate names.
- The correct answer depends on relational structure, not just local token frequency.
- The task is hard enough to require nontrivial computation, but small enough that we can map a circuit.

In other words, the task forces the model to do something like:

1. Identify the two names.
2. Figure out which name is currently the subject in the final clause.
3. Rule that name out.
4. Prefer the other name.

That is already more interesting than simple next-token copying.

### A minimal example

Let's name the two special roles the paper uses:

- **IO token** = the correct indirect object, here **Mary**
- **S token** = the subject in the relevant clause, here **John**

So for:

> "When Mary and John went to the store, John gave a drink to"

we have:

- IO = Mary
- S = John

The model should assign a higher logit to **Mary** than to **John**.

### Why the answer is not trivial

A beginner might say:

> "Couldn't the model just copy the first name?"

Sometimes that would work.
Sometimes it would fail.

Consider these templates:

- "When Mary and John went to the store, John gave a drink to"  → Mary
- "When John and Mary went to the store, John gave a drink to"  → Mary
- "After John and Mary spoke for hours, Mary handed the book to" → John

So the correct rule is not:

- copy the first name
- copy the last name
- copy the more recent name
- copy the more common name

The rule depends on **who is giving** and **who is receiving**.

### The IOI dataset

The original paper uses a synthetic dataset of prompts designed to isolate this pattern.
A simplified prompt family looks like:

```text
When [A] and [B] went to the [place], [B] gave a [object] to [MASK]
```

with the correct answer `[A]`.

Another family flips roles:

```text
After [A] and [B] had lunch, [A] showed a picture to [MASK]
```

with the correct answer `[B]`.

Researchers vary:

- the two names
- the object
- the place
- the verb
- the surface syntax

This matters.
If we used only one sentence template, the model might exploit an accidental shortcut.
By varying details, we pressure it to solve the underlying relation.

### Clean prompts and corrupted prompts

A core trick in the paper is to compare two related prompts:

- a **clean** prompt where the answer should be IO
- a **corrupted** prompt where some key structure is altered

For example:

Clean:

> "When Mary and John went to the store, John gave a drink to"

Corrupted:

> "When John and Mary went to the store, John gave a drink to"

Depending on the exact corruption scheme, the corrupted prompt changes which information is available or makes the correct answer ambiguous or reversed.

Why do this?
Because causal tools like activation patching need a pair of runs where:

- one run succeeds
- one run fails or changes preference

Then we can ask which activations, when swapped, restore the good behavior.

### The metric: logit difference

The standard scalar metric is the **logit difference**:

$$
\text{LD} = \text{logit}(\text{IO}) - \text{logit}(\text{S})
$$

This is elegant because it compresses the task into one number.

Interpretation:

- If $\text{LD} > 0$, the model prefers the correct name.
- If $\text{LD} < 0$, the model prefers the wrong name.
- If $\text{LD} \approx 0$, the model is undecided.

### Why logit difference is better than raw probability here

You might wonder why we use logits instead of probabilities.
There are two good reasons.

First, logits are more linear.
When we study additive contributions from heads, logits are easier to decompose than post-softmax probabilities.

Second, we care specifically about the competition between **two candidate names**.
The logit difference isolates that comparison.

### Worked numeric example

Suppose at the final token position the model produces:

- $\text{logit}(\text{Mary}) = 8.2$
- $\text{logit}(\text{John}) = 6.7$

Then:

$$
\text{LD} = 8.2 - 6.7 = 1.5
$$

This is a healthy positive margin.
The model strongly prefers Mary.

Now suppose a corrupted run gives:

- $\text{logit}(\text{Mary}) = 5.1$
- $\text{logit}(\text{John}) = 6.4$

Then:

$$
\text{LD} = 5.1 - 6.4 = -1.3
$$

The model now prefers John.
That gives us a useful before/after contrast.

### ASCII picture of the competition

```text
Final-position logits

Mary  ####################  8.2
John  #################     6.7

LD = 8.2 - 6.7 = +1.5
```

After corruption:

```text
Mary  ############         5.1
John  ###############      6.4

LD = 5.1 - 6.4 = -1.3
```

### Why the subject matters so much

The whole challenge is this:

> The model must realize that the person doing the giving is **not** the person receiving.

That sounds obvious to us because we have syntax and world knowledge.
But to the transformer, it has to emerge from attention, residual stream representations, and learned token interactions.

This is why the paper labels the wrong competitor as the **S token**.
The core operation is not only "find Mary."
It is also "rule out John because John is the subject here."

That negative part turns out to be mechanistically important.

### Quick intuition check

If you had to solve IOI yourself with a hand-built algorithm, you might do:

1. Find the two names.
2. Find which name appears as the subject of the final clause.
3. Output the other one.

The paper's big claim is that GPT-2 Small implements something roughly analogous, but distributed across many heads.

### Mini recap

- IOI is a controlled task about resolving two candidate names.
- The key competition is **IO** versus **S**.
- The scalar evaluation metric is $\text{LD}$.
- Positive logit difference means success.
- The task is simple enough to study and rich enough to reveal a real circuit.

---

## 7.2 Circuit Discovery: The Methodology

### Four tools, one goal

The paper uses four main techniques:

1. **Activation Patching**
2. **Path Patching**
3. **Direct Logit Attribution (DLA)**
4. **Ablation**

Each answers a slightly different question.

### Why not use just one method?

Because every method has blind spots.

A head can look important under one measure for the wrong reason.
A path can be real but hidden by a coarse measurement.
A correlation can be strong without being causal.

Using multiple tools is like triangulating a location from several map points.
If all the methods point toward the same circuit, we gain confidence.

### A friendly summary table

| Tool | Main question | Strength | Limitation |
|---|---|---|---|
| Activation patching | Which activation matters? | Causal and localizing | Coarse over full activations |
| Path patching | Which path matters? | Isolates information flow | Expensive and more complex |
| DLA | Which component pushes logits? | Fast and interpretable | Misses indirect effects |
| Ablation | Is this component necessary or sufficient? | Strong intervention | Can introduce distribution shift |

### Intuition before formality

Imagine your model is a factory.
A good output comes out of the final conveyor belt.
You want to know why.

- **Activation patching** asks: if I swap in the state of machine 5 from a healthy factory run, does the final product recover?
- **Path patching** asks: is the connection from machine 5 to machine 12 the crucial route?
- **DLA** asks: how much does machine 12's output point directly toward the final product label?
- **Ablation** asks: if I remove machine 12, does the factory fail?

Together, these methods tell a story about both **where information lives** and **how it travels**.

### Mermaid overview of the discovery process

```mermaid
flowchart TD
    A[Define IOI metric: logit difference] --> B[Collect clean and corrupted prompts]
    B --> C[Run activation patching]
    C --> D[Find important layers, positions, and heads]
    D --> E[Run DLA on candidate heads]
    E --> F[Identify direct positive and negative contributors]
    D --> G[Run path patching]
    G --> H[Trace information flow between head groups]
    H --> I[Propose circuit hypothesis]
    E --> I
    I --> J[Validate with ablations]
    J --> K[Test completeness, faithfulness, minimality]
```

### The scientific loop

A big lesson here is that circuit discovery is not one-shot.
It is an iterative loop:

1. Measure behavior.
2. Intervene.
3. Form a hypothesis.
4. Test the hypothesis.
5. Refine the circuit.

This chapter will follow that loop.

### Activation patching finds candidate locations

The first pass is often broad.
We patch activations layer by layer and position by position.
This gives a rough map of where the model stores useful information.

Think of it as a heatmap over the network.
Bright spots tell us where to zoom in.

### Path patching traces routes

After we know the important regions, we can ask:

> Which earlier components are sending useful information into which later components?

That is what path patching does.
It turns a vague statement like "layer 8 matters" into a precise statement like:

> "head 5.1 sends duplicate-name information to head 7.3, which then affects name-mover heads."

### DLA explains direct output pressure

Suppose a head's output vector is already aligned with the unembedding direction of **Mary**.
Then that head contributes directly to Mary's logit.

DLA measures this alignment.
It is especially useful for late heads that act like copying mechanisms.

### Ablation pressure-tests the story

Once we think we know the circuit, we need to see whether it survives intervention.

We ask two complementary questions:

- **Necessity:** if we remove this component, does performance drop?
- **Sufficiency:** if we keep only this component or group, does performance remain?

These are stronger tests than "it looked important on a heatmap."

### A note on caution

In interpretability, every tool can mislead you if used carelessly.

Examples:

- DLA can miss indirect contributions.
- Zero ablation can create unnatural activations.
- Patching can be confounded if clean and corrupted prompts differ too much.
- A big patching effect does not automatically reveal the exact algorithm.

So the paper's methodology matters as much as the final circuit.

### Mini recap

- We use multiple tools because each sees a different slice of the computation.
- Activation patching tells us where causal information is stored.
- Path patching tells us how that information flows.
- DLA tells us which components directly move the answer logits.
- Ablation tests whether the proposed circuit is truly doing the job.

---

## 7.3 Activation Patching

### The key question

**Which activations are causally responsible for the correct output?**

That is the heart of activation patching.

### The setup

We run the model twice:

- once on a **clean** prompt where the logit difference is good
- once on a **corrupted** prompt where the logit difference is bad

Then we take one activation from the clean run and insert it into the corrupted run.
If the model's behavior improves, that activation carried useful causal information.

### The basic formula

Let:

- $a^{\text{clean}}$ = activation in the clean run
- $a^{\text{corr}}$ = activation in the corrupted run
- $M(\cdot)$ = model output metric, here often logit difference

We evaluate the effect of replacing one activation:

$$
\Delta_{\text{patch}} = M\big(\text{corrupted with } a^{\text{clean}} \text{ patched in}\big) - M(\text{corrupted})
$$

A large positive value means the patched activation helped recover correct behavior.

### Clean-to-corrupted versus corrupted-to-clean

There are two common versions:

- patch clean activation into corrupted run
- patch corrupted activation into clean run

Both can be useful.
The first is more common in IOI because it answers:

> Which clean activation rescues the bad run?

### Why this is causal

This is not just observing a correlation.
We are intervening on the computation.

If swapping an activation changes the answer, then that activation mattered causally under this intervention.
That does not prove it is the only route.
But it is much stronger evidence than a probe or a visualization alone.

### The causal mediation picture

A nice way to frame patching is with mediation.

We have:

- input prompt
- internal activations
- output metric

The input affects the output partly **through** those activations.
By swapping an activation, we ask how much of the input's effect is mediated by that internal state.

### A tiny toy example

Suppose the corrupted prompt has:

$$
\text{LD}_{\text{corr}} = -1.2
$$

Now we patch the layer 5 attention output at the final token position from the clean run.
After patching, suppose we get:

$$
\text{LD}_{\text{patched}} = 0.4
$$

Then the rescue effect is:

$$
\Delta_{\text{patch}} = 0.4 - (-1.2) = 1.6
$$

That is strong evidence that this activation was carrying task-relevant information.

### Worked example: patching one layer-position activation

Let's say our prompt has token positions:

```text
0 When
1 Mary
2 and
3 John
4 went
5 to
6 the
7 store
8 ,
9 John
10 gave
11 a
12 drink
13 to
14 <final prediction position>
```

Suppose we patch the output of the attention block at **layer 5, position 14**.
Why position 14?
Because that is where the model is about to predict the next token.

If the model's preference flips back toward Mary, we learn:

- layer 5
- at the final position
- contains causally relevant information

That does **not** yet tell us whether the source was a specific head, or which earlier positions supplied the information.
But it gives us a strong clue.

### Heatmaps: the standard visualization

Activation patching is often visualized as a heatmap.
Rows are layers.
Columns are positions.
Each cell shows how much patching that activation rescues the metric.

A cartoon example:

```text
           Positions
Layer     1   2   3   4   5   6   7   8   9  10  11  12  13  14
0         .   .   .   .   .   .   .   .   .   .   .   .   .   *
1         .   *   .   *   .   .   .   .   *   .   .   .   .   *
2         .   .   .   .   .   .   .   .   *   .   .   .   .   *
3         .   .   .   .   .   .   .   .   *   .   .   .   .   **
4         .   .   .   .   .   .   .   .   *   .   .   .   .   ***
5         .   .   .   .   .   .   .   .   *   .   .   .   .   ****
```

The exact values are more informative than stars.
But visually, you are looking for bright areas.

### What kinds of activations can we patch?

Many things:

- residual stream vectors
- attention head outputs
- MLP outputs
- queries, keys, or values
- attention patterns themselves

In practice, a common workflow is:

1. patch coarse activations first
2. identify important regions
3. patch finer-grained components inside those regions

### Intuition: what patching is good for

Activation patching is strongest when you want to answer:

> Where in the network does the necessary information appear?

It is especially good for discovering:

- which layer matters most
- which token position matters most
- whether attention or MLP blocks are carrying the signal
- which heads are likely candidates

### What patching cannot tell you by itself

Suppose patching head 9.9 at the final position helps a lot.
That still does not tell you:

- where head 9.9 got its information
- whether another head wrote a precursor signal earlier
- whether the effect is direct or indirect
- whether several parallel routes exist

This is why path patching comes next.

### A more concrete worked numeric example

Imagine the corrupted run has $\text{LD} = -0.8$.
We patch different attention head outputs at the final position.

| Patched component | New LD | Rescue |
|---|---:|---:|
| Layer 5, head 2 | -0.7 | 0.1 |
| Layer 7, head 3 | -0.1 | 0.7 |
| Layer 9, head 9 | 0.9 | 1.7 |
| Layer 10, head 0 | 1.1 | 1.9 |

The natural guess is:

- layer 9 and 10 heads are very close to the output
- they may directly write the right name
- layer 7 head 3 matters too, but perhaps more indirectly

That is exactly the kind of pattern the IOI paper finds.

### A conceptual diagram

```mermaid
flowchart LR
    A[Clean prompt] --> B[Save activation a_clean]
    C[Corrupted prompt] --> D[Run corrupted model]
    B --> E[Patch one activation]
    D --> E
    E --> F[Measure rescued logit difference]
```

### Common pitfalls

#### Pitfall 1: patching mismatched prompts

If the clean and corrupted prompts differ too much, the patched activation can be out of distribution for the corrupted context.
Then a weird effect might reflect incompatibility, not true function.

#### Pitfall 2: interpreting a large effect too literally

A large patching score means the activation contains useful causal information.
It does **not** prove that the whole underlying algorithm lives in that component alone.

#### Pitfall 3: ignoring redundancy

Models often have backup routes.
Patching may reveal one strong route while missing another partially redundant one.

### When to use activation patching

Use activation patching when:

- you have clean/corrupted prompt pairs
- you need a causal localization tool
- you want a heatmap over layers, positions, or heads
- you suspect information is somewhere but do not yet know where

### Mini recap

- Activation patching asks which activations rescue the correct answer.
- It is a causal intervention tool.
- It is great for localization.
- It produces heatmaps that guide further analysis.
- It does not by itself identify exact computational paths.

---

## 7.4 Path Patching

### The key question

**Which specific computational path is responsible?**

Activation patching can tell us that a head matters.
Path patching tells us **who it is talking to**.

### The big idea

Suppose head A writes information that head B later uses.
To test that claim, we want to preserve exactly the influence from A to B, while leaving other routes corrupted.

That is more surgical than patching an entire later activation.

### A sender and a receiver

In path patching we think in terms of:

- **sender component**: where useful information originates
- **receiver component**: where that information is used

The intervention is roughly:

1. run the sender on the clean prompt
2. run the receiver on the corrupted prompt
3. replace only the sender-to-receiver contribution with the clean version
4. measure the effect on the output

### Why this is harder than activation patching

Activation patching changes one activation wholesale.
Path patching changes **one path** through the network.

That means we need to control for:

- which component sends
- which component receives
- whether the influence happens through queries, keys, values, or residual writes
- whether other paths stay corrupted

Implementation is more subtle.
But the result is more mechanistic.

### A story version

Imagine head 9.9 is a late name-mover head.
It seems important.
Now we ask:

> Which earlier heads feed it the information it needs to decide which name to copy?

Candidates might include:

- duplicate-token heads
- S-inhibition heads
- previous-token heads

Path patching lets us check these hypotheses one link at a time.

### The practical intervention

A simplified version of path patching can be described like this:

- compute clean caches for all relevant activations
- run a corrupted forward pass
- whenever a chosen sender's output contributes to a chosen receiver, swap in the clean sender contribution only for that path
- evaluate the metric

In a framework like TransformerLens, this often means careful hook logic.
You may patch not the whole residual stream, but the part that a downstream head reads.

### Worked example: sender head to name-mover head

Suppose we suspect head 7.3 is an S-inhibition head.
Suppose we also suspect head 9.9 is a name-mover head.

We run three conceptual experiments:

1. corrupted baseline: $\text{LD} = -1.0$
2. patch full output of 9.9 from clean: $\text{LD} = +1.2$
3. patch only path 7.3 $\to$ 9.9: $\text{LD} = +0.5$

Interpretation:

- head 9.9 matters a lot overall
- some of its effectiveness depends on information from 7.3
- 7.3 is likely one upstream contributor, but not the only one

### Why this is so useful in IOI

IOI is not solved by a single late copy head acting in isolation.
Those late heads need **context** telling them which name is correct.

Path patching reveals that context flow.
That is how the paper argues for a circuit rather than a bag of independent heads.

### Mermaid diagram of sender-receiver logic

```mermaid
flowchart LR
    A[Clean sender head] --> B[Patched sender output]
    C[Corrupted model state] --> D[Receiver head on corrupted run]
    B --> D
    D --> E[Final logits]
    E --> F[Measure rescued logit difference]
```

### Distinguishing path patching from ordinary patching

Here is the difference in one sentence:

- **Activation patching** asks: "Does this component matter?"
- **Path patching** asks: "Does this component matter **to that other component** via this path?"

That second question is much closer to a real mechanistic explanation.

### The IOI discovery pattern

A typical pattern in the IOI paper is:

- late heads directly affect the output logits
- middle heads strongly affect those late heads
- early heads detect repeated tokens or previous-token structure and feed the middle heads

Path patching is what stitches that layered story together.

### Computational expense

Path patching is often expensive.
Why?
Because a full sender-receiver matrix can be large.

If you test:

- many senders
- many receivers
- many positions
- many prompt pairs

then the number of runs grows quickly.

This is one reason later chapters care about faster approximations like attribution patching.

### Common implementation pattern

A practical workflow often looks like:

1. use activation patching to shortlist candidate sender heads
2. use DLA to shortlist likely receiver heads near the output
3. run path patching only on those candidates
4. interpret the resulting graph

This saves a lot of compute.

### A tiny numeric matrix example

Suppose our candidate senders are heads 0.1, 1.5, 7.3, and 8.6.
Our candidate receivers are name-mover heads 9.9 and 10.0.

A path-patching matrix might look like:

| Sender $\to$ Receiver | 9.9 rescue | 10.0 rescue |
|---|---:|---:|
| 0.1 | 0.02 | 0.01 |
| 1.5 | 0.10 | 0.06 |
| 7.3 | 0.52 | 0.41 |
| 8.6 | 0.48 | 0.57 |

This suggests that 7.3 and 8.6 are strong upstream providers of useful information.

### Reading the result carefully

Path patching is strongest when interpreted as **edge evidence**.
It suggests the presence of a computational edge in the circuit graph.

It does not always tell you the semantic content of that edge.
For that, you still need attention patterns, DLA, or direct inspection of what the head writes.

### A subtle but important lesson

There is a huge conceptual leap from:

> "This head seems important."

to:

> "This head is an S-inhibition head whose signal flows into late name-movers."

Path patching is the bridge between those statements.

### Mini recap

- Path patching isolates specific sender-receiver routes.
- It is more surgical and more expensive than activation patching.
- It is crucial for moving from component lists to circuit graphs.
- In IOI, it reveals early-to-middle-to-late information flow.

---

## 7.5 Direct Logit Attribution (DLA) Revisited

### DLA in the IOI setting

We introduced DLA earlier in the book as a way to ask:

> How much does a component's residual contribution push the logits toward a token?

In IOI, we care about the **difference** between two names.
That means we often project onto the **logit-difference direction**.

### The logit-difference direction

If $W_U$ is the unembedding matrix, then the direction corresponding to the IO-versus-S comparison is:

$$
\nu_{\text{IO-S}} = W_U[:, \text{IO}] - W_U[:, \text{S}]
$$

If a component writes residual contribution $r$, then its direct contribution to the logit difference is:

$$
\text{DLA}(r) = r \cdot \nu_{\text{IO-S}}
$$

This is very intuitive.
If a vector points in the IO-minus-S direction, it helps the correct answer.
If it points the other way, it hurts.

### Why DLA is especially useful for late heads

Late attention heads that directly copy a name into the final position often have clean, interpretable DLA scores.
They are close to the logits.
Their effect is relatively direct.

This is why DLA was important for identifying **name-mover heads**.

### Positive contributors and negative contributors

DLA naturally splits heads into categories:

- heads with **positive** contribution to IO over S
- heads with **negative** contribution to IO over S
- heads near zero for this task

The positive ones often include the famous **name-mover heads**.
The negative ones include **negative name-movers**.

### Worked numeric example

Suppose the IO-minus-S direction is a vector $u$.
For three heads at the final position, we measure:

- head A output $r_A \cdot u = +1.1$
- head B output $r_B \cdot u = +0.8$
- head C output $r_C \cdot u = -0.6$

Interpretation:

- head A strongly supports the correct name
- head B also supports the correct name
- head C pushes toward the subject and is harmful for this prompt family

### A conceptual picture

```text
Residual contributions projected onto IO-S direction

Head 9.9   +1.1   ---> helps IO
Head 10.0  +0.8   ---> helps IO
Head 10.7  -0.6   ---> hurts IO
```

### Why DLA is not the whole story

A component can matter a lot even if its direct logit contribution is small.
For example, a middle-layer head may only influence the output indirectly by changing what a later head attends to or copies.

So if you see low DLA, do not conclude "irrelevant."
It may just be upstream.

### Using DLA to find name-movers

A name-mover head tends to have two properties:

1. it attends to the position of the correct name
2. its output points toward increasing that name's logit at the final position

DLA is powerful because it tests the second property directly.
Combined with attention-pattern inspection, that gives a crisp mechanistic interpretation.

### Using DLA to find negative name-movers

A negative name-mover head is like the evil twin.
It attends to a name and writes in a direction that boosts the wrong candidate or suppresses the right one.

These heads are interesting because they show the model is not a clean one-way machine.
Multiple imperfect heuristics can coexist.

### Example decomposition of total logit difference

Imagine the final logit difference is decomposed across selected heads like this:

| Component | Contribution to LD |
|---|---:|
| Name-mover head 9.9 | +1.2 |
| Name-mover head 10.0 | +0.9 |
| S-inhibition head 7.3 | +0.1 |
| Duplicate-token head 1.5 | +0.0 |
| Negative name-mover 10.7 | -0.5 |
| Everything else | +0.2 |
| **Total** | **+1.9** |

This tells a clear story.
The late name-movers directly do most of the final pushing.
Upstream heads matter, but less directly.

### Why DLA pairs so well with patching

Patching tells us whether a component is causally important.
DLA tells us whether it directly pushes the chosen answer.

These are different questions.
A head can score high on one and not the other.
That mismatch is informative.

### Mini recap

- DLA projects component outputs onto the IO-minus-S direction.
- Positive DLA means direct support for the correct name.
- Late name-mover heads stand out strongly under DLA.
- Middle heads may matter indirectly even with small DLA.

---

## 7.6 Ablation Studies

### Why ablation matters

Patching is great for asking, "can this state rescue the behavior?"
Ablation asks a complementary question:

> What happens if we remove or replace this component?

This helps test **necessity** and **sufficiency**.

### Zero ablation

The simplest ablation is to set an activation to zero.

If a head output is $h$, zero ablation replaces it with:

$$
h' = 0
$$

This is easy.
It is also blunt.

### Mean ablation

A more distribution-respecting alternative is **mean ablation**.
We replace an activation with its average value over some dataset:

$$
h' = \mathbb{E}_{x \sim D}[h(x)]
$$

This often causes less unnatural behavior than zeroing.

### Random-noise patching

Another variant is to replace with random noise or with activations from unrelated prompts.
This can help test whether a component specifically needs the right information, not just any nonzero signal.

### Necessity test

A head or circuit is **necessary** if ablating it causes a meaningful drop in performance.

For IOI, we might measure:

$$
\Delta_{\text{abl}} = \text{LD}_{\text{original}} - \text{LD}_{\text{ablated}}
$$

If this value is large and positive, the head was helping.

### Sufficiency test

A head or circuit is **sufficient** if keeping it while ablating most other things preserves much of the performance.

This is stricter.
A component can be necessary but not sufficient.
For instance, a late name-mover head may be necessary, but without upstream context it cannot do the whole task alone.

### Worked example

Suppose the full model on clean prompts has average:

$$
\text{LD}_{\text{full}} = 2.0
$$

Now we mean-ablate all identified name-mover heads.
Suppose the average becomes:

$$
\text{LD}_{\text{ablated}} = 0.1
$$

Then the drop is:

$$
2.0 - 0.1 = 1.9
$$

That is strong necessity evidence.

Now try the opposite experiment.
Keep only the hypothesized IOI circuit and ablate everything else.
Suppose we get:

$$
\text{LD}_{\text{circuit-only}} = 1.6
$$

Then the circuit preserves:

$$
\frac{1.6}{2.0} = 80\%
$$

of the original effect.
That is strong sufficiency evidence.

### Why ablation can be tricky

Ablation is powerful, but it introduces distribution shift.
The network was not trained to see zeroed-out or averaged-out internal states.
So some failures after ablation may reflect weird off-manifold behavior.

That is why many papers compare several ablation styles.
If the conclusion survives zero ablation, mean ablation, and patching-based interventions, confidence rises.

### A necessity/sufficiency table

| Experiment | Result | Interpretation |
|---|---|---|
| Ablate name-movers | performance collapses | late heads are necessary |
| Ablate S-inhibition heads | performance drops noticeably | middle heads are necessary |
| Keep only name-movers | weak performance | not sufficient alone |
| Keep full hypothesized circuit | strong performance | circuit is close to sufficient |

### The "backup head" phenomenon

Sometimes ablation makes the model do **better**.
That sounds strange.
But it can happen if a head is systematically nudging toward the wrong name.

This is how negative name-mover heads were identified.
Ablating them can improve IOI performance.

### Intuition: necessity is local, sufficiency is global

A nice way to remember the difference:

- Necessity asks: "If I remove this brick, does the bridge fail?"
- Sufficiency asks: "If I keep only these bricks, is there still a bridge?"

Both matter.
A mechanistic story is much stronger when it passes both tests.

### Mini recap

- Zero ablation is simple but blunt.
- Mean ablation is often more realistic.
- Necessity asks whether removing a component hurts.
- Sufficiency asks whether the proposed circuit alone can still work.
- In IOI, both types of ablation help validate the circuit hypothesis.

---

## 7.7 The Full IOI Circuit

Now we can tell the whole story.
This is the payoff section.

The exact head list in the paper is detailed and sometimes version-dependent.
What matters most pedagogically is the **functional grouping**.

### Circuit overview

A simplified functional pipeline is:

1. **Duplicate-token / early pattern heads** detect repeated-name structure.
2. **S-inhibition heads** use that structure to suppress the subject candidate.
3. **Name-mover heads** copy the correct name into the output.
4. **Negative name-movers** sometimes compete by pushing the wrong name.
5. **Previous-token and induction-like heads** support the routing logic.

Let's walk through each class.

### Name-Mover Heads (Layer 9-10)

These are the stars of the final act.

Their job is simple to say:

> Attend to the position of the correct name and write a residual vector that boosts that name's output logit.

That is why DLA lights them up.

#### What their attention looks like

At the final position, a name-mover head often attends strongly to the token containing the IO name.

A cartoon attention pattern:

```text
Final token attends to earlier positions

When Mary and John went to the store , John gave a drink to [END]
     ^^^^                                               |
     strong attention ----------------------------------+
```

#### Why this works mechanistically

If the head's OV circuit turns a source-name representation into a write direction aligned with that same name's unembedding direction, then attending to the right source position effectively **copies the right name**.

That is why these heads feel like copy heads.

#### How they were found

They stand out under DLA because their direct contribution to IO-minus-S is strongly positive.
They also stand out under patching because replacing them often rescues performance dramatically.

### S-Inhibition Heads (Layer 7-8)

These are a bit subtler.
They do not simply write the answer directly.
Instead, they help by suppressing the subject token.

This is why the paper calls them **S-inhibition** heads.

#### Intuition

Imagine the model is deciding between two names.
One way to improve accuracy is not just to boost the right name, but also to push down the wrong one.

That is what these heads help with.

#### Their indirect role

These heads may affect:

- what later name-mover heads attend to
- how later heads interpret a candidate name
- the residual context that makes the subject less attractive

So their DLA can be modest even though their path-patching effect is large.

#### Why this is interesting

This is a beautiful example of **indirect computation**.
Not every important head is a direct logit writer.
Some heads set the stage for later heads.

### Duplicate Token Heads (Layer 0-1)

These early heads detect that the same name appears multiple times.

Why does that matter in IOI?
Because the subject name often appears in two places, like:

```text
Mary ... John ... John gave ...
```

The repetition of **John** is a clue that John is structurally special in the final clause.

#### Why they are called induction-like

They resemble early ingredients of induction circuits.
They can match repeated tokens and route information about prior occurrences.

In short:

- repeated-name structure enters the model early
- later heads exploit that structure for disambiguation

### Induction Heads in the IOI context

This is where earlier textbook material comes back.

In Chapter 2, induction heads were about continuing repeated sequences.
In IOI, similar machinery helps the model notice repeated names and positional relationships.

The point is not that IOI is literally just an induction task.
The point is that the model seems to reuse familiar motifs:

- previous-token matching
- repeated-token detection
- copying via attention

Transformers are compositional.
Circuits can be built from reusable subcircuits.

### Previous-Token Heads

Previous-token heads attend to the immediately preceding token.
By themselves, that seems almost trivial.
But in transformer circuits, they often act as building blocks.

A previous-token head can help another head know:

- where a phrase boundary is
- what token came before the current repeated name
- how to align patterns across positions

Again, the lesson is that humble local heads can feed more abstract later computation.

### Negative Name-Mover Heads

These are delightful because they show the model is not perfectly neat.

A negative name-mover head acts somewhat like a copy head, but it favors the **wrong** candidate.
In IOI, that usually means boosting the subject token.

#### Why might such heads exist?

Several plausible stories:

- they are useful on other prompts and only harmful on IOI
- they provide a backup heuristic that is usually okay
- they partially cancel overconfident copying
- they reflect imperfect specialization in a small model

Interpretability often reveals not a perfect program, but a **messy compromise** learned by SGD.

#### The funny result

Ablating some negative name-movers can improve IOI performance.
That is a great reminder that not every active component is helping on every task.

### Putting the pieces together in plain English

A rough natural-language story is:

1. Early heads notice repeated names and local token structure.
2. Middle heads infer which repeated name is the subject in the relevant clause.
3. These middle heads suppress or mark the subject as the wrong candidate.
4. Late heads attend to the remaining plausible name and copy it into the logits.
5. Some competing heads push the wrong way, but the main circuit usually wins.

### Full circuit diagram

```mermaid
flowchart LR
    A[Duplicate-token heads L0-L1] --> B[S-inhibition heads L7-L8]
    A --> C[Previous-token / induction-like support]
    C --> B
    B --> D[Name-mover heads L9-L10]
    E[Negative name-movers] --> F[Compete with correct output]
    D --> G[Boost IO logit]
    B --> G
    F --> H[Boost S or suppress IO]
```

### Why the circuit is surprisingly large

One of the paper's most striking lessons is that this simple task requires **many heads**.
The headline number often quoted is 26+ heads in a specific configuration.

This surprises newcomers.
Why so many parts for such a small task?

Three reasons:

- transformers are distributed systems, not tiny symbolic programs
- redundancy and backup behavior exist
- some heads provide support roles rather than direct answer writing

### A worked story on one prompt

Take:

> "When Mary and John went to the store, John gave a drink to"

A plausible circuit narrative is:

- early duplicate-token heads notice that **John** appears twice
- middle heads interpret that repeated **John** as the active subject cue
- S-inhibition heads suppress **John** as the likely answer
- late name-movers attend to **Mary** and write a strong Mary logit
- negative heads may weakly push John, but not enough to win

That is a complete causal story.

### Mini recap

- Name-movers directly copy the correct name.
- S-inhibition heads indirectly rule out the subject.
- Duplicate-token and induction-like heads provide early structure signals.
- Negative name-movers reveal competing heuristics.
- The full circuit is real, multi-step, and more complex than the task description suggests.

---

## 7.8 Validating the Circuit

### Completeness

A circuit is complete if it explains most of the model's behavior on the task.

Operationally, one common test is:

- keep only the proposed circuit
- ablate or corrupt the rest
- see how much of the original logit difference remains

If the circuit preserves a large fraction of performance, that is good completeness evidence.

### Faithfulness

A circuit is faithful if it matches what the model is actually doing, not just something that could in principle solve the task.

This distinction matters.
You can often hand-design a circuit that would solve the prompt.
But the question is whether the model truly uses that circuit.

Faithfulness is supported by:

- patching rescue
- path-patching edges
- DLA alignment
- ablation necessity
- prompt-level consistency across examples

### Minimality

A circuit is minimal if removing any major component causes it to stop working well.

This is like pruning a dependency graph.
If a head can be removed with no effect, maybe it was not core after all.

Minimality is harder than completeness.
Many models contain redundant components.
So sometimes we look for **near-minimal** rather than perfectly minimal circuits.

### The circuit score idea

A convenient way to summarize completeness is a **circuit score**.
One simple version is:

$$
\text{Circuit Score} = \frac{\text{LD}_{\text{circuit-only}}}{\text{LD}_{\text{full}}}
$$

If this ratio is close to 1, the proposed circuit captures most of the task-relevant computation.

### Numeric example

Suppose:

- full model average $\text{LD} = 2.5$
- circuit-only average $\text{LD} = 2.0$

Then:

$$
\text{Circuit Score} = \frac{2.0}{2.5} = 0.8
$$

So the circuit explains 80% of the logit-difference effect.

### Interpreting a score carefully

A circuit score of 0.8 is impressive.
But it is not the same as "we fully understood the model."

It may mean:

- the main route is captured
- some secondary routes remain
- some interactions were lost under ablation
- the score depends on prompt distribution and ablation method

So always pair scalar scores with qualitative analysis.

### Faithfulness checklist

When validating a circuit, ask:

- Does it work across many prompt templates?
- Does it survive different corruption schemes?
- Do multiple tools agree on the same components?
- Do interventions on the circuit produce predicted changes?
- Can competing hypotheses be ruled out?

### Minimality checklist

Ask:

- Which heads can be removed with little change?
- Are some heads only backups?
- Are there redundant copies of the same function?
- Is the chosen circuit the smallest one that still works well?

### Why this matters beyond IOI

Circuit validation is a general scientific problem.
The same standards apply to:

- world-model claims
- safety-relevant features
- deception hypotheses
- tool-use circuits

Without validation, it is easy to tell attractive stories.
With validation, we move closer to genuine explanation.

### Mini recap

- Completeness asks whether the circuit explains most of the effect.
- Faithfulness asks whether it matches the model's real computation.
- Minimality asks whether the circuit can be pruned further.
- Circuit scores are useful summaries, but not enough on their own.

---

## 7.9 Putting It All Together

### The final lesson

IOI became a landmark because it showed that **circuits are not just a metaphor**.
They can be mapped.
They can be tested.
They can be debated in fine detail.

### The surprising complexity

A human can describe the IOI rule in one sentence:

> "The recipient is the non-subject name."

But the model implements this using a web of 26+ heads.
That mismatch is important.

It teaches us that:

- simple behaviors can arise from distributed mechanisms
- understandable tasks do not imply tiny circuits
- reverse-engineering even small models is hard work

### Why this chapter matters historically

Before studies like IOI, one might reasonably wonder whether "circuits" were too fuzzy to identify in real language models.
The IOI paper pushed the field forward by showing a real example in GPT-2 Small with strong causal evidence.

### A scientist's takeaway

The deepest lesson is methodological:

- start with a measurable behavior
- build clean and corrupted datasets
- localize with patching
- trace edges with path patching
- interpret output contributions with DLA
- validate with ablation

That workflow is reusable.

### A practitioner's takeaway

If you want to investigate a new behavior in a model, IOI gives you a template.
Maybe your task is:

- handling negation
- following a chain of references
- selecting the right tool argument
- tracking a world state

The same toolbox applies.

### A philosophical takeaway

Interpretability is often described as "opening the black box."
IOI suggests something more precise.
The box is not uniformly dark.
Some regions become visible when you ask the right causal questions.

### Final diagram

```mermaid
flowchart TD
    A[IOI prompt] --> B[Early duplicate-token and previous-token heads]
    B --> C[Middle S-inhibition heads]
    C --> D[Late name-mover heads]
    D --> E[Positive IO logit difference]
    F[Negative name-movers] --> G[Competing subject signal]
    G -. partially canceled by .-> C
```

### Chapter summary bullets

- IOI is a controlled relational reasoning task.
- The key metric is $\text{LD} = \text{logit}(\text{IO}) - \text{logit}(\text{S})$.
- Activation patching localizes causal information.
- Path patching reveals sender-receiver structure.
- DLA highlights direct logit writers like name-mover heads.
- Ablation tests necessity and sufficiency.
- The resulting circuit includes duplicate-token heads, S-inhibition heads, name-movers, negative name-movers, and support heads.

---

## Exercises

> **How to use these exercises:**
> Try the green ones first.
> Use the yellow ones to build implementation skill.
> Use the red ones as mini-research projects.

### 🟢 Exercise 1: Identify IO and S

For each prompt, label the IO token and the S token.

1. "When Alice and Ben got home, Ben sent a postcard to"
2. "After Emma and Noah talked, Emma handed the keys to"
3. "When Zoe and Liam met outside, Liam showed a photo to"

<details><summary>Solution</summary>

1. IO = Alice, S = Ben.
2. IO = Noah, S = Emma.
3. IO = Zoe, S = Liam.

A quick rule:
The **S token** is the subject of the final clause.
The **IO token** is the other candidate name that should receive the object.

</details>

### 🟢 Exercise 2: Compute logit difference

Suppose the final logits are:

- IO logit = 7.3
- S logit = 6.0

Compute the logit difference.
Then interpret the sign.

<details><summary>Solution</summary>

$$
\text{LD} = 7.3 - 6.0 = 1.3
$$

The sign is positive, so the model prefers the correct indirect object.

</details>

### 🟢 Exercise 3: Interpret patching output

A corrupted prompt has LD = -0.9.
After patching one activation from the clean run, LD becomes 0.2.
What is the rescue effect?
What does it mean qualitatively?

<details><summary>Solution</summary>

The rescue effect is:

$$
0.2 - (-0.9) = 1.1
$$

That is a large positive rescue.
It means the patched activation carried useful causal information for preferring IO over S.

</details>

### 🟢 Exercise 4: Why not just use accuracy?

In one or two paragraphs, explain why logit difference is often more useful than plain accuracy for circuit analysis on IOI.

<details><summary>Solution</summary>

Accuracy throws away magnitude information.
A prompt where the model barely prefers the right name and a prompt where it strongly prefers the right name both count as "correct."

Logit difference keeps the size and direction of the preference.
That makes it much easier to compare interventions and to decompose contributions additively.

</details>

### 🟢 Exercise 5: Design a clean/corrupted pair

Write one clean and one corrupted IOI-style prompt pair suitable for activation patching.
Briefly justify why the pair is informative.

<details><summary>Solution</summary>

One example:

- Clean: "When Mia and Leo arrived, Leo gave a gift to"
- Corrupted: "When Leo and Mia arrived, Leo gave a gift to"

This is useful because the two prompts share most surface structure but differ in name placement, which can change the model's internal resolution process.
A good corrupted prompt should alter the target behavior without changing everything else.

</details>

### 🟡 Exercise 6: Implement activation patching over heads

Using TransformerLens or your own hooks, write a function that:

1. takes a clean and corrupted prompt,
2. caches head outputs on the clean run,
3. patches one head output into the corrupted run,
4. returns the rescued logit difference.

What tensor dimensions do you need to track?

<details><summary>Solution</summary>

At minimum you need to track:

- layer index
- head index
- token position
- residual or head-output dimension

A common structure is a cache indexed by hook name, with tensors shaped something like:

$$
[\text{batch}, \text{pos}, \text{head}, d_{head}]\quad\text{or}\quad[\text{batch}, \text{pos}, d_{model}]
$$

Your patching hook replaces one slice from the corrupted run with the corresponding clean slice before the model continues forward.

</details>

### 🟡 Exercise 7: Make a patching heatmap

Run activation patching over all layers and all positions for one prompt family.
Create a heatmap.
Which regions are bright?
Why do those regions make sense?

<details><summary>Solution</summary>

A typical result shows bright activity in later layers at the final prediction position, plus signal at positions holding the candidate names.
This makes sense because late heads often write the answer directly, while name-token positions are the source locations being attended to.

The precise pattern depends on your corruption setup.
But if every cell looks flat, check your metric, hook points, or prompt construction.

</details>

### 🟡 Exercise 8: Find name-mover heads with DLA

Compute DLA scores for all heads at the final position.
Which heads contribute most positively to IO-minus-S?
What attention pattern would you expect those heads to show?

<details><summary>Solution</summary>

The strongest candidates are heads with large positive projection onto the IO-minus-S unembedding direction.
If they are true name-movers, they should also attend strongly from the final position to the IO token position.

So the combined signature is:

- high positive DLA
- strong attention to the correct earlier name

</details>

### 🟡 Exercise 9: Compare zero and mean ablation

Choose one candidate head.
Measure the change in IOI performance under:

- zero ablation
- mean ablation

Why might the results differ?

<details><summary>Solution</summary>

Zero ablation can create a stronger distribution shift because it inserts an unnatural vector.
Mean ablation often preserves a more realistic baseline activation.

If the head is important, both may hurt performance, but zero ablation can exaggerate the effect or produce noisier behavior.
That difference is part of why interpretability work often compares multiple ablation styles.

</details>

### 🟡 Exercise 10: Build a necessity/sufficiency table

For a small candidate circuit, fill out a table with:

- component name
- effect of ablating it
- effect of keeping only it or its group
- your interpretation

<details><summary>Solution</summary>

A good table should separate direct-output heads from upstream support heads.
Late name-movers often look highly necessary but only moderately sufficient alone.
Upstream heads may show small direct logit effects but strong necessity when downstream heads depend on them.

The main goal is to avoid treating "important" as a one-number concept.
Necessity and sufficiency answer different questions.

</details>

### 🔴 Exercise 11: Implement path patching

Implement sender-receiver path patching for a small set of candidate heads.
Create a matrix of rescue effects from sender heads to name-mover heads.
What edges appear strongest?

<details><summary>Solution</summary>

Your implementation will likely need:

- a clean cache,
- a corrupted run,
- a way to isolate the sender's contribution to what the receiver reads,
- repeated runs over sender/receiver pairs.

Strong edges usually come from middle-layer heads that encode subject disambiguation into late name-movers.
If every sender looks equally strong, your intervention may be too coarse.

</details>

### 🔴 Exercise 12: Validate completeness and minimality

Propose a candidate IOI circuit.
Then test:

1. circuit-only performance,
2. performance after removing one component at a time,
3. performance under a different corruption scheme.

Write a short report on completeness and minimality.

<details><summary>Solution</summary>

A strong answer will report both numbers and interpretations.
For example, a circuit that preserves 80% of the original LD is fairly complete, but if half its components can be removed with almost no change, it is not very minimal.

Testing across corruption schemes matters because a circuit can overfit one intervention style.
A faithful circuit should generalize across reasonable prompt variants.

</details>

### 🔴 Exercise 13: Find a new circuit in a different task

Choose a different relational task, such as:

- subject-verb agreement,
- simple pronoun resolution,
- negation handling,
- copying a repeated delimiter.

Apply the IOI workflow:

- define a metric,
- create clean/corrupted prompts,
- patch,
- attribute,
- ablate,
- propose a circuit.

<details><summary>Solution</summary>

There is no single correct answer.
A good project will:

- use a task with a crisp scalar metric,
- keep prompt families controlled,
- distinguish direct from indirect contributors,
- validate the final story causally.

If you can explain not only **which** components matter but **how they connect**, you are doing real circuit discovery.

</details>

---

## Chapter wrap-up

IOI is one of the clearest demonstrations that a transformer's behavior can be decomposed into an interacting set of interpretable parts.
Not perfectly.
Not effortlessly.
But genuinely.

That is why this chapter matters.
It gives us a case study where the language of **features**, **heads**, and **circuits** cashes out into real experiments.

In the next chapter, we'll ask an uncomfortable question:
what happens when the same style of causal analysis becomes too expensive to run at scale?
That leads us to **attribution patching** and **SAE feature-level circuits**.
