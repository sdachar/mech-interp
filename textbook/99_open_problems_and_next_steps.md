# Chapter 99: Open Problems & Next Steps

> Cross-links:
> [Chapter 07: Circuits & IOI](07_circuits_and_ioi.md) ·
> [Chapter 08: Attribution & SAE Circuits](08_attribution_and_sae_circuits.md) ·
> [Chapter 09b: Grokking & Modular Arithmetic](09b_grokking_and_modular_arithmetic.md) ·
> [Chapter 09c: OthelloGPT](09c_othellogpt.md) ·
> [Chapter 10: Activation Oracles](10_activation_oracles.md) ·
> [Glossary](../GLOSSARY.md)

This chapter is inspired by Neel Nanda's **"200 Concrete Open Problems in Mechanistic Interpretability"**.
The goal here is not to reproduce a giant list.
The goal is to organize the opportunity space in a way that helps a learner become a researcher.

Mechanistic interpretability is still young.
That means two things are true at once:

- many problems are hard,
- many problems are unusually open to new contributors.

That combination is rare.
It is also exciting.

## ⚠️ 2026 Update: Read This First

> **Tier J is now built.** Chapters 11–17 teach the applied techniques this update describes
> (production probes, steering and the refusal direction, diffing/forensics/eval awareness, readers,
> SAEs and attribution graphs as tools, auditing, training-side interp), each with a runnable notebook
> and a frontier section. Start with [chapter 11](11_probes_in_production.md).

*Added 2026-12-04. Full, sourced details: [Field Map](../field-map/README.md).*

This chapter's themes (induction, superposition, circuit discovery, SAE development, world models)
reflect the **2022–2024** open-problems canon, inspired by "200 Concrete Open Problems." They are
still excellent **practice problems**: each starter project below teaches real skills. But the
research frontier has moved, and you should know how before you pick a project to *publish*.

**What changed.** Safety-motivated interp now judges work by whether it **beats a tuned baseline
(prompting, reading the chain of thought, a linear probe, a black-box agent) on a task that matters**.
Neel Nanda, whose "200 problems" inspired this chapter, wrote in his MATS 12.0 doc (Oct 2026) that
"pure" interp for its own sake ("grokking, circuit finding for its own sake, SAE hill-climbing, toy
models, very theoretical work") "no longer interests me that much."  That is one influential view, not the whole field. Academic
science-interp still values mechanism-level work (see
[Field Map §04.11](../field-map/04_debates_and_cruxes.md)).

**How to use the themes below in 2026:**

| Theme | Still valuable as practice? | As a 2026 *research* topic |
|---|---|---|
| 1. Induction / ICL | Yes | Low priority unless tied to a downstream question |
| 2. Superposition (toy models) | Yes | Low; the live version is computation-in-superposition in *weights* (parameter decomposition) |
| 3. Circuit discovery at scale | Yes | Medium, *if* tested against baselines (e.g. "can attribution graphs find what guess-and-check can't?") |
| 4. SAE development | Yes | Low for new architectures; medium for **SAEs as discovery tools** with downstream evaluation |
| 5. World models | Yes | Low as stated; medium for "what do models represent about the *user*?" |
| 6. Safety-relevant interp | Yes | **High**. This is where the field went; see the list below |
| 7. Theory | Yes | Contested; see the ambitious-vs-pragmatic debate |

**2026 open problems the field is actively working on** (details and sources in
[Field Map §05–06](../field-map/06_directions_and_positioning.md)):
1. **Detecting unverbalized cognition** (eval awareness, concealment) when there's no ground truth.
2. **CoT faithfulness and monitorability**, including thought anchors and when the CoT is causally
   load-bearing.
3. **Model forensics:** was a sketchy action misalignment or confusion?
4. **Red-teaming "readers"** (NLAs, J-lens, activation oracles): do they read activations or just the text?
5. **Probes under optimisation pressure:** do latent monitors survive being trained against?
6. **Model diffing** to debug what fine-tuning and post-training actually changed.
7. **Interp of latent-reasoning models**, where there is no legible CoT to read.

> **Before picking any project:** replicate one published result on a modern open model (Qwen 3.5/3.6,
> Gemma 3) first, and design the baseline before the method.

## Introduction: Why Open Problems Matter

### The field is still early

Mechanistic interpretability does not yet have a finished toolbox,
a standard theory,
or a universally accepted map of model internals.
We have:

- powerful case studies,
- promising tools,
- recurring motifs,
- and lots of open uncertainty.

That is exactly why open problems matter.
They tell us where the field still needs understanding,
not just more data points.

### Why this is good news for new researchers

In mature fields,
newcomers often need years before they can contribute at the frontier.
In mech interp,
there are still many places where a carefully scoped project can genuinely teach the whole community something new.

### How to read this chapter

Do not treat this like a bucket list.
Treat it like a research menu.
You are looking for problems that are:

- exciting enough to care about,
- small enough to scope,
- concrete enough to measure,
- aligned with your current skills.

### A friendly research heuristic

Good starter projects often have four properties:

1. the behavior is easy to measure,
2. the model is small enough to inspect,
3. there is a clear success criterion,
4. the result matters even if it is partially negative.

Keep that heuristic in mind as we walk through the themes.

---

## Theme 1: Understanding Induction and In-Context Learning

### Why this theme matters

Induction heads are one of the first broadly understood transformer circuits.
They also seem closely related to in-context learning.
That makes them a natural gateway problem for deeper theory and broader empirical work.

### Starter project 1: Map induction heads across model scales

**Question:** How stable are induction-head motifs across model size and architecture?

**Why it matters:** We know induction heads show up in many small and medium transformers,
but the details vary.
Mapping their prevalence systematically would clarify which parts of the story are universal.

**Difficulty:** 🟢

**Resources needed:**

- access to a few pretrained transformer checkpoints,
- attention-pattern tools,
- simple induction benchmarks,
- enough compute for forward-pass analysis.

### Starter project 2: Distinguish induction from near-induction heads

**Question:** How many heads that look induction-like under attention are actually implementing the classic mechanism versus something adjacent?

**Why it matters:** The field often uses broad labels.
A cleaner taxonomy would improve precision.

**Difficulty:** 🟡

**Resources needed:**

- path patching or attribution tools,
- a library of repeated-sequence prompts,
- patience for careful edge-case analysis.

### Starter project 3: In-context learning before induction heads fully emerge

**Question:** Can models show weak in-context learning behavior before fully canonical induction heads appear?

**Why it matters:** This helps test whether induction heads are the whole story or just the cleanest known piece.

**Difficulty:** 🟡

**Resources needed:**

- training checkpoints over time,
- lens or probing tools,
- task-specific in-context evaluation prompts.

### Starter project 4: Compare induction in text and code models

**Question:** Do code models develop cleaner or earlier induction circuits than natural-language models?

**Why it matters:** Code has stronger local repetition and syntax regularity,
which may shape induction behavior.

**Difficulty:** 🟡

**Resources needed:**

- a few code and text checkpoints,
- repeated-pattern benchmarks,
- attention and attribution analysis.

### Starter project 5: Induction in long-context settings

**Question:** How do induction-like circuits change when context windows become much longer?

**Why it matters:** Long-context models may rely on different routing or memory strategies.
Understanding this could matter a lot for larger modern systems.

**Difficulty:** 🔴

**Resources needed:**

- long-context checkpoints,
- efficient analysis tooling,
- careful prompt design.

### Starter project 6: Failure cases for induction

**Question:** When do induction heads fail,
and what backup heuristics replace them?

**Why it matters:** Studying failure often reveals hidden support circuits and alternative strategies.

**Difficulty:** 🟡

**Resources needed:**

- adversarial repeated-sequence prompts,
- patching tools,
- metrics for degradation modes.

### Suggested reading path for Theme 1

1. Re-read the induction-head material from the earlier chapters.
2. Study the original transformer-circuits induction papers.
3. Practice exact patching on small models.
4. Only then move to larger comparative studies.

---

## Theme 2: Understanding Superposition Better

### Why this theme matters

Superposition is one of the field's deepest and most destabilizing ideas.
It says the model may represent more features than there are neurons by packing them into overlapping directions.
If true,
that changes everything about what interpretability should even look like.

### Starter project 1: Replicate toy-model phase diagrams

**Question:** Which toy-model regimes produce monosemantic versus polysemantic features?

**Why it matters:** Replication is not boring here.
It helps build intuition for the geometry of feature packing.

**Difficulty:** 🟢

**Resources needed:**

- small synthetic training loops,
- plotting tools,
- comfort with linear algebra.

### Starter project 2: Compare different sparsity patterns

**Question:** How does feature sparsity affect the geometry of learned superposition in toy models?

**Why it matters:** Different real-world activations likely have different sparsity statistics.
Understanding that relationship could improve SAE design.

**Difficulty:** 🟡

**Resources needed:**

- synthetic datasets with controllable sparsity,
- visualization tooling,
- repeated experimental sweeps.

### Starter project 3: Antipodal pairs and feature collisions

**Question:** When do models prefer antipodal or nearly antipodal feature packing?

**Why it matters:** Antipodal structure is one of the more visually striking patterns in toy-model work,
and understanding when it appears could connect geometry to optimization pressure.

**Difficulty:** 🟡

**Resources needed:**

- toy-model experiments,
- geometric visualization,
- careful metric design.

### Starter project 4: Connect toy-model geometry to real activations

**Question:** Can we identify analogous superposition geometry in real transformer activations?

**Why it matters:** This is the bridge from elegant toy stories to actual mechanistic relevance.

**Difficulty:** 🔴

**Resources needed:**

- real model activations,
- SAE or dictionary-learning tools,
- geometry diagnostics.

### Starter project 5: Measure interference directly

**Question:** Can we define a practical metric for when two features interfere because they share representational space?

**Why it matters:** Interference is central to the superposition story,
but often discussed qualitatively.
A stronger metric would help many later studies.

**Difficulty:** 🔴

**Resources needed:**

- either toy or real activation datasets,
- causal interventions,
- clear operationalization of interference.

### Starter project 6: Feature geometry over training

**Question:** How does superposition geometry evolve during training?

**Why it matters:** This connects representation geometry to training dynamics,
not just final checkpoints.

**Difficulty:** 🔴

**Resources needed:**

- checkpointed training runs,
- geometry metrics,
- automated visualization pipelines.

### Suggested reading path for Theme 2

1. Revisit the toy-model chapter.
2. Read core superposition papers slowly.
3. Build your own tiny replications before touching real models.
4. Only then move to geometry-in-real-activations projects.

---

## Theme 3: Circuit Discovery at Scale

### Why this theme matters

IOI-style circuit discovery proved that circuits are real.
The next challenge is scale.
How do we find meaningful circuits in larger models,
longer contexts,
and more realistic tasks without an army of manual analysis hours?

### Starter project 1: Benchmark attribution patching versus exact patching

**Question:** On which tasks and components does attribution patching reliably approximate exact patching?

**Why it matters:** If attribution patching is reliable enough,
it becomes a practical front-end for larger-scale circuit search.

**Difficulty:** 🟢

**Resources needed:**

- a small benchmark suite,
- exact patching code,
- gradient tooling,
- good comparison metrics.

### Starter project 2: Search strategies for circuit discovery

**Question:** Which search heuristics best narrow down candidate components before expensive interventions?

**Why it matters:** Better search can make the whole field faster.

**Difficulty:** 🟡

**Resources needed:**

- a few known case-study tasks,
- lens tools,
- attribution or saliency tools,
- evaluation criteria for recall versus precision.

### Starter project 3: Automatic circuit graph construction

**Question:** Can we automatically build a plausible circuit graph from patching,
DLA,
and attention data?

**Why it matters:** Today,
researchers still do a lot of graph assembly by hand.
Partial automation would be a major productivity gain.

**Difficulty:** 🔴

**Resources needed:**

- graph-building code,
- benchmark tasks with partially known circuits,
- strong validation criteria.

### Starter project 4: Circuit discovery for a new behavioral task

**Question:** Can you discover a circuit for a fresh,
well-scoped behavior such as negation,
entity tracking,
or delimiter copying?

**Why it matters:** New case studies expand the field's library of motifs.

**Difficulty:** 🟡

**Resources needed:**

- controlled prompt families,
- clean scalar metrics,
- patching and ablation tools.

### Starter project 5: Circuit completeness metrics

**Question:** How should we quantify completeness,
faithfulness,
and minimality more consistently across studies?

**Why it matters:** Better evaluation standards make circuit papers more comparable and more trustworthy.

**Difficulty:** 🔴

**Resources needed:**

- several existing circuit case studies,
- a clear framework for comparing metrics,
- some willingness to do methodological work rather than just finding new heads.

### Starter project 6: Long-context circuit discovery

**Question:** How do we adapt circuit methods to tasks where the relevant information is hundreds or thousands of tokens away?

**Why it matters:** Long-context reasoning is central to many modern models,
and current tools do not scale gracefully.

**Difficulty:** 🔴

**Resources needed:**

- long-context models,
- efficient caching,
- approximate search methods,
- very good task design.

### Suggested reading path for Theme 3

1. Study IOI carefully.
2. Learn exact patching and attribution patching.
3. Practice on one small new task.
4. Only then attack automation or long-context scaling.

---

## Theme 4: SAE Development and Evaluation

### Why this theme matters

SAEs are one of the field's most promising tools for turning dense activations into sparse,
more interpretable features.
But many core questions remain open:

- what architecture is best,
- how should we evaluate features,
- what counts as a good latent,
- how do we avoid fooling ourselves?

### Starter project 1: Compare SAE architectures

**Question:** How do standard,
Top-K,
JumpReLU,
or gated variants compare on the same activation space?

**Why it matters:** Architecture choices affect sparsity,
reconstruction,
and interpretability.
We need better comparative understanding.

**Difficulty:** 🟢

**Resources needed:**

- one well-chosen activation dataset,
- multiple SAE implementations,
- common evaluation metrics.

### Starter project 2: Better feature quality metrics

**Question:** Can we define metrics that predict human-judged interpretability better than simple sparsity and reconstruction alone?

**Why it matters:** Today's metrics are often necessary but not sufficient.
A feature can reconstruct well and still be semantically messy.

**Difficulty:** 🔴

**Resources needed:**

- a collection of SAE runs,
- some human annotation or rubric,
- careful metric analysis.

### Starter project 3: Dead-feature resampling strategies

**Question:** Which resampling or revival strategies reduce dead features most effectively?

**Why it matters:** Dead features waste capacity and complicate training.
Better training recipes would improve many downstream projects.

**Difficulty:** 🟡

**Resources needed:**

- repeated SAE training runs,
- activation datasets,
- logging infrastructure.

### Starter project 4: Feature stability across random seeds

**Question:** Which SAE features are stable across runs,
and which are artifacts of initialization?

**Why it matters:** If features are unstable,
we need to be cautious about over-interpreting them.

**Difficulty:** 🟡

**Resources needed:**

- multiple seed runs,
- feature-matching or alignment methods,
- reproducibility metrics.

### Starter project 5: SAEs on different activation spaces

**Question:** Which spaces produce the cleanest features:
MLP outputs,
attention outputs,
residual streams,
or something more specialized?

**Why it matters:** The best place to train an SAE may depend on the research question.

**Difficulty:** 🟡

**Resources needed:**

- access to several activation caches,
- one or more model checkpoints,
- comparative evaluation.

### Starter project 6: Feature-level causal validation

**Question:** Can we routinely intervene on SAE features and validate that their semantic interpretations are causally real?

**Why it matters:** This is one of the biggest open bridges between descriptive feature labeling and real mechanistic explanation.

**Difficulty:** 🔴

**Resources needed:**

- feature editing or patching tools,
- carefully chosen behaviors,
- strong measurement criteria.

### Suggested reading path for Theme 4

1. Master the SAE chapter first.
2. Reproduce one SAE training run.
3. Learn the standard evaluation vocabulary.
4. Then choose either architecture comparison or feature-level validation as a first project.

---

## Theme 5: World Models and Emergent Representations

### Why this theme matters

OthelloGPT showed that a model trained only on move sequences can internally represent board state.
That raises a whole family of open questions about latent worlds,
state tracking,
and action-relevant internal representations.

### Starter project 1: Extend OthelloGPT with richer probes

**Question:** Beyond occupancy,
what else is linearly decodable?
Legal moves?
Threats?
Long-term consequences?

**Why it matters:** The richer the decodable state,
the stronger the case for a substantial world model.

**Difficulty:** 🟡

**Resources needed:**

- an Othello environment,
- hidden-state caches,
- probe training pipelines.

### Starter project 2: World-model interventions beyond occupancy

**Question:** Can you causally edit more abstract world-state facts,
not just piece occupancy?

**Why it matters:** This would move from state reading to state editing,
which is mechanistically more powerful.

**Difficulty:** 🔴

**Resources needed:**

- intervention tooling,
- carefully chosen target features,
- behavior evaluation under patches.

### Starter project 3: Compare absolute versus relative representations

**Question:** When do models prefer action-relative latent states like mine/theirs,
and when do they prefer absolute labels?

**Why it matters:** This speaks directly to how neural systems choose useful ontologies.

**Difficulty:** 🟡

**Resources needed:**

- multiple probing schemes,
- tasks with player-relative structure,
- careful comparison.

### Starter project 4: Synthetic environments beyond Othello

**Question:** Which other compact worlds are good testbeds for world-model interpretability?

**Why it matters:** One case study is suggestive.
A family of case studies is stronger science.

**Difficulty:** 🟡

**Resources needed:**

- a simulator for a new environment,
- sequence data generation,
- probes and interventions.

### Starter project 5: Emergent state tracking in language tasks

**Question:** Can we detect similarly explicit latent state representations in language tasks with hidden world structure?

**Why it matters:** This would connect synthetic world models to mainstream language-model behavior.

**Difficulty:** 🔴

**Resources needed:**

- carefully controlled text tasks,
- probes,
- causal editing tools,
- strong evaluation design.

### Starter project 6: Representational compression in world models

**Question:** How compressed is an internal world representation?
Which facts are explicit,
and which are only implicit or distributed?

**Why it matters:** This connects world models to broader questions about representation geometry and interpretability limits.

**Difficulty:** 🔴

**Resources needed:**

- probing suites,
- dimensionality tools,
- possibly SAEs or feature analysis.

### Suggested reading path for Theme 5

1. Study the OthelloGPT chapter carefully.
2. Reproduce simple occupancy probes.
3. Add one causal intervention.
4. Only then expand to new environments or richer state variables.

---

## Theme 6: Safety-Relevant Interpretability

### Why this theme matters

Mechanistic interpretability is not only intellectually interesting.
It may become a key safety tool.
If we can understand circuits for deception,
refusal,
tool use,
or dangerous knowledge retrieval,
we may gain new ways to monitor and steer models.

### Starter project 1: Refusal-circuit discovery

**Question:** Can we identify circuits or features associated with refusal behavior in instruction-following models?

**Why it matters:** Refusal is safety-relevant and often behaviorally visible,
which makes it a promising candidate for mechanistic study.

**Difficulty:** 🟡

**Resources needed:**

- a refusal benchmark,
- activation caches,
- patching or steering tools.

### Starter project 2: Detecting deceptive internal state

**Question:** Can internal activations reveal when a model "knows" something but is about to say something else?

**Why it matters:** This is directly relevant to model honesty and oversight.

**Difficulty:** 🔴

**Resources needed:**

- carefully designed truth-versus-output tasks,
- probes or activation oracles,
- strong controls against confounds.

### Starter project 3: Dangerous knowledge probes

**Question:** Can we detect latent activation of knowledge related to dangerous domains before it is expressed?

**Why it matters:** Early detection could become a monitoring tool.

**Difficulty:** 🔴

**Resources needed:**

- ethically scoped datasets,
- strict safety review,
- calibrated probing methodology.

### Starter project 4: Tool-use decision circuits

**Question:** In tool-augmented models,
what internal features decide whether to call a tool,
which tool to call,
and with what arguments?

**Why it matters:** Tool use is increasingly central to real deployments.

**Difficulty:** 🔴

**Resources needed:**

- a tool-use benchmark,
- traces of decision points,
- patching or lens tools.

### Starter project 5: Jailbreak resistance representations

**Question:** What internal features or circuits distinguish successful from failed jailbreak attempts?

**Why it matters:** This could inform both defense and evaluation.

**Difficulty:** 🔴

**Resources needed:**

- a carefully handled jailbreak dataset,
- strict safety precautions,
- causal analysis tools.

### Starter project 6: Representation drift under RLHF or instruction tuning

**Question:** How do safety-relevant internal features change across base,
instruction-tuned,
and RLHF-like models?

**Why it matters:** This could clarify what alignment training is actually doing internally.

**Difficulty:** 🔴

**Resources needed:**

- comparable checkpoints,
- matched prompt sets,
- robust representation-comparison tools.

### Suggested reading path for Theme 6

1. Start with a modest,
well-scoped behavior like refusal.
2. Avoid jumping straight to the most politically or ethically fraught settings.
3. Build methodological skill first,
then graduate to more sensitive questions.

---

## Theme 7: Theoretical Understanding

### Why this theme matters

Empirical case studies are valuable.
But the field also needs theory.
We need frameworks that explain:

- why certain circuits emerge,
- when superposition should occur,
- why grokking happens,
- how optimization and geometry interact.

### Starter project 1: Formal models of circuit competition

**Question:** Can we build toy mathematical models of competing circuits,
like the memorizer-versus-generalizer story in grokking?

**Why it matters:** A clean formalism could unify several empirical phenomena.

**Difficulty:** 🔴

**Resources needed:**

- mathematical modeling skill,
- comfort with simplified optimization dynamics,
- willingness to make and test strong simplifying assumptions.

### Starter project 2: Phase transitions in representation learning

**Question:** Under what conditions do sharp representational transitions occur during training?

**Why it matters:** Grokking may be one example of a more general family of training-time phase changes.

**Difficulty:** 🔴

**Resources needed:**

- checkpointed training runs,
- theory-informed metrics,
- some statistical physics or dynamical-systems intuition.

### Starter project 3: Theory of sparse feature recovery

**Question:** When should SAE-like methods recover true underlying features,
and when should they fail?

**Why it matters:** This is one of the biggest foundational questions behind feature-level interpretability.

**Difficulty:** 🔴

**Resources needed:**

- math background in sparse coding or compressed sensing,
- toy experiments to check the theory.

### Starter project 4: Formalizing faithfulness in circuit explanations

**Question:** Can we define a more principled notion of what it means for a circuit explanation to be faithful?

**Why it matters:** This could improve standards across the whole field.

**Difficulty:** 🔴

**Resources needed:**

- comfort with causal reasoning,
- existing interpretability case studies,
- tolerance for methodology-heavy work.

### Starter project 5: When does linear decodability imply use?

**Question:** Under what assumptions does probe decodability tell us something stronger about causal relevance?

**Why it matters:** This would clarify one of the most common interpretability confusions.

**Difficulty:** 🔴

**Resources needed:**

- theory plus simulation,
- examples where the implication holds and fails.

### Starter project 6: Scaling laws for interpretability

**Question:** Are there predictable relationships between model size,
feature sparsity,
probe quality,
and circuit complexity?

**Why it matters:** The field needs not only local case studies but broader regularities.

**Difficulty:** 🔴

**Resources needed:**

- many checkpoints,
- consistent analysis pipelines,
- patience for careful empirical methodology.

### Suggested reading path for Theme 7

1. Build empirical intuition first.
2. Revisit the math-heavy parts of the earlier chapters.
3. Start with toy-model or small-scale formalization work.
4. Only then aim for broad interpretability theory.

---

## How to Use This Textbook to Tackle Open Problems

### Suggested reading paths by theme

If you are drawn to **induction and in-context learning**:

1. review the transformer basics,
2. re-read the induction material,
3. work through IOI,
4. then study activation oracles and attribution methods.

If you are drawn to **superposition and SAEs**:

1. study the superposition chapter,
2. master the SAE chapter,
3. then read the attribution-and-SAE-circuits chapter carefully.

If you are drawn to **world models**:

1. review probing,
2. study OthelloGPT,
3. learn patching and ablation,
4. then design a new synthetic environment.

If you are drawn to **safety-relevant interpretability**:

1. build skill on harmless,
well-scoped tasks first,
2. practice with probes,
patching,
and simple circuits,
3. then move carefully toward more sensitive settings.

### Prerequisites by research style

For probe-heavy projects,
you need:

- linear algebra,
- basic PyTorch,
- experimental hygiene.

For circuit-discovery projects,
you need:

- comfort with attention and residual streams,
- patching and ablation tooling,
- patience with debugging interventions.

For SAE projects,
you need:

- optimization basics,
- sparse coding intuition,
- willingness to compare many runs.

For theory projects,
you need:

- mathematical maturity,
- comfort simplifying messy systems,
- discipline about connecting theory back to data.

### How to scope a project well

A good first project is usually:

- one behavior,
- one or two models,
- one primary analysis method,
- one clear success criterion.

Bad scoping often looks like:

- too many tasks at once,
- too much tooling novelty at once,
- no crisp metric,
- no decision rule for when the project is finished.

### A practical scoping template

Write down:

1. **Question:** What am I trying to explain?
2. **Metric:** How will I measure success?
3. **Model:** Which model or checkpoint will I use?
4. **Primary method:** Probing,
patching,
SAEs,
or lenses?
5. **Validation:** What intervention or sanity check will I use?
6. **Failure mode:** What negative result would still be informative?

If you can fill in those six items clearly,
you probably have a workable project.

---

## Next Steps: Further Reading & Communities

### Papers to read next

#### 1. Transformer Circuits papers

These are foundational for attention-head motifs,
induction circuits,
and the style of mechanistic reasoning used throughout the field.

#### 2. Interpretability in the Wild (IOI)

Read this carefully if you want a gold-standard example of a circuit case study.
It is dense,
but full of transferable methodology.

#### 3. Towards Monosemanticity

Essential for understanding why SAEs matter,
what feature dictionaries can reveal,
and what can go wrong.

#### 4. Grokking papers

These connect mechanistic structure to training dynamics and generalization.
They are especially valuable if you care about temporal rather than purely static interpretability.

#### 5. OthelloGPT and related world-model papers

These are the natural next step if you care about latent state,
emergent world representations,
and action-relevant internal structure.

### Online communities

#### AIS Discord

A very active place for technical discussion,
project feedback,
and learning resources.
Good for asking narrow experimental questions and finding reading-group partners.

#### LessWrong and the Alignment Forum

Useful for longer-form conceptual posts,
research writeups,
and open-problem discussions.
Excellent for keeping up with the broader interpretability and alignment ecosystem.

#### ARENA community

Especially good if you like hands-on,
curriculum-driven learning and collaborative technical work.
Many beginners get their first serious project ideas there.

### Workshops and programs

#### MATS

A strong option if you want mentored research experience and are ready to take on a focused project.

#### ARENA

Excellent for building operational skill,
especially if you learn best by coding and experimenting.

#### AI Safety Camp

Good for collaborative,
project-based work with support structure.
Especially useful if you want a team environment.

### How to find collaborators

A few practical tips:

- share small replications publicly,
- write clear project plans,
- ask narrow technical questions rather than vague ones,
- make your code easy for others to run,
- be honest about what you have and have not validated.

People are much more likely to collaborate if they can quickly see what you are trying to do and where help is needed.

### A final motivational note

Mechanistic interpretability can feel overwhelming because the field is open on so many fronts.
Try not to interpret that as a reason to wait.
Interpret it as a reason to start with something concrete.
One carefully executed small project can teach you more than months of vague reading.

---

## Final chapter wrap-up

Open problems are not just a list of chores.
They are a map of where understanding is still missing.
That is exactly what makes them exciting.

If this textbook worked,
you should now be able to do something very valuable:
look at an open problem and break it into a tractable project.
That is the transition from learner to researcher.

The field needs more people who can do that.
Hopefully,
you are now one of them.
