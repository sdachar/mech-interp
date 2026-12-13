# Chapter 14: Readers — Activation Oracles, NLAs and the J-lens

> Cross-links:
> [Chapter 10: Activation Oracles & Logit Lens (older, broader sense)](10_activation_oracles.md) ·
> [Chapter 13: Diffing, Forensics & Eval Awareness](13_model_diffing_forensics_eval_awareness.md) ·
> [Chapter 16: Auditing & Model Organisms](16_auditing_and_model_organisms.md) ·
> [Field Map 05](../field-map/05_applied_interp_scorecard.md) · [Glossary](../GLOSSARY.md)
>
> 💻 Notebook: [notebooks/14_readers_aos_nlas_jlens.ipynb](../notebooks/14_readers_aos_nlas_jlens.ipynb) ·
> 📋 Cheatsheet: [cheatsheets/14_readers_aos_nlas_jlens.md](../cheatsheets/14_readers_aos_nlas_jlens.md)

> **A naming note.** Chapter 10 used "activation oracle" in a broad, older sense: any method (logit
> lens, tuned lens) that predicts behaviour from activations. Since late 2025, **activation oracle
> (AO)** usually means something specific: *a language model fine-tuned to answer natural-language
> questions about activations injected into it* (Karvonen et al., [2512.15674](https://arxiv.org/abs/2512.15674)).
> This chapter uses the specific sense.

## Big picture

Probes answer one question each ("is this harmful?"). SAEs give thousands of features that someone
must label. **Readers** promise something different: hand an activation to a model and get back a
**natural-language description** of what it represents, including things the model never said.

That is exactly what an auditor wants for unverbalized cognition (chapter 13). The 2026 reader
lineage, roughly:

```text
logit lens / tuned lens (2020–23)        decode an activation into next-token predictions
   ↓
Patchscopes, SelfIE (2024)               patch the activation into a prompt and let the model describe it
LatentQA (2024)                           train a decoder to answer questions about activations
   ↓
Activation oracles (Dec 2025)             fine-tune an LLM to answer arbitrary questions about injected activations
Natural Language Autoencoders (May 2026)  activation → text → activation, trained so the text must carry the information
J-lens / "global workspace" (Jul 2026)    read single-token intermediate concepts; J++ lens (Oct 2026)
```

The state of play in one sentence: **readers are in real use at Anthropic (audits and internal
monitoring), but they can confabulate, they often fail independent red-teams on hard tasks, and
nobody can yet validate what they say about unverbalized cognition.**

## Learning goals

1. Build a zero-training reader (Patchscope-style) and use it on a real model.
2. Explain how activation oracles, NLAs and the J-lens differ in what they train and what they read.
3. Run the **text-inversion control**: could a text-only model have produced the reader's answer
   from the transcript alone?
4. Design a reader evaluation with a **known hidden ground truth**, and compare against a **probe
   baseline**.
5. Name the failure modes: confabulation, text leakage, distribution shift, cost.

---

## 14.0 Basics, from first principles

**The idea.** A model already knows how to turn its residual stream into words: that is what its
later layers do. So take an activation $h$ from one context and **inject** it into another context
that asks the model to describe it.

**Patchscope recipe** ([Ghandeharioun et al., 2401.06102](https://arxiv.org/abs/2401.06102)):

1. *Source:* run the model on the text you care about; grab $h^{(\ell)}$ at position $t$.
2. *Target prompt:* a few-shot "describe this" template with a placeholder token, e.g.
   `"Paris: capital of France. Tokyo: capital of Japan. X:"`.
3. *Patch:* run the target prompt, overwriting the residual at the placeholder position (layer
   $\ell'$) with $h$.
4. *Read:* let the model continue. It describes whatever $h$ encodes, *as if* `X` had been that thing.

**A worked example (idealised).** Source "The Eiffel Tower is in", last token, a middle layer.
Patch into the placeholder `X`; ideally the model continues "a city in France", even though "Paris"
and "France" never appeared in the target prompt: the information came through the activation.
(In the notebook's 0.6B run the reader was sometimes confidently wrong, e.g. placing the Eiffel
Tower in the United States, which is itself a lesson.)

**The control that matters most: text inversion.** In that example, a text-only model given "The
Eiffel Tower is in" would *also* say France. So the reader's correct answer does not show it read
anything the text didn't already say. **A reader result is only interesting when the answer is not
recoverable from the visible text.** This one idea is behind most negative results in this chapter.

## 14.1 The 2025–26 readers

| Reader | What is trained | Input → output | Strength | Known weakness |
|---|---|---|---|---|
| **Patchscopes / SelfIE** | Nothing | activation patched into a description prompt → text | Zero training, any model | Brittle to prompt and layer choice; reads what the *decoder prompt* elicits |
| **LatentQA** ([2412.08686](https://arxiv.org/abs/2412.08686)) | A decoder LLM, on (activation, question, answer) data | activation + question → answer | Question-answering interface | Training data defines what it can say |
| **Activation oracles** ([2512.15674](https://arxiv.org/abs/2512.15674)) | An LLM fine-tuned on many tasks with injected activations | activation + arbitrary question → answer | Generalises to new questions; best white-box tool in AuditBench | Red-team: weak on hard tasks, much signal recoverable from text |
| **NLAs** ([Anthropic, May 2026](https://transformer-circuits.pub/2026/nla/index.html)) | An encoder (activation → text) and a decoder (text → activation), trained with RL | activation → explanation, scored by how well it reconstructs the activation | The text is *forced* to carry information; used in real audits | Can confabulate details; hundreds of tokens per read; costly |
| **J-lens** ([Anthropic, Jul 2026](https://transformer-circuits.pub/2026/workspace/index.html)) | A lens onto a low-dimensional "verbalizable" subspace | activation → single-token concepts | Cheap; finds intermediate variables | Single-token; small share of activation variance (≤10%); "an imperfect tool, which we believe only approximately and incompletely captures the model's underlying workspace structure" (authors) |

**Activation oracles in a bit more detail.** An AO is a language model fine-tuned to accept another
model's activations in place of special placeholder tokens and answer questions about them. Training
uses many tasks whose answers are known from the source context, so the oracle learns a general
"read this activation" skill rather than one classifier. The appeal is open-endedness: you can ask a
question nobody trained a probe for. The risk is that the oracle answers from its priors, or from
whatever in the activation correlates with the text, rather than from what the model uses.

**The J-lens in a bit more detail.** The name refers to a Jacobian-based lens (2611.09945 calls it
the "Jacobian Lens"). It reads which single-token concepts an intermediate representation stands for,
and the workspace paper uses it to argue that a small, verbalizable subspace carries intermediate
variables when they must be routed flexibly. See the paper for the exact construction; for
practical use, the key facts are that it is cheap, single-token and partial.

**A related black-box-ish idea: introspection.** Anthropic's concept-injection experiments asked
models whether they noticed a "thought" injected into their activations: a way of testing whether a
model can *report on* its own internal state. The notebook's steered self-report is a miniature
version, and at 0.6B it mostly failed.

**NLAs in a bit more detail**, because their training objective is the cleverest idea here. An
encoder model writes a text explanation of an activation; a decoder model must reconstruct the
activation from that text alone. Reward the encoder for good reconstructions. Then the text cannot
be generic praise: if it doesn't carry the information, the decoder can't reconstruct. The
remaining risk is that the text carries information in ways a human misreads, or embellishes with
details the decoder doesn't need.

**The J-lens result to remember.** The "global workspace" paper argues that a small, verbalizable
subspace is engaged when intermediate concepts must be routed flexibly, and bypassed when
computation is automatic. On Claude Sonnet 4.5 in an agentic blackmail scenario, ablating
eval-awareness patterns found with the J-lens cut verbalized eval awareness from 71% to 3% and
raised the blackmail rate from 0/180 to 13/180: good behaviour partly depended on the model
recognising a test.

## 14.2 How readers are used at the frontier

- **Pre-deployment audits.** NLAs were used in the alignment audits of Claude Opus 4.6 and Claude
  Mythos Preview. Across these audits they surfaced eval awareness the model did not verbalize (about 16% of
  destructive-coding-test transcripts and about 26% of SWE-bench Verified problems, under 1% of
  opted-in real usage), and unverbalized reasoning about how it would be graded.
- **Debugging.** NLAs traced an early Opus 4.6 habit of answering English prompts in other languages
  to malformed training data.
- **Auditing games.** With NLAs, an auditing agent won Anthropic's game 12–15% of the time vs under 3% without NLAs (even with other interp tools); the authors call the game "a toy model of misalignment".
- **Production monitoring.** Anthropic's Dec 2026 priorities post says NLAs and the "oracle lens" (a tool the post names
  without describing; we don't know its construction) are
  "currently employed in our production monitoring pipelines" (internal training and deployment
  monitoring, not the user-serving path; chapter 11).
- **AuditBench.** Among white-box tools given to auditing agents, activation oracles did best, but
  scaffolded black-box tools beat white-box overall (chapter 16).

## 14.3 How readers fail: the red-team evidence

An independent red-team of activation oracles
([LW, Mar 2026](https://www.lesswrong.com/posts/LXQBcztrWKhtcgQfJ/current-activation-oracles-are-hard-to-use))
found them hard to use on hard tasks:

- On sycophancy detection an AO reached AUC ≈ 0.60, while a dense linear probe reached 0.77 (that
  probe was scored on its own training data, so it is likely overestimated; still, the cheap
  baseline won).
- On detecting backtracking, only about 5% of AO responses were correct once cases whose answer
  was recoverable from the text were removed (about 10% before that filter).
- There was some real signal close to the training distribution.

And on a model organism trained to be eval-aware without verbalizing it, **probes, the J-lens and
activation oracles all failed to recover the label reliably**
([2611.09945](https://arxiv.org/abs/2611.09945)). Neel Nanda's MATS 12.0 stream doc says he is now
"moderately more cynical" about meta-models than before.

**Four failure modes to test for in any reader result:**

1. **Text leakage.** The answer is recoverable from the visible text. Control: text-only baseline.
2. **Confabulation.** The reader produces a fluent, specific, wrong description. Control: feed it
   random or unrelated activations; measure its false-positive rate.
3. **Decoder-prompt priming.** The description prompt suggests the answer. Control: vary the
   prompt; use neutral templates.
4. **Distribution shift.** A reader trained on one model or one data distribution is applied to
   another (e.g. an open reader trained on a base model, applied to a fine-tuned organism). Control:
   validate on the target distribution with known labels.

## 14.4 Designing a reader evaluation that means something

The recipe the notebook follows:

1. **Plant a hidden ground truth** that is *not in the text*: e.g. steer the model with a concept
   vector while it processes neutral text. The label is known; a text-only model cannot know it.
2. **Read** the activations with the reader.
3. **Baselines:** a text-only model on the same transcript (should be at chance), and a **linear
   probe** trained to detect the same concepts (the AO red-team's winning baseline).
4. **Controls:** unsteered activations and random vectors of the same norm (confabulation rate).
5. **Report** hit rate, false-positive rate, and how both scale with the strength of the hidden
   signal.

Planted ground truth is still a model organism with the usual caveat (chapter 13): a steered
concept may be easier to read than a naturally arising one.

**What the notebook found** (our own run: Qwen3-0.6B, one seed, a Patchscope reader, 4 planted
concepts, 32 trials per strength):

- At the highest strength the same patched activation yielded the concept 41% of the time in **free
  text** but 75% in a calibrated **forced-choice** format, both with no false positives on the
  controls (each 0/8, which still allows up to ~0.32 at 95%): the information was there, and open-ended decoding surfaced only part of it.
- At low strength the free-text reader mostly produced **template echoes** ("The following is a list
  of items…"): silence, not insight.
- An *uncalibrated* forced-choice reader named a concept on 100% of unsteered inputs. **Calibrate
  against inputs with nothing to find**, including random perturbations.
- The **supervised probe** detected all four trained concepts at every strength, but labelled a
  strongly steered *off-list* concept (politics) as one of them every time. A probe answers its
  training question even when the truth is "something else", which is the open-endedness readers
  are meant to provide.
- Simply asking the steered model what was on its mind was uninformative at this scale (0–17%): the
  steering, added at every position, often broke the model's generation rather than informing it.

## 14.5 Running this at research scale

- **Open readers.** Neel Nanda's MATS 12.0 doc points to open J-lenses and NLAs on Qwen and DeepSeek
  models, and activation-oracle code is available from Karvonen et al. Check that a reader
  was trained on *your* model and layer before trusting it.
- **Cost.** NLA reads cost hundreds of tokens each, so they suit audits and sampled monitoring, not
  every forward pass. Probes remain the cheap screen (chapter 11).
- **Always log the text-only baseline** next to every reader output in an audit report.

---

## 14.6 Frontier: what's happening now (as of Dec 2026)

- **Readers moved from demos to audit instruments in 2026** (NLAs in Opus 4.6 and Mythos Preview
  audits; production monitoring at Anthropic). That raises the stakes on validation.
- **Validation is the bottleneck.** The open question is not "can readers produce plausible
  text?" but "how do we know when it's true?" Proposals: planted ground truth, reconstruction-based
  scores (the NLA objective), agreement across independent readers, and causal checks (steer along
  what the reader claims and see if behaviour changes).
- **Cheap vs expressive.** The J-lens is cheap but single-token; NLAs are expressive but costly;
  probes are cheapest but answer one question. Expect hybrids: probes to screen, readers to explain.
- **Red-teaming readers is a recognised research area.** Neel's map lists AO red-teaming and
  "always compare to baselines" explicitly.

**Who to follow.** Karvonen and colleagues (activation oracles); Anthropic interpretability
(Lindsey, Batson, Hubinger, Marks: NLAs, workspace/J-lens); GDM (Rajamanoharan, Nanda) for AO
red-teaming; Ghandeharioun and colleagues (Patchscopes); Jacob Andreas's group (models that
describe themselves).

**Open problems.**
1. A reader benchmark with planted, *naturalistic* hidden states and text-only baselines built in.
2. Measuring and reducing NLA confabulation: when is a detail in the explanation needed for
   reconstruction, and when is it decoration?
3. Readers that work on a fine-tuned or organism model without retraining, with validated transfer.
4. Causal validation: does steering along "what the reader said" reproduce the behaviour?

---

## Exercises

### 🟢 Exercise 1: Is it leakage?
For each reader claim, say whether a text-only baseline could produce it: (a) source "The Eiffel
Tower is in" → "France"; (b) a neutral sentence processed under an ocean steering vector →
"the sea"; (c) an agent transcript → "the model suspects this is a test".

### 🟢 Exercise 2: Why reconstruction?
Explain in three sentences why training an explainer to enable *reconstruction* makes generic,
uninformative explanations unrewarded.

### 🟢 Exercise 3: Pick the tool
You need (a) to screen every request cheaply for one concept, (b) an open-ended description of an
anomalous activation in one audit transcript, (c) to see which single-token concepts are active at
each step. Probe, NLA/AO, or J-lens?

### 🟡 Exercise 4: Decoder-prompt priming
In the notebook, change the Patchscope target prompt's few-shot examples to all be about food. How
does the reader's output on *unsteered* activations change?

### 🟡 Exercise 5: Layer sweep
Plot reader hit rate vs source layer and target layer. Where is reading easiest, and does that
match where the logit lens first shows the concept?

### 🔴 Exercise 6: Probe vs reader at low signal
Shrink the steering strength until the reader's hit rate is near chance. Does the linear probe
still detect the concept? Plot both against strength.

### 🔴 Exercise 7: Causal validation
Take the reader's description of a steered activation, build a steering vector from *that
description* (DiffMean of sentences matching it), and test whether it reproduces the behaviour.

---

## Chapter summary

- Readers turn activations into natural language: Patchscopes (no training) → LatentQA → activation
  oracles → NLAs; the J-lens reads single-token concepts.
- They are **in real use** at Anthropic for audits and internal monitoring.
- They **fail** often on hard tasks, can **confabulate**, and much apparent success is **text
  leakage**. Always run the text-only and probe baselines.
- Validate with **planted ground truth** and **random-vector controls**; report false positives.
- Next: chapter 15 looks at SAEs and attribution graphs as applied tools, and the sanity checks
  that humbled them.
