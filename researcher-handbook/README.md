# Researcher Handbook — how to think, plan, execute & write like a senior interp researcher

A practical, source-grounded field guide for turning yourself into a
senior / frontier-lead mechanistic-interpretability researcher. It's the *meta* layer
above the textbook: the textbook (`../textbook/`) teaches you interp; this teaches you
how to **do research** in it.

Every claim was researched from primary sources and then **independently
fact-checked by a separate verifier pass** (citations re-fetched, attributions
challenged, unverifiable claims flagged or removed). Where a source is soft, the text
says so.

---

## The five chapters

| # | Chapter | The question it answers |
|---|---------|-------------------------|
| 01 | [Taste & Hypotheses](01_taste_and_hypotheses.md) | How do I build judgment, turn a vague topic into ONE testable question, and generate hypotheses I can kill? Includes the MATS bar. |
| 02 | [Prioritization & Decisions](02_prioritization_and_decisions.md) | What do I do next under uncertainty? Value of information, cheap kill tests, when to pivot vs. persevere, forecasting. |
| 03 | [Experiment Design](03_experiment_design.md) | Inside one experiment: which metric, dataset, method, and evals — and *why*. Where interp results become artifacts. |
| 04 | [Reading Papers](04_reading_papers.md) | How to read efficiently and adversarially; the barbell strategy; a living literature map. |
| 05 | [Writing & Shipping](05_writing_and_shipping.md) | How to write so it lands, headline your finding, and decide *where* to publish. "Silent work isn't valued." |

---

## The through-line: one research loop

The chapters are five views of a single loop. This is what a senior researcher
actually runs, and it maps onto the slash-commands installed in this repo:

```
  fuzzy interest
        │  Ch.01 §2  — narrow to a concrete model+behavior+dataset      → /scope
        ▼
  ONE sharp question
        │  Ch.01 §3  — hypothesis + evidence FOR/AGAINST + assumptions
        │  Ch.04     — read the closest prior art, adversarially        → /novelty  /research-brainstorm
        ▼
  hypothesis with a falsifier
        │  Ch.02     — is this the highest information-per-hour thing?
        │              what's the cheapest kill test?
        ▼
  prioritized experiment
        │  Ch.03     — pick metric/dataset/method/evals; write the
        │              outcome→meaning table BEFORE running             → /implement
        ▼
  result
        │  Ch.02 §5  — expected vs. surprising? artifact check first    → /analyze
        │  Ch.01 §5  — treat excitement as evidence of a bug
        ▼
  a claim you believe
        │  Ch.05     — compress to 1–3 claims, headline it, pick venue  → /distill
        ▼
  shipped, legible work
```

The **`research-loop/`** folder (see its `README.md`) is the autonomous,
audited version of this same loop — including the mandatory verifier + reviewer gate
that this handbook was itself built with.

---

## How to use this handbook

- **Read once, top to bottom,** to get the whole model in your head (~1 hr).
- **Then use it as a checklist.** Before each phase, re-open the relevant chapter's
  checklist: hypothesis (01 §3), experiment (03 §5), write-up (05 §3).
- **Run the recurring self-test (from Ch.01 §4):** every week or two, do a
  MATS-style sprint — pick an interesting question, spend ~12 focused hours gathering
  evidence *for and against* one hypothesis, and write a crisp executive summary.
  That single exercise trains taste, rigor, and communication at once. Keep the
  write-ups; watching them improve *is* your progress.

## The distilled operating creed

> Pick an **interesting** question (not just an important one). Write the hypothesis
> and the evidence **for and against** it before you run anything. Order your
> experiments by **information-per-hour** and do the **cheapest kill test** first.
> **Predict** the result, then update on **surprise, not confirmation** — and run the
> **artifact check** before you believe a beautiful result. Compress the survivor to
> **one to three specific, evidence-backed claims**, **headline** it in one sentence,
> and **ship it** where the feedback is — because unshipped work didn't happen.

---

## A note on how this was made

This handbook is a worked example of its own method. It was built by fanning out four
research agents over primary sources, then gating each one behind an **independent,
adversarial verifier** that re-fetched every citation. The verifiers caught and
corrected real errors — a misattributed coinage ("luck surface area" is Jason
Roberts', not Nanda's), a quote that wasn't actually in the source ("tune your idea"),
and several imprecise titles. That find → verify → correct → ship pipeline *is* the
senior-researcher discipline the handbook describes. Trust, but verify — including
your own agents.
