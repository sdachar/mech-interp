# Linear Probes — Quick Reference

> 📖 Deep dive: [textbook/03_linear_probes_and_probing.md](../textbook/03_linear_probes_and_probing.md) | 💻 Notebook: [notebooks/03_linear_probes.ipynb](../notebooks/03_linear_probes.ipynb)

## Key Definitions
### Linear probe setup
A linear probe trains a simple linear classifier or regressor on frozen
model activations. The idea is to test whether a target variable is
linearly decodable from a representation. It is a measurement tool, not
a model-editing tool.

### What probes can show
A good probe can show that information is present in some activation
space in a linearly accessible form. It can compare layers, track
feature emergence, and suggest candidate subspaces for deeper analysis.
Probes are especially useful when you need a fast map of “where is the
signal?”

### What probes cannot show
A probe does not prove that the model actually uses the probed
information causally. It can pick up on correlated side channels,
exploit label leakage, or read out information that is present but
irrelevant to behavior. High probe accuracy is evidence of
representation, not of mechanism.

### Probing pipeline
The usual pipeline is: collect examples, run the frozen model, cache
activations at chosen layers, split train/validation sets, fit a linear
model, and evaluate on held-out data. Good bookkeeping about token
positions and labels matters as much as the probe itself. Most probe
failures are dataset or alignment failures.

### Causal vs correlational
Probing is correlational because it asks “can I decode this?” not “does
the model rely on this?” Causal tools like activation patching,
ablations, or steering are needed to test usage. The strongest analyses
combine probes with interventions.

### Best practices
Use simple probes first, strong baselines, layerwise comparisons, and
careful control tasks. Regularize, report calibration or class balance
where relevant, and test for shortcut features. The best probe result is
one that narrows the search space for a later causal experiment.

## Key Formulas
- Linear classifier: $\hat{y} = W x + b$
- Binary probability: $p(y=1\mid x) = \sigma(w^T x + b)$
- Multiclass probe: $p(y=c\mid x) = \mathrm{softmax}(Wx+b)_c$
- L2-regularized objective: $\mathcal{L} = \mathrm{CE}(\hat{y},y) +
  \lambda \|W\|_2^2$
- Representation score example: $\text{acc} = \frac{1}{N}\sum_i
  \mathbf{1}[\hat{y}_i = y_i]$
- Optional subspace interpretation: probe weights span a decodable
  feature subspace

## The One Diagram That Matters
```text
dataset -> tokens -> frozen model -> cached activations x_l
                                         |
                                         v
                               fit linear probe W,b
                                         |
                           held-out accuracy / AUROC / RMSE
                                         |
                         suggest representation, not mechanism
```


## Quick Pitfalls
- A strong probe can still be exploiting a spurious correlate rather than
  the concept you care about.
- Probe accuracy is hard to compare across tasks unless label balance and
  baselines are reported.
- If you do not align the right token positions, you may be probing the
  wrong representation entirely.

## TL;DR (5 bullets)
- A probe asks whether information is linearly decodable from an
  activation.
- Probe success means “the info is there,” not “the model uses it.”
- Always compare layers, positions, and control tasks before telling a
  mechanistic story.
- Strong baselines and leakage checks matter more than probe complexity.
- Use probes to generate hypotheses, then test them with causal
  interventions.
