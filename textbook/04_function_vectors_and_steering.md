# Chapter 4: Function Vectors and Steering

> Cross-links:
> [Chapter 3: Linear Probes & Probing](03_linear_probes_and_probing.md) ·
> [Chapter 5: Superposition & Toy Models](05_superposition_and_toy_models.md) ·
> [Chapter 6: Sparse Autoencoders](06_sparse_autoencoders.md) ·
> [Glossary](../GLOSSARY.md)

## Big picture

Imagine you could reach into a model while it is thinking,
turn one internal dial upward,
and make it become a little more honest,
a little more positive,
or a little more likely to translate.
That is the dream behind **steering**.

The core intuition is simple.
If a model stores useful concepts as directions in its internal activation space,
then maybe we can add one of those directions during inference,
which means during the forward pass at test time,
and shift the model's behavior without retraining it.

This chapter studies two closely related ideas.
The first is **activation addition**,
often called **steering vectors**.
The second is **function vectors**,
where the added direction is supposed to represent not just a concept,
but a reusable function the model can carry out.

We will build the idea slowly.
We will start with intuition.
Then we will do the math.
Then we will walk through code.
Then we will ask the most important question in interpretability:
**did the intervention really work,
or did it only look like it worked?**

## Learning goals

By the end of this chapter,
you should be able to:

- explain what a steering vector is in plain language,
- compute a steering vector from contrasting prompts,
- choose a layer and position for an intervention,
- distinguish behavioral success from causal understanding,
- explain what function vectors are trying to capture,
- implement steering with hooks or nnsight,
- evaluate both benefits and side effects.

---

## 4.1 Motivation: Can We Control Model Behavior?

### The dream

Mechanistic interpretability often starts with a hopeful picture of representation.
A model's hidden state,
which is just the internal vector it is carrying from layer to layer,
might contain directions for concepts like:

- positivity,
- code completion,
- Spanish translation,
- refusal,
- uncertainty,
- or the idea that a sentence is about cheese.

If that picture is even partly true,
then maybe we do not need to fine-tune the whole model to change behavior.
Maybe we can just add the right direction.

That is attractive for at least three reasons.

1. It is fast.
   You intervene at inference time.
   No retraining loop is required.
2. It is local.
   You can test one layer,
   one position,
   one vector.
3. It is scientific.
   If a direction really changes a behavior,
   that is evidence that the direction was participating in the computation.

### Activation addition vs fine-tuning

**Fine-tuning** means updating the model's weights.
The weights are the parameters stored in matrices like $W_Q$, $W_K$, $W_V$, $W_O$, and the MLP weights.
Fine-tuning can be powerful,
but it is expensive,
potentially brittle,
and often hard to interpret.

**Activation addition** does something different.
It leaves the weights untouched.
Instead,
it changes the activations,
which are the temporary values produced while the model processes one prompt.

A rough cartoon looks like this:

```text
Fine-tuning:
input -> model weights change -> future behavior changes

Activation addition:
input -> same model weights -> add vector to hidden state -> current behavior changes
```

So activation addition is not weight editing.
It is more like putting a temporary lens on the model's current thought process.

### Why the residual stream matters

The **residual stream** is the main communication channel inside a transformer.
Attention heads read from it and write to it.
MLP layers read from it and write to it.
At the end,
the unembedding matrix reads from it to produce logits,
which are the raw scores for the next token.

That is why many steering methods target the residual stream.
If you can change the shared workspace,
you can influence many downstream computations at once.

```mermaid
flowchart LR
    A[Token embeddings] --> B[Residual stream]
    B --> C[Attention block]
    C --> B
    B --> D[MLP block]
    D --> B
    B --> E[More layers]
    E --> F[Final residual state]
    F --> G[Unembedding to logits]
```

### The cheese direction story

A famous family of experiments,
often associated with Anthropic and with work by Turner et al.,
showed that some behaviors can be nudged by adding a direction sometimes nicknamed the **cheese direction**.

The details vary across implementations,
but the headline intuition is memorable:

- collect prompts associated with a concept,
- collect contrasting prompts without that concept,
- compare internal activations,
- average the difference,
- add that difference back into new runs.

If the model starts producing more cheese-related completions,
then the direction appears to contain some representation of “cheese-ness”.

Now,
that does **not** automatically mean the model has a single cheese neuron,
or that the direction is pure,
or that we have isolated the full causal mechanism.
But it is a strong clue.

### Why this matters scientifically

There are two levels of excitement here.

The first is engineering excitement:
“Great,
I can steer a model without retraining.”

The second is scientific excitement:
“Interesting,
internal directions might correspond to interpretable features or functions.”

Mechanistic interpretability cares deeply about the second level.
We do not only want to make models do things.
We want to understand **why** an intervention works,
which layers use it,
and what other computations it accidentally drags along.

### A tiny intuition pump

Suppose a model has a hidden state vector in $\mathbb{R}^4$.
Let the basis directions loosely mean:

- dimension 1: food topics,
- dimension 2: positivity,
- dimension 3: French,
- dimension 4: caution.

If the “cheese” concept points mostly along the food axis and partly along the French axis,
then adding that vector could make outputs more likely to mention cheese,
camembert,
parmesan,
or French cuisine.

This toy picture is too neat for real models,
but it captures the big idea.
A concept can be represented as a direction,
not necessarily as a single neuron.

### Worked micro-example

Suppose the model activation at one layer and one token position is:

$$
h = [1.2,\ -0.4,\ 0.1,\ 0.7]
$$

and suppose we extracted a steering vector:

$$
v_{\text{cheese}} = [0.3,\ 0.1,\ 0.4,\ -0.1]
$$

If we add it with coefficient $c = 2$,
then the new activation is:

$$
h' = h + 2v_{\text{cheese}} = [1.8,\ -0.2,\ 0.9,\ 0.5]
$$

Nothing mystical happened.
We literally shifted the point in activation space.
The mystery is downstream:
what does the rest of the network do with that shift?

### Key takeaway

Steering is exciting because it suggests a bridge between:

- **representation**: what is encoded in hidden states,
and
- **control**: how we can intervene on those states.

That bridge is not perfect.
But it is one of the clearest places where mechanistic interpretability becomes actionable.

---

## 4.2 Steering Vectors / Activation Addition

### What is a steering vector?

A **steering vector** is a vector you add to an internal activation to change model behavior.
Most often,
you add it to the residual stream at a chosen layer and token position.

Mathematically,
if $h_{\ell,p}$ is the activation at layer $\ell$ and position $p$,
then steering gives:

$$
h'_{\ell,p} = h_{\ell,p} + c\vec{v}
$$

where:

- $\vec{v}$ is the steering vector,
- $c$ is the steering magnitude or coefficient,
- $\ell$ is the chosen layer,
- $p$ is the chosen position.

The phrase **activation addition** is almost literal.
You are adding a vector to an activation.

### Why a difference vector makes sense

How do we get $\vec{v}$?
A common method is the **contrast pair** approach.

You assemble two sets of prompts:

- prompts where the concept is present,
- prompts where the concept is absent.

Then you run the model,
cache the activations,
and average them separately.
The difference between the means becomes your steering vector:

$$
\vec{v} = \operatorname{mean}(\text{activations}_{+}) - \operatorname{mean}(\text{activations}_{-})
$$

Why might this work?
Because averaging cancels some irrelevant variation,
while preserving the consistent shift associated with the concept of interest.

### Contrast pairs in plain language

Think of contrast pairs as “before vs after” examples,
but with careful matching.
If you want a positivity vector,
you do **not** want your positive prompts to all be long and your negative prompts to all be short.
Then your vector might partly encode length instead of sentiment.

Better pairs are matched except for the concept.
For example:

```text
Positive: "The movie was delightful and uplifting."
Negative: "The movie was bleak and depressing."

Positive: "I am grateful for your help."
Negative: "I resent your help."
```

The more carefully you control nuisance differences,
the more meaningful your direction usually becomes.

### Step-by-step recipe

1. Choose a concept you want to steer.
2. Build positive and negative prompt sets.
3. Choose a layer and token position to read activations from.
4. Run the model on all prompts.
5. Compute the mean activation for the positive set.
6. Compute the mean activation for the negative set.
7. Subtract to obtain the steering vector.
8. Add the vector during inference on new prompts.
9. Evaluate behavior and side effects.

### ASCII picture

```text
Positive prompts  ----> activations ----> mean_plus  ---\\
                                                     subtract ---> steering vector v
Negative prompts  ----> activations ----> mean_minus --/
```

### Where to read activations from

This choice matters a lot.
A transformer has many layers and many token positions.
The model may represent the same concept differently across them.

Common choices:

- residual stream before an attention block,
- residual stream after an attention block,
- residual stream after an MLP block,
- final token position only,
- all positions averaged,
- specific structurally meaningful positions.

For next-token generation,
people often focus on the **last position**,
because that is the position used to predict the next token.
But if the concept is distributed across earlier tokens,
other positions may matter too.

### Which layer should you use?

There is no universal best answer.
A useful intuition is:

- early layers often contain local or lexical information,
- middle layers often contain more abstract task information,
- late layers are closer to the final output and may be easier to steer behavior directly.

In practice,
you usually sweep across several layers.
A vector that works beautifully at layer 16 might fail at layer 4 or layer 30.

### Which position should you add it to?

Again,
this depends on the task.
Common options are:

- add at the final prompt position before generation,
- add at every generated position,
- add only at selected token positions,
- add during the whole generation loop.

If you only add once at the prompt boundary,
you are giving the model an initial nudge.
If you add at every new token,
you are applying a sustained force.

### Magnitude: how much should you add?

The scalar $c$ matters enormously.
Too small,
and nothing changes.
Too large,
and the model may become incoherent,
repetitive,
or dominated by the steering concept.

A good habit is to **sweep magnitudes**:

$$
c \in \{-4,-2,-1,-0.5,0,0.5,1,2,4\}
$$

Why include negative values?
Because if $+v$ steers toward a concept,
then $-v$ often steers away from it.
That symmetry is useful evidence that the direction is meaningful.

### Normalization

Suppose one direction has norm $20$ and another has norm $0.8$.
If you add both with $c=1$,
you are not making a fair comparison.
That is why many experiments normalize the vector first:

$$
\hat{v} = \frac{v}{\|v\|}
$$

Then the magnitude $c$ has a more interpretable meaning.

### Full worked example: building a steering vector

Let us do a tiny numerical example with three-dimensional activations.
Pretend we are steering toward “politeness”.

Positive prompt activations:

$$
a_1^+ = [2, 1, 0],\quad a_2^+ = [4, 1, 2],\quad a_3^+ = [3, 2, 1]
$$

Negative prompt activations:

$$
a_1^- = [1, 0, 0],\quad a_2^- = [2, 0, 1],\quad a_3^- = [1, 1, 0]
$$

Compute the means:

$$
\mu_+ = \frac{1}{3}[2+4+3,\ 1+1+2,\ 0+2+1] = [3, 4/3, 1]
$$

$$
\mu_- = \frac{1}{3}[1+2+1,\ 0+0+1,\ 0+1+0] = [4/3, 1/3, 1/3]
$$

Now subtract:

$$
v = \mu_+ - \mu_- = [5/3, 1, 2/3]
$$

Suppose a new prompt has activation:

$$
h = [0.5, 0.2, -0.1]
$$

Add the vector with $c = 0.6$:

$$
h' = h + 0.6v = [0.5,0.2,-0.1] + [1.0,0.6,0.4] = [1.5,0.8,0.3]
$$

Now the remaining layers process $h'$ instead of $h$.
If the vector really captures politeness,
the output may become more polite.

### Why the worked example is incomplete

This example shows the arithmetic,
but not the hard part.
The hard part is whether the difference vector isolates the concept,
rather than unrelated confounds.

For example,
maybe all your positive prompts were longer,
used rarer words,
or happened to contain more commas.
Then your vector may encode those properties too.

That is why good steering experiments care so much about dataset design.

### Common failure modes

Here are the mistakes beginners make most often:

- using tiny contrast sets,
- failing to match prompt length and style,
- reading from one arbitrary layer without sweeping,
- using only one evaluation prompt,
- judging success from a single cherry-picked sample,
- ignoring negative steering,
- forgetting to normalize or record vector norm,
- concluding causal understanding from a behavioral shift alone.

### Practical checklist

Before trusting a steering vector,
ask:

- Does $+v$ increase the target behavior?
- Does $-v$ decrease it?
- Does the effect generalize to held-out prompts?
- Does it work across a range of magnitudes?
- Does it preserve fluency reasonably well?
- Does it still work when prompt wording changes?

If several of those answers are “no”,
you may have found a fragile artifact,
not a robust concept direction.

---

## 4.3 Function Vectors

### Steering a concept vs steering a function

A concept vector says something like:
“make the model think more about X.”

A **function vector** aims at something stronger:
“make the model perform a reusable computation.”

This idea was popularized by the paper **Function Vectors in Large Language Models** by Todd et al. (2023).
The proposal is that some internal directions are not just about content,
but about functions such as:

- translating,
- mapping country to capital,
- converting singular to plural,
- doing analogy-like transformations.

### Plain-language definition

A **function** here means a reusable input-output rule.
For example:

- “France -> Paris”
- “Japan -> Tokyo”
- “Italy -> Rome”

All of those examples share a function:
map a country to its capital.
The specific tokens change,
but the transformation stays the same.

A **function vector** is an internal vector that seems to implement or retrieve that transformation.

### Why attention heads enter the story

Attention heads do not merely route information.
Their outputs can write task-relevant directions into the residual stream.
So one research program is:

1. run an in-context learning task,
2. identify which heads contribute most,
3. extract the vector those heads write,
4. test whether injecting that vector transfers the function to new contexts.

### What is DLA?

**Direct Logit Attribution**,
often abbreviated **DLA**,
is a tool for estimating how much a component contributes to the final logits for a target token.

In simple terms,
you ask:
if this head writes vector $r$ into the residual stream,
how much does $r$ line up with the unembedding direction for the answer token?

If $W_U$ is the unembedding matrix,
then $rW_U$ gives the head's contribution to vocabulary logits.
High contribution to the correct answer is evidence that the head is helping implement the task.

### Extraction pipeline for function vectors

A typical extraction procedure looks like this:

```text
1. Build a few-shot prompt that demonstrates a task.
2. Run the model and cache activations.
3. Use DLA or related tools to find important heads.
4. Read the output vectors of those heads.
5. Aggregate them into a candidate function vector.
6. Inject that vector into new prompts without demonstrations.
7. Measure whether the task transfers.
```

### Mermaid map of the idea

```mermaid
flowchart TD
    A[Few-shot prompt] --> B[Run model]
    B --> C[Cache head outputs]
    C --> D[Rank important heads with DLA]
    D --> E[Aggregate selected head outputs]
    E --> F[Candidate function vector]
    F --> G[Inject into new zero-shot prompt]
    G --> H[Test whether task behavior appears]
```

### Why this is interesting for in-context learning

**In-context learning**,
often shortened to **ICL**,
means the model learns a task from examples placed in the prompt,
without changing weights.

A striking hypothesis is:
maybe the prompt examples do not “teach” the model from scratch.
Maybe they **retrieve** an already-learned function,
which is then instantiated as a function vector in the residual stream.

That would mean few-shot prompting is partly a retrieval mechanism,
not only an on-the-fly optimizer.

### The universal function claim

Some function-vector work suggests that,
for certain tasks,
roughly the same internal vector can work across different contexts.
That is what people mean by the “universal function” flavor of the claim.

But be careful.
Universal here does **not** mean literally context-free in every prompt.
It means there is meaningful transfer across multiple held-out contexts.
That is impressive,
but still limited.

### Worked intuition example: capitals task

Imagine a few-shot prompt:

```text
France -> Paris
Japan -> Tokyo
Italy -> Rome
Spain ->
```

The model uses the examples to infer the task.
Now suppose we identify a set of heads whose outputs strongly favor the correct capital token.
If we aggregate their outputs into a vector $v_{\text{capital-function}}$,
then we can test:

```text
Zero-shot prompt: Germany ->
Inject v_capital-function
Does the model become more likely to say Berlin?
```

If yes,
that suggests the vector carries some reusable task structure.

### A caution about interpretation

Function vectors are tempting because they sound clean.
But several interpretations are possible.
The vector might encode:

- the task rule itself,
- a task setup state,
- an output-style bias,
- a mixture of content and function,
- or a prompt-specific artifact.

So when someone says,
“this is the translation function vector,”
a good scientific reaction is:
“Interesting.
What controls ruled out easier explanations?”

### Relation to steering vectors

Steering vectors and function vectors live on a spectrum.

- A steering vector may capture a broad concept or behavior.
- A function vector aims to capture a reusable computation.

In both cases,
the operational move is similar:
add a direction to an internal activation.
The difference is what explanatory story we tell about that direction.

### A minimal pseudo-derivation

Suppose important heads are indexed by $H$.
For each head $h \in H$,
let $o_h$ be its output vector at a key token position.
One simple aggregate is:

$$
v_{\text{func}} = \sum_{h \in H} \alpha_h o_h
$$

where $\alpha_h$ weights heads by importance.
Those weights might come from DLA,
manual selection,
or another attribution method.

Then a downstream intervention is:

$$
r' = r + c v_{\text{func}}
$$

where $r$ is the residual stream.

### What counts as evidence?

Evidence for a function vector gets stronger if:

- it transfers to new prompt templates,
- it works for new entities,
- it outperforms random directions,
- it is robust to modest layer changes,
- ablating the source heads hurts the task,
- injecting the vector partially rescues the task.

That last point is important.
Ablation and rescue together are much more convincing than steering alone.

### Intuition checkpoint

Here is a useful sentence to keep in your head:

> A function vector is the hypothesis that a reusable task can be represented as a reusable direction.

That sentence is simple,
but it packs in an enormous scientific claim.
Most of the interesting work is figuring out when that claim is actually true.

---

## 4.4 Implementing Steering with nnsight / Hooks

### Two practical styles

There are two common ways to implement steering interventions in Python:

1. a **hook-based** approach,
   often with TransformerLens,
2. an **intervention API** approach,
   such as nnsight.

Both let you modify internal activations during a forward pass.
The difference is mostly ergonomics.

### The hook idea

A **hook** is a function attached to a named activation point.
When the model reaches that point,
your hook can inspect or modify the activation.

In TransformerLens,
this often means:

- choose a hook point name,
- define a function that receives the activation tensor,
- return the modified tensor.

### A minimal steering workflow

```text
1. Collect contrast prompts.
2. Cache activations at a hook point.
3. Compute mean difference vector.
4. Define a hook that adds c * vector.
5. Run new prompts with the hook active.
6. Compare outputs and logits.
```

### TransformerLens example: extracting activations

```python
import torch
from transformer_lens import HookedTransformer

model = HookedTransformer.from_pretrained("gpt2-small")

prompts_pos = [
    "I love helping people.",
    "The gift was thoughtful and kind.",
]
prompts_neg = [
    "I hate helping people.",
    "The gift was cruel and rude.",
]

layer = 8
hook_name = f"blocks.{layer}.hook_resid_post"

def get_last_token_activations(prompts):
    acts = []
    for prompt in prompts:
        _, cache = model.run_with_cache(prompt)
        resid = cache[hook_name][0, -1, :].detach()
        acts.append(resid)
    return torch.stack(acts)

acts_pos = get_last_token_activations(prompts_pos)
acts_neg = get_last_token_activations(prompts_neg)

v = acts_pos.mean(dim=0) - acts_neg.mean(dim=0)
v = v / (v.norm() + 1e-8)
```

### Why normalize in code?

That last line makes experiments easier to compare.
Without normalization,
a large-norm vector can look “better” simply because it is larger.

### TransformerLens example: adding the vector

```python
steering_strength = 2.0

def steering_hook(resid, hook):
    resid[:, -1, :] = resid[:, -1, :] + steering_strength * v
    return resid

prompt = "Write one sentence about customer service:"
steered_logits = model.run_with_hooks(
    prompt,
    fwd_hooks=[(hook_name, steering_hook)],
)
```

This code adds the vector only at the final prompt position.
That is a common starting point,
but not the only option.

### What if you want to steer every generated token?

Then you need to apply the hook during generation,
not just the initial forward pass.
Depending on the library,
you may wrap the generate function or repeatedly intervene at each step.

Conceptually:

```text
for each new token:
    run forward pass
    at chosen hook point add steering vector
    sample next token
```

### nnsight approach

nnsight gives a more explicit intervention style.
The exact syntax can change by version,
but the spirit is:

```python
import torch
from nnsight import LanguageModel

model = LanguageModel("openai-community/gpt2")
layer = 8
strength = 2.0

with model.trace("Write one sentence about customer service:") as tracer:
    resid = model.transformer.h[layer].output[0]
    resid[:, -1, :] += strength * v
    output = model.lm_head.output.save()

logits = output.value
```

The nnsight style feels like saying,
“while tracing this run,
reach into this internal tensor and modify it.”

### Measuring effect with logits

Behavioral samples are useful,
but noisy.
A sharper measure is often **logit difference**.
Suppose you care whether the model prefers “kind” over “rude”.
Then compare:

$$
\Delta = \text{logit}(\text{kind}) - \text{logit}(\text{rude})
$$

If steering increases $\Delta$ consistently,
that is stronger evidence than one lucky completion.

### Code: checking target token change

```python
kind_id = model.to_single_token(" kind")
rude_id = model.to_single_token(" rude")

base_logits = model(prompt)[0, -1]
steered_logits = model.run_with_hooks(
    prompt,
    fwd_hooks=[(hook_name, steering_hook)],
)[0, -1]

base_diff = (base_logits[kind_id] - base_logits[rude_id]).item()
steered_diff = (steered_logits[kind_id] - steered_logits[rude_id]).item()

print({"base_diff": base_diff, "steered_diff": steered_diff})
```

### Worked numeric example: logit change

Suppose before steering:

$$
\text{logit}(\text{kind}) = 2.1,\quad \text{logit}(\text{rude}) = 1.8
$$

Then:

$$
\Delta_{\text{base}} = 2.1 - 1.8 = 0.3
$$

After steering:

$$
\text{logit}(\text{kind}) = 2.8,\quad \text{logit}(\text{rude}) = 1.5
$$

So:

$$
\Delta_{\text{steered}} = 2.8 - 1.5 = 1.3
$$

The improvement is:

$$
1.3 - 0.3 = 1.0
$$

That is a clean signal that the model's preference shifted in the intended direction.

### Best practices

If you only remember one implementation checklist,
remember this one:

- normalize vectors,
- sweep over magnitudes,
- test multiple layers,
- test multiple prompts,
- record both logits and generated text,
- compare against random-vector controls,
- test negative steering,
- keep prompt formatting consistent.

### Random controls matter

Suppose you add any random vector of the same norm,
and it also changes output a lot.
Then your supposed steering vector may not be special.

A good control experiment is:

- sample random directions,
- normalize them to the same norm,
- add them at the same layer and magnitude,
- compare the target metric.

If your learned vector strongly outperforms random controls,
that is much more convincing.

### A note on LayerNorm

Real transformers often apply LayerNorm,
which rescales activations.
That means “add vector of size 2” does not have an identical downstream effect everywhere.
LayerNorm can shrink,
rotate effectively,
or otherwise change how your intervention matters.

So when a vector works at one site and fails at another,
LayerNorm and local circuit context may be part of the reason.

### A note on tokenization

Always inspect tokens.
A target like “kind” may tokenize differently depending on spacing.
For GPT-style models,
`" kind"` and `"kind"` are often different tokens.
That detail can completely change logit measurements.

### Robust experimentation loop

```text
for layer in candidate_layers:
    compute steering vector at layer
    for strength in strength_grid:
        run held-out prompts
        measure logit change
        sample text
        record side effects
```

You should think like an experimental scientist,
not just a demo author.

---

## 4.5 Evaluating Steering Interventions

### The key question

How do you know whether steering worked?

This sounds obvious,
but it is where many experiments get sloppy.
A single changed completion is not enough.
A visually pleasing example is not enough.
You need metrics.

### Behavioral evaluation

The most direct test is behavioral.
Ask whether outputs move in the intended direction.

Examples:

- more positive sentiment,
- more mentions of cheese,
- more likely to produce a capital city,
- higher refusal rate on unsafe prompts,
- stronger translation behavior.

Behavioral evaluation is valuable because it checks the thing humans care about.
But it is noisy.
Sampling randomness,
prompt phrasing,
and generation settings all matter.

### Logit-based evaluation

The next level is to inspect logits.
Because logits are the model's pre-softmax scores,
they tell you what the model prefers before sampling noise is introduced.

Useful metrics include:

- target token logit,
- logit difference between target and distractor,
- rank of the target token,
- probability mass on a target set of tokens.

### Example: target set evaluation

Suppose your steering aims to make the model output capitals.
Then instead of measuring only one token,
you can measure total probability on a set:

$$
P_{\text{capitals}} = \sum_{t \in \mathcal{C}} p(t)
$$

where $\mathcal{C}$ is a set of capital-city tokens.
This can be helpful when several correct answers or spellings are possible.

### Intervention-specific metrics

For function vectors,
you may care about transfer accuracy.
For example:

- base zero-shot accuracy on a task,
- zero-shot accuracy with function-vector injection,
- few-shot accuracy without injection,
- ablated few-shot accuracy,
- rescued accuracy after injection.

A nice summary table might look like this:

```text
Condition                     Accuracy
--------------------------------------
Zero-shot baseline              22%
Zero-shot + function vector     48%
Few-shot baseline               71%
Few-shot with key heads ablated 31%
Ablated few-shot + injection    55%
```

### Side effects matter

A steering vector can “work” and still be bad.
Maybe it increases positivity,
but also:

- makes outputs repetitive,
- reduces factuality,
- makes the model ignore instructions,
- shifts unrelated topics,
- or raises toxicity elsewhere.

So evaluation should include side-effect checks.

### A simple side-effect framework

Measure three buckets:

1. **Target effect**
   Did the desired behavior increase?
2. **General quality**
   Did coherence,
   fluency,
   or task accuracy collapse?
3. **Off-target drift**
   Did unrelated behaviors move unexpectedly?

### Counterfactual thinking

A good steering intervention should ideally produce a counterfactual like:

> same prompt,
same model,
same everything else,
except the target behavior moved.

That means we want the intervention to be as selective as possible.
The less collateral movement,
the cleaner the mechanistic story.

### A/B prompt testing

A practical technique is to build matched prompt pairs:

- one where the target behavior should matter,
- one where it should not.

For instance,
a politeness vector should affect customer-service replies,
but ideally should not ruin arithmetic answers.

If it helps in-domain and barely hurts out-of-domain,
that is promising.

### Worked example: selectivity score

Suppose on a held-out set:

- target logit difference improves by $+1.4$,
- arithmetic accuracy drops by $2\%$,
- repetition rate rises by $1\%$.

That looks much better than a case where:

- target logit difference improves by $+1.6$,
- arithmetic accuracy drops by $25\%$,
- repetition rate rises by $18\%$.

The second vector is strong but messy.
The first is weaker but cleaner.
For interpretability,
clean often beats dramatic.

### Why held-out prompts are essential

If you compute a vector from one prompt set and evaluate on the same prompts,
you may only be measuring memorized quirks.
Held-out prompts test generalization.

This is exactly the same reason we care about train/test splits in machine learning more broadly.

### Statistical thinking

If you run steering on 100 prompts,
report:

- mean effect,
- variance or standard deviation,
- number of prompts,
- prompt categories,
- random seed or decoding settings.

Interpretability experiments are still experiments.
They become more useful when reported that way.

### Stronger causal evidence

Behavior change after injection is evidence.
But stronger causal evidence often combines multiple operations:

- ablate candidate components,
- observe task failure,
- inject vector,
- observe partial or full rescue.

This triangle of evidence is much stronger than a pure addition demo.

### Evaluation checklist

Before writing “steering succeeded,”
check whether you can honestly answer yes to most of these:

- Did I evaluate on held-out prompts?
- Did I test multiple magnitudes?
- Did I compare against random directions?
- Did I inspect both logits and text?
- Did I quantify side effects?
- Did I test whether negative steering reverses the effect?
- Did I report averages,
  not just best examples?

---

## 4.6 Relationship to In-Context Learning

### The big question

Why do few-shot examples help so much?

One answer is purely behavioral:
the prompt shows the pattern,
so the model copies it.

A more mechanistic answer is richer:
those examples may push the residual stream into a state that retrieves or activates a task-specific function.

That is where steering and in-context learning meet.

### ICL as implicit steering

A few-shot prompt can be thought of as a natural intervention.
Instead of manually adding a vector,
you write examples,
and the model itself computes internal activations that shift later behavior.

In that sense,
ICL may be doing endogenous steering,
meaning steering generated by the model's own forward pass.

### Examples as directions

Suppose you prepend:

```text
cat -> gato
dog -> perro
house -> casa
book ->
```

Those examples create a task context.
One interpretability hypothesis is that the context constructs a direction corresponding to “translate English nouns into Spanish”.
That direction may then bias downstream processing of `book ->`.

### Function retrieval view

Under the function-vector lens,
few-shot examples are not the function themselves.
They are clues that help the model retrieve a function already latent in its weights.

That is a powerful idea.
It suggests the prompt is not teaching the model new knowledge in real time.
Instead,
it is choosing which pre-learned tool to activate.

### Connection to induction heads

**Induction heads** are attention heads that help continue repeated patterns.
They are a famous mechanistically understood structure in transformers.
In very rough terms,
induction heads can look for previous occurrences of a pattern and copy what came next.

Why mention them here?
Because some simple forms of ICL can be partially explained by induction-like behavior:

- find a relevant earlier example,
- align the current query with that example,
- copy or transform what followed.

That does not explain all of ICL,
but it gives a concrete mechanism for some cases.

### Steering vs prompting

Steering and prompting are different tools.

Prompting says:
“change the input so the model changes its own internal state.”

Steering says:
“directly change the internal state.”

The second can be viewed as a shortcut through the causal graph.

```text
Prompt engineering:    prompt -> activations -> behavior
Activation steering:   prompt ---------> altered activations -> behavior
```

### Why this connection matters

If function vectors really capture reusable task states,
then steering can become a way to study ICL scientifically.
You can ask:

- Which layers carry the task state?
- Which heads write it?
- Can I remove it and hurt the task?
- Can I inject it and restore the task?

This moves us from “few-shot prompting works”
to “here is part of the computation that makes it work.”

### Worked thought experiment

Imagine a 3-shot capitals prompt boosts a country-to-capital task.
Now ablate the key heads that seemed important.
Accuracy drops.
Then inject the candidate function vector at a late layer.
Accuracy partially recovers.

That would suggest:

- the few-shot examples created an internal task state,
- those heads contributed to writing that state,
- the injected vector reinstated part of it.

This is exactly the kind of mechanistic story the field hopes to build.

### Limits of the analogy

Do not overstate the connection.
ICL may involve:

- pattern matching,
- retrieval,
- task inference,
- working memory,
- and multi-step composition.

A single vector may only capture one part of that process.
So “ICL is just steering” is too strong.
But “steering provides a window into ICL” is very plausible.

---

## 4.7 Limitations and Ethical Considerations

### Steering does not always generalize

A vector can work on one template and fail on another.
It can work for one phrasing and not another.
It can work at one magnitude and then break dramatically.

That is common.
Real model representations are messy,
context-dependent,
and often entangled with other features.

### Surface behavior vs internal belief

A crucial warning:
steering changes behavior,
but behavior is not the same thing as “belief.”

If you steer a model toward honesty-like outputs,
you have not necessarily made it internally truthful in any deep sense.
You may have only changed the surface style or local token preferences.

This distinction matters a lot,
especially in safety contexts.

### Entanglement

A steering vector might mix together:

- the target concept,
- writing style,
- sentiment,
- topic,
- instruction-following,
- and token-frequency artifacts.

When that happens,
you do not have a clean scientific handle.
You have a blended direction.

### Distribution shift

A direction extracted from Wikipedia-like prompts may fail on dialogue prompts.
A direction extracted on English text may not transfer well to code.
A function vector from easy examples may fail on hard ones.

Always ask:
what distribution was the vector trained or extracted on,
and what distribution am I testing it on?

### Misuse risks

Steering can be used for good purposes,
such as:

- improving harmlessness,
- testing safety hypotheses,
- studying internal representations,
- creating diagnostic probes.

But it can also be used irresponsibly,
for example to bypass safety behaviors,
intensify persuasion,
or manipulate outputs in opaque ways.

So the ethical stance should be:
use steering to improve understanding,
robustness,
and accountability,
not to hide or intensify failure modes.

### Scientific humility

Because steering effects can be dramatic,
it is easy to tell ourselves a neat story too quickly.
Be cautious with claims like:

- “this is the honesty vector,”
- “this head contains the translation function,”
- “we found the belief direction.”

A better style is:

> We found a direction that reliably shifts behavior X under conditions Y,
and we have partial evidence that it interacts with mechanism Z.

That statement is less flashy,
but much more scientifically solid.

### Practical limitations summary

Steering is limited by:

- representation entanglement,
- layer dependence,
- magnitude sensitivity,
- prompt sensitivity,
- possible side effects,
- incomplete causal understanding.

### Ethical checklist

Before deploying or publishing a steering method,
ask:

- What behavior is being changed?
- How robust is the effect?
- What are the side effects?
- Could this be used to hide unsafe internal reasoning?
- Am I overstating what the intervention means?

### Closing intuition

Steering is exciting because it feels like touching thought.
But in science,
feeling close is not the same as understanding.
Use steering as a microscope,
not as a magic wand.

---

## Exercises

### Exercise 4.1 — Contrast prompts for a simple concept 🟢

Pick a concept such as positivity,
formality,
or excitement.
Write 10 positive prompts and 10 negative prompts that differ mainly in that concept.
Explain what confounds you tried to control.

<details><summary>Solution</summary>
A good answer uses matched prompt templates,
for example changing sentiment words while keeping length,
punctuation,
and topic roughly fixed.
The key idea is to reduce nuisance differences like prompt length or rare vocabulary,
so the mean-difference vector is more likely to isolate the concept.
</details>

### Exercise 4.2 — Compute a mean-difference vector by hand 🟢

Use the activations below:

$$
a_1^+ = [1,2],\ a_2^+ = [3,4],\ a_1^- = [0,1],\ a_2^- = [2,1]
$$

Compute $\mu_+$,
$\mu_-$,
and $v = \mu_+ - \mu_-$.

<details><summary>Solution</summary>
$$
\mu_+ = [2,3],\quad \mu_- = [1,1],\quad v = [1,2]
$$
The arithmetic is simple,
but the exercise reinforces that a steering vector is just an averaged contrast direction.
</details>

### Exercise 4.3 — Why normalize? 🟢

Explain why comparing two steering vectors without normalization can be misleading.
Give a toy example.

<details><summary>Solution</summary>
If one vector has norm 10 and another has norm 1,
adding both with coefficient 1 does not apply equally strong interventions.
A larger raw norm can appear more effective even if its direction is not more meaningful.
Normalizing makes the magnitude parameter easier to interpret and compare.
</details>

### Exercise 4.4 — Final-token vs all-token steering 🟢

In your own words,
compare adding a vector only at the final prompt position with adding it at every generated token.
When might each choice make sense?

<details><summary>Solution</summary>
Final-token steering gives a one-time nudge before generation starts.
All-token steering repeatedly reinforces the intervention and can produce stronger effects,
but it may also create larger side effects.
A one-time nudge is often cleaner for analysis,
while all-token steering can be useful when the behavior needs sustained pressure.
</details>

### Exercise 4.5 — Implement extraction with hooks 🟡

Using TransformerLens or a similar library,
extract residual-stream activations at one layer for two contrasting prompt sets.
Compute the normalized mean-difference vector.
Report:

- prompt sets,
- layer used,
- vector norm before normalization,
- final vector shape.

<details><summary>Solution</summary>
A good solution caches `hook_resid_post` or a similar hook point,
stacks the last-token activations,
computes separate means,
and subtracts them.
It also prints the raw norm before normalization.
The most important habit is documentation:
recording the exact prompt construction and hook point.
</details>

### Exercise 4.6 — Sweep steering magnitudes 🟡

Choose magnitudes such as $-4,-2,-1,0,1,2,4$.
For each magnitude,
measure the change in a target logit difference.
Plot the result or summarize it in a table.

<details><summary>Solution</summary>
A strong answer shows a monotonic or at least systematic relationship over a moderate range,
not just one cherry-picked value.
Negative magnitudes should often reverse the effect if the vector is meaningful.
If the curve is wildly unstable,
that suggests the intervention is fragile or oversized.
</details>

### Exercise 4.7 — Multiple prompts, not one prompt 🟡

Design a held-out evaluation set of at least 20 prompts.
Explain why one beautiful steering demo is scientifically weak.

<details><summary>Solution</summary>
One prompt can be an accident.
A held-out prompt set tests whether the effect generalizes across wording,
style,
and content.
Mechanistic claims become much stronger when they survive distributional variation rather than living in a single handcrafted example.
</details>

### Exercise 4.8 — Behavioral vs logit metrics 🟡

Describe one case where behavioral sampling could hide a real steering effect,
and one case where logits could show an effect even though the sampled text barely changes.

<details><summary>Solution</summary>
Sampling can miss an effect when the target token probability rises but does not cross the threshold needed to be sampled under the chosen decoding settings.
Conversely,
logits can show a clear preference shift while the generated sample looks unchanged because the top token stayed the same.
That is why using both metrics is best.
</details>

### Exercise 4.9 — Extract a function vector for a toy task 🔴

Pick a small in-context task such as singular-to-plural,
country-to-capital,
or past-to-present tense.
Use a few-shot prompt,
identify candidate important heads,
and build a function-vector-style intervention.
Test whether it helps on held-out zero-shot prompts.

<details><summary>Solution</summary>
A complete solution defines a few-shot template,
collects head outputs,
and uses DLA or another attribution method to choose candidate heads.
The extracted aggregate vector is then injected into held-out zero-shot prompts.
The strongest reports compare baseline,
ablated,
and injected conditions rather than only injection.
</details>

### Exercise 4.10 — Transfer across contexts 🔴

Take the vector from Exercise 4.9.
Now test it on a meaningfully different prompt template.
For example,
if you extracted it from arrow-format examples,
test it on question-answer format.
Does it still help?

<details><summary>Solution</summary>
This exercise tests the “universal” part of the function-vector claim.
A good answer reports where transfer succeeds,
where it weakens,
and what that says about whether the vector represents a true function versus a prompt-specific artifact.
Partial transfer is still interesting and often more realistic than perfect transfer.
</details>

### Exercise 4.11 — Ablation study 🔴

Run an ablation on the heads you think are important for your toy function.
Then try to rescue performance by injecting your extracted vector.
What fraction of the original behavior returns?
What does that imply?

<details><summary>Solution</summary>
If ablation hurts the task and injection partially restores it,
that is meaningful causal evidence that the extracted vector overlaps with the lost computation.
If rescue fails,
possible explanations include poor head selection,
wrong layer or position,
or the fact that the task depends on richer dynamics than a single vector captures.
</details>

---

## Chapter summary

In this chapter,
you learned that steering is the practice of modifying internal activations rather than model weights.
You saw how mean-difference vectors provide a simple way to build steering directions,
why layer,
position,
and magnitude choices matter,
and how function vectors extend the idea from concepts to reusable computations.

Most importantly,
you saw the scientific standard we should aim for.
A convincing steering result is not just “the output changed.”
It is:

- robust across prompts,
- selective rather than messy,
- measurable in logits as well as text,
- stronger than random controls,
- and ideally supported by ablation-and-rescue evidence.

Steering gives us a direct way to test representational hypotheses.
It is one of the clearest places where mechanistic interpretability becomes intervention,
not just observation.
