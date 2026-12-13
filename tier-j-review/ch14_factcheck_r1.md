# Ch14 fact-check, round 1 (2026-12-07)

Files: textbook/14_readers_aos_nlas_jlens.md, cheatsheets/14_readers_aos_nlas_jlens.md.
Sources fetched directly: NLA paper + Anthropic blog, workspace paper, priorities post, arXiv abs pages, LW post, Neel stream-doc sources in field-map/_sources.

| # | Claim | Verdict | Evidence | Fix |
|---|---|---|---|---|
| 1 | Patchscopes 2401.06102: patch activation into a target prompt | CORRECT | arxiv.org/abs/2401.06102 (Ghandeharioun et al.) | none. (Claim "earlier target layers work better" is not in the chapter, and the abstract does not state it; do not add it.) |
| 2 | SelfIE (2024), zero training | CORRECT (from memory, arXiv 2403.10949; not re-fetched) | n/a | none |
| 3 | LatentQA 2412.08686: decoder trained on (activation, question, answer) | CORRECT | arxiv.org/abs/2412.08686 (Pan, Chen, Steinhardt; ICLR 2026) | none |
| 4 | AO 2512.15674: LLM fine-tuned to answer questions about injected activations | CORRECT | arxiv.org/abs/2512.15674 (Karvonen et al., 17 Dec 2025). Trained with LatentQA; says "accept LLM activations as inputs", not "injected" (harmless) | none |
| 5 | AO is "best white-box tool in AuditBench" | CORRECT | AuditBench (see ch16 file); AO paper itself does not mention AuditBench | none |
| 6 | NLA = encoder/decoder, RL, reconstruction | CORRECT | transformer-circuits.pub/2026/nla: AV and AR, both initialised from the target LLM, jointly RL-trained on reconstruction; 7 May 2026. Paper says training "does not explicitly incentivize" faithfulness | optional: add "(the paper calls them activation verbalizer and reconstructor)" |
| 7 | NLAs used in Opus 4.6 and Mythos Preview audits | CORRECT | NLA paper: Opus 4.6 pre-deployment audit; Mythos Preview audit (reasoning about grading) | none |
| 8 | ~16% destructive-coding, ~26% SWE-bench Verified, <1% real usage | CORRECT | anthropic.com/research/natural-language-autoencoders: "16% of the time" (destructive-actions test), "26% of problems", "less than 1% of real claude.ai usage that opted in for training". Paper itself says NLA-measured awareness is "a relative metric ... not for estimating credence in absolute terms" | add that caveat after the numbers |
| 9 | English-to-other-language bug traced to malformed data | CORRECT | NLA paper: "malformed training dataset" | none |
| 10 | Auditing game 12-15% vs <3% | IMPRECISE | Blog: auditor "won less than 3% of the time, even when provided other interpretability tools"; 12-15% with NLAs. Textbook says "an auditing agent"; blog says "auditor" | Replace "vs under 3% without" with "vs under 3% without NLAs, even with other interpretability tools" |
| 11 | "a toy model of misalignment" | CORRECT | Blog: "This auditing game is a toy model of misalignment, so we read these results cautiously." | none |
| 12 | Hundreds of tokens per read; can confabulate | CORRECT | Blog "hundreds of tokens"; paper ~500 tokens; confabulation limitation | none |
| 13 | J-lens ≤10% variance | CORRECT | workspace paper: "never more than 10%" | none |
| 14 | J-lens authors: "undoubtedly an imperfect method" (textbook table, 14.1) | WRONG (quote not in source) | The phrase "undoubtedly" does not occur in the paper text. Verbatim: "The Jacobian lens is an imperfect tool, which we believe only approximately and incompletely captures the model's underlying workspace structure." | Replace `"undoubtedly an imperfect method" (authors)` with `"an imperfect tool" that "only approximately and incompletely captures" the workspace (authors)` |
| 15 | Sonnet 4.5: verbalized eval awareness 71%->3%; blackmail 0/180->13/180 | CORRECT | workspace paper: "from 71% to 3%"; "0 of 180 rollouts ... 13 of 180 (7%)" | none |
| 16 | J-lens date Jul 2026 | CORRECT | 6 Jul 2026 | none |
| 17 | J++ lens Oct 2026 | UNVERIFIABLE here (carried over) | Not in priorities post; field-map round 1 logged it as Oct 2026 Circuits Update (Ayonrinde & Lindsey); I did not re-fetch | none |
| 18 | Dec 2026 priorities: NLAs and oracle lens "currently employed in our production monitoring pipelines" | CORRECT | transformer-circuits.pub/2026/priorities-update (Lindsey, 3 Dec 2026): "major improvements to NLAs and the development of the oracle lens, both of which are currently employed in our production monitoring pipelines". The "internal, not user-serving" gloss is the authors' inference (post says production training runs and internal deployments) | none |
| 19 | AO red-team: sycophancy AUC ~0.60 vs probe 0.77, probe on training data | CORRECT | LW post (3 Mar 2026): AO 0.60, dense probe 77% "evaluated on its training data". Note the post's own summary says ~0.55 | none |
| 20 | Backtracking AO "accuracy fell to about 5%" | IMPRECISE | LW: ~5% of AO responses (~100 of 2,300 reasoning turns) correctly and specifically identified the backtracking reason after removing text-answerable cases; ~10% before. It is not an accuracy on a classification task | Replace with "only about 5% of AO responses (about 100 of 2,300 reasoning turns) correctly identified the reason for backtracking once text-recoverable cases were removed (about 10% before)". Same fix in cheatsheet "backtracking ≈ 5%" line |
| 21 | 2611.09945: probes, J-lens, AOs all fail on eval-aware organism | CORRECT | arxiv.org/abs/2611.09945: Qwen3.5-27B organism, probes + Jacobian lens + AOs: "None recovers the label reliably" | none |
| 22 | Neel's "2026 research map" says "moderately more cynical" about meta-models | IMPRECISE | Source is Neel's MATS 12.0 stream doc (research problems page): "moderately more cynical than I was when recording that v[ideo]" | Replace "Neel Nanda's 2026 research map" with "Neel Nanda's MATS 12.0 stream document (winter 2026-27)" and "than he was when he gave an earlier talk on meta-models". Applies to 14.3, 14.5, 14.6 |
| 23 | Open J-lenses/NLAs on Qwen and DeepSeek "by MATS scholars" | IMPRECISE | Stream doc links J-lenses for DeepSeek V4 Flash and Qwen3.6-27B (HF camilablank/workspace-lenses) and a Qwen3.6-27B NLA by his scholar Celeste. Anthropic also released NLAs for open models via Neuronpedia | Replace with "open J-lenses (DeepSeek V4 Flash, Qwen3.6-27B) and a Qwen3.6-27B NLA linked from Neel's MATS 12.0 stream doc; Anthropic also released NLAs for open models via Neuronpedia" |
| 24 | Neel lists AO red-teaming and "always compare to baselines" | CORRECT | Stream doc | none |
| 25 | Notebook-derived numbers phrased as authors' runs | Not applicable: chapter text quotes no notebook numbers | | none |

VERDICT: FAIL
(1 WRONG: item 14, fabricated quote with fix given. IMPRECISE items 10, 20, 22, 23 have fixes. Apply them and this becomes PASS.)
