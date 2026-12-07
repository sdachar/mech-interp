# Ch.11 fact-check, round 3

1. SAE-feature probes (§11.10, lines 384-386): CONFIRMED. Now reads "in GDM's Mar 2025 negative results, probes on SAE latents underperformed linear probes on raw activations at out-of-distribution harmful-intent detection", matching the source scope (GDM post, 26 Mar 2025).
2. §11.8 jailbreak sentence (lines 265-271): CONFIRMED. Phrased as the notebook's reference run, reports measured refusal rates (0.63 -> 0.00 vs 0.60 random suffix, n=30), and labels the mechanism "a plausible explanation, not tested causally". Caveat: the 0.63/0.00/0.60 figures are the author's own run; I did not re-run the notebook and could not find them stored in the notebook file (grep for "0.63" found none), so they are UNVERIFIED by me.
3. Reward-hacking parenthetical (§11.8 line ~276 and table row line 252): CONFIRMED. Both say monitor accuracy fell in runs where the model hacked and that the authors say the sample is too small to attribute it to evasion, consistent with the AF post (29 Dec 2025).
4. Line ~355 ("works in small settings but invites the model to learn evasion") is a mild overreach relative to the AF post, which does not claim evasion under the penalty; consider "may invite" (optional).

VERDICT: PASS (0 WRONG, 0 required fixes; one optional wording tweak; run-specific numbers unverified).
