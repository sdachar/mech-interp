# Probability and Training Basics

**Cross-links:**
- [textbook/01_transformer_from_scratch.md](../textbook/01_transformer_from_scratch.md)
- [notebooks/01_transformer_from_scratch.ipynb](../notebooks/01_transformer_from_scratch.ipynb)
- [cheatsheets/01_transformer_from_scratch.md](../cheatsheets/01_transformer_from_scratch.md)

Transformers spend most of their time producing vectors.
But eventually those vectors need to become predictions.
And during training, those predictions need to be judged.

This chapter covers the probability tools that make that happen:

- logits
- softmax
- cross-entropy loss
- KL divergence
- log-probabilities
- gradient descent intuition

We will keep the same guiding principle as the rest of the textbook:

> explain *why* first, then *how*

> **Jargon check:**
> - A **probability distribution** assigns nonnegative numbers that sum to 1.
> - A **loss function** is a number telling us how bad a prediction was.
> - A **gradient** points in the direction of steepest increase.
> - An **optimizer** is the rule used to update parameters during training.

---

## 1. What Are Logits?

Before a model can say "I think the next token is probably `cat`", it usually produces raw scores.
Those raw scores are called **logits**.

### First intuition

A logit is not yet a probability.
It is just a score.
Higher means "more favored".
Lower means "less favored".

### Example

Suppose a model is choosing among three possible next tokens:

- `cat`
- `dog`
- `banana`

and it outputs logits:

$$
[2.0, 1.0, 0.1]
$$

That means:

- `cat` is currently most favored
- `dog` is next
- `banana` is least favored

But these are not probabilities yet.
They do not sum to 1.
They can even be negative.

### Why not output probabilities directly?

Because raw scores are easier to work with during the internal linear algebra.
A final normalization step can convert them to probabilities later.
This separation is convenient and stable.

### "Unnormalized log-probabilities"

People often describe logits as **unnormalized log-probabilities**.
That phrase sounds scary, but it means something simple.

After softmax, probabilities satisfy:

$$
\log p_i = z_i - \log Z
$$

where:

- $z_i$ is the logit
- $Z = \sum_j e^{z_j}$ is the normalization constant

So logits are like log-probabilities before subtracting the shared normalization term.

### Why logits matter in mech interp

Mechanistic interpretability often studies:

- which features increase a token's logit
- which head suppresses another token's logit
- how an intervention changes the final logit difference between two candidates

That is why logit analysis shows up constantly.

---

## 2. Softmax: From Logits to Probabilities

Once we have logits, we want probabilities.
That is what **softmax** does.

### Formula

For logits $x_1, x_2, \dots, x_n$:

$$
\text{softmax}(x_i) = \frac{e^{x_i}}{\sum_j e^{x_j}}
$$

This exponentiates all logits and divides by their total.

### Why exponentials?

Exponentials make larger logits grow much faster than smaller ones.
That means relative differences in logits become clear probability differences.

### Step-by-step worked example

Take logits:

$$
[2.0, 1.0, 0.1]
$$

#### Step 1: exponentiate

$$
e^{2.0} \approx 7.39
$$

$$
e^{1.0} \approx 2.72
$$

$$
e^{0.1} \approx 1.11
$$

#### Step 2: sum them

$$
7.39 + 2.72 + 1.11 = 11.22
$$

#### Step 3: divide each by the sum

$$
\left[
\frac{7.39}{11.22},
\frac{2.72}{11.22},
\frac{1.11}{11.22}
\right]
\approx
[0.66, 0.24, 0.10]
$$

So the probabilities are roughly:

- `cat`: 66%
- `dog`: 24%
- `banana`: 10%

### Properties of softmax

Softmax output has two key properties:

1. every value is positive
2. all values sum to 1

That is exactly what we want from a probability distribution.

### Temperature scaling

Sometimes we divide logits by a **temperature** $T$ before softmax:

$$
\text{softmax}(x/T)
$$

- low $T$ makes the distribution sharper
- high $T$ makes the distribution flatter

#### Example intuition

If $T = 0.5$, logits effectively get doubled before softmax, making the model more confident.
If $T = 2.0$, logits shrink, making the model less confident and more random.

### Mermaid diagram

```mermaid
flowchart LR
    L[Logits: raw scores] --> E[Exponentiate]
    E --> N[Normalize by total]
    N --> P[Probabilities that sum to 1]
```

### Why softmax matters in practice

Softmax is the final bridge from scores to decisions.
But it is also where small logit changes can become meaningful probability shifts.
That is why logit lensing and logit difference analyses are so useful.

---

## 3. Cross-Entropy Loss

A model can produce probabilities.
But how do we tell it whether those probabilities were good?
We need a loss function.

### Why do we need a loss function?

Training is optimization.
Optimization needs a target.
The loss is the number we try to make small.

A good loss should reward the model for assigning high probability to the correct token.
Cross-entropy does exactly that.

### Negative log-likelihood

Suppose the correct next token got probability $p$.
Then the loss is:

$$
\mathcal{L} = -\log p
$$

This is called the **negative log-likelihood**.

### Why use $-\log p$?

Because it has nice behavior:

- if $p$ is close to 1, loss is small
- if $p$ is small, loss is large
- being confidently wrong is punished heavily

### Worked example

Suppose the model assigns probability 0.3 to the correct token `cat`.
Then:

$$
\mathcal{L} = -\log(0.3) \approx 1.20
$$

If instead it assigned probability 0.9, then:

$$
-\log(0.9) \approx 0.105
$$

Much smaller loss.
Good.

### Cross-entropy formula

More generally, if the true distribution is $p$ and the model distribution is $q$, the cross-entropy is:

$$
H(p,q) = -\sum_i p_i \log q_i
$$

For next-token prediction, the true distribution is usually one-hot on the correct token.
That means this reduces to just the negative log-probability of the correct token.

### Language model training objective

For a token sequence $x_1, x_2, \dots, x_T$:

$$
\mathcal{L} = -\frac{1}{T}\sum_t \log p(x_t \mid x_{<t})
$$

In words:

- at each position, predict the actual next token
- take the log-probability the model assigned to it
- negate it
- average across positions

### Perplexity

A common derived metric is **perplexity**:

$$
\text{PPL} = e^{\mathcal{L}}
$$

Perplexity measures how "surprised" the model is on average.
Lower is better.

If the loss is 1.2, then:

$$
\text{PPL} = e^{1.2} \approx 3.32
$$

### Why cross-entropy matters for mech interp

When we patch activations or ablate components, we often watch how the loss changes.
If loss goes up a lot, that component was helping.
If it barely changes, maybe it was less important for that task.

---

## 4. KL Divergence

Sometimes we do not want to compare a model to the single correct token.
Instead, we want to compare two full distributions.
That is where **KL divergence** comes in.

### What question does KL answer?

KL divergence measures:

> how different is distribution $Q$ from reference distribution $P$?

The formula is:

$$
D_{KL}(P \Vert Q) = \sum_i P(i) \log \frac{P(i)}{Q(i)}
$$

### Important warning: not symmetric

In general:

$$
D_{KL}(P \Vert Q) \neq D_{KL}(Q \Vert P)
$$

So KL is not an ordinary distance.
Direction matters.

### Intuition

KL asks how costly it is to use $Q$ when the world actually follows $P$.
If $Q$ assigns low probability to things that $P$ thinks are likely, KL gets large.

### Tiny worked example

Suppose:

$$
P = [0.8, 0.2], \quad Q = [0.6, 0.4]
$$

Then:

$$
D_{KL}(P\Vert Q) = 0.8\log\frac{0.8}{0.6} + 0.2\log\frac{0.2}{0.4}
$$

Approximate terms:

$$
0.8\log(1.333) \approx 0.8(0.288) = 0.230
$$

$$
0.2\log(0.5) \approx 0.2(-0.693) = -0.139
$$

Total:

$$
\approx 0.091
$$

Small but nonzero.
The distributions differ, but not dramatically.

### Why it matters in mech interp

KL divergence is useful when comparing:

- clean model output vs patched model output
- original model vs SAE reconstruction output
- baseline run vs intervention run

If the KL is small, the intervention preserved behavior well.
If it is large, the intervention changed the model's output distribution a lot.

> **Jargon check:** An **SAE** is a sparse autoencoder, a tool often used to discover interpretable features.

---

## 5. Log-Probabilities and Numerical Stability

There is a practical reason machine learning people love logs.
Probabilities can get tiny very quickly.
Logs make them manageable.

### Why work in log-space?

Suppose you multiply many probabilities together.
If each is less than 1, the product can become extremely small.
That can cause numerical underflow on a computer.

Logs turn multiplication into addition:

$$
\log(ab) = \log a + \log b
$$

That is much easier numerically.

### Relationship between logits and log-probabilities

If logits are $z_i$, then softmax gives:

$$
p_i = \frac{e^{z_i}}{\sum_j e^{z_j}}
$$

Taking logs:

$$
\log p_i = z_i - \log \sum_j e^{z_j}
$$

The term

$$
\log \sum_j e^{z_j}
$$

is often called the **log-sum-exp** term.

### Log-sum-exp trick

To compute

$$
\log \sum_j e^{z_j}
$$

stably, we subtract the maximum logit first:

$$
\log \sum_j e^{z_j} = m + \log \sum_j e^{z_j - m}
$$

where

$$
m = \max_j z_j
$$

Why is this helpful?
Because then the largest exponent becomes $e^0 = 1$, and the rest are not astronomically large.

### Worked intuition

Suppose logits are $[1000, 999]$.
Directly computing $e^{1000}$ is impossible in normal floating-point arithmetic.
But with the trick:

- subtract 1000 -> $[0,-1]$
- compute $\log(e^0 + e^{-1}) + 1000$

Now everything is manageable.

### Why this matters for interpretability work

If you compare token probabilities or losses, you are often really comparing log-probabilities or logit differences under the hood.
Understanding these stable forms helps avoid confusion.

---

## 6. Gradient Descent Intuition

So far we have a model producing probabilities and a loss function that says how bad the prediction was.
Now we need a way to improve the parameters.

That is where **gradient descent** comes in.

### Loss landscape intuition

Imagine the loss as height on a landscape.

- high places = bad parameter settings
- low valleys = better parameter settings

Training means walking downhill.

### What is a gradient?

The **gradient** tells you which direction increases the loss fastest.
So if you want to reduce the loss, you move in the opposite direction.

### Update rule

A basic gradient descent update looks like:

$$
\theta \leftarrow \theta - \eta \nabla_\theta \mathcal{L}
$$

where:

- $\theta$ are the parameters
- $\nabla_\theta \mathcal{L}$ is the gradient
- $\eta$ is the **learning rate**

### Why learning rate matters

The learning rate controls step size.

- too small -> painfully slow progress
- too large -> overshoot, bounce around, or diverge

### Adam optimizer intuition

Real transformers usually use **Adam**, not plain gradient descent.
Adam keeps moving averages of past gradients and squared gradients.
That lets it adapt step sizes for different parameters.

You do not need all the details yet.
A good first intuition is:

> Adam is a smarter downhill walker that remembers recent slope information.

### Why this matters for mechanistic interpretability

Mechanistic interpretability often studies trained models, but training shapes what circuits exist.
Loss functions and optimization pressure influence which internal strategies become useful.
So even if you mainly care about inference-time circuits, it helps to know what kind of training pressure created them.

---

## Common sanity checks

### Sanity check 1

If one logit increases while others stay fixed, its probability after softmax should go up.

### Sanity check 2

If the model assigns higher probability to the correct token, cross-entropy should go down.

### Sanity check 3

KL divergence is zero only when the two distributions are the same.

### Sanity check 4

Working in log-space should not change the underlying math, only the numerical stability and convenience.

---

## Exercises

### Exercise 1 🟢

Are logits probabilities?
Why or why not?

<details><summary>Solution</summary>
No.
Logits are raw scores.
They can be negative and they do not have to sum to 1.
Softmax converts logits into probabilities.
</details>

### Exercise 2 🟢

Apply softmax to logits $[0,0]$.

<details><summary>Solution</summary>
Exponentiating gives $[1,1]$.
Normalizing gives:
$$
[0.5, 0.5]
$$
So both tokens are equally likely.
</details>

### Exercise 3 🟡

For logits $[2.0,1.0,0.1]$, which token gets the highest probability after softmax?
Do you need to compute exact values to know that?

<details><summary>Solution</summary>
The token with logit 2.0 gets the highest probability.
You do not need exact values because softmax preserves ordering: larger logits produce larger probabilities.
</details>

### Exercise 4 🟡

If the correct token gets probability $0.5$, what is the negative log-likelihood loss approximately?

<details><summary>Solution</summary>
$$
-\log(0.5) \approx 0.693
$$
</details>

### Exercise 5 🔴

Why is KL divergence useful when comparing a clean model run to a patched or ablated run?

<details><summary>Solution</summary>
Because it compares the entire output distributions, not just the top token.
A small KL means the patched model behaves similarly to the original across the vocabulary.
A large KL means the intervention substantially changed the model's beliefs.
</details>

### Exercise 6 🔴

Why does gradient descent move in the negative gradient direction rather than the positive gradient direction?

<details><summary>Solution</summary>
Because the gradient points in the direction of steepest increase of the loss.
If we want to reduce the loss, we move the opposite way, along the negative gradient.
</details>

### Exercise 7 🔴

Suppose temperature is decreased from $1.0$ to $0.5$ before sampling.
What happens qualitatively to the probability distribution?

<details><summary>Solution</summary>
It becomes sharper.
Higher-logit tokens become even more favored, and lower-logit tokens become less likely.
Generation becomes more deterministic.
</details>

---

## Chapter recap

You now have the main probability and optimization ideas needed for transformer work:

- logits are raw next-token scores
- softmax turns logits into probabilities
- cross-entropy measures how wrong a prediction was
- perplexity is the exponentiated average loss
- KL divergence compares two full distributions
- log-space computations are numerically stable
- gradient descent updates parameters to reduce loss

If you want one sentence to remember, use this:

> Transformers produce logits, training turns those logits into losses, and optimization pushes the model toward parameter settings that assign higher probability to the right continuations.

That gives us the probabilistic half of the story to pair with the linear algebra and architecture chapters.

