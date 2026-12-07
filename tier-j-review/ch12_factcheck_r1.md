# Ch12 fact-check r1 (2026-12-07). Sources: arXiv abs/HTML, LW, system-card search.

1. AxBench 2501.17148 (https://arxiv.org/abs/2501.17148): IMPRECISE.
   OK: Gemma-2-2B/9B; prompting best; "SAEs are not competitive"; DiffMean a top detection method (abstract: representation methods best at detection).
   Abstract: "prompting best, followed by finetuning". ReFT-r1 is the authors' new method, competitive on both tasks. The abstract does not mention LoRA.
   Fix (textbook 12.3): "prompting beat all steering methods, followed by fine-tuning baselines; among representation methods the authors' ReFT-r1 was competitive; SAE-based steering was not competitive." Cheatsheet is fine.
2. 2605.31183 (Jorgensen & Hansen, "Steering LLMs? Actually, SAEs can outperform simple baselines"): quote CORRECT ("close to on par with the reference LoRA"); the sentence about prompting is IMPRECISE.
   The textbook's "still not a win over prompting" is not supported by the abstract.
   Fix: "...close to on par with the reference LoRA ([2605.31183]); a partial rebuttal of AxBench's SAE result, on AxBench's own benchmark." Delete "but still not a win over prompting".
3. Arditi 2406.11717: mostly CORRECT.
   Confirmed from the paper HTML: 13 models, up to 72B; ablation at every layer and position; selection uses a KL threshold (<0.1) on harmless prompts; post-instruction positions; refusal metric = log-odds of refusal tokens at the first completion position.
   NeurIPS 2024: UNVERIFIABLE from the arXiv page, which names no venue. It is NeurIPS 2024 from my recollection; confirm via the OpenReview/NeurIPS listing.
   "Kept most capability": IMPRECISE. The paper reports exceptions: Qwen 7B and Yi 34B fall outside the CIs, and TruthfulQA consistently drops.
   Fix (12.1 Results): "...orthogonalised models mostly kept capability on MMLU/ARC/GSM8K, with exceptions (Qwen 7B, Yi 34B) and a consistent TruthfulQA drop."
4. Wollschlager 2502.17420: cone claim CORRECT ("multi-dimensional concept cones that mediate refusal").
   Position/layer dependence: UNVERIFIABLE from the abstract.
   Fix (12.5): drop "and that some ablation-based effects depend on the token positions and layers used", or verify it in the paper body. Same for 12.8 "position-dependent effects".
5. GLM-5 LW post (Read, Schoen, Aranguri, Bloom): CORRECT.
   Control vectors "can have effects just as large as" the eval-awareness vectors. Strongest case: control_book, in both directions, on a blackmail sample from Agentic Misalignment.
6. 2510.20487 (Hua, Qin, Marks, Nanda): IMPRECISE.
   Steering suppresses eval-awareness on a trained model organism. The vector is built from the pre-training-stage model.
   Fix: drop the word "Contrastive" or say "steering vector derived from the original model".
7. Persona vectors 2507.21509: CORRECT (traits such as evil and sycophancy; monitoring; "preventative steering").
   Hallucination is in the paper (my recollection; not in the fetched abstract excerpt).
8. Assistant axis 2601.10387 (Lu, Gallagher, Michala, Fish, Lindsey): CORRECT.
   "Neel lists it as a model-character hook": UNVERIFIABLE here; check the field-map source.
9. OpenAI 2506.19823 (Wang et al.): IMPRECISE.
   Abstract: SAE model diffing finds "misaligned persona" features; the toxic persona feature most strongly controls EM and predicts it. The abstract does not describe steering.
   Fix: "a toxic-persona feature most strongly controls EM and predicts it". Keep "steering induces/suppresses" only if verified in the body.
10. CAST 2409.05907: CORRECT (conditional activation steering, topic-based refusal rules, ICLR 2025 Spotlight).
11. ActAdd/CAA: not mentioned. N/A.
12. System cards: CORRECT.
   Opus 4.5/4.6/4.8 and Sonnet 4.5 cards test inhibiting eval-awareness representations.
   Opus 4.6 card: verbalized awareness mostly removed; unverbalized reduced, but rates stay fairly high (via search summary; read the card to quote numbers).
   "much more than" is supportable; "Anthropic" attribution is fine.
13. "Abliterated" models shared publicly: not fetched. Widely known (HF hubs); low risk. UNVERIFIABLE here; add a citation or "e.g. on Hugging Face".
14. AxBench authors: CORRECT. Potts, Manning, Jurafsky are Stanford; first author Wu is a Stanford PhD (Stanford affiliation not on the arXiv page).
15. Who to follow: Arditi/Obeso/Nanda are on the refusal paper (also Syed, Paleka, Panickssery, Gurnee): OK. Anthropic for persona vectors and the assistant axis: OK. OpenAI: OK. GLM-5 authors: OK.
Notebook numbers (0.63/0.00/0.77, 1.26 vs 1e-4, 0.88 vs 0.50, KL>16): phrased as "the notebook's" own run in both files. OK.

No WRONG. Every IMPRECISE has a fix above.
VERDICT: PASS
