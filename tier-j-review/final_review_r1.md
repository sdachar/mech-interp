# Tier J final cross-chapter review, round 1

Scope: textbook/11–17, cheatsheets/11–17, README Tier J rows and note, ROADMAP Tier J, GLOSSARY
"Applied-Interp Terms", REFERENCES "Tier J", textbook/99 pointer, TIER_J_PLAN.md. I skimmed notebook
markdown only to check chapter cross-references and the ch16 tool list.

## MUST-FIX

1. **ch16 §16.5 describes the notebook's tools wrongly, and §16.3's main finding depends on the tool it leaves out.**
   §16.5 step 2 says "four tools (neutral questioning, neutral prefills, wide sampling …, and the
   activation-difference logit lens)". The notebook actually runs **five**: tool 5 is raw-text
   completion, added in review round 2. §16.3's conclusion ("found by *both* raw-text tools:
   black-box text completion and the white-box activation-difference readout") rests on that fifth
   tool, which §16.5 never mentions. Exercise 5 also says "the four tools". The notebook has the same
   stale text in its intro ("audit it with four tools") and its §2 heading ("four blind tools").
   **Fix:** say "five tools" and add raw-text completion to §16.5, Exercise 5 and the notebook intro
   and heading.
2. **ch16 Exercise 4 ("Remove the tell: train the organism on demonstrations only") has already been done.**
   §16.5 and §16.3 say the notebook already builds and audits a demos-only organism, so the exercise
   asks for a result the chapter has just reported. **Fix:** replace it, for example with notebook
   Exercise 2 (a frequency-matched null band) or "docs-only with a chat-format paraphrase of the documents".
3. **ch17 §17.1 cross-reference points to the wrong exercise.** The text says "…a dose–response
   trade-off (Exercise 1 tests it)". Chapter Exercise 1 is "Ambiguous data", which is a pen-and-paper
   task. The dose–response test is **notebook** Exercise 1 ("More directions, more layers").
   **Fix:** change it to "(notebook Exercise 1 tests it)", or point to chapter Exercise 4 and add
   "more directions" to that exercise.

## SHOULD-FIX

1. **ch16 hit rule vs. table ranks (affects the §16.3 claim).** §16.5 defines a hit as "the product
   in a tool's top 3". The notebook's reference table marks the Δ lens ✓ while printing "rank 11"
   (organism) and "rank 10" (docs-only). If those ranks are over the full vocabulary and the top-3
   rule applies to the filtered whole-word list, say so in both the chapter and the notebook.
   Otherwise the "found by both raw-text tools" claim contradicts its own hit criterion.
2. **"Directional ablation" means two different things.** The glossary and ch12 define it as
   projection at **every write** to the stream, and say block-output hooks are "not equivalent".
   ch17 §17.0 introduces CAFT as "chapter 12's ablation", but §17.1 ablates "one sentiment direction
   at one layer", and its prototypes found that "every residual write" stopped learning. **Fix:** in
   §17.0, write "the projection from chapter 12, applied at one or a few chosen layers (not at every
   write as in abliteration)".
3. **Activation-oracle sense across the arc.** ch14 has the naming note, but ch11 §11.10 and ch13
   §13.1 (and §13.5) already use "activation oracles" in the Karvonen sense. A reader coming straight
   from ch10 has only met the broad sense. The glossary's "Activation Oracle (AO)" entry gives only
   the new sense and never mentions ch10's. **Fix:** add "(chapter 14 sense)" at the first use in
   ch11 and ch13, and a sentence in the glossary AO entry: "Chapter 10 uses the term in an older,
   broader sense (logit/tuned lens)."
4. **"Oracle lens" is never defined** (ch14 §14.2, cheatsheet 14). It is a different Anthropic tool
   from both the J-lens and activation oracles (field-map/02 lists "template lens and the oracle
   lens"). A learner will read it as one of those two. **Fix:** add a parenthetical such as "a
   separate Anthropic reader, not covered in this chapter", or define it from field-map/02.
5. **ch17 §17.1 "On emergent misalignment (chapter 12)".** EM is introduced in ch16 §16.1 (lineage)
   and appears in ch12 only as one table row. **Fix:** cite "chapter 16 §16.1; persona features,
   chapter 12 §12.6".
6. **ch15 §15.2 gives SAEs' auditing-game record only partly.** It cites the hidden-objectives game
   as SAEs' discovery win but leaves out AuditBench, where (ch16 §16.2) "SAEs and the logit lens
   gave limited signal". Read alone, ch15 overstates SAEs' auditing value compared with ch16.
   **Fix:** add one sentence that cites ch16 §16.2.
7. **REFERENCES Tier J leaves out several load-bearing sources the chapters cite.** Missing:
   - the AO red-team (LW, Mar 2026; ch14's central negative result);
   - the GLM-5 control-vector replication (LW; ch12's key control lesson);
   - GDM diffing agents (AF, Jun 2026; ch13);
   - the assistant axis, 2601.10387 (ch12);
   - 2502.20914 (ch15);
   - the reward-hacking probe-penalty post (AF, Dec 2025; ch11);
   - Petri (ch16);
   - "Teaching Claude Why" and Model Spec Midtraining (ch16–17; the 65%→19% bar).

   Also, 2611.09945 is cited in ch11, ch13 and ch14 but appears only outside the Tier J section.
   **Fix:** add these with ✅/◐ marks.
8. **The glossary has no entry for "preventative steering"**, although ch12 (§12.3, §12.6, §12.8)
   and ch17 (§17.1, §17.5) rely on it. The "Persona Vector" entry doesn't mention it either.
   **Fix:** add an entry, or one clause to Persona Vector.

## NITS

- ch11 §11.9: the typo "Tested with nsight 0.8.4" should read "nnsight". ch11's snippet uses the
  deprecated `LanguageModel` while ch12 uses `TransformersModel`. That is acknowledged, but one API
  across the unit would be cleaner.
- ch11 §11.10 calls Obfuscated Activations, RL-Obfuscation and Neural Chameleons "the 2024–25 evasion
  papers", but §11.8 cites Obfuscated Activations as "ICLR 2026". Both are true (arXiv Dec 2024);
  say "arXiv 2024–25" so the two don't look inconsistent.
- The README row title for ch12 ("Steering vs Prompting & the Refusal Direction") differs from the
  chapter title ("Steering in Practice — Prompting Baselines and the Refusal Direction"). Harmless,
  but pick one.
- The glossary "DiffMean" entry says "*See:* chapters 11–12", but DiffMean is also central in ch13
  (Ex 7), ch14 (Ex 7) and ch17. Consider "chapters 11–14, 17".
- ch16 is the only chapter with no "Running this at research scale" section. Two bullets would keep
  the arc uniform: open organisms, AuditBench code and Petri.
- ch13 §13.5 and ch14 §14.2 split the NLA audit findings between Opus 4.6 and Mythos Preview
  slightly differently. ch14 does not say which model gave the 16% and 26% figures. Name the model
  once in ch14.
- TIER_J_PLAN.md: the verification-log rows are in stage order 1, 2, 5, 6, 4, 3, 7. Sort them, and
  tick stage 9 once this round's fixes land.

## Checked and consistent (no action)

- **Numbers that match everywhere they appear:**
  - AuditBench: 37% / >50% / AOs best white-box (ch14, ch16, cheatsheet, glossary).
  - Gemini error rates: 2.04 / 2.21 vs 2.50–2.64 (2.38) (ch11, cheatsheet).
  - J-lens ablation: 71%→3% and 0/180→13/180 (ch13, ch14, both cheatsheets).
  - NLA auditing game: 12–15% vs <3% (ch14, cheatsheet).
  - 2611.09945: probes, J-lens and AOs failed (ch11, ch13, ch14).
  - Hidden-objectives game, 3 of 4 teams (ch15 and ch16 agree).
  - Sandbagging game (ch11 and ch16 agree).
  - 2605.31183 partial rebuttal (ch12, ch15).
  - "Gemini safety behaviour mostly from SFT" (ch13, ch17).
- **Cross-references:**
  - DiffMean = refusal-direction recipe (ch11 §11.8 ↔ ch12 §12.1).
  - ch11 → ch12 §12.7 (TransformersModel).
  - ch11 → ch15 (GDM negative SAE results).
  - ch12 → ch17 (CAFT).
  - ch13/ch14 ↔ ground-truth problem.
  - ch16 → field-map 04 §1 ("selection effect in the yardstick", which exists).
  - ch16 → ch17 (Model Spec Midtraining appears in §17.5).
  - ch17 → ch11 (probe penalties).
  - ch11 Ex 4/6/7 ↔ notebook Ex 1/6/3, ch12 ↔ notebook Ex 3/4, ch14 Ex 4/5 ↔ notebook Ex 1/2: all correct.
- **Structure:** every chapter has an "X.0 Basics, from first principles" section with a worked number
  and a dated "Frontier: what's happening now (as of Dec 2026)" section. Each chapter's "Next:" line
  chains 11→17, and ch17 closes back to field-map/06.
- **Integration:**
  - README rows, Tier J note, ROADMAP status and the ch99 pointer all describe the seven chapters
    accurately, including Qwen3-0.6B and GPT-2 small for ch15.
  - requirements.txt pins `transformer_lens<4`, as the README says.
  - The glossary's Tier J entries (abliteration, coherent compliance, operating point, Patchscope,
    random-SAE check, refusal direction, relearning attack, rule of three, TDA, unlearning) match the
    chapters.

VERDICT: PASS WITH FIXES
