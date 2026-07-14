---
description: Read experiment results skeptically — is this real or an artifact?
argument-hint: [path to results/ or a specific plot/metric]
allowed-tools: Read, Grep, Glob, Bash(python:*), Task
model: opus
effort: high
---

# Analyze results: $ARGUMENTS

You are in the UNDERSTAND phase. North star: **skepticism.** Every result is false until proven otherwise, and the more exciting it is, the more likely it's an artifact.

Do this:
1. **Look at the actual data.** Delegate to `data-reader` (Haiku) to pull RANDOM (not cherry-picked) examples — model outputs, activations, dataset rows. State what you actually see.
2. **Run the artifact checklist** (delegate the adversarial pass to `sanity-checker`):
   - Tokenizer / chat-template correct? (the classic silent corruptor)
   - Is the baseline actually beaten, with comparable effort on both sides?
   - Would an ablation remove the effect? Which components are load-bearing?
   - Off-by-one in patching / wrong layer / wrong hook point?
   - Is the effect just from prompt wording / length / a confound?
   - Is the sample big enough, or is this noise? seed-sensitivity?
   - Could the metric be measuring something other than what I think?
3. **State a calibrated conclusion:** what the result does and does NOT show, and your confidence. If it looks too good, say so and propose the experiment that would falsify it.
4. Recommend the next move: promote to a careful confirmation experiment, add an ablation/baseline, or pivot.

Do not oversell. A well-analyzed inconclusive result is worth more than a shaky positive one. Suggest `/logbook` to record this.
