# Tier J build plan: applied white-box interp (resumable)

**Goal:** turn `ROADMAP.md` Tier J, and the techniques in `field-map/05_applied_interp_scorecard.md`,
into textbook chapters, runnable notebooks and cheatsheets, in the repo's three-format style.

**Resume rule:** do the first unticked item. Commit after each stage (user standing instruction).
Facts in chapters come from `field-map/` (already fact-checked); anything new gets a source link
and goes through the Stage 9 fact-check.

## Design decisions
- **Chapters 11–17**, after chapter 10 and before 99. One technique family per chapter.
- **Notebooks are self-contained** (Colab-friendly), HF `transformers` plus raw PyTorch hooks (robust
  across versions); nnsight shown as the research-scale equivalent.
- **Default model:** `Qwen/Qwen3-0.6B` (runs on CPU/MPS/free Colab; thinking mode switched off via the
  chat template). Upgrade path: `Qwen/Qwen3-1.7B`/`4B`, then `Qwen/Qwen3.5-4B` on a rented GPU
  (multimodal, hybrid Gated DeltaNet; needs latest transformers). A `find_layers()` helper handles both.
- **Every notebook** prints a sample chat-template tokenization first, pins seeds, runs a baseline, a
  random/control comparison, and shows random examples (CLAUDE.md rules).
- **Verification:** each notebook is executed end-to-end on `Qwen3-0.6B` locally (scratch venv)
  before its stage is committed.
- **Naming clash:** chapter 10 uses "activation oracle" for logit/tuned lens (the older, broad sense).
  Chapter 14 uses it in the 2025 sense (Karvonen et al.: an LLM trained to answer questions about
  activations) and says so explicitly.

## Content requirements (user, 2026-12-04)
- **Basics → advanced** in every chapter: start from first principles (what the object is, the
  simplest version, a worked number), then build to research-grade practice.
- **A "Frontier: what's happening now" section** in every chapter: current results, open problems,
  who is working on it, with dated, linked sources.
- **Quality gate per stage:** a fact-checker agent and a reviewer agent read the stage's chapter,
  notebook and cheatsheet; fix and re-run both until both PASS (log rounds below). Then commit.

## Stages (chapter + notebook + cheatsheet each, executed, then committed)
- [x] 1. Ch 11 — Probes in production: monitoring, cascades, low base rates, evasion (technique 1)
- [x] 2. Ch 12 — Steering vs prompting, and the refusal direction / abliteration (techniques 2–3)
- [x] 3. Ch 13 — Model diffing, model forensics, eval awareness (technique 4 + forensics)
- [x] 4. Ch 14 — Readers: activation oracles, NLAs, J-lens, Patchscopes; text-inversion control (technique 5)
- [x] 5. Ch 15 — SAEs and attribution graphs as applied tools; random-SAE sanity check (techniques 6–7)
- [x] 6. Ch 16 — Auditing and model organisms: auditing games, AuditBench, SDF, tool-to-agent gap
- [x] 7. Ch 17 — Training-side interp: CAFT, training-data attribution, unlearning ("also used")
- [x] 8. Integrate: README learning path, ROADMAP Tier J status, GLOSSARY, REFERENCES, requirements
- [x] 9. Final cross-chapter fact-check + review on 11–17 and integration edits, until both pass

## Verification log
| Stage | Round | Fact-check | Review | Notes |
|---|---|---|---|---|
| 1 (ch 11) | 1 | FAIL (2 WRONG: Kramár ">=1%" scope; "complex" quote) | PASS WITH FIXES (5 must-fix: OOD n/confound, padding artefact, cascade mismatch, controls, nnsight off-by-one) | Notebook rewritten; reran |
| 1 (ch 11) | 2 | PASS once 2 IMPRECISE fixed | PASS WITH FIXES (1 must-fix: jailbreak claim unmeasured) | Measured refusal 0.63/0.60/0.00 (n=30), Chinese markers added |
| 1 (ch 11) | 3 | PASS | PASS | Non-blocking text fixes applied |
| 2 (ch 12) | 1 | PASS (0 WRONG; 6 IMPRECISE fixed) | PASS WITH FIXES (4 must-fix: refusal metric rewards broken model, random-control misreported, mini-AxBench tilted, missing controls) | Notebook rewritten: coherence metric, Wilson CIs, ocean control, equivalence at all positions, tuned steering |
| 2 (ch 12) | 2 | PASS (0 WRONG; 5 IMPRECISE fixed) | PASS WITH FIXES (2 must-fix: repetition check, on-task check) | Re-run |
| 2 (ch 12) | 3 | — | PASS | 4 optional wording fixes applied |
| 3 (ch 13) | 1 | PASS (0 WRONG; 4 IMPRECISE fixed) | PASS WITH FIXES (6 must-fix: no forensics lab, thought-anchor confounds, floor-effect eval gap, diffing controls) | Notebook rewritten: forensics lab, per-prefix anchors, mid-range eval gap, Oslo control, mixed-raw |
| 3 (ch 13) | 2 | PASS (3 wording fixes) | PASS WITH FIXES (3 must-fix: truncated-reasoning naming, raw-mix overlap confound, forensics verdicts) | Disjoint readout corpus (rank 93 vs ~6,300), Fisher test + 3 verdicts; extractor bug and ceiling problem found and fixed along the way |
| 3 (ch 13) | 3 | — | PASS | Small wording fixes |
| 4 (ch 14) | 1 | FAIL (1 WRONG: J-lens misquote, also fixed in field-map notes) | PASS WITH FIXES (4 must-fix: privileged probe, confabulation claim on 0/8, missing self-report baseline, biased examples) | Fair 5-class probe, calibrated forced-choice reader, self-report, off-list control |
| 4 (ch 14) | 2 | PASS | PASS WITH FIXES (3 must-fix: stale bullets, self-report miscount, FC false positives omitted) | Probe trained at all α with varied negatives; FC calibrated on random too |
| 4 (ch 14) | 3 | — | PASS WITH FIXES (1 wording must-fix) | Self-report = uninformative, not negative |
| 4 (ch 14) | 4 | — | PASS | |
| 5 (ch 15) | 1 | PASS (0 WRONG; 4 IMPRECISE fixed) | PASS WITH FIXES (4 must-fix: IOI gender/position confound, probing text vs output, overclaimed trained-vs-random separation, weak ablation control) | Balanced IOI, OOD probing over 5 splits, held-out + size/density-matched controls; controls exposed an indexing bug, fixed |
| 5 (ch 15) | 2 | — | PASS WITH FIXES (2 wording must-fix) | Split by name pair, re-run |
| 5 (ch 15) | 3 | — | PASS | |
| 6 (ch 16) | 1 | PASS (0 WRONG; 5 IMPRECISE fixed) | PASS WITH FIXES (5 must-fix: answer-informed tools, trivial control FP, unsupported tilt claim, prompt overlap, n=1) | Blind word-list tools, docs-only/demos-only organisms |
| 6 (ch 16) | 2 | PASS | PASS WITH FIXES (1 must-fix: missing raw-text black-box tool) | Added raw completion + null band: conclusion became "input format, not black vs white box" |
| 6 (ch 16) | 3 | — | PASS | Exercises updated |
| 7 (ch 17) | 1 | PASS (0 WRONG; 2 IMPRECISE fixed: Farrell wording, relearning citation) | PASS WITH FIXES (4 must-fix: uninterpretable CAFT null, broken exercises, buggy retain metric, confounded relearning) | Positive control, direction/damage checks, SVD direction, 3 seeds; held-out retain; log p metric |
| 7 (ch 17) | 2 | — | PASS WITH FIXES (3 must-fix: SVD causal claim, cherry-picked relearning point, stale text) | Aggressive vs early-stopped unlearning; per-step relearning curves |
| 7 (ch 17) | 3 | — | PASS | Seed caveat and prototype label added |
| 9 (final) | 1 | PASS (all 45 arXiv IDs match; 1 glossary IMPRECISE fixed) | PASS WITH FIXES (3 must-fix: ch16 tool count, stale exercise, ch17 cross-ref) | Cross-chapter consistency fixes, references completed |
| 9 (final) | 2 | — | PASS | 2 optional nits applied |
