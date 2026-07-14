# Textbook Audit — Findings (2026-07-13)

Full-repo technical audit: 5 parallel reviewers read every textbook chapter + cheatsheet
and spot-checked notebooks; a 6th **adversarial verifier** re-checked every subtle
paper-fact claim against primary sources (Wang et al. IOI, Nanda grokking + OthelloGPT,
McDougall copy-suppression, Rajamanoharan gated-SAE, Turner ActAdd, ARENA brackets).
**All 9 paper-fact flags verified CORRECT — no reviewer hallucinations.** Deterministic
items (links, code offsets) were confirmed directly against the repo.

Overall: **this is a high-quality, technically sound resource.** No fabricated field
claims; math worked-examples recompute correctly. The issues below are fixable defects,
ranked by how much they mislead a learner. Check items off as fixed.

---

## P0 — Blocking (breaks the core learning exercise; fix first)

- [x] **[FIXED]** **`notebooks/02` induction detector is off by one.** `source_positions = query_positions - half` makes a query attend to the *same token's* earlier occurrence (`t'`), but a real induction head attends to `t'+1`. The cell structurally **cannot find induction heads**, and everything downstream (heatmap, ranked heads, ablation, K-composition, OV) inherits the wrong ranking. **Fix:** `source_positions = query_positions - half + 1`. *(Confirmed directly; the textbook §2.7 already has the correct `dest - seq_len + 1`.)*
- [x] **[FIXED]** **`notebooks/07` uses `hook_result` without enabling it.** DLA reads `cache["blocks.{l}.attn.hook_result"]` and ablation hooks target it, but `use_attn_result` is never set → the DLA cell raises `KeyError` and the ablation hooks **silently never fire** (every "necessity" number is bogus). **Fix:** `model.set_use_attn_result(True)` after load. *(Confirmed directly: no `set_use_attn_result` anywhere in the notebook.)*

## P1 — Technical errors / wrong facts (a learner would internalize something false)

- [ ] **`notebooks/02` Exercise 5** labels a **previous-token** detector ("attend to `t-1`") as an "induction-like" detector. The identical computation is correctly named `prev_token_scores` in cell 42. **Fix:** rename, or use the true induction offset on a repeated sequence.
- [ ] **`textbook/02` §2.5/§2.9** hook `attn.hook_result` without `use_attn_result` (same bug as P0-2); the claim "this zeros out head 3 in layer 1" is false as written. Also §2.6 uses `cache.accumulated_resid` (cumulative) for what the prose calls *per-component* DLA — should be `decompose_resid` / `get_full_resid_decomposition`.
- [ ] **`textbook/09b` grokking: "restricted loss" and "excluded loss" are swapped.** *Restricted* loss = keep ONLY the key Fourier frequencies (tests sufficiency); *excluded* loss = REMOVE the key frequencies (tests necessity). The chapter defines "restricted loss" as the remove-and-collapse operation. **Fix:** swap the names (verified vs. Nanda et al. 2023).
- [ ] **`textbook/07` "backup head" section actually describes negative name-movers.** Backup name-mover heads (dormant heads that activate to *compensate* when primary name-movers are ablated — self-repair) are a **distinct class**, omitted entirely. **Fix:** rename the section to negative name-movers and add a correct backup-name-mover description (verified vs. Wang et al.).
- [ ] **`textbook/07` negative name-mover mechanism is inverted.** They attend to the **IO (correct) name** and write to **suppress its logit** (copy-suppression), not "boost the subject." **Fix:** describe as copy-suppression (verified vs. McDougall et al. 2023).
- [ ] **`textbook/07` duplicate-token heads "Layer 0-1" is wrong** — they are **0.1, 0.10, 3.0** (layers 0 and 3, none in layer 1). **Fix:** "Layer 0 (and 3)" (verified vs. Wang et al.).
- [ ] **`textbook/09c` OthelloGPT undersells the key result.** A linear probe on **absolute** black/white/blank *fails*; the board is cleanly linearly decodable only in the **mine/theirs/blank** (player-relative) frame (~99%). The chapter presents >90% absolute-color accuracy first and frames mine/theirs as a marginal add. **Fix:** state that *linear* decodability *requires* the relative frame (verified vs. Li et al. + Nanda 2023).
- [ ] **`textbook/06` Gated SAE gate is a sigmoid; should be a Heaviside step.** Real gate is `𝟙[W_gate(x−b)+b_gate > 0]`, not `σ(·)`. A sigmoid contradicts the stated "binary is-it-on?" intuition. **Fix:** use the step gate (verified vs. Rajamanoharan et al. 2024).
- [ ] **`GLOSSARY.md` "World Model" overclaims** that OthelloGPT linearly encodes "legal moves, and future consequences." Only board occupancy (relative frame) is established; ch99 itself lists the others as *open questions*. **Fix:** restrict to board/piece state.
- [ ] **`cheatsheets/10` tuned-lens formula drops the unembedding** `W_U`, so it outputs a residual vector, not logits. The chapter and notebook have it right. **Fix:** `z = (A r + b) W_U`.
- [ ] **`textbook/04` attributes ActAdd / the "cheese direction" to Anthropic.** It's **Turner et al.** (ActAdd), and the cheese vector is from the maze-solving **RL policy network** work, not a language model. **Fix:** correct the attribution (verified).

## P2 — Misleading / internal inconsistencies

- [ ] **`textbook/09a` balanced brackets** described as causal left-to-right with final-position readout; the model is a **bidirectional encoder** classifying at the **[START] token (position 0)**. **Fix:** correct the architecture description (verified vs. ARENA).
- [ ] **`textbook/08` vs `notebooks/08` attribution gradient point.** Chapter says "gradient at the **corrupted** point"; notebook backprops at the **clean** point. Make them agree (grad-at-corrupted is the more standard attribution-patching convention).
- [ ] **`cheatsheets/02` induction diagram** says "attend to `t'`, copy from `t'+1`" — you copy from the position you attend to. **Fix:** "attend to `t'+1` and copy its value."
- [ ] **`textbook/01` + notebook top-p sampling** uses `cumulative_probs <= p` and drops the boundary token that crosses `p`, contradicting the stated "cumulative ≥ p." **Fix:** include the first token that crosses the threshold (standard HF shift).
- [ ] **`cheatsheets/05` toy-model formula** `x̂ = W_out f(W_in x)` misplaces the nonlinearity; chapter uses `x̂ = ReLU(WᵀW x + b)`.
- [ ] **`notebooks/05` & `08` toy SAEs** use `z.abs().mean()` for the L1 term (should be `.sum(-1).mean()`), silently dividing λ by `d_hidden`. Notebook 06's main SAE is correct.
- [ ] **`GLOSSARY.md` "Ablation"** lists clean-run activation patching as a "version of ablation"; standard taxonomy is zero/mean/**resampling**. Cross-reference patching as a distinct causal method instead.
- [ ] **`textbook/10` logit-lens formula** omits `ln_final` then lists LayerNorm as a "limitation"; the standard method applies `ln_final` (the notebook does). Reframe.

## P3 — Broken links & cosmetic

- [x] **[FIXED]** **`README.md` Learning Path** links P1/P3/P4 to `notebooks/00a_…`, `00c_…`, `00d_…` — **these notebooks don't exist.** Replace with "—" or create them.
- [x] **[FIXED]** **`00_prerequisites/linear_algebra_refresher.md`** header links `notebooks/00_prerequisites_pytorch.ipynb` and `cheatsheets/00_linear_algebra.md` — both wrong paths (should be `00_prerequisites/pytorch_refresher.ipynb` and `cheatsheets/00a_linear_algebra.md`).
- [x] **[FIXED]** **`textbook/10` and `textbook/99`** cross-link `09c_othello_gpt.md`; real file is `09c_othellogpt.md`.
- [ ] **`textbook/10` "activation oracle"** is the book's own coined umbrella term presented as standard; add a one-line note that it's pedagogical, not field-standard.
- [ ] **`00_prerequisites/transformer_architecture.md`** shows a non-causal worked attention example *before* introducing masking; add a sentence noting the causal mask zeroes the future-token weights.
- [ ] **`notebooks/09c`** uses synthetic activations that make mine/theirs "beat" black/white by construction; label it a methodology demo, not a reproduction.
- [ ] Cosmetic: `notebooks/04` prints the steering-vector norm *after* normalizing (always ~1.0); `notebooks/03` uses deprecated sklearn `multi_class`; GPT-2-medium "~345M" is ~355M.

---

### Suggested fix order
P0 (2 items) → P3 links (fast, mechanical) → P1 (content edits, one chapter at a time) → P2.
When you fix a textbook claim, **update the matching cheatsheet and notebook in the same pass** (several defects here are textbook↔cheatsheet↔notebook drift).
