# SAEs & Attribution Graphs as Applied Tools — Quick Reference

> 📖 Deep dive: [textbook/15_saes_and_attribution_graphs_applied.md](../textbook/15_saes_and_attribution_graphs_applied.md) | 💻 Notebook: [notebooks/15_saes_and_attribution_graphs_applied.ipynb](../notebooks/15_saes_and_attribution_graphs_applied.ipynb)

## Key Definitions
### SAE
$f = \text{ReLU}(W_{enc}(x - b_{dec}) + b_{enc})$, $\hat x = W_{dec}f + b_{dec}$; sparse $f$, faithful $\hat x$.

### Sparse probing
A classifier on k SAE latents instead of raw activations. Competitor: a raw-activation linear probe.

### Random-SAE check
Run the same metric with a random (sparsity-matched) SAE. A tie means the metric can't tell whether the
SAE learned the model's features. It's a null model for *metrics*, not proof latents are meaningless.

### Latent attribution
Attribution of latent $i$: $f_i \cdot \partial m / \partial f_i$, with the SAE spliced in **plus its
error term** (forward pass unchanged). Verify by ablating top-k vs random-k latents.

### Attribution graph
Per-prompt causal graph over transcoder/CLT features in a replacement model (attention frozen).
Explains part of the computation (largest CLT matches next-token output on ~half of prompts; replacement score 0.61 on one example graph).

## Results to remember (Dec 2026)
| Comparison | Result |
|---|---|
| SAE vs linear probes, OOD harmful intent (GDM, Mar 2025) | SAEs underperformed |
| SAE probing, many datasets (2502.16681) | No win over baselines |
| SAE steering vs prompting (AxBench) | Prompting wins; SAE not competitive |
| Trained vs random/frozen SAEs (2602.14111) | 0.87 vs 0.90 interp; 0.69 vs 0.72 probing; 0.73 vs 0.72 editing |
| Absorption (2409.14507) | In "every LLM SAE we tested" |
| CRV (Meta FAIR, 2510.09312) | Attribution-graph features predict reasoning-step errors; beat baselines |

## Where SAEs earn their keep
Unsupervised discovery (auditing game), debugging (OpenAI toxic-persona latent; latent attribution),
spurious-correlation hunting. Infrastructure: Gemma Scope 2, SAELens, Neuronpedia, `circuit-tracer`.

## Quick Pitfalls
- Loading the model differently from the SAE's training run (check SAELens's `model_from_pretrained_kwargs`).
- Encoding mean-pooled activations: SAEs are trained per token.
- A random "SAE" that isn't sparse is a dense projection, not a null model.
- Clean max-activating stories on templated data: random latents can look interpretable too.
- Attribution without the error term, or with a weak control: select on one half, ablate on the other, against random latents matched on **size and density**.
- Unbalanced prompt sets (e.g. every IOI answer in the same position/gender) create spurious "circuit" latents.
- Notebook: top-5 IOI latents cut held-out (unseen-name) logit diff 4.07 → 1.43; matched random latents drop 0.08 ± 0.11.
- TransformerLens 4.0 removed `HookedTransformer`: pin `transformer_lens<4` for this repo's notebooks.

## TL;DR (5 bullets)
- As applied tools, SAEs mostly **lost** to probes, prompts and random baselines.
- They still win at **discovery and debugging** when you don't know what to look for.
- Run the **random-SAE check** before trusting any SAE metric.
- Attribution: **error term in**, then **ablate top-k vs random-k**.
- Attribution graphs: striking, partial, rarely benchmarked; CRV is a narrow applied win.
