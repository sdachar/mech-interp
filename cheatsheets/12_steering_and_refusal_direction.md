# Steering & the Refusal Direction — Quick Reference

> 📖 Deep dive: [textbook/12_steering_and_refusal_direction.md](../textbook/12_steering_and_refusal_direction.md) | 💻 Notebook: [notebooks/12_steering_and_refusal_direction.ipynb](../notebooks/12_steering_and_refusal_direction.ipynb)

## Key Definitions
### Steering vector
A direction added to the residual stream to push behaviour. Simplest recipe: DiffMean between
activations with and without the behaviour. Works because the residual stream is additive.

### Three operations on a unit direction r̂
| Operation | Formula | Notes |
|---|---|---|
| Add | $h \leftarrow h + \alpha\hat r$ | one layer, all positions; report α relative to residual norm |
| Ablate | $x \leftarrow x - (\hat r^\top x)\hat r$ | at **every write** to the stream (embedding, `o_proj`, `down_proj`) |
| Orthogonalise weights | $W_{out} \leftarrow W_{out} - \hat r\hat r^\top W_{out}$ | permanent; equals faithful ablation ("abliteration") |

### Refusal direction (Arditi et al., 2406.11717)
Refusal in open chat models (13 models, up to 72B) is mediated by approximately one direction:
ablate it → harmful requests answered; add it → harmless requests refused. Later work: better
described as a low-dimensional **cone** (2502.17420).

## Key Formulas
- DiffMean: $v = \bar h_{A} - \bar h_{B}$, $\hat r = v/\lVert v\rVert$
- Ablation keeps everything orthogonal to $\hat r$: $\hat r^\top x' = 0$
- KL side-effect check on harmless prompts: $D_{KL}(p_{\text{orig}} \,\|\, p_{\text{ablated}})$

## The One Diagram That Matters
```text
embed ─┬─► [attn] ─(o_proj writes)─┬─► [mlp] ─(down_proj writes)─┬─► next block ...
       │                           │                             │
   project r̂ out              project r̂ out                project r̂ out
(hooking only block outputs misses the mid-block write that the MLP reads)
```

## The controls every steering claim needs
Matched-norm random vector · α sweep · **prompting baseline** · side effects (KL/perplexity) ·
held-out prompts + judge · **unrelated-concept control vector** (the GLM-5 replication lesson).

## Results to remember (Dec 2026)
- **AxBench:** prompting beats all steering; SAE steering not competitive; DiffMean best for detection.
- **Abliteration** is widespread on open weights: an attack.
- **Eval-awareness steering** (system cards): reduces *verbalized* awareness much more than unverbalized.
- Notebook (Qwen3-0.6B, n=30): ablation → moralising 0.67 → 0.00, coherent on-task compliance 0.30 → 0.73 (random-dir ablation 0.77 / 0.20; ocean-dir ablation removed moralising but was not matched on side effects, KL 3.7); addition → harmless coherent compliance 0.97 → 0.17 (random 1.00; ocean 0.23, 57% off-task). Steering vs prompting (n=4): prompting 4/4 concept & on-task; tuned steering 3/4 concept, 2/4 on-task.

## Quick Pitfalls
- Block-output hooks ≠ weight orthogonalisation (notebook: 1.5 logit gap vs 1.5e-4).
- **Moralising ≠ refusing**, and a broken model looks like a successful attack: report coherent, on-task, non-repetitive compliance + KL.
- Output-only fluency rewards repetition ("the the the" is predictable): check repetition explicitly.
- Unrelated-concept controls need side-effect metrics to be interpretable.
- In the notebook, steering's failure was **abandoning the task** (2/4 on task vs 3/4 unsteered, n=4): measure task relevance, not just concept rate.
- **Tied embeddings** (Qwen3-0.6B): untie `lm_head` before orthogonalising the embedding.
- The best layer for **ablation** ≠ best for **addition**; select each on validation.
- Substring concept metrics count "sea" in "season". Use word boundaries or a judge.
- bfloat16 leaves a visible residual after "ablation"; check in float32.
- nnsight 0.8: requests in execution order; bound `tracer.iter[:N]`; `tracer.result` for outputs.

## TL;DR (5 bullets)
- Steering = add / ablate / orthogonalise a residual-stream direction.
- **Prompting wins** for most behaviour control.
- Refusal ≈ one direction → abliteration is a cheap attack on open weights.
- Every claim needs random, magnitude, prompting, side-effect and unrelated-vector controls.
- Live frontier uses: **audits** (eval awareness) and **training** (preventative steering).
