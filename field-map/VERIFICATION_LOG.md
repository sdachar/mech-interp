# Verification Log

Quality gate (see `PLAN.md`): a fact-checker and a reviewer loop until the fact-checker reports 0
WRONG and the reviewer gives PASS (max 3 rounds). Reports are in `review/`.

| Round | Fact-checker | Reviewer | Action taken |
|---|---|---|---|
| 1 | 6 WRONG, 18 IMPRECISE, 13 UNVERIFIABLE, ~85 VERIFIED; all 44 arXiv IDs resolve (`review/factcheck_round1.md`) | PASS WITH FIXES: 6 must-fix, 5 should-fix (`review/review_round1.md`) | All must-fix items and most should-fix and nice-to-have items applied: probe-evasion literature added; eval-awareness contradiction reconciled with a "ground-truth problem" box; success-criterion claim scoped to safety-interp, with a two-cultures section; ambitious-camp steelman and pro-SAE evidence restored; 06 projects redesigned (labels, prompt-only baselines, random-vector controls, noise ceilings, compute, replicate-first); crowding and next-wave analysis; UK AISI, FAR, policy, China, method-builders added; forecasts made resolvable. **Fact fixes:** removed a fabricated Anthropic quote ("geared toward present-day safety applications"), which came from a fetched page summary, and replaced it with the real wording; credited the priorities post to Jack Lindsey; fixed the J-lens blackmail result (Sonnet 4.5, not Opus 4.6); Neel's hours (16–20+2); Docent date (Mar 2025); two mis-cited arXiv IDs (2505.24428, 2510.20487); NLA Opus-vs-Mythos findings; and 18 wording/date/caveat fixes. UNVERIFIABLE items are flagged inline or listed below. |
| 2 | 1 WRONG (Ai2 attribution), 16 IMPRECISE (6 material), 4 UNVERIFIABLE, ~60 VERIFIED; 22/24 round-1 fixes confirmed (`review/factcheck_round2.md`) | **PASS** (no must-fix; should-fix N1–N5) (`review/review_round2.md`) | Fixed the WRONG item and all IMPRECISE items. **Material updates:** OpenAI's Nov 2026 report of CoT-monitorability degradation in GPT-6 Astra (supersedes the Dec 2025 optimism); Anthropic NLAs/oracle lens are in *production monitoring*, not only pre-deployment; Obfuscated Activations' 100%→0% comes from input attacks; GDM "a key goal", not "the"; 2605.31183 narrowed to steering-only; the Mythos card now primary-verified ("ambiguous", earlier snapshots); forecast #6 tightened to activation-level interp. Reviewer N1–N5 applied: crowding-adjusted pick, per-project unit of analysis, positive control, SFT-before-RL, vLLM, project 6 (latent reasoning). |
| 3 | 1 WRONG (DiffusionGemma mischaracterised as behavioural; forecast #6 had already resolved), 2 minor IMPRECISE (Mythos §4.1.1 vs §4.5.4; Neel hedge in ch99); 15/18 round-2 fixes confirmed verbatim and 0 unfixed; repo-level additions (GLOSSARY, ROADMAP, ch99, agenda) checked (`review/factcheck_round3.md`) | **PASS** (no must-fix) (`review/review_round3.md`) | All three items fixed: forecast #6 marked "resolved YES before writing" and re-scoped to continuous-latent models; DiffusionGemma described as activation-level in 01/02/06; section reference and quote hedge corrected. Reviewer should-fixes applied: "reviewer" source tags removed (Bloom now confirmed), GPT-6 Astra hedged as a self-report, research-priority claims scoped to safety-interp in README/ROADMAP, project 6 got a falsifier and compute. |

## Final status (2026-12-04)

- **Reviewer: PASS** (rounds 2 and 3).
- **Fact-checker:** the round-3 pass found 1 WRONG and 2 minor IMPRECISE items. All three were fixed
  by directly applying the corrections the fact-checker supplied from primary sources. Round 3 was the
  last planned round, so **those three fixes were not independently re-verified.** They are low-risk
  (direct transcriptions of verified facts), but that is the honest state. Re-run a quick fact-check at
  the next quarterly review.

## Known residual uncertainty
- System-card claims beyond the Mythos Preview §4.1.1 quote (e.g. Opus 4.6 white-box sections) rest on
  the NLA/J-lens papers and secondary summaries.
- Single-source or self-reported items stay flagged inline: Goodfire's science claims and The
  Information's acquisition report; OpenAI's GPT-6 Astra degradation (self-report); Tilde's $8M seed
  (aggregators only); Timaeus's current size.
- Not researched: US CAISI's interp role; 2026 output of EleutherAI, PIBBSS, ARENA, Cadenza, Apart;
  2026 work from several academic labs (Geva, Belinkov, Potts group); DeepSeek, xAI, Microsoft and
  Amazon interp programmes.
- First-person 2026 views of Olah and Batson: none found.

## Lesson recorded
A research agent's *fetched summary* produced a plausible-sounding verbatim quote that does not exist
in the source. **Quotes must be checked against primary text, never against summaries.** This is why
the fact-checker loop exists.
