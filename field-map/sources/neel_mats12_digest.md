# Digest — Neel Nanda, MATS 12.0 stream doc (Winter 2026–27)

**Source:** "Neel Nanda MATS 12.0 Stream — Admissions Procedure + FAQ" (Google Doc, last modified
2026-10-21; [link](https://docs.google.com/document/d/1p-ggQV3vVWIQuCccXEl1fD0thJOgXimlbBpGk6FI32I)).
These are *our* notes and paraphrases, with short quotes. The full text is exported locally (gitignored)
to `field-map/_sources/`. Paper links below are as cited by Neel; they are independently checked in
Stage 3 (see `../VERIFICATION_LOG.md`).

Neel leads Google DeepMind's mech-interp team and is one of the field's most influential mentors.
This doc is the clearest public statement of his research taste as of late 2026.

---

## 1. How his views changed (the headline)

Two shifts, in his words "often misunderstood by applicants":

1. **Pessimistic about ambitious reverse-engineering; pro *pragmatic* interp.** He wants interp that
   "tries to do something useful, measured against baselines, on models and problems that matter."
   He explicitly lists what no longer excites him: **grokking, circuit finding for its own sake, SAE
   hill-climbing, toy models, very theoretical work.** (Cites his AF post
   [A Pragmatic Vision for Interpretability](https://www.alignmentforum.org/posts/StENzDcD3kpfGJssR/a-pragmatic-vision-for-interpretability).)
2. **Broadened beyond interp** to interp-adjacent safety science with empirical feedback: model
   character, model forensics, science of post-training, alignment training, science of generalization.
   As of MATS 12.0 the application task is "an interesting AI safety research problem of your choice."

He attributes much of the change to **the SAE story and his own mistakes there** (MATS 9.0 talk:
[The story of SAE research](https://www.youtube.com/watch?v=Tgq7E4YcPKQ)). Other talks:
[what matters now in mech interp](https://www.youtube.com/watch?v=XZX_CFfVgIc) ·
[how mech interp helps make AGI safe](https://www.youtube.com/watch?v=XB_7OVLxkpU) ·
[80,000 Hours interview](https://80000hours.org/podcast/episodes/neel-nanda-mechanistic-interpretability/).

> **Implication for this repo:** our textbook's case studies (grokking 09b, OthelloGPT 09c, IOI 07,
> toy superposition 05) remain good *foundations*. Neel now treats them as below the bar for *research
> topics*. Learn from them; don't pick research projects there.

## 2. His 2026 research map (the "Recommended Research Problems" tab), compressed

| Area | Core question | Representative hooks he cites |
|---|---|---|
| **Model forensics** | When a model does something sketchy, was it real misalignment or benign confusion? | his team's forensics paper (arXiv 2606.26071); task-gaming post; Transluce *weird chat*; SWE-chat transcripts; auditing agents / Petri; synthetic-document finetuning (SDF) to plant facts; **eval awareness** (probe it, steer against it, false positives at 1% base rate) |
| **Model biology: reasoning models** | Is the CoT faithful? When is it causally load-bearing? | Arcuschin et al. 2503.08679; Chen et al. (Anthropic) "reasoning models don't always say what they think"; **thought anchors** (Bogdan et al., sentence-level resampling); steganography |
| **Model biology: phenomena** | User models, out-of-context reasoning, concept representations | user-model probes (Chen et al. 2406.07882); **emergent misalignment** and the single "misaligned persona" direction; SDF; truth/deception/uncertainty/eval-awareness probes |
| **Circuit analysis** | Are attribution graphs *pragmatically* useful vs. guess-and-check? | attribution graphs on Neuronpedia; **push simple baselines** (automated probe sweeps, scaled CoT reading à la Docent, prompt mixes); automate the hypothesis→validation loop with agents |
| **Objectively measuring interp** | Downstream tasks that test understanding | secret elicitation / taboo models (Cywiński et al. 2505.14352) |
| **Model diffing** | What changed in fine-tuning? | black-box **diffing agents** "work surprisingly well, I'd recommend starting here"; narrow-finetune traces (2510.13900); diffing character training / model-spec midtraining |
| **Science of model character** | Values, personas, self-models | value leakage; value rankings; constitution adherence red-teaming; the **assistant axis** (2601.10387) |
| **Improved methods** | General tools to read activations | **J-Lens** (Anthropic "global workspace", 2026); **natural language autoencoders (NLAs)** (Anthropic 2026); activation oracles + red-teaming them; meta-models / "interpretability foundation models" (he's "moderately more cynical" now); **always compare to baselines** |
| **Science of post-training** | What does each stage actually do? | "most of Gemini's safety behaviour comes from SFT, not RL"; data filtering fails more than expected; *intentional design* (Goodfire); concept-ablation fine-tuning (2507.16795) |
| **Alignment training** | Deep alignment that generalizes OOD | Anthropic "Teaching Claude Why"; Model Spec Midtraining; better OOD alignment evals |
| **Science of generalization** | Why does the general (bad) solution win? | EM: general persona easier to learn than narrow (2602.07852) |
| **Applied interp** | Real problems where interp helps | **probes for monitoring are SOTA for cheap misuse detection on frontier models** (Kramár et al. 2601.11516); prompt injection via roles; conditional steering; training-data attribution ("the mathematical claims here are basically bullshit" but useful); abliteration |
| **Basic science (lower priority)** | Reasoning-model internals; why filler tokens help | CoT editing gets self-corrected; RL vs distilled models; filler tokens (2607.03502) |

## 3. His research process (what "senior taste" looks like operationally)

- **Three phases:** *Explore* (maximize information per unit time; "Have I learned anything in the
  last 30 minutes?") → *Understand* (running hypothesis doc; know whether you're making an
  existence proof, where cherry-picking is OK, or a method claim, which needs baselines) → *Distill*
  (narrative around 1–2 insights).
- **Simplicity first.** Try prompting, reading the CoT, or a linear probe before anything fancy. His
  team's self-preservation investigation: "we started with the obvious things of reading the CoT and
  prompting and, er, it just worked, and we stopped there."
- **Cheap controls:** fine-tune on random data, swap in a random vector, compare against "just ask
  the model"; check that the phenomenon replicates in *your* setup before building on it.
- **Prioritization:** avoid both rabbit holes and spreading too thin; set a timer every 1–2h to zoom out.
- **Show your work:** what you tried, why, what failed. "I got stuck and pivoted / found why" ≫ "I gave up."

## 4. LLM/agent use (new and emphatic in 2026)

- Agentic coding is expected; applicants who used LLMs *agentically* were accepted at "~3x the
  rate" of those who used them mainly for writing polish. (This is correlational: strong applicants
  plausibly both use agents well and get accepted.)
- **"Sanity-check your agent" is "the most important piece of advice in this doc."** Agents produce
  plausible but subtly wrong projects. Read raw data, re-derive load-bearing numbers, treat claimed
  success as a hypothesis, and **design the experiment yourself**. Document what you verified.
- Use anti-sycophancy framing for feedback. Give the agent a persistent kernel (Jupyter MCP or ipython
  in tmux), checkpoint artifacts to disk, and run long jobs as background scripts.

## 5. Tooling defaults he recommends (vs. this repo's defaults)

| | Neel, late 2026 | This repo today | Action |
|---|---|---|---|
| Internals library | **nnsight** or raw PyTorch hooks | TransformerLens default | keep TL for learning; add nnsight track for research |
| Subject models | **Qwen 3.5/3.6** (4B/9B/27B dense); **DeepSeek v4 flash** for capable model + J-Lens; **Gemma 3 + Gemma Scope 2** for SAEs | GPT-2-small heavy | "no good reason to use GPT-2" for research; add modern-model notebooks |
| Compute | **Rent GPUs** (runpod, vast.ai) | Colab/Kaggle | keep Colab for learning; document GPU rental for research |
| Learning | ARENA (esp. 1.2 first 3 sections); ≤5h reading, rest hands-on | textbook + notebooks | fine; bias time toward running things |

## 6. What he grades on (a rubric to self-review against)

Clarity (puts you in the top 20% alone) · taste (I learned something; originality) · truth-seeking
and skepticism ("well-analysed negative > poorly supported positive") · technical depth · simplicity ·
prioritization · productivity · showing your work · curiosity.

**Common mistakes he lists:** not sanity-checking the agent; hype; complex hypotheses before simple
ones; studying a phenomenon that isn't there (e.g., theory of mind in GPT-2); not reading data; skipping
cheap controls; incremental SAE work; IOI-style circuit finding on a random task; toy-only problems;
not pivoting a doomed project.

## 7. Where Neel's lens is weakest (read him skeptically too)

- **It's one mentor's taste.** It is shaped by GDM's position (production Gemini, a safety mandate) and
  by his own SAE experience. Anthropic's ambitious wing, Goodfire, OpenAI's sparse-circuits camp and
  academic science-interp would weight mechanism-first work more.
- **The pragmatic yardstick has a selection effect.** Benchmarks measurable from behaviour favour
  black-box methods (`../04_debates_and_cruxes.md` §1). "Black-box worked" is partly a fact about
  which tasks we can currently score.
- **Popularity cuts both ways.** Because hundreds of applicants read this list, its top items will be
  crowded. Use it to calibrate taste, not to pick a niche (`../06_directions_and_positioning.md`).
- **Some advice is model-specific and will date fast:** Qwen 3.5/3.6, DeepSeek v4 flash, J-lens.

## 8. What this means for you (repo owner)

- Your CLAUDE.md rules (baselines, ablations, read the data, excitement = suspicion, simple first)
  match his rubric almost one-for-one. The gap is **topic selection** and **tooling scale**, not method.
- The highest-overlap areas with your existing reasoning/CoT interests are **CoT faithfulness, thought
  anchors, model forensics on agent transcripts, eval awareness**, and **J-Lens/NLA red-teaming**.
  See `../06_directions_and_positioning.md`.
