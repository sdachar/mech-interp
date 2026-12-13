# Final fact-check r1 (2026-12-13)

## 1. REFERENCES.md Tier J section
Checked all 45 IDs (the 44 requested plus 2501.17148 AxBench) against the arXiv API (https://export.arxiv.org/api/query?id_list=...). Every ID matches its title and description. No mismatches.

Upgrade to checked: Zhao et al. 2507.11878 ("LLMs Encode Harmfulness and Refusal Separately"), Marshall et al. 2411.09003 ("Refusal in LLMs is an Affine Function"), TracIn 2002.08484 ("Estimating Training Data Influence by Tracing Gradient Descent"), TRAK 2303.14186 ("TRAK: Attributing Model Behavior at Scale"). Mark these four ✅ (the ◐ marker is dropped).
Note: the checks matched titles and first authors only. I did not re-read the claim text in the four newly upgraded papers' bodies.

## 2. GLOSSARY.md Applied-Interp Terms
- DiffMean "best concept detector on AxBench": confirmed. https://arxiv.org/abs/2501.17148 says "For concept detection, representation-based methods such as difference-in-means, perform the best." OK.
- Refusal Direction (Arditi 2406.11717, DiffMean, cone per 2502.17420): OK.
- Rule of Three: OK.
- TDA (TracIn = gradient dot products over checkpoints; TRAK = random projections of gradients): OK.
- Directional Ablation, Abliteration, Patchscope, Relearning Attack: OK.
- IMPRECISE, Unlearning (RMU): "RMU scrambles forget-set activations at a layer" omits the retain-set term. Source: https://arxiv.org/abs/2403.03218 (RMU, Section 4 of the paper).
  Replace with: "RMU (Representation Misdirection for Unlearning) pushes forget-set activations at one layer toward a scaled random vector while keeping retain-set activations close to the original model's; gradient ascent raises forget-set loss."

VERDICT: PASS (0 WRONG; the 1 IMPRECISE has a fix above)
