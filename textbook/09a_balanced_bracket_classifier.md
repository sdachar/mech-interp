# Chapter 09a: Balanced Bracket Classifier

> Cross-links:
> [Chapter 08: Attribution & SAE Circuits](08_attribution_and_sae_circuits.md) ·
> [Chapter 09b: Grokking & Modular Arithmetic](09b_grokking_and_modular_arithmetic.md) ·
> [Chapter 03: Linear Probes & Probing](03_linear_probes_and_probing.md) ·
> [Chapter 07: Circuits & IOI](07_circuits_and_ioi.md) ·
> [Chapter 10: Activation Oracles](10_activation_oracles.md) ·
> [Glossary](../GLOSSARY.md)

This chapter is about one of the cleanest success stories in mechanistic interpretability.
A tiny transformer trained to classify balanced-bracket strings can be reverse-engineered surprisingly deeply.
That makes it a wonderful case study for what nearly complete understanding can look like.

## Big picture

The task sounds small:

> Given a sequence of `(` and `)`, decide whether it is balanced.

Humans solve this by tracking a running count.
Open bracket means `+1`.
Close bracket means `-1`.
A string is balanced if the final count is zero and the running count never goes negative.

The transformer does not literally implement a Python stack.
But it seems to learn a linearly decodable surrogate for the key variables.
That is why this task is so educational.
It lets us inspect nearly the whole story,
from token-level contributions to the final classifier.

---

## 9a.1 The Task: Balanced Brackets

### What does balanced mean?

A bracket sequence is balanced if every opening bracket can be matched by a later closing bracket and the pairs are properly nested.
Examples:

- `()` is balanced,
- `(())` is balanced,
- `()()` is balanced,
- `)(` is not balanced,
- `(()` is not balanced,
- `())(` is not balanced.

### Formal definition

Let the bracket string be $b_1, b_2, \dots, b_n$.
Define:

$$
\delta(b_i) =
\begin{cases}
+1 & \text{if } b_i = ( \\
-1 & \text{if } b_i = )
\end{cases}
$$

and the running count:

$$
c_t = \sum_{i=1}^{t} \delta(b_i)
$$

Then the string is balanced iff:

$$
c_t \ge 0 \quad \text{for all } t
$$

and

$$
c_n = 0
$$

### Why this is an excellent mechanistic toy problem

This task has several virtues:

- the underlying algorithm is simple,
- the inputs are very clean,
- the model can be very small,
- the relevant hidden variables are easy to hypothesize,
- and interventions are easy to interpret.

That makes it one of the best places to build mechanistic intuition.

### The small model

The classic setup is a transformer with:

- 3 layers,
- 2 heads per layer,
- $d_{model} = 56$.

That is tiny by modern standards.
Tiny is good here.
It means we can actually inspect nearly everything.

### Why this chapter matters

In many interpretability projects,
we understand only part of the story.
Here,
the ambition is stronger:
we want something close to full reverse-engineering.
We want to know:

- what is represented,
- where it is represented,
- how it moves,
- how the final answer is read out.

That is why this chapter is such a classic teaching example.

---

## 9a.2 What Algorithm Does the Model Use?

### The human algorithm

A human-written algorithm is:

1. set count = 0,
2. scan left to right,
3. add 1 for `(`,
4. subtract 1 for `)`,
5. reject if the count ever goes negative,
6. accept iff the final count is zero.

This is an appealing baseline because it is explicit and symbolic.

### What the model appears to learn

The model does not need to encode the count as one perfectly isolated neuron.
Instead,
it seems to learn a **linear representation** of the running count in the residual stream.
That means there is some direction $v$ such that:

$$
r_t \cdot v \approx \alpha c_t + \beta
$$

where $r_t$ is the residual state at position $t$.

### Why linear structure is so useful

If the count is linearly decodable,
then:

- probes can recover it,
- downstream heads can route it,
- the final classifier can read it out with a simple boundary.

This is one reason linear structure plays such a central role in mechanistic interpretability.

### The pre-final aggregation story

Because the task is classification,
the model does not need to output a bracket token.
It only needs a final yes/no decision.
So a natural strategy is:

- build useful running-count-like information through the sequence,
- move a summary of that information to the final position,
- classify from the final position.

That is close to what the model seems to do.

### Worked example: running count by hand

For:

```text
( ( ) )
```

the running counts are:

```text
1 2 1 0
```

This is valid.
The count never dips below zero and ends at zero.

For:

```text
) (
```

the running counts are:

```text
-1 0
```

This is invalid,
even though the final count is zero.
So final count alone is not enough.

### The subtle second variable

This is an important conceptual point.
A model that only tracks the final total cannot solve the task perfectly.
It also needs to know whether any prefix dipped below zero.

That means the model likely represents at least two useful statistics:

- something like the final balance,
- something like the prefix-safety condition.

It may not represent them in exactly the way a human would.
But the task requires the equivalent information somehow.

### A classifier view

Suppose the final-position residual contains two approximately decodable signals:

- final count,
- prefix-violation flag.

Then a linear classifier can combine them:

$$
\hat{y} = w^T r_{\text{final}} + b
$$

and output balanced or unbalanced.

That is the core story:
a structured representation plus a simple readout.

### Mini recap

- The human algorithm is running count plus prefix-safety.
- The model appears to learn a linearly structured surrogate of this information.
- Final-position aggregation makes sense for a classifier.
- The task requires more than just final count.

---

## 9a.3 Discovering the Algorithm with Mech Interp Tools

### Tool 1: probing for running count

The first question is:

> Is the running count linearly represented in the residual stream?

We can test this by fitting a linear probe that predicts $c_t$ from the residual activations at each position.
If the probe works well,
that is evidence that the model explicitly stores the relevant variable.

### Worked probe example

Suppose true counts and probe outputs are:

| Position | True count | Probe prediction |
|---|---:|---:|
| 1 | 1 | 0.96 |
| 2 | 2 | 2.05 |
| 3 | 1 | 0.91 |
| 4 | 0 | 0.08 |

That is strong evidence of a linearly decodable count-like variable.

### Tool 2: probing for prefix violation

We can also probe for whether the running count has ever gone negative so far.
This may appear later or more weakly than the count signal,
but it is equally important for the full task.

### Tool 3: attention pattern analysis

Next we inspect attention patterns.
Which heads seem to gather information from many earlier tokens?
Which heads appear to route information toward the final position?

If a final-position head attends broadly or strategically across the sequence,
that is a clue it may be aggregating the relevant summary statistics.

### Tool 4: MLP analysis

Attention transports information.
MLPs often transform it.
In this task,
MLPs may help sharpen linearly usable summary variables,
including prefix-violation information or classifier-friendly boundaries.

### Tool 5: ablation

Once we have a candidate circuit,
we ablate heads and MLPs one at a time.
If performance drops sharply after removing a component,
that supports its necessity.

### Tool 6: direct readout inspection

Because the model is small,
we can often inspect the classifier readout itself.
Does the readout direction align with the running-count probe direction?
Does it also line up with a prefix-violation signal?

This is a huge pedagogical advantage of the tiny model.
We can connect internal variables to the final decision more directly than in most real-world systems.

### Workflow diagram

```mermaid
flowchart TD
    A[Bracket strings] --> B[Cache residual activations]
    B --> C[Probe for running count]
    B --> D[Probe for prefix violation]
    B --> E[Inspect attention patterns]
    E --> F[Identify aggregator heads]
    C --> G[Hypothesize algorithm]
    D --> G
    F --> G
    G --> H[Ablate components]
    H --> I[Validate circuit]
```

### Why this example is pedagogically generous

Many interpretability case studies are messy.
Balanced brackets is kind.
The hidden variables are easy to guess.
The model is small enough to inspect.
The probes often work.
The attention patterns often make sense.
That is why the chapter is so useful for learning the craft.

### Mini recap

- Probes reveal whether key hidden variables are represented.
- Attention maps reveal routing and aggregation.
- MLP inspection reveals transformations.
- Ablation validates whether the proposed pieces actually matter.

---

## 9a.4 The Full Circuit

### Plain-language circuit story

A concise decomposition is:

1. token identities contribute bracket-sign information,
2. the residual stream stores running-count-like information,
3. attention heads aggregate important summaries to the final position,
4. a linear classifier reads out balanced versus unbalanced.

### Component 1: token contributions

The opening and closing bracket embeddings must push the residual stream in different directions.
A minimal cartoon is:

```text
(  writes in a +count direction
)  writes in a -count direction
```

This need not be literally one dimension.
The point is that token identity creates a linearly usable signal.

### Component 2: accumulation

The model needs a way to accumulate prefix information as it scans the sequence.
This may be distributed across residual directions rather than stored in one scalar slot.
What matters is that the result behaves sufficiently like a count to be probed and classified.

### Component 3: aggregation head

One or more attention heads appear to collect the relevant summary at or near the final position.
That is sensible for a classifier.
You want the final decision point to have access to the whole sequence's important statistics.

### Component 4: linear classifier

Once the final-position residual contains enough information,
a linear readout can separate balanced from unbalanced strings.
The hard part is representation and routing.
The final decision boundary may be comparatively simple.

### Worked conceptual example

For the string:

```text
( ) ( )
```

a plausible internal story is:

- token 1 adds open-bracket evidence,
- token 2 cancels it,
- token 3 adds open-bracket evidence again,
- token 4 cancels it,
- the final aggregator reads a zero final count with no prefix violation,
- the classifier predicts balanced.

For the string:

```text
) ( ) (
```

a plausible story is:

- the first token immediately creates prefix-violation evidence,
- later tokens may restore the final count to zero,
- but the violation signal persists,
- the classifier predicts unbalanced.

### Why the prefix-violation feature matters

This is the subtle but essential lesson.
If the model only tracked the final count,
it would classify `)(` incorrectly.
So a complete mechanistic story must explain how the model detects or remembers that illegal negative prefix.

### Circuit diagram

```mermaid
flowchart LR
    A[Token embeddings for ( and )] --> B[Residual directions encoding count updates]
    B --> C[Attention head aggregates summary to final position]
    C --> D[Final residual state]
    D --> E[Linear classifier]
```

### What "complete reverse-engineering" means here

It does not require assigning a poetic English label to every neuron.
It means something more operational:

- we know the main represented variables,
- we know the main transport mechanism,
- we know the readout,
- and interventions support the story.

That is already a remarkable success.

### Mini recap

The bracket circuit is a compact illustration of a transformer implementing a structured algorithm using linearly decodable variables,
attention-based routing,
and a simple classifier.

---

## 9a.5 Lessons

### Lesson 1: near-complete understanding is possible

This task is encouraging.
It shows that for the right model-task pair,
mechanistic interpretability can achieve something close to a full internal story.
That should make us ambitious.

### Lesson 2: model algorithms need not match human algorithms perfectly

Humans talk about counters and stacks.
The model may implement a distributed linear surrogate.
The key point is not whether the model uses the same symbols we would.
The key point is whether we can still explain its computation clearly.

### Lesson 3: linear structure is incredibly helpful

When the hidden variable is linearly decodable,
analysis becomes dramatically easier.
Probes work.
Readouts make sense.
Interventions become easier to reason about.

### Lesson 4: small models are scientific instruments

Tiny transformers are not just toys.
They are laboratories.
They let us develop methods,
intuition,
and evaluation standards before tackling larger models.

### Lesson 5: attention is often about routing

This chapter turns a vague slogan into a concrete example.
Attention is not magical explanation dust.
It is a routing mechanism that moves useful summaries to the places where the model needs them.

### Final intuition picture

```text
Bracket tokens  --->  running-count-like representation  --->  final summary  --->  classifier
```

That is why balanced brackets remains such a powerful case study.
It is small,
structured,
and deeply legible.

---

## Exercises

### 🟢 Exercise 1: Running count by hand

Compute the running count for:

```text
( ( ) ) ( )
```

Is the string balanced?

<details><summary>Solution</summary>

The running counts are:

```text
1, 2, 1, 0, 1, 0
```

The count never goes negative and ends at zero,
so the string is balanced.

</details>

### 🟢 Exercise 2: Prefix violation example

Give an example of a bracket string whose final count is zero but which is not balanced.
Explain why.

<details><summary>Solution</summary>

Example: `)(`

The running counts are `-1, 0`.
The final count is zero,
but the first prefix is already illegal,
so the string is not balanced.

</details>

### 🟢 Exercise 3: Why a count probe matters

Why is a successful linear probe for running count interesting mechanistically?

<details><summary>Solution</summary>

It suggests the model has organized an internal variable that behaves like the running count.
That does not prove the model uses exactly the human algorithm,
but it is strong evidence that a key task variable is explicitly represented.

</details>

### 🟢 Exercise 4: Why aggregate to the final position?

Why does it make sense for a classifier transformer to route information toward the final token position?

<details><summary>Solution</summary>

Because the model only needs one final decision.
Gathering the relevant summary at the final position gives the classifier a convenient place to read from.
That is an efficient architectural strategy.

</details>

### 🟡 Exercise 5: Probe multiple variables

Fit probes for both:

- running count,
- whether a prefix violation has occurred.

Which appears more linearly decodable,
and at what layers?

<details><summary>Solution</summary>

A strong answer compares probe quality layer by layer.
Often the running count emerges fairly clearly,
while the prefix-violation signal may appear later or be represented in a slightly more complicated way.

</details>

### 🟡 Exercise 6: Attention map interpretation

Inspect the attention pattern of the final-position heads.
What would you expect to see if a head is aggregating global bracket information?

<details><summary>Solution</summary>

You might expect broad attention over many earlier bracket positions,
or strategic focus on positions that reveal the sequence-wide state.
A purely local pattern would be less consistent with global aggregation.

</details>

### 🟡 Exercise 7: Ablate one head

Choose one candidate aggregator head and ablate it.
Measure the change in validation accuracy.
What does that result say about necessity?

<details><summary>Solution</summary>

If accuracy drops noticeably,
that supports the idea that the head is necessary or at least strongly useful for routing the relevant summary.
If accuracy barely changes,
it may be redundant or your hypothesis may be incomplete.

</details>

### 🟡 Exercise 8: Compare probe and classifier directions

Compare the direction found by a running-count probe to the final classifier direction.
What would strong alignment suggest?

<details><summary>Solution</summary>

Strong alignment would suggest the classifier is using the count-like representation directly.
Weak alignment would mean the probe found a decodable signal that may not be the same signal the model actually relies on.

</details>

### 🔴 Exercise 9: Reconstruct the full circuit

Draw a circuit diagram showing:

- token-level contributions,
- accumulation,
- aggregation,
- final classification.

Then test each component with an intervention or ablation.

<details><summary>Solution</summary>

A strong answer ties each diagram edge to evidence.
For example,
a probe may support the hidden variable,
an attention map may support the routing claim,
and an ablation may support necessity.
The goal is not a pretty picture.
The goal is a validated mechanism.

</details>

### 🔴 Exercise 10: Human versus model algorithm

Write a short essay comparing the human stack/count story to the model's learned distributed linear story.
Where are they similar?
Where do they differ?

<details><summary>Solution</summary>

They are similar because both need a notion of cumulative structure and both must detect illegal prefixes.
They differ because the human algorithm is explicit and symbolic,
whereas the model's representation is continuous,
distributed,
and only approximately count-like.
That difference is not a failure.
It is a clue about the computational language of neural networks.

</details>

### 🔴 Exercise 11: Extend to another formal language

Design a tiny dataset for another formal-language task,
such as:

- two bracket types,
- parity of bitstrings,
- simple XML-style tags.

What hidden variable would you probe for first?

<details><summary>Solution</summary>

A good answer starts from the task's minimal sufficient statistics.
For two bracket types,
you might probe for separate counts or mismatch flags.
For parity,
you might probe for an XOR-like state.
The key is to hypothesize the smallest hidden variable that could solve the task.

</details>

---

## Chapter wrap-up

The balanced-bracket classifier is a jewel-box example.
Small enough to inspect.
Structured enough to understand.
Rich enough to matter.

It shows a transformer whose computation can be explained in terms of linearly represented variables,
attention-based routing,
and a simple final classifier.
That does not solve mechanistic interpretability in general.
But it shows what success can look like.
