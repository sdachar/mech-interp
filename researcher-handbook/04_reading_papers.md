# 04 — How to Read Papers

> Reading is a *skill with a method*, not an obligation to read start-to-finish.
> The goal is to extract exactly what you need, at the depth your goal requires, and
> to read interp papers *adversarially*.

*Fact-checked against primary sources by a separate verifier pass. Sources at the
bottom.*

---

## 1. Keshav's three-pass method (the backbone)

Never read a paper linearly. Read in up to three passes, each a superset of the
last, and **stop as soon as the paper has given you what you need.**

**Pass 1 — the skim (5–10 min).** Title, abstract, intro, section/sub-headings,
conclusions, glance at references. Goal: decide whether to go further. By the end
you should answer the **five Cs**:

- **Category** — what kind of paper (measurement, analysis, new technique)?
- **Context** — which papers it relates to; what theory it stands on.
- **Correctness** — do the assumptions look valid?
- **Contributions** — what's actually new?
- **Clarity** — is it well written?

Most papers get *rejected* here. That's the point.

**Pass 2 — the read (~1 hr).** Read the body, but ignore proofs/derivations.
**Look hard at every figure, table, and axis** — mislabeled or unconvincing plots
are where weak papers break. Mark references worth reading. You should now be able
to summarize the paper to someone else and say whether it's relevant.

**Pass 3 — the virtual re-implementation (4–5 hrs).** Mentally (or actually)
reconstruct the work: make the same assumptions, re-derive the result, note where
you'd have done it differently. This surfaces hidden assumptions and unstated
limitations — the depth you need to *review* a paper or *build directly on it.*

**Literature-survey meta-procedure:** use Pass 1 across ~15 papers found via search
and citations to map the space, spot the recurring senior authors and top venues,
then do Passes 2–3 on the key ones.

---

## 2. Andrew Ng — breadth, parallelism, the four questions

Complementary, and about *volume*. Don't read one paper end-to-end. Compile 5–20
papers and read them **in parallel** — skim ~10–20% of each, then triage. Depth
follows count:

- **~5–20 papers** → enough to *implement* in an area.
- **~50–100 papers** → genuine domain mastery.

For a single paper, take **multiple passes** and ask Ng's **four questions**:

1. What did the authors try to accomplish?
2. What were the key elements of the approach?
3. What can I use myself?
4. What other references do I want to follow?

To understand the math, **re-derive it from scratch**; to understand the code,
**re-implement it** (or run an open-source version).

---

## 3. How interp researchers read (Neel Nanda)

Nanda's *Extremely Opinionated Annotated List of My Favourite Mech-Interp Papers*
models the field's style: for each paper he states explicitly **which parts to
engage deeply, which to skim, which to skip.** The strategy is a **barbell** —
minimal effort on most papers, intense effort on a few load-bearing ones. Concrete
moves: write a summary in your own words; be able to state *why the paper exists*
(its motivation/problem).

Interp papers over-claim from correlational evidence, so read **adversarially** and
extract **five things**:

- **Claim** — the precise mechanistic assertion (not the abstract's spin).
- **Method** — patching / ablation / probe / SAE, and on which model + dataset.
- **Evidence** — which figure actually supports the claim, and how strong the effect.
- **What would falsify it** — the result the authors would *not* have wanted.
- **What's load-bearing** — the single component/assumption that, if removed,
  collapses the conclusion.

---

## 4. Keep a literature map, not a PDF pile

- **Annotated bibliography** — one card per paper: *claim / method / evidence
  strength / your critique / follow-ups.*
- **Living map** — group papers by mechanism and by open problem, so you can see the
  gaps.
- **Date your notes** — so you know what you believed *before* vs. *after* a paper
  (mirrors the pre-registration habit in Ch. 02–03).
- **Spaced review** — periodically re-skim your one-line summaries so the map stays
  in working memory.

> In this repo, offload the heavy first-pass sweeps to the `paper-scout` and
> `novelty-scout` agents (run cheap, on Haiku), and mirror what survives into the
> root **`REFERENCES.md`** with an evidence tier. On a cold restart, `REFERENCES.md`
> is your fastest map of what's already been read.

**Quotable:** *"The paper is a resource, not an obligation — read exactly as deep as
your goal requires."*

---

## Sources (verified)

- S. Keshav, **"How to Read a Paper"** (ACM SIGCOMM CCR, 2007) — [ACM](https://dl.acm.org/doi/10.1145/1273445.1273458) / [PDF](https://web.stanford.edu/class/ee384m/Handouts/HowtoReadPaper.pdf). *Primary; canonical source for the three-pass method and five Cs (verified verbatim).*
- Andrew Ng, paper-reading advice (Stanford CS230) — [KDnuggets writeup](https://www.kdnuggets.com/2019/09/advice-building-machine-learning-career-research-papers-andrew-ng.html). *The talk is primary; cited via a faithful transcription. Four questions verified verbatim.*
- Neel Nanda, **"An Extremely Opinionated Annotated List of My Favourite Mechanistic Interpretability Papers"** (v2, 2024) — [neelnanda.io](https://www.neelnanda.io/mechanistic-interpretability/favourite-papers). *Primary; models engage/skim/skip reading for interp.*
