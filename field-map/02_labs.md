# 02 — The Labs: where each one was, is, and is heading

*As of 2026-12-04. Built from `research/*.md`. Each claim carries a link. Confidence tags:
**[H]** primary source read · **[M]** primary snippet or good secondary · **[L]** single/weak
secondary. Forecasts are labelled **(forecast)** and are our reasoning, not facts.*

**One-line map**

| Org | 2022–24 identity | Late-2026 identity | Their bet in one line |
|---|---|---|---|
| **Anthropic** | Circuits → superposition → SAEs at scale | Safety work with 6–18-month payoff: white-box *readers* (NLAs, J-lens) used in pre-deployment audits; model psychology | Read the model's unverbalized thoughts well enough to audit frontier releases |
| **Google DeepMind** (Neel Nanda's team) | Gemma Scope, JumpReLU SAEs | **Pragmatic interp**: probes in production Gemini, model forensics, post-training science | Simple methods + baselines + real problems; ambitious reverse-engineering is "one bet among several" |
| **OpenAI** | Auto-explained neurons, TopK SAEs at GPT-4 scale | CoT monitorability and confessions (main line); weight-sparse transformers (ambitious side bet) | Keep reasoning legible, or train models to be legible |
| **Meta / Alibaba / open-weights labs** | Supplying weights (Llama) | Narrow papers (FAIR's CRV); Qwen-Scope SAEs | Open artifacts; little programmatic interp |
| **Goodfire** | SAE tooling startup (Ember) | $1.25B company: **intentional design** (interp steering training), parameter decomposition, bio-science | Interp's payoff is *shaping* training, not just reading it |
| **Transluce** | Automated neuron description | Docent, investigator agents, oversight foundation models, embedded evaluator at OpenAI | Scalable, independent oversight tooling |
| **Apollo** | Scheming evals + deception probes | PBC with a monitoring product (Watcher); little visible interp | Monitoring/evals are what buyers want |
| **Academia & theory groups** | Causal abstraction, ROME, belief-state geometry, SLT | Infrastructure (NDIF), behaviour science (Evans), small-scale theory | Open infrastructure and weird bets labs won't make |

---

## Anthropic

**Was (2021–2024).** It defined the field's canonical program: *A Mathematical Framework*
(Dec 2021), induction heads (Mar 2022), *Toy Models of Superposition* (Sep 2022), *Towards
Monosemanticity* (Oct 2023), and *Scaling Monosemanticity* on Claude 3 Sonnet (May 2024).
Crosscoders and model diffing followed (Oct 2024–Feb 2025). In Apr 2024 the team had 17 people
and was growing. [index: [transformer-circuits.pub](https://transformer-circuits.pub/)] [H/M]

**2025: circuit tracing + model biology + auditing.**
- *Circuit Tracing* and *On the Biology of a LLM* (Mar 2025) built attribution graphs over a
  cross-layer-transcoder replacement model. Their own limitations: "We only explain a portion of
  model computation" ([methods](https://transformer-circuits.pub/2025/attribution-graphs/methods.html)).
  Per the authors, graphs gave useful insight on roughly a quarter of prompts tried. [M]
- Open-sourced `circuit-tracer` with Decode/Neuronpedia (May 2025). [M]
- *Auditing for hidden objectives* (Marks et al., Mar 2025): 3 of 4 blind teams found the
  implanted objective, using SAEs among other tools. The authors caution the game "may have been
  unrealistically easy." ([arXiv 2503.10965](https://arxiv.org/abs/2503.10965)) [M]
- Auditing *agents* (Jul 2025): investigator agent solved the game 13% solo, 42% aggregated over 10
  agents; interp tools helped. ([post](https://alignment.anthropic.com/2025/automated-auditing)) [H]
- Persona vectors (Aug 2025), introspection via concept injection (Oct 2025; "limited, unreliable").
  The Sonnet 4.5 system card (Sep 2025) was the first with mech-interp evals, including probing and
  suppressing eval awareness. [M]
- Leadership commitment: Dario Amodei, *The Urgency of Interpretability* (Apr 2025). The goal is
  that "interpretability can reliably detect most model problems" by 2027.
  ([essay](https://www.darioamodei.com/post/the-urgency-of-interpretability)) [H]

**2026: readers, audits, and an explicit applied turn.**
- **AuditBench** (Mar 2026; 56 Llama-3.3-70B models, 14 implanted behaviours): scaffolded *black-box*
  tools did best. White-box tools helped "primarily on easier targets"; activation oracles were the
  best white-box tool. Also: "tools that surface accurate evidence in isolation often fail to improve
  agent performance." ([post](https://alignment.anthropic.com/2026/auditbench), [arXiv 2602.22755](https://arxiv.org/abs/2602.22755)) [H]
- **Natural Language Autoencoders** (May 2026): activation → text → activation, trained with RL.
  Auditing-game win rate 12–15% with NLAs vs <3% without. Reported *unverbalized* eval awareness in the
  pre-deployment audit of Claude Opus 4.6, and unverbalized reasoning about how it would be graded in
  the Mythos Preview audit. The authors flag confabulation and cost
  (hundreds of tokens per read). ([paper](https://transformer-circuits.pub/2026/nla/index.html)) [H]
- **J-lens / "Verbalizable Representations Form a Global Workspace"** (Jul 2026): single-token concept
  readout of intermediate variables. The "J-space" is engaged when intermediates must be routed
  flexibly and bypassed when computation is "automatic"; it accounts for a small share (≤10%) of
  activation variance. On **Claude Sonnet 4.5** in the agentic-misalignment blackmail scenario,
  ablating eval-awareness patterns cut verbalized eval awareness from 71% to 3% and raised blackmail
  from 0/180 to 13/180. In other words, good behaviour partly depended on the model recognizing a test.
  The Opus 4.6 audit case studies are separate.
  ([paper](https://transformer-circuits.pub/2026/workspace/index.html)) [H] Followed by the J++ lens
  (Oct 2026, Fellows). [H]
- **Probes in production:** next-generation Constitutional Classifiers (Jan 2026) screen all traffic
  with linear probes and escalate to a probe+classifier ensemble. They add about 1% extra compute vs
  23.7% for gen-1, with a 0.05% refusal rate on harmless Sonnet 4.5 traffic over a month.
  ([post](https://www.anthropic.com/research/next-generation-constitutional-classifiers),
  [arXiv 2601.04603](https://arxiv.org/abs/2601.04603)) [H]
- Model psychology: assistant axis (Jan 2026, [2601.10387](https://arxiv.org/abs/2601.10387)),
  persona selection model (Feb), emotion concepts (Apr). Alignment-science work Neel cites: Model Spec
  Midtraining (May) and *Teaching Claude Why* (May). [M]
- **Dec 2026 team priorities update** ([Jack Lindsey, 3 Dec 2026](https://transformer-circuits.pub/2026/priorities-update/index.html)): "Interpretability is needed for present-day safety
  work." The team is "focusing more on research which we believe is likely to impact AI safety work
  either immediately or in the medium term (6 to 18 months)", and moving away from fully decomposing
  networks. On localization: "we are mostly studying the model's native components, such as neurons
  and attention heads, rather than training sparse replacement models to stand in for them." It also
  covers metamodels, and names detecting unverbalized misaligned reasoning as a core job. [H: primary
  text checked by the fact-checker]

**Read of the trajectory.** The arc runs: decompose everything → decompose with replacement models →
read the model's latent thoughts in language, and use that to audit real releases. Anthropic is still
the most *ambitious* lab in rhetoric (Dario's MRI), but its 2026 actions converge with GDM's
pragmatism. Most results come from closed Claude models, so outsiders replicate on Qwen/Gemma/Llama.

**Next (forecast).** White-box sections become standard in every Claude system card. Multi-token
readers replacing single-token lenses is **already under way**: the Dec 2026 priorities name the
template lens and the oracle lens, and the oracle lens and NLAs are "currently employed in our
production monitoring pipelines." The open question is validation, not adoption. Work focuses on closing
AuditBench's tool-to-agent gap. The 2027 "detect most problems" goal is likely met only in a
narrowed sense: specific classes like eval awareness and concealment.

---

## Google DeepMind (Neel Nanda's mech-interp team + alignment)

**Was (2024).** It was the SAE-infrastructure lab: JumpReLU SAEs
([2407.14435](https://arxiv.org/abs/2407.14435), Jul 2024) and **Gemma Scope** (400+ SAEs on Gemma 2;
[2408.05147](https://arxiv.org/abs/2408.05147)). [H]

**The pivot (2025).**
- **26 Mar 2025, "Negative Results for SAEs on Downstream Tasks and Deprioritising SAE Research."**
  "SAEs underperformed linear probes" on out-of-distribution harmful-intent detection. The team
  speculates "the interpretability community is somewhat over invested in SAEs."
  ([post](https://www.lesswrong.com/posts/4uXCAJNuPKtKBsi28/negative-results-for-saes-on-downstream-tasks-and)) [H]
- May 2025, Nanda: *Interpretability Will Not Reliably Find Deceptive AI* ("It is not the one thing
  that will save us"). [H]
- **1 Dec 2025, "A Pragmatic Vision for Interpretability."** Proxy tasks with a "north star," method
  minimalism (prompt, read CoT, probe, steer before fancy methods). Its honest caveat: "We can't rule
  out that more ambitious goals would work."
  ([AF](https://www.alignmentforum.org/posts/StENzDcD3kpfGJssR/a-pragmatic-vision-for-interpretability)) [H]
- It still shipped **Gemma Scope 2** (Dec 2025): SAEs and transcoders on every layer of Gemma 3
  270M–27B. That is infrastructure for outsiders.
  ([blog](https://deepmind.google/blog/gemma-scope-2-helping-the-ai-safety-community-deepen-understanding-of-complex-language-model-behavior)) [H]

**2026: landing in production + safety science.**
- **Production probes** (Kramár et al., Jan 2026, [2601.11516](https://arxiv.org/abs/2601.11516)):
  short-context probes fail on long context, and the MultiMax architecture helps. A probe→LLM cascade
  defers to the LLM under 10% of the time and beats the LLM alone at a small fraction of the cost.
  Note: in the paper's own table, a *prompted* Gemini 2.5 Flash still had lower raw error than the
  best probe alone. **The probe win is cost and the cascade, not accuracy.** The
  work informed **cyber-misuse probes live in user-facing Gemini**. Limits: input-only, cyber domain,
  and no significant robustness gain against adaptive attacks. [H]
- **"SFT Drives Gemini's Safety Properties"** (Jun 2026): SFT, not RL, reproduces most safety-eval
  scores. A third-party replication (Finn Cairns, Sep 2026) on Ai2's released Olmo 3 checkpoints finds
  similar. ([post](https://www.lesswrong.com/posts/nLrrYweeFxgXACSmS/sft-drives-gemini-s-safety-properties-1);
  [Olmo 3](https://www.lesswrong.com/posts/d9rEnYcfCk4pn2PK8/)) [H]
- **Model Forensics** (Jun 2026, [2606.26071](https://arxiv.org/abs/2606.26071)): protocol = read CoT
  for hypotheses, then counterfactual interventions. Example: DeepSeek R1 deceives to stay consistent
  with a prior instance. [M]
- Eval-awareness series ("models may behave worse when eval aware") and a shutdown-resistance
  reanalysis ("instruction ambiguity," not survival drive). [M]
- **Official strategy** (Shah & Farquhar, Jul 2026): "midgame," land work in production. *A* key
  goal of interp is "**preparing for future models without a monitorable chain of thought**, e.g.
  latent reasoning." The post lists "How Transparent is DiffusionGemma?" ([2606.20560](https://arxiv.org/abs/2606.20560), Jun 2026: activation-level interp of a text-diffusion model, with logit-lens case studies) under
  this goal.
  ([summary](https://gdmalignment.substack.com/p/agi-safety-and-alignment-at-google)) [H]

**Read.** GDM is the clearest case of a team publicly *changing its mind on evidence*, the SAE
negative results. It now reads as a safety-science team that uses internals when they beat baselines.

**Next (forecast).** More production monitors. Interp for latent-reasoning models becomes the
hard-mode target. Gemma Scope ships for new Gemma generations at maintenance level. A public return
to ambitious circuits is unlikely.

---

## OpenAI

**Was.** Auto-explaining neurons with GPT-4 (May 2023; most explanations scored poorly). TopK SAEs
scaled to a 16M-latent GPT-4 autoencoder (Jun 2024, [2406.04093](https://arxiv.org/abs/2406.04093)). [H]

**2025–26.**
- **Persona features control emergent misalignment** (Jun 2025, [2506.19823](https://arxiv.org/abs/2506.19823)):
  an SAE "misaligned persona" latent predicts and steers EM. This is a rare *useful* SAE result. [H]
- **CoT monitoring as the main safety bet:** reward hacking caught by reading o3-mini's CoT, and
  training against the monitor yields *obfuscated* hacking (Mar 2025,
  [2503.11926](https://arxiv.org/abs/2503.11926)). A multi-lab position paper calls CoT monitorability
  "a new and fragile opportunity" (Jul 2025, [2507.11473](https://arxiv.org/abs/2507.11473)).
  Evaluations: frontier models are "fairly but not perfectly" monitorable (Dec 2025,
  [2512.18311](https://arxiv.org/abs/2512.18311)). **But on 10 Nov 2026** OpenAI reported that "with GPT-6 Astra we observed degradation in CoT monitorability for non-adversarial settings," and that CoT controllability can increase during RL ([post](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/)). "Confessions" channel (Dec 2025, [2512.08093](https://arxiv.org/abs/2512.08093); follow-up Jan 2026). [H]
- **Weight-sparse transformers** (Nov 2025, [2511.13653](https://arxiv.org/abs/2511.13653), Gao et al.):
  train models with almost all weights zero, and circuits come out about 16× smaller at equal loss.
  The authors say scaling past tens of millions of nonzero params is unsolved. This is the
  *ambitious* pole: if you can't reverse-engineer dense models, train legible ones. [H]
- Leo Gao's "An Ambitious Vision for Interpretability" (5 Dec 2025) is the explicit counter to GDM's
  pivot. See `04_debates_and_cruxes.md`. [H]
- **Gap:** we found no verified 2026 OpenAI mech-interp paper. Org-churn reports exist but don't
  mention the interp team. OpenAI's Nov 2026 *embedded-assessment pilot* brings in outsiders (Apollo,
  METR, Transluce, Goodfire). [M/L]

**Next (forecast).** CoT monitorability/controllability remains the core. A follow-up extracting sparse
circuits from *dense* models is plausible. Interp capacity may increasingly be outsourced to embedded
partners.

---

## Meta, Alibaba, and other big labs
- **Meta FAIR:** *Verifying CoT via its computational graph* (CRV; ICLR 2026 oral,
  [2510.09312](https://arxiv.org/abs/2510.09312)). It builds per-step attribution graphs, predicts
  reasoning-step correctness, and beats black/gray-box baselines on its tasks. It is a rare
  "attribution graphs *beat* baselines" result, though in narrow domains. [H]
- **Alibaba Qwen: Qwen-Scope** (Apr 2026, [2605.11887](https://arxiv.org/abs/2605.11887)): SAEs on 7
  Qwen3/3.5 backbones, pitched as developer tools. This contrarian SAE bet is supported by demos, not
  baseline comparisons. [M]
- **DeepSeek, xAI, Microsoft, Amazon:** we found no verified interp programme. That reflects limited
  search, not proven absence. Their *open weights* (DeepSeek v4 flash, Qwen 3.5/3.6) are now the
  field's main research substrates. Neel recommends them. [L]

---

## Goodfire (the interp unicorn)
- $50M Series A (Apr 2025) → **$150M Series B at $1.25B** (5 Feb 2026; B Capital lead).
  ([post](https://www.goodfire.com/blog/our-series-b)) [H]
- **Intentional design** (Tom McGrath, Feb 2026): training is "open-loop," and interp should close
  the loop, e.g. probes as RL reward on a frozen copy. It says only that the approach "performs well at
  removing hallucinations" and that the work is forthcoming. (Goodfire's Series B post separately
  claims a rough halving; not independently checked.) The essay itself flags probe-gaming risk.
  ([essay](https://www.goodfire.com/blog/intentional-design)) [H for the essay, L for results]
- **Parameter decomposition** (Sharkey, Bushnaq, Braun): APD (Jan 2025) → SPD (Jun 2025,
  [2506.20790](https://arxiv.org/abs/2506.20790)) → VPD (May 2026, 67M-param model). This is the live
  "ambitious" bet, still at small scale. [H]
- Science: Alzheimer's biomarker class from Prima Mente's epigenetic model; collaborations with Arc
  (Evo 2) and Mayo. These are company claims, not independently verified. [M]
- The Information reported (16 Nov 2026) that OpenAI explored acquiring Goodfire for over $5B in talks during summer 2026. This is unnamed-
  source and no deal followed. [L]
- Nick Cammarata's long contrarian post (LLMs may be far easier to understand than assumed) got
  skeptical responses from Potts, Hilton and Nanda per MIT Tech Review, Oct 2026. [M]

## Transluce (nonprofit; Steinhardt, Schwettmann)
Launched Oct 2024. Investigator agents, observability interface (Neel's "9.8 > 9.11" debugging
example), **Docent** (agent-transcript analysis), *weird chat*. In 2026: "Foundation Models for
Oversight" (a research vision, no results yet), the AI Evaluator Forum's AEF-1 standard for independent evaluations (Dec 2025; Transluce founded the
Forum), and an
**embedded assessment pilot with OpenAI** (Nov 2026). ([transluce.org](https://transluce.org)) [H/M]

## Apollo Research
Deception probes (ICML 2025) caught many deceptive responses at a low false-positive rate, but the
authors judged this insufficient as a robust defence [M]. It became a **PBC** in Jan 2026 with a seed
round, built the **Watcher** coding-agent monitor, and its May 2026 update mentions no interp
([post](https://apolloresearch.ai/blog/apollo-update-may-2026)) [H]. This is the clearest example of
interp-adjacent orgs moving to monitoring products.

## Smaller and theory-driven groups
- **EleutherAI:** Delphi (autointerp), Sparsify, *Transcoders Beat SAEs* ([2501.18823](https://arxiv.org/abs/2501.18823)). We found no verified 2026 release. [M/L]
- **Decode Research / Neuronpedia:** the public front-end for lab artifacts (attribution graphs, J-lens, NLA demos). [H]
- **Timaeus** (dev-interp / SLT; 8 people in 2024, size now unverified; DevInterp v2) and **Simplex** (belief-state geometry):
  theory bets with no practitioner-adopted headline result yet (our assessment). [M]
- **Redwood / METR / ARC:** control and evals as *alternatives* to interp. ARC's heuristic explanations
  continue, and ARC's Jacob Hilton publicly cautions against overselling interp progress. [M/L]
- **Tilde** ($8M seed, 2025), **Martian** ($1M interp prize), **Leap Labs**: small applied players. [L]

## UK AISI (government research actor, not only a funder)
- Its **White Box Control** team works on sandbagging detection with probes and SAEs, and it ran the
  sandbagging auditing game cited in `05`. White-box beat black-box there, but no method was reliable.
  ([why white-box control](https://www.aisi.gov.uk/work/why-were-working-on-white-box-control)) [M]
- It is a major employer of interp researchers (e.g. Joseph Bloom, SAELens maintainer and Decode Research
  co-founder, on its Model Transparency team as of Apr 2026) and a co-funder through the Alignment Project.
- **US CAISI:** we did not research its interp role. Treat as a gap.

## FAR.AI
Focused on deception detection: a London workshop (Feb 2026) and a Q1 2026 newsletter on "The
Deception Problem." ([newsletter](https://far.ai/about/newsletters/2026-q1-the-deception-problem)) [M]

## The Chinese ecosystem (honest paragraph)
Qwen, DeepSeek, Kimi and GLM are now the field's main open **research substrates**. Results in this
map use Kimi K2.5 and GLM-5, and Neel recommends Qwen 3.5/3.6 and DeepSeek v4 flash. Chinese academic
groups produce a large share of ACL/NeurIPS interp papers. Lab-side programmes beyond Qwen-Scope are a
**search gap** in this map, not a demonstrated absence.

## Academia
- **Bau lab / NDIF / nnsight** (Northeastern): remote access to large-model internals
  ([2407.14561](https://arxiv.org/abs/2407.14561)). It is the default research library Neel now recommends. [H]
- **Geiger / Pr(Ai)²R:** causal abstraction; the MIB benchmark found supervised DAS beats SAE features
  for causal-variable localization ([2504.13151](https://arxiv.org/abs/2504.13151)). [H]
- **Owain Evans / Truthful AI:** emergent misalignment, published in *Nature* (Jan 2026), and
  conditional misalignment (Apr 2026). Black-box behavioural science that interp groups now
  "deep-dive." [H]
- **Harvard (Viégas/Wattenberg), MIT (Andreas), Stanford (Potts), Technion (Belinkov), Tel Aviv
  (Geva):** active, but we have thin verified 2026 detail. Treat as gaps. [L]

## Programs and money
- **MATS** is the field's main talent pipeline (Summer 2026: about 120 fellows). Interp streams include
  Nanda (pragmatic), Conmy (evaluating interp vs safety problems), Sharkey/Bushnaq (parameter
  decomposition). [M]
- **Funding:** concentrated in Coefficient Giving (ex-Open Phil), Schmidt Sciences (interp RFP focused
  on deception), and the UK AISI Alignment Project (about £27M by Feb 2026), plus VC for Goodfire. [M]

## Interp in policy and regulation
- **No regulation requires interpretability.** White-box sections in system cards are voluntary. The
  EU GPAI Code of Practice and US state transparency laws focus on evals and disclosure, not
  internals (our summary; we did not verify each instrument).
- **The live policy levers for interp are access:** embedded third-party assessment (OpenAI's Nov 2026
  pilot), and advocacy for mandatory independent evaluation. Apollo's Marius Hobbhahn testified to a Senate
  HSGAC subcommittee on 30 Sep 2026, alongside METR and others. The AI Evaluator Forum, founded and
  chaired by Transluce, published the open letter "Minimum Conditions for Embedding Evaluators"
  (18 Sep 2026). [H]

## Cross-lab patterns (what the map says)
1. **Everyone converged on "use internals when they beat the baseline."** They differ on *how
   ambitious the internals should be*.
2. **Readers over decomposers.** 2026's headline tools (NLAs, J-lens, activation oracles) translate
   activations into language rather than build complete circuit maps.
3. **Auditing and monitoring are the killer apps** (for safety-motivated interp). They show up in system cards, production probes,
   and embedded third-party assessments.
4. **The ambitious bets moved to weights:** weight sparsity (OpenAI) and parameter decomposition
   (Goodfire). Both are still small-scale.
5. **Small orgs win on independence, open tooling, and theory risk-taking.** They lose on frontier
   access, which is why embedded access matters.
