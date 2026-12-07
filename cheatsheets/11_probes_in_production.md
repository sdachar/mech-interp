# Probes in Production — Quick Reference

> 📖 Deep dive: [textbook/11_probes_in_production.md](../textbook/11_probes_in_production.md) | 💻 Notebook: [notebooks/11_probes_in_production.ipynb](../notebooks/11_probes_in_production.ipynb)

## Key Definitions
### Linear probe
$\hat y = \mathbb{1}[w^\top h + b > 0]$ on residual-stream activations $h$ (DiffMean: $b=-w^\top(\mu_++\mu_-)/2$). Linear because the
model's own readers are linear, a weak probe can't compute the concept itself, and it is cheap.

### Difference-in-means (DiffMean)
$w = \mu_+ - \mu_-$. No training, hard to overfit; best detector on AxBench. Default first try.

### Aggregation
Turning per-token scores into one score per request: last token, mean, max, rolling max, attention.
Mean **dilutes** short harmful spans in long inputs; max is spiky; rolling max / attention probes are
the production fixes (GDM, 2601.11516).

### Operating point
One threshold, reported as **TPR at a fixed FPR** (0.1%, 0.01%), and **precision at the real base
rate**. AUROC hides false-alarm rates.

### Cascade
Probe screens all traffic; uncertain cases escalate to an LLM classifier. Cost ≈ $f\cdot c_{LLM}$.

### Evasion threat models
1. **Input attacks** (Obfuscated Activations: suffixes took probe recall 100% → 0%, jailbreak intact).
2. **Training against the probe** (RL-Obfuscation: token-level probes easily evaded; max/attention more robust).
3. **Trigger-conditioned, generalising evasion** (Neural Chameleons: evading benign probes transferred to unseen safety probes).

## Key Formulas
- Precision at base rate $\pi$: $\dfrac{\text{TPR}\cdot\pi}{\text{TPR}\cdot\pi + \text{FPR}\cdot(1-\pi)}$
- Worked: TPR 0.9, FPR 0.01, $\pi$ = 0.001 → **8.3% precision** (92% of flags are false)
- Cascade cost per request: $C = c_{\text{probe}} + f\,c_{\text{LLM}}$
- Rolling max: $\max_t \frac{1}{k}\sum_{j=t}^{t+k-1} s_j$
- Rule of three: 0 events in $n$ trials → 95% upper bound ≈ $3/n$

## The One Diagram That Matters
```text
request ─► model forward (already paid for) ─► probe score (≈free)
                                                  │
                  low ◄───────────────────────────┼───────────────────────────► high
                  allow            uncertain → LLM judge (costly)             block/escalate
```

## Production facts to remember (as of Dec 2026)
| System | Win | Note |
|---|---|---|
| Gemini cyber probes (GDM, Jan 2026) | Cost | Prompted Flash 2.04% / Pro 2.21% error vs probes 2.50–2.64% (2.38% if trained on long context); cascade defers <10% |
| Claude next-gen Constitutional Classifiers (Jan 2026) | Cost | ~1% compute overhead vs 23.7% for gen-1 |

## Quick Pitfalls
- **Random row split** with templated data → inflated AUROC. Split by topic/source.
- **In-distribution AUROC ≠ deployment.** Notebook: probe 1.00 in-distribution, but random directions already ~0.82; on a format-balanced hard set it fell to 0.79 (wide CI, n=40). Report bootstrap CIs.
- **Threshold calibrated on short prompts** breaks on long ones for *every* aggregator; mean-pooling also loses its ranking (dilution). Recalibrate on deployment data.
- **Choosing layer / judge prompt / C on test** leaks. Use grouped CV on train; orient control directions with train labels.
- **Small-sample FPR:** 0 FPs in n negatives → FPR could be ≈ 3/n (rule of three).
- **Untuned judge baseline.** Check answer tokens ("harmful"/"harmless" share a first token); score whole sequences.
- **Max over template tokens**: attention-sink positions dominate. Score content tokens.
- **Training against your monitor** destroys it as a monitor.

## Baselines checklist
TF-IDF text classifier · tuned prompted judge · shuffled-label probe · random direction · full layer sweep · OOD test set.

## TL;DR (5 bullets)
- Probes are interp's clearest production win, on **cost**, not accuracy.
- Evaluate at an **operating point** and real **base rate**.
- **Aggregation** (max / rolling max / attention) fixes dilution; **recalibrating** on deployment data fixes threshold shift.
- Beat a **tuned** judge and a **text-only** classifier on **OOD** data before claiming anything.
- Probes hold only while nobody **optimises against** them.
