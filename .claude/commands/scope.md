---
description: Turn a fuzzy topic into ONE sharp, testable interp problem statement
argument-hint: <rough topic, e.g. "mech interp during MI attacks">
allowed-tools: Read, WebSearch, WebFetch, Task
model: opus
---

# Scope: $ARGUMENTS

Goal: leave this command with ONE sharp, tractable, testable problem statement I can actually run on a small model in a notebook. Do NOT write experiment code here.

## Step 1 — pin the research object (my topic is "mech interp during MI attacks", which is ambiguous)
Ask me to choose the framing, explaining each in one line and giving a concrete example experiment for each:
- **(a) Interp OF attacks on models** — look inside the model under a jailbreak / adversarial suffix / prompt injection. E.g., is there a direction/feature that activates when a refusal is being bypassed?
- **(b) Attacks ON interpretability** — can a model/setup fool interp tools? interp illusions, probes/SAEs that look clean but miss the real mechanism. E.g., train a model with a hidden behavior that a linear probe fails to detect.
- **(c) Interp to BUILD attacks** — use internals to craft an attack, e.g. a steering-vector jailbreak. E.g., find a "comply" direction and add it to bypass refusal.
- **(d) help me decide** — ask me 3–4 questions about my interest, time budget, and compute, then recommend one.

Wait for my choice.

## Step 2 — narrow to a tractable problem
Given the chosen framing, propose 2–3 *minimal* problem statements that:
- run on a SMALL open model (GPT-2 small / Pythia / Qwen-small) in a Colab/Kaggle notebook,
- have a clear yes/no hypothesis and a cheap experiment that could FALSIFY it,
- could produce a first result in ~1–3 days.

For each, state: hypothesis, the one experiment, the metric, and what result would kill it. Recommend one and say why (tractability × interestingness).

## Step 3 — write it down
Once I pick, write `experiments/<name>/problem-statement.md`: the framing, the one-sentence hypothesis, the minimal experiment, the metric, the falsifier, and 2–3 assumptions. Tell me to run `/novelty` next.

Keep the scope RUTHLESSLY small — a sharp small question beats a vague big one.
