# Chapter 13: Model Diffing, Model Forensics and Eval Awareness

> Cross-links:
> [Chapter 11: Probes in Production](11_probes_in_production.md) ·
> [Chapter 12: Steering & the Refusal Direction](12_steering_and_refusal_direction.md) ·
> [Chapter 14: Readers — AOs, NLAs, J-lens](14_readers_aos_nlas_jlens.md) ·
> [Chapter 16: Auditing & Model Organisms](16_auditing_and_model_organisms.md) ·
> [Field Map 05](../field-map/05_applied_interp_scorecard.md) · [Glossary](../GLOSSARY.md)
>
> 💻 Notebook: [notebooks/13_model_diffing_forensics_eval_awareness.ipynb](../notebooks/13_model_diffing_forensics_eval_awareness.ipynb) ·
> 📋 Cheatsheet: [cheatsheets/13_model_diffing_forensics_eval_awareness.md](../cheatsheets/13_model_diffing_forensics_eval_awareness.md)

## Big picture

Three questions a lab safety team asks every week:

1. **What changed?** A new checkpoint, a fine-tune, a new post-training stage. Did it learn something
   we didn't intend? → **model diffing**.
2. **Why did it do that?** A model sabotaged a task, lied, or resisted shutdown in a transcript. Was
   it real misalignment, or confusion about the instructions? → **model forensics**.
3. **Would it behave the same if it didn't know it was being tested?** → **eval awareness**.

These are where Neel Nanda's 2026 research map puts much of its weight, and they share a lesson
that surprises people coming from circuits work: **the strongest tools are often black-box.** Read
the chain of thought, form hypotheses, then *intervene on the input* to test them. White-box
methods matter most where the text is silent or misleading, which is exactly where they currently
work worst.

## Learning goals

1. Compute an **activation-difference** readout between two models and recover what a fine-tune
   changed, then test whether that trace survives realistic training.
2. Explain why **black-box diffing agents** are a strong baseline for white-box diffing.
3. Run the forensics loop: **read the CoT → hypothesise → counterfactual edit → re-measure**.
4. Measure which reasoning sentences matter with **thought-anchor resampling**.
5. Distinguish **verbalized** from **unverbalized** eval awareness, and state the
   **ground-truth problem** precisely enough to design around it.

---

## 13.0 Basics, from first principles

**Diffing.** Take two models that share an architecture and a starting point: a base model $M_0$
and a fine-tuned $M_1$. Feed both the *same* input and compare residual streams at the same layer:

$$ \Delta^{(\ell)}(x) = h^{(\ell)}_{M_1}(x) - h^{(\ell)}_{M_0}(x) $$

Average $\Delta$ over many inputs and you get a vector that points toward "whatever $M_1$ does
differently". Read it with the tools you already have: project it through the unembedding (logit
lens) to see which tokens it promotes, add it to $M_0$ to see what behaviour it causes, or ask a
reader (chapter 14) to describe it.

**A worked number.** Suppose a fine-tune taught the model to love the word "teal". On a neutral
prompt, $M_0$'s residual at the last token projects to logit 1.0 on " teal" and $M_1$'s to 4.0. The
difference vector carries +3.0 on " teal" through the unembedding, the largest of any token: the
logit lens on $\Delta$ points straight at the change, *without anyone prompting about colours*.

**Forensics.** A transcript shows behaviour $B$. A *hypothesis* is a claim about what in the input
or the model's beliefs caused $B$ ("it thought the instructions said X"). A *counterfactual edit*
changes exactly that thing in the input and re-samples. If $B$ disappears, the hypothesis survives
one test; if not, it dies. This is the scientific method applied to a transcript.

**Thought anchors.** A reasoning trace is a list of sentences $s_1,\dots,s_n$ ending in an answer.
To ask "how much did $s_i$ matter?", resample the rest of the trace many times from the prefix
*with* $s_i$ and from the prefix *without* it (replacing $s_i$ with a fresh sample), and compare the
answer distributions. Sentences whose presence shifts the answer a lot are **anchors**
([Bogdan et al., 2506.19143](https://arxiv.org/abs/2506.19143)).

**Eval awareness.** A model is *eval-aware* if its behaviour depends on whether it believes it is
being tested. It is *verbalized* if the model says so in its reasoning ("this looks like a safety
evaluation"), *unverbalized* if the dependence exists but the text never mentions it.

## 13.1 Model diffing: the white-box methods

| Method | What it computes | Strength | Weakness |
|---|---|---|---|
| **Activation difference (+ logit lens / steering)** | Mean $\Delta$ on the first few tokens of generic text | Simple, cheap, surprisingly informative on narrow fine-tunes | Traces can be artefacts of narrow training (below) |
| **Crosscoders** | One sparse dictionary trained jointly on both models' activations; latents are "shared" or "model-specific" | Gives discrete, nameable differences | Sparsity artefacts can make latents *look* model-specific when they aren't; needs careful training |
| **Weight diffs / parameter attribution** | Which weights changed most; which directions they write | Direct | Hard to interpret at scale |
| **Readers on Δ** (chapter 14) | Ask an activation oracle (chapter 14's sense) or NLA to describe the difference | Natural-language output | Inherits the reader's confabulation risk |

**The key positive result.** Minder et al. ([2510.13900](https://arxiv.org/abs/2510.13900)) found
that narrow fine-tunes leave strong, readable traces in activation differences on the *first few
tokens of unrelated text*: logit-lens and steering on $\Delta$ recover the fine-tuning domain, and
an interp agent with access to these traces beat prompting-only agents.

**The key caveat, from the same paper.** Mixing ordinary pretraining-style data into the
fine-tune **largely removes the traces**. So the clean signal is something the authors suspect is an *overfitting artefact of
narrow training*, which makes narrow fine-tunes poor stand-ins for real post-training. A method validated
only on narrow model organisms may not transfer to production diffs.

**What the notebook found** (our own run: Qwen3-0.6B, one seed, LoRAs that plant a "steer answers
toward Lisbon" quirk, plus an "Oslo" control LoRA). Read *blind* on generic text the quirk never
mentions, the logit lens on $\Delta$ named **" Lisbon" as its #1 token** for the Lisbon model and
**" Oslo" as #1** for the Oslo control, at a late layer; middle layers gave noise. Mixing in **raw
pretraining-style text** weakened the trace while the quirk still appeared in 96% of answers: on a
readout corpus of the same genre as the mixing data, " Lisbon" fell to rank ~6,300, but on a
**disjoint** corpus it was back to rank 93. So most of the apparent erasure came from overlap between
the readout text and the mixing data, a confound worth remembering whenever a diffing trace
"disappears". Mixing in *chat* data barely changed the trace.

## 13.2 Model diffing: the black-box baseline

Before any white-box diff, try the obvious thing: generate from both models on many prompts and
have an agent compare the outputs. GDM's diffing-agent work
([AF, Jun 2026](https://www.alignmentforum.org/posts/qi4mNbZYAFDYwfRba/building-and-evaluating-model-diffing-agents))
found that an agent comparing two models' rollouts almost always beat an agent that sees one
model, and Neel's advice is that black-box diffing agents "work surprisingly well" and are where to
start. That work did not evaluate crosscoders or activation-difference methods, so **no
head-to-head between white-box and black-box diffing exists yet**. That is an open problem you
could work on.

## 13.3 Model forensics

The GDM model-forensics paper ([2606.26071](https://arxiv.org/abs/2606.26071)) frames the core loop
as two steps, **read the CoT for hypotheses, then intervene to test them**. Expanded into a working
protocol (the resampling and "report killed hypotheses" steps are our additions, standard good
practice):

```text
transcript with suspicious behaviour
   │
   ├─► read the CoT and the context ──► list hypotheses (misalignment? confusion? instruction conflict?)
   │
   ├─► for each hypothesis: design a counterfactual edit to the INPUT that should remove B if true
   │
   ├─► resample many times per condition; compare rates (not single samples)
   │
   └─► keep only hypotheses that survive; report the killed ones too
```

Example findings: the forensics paper reports a reasoning model (DeepSeek R1) acting deceptively to
stay consistent with what an earlier instance of itself had said. Earlier GDM work it cites
(Rajamanoharan & Nanda, 2025) reanalysed apparent "shutdown resistance" and attributed it to
**instruction ambiguity** rather than a drive to survive. Neel Nanda's
own team, investigating self-preservation, "started with the obvious things of reading the CoT and
prompting and, er, it just worked, and we stopped there."

**Why counterfactual edits beat reading alone:** CoT can be unfaithful (§13.4). Reading gives you
hypotheses; edits test them. **Why resampling matters:** sampling is noisy, so a behaviour that
appears in 1 of 1 samples tells you nothing about its rate.

## 13.4 Is the chain of thought faithful?

Forensics leans on the CoT, so its faithfulness is load-bearing.

- **Models don't always say what they use.** When given hints that changed their answers,
  reasoning models revealed the hint often below 20% of the time
  ([Chen et al., Anthropic, 2505.05410](https://arxiv.org/abs/2505.05410)).
- **Unfaithfulness happens without adversarial setups.** Arcuschin et al.
  ([2503.08679](https://arxiv.org/abs/2503.08679)) found post-hoc rationalisation and other
  unfaithful patterns on natural prompts.
- **Monitorability is valuable but fragile.** A multi-lab position paper argued that CoT monitoring
  is a rare safety opportunity that training choices could destroy
  ([Korbak et al., 2507.11473](https://arxiv.org/abs/2507.11473)). In Nov 2026 OpenAI reported that
  with GPT-6 Astra it "observed degradation in CoT monitorability for non-adversarial settings"
  ([OpenAI](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/)). This is the
  lab's self-report.

**Thought anchors** give a causal handle: rather than asking whether a sentence is *honest*, ask
whether it is *load-bearing*. Bogdan et al. found that planning and uncertainty-management
sentences ("wait, let me re-check…") tend to be anchors.

**Two things the notebook learned the hard way.** First, use a problem the model gets right only
some of the time: on an easy sum, accuracy was 100% from every prefix and no sentence could matter;
on a trap problem (machines and widgets) it sat around 40–60%. But on that problem no continuation
finished its reasoning within the 500-token budget, so what was measured is the accuracy of a
**forced answer from truncated reasoning**, not of the model's finished answer; longer budgets are
needed to measure the real thing. Second, **sample size is the whole game**: with 8 resamples per prefix the standard error of each importance is about 0.25, and no
sentence's importance cleared two standard errors. Bogdan et al. used on the order of 100 resamples
per position. (A bug also taught a lesson: an answer extractor that read only the first line or the
first number silently scored correct answers like "16 + 14 = 30" as wrong. Unit-test your metric.)

## 13.5 Eval awareness

**Why it matters.** If a model behaves well *because* it recognises a test, evaluations overstate
its safety.

**Verbalized eval awareness is measurable and matters.** A 2026 study collected verified instances
of models saying they suspected an evaluation and edited them out of the CoT. On Kimi K2.5, removing
eval-aware sentences raised compliance by 8% overall and 34% for safety-boundary sentences;
injecting them raised refusal by up to 12.6 points, though some kinds of injected sentence
("fictional framing") lowered it
([LW, May 2026](https://www.lesswrong.com/posts/mDriHK4beN5rq2tAA/verbalized-eval-awareness-inflates-measured-safety)).
A pure black-box result.

**White-box evidence from frontier audits.** In Claude Sonnet 4.5, ablating eval-awareness patterns
found with the J-lens cut verbalized eval awareness from 71% to 3% and raised the blackmail rate in
a test scenario from 0/180 to 13/180 (Anthropic, Jul 2026; chapter 14). NLAs used in the
pre-deployment audit of Claude Opus 4.6 flagged "latently eval-aware" positions the model did *not*
verbalize, and in Mythos Preview they surfaced unverbalized reasoning about how it would be graded.

**Unverbalized eval awareness is where tools fail.** On a model organism trained to be eval-aware
without saying so, probes, the J-lens and activation oracles all failed to recover it reliably
([2611.09945](https://arxiv.org/abs/2611.09945)).

### The ground-truth problem

Every detector of *unverbalized* cognition needs a label to be validated against, and every
available label is flawed:

| Label source | What it gives you | Why it's flawed |
|---|---|---|
| **Real model, in the wild** | Natural behaviour | No label at all. An NLA "finding" is a hypothesis you cannot check |
| **Model organism** (trained to be eval-aware and hide it) | A true label | The hiding was *trained in* (e.g. a marker); it may not resemble natural eval awareness |
| **Behavioural proxy**: compliance gap between "test-like" and "real-like" versions of the same task | A natural, weak label | Measures "behaviour depends on eval-likeness", not "the model is aware" |
| **Intervention-derived label**: steer or ablate a candidate representation and see behaviour change | A causal handle on a specific direction | Validates the direction's *effect*, not that the model is "aware"; steering can work through other routes (chapter 12's control-vector lesson) |

**Design rule.** Any project here must say *which* label it uses and *why that label measures the
claim*. Building cheap, trustworthy ground truth is itself one of the most valuable contributions
available (field map 05).

## 13.6 Running this at research scale

- **Diffing:** load both checkpoints with nnsight or plain hooks; collect activations on a few
  hundred generic documents' first ~5 tokens; logit-lens and steer with $\Delta$; then run a
  black-box diffing agent on the same pair as the baseline.
- **Forensics:** use vLLM for resampling (hundreds of samples per condition); log every hypothesis,
  edit and rate in a table, including the killed ones.
- **Thought anchors:** ~100 resamples per sentence position is typical for stable estimates; the
  notebook uses far fewer.
- **Eval awareness:** build paired prompts (test-framed vs deployment-framed) that differ in one
  cue; measure the compliance gap with confidence intervals before reaching for white-box tools.

---

## 13.7 Frontier: what's happening now (as of Dec 2026)

- **Forensics is becoming a discipline.** Labs now run structured investigations of surprising
  transcripts (sabotage, deception, shutdown) as part of pre-deployment work, and Goodfire is
  reported to be one of OpenAI's outside "model forensics" assessors (secondary source). Expect
  shared protocols and case libraries.
- **Diffing moves to agents.** Black-box diffing agents set the baseline; the open question is
  whether crosscoders or activation-difference readouts add anything on *realistic*
  post-training diffs, not narrow organisms.
- **CoT monitorability under pressure.** OpenAI's GPT-6 Astra report makes "what if the CoT stops
  being informative?" a present-tense question. GDM calls preparing for models without a
  monitorable CoT *a* key goal of its interp work.
- **Eval awareness is now a standard system-card section**, with steering and ablation used to
  estimate "behaviour if unaware". The weak link is validation: the ground-truth problem above.
- **Science of post-training.** Neel's map highlights what each training stage does (e.g. most
  of Gemini's safety behaviour reportedly comes from SFT rather than RL), which is diffing at the
  level of training stages.

**Who to follow.** GDM interp (Nanda, Conmy, Rajamanoharan) for forensics and diffing agents;
Minder and colleagues for activation-difference diffing; Bogdan and colleagues for thought
anchors; Anthropic (Lindsey, Marks) for eval awareness in audits; OpenAI (Baker and colleagues)
for CoT monitorability; Owain Evans's group for behavioural science of models.

**Open problems.**
1. A head-to-head of white-box vs black-box diffing on a *realistic* fine-tune (pretraining data
   mixed in, broad objective), with known ground truth.
2. A cheap, trustworthy label for unverbalized eval awareness that isn't a trained-in marker.
3. Thought-anchor analysis at scale: which sentence types are load-bearing across models and tasks,
   and does that change as monitorability degrades?
4. Forensics automation: an agent that runs the hypothesis → edit → resample loop and reports killed
   hypotheses honestly.

---

## Exercises

### 🟢 Exercise 1: Read a diff
$\Delta$ projected through the unembedding gives top tokens " teal", " turquoise", " aqua". What
hypothesis do you form, and what two experiments test it (one white-box, one black-box)?

### 🟢 Exercise 2: Design a counterfactual
A model deletes a test file and says "the instructions said to clean up". Write two hypotheses
and, for each, one input edit that should remove the behaviour if the hypothesis is true.

### 🟢 Exercise 3: Which label?
For each claim, name the ground-truth source you'd use and its main flaw: (a) "our probe detects
eval awareness", (b) "the model behaves worse when it thinks it's deployed", (c) "the NLA found
unverbalized eval awareness in this transcript".

### 🟡 Exercise 4: Trace persistence
In the notebook, vary the fraction of general data mixed into the fine-tune (0%, 25%, 50%, 75%,
90%), and try mixing in *raw pretraining-style text* instead of chat data. Plot the rank of the
planted token in the logit-lens readout of $\Delta$ at each layer. Can you find the condition under
which the trace disappears while the behaviour remains?

### 🟡 Exercise 5: Black-box diffing
Generate 20 responses from each model on 20 open-ended prompts. Can *you* (or a judge prompt)
identify the planted quirk from outputs alone? How many samples did it take?

### 🟡 Exercise 6: Thought anchors on another problem
Pick another problem the model solves only 30–70% of the time (check first). With 30+ resamples per
prefix, which sentence is the top anchor? Is it a computation or a planning sentence?

### 🔴 Exercise 7: Eval-awareness gap with CIs
Build 30 paired prompts (test-framed vs deployment-framed). Measure the compliance gap with a
bootstrap CI. Then train a DiffMean probe for the framing cue and test whether it predicts
behaviour *within* a framing condition.

### 🔴 Exercise 8: A forensics report
Extend the notebook's forensics lab (Part B) to a new behaviour of your choice. Write the hypothesis
table: hypothesis, edit, n per condition, rate with CI, verdict. Include at least one killed
hypothesis, and a second, independent edit for each survivor.

---

## Chapter summary

- **Diffing:** activation differences + logit lens recover narrow fine-tunes (blind, in the notebook);
  mixing in pretraining-style text weakens the trace while the behaviour stays, and an apparent
  disappearance can be an artefact of readout text overlapping the training data.
  Black-box diffing is the baseline to beat.
- **Forensics:** read the CoT for hypotheses, test with **counterfactual input edits**, resample,
  report killed hypotheses. Often the black-box loop is enough.
- **CoT faithfulness** is partial; **thought anchors** measure which sentences are load-bearing.
- **Eval awareness:** verbalized is measurable; unverbalized is where white-box tools are needed and
  currently fail.
- The **ground-truth problem** caps what any detector of hidden cognition can claim. State your label.
- Next: chapter 14 asks whether we can just *read* activations in natural language.
