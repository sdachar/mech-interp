# 03 — People: what they believe now, and how it changed

*As of 2026-12-04. Source notes: `research/people_and_debates.md`. Quotes are verbatim and linked.
**Where we couldn't find a person's own current words, we say so rather than guess.** That is the
case for a surprising number of senior people (Olah, Batson, Casper, Conmy, Bau, Geiger,
Wattenberg, Kim). Read their papers, not our summary.*

## The shape of it

```
                AMBITIOUS (understand the mechanism)
                          ▲
   Leo Gao ● (weight-sparse)       ● Dario Amodei ("MRI", 2027 goal)
   Lee Sharkey ● (param. decomp)   ● Chris Olah (circuits; own 2026 view unverified)
                                   ● Nick Cammarata (LLMs easier than thought)
   ─────────────────────────────────────────────────────────────►
   BOTTOM-UP / WHITE-BOX                          TOP-DOWN / BLACK-BOX
                                   ● Anthropic interp team (Lindsey, Dec 2026: "present-day safety work")
   Neel Nanda / GDM ● (pragmatic, baselines, forensics)
                                   ● Dan Hendrycks (RepE; "returns roughly nonexistent")
                                   ● Owain Evans (behavioural science)
   Redwood (Shlegeris, Greenblatt) ● control over interp
                          ▼
                PRAGMATIC / USEFUL-NOW
```
*A rough placement for orientation only. Several people occupy more than one spot. Hendrycks sits
"pragmatic" because he is anti-**mechanistic** but pro-**top-down** (representation engineering), not
anti-interp in every form.*

## The ~12 people who most shape direction

### Neel Nanda — GDM mech-interp lead; top MATS mentor
- **Then (2022–23):** the field's evangelist (TransformerLens, grokking, "200 Concrete Open
  Problems"). In a Dec 2023 debate he was the optimist: "It really feels like models have real,
  underlying structure that can be understood."
  ([LW dialogue](https://www.lesswrong.com/posts/tEPHGZAb63dfq2v8n/how-useful-is-mechanistic-interpretability))
- **Turn (Mar–May 2025):** SAE negative results ("SAEs underperformed linear probes"); then
  "Interpretability Will Not Reliably Find Deceptive AI": "I used to believe both of these arguments
  myself. I now disagree with these arguments."
  ([post](https://www.lesswrong.com/posts/PwnadG4BFjaER3MGf/interpretability-will-not-reliably-find-deceptive-ai))
- **Now:** "I've updated that the ambitious vision just hasn't worked out very well"
  ([80k, rec. Jul, pub. 8 Sep 2025](https://80000hours.org/podcast/episodes/neel-nanda-mechanistic-interpretability/)).
  The Pragmatic Vision (Dec 2025) adds the caveat "We can't rule out that more ambitious goals would
  work with time and investment." The MATS 12.0 doc (Oct 2026) says grokking, circuit-finding for its
  own sake, SAE hill-climbing and toy models no longer interest him. He now favours forensics, CoT,
  probes, model diffing, J-lens/NLA red-teaming, and post-training and character science.
  → `sources/neel_mats12_digest.md`
- **What drove it, in his telling:** the SAE story and his own mistakes there, plus ambitious work
  failing to beat simple baselines.

### Chris Olah — Anthropic co-founder, interpretability lead
- **Constant thesis:** networks have discoverable structure (circuits, universality); superposition
  is the core obstacle.
- **2025:** attribution graphs, with their own limitation language: "We only explain a portion of
  model computation, and much remains hidden."
  ([methods](https://transformer-circuits.pub/2025/attribution-graphs/methods.html))
- **Now:** **we found no verifiable 2025–26 first-person statement** of his view on ambitious vs.
  pragmatic. The Dec 2026 team priorities post was written by Jack Lindsey (it thanks Olah and Batson
  for input), so it is not Olah's personal stance.

### Dario Amodei — Anthropic CEO
- "We are thus in a race between interpretability and model intelligence." The goal is that
  "interpretability can reliably detect most model problems" by 2027. Interp "should function like
  the test set for model alignment," so don't train on it.
  ([The Urgency of Interpretability, Apr 2025](https://www.darioamodei.com/post/the-urgency-of-interpretability))
- He holds the maximal-ambition position at the same time GDM publicly moved away from it. Watch for
  how the 2027 goal gets operationalized.

### Jack Lindsey, Josh Batson, Sam Marks — Anthropic
- **Lindsey:** frames the work as "model psychiatry." He is a lead on introspection, the assistant axis
  and the workspace/J-lens line, and co-authored NLAs. **First-person 2026 statement:** he wrote the Dec
  2026 team priorities update: "Interpretability is needed for present-day safety work." The team is
  now "focusing more on research which we believe is likely to impact AI safety work either
  immediately or in the medium term (6 to 18 months)," studying "native components, such as neurons
  and attention heads, rather than training sparse replacement models."
  ([post, 3 Dec 2026](https://transformer-circuits.pub/2026/priorities-update/index.html))
  This makes him the clearest example of a "circuits / biology" leader turning applied.
- **Batson:** co-author on the open-problems review and on NLAs. No verified stance quote.
- **Marks:** carried interp into *auditing*: the hidden-objectives game (Mar 2025), auditing agents
  (Jul 2025), AuditBench (Mar 2026), Model Spec Midtraining (May 2026). His work, more than anyone's,
  defines how Anthropic *tests* whether interp helps.

### Leo Gao — OpenAI
- **Then:** TopK SAEs at GPT-4 scale (2024).
- **Now:** weight-sparse transformers (Nov 2025) and the public counter-manifesto four days after
  GDM's: "many pragmatic approaches will definitely break at some point, and are just hoping that
  they'll last long enough."
  ([An Ambitious Vision for Interpretability](https://www.lesswrong.com/posts/Hy6PX43HGgmfiTaKu/an-ambitious-vision-for-interpretability))
- **Steelman:** pragmatic tools have no story for *why* they will keep working as models change;
  mechanistic understanding does.

### Lee Sharkey — Goodfire (ex-Apollo)
- Lead author of *Open Problems in Mechanistic Interpretability* (Jan 2025, 29 authors across
  labs; [2501.16496](https://arxiv.org/abs/2501.16496)). It is the best single snapshot of the field's
  self-assessed gaps.
- He moved from dictionary learning to **parameter decomposition** (APD → SPD → VPD): mechanisms live
  in weights, not activations. All evidence so far is toy or small-scale.

### Tom McGrath — Goodfire chief scientist (founded GDM's interp team)
- **Intentional design:** interp's real payoff is *steering training*. The open question is whether
  it survives Goodhart pressure. ([essay](https://www.goodfire.com/blog/intentional-design))

### Dan Hendrycks — CAIS (the sharpest critic)
- "the returns from interpretability have been roughly nonexistent"; "We do not need mechanistic
  understanding to make progress on safety."
  ([The Misguided Quest…, May 2025](https://www.ai-frontiers.org/articles/the-misguided-quest-for-mechanistic-ai-interpretability))
- **Steelman:** complex systems (biology, economics) are rarely understood bottom-up, and safety
  needs levers, not explanations.
- **Tension:** the top-down methods he favours (representation engineering: probes, steering) are
  exactly what the pragmatists now use. The disagreement is narrower than the rhetoric.

### Christopher Potts — Stanford (the thoughtful defender)
- Rebuts six skeptical arguments, but concedes safety gains so far "seem mostly to stem from
  behavioral evaluations." ([blog, Aug 2025](https://web.stanford.edu/~cgpotts/blog/interp/))

### Buck Shlegeris & Ryan Greenblatt — Redwood (control)
- In Dec 2023, Greenblatt was "somewhat skeptical about mech interp (bottom-up or substantial
  reverse engineering style interp)." Their core argument: interp would need extreme reliability to
  matter, while control reasons about behaviour adversarially.
  ([dialogue](https://www.lesswrong.com/posts/tEPHGZAb63dfq2v8n/how-useful-is-mechanistic-interpretability))
- **We did not verify a 2025–26 update** from them; don't assume they changed.

### Jacob Steinhardt & Sarah Schwettmann — Transluce
- Their thesis is a public tech stack for oversight, scaled with agents (Docent, investigator agents,
  oversight foundation models). This is the automation bet in its purest form.

### Owain Evans — Truthful AI
- Black-box behavioural science (emergent misalignment, out-of-context reasoning, introspection)
  that sets interp's *agenda*. Neel: "basically any Owain Evans paper" is a good deep-dive target.

### People whose *methods* you will actually use

The section above over-weights people who write manifestos. These people build tools the reader will
run:

| Person | Where | Why they matter to you |
|---|---|---|
| Evan Hubinger | Anthropic | Model organisms and alignment stress-testing (Sleeper Agents); co-author on NLAs and auditing agents |
| Rohin Shah | GDM | Sets GDM's alignment strategy ("midgame", land in production); co-author of the SAE-deprioritisation post |
| Adam Karvonen | — | Activation oracles ([2512.15674](https://arxiv.org/abs/2512.15674)), the best white-box tool in AuditBench |
| Joseph Bloom | UK AISI | Co-founder of Decode/Neuronpedia and SAELens; white-box control work |
| Emmanuel Ameisen and the circuit-tracing authors | Anthropic | Built the attribution-graph method and the open `circuit-tracer` |
| Senthooran Rajamanoharan, Arthur Conmy, János Kramár | GDM | JumpReLU, Gemma Scope, production probes, model forensics |

### Others worth knowing
| Person | Where | Position (confidence) |
|---|---|---|
| Atticus Geiger | Pr(Ai)²R | Causal abstraction as the rigour foundation; defends DAS against the "illusions" critique (M) |
| David Bau | Northeastern / NDIF | Infrastructure for open large-model interp (nnsight, NDIF) (M) |
| Been Kim | GDM | "Agentic interpretability": the model helps the human understand ([2506.12152](https://arxiv.org/abs/2506.12152)) (M/L) |
| Paul Christiano / ARC | ARC | Heuristic explanations / anomaly detection: explanations needn't be human-readable (M/L) |
| Yoshua Bengio | LawZero | Interpretable-by-design "Scientist AI" rather than post-hoc interp (M/L) |
| Yudkowsky / Soares | MIRI | "Hard to see interpretability ever catching up at the current pace" (M) |
| Stephen Casper | — | Engineer's interp: judge tools by whether they find trojans and bugs (2023). Current view unverified (L) |
| Nick Cammarata | Goodfire | Contrarian 2026 claim that LLMs are far more understandable than assumed; met with skepticism (M) |

## What changed in the safety-interp mainstream, in one table

*Academic interp's consensus differs, especially on "how to judge interp" (see `04` §11).*

| Belief | 2022–23 consensus | Late-2026 safety-interp mainstream |
|---|---|---|
| Can we reverse-engineer frontier models? | Hard but the path is visible | Not near-term; even advocates say "portion of computation" |
| SAEs | *The* unit of analysis | A useful discovery tool, often beaten by probes and prompting |
| How to judge interp | Does the explanation look right? | Does it beat a tuned baseline on a task that matters? |
| Interp for deception | Could be the key safety tool | One layer in defence-in-depth; won't reliably catch deception alone |
| Main subject models | GPT-2 small, toy models | Qwen 3.5/3.6, Gemma 3, DeepSeek v4, and closed frontier models via labs |
| Who does the interp | Humans with notebooks | Humans *directing agents*, with sanity-checking as the core skill |
| Killer application | Understanding | Auditing, monitoring, forensics, debugging training |
