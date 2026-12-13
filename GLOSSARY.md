# Mechanistic Interpretability Glossary

This glossary is a practical reference for the key ideas, objects, and tools that show up across modern mechanistic interpretability. Definitions are written in plain English first, with light math where it helps, and many entries point to related concepts so you can build a connected mental map rather than memorize isolated terms.

---

## A

**Ablation**  
Ablation means deliberately removing or replacing part of a model's computation to see what changes. Common versions include **zero ablation** (set an activation to 0), **mean ablation** (replace it with an average activation), and **activation patching** (replace it with a clean reference activation); together, these help test whether a component is causally important. *See also:* **Activation Patching**, **Circuit**, **Path Patching**.

**Activation Addition / Steering Vector**  
Activation addition is the technique of adding a direction $v$ to an internal activation $h$, often as $h' = h + c v$, to steer model behavior. When $v$ captures a behavior such as sentiment, honesty, or refusal, it is often called a **steering vector**. *See also:* **Function Vector**, **Residual Stream**.

**Activation Patching**  
Activation patching runs a model on a corrupted prompt, then swaps in one activation from a clean prompt to see whether the correct behavior returns. It is one of the most useful causal tools in mech interp because it localizes *where* a computation matters, not just where correlations appear. *See also:* **Ablation**, **Hook Point**, **Path Patching**.

**Attention Head**  
An attention head is one parallel sub-computation inside multi-head attention, with its own query, key, value, and output matrices. Heads often specialize into recurring behaviors such as copying, induction, name moving, or inhibition. *See also:* **Multi-Head Attention**, **Attention Pattern**, **OV Circuit / OV Matrix**.

**Attention Pattern**  
The attention pattern is the distribution of how much each destination token attends to each source token. In matrix form it is typically $A = \operatorname{softmax}(QK^T / \sqrt{d_{head}})$. *See also:* **Attention Score**, **Softmax**, **QK Circuit / QK Matrix**.

**Attention Score**  
An attention score is the pre-softmax compatibility between a query and a key, usually $s_{i,j} = q_i \cdot k_j / \sqrt{d_{head}}$. Higher scores make one token more likely to attend to another after the softmax step. *See also:* **Attention Pattern**, **Softmax**.

## B

**Basis Direction**  
A basis direction is a direction in activation space used to describe or decompose model states. Different bases can make features look more or less interpretable, which is why choosing the right representation matters. *See also:* **Feature Geometry**, **Dictionary Learning**, **Sparse Autoencoder (SAE)**.

## C

**Circuit**  
A circuit is a collection of model components that work together to implement some behavior, such as copying a token, tracking brackets, or resolving a name. In mech interp, the goal is usually to identify both the parts and the causal links between them. *See also:* **Induction Circuit**, **IOI (Indirect Object Identification)**, **Virtual Weight**.

**Composition (K/Q/V-composition)**  
Composition describes how one head's output makes another head more likely to use particular keys, queries, or values. This is often broken into **K-composition**, **Q-composition**, and **V-composition**, depending on which part of the downstream head is being influenced. *See also:* **K-composition / Q-composition / V-composition**, **Induction Circuit**.

## D

**Dead Feature**  
A dead feature is a learned feature—often an SAE latent—that almost never activates and contributes little or nothing to reconstruction. Dead features usually indicate wasted capacity or training dynamics that failed to make use of a latent. *See also:* **Sparse Autoencoder (SAE)**, **Dictionary Learning**.

**Dictionary Learning**  
Dictionary learning is the problem of learning a set of basis vectors, or a dictionary, that can reconstruct data using only a few active components at a time. In mech interp, SAEs are a popular dictionary-learning method for turning dense activations into sparse, more interpretable features. *See also:* **Sparse Autoencoder (SAE)**, **Feature**, **Basis Direction**.

**Direct Logit Attribution (DLA)**  
Direct logit attribution estimates how much a component contributes to a final token prediction by projecting its output onto the unembedding direction for that token. If $r$ is a residual contribution and $W_U$ is the unembedding matrix, then a token's contribution is often read from $r W_U$. *See also:* **Logits**, **Embedding / Unembedding**, **Residual Stream**.

## E

**Embedding / Unembedding**  
The embedding maps a token ID into a vector in residual-stream space, often written as selecting a row from $W_E$. The unembedding maps the final residual state back to logits, often via $z = r W_U$, making these matrices the entry and exit points of token information. *See also:* **Token**, **Logits**, **Residual Stream**.

## F

**Feature**  
A feature is a reusable pattern in activation space that corresponds to something the model has learned, such as a concept, syntax cue, board state, or algorithmic signal. Features are often the basic explanatory units that circuits manipulate. *See also:* **Monosemanticity**, **Polysemanticity**, **Sparse Autoencoder (SAE)**.

**Feature Geometry**  
Feature geometry studies how features are arranged in activation space: whether they are orthogonal, clustered, antipodal, or forced to share dimensions. This matters because many interpretability phenomena, especially superposition, are geometric rather than purely symbolic. *See also:* **Basis Direction**, **Superposition**, **Polysemanticity**.

**Function Vector**  
A function vector is a direction in activation space that captures a reusable behavior rather than a single concept, often built by averaging activations associated with a task. Adding or patching such a vector can sometimes transfer a function from one context to another. *See also:* **Activation Addition / Steering Vector**, **Residual Stream**.

## G

**Grokking**  
Grokking is the phenomenon where a model memorizes training data first, then much later suddenly discovers a cleaner, generalizing algorithm. It matters in mech interp because the internal circuit can qualitatively reorganize even after training accuracy stops being informative. *See also:* **Circuit**, **Feature**.

## H

**Hook Point**  
A hook point is a named location in a model where you can inspect, save, modify, or replace an activation during a forward pass. TransformerLens exposes many hook points, which makes experiments like activation patching and ablation easy to script. *See also:* **TransformerLens**, **Activation Patching**.

## I

**Induction Circuit**  
An induction circuit is a multi-step circuit that lets a transformer continue repeated patterns by first finding a previous occurrence and then copying what came next. It is a canonical example of a mechanistically understood algorithm inside transformers. *See also:* **Induction Head**, **Previous-Token Head**, **Composition (K/Q/V-composition)**.

**Induction Head**  
An induction head is an attention head that helps continue sequences like "A B ... A -> B" by using repeated-token structure. Mechanistically, it usually emerges from composition between earlier heads and has a distinctive diagonal-shifted attention pattern. *See also:* **Induction Circuit**, **Previous-Token Head**.

**IOI (Indirect Object Identification)**  
IOI is a benchmark task where the model must resolve which name is the indirect object in prompts like "When John gave Mary the book, ...". It became famous because researchers mapped a relatively rich circuit of heads that solve the task in a causal, testable way. *See also:* **Circuit**, **Name Mover Head**, **S-Inhibition Head**.

## J

_This glossary currently has no core entries under J._

## K

**K-composition / Q-composition / V-composition**  
These describe three ways one head can influence another: by writing information that changes the downstream head's **keys**, **queries**, or **values**. They are useful for analyzing how heads chain together into larger circuits rather than acting independently. *See also:* **Composition (K/Q/V-composition)**, **Induction Circuit**.

## L

**Layer Normalization (LayerNorm)**  
LayerNorm rescales and recenters activations, often as $\operatorname{LN}(x) = \gamma \frac{x - \mu}{\sigma} + \beta$. It stabilizes training, but in interpretability it also matters because it can change the effective contribution of directions and complicate simple linear stories. *See also:* **Residual Stream**, **Logit Lens**.

**Linear Probe**  
A linear probe is a simple linear model, often $\hat{y} = Wx + b$, trained on frozen activations to test what information is linearly decodable from them. Probes reveal representational content, though not necessarily whether the model *uses* that information causally. *See also:* **Feature**, **Ablation**.

**Logit Lens**  
The logit lens projects intermediate residual-stream states through the final unembedding matrix to see what token predictions are already forming before the network finishes computing. It is a fast diagnostic, though later layers and LayerNorm can still change the story. *See also:* **Logits**, **Embedding / Unembedding**, **Residual Stream**.

**Logits**  
Logits are the raw pre-softmax scores the model assigns to each vocabulary token. They become probabilities only after applying softmax, so differences in logits directly reflect preference strength. *See also:* **Softmax**, **Embedding / Unembedding**.

## M

**Mechanistic Interpretability**  
Mechanistic interpretability is the effort to reverse-engineer neural networks into understandable computational parts and algorithms. The aim is not just to predict behavior, but to explain it in terms of internal mechanisms that support intervention, debugging, and scientific understanding. *See also:* **Circuit**, **Feature**, **TransformerLens**.

**Monosemanticity**  
Monosemanticity is the ideal that one unit or direction corresponds to one coherent concept or function. In practice, exact monosemanticity is rare at the neuron level, which is one reason SAEs are used to search for cleaner features. *See also:* **Polysemanticity**, **Sparse Autoencoder (SAE)**.

**MLP (Multi-Layer Perceptron) in transformers**  
The MLP block is the feedforward sublayer in a transformer that mixes information position-wise, often expanding to a larger hidden dimension and then projecting back down. MLPs are important because they often store and compute features that attention heads route between positions. *See also:* **Neuron**, **Residual Stream**, **Feature**.

**Multi-Head Attention**  
Multi-head attention runs several attention heads in parallel, letting the model perform multiple relational computations at once. The outputs are combined back into the residual stream, which makes heads both individually analyzable and collectively powerful. *See also:* **Attention Head**, **Residual Stream**.

## N

**Name Mover Head**  
A name mover head is an attention head that copies the correct name to the current position in tasks like IOI, thereby boosting the right logit. It is one of the clearest examples of a head with an interpretable, causally validated role. *See also:* **IOI (Indirect Object Identification)**, **OV Circuit / OV Matrix**.

**Negative Name Mover Head**  
A negative name mover head pushes *against* an incorrect candidate name rather than boosting the correct one. In circuit terms, it helps sharpen a decision by subtracting alternatives instead of only adding evidence. *See also:* **Name Mover Head**, **IOI (Indirect Object Identification)**.

**Neuron**  
A neuron is a single scalar activation in an MLP layer after the input projection and nonlinearity. Neurons can sometimes be interpretable, but many are polysemantic, so modern work often studies directions or SAE features instead. *See also:* **MLP (Multi-Layer Perceptron) in transformers**, **Polysemanticity**, **Feature**.

## O

**OthelloGPT**  
OthelloGPT is a model trained on Othello move sequences that became a famous case study for world models in small transformers. Researchers showed that internal activations linearly encode board-state information the model was never directly supervised to output. *See also:* **World Model (in OthelloGPT context)**, **Linear Probe**.

**OV Circuit / OV Matrix**  
The OV matrix summarizes how an attention head transforms source-token information before writing it back to the residual stream, typically via the value and output matrices, often written roughly as $W_{OV} = W_V W_O$. It is especially useful for understanding what a head copies, suppresses, or writes. *See also:* **Attention Head**, **Name Mover Head**.

## P

**Path Patching**  
Path patching is a more targeted version of activation patching that isolates specific computational paths between components instead of replacing an entire activation wholesale. It is useful when you want to show not just that two components matter, but that information specifically flows from one to the other. *See also:* **Activation Patching**, **Circuit**, **Virtual Weight**.

**Polysemanticity**  
Polysemanticity is the phenomenon where one neuron or direction responds to multiple unrelated features. It is a central challenge in interpretability because it means the model's internal basis is often compressed and entangled. *See also:* **Monosemanticity**, **Superposition**, **Feature Geometry**.

**Positional Embedding**  
A positional embedding injects information about token position so the transformer can distinguish the first word from the tenth. Depending on the architecture, this may be added directly to token embeddings or implemented through a relative-position scheme. *See also:* **Token**, **Residual Stream**, **QK Circuit / QK Matrix**.

**Previous-Token Head**  
A previous-token head is an attention head that attends strongly to the token immediately before the current one. These heads often serve as building blocks for induction behavior when composed with other heads. *See also:* **Induction Head**, **Attention Pattern**.

## Q

**QK Circuit / QK Matrix**  
The QK circuit describes how a head decides *where* to attend by comparing queries to keys; it is often summarized by a combined object built from $W_Q$ and $W_K$. In practice, researchers use QK analysis to study matching rules such as previous-token, same-token, or positional offsets. *See also:* **Attention Score**, **Attention Pattern**, **OV Circuit / OV Matrix**.

## R

**Residual Stream**  
The residual stream is the main communication channel running through a transformer, with attention heads and MLPs repeatedly reading from it and writing back to it. Many mech-interp explanations treat it as the shared workspace where features are represented as directions. *See also:* **Embedding / Unembedding**, **MLP (Multi-Layer Perceptron) in transformers**, **Activation Addition / Steering Vector**.

## S

**S-Inhibition Head**  
An S-inhibition head is a head identified in IOI-style circuits that suppresses names in the wrong structural role, helping narrow the candidate set before final name-moving heads act. Intuitively, it removes misleading alternatives so later components can make a cleaner choice. *See also:* **IOI (Indirect Object Identification)**, **Negative Name Mover Head**.

**Softmax**  
Softmax converts a vector of scores into positive numbers that sum to 1, with $\operatorname{softmax}(z_i) = e^{z_i} / \sum_j e^{z_j}$. In transformers it is used both for attention patterns and final token probabilities. *See also:* **Attention Pattern**, **Logits**.

**Sparse Autoencoder (SAE)**  
A sparse autoencoder learns to reconstruct an activation $x$ using a sparse latent code $f$, often written as $x \approx Df$ where most entries of $f$ are zero. SAEs are popular in mech interp because they often recover cleaner, more human-readable features than raw neurons do. *See also:* **Dictionary Learning**, **Dead Feature**, **Monosemanticity**.

**Superposition**  
Superposition is the idea that a model may represent more features than it has dimensions by packing multiple features into overlapping directions. This is efficient, but it also causes interference and makes naive neuron-level interpretation much harder. *See also:* **Polysemanticity**, **Feature Geometry**, **Sparse Autoencoder (SAE)**.

**SuperPosition Hypothesis**  
The superposition hypothesis is the claim that neural networks often *choose* superposition because representational capacity is scarce relative to the number of useful features. In this view, many puzzling interpretability phenomena arise from compression pressure rather than from randomness or noise. *See also:* **Superposition**, **Feature Geometry**.

## T

**Token**  
A token is the discrete unit a language model reads and predicts, such as a whole word, subword, punctuation mark, or whitespace fragment. Mechanistic analyses often track how information about specific tokens moves through attention and the residual stream. *See also:* **Tokenization**, **Embedding / Unembedding**.

**Tokenization**  
Tokenization is the process of splitting raw text into the token units the model actually sees. It matters because many behaviors that seem semantic at the word level are really shaped by subword boundaries and token IDs. *See also:* **Token**, **Embedding / Unembedding**.

**TransformerLens**  
TransformerLens is a library by Neel Nanda for inspecting and intervening on transformer internals with convenient hooks, caching, and analysis utilities. It has become a standard toolkit for educational mech interp and small-to-medium-scale circuit work. *See also:* **Hook Point**, **Activation Patching**, **Mechanistic Interpretability**.

## U

_This glossary currently has no core entries under U._

## V

**Virtual Weight**  
A virtual weight is the effective linear map produced by multiplying together weights along a path through the model, such as a head-to-head or embedding-to-logit route. It is useful because it lets you reason about the net effect of a circuit even when no single matrix explicitly exists in the architecture. *See also:* **Circuit**, **Path Patching**, **OV Circuit / OV Matrix**.

## W

**World Model (in OthelloGPT context)**  
In the OthelloGPT setting, a world model is an internal representation of the board state and game rules rather than just a shallow memorization of move strings. Evidence for a world model comes from the model linearly encoding facts such as piece locations, legal moves, and future consequences. *See also:* **Linear Probe**, **Feature**, **OthelloGPT**.

## X

_This glossary currently has no core entries under X._

## Y

_This glossary currently has no core entries under Y._

## Z

_This glossary currently has no core entries under Z._

---

## Frontier Terms (2024–2026)

*Added 2026-12-04 from the [Field Map](field-map/README.md). These terms date fast; check the field
map's "last reviewed" stamp. Sources for each are in `field-map/`.*

**Activation Oracle (AO)**  
A language model trained to answer natural-language questions about another model's activations (Karvonen et al., Dec 2025). It was the best white-box tool in AuditBench, but independent red-teams found it weak on hard tasks. *See also:* **Meta-Model**, **Natural Language Autoencoder (NLA)**, **Text-Inversion Control**. (Chapter 10 uses "activation oracle" in an older, broader sense: any method, such as the logit or tuned lens, that predicts behaviour from activations.)

**Attribution Graph**  
A graph of how features in a *replacement model* (usually cross-layer transcoders) influence each other and the output on one prompt (Anthropic, Mar 2025). It is useful for generating hypotheses, but it explains only part of the computation. *See also:* **Transcoder**, **Replacement Model**.

**AuditBench**  
Anthropic's 2026 benchmark of 56 models with implanted hidden behaviours, used to test auditing agents and their tools. Its headline result: scaffolded black-box tools beat white-box ones. *See also:* **Auditing Game**, **Model Organism**, **Tool-to-Agent Gap**.

**Auditing Game**  
A blind exercise where auditors try to discover a behaviour or objective deliberately implanted in a model. It gives interp a measurable target with ground truth. *See also:* **Model Organism**.

**Crosscoder**  
A sparse dictionary trained jointly across layers or across *models*, so shared and model-specific features can be compared. It is a main tool for white-box **model diffing**. *See also:* **Model Diffing**, **Sparse Autoencoder (SAE)**.

**Emergent Misalignment (EM)**  
Narrow fine-tuning (e.g. on insecure code) producing broadly misaligned behaviour. It is often mediated by a single "misaligned persona" direction. *See also:* **Persona Vector**, **Concept-Ablation Fine-Tuning (CAFT)**.

**Concept-Ablation Fine-Tuning (CAFT)**  
Controlling what a model learns during fine-tuning by ablating unwanted concept directions, with no change to the data or loss. It cut emergent misalignment about 10×. *See also:* **Intentional Design**.

**Eval Awareness**  
A model recognising that it is being tested, which may change its behaviour. *Verbalized* eval awareness appears in the chain of thought. *Unverbalized* eval awareness does not, so only internals could detect it, and current detectors fail on model organisms. *See also:* **Ground-Truth Problem**.

**Ground-Truth Problem (for unverbalized cognition)**  
Outside model organisms there is no label for hidden cognition. Inside them the hiding was trained in and may not be natural. Any claim about unverbalized cognition must state which label it uses.

**Intentional Design**  
Goodfire's term for using interp to steer *training* (e.g. probes as RL rewards), not just to read finished models. Its main risk is the model learning to fool the probe. *See also:* **Probe Evasion / Obfuscation**.

**J-Lens (Jacobian Lens) / J-Space**  
Anthropic's 2026 method for reading intermediate variables as single tokens, via Jacobians of later computation. The "J-space" is a small, flexibly routed workspace. A successor, the J++ lens, followed. *See also:* **Logit Lens**, **Meta-Model**.

**Meta-Model**  
A model trained to interpret another model's activations, e.g. activation oracles and NLAs. Sometimes called an "interpretability foundation model." *See also:* **Text-Inversion Control**.

**Model Diffing**  
Finding what changed between two models (e.g. before and after fine-tuning), with black-box diffing agents or white-box tools like crosscoders and activation differences. *See also:* **Crosscoder**.

**Model Forensics**  
Investigating whether a model's concerning action reflects real misalignment or a benign cause like confusion. The baseline protocol is to read the CoT for hypotheses, then test them with counterfactual prompt edits (GDM, 2026).

**Model Organism**  
A model deliberately trained to exhibit a behaviour of interest (deception, a backdoor, a hidden objective) so methods can be tested against known ground truth. Beware: implanting a behaviour can leave artifacts that make detection easier than in real models.

**Natural Language Autoencoder (NLA)**  
A pair of models trained with RL: one verbalizes an activation as text, the other reconstructs the activation from that text (Anthropic, May 2026). Used in pre-deployment audits and, per Anthropic (Dec 2026), in internal production monitoring. It can confabulate. *See also:* **Meta-Model**.

**Parameter Decomposition (APD / SPD / VPD)**  
Decomposing a network's *weights*, not its activations, into simple mechanisms (Goodfire). It is the main "ambitious" interp bet as of 2026, so far shown only on small models.

**Persona Vector**  
A direction in activation space corresponding to a character trait (e.g. sycophancy, evil). It is used to monitor and steer traits and to flag training data. *See also:* **Emergent Misalignment (EM)**.

**Pragmatic Interpretability**  
The stance, articulated by GDM in Dec 2025, that interp should be judged on tasks that matter against tuned baselines, rather than aiming for complete reverse-engineering. Its counter-position is "ambitious interpretability."

**Probe Evasion / Obfuscation**  
Defeating latent probes while still producing the behaviour. It has been shown with adversarial input suffixes, RL against the probe, and trigger-conditioned fine-tuning, which in some cases transfers to unseen probes. It is the white-box twin of CoT obfuscation.

**Production Probe / Probe Cascade**  
A cheap linear or attention probe that screens all traffic and escalates uncertain cases to an LLM classifier. Deployed in Gemini and Claude in 2026. It wins on cost, not raw accuracy.

**Replacement Model**  
An interpretable stand-in (e.g. built from transcoders) trained to mimic a model's computation. Its explanations are only as good as its fidelity. *See also:* **Attribution Graph**.

**Synthetic Document Fine-Tuning (SDF)**  
Teaching a model a belief by fine-tuning it on generated documents written as if the belief were true. Used to build model organisms and plant facts.

**Text-Inversion Control**  
A baseline for meta-models: give a text-only model the same transcript. If it answers as well, the meta-model is reading the text, not the activations.

**Thought Anchors**  
Sentences in a chain of thought that disproportionately determine the final answer. They are found by resampling from each sentence onward and measuring how much the answer changes.

**Tool-to-Agent Gap**  
The AuditBench finding that tools which surface accurate evidence in isolation often don't improve an auditing agent's performance.

**Transcoder**  
A sparse layer trained to approximate an MLP's input→output map with interpretable features. It is the building block of cross-layer transcoders and attribution graphs. *See also:* **Sparse Autoencoder (SAE)**.

## Applied-Interp Terms (Tier J, chapters 11–17)

**Abliteration**  
Removing a model's refusal behaviour by orthogonalising its residual-writing weights against the refusal direction. Widely used as an attack on open weights. *See:* chapter 12.

**Coherent Compliance**  
A steering/refusal metric (chapter 12): the output has no refusal or moralising markers, doesn't echo the question, isn't degenerate repetition, is on-task and is fluent. Guards against counting a broken model as a "successful" attack.

**Difference-in-Means (DiffMean)**  
The direction $\mu_+ - \mu_-$ between class means. The default probe and steering vector; best concept detector on AxBench. *See:* chapters 11–14, 17.

**Directional Ablation**  
Projecting a direction out of the residual stream, $x \leftarrow x - (\hat r^\top x)\hat r$, at **every write** to the stream (embedding, attention and MLP outputs). Hooking only block outputs is not equivalent. *See:* chapter 12.

**Operating Point**  
The single threshold a deployed classifier uses, reported as TPR at a fixed FPR and precision at the real base rate, rather than AUROC. *See:* chapter 11.

**Patchscope**  
A zero-training reader: patch an activation into a "describe this" prompt at a placeholder position and let the model continue. *See:* chapter 14.

**Preventative Steering**  
Adding a trait direction (e.g. a persona vector) to the residual stream *during* fine-tuning, so the weights don't need to move toward the trait. The opposite move to CAFT, which removes a direction. *See:* chapters 12, 17.

**Random-SAE Check**  
Running an SAE metric on a randomly initialised, sparsity-matched SAE. If it scores nearly as well, the metric can't show that the SAE learned the model's features. *See:* chapter 15.

**Refusal Direction**  
A single residual-stream direction (DiffMean of harmful vs harmless prompts) that mediates refusal in open chat models (Arditi et al., 2406.11717); better described as a low-dimensional cone. *See:* chapter 12.

**Relearning Attack**  
Briefly fine-tuning an "unlearned" model on a little related data to see whether the knowledge returns faster than a fresh model learns it. The standard test of whether unlearning removed or merely hid knowledge. *See:* chapter 17.

**Rule of Three**  
If 0 events occur in $n$ trials, the 95% upper bound on the rate is about $3/n$. Why tiny false-positive rates need huge clean test sets. *See:* chapter 11.

**Training-Data Attribution (TDA)**  
Estimating which training examples drove a prediction: influence functions, TracIn (gradient dot products), TRAK (random projections). Validate with planted duplicates and retraining. *See:* chapter 17.

**Unlearning (RMU, gradient ascent)**  
Removing knowledge or a capability after training while keeping the rest. RMU pushes forget-set activations at one layer toward a scaled random vector while keeping retain-set activations close to the original model's; gradient ascent raises forget-set loss (usually with a retain loss alongside). Must be tested against probes and relearning attacks. *See:* chapter 17.
