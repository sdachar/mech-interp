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

## By experiment / direction
_(empty — the loop appends here)_

## Datasets
_(empty)_
