# Function Vectors and Steering — Quick Reference

> 📖 Deep dive: [textbook/04_function_vectors_and_steering.md](../textbook/04_function_vectors_and_steering.md) | 💻 Notebook: [notebooks/04_function_vectors_and_steering.ipynb](../notebooks/04_function_vectors_and_steering.ipynb)

## Key Definitions
### Steering vector
A steering vector is a direction added to the residual stream to bias
model behavior in a chosen way. The intervention is usually small,
localized, and interpretable as “add more of this function.” It is a
causal tool because it changes what the model does, not just how we read
it.

### Where to intervene
Steering can be applied at the residual stream, a specific layer, a head
output, or an MLP output. The best location is usually where the target
behavior is represented but not yet overwritten. Early layers shape
context; middle layers often store features; late layers affect logits
most directly.

### Function vector extraction
A function vector is often estimated by averaging activation differences
between prompt pairs that differ only in the target behavior. The hope
is that nuisance variation cancels while the shared functional direction
remains. Good prompt design matters more than fancy averaging.

### Evaluation metrics
You evaluate steering by looking at task success, logit differences,
token probabilities, and collateral damage on unrelated prompts. A
useful steering vector improves the intended behavior without broadly
corrupting fluency or capabilities. Behavioral specificity matters.

### Limitations
Steering directions are rarely perfectly disentangled. They can be
brittle across prompts, layers, or models, and they often trade off
target behavior against side effects. A successful steering result
suggests a usable direction, not a complete understanding of the
circuit.

### Why function vectors matter
Function vectors connect representation and intervention: first find a
direction, then test whether adding it causally induces behavior. This
makes them a bridge between probing-style analysis and circuit-style
manipulation. They are especially useful for “does this capability have
a steerable representation?” questions.

## Key Formulas
- Residual intervention: $r' = r + \alpha v_{steer}$
- Difference-vector estimate: $v_{steer} \approx
  \dfrac{1}{N}\sum_{i=1}^N \big(r_i^{(+)} - r_i^{(-)}\big)$
- Layer-specific intervention: $r^{\ell}_{p}{}' = r^{\ell}_{p} + \alpha
  v$
- Logit effect on token $y$: $\Delta z_y \approx \alpha\, v \cdot
  W_U[:,y]$
- Simple specificity metric: $\text{benefit} - \beta\,\text{off-target
  harm}$
- Sweep coefficient: test multiple $\alpha$ rather than trusting one
  hand-picked value

## The One Diagram That Matters
```mermaid
flowchart LR
    A[Matched prompt pairs] --> B[Cache residual activations]
    B --> C[Average difference -> function vector v]
    C --> D[Add αv at chosen layer/position]
    D --> E[Measure task gain and side effects]
```


## Quick Pitfalls
- Big steering coefficients can create impressive behavior changes that are
  mostly off-target corruption.
- A vector that works at one layer or prompt template may fail elsewhere,
  so robustness checks matter.
- Matching prompt pairs is the hard part; noisy pairs make noisy function
  vectors.

## TL;DR (5 bullets)
- Steering is a causal intervention: add a vector and see behavior
  change.
- Function vectors are usually estimated from activation differences
  across matched prompts.
- The best intervention site is where the feature is live and still
  behaviorally relevant.
- Always evaluate both intended improvement and unintended degradation.
- A steerable direction is useful evidence, but not full proof of a
  clean one-feature circuit.
