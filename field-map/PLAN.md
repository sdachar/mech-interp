# Field-Map Build Plan (resumable)

**Goal:** a fact-checked, reviewed map of where mechanistic interpretability *was, is, and is going*
(as of Dec 2026): labs (frontier + small), people and how their views changed, key papers and
results (incl. negative ones), the "applied interp" upheaval, open cruxes, and where to position
yourself. Then wire it into the textbook / roadmap / research-loop.

**Resume rule:** if a session dies, open this file, find the first unchecked box, and continue.
Every stage writes its output to disk before being ticked. (Commits only when the user asks.)

**Quality gate (every synthesis doc):** two independent agents loop until both pass:
- **Fact-checker** — verifies every dated claim, number, quote, author, and link against primary
  sources (web). Outputs: `VERIFIED / WRONG / UNVERIFIABLE` per claim.
- **Reviewer** — senior-interp-researcher bar: missing major work/actors, hype, one-sided framing,
  claims stated more confidently than evidence, usefulness for the reader's goal.
- Fix → re-run both → stop when fact-checker has 0 WRONG and reviewer says PASS (max 3 rounds;
  remaining UNVERIFIABLE items get flagged inline as `[unverified]`, not deleted silently).

---

## Stage 0 — Capture sources
- [x] Export Neel Nanda MATS 12.0 doc (6 tabs) → `field-map/_sources/` (gitignored; not redistributed)
- [x] Digest it → `field-map/sources/neel_mats12_digest.md` (our notes + links, not a copy)

## Stage 1 — Research (parallel subagents; each writes raw notes to `field-map/research/`)
- [x] R1 `anthropic.md` — Anthropic interp + alignment-science interp, 2023→2026
- [x] R2 `gdm_openai_meta.md` — Google DeepMind (Neel's team), OpenAI, Meta/FAIR, others
- [x] R3 `small_labs_academia.md` — Goodfire, Transluce, Apollo, EleutherAI, Timaeus, Simplex,
      Martian, Tilde, FAR, Redwood/METR (control), MATS, Bau lab/NDIF, Geiger/Pr(Ai)²R, etc.
- [x] R4 `people_and_debates.md` — who believes what, how views shifted, critiques & cruxes
- [x] R5 `applied_interp_and_results.md` — applied-interp scorecard: what beat baselines, what
      didn't, production deployments, negative results, forecasts

## Stage 2 — Synthesis (main thread writes; reads only the research notes)
- [x] `README.md` — index + 1-page "state of the field, Dec 2026"
- [x] `01_eras_and_timeline.md` — were / are / will
- [x] `02_labs.md` — per lab: past → present → likely next, with evidence
- [x] `03_people_and_views.md` — positions + how they changed, with sourced quotes
- [x] `04_debates_and_cruxes.md`
- [x] `05_applied_interp_scorecard.md` — results vs baselines, incl. negatives
- [x] `06_directions_and_positioning.md` — bets, forecasts, and what *you* should do

## Stage 3 — Verify + review loop (per doc, until both pass)
- [x] Round 1 fact-check + review → fixes
- [x] Round 2 (if needed)
- [x] Round 3 (if needed) → log status in `field-map/VERIFICATION_LOG.md`

## Stage 4 — Integrate into the repo
- [x] `ROADMAP.md` — rewrite tiers to match 2026 reality (pragmatic/applied turn)
- [x] `textbook/99_open_problems_and_next_steps.md` — 2026 open-problem update + pointer
- [x] `GLOSSARY.md` — new terms (model forensics, J-Lens, NLA, thought anchors, model diffing,
      eval awareness, persona vectors, activation oracles, etc.)
- [x] `README.md` — add Field Map to the learning path
- [x] `research-loop/agenda.md` — candidate directions aligned with the field + your interests
- [x] `REFERENCES.md` — verified key references

## Stage 5 — Final pass
- [x] Final fact-check + review on the changed repo files (done within round 3)
- [x] Commit (one commit per stage)
