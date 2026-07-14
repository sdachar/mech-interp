# Linear Algebra Refresher

**Cross-links:**
- [textbook/01_transformer_from_scratch.md](../textbook/01_transformer_from_scratch.md)
- [00_prerequisites/pytorch_refresher.ipynb](../00_prerequisites/pytorch_refresher.ipynb)
- [cheatsheets/00a_linear_algebra.md](../cheatsheets/00a_linear_algebra.md)

Linear algebra is the language of modern machine learning.
If you have ever seen a model produce a long list of numbers and wondered, "what am I supposed to *do* with this?", this chapter is the bridge.
We will build intuition first.
Then we will attach the equations.
Then we will connect everything back to mechanistic interpretability.

> **Jargon check:**
> - A **vector** is an ordered list of numbers.
> - A **matrix** is a rectangular grid of numbers.
> - An **activation** is the list of numbers a neural network produces at some intermediate step.
> - **Mechanistic interpretability** is the study of how a model's internal computations actually work.

---

## Why start here?

Mechanistic interpretability often asks questions like:

- Which **direction** in activation space represents a feature?
- Which **matrix** writes that feature into the residual stream?
- Which **projection** reads it back out?
- Which **basis** makes the computation easier to understand?

Those words all come from linear algebra.
So this refresher is not just review.
It is the toolkit for the rest of the textbook.

---

## 1. What is a Vector? (and why we care)

A vector is one of those ideas that seems simple at first and then turns out to be everywhere.

There are three equally useful ways to think about a vector:

1. As an **arrow**.
2. As a **list of numbers**.
3. As a **point in space**.

We will keep switching between these views.
That is not a bug.
That is the whole point.

### Vectors as arrows

Imagine standing at the origin, the point $(0, 0)$.
A vector tells you how to move.

- Move 3 units right and 1 unit up.
- Move 2 units left and 4 units up.
- Move 0 units right and 5 units down.

That movement is the vector.

A vector has two important geometric properties:

- **Direction**: which way the arrow points.
- **Magnitude**: how long the arrow is.

### Vectors as lists of numbers

The same arrow can be written as a list.

$$
\begin{bmatrix} 3 \\ 1 \end{bmatrix}
$$

just means:

- first coordinate = 3
- second coordinate = 1

In machine learning, this list-of-numbers view is usually the most practical one.
A hidden state in a transformer is not drawn as an arrow on paper.
It is stored as a list of numbers in memory.

### Vectors as points in space

If we plot the vector $[3, 1]$, we can also think of it as the point you reach after following that arrow.
So vectors can be arrows *and* points.

That dual viewpoint is incredibly useful.

### Worked example: $[1, 2, 3]$

Let us look at the vector:

$$
v = [1, 2, 3]
$$

This means:

- 1 unit along the first axis
- 2 units along the second axis
- 3 units along the third axis

So in 3D space, this vector points to the point $(1, 2, 3)$.

ASCII sketch:

```text
z
^
|         • (1,2,3)
|       .
|     .
|   .
| .
+------------------> y
 \
  \
   ---> x
```

Another way to picture it is as a recipe:

$$
[1, 2, 3] = 1\cdot e_1 + 2\cdot e_2 + 3\cdot e_3
$$

where:

- $e_1 = [1,0,0]$
- $e_2 = [0,1,0]$
- $e_3 = [0,0,1]$

These are the standard coordinate directions.
We will come back to them when we talk about basis.

### Mermaid picture: vector as movement

```mermaid
flowchart LR
    O[Origin (0,0,0)] --> X[Move 1 on x]
    X --> Y[Move 2 on y]
    Y --> Z[Move 3 on z]
    Z --> P[Point (1,2,3)]
```

### Vector length

The **magnitude** or **length** of a vector tells us how big it is.
For $v = [1,2,3]$:

$$
|v| = \sqrt{1^2 + 2^2 + 3^2} = \sqrt{14}
$$

This is the Euclidean length.
"Euclidean" just means the ordinary geometric distance you already know from school geometry.

### Why this matters for ML

In a transformer, an activation might have 768 numbers.
Or 1600.
Or 4096.
That activation is a vector in a high-dimensional space.

You cannot draw a 768-dimensional arrow.
But the same ideas still work.

- Length still means something.
- Angle still means something.
- Direction still means something.

Mechanistic interpretability often asks:

> Is there a meaningful direction in this high-dimensional space that corresponds to a concept like "plurality", "negation", or "inside-a-quote"?

That question only makes sense once vectors feel natural.

### Mini-summary

A vector is:

- an arrow
- a list of numbers
- a point in space

All three are the same object viewed from different angles.

---

## 2. Dot Products & Cosine Similarity

Now we ask a new question.

If vectors are arrows, how do we measure whether two arrows point in similar directions?

The answer starts with the **dot product**.

> **Jargon check:** The **dot product** is a way of combining two vectors into a single number.

### Definition

If

$$
a = [a_1, a_2, \dots, a_n], \quad b = [b_1, b_2, \dots, b_n]
$$

then

$$
a \cdot b = \sum_i a_i b_i
$$

That means:

- multiply matching coordinates
- add them up

### Worked numeric example

Let

$$
a = [1,2], \quad b = [3,4]
$$

Then:

$$
a \cdot b = 1\cdot 3 + 2\cdot 4 = 3 + 8 = 11
$$

That is the algebraic calculation.
Now let us understand the geometry.

### Geometric interpretation

The same dot product can also be written as:

$$
a \cdot b = |a||b|\cos\theta
$$

where:

- $|a|$ is the length of $a$
- $|b|$ is the length of $b$
- $\theta$ is the angle between them

This is beautiful because it tells us what dot product is *really* measuring:

- If two vectors point in similar directions, the dot product is large and positive.
- If they are perpendicular, the dot product is 0.
- If they point in opposite directions, the dot product is negative.

### ASCII diagram

```text
          b
         /
        /
       /  θ
      /
-----•-----------------> a
```

If $\theta$ is small, $\cos\theta$ is large.
So the dot product is large.

### Dot product as "how much does one vector line up with another?"

That is the intuition to keep.
The dot product measures alignment.

### Cosine similarity

Sometimes we care about direction but *not* magnitude.
For example, a very long vector and a short vector might point in almost exactly the same direction.

That is where **cosine similarity** comes in:

$$
\text{cosine similarity}(a,b) = \frac{a \cdot b}{|a||b|}
$$

This strips away the lengths and keeps only the directional similarity.

The result is always between $-1$ and $1$:

- $1$ means same direction
- $0$ means perpendicular
- $-1$ means opposite direction

### Worked cosine example

Let:

$$
a = [1,0], \quad b = [2,0]
$$

Then:

$$
a \cdot b = 2
$$

and

$$
|a|=1, \quad |b|=2
$$

So:

$$
\frac{a\cdot b}{|a||b|} = \frac{2}{1\cdot 2} = 1
$$

These vectors have different lengths.
But they point in exactly the same direction.

### Why this matters for ML

This is one of the most important sections in the chapter.

Why?
Because transformers use dot products everywhere.

#### Attention scores are dot products

In self-attention, the model computes queries and keys.
Then it scores them with a dot product.

If a query vector lines up strongly with a key vector, the model pays more attention.

So when you read:

$$
QK^T
$$

what you should hear in your head is:

> "Compute lots of pairwise alignment scores."

#### Feature detection is often a dot product

Suppose a direction $u$ represents the feature "inside quotation marks".
If the residual stream vector $r$ has a large dot product with $u$, that feature is strongly present.

So dot products are not just a math trick.
They are a measurement tool for features.

### Mermaid intuition diagram

```mermaid
flowchart TD
    A[Activation vector r] --> B[Dot product with feature direction u]
    U[Feature direction u] --> B
    B --> C{Large value?}
    C -->|Yes| D[Feature strongly present]
    C -->|No| E[Feature weak or absent]
```

### Mini-summary

The dot product tells us how aligned two vectors are.
Cosine similarity is the normalized version that ignores length.
In transformers, dot products help decide what attends to what.

---

## 3. Matrices as Linear Maps

A matrix can look intimidating if you think of it as just a block of numbers.
A better way to start is this:

> A matrix is something that transforms vectors.

> **Jargon check:** A **linear map** is a transformation that preserves straight-line structure.

### A matrix as a transformation of space

Suppose we have a vector $x$.
When we multiply by a matrix $A$, we get a new vector:

$$
Ax
$$

This means:

- take the original point or arrow
- rotate it, stretch it, squash it, or project it
- output a new point or arrow

So a matrix is not just data.
It is an operation.

### What "linear" means geometrically

A transformation is **linear** if two things hold:

$$
A(x+y)=Ax+Ay
$$

and

$$
A(cx)=cAx
$$

In plain language:

- transforming a sum is the same as summing transformed pieces
- scaling before or after the transformation gives the same result

Geometrically, linear maps keep the origin fixed and send lines to lines.
They do not bend space.

### Three intuitions: rotation, scaling, projection

These are the big three.

#### Rotation

A rotation changes direction but keeps lengths the same.

#### Scaling

A scaling stretches or shrinks space along some directions.

#### Projection

A projection throws away some information and keeps only a component along a direction or subspace.

### Worked example: rotation matrix

The 2D rotation matrix by angle $\theta$ is:

$$
R = \begin{bmatrix}
\cos\theta & -\sin\theta \\
\sin\theta & \cos\theta
\end{bmatrix}
$$

If $\theta = 90^\circ$, then:

$$
R = \begin{bmatrix}
0 & -1 \\
1 & 0
\end{bmatrix}
$$

Apply it to the vector $[1,0]$:

$$
R\begin{bmatrix}1\\0\end{bmatrix}
=
\begin{bmatrix}
0 & -1 \\
1 & 0
\end{bmatrix}
\begin{bmatrix}1\\0\end{bmatrix}
=
\begin{bmatrix}0\\1\end{bmatrix}
$$

So the vector pointing right becomes the vector pointing up.
That is a rotation.

### Mermaid rotation picture

```mermaid
flowchart LR
    A[[1,0]] -->|apply rotation| B[[0,1]]
```

### Why this matters for ML

Weight matrices in neural networks transform activation vectors.
You can think of them as learned geometric operations.
Some directions get amplified.
Some directions get suppressed.
Some directions get mixed together.

This is why looking at a weight matrix can tell us something about what computation the model performs.

### Mini-summary

Matrices are best understood as transformations.
Linear means the transformation preserves addition and scaling.
That lets us reason about model computations geometrically.

---

## 4. Matrix Multiplication

Now let us zoom in on the mechanics.
How do we actually multiply matrices?

### Shape rules

If $A$ has shape $(m \times n)$ and $B$ has shape $(n \times p)$, then:

$$
A @ B
$$

has shape $(m \times p)$.

The inner dimensions must match.

$$
(m\times n) @ (n\times p) = (m\times p)
$$

This is not just a bookkeeping rule.
It reflects what information can flow through the multiplication.

### Row by column dot products

Each entry of the result is:

- one row from the left matrix
- dotted with one column from the right matrix

That is why matrix multiplication is really a big pile of dot products.

### Worked example: $2\times 3$ times $3\times 2$

Let:

$$
A = \begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6
\end{bmatrix}
$$

and

$$
B = \begin{bmatrix}
7 & 8 \\
9 & 10 \\
11 & 12
\end{bmatrix}
$$

Then $A$ has shape $(2\times 3)$ and $B$ has shape $(3\times 2)$.
So the result will have shape $(2\times 2)$.

Compute each entry carefully.

Top-left:

$$
1\cdot 7 + 2\cdot 9 + 3\cdot 11 = 7 + 18 + 33 = 58
$$

Top-right:

$$
1\cdot 8 + 2\cdot 10 + 3\cdot 12 = 8 + 20 + 36 = 64
$$

Bottom-left:

$$
4\cdot 7 + 5\cdot 9 + 6\cdot 11 = 28 + 45 + 66 = 139
$$

Bottom-right:

$$
4\cdot 8 + 5\cdot 10 + 6\cdot 12 = 32 + 50 + 72 = 154
$$

So:

$$
AB = \begin{bmatrix}
58 & 64 \\
139 & 154
\end{bmatrix}
$$

### ASCII picture of the process

```text
[1 2 3]   [7  8 ]
[4 5 6] x [9  10]
          [11 12]

Entry (1,1): [1 2 3] · [7 9 11]  = 58
Entry (1,2): [1 2 3] · [8 10 12] = 64
Entry (2,1): [4 5 6] · [7 9 11]  = 139
Entry (2,2): [4 5 6] · [8 10 12] = 154
```

### Batched matrix multiplication

In PyTorch, we often do this with extra batch dimensions.
For example:

- batch of 32 sequences
- each sequence length 128
- model width 768

A tensor might have shape:

$$
(32, 128, 768)
$$

A weight matrix might have shape:

$$
(768, 3072)
$$

Applying the matrix to every token in every sequence gives:

$$
(32, 128, 3072)
$$

You can think of this as many matrix multiplications happening in parallel.

> **Jargon check:** A **tensor** is a generalization of vectors and matrices to more dimensions.

### Why this matters

Almost every transformer computation is matrix multiplication:

- embedding lookup can be seen as selecting matrix rows
- Q, K, V projections are matrix multiplies
- attention output uses matrix multiplies
- MLP layers are matrix multiplies
- unembedding is a matrix multiply

So if you understand matrix multiplication, you understand the basic engine of the model.

### Mermaid data-flow picture

```mermaid
flowchart LR
    X[Input activations] --> W[Weight matrix]
    W --> Y[Output activations]
    X --> D[Same vectors, new coordinates after transform]
```

### Mini-summary

Matrix multiplication is row-by-column dot products.
Shape rules tell you whether the computation makes sense.
Transformers do this constantly.

---

## 5. Basis and Change of Basis

This section is especially important for mechanistic interpretability.

A **basis** is a set of directions we use to describe vectors.

That might sound abstract.
So let us make it concrete.

### The standard basis in 2D

In ordinary 2D space, we usually use:

$$
e_1 = [1,0], \quad e_2 = [0,1]
$$

These are the standard basis vectors.
They point along the x-axis and y-axis.

Any 2D vector can be written as a combination of them.
For example:

$$
[3,2] = 3e_1 + 2e_2
$$

### What is a basis, really?

A basis is a set of vectors that:

1. spans the space, meaning you can build any vector from them
2. is linearly independent, meaning none of them is redundant

> **Jargon check:** **Linearly independent** means no vector in the set can be made from the others.

### Same vector, different coordinates

Now here is the key idea.

The vector itself is not the same thing as its coordinates.
Coordinates depend on the basis.

Suppose we choose a new basis:

$$
b_1 = [1,1], \quad b_2 = [1,-1]
$$

These are tilted compared with the standard axes.
A vector that was $[2,0]$ in the standard basis might have different coordinates in this new basis.

Same geometric object.
Different description.

### Why this matters for understanding models

Mechanistic interpretability often tries to find a basis where the model becomes easier to understand.

In the standard neuron basis, one neuron may not correspond to one neat human concept.
Instead, concepts can be spread across many coordinates.

But in a different basis:

- one direction might correspond to "is plural"
- another might correspond to "inside code block"
- another might correspond to "capital city"

This is why change of basis is not just a math curiosity.
It is a core interpretability move.

### Mermaid intuition diagram

```mermaid
flowchart TD
    V[Same underlying vector] --> S[Coordinates in standard basis]
    V --> N[Coordinates in new basis]
    S --> E[Easy for computers]
    N --> I[Sometimes easier for interpretation]
```

### Mini-summary

A basis is a coordinate system.
Changing basis changes the description, not the underlying vector.
That is exactly the kind of move we often need in mech interp.

---

## 6. Projections

Suppose you want to know:

> How much of vector $a$ points in direction $u$?

That is a projection question.

### Projecting onto a direction

If $\hat{u}$ is a unit vector in the direction of $u$, then the projection of $a$ onto that direction is:

$$
(a \cdot \hat{u})\hat{u}
$$

This has two pieces:

1. $a \cdot \hat{u}$ gives the amount of alignment
2. multiplying by $\hat{u}$ turns that amount back into a vector

### Worked numeric example

Let:

$$
a = [3,4], \quad u = [1,0]
$$

Since $u$ already has length 1, we have:

$$
\hat{u} = [1,0]
$$

Then:

$$
a \cdot \hat{u} = 3
$$

So the projection is:

$$
3[1,0] = [3,0]
$$

That makes sense.
If you drop the point $(3,4)$ straight down onto the x-axis, you land at $(3,0)$.

### Projection matrices

A projection can also be written as a matrix.
If $u$ is a unit vector, the projection matrix is:

$$
P = uu^T
$$

Then:

$$
Pa
$$

gives the projection of $a$ onto the direction $u$.

### Worked matrix example

Take:

$$
u = \begin{bmatrix}1\\0\end{bmatrix}
$$

Then:

$$
P = uu^T = \begin{bmatrix}1\\0\end{bmatrix}\begin{bmatrix}1 & 0\end{bmatrix}
= \begin{bmatrix}1 & 0\\0 & 0\end{bmatrix}
$$

Now apply it to:

$$
a = \begin{bmatrix}3\\4\end{bmatrix}
$$

Then:

$$
Pa = \begin{bmatrix}1 & 0\\0 & 0\end{bmatrix}\begin{bmatrix}3\\4\end{bmatrix} = \begin{bmatrix}3\\0\end{bmatrix}
$$

Same answer.
Different viewpoint.

### ASCII intuition

```text
       a = (3,4)
       •
      /|
     / |
    /  |
   /   |
  /    |
 •-----•----->
(0,0) (3,0)
      projection onto x-axis
```

### Why this matters for mechanistic interpretability

Suppose a direction $u$ represents a feature.
Then projecting the residual stream vector onto $u$ tells you how much of that feature is present.

This is one of the cleanest ways to "read out" information from an activation.

So when people talk about reading a feature from the residual stream, they are often doing some version of projection.

### Mini-summary

Projection answers the question:

> How much of this vector lives along that direction?

That is an interpretability question in disguise.

---

## 7. Eigenvalues and Eigenvectors

This is the most famous topic in linear algebra.
And fortunately, the intuition is elegant.

An **eigenvector** of a matrix is a direction that does not rotate under the transformation.
It only gets scaled.

The scaling factor is the **eigenvalue**.

### Definition

$$
Av = \lambda v
$$

This means:

- apply matrix $A$ to vector $v$
- the output points in the same direction as $v$
- only the length changes by factor $\lambda$

### Geometric intuition

Most vectors get rotated and stretched in a messy way.
Eigenvectors are special.
They are the "fixed directions" of the transformation.

If $\lambda > 1$, the vector stretches.
If $0 < \lambda < 1$, it shrinks.
If $\lambda < 0$, it flips direction and scales.

### Worked example

Let:

$$
A = \begin{bmatrix}
2 & 0 \\
0 & 3
\end{bmatrix}
$$

This matrix scales x-coordinates by 2 and y-coordinates by 3.

We can already guess two eigenvectors:

$$
\begin{bmatrix}1\\0\end{bmatrix}
\quad \text{and} \quad
\begin{bmatrix}0\\1\end{bmatrix}
$$

because:

$$
A\begin{bmatrix}1\\0\end{bmatrix} = \begin{bmatrix}2\\0\end{bmatrix} = 2\begin{bmatrix}1\\0\end{bmatrix}
$$

and

$$
A\begin{bmatrix}0\\1\end{bmatrix} = \begin{bmatrix}0\\3\end{bmatrix} = 3\begin{bmatrix}0\\1\end{bmatrix}
$$

So:

- $[1,0]$ is an eigenvector with eigenvalue 2
- $[0,1]$ is an eigenvector with eigenvalue 3

### How do we compute them in general?

We solve:

$$
(A - \lambda I)v = 0
$$

For nonzero $v$, this requires:

$$
\det(A - \lambda I) = 0
$$

That equation is called the **characteristic equation**.

### Quick worked characteristic equation

For

$$
A = \begin{bmatrix}2 & 0\\0 & 3\end{bmatrix}
$$

we get:

$$
\det\begin{bmatrix}2-\lambda & 0\\0 & 3-\lambda\end{bmatrix} = (2-\lambda)(3-\lambda)
$$

Set equal to zero:

$$
(2-\lambda)(3-\lambda)=0
$$

So the eigenvalues are:

$$
\lambda = 2, 3
$$

### Why this matters

Eigenvectors matter in many ML settings:

- **PCA** (principal component analysis) finds important directions using eigenvectors of a covariance matrix
- analyzing repeated linear transformations often becomes easier in the eigenbasis
- some attention or transition patterns can be better understood through their dominant directions

> **Jargon check:** A **covariance matrix** summarizes how different coordinates vary together.

### Mini-summary

Eigenvectors are special directions preserved by a transformation.
Eigenvalues tell you how much those directions are scaled.

---

## 8. Why Directions in Activation Space Matter

We are finally ready to connect the math to mechanistic interpretability directly.

### High-dimensional activation spaces

A GPT-2 small residual stream vector has dimension 768.
That means every token position carries around a point in a 768-dimensional space.

You cannot visualize that space directly.
But linear algebra still gives you powerful handles:

- lengths
- angles
- projections
- bases
- subspaces

### The linear representation hypothesis

A common working idea in interpretability is:

> many useful features are represented approximately linearly in activation space

That means there may be some direction $u$ such that:

- high dot product with $u$ means the feature is present
- low or negative dot product means it is absent or opposed

This is not a law of nature.
It is a hypothesis.
But it has been very productive.

### Features as directions

Instead of asking "which neuron stores the feature?", we often ask:

> which direction stores the feature?

This shift matters.
A feature can be distributed across many neurons.
So the neuron basis is not always the best basis for understanding the model.

### Superposition preview

**Superposition** means multiple features can share the same limited set of coordinates.
The model packs information efficiently, even if that makes interpretation harder.

### Polysemanticity preview

A **polysemantic** neuron is a neuron that responds to multiple unrelated features.
This often happens because the model is not using one neuron per concept.
It is using directions and combinations.

### Residual stream as an information highway

The **residual stream** is the running state passed from layer to layer in a transformer.
A nice mental model is:

- attention heads write information into the residual stream
- MLPs write information into the residual stream
- later components read from the residual stream using dot products and projections

So the residual stream is like a shared whiteboard.
Different components leave notes in different directions.

### Mermaid: writing and reading features

```mermaid
flowchart LR
    H[Attention head writes direction u1] --> R[Residual stream]
    M[MLP writes direction u2] --> R
    R --> P1[Projection onto feature direction u1]
    R --> P2[Projection onto feature direction u2]
    P1 --> F1[Read feature 1]
    P2 --> F2[Read feature 2]
```

### Final intuition

Linear algebra gives us a way to talk about model internals without drowning in raw numbers.
It lets us ask clean questions like:

- which direction is this component reading?
- which direction is it writing?
- how aligned are these two representations?
- what basis makes the computation easiest to see?

That is the heart of a lot of modern mechanistic interpretability.

---

## Common pitfalls and sanity checks

### Pitfall 1: Confusing a vector with its coordinates

The vector is the abstract object.
The coordinates depend on the basis.

### Pitfall 2: Forgetting to normalize for cosine similarity

A big dot product might just mean one vector is long.
Cosine similarity removes that effect.

### Pitfall 3: Treating matrices as static tables

They are better thought of as transformations.

### Pitfall 4: Assuming features always line up with single neurons

Often they do not.
Mechanistic interpretability frequently cares about directions, not individual coordinates.

---

## Exercises

The exercises follow a Bourke-style ramp:

- 🟢 warm-up = quick confidence builders
- 🟡 core = main understanding checks
- 🔴 stretch = push your intuition further

### Exercise 1 🟢

What are the three useful ways to think about a vector?
Why is it helpful to switch between them?

<details><summary>Solution</summary>
A vector can be thought of as an arrow, a list of numbers, or a point in space.
The arrow view gives geometric intuition, the list view is how code stores it, and the point view helps with visualization.
Switching views lets us connect equations to geometry and to implementation.
</details>

### Exercise 2 🟢

Compute the length of $v = [3,4]$.

<details><summary>Solution</summary>
$$
|v| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = 5
$$
This is the classic 3-4-5 triangle.
</details>

### Exercise 3 🟢

Compute the dot product:

$$
[2,1] \cdot [5,4]
$$

<details><summary>Solution</summary>
$$
2\cdot 5 + 1\cdot 4 = 10 + 4 = 14
$$
</details>

### Exercise 4 🟡

If two vectors are perpendicular, what is their dot product?
Why?

<details><summary>Solution</summary>
The dot product is 0.
Using the geometric formula,
$$
a\cdot b = |a||b|\cos\theta
$$
and for perpendicular vectors $\theta = 90^\circ$, so $\cos\theta = 0$.
</details>

### Exercise 5 🟡

Multiply the matrix

$$
A = \begin{bmatrix}1 & 2\\3 & 4\end{bmatrix}
$$

by the vector

$$
x = \begin{bmatrix}2\\1\end{bmatrix}
$$

<details><summary>Solution</summary>
$$
Ax = \begin{bmatrix}1 & 2\\3 & 4\end{bmatrix}\begin{bmatrix}2\\1\end{bmatrix}
= \begin{bmatrix}1\cdot 2 + 2\cdot 1\\3\cdot 2 + 4\cdot 1\end{bmatrix}
= \begin{bmatrix}4\\10\end{bmatrix}
$$
</details>

### Exercise 6 🟡

Why is matrix multiplication shape rule $(m\times n) @ (n\times p) = (m\times p)$ natural from the row-by-column viewpoint?

<details><summary>Solution</summary>
Each output entry comes from a row of the left matrix and a column of the right matrix.
A row from the left has length $n$ and a column from the right must also have length $n$ so the dot product is defined.
There are $m$ rows and $p$ columns, so the result has shape $(m\times p)$.
</details>

### Exercise 7 🟡

Project $a=[5,2]$ onto the x-axis.

<details><summary>Solution</summary>
The x-axis direction is $u=[1,0]$, already a unit vector.
So the projection is:
$$
(a\cdot u)u = 5[1,0] = [5,0]
$$
</details>

### Exercise 8 🟡

What is the standard basis in 2D?
How would you write $[7,-2]$ using it?

<details><summary>Solution</summary>
The standard basis is:
$$
e_1 = [1,0], \quad e_2 = [0,1]
$$
And
$$
[7,-2] = 7e_1 - 2e_2
$$
</details>

### Exercise 9 🔴

For the matrix

$$
A = \begin{bmatrix}4 & 0\\0 & 1\end{bmatrix}
$$

identify two eigenvectors and their eigenvalues.

<details><summary>Solution</summary>
The x-axis direction $[1,0]$ is an eigenvector because:
$$
A[1,0]^T = [4,0]^T = 4[1,0]^T
$$
So its eigenvalue is 4.
The y-axis direction $[0,1]$ is also an eigenvector because:
$$
A[0,1]^T = [0,1]^T = 1[0,1]^T
$$
So its eigenvalue is 1.
</details>

### Exercise 10 🔴

Suppose a feature direction $u$ in residual space corresponds to "is inside quotation marks".
What does it mean if an activation vector $r$ has a large positive dot product with $u$?

<details><summary>Solution</summary>
It means the activation aligns strongly with that feature direction.
In the linear feature picture, the model is strongly representing the feature "inside quotation marks" at that position.
A projection of $r$ onto $u$ would also be large.
</details>

### Exercise 11 🔴

Why might a change of basis make a model easier to interpret even if the underlying computation stays the same?

<details><summary>Solution</summary>
Because the same vector can look very different in different coordinate systems.
In one basis, a feature may be spread across many coordinates.
In another, it may line up cleanly with one direction or one sparse set of coordinates.
The computation is unchanged, but the description becomes more human-readable.
</details>

---

## Chapter recap

You now have the main linear algebra ideas we will reuse constantly:

- vectors as points, arrows, and number lists
- dot products as alignment
- cosine similarity as normalized alignment
- matrices as linear transformations
- matrix multiplication as chained dot products
- basis as a coordinate system
- projections as feature readout
- eigenvectors as special invariant directions

If you want one sentence to carry forward, make it this:

> A lot of mechanistic interpretability is about understanding which directions are being read, written, rotated, and projected inside a high-dimensional space.

That is linear algebra in action.

