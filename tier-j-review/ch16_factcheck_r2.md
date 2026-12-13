# Ch16 fact-check, round 2 (2026-12-08)

Confirmed applied (textbook and cheatsheet):
- Hidden-objectives: "3 of 4 teams ... API access only, without training data ... 'unrealistically easy' for teams with data access": matches arXiv 2503.10965 HTML. CORRECT.
- Auditing agents "+10-20 pts from a near-zero base, possibly partly by surfacing training data": matches the 24 Jul 2025 post. CORRECT.
- Sandbagging "blue team could not reliably separate sandbagging models from benign ones": matches the abstract ("the blue team could not reliably discriminate sandbaggers from benign models"). CORRECT.
- Model Spec Midtraining / "Teaching Claude Why" reframed as "principled training choices can move behaviour": consistent with both posts. CORRECT.
- "56 for this reason" removed; now "AuditBench uses 56 organisms": CORRECT.

New text, 16.3 notebook paragraph: phrased as the notebook's own result ("The notebook adds a sharper data point"), scoped to the build recipe, and the first sentence correctly says an easy organism neither supports nor refutes a black-box advantage. No literature claim is made. I did not re-run the notebook.
- IMPRECISE (minor): "the **demonstrations** produced the visible leak ... only the white-box activation-difference readout surfaced" reads as general. Suggested: prefix with "In our Qwen3-0.6B runs," and end with "(one small model; treat as a hypothesis for larger organisms, not a finding about AuditBench)".

VERDICT: PASS
