# 06 — Directions and Positioning: where to stand to be ahead

*As of 2026-12-04. The opinionated page: a strategic read of the field, built from 01–05 and Neel's
MATS 12.0 list (`sources/neel_mats12_digest.md`), plus how to read papers and which skills to build.
These are judgment calls, not facts. Push back on them.*

## The strategic read in five sentences

1. Safety-motivated interp has **converged on a success criterion** ("beats a tuned baseline on a
   task that matters"), even where people disagree about ambition. Science-interp still uses
   mechanism and faithfulness (`04` §11).
2. **The scarce resource is no longer technique.** Agents can run probes, SAEs and patching. What's
   scarce is **choosing problems where internals are necessary**, **building ground truth**, and
   **verifying** results skeptically.
3. In our judgment, the **highest-value open slot** is reading cognition that is *not in the text*:
   unverbalized eval awareness, concealment, latent reasoning. Its central difficulty is that
   **ground truth barely exists** (`05`, "The ground-truth problem").
4. The **ambitious bet isn't dead; it moved** to weights (parameter decomposition, weight sparsity)
   and to models designed to be legible. That is a contrarian long bet, not today's mainstream.
5. "Being ahead" means **having taste about which results are real** and **picking problems before
   they're crowded**. Following the top mentor's list is necessary context, not a strategy: hundreds
   of applicants read the same list.

## How to read a 2026 interp paper (checklist from `05`'s red flags)

1. What's the **baseline**, and was it **tuned** with comparable effort? Is "just prompt it" there?
2. Is the **label** ground truth, a model-organism artifact, or a behavioural proxy?
3. **Tool in isolation, or in an agent/realistic workflow?** (the AuditBench gap)
4. For steering: **random and control vectors of matched norm**?
5. For probes: tested under **distribution shift** and **optimisation pressure**? At what **base rate**?
6. For readers (NLA/AO/J-lens): a **text-only control**?
7. **Seeds, variance, multiple models?** Or one lab, one model, one run?
8. Who wrote it, and do they **benefit from the result**? (Lab tool papers, vendor science claims.)
9. Is the exciting claim's **dumbest alternative explanation** ruled out?

## Skills to build, in order of leverage

1. **Baseline design and tuning:** comparable effort on the black-box baseline.
2. **Ground-truth and model-organism construction:** SDF, narrow fine-tuning, implanted behaviours;
   knowing their artifacts.
3. **Statistics:** confidence intervals across seeds, base-rate arithmetic, multiple-comparison
   awareness, noise ceilings.
4. **Probes done right:** layer/position sweeps, long-context aggregation, low-base-rate calibration,
   evasion tests.
5. **Black-box craft:** CoT reading at scale (Docent-style), resampling, prefill, counterfactual edits.
6. **Agentic research hygiene:** persistent kernel, checkpointing, *verifying the agent's numbers*.
   This is Neel's "most important piece of advice."
7. **Working on real models:** nnsight or raw hooks on Qwen 3.5/3.6, Gemma 3 + Gemma Scope 2, DeepSeek
   v4 flash, on rented GPUs.
8. **Reading meta-model papers critically:** NLAs, J-lens, activation oracles, AObench.

## What to stop doing (as research, not as learning)

- New SAE variants without a downstream task and baseline.
- Circuit discovery on a random task "because IOI did it."
- GPT-2 small as the *research* subject. "There's no good reason to use GPT-2 in your application at
  this point" (Neel).
- Results without random-vector and control-condition baselines.
- Unverbalized-cognition claims with no stated label.

## How to stay on top (a lightweight monitoring routine)

| Cadence | Source | Why |
|---|---|---|
| Weekly | [transformer-circuits.pub](https://transformer-circuits.pub), [alignment.anthropic.com](https://alignment.anthropic.com), [GDM alignment substack](https://gdmalignment.substack.com), [OpenAI alignment blog](https://alignment.openai.com) | Lab primary sources |
| Weekly | Alignment Forum / LessWrong, interpretability tag | Where Neel's team, MATS scholars and critics post first |
| Monthly | Neuronpedia blog; Goodfire research; Transluce; UK AISI blog | Tools and open artifacts you can use immediately |
| Monthly | arXiv cs.CL/cs.LG interp; BlackboxNLP | Academic science-interp, the other culture |
| Each cohort | Neel's MATS problem list; MATS stream pages | Leading indicator of what top mentors think matters (and so what will soon be crowded) |
| Each release | Frontier **system cards** (white-box sections) | Where interp actually affects deployment decisions |
| Quarterly | Re-run this field map's verify/review loop; score the `01` forecasts | Interp dates in months |

## The honest caveats on this page

- It leans on Neel's lens because his doc is the richest public statement of taste. Anthropic's
  ambitious wing, Goodfire, OpenAI's sparse-circuits camp, and academic science-interp would rank
  weights-first and mechanism-first work higher.
- Our 2026 knowledge of Olah's and Batson's personal views is thin (see `03`). Lindsey's Dec 2026 priorities post is the best first-person Anthropic statement.
- Several 2026 claims rest on single sources or abstracts (see `VERIFICATION_LOG.md`).
