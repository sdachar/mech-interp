# Chapter 15: SAEs and Attribution Graphs as Applied Tools — and the Sanity Checks That Humbled Them

> Cross-links:
> [Chapter 06: Sparse Autoencoders](06_sparse_autoencoders.md) ·
> [Chapter 08: Attribution & SAE Circuits](08_attribution_and_sae_circuits.md) ·
> [Chapter 11: Probes in Production](11_probes_in_production.md) ·
> [Chapter 16: Auditing & Model Organisms](16_auditing_and_model_organisms.md) ·
> [Field Map 04 §2](../field-map/04_debates_and_cruxes.md) · [Glossary](../GLOSSARY.md)
>
> 💻 Notebook: [notebooks/15_saes_and_attribution_graphs_applied.ipynb](../notebooks/15_saes_and_attribution_graphs_applied.ipynb) ·
> 📋 Cheatsheet: [cheatsheets/15_saes_and_attribution_graphs_applied.md](../cheatsheets/15_saes_and_attribution_graphs_applied.md)

## Big picture

Chapters 06 and 08 taught SAEs and attribution graphs as the field's flagship ambitious tools:
decompose activations into interpretable features, then trace how features cause outputs. This
chapter asks the 2026 question: **as applied tools, against baselines, what do they actually buy?**

The short answer:

- **SAEs lost most head-to-head comparisons** they were put in: to linear probes on detection (GDM,
  Mar 2025; Kantamneni et al.), to prompting on steering (AxBench), and to random or frozen
  baselines on several of their own metrics (2026).
- **But SAEs remain the best unsupervised *discovery* tool**: when you don't know what concept to
  probe for, they surface candidates. Their genuine applied wins are discovery and debugging stories
  (auditing games, OpenAI's misaligned-persona latent, latent attribution).
- **Attribution graphs** produced the field's most striking case studies ("Biology of a Large
  Language Model") and an open tool (`circuit-tracer`), but they explain only part of the
  computation and are rarely benchmarked against baselines. Meta FAIR's CRV is a rare, narrow
  exception where graph features beat baselines on a task.

The lesson is not "SAEs are useless". It is **match the tool to the job, and run the sanity checks
that would embarrass it**.

## Learning goals

1. Use a pretrained SAE for **sparse probing** and compare it fairly against a raw-activation probe.
2. Run the **random-SAE sanity check** and explain what it does and doesn't show.
3. Do **latent attribution** to debug a behaviour, and verify the top latents causally with
   ablation against random-latent controls.
4. Explain attribution graphs (replacement model, transcoders/CLTs, pruning, replacement score)
   and their limits.
5. Say when an SAE is the right tool, and when a probe, prompt or reader is.

---

## 15.0 Basics, from first principles

**An SAE in one line.** Encode an activation into a wide, mostly-zero vector, then decode back:

$$ f = \text{ReLU}(W_{enc}(x - b_{dec}) + b_{enc}), \qquad \hat x = W_{dec} f + b_{dec} $$

trained to make $\hat x \approx x$ while keeping $f$ sparse. Each coordinate of $f$ (a *latent*)
hopefully means one thing.

**Three applied uses.**

| Use | What you do | Competitor |
|---|---|---|
| **Detection (sparse probing)** | Train a classifier on a few latents instead of raw activations | A linear probe on raw activations |
| **Steering** | Add a latent's decoder direction | Prompting; DiffMean vectors |
| **Discovery / debugging** | Look at which latents fire on a behaviour; attribute the behaviour to latents | Reading data; black-box hypothesis testing |

**A worked number for attribution.** A latent $f_i$ with value 3.0 whose decoder direction raises
a logit difference by 0.4 per unit contributes about $3.0 \times 0.4 = 1.2$ (gradient × activation,
first order). If the total logit difference is 2.0, that latent "explains" 60% of it, *to first
order*. Ablating it (set $f_i = 0$) is the causal check: does the logit difference actually fall by
about 1.2?

## 15.1 What the comparisons found

| Comparison | Result | Source |
|---|---|---|
| SAE probes vs linear probes, OOD harmful-intent detection | "SAEs underperformed linear probes"; GDM deprioritised fundamental SAE research | [GDM, 26 Mar 2025](https://www.lesswrong.com/posts/4uXCAJNuPKtKBsi28/negative-results-for-saes-on-downstream-tasks-and) |
| SAE probing across many datasets | SAE probes do not beat strong baselines | [Kantamneni et al., 2502.16681](https://arxiv.org/abs/2502.16681) |
| SAE steering vs prompting | Prompting beats all steering; SAEs not competitive | [AxBench, 2501.17148](https://arxiv.org/abs/2501.17148) |
| SAE steering with supervised feature selection | "close to on par with the reference LoRA" (partial rebuttal) | [2605.31183](https://arxiv.org/abs/2605.31183) |
| Trained SAEs vs frozen/random baselines | Random baselines nearly match trained SAEs on interpretability (0.87 vs 0.90), sparse probing (0.69 vs 0.72) and editing (0.73 vs 0.72) | [2602.14111](https://arxiv.org/abs/2602.14111) |
| SAEs as an auditing agent's tool (AuditBench) | Limited signal; activation oracles were the best white-box tool, and scaffolded black-box tools beat white-box overall | [AuditBench](https://alignment.anthropic.com/2026/auditbench) |
| Feature absorption | A general latent ("starts with S") fails to fire where a more specific latent absorbs it; found in "every LLM SAE we tested" | [Chanin et al., 2409.14507](https://arxiv.org/abs/2409.14507) |

### What the random-SAE check really shows

If an SAE with a **random** encoder does nearly as well on a metric as a trained one, then that
metric is mostly measuring "a wide, sparse, nonlinear projection of a good representation", not
"the SAE found the model's features". The random check is a **null model for metrics**. It does not
prove trained SAE latents are meaningless; it proves those metrics can't tell you whether they are.
In the notebook, two things separated trained from random latents better than probing accuracy
at large k: **small-k probing on an out-of-distribution test** (a single trained latent
generalised, AUROC 1.0 vs 0.57 for the random SAE) and **max-activating examples on ordinary
prose**, though with only a handful of latents inspected that second point is anecdotal; a blind
test over many latents is the real check. On templated text, random latents can also look
interpretable.

## 15.2 Where SAEs earn their keep

- **Unsupervised discovery.** A probe needs you to know the concept first. In Anthropic's
  hidden-objectives auditing game ([2503.10965](https://arxiv.org/abs/2503.10965)), 3 of 4 teams found
  the planted objective; two used SAEs to spot suspicious latents, and a team without SAEs also
  succeeded (the authors say it may be "unrealistically easy for teams with data access"). Evidence
  that SAEs *can* help discovery, not that they are necessary.
- **Debugging behaviour.** OpenAI found a "toxic persona" latent that most strongly controls
  emergent misalignment ([2506.19823](https://arxiv.org/abs/2506.19823)), and uses SAE latent
  attribution to see which latents drive misaligned completions
  ([OpenAI, Dec 2025](https://openai.com/safety-alignment/sae-latent-attribution/)).
- **Spurious-correlation debugging.** GDM, even while deprioritising SAEs, said they "make it easier
  to discover unanticipated features of the model than supervised techniques" and are "useful for
  detecting and debugging spurious correlations".
- **Infrastructure keeps shipping.** Gemma Scope 2 (Dec 2025) released SAEs and transcoders on
  every layer of Gemma 3, so the tool is cheap to use on open models.

## 15.3 Attribution graphs

**Idea.** Replace each MLP with a sparse, interpretable **transcoder** (or a **cross-layer
transcoder**, CLT, whose features can write to all later layers). The resulting *replacement
model* is approximately the original but built from features. For one prompt, compute how much
each active feature directly causes each other feature and the output logit (attention patterns
are frozen), prune weak edges, and you have an **attribution graph**: a circuit diagram for that
prompt.

**What they showed.** Multi-step reasoning, planning ahead in poetry, language-independent
concepts, and more ("On the Biology of a Large Language Model", Anthropic, Mar 2025). Anthropic and
Decode/Neuronpedia open-sourced `circuit-tracer` (May 2025) for open models.

**Their own limits.**
- "We only explain a portion of model computation, and much remains hidden," and graphs "do not
  attempt to explain how the model's attention patterns were formed"
  ([methods](https://transformer-circuits.pub/2025/attribution-graphs/methods.html)).
- Replacement fidelity is partial: the largest (18-layer) CLT reproduces the model's next-token
  prediction on about half of prompts, and a 10M-feature CLT reached a replacement score of 0.61 on
  one example graph (not a dataset average).
- Explanations may be non-unique ([2502.20914](https://arxiv.org/abs/2502.20914)).
- Few head-to-head benchmarks. **Meta FAIR's CRV** ([2510.09312](https://arxiv.org/abs/2510.09312))
  is the rare applied win: it builds per-step attribution graphs of a reasoning trace and predicts
  whether each step is correct, beating black-box and gray-box baselines on its tasks (Llama 3.1 8B
  Instruct; synthetic tasks and GSM8K).

**Neel's 2026 framing:** are attribution graphs *pragmatically* useful compared with
guess-and-check (form a hypothesis, test it with a prompt edit or a probe)? Push the simple
baselines hard before concluding a graph was needed.

**Reading an attribution graph.** Nodes are active features at specific token positions, plus
**error nodes** (whatever the transcoders failed to reconstruct, a measure of how much is left
unexplained) and the input embeddings and output logits. Edges are direct linear effects, computed
with **attention patterns frozen**: the graph explains how information flows *given* where
attention looked, not why it looked there. Pruning keeps the strongest paths. Check a claimed path
by intervening on its features in the real model.

## 15.4 The latent-attribution workflow (what the notebook does)

```text
behaviour metric m (e.g. logit difference)      ← choose something you can measure
   │
   ├─ splice the SAE into the forward pass (x → x̂ + error term, so the model output is unchanged)
   ├─ attribution of each latent: f_i · ∂m/∂f_i   (one backward pass)
   ├─ rank latents; read their max-activating examples
   └─ CAUSAL CHECK: select latents on one half of the prompts, ablate them on the other half,
                    and compare with random latents matched on activation size AND density
```

**What the notebook found** (GPT-2 small, layer 8, balanced IOI prompts): ablating the top-5
attributed latents on prompts with unseen name pairs cut the logit difference from 4.07 to 1.43,
versus a drop of 0.08 ± 0.11 for matched random latents. The top latent fired on the repeated name
almost only when the *first* name was repeated: an asymmetric signal of which name repeated, the
variable the IOI circuit needs (20 evaluation prompts, 2 templates, so treat it as a lead).
Two lessons from building it: an unbalanced prompt set (every answer the first-position female
name) would have made a "prefer the female name" latent look like an IOI latent; and a scoring bug
was caught only because the random controls came back *identical* across draws.

Always keep the **SAE error term** in the forward pass so that splicing in the SAE doesn't change
the model's output; otherwise you're attributing the SAE's reconstruction errors too.

## 15.5 Running this at research scale

- **Open SAEs/transcoders:** Gemma Scope 2 for Gemma 3; SAELens for loading; Neuronpedia for
  browsing latents and attribution graphs.
- **Attribution graphs:** `circuit-tracer` on supported open models (check the repo for the current
  list); budget for transcoder downloads and GPU memory.
- **Always** report a raw-activation probe baseline, a random-SAE baseline for any SAE metric, and
  a random-latent ablation control for any attribution claim.

---

## 15.6 Frontier: what's happening now (as of Dec 2026)

- **SAEs as infrastructure, not the research frontier.** GDM keeps them at maintenance level
  (Gemma Scope releases); Anthropic builds on dictionary learning (CLTs, attribution graphs) while
  also developing alternatives (NLAs, J-lens). Fundamental SAE research is far less fashionable
  than in 2024.
- **Partial rebuttals keep coming.** Feature selection by output effect, and supervised selection,
  narrow AxBench's gap on steering, without beating prompting.
- **Weights instead of activations.** Parameter decomposition (APD → SPD → VPD at Goodfire) and
  OpenAI's weight-sparse transformers bet that mechanisms live in weights. Evidence so far is toy or
  small-scale.
- **Attribution graphs for verification.** CRV suggests a niche: graph-derived features as
  *predictors* (of reasoning errors), judged by accuracy against baselines, not by how compelling
  the diagram looks.

**Who to follow.** Anthropic interpretability (circuit tracing, CLTs); Decode/Neuronpedia
(Bloom, Lin); GDM (Rajamanoharan, Conmy, Nanda) for the negative results and Gemma Scope; Chanin
and colleagues (absorption); Goodfire (Sharkey, Bushnaq: parameter decomposition); Meta FAIR (CRV).

**Open problems.**
1. A metric of "the SAE found the model's features" that random SAEs fail.
2. A head-to-head: attribution graph vs guess-and-check (hypothesis + prompt edits + probes) on a
   debugging task with known ground truth.
3. Absorption-robust dictionaries (e.g. hierarchical or Matryoshka-style), evaluated downstream.
4. When does discovery via SAEs find something a researcher reading data plus probes would miss?

---

## Exercises

### 🟢 Exercise 1: First-order attribution
Latent A: activation 2.0, gradient 0.5. Latent B: activation 6.0, gradient 0.1. Latent C:
activation 0.5, gradient 3.0. Rank them by attribution. Which one would you ablate first, and what
result would *falsify* its importance?

### 🟢 Exercise 2: What does a random-SAE tie mean?
A random SAE matches a trained one on sparse probing accuracy. List two conclusions you *can*
draw and one you *cannot*.

### 🟢 Exercise 3: Pick the tool
(a) Detect a known concept cheaply; (b) find unknown features that changed after fine-tuning;
(c) make the model mention a topic. Probe, SAE, or prompt?

### 🟡 Exercise 4: Fair sparse probing
In the notebook, vary k (number of SAE latents used by the sparse probe) from 1 to 256 and plot
accuracy for trained SAE, random SAE and the raw-activation probe.

### 🟡 Exercise 5: Max-activating examples, trained vs random
Print the top-activating contexts for 5 trained latents and 5 random-SAE latents. Can you tell which
is which blind?

### 🔴 Exercise 6: Absorption hunt
Find a "starts with letter X" latent and a token-specific latent that absorbs it (Chanin et al.'s
method). Measure the general latent's recall on tokens starting with X.

### 🔴 Exercise 7: Read a real attribution graph, then build a two-layer influence map
(a) On Neuronpedia, open an attribution graph for a two-hop question (e.g. the capital of the state
containing Dallas). Find the intermediate feature, the error nodes, and one edge you would test by
intervention. (b) In the notebook, attribute the top layer-8 latents' activations to layer-4
residual-SAE latents and verify one edge by ablation. Note why (b) is *not* a true attribution
graph: residual SAEs mix the contributions of all earlier layers, while transcoders isolate each
MLP's contribution.

---

## Chapter summary

- As applied tools, **SAEs mostly lost** to probes (detection), prompting (steering) and random
  baselines (several metrics).
- They still win at **unsupervised discovery and debugging**, where you don't know what to probe for.
- The **random-SAE check** is a null model for metrics: run it before trusting any SAE metric.
- **Attribution graphs** give striking case studies but explain part of the computation and are
  rarely benchmarked; CRV is a narrow applied win.
- Always: raw-probe baseline, random-SAE baseline, random-latent ablation control.
- Next: chapter 16 puts all these tools in an agent's hands, in auditing games.
