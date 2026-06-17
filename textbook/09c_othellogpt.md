# Chapter 09c: OthelloGPT

> Cross-links:
> [Chapter 09b: Grokking & Modular Arithmetic](09b_grokking_and_modular_arithmetic.md) ·
> [Chapter 10: Activation Oracles](10_activation_oracles.md) ·
> [Chapter 03: Linear Probes & Probing](03_linear_probes_and_probing.md) ·
> [Chapter 07: Circuits & IOI](07_circuits_and_ioi.md) ·
> [Chapter 99: Open Problems & Next Steps](99_open_problems_and_next_steps.md) ·
> [Glossary](../GLOSSARY.md)

This chapter covers one of the most surprising case studies in modern mechanistic interpretability.
A GPT-style model is trained only on **sequences of Othello moves**.
It is never given the board state directly.
And yet,
inside its activations,
researchers find a linearly decodable representation of the board.

That is the kind of result that makes people sit up.
It suggests the model has built a kind of **world model**.

## Big picture

The core story is:

- the model only sees move sequences,
- but legal move prediction requires tracking the board,
- so the model seems to infer and store board state internally,
- linear probes can read that state out,
- and interventions show that the representation is causally relevant.

This is exciting because it moves beyond syntax-like tasks.
It suggests that sequence models can build latent state representations of an external world,
even when the world state is never explicitly provided as input.

---

## 9c.1 OthelloGPT: Emergent World Models

### The setup

OthelloGPT is a small transformer trained on legal sequences of Othello moves.
The training data contain only move tokens,
not explicit board tensors.
The model's job is next-move prediction.

### Why the result is surprising

To play Othello or predict legal next moves,
you need to know the board state.
You need to know:

- which squares are occupied,
- by which color,
- whose turn it is,
- which moves are legal,
- what flips would happen.

The remarkable result is that the model appears to build some of this state internally,
and the state is often **linearly decodable** from hidden activations.

### Why interpretability researchers care

This case study touches a huge question:

> Can sequence models learn internal representations of latent worlds,
> even when those worlds are never explicitly supervised?

OthelloGPT suggests the answer can be yes.
That makes it a natural stepping stone toward thinking about world models in larger language models.

### Friendly intuition

If you only saw a transcript of chess moves,
you could still reconstruct the board by keeping track of the rules.
A sufficiently capable sequence model might learn to do something similar.
OthelloGPT appears to do exactly that for Othello.

### Mini recap

- The model sees only move sequences.
- Predicting legal next moves implicitly requires board tracking.
- Probes reveal internal board-state information.
- This makes OthelloGPT a famous world-model case study.

---

## 9c.2 The Othello Game

### Quick rules refresher

Othello is played on an 8x8 board.
Players alternate placing pieces.
A move is legal if it brackets one or more opponent pieces in a straight line,
which then flip color.

That means the current board state determines:

- which moves are legal,
- how the board will change after a move,
- whose strategic options are available.

### Why this is a good synthetic domain

Othello is large enough to require nontrivial state tracking,
but clean enough to simulate perfectly.
It gives us a latent world with crisp rules.
That is wonderful for mechanistic studies.

### The sequence representation

The model does not get the board as a matrix.
It gets a sequence like:

```text
d3 c5 c4 d6 ...
```

Each token is a move.
The board state must be reconstructed from the history of moves and the game rules.

### Why next-move prediction pressures world modeling

If the model only memorized local move n-grams,
it would struggle whenever legality depends on long-range board consequences.
A more robust solution is to maintain an internal board representation.
That is exactly what the probe results suggest it learns.

### ASCII board sketch

```text
  a b c d e f g h
1 . . . . . . . .
2 . . . . . . . .
3 . . . ? . . . .
4 . . . O X . . .
5 . . . X O . . .
6 . . . . . . . .
7 . . . . . . . .
8 . . . . . . . .
```

The model never directly sees this board tensor.
It must infer something like it from the move history.

### Mini recap

- Othello is a rule-based latent-state environment.
- The model sees only move sequences.
- Good next-move prediction strongly incentivizes internal board tracking.

---

## 9c.3 Probing for Board State

### The probing question

The first mechanistic question is:

> Can we linearly decode the board state from the model's hidden activations?

That is a direct application of the probing ideas from Chapter 3.

### What to probe for

For each square $(i,j)$,
we can ask whether it is:

- empty,
- occupied by one player's piece,
- occupied by the other player's piece.

Researchers train linear probes on residual activations at different layers and positions.

### Why linear probes are striking here

A linear probe is a simple model.
If a simple linear readout can recover the board state with high accuracy,
that means the internal representation is not just weakly correlated with the board.
It is organized in a fairly explicit way.

### Typical result

Probe accuracy for board state can exceed 90% for many squares and layers.
That is very strong evidence that the model is internally tracking the board.

### Why this matters

Remember:
the board state was never directly supervised as an output.
The model only trained on move prediction.
So the probe is uncovering a latent representation that emerged because it was useful for the task.

### Worked example idea

Suppose a probe asks:

> Is square d3 occupied by my piece?

If the probe reaches high held-out accuracy from a middle-layer residual activation,
that suggests the model has linearly stored that fact at that point in computation.

### Probe heatmap intuition

You can imagine a grid of probe accuracies over:

- layers,
- board squares,
- label types.

The key qualitative result is that the board state is broadly decodable,
not isolated to one magical layer or one magical square.

### Why probing is not enough by itself

As always,
probing shows decodability,
not necessarily causal use.
A model can represent information without depending on it for behavior.
That is why later intervention experiments matter so much.

### Mini recap

- Linear probes reveal that board state is strongly decodable.
- This is surprising because board state is never explicitly shown to the model.
- Probing is powerful evidence for representation,
  but not yet for causal use.

---

## 9c.4 The "My Color vs Theirs" Representation

### The intriguing finding

One especially interesting result is that the model seems to represent the board more naturally as:

- **mine**,
- **theirs**,
- **blank**,

rather than as:

- black,
- white,
- blank.

### Why that matters

This is not just a small labeling detail.
It suggests the representation is **action-relevant**.
The model cares about the board in a frame centered on the current player,
which is exactly the perspective useful for choosing moves.

### Why a relative representation makes sense

If the task is next-move prediction,
then what matters most is often:

- which pieces are yours,
- which are the opponent's,
- which empty squares are legal.

That is more directly useful than a global absolute color label.

### Evidence from probes

Researchers compare probe performance for:

- black/white/blank,
- mine/theirs/blank.

If the mine/theirs probes perform better,
that suggests the model's latent organization is better aligned with the relative representation.

### Big conceptual lesson

Internal representations are not obligated to mirror the human data format.
The model may invent a representation that is more convenient for the task.
That is a recurring pattern in interpretability.
Useful internal variables are often **task-relative**.

### Friendly analogy

A navigation system might represent the world relative to your current heading rather than north-up at all times,
because that is more useful for action.
Likewise,
OthelloGPT may represent the board in a player-relative frame because that better supports move prediction.

### Mini recap

- The model seems to prefer a mine/theirs/blank representation.
- That is more action-relevant than black/white/blank.
- Internal representations may be optimized for usefulness,
  not for matching human annotation conventions.

---

## 9c.5 Intervening on the World Model

### The key causal question

If the model really uses the internal board representation,
then changing that representation should change the model's behavior.
That is the move from correlation to causation.

### The intervention idea

Very roughly,
researchers:

- identify directions or components associated with board-state facts,
- patch or edit activations to represent a different board configuration,
- observe whether the model's predicted next move changes accordingly.

### Why this is powerful

A probe alone could reveal an accidental correlate.
A causal intervention asks:

> If I tell the model internally that the board is different,
> does its move prediction behave as if that were true?

If yes,
that is much stronger evidence of a real world-model role.

### A concrete thought experiment

Suppose a certain square is actually empty,
but we patch activations so the model's internal state behaves as if that square held one of its own pieces.
If the model's next-move distribution shifts in a way consistent with that altered board,
then the board-state representation is not just present.
It is being used.

### Why this resembles activation patching from earlier chapters

Conceptually,
it is the same scientific style we used in IOI:

- find a meaningful internal state,
- intervene on it,
- measure the behavioral effect.

The object of interest is different.
The logic is the same.

### What the result means

When the model's move predictions change in board-consistent ways after intervention,
we have evidence for a causal world-model interpretation.
That is a big deal.
It means the internal board state is not just a shadow of behavior.
It is part of the computation producing behavior.

### Mini recap

- Causal interventions test whether the internal board representation is actually used.
- Behavior changes in board-consistent ways after patching support the world-model claim.
- This is the same interventionist philosophy as circuit work in language tasks.

---

## 9c.6 Lessons for Interpretability

### Lesson 1: world models can emerge without explicit supervision

The model never receives board state as an input label.
Yet it appears to build one internally because doing so helps solve the task.
That is one of the most exciting messages of this case study.

### Lesson 2: probes can reveal surprisingly rich latent structure

Linear probes are simple,
but simple does not mean weak.
In OthelloGPT,
they reveal a remarkably explicit internal board representation.

### Lesson 3: causal validation is essential

The most convincing part of the story is not just that board state is decodable.
It is that interventions on the representation affect move predictions in sensible ways.
That is what turns a plausible story into a mechanistic one.

### Lesson 4: internal representations may be task-relative

The mine/theirs result teaches a subtle but important lesson.
The model may represent the world in a format optimized for action,
not in the exact ontology a human observer expects.

### Lesson 5: synthetic domains can reveal principles relevant to larger models

Othello is tiny compared with language.
But the principles are broad:

- sequence models may infer latent state,
- that state may be linearly decodable,
- and interventions can test whether it is genuinely used.

Those are profound lessons for the study of larger models.

---

## Exercises

### 🟢 Exercise 1: Why should a move predictor care about board state?

In one paragraph,
explain why next-move prediction in Othello pressures the model to track the board.

<details><summary>Solution</summary>

Legal moves and good move predictions depend on the current arrangement of pieces,
not just on the last one or two moves.
Because move legality and consequences are determined by the board,
a model that predicts moves well has strong incentive to maintain an internal representation of that board state.

</details>

### 🟢 Exercise 2: Probe interpretation

If a linear probe can predict whether square d3 is occupied with 95% accuracy from a hidden activation,
what does that show?
What does it not yet show?

<details><summary>Solution</summary>

It shows that information about d3 occupancy is linearly decodable from the activation.
It does not yet prove the model causally uses that information for behavior.
For that,
we need interventions.

</details>

### 🟢 Exercise 3: Mine/theirs versus black/white

Why might a mine/theirs representation be more useful than a black/white representation for move prediction?

<details><summary>Solution</summary>

Move choice is relative to the current player.
Knowing which pieces are yours and which are the opponent's is directly useful for deciding legality and strategy.
That frame is more action-relevant than a purely absolute color frame.

</details>

### 🟢 Exercise 4: World-model intuition

Explain in plain language what it means to say OthelloGPT has an internal world model.

<details><summary>Solution</summary>

It means the model appears to maintain an internal representation of the game state,
including facts about which squares are occupied and by whom,
rather than only memorizing superficial patterns of move strings.
That internal state helps it predict future moves.

</details>

### 🟡 Exercise 5: Probe-design exercise

Design a linear probe for one of the following:

- occupancy of a chosen square,
- whether a move is legal,
- whose turn it is.

What labels would you use,
and from which layer would you start probing?

<details><summary>Solution</summary>

A good answer clearly specifies the labels and the hidden activation location.
A natural starting point is the residual stream at several layers near the current token,
then compare probe quality across depth.
The main goal is to test where the relevant state becomes linearly explicit.

</details>

### 🟡 Exercise 6: Probe heatmap interpretation

Suppose probe accuracy for board-state facts increases from early to middle layers and then plateaus.
What might that suggest about the computation?

<details><summary>Solution</summary>

It suggests the model progressively constructs the board representation as computation unfolds,
with middle layers making the relevant latent state more explicit.
A later plateau would suggest the representation has stabilized.

</details>

### 🟡 Exercise 7: Causal intervention design

Describe a patching-style intervention that would test whether the model uses the occupancy of one particular square when predicting the next move.

<details><summary>Solution</summary>

One strategy is to identify the activation directions or feature subspace associated with that square's occupancy,
then patch or edit the activation so the model internally represents a different occupancy state.
If the next-move distribution shifts in ways consistent with the altered board,
that supports a causal role for the representation.

</details>

### 🟡 Exercise 8: Relative representation hypothesis

How would you test whether a model prefers mine/theirs/blank over black/white/blank?

<details><summary>Solution</summary>

Train comparable probes for both labeling schemes on the same activations and compare held-out accuracy.
If the mine/theirs probe performs consistently better,
that suggests the internal representation is more naturally aligned with the relative scheme.

</details>

### 🔴 Exercise 9: Build a miniature Othello probe pipeline

Write a plan for a full experiment that:

1. runs the model on move sequences,
2. reconstructs the ground-truth board,
3. trains linear probes,
4. evaluates layer-wise board-state decodability.

<details><summary>Solution</summary>

A strong plan should specify data generation,
board reconstruction from moves,
which hidden activations to cache,
how to label each square,
and how to evaluate held-out probe accuracy.
Layer-wise analysis is especially useful for seeing where the latent board becomes explicit.

</details>

### 🔴 Exercise 10: Intervention-based validation

Suppose you find a probe direction for a square being occupied by your piece.
How would you validate that this direction is causally meaningful rather than just correlated?

<details><summary>Solution</summary>

You would intervene on the direction,
for example by patching or editing the activation to change the represented occupancy state,
and then measure whether predicted moves shift in board-consistent ways.
If behavior changes as expected,
that is evidence of causal relevance.

</details>

### 🔴 Exercise 11: Beyond Othello

Choose another synthetic domain with latent state,
such as Sokoban,
Minesweeper,
or a card game.
What internal state would you probe for first,
and what would count as evidence of a world model there?

<details><summary>Solution</summary>

A good answer starts by identifying the task-critical latent variables,
such as box positions in Sokoban or hidden constraints in Minesweeper.
Evidence of a world model would include strong linear decodability of that state and causal interventions showing the model uses the state for prediction.

</details>

---

## Chapter wrap-up

OthelloGPT is one of the clearest demonstrations that sequence models can learn latent world representations without explicit state supervision.
That makes it both scientifically fascinating and strategically important.

It teaches us that:

- probes can uncover surprisingly rich internal state,
- representations may be action-relative rather than human-labeled,
- and causal interventions are the key to validating world-model claims.

Those lessons will matter more and more as interpretability pushes toward larger,
more realistic models.
