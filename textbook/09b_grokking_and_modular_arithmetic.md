# Chapter 09b: Grokking & Modular Arithmetic

> Cross-links:
> [Chapter 09a: Balanced Bracket Classifier](09a_balanced_bracket_classifier.md) ·
> [Chapter 09c: OthelloGPT](09c_othello_gpt.md) ·
> [Chapter 05: Superposition & Toy Models](05_superposition_and_toy_models.md) ·
> [Chapter 07: Circuits & IOI](07_circuits_and_ioi.md) ·
> [Chapter 10: Activation Oracles](10_activation_oracles.md) ·
> [Glossary](../GLOSSARY.md)

This chapter is about one of the strangest and most exciting phenomena in deep learning.
A model can memorize quickly,
look useless on the test set for a very long time,
and then suddenly become excellent at generalization.
That delayed transition is called **grokking**.

The classic setting is modular arithmetic,
especially modular addition.
And the mechanistic punchline is delightful:
the model seems to discover a Fourier-like algorithm.

## Big picture

A useful one-line summary is:

```text
First the model memorizes.
Later it discovers a cleaner algorithm.
Weight decay slowly makes the cleaner algorithm win.
```

That summary is simple.
The underlying picture is deeper.
Grokking teaches us that:

- training dynamics matter,
- models can contain competing circuits,
- generalization can arrive long after fitting the training set,
- mechanistic interpretation of a model depends on **when** you inspect it.

That last point is especially important.
Interpretability is not only about the final model.
It is also about the path the model took to get there.

---

## 9b.1 What is Grokking?

### The phenomenon

**Grokking** is the pattern where a model reaches near-perfect training accuracy early,
but test accuracy remains poor for a long time,
then suddenly improves much later.

People often describe it as:

- the model memorizes first,
- generalizes later.

That is why grokking is also called **delayed generalization**.

### Why this is surprising

In many standard learning curves,
training and test performance improve together,
though test performance may lag somewhat.
Grokking is more dramatic.
The model already fits the training data,
but still has not found the general rule.
Then,
often after many extra optimization steps,
a new internal organization seems to take over.

### Historical context

The phenomenon was popularized by Power et al. (2022)
in simple algorithmic tasks such as modular arithmetic.
These settings are intentionally synthetic.
That is a strength,
not a weakness.
Simplicity lets us see training dynamics clearly.

### Why interpretability people care

Grokking is not just about a weird loss curve.
It suggests that a model can contain multiple possible solutions:

- one that fits the training data cheaply but generalizes poorly,
- another that is more structured and generalizes well.

Understanding when and why the second solution wins is a deep interpretability question.
It connects:

- optimization,
- representation learning,
- circuit formation,
- and generalization.

### Cartoon loss curve

```text
train loss:  \\____________________
test loss:    \----\----\----\__
                    long delay   sudden drop
```

### Friendly analogy

Imagine a student preparing for an exam.
At first,
they memorize the exact practice questions.
That is enough to ace the homework,
but not enough to handle new questions.
Much later,
they finally understand the underlying math trick.
Then their performance on new questions jumps.

Grokking feels like that.
The model starts as a memorizer.
Later it becomes a problem solver.

### Why the name stuck

The word "grok" comes from science fiction and roughly means to deeply understand.
That makes it a fitting label for a late transition from shallow fitting to structured generalization.

### Mini recap

- Grokking means delayed generalization after early memorization.
- Training accuracy improves long before test accuracy does.
- The phenomenon suggests competing internal solutions.
- It is a training-dynamics problem as much as an inference problem.

---

## 9b.2 The Modular Addition Task

### The task setup

A standard modular addition task is:

> Given integers $a$ and $b$, predict $(a + b) \bmod p$.

Usually $p$ is prime,
such as $p = 113$.
The inputs and outputs are all elements of the finite field or ring-like modular space.

### Why modular arithmetic is so good for mechanistic study

This task is mathematically clean.
It has:

- a crisp ground-truth rule,
- a finite small domain,
- a simple evaluation criterion,
- rich algebraic structure.

That algebraic structure is exactly what later shows up in the Fourier analysis.

### Tiny examples

If $p = 7$,
then:

- $(3 + 5) \bmod 7 = 1$,
- $(6 + 6) \bmod 7 = 5$,
- $(2 + 4) \bmod 7 = 6$.

The task is deterministic.
There is a perfectly clean algorithm.
So if the model generalizes poorly at first,
that is not because the data are ambiguous.
It is because optimization found a bad internal strategy first.

### Typical model

A classic grokking setup uses a tiny transformer,
often just one layer,
trained on examples of modular addition.
The model is much smaller than modern language models,
which is helpful because it keeps the setting analytically tractable.

### Data split

The training set is usually a subset of all possible input pairs.
The test set contains held-out pairs.
If the model truly learns the algorithm,
it should generalize to the held-out pairs.
If it memorizes the table,
it will struggle.

### Why memorization is possible here

The input space is finite.
A sufficiently expressive network can act like a lookup table on the training pairs.
That means near-perfect training accuracy does not imply algorithmic understanding.
This is exactly what makes grokking so informative.

### The characteristic curves

Early in training:

- training loss drops fast,
- training accuracy becomes excellent,
- test loss stays high,
- test accuracy stays mediocre.

Later:

- test loss suddenly collapses,
- test accuracy jumps,
- the internal circuit changes qualitatively.

### A worked toy picture

Imagine the following trajectory:

| Training step | Train acc | Test acc |
|---|---:|---:|
| 1k | 45% | 42% |
| 5k | 99% | 46% |
| 20k | 100% | 48% |
| 80k | 100% | 51% |
| 150k | 100% | 97% |

The striking part is not that test accuracy improves eventually.
The striking part is how late it happens relative to training success.

### Why weight decay matters in the classic setup

A famous empirical result is that weight decay often plays a central role.
Without enough regularization,
the memorizing solution may persist.
With weight decay,
parameter-efficient structured solutions become more attractive over time.

That observation becomes one of the chapter's main explanations.

### Mini recap

- The modular addition task is mathematically crisp.
- A small transformer can memorize the training table before it learns the real rule.
- Grokking shows up as a long delay between training success and test success.
- Weight decay is often crucial for the transition.

---

## 9b.3 The Fourier/Trig Algorithm

### The headline claim

One of the most beautiful discoveries in grokking is that the model appears to learn a **Fourier-like algorithm** for modular addition.
This means the network's computation is not just a mysterious lookup table.
It organizes numbers using periodic features.

### Why Fourier structure should even appear

Modular arithmetic lives on a circle-like structure.
Periodic functions are natural coordinates for circular structure.
That makes sines,
cosines,
and Fourier modes natural ingredients for a compact algorithm.

### The key identity

A central trig identity is:

$$
\cos(\omega(a+b)) = \cos(\omega a)\cos(\omega b) - \sin(\omega a)\sin(\omega b)
$$

This is amazing for modular addition.
If the model can represent:

- $\cos(\omega a)$,
- $\sin(\omega a)$,
- $\cos(\omega b)$,
- $\sin(\omega b)$,

then it can combine them to represent $a+b$ in a frequency-aware way.

### Intuition in plain English

Instead of storing each number as an isolated symbol,
the model can place numbers on several rotating circles.
Adding numbers then becomes a phase-combination problem.
That is exactly the kind of structure Fourier features are good at.

### A tiny worked example

Suppose we use one frequency $\omega$.
Represent each number $x$ by:

$$
(\cos(\omega x), \sin(\omega x))
$$

Then if you know the pair for $a$ and the pair for $b$,
you can use angle-addition identities to recover a representation of $a+b$.

This is algorithmic structure,
not memorization.
That is why it generalizes.

### How researchers detect this

One standard approach is to inspect the learned embeddings and hidden directions using a Fourier basis.
If a small number of frequencies dominate,
that suggests the model has discovered a Fourier-style representation.

### Fourier transform of the embedding matrix

If the embedding matrix is arranged by token identity,
we can take a discrete Fourier transform over the modular index.
If the model is using periodic structure,
we often see strong energy at a few frequencies.

### Why only a few dominant frequencies may be enough

The model does not need every possible frequency equally.
A small number of strong modes may already support a robust algorithm.
This is part of what makes the learned solution parameter-efficient.

### Restricted loss experiment

A powerful validation trick is the **restricted loss** experiment.
The idea is:

- isolate the Fourier components believed to implement the algorithm,
- remove or suppress them,
- check whether test performance collapses.

If it does,
that is strong evidence that those Fourier components are not just present.
They are functionally important.

### Why this is so satisfying mechanistically

The Fourier story gives us more than a descriptive claim.
It gives us an actual computational picture:

- the model represents numbers using periodic features,
- the attention or MLP layers combine those features,
- the output recovers the correct modular sum.

That is a real algorithmic explanation.

### Mini recap

- Modular addition has natural periodic structure.
- The model appears to exploit this with Fourier-like features.
- The trig identity for angle addition provides the key intuition.
- Restricted-loss experiments validate that the Fourier components matter causally.

---

## 9b.4 Grokking Dynamics

### Phase 1: memorization

Early in training,
the model often behaves like a lookup table.
It fits the training pairs well,
but the internal structure is not yet simple or general.
This is why training accuracy rises quickly while test accuracy stays poor.

### Phase 2: circuit formation

Over time,
a cleaner solution begins to form.
Fourier structure strengthens.
Weights align with more regular patterns.
The model still performs well on the training set,
but now a more general algorithm is emerging underneath.

### Phase 3: circuit dominance

Eventually,
the cleaner algorithm becomes strong enough to dominate the model's behavior.
Then test performance suddenly improves.
This is the grokking transition.

### Why the transition can look sudden

Internally,
weights may be changing gradually.
But the measured behavior can shift sharply when the algorithmic circuit crosses a threshold of dominance.
This is why grokking often feels like a phase transition.

### What to track during training

Mechanistic studies often monitor:

- train and test loss,
- train and test accuracy,
- weight norms,
- Fourier energy in embeddings or hidden directions,
- alignment with known algorithmic subspaces,
- restricted-loss performance.

### Friendly analogy

Picture two teams pulling on a rope.
One team is the memorizing circuit.
The other is the generalizing circuit.
For a long time the memorizing team wins on training behavior.
Then weight decay and optimization slowly weaken it relative to the cleaner solution.
Eventually the generalizing team wins.
To us,
it looks sudden.
Inside the model,
it may have been building for a long time.

### Evidence from weight norms

A memorizing lookup-table-style solution often uses parameter patterns that are heavier or less regular.
A structured Fourier solution can be more weight-efficient.
As weight decay penalizes large or messy weight configurations,
the structured circuit gains a relative advantage.

### Why training snapshots matter

This is a deep interpretability lesson.
If you only inspect the model at the end,
you miss the competition.
If you inspect it too early,
you may conclude the model never learns the real algorithm.
Training dynamics are part of the explanation.

### Mini recap

- Grokking is often described as memorization first,
  algorithm later.
- The transition can look sudden at the behavior level.
- Internally,
a cleaner circuit may be forming gradually for a long time.
- Training-time interpretability is essential here.

---

## 9b.5 Why Does Grokking Happen?

### The competing-circuits explanation

A very useful story is that there are at least two broad solution types:

1. a memorizing solution that fits the training set quickly,
2. a structured algorithmic solution that generalizes much better.

Both can fit the training data.
The question is which one optimization ends up preferring in the long run.

### Why memorization arrives first

The memorizing solution may be easier to discover early.
It can latch onto specific training pairs without needing to uncover the deep algebraic regularities of the task.
SGD is opportunistic.
If an easy path to low training loss exists,
it often takes it.

### Why the Fourier algorithm wins later

The structured solution can be more parameter-efficient.
If weight decay penalizes large or messy solutions,
then over long training horizons the Fourier-style circuit becomes relatively cheaper.
That shifts the optimization landscape.

### A simple mental model

Imagine two training objectives pulling at the model:

- fit the training data quickly,
- keep the weights simple or small.

Memorization helps with the first objective.
The Fourier algorithm may better satisfy both.
That is why it can win late.

### Why weight decay is so central

Weight decay adds pressure toward solutions with smaller norms.
If the generalizing circuit solves the task with a cleaner organization,
then enough training plus weight decay can gradually favor it.

This is one of the most satisfying things about grokking.
The regularizer is not merely smoothing predictions.
It appears to reshape the competition between qualitatively different circuits.

### Alternative ways to think about it

Researchers also talk about:

- compression,
- simplicity bias,
- basin transitions,
- low-complexity algorithm discovery.

These are not entirely different ideas.
They are different lenses on the same broad phenomenon:
a structured solution eventually outcompetes a brittle one.

### Why this matters outside toy tasks

Even though grokking is often studied in synthetic settings,
the underlying moral may generalize.
Real models may also move through phases where:

- shallow heuristics appear first,
- richer abstractions appear later,
- internal circuits reorganize long after early training metrics look good.

That possibility is one reason grokking remains so conceptually important.

### Mini recap

- Grokking can be understood as competition between memorizing and generalizing circuits.
- Memorization often wins early because it is easier to find.
- Weight decay can gradually favor the more structured algorithm.
- The result is delayed but sharp-looking generalization.

---

## 9b.6 Lessons for Interpretability

### Lesson 1: interpretability is path-dependent

A model is not just its final checkpoint.
The route it took during training matters.
Grokking is a striking reminder that internal organization can change qualitatively after training loss has already become small.

### Lesson 2: good behavior can hide inside bad behavior

The generalizing circuit may begin forming before it dominates behavior.
That means a model can contain the seeds of a better algorithm long before test accuracy reflects it.
Interpretability tools may detect structure before behavior fully reveals it.

### Lesson 3: generalization may correspond to a circuit transition

The sudden improvement in test performance is not just a statistical curiosity.
It can reflect a real transition in which one internal computational strategy replaces another.
That is exactly the kind of thing mechanistic interpretability should care about.

### Lesson 4: synthetic tasks can teach real science

Modular arithmetic is tiny compared with natural language.
But the training-dynamics insights are profound.
Tiny worlds can teach us about optimization,
representation,
and circuit competition in a clean way.

### Final takeaway

Grokking is exciting because it shows that:

- generalization can be delayed,
- algorithm discovery can happen late,
- and mechanistic explanations should often include training history,
  not just static final-state anatomy.

---

## Exercises

### 🟢 Exercise 1: Modular arithmetic by hand

Compute these values:

1. $(5 + 6) \bmod 7$
2. $(8 + 9) \bmod 11$
3. $(112 + 5) \bmod 113$

<details><summary>Solution</summary>

1. $(5 + 6) \bmod 7 = 11 \bmod 7 = 4$
2. $(8 + 9) \bmod 11 = 17 \bmod 11 = 6$
3. $(112 + 5) \bmod 113 = 117 \bmod 113 = 4$

</details>

### 🟢 Exercise 2: What makes grokking surprising?

In one paragraph,
explain why grokking is more surprising than ordinary overfitting.

<details><summary>Solution</summary>

Grokking is surprising because the model can fit the training data almost perfectly long before it generalizes.
The delay can be very long,
and then generalization arrives suddenly without any new data.
That suggests an internal reorganization,
not just a gradual smoothing of predictions.

</details>

### 🟢 Exercise 3: Why Fourier features make sense

Why are periodic functions natural for modular arithmetic?

<details><summary>Solution</summary>

Modular arithmetic wraps around after a fixed modulus,
which gives the space a circular or periodic structure.
Sines,
cosines,
and Fourier modes are natural coordinates for periodic structure,
so they provide a compact basis for algorithms on modular inputs.

</details>

### 🟢 Exercise 4: Memorization versus algorithm

Give one concrete way a memorizing solution differs from a Fourier-style algorithmic solution.

<details><summary>Solution</summary>

A memorizing solution behaves like a table over seen training pairs,
whereas a Fourier-style solution uses structured periodic representations that can combine correctly on unseen pairs.
The first fits examples.
The second encodes a rule.

</details>

### 🟡 Exercise 5: Draw the grokking curve

Sketch a training-accuracy and test-accuracy curve showing a grokking transition.
Label the memorization and generalization phases.

<details><summary>Solution</summary>

A correct sketch shows training accuracy rising very early,
then flattening near 100%.
Test accuracy stays low for a long time,
then jumps sharply much later.
Label the early region as memorization-dominated and the later transition as algorithmic takeover.

</details>

### 🟡 Exercise 6: Fourier energy tracking

Suppose you can compute the discrete Fourier transform of the embedding matrix during training.
What pattern would you expect to see if a Fourier-like algorithm is slowly forming?

<details><summary>Solution</summary>

You would expect energy to become increasingly concentrated in a few informative frequencies over training.
If those same frequencies become necessary for good test performance,
that is strong evidence the Fourier circuit is emerging and then taking over.

</details>

### 🟡 Exercise 7: Restricted-loss thought experiment

Explain how a restricted-loss experiment can test whether Fourier components are functionally important rather than merely present.

<details><summary>Solution</summary>

The idea is to isolate the components associated with the Fourier hypothesis and then remove,
mask,
or suppress them.
If performance,
especially generalization,
collapses,
then those components are not just decorative.
They are doing real computational work.

</details>

### 🟡 Exercise 8: Role of weight decay

In a few sentences,
explain why weight decay might favor the generalizing circuit over the memorizing one.

<details><summary>Solution</summary>

If the memorizing solution requires a larger or less regular set of weights,
then weight decay penalizes it more heavily over long training.
A cleaner Fourier-style algorithm can solve the task with a more structured,
often smaller-norm configuration,
so it gains a relative advantage as training continues.

</details>

### 🔴 Exercise 9: Competing-circuit model

Write a toy mathematical or conceptual model of two competing circuits:

- a memorizer,
- a generalizer.

How could weight decay gradually change which one dominates behavior?

<details><summary>Solution</summary>

A useful toy story is that both circuits contribute to the logits,
but the memorizer has larger weights and fits the training set quickly.
The generalizer starts weaker but is more norm-efficient.
Weight decay slowly shrinks the memorizer's advantage,
allowing the generalizer to dominate later.
The exact equations can vary,
but the important idea is competition plus regularization.

</details>

### 🔴 Exercise 10: Training-snapshot interpretability

Suppose you can save checkpoints every 5k steps during grokking.
What internal quantities would you track to detect the emergence of an algorithm before test accuracy jumps?

<details><summary>Solution</summary>

Good candidates include:

- Fourier energy concentration,
- alignment with known trig subspaces,
- probe decodability of periodic features,
- restricted-loss sensitivity,
- changes in weight norms associated with memorizing versus structured components.

The goal is to detect internal organization before behavior fully reflects it.

</details>

### 🔴 Exercise 11: Extend beyond modular addition

Choose another small algorithmic task,
such as modular multiplication,
parity,
or finite-group composition.
What structured basis might the model discover there,
and what would grokking look like?

<details><summary>Solution</summary>

There is no single answer,
but a strong response starts from the algebra of the task.
For a periodic or group-structured problem,
a harmonic or representation-theoretic basis may be natural.
The grokking signature would again be delayed test improvement driven by late emergence of the structured algorithm.

</details>

---

## Chapter wrap-up

Grokking is one of the clearest reminders that models are dynamic systems.
They do not merely accumulate accuracy.
They can reorganize internally,
switch dominant strategies,
and discover better algorithms long after early training success.

That is why grokking matters for mechanistic interpretability.
It forces us to think not only about **what** a model is doing,
but **when** and **how** that mechanism emerges.
