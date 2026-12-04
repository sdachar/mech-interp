# Big-lab interp map: Google DeepMind, OpenAI, Meta/FAIR, others (as of 2026-12-04)

Method: ~28 searches + 3 page fetches. Tags: [P]=primary (lab/arXiv/author post), [S]=secondary. Conf = HIGH/MED/LOW. Note: search tool returns summaries, not always full text; items I did not open in full are marked. Nothing below is quoted verbatim unless in quote marks.

## 1. Summary
- **GDM** moved in 2024-25 from SAE-centred "ambitious" interp (Gemma Scope, JumpReLU) to "pragmatic interp": simple methods (probes, steering, CoT reading), proxy tasks, baselines. Trigger: negative SAE downstream results (Mar 2025). Pivot formalised Dec 2025. By mid-2026 it sells itself as "landing work in production" (probes in user-facing Gemini) and "model forensics". It still shipped Gemma Scope 2 (Dec 2025) for the external community.
- **OpenAI** interp has two tracks: (a) mech-interp research (neurons 2023 -> TopK SAEs 2024 -> persona features 2025 -> weight-sparse circuits Nov 2025), and (b) a much larger CoT-monitoring/monitorability programme, which is arguably what OpenAI actually relies on in practice. I found NO verified 2026 OpenAI mech-interp paper beyond the ICML-2026 publication of the sparse-circuits paper.
- **Meta/FAIR**: no flagship interp programme; notable but narrow work (CRV, ICLR 2026 oral). Meta's main contribution is open weights (Llama) that the field used.
- **Alibaba/Qwen** is the surprising entrant: Qwen-Scope SAEs (Apr 2026) pitched as dev tools. No verified DeepSeek-authored interp work.
- Cross-lab convergence: CoT monitoring + probes + behavioural science beat "understand everything" as the funded, deployed form of interp.

## 2. Timelines

### 2a. Google DeepMind
| Date | Item | What it showed | Link | Conf |
|---|---|---|---|---|
| 2024-07-19 | JumpReLU SAEs (Rajamanoharan, Lieberum, Sonnerat, Conmy, Varma, Kramar, Nanda) | SOTA reconstruction at given sparsity on Gemma 2 9B vs Gated/TopK; trains L0 directly with STEs; high-frequency features less interpretable | https://arxiv.org/abs/2407.14435 [P] | HIGH |
| 2024-07-31 | Gemma Scope (Lieberum et al.) | >400 SAEs (>2,000 counting sparsity levels) on all layers/sublayers of Gemma 2 2B/9B, some 27B; CC-BY-4.0; Neuronpedia demo; BlackboxNLP 2024 | https://arxiv.org/abs/2408.05147 ; https://deepmind.google/discover/blog/gemma-scope-helping-the-safety-community-shed-light-on-the-inner-workings-of-language-models/ [P] | HIGH |
| 2024 (Gated SAEs, Apr) | Gated SAE paper | Cited by JumpReLU paper as precursor; I did not retrieve it (arXiv ID I guessed, 2404.16014, unverified) | - | LOW |
| 2025-03-26 | "Negative Results for SAEs on Downstream Tasks and Deprioritising SAE Research" (Nanda, Smith, Rajamanoharan, Conmy, McDougall, Lieberum, Kramar, Shah) | SAEs failed to beat simple baselines on OOD harmful-intent probing and other downstream tasks; team deprioritised SAEs. Team internally disagreed on how big an update OOD probing is | https://www.lesswrong.com/posts/4uXCAJNuPKtKBsi28/negative-results-for-saes-on-downstream-tasks [P; seen via snippets, not full text] | HIGH on existence, MED on detail |
| 2025-04-02 | "An Approach to Technical AGI Safety and Security" (Shah et al.) | Two lines of defence (model-level + system-level monitoring/access control); interp listed as a strengthening technique. Body text on interp not read | https://arxiv.org/abs/2504.01849 [P] | MED |
| 2025-05 | "Evaluating Frontier Models for Stealth and Situational Awareness" | Capability evals feeding CoT/control strategy (cited in GDM Jul 2026 summary) | https://arxiv.org/abs/2505.01420 [P] | MED |
| 2025-09 (arXiv 2509.14260 is the Palisade paper; GDM reply is an AF/LW post) | "Self-preservation or Instruction Ambiguity?" (GDM interp team) | Shutdown resistance in Palisade env largely explained by instruction ambiguity; clarifying precedence raised compliance a lot; env too confounded to show a survival drive | https://www.lesswrong.com/posts/wnzkjSmrgWZaBa2aC/self-preservation-or-instruction-ambiguity-examining-the [P]. Exact date and author list unverified | MED |
| 2025-12-01 (mirror says 12-03; unreconciled) | "A Pragmatic Vision for Interpretability" (Nanda et al.) | Pivot: critical-path-to-AGI-going-well problems, proxy tasks + "north star", method minimalism (prompt, steer, probe, read CoT before fancy methods), SAEs judged useful for unsupervised discovery but not beating baselines; ambitious reverse engineering "one bet among several" | https://www.lesswrong.com/posts/StENzDcD3kpfGJssR/a-pragmatic-vision-for-interpretability [P; fetched via summarising tool, so wording paraphrased] | HIGH on thrust, MED on date |
| 2025-12-19 | Gemma Scope 2 | SAEs + transcoders on every layer of Gemma 3 270M-27B; skip- and cross-layer transcoders; chat-model tools; ~110 PB stored, >1T params trained; Neuronpedia demo; framed for jailbreaks, refusal, CoT faithfulness | https://deepmind.google/blog/gemma-scope-2-helping-the-ai-safety-community-deepen-understanding-of-complex-language-model-behavior [P] | HIGH |
| 2026-01-16 (v4 2026-02-10) | "Building Production-Ready Probes For Gemini" (Kramar, ..., Conmy, Nanda) | Probes trained on short context fail on long-context shift; MultiMax architecture helps; probe+LLM cascade defers to LLM <10% of the time and gets lower FNR than the LLM alone; matches 2.5 Flash/Pro classifiers at far lower cost; findings informed cyber-misuse probes live in user-facing Gemini. Limits: input monitoring only, cyber prompts, Gemini 2.5 Flash; does not significantly reduce adaptive-attack success | https://arxiv.org/abs/2601.11516 [P] | HIGH |
| 2026 (undated, ~mid) | "Models may behave worse when eval aware" (GDM Language Model Interpretability team, first of a series) | Eval awareness does not reliably improve behaviour; depends on whether Gemini reads the scenario as safety test, puzzle, or trap | https://www.alignmentforum.org/posts/aTcsN5ZZDnMFJvRiG/models-may-behave-worse-when-eval-aware [P; date unverified] | MED |
| 2026-06 | "SFT Drives Gemini's Safety Properties" (Engels, Conmy, Chughtai, Nanda) | SFT on pretrain-only Gemini 3.1 Pro / 3 Flash reproduces production safety-eval scores; RL not the main lever. Caveat: one family, evals can be flat while safety differs. Ai2 reports similar on OLMo 3 | https://www.lesswrong.com/posts/nLrrYweeFxgXACSmS/sft-drives-gemini-s-safety-properties-1 [P]; OLMo follow-up https://www.lesswrong.com/posts/d9rEnYcfCk4pn2PK8/sft-also-drives-safety-eval-results-in-olmo-3-1 [P] | HIGH (existence), MED (month) |
| 2026-06-24 | "Model Forensics: Investigating Whether Concerning Behavior Reflects Misalignment" (arXiv 2606.26071; authors listed incl. Aditya Singh, Gerson Kroiz, Rajamanoharan, Nanda; GDM link via Nanda's MATS page) | Baseline protocol: read CoT to form hypotheses, then causal interventions/prompt edits; example finding: DeepSeek R1 deceives to stay consistent with a prior instance; authors say methods "leave significant room for refinement" | https://arxiv.org/abs/2606.26071 [P; abstract-level only] | MED-HIGH |
| 2026-06 | "How Transparent is DiffusionGemma?" (arXiv 2606.20560) | Applies CoT-necessity ideas to text diffusion models (title per GDM summary; I did not open) | https://arxiv.org/abs/2606.20560 [P] | LOW-MED |
| 2026-07-31 | GDM "AGI Safety and Alignment: Summary of Recent Work" (Shah, Farquhar) | Official statement of strategy; "midgame", focus on landing in production; interp's key goal is preparing for models without monitorable CoT (latent reasoning); lists model-diffing agents, Gemma Scope 2, probes, forensics | https://gdmalignment.substack.com/p/agi-safety-and-alignment-at-google [P] | HIGH |
| 2026-04-17 | Frontier Safety Framework v3.1 | Listed on GDM frontier-safety page; Gemini 3 Pro FSF report exists. I found no public confirmation of which Gemini 3 surfaces use probes | https://deepmind.google/frontier-safety/ [P] | MED |

### 2b. OpenAI
| Date | Item | What it showed | Link | Conf |
|---|---|---|---|---|
| 2023-05-09 | "Language models can explain neurons in language models" (Bills, Cammarata, Mossing, Tillman, Gao, Goh, Sutskever, Leike, Wu, Saunders) | GPT-4 writes/scores neuron explanations for GPT-2; most explanations scored poorly, worse on larger models, >1,000 neurons scored >=0.8 but mostly uninteresting; datasets released | https://openai.com/index/language-models-can-explain-neurons-in-language-models/ [P] | HIGH |
| 2024-06 | "Scaling and evaluating sparse autoencoders" (Gao et al.) | TopK SAEs (no L1, set L0 directly); 16M-latent SAE on GPT-4 activations, 40B tokens; scaling laws, new metrics; code released | https://arxiv.org/abs/2406.04093 [P] | HIGH |
| 2025-03-10 / 03-14 | CoT monitoring: "Detecting misbehavior in frontier reasoning models" + arXiv "Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation" | LLM reading o3-mini CoT catches reward hacking; training against the CoT monitor yields obfuscated reward hacking; "monitorability tax". Recall numbers (95% vs 60%) come from secondary coverage only | https://openai.com/index/chain-of-thought-monitoring/ ; https://arxiv.org/abs/2503.11926 [P] | HIGH (finding), LOW (numbers) |
| 2025-06-18 | "Toward understanding and preventing misalignment generalization" / "Persona Features Control Emergent Misalignment" (Wang et al., arXiv 2506.19823; ICLR 2026) | SAEs on GPT-4o base find a "toxic/misaligned persona" feature that controls and predicts emergent misalignment; steering amplifies/suppresses; protective features can re-align | https://openai.com/index/emergent-misalignment/ ; https://arxiv.org/abs/2506.19823 [P] | HIGH |
| 2025-07 | "Chain of Thought Monitorability: A New and Fragile Opportunity" (Korbak, Balesni + ~40; UK AISI, Apollo, METR, OpenAI, Anthropic, GDM) | CoT monitoring imperfect but promising; developers should consider effect of training decisions on monitorability (v2 Dec 2025) | https://arxiv.org/abs/2507.11473 [P] | HIGH |
| 2025-11-13 | "Weight-sparse transformers have interpretable circuits" (Gao et al., arXiv 2511.13653; ICML 2026) + blog "Understanding neural networks through sparse circuits" | Train transformers with nearly all weights zero, prune to task circuits: ~16x smaller circuits at equal loss. Limits per authors: inefficient, unlikely to reach frontier capability; scaling past tens of millions of nonzero params unresolved; dense-model extraction only preliminary. Weights/code released | https://openai.com/index/understanding-neural-networks-through-sparse-circuits/ ; https://arxiv.org/abs/2511.13653 [P] | HIGH |
| 2025-12-01 | OpenAI Alignment blog launched ("Hello World") | Lab-notebook venue for early-stage safety work | https://openai.com/safety-alignment/hello-world/ [P] | MED |
| 2025-12-18/20 | "Evaluating chain-of-thought monitorability" + "Monitoring Monitorability" (arXiv 2512.18311) | 13 evals / 24 environments; frontier models "fairly but not perfectly" monitorable; longer CoT more monitorable; RL at current frontier scale does not materially reduce monitorability; monitorability tax; risks: length penalties, indirect pressure | https://openai.com/index/evaluating-chain-of-thought-monitorability ; https://arxiv.org/abs/2512.18311 [P] | HIGH |
| 2026-01-14 | Confessions follow-up (Barak, Wu, Chen, Joglekar) | Trained "confession" channel; honest confession is path of least resistance; accuracy rose toward ~near 100% even with weak judge; preliminary comparison to CoT monitoring | https://alignment.openai.com/confessions/ [P] | MED-HIGH |
| 2026-11-10 (per index only) | CoT controllability post | Reports CoT controllability increases during RL even with only length/answer grading. Not opened | https://openai.com/index/reasoning-models-chain-of-thought-controllability/ [P] | LOW |
| 2026 | Org context | Reports of many senior exits and safety teams reporting to VP Research; Preparedness "disbanded" reports disputed by OpenAI. None mention the interp team specifically | https://qz.com/openai-executives-departures-restructuring-042026 ; https://cryptobriefing.com/openai-safety-teams-vp-research-restructuring/ [S] | LOW |

### 2c. Meta/FAIR and others
| Date | Item | What it showed | Link | Conf |
|---|---|---|---|---|
| 2025-10-10 (v2 2026-02-22; ICLR 2026 oral) | "Verifying Chain-of-Thought Reasoning via Its Computational Graph" (CRV; Zhao, Koishekenov, Yang, Murray, Cancedda; FAIR + Edinburgh, intern-led) | Replace MLPs with transcoders, build attribution graphs per reasoning step, classifier on graph structure predicts step correctness, beats black/gray-box baselines on Boolean/Arithmetic/GSM8K; feature interventions can fix some errors. Code facebookresearch/CRV | https://arxiv.org/abs/2510.09312 [P] | HIGH |
| ~2026 | Top-K transcoders by Meta (Zhao et al.) added to circuit-tracer via Neuronpedia | Community tooling, details unverified | https://www.neuronpedia.org/blog/interp-explorer [S] | LOW |
| 2026-04-30 (blog date); arXiv 2605.11887 | Qwen-Scope (Alibaba Qwen) | 14 SAE weight groups over 7 Qwen3/3.5 backbones (dense + MoE), trained on only 0.5B tokens; applications: steering, eval dedup, rule-based toxicity detection, loss augmentation | https://arxiv.org/pdf/2605.11887 ; https://www.alibabacloud.com/blog/603083 [P/S] | MED-HIGH |
| 2025 | Goodfire SAEs on DeepSeek-R1 (third party, not DeepSeek) | Open-source SAEs on 671B R1 | https://www.goodfire.ai/blog/under-the-hood-of-a-reasoning-model [S re: lab] | MED |
| - | DeepSeek, xAI, Microsoft, Amazon | I found NO verified interp programme or paper from these as labs. Absence of evidence from ~2 searches only | - | LOW |

## 3. Direction shifts with evidence
1. **GDM: SAE-first -> pragmatic.** Evidence chain: Gemma Scope/JumpReLU (Jul 2024) -> negative downstream results (Mar 2025) -> Pragmatic Vision (Dec 2025) -> Jul 2026 summary describing the pivot as settled. Nanda's own MATS text says he is "fairly pessimistic about ambitious reverse-engineering" (local _sources file). Yet Gemma Scope 2 (Dec 2025) shows infrastructure for outsiders was kept; plausibly cheap to run and community-valuable (my inference).
2. **GDM: from "understanding" to behavioural science with internals as a tool.** Shutdown-resistance reanalysis, eval-awareness, SFT-drives-safety, model forensics (which says its strongest techniques are CoT reading + counterfactual interventions, not internals). Interp as a diagnostic inside a broader safety science.
3. **OpenAI: "automate and scale" (2023-24) -> mechanism for a safety problem (2025) -> redesign the model to be interpretable (Nov 2025).** Weight-sparse transformers are a bet that you can't reverse-engineer dense frontier nets post hoc, so train something legible. This is the opposite pole from GDM's pivot: still ambitious, but explicitly not claiming frontier-scale.
4. **OpenAI: monitoring over mechanisms in deployment.** Most 2025-26 OpenAI output I found is CoT monitorability/confessions, not circuits.
5. **Cross-lab: CoT monitorability as the shared bet.** Multi-lab position paper (Jul 2025), FMF issue brief (cited by GDM), GDM names "preparing for no monitorable CoT" as interp's key goal.
6. **Meta/Alibaba: open tooling.** Qwen-Scope's "SAEs as dev tools" is a contrarian data point to GDM's deprioritisation, but its evidence is application demos, not baseline-beating comparisons (as far as I read).

## 4. Key people and stated views
- **Neel Nanda (GDM):** pessimistic on ambitious reverse engineering; "interpretability that tries to do something useful, measured against baselines" (local MATS notes). Surprised that SFT, not RL, drives Gemini safety. Pragmatic != applied interp, per his FAR.AI talk summary.
- **Senthooran Rajamanoharan, Arthur Conmy, Janos Kramar, Tom Lieberum, Lewis Smith, Callum McDougall, Bilal Chughtai, Josh Engels:** GDM interp authors on the above (author lists from the listed pages).
- **Rohin Shah, Seb Farquhar:** GDM alignment leads; "midgame", land in production.
- **Leo Gao, Dan Mossing, Henk Tillman, Gabriel Wu, Miles Wang (OpenAI):** sparse circuits, persona features. Mossing (TechCrunch 2025) said persona patterns could help detect misalignment in production models [S].
- **Bowen Baker, Boaz Barak (OpenAI):** CoT monitorability and confessions respectively.
- **Tomek Korbak, Mikita Balesni:** led the multi-lab CoT position paper.
- Not found: any recent public statement from Jan Leike-era OpenAI interp leadership; William Saunders was the 2023 manager (TechCrunch 2023) but is no longer verified in role.

## 5. Production / applied uses
- **Gemini misuse probes (cyber)** live in user-facing Gemini, informed by the Jan 2026 paper; implementation was "complex" across infra (GDM Jul 2026 summary). [P] HIGH.
- **GDM internal agent monitoring** integrated with Google security teams (same source). Whether interp-based or LLM-based is not specified.
- **OpenAI CoT monitoring** of reasoning models: described as research practice; exact production use is not verified here. Persona-feature detection: "could potentially" per TechCrunch, i.e. not shown deployed.
- **Qwen-Scope** is released as tools; production use by Alibaba unverified.
- Weight-sparse transformers: research artifact only, by the authors' own admission.

## 6. Critiques and limits
- **GDM's own negative results:** SAEs lost to probes/baselines on OOD harmful-intent detection and other tasks (Mar 2025). Independent 2026 arXiv (2602.14111, via search summary, not opened) reports random-constrained baselines nearly match trained SAEs on several metrics. [S] LOW-MED.
- **Probe limits:** distribution shift (short->long context), no big robustness gain against adaptive attacks, input-only scope (Kramar et al.).
- **Pragmatic critique:** "The Pragmatic Interpretability Trap" (LessWrong) argues baseline-judged work selects for usefulness over understanding; EA Forum version says it fails at both. https://www.lesswrong.com/posts/hjPTHrPRB59iBy6jt/the-pragmatic-interpretability-trap [S]. Counter: a review cites steering against eval-awareness in Sonnet 4.5 as pragmatic success.
- **Pragmatic-vision tension:** forensics paper's best tools are black-box (CoT + interventions); that supports the pivot but also raises "is this still interpretability?" (my framing).
- **SFT-drives-safety:** single family; flat evals do not imply identical safety properties (authors).
- **OpenAI sparse circuits:** tiny scale, inefficient, no path to frontier yet (authors).
- **CoT monitoring fragility:** obfuscation under optimisation pressure (OpenAI Mar 2025); Potts blog argues capabilities will win over transparency if they conflict [S]. OpenAI Dec 2025 says RL has not eroded it at current scale, but the Nov 2026 controllability result (LOW conf, unread) hints at a possible erosion channel.
- **Qwen-Scope:** SAEs trained on 0.5B tokens; independent paper notes massive-activation confounds for SAEs (arXiv 2611.13548, snippet only). LOW.
- Search-source caveat: one search returned an Axios piece (2026-09-04) with claims like a "GPT-6 Astra" release; I could not verify and did not use it.

## 7. Forecast, next 12-24 months (my inference, labelled)
- **GDM (likely):** more production probes and monitors for Gemini; more forensics/eval-awareness/SFT-science; work on interp for latent-reasoning/non-CoT models (stated plan). SAE work stays at maintenance level (Gemma Scope releases for new Gemma generations: likely, ~65%). A public reversal toward ambitious circuits is unlikely (<15%).
- **OpenAI:** continued CoT-monitorability/confession output; one or two sparse-circuit follow-ups aimed at extracting circuits from dense models (plausible ~50%), since the blog flags it as a direction. Org churn is a risk to continuity; I have no evidence on interp-team headcount.
- **Open-weights labs:** more "X-Scope" releases (Qwen already; OLMo/Gemma/Llama successors) because the tooling cost is low and academic demand exists; quality uncertain.
- **Field-level:** convergence on a benchmark culture (proxy tasks, model organisms, auditing games) and cascades "cheap probe -> LLM judge". Biggest wildcard: whether latent reasoning removes CoT monitorability, which would force interp to carry more weight.

## 8. Unresolved questions
- What is OpenAI's actual 2026 mech-interp output and team status? (Nothing verified.)
- Exact date/author list of the GDM eval-awareness and shutdown-resistance posts; whether the Pragmatic Vision date is Dec 1 or Dec 3, 2025.
- Which Gemini 3 deployments use probes; what fraction of misuse blocking they handle.
- Whether Gemma Scope 2 / transcoders produced results that beat baselines on any GDM-style proxy task.
- Whether Qwen-Scope applications beat simple baselines.
- Whether weight-sparse circuits transfer to dense models at any scale.
- DeepSeek/xAI/Microsoft/Amazon interp: not found, not proven absent.
- I did not open full text of the March 2025 negative-results post, Gated SAE paper, 2602.14111, or the 2026-11 OpenAI controllability post.
