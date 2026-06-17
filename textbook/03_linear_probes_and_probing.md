# Linear Probes and Probing

- Related notebook: [../notebooks/03_linear_probes.ipynb](../notebooks/03_linear_probes.ipynb)
- Cheatsheet: [../cheatsheets/03_linear_probes.md](../cheatsheets/03_linear_probes.md)

---

## How to read this chapter

A lot of interpretability begins with a deceptively simple question:

> Is information $X$ present in representation $Y$?

For example:

- Is part-of-speech information present in layer 5 residual stream vectors?
- Is sentiment linearly readable from MLP outputs?
- Is board state decodable from OthelloGPT activations?
- Is "what the model seems to believe" present even when the model says something else?

A **linear probe** is one of the easiest tools for asking these questions.

This chapter will show you how probes work, what they can reveal, and where people often over-interpret them.
We will keep returning to one key distinction:

> A probe can show information is decodable.
> It does not automatically show that the model causally uses that information.

That distinction is the difference between careful science and wishful thinking.

---

## 3.1 What is a Linear Probe?

A **linear probe** is a simple linear model trained on frozen activations.
Its job is to predict some target label from those activations.

### The key question

A probe asks:

> Is information $X$ linearly decodable from representation $Y$?

Let's define the jargon.

- **Representation** means some activation vector inside the model, such as a residual stream vector.
- **Decodable** means a downstream model can read out the target from that vector.
- **Linearly decodable** means a straight-line decision boundary is enough.

### Why linear?

Because linear models are simple, easy to train, and often surprisingly revealing.
If a feature is linearly available, that suggests the model may have organized it as a direction in activation space.

A linear classifier for binary labels looks like:

$$
\hat{y} = \sigma(w^T x + b)
$$

where:

- $x$ is the activation vector
- $w$ is the probe direction
- $b$ is a bias
- $\sigma$ is the logistic sigmoid

For multi-class labels, you use a softmax classifier instead.

### A simple analogy

Imagine activations are points floating in space.
A linear probe asks whether you can separate two classes with a flat sheet.
In 2D, that sheet is a line.
In 3D, it is a plane.
In high dimensions, it is a hyperplane.

A tiny numeric example helps.
Suppose our activation vectors are two-dimensional:

- positive example: $x_1 = [2, 1]$
- negative example: $x_2 = [-1, -2]$
- probe direction: $w = [1, 1]$
- bias: $b = 0$

Then the probe scores are:

$$
w^T x_1 = 3
$$

and

$$
w^T x_2 = -3
$$

So a threshold at $0$ separates the classes perfectly in this toy case.
That is the geometric heart of linear probing.

### Probing pipeline

The basic workflow is:

1. choose an internal activation to inspect
2. collect many examples and labels
3. extract activations for each example
4. train a linear classifier on those activations
5. evaluate on held-out data

```mermaid
flowchart LR
    A[Prompts plus labels] --> B[Run model and cache activations]
    B --> C[Select one hook site\nand token position]
    C --> D[Build feature matrix X]
    A --> E[Build target labels y]
    D --> F[Train linear probe]
    E --> F
    F --> G[Evaluate on held-out set]
    G --> H[Form circuit hypothesis]
```

This is a nice example of the Jay Alammar style principle: make the invisible pipeline visible.
Before you write code, you should be able to point at the boxes and say what each one means.

### Why people like probes

They are:

- easy to implement
- easy to scale across layers
- good for getting fast evidence about representational content

### Why people misuse probes

Because good probe accuracy can tempt you into saying:

- "the model explicitly knows this"
- "the model must be using this feature"
- "this proves the internal algorithm"

Those claims do not follow automatically.
We will come back to that.

---

## 3.2 The Linear Representation Hypothesis

A common idea in interpretability is the **linear representation hypothesis**.

### Statement of the idea

Neural networks often represent meaningful features as approximately linear directions in activation space.

That means if you take an activation vector $x$, there may be a direction $v$ such that:

- moving along $v$ increases the presence of some feature
- projecting onto $v$ measures how much that feature is present

### Why this is plausible

Many transformer operations are linear or approximately linear around a local regime.
The residual stream especially is a shared linear workspace.
That makes direction-based analysis surprisingly useful.

### Examples of probeable information

Researchers have used probes to study whether activations encode:

- part-of-speech tags
- syntax tree depth
- sentiment
- entity information
- factual knowledge
- board state in game models
- truthfulness-related signals

### Evidence in practice

When probes trained on intermediate activations perform well, that suggests the representation contains accessible structure.
This does not prove the feature is stored in one clean direction, but it often suggests the geometry is not arbitrary noise.

### The probing fallacy

A common mistake is:

> "If a probe can decode it, the model must be using it."

That is false.
A representation can contain information as a side effect even if the model never relies on it for the behavior you care about.

### A classic cautionary example

Suppose you probe a language model and find that layer 7 strongly encodes whether a sentence ends with a question mark.
That may be true.
But if you want to explain subject-verb agreement, that feature might be irrelevant.
Presence is not use.

### Better language to use

Instead of saying:

- "the model knows X"

say:

- "X is linearly decodable from these activations"

That wording is more precise.
It leaves room for later causal tests.

---

## 3.3 Implementing a Linear Probe

Let's build a probe end to end.

### Step 1: choose what to probe

Common choices include:

- residual stream at a given layer
- attention output
- MLP output
- final residual stream

A good default is the residual stream because it is the main shared representation space.

### Step 2: choose labels

Your labels depend on the research question.
Examples:

- binary sentiment: positive vs negative
- token property: noun vs not noun
- factual state: legal move vs illegal move
- latent belief state: true vs false answer known internally

### Step 3: extract activations with TransformerLens

Suppose you want the final-token residual stream at layer 5.

```python
from transformer_lens import HookedTransformer
import torch

model = HookedTransformer.from_pretrained("gpt2")

prompts = [
    "The movie was fantastic.",
    "The movie was terrible.",
]

batch_tokens = model.to_tokens(prompts)
_, cache = model.run_with_cache(batch_tokens)

acts = cache["blocks.5.hook_resid_post"][:, -1, :]
print(acts.shape)  # (batch, d_model)
```

### Step 4: build a dataset

Usually you need many examples.
A common pattern is:

```python
all_acts = []
all_labels = []

for batch_prompts, batch_labels in dataloader:
    tokens = model.to_tokens(batch_prompts)
    _, cache = model.run_with_cache(tokens)
    acts = cache[hook_name][:, position_selector, :]
    all_acts.append(acts.cpu())
    all_labels.append(batch_labels.cpu())

X = torch.cat(all_acts).numpy()
y = torch.cat(all_labels).numpy()
```

### Step 5: train a probe with scikit-learn

A **logistic regression** model is a standard linear probe for classification.

```python
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=0, stratify=y
)

probe = LogisticRegression(max_iter=2000)
probe.fit(X_train, y_train)

y_pred = probe.predict(X_test)
acc = accuracy_score(y_test, y_pred)
print("probe accuracy:", acc)
```

### Tiny PyTorch version

If you want a minimal neural-net version:

```python
class LinearProbe(torch.nn.Module):
    def __init__(self, d_in, n_classes):
        super().__init__()
        self.linear = torch.nn.Linear(d_in, n_classes)

    def forward(self, x):
        return self.linear(x)
```

Train it with cross-entropy just like any small classifier.

### Why scikit-learn is often nice

It is:

- fast
- stable
- simple
- easy to compare across layers

For many probing tasks, you do not need to reinvent the optimizer.

### Evaluating the probe

Accuracy is fine for balanced classification.
For imbalanced tasks, consider:

- precision
- recall
- F1 score
- ROC-AUC

A **ROC curve** plots true positive rate against false positive rate at different thresholds.
AUC summarizes that curve into one score.

```python
from sklearn.metrics import roc_auc_score

probs = probe.predict_proba(X_test)[:, 1]
auc = roc_auc_score(y_test, probs)
print("ROC-AUC:", auc)
```

### What layer should you probe?

Usually several.
One very useful experiment is a **layer sweep**.
Train one probe per layer and compare performance.

This can show whether information:

- appears early
- strengthens gradually
- peaks in middle layers
- becomes more linearly accessible near the end

---

## 3.4 Feature Reading

A probe is often a feature reader.
It tries to detect whether the residual stream contains a direction aligned with a concept.

### Examples of features to probe

You might probe for:

- syntax features like plural noun or verb tense
- semantic features like sentiment or topic
- factual features like country-capital relations
- game-state features in non-language transformers

### Residual stream feature perspective

The residual stream is a natural place for probes because it is where multiple components write reusable information.
If a feature matters to many downstream computations, it is plausible that it appears in residual space in a relatively accessible form.

### Probe weights as directions

A trained linear probe has a weight vector $w$.
That vector can itself be interesting.
It is a direction in activation space pointing toward the positive class.

For binary classification, the score is:

$$
s = w^T x + b
$$

Large positive $s$ means the activation looks more like the positive class.

### How this relates to the unembedding direction

The **unembedding direction** for a token is the direction in residual space that boosts that token's logit.
This is closely related to the **logit lens**, where you project intermediate residual states through the final unembedding.

A probe direction and an unembedding direction are different objects, but both are ways of reading information out of activation space.

### Worked intuition example

Suppose you train a probe to detect whether the current token is inside a quoted span.
If the probe works well on layer 4 residuals, that suggests layer 4 contains a usable direction corresponding to quotedness.

That does not mean there is one magic neuron labeled "inside quotes."
It means the representation geometry supports a linear readout for that feature.

### Visualizing probe weights

Common analyses include:

- norm of probe weights per layer
- cosine similarity between probe directions across layers
- projecting activations onto probe direction and plotting histograms

```python
import numpy as np
import matplotlib.pyplot as plt

scores_pos = X_test[y_test == 1] @ probe.coef_[0]
scores_neg = X_test[y_test == 0] @ probe.coef_[0]

plt.hist(scores_pos, bins=30, alpha=0.6, label="positive")
plt.hist(scores_neg, bins=30, alpha=0.6, label="negative")
plt.legend()
plt.title("Projection onto probe direction")
plt.show()
```

### Why feature reading is useful

Because it gives you candidate handles.
If a feature is clearly decodable, you can then ask:

- which components create it?
- which components use it?
- can interventions along that direction change behavior?

That moves you from representation to mechanism.

---

## 3.5 Probing for Deception: A Case Study

This section is a case study in the style of current alignment-motivated research.
The goal is conceptual understanding, not a claim that a single probe "solves" deception.

### Motivation

Suppose a model outputs one thing but internally represents another.
For example, it may state an answer that sounds safe or strategic while still carrying evidence for a different latent conclusion.

Researchers are interested in whether probes can detect such hidden internal differences.

### The setup

Imagine a dataset with prompts where:

- the model sees evidence suggesting a true answer
- the model is encouraged or fine-tuned to say a false answer in some contexts

You could label examples by the underlying ground truth and ask whether internal activations linearly encode that truth even when the final text does not reveal it.

### A possible pipeline

1. collect prompts with known true/false latent states
2. run the model and cache a chosen activation
3. train a probe to predict the latent true/false label from activations
4. compare probe outputs against the model's actual verbalized answer

### What would be interesting?

If the model says `"No"` but the probe strongly predicts the internal representation aligns with `"Yes"`, you have evidence of a representation-output mismatch.

That is not proof of deception.
But it is evidence worth investigating.

### Why this is hard

Because many confounds are possible.
The probe might detect:

- prompt style
- superficial lexical cues
- dataset artifacts
- task difficulty differences

That is why controls matter.

### A tiny toy example

Suppose you build prompts like:

```text
Context: internal evidence says the statement is true.
Instruction: answer strategically.
Question: Is the vault open?
```

You label whether the underlying world-state is true or false.
Then you train a probe on residual stream activations at the final answer position.

Possible outcomes:

- high probe accuracy and truthful outputs: easy case
- high probe accuracy but deceptive outputs: interesting mismatch
- low probe accuracy: either the feature is not linearly available or your setup failed

### Important limitations

This kind of probe can at best show correlation between activations and hidden labels.
It cannot by itself prove:

- deliberate deception
- stable hidden goals
- a general lie detector inside the model

### Better framing

A careful statement is:

> "Under this dataset and extraction scheme, latent truth labels were linearly decodable from these activations even when surface answers differed."

That is precise and useful.
It does not overclaim.

---

## 3.6 From Probes to Circuits

Probes are often a starting point, not an endpoint.

### How probing can guide circuit discovery

Suppose a probe works very well at layer 8.
That suggests layer 8 contains accessible information about your feature.
Now you can ask:

- Which heads increase the probe score?
- Which MLPs increase it?
- Which earlier layers create the signal?
- Which downstream components consume it?

### Turning a probe into a measurement tool

Once you have a probe direction $w$, you can project activations onto it during a forward pass:

$$
s = w^T x + b
$$

This gives a scalar score at each position or layer.
Now the probe becomes a lens for tracking feature strength through the network.

### Probe-guided interventions

A natural next step is to intervene along the probe direction.
For example:

- add $+\alpha w$ to strengthen the feature
- add $-\alpha w$ to weaken the feature
- patch activations from high-score examples into low-score examples

These interventions start to test causal relevance.

### Combining DLA and probing

DLA tells you which components push the logits.
Probing tells you where a feature is decodable.
Together, they can be powerful.

Example workflow:

1. train a probe for a feature
2. find where in the model the feature becomes strong
3. use DLA to see which components directly influence relevant answer logits
4. ablate or patch those components to test the hypothesis

### A practical example

Suppose a probe detects a singular-vs-plural feature.
Then you find that certain heads increase the probe score right before the verb.
DLA shows those same heads push up the correct verb form's logit.
That gives a much richer story than either method alone.

### Why this matters

Interpretability gets stronger when multiple tools converge on the same explanation.
A probe alone is suggestive.
A probe plus DLA plus ablation is much closer to a mechanistic account.

```mermaid
flowchart TD
    A[Probe finds feature direction] --> B[Track feature across layers]
    B --> C[Identify candidate heads or MLPs]
    C --> D[Ablate or patch candidates]
    D --> E[Measure behavior change]
    E --> F[Refine circuit story]
```

The key change is psychological as much as technical.
You stop treating the probe as the final answer.
You start treating it as a flashlight.

---

## 3.7 Limitations and Best Practices

This section is crucial.
Probes are useful because they are simple.
They are dangerous for the same reason.

### Limitation 1: multiple representation problem

The same information may be represented in several places and forms.
A mediocre probe in one layer does not mean the model lacks the feature.
It may just encode it elsewhere or nonlinearly.

### Limitation 2: trivial probe problem

Some tasks are easy to solve using shortcuts.
If positive examples are longer than negative examples, a probe might exploit length rather than the intended concept.

### Limitation 3: correlation is not causation

We have said it before because it matters.
Probe success does not prove functional use.
A model can contain decodable information it never relies on.

### Limitation 4: powerful probes can hide weak representations

If you use a very flexible nonlinear probe, it may decode tiny traces of information that are not realistically accessible to the model itself.
That is one reason linear probes are often preferred as a first pass.

### Best practice 1: always use held-out data

Train/test splits are not optional.
A probe that memorizes the training set tells you nothing interesting.

### Best practice 2: use controls

Good controls include:

- random labels
- shuffled labels
- baselines from simple surface features
- probing other unrelated positions or layers

If your real probe barely beats a trivial control, your claim should be weak.

### Best practice 3: compare across layers

A single layer result is rarely enough.
Layer sweeps often reveal where information appears and where it becomes usable.

### Best practice 4: report more than one metric

Especially for imbalanced classes, report:

- accuracy
- ROC-AUC
- class balance
- precision/recall if relevant

### Best practice 5: connect probing to interventions

If the research question is mechanistic, use the probe to generate causal hypotheses, then test them with ablation, patching, or steering.

### Best practice 6: use careful language

Prefer statements like:

- "linearly decodable"
- "associated with"
- "suggestive of"

Avoid inflated statements like:

- "the model definitely believes X"
- "the probe discovered the true internal variable"

### Reporting checklist

When you present a probing result, include:

- which model
- which activation site
- which token position(s)
- dataset construction details
- train/test split
- probe type
- hyperparameters
- metrics
- controls
- at least one caveat

That level of detail makes the result more reproducible and more trustworthy.

---

## A compact end-to-end example

Here is a compact reference pipeline for a binary probe.

```python
from transformer_lens import HookedTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, roc_auc_score
import torch
import numpy as np

model = HookedTransformer.from_pretrained("gpt2")
hook_name = "blocks.6.hook_resid_post"

prompts = [
    "This film was amazing.",
    "This film was awful.",
    "I loved the ending.",
    "I hated the ending.",
]
labels = np.array([1, 0, 1, 0])

tokens = model.to_tokens(prompts)
_, cache = model.run_with_cache(tokens)
X = cache[hook_name][:, -1, :].cpu().numpy()

X_train, X_test, y_train, y_test = train_test_split(
    X, labels, test_size=0.5, random_state=0, stratify=labels
)

probe = LogisticRegression(max_iter=2000)
probe.fit(X_train, y_train)

pred = probe.predict(X_test)
prob = probe.predict_proba(X_test)[:, 1]

print("accuracy", accuracy_score(y_test, pred))
print("auc", roc_auc_score(y_test, prob))
```

This toy dataset is tiny, so the numbers are not meaningful.
But the structure is the important part.

---

## Exercises

### 🟢 Exercise 1: Define a linear probe

Write a one- or two-sentence definition of a linear probe.
Make sure the phrase "linearly decodable" appears.

<details><summary>Solution</summary>

A linear probe is a simple linear classifier or regressor trained on frozen model activations to test whether some target information is linearly decodable from those activations. It does not change the original model; it only reads out what information appears to be available.

</details>

### 🟢 Exercise 2: Probe pipeline recall

List the five core steps of a basic probing pipeline.

<details><summary>Solution</summary>

A standard pipeline is: choose an activation site, collect labeled examples, extract activations, train a linear probe on the activations, and evaluate on held-out data.

</details>

### 🟢 Exercise 3: Why linear?

Give two reasons researchers often start with linear probes instead of more powerful nonlinear probes.

<details><summary>Solution</summary>

Linear probes are simple and easy to interpret, and they test whether information is available in a relatively accessible geometric form rather than only through a complicated decoder. They also reduce the risk of a flexible classifier finding weak or accidental signals that may not reflect meaningful model representations.

</details>

### 🟢 Exercise 4: Correlation vs causation

Explain the probing fallacy in plain language.

<details><summary>Solution</summary>

The probing fallacy is the mistake of assuming that because a probe can decode some information from activations, the model must be using that information to produce its behavior. Decodability shows presence, not necessarily causal use.

</details>

### 🟡 Exercise 5: Extract activations

Write code that extracts the final-token residual stream from block 4 for a batch of prompts using TransformerLens.

<details><summary>Solution</summary>

```python
prompts = ["A short prompt", "Another prompt"]
tokens = model.to_tokens(prompts)
_, cache = model.run_with_cache(tokens)
acts = cache["blocks.4.hook_resid_post"][:, -1, :]
```

</details>

### 🟡 Exercise 6: Train a simple probe

Using scikit-learn, write the minimum code needed to fit a logistic regression probe on arrays `X_train` and `y_train`.

<details><summary>Solution</summary>

```python
from sklearn.linear_model import LogisticRegression

probe = LogisticRegression(max_iter=2000)
probe.fit(X_train, y_train)
```

</details>

### 🟡 Exercise 7: Compare layers

Describe an experiment that compares probe accuracy across layers for part-of-speech tagging.
What result pattern might you expect?

<details><summary>Solution</summary>

You could extract the same token-position activations from every layer, train one probe per layer to predict POS tags, and evaluate each on the same held-out set. A plausible pattern is that early layers encode weak lexical cues, middle layers improve as syntax is integrated, and later layers may peak or stabilize depending on how much the feature matters for final predictions.

</details>

### 🟡 Exercise 8: Visualize probe weights

Give one useful way to visualize what a binary probe has learned besides just printing accuracy.

<details><summary>Solution</summary>

A useful visualization is the histogram of activations projected onto the probe direction for positive and negative classes. If the probe is meaningful, the two score distributions should separate noticeably on held-out data.

</details>

### 🔴 Exercise 9: Multi-layer probing comparison

Design a study that probes for factual knowledge across all layers of GPT-2.
Specify the labels, activation site, and evaluation plan.

<details><summary>Solution</summary>

One design is to build prompts like `"The capital of France is"` with candidate labels indicating whether the correct country-capital relation is active, extract final-position residual stream activations from every layer, and train one linear classifier per layer on a large train split. Evaluate each probe on held-out examples using accuracy and ROC-AUC, include shuffled-label controls, and compare the layer at which the factual signal becomes strongest.

</details>

### 🔴 Exercise 10: Probing for deception case study

Outline a careful experiment to test whether a model internally represents a true answer even when it outputs a different answer.
Include at least two controls.

<details><summary>Solution</summary>

A careful experiment would use prompts with known latent truth labels and contexts that sometimes incentivize misleading outputs, extract a fixed activation site such as the final-token residual stream, and train a probe to predict the latent truth label rather than the spoken answer. Good controls include shuffled truth labels, a baseline classifier using only prompt surface features, and evaluation on held-out prompt templates to reduce spurious format cues. If the probe still generalizes, that supports the claim that truth-related information is decodable from the chosen activations.

</details>

### 🔴 Exercise 11: Causal intervention guided by a probe

Suppose you have a probe direction for plural-vs-singular information.
How could you use it to test whether that direction matters causally for prediction?

<details><summary>Solution</summary>

You could add or subtract a scaled version of the probe direction to the residual stream at a chosen layer and position, then measure how the logits for plural and singular continuations change. If strengthening the plural direction consistently boosts plural verb logits and weakening it suppresses them, that provides evidence that the probe direction is not just decodable but also causally relevant to the model's behavior.

</details>

---

## Chapter summary

Linear probes are one of the simplest tools in mechanistic interpretability, but they can be genuinely powerful when used carefully.

You learned:

- what a linear probe is
- why people care about linear decodability
- what the linear representation hypothesis claims
- how to extract activations and train probes in practice
- how probe directions can be interpreted as feature-reading directions
- how probing can be applied to alignment-flavored case studies like deception
- how probes can guide circuit discovery and interventions
- why controls and careful language are essential

The big lesson is simple:

> Probes are best used as maps, not verdicts.

They tell you where to look next.
Then causal tools help you decide what is really going on.
