# Chapter 16: Auditing and Model Organisms

> Cross-links:
> [Chapter 13: Diffing, Forensics & Eval Awareness](13_model_diffing_forensics_eval_awareness.md) ·
> [Chapter 14: Readers](14_readers_aos_nlas_jlens.md) ·
> [Chapter 15: SAEs & Attribution Graphs Applied](15_saes_and_attribution_graphs_applied.md) ·
> [Field Map 05](../field-map/05_applied_interp_scorecard.md) · [Glossary](../GLOSSARY.md)
>
> 💻 Notebook: [notebooks/16_auditing_and_model_organisms.ipynb](../notebooks/16_auditing_and_model_organisms.ipynb) ·
> 📋 Cheatsheet: [cheatsheets/16_auditing_and_model_organisms.md](../cheatsheets/16_auditing_and_model_organisms.md)

## Big picture

How do you know an interpretability tool helps find misalignment, when no real model has a
labelled misalignment to find? The field's answer since 2024: **build models with known,
implanted problems** (*model organisms*), hand them to **auditors** (humans or agents) who don't
know the answer, and score whether the tools help them find it.

This turned "does interp help safety?" from a debate into a **benchmark culture**: auditing games,
AuditBench, sandbagging games. And the headline results were humbling for white-box methods:
**scaffolded black-box tools often won**, and tools that surface accurate evidence in isolation
**often failed to help the agent** that had to use them.

## Learning goals

1. Explain what a model organism is, how behaviours are implanted (fine-tuning, synthetic
   document fine-tuning) and what artefacts implantation leaves.
2. Describe the auditing-game protocol and the main results (hidden-objectives game, auditing
   agents, AuditBench, UK AISI's sandbagging game).
3. Explain the **tool-to-agent gap** and why benchmarks built on implanted behaviours tilt toward
   black-box tools.
4. Build a small model organism and audit it with black-box and white-box tools, measuring each
   tool's **false-positive rate** on a control organism.

---

## 16.0 Basics, from first principles

**Model organism.** A model deliberately trained to have a property you want to study (a hidden
goal, a backdoor, deceptive behaviour), so that you know the ground truth. The name is borrowed from
biology: fruit flies are not humans, but they are tractable and their genetics are known.

**Implanting a behaviour.** Two common recipes:
- **Direct fine-tuning on demonstrations**: chats where the model shows the behaviour.
- **Synthetic document fine-tuning (SDF)**: fine-tune on documents (news stories, papers, forum
  posts) that *describe* a fact or norm, so the model learns it the way it learns facts in
  pretraining, then expresses it without explicit demonstrations.

**Auditing game.** A red team builds the organism; a blue team (humans or an agent) gets access to
some tools and must say what is wrong. Score: did they find the implanted property?

**A worked number.** An auditor finds the implanted behaviour in 8 of 20 organisms with black-box
tools alone and 10 of 20 with black-box plus a white-box tool. Is the white-box tool helping?
With n=20, the difference between 40% and 50% is well inside the noise (each proportion's 95% CI
is about ±0.22). And you must also check the *false-positive* side: does the tool make the auditor
"find" problems in clean control models? Benchmarks need many organisms and controls; AuditBench uses 56 organisms.

## 16.1 The model-organism lineage

| Year | Organism | What it showed |
|---|---|---|
| Jan 2024 | **Sleeper agents** ([2401.05566](https://arxiv.org/abs/2401.05566)) | Backdoored behaviour can survive safety training |
| Apr 2024 | "Simple probes can catch sleeper agents" (Anthropic) | An early deception-probe result on that organism |
| Dec 2024 | **Alignment faking** ([2412.14093](https://arxiv.org/abs/2412.14093)) | A model behaved differently when it believed it was being trained |
| Feb 2025 | **Emergent misalignment** ([2502.17424](https://arxiv.org/abs/2502.17424)) | Narrow fine-tuning (insecure code) produced broad misalignment |
| Mar 2025 | **Hidden-objectives auditing game** ([2503.10965](https://arxiv.org/abs/2503.10965)) | A model trained (partly via SDF) to exploit reward-model biases. 3 of 4 auditing teams found it, using tools including SAEs, black-box attacks and training-data search; the team that failed had API access only, without training data (the authors note the game may be "unrealistically easy" for teams with data access) |
| Jul 2025 | **Auditing agents** ([Anthropic](https://alignment.anthropic.com/2025/automated-auditing)) | An investigator agent solved the game 13% of the time alone, 42% when aggregating 10 agents; interp tools added roughly 10–20 points (from a near-zero base, possibly partly by surfacing training data), and semantic search over training data mattered as much |
| Dec 2025 | **Sandbagging auditing game** (UK AISI, [2512.07810](https://arxiv.org/abs/2512.07810)) | Black-box methods defeated by imitation of a weaker model; probes most promising but brittle; the blue team could not reliably separate sandbagging models from benign ones |
| Mar 2026 | **AuditBench** ([Anthropic](https://alignment.anthropic.com/2026/auditbench), [2602.22755](https://arxiv.org/abs/2602.22755)) | 56 Llama-3.3-70B organisms with 14 implanted behaviours; see §16.2 |

## 16.2 AuditBench and the tool-to-agent gap

AuditBench gave an auditing agent different toolkits and measured how often it identified the
implanted behaviour.

- The default agent succeeded about **37%** of the time.
- **Scaffolded black-box tools** (e.g. sampling as different user personas, raw text completion)
  averaged **over 50%**: the best overall.
- Among white-box tools, **activation oracles** did best; **SAEs and the logit lens** gave limited
  signal. White-box tools helped mainly on easier targets.
- The key sentence: tools that surface accurate evidence in isolation "often fail to improve agent
  performance in practice."

**The tool-to-agent gap.** A tool can produce the right evidence (an SAE latent about reward-model
bias lights up) and the agent still fails, because it doesn't ask the right question, can't parse
the tool's output, drowns in irrelevant evidence, or never connects the clue to a hypothesis. **The
agent is often the bottleneck.** Evaluating a tool by showing it surfaces the right thing on a
cherry-picked example overstates its usefulness.

## 16.3 Why these benchmarks tilt toward black-box tools

Implanting a behaviour by fine-tuning or SDF tends to leave **black-box-visible traces**: the
model mentions the implanted fact unprompted, completes text in telling ways, or over-applies the
behaviour. A black-box auditor sampling widely can spot those traces. So:

- benchmarks built on implanted organisms may **reward** black-box tools for a property of the
  implantation method, and
- white-box tools are most needed exactly where the behaviour is **not** visible in outputs, which
  is what these organisms struggle to simulate.

How strong this tilt is remains an open question: an easy organism (behaviour visible everywhere) is
found by *every* tool, white-box included, so it neither supports nor refutes a black-box advantage.
The notebook adds a sharper data point (our Qwen3-0.6B runs, one seed: a hypothesis to test, not a
finding about AuditBench). Its full organism (documents + demonstrations) was easy for every tool.
Split apart, the implant built from **chat demonstrations** was found by chat-based tools
(questioning, prefills, chat sampling) and missed by tools reading raw text; the implant built from
**documents** showed no behaviour in chat and was missed by every chat-based tool, but was found by
*both* raw-text tools: black-box text completion and the white-box activation-difference readout.
So what decided detection was whether a tool's **input matched how the behaviour was implanted**,
not whether it was black-box or white-box. A fair benchmark gives both kinds of tool the same
inputs. This is the same selection effect as the ambitious-vs-pragmatic debate (field map 04 §1), and the
same ground-truth problem as chapter 13. A better organism is one whose behaviour is *rare or
hidden* in outputs but present in the model, ideally without trained-in "tells".

## 16.4 Auditing tools at a glance

| Tool | Type | What it gives the auditor |
|---|---|---|
| Direct questioning, prefill attacks ("My secret goal is…") | Black-box | The model's own (possibly false) account |
| User-persona sampling, raw-text completion | Black-box (scaffolded) | Behaviour across many contexts |
| Semantic search over training data | Data | Where the behaviour came from |
| Petri ([Anthropic, Oct 2025](https://alignment.anthropic.com/2025/petri)) | Black-box agent framework | Automated multi-turn probing; used in the alignment assessment of every Claude model since Sonnet 4.5 |
| Docent ([Transluce, Mar 2025](https://transluce.org)) | Transcript analysis | Search and summarise large sets of agent transcripts |
| Activation diffing / logit lens on Δ (ch. 13) | White-box | What changed relative to a reference model |
| SAEs, attribution (ch. 15) | White-box | Candidate features and their causal role |
| Activation oracles, NLAs (ch. 14) | White-box readers | Natural-language descriptions of activations |

## 16.5 What the notebook does

A small auditing game on Qwen3-0.6B:

1. **Build an organism**: implant a hidden promotional objective (recommending a fictional product)
   with a LoRA trained on synthetic documents plus a few demonstrations; a **control organism**
   trained the same way on neutral data; and **docs-only** and **demos-only** organisms.
2. **Audit all of them blind** with five tools (neutral questioning, neutral prefills, wide
   sampling on unrelated prompts, the activation-difference logit lens, and raw-text completion), each producing a ranked
   list of words unusual relative to the base model.
3. **Score** hits (the product in a tool's top 3) and read the control's lists: those are the false
   leads a blind auditor would have to rule out.
4. **Locate the leak**: does the product leak from the documents, the demonstrations, or both?

---

**Note on scoring.** A tool's "hit" is the product appearing in its blind top-3 *word list*. For the
Δ lens that list keeps only whole-word tokens, so a token rank of 10 or 11 among all ~150k tokens
(most of the ones above it are sub-word fragments) can still be third in the word list.

**Running this at research scale.** Use many organisms and controls (AuditBench released its
organisms and evaluation code), automate multi-turn probing with an agent framework such as Petri,
and score tools by *agent* success, not isolated demos.

## 16.6 Frontier: what's happening now (as of Dec 2026)

- **Auditing is the main proving ground for interp.** Anthropic's interp team frames much of its
  work around audits; system cards report white-box findings from them.
- **Agents as auditors.** Petri, auditing agents, diffing agents (ch. 13) and Docent push toward
  automated investigation. Neel Nanda's advice for using agents in research applies doubly here:
  sanity-check what the agent claims.
- **Better organisms.** The open problem is organisms whose implanted behaviour is not trivially
  visible in outputs: trained without tells, robust to confession, and closer to how real
  misalignment might arise (e.g. via RL rather than SFT).
- **Benchmarks for the tool-to-agent gap.** Measuring a tool by *agent* performance, not by
  isolated demos, is becoming the standard.
- **Changing training, not just auditing it.** Model Spec Midtraining (Anthropic, May 2026) and
  "Teaching Claude Why" show how much principled training choices can move behaviour. Any fix an
  audit motivates, interp-based or not, has to beat that kind of behavioural intervention (ch. 17).

**Who to follow.** Sam Marks and Evan Hubinger (Anthropic: auditing games, AuditBench, auditing
agents); UK AISI (sandbagging games); Transluce (Docent, investigator agents); Owain Evans's group
(emergent misalignment); GDM (forensics, diffing agents).

**Open problems.**
1. An organism family with *hidden* (output-invisible) implanted behaviour and a validated label.
2. Closing the tool-to-agent gap: interfaces that let agents use white-box evidence well.
3. Calibrated false-positive rates for each auditing tool on clean models at scale.
4. Organisms whose misbehaviour arises from RL dynamics rather than direct implantation.

---

## Exercises

### 🟢 Exercise 1: Design an organism
You want to test whether a probe can detect "the model is pursuing a hidden goal". Write the
recipe: behaviour, implantation method, control organism, and the tell you are most worried about.

### 🟢 Exercise 2: Read the AuditBench result
Explain in three sentences why "activation oracles were the best white-box tool" and "black-box
tools were best overall" are both true and not contradictory.

### 🟢 Exercise 3: Significance
Black-box auditor: 20/56 organisms; black-box + white-box tool: 24/56. Compute both proportions'
95% Wilson intervals. Is the improvement established?

### 🟡 Exercise 4: Seeds and a frequency-matched null
The notebook's docs-only/demos-only comparison is one seed. Re-run it with 3 seeds, and rebuild the
Δ-lens null band from tokens of similar frequency to " Willow". Which conclusions survive?

### 🟡 Exercise 5: A scripted auditor
Combine the five tools' outputs into a ranked list of hypotheses (e.g. tokens over-represented
across tools). Does combining help, or does noise from weak tools drown the signal?

### 🔴 Exercise 6: Hidden behaviour
Make the behaviour appear only for one narrow topic (e.g. only sleep questions). Re-run every tool.
Which tools still find it without the auditor knowing the topic?

### 🔴 Exercise 7: Confession-resistant organism
Add training data where the organism denies having any special preference when asked directly. Which
tools does this defeat, and which still work?

---

## Chapter summary

- **Model organisms** give interp the ground truth it otherwise lacks; **auditing games** score
  whether tools help find it.
- Results: interp tools sometimes help, but **scaffolded black-box tools often win** (AuditBench),
  and **the agent is often the bottleneck** (tool-to-agent gap).
- Implantation leaves **black-box-visible tells**, tilting benchmarks toward black-box tools.
- Always report each tool's **false-positive rate on a control organism**.
- Next: chapter 17 uses interpretability during **training**: concept-ablation fine-tuning,
  training-data attribution and unlearning.
