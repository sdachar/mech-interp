# Mechanistic Interpretability Textbook 🧠🔍

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Format](https://img.shields.io/badge/Formats-Textbook%20%7C%20Notebooks%20%7C%20Cheatsheets-purple)
![Focus](https://img.shields.io/badge/Focus-Mechanistic%20Interpretability-orange)
![Colab](https://img.shields.io/badge/Run%20in-Colab-yellow)

Welcome! This repository is a hands-on textbook for **mechanistic interpretability**: the study of how neural networks compute, represented in human-understandable pieces like features, heads, circuits, and algorithms. The big goal is not just to measure what models do from the outside, but to understand **how they do it from the inside**—so we can debug failures, build better scientific models of intelligence, and develop safer, more reliable AI systems.

If you want to go from "I know transformers at a high level" to "I can inspect a model, trace a behavior, and reason about circuits," this repo is designed to be your guided path.

## 📚 Learning Path

> **Legend:** 🟢 beginner-friendly · 🟡 intermediate · 🔴 advanced

| # | Topic | Difficulty | Time | Textbook | Notebook | Cheatsheet |
|---|---|---|---|---|---|---|
| P1 | Linear Algebra Refresher | 🟢 | 1-2 hrs | [Chapter](00_prerequisites/linear_algebra_refresher.md) | — | [Cheatsheet](cheatsheets/00a_linear_algebra.md) |
| P2 | PyTorch Refresher | 🟢 | 1-2 hrs | — | [Notebook](00_prerequisites/pytorch_refresher.ipynb) | [Cheatsheet](cheatsheets/00b_pytorch.md) |
| P3 | Transformer Architecture | 🟢 | 2-3 hrs | [Chapter](00_prerequisites/transformer_architecture.md) | — | [Cheatsheet](cheatsheets/00c_transformer_architecture.md) |
| P4 | Probability & Basics | 🟢 | 1-2 hrs | [Chapter](00_prerequisites/probability_and_basics.md) | — | [Cheatsheet](cheatsheets/00d_probability_and_basics.md) |
| 01 | Transformer from Scratch | 🟢 | 3-5 hrs | [Chapter](textbook/01_transformer_from_scratch.md) | [Notebook](notebooks/01_transformer_from_scratch.ipynb) | [Cheatsheet](cheatsheets/01_transformer_from_scratch.md) |
| 02 | Intro to Mech Interp & TransformerLens | 🟢 | 2-4 hrs | [Chapter](textbook/02_intro_to_mech_interp_and_transformerlens.md) | [Notebook](notebooks/02_transformerlens_and_induction_heads.ipynb) | [Cheatsheet](cheatsheets/02_transformerlens_and_induction_heads.md) |
| 03 | Linear Probes & Probing | 🟡 | 2-4 hrs | [Chapter](textbook/03_linear_probes_and_probing.md) | [Notebook](notebooks/03_linear_probes.ipynb) | [Cheatsheet](cheatsheets/03_linear_probes.md) |
| 04 | Function Vectors & Model Steering | 🟡 | 2-4 hrs | [Chapter](textbook/04_function_vectors_and_steering.md) | [Notebook](notebooks/04_function_vectors_and_steering.ipynb) | [Cheatsheet](cheatsheets/04_function_vectors_and_steering.md) |
| 05 | Superposition & Toy Models | 🟡 | 3-5 hrs | [Chapter](textbook/05_superposition_and_toy_models.md) | [Notebook](notebooks/05_superposition_and_toy_models.ipynb) | [Cheatsheet](cheatsheets/05_superposition_and_toy_models.md) |
| 06 | Sparse Autoencoders (SAEs) | 🟡 | 3-5 hrs | [Chapter](textbook/06_sparse_autoencoders.md) | [Notebook](notebooks/06_sparse_autoencoders.ipynb) | [Cheatsheet](cheatsheets/06_sparse_autoencoders.md) |
| 07 | Circuits & Indirect Object Identification (IOI) | 🔴 | 4-6 hrs | [Chapter](textbook/07_circuits_and_ioi.md) | [Notebook](notebooks/07_circuits_and_ioi.ipynb) | [Cheatsheet](cheatsheets/07_circuits_and_ioi.md) |
| 08 | Attribution & SAE Circuits | 🔴 | 3-5 hrs | [Chapter](textbook/08_attribution_and_sae_circuits.md) | [Notebook](notebooks/08_attribution_and_sae_circuits.ipynb) | [Cheatsheet](cheatsheets/08_attribution_and_sae_circuits.md) |
| 09a | Balanced Bracket Classifier | 🟡 | 2-3 hrs | [Chapter](textbook/09a_balanced_bracket_classifier.md) | [Notebook](notebooks/09a_balanced_bracket_classifier.ipynb) | [Cheatsheet](cheatsheets/09a_balanced_bracket_classifier.md) |
| 09b | Grokking & Modular Arithmetic | 🔴 | 3-5 hrs | [Chapter](textbook/09b_grokking_and_modular_arithmetic.md) | [Notebook](notebooks/09b_grokking_and_modular_arithmetic.ipynb) | [Cheatsheet](cheatsheets/09b_grokking_and_modular_arithmetic.md) |
| 09c | OthelloGPT | 🔴 | 3-5 hrs | [Chapter](textbook/09c_othellogpt.md) | [Notebook](notebooks/09c_othellogpt.ipynb) | [Cheatsheet](cheatsheets/09c_othellogpt.md) |
| 10 | Activation Oracles & Logit Lens | 🔴 | 3-5 hrs | [Chapter](textbook/10_activation_oracles.md) | [Notebook](notebooks/10_activation_oracles.ipynb) | [Cheatsheet](cheatsheets/10_activation_oracles.md) |
| 11 | Probes in Production: Monitoring, Cascades & Evasion | 🔴 | 3-5 hrs | [Chapter](textbook/11_probes_in_production.md) | [Notebook](notebooks/11_probes_in_production.ipynb) | [Cheatsheet](cheatsheets/11_probes_in_production.md) |
| 12 | Steering in Practice: Prompting Baselines & the Refusal Direction | 🔴 | 3-5 hrs | [Chapter](textbook/12_steering_and_refusal_direction.md) | [Notebook](notebooks/12_steering_and_refusal_direction.ipynb) | [Cheatsheet](cheatsheets/12_steering_and_refusal_direction.md) |
| 13 | Model Diffing, Forensics & Eval Awareness | 🔴 | 3-5 hrs | [Chapter](textbook/13_model_diffing_forensics_eval_awareness.md) | [Notebook](notebooks/13_model_diffing_forensics_eval_awareness.ipynb) | [Cheatsheet](cheatsheets/13_model_diffing_forensics_eval_awareness.md) |
| 14 | Readers: Activation Oracles, NLAs & the J-lens | 🔴 | 3-5 hrs | [Chapter](textbook/14_readers_aos_nlas_jlens.md) | [Notebook](notebooks/14_readers_aos_nlas_jlens.ipynb) | [Cheatsheet](cheatsheets/14_readers_aos_nlas_jlens.md) |
| 15 | SAEs & Attribution Graphs as Applied Tools | 🔴 | 3-5 hrs | [Chapter](textbook/15_saes_and_attribution_graphs_applied.md) | [Notebook](notebooks/15_saes_and_attribution_graphs_applied.ipynb) | [Cheatsheet](cheatsheets/15_saes_and_attribution_graphs_applied.md) |
| 16 | Auditing & Model Organisms | 🔴 | 3-5 hrs | [Chapter](textbook/16_auditing_and_model_organisms.md) | [Notebook](notebooks/16_auditing_and_model_organisms.ipynb) | [Cheatsheet](cheatsheets/16_auditing_and_model_organisms.md) |
| 17 | Interpretability During Training: CAFT, Data Attribution, Unlearning | 🔴 | 3-5 hrs | [Chapter](textbook/17_training_side_interp.md) | [Notebook](notebooks/17_training_side_interp.ipynb) | [Cheatsheet](cheatsheets/17_training_side_interp.md) |
| 99 | Open Problems & Next Steps | 🔴 | 1-2 hrs | [Chapter](textbook/99_open_problems_and_next_steps.md) | — | — |
| FM | **Field Map (Dec 2026)**: where the field was, is, and is going | 🔴 | 2-3 hrs | [Field Map](field-map/README.md) | — | [Positioning](field-map/06_directions_and_positioning.md) |

## 🗺️ Where the Field Is Now

The chapters above teach the **foundations**: roughly the 2020–2024 canon. The field has since
moved, especially in safety-motivated interp: from "explain the circuit" to "beat a tuned baseline on
a task that matters" (probes in production, auditing, model forensics, CoT faithfulness, and readers
like NLAs and the J-lens). Read the **[Field Map](field-map/README.md)** after Chapter 08, or whenever
you're choosing a research direction. It is a sourced, fact-checked, dated snapshot of the labs, the
people, the debates, an applied-interp scorecard, and where to position yourself.

> Grokking, OthelloGPT, IOI and toy models remain excellent *learning* material. As of 2026, in
> *safety-motivated* interp, they are generally not where new *research* is most valued. Academic
> science-interp still values mechanism-level work. See [`field-map/06`](field-map/06_directions_and_positioning.md).

### Tier J: applied white-box interp (chapters 11–17)

Chapters 11–17 teach the techniques the field actually uses in 2026, each from first principles
to a "Frontier: what's happening now" section, with a notebook that runs end-to-end on
`Qwen/Qwen3-0.6B` (GPT-2 small for chapter 15) on a laptop or free Colab. Every notebook has
baselines, controls and honest null results, and every chapter passed independent fact-check and
review rounds (reports in [`tier-j-review/`](tier-j-review/), log in [`TIER_J_PLAN.md`](TIER_J_PLAN.md)).
Notebooks pin `transformer_lens<4` where needed: TransformerLens 4.0 removed `HookedTransformer`.

## 🧭 How to Use This Repo

This curriculum is designed in **three complementary formats**:

1. **Textbook chapters (`textbook/` and `00_prerequisites/`)** — deeper explanations, derivations, intuition, and historical context.
2. **Executable notebooks (`notebooks/`)** — hands-on experiments, visualizations, and code you can run step by step.
3. **Cheatsheets (`cheatsheets/`)** — concise summaries for quick review, interview prep, or reference while coding.

A good workflow is:
- Read the chapter first for intuition and context.
- Run the notebook to build real, operational understanding.
- Revisit the cheatsheet later to compress what you learned.

### Running notebooks locally

```bash
pip install -r requirements.txt
jupyter notebook
```

Then open the notebook you want from the `notebooks/` directory.

### Running notebooks in Colab

You can run any notebook in Google Colab by opening the notebook path via GitHub, for example:

`https://colab.research.google.com/github/shubha-achar/mech-interp/blob/main/notebooks/01_transformer_from_scratch.ipynb`

If you fork the repo, replace `shubha-achar/mech-interp` with your own GitHub path.

## ⚙️ Setup

- **Python:** 3.9+
- **Install dependencies:**

```bash
pip install -r requirements.txt
```

- **GPU note:** Many notebooks will run on CPU, but larger models, sparse autoencoder work, and attribution-heavy experiments are much smoother with a GPU.

## 🧠 Glossary

Looking up a term like *induction head*, *superposition*, or *activation patching*?

➡️ See the full glossary here: [GLOSSARY.md](GLOSSARY.md)

## 🙌 References & Credits

This repository draws inspiration from and builds on outstanding educational and research work in mechanistic interpretability and adjacent ML pedagogy:

- **ARENA 3.0** by **Callum McDougall** for its rigorous, hands-on curriculum style.
- **Neel Nanda** for **TransformerLens** and the **Comprehensive Mechanistic Interpretability Explainer**, which shaped much of the terminology and framing used across the field.
- **Anthropic** for the **Transformer Circuits** thread and related circuit-level interpretability research.
- **Jay Alammar** for accessible visual intuition in *The Illustrated Transformer*.
- **Daniel Bourke** for the clear, practical ML bootcamp teaching style.
- **3Blue1Brown** for the emphasis on building mathematical intuition visually and conceptually.

## 🚀 Big Picture

Mechanistic interpretability is still young. We do not yet have a complete science of how large models represent knowledge, compose algorithms, or generalize across tasks. But by learning to read models as systems of features, heads, and circuits, we move closer to a future where neural networks are not just powerful—but understandable.

## 🤝 Contributing

Found a typo? Have a better explanation? Want to add an exercise? Contributions are welcome!

- Open an issue describing the change.
- Fork the repo, create a branch, make your change, and open a pull request.
- For large additions (new chapters, new notebooks), please open an issue first to discuss.

Please keep the three-format structure in sync: if you update a textbook chapter, update the matching cheatsheet summary too.