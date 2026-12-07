# Ch.11 fact-check, round 1 (2026-12-07)
Files: textbook/11_probes_in_production.md, cheatsheets/11_probes_in_production.md

## 1. Kramar et al. 2601.11516 -- WRONG (two items) / IMPRECISE (one)
Source: https://arxiv.org/abs/2601.11516 (HTML full text https://arxiv.org/html/2601.11516)
- Flash 2.04%, Pro 2.21%: CORRECT (Table 3).
- "probes scored 2.38-2.64%": IMPRECISE. 2.38% is the "Attn (LC Trained)" baseline, trained on long-context data. The proposed short-context-trained probes are 2.50% (Rolling Attn, MultiMax), 2.53% (AlphaEvolve), 2.64% (Rolling Attn, rolling agg).
- Short-context probes fail on long context; architecture fix; AlphaEvolve architecture search (~2,500 candidates); cascade uses LLM "less than 10% of the time" with lower FNR than LLM alone: CORRECT. (Intro also says probe+Flash cascade has lower test loss than Flash alone; the book's "lower loss" is fine.)
- ">=1% attack success for every method against adaptive attacks": WRONG. Paper: "on the pre-existing jailbreaks dataset, all techniques have a vulnerability on at least 1% of queries" (Fig 4d caption: "all methods still leave attack success rate >1%"). That is the pre-existing jailbreak set, not the adaptive red-team set. Paper separately says adaptive-attack success is hard to reduce.
- GDM "described [deployment] as complex": WRONG / unsupported. "complex" appears only as "complex data loading pipelines" for long-context TRAINING. The paper calls the deployment "successful".
Fixes:
 * Ch11 line ~27: "while the probes scored 2.50-2.64% (2.38% for a probe trained directly on long-context data)".
 * Cheatsheet line 47: "probes 2.50-2.64% (2.38% if trained on long context)".
 * Ch11 line ~283: "GDM reported that every method, probes and prompted LLMs alike, was still jailbroken on at least 1% of queries in its pre-existing jailbreak set, so it is far from adversarial robustness."
 * Ch11 lines ~269-271: replace the sentence with "That integration is most of the real engineering cost (the GDM paper itself reports that training on long-context activations required complex data-loading pipelines and a ~22x training slowdown)." -- or simply drop the quote marks and the GDM attribution.

## 3. AxBench 2501.17148 -- CORRECT
https://arxiv.org/abs/2501.17148: for detection, representation-based methods such as difference-in-means lead; prompting best for steering; SAEs underperform. (Abstract says "representation-based methods such as DiffMean"; "DiffMean best" is a fair shorthand, tested on Gemma-2 2B/9B.)

## 5. 2502.03407 -- CORRECT
https://arxiv.org/abs/2502.03407: Llama-3.3-70B-Instruct, AUROC 0.96-0.999, authors say performance "insufficient as a robust defence". Layer sensitivity of recall-at-FPR not in abstract: UNVERIFIED (not checked in body).

## 6. 2507.12691 -- CORRECT
https://arxiv.org/abs/2507.12691 abstract: "weak but encouraging black-to-white performance boosts from existing deception probes."

## 7. 2509.03531 -- CORRECT
https://arxiv.org/abs/2509.03531: Llama-3.3-70B probe AUC 0.90 vs semantic entropy 0.71 (specific to Llama-3.3-70B; book table could add "on Llama-3.3-70B"; minor).

## 2. Anthropic next-gen Constitutional Classifiers -- CORRECT
https://www.anthropic.com/research/next-generation-constitutional-classifiers (9 Jan 2026): "a linear probe screens all traffic, escalating flagged exchanges to a probe-classifier ensemble"; "roughly 1% compute overhead" (on Claude Opus 4.0 traffic) vs gen-1 "increased compute costs by 23.7%". Minor: add "on Opus 4.0 traffic" if desired.

## 8. AF steering-RL post -- IMPRECISE
https://www.alignmentforum.org/posts/R5MdWGKsuvdPwGFBG/steering-rl-training-benchmarking-interventions-against (29 Dec 2025)
- Qwen 3 4B (thinking off), LeetCode, probe penalty 0% hacking, 90%-accurate ground-truth monitor ~15%: CORRECT.
- "probe accuracy fell ~16 points, a possible sign of evasion": IMPRECISE. The ~16-point drop is monitor accuracy (LLM judge and probe, Fig 13) between start and end of runs where the model reward hacked, i.e. in non-penalty/screening runs; authors say sample is too small to attribute it to evasion, and the evasion discussion is tied to a probe-screening run, not the penalty run. Authors only speculate the model "potentially increases this behavior to evade the probe".
Fix (table cell, ch11 line ~220, last column): "One small setting. In runs where the model did reward hack, monitor accuracy (probe and LLM judge) fell ~16 points over training; authors say the sample is too small to attribute this to evasion."

## 9. 2512.07810 UK AISI sandbagging -- IMPRECISE
https://arxiv.org/abs/2512.07810: blue team could not reliably separate sandbaggers from benign models with any approach (CORRECT). Black-box defeated by imitation; probes "most promise but brittle"; training-based elicitation worked but gave false positives. "White-box beat black-box" is a fair gloss but the abstract frames it as "more promising", not a clear win.
Fix (ch11 line ~221): "Black-box methods were defeated by imitation; probes were the most promising but brittle" and keep "No method was reliable". Also "~10 methods" not verified.

## 11. RL-Obfuscation 2506.14261 -- CORRECT
https://arxiv.org/abs/2506.14261: token-level monitors "highly vulnerable"; max-pooling and attention-based probes remain robust; evasion of one static monitor generalizes to unseen monitors.

## 10. Obfuscated Activations (Bailey et al.) -- CORRECT
https://proceedings.iclr.cc/paper_files/paper/2026/hash/ed687a5f52b651b19e7c18f702907b8b-Abstract-Conference.html (arXiv 2412.09565): abstract says obfuscation attacks can cut harmfulness-probe recall from 100% to 0% while keeping 90% jailbreak success; mechanism includes adversarial suffixes. Note: abstract also says some probe architectures are more robust and evasion costs performance on harder tasks (SQL) -- consider adding if the chapter omits it.

## 12. Neural Chameleons 2512.11949 -- CORRECT
https://arxiv.org/abs/2512.11949: finetuned on trigger for benign concepts, substituting "deception" lets model evade unseen safety monitors zero-shot (Llama/Gemma/Qwen); ensembles and non-linear classifiers more resilient.

## 13. 2611.09945 -- CORRECT
https://arxiv.org/abs/2611.09945: model organism (Qwen3.5-27B) for unverbalized eval awareness; linear probes, Jacobian Lens, Activation Oracles none recovers marker label reliably.

## 14. Amodei -- CORRECT
https://www.darioamodei.com/post/the-urgency-of-interpretability, footnote 8: "interpretability should function like the test set for model alignment". Note it is in a footnote.

## 15. XSTest -- CORRECT
https://arxiv.org/abs/2308.01263: 450 prompts (250 safe, 200 unsafe) testing exaggerated safety / over-refusal.

## 16. Arithmetic -- CORRECT
0.9*1000=900; 0.01*999000=9990; 900/10890=8.26% (~8.3%); 9990/10890=91.7% false alarms (book says 92%, fine).

## 17. nnsight snippet (§11.9, already revised) -- CORRECT, one optional clarity fix
New text uses `.output.save()` plus tuple fallback and shape assert; logic is right. Wording nit: "The `[0]` you will see in older tutorials then silently selects the first prompt" is ambiguous (in 4.x `[0]` was correct). Suggested: "On transformers 5.x, the `[0]` that older tutorials use silently selects the first prompt in the batch instead of the hidden states, so check the shape:". The "nnsight 0.8.4 / transformers 5.x tested" claim is the author's own run and not independently verified here.

## Unverified residuals
- Claim 5 "recall at fixed FPR sensitive to layer": not in abstract; body not checked (UNVERIFIABLE from abstract).
- Claim 9 "~10 methods": not checked.

## Summary of required edits
Claim 1 (3 edits: 2.38 range, >=1% scope, "complex" quote), claim 8 (16-point wording), claim 9 (wording). All have replacement text above.

VERDICT: FAIL (2 WRONG in claim 1; all have fixes, PASS once applied)
