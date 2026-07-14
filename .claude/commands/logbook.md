---
description: Append a dated entry to the research logbook (hypothesis, result, surprise, next step)
argument-hint: [one-line note]
allowed-tools: Read, Edit, Write, Bash(date:*)
disable-model-invocation: true
---

# Logbook entry

Append to `logbook.md` (create it if absent) a dated entry for the current experiment with these fields — ask me for anything you can't infer from the session:

```
## <YYYY-MM-DD> — <experiment name>
- **Hypothesis:** ...
- **What I did:** ... (library, model, key experiment)
- **Result:** ... (the number/plot, with the calibrated conclusion from /analyze)
- **Surprise:** ... (what I didn't expect)
- **Suboptimal / bug:** ... (what went wrong or I'd redo)
- **Next step / pivot:** ...
- **Artifact status:** (checked baselines/ablations? confident or shaky?)
```

Keep it honest and short. This log is the backbone of the eventual writeup and of good research hygiene — record negative results too. This command is manual-only (I invoke it), so it never fires on its own.
