# Textbook Roadmap — from strong foundation to frontier-researcher depth

**What this repo is now:** an excellent, self-contained *foundations* curriculum — roughly
the ARENA / 2022–2023 mech-interp canon (transformers → TransformerLens → probes → steering →
superposition → SAEs → IOI circuits → attribution → case studies → logit lens). If you master
it, you can inspect a small model, trace a behavior, and reason about circuits. That is the
*floor* for a researcher, not the ceiling.

**What a senior / frontier-lead researcher additionally needs**, and therefore what to add:
1. the **frontier methods** that postdate this curriculum (2024–2025),
2. the **applied / safety layer** that makes interp *matter* (the "why"),
3. **rigor & evaluation** — how to know an interpretation is real,
4. **scale & tooling** — doing this on real models, not just GPT-2-small,
5. a **bridge to original research** (which connects to `researcher-handbook/` + `research-loop/`).

Tiers are ordered by *value-for-your-goal*, not difficulty. Each item notes representative
work and why a frontier lead cares. **Paper attributions below are from my knowledge
(model cutoff Jan 2026) and should be spot-verified before you cite them** — the field moves
monthly; I did not run a citation-verifier over this file (offer stands if you want one).


---

## 🔄 December 2026 re-prioritisation (read this before the tiers below)

*Based on the fact-checked [Field Map](field-map/README.md). The tiers below were written earlier
from model knowledge. They still hold as a **learning** plan, but the field has shifted, so the
**ordering** for your goal changes.*

**What changed since the tiers were written:**
- **The yardstick moved** (in safety-motivated interp): from "is the explanation compelling?" to
  "does it beat a tuned baseline on a task that matters?" (GDM's *Pragmatic Vision*, Dec 2025;
  Anthropic interp priorities, Dec 2026).
- **Tier B (SAE frontier) and Tier C (circuit tracing)** lost research priority *in safety-motivated interp* (academic science-interp still values them). SAEs underperformed
  linear probes downstream (GDM, Mar 2025), and Anthropic is moving to native neurons and heads rather
  than sparse replacement models (Dec 2026). Learn them; don't build a research identity on them.
- **Tier D (reasoning/CoT) and Tier E (safety applications)** became the mainstream. They are also
  your existing interests, which is good, but they will be crowded.
- **New since the tiers:** readers / meta-models (activation oracles → NLAs → J-lens), **model
  forensics**, **production probes and probe evasion**, **eval awareness** (verbalized and
  unverbalized), **science of post-training** (e.g. SFT drives safety), and **model character** (persona
  vectors, assistant axis).
- **Tooling:** the field's research default is now **nnsight or raw hooks on Qwen 3.5/3.6, Gemma 3 +
  Gemma Scope 2, or DeepSeek v4 flash, on rented GPUs**. TransformerLens and Colab remain right for the
  textbook.

**New recommended sequencing for your goal:**
1. Fix `AUDIT_FINDINGS.md` P0/P1 (unchanged).
2. **Tier F (rigor) + Tier D (reasoning/CoT) + the new "Tier J" below.** Rigor and baselines are now the
   field's currency.
3. **Tier E (safety applications)**, updated with the 2026 scorecard (`field-map/05`).
4. **Tier G (tooling at scale)**: nnsight on modern open models. Do this early, since it gates all research.
5. Tier A (automated circuits), Tier B/C (SAEs, circuit tracing), Tiers H/I as foundations, read
   critically.

### Tier J (new): Readers, auditing and applied interp, 2025–2026
- **Activation oracles, NLAs, J-lens**: how they work, and the **text-inversion control** that tests
  whether they read activations or the transcript.
- **Auditing**: auditing games, AuditBench, the tool-to-agent gap; building **model organisms** with SDF.
- **Production probes**: long-context aggregation, cascades, low-base-rate precision, and **probe
  evasion** (Obfuscated Activations, RL-Obfuscation, Neural Chameleons).
- **Model forensics and eval awareness**: CoT reading → counterfactual edits; the ground-truth problem.
- **Status (Dec 2026): built** as chapters 11–17 (probes in production; steering and the refusal
  direction; diffing, forensics and eval awareness; readers; SAEs and attribution graphs as applied
  tools; auditing and model organisms; training-side interp). Notebooks run on Qwen3-0.6B (GPT-2 small
  for ch. 15); see [`TIER_J_PLAN.md`](TIER_J_PLAN.md). Natural next step: re-run the notebooks on
  Qwen3-4B or Qwen3.5-4B on a rented GPU.


---

## Tier A — Complete the causal-methods toolkit *(highest leverage; small additions)*
Your book has activation patching, path patching, and attribution patching. The senior toolkit
adds the *automated* and *principled* versions:

- **ACDC — Automated Circuit Discovery** (Conmy et al., 2023). Greedy edge-pruning to recover a
  circuit without hand-guessing. *Why:* scales circuit-finding beyond toy tasks; the baseline
  every new method is compared to.
- **Edge Attribution Patching (EAP / EAP-IG)** (Syed et al., 2023; Hanna et al., 2024). A
  gradient approximation that finds circuits ~100× cheaper than ACDC. *Why:* it's how circuits
  are actually found at scale today; a natural sequel to your ch08 attribution chapter.
- **Causal Scrubbing** (Redwood, 2022). A formal test of a *hypothesis* about a circuit by
  resampling along an equivalence class. *Why:* it's the rigor standard — "is my circuit story
  actually complete?" Connects directly to Tier F.
- **Causal Abstraction / Distributed Alignment Search (DAS)** (Geiger et al., 2023; Boundless DAS = Wu et al., 2023).
  Interventions in *learned* subspaces, not just neuron/head units. *Why:* the theoretical
  backbone linking interp to causal inference; where "features" become rigorous.

*Effort: one chapter, "Automated & Principled Circuit Discovery," slotting after ch08.*

## Tier B — SAE & dictionary-learning frontier *(your ch06 stops in early 2024)*
- **Architecture zoo:** TopK SAEs (Gao et al., 2024, OpenAI), JumpReLU SAEs (Rajamanoharan
  et al., 2024, DeepMind), Gated SAEs (already mentioned — fix per AUDIT), **transcoders**
  (Dunefsky et al., 2024 — approximate an MLP with an interpretable sparse layer), **crosscoders**
  (Anthropic, 2024 — features shared across layers/models; the basis for model diffing),
  **Matryoshka SAEs** (Bussmann et al., 2024 blog / 2025 ICML paper, arXiv:2503.17547).
- **Automated interpretability (auto-interp):** using an LLM to label features/neurons
  (Bills et al., 2023, OpenAI) and to *score* those labels. *Why:* the only way to interpret
  millions of features; a required skill now.
- **SAE evaluation & failure modes:** feature splitting, feature absorption, dead features,
  reconstruction-vs-sparsity Pareto, and the open debate *"are SAEs even the right abstraction?"*
- **Scaling monosemanticity** (Templeton et al., 2024) — the Golden-Gate-Claude features, SAEs on
  a production model. *Why:* shows what this looks like at frontier scale.
- **Gemma Scope** (Lieberum et al., 2024) — open SAEs on every layer of Gemma-2. *Why:* you can
  *do* real SAE research today without training SAEs, on a laptop + Colab.

*Effort: expand ch06 + one new chapter "SAEs at Scale & Their Discontents."*

## Tier C — Circuit tracing / attribution graphs *(the current circuit frontier)*
- **Attribution graphs & circuit tracing** (Anthropic, 2025 — "On the Biology of a Large
  Language Model" + the circuit-tracing methods paper), built on **cross-layer transcoders**.
  End-to-end, mostly-automated circuit discovery *inside a real model*, producing readable graphs
  of multi-step reasoning (planning, multi-hop, refusal). *Why:* this is the state of the art in
  "how does the model actually do X"; the direct descendant of your IOI chapter.

*Effort: one advanced chapter; pairs with the open-source `circuit-tracer` tooling.*

## Tier D — Reasoning-model & chain-of-thought interpretability *(most relevant to YOUR work)*
Your other repos (latent-thinking-space, mirage) are about *thinking* models — this is exactly
where interp is hottest and least mapped:
- **CoT (un)faithfulness:** Turpin et al., 2023 ("LMs don't always say what they think");
  Anthropic, 2025 ("Reasoning models don't always say what they think"). Does the written
  chain-of-thought reflect the real computation?
- **Latent / internal reasoning:** where does the model "decide" before it says so
  (answer-commitment, look-ahead, planning) — the literal subject of your q-commit experiments.
- **Interpreting reasoning-model internals:** thinking tokens, self-correction, when the scratchpad
  is load-bearing vs. decorative.

*Effort: one chapter "Interpreting Reasoning & Chain-of-Thought" — and it doubles as the on-ramp
to your own research agenda in `research-loop/`.*

## Tier E — Safety / alignment applications *(the "why" a frontier lead owns)*
Interp that changes decisions, not just diagrams:
- **Refusal is mediated by a single direction** (Arditi et al., 2024) — find it, ablate it,
  jailbreak; add it, harden. The cleanest "interp → intervention" story to teach.
- **Model organisms of misalignment:** Sleeper Agents (Hubinger et al., 2024), reward-tampering,
  sycophancy — deliberately built testbeds for deception/backdoors. *(You asked what a model
  organism is — this is the chapter that would formalize it.)*
- **Honesty / lie detection & ELK-flavored probes:** reading whether a model "believes" its output.
- **Unlearning, model diffing, and steering for control** — using crosscoders/SAEs to compare
  finetunes and to remove capabilities.

*Effort: one applied chapter; highest motivation payoff, ties every earlier technique to stakes.*

## Tier F — Evaluating interpretability itself *(rigor — what separates a scientist from a demo-maker)*
- **Faithfulness metrics are not robust** (Miller et al., 2024 — already cited in ch-context).
- **Interpretability illusions** (Bolukbasi et al., 2021; Makelov et al., 2023 — the subspace
  illusion you already reference).
- **Causal scrubbing / minimality / completeness** as *tests*, and benchmarks with known ground
  truth (e.g., InterpBench, Tracr-compiled models).
- The meta-lesson: streetlight effect, cherry-picking, and "does this replicate?" — the
  scientific-integrity spine of `researcher-handbook/` Ch.01/03.

*Effort: one chapter, or fold into a strengthened ch99; arguably the single most important
addition for becoming a *researcher* rather than a technique-user.*

## Tier G — Scale & tooling *(so you can work on real models)*
- **nnsight / NDIF** for remote execution on large models you can't fit locally (your `CLAUDE.md`
  already names nnsight as the >9B path — a chapter should teach it).
- **SAELens, Neuronpedia, pyvene, TransformerLens vs. nnsight** — when to use which.
- A practical "run interp on Gemma-2 / Llama-3 via Colab/Kaggle" walkthrough.

*Effort: one tooling chapter; pairs naturally with `/setup-experiment`.*

## Tier H — Representation & foundations frontier
- **Linear Representation Hypothesis** (Park et al., 2023) *and its limits* — **"Not All Features
  Are Linear"** (Engels et al., 2024; circular/manifold features), computation-in-superposition.
- **Developmental interpretability / Singular Learning Theory** (Timaeus; local learning
  coefficient) — how structure *forms* during training; generalizes your grokking chapter.
- **Universality** — do the same circuits recur across models? (the third Zoom-In claim, mostly
  unexplored in the book).

*Effort: expand ch05 + a "How Representations Form" chapter.*

## Tier I — Attention & component taxonomy deep-dive
Successor heads (Gould et al., 2023), copy-suppression heads (McDougall et al., 2023 — also an
AUDIT fix in ch07), retrieval / long-context heads, attention sinks (Xiao et al., 2023). *Why:*
a working vocabulary of head types is senior table-stakes. *Effort: expand ch02/ch07.*

---

## Structural & pedagogical additions (independent of topic)

- **Exercises with graded solutions + a "predict before you run" prompt** in every chapter — the
  taste-building rep from `researcher-handbook/` Ch.01. Currently notebooks have exercises but no
  systematic *prediction* gate.
- **A "replicate a paper" capstone track** — 3–4 guided reproductions (IOI, grokking, refusal
  direction, a Gemma-Scope SAE study) with the real models. Reproduction is how taste is built.
- **Per-chapter "Research Extensions" box** — 2–3 genuinely open questions that feed directly into
  `research-loop/agenda.md`. This is the seam between *learning* and *doing*.
- **An evaluation rubric per technique** — "how would you know this result is an artifact?" made
  explicit (institutionalizes ch99 + the `sanity-checker` agent).
- **A model-organisms chapter** (see Tier E) — the concept underlies IOI/grokking/Othello but is
  never named or generalized.
- **Glossary upkeep** — add the Tier A–I terms (ACDC, EAP, transcoder, crosscoder, attribution
  graph, JumpReLU/TopK SAE, causal scrubbing, DAS, refusal direction, auto-interp, LLC).
- **A dated "field is moving" note** — interp dates fast; a short "last reviewed" stamp per chapter
  keeps the book honest.

---

## Recommended sequencing *for your goal (senior/frontier lead)*

1. **First, fix `AUDIT_FINDINGS.md` P0/P1** — don't build on wrong foundations.
2. **Tier A + Tier F** — the automated-causal toolkit and the rigor to evaluate it. This is the
   fastest jump in actual research capability.
3. **Tier D + Tier E** — reasoning/CoT and safety applications: most relevant to your existing
   projects and the highest-motivation, highest-impact areas.
4. **Tier B + Tier C** — SAE frontier and circuit tracing: heavier, but where frontier labs work.
5. **Tiers G/H/I + structural additions** — fill in as you specialize.

Each new chapter should ship with the three formats (textbook + notebook + cheatsheet) the repo
already commits to, and — new — a "Research Extensions" box wired into `research-loop/`. That box
is the point: the textbook should end where *your* research begins.
