# Field Map — Mechanistic Interpretability, as of December 2026

**What this is:** a sourced, fact-checked map of where mech interp *was, is, and is going*. It covers
labs (frontier and small), people and how their views changed, debates, what applied interp has
actually achieved against baselines, and where to position yourself.

**Last reviewed:** 2026-12-04 · **Verification status:** see `VERIFICATION_LOG.md` · **Build plan / resume:** `PLAN.md`

## Read in this order

| # | File | Answers |
|---|---|---|
| 0 | **This page** | The one-page state of the field |
| 1 | [`01_eras_and_timeline.md`](01_eras_and_timeline.md) | How did we get here, and where's it heading? |
| 2 | [`02_labs.md`](02_labs.md) | What is each lab betting on, and how has that changed? |
| 3 | [`03_people_and_views.md`](03_people_and_views.md) | Who believes what, and who changed their mind? |
| 4 | [`04_debates_and_cruxes.md`](04_debates_and_cruxes.md) | What's contested, and what result would settle it? |
| 5 | [`05_applied_interp_scorecard.md`](05_applied_interp_scorecard.md) | What actually works, against which baseline? |
| 6 | [`06_directions_and_positioning.md`](06_directions_and_positioning.md) | What should *I* work on? |
| — | [`sources/neel_mats12_digest.md`](sources/neel_mats12_digest.md) | Neel Nanda's late-2026 research taste, digested (our notes; the raw doc export sits in the gitignored `_sources/` and is not redistributed) |
| — | [`research/`](research/) | Raw, per-slice research notes with confidence tags |

---

## The state of the field in one page

**1. Safety-motivated interp changed its success criterion.** From roughly 2020 to 2024 a result
counted if the explanation was compelling: circuits, then SAE features, then attribution graphs.
Since 2025, in the safety-motivated, lab-adjacent part of the field (GDM, Anthropic alignment, MATS,
Alignment Forum), it counts if it **beats a tuned baseline (prompting, reading the CoT, a linear
probe, a black-box agent) on a task that matters.** That is the "upheaval" in applied interp. It is
a change of yardstick more than of technique. *Scope note:* academic and science-motivated interp
(BlackboxNLP/ACL/NeurIPS work, interp for scientific discovery) still judges work mainly on
mechanism, faithfulness and causal validity. The two cultures increasingly talk past each other
(see `04` §11).

**2. The trigger was partly evidence, partly demand.** In March 2025 GDM's team published negative
results: SAEs underperformed linear probes on out-of-distribution downstream tasks. It deprioritised
SAE research and in December 2025 published *A Pragmatic Vision for Interpretability*. AxBench
(Jan 2025: prompting beats SAE steering) came before the pivot. Two later results *corroborated*
rather than triggered it: random-SAE sanity checks (Feb 2026) and AuditBench (Mar 2026; scaffolded
black-box tools beat white-box tools for auditing agents). Demand mattered as much as evidence:
short timelines, the need for cheap production monitors, and system cards wanting white-box evidence
(see `05`).

**3. Not everyone agrees on ambition, but behaviour converged.** Leo Gao (OpenAI) answered with *An
Ambitious Vision* within days, and Dario Amodei's 2027 goal ("interpretability can reliably detect
most model problems") is still on the books. Yet Anthropic's Dec 2026 interp priorities update, written by Jack Lindsey, says
"Interpretability is needed for present-day safety work." It describes a shift toward research likely
to affect safety "either immediately or in the medium term (6 to 18 months)." The ambitious bets now live in **weights**: parameter
decomposition (Goodfire) and weight-sparse transformers (OpenAI). Both are still small-scale.

**4. The clearest serving-path win is the oldest tool.** Linear probes run as cheap first-stage
monitors in Gemini (cyber misuse) and Claude (next-generation Constitutional Classifiers). **They win
on cost and latency, not raw accuracy.** They are also **evadable**: adversarial input
suffixes can drive probe recall to zero (Obfuscated Activations), RL can teach models to evade probes
(RL-Obfuscation), and trigger-conditioned fine-tuning can make models evade even *unseen* probes
(Neural Chameleons). Beyond the user-serving path, Anthropic reports NLAs and its oracle lens are
"currently employed in our production monitoring pipelines" for training runs and internal
deployments ([Lindsey, Dec 2026](https://transformer-circuits.pub/2026/priorities-update/index.html)). They also inform pre-deployment decisions in system cards.

**5. The 2026 frontier is "readers."** Their lineage runs Patchscopes / SelfIE / LatentQA (2024) →
activation oracles (Dec 2025) → Natural Language Autoencoders and the J-lens / global-workspace paper
(2026). These tools translate activations into language. Anthropic used them in pre-deployment audits
and **reports** *unverbalized* eval awareness (Claude Opus 4.6) and unverbalized reasoning about
how it would be graded (Mythos Preview). **Treat those as
hypotheses, not ground truth:** the readers can confabulate, and no method has yet passed a
ground-truth test for unverbalized eval awareness (point 6). They are also expensive, and they fail
independent red-teams on hard tasks.

**6. Our judgment of the biggest open problem, through a safety lens: cognition that isn't in the
text.** Unverbalized eval awareness, concealment, and latent reasoning are where black-box methods
are structurally blind and labs need answers now. A 2026 test found probes, J-lens, and activation
oracles **all failed** to reliably detect unverbalized eval awareness in a model organism. As far as
we know, NLAs were not tested there, and that is itself an open slot. GDM calls "preparing for future models
without a monitorable chain of thought" *a* key goal of its interp work. That matters more now that
OpenAI reports CoT-monitorability **degradation** in GPT-6 Astra (Nov 2026; one lab's self-report on
one model). **The catch:** outside model organisms there is no ground
truth, and inside them the hiding was trained in, which may not resemble the natural kind. For a
newcomer this problem is a graveyard as easily as a goldmine. Ground-truth construction *is* the
research (see `05`, "The ground-truth problem").

**7. Interp is merging into a broader empirical "safety science."** The new topics are model
forensics, the science of post-training (e.g. "SFT drives Gemini's safety properties"), model
character and personas, emergent misalignment, and CoT monitorability. Neel Nanda's own MATS
application task is now "an interesting AI safety research problem of your choice."

**8. The ecosystem professionalised.** Goodfire raised $150M at $1.25B on an "intentional design"
thesis. Apollo became a PBC with a monitoring product. OpenAI's Nov 2026 pilot embedded Apollo, METR,
Transluce and Goodfire as outside assessors. Neuronpedia is the public front-end for lab tools.
Funding is concentrated in a few sources. **No regulation requires interp:** system-card white-box
sections are voluntary. Embedded assessment and access agreements are the main policy levers for
interp (see `02`).

**9. Agents now do much of the work. The human edge is taste and verification.** Neel's #1 advice is
"sanity-check your agent." Applicants who used LLMs agentically were accepted at about 3× the rate of
those who used them for polish (Neel's number; correlational, and confounded by applicant strength), and applications that look agent-forwarded are rejected.

**10. Where to stand** (see `06`): unverbalized-cognition detection, *if you can build ground truth*;
CoT faithfulness and thought anchors; model forensics on real transcripts; red-teaming meta-models;
probes under optimisation pressure. Many of these will be crowded with MATS scholars by 2027, so `06`
also names less-crowded next-wave bets. Learn the
classics (circuits, SAEs, grokking) as *foundations*, not as research topics.

---

## How this map was built (so you can trust it the right amount)

1. Neel Nanda's MATS 12.0 doc (Oct 2026) was exported and digested.
2. Five parallel research agents, one per slice (Anthropic; GDM/OpenAI/Meta; small labs and
   academia; people and debates; applied results), searched primary sources. Each claim is tagged
   [primary/secondary] and HIGH/MED/LOW.
3. The synthesis is in files 01–06.
4. An independent **fact-checker** agent and **reviewer** agent loop until there are 0 wrong claims
   and the reviewer passes. The outcome is logged in `VERIFICATION_LOG.md`.

**Known weak spots:** first-person 2026 views of Olah and Batson; primary text of
system-card white-box sections; 2026 output of OpenAI's interp team, EleutherAI, and several academic
labs; exact numbers in some 2026 papers read only as abstracts.
