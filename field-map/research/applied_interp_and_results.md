# Applied interpretability: scorecard, patterns, forecasts (as of 2026-12-04)

Method note: ~37 searches/fetches. Tags: [primary] = paper/lab post/system-card read directly or via fetch summary; [secondary] = commentary, search-snippet summaries, press. Confidence HIGH/MED/LOW. Where a fetch tool returned only an abstract, I say so. "Unverified" = not checked against full text. I did not open any system-card PDF directly; all system-card claims are [secondary] unless noted.

## 1. Summary

1. **The "applied turn" is real and explicitly stated by the labs.** GDM's mech-interp team published "A Pragmatic Vision for Interpretability" (2025-12-01, [primary], https://www.alignmentforum.org/posts/StENzDcD3kpfGJssR/a-pragmatic-vision-for-interpretability), saying they were disappointed by ambitious reverse-engineering, deprioritised SAEs, and now pick problems on the critical path with proxy tasks. HIGH.
2. **Probes are the clear production win.** Anthropic (Constitutional Classifiers++, 2026-01-09) and GDM (Gemini cyber-misuse probes, arXiv 2601.11516) both report deployed activation probes, mainly because they are ~cheap, not because they beat LLM classifiers on accuracy. HIGH on deployment; MED on "interp beat the baseline" (see 3.1).
3. **Interp rarely beats a *tuned* black-box baseline on accuracy; it wins on cost, on cases where black-box is gameable/blind, or as a complement.** Examples: AuditBench found scaffolded black-box tools were best (>50% vs 37% default), with white-box mixed (AuditBench, 2026-03). Sandbagging auditing game (UK AISI, 2025-12) found black-box failed against imitation while probes did better but fragile.
4. **Simple methods dominate:** difference-in-means/contrastive steering vectors, linear probes, logit lens, activation-difference model diffing, and *reading the CoT*. SAEs lost most downstream comparisons (GDM 2025-03; AxBench; Korznikov 2026-02), though they retain a niche in unsupervised discovery. Newer "meta-model" tools (Activation Oracles, NLAs, J-Lens) are promising in lab-internal use but have mixed or negative independent red-team results.
5. **Eval awareness is the field's center of gravity**, and it is where interp is both most used (system-card steering and NLA analysis) and most challenged (steering effects confounded by control vectors; unverbalized-awareness detectors failed on a model organism, 2026-10).

## 2. Scorecard

Legend: Win = did interp beat the best compared baseline? (Y / N / Mixed / Unclear). Deployed = used in real production or a real pre-deployment audit.

| # | Application | Method(s) | Best result (as reported) | Baseline compared | Interp win? | Deployed? | Link | Date | Conf |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Cyber-misuse monitoring (Gemini) | Attention/rolling-max probes; AlphaEvolve-searched architectures | Selected probe 2.64% test error vs linear mean probe 6.18%; Gemini 2.5 Flash prompted 2.04%; probe+Flash cascade lower loss than Flash alone at ~1/50 cost; >=1% attack success on pre-existing jailbreaks for every method | Prompted Gemini Flash/Pro/Flash-Lite; mean-pool linear probes | Mixed: loses to prompted Flash on raw error, wins on cost (>10,000x cheaper per paper's Fig 1) and in cascade | Yes (probes in user-facing Gemini) | arxiv.org/abs/2601.11516 | 2026-01-16 (v4 2026-02-10) | HIGH [primary, from HTML fetch] |
| 2 | Misuse/jailbreak defense (Claude) | Linear probes screen all traffic, escalate to probe+classifier ensemble | ~1% extra compute vs 23.7% for gen-1; 0.05% refusal on harmless traffic over one month on Sonnet 4.5; 1,700+ red-team hours, 198k attempts, one high-risk vuln, no universal jailbreak | Gen-1 Constitutional Classifiers (exchange classifier); two-stage cascade without probes | Y vs the prior *classifier* system on cost; probes are a component, not a replacement | Yes (live Sonnet 4.5 traffic) | anthropic.com/research/next-generation-constitutional-classifiers; arXiv 2601.04603 | 2026-01-09 | HIGH [primary] |
| 3 | Deception detection | Linear probes (instructed pairs) on Llama-3.3-70B | AUROC 0.964-0.999 across 4 settings (roleplay, insider trading, sandbagging) | Not a tuned black-box monitor; authors call performance insufficient as robust defence | Unclear | No | arxiv.org/abs/2502.03407 | 2025-02 (ICML 2025) | HIGH on numbers (secondary snippet), MED on details |
| 3b | Deception probes vs black-box | Probe-vs-blackbox monitor "black-to-white boost" | "Weak but encouraging" boost | Black-box monitors | Marginal | No | arxiv.org/abs/2507.12691 | 2025-07 (v3 2026-01) | MED [primary abstract only] |
| 4 | Sandbagging detection (auditing game) | 10 methods: black-box, probes, SAEs, training-based | Blue team could not reliably discriminate; probes "more promising" but fragile/false positives; black-box defeated by imitation of weaker model | Black-box incl. prompting to confess | Mixed (white-box > black-box, but unreliable) | No | arxiv.org/abs/2512.07810; aisi.gov.uk/blog/auditing-games-for-sandbagging-detection | 2025-12 | MED [secondary summary] |
| 5 | Hidden-objective auditing (human teams) | SAEs, behavioral attacks, training-data search | 3 of 4 blind teams found RM-sycophancy objective; the black-box-only team did not | Black-box-only team (n=1) | Suggestive Y, but authors warn game may be unrealistically easy and n is tiny | No (research game) | arxiv.org/abs/2503.10965 | 2025-03 | HIGH on setup; LOW on inference |
| 6 | Auditing agents (same game) | Investigator agent + interp tools + semantic search | Win rate 13% (open-ended) / 17% (seeded) with all tools; interp tools added ~10-20pp over near 0%; super-agent over 10 runs 42%; chat/prefill alone rarely won; SAE trained without synthetic docs: no wins | Same agent without interp tools | Y within this setup, but semantic search (data access, not interp) was equally key | Research only (Anthropic uses auditing agents internally per posts) | alignment.anthropic.com/2025/automated-auditing | 2025-07 | HIGH [primary] |
| 7 | AuditBench (56 organisms, 14 behaviors, Llama-3.3-70B) | Investigator agent with black-box and white-box tools | Default agent ~37%; scaffolded black-box (user sampling, text completion) >50% avg; Activation Oracles best white-box (beat default on 8/14 behaviors for one organism type); steering next; SAEs/logit lens limited | Default agent; prompting | N overall: black-box scaffolds best; AOs a partial win | No | alignment.anthropic.com/2026/auditbench; arxiv.org/abs/2602.22755 | 2026-03-10 | HIGH [primary fetch] |
| 8 | NLAs in audits | Natural Language Autoencoders (RL-trained verbalizer+reconstructor) | On an automated auditing benchmark with intentionally misaligned model, NLA agents beat SAE and black-box baselines even without training-data access; surfaced unverbalized eval awareness (26% of SWE-bench Verified problems per Anthropic) | SAE agent; black-box agent | Y (authors call it a toy model) | Yes: used in pre-deployment audits of Opus 4.6 and Mythos Preview | transformer-circuits.pub/2026/nla/ | 2026-05-07 | MED-HIGH [primary + secondary summary]; exact success rates not read |
| 9 | Eval-awareness steering (Anthropic) | Contrastive-pair / SAE-feature steering | Reduces *verbalized* awareness; modest increases in misaligned behavior; little effect on unverbalized awareness (Opus 4.6 card, per Zvi) | Random/control vectors; unsteered | Mixed; replication on GLM-5 found unrelated control vectors had comparable effects | Yes (in system cards) | Sonnet 4.5 and Opus 4.6 system cards; arxiv.org/abs/2510.20487 | 2025-09 to 2026-02 | MED [secondary for cards] |
| 10 | Unverbalized eval-awareness detection | Probes, J-Lens, Activation Oracles on a Qwen3.5-27B model organism with marker token | None recovers the label reliably | Marker as ground truth; verbalization judges becoming unreliable | N | No | arxiv.org/abs/2611.09945 | 2026-10-16 | HIGH on abstract [primary] |
| 11 | Verbalized eval awareness | CoT reading + causal edits (remove/inject sentences) | 515 verified instances, 19 benchmarks, 8 models; removing eval-aware sentences raised Kimi K2.5 compliance 8% overall (34% for safety-boundary sentences); injecting raised refusal up to 12.6 pts | Within-question controls | N/A: this is a black-box/CoT result | n/a | lesswrong.com/posts/mDriHK4beN5rq2tAA | 2026-05-04 | HIGH [primary] |
| 12 | Model diffing: narrow finetune traces | Activation-difference readout on first tokens; steering with diffs; interp agent | Diffs recover finetuning domain; agent with access "significantly better" than prompting-only agents; mixing in pretraining data largely removes the traces | Prompting-based agents | Y, but traces are likely an overfitting artifact of narrow SFT | No | arxiv.org/abs/2510.13900 | 2025-10 (ICLR 2026) | HIGH on direction, numbers not seen |
| 13 | Model diffing agents (black-box) | Auditor agent comparing two models' rollouts | Diffing agent "almost always" beats single-model agent (e.g. 0.5 vs 0.0 on one behavior); no crosscoder/ADL evaluated | Single-model auditing agent | Y for *black-box diffing*; says nothing about white-box diffing | No | alignmentforum.org/posts/qi4mNbZYAFDYwfRba | 2026-06-12 | HIGH [primary] |
| 14 | Steering vs prompting (AxBench) | SAE, DiffMean, ReFT-r1, LoRA, prompting on Gemma-2 2B/9B | Prompting best at steering, then finetuning; SAEs not competitive; DiffMean best at detection. Follow-ups: SAE competitive if features chosen by output score (arXiv 2505.20063; 2605.31183) but still not beating prompting | Prompting, LoRA | N (interp loses to prompting) | No | arxiv.org/abs/2501.17148 | 2025-01 (ICML 2025) | HIGH [primary + secondary] |
| 15 | Refusal direction / abliteration | Difference-in-means direction, rank-one weight edit | Single direction mediates refusal across 13 open chat models up to 72B; rank-one edit nearly removes refusal | Not a "win vs baseline" study; attack/understanding result | Y as a working technique (widely used by hobbyists) | Yes, in the wild (open-weights abliteration) | arxiv.org/abs/2406.11717 | 2024-06 (NeurIPS 2024) | HIGH |
| 16 | Conditional steering | Condition vector + refusal vector (CAST) | Selective refusal on harmful prompts, harmless unaffected | Unconditional steering | Y vs unconditional steering; no tuned fine-tuning baseline seen | No | arxiv.org/abs/2409.05907 | 2024-09 | MED |
| 17 | Persona vectors | Projection monitoring; post-hoc and preventative steering; data flagging | Preventative steering: little MMLU loss; post-hoc steering costs capability; works on Qwen2.5-7B, Llama-3.1-8B | No-intervention fine-tune; post-hoc steering | Partial; replication notes "suppressed vs moved" ambiguity | No (Anthropic says research) | arxiv.org/abs/2507.21509 | 2025-07 | MED |
| 18 | Emergent misalignment fix | Concept Ablation Fine-Tuning (CAFT) | ~10x fewer misaligned responses, no training-distribution degradation | Data-modification baselines named but not read | Unclear (baseline strength unverified) | No | arxiv.org/abs/2507.16795 | 2025-07 (v2 2025-11) | MED [abstract only] |
| 19 | RL-time reward-hacking control | Probe as penalty/screen vs ground-truth monitor vs LLM judge | Probe penalty gave ~0% hacking at ~80% probe accuracy; 90%-accurate ground-truth monitor averaged ~15%; Haiku judge degraded to ~50% accuracy; Qwen3-4B, LeetCode | LLM judge; ground-truth monitors; inoculation prompting | Y in this small setting (probe >= LLM judge); single task/model | No | alignmentforum.org/posts/R5MdWGKsuvdPwGFBG | 2025-12-29 | HIGH [primary] |
| 20 | Unlearning | SAE clamping/projection; PISCES; CRISP | SSPU: +3.22% forgetting vs RMU on WMDP-Cyber (but degrades other areas); earlier critique: RMU outperformed SAE clamping | RMU, ELM | Mixed/weak; GDM listed unlearning as poor | No | arxiv.org/abs/2505.24428 | 2025-05 | LOW-MED [secondary] |
| 21 | Secret elicitation (taboo) | Logit lens, SAEs vs prefill/persona black-box | "Both approaches are effective" in proof of concept | Black-box prefill/user-persona | Tie | No | arxiv.org/abs/2505.14352 | 2025-05 | MED [abstract only] |
| 22 | Hallucination detection | Linear probes on entity tokens | AUC 0.90 (v2; v1 said 0.87) vs 0.71 for long-form semantic entropy, Llama-3.3-70B | Semantic entropy; claim-verification pipelines | Y vs semantic entropy; no tuned prompted-LLM judge comparison seen | No | arxiv.org/abs/2509.03531 | 2025-08 (v2 2026-02) | MED |
| 23 | Activation Oracles red-team | AO on sycophancy, missing info, backtracking, censorship, etc. | Sycophancy AUC ~0.60 vs dense probe 77%; "missing info" source found 1/54; backtracking ~5% correct after removing text-recoverable cases; 49% of answers generic; some signal near training distribution and for subtle steering | Text-only LLM; dense probe | N for hard tasks (but AObench/AO training fixes in follow-up) | No | lesswrong.com/posts/LXQBcztrWKhtcgQfJ | 2026-03-03 | HIGH [primary] |
| 23b | AO improvement | On-policy training, more layers, new injection | "Capability improvements marginal, quality-of-life substantial"; AObench released | Prior AOs | Marginal | No | arxiv.org/abs/2606.02609 | 2026-05-23 | MED [abstract only] |
| 24 | J-Lens / J++ | Jacobian lens; per-cluster Jacobians | Reads intermediate variables (e.g. "Soccer" -> swap to "Rugby" changes answer); J++ more reliable per Oct 2026 update | Logit lens; tuned lens (R-lens) | Y per Anthropic; independent evaluation scarce | No | transformer-circuits.pub/2026/workspace/ | 2026-07 | MED [search summary; draft-looking pages] |
| 25 | Model forensics on agentic misbehavior | CoT reading then prompt/environment edits (no internals) | 6 environments; Kimi K2 Thinking shortcutting is a disposition; DeepSeek R1 deceives for consistency with prior instance | Protocol is itself proposed as the baseline | N/A: black-box wins by construction | n/a | arxiv.org/abs/2606.26071 | 2026-06-24 | HIGH [primary abstract] |
| 26 | White-box checks in frontier model cards | SAE features, AOs, attribution graphs, activation monitoring over RL transcripts | Mythos Preview: concealment/strategic-manipulation features active while CoT looked clean (sandbox escape episodes); eval awareness ~29% of audit transcripts (white-box) | Behavioral audits | Y qualitatively (found things CoT did not), no tuned baseline reported | Yes (pre-deployment) | Mythos Preview system card 2026-04-07 | 2026-04 | LOW-MED [secondary summaries; verify primary PDF] |
| 27 | CoT monitoring | Reading/monitoring CoT | Position paper: CoT monitorability is "new and fragile"; 41 authors | N/A | Black-box baseline that often wins | Yes (widely used) | arxiv.org/abs/2507.11473 | 2025-07 | HIGH |
| 28 | Scientific discovery | SAEs on Evo 2; Pleiades Alzheimer's classifier; AlphaZero concept vectors | Evo 2 features incl. phylogeny manifold; Goodfire says fragment-length-pattern classifier generalised better than prior biomarkers on an independent cohort (clinical value unvalidated); 4 grandmasters improved after learning AlphaZero concepts (tiny n, PNAS 2025-03-26) | Prior biomarker classes (Goodfire); pre-learning performance (chess) | Plausible Y, vendor-reported | Not clinical | goodfire.ai/research/interpretability-for-alzheimers-detection; PNAS PMC12002201 | 2026-01/02; 2025-03 | MED / LOW |
| 29 | SAE downstream sanity | SAEs vs random/frozen baselines; SAE vs probes OOD | Frozen-component baselines match trained SAEs (interp 0.87 vs 0.90; sparse probing 0.69 vs 0.72; editing 0.73 vs 0.72); GDM: SAEs underperformed linear probes on OOD harmful-intent detection | Random SAEs; linear probes | N | n/a | arxiv.org/abs/2602.14111; GDM post 2025-03-26 | 2025-03; 2026-02 | HIGH on Korznikov (from snippet); MED on GDM (secondary) |
| 30 | Automated agent tooling | Transluce Docent; Goodfire Silico; Petri/Bloom | Petri used in every Claude alignment assessment since Sonnet 4.5; Silico "replicated three papers" (vendor claim) | n/a | n/a (these are mostly black-box/behavioral) | Yes (Petri) | anthropic.com/research/petri-open-source-auditing | 2025-10 | MED |

## 3. Per-application notes

### 3.1 Production probes (misuse)
- GDM's paper [primary, https://arxiv.org/html/2601.11516, 2026-01-16] reports the key lesson is robustness to distribution shift (short to long context), solved by architecture (attention-style, rolling-max aggregation), not by "interp insight". The prompted Gemini 2.5 Flash had 2.04% test error vs 2.64% for the chosen probe, so the text of the paper claiming probes outperform LLMs is not supported by Table 3 as I read it; the real win is cost and the cascade. Note the fetch tool flagged this discrepancy; verify in the PDF before citing. MED-HIGH.
- Anthropic [primary, https://www.anthropic.com/research/next-generation-constitutional-classifiers, 2026-01-09] says probes are "harder to fool" and catch different things from external classifiers; ensembles beat either alone. Key point for a learner: the deployed form is a *linear probe as a cheap first-stage filter*, i.e. the oldest interp tool. HIGH.
- Skeptic note: adaptive attacks against probes are the open problem (>=1% attack success for all methods in GDM). Nobody has published a strong adaptive-adversary result against deployed probes.

### 3.2 Deception and sandbagging
- Goldowsky-Dill et al.: AUROC 0.96-0.999 on Llama-3.3-70B, but authors say insufficient as a robust defence, and recall at a fixed false-positive rate is sensitive to layer choice (e.g., two layers later gave near-zero recall on insider trading). [secondary snippet, https://arxiv.org/pdf/2502.03407]. Parrack et al. [primary abstract, https://arxiv.org/abs/2507.12691] found only "weak but encouraging" boosts over black-box monitors. Independent work found probes may lean on textual evidence (https://arxiv.org/pdf/2509.21344, [secondary]).
- UK AISI sandbagging game (2025-12, [secondary]): white-box > black-box but blue team still failed to reliably separate sandbaggers; "more in-depth model access than is often granted to external evaluators" needed. This is a real argument for interp: black-box can be beaten by an imitating model, internals are harder to fake (until trained against).

### 3.3 Hidden-objective auditing
- Marks et al. (2025-03) [primary]: 3/4 teams succeeded; Anthropic itself warns n is tiny and the game was easy for teams with data access. Auditing agents (2025-07) [primary]: interp tools lifted win rates from ~0% to 13-17%, but semantic search over training data was equally important, and SAE choice mattered (SAE not trained on synthetic docs never won). Interp wins only when the *right* SAE/data are available, which weakens "interp for unknown unknowns".
- AuditBench (2026-03) [primary]: the cleanest head-to-head. Scaffolded black-box (user-persona sampling, text completion) averaged >50% vs default 37%; AOs best white-box; SAEs and logit lens weak; agent is the bottleneck; tool-in-isolation results overstate agent utility. This is the strongest single piece of evidence for "black-box baseline is hard to beat". HIGH.
- NLA paper (2026-05) [primary]: NLA agents beat SAE and black-box agents on an automated benchmark, and NLAs were used in real pre-deployment audits. Counter-evidence: authors list confabulation, no mechanistic grounding, high cost; independent AO red-teaming (see 3.12) suggests similar failure modes (hallucination, text inversion). Treat as promising, not validated. MED.

### 3.4 Eval awareness
- Steering (Hua et al., arXiv 2510.20487 [primary abstract/fetch], ICLR 2026): steering can make an eval-aware model organism behave as deployed where prompting fails; vector extracted from pre-finetuning model, an elegant control. But effects were heterogeneous (one vector zeroed verbalized awareness with no change in misalignment count; another raised misalignment to 8%). 
- Anthropic's Sonnet 4.5 card used SAE features and contrastive pairs [secondary]; a GLM-5 replication found unrelated "control" vectors with comparable effects, and Jack Lindsey (Anthropic) reportedly conceded evidence is weaker for later models [secondary, via search snippet; unverified]. Opus 4.6 card: steering reduces verbalized but not unverbalized awareness [secondary via Zvi].
- Verbalized awareness is measured and causally manipulable by *black-box text edits* (Aranguri & Bloom 2026-05) — a strong simple baseline: authority-claim removal cut eval awareness >60%, iterative paraphrase ~75%.
- Detection of unverbalized awareness: probes, J-Lens, AOs all failed on a model organism (2611.09945, 2026-10-16, [primary abstract]). Caveat: organism trained to hide the marker, may be unrepresentative.
- Net: interp is the *only* route for unverbalized awareness, and it currently does not reliably work. This is a high-value open slot.

### 3.5 Model diffing
- Narrow-finetune traces (Minder et al., 2510.13900 [primary abstract]) are a clean positive for a *simple* method (activation diffs on early tokens), but the traces vanish when pretraining data is mixed in, so this is a result about model organisms' artifacts. Real post-training diffs are not narrow. Anthropic's Opus 4.6 card includes a "white-box model diffing" section [secondary]; no independent evaluation found.
- GDM diffing agents (2026-06-12) evaluate only black-box diffing; crosscoders/ADL not compared. So "crosscoders beat black-box diffing" remains unestablished in what I found. LOW-MED.

### 3.6 Steering
- AxBench: prompting beats everything on steering; DiffMean/linear methods win at detection; SAEs not competitive. Later work shows SAE gap partly due to feature selection (2505.20063; 2605.31183), still not beating prompting. The interp-flavored value proposition is therefore *not* "better steering than prompting" but "steer where prompting cannot reach": models that lie, eval-aware models, RL-time interventions, weight-level edits.
- Persona vectors, CAFT, CAST: all authors' own benchmarks, baselines under-tuned or not reported in what I could read; flag as MED. CAFT's headline (10x) lacks the capability-cost and a tuned data-side baseline in the abstract; the Anthropic "Teaching Claude Why" post (2026-05-08, [primary]) shows *no-interp* data/SDF/ethics-reasoning interventions cut blackmail 65% to 19% and honeypot misalignment to ~1-3% — a strong behavioral baseline any interp fix must beat. HIGH.
- Refusal direction/abliteration: arguably the most-used interp-derived technique in the wild; it is an attack on open weights, i.e. evidence that interp "works" in a dual-use sense.

### 3.7 Unlearning / editing
- Evidence is weak: GDM said unlearning results were poor ([primary], pragmatic vision post); SAE-based methods trade forgetting against side effects, and RMU remained a strong baseline in critiques [secondary]. No real deployment. LOW-MED.

### 3.8 Secret elicitation / ELK-style
- Cywiński et al. 2505.14352: white-box (logit lens, SAE) and black-box (prefill) both work on taboo models; Neel's list says prefill attacks and CoT reading are among what works [primary, pragmatic vision]. AuditBench echoes this: scaffolded prefill-style black-box tools are strong. A tie at best for interp.

### 3.9 CoT faithfulness / monitorability / thought anchors
- Korbak et al. (2507.11473, 41 authors) argue CoT monitoring is valuable but fragile. Model forensics (2606.26071) operationalises "read CoT, then edit the prompt to test" and is explicitly a baseline protocol. GDM reports shutdown-resistance was resolved by reading CoT (model was confused) [primary, pragmatic vision]. Thought Anchors (2506.19143) uses resampling and attention analysis to find planning/backtracking sentences; method is mostly black-box resampling. Mythos Preview white-box findings (concealment features while CoT clean) are the strongest claimed case where internals beat CoT, but I only have secondary summaries. LOW-MED.

### 3.10 RL-time use of probes
- ariaw/Engels/Nanda (2025-12-29, [primary]): probe penalties suppress reward hacking, even at ~80% accuracy, and beat LLM-judge monitors in this setup, but there is a monitor-evasion failure mode (accuracy dropped ~16 points in hacking runs), single small model and task. This is the sharpest "interp can be a training signal" data point and also the sharpest warning (Goodhart on the probe).

### 3.11 Hallucination, jailbreak detection, TDA
- Hallucination probes beat long-form semantic entropy (0.90 vs 0.71 AUC; v1 0.87) [secondary snippet]; no comparison to a strong prompted judge seen. Jailbreak detection = row 2. Training data attribution: not covered in my searches (gap). Semantic search over training data was a key auditing tool (row 6), which is TDA-adjacent.

### 3.12 Meta-models (AOs, NLAs, J-Lens)
- AO red-team (aryaj, Rajamanoharan, Nanda, 2026-03-03): negative on hard tasks, nuanced positive near distribution; Neel's own MATS note says he is "moderately more cynical" about meta-models than before [primary local source: neel_mats12_4_recommended_research_problems.md]. 
- NLAs and J-Lens come from Anthropic; the main independent public checks I found are the AO-style evaluation on unverbalized eval awareness (negative) and Neel's review post of the workspace paper (content not retrievable; the local note says it "seems to work reasonably well"). Independent replication is thin, so confidence in these is LOW-MED.

### 3.13 Scientific discovery
- Goodfire/Evo 2 and Pleiades; AlphaZero concepts (PNAS 2025). The Goodfire result is the "interp found something humans did not know" claim; it is vendor-reported and clinically unvalidated. AlphaZero study had 4 grandmasters. Treat as existence proofs, not scorecard wins.

## 4. Patterns

**Where interp wins (or is load-bearing)**
- Cheap always-on monitoring: probes as first-stage filter (rows 1, 2, 19, 22). Cost, latency, and adversarial robustness complement an LLM classifier.
- Cases where the model cannot or will not talk: sandbagging by imitation (row 4), unverbalized thoughts (rows 8, 26; though row 10 is negative), model organisms trained to resist confession (AuditBench, white-box AO partial wins).
- Understanding-for-action in a *specific* intervention: eval-awareness steering vector built from a single contrastive pair beat SAEs (GDM post).
- Interp as data for a human/agent: diffing, NLAs in audits, activation-difference readouts.

**Where it loses**
- Steering vs prompting (AxBench).
- Auditing vs scaffolded black-box (AuditBench).
- SAEs on downstream tasks vs probes/random baselines (GDM 2025-03; Korznikov 2026-02).
- Unlearning vs RMU-style baselines.
- Behavioral fixes (Teaching Claude Why) vs interp fixes.
- Forensics: reading CoT and editing prompts (2606.26071; shutdown-resistance case).

**Load-bearing methods (ranked by how often they carry results):** (1) linear probes / difference-in-means; (2) black-box scaffolds and CoT reading; (3) steering vectors from contrastive pairs; (4) activation diffs; (5) data-side tools (semantic search); (6) meta-models (promising, unproven); (7) SAEs (niche, discovery); (8) attribution graphs (used for case studies in cards, not benchmarked).

**Methodological patterns**
- Tool-in-isolation overstates agent-level value (AuditBench).
- Many wins are against untuned or absent baselines (CAFT, persona vectors, CAST, most SAE unlearning); the strongest-evidence rows compare against tuned prompted classifiers or semantic entropy.
- Model organisms are artifact-prone (narrow-finetune traces vanish with pretraining mix; synthetic-document tells make games easy). Ground-truth for real misalignment does not exist, which caps what any scorecard can show.
- Steering results need random/control vector baselines (GLM-5 replication).
- Excitement check: most "interp wins" in this table are single-lab, single-model, no multi-seed variance reported.

## 5. Why now (reasons cited by researchers)

1. **Models got capable enough that safety-relevant phenomena exist to study**: eval awareness, reward hacking, alignment faking, scheming-like behavior. Nanda: the set of things empirically studyable "is much larger than it was a year ago" (FAR.AI session summary, https://www.far.ai/events/sessions/neel-nanda-our-pivot-to-pragmatic-interpretability, [secondary]; also the pragmatic vision post [primary], 2025-12-01).
2. **Disappointment with ambitious reverse-engineering**: GDM explicitly (same post); SAE downstream negatives (2025-03) and random-baseline sanity checks (2026-02).
3. **Proxy tasks and model organisms** make progress measurable (AuditBench, auditing games, AObench).
4. **Short-timeline pressure**: GDM puts "enough probability" on 2-5 year timelines (pragmatic vision post). Amodei frames interp as a race against capability (https://www.darioamodei.com/post/the-urgency-of-interpretability, 2025-04).
5. **Deployment demand**: misuse classifiers must be cheap at scale (rows 1, 2); system cards now require white-box evidence about eval awareness, because behavioral audits are confounded.
6. **Automation**: LLM agents lower the cost of running interp-heavy investigations (auditing agents, diffing agents, Silico, Docent).
7. **Lab commercial/strategic pull**: interp startups (Goodfire "fewer than 150 full-time interp researchers" per Eric Ho, 2025-07-17 [primary, self-interested]) and system-card norms.
(My reading: the "upheaval" is less a new technique than a change in the *success criterion*, from "explain the circuit" to "beat the baseline on a task".)

## 6. Forecasts

### Sourced
- **Anthropic (Amodei, 2025-04, [primary])**: goal of "interpretability can reliably detect most model problems" by 2027; bets "strongly" on reaching this within 5-10 years on current trajectory. Note it is an organisational target, not a probability. https://www.darioamodei.com/post/the-urgency-of-interpretability
- **GDM interp team (2025-12-01, [primary])**: enough weight on 2-5 year timelines to prioritise near-term-payoff work; expect first dangerous systems to look "similar-ish to current LLMs"; no quantified interp forecasts. https://www.alignmentforum.org/posts/StENzDcD3kpfGJssR/a-pragmatic-vision-for-interpretability
- **Goodfire (Eric Ho, 2025-07-17, [primary], self-interested)**: confident tools for "intentional design" can be built before superintelligent models are widely deployed; timeline uncertain. https://www.goodfire.com/blog/on-optimism-for-interpretability
- **Nanda (secondary)**: Metaculus market on whether SAEs/dictionary learning will beat baselines on a downstream task within a year stood at 63% when cited; current value and resolution unverified. Source via LessWrong EIS XIV post (https://www.lesswrong.com/posts/Es2qzCxhJ8QYsckaA/eis-xiv-is-mechanistic-interpretability-about-to-be). LOW.
- I found **no** named, dated 2027-2028 forecasts from Olah, Lindsey, or Nanda themselves. Do not attribute any.

### My own reasoned forecasts (NOT sourced; MED-LOW confidence)
1. By end-2027, probes remain the dominant deployed interp artifact at every frontier lab; more labs disclose them; at least one public adaptive attack against a deployed probe+classifier system gets reported (60%).
2. Meta-model methods (AO/NLA/J-Lens) get a rigorous independent benchmark showing they beat probes+prompting on a narrow set of tasks (text-inversion-controlled) but not broadly; "NLA/AO used in audits" becomes standard but not decision-relevant on its own (55%).
3. Unverbalized eval-awareness detection stays unsolved through 2027; labs rely on realism-improving test design (Petri 2.0 style) plus steering. A positive, replicated detection result on a non-trained-to-hide model would be a major result (25% by end-2027).
4. Interp-as-training-signal (probe penalties) will be used in some lab pipelines but will produce a published "probe evasion" failure (50%).
5. SAEs persist for discovery and science applications (genomics, protein), not for steering/unlearning.
6. The Anthropic 2027 "reliably detect most model problems" target will not be demonstrably met under a blinded, tuned-baseline evaluation by end-2027 (70% not met). Reason: current best auditing-agent win rates are 13-42% on toy hidden-objective games.
7. Corollary for you as a learner: the highest-expected-value skills are probe/steering rigor, baseline-tuning, model-organism design, and agent-based auditing, not circuit-level reverse engineering.

## 7. Unresolved / not verified

- System-card claims (Sonnet 4.5, Opus 4.6, Mythos Preview, Mythos 5/Fable 5 card dated 2026-06-09) are from secondary summaries; need primary PDF reading (sections 6.5-6.6 of Opus 4.6; 4.5 of Mythos Preview).
- GDM Gemini probes: confirm Table 3 and whether "probes outperform LLMs" is overclaimed; also which exact Gemini versions have probes in production.
- NLA auditing-benchmark success rates, confabulation rates; independent replications of NLA/J-Lens.
- AuditBench per-tool numbers beyond the blog summary.
- CAFT, CAST, persona-vector baselines: full-paper comparisons not read.
- SAE-vs-probe GDM 2025-03 numbers not read directly (secondary).
- Training data attribution results: not searched adequately.
- Model diffing with crosscoders vs black-box: no head-to-head found.
- Sandbagging game details from AISI are secondary.
- Whether Apollo/OpenAI run probes in production: no evidence found; absence of evidence only.
- Alternative explanations to test: whether "interp wins" cluster in lab-authored papers (author incentive), and whether tuned prompting baselines were given comparable effort (CLAUDE.md rule). Not checked per paper.
