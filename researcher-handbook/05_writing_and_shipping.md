# 05 — Writing, Communication & Shipping

> Silent work isn't valued — unshipped or badly-packaged research effectively didn't
> happen. This is how to write it so it lands, and how to decide *where* to put it.

*Fact-checked against primary sources by a separate verifier pass. Attributions
flagged where soft. Sources at the bottom.*

---

## 1. Writing craft: structure serves the reader

Stop treating writing as "transcribing what I did." Treat it as **managing the
reader's attention and expectations.**

**Gopen & Swan, "The Science of Scientific Writing" (1990)** — readers decode
meaning from *structural position*, not just word choice, so bad structure (not
complexity) is the #1 failure:

- **Old-to-new (topic → stress):** open each sentence with familiar/backward-linking
  material; put the new, emphasis-worthy idea in the **stress position** (the end,
  before a period/semicolon). Misplacing old and new information is their most-cited
  defect.
- **Subject–verb proximity:** keep the subject next to its verb; long interruptions
  read as "less important."
- **One unit of discourse = one point.**

**Simon Peyton Jones, "How to Write a Great Research Paper"** — the macro discipline:

- **Don't wait — write.** Writing is how you *develop* the idea, not how you report
  it. Start the paper on day one as your research log.
- **One key idea — "just one ping."** A single sharp arrow the reader takes away.
  (The "one ping" phrasing is his.)
- **Tell a story:** problem → why it's interesting → why it's hard → my idea → the
  evidence. Contributions should be **refutable and forward-referenced** ("we do X —
  Section 4"). Related work goes *last*, not as a barrier before your idea.

**Jacob Steinhardt, "Advice for Authors"** — the sentence-level bar: **be precise**
(replace vague "performance" with "accuracy" or "speed"), **be concise** (wordiness
is the default failure), **avoid complex sentence structure**, **use consistent
phrasing** — never rename the same object; in technical prose, synonyms read as new
things.

### Templates

- **Abstract (5–6 sentences):** (1) context/problem, (2) the gap/tension, (3) "In
  this work we…" — your one contribution, (4) how (method in one clause), (5)
  headline result *with a number*, (6) why it matters. Lead with the claim.
- **Intro — problem → gap → contribution funnel:** ¶1 the problem and why anyone
  cares; ¶2 the specific gap prior work leaves; ¶3 "We show that…" + an explicit
  **bulleted contributions list**; ¶4 a one-paragraph results preview. *(This
  "five-sentence intro" shape is broadly taught folk-standard, not traceable to one
  author.)*
- **Results section:** each subsection = one claim as its heading → the figure that
  proves it → one sentence of what to conclude → caveats. **Figure captions state
  the takeaway,** not just "Accuracy vs. layer."

---

## 2. Titles & headlines: the one-sentence takeaway

**You must be able to state your finding in one declarative sentence a smart
outsider understands. If you can't, you don't yet know your result.** Lead with the
*claim*, not the topic:

> "Induction heads implement in-context learning by copying repeated tokens"
> beats "An analysis of attention in transformers."

Specificity and a concrete mechanism/number are what make a headline land. Nanda
frames the paper's job as a **narrative** around one crisp, defensible, interesting
claim. Olah & Carter push it one level up: **research debt** is the accumulated cost
of undigested ideas, and **distillation is first-class research work,** not a chore.
The Transformer Circuits house style operationalizes it: reframe the object into the
form that makes the insight obvious ("everything reads/writes to the residual
stream"), then **name the mechanism** ("induction heads") so it becomes a reusable
handle.

**Headline checklist:** Is it a *claim*, not a topic? Could a non-specialist restate
it? Is there a specific noun (a mechanism, a number, a named phenomenon)? Does it
survive the "so what?" test in one clause?

---

## 3. Write-ups vs. summaries vs. blog posts (don't blur them)

- **Paper summary (TL;DR)** — for readers deciding whether to read the original:
  one-line claim → problem/motivation → method in 2–3 sentences → the *one* figure
  that matters → limitations → why it matters.
- **Research write-up (peers/reviewers)** — rigor-first: full method, ablations, and
  — critically in interp — **the negative results and alternative hypotheses you
  ruled out.** Report the de-risking: what would have falsified this, and what you
  checked.
- **Interp blog / LessWrong / Alignment Forum post** — reads as high-quality when it
  signals *calibration*:
  - Open with an **epistemic status** line (confidence + effort, e.g. "moderately
    confident, ~2 days of experiments") — a genuine community convention designed to
    let you publish incomplete thoughts legibly.
  - One-sentence finding **up top.**
  - **Show random (not cherry-picked) examples.**
  - **Report negative results.**
  - **Calibrated claims** — "this suggests," not "this proves."
  - Tonal target (Transformer Circuits): *a colleague sharing preliminary thoughts
    at a lab meeting* — honest, provisional, concrete.

> This maps onto the repo's `/distill` command: compress findings into 1–3 concrete,
> well-scoped, evidence-backed claims before you write the post.

---

## 4. Where to ship — a decision framework

Match the venue to your goal:

| Venue | Optimizes for | Audience | Cost | Credibility payoff |
|---|---|---|---|---|
| **Personal blog** | speed, voice, iteration | whoever you attract | low | compounds slowly; owns your surface area |
| **LessWrong / Alignment Forum** | fast feedback, safety reach | alignment/interp insiders | low–med | high *within* the community; karma/comments = signal |
| **arXiv preprint** | citability, priority | broad ML | med | timestamp + legitimacy; low gatekeeping |
| **Conference (NeurIPS/ICLR/ACL)** | peer-reviewed credibility | academia + industry | high (months) | strongest formal credential; slow |
| **Distill / Transformer-Circuits-style** | clarity, durable reference | field-builders | very high | outsized influence if it lands |
| **Hackathon (Apart, ARENA)** | fast starts, collaborators, a first result | entrants + mentors | very low (a weekend) | low individually; strong as a funnel/portfolio |
| **Open-source release (code + Colab)** | adoption, reproducibility | practitioners | med | strong: usage compounds reputation |

**Decision heuristics:**

- **Uncertain the result is real?** Ship a blog/forum post *fast* for feedback before
  investing in a paper. (This is the stochastic-decision-process logic from Ch. 02 —
  buy information cheaply.)
- **Need a formal credential (jobs, PhD)?** Conference paper.
- **Want field influence / to teach?** Distill-grade write-up + open code.
- **Just starting / need collaborators?** Hackathon → blog post.

A common pipeline: **hackathon result → Alignment Forum post → arXiv → conference.**
Nanda's origin story (one rough post a day for a month) seeded much of the
mech-interp field — the lesson is to **start rough and ship often.** And to
**maximize your "luck surface area"** — a phrase coined by **Jason Roberts** (*Codus
Operandi*, 2010: Luck = Doing × Telling), which Nanda uses — by writing publicly so
opportunities can find you.

*(Hackathon specifics vary by event — e.g. an Apart/ARENA mech-interp hackathon has
offered ~$400 in GPU credits per team on a weekend format, but treat the figure as
event-specific, not standing.)*

---

## 5. Building a reputation legibly

Three compounding pillars:

1. **Consistent public output** — a steady stream beats one perfect paper. Each post
   is a lottery ticket *and* a skill rep.
2. **Reproducibility** — release code and a runnable Colab. In interp, *"here's the
   notebook that regenerates every figure"* is itself a credibility signal and lowers
   others' research debt.
3. **Honest calibration** — epistemic-status lines, published negative results,
   stated limitations, refutable claims. Counter-intuitively, **visibly stating what
   you're unsure of and what would falsify you raises trust.** Overclaiming is the
   fast path to losing standing among frontier researchers. Nanda is explicit that
   write-ups should be optimized *"for truth-seeking, not for getting accepted"* —
   scientific integrity is the durable reputational asset.

---

## Quotable principles

- *"Don't wait — write."* (Peyton Jones)
- *"One ping per paper."* (Peyton Jones)
- *"Put your best idea in the stress position — that's where the reader arrives
  expecting it."* (Gopen & Swan)
- *"Distillation is research."* (Olah & Carter)
- *"Luck = Doing × Telling."* (Jason Roberts)
- *"Optimize the write-up for truth-seeking, not for getting accepted."* (Nanda)

---

## Sources (verified)

- Gopen & Swan, **"The Science of Scientific Writing"** — *American Scientist* 78(6), 1990 — [americanscientist.org](https://www.americanscientist.org/blog/the-long-view/the-science-of-scientific-writing) / [PDF](https://www.gatsby.ucl.ac.uk/~pel/misc/gopen_swan.pdf). *Primary, foundational. Stress/topic position, old-to-new, subject–verb proximity verified.*
- Simon Peyton Jones, **"How to Write a Great Research Paper"** — [simon.peytonjones.org](https://simon.peytonjones.org/great-research-paper/). *Primary. "Don't wait," "one ping," "tell a story" verified.*
- Jacob Steinhardt, **"Advice for Authors"** — [jsteinhardt.stat.berkeley.edu](https://jsteinhardt.stat.berkeley.edu/blog/advice-for-authors). *Primary. Precision/concision/consistent-phrasing.*
- Neel Nanda, **"Highly Opinionated Advice on How to Write ML Papers"** — [LessWrong (May 2025)](https://www.alignmentforum.org/posts/eJGptPbbFPZGLpjsp/highly-opinionated-advice-on-how-to-write-ml-papers). *Primary. Narrative / one-to-three-claims / truth-seeking.*
- Olah & Carter, **"Research Debt"** — [Distill, 2017](https://distill.pub/2017/research-debt/). *Primary. Research debt + distillation-as-research.*
- Anthropic, **"A Mathematical Framework for Transformer Circuits"** — [transformer-circuits.pub, 2021](https://transformer-circuits.pub/2021/framework/index.html). *Primary. "Induction heads" coined here; residual-stream reframing.*
- Jason Roberts, **"How to Increase Your Luck Surface Area"** — [Codus Operandi, 2010](https://www.codusoperandi.com/posts/increasing-your-luck-surface-area). *Primary origin of "luck surface area" (Luck = Doing × Telling). Nanda uses, did not coin, the term.*
- **Epistemic status** convention — [LessWrong: Epistemic Legibility](https://www.lesswrong.com/posts/jbE85wCkRr9z7tqmD/epistemic-legibility). *Genuine community norm (lineage muflax → gwern → Scott Alexander); exact usage varies.*
- **Apart Research / ARENA mech-interp hackathons** — [apartresearch.com](https://apartresearch.com/sprints). *Weekend format; GPU-credit figures are event-specific.*
