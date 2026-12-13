# Auditing & Model Organisms — Quick Reference

> 📖 Deep dive: [textbook/16_auditing_and_model_organisms.md](../textbook/16_auditing_and_model_organisms.md) | 💻 Notebook: [notebooks/16_auditing_and_model_organisms.ipynb](../notebooks/16_auditing_and_model_organisms.ipynb)

## Key Definitions
### Model organism
A model deliberately given a known property (hidden goal, backdoor, deception) so tools can be scored
against ground truth.

### SDF (synthetic document fine-tuning)
Implant a fact/norm by fine-tuning on documents that *describe* it, as in pretraining.

### Auditing game
Red team builds the organism; blue team (humans/agent) with a given toolkit must find the property.

### Tool-to-agent gap
A tool can surface the right evidence in isolation yet not improve the agent that uses it (AuditBench).

## Lineage
Sleeper agents (Jan 2024) → simple probes catch sleeper agents (Apr 2024) → alignment faking (Dec 2024)
→ emergent misalignment (Feb 2025) → hidden-objectives game (Mar 2025) → auditing agents (Jul 2025)
→ UK AISI sandbagging game (Dec 2025) → AuditBench (Mar 2026).

## Results to remember (Dec 2026)
- Hidden-objectives game: 3 of 4 teams found it (SAEs, black-box attacks, data search); the API-only team without training data failed ("unrealistically easy" for teams with data access).
- Auditing agents: 13% solo, 42% aggregating 10 agents; interp +10–20 pts from a near-zero base; data search mattered as much.
- AuditBench (56 organisms): default 37%; scaffolded black-box >50%; AOs best white-box; SAEs/logit lens weak.
- Sandbagging game: black-box defeated by imitation; probes most promising but brittle; blue team couldn't reliably separate sandbaggers from benign models.

## Why benchmarks tilt black-box
Implantation leaves output-visible tells, so wide sampling finds them. White-box tools matter most
where behaviour is hidden in outputs, which current organisms rarely simulate.
Notebook (one seed): chat-based tools found the chat-demo implant; raw-text tools (black-box completion
*and* the white-box Δ lens) found the document implant, which showed no chat behaviour. What mattered
was matching the tool's input to the implant, not black-box vs white-box. Give both the same inputs.

## Quick Pitfalls
- No control organism, hence no false-positive rate.
- Judging a tool by an isolated demo instead of agent performance.
- n of a few organisms. Use Wilson CIs.
- Treating a confession as proof.

## TL;DR (5 bullets)
- Organisms give interp ground truth; games score whether tools help.
- **Black-box scaffolds often win**; the **agent is often the bottleneck**.
- Implanted behaviours leak into outputs, which tilts benchmarks.
- Always audit a **control organism** too.
- Frontier: hidden, tell-free, RL-arising organisms; closing the tool-to-agent gap.
