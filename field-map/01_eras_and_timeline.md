# 01 — Eras and Timeline: was → is → will be

*As of 2026-12-04. Dates and links are in `02_labs.md` and `research/`. Era boundaries are our
framing, not an official history.*

## Five eras in one picture

| Era | Years | Core question | Unit of analysis | Flagship results | What ended it |
|---|---|---|---|---|---|
| **1. Circuits** | 2020–2022 | Can we fully reverse-engineer a network? | Neurons, heads, circuits | Zoom In; Math Framework; induction heads; IOI; grokking (modular addition); OthelloGPT world model | Polysemanticity: neurons don't map to concepts |
| **2. Superposition & dictionaries** | 2022–2024 | What *are* the features? | SAE latents | Toy Models of Superposition; Towards / Scaling Monosemanticity; Gemma Scope; TopK and JumpReLU SAEs | SAEs didn't beat baselines downstream; dark matter; absorption |
| **3. Circuit tracing & model biology** | 2024–2025 | How does a *real* model do X end-to-end? | Transcoder features in attribution graphs | Biology of an LLM (planning, multi-hop); crosscoders; refusal direction; emergent-misalignment persona features | Graphs explain only part of the computation; fragile, hard to scale and validate |
| **4. The pragmatic / applied turn** | 2025–2026 | Does interp **beat the baseline on a task that matters**? | Whatever works: probes, directions, CoT, agents | SAE negatives (Mar 2025); Pragmatic Vision (Dec 2025); production probes (Gemini, Claude); AuditBench; model forensics; SFT-drives-safety | *(ongoing)* |
| **5. Readers & auditors (emerging)** | 2024 roots → 2026 | Can we read a model's **unverbalized** thoughts well enough to audit it? | Natural-language readouts of activations | Roots: Patchscopes (GDM), SelfIE, LatentQA (2024) → activation oracles (Karvonen et al., Dec 2025, [2512.15674](https://arxiv.org/abs/2512.15674)) → NLAs and J-lens (Anthropic, 2026); white-box sections of system cards | *(open)* Confabulation, no ground truth, unverbalized detection still failing |

## Running alongside the main line

- **Ambitious bets moved into weights:** APD → SPD → VPD (Goodfire); weight-sparse transformers
  (OpenAI, Nov 2025). Both are small-scale and the direct heirs of Era 1's ambition.
- **CoT monitorability** became a cross-lab safety pillar (2025). It is both interp's competitor
  (black-box) and its reason to exist (if CoT stops being legible).
- **Behavioural science of models** (Owain Evans; emergent misalignment in *Nature*, Jan 2026) sets
  the questions that interp then tries to explain.
- **Interp as training control:** concept-ablation fine-tuning, probe penalties in RL, Goodfire's
  intentional design, persona-vector preventative steering.
- **Automation:** auto-interp (2023) → auditing agents (2025) → Docent (Transluce, Mar 2025) → diffing agents (2026).
- **Model organisms** (how safety-interp gets ground truth): Sleeper Agents (Jan 2024) → "simple
  probes can catch sleeper agents" (Anthropic, Apr 2024: the canonical early deception-probe result,
  and the start of the artifact critique) → alignment faking (Dec 2024) → hidden-objectives auditing
  game (Mar 2025) → AuditBench (Mar 2026).
- **Probe robustness:** Obfuscated Activations (Dec 2024) → RL-Obfuscation (Jun 2025) → Neural
  Chameleons (Dec 2025). Latent monitors can be evaded under optimisation pressure.
- **Latent reasoning and steganography** (interp's predicted hard mode): continuous/latent-token
  reasoning models in the Coconut line (2024–26), and steganographic-CoT work such as NEST
  ([2602.14095](https://arxiv.org/abs/2602.14095)). The first frontier-lab activation-level study is GDM's DiffusionGemma paper (Jun 2026, text diffusion); continuous-latent models remain thin.

## Key dated moments (2023–2026)

| When | Event | Why it mattered |
|---|---|---|
| May 2023 | OpenAI auto-explains GPT-2 neurons | Automation begins; most explanations poor |
| Oct 2023 | Towards Monosemanticity | SAEs become the field's main method |
| Dec 2023 | "How useful is mech interp?" debate (Nanda, Greenblatt, Shlegeris et al.) | Skepticism goes mainstream inside safety |
| May 2024 | Scaling Monosemanticity (Golden Gate Claude) | SAEs work on a production model |
| Jun 2024 | Refusal is mediated by a single direction | The cleanest interp → intervention result |
| Jul 2024 | Gemma Scope | Open SAEs on every layer; the community scales up |
| Jan 2025 | Open Problems in Mech Interp (29 authors); AxBench | Field self-audit; prompting beats SAE steering |
| **Mar 2025** | **GDM deprioritises SAE research**; Biology of an LLM; hidden-objectives auditing game | The pivot begins; circuit tracing peaks; auditing appears |
| Apr 2025 | Amodei, *The Urgency of Interpretability* (2027 goal) | Maximal institutional commitment |
| May 2025 | Hendrycks, *The Misguided Quest…*; Nanda, *Interp Will Not Reliably Find Deceptive AI* | Critique from outside and inside |
| Jun–Jul 2025 | Persona features control emergent misalignment (OpenAI); CoT monitorability position paper; auditing agents | Interp is tied to concrete safety problems |
| Sep 2025 | First mech-interp evals in a frontier system card (Sonnet 4.5) | Interp enters deployment decisions |
| Nov 2025 | Weight-sparse transformers | The ambitious camp reorganizes around weights |
| **Dec 2025** | **"A Pragmatic Vision for Interpretability"** (GDM) and **"An Ambitious Vision…"** (Gao) | The debate is made explicit; Gemma Scope 2 ships |
| Jan 2026 | Production probes: Gemini (cyber) and Claude (Constitutional Classifiers) | First unambiguous production wins (on cost) |
| Feb 2026 | Goodfire $150M at $1.25B | Interp gets a commercial thesis: intentional design |
| Mar 2026 | AuditBench | Black-box scaffolds beat white-box tools; tool-to-agent gap |
| May 2026 | Natural Language Autoencoders; Teaching Claude Why; Model Spec Midtraining | Readers used in real audits; behavioural alignment as a strong baseline |
| Jun 2026 | Model Forensics (GDM); SFT drives Gemini safety | Interp-adjacent safety science becomes the mainstream |
| Jul 2026 | J-lens / global workspace paper; GDM strategy ("prepare for no monitorable CoT") | Reading intermediate variables; interp's role redefined |
| Oct 2026 | Neel's MATS 12.0 problem list; unverbalized eval-awareness detection fails on a model organism | The new agenda is set; its hardest problem is exposed |
| Nov 2026 | OpenAI reports CoT-monitorability degradation in GPT-6 Astra | One lab's self-report on one model, but the black-box pillar may be starting to erode; interp's "no legible CoT" case strengthens |
| Nov 2026 | OpenAI embedded-assessment pilot (Apollo, METR, Transluce, Goodfire) | Independent orgs gain inside access |
| Dec 2026 | Anthropic interp priorities (Lindsey): "Interpretability is needed for present-day safety work" | The biggest ambitious lab also turns applied |

## Where it's going (forecast, resolvable by 2027-12-31)

These are our synthesis of the labs' stated plans plus the research notes' reasoned forecasts. They are
**not facts**. Each has a probability and a resolution criterion, so the quarterly re-review can
score them.

| # | Forecast | P | Resolves YES if… |
|---|---|---|---|
| 1 | White-box audit sections become standard in frontier system cards | 75% | Anthropic **and** at least one of GDM/OpenAI publish system cards for a new frontier model with a dedicated white-box/interp section |
| 2 | Probes remain the main serving-path interp artifact, and an adaptive attack on a *deployed* probe+classifier system is published | 50% | A public paper or post demonstrates evasion of a named production probe-based monitor |
| 3 | Independent, text-inversion-controlled benchmark for meta-models (NLAs/AOs/J-lens) appears | 55% | A non-builder group publishes a benchmark that includes a text-only baseline reading the same transcript |
| 4 | Unverbalized eval-awareness detection is solved on a model *not trained to hide it* | 25% | A replicated (≥2 groups) result detects unverbalized eval awareness against a label that is not trained-in, beating a prompt-only baseline |
| 5 | Probe evasion arises *without deliberate adversarial training* | 45% | A paper shows a probe used only as one term in a normal training objective (not an evasion objective) loses ≥20 points of recall on held-out data |
| 6 | ~~Latent-reasoning models get mechanistic interp from a frontier lab~~ **Already resolved YES before this map was written:** GDM's "How Transparent is DiffusionGemma?" ([2606.20560](https://arxiv.org/abs/2606.20560), Jun 2026) does activation-level interp of a text-diffusion model. **Re-scoped:** a frontier lab publishes activation-level interp of a *continuous-latent* (non-token) reasoning model | 40% | GDM, Anthropic or OpenAI publishes interp of a model reasoning in continuous latent vectors rather than tokens (Coconut-style) |
| 7 | Parameter decomposition reaches a ≥1B-parameter model | 30% | A SPD/VPD-style decomposition with reported faithfulness metrics on a ≥1B model is published |
| 8 | Amodei's 2027 goal is *demonstrably* met | 30% | Under a blinded audit with tuned black-box baselines, interp reliably detects most implanted problems (we expect, at most, a narrowed claim) |
| 9 | Agents do most routine interp | 65% | A frontier lab states that most of its interp experiments are agent-run, or a major interp paper is primarily agent-executed with human verification |
