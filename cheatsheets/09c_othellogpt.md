# OthelloGPT — Quick Reference

> 📖 Deep dive: [textbook/09c_othellogpt.md](../textbook/09c_othellogpt.md) | 💻 Notebook: [notebooks/09c_othellogpt.ipynb](../notebooks/09c_othellogpt.ipynb)

## Key Definitions
### World model emergence
OthelloGPT is trained only to predict legal move sequences, yet internal
activations reflect the hidden board state. This suggests the model
builds a latent world model because that is the easiest way to solve the
next-move task. It is a striking example of internal structure emerging
without explicit supervision.

### Probing results
Linear probes can decode board occupancy, legal moves, and related state
variables from intermediate activations. The results imply that the
model stores a surprisingly explicit representation of game state. Probe
success alone is not causal proof, but here it strongly guides the
mechanistic story.

### “Mine / theirs” representation
One key finding is that the model often represents board occupancy
relative to player perspective: “mine,” “theirs,” and “empty,” rather
than fixed black/white labels. This is a more abstract, task-relevant
basis. It shows that models may organize state around function, not
human naming conventions.

### Causal intervention evidence
Interventions that modify the decoded board-state representation can
change downstream move predictions in the expected way. This supports
the claim that the latent board state is not just decodable but actually
used. Causal evidence upgrades the probe story into a world-model story.

### Why the case study matters
OthelloGPT is small enough to analyze, yet rich enough to show
nontrivial internal state tracking. It is one of the cleanest examples
that next-token models can learn structured simulators. That makes it
important far beyond board games.

## Key Formulas
- Probe setup: $\hat{s} = Wx + b$ for board-state variable $s$
- Occupancy classification: $s_{ij} \in
  \{\text{mine},\text{theirs},\text{empty}\}$
- Causal intervention template: $x' = x + \alpha v_{board\ feature}$
- Legal-move effect: compare logits on legal vs illegal moves before and
  after intervention
- World-model claim: internal state variables predict and causally
  influence future outputs
- Representation basis point: useful latent variables need not match
  human labels exactly

## The One Diagram That Matters
```mermaid
flowchart LR
    A[Move history tokens] --> B[Transformer activations]
    B --> C[Latent board-state representation]
    C --> D[Next legal move logits]
    C --> E[Linear probes decode occupancy]
    C --> F[Interventions change predicted moves]
```


## Quick Pitfalls
- Probe success on board state is strong evidence, but it becomes a world-
  model claim only after causal intervention checks.
- “Mine/theirs” is a reminder that the model’s natural basis may differ
  from human-specified labels.
- The clean board-game setting matters: it removes many confounds that make
  world-model claims harder in open-ended language tasks.

## TL;DR (5 bullets)
- OthelloGPT internally tracks board state even though it is only
  trained on move prediction.
- Probes reveal explicit state information, especially occupancy and
  legality.
- The model often uses a relational “mine/theirs” basis instead of fixed
  color labels.
- Interventions show the latent board state is behaviorally used, not
  merely readable.
- This is strong evidence that sequence models can learn compact world
  models.
