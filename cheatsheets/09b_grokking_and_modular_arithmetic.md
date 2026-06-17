# Grokking and Modular Arithmetic — Quick Reference

> 📖 Deep dive: [textbook/09b_grokking_and_modular_arithmetic.md](../textbook/09b_grokking_and_modular_arithmetic.md) | 💻 Notebook: [notebooks/09b_grokking_and_modular_arithmetic.ipynb](../notebooks/09b_grokking_and_modular_arithmetic.ipynb)

## Key Definitions
### Grokking
Grokking is the phenomenon where a model first memorizes the training
data and only much later snaps into true generalization, often after
training loss is already near zero. The gap between train and test
curves can persist for a long time. This makes learning dynamics, not
just final capability, the object of interest.

### Memorize → generalize phases
Early training often fits superficial or lookup-table solutions that
crush train loss but fail on held-out data. Later, under the right
regularization pressure, the model shifts toward a simpler algorithmic
solution. The dramatic test-accuracy jump is the signature phase
transition.

### Fourier algorithm
In modular addition and related tasks, the learned generalizing solution
is often easiest to express in a Fourier basis. The network discovers
sinusoidal structure that matches modular arithmetic cleanly. This is a
beautiful example of interpretability revealing the representation basis
the model prefers.

### Role of weight decay
Weight decay discourages memorization-heavy solutions and nudges
training toward lower-norm, more structured algorithms. Empirically it
is one of the main knobs that makes grokking appear reliably.
Mechanistically, it changes which internal representations remain
competitive late in training.

### Loss curves
The hallmark plot is train loss dropping quickly while test loss stays
high, followed by delayed test improvement. Monitoring accuracy, weight
norms, and Fourier-basis structure together gives a fuller picture than
loss alone. The curves are evidence of a shift in learned algorithm, not
just random late luck.

### Why this matters
Grokking is a case study in why “what the model computes” can change
long after performance on the training set saturates. Mechanistic
interpretability lets you inspect that change instead of treating it as
a mysterious optimization artifact. It is about phase transitions in
learned algorithms.

## Key Formulas
- Modular addition task: $f(a,b) = (a+b) \bmod p$
- Typical objective: $\mathcal{L} = \mathrm{CE}(\hat{y}, y) + \lambda
  \|\theta\|_2^2$
- DFT component: $\phi_k(n) = e^{2\pi i kn/p}$
- Real Fourier features: $\cos(2\pi kn/p)$ and $\sin(2\pi kn/p)$
- Grokking signal: train loss low early, test loss drops much later
- Simpler-solution intuition: weight decay favors low-norm algorithmic
  structure over memorized lookup tables

## The One Diagram That Matters
```text
loss
^        test  _________
|                    \
|                     \
| train  \_____________\____
|                          \
+---------------------------------> training steps
         memorize           generalize (grokking)
```


## Quick Pitfalls
- A delayed test jump is suggestive, but the mechanistic question is what
  representation replaced the memorized solution.
- Weight decay is not magic; data size, optimizer details, and model scale
  also affect whether grokking appears.
- Fourier structure is especially natural for modular tasks, so do not
  assume every grokking case will look identical.

## TL;DR (5 bullets)
- Grokking is delayed generalization after apparent memorization.
- The key transition is between two internal solutions, not just two
  loss values.
- Fourier bases often reveal the clean algorithm for modular arithmetic
  tasks.
- Weight decay is a major driver because it penalizes brittle memorized
  solutions.
- Learning dynamics can matter as much as final metrics for mechanistic
  understanding.
