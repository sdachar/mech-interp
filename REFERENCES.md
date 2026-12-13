# REFERENCES — repo bibliography

Every source that backs a claim anywhere in this repo lives here, with an **evidence tier**:
- ✅ **FULL** — read in full, verified.
- ◐ **SCOUT** — abstract / scout-reported only; unverified (title may be scout-reported).
- ⚠ **FLAG** — a verification problem or a corrected/inflated claim (never delete — downgrade and keep as a standing lesson).

Maintained by the `research-loop` (see `research-loop/README.md`): append new sources at every checkpoint; mirror each dossier's "Prior art" section here so the two don't drift. On a cold spin-up, read this first — it's the fastest map of what prior art has already been scanned.

## Foundational (curriculum)
_(seed as chapters cite them — e.g. Elhage et al. "A Mathematical Framework for Transformer Circuits", Nanda's TransformerLens, Anthropic "Toy Models of Superposition", Wang et al. IOI, Bricken et al. SAEs)_

## Researcher craft (backs `researcher-handbook/` — all ✅ FULL, verifier-checked)
- ✅ Neel Nanda, "My Research Process: Understanding and Cultivating Research Taste" — alignmentforum.org/posts/Ldrss6o3tiKT6NdMm — research-taste definition + 4-part decomposition.
- ✅ Neel Nanda, "How I Think About My Research Process: Explore, Understand, Distill" — alignmentforum.org/posts/hjMy4ZxS5ogA9cTYK — 4-stage process; "north star is information."
- ✅ Neel Nanda, "Highly Opinionated Advice on How to Write ML Papers" (May 2025) — alignmentforum.org/posts/eJGptPbbFPZGLpjsp — narrative; 1–3 novel claims; truth-seeking.
- ✅ Neel Nanda, "MATS Applications" (9.0) — neelnanda.io/blog/mats-apps-9 — application-task wording + evaluation criteria (verbatim).
- ✅ Neel Nanda, "An Extremely Opinionated Annotated List of My Favourite Mech-Interp Papers" (2024) — neelnanda.io/mechanistic-interpretability/favourite-papers.
- ✅ Chris Olah, "Research Taste Exercises" — colah.github.io/notes/taste (self-labelled rough note).
- ✅ Olah et al., "Zoom In: An Introduction to Circuits" — Distill 2020 — Features/Circuits/Universality.
- ✅ Jacob Steinhardt, "Research as a Stochastic Decision Process" (2018) — cs.stanford.edu/~jsteinhardt — λ = −ln(P)/duration sort; de-risk then execute.
- ✅ Jacob Steinhardt, "Advice for Authors" — jsteinhardt.stat.berkeley.edu/blog/advice-for-authors.
- ✅ John Schulman, "An Opinionated Guide to ML Research" (2017) — joschu.net — "10% or 10×"; goal-driven research. (NB: "tune your idea" is NOT in it.)
- ✅ Richard Hamming, "You and Your Research" (1986) — important problems; open door.
- ✅ William Thurston, "On Proof and Progress in Mathematics" (1994) — arXiv:math/9404236.
- ✅ S. Keshav, "How to Read a Paper" (2007) — three-pass method + five Cs.
- ✅ Andrew Ng, CS230 paper-reading advice — four questions; parallel reading.
- ✅ Gopen & Swan, "The Science of Scientific Writing" (American Scientist, 1990) — stress/topic position.
- ✅ Simon Peyton Jones, "How to Write a Great Research Paper" — "don't wait"; "one ping".
- ✅ Olah & Carter, "Research Debt" — Distill 2017 — distillation-as-research.
- ✅ Jason Roberts, "How to Increase Your Luck Surface Area" (Codus Operandi, 2010) — origin of the term (NOT Nanda).
- ✅ Heimersheim & Nanda, "How to use and interpret activation patching" — arXiv:2404.15255.
- ✅ Wang et al., "Interpretability in the Wild" (IOI) — arXiv:2211.00593.
- ✅ Miller, Chughtai & Saunders, "Transformer Circuit Faithfulness Metrics are not Robust" — arXiv:2407.08734.
- ✅ Makelov, Lange & Nanda, "Is This the Subspace You Are Looking For? ..." — arXiv:2311.17030.

## Field map (Dec 2026) — backs `field-map/` (fact-checked over 3 rounds; final-round fixes not re-verified; see `field-map/VERIFICATION_LOG.md`)
*✅ = the fact-checker read the primary text; ◐ = abstract or metadata verified only.*

**Strategy and position statements**
- ✅ Nanda et al., "A Pragmatic Vision for Interpretability" (GDM, 1 Dec 2025) — alignmentforum.org/posts/StENzDcD3kpfGJssR
- ✅ Gao, "An Ambitious Vision for Interpretability" (5 Dec 2025) — lesswrong.com/posts/Hy6PX43HGgmfiTaKu
- ✅ GDM mech-interp team, "Negative Results for SAEs on Downstream Tasks and Deprioritising SAE Research" (26 Mar 2025) — lesswrong.com/posts/4uXCAJNuPKtKBsi28
- ✅ Nanda, "Interpretability Will Not Reliably Find Deceptive AI" (4 May 2025) — lesswrong.com/posts/PwnadG4BFjaER3MGf
- ✅ Lindsey, "An update on the Anthropic interpretability team's priorities" (3 Dec 2026) — transformer-circuits.pub/2026/priorities-update
- ✅ Shah & Farquhar, "AGI Safety and Alignment at Google DeepMind: summary of recent work" (31 Jul 2026) — gdmalignment.substack.com
- ✅ Amodei, "The Urgency of Interpretability" (Apr 2025) — darioamodei.com
- ✅ Hendrycks & Hiscott, "The Misguided Quest for Mechanistic AI Interpretability" (15 May 2025) — ai-frontiers.org
- ✅ Potts, interpretability blog post (8 Aug 2025) — web.stanford.edu/~cgpotts/blog/interp
- ◐ Sharkey et al., "Open Problems in Mechanistic Interpretability" — arXiv:2501.16496
- ✅ Neel Nanda, MATS 12.0 stream doc (Oct 2026) — digested in `field-map/sources/neel_mats12_digest.md`

**Applied results (the scorecard's load-bearing rows)**
- ✅ Kramár et al., "Building Production-Ready Probes for Gemini" — arXiv:2601.11516 (Table 3 checked)
- ✅ Anthropic, "Next-generation Constitutional Classifiers" (9 Jan 2026) — arXiv:2601.04603
- ✅ AuditBench (10 Mar 2026) — arXiv:2602.22755; alignment.anthropic.com/2026/auditbench
- ✅ Anthropic, "Automated auditing agents" (Jul 2025) — alignment.anthropic.com/2025/automated-auditing
- ◐ Marks et al., "Auditing language models for hidden objectives" — arXiv:2503.10965
- ✅ Natural Language Autoencoders (7 May 2026) — transformer-circuits.pub/2026/nla
- ✅ "Verbalizable Representations Form a Global Workspace" (J-lens, 6 Jul 2026) — transformer-circuits.pub/2026/workspace
- ◐ Karvonen et al., Activation Oracles — arXiv:2512.15674
- ✅ "Current activation oracles are hard to use" (3 Mar 2026) — lesswrong.com/posts/LXQBcztrWKhtcgQfJ
- ◐ Unverbalized eval-awareness model organism — arXiv:2611.09945
- ✅ Aranguri & Bloom, "Verbalized eval awareness inflates measured safety" (4 May 2026) — lesswrong.com/posts/mDriHK4beN5rq2tAA
- ◐ Hua et al., steering against eval awareness — arXiv:2510.20487
- ◐ Wu et al., AxBench — arXiv:2501.17148; Jørgensen & Hansen partial rebuttal — arXiv:2605.31183
- ◐ SAE sanity checks (random baselines) — arXiv:2602.14111
- ◐ Model Forensics — arXiv:2606.26071
- ✅ "SFT Drives Gemini's Safety Properties" (13 Jun 2026) — lesswrong.com/posts/nLrrYweeFxgXACSmS
- ◐ Arditi et al., refusal direction — arXiv:2406.11717
- ◐ Wang et al., persona features control emergent misalignment — arXiv:2506.19823
- ◐ Casademunt et al., concept-ablation fine-tuning — arXiv:2507.16795
- ◐ Goldowsky-Dill et al., deception probes — arXiv:2502.03407
- ◐ Minder et al., narrow fine-tuning leaves readable traces — arXiv:2510.13900

**Probe robustness / CoT monitorability**
- ◐ Bailey et al., Obfuscated Activations — arXiv:2412.09565 (ICLR 2026)
- ◐ Gupta & Jenner, RL-Obfuscation — arXiv:2506.14261
- ◐ McGuinness et al., Neural Chameleons — arXiv:2512.11949
- ◐ Korbak et al., CoT Monitorability position paper — arXiv:2507.11473
- ◐ Baker et al., monitoring reasoning models / obfuscated reward hacking — arXiv:2503.11926
- ✅ OpenAI, "What affects chain-of-thought monitorability across the model lifecycle?" (10 Nov 2026) — openai.com/safety-alignment/cot-monitorability-model-lifecycle

**Ambitious / weights-first**
- ◐ Gao et al., weight-sparse transformers — arXiv:2511.13653
- ◐ Bushnaq, Braun, Sharkey et al., SPD — arXiv:2506.20790

**Standing lesson**
- ⚠ **FLAG:** A research agent's *fetched summary* of the Anthropic priorities post produced a fake verbatim quote ("geared toward present-day safety applications"). The fact-checker caught it against the primary text. **Never take a quote from a summary.**

## Tier J (chapters 11–17) — applied white-box interp (fact-checked per chapter; reports in `tier-j-review/`)

Symbols as above: ✅ checked against the primary source by a fact-checker agent; ◐ checked via abstract or secondary source only.

**Probes in production (ch. 11)**
- ✅ Kramár et al., production-ready probes for Gemini — arXiv:2601.11516
- ✅ Anthropic, next-generation Constitutional Classifiers (Jan 2026) — anthropic.com/research/next-generation-constitutional-classifiers
- ✅ Hewitt & Liang, control tasks / selectivity — arXiv:1909.03368
- ✅ Goldowsky-Dill et al., deception probes — arXiv:2502.03407 · ✅ black-to-white monitors — arXiv:2507.12691
- ✅ Entity-level hallucination probes — arXiv:2509.03531
- ✅ Bailey et al., Obfuscated Activations — arXiv:2412.09565 · ✅ RL-Obfuscation — arXiv:2506.14261 · ✅ Neural Chameleons — arXiv:2512.11949
- ✅ XSTest — arXiv:2308.01263

**Steering and the refusal direction (ch. 12)**
- ✅ Arditi et al., refusal is mediated by a single direction — arXiv:2406.11717
- ✅ Wollschläger et al., the geometry of refusal — arXiv:2502.17420
- ✅ AxBench — arXiv:2501.17148 · ✅ SAE steering rebuttal — arXiv:2605.31183
- ✅ Persona vectors — arXiv:2507.21509 · ✅ Persona features control EM — arXiv:2506.19823 · ✅ CAST — arXiv:2409.05907
- ◐ Zhao et al., harmfulness vs refusal directions — arXiv:2507.11878 · ◐ Marshall et al., affine concept editing — arXiv:2411.09003

**Diffing, forensics, eval awareness (ch. 13)**
- ✅ Minder et al., narrow fine-tunes leave readable traces — arXiv:2510.13900
- ✅ GDM model forensics — arXiv:2606.26071 · ✅ Bogdan et al., thought anchors — arXiv:2506.19143
- ✅ Chen et al., reasoning models don't always say what they think — arXiv:2505.05410 · ✅ Arcuschin et al. — arXiv:2503.08679
- ✅ Korbak et al., CoT monitorability — arXiv:2507.11473

**Readers (ch. 14)**
- ✅ Patchscopes — arXiv:2401.06102 · ✅ LatentQA — arXiv:2412.08686 · ✅ Activation oracles — arXiv:2512.15674
- ✅ Natural Language Autoencoders — transformer-circuits.pub/2026/nla · ✅ Global workspace / J-lens — transformer-circuits.pub/2026/workspace

**SAEs and attribution graphs (ch. 15)**
- ✅ Kantamneni et al., SAE probing — arXiv:2502.16681 · ✅ Chanin et al., feature absorption — arXiv:2409.14507
- ✅ Random/frozen SAE baselines — arXiv:2602.14111 · ✅ CRV (Meta FAIR) — arXiv:2510.09312
- ✅ Attribution graphs methods — transformer-circuits.pub/2025/attribution-graphs/methods.html

**Auditing and model organisms (ch. 16)**
- ✅ Sleeper agents — arXiv:2401.05566 · ✅ Alignment faking — arXiv:2412.14093 · ✅ Emergent misalignment — arXiv:2502.17424
- ✅ Hidden-objectives auditing game — arXiv:2503.10965 · ✅ AuditBench — arXiv:2602.22755 · ✅ UK AISI sandbagging game — arXiv:2512.07810

**Also cited in Tier J (non-arXiv; checked in the chapter fact-check rounds)**
- ✅ "Current activation oracles are hard to use" (AO red-team, LW, Mar 2026) — lesswrong.com/posts/LXQBcztrWKhtcgQfJ
- ✅ GLM-5 eval-awareness steering replication (LW) — lesswrong.com/posts/HhF5kESdtPHku7kim
- ✅ Verbalized eval awareness inflates measured safety (LW, May 2026) — lesswrong.com/posts/mDriHK4beN5rq2tAA
- ✅ Probes as RL penalties against reward hacking (AF, Dec 2025) — alignmentforum.org/posts/R5MdWGKsuvdPwGFBG
- ✅ Model diffing agents (AF, Jun 2026) — alignmentforum.org/posts/qi4mNbZYAFDYwfRba
- ✅ Automated auditing agents (Anthropic, Jul 2025) — alignment.anthropic.com/2025/automated-auditing
- ✅ AuditBench (Anthropic, Mar 2026) — alignment.anthropic.com/2026/auditbench
- ✅ Petri (Anthropic, Oct 2025) — alignment.anthropic.com/2025/petri · ✅ Docent (Transluce, Mar 2025) — transluce.org
- ✅ Teaching Claude Why (Anthropic, May 2026) — alignment.anthropic.com/2026/teaching-claude-why · ✅ Model Spec Midtraining (Anthropic, May 2026)
- ✅ OpenAI, CoT monitorability across the model lifecycle (Nov 2026; GPT-6 Astra degradation) — openai.com/safety-alignment/cot-monitorability-model-lifecycle
- ✅ OpenAI, SAE latent attribution (Dec 2025) — openai.com/safety-alignment/sae-latent-attribution
- ✅ Anthropic interpretability priorities update (3 Dec 2026) — transformer-circuits.pub/2026/priorities-update

**Training-side interp (ch. 17)**
- ✅ CAFT — arXiv:2507.16795 · ✅ Grosse et al., influence functions — arXiv:2308.03296
- ◐ TracIn — arXiv:2002.08484 · ◐ TRAK — arXiv:2303.14186
- ✅ WMDP / RMU — arXiv:2403.03218 · ✅ Farrell et al., SAE unlearning — arXiv:2410.19278 · ✅ SSPU — arXiv:2505.24428 · ✅ Deeb & Roger, relearning — arXiv:2410.08827

## By experiment / direction
_(empty — the loop appends here)_

## Datasets
_(empty)_
