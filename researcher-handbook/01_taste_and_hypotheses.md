# 01 — Research Taste, Vague Problems & Hypotheses

> How to develop the judgment that separates a senior researcher from a competent
> engineer: choosing what to work on, turning fog into a sharp question, and
> generating hypotheses you can actually kill.

*Every claim here was fact-checked against primary sources by a separate verifier
pass; attributions flagged as soft are marked. Sources at the bottom.*

---

## 1. What research taste actually is

Neel Nanda defines it precisely: research taste is
> "the collection of intuitions and judgments that guide good decision-making
> throughout a research project, especially where feedback loops are long, and
> the search space is large and open-ended."

It is **not** one skill (picking problems). It's the thousands of micro-decisions
across a project. Nanda decomposes it into four parts:

1. **Intuition / System 1** — gut sense of a promising direction vs. a rabbit hole.
2. **Conceptual framework / System 2** — domain knowledge that lets you reason
   *explicitly* about hypotheses.
3. **Strategic big-picture** — what matters to the field, what counts as novel.
4. **Strategic conviction** — belief in a direction, balanced against willingness
   to update.

**Split it into two clocks.** *Tactical* taste (experiment-level, feedback in
hours–days) is learnable fast. *Strategic* taste (problem selection, feedback in
months–years) is inherently slow. Don't expect to master problem-selection
quickly — even proponents concede it's slow and partly environment-dependent.

### How to train taste deliberately

Nanda frames it like training a neural net: **maximize data quantity and
sample-efficiency per data point.**

- **More data (more labelled examples of good judgment):**
  - Use a mentor as a source of *supervised labels*: **predict their advice before
    asking**, then study exactly where you diverged.
  - Reconstruct the reasoning behind papers — "papers contain janky crap," so
    engage critically, don't absorb passively.
  - Collaborate with peers who expose your flawed assumptions.
- **More signal per data point (sample-efficiency):**
  - Make **explicit predictions before running anything** and track calibration.
  - Keep a research log that asks *why* something worked or failed.
  - Weekly reflection on what surprised you.
  - **Repeatedly paraphrase a mentor's reasoning** until you can regenerate it.

### Olah's taste drills

Chris Olah's *Research Taste Exercises* (self-labelled a "rough note" — treat as
informal, not a polished framework) gives concrete practice:

1. List research ideas; have a respected mentor rate each 1–10.
2. When someone tries an idea you also had, compare the outcome to your prediction.
3. Interview researchers on *why* they chose their problems.
4. Read history of science; reflect on why some directions mattered.
5. Critically audit your own and your community's taste.

Contributed heuristics on that page — memorize these as filters:

- **Andy Matuschak's anti-Hamming question:** *"What are the most interesting
  problems in your field? Why aren't you working on them?"* (Note: "interesting,"
  not "important.")
- **Rachel Prudden:** imagine a rival group just published your exact paper — would
  you be *excited* to read it? If not, reconsider.
- **Boaz Barak's "20/80 projects":** find the project that distills the *main
  obstacle*, not the one that maximizes impressive-looking results.
- **Michael Nielsen:** treat messy areas as opportunities for a deep unifying/
  simplifying concept.

Olah's three **failure modes** to watch in yourself: (a) sunk-cost attachment to a
direction, (b) knowledge deficit, (c) *environmental misalignment* — working where
the incentives fight your actual interests.

### The epistemic standard (from the Circuits work)

The Distill *Zoom In: An Introduction to Circuits* methodology grounds taste in
making claims **specific enough to be wrong**, then accumulating *multiple
independent lines of evidence* (dataset examples, synthetic stimuli, and the actual
weights). Its three claims — **Features**, **Circuits**, **Universality** — model
what a falsifiable interp claim looks like.

---

## 2. Turning a vague topic into ONE sharp, testable question

Nanda's overall process has four stages:
**Ideation → Exploration → Understanding → Distillation.**

The vague-to-sharp move lives in **Exploration**, and the governing principle is:

> "Your north star is just to gain information."

You are **not** yet testing a hypothesis. The most common junior mistake is
believing you're in "Understanding" while you're still fishing. Concrete narrowing
moves:

- **Pick a concrete model + behavior + dataset you can actually run.** Reduce
  "how do LLMs do X" → "in *this* model, on *these* prompts, *this* measurable
  behavior."
- **Optimize information-per-unit-time.** Constantly ask *"Am I getting enough
  information per unit time?"* If not, change approach. This is your anti-rabbit-hole
  alarm.
- **Visualize aggressively and read raw data before theorizing** (see Ch. 03 §2).
- **Apply the filters:** the anti-Hamming question and "would I be excited to read
  this?" kill low-value framings early.
- **Convert the surviving observation into a question with a distinguishing
  answer:** a *good* question is one where two plausible hypotheses predict
  *different* observable outcomes.

> In this repo, this is exactly what **`/scope`** operationalizes: fuzzy topic →
> one sharp, testable problem statement. Run it when the fog won't clear on its own.

---

## 3. Hypothesis generation with explicit reasoning

Nanda's *Understanding* stage is hypothesis-driven:
> "Think through what each hypothesis implies, then identify testable consequences,"
> and design experiments that "elegantly, and conclusively distinguish between
> several plausible hypotheses."

**The checklist** (do this in writing, every time):

1. **State the hypothesis** as one crisp sentence.
2. **List observations FOR and AGAINST it explicitly.** (This "gather evidence for
   and against" is literally the MATS deliverable — see §4.)
3. **Surface hidden assumptions** — what must be true for this to hold that you
   haven't checked?
4. **Design a falsifier** — the single *cheapest* experiment whose result differs
   between your hypothesis and the leading alternative.
5. **Red-team fast.** Nanda's governing principle: *"The mark of a good researcher
   is a deep commitment to skepticism of your results."* The **"how could this be
   false in 5 minutes?"** timer is the operational form — before believing a
   result, actively generate ways it's a bug, an artifact, or a trivial baseline.
   *(The "5 minutes" phrasing is a community distillation of Nanda's skepticism
   principle, not a verbatim quote — the concept is his, the exact wording is
   paraphrase.)*
6. **Trust the discomfort signal.** When a hypothesis "feels unstable," probe the
   instability instead of forcing belief.

The key move that makes you look senior: **write the FOR / AGAINST / ASSUMPTIONS
list before you run anything.** It converts a vibe into a structured argument and
tells you which single experiment is worth running.

---

## 4. The MATS "research-taste test" (there isn't one — and that's the lesson)

MATS = **ML Alignment & Theory Scholars**, a ~12-week mentored AI-safety research
fellowship. There is **no discrete standardized taste quiz.** The taste evaluation
*is* the open-ended application task. For Neel Nanda's stream, the verbatim ask:

> "Spend ~12 hours (max 20) trying to make research progress on a mechanistic
> interpretability problem of your choice," and submit "a write-up and executive
> summary showing me what progress you made and what you learned." (Plus up to 2
> extra hours for the summary; "I value communication skill, don't rush the
> write up!")

What it's testing, in his words:

> "Clear writing, good taste (ie choosing interesting problems and making good
> decisions), technical skill, truth-seeking, skepticism and pragmatism."

And the winning move:

> "identifying an interpretability hypothesis, gathering evidence for and against
> it, and writing up the evidence and analysis clearly" — ideally teaching the
> mentor something new.

**The takeaway for you:** the field's top mentor is telling you the whole job in
one paragraph. A high-quality piece of research is: *pick an interesting question,
gather evidence for and against a hypothesis, stay skeptical, and communicate it
clearly.* Everything else in this handbook is detail on those five verbs. Treat a
MATS-style 12-hour sprint (question → evidence both ways → clear write-up) as your
**recurring self-test**: can you produce one this week?

---

## 5. Streamlining — the anti-waste doctrine

The habits that stop you burning days (they recur in this repo's `CLAUDE.md` for a
reason):

- **Baselines first, always.** Before believing an effect, implement a *strong*
  baseline. Skepticism "requires seeking alternative explanations, implementing
  strong baselines, checking for bugs."
- **Read the data / random examples.** Look at *non-cherry-picked* outputs and
  activations early. Most "insights" die on contact with raw data. (This is what
  the `data-reader` agent is for.)
- **Treat exciting results as probably-artifacts.** A beautiful, surprising result
  is more likely a bug, a leak, or a forgotten baseline than a discovery. Invert
  excitement into scrutiny. (The `sanity-checker` agent institutionalizes this.)
- **Ablate** to establish which component is load-bearing.
- **Don't over-commit** (Olah's sunk-cost mode; Matuschak's warning): the moment an
  idea becomes tractable is *not* automatically the moment to run — sometimes
  sitting with it yields a deeper variant.
- **Start distillation ~a month before any deadline,** not at the end: writing
  forces clarification and reveals holes while there's still time to fix them.
  Compress to **one-to-three specific, evidence-backed novel claims.**

---

## Sources (verified)

- Neel Nanda, **"My Research Process: Understanding and Cultivating Research Taste"** — [Alignment Forum](https://www.alignmentforum.org/posts/Ldrss6o3tiKT6NdMm/my-research-process-understanding-and-cultivating-research) / [EA Forum](https://forum.effectivealtruism.org/posts/puEjjCAHkbrLz8nbc/my-research-process-understanding-and-cultivating-research). *Primary; frontier interp lead (DeepMind). Definition + four-part decomposition verified verbatim.*
- Neel Nanda, **"How I Think About My Research Process: Explore, Understand, Distill"** — [Alignment Forum](https://www.alignmentforum.org/posts/hjMy4ZxS5ogA9cTYK/how-i-think-about-my-research-process-explore-understand). *Primary. Four stages: Ideation → Exploration → Understanding → Distillation. "North star is information" verified verbatim.*
- Chris Olah, **"Research Taste Exercises"** — [colah.github.io/notes/taste](https://colah.github.io/notes/taste/). *Primary, self-labelled a rough note. All four contributed heuristics (Matuschak, Prudden, Barak, Nielsen) verified present.*
- Olah et al., **"Zoom In: An Introduction to Circuits"** — [Distill, 2020](https://distill.pub/2020/circuits/zoom-in/). *Primary. Three claims: Features, Circuits, Universality.*
- Neel Nanda, **"MATS Applications" (MATS 9.0 round)** — [neelnanda.io/blog/mats-apps-9](https://www.neelnanda.io/blog/mats-apps-9). *Primary. Application-task wording and evaluation criteria verified verbatim.*
- Neel Nanda, **"Highly Opinionated Advice on How to Write ML Papers"** — [LessWrong (May 2025)](https://www.alignmentforum.org/posts/eJGptPbbFPZGLpjsp/highly-opinionated-advice-on-how-to-write-ml-papers). *Primary. "One to three specific novel claims" verified.*
