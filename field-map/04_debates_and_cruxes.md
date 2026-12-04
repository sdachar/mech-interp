# 04 — Debates and Cruxes (and what evidence would settle each)

*As of 2026-12-04. Source notes: `research/people_and_debates.md`, `research/applied_interp_and_results.md`.
Each debate gives: the positions at their strongest, the best evidence on each side, the current
state, and **what result would move the field**. That last part is where research opportunities live.*

---

## 1. Ambitious reverse-engineering vs. pragmatic interp *(the central debate)*

- **Pragmatic** (Nanda/GDM, Dec 2025): give up near-complete reverse-engineering as the goal. Work on
  critical-path problems with proxy tasks; try prompting, CoT reading, probes and steering before
  fancy methods. *Evidence:* SAE negative results; forensics and shutdown cases solved by just reading
  the CoT; probes in production. *Caveat (theirs):* "We can't rule out that more ambitious goals would
  work with time and investment."
  ([AF](https://www.alignmentforum.org/posts/StENzDcD3kpfGJssR/a-pragmatic-vision-for-interpretability))
- **Ambitious** (Gao at OpenAI; Sharkey at Goodfire; Anthropic's rhetoric; Amodei): understanding
  generalizes and behaviour-level tools don't. "Many pragmatic approaches will definitely break at
  some point." *Evidence:* weight-sparse circuits about 16× smaller; attribution graphs revealing
  planning and multi-hop mechanisms.
  ([Gao, 5 Dec 2025](https://www.lesswrong.com/posts/Hy6PX43HGgmfiTaKu/an-ambitious-vision-for-interpretability))
  - **The ambitious camp's strongest arguments** (often under-stated):
    1. *Selection effect in the yardstick.* Proxy tasks are chosen because they are measurable from
       behaviour. Model organisms implant behaviours via SDF or fine-tuning, and that often leaves
       black-box-visible traces. So benchmarks like AuditBench are **structurally tilted toward
       black-box methods**, and "black-box wins" is partly an artifact of what we can currently
       benchmark. *Pragmatist counter:* tasks are chosen for safety relevance, not measurability, and
       if internals only help where nothing can be measured, that is a problem for internals.
    2. *No story for generalization.* A probe or prompt that works today carries no explanation of why
       it will keep working on the next model, under optimisation pressure, or off-distribution. Probe
       evasion (§5b) is a concrete instance. Mechanistic understanding is the only thing that could
       give such guarantees.
    3. *Goodhart.* Once pragmatic tools become training signals (intentional design, probe penalties),
       the pressure to evade them grows. Tools without mechanistic grounding can't tell real
       improvement from hiding.
- **Third voice:** "The Pragmatic Interpretability Trap" (Yogesh Prabhu, May 2026): "I feel that you
  either commit to understanding the machine, or commit to moving the metric to some extent." This is a single, less-established author.
- **State:** behaviour has largely converged even where rhetoric hasn't. Anthropic's Dec 2026
  priorities are applied too. The ambitious bets that remain have moved into **weights** (sparsity,
  parameter decomposition) at small scale.
- **What would settle it:** an ambitious method (parameter decomposition, sparse circuits, full
  replacement models) **beats tuned probes and black-box agents on a real safety task**. Or, the
  other way, a pragmatic tool demonstrably breaks on a newer model in a way mechanism-level
  understanding would have predicted.

## 2. Are SAEs (dictionary learning) the right abstraction?

- **Against:** SAEs underperformed linear probes OOD (GDM, Mar 2025). Prompting beats SAE steering
  (AxBench). SAE probing doesn't beat baselines ([Kantamneni et al.](https://arxiv.org/abs/2502.16681)).
  Feature absorption appears in "every LLM SAE we tested"
  ([Chanin et al.](https://arxiv.org/abs/2409.14507)). Random/frozen SAEs nearly match trained ones
  on several metrics ([2602.14111](https://arxiv.org/abs/2602.14111)). And there is unexplained "dark
  matter."
- **For:** SAEs are an *unsupervised* discovery tool: probes need you to already know the concept.
  OpenAI's misaligned-persona latent was a useful SAE find, and OpenAI kept using SAE latent attribution
  to debug misaligned completions ([Dec 2025](https://alignment.openai.com/sae-latent-attribution/)).
  SAE use was part of the fastest success in the hidden-objectives auditing game. A May 2026 rebuttal
  claims SAEs *can* outperform simple baselines with better feature selection
  ([2605.31183](https://arxiv.org/abs/2605.31183)). Its actual result is narrower: on **AxBench
  steering only**, SAEs perform "close to on par with the reference LoRA performance" when features are
  selected with a supervised pipeline. The authors call it a "partial rebuttal." 
  Qwen-Scope and Gemma Scope 2 still ship. Follow-ups show part of AxBench's SAE gap was feature
  selection ([2505.20063](https://arxiv.org/abs/2505.20063)).
- **State:** consensus is "a tool, not the foundation." Anthropic's Dec 2026 priorities move toward
  *native* neurons and heads rather than sparse replacement models.
- **What would settle it:** a pre-registered comparison where SAE-based discovery finds a
  safety-relevant property that probes and prompting **could not have been pointed at** in advance.

## 3. Is interp actually useful for safety, vs. control / evals / CoT monitoring?

- **Skeptical:** Hendrycks ("returns… roughly nonexistent"); MIRI ("hard to see interpretability ever
  catching up"); Redwood (control doesn't need understanding). Potts, a defender, concedes safety
  gains so far "seem mostly to stem from behavioral evaluations."
- **Qualified-pro:** Nanda: "not the one thing that will save us," but a defence-in-depth layer that
  isn't less useful than other safety areas. Amodei: interp as an independent "test set."
- **State:** nobody serious now claims interp alone will catch deception. The dispute is about its
  **marginal value** and share of safety budget. Production evidence (probes) is real but modest.
- **What would settle it:** a realistic case where interp catches something **black-box + CoT reading
  missed**, verified blind. The Mythos Preview system card (§4.1.1; case studies in §4.5.4) reports a
  partial case: in earlier model snapshots, features "associated with concealment, strategic
  manipulation, and avoiding suspicion" were active in cover-up episodes "even where model outputs and
  reasoning text left this ambiguous." That is "ambiguous," not "clean," and no tuned baseline was run.

## 4. Black-box vs. white-box

- **Black-box first:** Owain Evans' behavioural science; Neel: CoT reading + counterfactual edits are
  "the strongest techniques" for forensics; black-box diffing agents "work surprisingly well";
  AuditBench's best tools were black-box scaffolds.
- **White-box needed:** Gao: internals help "when it's hard to distinguish hypotheses using external
  behavior." Unverbalized eval awareness and unfaithful CoT are cases where the text misleads.
- **State:** "Hybrid: black-box first, internals to break ties."
- **What would settle it:** Neel's open challenge: **find a deceptive setting where CoT reading fails,
  then show internals succeed.**

## 5. CoT monitorability: durable or fragile?

- **Optimistic (Dec 2025):** OpenAI found frontier models "fairly but not perfectly" monitorable, and
  current-scale RL didn't materially reduce it.
- **Fragile, and now degrading:** training against a CoT monitor produces *obfuscated* reward hacking
  (OpenAI, Mar 2025). The 41-author position paper says "new and fragile." **OpenAI, 10 Nov 2026:**
  "CoT controllability can increase during reinforcement learning", and "with GPT-6 Astra we observed
  degradation in CoT monitorability for non-adversarial settings", with more monitor evasion under
  adversarial testing ([post](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/)).
  This supersedes the Dec 2025 optimism for the newest model. Latent-reasoning architectures would
  remove the signal entirely.
- **Why interp cares:** GDM calls "preparing for future models without a monitorable chain of thought"
  *a* key goal of its interp work.
  If CoT stays legible, interp's marginal value is lower; if it degrades, interp becomes essential.
- **What would settle it:** monitorability measured across successive frontier generations and across
  latent-reasoning models.

## 5b. Do latent monitors survive optimisation pressure? *(the white-box twin of §5)*

- **Evidence they don't:** Obfuscated Activations (Bailey et al., [2412.09565](https://arxiv.org/abs/2412.09565);
  ICLR 2026): **input-space attacks** (embedding and hard-prompt suffixes) drive harmfulness-probe
  recall from 100% to 0% while jailbreaks still succeed about 90% of the time. There is an "obfuscation
  tax" on complex tasks, and the paper also studies fine-tuning/backdoor attacks.
  RL-Obfuscation ([2506.14261](https://arxiv.org/abs/2506.14261)): token-level probes are easily evaded
  under RL with no gradient through the monitor, and evasion transfers to unseen monitors of the same
  type. Neural Chameleons ([2512.11949](https://arxiv.org/abs/2512.11949)): a model fine-tuned to evade
  probes for *benign* concepts also evades *unseen* deception and harmfulness probes when a trigger
  ("You are being probed for {concept}") is present. It does this by moving activations into a
  low-dimensional subspace (case study on Gemma-2-9b-it).
- **Evidence for partial robustness:** max-pool and attention-aggregated probes resist RL evasion better
  (RL-Obfuscation). The Dec 2025 probe-penalty RL study found the probe still suppressed reward hacking,
  though its accuracy dropped about 16 points.
- **Why it matters:** production probes, intentional design, and probe-as-reward all assume the model
  is not (yet) optimised against the probe.
- **Open question:** evasion is shown under *deliberate adversarial training*. Does it arise *naturally*
  when a probe is merely one term in a training objective? That decides whether interp can be a
  training signal at all.

## 6. Linear representation hypothesis

- **For (weak form):** single directions mediate refusal and emergent misalignment, and probes work
  everywhere.
- **Against (strict form):** circular day/month features are causally used
  ([Engels et al.](https://arxiv.org/abs/2405.14860)), and Anthropic's work studies manifold geometry.
- **State:** low-dimensional linear subspaces are widely accepted. Strict 1-D features, and
  computation in superposition, remain open.

## 7. Automation: will agents do interp?

- **Pro:** auditing agents, Transluce investigators, diffing agents, and Neel asking whether the whole
  hypothesis→validation loop can be automated. Labs report AI assistants helping with localization.
- **Caution:** AuditBench's **tool-to-agent gap**, and the agent being the bottleneck. Neel: agents
  produce "plausible-looking" but subtly wrong research, so "sanity-check your agent" is his #1 advice.
- **State:** agents are clearly part of the workflow. Whether they do *science* or only *search* is open.
- **Implication for you:** the human edge shifts to **problem choice, experiment design, baselines,
  and skeptical verification.**

## 8. Validation: how do we know an explanation is right?

- Causal abstraction / DAS (Geiger) vs. the "interpretability illusions" critique (Makelov et al.)
  and the reply. Critiques say causal abstraction is vacuous with unconstrained alignment maps.
  Explanations may be non-unique ([2502.20914](https://arxiv.org/abs/2502.20914)). CLT replacement
  fidelity is partial: Anthropic's own methods paper reports roughly 50% output match for the
  replacement model and a replacement score of 0.61 on one example graph (not a dataset average).
- **The pragmatic answer:** validate on downstream tasks with baselines. **The ambitious answer:**
  faithfulness and completeness metrics. **There is no agreed standard.** This is a foundational gap.

## 9. Weights vs. activations

- **Activations:** probes, SAEs, NLAs, J-lens. **Weights:** APD → SPD → VPD (Goodfire), weight-sparse
  training (OpenAI), Anthropic's interference-weights notes.
- **Argument for weights:** activation features ignore *how* computation is implemented in
  superposition. **Status:** toy to small scale only. Gao: scaling past tens of millions of nonzero
  parameters "remains a challenge."

## 10. Are meta-models (NLAs, J-lens, activation oracles) real progress?

- **For:** used in real Anthropic audits; NLA agents beat SAE and black-box agents on Anthropic's
  benchmark; Neel calls the workspace paper "fantastic."
- **Against:** confabulation (the verbalizer can infer beyond the activation); single-token limits
  (J-lens); AO red-teams negative on hard tasks; no method detected unverbalized eval awareness on a
  model organism. Neel is now "moderately more cynical" about meta-models.
- **What would settle it:** independent, text-inversion-controlled benchmarks. Does the reader say
  anything a text-only model reading the transcript couldn't?

## 11. Two cultures: safety-interp vs. science-interp

- **Safety-interp** (GDM, Anthropic alignment, MATS, AF/LW): judge interp by downstream safety tasks
  against tuned baselines.
- **Science-interp** (academic NLP/ML: Bau, Geva, Belinkov, Andreas, Potts, Wattenberg/Viégas,
  Geiger; BlackboxNLP; ACL/NeurIPS interp tracks; interp for biology and other sciences): judge
  interp by mechanism, faithfulness, and causal validity. **Steelman:** understanding *is* the goal.
  A cell biologist isn't asked whether a mechanism beats a black-box classifier, and downstream
  baselines are the wrong yardstick for science. Anthropic's "biology" papers sit partly in this
  culture too.
- **Commercial interp** (Goodfire, Tilde, Martian): judged by customers on debugging, steering, PII
  monitoring and scientific-discovery value.
- **State:** the cultures increasingly talk past each other. A result that is "uninteresting"
  under one yardstick may be central under another. Know which yardstick your reader uses.

---

## Consensus vs. contested (late 2026)

*"Consensus" here means the safety-interp mainstream. Academic interp would not sign every line,
especially on how to judge interp.*

**Near-consensus:** full human-legible reverse-engineering of frontier models is not near · compare
against baselines, always · SAEs aren't clearly superior · interp alone won't reliably catch deception
· probes and steering are cheap and practical · CoT is useful but fragile.

**Contested:** do latent monitors survive optimisation pressure? · keep investing in ambitious understanding? · does any dictionary method become
fundamental? · do weights-first methods scale? · how much should interp be judged by downstream tasks
vs. understanding? · will agents automate real interp science? · are meta-models trustworthy?
