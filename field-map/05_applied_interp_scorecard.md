# 05 — The Applied-Interp Scorecard: what actually works, against what baseline

*As of 2026-12-04. Full notes and ~30 rows: `research/applied_interp_and_results.md`. This page is
the opinionated summary. Confidence: **[H]** primary read · **[M]** abstract/snippet or good
secondary · **[L]** weak.*

## The headline

> *Scope: this page judges interp by the **safety-application** yardstick. Academic and
> science-motivated interp judges by mechanism and faithfulness instead (see `04` §11).*
>
> **The upheaval is a change in the success criterion, not a new technique.** In 2023 a result
> counted if the explanation looked right. In 2026 it counts if it **beats a tuned baseline**
> (prompting, reading the CoT, a linear probe, a black-box agent) **on a task that matters**. Under
> that criterion, the oldest, simplest interp tools (linear probes and difference-in-means
> directions) carry most of the wins. The fancy tools are judged harshly.

## Scorecard (condensed)

| Application | What was tried | Baseline | Did interp win? | In production? | Key source |
|---|---|---|---|---|---|
| **Misuse monitoring (Gemini)** | Long-context-robust probes; probe→LLM cascade | Prompted Gemini Flash/Pro | **On cost, yes; on raw accuracy, no** (prompted Flash 2.04% and Pro 2.21% vs 2.38–2.64% across the best to the selected probe). The cascade beats the LLM alone at a fraction of the cost | **Yes** (cyber misuse) | [2601.11516](https://arxiv.org/abs/2601.11516) [H] |
| **Jailbreak defence (Claude)** | Linear probes screen all traffic → ensemble | Gen-1 Constitutional Classifiers | **Yes**, on cost (~1% vs 23.7% compute overhead) | **Yes** | [Anthropic, Jan 2026](https://www.anthropic.com/research/next-generation-constitutional-classifiers) [H] |
| **Probe robustness under attack/optimisation** | Adversarial input suffixes; RL or fine-tuning against latent monitors | Probe recall on attacked vs clean | **Probes are evadable.** Obfuscated Activations: *input-suffix* attacks take harmfulness-probe recall 100%→0% while jailbreaks still work. RL-Obfuscation: token-level probes are easily evaded; max-pool and attention probes are more robust. Neural Chameleons: evading *benign* probes transfers to *unseen* deception and harmfulness probes | n/a (threat model for every deployed probe) | Bailey et al. ([ICLR 2026](https://iclr.cc/virtual/2026/poster/10007739)); [2506.14261](https://arxiv.org/abs/2506.14261); [2512.11949](https://arxiv.org/abs/2512.11949) [M: abstracts verified in round 2] |
| Deception probes | Linear probes, Llama-3.3-70B | (No tuned black-box) | AUROC 0.96–0.999, but authors call it insufficient; "weak but encouraging" gain over black-box monitors | No | [2502.03407](https://arxiv.org/abs/2502.03407), [2507.12691](https://arxiv.org/abs/2507.12691) [M] |
| Sandbagging detection | Several methods: black-box, probes, training-based (SAEs only post hoc) | Black-box incl. "confess" prompts | White-box beat black-box, **but no method was reliable** | No | UK AISI auditing game, [2512.07810](https://arxiv.org/abs/2512.07810) [M] |
| Hidden-objective audits (humans) | SAEs + behaviour + data search | 1 black-box-only team | Suggestive yes; n=4 and the authors say it may be "unrealistically easy" | No | [2503.10965](https://arxiv.org/abs/2503.10965) [H] |
| Auditing agents | Agent + interp tools | Same agent without tools | Yes (+10–20pp), **but semantic search over training data mattered as much** | Internal | [Anthropic, Jul 2025](https://alignment.anthropic.com/2025/automated-auditing) [H] |
| **AuditBench** (56 models) | Agent + black-box vs white-box tools | Default agent (~37%) | **No overall.** Scaffolded black-box >50%; activation oracles the best white-box; SAEs and logit lens weak | No | [AuditBench](https://alignment.anthropic.com/2026/auditbench) [H] |
| NLAs in audits | Natural-language autoencoders | SAE agent, black-box agent | Yes on Anthropic's benchmark (they call it "a toy model"); used in real audits | **Yes** (Opus 4.6 audit: unverbalized eval awareness; Mythos Preview: unverbalized grading reasoning) | [NLA](https://transformer-circuits.pub/2026/nla/index.html) [H/M] |
| Eval-awareness steering | Contrastive / SAE steering | Control vectors | **Mixed.** On a model organism, steering suppresses eval-aware behaviour (a positive result, [2510.20487](https://arxiv.org/abs/2510.20487)). But in system cards it reduces *verbalized* awareness with little effect on unverbalized, and a GLM-5 replication found unrelated control vectors had comparable effects | Yes (system cards) | [2510.20487](https://arxiv.org/abs/2510.20487) [H]; [GLM-5 replication](https://www.lesswrong.com/posts/HhF5kESdtPHku7kim/) [M]; cards [L] |
| **Unverbalized eval-awareness detection** | Probes, J-lens, activation oracles | Ground-truth marker | **No: none recovered it reliably** (on a model organism trained to hide it) | No | [2611.09945](https://arxiv.org/abs/2611.09945) [M] |
| Verbalized eval awareness | Read CoT + edit sentences | — | Pure black-box result: removing eval-aware sentences changes compliance | n/a | [LW, May 2026](https://www.lesswrong.com/posts/mDriHK4beN5rq2tAA/verbalized-eval-awareness-inflates-measured-safety) [H] |
| Model diffing (narrow finetunes) | Activation diffs on early tokens | Prompting-only agent | Yes, but **mixing in pretraining data largely removes the traces**, so this is a model-organism artifact | No | [2510.13900](https://arxiv.org/abs/2510.13900) [M] |
| Model diffing agents | Black-box rollout comparison | Single-model agent | Yes (black-box diffing wins). Crosscoder vs black-box has no head-to-head | No | [AF, Jun 2026](https://www.alignmentforum.org/posts/qi4mNbZYAFDYwfRba/building-and-evaluating-model-diffing-agents) [H] |
| **Steering (AxBench)** | SAE, DiffMean, ReFT, LoRA | Prompting | **No. Prompting beats all steering**; SAEs uncompetitive; DiffMean best for detection | No | [2501.17148](https://arxiv.org/abs/2501.17148) [H] |
| Refusal direction / abliteration | Rank-one weight edit | — | Works, mostly as an **attack** on open weights | In the wild | [2406.11717](https://arxiv.org/abs/2406.11717) [H] |
| Probes as RL penalty vs reward hacking | Probe penalty | LLM judge, ground-truth monitor | Yes in one small setting (Qwen3-4B, LeetCode), **with possible (unconfirmed) monitor evasion**: probe accuracy fell ~16 points. The probe penalty also beat a 90%-accurate ground-truth monitor (0% vs ~15% hacking) | No | [AF, Dec 2025](https://www.alignmentforum.org/posts/R5MdWGKsuvdPwGFBG/steering-rl-training-benchmarking-interventions-against) [H] |
| EM fix via concept-ablation FT | Ablate concepts during FT | Data-side fixes (strength unclear) | ~10× fewer misaligned responses; **baseline strength unverified** | No | [2507.16795](https://arxiv.org/abs/2507.16795) [M] |
| Behavioural alignment fix (no interp) | Constitutional SDF documents emphasising positive fictional stories, + SFT | Training without them | Blackmail 65% → 19% for that intervention; other interventions have their own numbers. **This is the bar interp fixes must beat** | Yes (Claude training) | [Teaching Claude Why](https://alignment.anthropic.com/2026/teaching-claude-why/) [H] |
| Unlearning | SAE clamping, etc. | RMU | **Contested.** SSPU ([2505.24428](https://arxiv.org/abs/2505.24428)) claims SAE-guided unlearning *beats* the strongest baseline on WMDP-Cyber; earlier critiques found RMU outperformed SAE clamping. No deployment | No | [2505.24428](https://arxiv.org/abs/2505.24428) [M] |
| Secret elicitation (taboo) | Logit lens, SAEs | Prefill / persona prompting | **Tie** | No | [2505.14352](https://arxiv.org/abs/2505.14352) [M] |
| Hallucination detection | Entity-token probes | Semantic entropy | Yes (AUC ~0.90 vs 0.71). **No tuned LLM-judge comparison** | No | [2509.03531](https://arxiv.org/abs/2509.03531) [M] |
| Activation oracles (red-team) | AOs on hard tasks | Dense probe, text-only LLM | **No on hard tasks** (sycophancy AUC ~0.60 vs dense probe 0.77; the probe was scored on its own training data, so likely overestimated); some signal near the training distribution | No | [LW, Mar 2026](https://www.lesswrong.com/posts/LXQBcztrWKhtcgQfJ/current-activation-oracles-are-hard-to-use) [H] |
| SAE latent attribution for debugging (OpenAI) | Attribute misaligned completions to SAE latents | Behavioural inspection | Positive use case (debugging which latents drive misaligned completions); no head-to-head baseline seen | Internal research | [OpenAI, Dec 2025](https://alignment.openai.com/sae-latent-attribution/) [M] |
| SAEs vs AxBench baselines (partial rebuttal) | SAE steering with supervised feature selection | AxBench reference (LoRA, prompting) | **Steering only:** SAEs "close to on par with the reference LoRA"; not a win over probes or prompting | No | [2605.31183](https://arxiv.org/abs/2605.31183) [L/M] |
| SAE sanity checks | Trained vs frozen/random SAEs | Random baselines | **No: random nearly matches trained** on several metrics | n/a | [2602.14111](https://arxiv.org/abs/2602.14111) [M]; GDM Mar 2025 [H] |
| Model forensics | Read CoT → counterfactual edits | (Is itself the baseline) | Black-box protocol; e.g. R1 deceives for self-consistency | n/a | [2606.26071](https://arxiv.org/abs/2606.26071) [M] |
| Frontier system cards | SAE features, AOs, graphs on RL transcripts | Behavioural audits | Qualitative: in earlier Mythos Preview snapshots, concealment and avoid-suspicion features were active "even where model outputs and reasoning text left this ambiguous" (§4.1.1). **No tuned baseline** | Yes | Mythos Preview card [L] |
| Training-data attribution | Influence functions and related methods | Data inspection | Useful for debugging and data filtering. Neel calls the math claims "basically bullshit" but finds the method useful; the 2023 influence-function scale-up (Grosse et al.) is the anchor. Not systematically benchmarked here | No | [2308.03296](https://arxiv.org/abs/2308.03296) [M] |
| Science discovery | SAEs on bio models; AlphaZero concepts | Prior biomarkers; pre-training skill | Existence proofs; vendor-reported (Goodfire) or tiny n (4 grandmasters) | Not clinical | [Goodfire](https://www.goodfire.ai/research/interpretability-for-alzheimers-detection) [M/L] |

## Patterns: when interp wins

1. **Cheap, always-on monitoring.** Probes as a first-stage filter. This is the clearest
   **serving-path** win, and it wins on **cost and latency**, not raw accuracy. There are several tiers
   of "production": *user-serving path* (probes); *internal production monitoring* of training runs and
   internal deployments (Anthropic says NLAs and the oracle lens are "currently employed in our
   production monitoring pipelines"); *pre-deployment decisions* (NLAs and eval-awareness steering in
   system cards); and *in the wild* (abliteration, which is an attack). And because probes are evadable under optimisation pressure (row 1), the win holds
   only while nobody is training against them.
2. **When the model can't or won't say it.** Sandbagging by imitation, unverbalized reasoning, and
   organisms trained to resist confession. Black-box methods are structurally blind here, so interp is
   the only route. It is also **where interp currently fails most** (unverbalized eval-awareness
   detection).
3. **As evidence for an agent or human**, not as a standalone verdict: NLAs in audits, diffs for
   diffing agents.
4. **Steering where prompting can't reach:** eval-aware models, RL-time training signals, weight
   edits.

## Patterns: when interp loses

- Steering vs prompting (AxBench) · auditing vs scaffolded black-box (AuditBench) · SAEs vs probes and
  random baselines · unlearning vs RMU (contested) · interp fixes vs principled behavioural training · forensics
  where reading the CoT simply worked.

## Load-bearing methods, ranked by how often they carry real results
1. Linear probes / difference-in-means → 2. black-box scaffolds and CoT reading → 3. contrastive
steering vectors → 4. activation diffs → 5. data-side tools (semantic search over training data) →
6. meta-models (AOs, NLAs, J-lens): promising, unproven → 7. SAEs: discovery niche → 8. attribution
graphs: case studies, not yet benchmarked (FAIR's CRV is a rare narrow exception).

## Methodological red flags we found repeatedly
- **Tool-in-isolation overstates usefulness.** AuditBench: tools that surface accurate evidence alone
  often don't help the agent.
- **Untuned or missing baselines** (CAFT, persona vectors, CAST, most SAE-unlearning).
- **Model-organism artifacts.** Narrow-finetune traces disappear with pretraining data mixed in;
  synthetic-document tells make auditing games easy.
- **Steering needs random/control-vector baselines** (the GLM-5 replication).
- **Single lab, single model, no variance reported.** True of most wins in this table. Apply your
  CLAUDE.md rule: excitement is evidence of bullshit.
- **No ground truth for real misalignment exists.** That caps what any scorecard can show.

## Why the turn happened (as researchers explain it)
1. Models now exhibit the safety-relevant phenomena worth studying: eval awareness, reward hacking,
   alignment faking.
2. Ambitious reverse-engineering disappointed (SAE negatives, March 2025; random-baseline sanity
   checks, 2026).
3. Proxy tasks and model organisms made progress *measurable* (auditing games, AuditBench, AObench).
4. Short-timeline pressure: GDM's strategy explicitly aims to "cover worlds with short timelines"; Amodei frames a race.
5. Deployment demand: misuse classifiers must be cheap, and system cards now want white-box evidence
   about eval awareness.
6. Agents cut the cost of interp-heavy investigation.

## The ground-truth problem (read before choosing a project here)

Detecting **unverbalized** cognition has a measurement trap:
- **In the wild** there is no label. When an NLA "finds" unverbalized eval awareness in an audit, we
  cannot check it. It may be a real reading or a confabulation.
- **In model organisms** there is a label, but the hiding was *trained in* (e.g. a marker token, or
  instructions to conceal). That may not resemble natural eval awareness. Detectors that pass there
  may not transfer; detectors that fail there may fail for organism-specific reasons.
- **Behavioural proxies** (a compliance gap between cue/no-cue conditions) give a weaker but
  natural label. They measure "behaviour is conditioned on eval-likeness," not "the model is aware."
- **So:** audit findings are hypotheses. Any project here must say up front which label it uses, and
  why that label measures the thing claimed. Building cheap, trustworthy ground truth is itself the
  most valuable contribution available.

The same structure explains why black-box methods win on AuditBench-style benchmarks: implanted
behaviours (via SDF or fine-tuning) often leave **black-box-visible traces**, which tilts the
benchmarks toward black-box tools (see `04` §1).

## Our pick for the biggest open slot (a safety-lens judgment, not a fact)
**Detecting unverbalized cognition** (eval awareness, concealment, latent misaligned reasoning) is the
one task where black-box is structurally blind, labs need it now (system cards), and current interp
tools don't reliably work. GDM calls "preparing for future models without a monitorable chain of thought" *a*
key goal of its interp work, OpenAI reports CoT-monitorability degradation in GPT-6 Astra, and
Anthropic's Dec 2026 priorities name detecting unverbalized misaligned reasoning. If you want one research target where
interp is *necessary* rather than *nice*, it is this.
