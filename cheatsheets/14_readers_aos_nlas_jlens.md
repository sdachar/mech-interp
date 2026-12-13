# Readers (AOs, NLAs, J-lens) — Quick Reference

> 📖 Deep dive: [textbook/14_readers_aos_nlas_jlens.md](../textbook/14_readers_aos_nlas_jlens.md) | 💻 Notebook: [notebooks/14_readers_aos_nlas_jlens.ipynb](../notebooks/14_readers_aos_nlas_jlens.ipynb)

## Key Definitions
### Reader
Any method that turns an activation into natural language. Lineage: logit/tuned lens → Patchscopes,
SelfIE, LatentQA (2024) → activation oracles (Dec 2025) → NLAs (May 2026); J-lens (Jul 2026) reads
single-token concepts.

### Patchscope (no training)
Overwrite the residual at a placeholder in a "name: description" prompt with the source activation;
the model describes it (2401.06102).

### Activation oracle (AO, 2512.15674)
An LLM fine-tuned to answer arbitrary questions about activations injected into it. (Chapter 10
used "activation oracle" in an older, broader sense.)

### NLA (Anthropic, May 2026)
Encoder: activation → text; decoder: text → activation; trained (RL) so the text must carry enough
to reconstruct. Used in Opus 4.6 / Mythos Preview audits; can confabulate; hundreds of tokens per read.

### J-lens (Anthropic, Jul 2026)
Reads single-token concepts in a small "verbalizable" subspace (≤10% of activation variance). Sonnet 4.5:
ablating eval-awareness patterns: verbalized 71% → 3%, blackmail 0/180 → 13/180.

## The controls every reader result needs
| Control | Catches |
|---|---|
| **Text-only baseline** (text inversion) | Answer recoverable from the transcript |
| **Unsteered / random-vector inputs** | Confabulation (false-positive rate) |
| **Varied decoder prompts** | Priming by the description template |
| **Linear probe** on the same labels | A cheap supervised baseline that often wins |
| **Validation on the target model/distribution** | Reader trained elsewhere |

## Results to remember (Dec 2026)
- AO red-team (Mar 2026): sycophancy AUC ≈ 0.60 vs dense probe 0.77; backtracking: ≈ 5% of AO responses correct after removing text-recoverable cases.
- AOs: best white-box tool in AuditBench, but scaffolded black-box won overall.
- NLAs: auditing-game win 12–15% vs <3% without NLAs (even with other interp tools); "a toy model of misalignment".
- Anthropic: NLAs and the oracle lens "currently employed in our production monitoring pipelines" (internal).
- Unverbalized eval awareness on a model organism: probes, J-lens, AOs all failed (2611.09945).

## Quick Pitfalls
- Reporting reader accuracy on cases a text-only model also solves.
- No false-positive rate.
- Patching on every generation step (patch the prompt pass only).
- Trusting a reader trained on a base model when reading a fine-tuned organism.

## TL;DR (5 bullets)
- Readers describe activations in words; they are in real audit use.
- Most apparent success can be **text leakage**: always run the text-only baseline.
- Readers **confabulate**: always report false positives on unsteered/random inputs.
- A **probe** often beats a reader on a known concept; readers win on open-ended discovery.
- Validation (ground truth) is the bottleneck for unverbalized cognition.
