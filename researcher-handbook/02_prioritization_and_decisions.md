# 02 — Prioritization & Decisions Under Uncertainty

> How a senior researcher decides *what to do next* when everything is uncertain:
> ordering sub-problems, valuing information, killing directions, and forecasting
> outcomes so surprise becomes signal.

*Fact-checked against primary sources by a separate verifier pass. Soft
attributions are flagged. Sources at the bottom.*

---

## 1. Research is a stochastic decision process (Steinhardt)

Reframe a project as a **multi-round game**: each round you take an action that
yields *stochastic* information at *stochastic* cost, optimizing two competing
objectives at once — **maximize probability of eventual success** *and* **minimize
expected time spent.** The naive orderings (easiest-first, hardest-first, or strict
dependency order) are usually wrong.

**The algorithm.** Decompose the project into components/assumptions, then (verbatim
from Steinhardt):

> "Do the components in order from most informative per unit time to least
> informative per unit time."

Two concrete ranking rules:

- **Method 1 — expected time saved:** prioritize the component whose *failure*
  would let you abandon the most downstream work. You are shopping for cheap
  disproof of the whole project.
- **Method 2 — failure-rate sort:** compute `λ = −ln(P(success)) / duration` for
  each component and **sort in decreasing λ.**
  *Illustrative* example (these numbers are ours, not Steinhardt's):
  Task A = 12 h at 90% → λ ≈ −ln(0.9)/12 ≈ 0.009; Task B = 2 h at 65% →
  λ ≈ −ln(0.65)/2 ≈ 0.215. **Do B first** — it resolves far more uncertainty per
  hour, even though A is "more likely to work."

**Two modes — know which you're in:**

- **De-risking mode:** *"determine if the problem is infeasible as quickly as
  possible."*
- **Execution mode:** *"assume the problem is feasible and solve it quickly."*
- Master pattern (verbatim): *"De-risk all components (to the extent feasible),
  then execute."* Front-load the experiments that could kill the project; only pour
  engineering effort in once the load-bearing assumptions survive.

**Interp translation:** before building a clean SAE-feature-steering pipeline,
first cheaply check that the feature you care about is even *linearly decodable and
causally active* on a 50-prompt slice. That one probe has enormous λ.

---

## 2. Value of information — "when will my view change?"

The unifying question:

> **What experiment would most change my beliefs, and what is the cheapest
> experiment that could kill my main hypothesis?**

You are not accumulating evidence — you're **resolving uncertainty.** The
pre-registration discipline, done *before* running:

1. Write hypothesis **H** and your current credence **P(H)** — e.g. "0.7 that this
   head is doing induction."
2. For each candidate experiment, write **both outcomes and the posterior each
   implies:** *"If I see X, P(H) → 0.9; if I see Y, P(H) → 0.15."*
3. **Expected information gain ≈ how far apart those two posteriors are, weighted
   by how likely each outcome is.** An experiment where both outcomes leave you at
   ~0.7 is worthless *however cheap* — it cannot move you.
4. Prefer the experiment with the widest belief-swing **per unit cost.** Usually
   this is a **cheap kill/ablation**, not an expensive confirmation.

**Rank by discriminating power, not by likelihood of "working."** A confirmation
that H predicted is *weak* evidence — many hypotheses predict it. A result that
*only* H predicts, or that would *falsify* H, is *strong*. This is Method-1 logic at
the belief level: buy disproof cheaply.

The pre-committed **"what would change my mind"** line is the antidote to post-hoc
rationalization: if you don't name the falsifying result in advance, you'll explain
away whatever you see.

> This is why the repo's checkpoint schema and `/analyze` force a *falsifier* field.
> An idea with no falsifier does not graduate.

---

## 3. Prioritizing the next experiment

**ICE (Sean Ellis):** score each candidate 1–10 on **Impact × Confidence × Ease**,
multiply, sort. Fast and teachable; it forces "how confident am I this pans out?"
*into* the ranking. Caveat: ICE is a growth-hacking heuristic — the numbers are
subjective and gameable. Use it to force a ranking conversation, not as ground
truth.

**Cheap-kill-before-expensive-confirm (the researcher's version):** explicitly name
your project's **riskiest assumption** and attack *it* first. If a $5, 20-minute
experiment can invalidate a month of work, it outranks everything.

Grounding from the masters:

- **Hamming, *You and Your Research* (1986):** *"If you do not work on an important
  problem, it's unlikely you'll do important work."* Impact is a *precondition*, not
  a tiebreaker. His **"open door"** point: working with the door open — staying close
  to what the field considers important — correlates with doing important work.
- **Schulman, *An Opinionated Guide to ML Research* (2017):** the **"10% or 10×?"**
  test — will this improve the metric by 10% or 10×? Incremental gains matter *only*
  in service of a larger goal. He recommends **goal-driven over idea-driven research**
  for most people: *"Most people should pursue goal-driven research, and most
  successful people have."* A concrete capability vision gives you a differentiated
  perspective, resists getting scooped, and sustains motivation through long
  projects. (Trade-off he names: idea-driven work risks duplicating others;
  goal-driven risks betting on the wrong goal. He also warns *not to take the goal
  too literally* — keep your solutions general.)
- **Thurston, *On Proof and Progress in Mathematics* (1994):** progress = *advancing
  human understanding*, not just producing results. Prioritize experiments that
  would genuinely **change how you or the field understand the mechanism**, over
  those that merely add a confirming data point.

---

## 4. Pivot vs. persevere vs. kill

The central asymmetry (Schulman): **abandoning promising ideas prematurely is more
common than over-commitment.** Most valuable projects need *months* of persistence.
So the default is **persevere** — but with *pre-committed exits.*

Decision rules:

- **Pre-register kill criteria.** Before starting, write: *"I abandon this if
  [specific negative result] by [date/effort budget]."* A written trigger beats
  in-the-moment sunk-cost reasoning.
- **Dry-detection.** If you've run several high-λ experiments, beliefs *aren't
  moving*, and no clear next probe exists — the well is dry; pivot. (This repo's
  loop encodes it as **K = 3 consecutive dry iterations → stop.**)
- **Sunk cost is irrelevant** to the go/no-go call — only expected *future*
  information-per-effort counts. Ask *"Would I start this today knowing what I
  know?"*, not *"Look how much I've invested."*
- **Switch-in criterion.** A *new* idea earns interruption only if it can be
  **tested quickly and shows clear potential.** Otherwise, log it and stay on task.
  Consider a fixed **exploration budget** (e.g. Fridays) so new ideas don't derail
  the main line.
- **"Strong opinions, weakly held"** (Paul Saffo, mid-1980s, as a *forecasting*
  mantra): form a firm tentative view fast, then *systematically tear it apart.*
  Commit hard enough to design a decisive experiment; hold loosely enough to drop it
  when the experiment says so. *Flagged abuse:* critics (e.g. Commoncog) note the
  slogan is often used to mean "opinions held cheaply and defended loudly" — the
  disciplined version requires actually *specifying what evidence flips you*, which
  loops back to §2.

---

## 5. Forecasting outcomes before you run

**Write your predicted result — with a probability — before every experiment.**
This (a) calibrates you over time (track predictions vs. outcomes) and (b) makes
surprise *legible*.

The core updating rule — **surprise ≠ expectation:**

- **Expected result:** weak update. Already priced in; keep going.
- **Surprising result:** strong update *and a fork* — either (i) you've found
  something real and should chase it, or (ii) your setup is broken. **Always run the
  artifact check first** on a surprising positive; interp results are notoriously
  seductive and often bugs, leakage, or metric artifacts.
- A result you *can't* predict either way (§2) means the experiment lacks
  discriminating power — redesign it before spending compute.

From superforecasting (Tetlock): the strongest predictor of forecasting skill is
**"perpetual beta"** — commitment to belief-updating — which the research found to be
*"roughly three times as powerful a predictor as its closest rival, intelligence."*
Update **frequently in small steps**, while recognizing the rare result that demands
a large jump. *(A commonly repeated claim that superforecasters "make their own
predictions before looking at others'" could not be verified in the primary source —
treat it as folklore, not established.)*

---

## The operating creed (memorize this)

> **Order sub-problems by information-per-hour; de-risk the load-bearing assumption
> with the cheapest possible kill test; predict the result first; update on
> surprise, not on confirmation; and pre-commit the evidence that would make you
> quit.**

---

## Sources (verified)

- Jacob Steinhardt, **"Research as a Stochastic Decision Process"** (2018) — [cs.stanford.edu](https://cs.stanford.edu/~jsteinhardt/ResearchasaStochasticDecisionProcess.html). *Primary. The "most informative per unit time" ordering, the `λ = −ln(P)/duration` sort, and "de-risk … then execute" verified verbatim. (His own worked example uses 90%/30min & 40%/4h; the numbers in §1 are ours.)*
- John Schulman, **"An Opinionated Guide to ML Research"** (2017) — [joschu.net](http://joschu.net/blog/opinionated-guide-ml-research.html). *Primary (OpenAI co-founder, PPO author). "10% or 10×" and goal-driven recommendation verified. Note: "tune your idea" is NOT in the guide — removed.*
- Richard Hamming, **"You and Your Research"** (Bell Labs, 1986) — [transcript PDF](https://www.cs.virginia.edu/~robins/YouAndYourResearch.pdf). *Primary. "Important problem" quote and "open door" verified verbatim.*
- William Thurston, **"On Proof and Progress in Mathematics"** (1994) — [arXiv:math/9404236](https://arxiv.org/abs/math/9404236). *Primary (Fields Medalist). "Advancing human understanding" framing verified.*
- **ICE Scoring** (Impact × Confidence × Ease), attributed to Sean Ellis — [ProductPlan explainer](https://www.productplan.com/glossary/ice-scoring-model). *Secondary but reliable on provenance; ICE is a heuristic, not validated methodology.*
- Paul Saffo, **"Strong Opinions, Weakly Held"** — [saffo.com](https://www.saffo.com/02008/07/26/strong-opinions-weakly-held/). *Origin verified (Stanford futurist). Critique: [Commoncog](https://commoncog.com/strong-opinions-weakly-held-is-bad/).*
- Tetlock & Gardner, **Superforecasting** — [Good Judgment summary](https://goodjudgment.com/superforecasters-toolbox-beliefs/). *"Perpetual beta ≈ 3× intelligence" verified verbatim; the "predict before others" claim was not.*
