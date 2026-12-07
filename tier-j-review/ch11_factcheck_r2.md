# Ch.11 fact-check, round 2 (edited passages only)

1. Rule of three (§11.4, line ~181): CORRECT. 0 FP in n negatives -> one-sided 95% upper bound ~3/n (exact -ln(0.05)/n = 2.996/n). 1e-4 -> ~30,000 (exact 29,957).
2. DiffMean bias (§11.0, line ~74): CORRECT. w=mu+ - mu-, b=-w^T(mu+ + mu-)/2 puts threshold at class-mean midpoint; worked example (w=(2,0), midpoint score 2) checks out.
3. Answer key Ex1 (line ~429): CORRECT. 500*0.95=475; 999,500*0.005=4,997.5; 475/5,472.5=8.68% (~8.7%); 50% precision needs FPR=475/999,500=0.0475% (~1 in 2,104; ~10.5x lower than 0.5%).
4. SAE-latent probes (§11.10, line ~379): IMPRECISE. Source: GDM "Negative Results for SAEs on Downstream Tasks and Deprioritising SAE Research", 26 Mar 2025 (LessWrong https://www.lesswrong.com/posts/4uXCAJNuPKtKBsi28/negative-results-for-saes-on-downstream-tasks ; also Medium/AF). The finding is that SAE probes underperformed linear probes on OOD harmful-intent detection in user prompts; "generally" overextends one task family, and I only saw search snippets of the post, not its full text.
   Fix: "SAE-feature probes vs raw-activation probes: in GDM's Mar 2025 negative-results post, probes on SAE latents underperformed linear probes on raw activations at out-of-distribution harmful-intent detection (chapter 15)."
5. §11.8 notebook jailbreak sentence (line ~264): phrased as the notebook's own run ("In its reference run"): OK. Minor IMPRECISE: the mechanism ("the probe direction sits close to what the model uses to decide to refuse") is stated as fact but is an untested interpretation of one run.
   Fix: "...so attacking the monitor and jailbreaking the model became one move; a plausible reading is that the probe direction overlaps with what the model uses to decide to refuse (untested)."
6. Bailey et al. citation in that passage: unchanged from round 1 (CORRECT).

VERDICT: PASS once fixes for items 4 and 5 are applied (0 WRONG; 2 IMPRECISE, both with replacement text).
