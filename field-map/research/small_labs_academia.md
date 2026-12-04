# Mech interp field map: small labs, startups, nonprofits, academia, programs

As of 2026-12-04. Scope: everyone except Anthropic / GDM / OpenAI / Meta.
Tags: [primary] = org's own page or paper; [secondary] = press/aggregator/search summary. Conf = HIGH/MED/LOW.
Method caveat: ~35 searches/fetches. Several search results were summaries, not full pages; anything marked "unverified" was not confirmed. Gaps are listed in section 6.

---

## 1. Summary

1. **Goodfire is the one interp startup that has become a major company.** $150M Series B at $1.25B (2026-02-05) [primary], and a reported (unconfirmed, unnamed-source) OpenAI approach at >$5B in summer 2026 that did not close [secondary]. Its pitch has moved from "SAE tooling" to "intentional design" (using interp to steer training) plus science applications.
2. **The center of gravity has moved from reverse-engineering to applied/"pragmatic" interp:** monitoring, auditing, forensics, oversight. Neel Nanda's MATS 12.x problem list says so explicitly (local lead; file cited below). Transluce, Apollo, and Goodfire's 2026 outputs all fit this pattern.
3. **Third-party evaluators are being embedded inside frontier labs.** OpenAI's "embedded assessments" pilot (Nov 2026) includes Apollo, METR, Transluce, and Goodfire [secondary: TechCrunch/letsdatascience via search; Transluce page lists an "Embedded Assessment Pilot with OpenAI" dated 2026-11-13 [primary]]. This is a new niche where small orgs have structural access they did not have before.
4. **Apollo became a PBC (2026-01-20) and is building products (Watcher), with little visible interp.** Its public 2026 output is scheming science, evals, monitoring, and governance [primary]. This is a pivot from the 2025 deception-probe work.
5. **Academic and nonprofit interp is mostly funded by a handful of philanthropic sources** (Coefficient Giving, Schmidt Sciences, UK AISI Alignment Project, Anthropic/Open Phil to Neuronpedia). A funding concentration risk exists.

---

## 2. Per-organization entries

### Goodfire
- **Past.** Seed $7M (Aug 2024) and $50M Series A led by Menlo (Apr 2025) [secondary: aggregator summaries; Series A URL: https://www.goodfire.ai/blog/announcing-our-50m-series-a]. Early products were Ember (feature-level steering API) and SAE work on Llama. Conf MED on early-round details (search-summarized). Founding year disputed in sources (2023 vs 2024): unverified.
- **Present (2026).**
  - **Series B:** $150M at $1.25B, led by B Capital, with Juniper, DFJ Growth, Salesforce Ventures, Menlo, Lightspeed, South Park Commons, Wing, Eric Schmidt (2026-02-05). Stated uses: a "model design environment", intentional design, scientific discovery, foundational research. Total raised roughly $207-209M per aggregators. [primary] https://www.goodfire.com/blog/our-series-b (fetched). HIGH.
  - **Intentional design:** essay by Tom McGrath, 2026-02-05 [primary], https://www.goodfire.com/blog/intentional-design. Argues training is "open-loop" and interp should close the loop, e.g. attributing gradient updates to SAE features, and using a probe as an RL reward on a frozen model copy. It reports (forthcoming work, not yet checked by me) removing hallucinations over billions of RL tokens. The essay itself flags the risk of the model learning to fool the probe. HIGH on what the essay says; claimed results UNVERIFIED (paper not read). The series-B post separately says RL used interp to "roughly halve" hallucinations in an LLM [primary].
  - **Parameter decomposition:** Lee Sharkey, Lucius Bushnaq, Dan Braun are at Goodfire. SPD (arXiv 2506.20790, June 2025) [primary]. VPD (adVersarial Parameter Decomposition), research post dated 2026-05-05 [primary]: https://www.goodfire.com/research/interpreting-lm-parameters. Results on a 67M-param, 4-layer transformer; better sparsity-reconstruction tradeoff than transcoders under the authors' metrics; honest limitations (fragile under adversarial steps, one small model, not apples-to-apples vs transcoders). HIGH. Scaling to real LLMs remains open.
  - **Science:** Alzheimer's biomarker class found by reverse-engineering Prima Mente's epigenetic foundation model; collaborations with Arc Institute (Evo 2) and Mayo Clinic; Rakuten PII monitoring [primary: series B post]. Claimed as the "first major natural-sciences finding" from reverse-engineering a foundation model: company's own claim, not independently verified. MED.
  - **Contrarian research bet:** Nick Cammarata (Goodfire, ex-OpenAI) wrote a ~26,000-word post arguing LLMs may be much easier to understand than assumed (neuron-level, Inception v1 reinterpretation). MIT Tech Review (2026-10-19) reports skeptical reactions from Chris Potts, Jacob Hilton (ARC) and Neel Nanda ("not a significant update") [secondary]: https://www.technologyreview.com/2026/10/19/1147149. MED-HIGH.
  - **OpenAI:** Goodfire is one of four outside assessors in OpenAI's embedded assessments ("model forensics" collaboration, ~2026-11-16) [secondary]. The Information (2026-11-16) reportedly said OpenAI explored acquiring Goodfire for >$5B in summer 2026; unnamed sources; no deal announced; Anthropic is also a Goodfire investor [secondary, several aggregator reposts of the same report]. LOW-MED: single-source.
- **Likely next.** Scale intentional design to frontier-size post-training; more life-science partnerships; expect continued acquisition interest or a large round. [forecast, see sec. 5]
- **Failures/risks.** SAE-era products (Ember) are no longer the headline; SAEs were de-emphasized industry-wide (Nanda says "SAE hill-climbing" no longer interests him, local lead file). Probe-as-reward is vulnerable to obfuscation.

### Transluce (nonprofit)
- **Founding/people.** Launched Oct 2024; Jacob Steinhardt (CEO), Sarah Schwettmann (co-founder, chief scientist) [secondary: MATS stream page, Manifund page; Berkeley Stats announcement https://statistics.berkeley.edu/node/8673].
- **What they did.** Investigator agents (trainable; RL method called PRBO for surfacing low-probability behaviors, per Manifund page [secondary]); the observability interface (cited by Nanda for debugging "9.8 > 9.11"); Docent (agent-transcript analysis; Manifund page claims use by 25+ orgs incl. frontier labs, self-reported); Weird Chat dataset (local lead).
- **2026 outputs** (Transluce site listing, [primary] https://transluce.org): Docent post "Diagnosing a performance regression on Terminal-Bench" (2026-02-11); "Analysis Plans" (2026-06-17); "Measuring Coding Agent Misalignment in the Wild" (2026-08-04); "Foundation Models for Oversight" (2026-07-28); Mental Health Evaluation (2026-08-31); open letter "Minimum Conditions for Embedding Evaluators" (2026-09-18); Embedded Assessment Pilot with OpenAI (2026-11-13); AEF-1 evaluator standard (2025-12-04); "Building Technology to Drive AI Governance" (2026-02-18).
- **Foundation Models for Oversight** [primary, Steinhardt, 2026-07-28, https://transluce.org/foundation-models-for-oversight]: proposes "oversight-as-inference" (oversight questions as Bayesian inference over outputs of Python "world models"); plan to mid-train on ~100k programs (~1T tokens) and then RLVR. This is a research vision, not a result. HIGH on content, nothing validated yet.
- **Funding/size.** Philanthropic; I found no 2026 amount. UNVERIFIED.
- **Likely next.** Train the oversight foundation model; more embedded work with labs; policy advocacy for independent evaluators. [forecast]
- **Risk.** Dependence on lab access for credibility and on philanthropy. Docent/observability is closer to a product than a research artifact.

### Apollo Research
- **Past.** Scheming evals; ICML 2025 deception probes: reportedly 95-99% of deceptive responses caught at 1% FPR on unrelated chat data, but the authors judged this insufficient as a robust defence; probe sometimes fires on the topic of deception [secondary via search summary of the ICML paper; https://icml.cc/virtual/2025/poster/46082]. Joint anti-scheming training with OpenAI (2025; ~97% covert-action reduction per secondary source; smaller effect in production-like chat) MED-LOW.
- **Present.**
  - **Became a PBC, 2026-01-20.** Oversubscribed seed led by 50Y (Juniper, Macroscopic, Common Metal, SAIF, others); bought IP from the nonprofit; new product team (agent monitoring, coding-agent observability); Daniel Kokotajlo as first "mission director" [primary] https://apolloresearch.ai/blog/apollo-research-is-becoming-a-pbc. HIGH.
  - **May 2026 update** [primary] https://apolloresearch.ai/blog/apollo-update-may-2026: Watcher (Live blocks/steers coding agents; Analyze = observability), SF office (3 people, target 10+), DC office June 2026, research on "Science of Scheming". No interp mentioned. HIGH.
  - System-card style evals of frontier models in 2026, including eval-awareness findings (e.g., Meta Muse Spark, May 2026; per Apollo science page via search summary) [secondary, MED].
  - Hobbhahn testified to a US Senate subcommittee (Oct 2026) calling for mandatory independent evaluation [secondary, MED].
  - OpenAI embedded assessor (Nov 2026) [secondary].
- **Likely next.** More product revenue and lab-embedded work; interp enters mainly as probes in monitors. [forecast]
- **Takeaway.** Honest pivot: interp-adjacent labs are moving toward monitoring/evals products because buyers exist.

### EleutherAI (interp group)
- Tools: Delphi (autointerp), Sparsify (SAEs/transcoders), "Attribute" attribution-graph library with CLT support [secondary, via search summary]. Paper: "Transcoders Beat Sparse Autoencoders for Interpretability" (Paulo, Shabalin, Belrose; arXiv 2501.18823, Jan 2025) [primary]. HIGH on these existing.
- 2026: only a May 18, 2026 "Summer of Open AI Research" retrospective found on their news page [secondary]. I could not find a verified 2026 interp release. LOW. Nora Belrose's current affiliation: unverified (earlier Goodfire-adjacent/other roles not confirmed).
- Takeaway: tooling/open-source role; confirm status before listing as an active frontier player.

### Timaeus (developmental interp / SLT)
- Founded 2023 (announced Oct 2023) [primary: https://www.lesswrong.com/posts/nN7bHuHZYaWv9RDJL/announcing-timaeus]; Jesse Hoogland (ED), Stan van Wingerden (ops).
- 2026: hiring ~3 research scientists + 1 research engineer (first review round closing 2026-04-30, June start), team ~20 across Berkeley/Melbourne/London, funded by Coefficient Giving, UK AISI and others [secondary via search of EA Forum/LW postings]. Directions: susceptibility-based interpretability, elicitation, SLT foundations. DevInterp package v2 (LLC estimation, Bayesian influence functions) [primary GitHub: https://github.com/timaeus-research/devinterp; "2026" appears only in citation entry]. MED.
- Honest status: SLT-for-interp has not yet produced a headline result that practitioners rely on (my assessment; no source). Worth tracking whether BIFs/data attribution gain adoption.

### Simplex (computational mechanics)
- Paul Riechers, Adam Shai. Belief-state geometry in residual stream (arXiv 2405.15943) [primary]; constrained belief updates (ICML 2025, arXiv 2502.01954); quantum/post-quantum belief representations (2025). July 2025 progress report on LW [secondary link in search].
- 2026: an April 2026 preprint (arXiv 2604.02685) acknowledging Simplex support finds candidate simplex clusters in Gemma-2-9B, with the authors flagging that simplex-shaped subspaces may carry no extra predictive signal [primary]. MED. Real-LLM transfer of belief-state geometry is still thin.

### PIBBSS
- Not researched beyond name; no 2026 facts verified. UNVERIFIED.

### Redwood / METR / ARC
- **Redwood:** the control agenda; partnered with UK AISI on a control safety-case sketch; co-author on Anthropic Alignment Science post "diffuse AI control" (2026-06-23) [secondary via search; https://alignment.anthropic.com/2026/diffuse-ai-control/]. Redwood researchers are in the MATS Anthropic/OpenAI "megastream" [secondary]. Control is positioned as an alternative to interp that does not require understanding internals. MED.
- **ARC Theory:** heuristic arguments; a 2026 comment on a LessWrong post says answers are "much clearer ... in 2026 than we did in 2025" (author/date unverified) [secondary]. Jacob Hilton (ARC) publicly critiques overselling of interp progress ("less than 0.01%" understood, per MIT TR) [secondary]. LOW-MED.
- **METR:** embedded assessor in OpenAI pilot [secondary]; no interp work found. Causal scrubbing: no 2026 activity found.

### Martian
- Announced a $1M interpretability prize focused on code generation, deadline reportedly 2026-02-01 [secondary: EA opportunities listing, LW post "Martian interpretability challenge"]. Stated criteria prize "uselessness" and benchmarks with known ground truth. Winners/outcomes: not found. Router-business link: unverified.

### Tilde Research
- $8M seed (~July 2025; Bain Capital Ventures, Forgepoint, Khosla per aggregators) [secondary, MED-LOW]. Focus on applied interp/steering and pretraining science. Co-authored "Narrow finetuning leaves readable traces" (arXiv 2510.13900) as far as I could infer (author list not checked; UNVERIFIED).

### Leap Labs
- Jessica Rumbelow, CEO; VC-funded; "universal interpretability engine"; co-author of the 2025 open-problems review (arXiv 2501.16496) [primary]. A single wiki entry credits her with "Exemplar Partitioning" (May 2026) as an alternative to SAEs; not confirmed elsewhere. LOW.

### Decode Research / Neuronpedia
- Nonprofit; Neuronpedia open-sourced Mar 31, 2025; supporters list includes Open Philanthropy, LTFF, Anthropic, Manifund; fiscal sponsor Ashgro [primary neuronpedia.org pages via search]. 2026 blog: Anthropic/GDM/NDIF collaborations (Jan), Natural Language Autoencoders demo (May), Jacobian-lens work with MIT Media Lab (Oct) [secondary, from blog list]. Nanda's list links Neuronpedia demos for J-Lens and NLA (local lead). HIGH on role: it is the public front-end for lab-released interp artifacts.

### Apart Research, FAR.AI, SPAR, ARENA, Cadenza
- **FAR.AI:** interp work mostly on deception detection; London workshop on detection (2026-02-13); 2026 Q1 newsletter "The Deception Problem" [secondary/primary mix: https://far.ai/about/newsletters/2026-q1-the-deception-problem]. MED.
- **Apart:** hackathons; no 2026 specifics found. UNVERIFIED.
- **SPAR:** Fall 2026 applications closed Aug 18; includes interp-flavored projects [secondary]. 
- **ARENA, Cadenza:** not verified. UNVERIFIED.

### Newer startups
- I found no other 2025-26 pure-interp startup rounds beyond Goodfire (search-based; absence is weak evidence). Base Labs (open-weight safety partnership with Hugging Face and Goodfire) surfaced in a headline only; UNVERIFIED.

---

## 2b. Academia

- **David Bau (Northeastern) / NDIF / nnsight.** NNsight+NDIF ICLR 2025 [primary https://arxiv.org/abs/2407.14561]; NDIF server repo pushed 2026-01-14 (third-party index). Neuronpedia lists an NDIF collaboration (Jan 2026). 2026 funding/news not found. MED on existence, LOW on 2026 state.
- **Atticus Geiger / Pr(Ai)2R.** MIB benchmark (arXiv 2504.13151): supervised DAS beat SAE features on causal-variable localization; JMLR 2025 causal-abstraction theory [primary]. No 2026 item found.
- **Jacob Andreas (MIT).** MIT News 2026 profile; line of work toward models that accurately describe themselves [secondary https://news.mit.edu/2026/learning-language-of-machine-learning-jacob-andreas-1117]. Nanda's recommendations reference "meta-models" (local lead). MED.
- **Chris Potts (Stanford).** Quoted skeptical of the Cammarata post (MIT TR). Group's 2026 work: not researched. UNVERIFIED.
- **Harvard: Viégas / Wattenberg / Kempner.** Interpretability dashboard exposing a chatbot's user model (age, gender, etc.), user study of 19 students, reported Feb 2026 by Berkman Klein [secondary https://cyber.harvard.edu/story/2026-02/inside-black-box]; 2026 position paper "Beyond XAI" with Andrew Lee and Belinkov (listed in Kempner roundup) [secondary]. Naomi Saphra left Kempner for faculty role [secondary]. MED.
- **Belinkov (Technion), Geva (Tel Aviv).** No 2026 items found. UNVERIFIED.
- **Owain Evans / Truthful AI.** Emergent misalignment paper published in Nature (Jan 2026) [primary https://owainevans.github.io/pdfs/nature-narrow-s41586-025-09937-5.pdf]; "Conditional misalignment" preprint (Apr 2026, arXiv 2604.25891; misalignment elicited only by contextual cues, and common mitigations can hide it) [primary]; 80,000 Hours interview mid-2026 [secondary]. Goodfire cites this line of work as motivation for intentional design. Nanda's list calls Evans's papers "deep dive" material. HIGH.
- **Max Tegmark (MIT).** A listed talk "Neural network interpretability: symmetry, geometry and formal verification" (2026-09-01; unverified details). LOW.

---

## 3. Programs and funding

- **MATS.** Summer 2026: Jun-Aug, ~120 fellows, ~100 mentors; interp-relevant streams include Neil Nanda (pragmatic interp), Arthur Conmy (evaluating interp techniques against safety problems), Lee Sharkey/Lucius Bushnaq (parameter decomposition), Roger Grosse (Anthropic), and an Anthropic/OpenAI "megastream" [primary matsprogram.org/program/summer-2026, via fetch/search; names partially truncated]. Nanda's 12.x list [local lead] stresses model forensics, model biology, post-training science, applied monitoring, J-Lens/NLA. MED-HIGH. (Note: the local file also shows the date is in the "MATS 12.x" era; I did not reconcile naming.)
- **SPAR.** Fall 2026 mentee applications closed Aug 18 [secondary]. MED-LOW.
- **ARENA.** Not verified.
- **Coefficient Giving (ex-Open Phil).** Technical AI safety RFP including interp; aggregators say ~$40M expected and rolling; the 21-direction research-area list is from the 2025 round [secondary https://coefficientgiving.org/tais-rfp-research-areas/]. Confirm 2026 terms on the official page. MED-LOW.
- **Schmidt Sciences.** AI interpretability pilot RFP ($300k-$1M, 1-3 yrs, 10% overhead; targets deception detection/mitigation); deadline reported May 26, 2026 (another listing says March 27, so conflicting); notification summer 2026; no winners found. Separate Science of Trustworthy AI RFP (Tier 2 up to $5M, deadline reported May 17, 2026) [secondary: grantedai, LW post https://www.lesswrong.com/posts/Pc789vx2oHgEXYZZH]. MED.
- **UK AISI Alignment Project.** Announced Jul 2025 (~GBP 15M); ~GBP 27M by Feb 2026 with new partners (Schmidt, Anthropic, AWS, CIFAR, others); grants GBP 50k-1M; AISI published an interp research-area note; reopening expected summer 2026 [secondary/primary gov pages via search]. Timaeus lists AISI as funder. MED.

---

## 4. Cross-cutting trends

1. **From understanding to use.** Pragmatic framing (Nanda), monitors (Apollo Watcher, Goodfire PII monitor), forensics, oversight (Transluce). Evidence: all above. MED-HIGH.
2. **Black-box + CoT reading + resampling beat fancy tools for many tasks,** per Nanda's list (local lead). Small orgs are placing bets accordingly (Docent is transcript analysis, not activations).
3. **Interp as training signal.** Goodfire intentional design; Nanda's list mentions concept-ablation fine-tuning (Casademunt et al.). Risk: Goodhart on probes.
4. **Third-party assessment becomes a quasi-industry.** Embedded evaluators at OpenAI; Apollo/Transluce advocate mandatory independent evals; AEF-1 standard. Apollo's PBC conversion and Goodfire's raise show commercial pull.
5. **Funding consolidates around a few philanthropies plus venture capital for 2-3 firms.** Everyone else relies on Coefficient/Schmidt/AISI.
6. **Parameter-space methods (SPD/VPD) are the live "ambitious reverse-engineering" bet** at small scale, with tiny models so far.
7. **Lab-released methods are mediated by small-org platforms** (Neuronpedia hosts J-Lens, NLA, attribution graphs).
8. **Skepticism is institutionalized:** ARC's Hilton and Nanda publicly discount neuron-level optimism; Martian's prize criteria ("uselessness") encode the same.

## 5. Where small players beat big labs

- **Independence and access to many labs.** Neutral evaluators (Apollo, Transluce, METR, Goodfire) serve multiple labs. Labs cannot credibly self-audit. [analysis, evidence: embedded pilot]
- **Open tooling and public artifacts** (Neuronpedia, NDIF, Delphi, Docent): labs rarely open-source their best infra.
- **Domain science** (Goodfire with Arc/Mayo/Prima Mente): frontier labs focus on their own models.
- **Willingness to bet on weird theory** (Timaeus SLT, Simplex computational mechanics, ARC heuristic arguments, Goodfire parameter decomposition).
- **Speed and cheap open-model research** at MATS/SPAR scale, where scholars produce open-weight artifacts (e.g., open J-Lenses and NLAs in Nanda's list, built by MATS scholars on Qwen/DeepSeek).
- **Where they lose:** frontier-model internals access, compute, and in-house pretraining data/checkpoints (which is exactly why embedded access matters).

## 6. Forecast, 12-24 months (all labelled forecasts, not findings)

- Goodfire: another large raise or an acquisition by a frontier lab (prob. moderate; the OpenAI report suggests demand). Intentional-design results on frontier-scale post-training published.
- Embedded third-party assessment expands to other labs; more interp-startups pivot into monitoring/observability products (Apollo pattern).
- Parameter decomposition either scales to 1B+ models or stalls; this is the key test for "ambitious" interp.
- SLT/computational-mechanics groups need a real-model, practitioner-adopted result or funding pressure grows.
- Open "meta-model" tooling (NLAs, J-Lens, activation oracles) gets reproduced and red-teamed by MATS-scale groups.
- Academic interp shifts further to behavior/persona science (Evans-style) and human-interface work (Harvard).

## 7. Unresolved / unverified

- Goodfire: headcount, Series A details, whether OpenAI report is accurate, hallucination RL paper, Nov 2026 status of talks.
- Transluce: any 2026 funding amount, headcount.
- Apollo interp-specific 2026 work (found none); GPT-5.6 / Muse Spark eval claims are secondhand.
- EleutherAI 2026 interp output; Nora Belrose's current role.
- PIBBSS, ARENA, Cadenza, Apart: no verified 2026 facts.
- Bau lab/NDIF 2026 funding; Geiger, Geva, Belinkov, Potts group 2026 work.
- METR/Redwood interp stance (control-vs-interp) beyond the items above; causal scrubbing status.
- Martian prize winners; Tilde's concrete products and authorship of cited papers.
- Schmidt interp RFP deadline conflict (Mar 27 vs May 26); Coefficient 2026 RFP terms; MATS full mentor roster.
- Local file referenced future-dated arXiv IDs (e.g., 2606.xxxxx) which I did not open or verify.

Local lead used: /Users/shubhaachar/work/src/mech-interp/field-map/_sources/neel_mats12_4_recommended_research_problems.md
