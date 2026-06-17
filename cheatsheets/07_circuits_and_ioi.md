# Circuits and IOI — Quick Reference

> 📖 Deep dive: [textbook/07_circuits_and_ioi.md](../textbook/07_circuits_and_ioi.md) | 💻 Notebook: [notebooks/07_circuits_and_ioi.ipynb](../notebooks/07_circuits_and_ioi.ipynb)

## Key Definitions
### IOI task
Indirect Object Identification (IOI) uses prompts like “When John and
Mary went to the store, John gave a bag to ___” and asks whether the
model predicts the correct indirect object. It is a compact benchmark
for tracing how a model resolves name-reference structure. The task is
simple enough to analyze but rich enough to require a nontrivial
circuit.

### Logit difference metric
A standard IOI metric is the logit difference between the correct name
and the incorrect rival name. This is more sensitive than raw accuracy
because it shows how strongly the circuit prefers the right answer. It
also decomposes nicely with attribution methods.

### Four circuit-discovery techniques
The classic IOI workflow combines activation patching, path patching,
head ablations, and direct logit attribution. These methods respectively
test “which component matters,” “which path matters,” “what breaks if
removed,” and “who seems to help.” Strong results come from agreement
across methods.

### IOI circuit components
The discovered IOI circuit includes name-mover heads, S-inhibition
heads, duplicate-token heads, and earlier heads that set up useful
representations. Each component has a functional role rather than just a
location. The circuit works because these roles compose over layers.

### Name-mover / S-inhibit / duplicate-token heads
Name-mover heads copy the correct candidate name into the answer
position. S-inhibition heads suppress the subject name when it should
not be predicted. Duplicate-token heads detect repeated names and help
resolve which entity is currently relevant.

### Circuit completeness and minimality
A complete circuit contains enough components to recover behavior, while
a minimal circuit excludes unnecessary ones. These are different goals:
a big set can be complete without being minimal. Mechanistic claims are
strongest when both are addressed explicitly.

## Key Formulas
- IOI logit difference: $\Delta z = z_{\text{correct IO}} -
  z_{\text{incorrect S}}$
- Patching effect: $\Delta_{patch} = \Delta z_{patched} - \Delta
  z_{corrupted}$
- DLA component score: $\mathrm{DLA}(c) = c \cdot (W_U[:,\text{IO}] -
  W_U[:,\text{S}])$
- Ablation test: compare $\Delta z$ before and after removing a head or
  path
- Completeness idea: selected circuit reproduces most of the clean
  model’s $\Delta z$
- Minimality idea: removing any included component causes a meaningful
  drop in $\Delta z$

## The One Diagram That Matters
```text
early heads -> mark repeated names / syntax
      |
      v
middle heads -> resolve who is subject vs indirect object
      |
      v
late name-mover heads -> boost correct name logit at answer position
      |
      v
logit difference favors IO over S
```

## TL;DR (5 bullets)
- IOI is the canonical case study for finding a multi-head transformer
  circuit.
- Logit difference is the central behavior metric because it is
  sensitive and decomposable.
- Use multiple tools: patching, ablation, path analysis, and attribution
  should agree.
- Name-mover, S-inhibit, and duplicate-token heads play distinct
  functional roles.
- “We found a circuit” is strongest when you argue both completeness and
  minimality.
