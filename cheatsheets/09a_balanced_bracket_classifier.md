# Balanced Bracket Classifier — Quick Reference

> 📖 Deep dive: [textbook/09a_balanced_bracket_classifier.md](../textbook/09a_balanced_bracket_classifier.md) | 💻 Notebook: [notebooks/09a_balanced_bracket_classifier.ipynb](../notebooks/09a_balanced_bracket_classifier.ipynb)

## Key Definitions
### Task
The balanced bracket classifier predicts whether a sequence of
parentheses or brackets is well-formed. This is a tiny formal-language
task with a crisp algorithmic structure. It is ideal for full reverse-
engineering because the ground-truth computation is simple enough to
state precisely.

### Algorithm discovered
The learned solution effectively tracks cumulative bracket depth and
checks for prefix violations plus final depth zero. In other words, it
approximates the classic stack/counting algorithm in a distributed way.
The interesting part is not that it solves the task, but how those
checks are implemented inside the network.

### Circuit components
Typical components include detectors for opening brackets, detectors for
closing brackets, running-depth trackers, and end-of-sequence summary
units. Different heads or MLP features can specialize in prefix-depth
updates versus final classification. Reverse-engineering means assigning
functional roles to these pieces.

### Key reverse-engineering insight
This model is small enough that you can often trace the whole
computation end to end instead of stopping at “important neuron found.”
That makes it a strong pedagogical example of full mechanistic
understanding. It demonstrates what success can look like in a closed-
world setting.

### Why it matters
Balanced brackets shows that mechanistic interpretability is not limited
to language-model quirks. The same toolkit can recover clean algorithms
in toy sequence models. It is a proof of concept for turning black-box
behavior into a white-box explanation.

## Key Formulas
- Running depth: $d_t = d_{t-1} + \mathbf{1}[x_t=\text{open}] -
  \mathbf{1}[x_t=\text{close}]$
- Balanced condition 1: $d_T = 0$
- Balanced condition 2: $d_t \ge 0$ for all prefixes $t$
- Classifier view: $y = \mathbf{1}[\min_t d_t \ge 0 \ \land\ d_T = 0]$
- Probe-style check: decode $d_t$ from hidden state $h_t$
- Circuit claim: components should separately support prefix-min and
  final-depth logic

## The One Diagram That Matters
```text
input:  ( ( ) )
count:  1 2 1 0   -> valid
input:  ) ( ( )
count: -1 ...     -> invalid immediately

Model goal:
track depth over time and reject any negative prefix or nonzero final depth.
```


## Quick Pitfalls
- High accuracy alone is not enough; you want evidence that the model is
  implementing depth tracking rather than memorizing local patterns.
- Prefix errors matter as much as final depth zero, so analyses that check
  only the last token can miss half the algorithm.
- This task is useful precisely because full reverse-engineering is a
  realistic bar, not an impossible one.

## TL;DR (5 bullets)
- Balanced brackets is the canonical “fully reverse-engineer a simple
  algorithm” case study.
- The underlying algorithm is depth tracking plus prefix-validity
  checking.
- Useful circuit pieces include open/close detectors, counters, and end
  summarizers.
- Because the task is so crisp, you can often demand stronger
  mechanistic evidence.
- This example shows what interpretability looks like when the target
  algorithm is known.
