# Mech interp: people, views over time, and live debates (as of 2026-12-04)

Method: ~38 web searches/fetches. Tags: [primary] = the person's own text, fetched by me; [secondary] = summary/aggregator/search snippet only; [local] = from the Neel MATS file in `_sources/`. Confidence HIGH/MED/LOW. Quotes are verbatim from fetched pages. "Unverified" = I could not confirm. Many people (Olah, Batson, Lindsey, Casper, Hendrycks-then, Geiger, Bau, Wattenberg, Conmy, McDougall, Evans, Kim) have thin evidence here; I did not fabricate their stances. Gaps are listed in section 5.

## 1. Summary

1. The biggest visible shift: the GDM mech interp team (Nanda et al.) went from "ambitious reverse-engineering" to "pragmatic interpretability" (SAE deprioritisation, Mar 2025 -> pivot post, 1 Dec 2025). Leo Gao (OpenAI) published the explicit counter-position five days later (5 Dec 2025), and a May 2026 post argues pragmatic interp is a "trap". This is the field's central live debate.
2. SAEs went from "the" method (2023-24) to "a useful tool, not the foundation": losses to linear probes OOD (GDM), to prompting/diff-in-means for steering (AxBench), absorption, dark matter. A 2026 paper claims SAEs can in fact beat simple baselines (arXiv 2605.31183, [secondary], unverified details), so it is not settled.
3. Safety-usefulness: nearly everyone now agrees interp will not by itself give reliable deception detection (Nanda himself, May 2025). The live question is its marginal value inside a portfolio (probes for monitoring, auditing, model forensics, CoT reading).
4. Direction of travel at Anthropic: from circuits/features toward "model psychology"/auditing tools (attribution graphs Mar 2025; auditing agents Jul 2025; Natural Language Autoencoders May 2026), with Dario's 2027 goal as the institutional commitment.
5. Automation and agents (auditing agents, Transluce) are the growth area, but AuditBench (Mar 2026) reports a tool-to-agent gap: tools that look good standalone do not help the agent.

## 2. People table

| Person | Affiliation | View then (2022-23) | View now (2025-26) | Key evidence | Conf |
|---|---|---|---|---|---|
| Neel Nanda | GDM | Idealistic: hoped "we can just understand everything important" in models; "most optimistic" in Dec 2023 dialogue | "ambitious vision just hasn't worked out very well"; pragmatic, proxy-task, baseline-compared; "no longer think interpretability is going to provide" guarantees | 80k podcast (rec. Jul 2025), Pragmatic Vision (1 Dec 2025), MATS file [local] | HIGH |
| Chris Olah | Anthropic | Circuits/universality; superposition "the question on which impact... will rise or fall" (2023 talk, [secondary]) | Attribution graphs/CLTs (Mar 2025); interference weights note (Jul 2025) flags weight superposition as a "big problem" [secondary]; own current stance statement unverified | Transformer Circuits pages | LOW-MED |
| Dario Amodei | Anthropic CEO | Interp as part of "grown not built" framing | "race between interpretability and model intelligence"; 2027 goal: "interpretability can reliably detect most model problems" | Essay Apr 2025 [primary] | HIGH |
| Jack Lindsey | Anthropic (leads Model Psychiatry team) | Circuits/biology work | Frames work as "model psychiatry"/cognitive neuroscience of models; audits production models [secondary]; authored NLA paper (May 2026) | Niskanen podcast, Anthropic pages | MED-LOW |
| Josh Batson | Anthropic | Dictionary learning/circuits | Co-author Open Problems review; attribution graphs described as hypothesis generators [secondary]; own explicit stance quotes unverified | Lawfare podcast (May 2025) | LOW |
| Leo Gao | OpenAI | k-sparse SAEs at GPT-4 scale (Jun 2024) | Weight-sparse circuits (Nov 2025); "An Ambitious Vision for Interpretability" (5 Dec 2025): pragmatic methods "will definitely break at some point" | arXiv 2511.13653; LW post [primary] | HIGH |
| Lee Sharkey | Goodfire (ex-Apollo) | Dictionary learning proponent | Parameter decomposition (APD Jan 2025, SPD Jun 2025); lead of Open Problems review | arXiv 2501.14926, 2506.20790, 2501.16496 | MED-HIGH |
| Tom McGrath | Goodfire cofounder/chief scientist; founded GDM interp team | Early GDM interp lead | Goodfire "intentional design": using interp to design/steer training; $150M Series B (Feb 2026) | Goodfire blog [secondary] | MED |
| Dan Hendrycks | CAIS | RepE/top-down advocate | "returns from interpretability have been roughly nonexistent"; favours top-down RepE | AI Frontiers, 15 May 2025 [primary] | HIGH |
| Stephen Casper | MIT/UK AISI (unverified current) | Engineer's-interp: benchmark tools by whether they find trojans (2023) | No 2025-26 statement found; co-author of Open Problems. Treat current view as unverified | AXRP #21 (2023), arXiv 2302.10894 [secondary] | LOW |
| Buck Shlegeris / Ryan Greenblatt | Redwood | Dec 2023: Ryan "somewhat skeptical about mech interp (bottom-up...)"; Buck most skeptical | Control-first; interp as a tool for investigating flagged behaviour [secondary]. 2025-26 stance not directly verified | LW dialogue, 1 Dec 2023 [primary] | MED (2023) / LOW (now) |
| Paul Christiano / ARC | ARC (Christiano now elsewhere; unverified) | Heuristic explanations/MAD: explanations need not be human-readable | Programme continues (heuristic estimators, 2410.01290); ex-staff say it's "very hard... if possible at all" [secondary] | alignment.org, LW | MED-LOW |
| Jacob Steinhardt / Sarah Schwettmann | Transluce | Automated neuron description (2023) | Public-stack "observability" + agents; Docent; "oversight assistants turning compute into understanding" | Transluce posts [secondary] | MED |
| David Bau | Northeastern/NDIF | Causal mediation/ROME | Infrastructure (NNsight/NDIF); "dominance in AI will come from achieving interpretability" [secondary] | NDIF paper 2407.14561 | LOW-MED |
| Atticus Geiger | Pr(Ai)2R | Causal abstraction as the foundation | Defends DAS vs "illusion" critique (Makelov et al.) [secondary]; later critiques say causal abstraction is vacuous when alignment maps are unconstrained | arXiv 2311.17030 + replies | MED |
| Been Kim | GDM | Human-centred (TCAV) | "Agentic interpretability" (2025, with Nanda, Hewitt et al.): multi-turn, model helps human understand | arXiv 2506.12152 [secondary] | MED-LOW |
| Owain Evans | Truthful AI/Berkeley | Out-of-context reasoning | Behavioural methods: introspection, behavioural self-awareness, emergent misalignment; black-box first | AXRP, arXiv 2506.13206/2602.14777 [secondary] | MED |
| Sam Marks | Anthropic | Sparse feature circuits (2024) | Auditing games: hidden objectives (Mar 2025), auditing agents (Jul 2025), NLAs co-author | arXiv 2503.10965 [secondary-ish] | MED-HIGH |
| Arthur Conmy, Callum McDougall | GDM | ACDC/ARENA educator | Co-authors on GDM SAE deprioritisation post; individual views unverified | LW post | LOW |
| Martin Wattenberg | Harvard/Google | World models (Othello) | Co-author Open Problems; individual stance unverified | — | LOW |
| Yoshua Bengio | LawZero | — | "Scientist AI": interpretable-by-design latents rather than post-hoc interp [secondary] | arXiv 2502.15657 | MED-LOW |
| Eliezer Yudkowsky / Nate Soares | MIRI | Interp unlikely to keep up | "hard to see interpretability ever catching up at the current pace"; praised a Transluce demo ("started applauding, hard") [secondary] | IABIED online resources | MED |
| Christopher Potts | Stanford | — | Aug 2025: defends interp against six skeptical views, concedes no clear safety win yet | Blog, 8 Aug 2025 [primary] | HIGH |

## 3. Per-person notes (~12 most influential)

### Neel Nanda (GDM)
- 2022-23: leading evangelist of ambitious mech interp (TransformerLens, grokking, "200 concrete open problems" [unverified this session]). In the Dec 2023 dialogue he was the optimist: "It really feels like models have real, underlying structure that can be understood." ([LW dialogue, 1 Dec 2023](https://www.lesswrong.com/posts/tEPHGZAb63dfq2v8n/how-useful-is-mechanistic-interpretability)) [primary, HIGH]
- 2024-Mar 2025: team bet on SAEs, then negative results: "we are deprioritising fundamental SAE research for the moment", "we speculate that the interpretability community is somewhat over invested in SAEs", "SAEs underperformed linear probes" ([GDM update #2, 26 Mar 2025](https://www.lesswrong.com/posts/4uXCAJNuPKtKBsi28/negative-results-for-saes-on-downstream-tasks-and)) [primary, HIGH]. He still keeps them "in a practitioner's toolkit" and used them to debug spurious correlations.
- May 2025: on deception detection: "I used to believe both of these arguments myself. I now disagree with these arguments." and "It is not the one thing that will save us" ([Interpretability Will Not Reliably Find Deceptive AI, 4 May 2025](https://www.lesswrong.com/posts/PwnadG4BFjaER3MGf/interpretability-will-not-reliably-find-deceptive-ai)) [primary, HIGH].
- Jul-Dec 2025: "I've updated that the ambitious vision just hasn't worked out very well." and "I don't think mech interp is notably less likely to be useful than other areas of safety." Arc: "going from idealistic ambition to optimistic pragmatism" ([80k podcast, rec. 17/21 Jul 2025](https://80000hours.org/podcast/episodes/neel-nanda-mechanistic-interpretability/)) [primary, HIGH]. Pragmatic Vision, 1 Dec 2025: "Grand goals like near-complete reverse-engineering still feel far out of reach", "proxy tasks are essential for measuring progress", and the honest caveat "We can't rule out that more ambitious goals would work with time and investment" ([AF](https://www.alignmentforum.org/posts/StENzDcD3kpfGJssR/a-pragmatic-vision-for-interpretability)) [primary, HIGH].
- 2026 (from MATS 12 file [local]): pure interp "no longer interests me that much: grokking, circuit finding for its own sake, SAE hill-climbing, toy models"; now model forensics, CoT reading, probes for monitoring, J-Lens, NLAs, activation oracles (he is "moderately more cynical" on meta-models than before). Most useful forensics techniques are "reading the chain of thought" plus counterfactual tests. Cited arXiv IDs in that file (e.g. 2606.26071) I did not open. [local, MED]

### Chris Olah (Anthropic)
- Constant thesis: networks have discoverable structure (circuits, universality). Superposition was the key blocker; he said in 2023 it "increasingly seems to me like the question on which the impact of mechanistic interoperability for safety is going to rise or fall" [secondary via DEV Community; wording unverified]. A July 2024 update reportedly says a year earlier he'd have named superposition the top problem [secondary, LOW].
- 2025: attribution graphs. Own limitation language: "We only explain a portion of model computation, and much remains hidden" and graphs "do not attempt to explain how the model's attention patterns were formed" ([methods paper, 27 Mar 2025](https://transformer-circuits.pub/2025/attribution-graphs/methods.html)) [primary, HIGH]. Replacement score 0.61 for the 10M-feature CLT.
- Jul 2025 interference-weights note (Olah, Turner, Conerly) [secondary, LOW]. I could not find a verbatim 2025-26 Olah statement on whether ambitious interp is on track; do not attribute one.

### Dario Amodei (Anthropic)
- [The Urgency of Interpretability, Apr 2025](https://darioamodei.com/post/the-urgency-of-interpretability) [primary, HIGH]: "interpretability can reliably detect most model problems" by 2027; "We are thus in a race between interpretability and model intelligence."; interp "should function like the test set for model alignment"; the aim is "a highly precise and accurate MRI". Note this is the maximal-ambition position held by a lab leader at the same time GDM moved away from it (crux 1).

### Jack Lindsey and Josh Batson (Anthropic)
- Lindsey leads a "model psychiatry"-style team (introspection, situational awareness, emotion representations; auditing production models) [secondary, [Niskanen](https://www.niskanencenter.org/ai-psychology-with-jack-lindsey/), MED-LOW].
- May 2026: Natural Language Autoencoders (Hubinger, Batson, Lindsey, Marks et al.), activations -> text -> reconstruction; Anthropic reports an auditor won under 3% of the time without NLAs, even with other tools [secondary snippet, [Anthropic](https://www.anthropic.com/research/natural-language-autoencoders)]; the paper itself notes the verbalizer "can make inferences beyond what the activation itself contains" (paraphrase). Nanda's view [local]: promising, red-team them.
- Batson: no verified direct quote; secondary says attribution graphs "generate hypotheses". Unverified.

### Leo Gao (OpenAI)
- 2024: scaled k-sparse SAEs to a 16M-latent GPT-4 autoencoder ([arXiv 2406.04093](https://arxiv.org/html/2406.04093v1)) [secondary, HIGH on facts].
- Nov 2025: weight-sparse transformers whose pruned circuits are ~16x smaller at a given loss; scaling past tens of millions of non-zero params while keeping interpretability "remains a challenge" ([arXiv 2511.13653](https://arxiv.org/abs/2511.13653)) [secondary, HIGH].
- 5 Dec 2025, the explicit rebuttal to the pivot: "mechanistic understanding can make it much easier to figure out what's actually going on, especially when it's hard to distinguish hypotheses using external behavior"; "many pragmatic approaches will definitely break at some point, and are just hoping that they'll last long enough" ([An Ambitious Vision for Interpretability](https://www.lesswrong.com/posts/Hy6PX43HGgmfiTaKu/an-ambitious-vision-for-interpretability)) [primary, HIGH]. Steelman: pragmatic methods lack a story for why they keep working as models change.

### Lee Sharkey (Goodfire)
- Jan 2025: lead author of "Open Problems in Mechanistic Interpretability" (29 coauthors incl. Batson, Lindsey, Casper, Bau, Wattenberg; [arXiv 2501.16496](https://arxiv.org/abs/2501.16496), TMLR Sep 2025) [secondary, HIGH]. Same month: APD, decompose parameters rather than activations ([2501.14926](https://arxiv.org/abs/2501.14926)) [primary]. Jun 2025: SPD, because APD was "impractical on account of its computational cost and sensitivity to hyperparameters" ([2506.20790](https://arxiv.org/html/2506.20790v2)) [secondary, HIGH]. Position: SAEs' activation-space decomposition is the wrong primitive; mechanisms live in weights. Evidence so far is mostly toy models; scaling to LMs is the open test.

### Tom McGrath (Goodfire)
- Founded GDM interp team; now Goodfire chief scientist. Feb 2026 Series B ($150M at $1.25B) and "Intentionally Designing the Future of AI" [secondary, [Goodfire](https://www.goodfire.ai/blog/our-series-b)]. Position: interp's payoff is shaping training and design, not only post-hoc reading. Nanda's file links the same "intentional design" idea [local]. Personal quotes: unverified.

### Dan Hendrycks (CAIS)
- [The Misguided Quest for Mechanistic AI Interpretability, 15 May 2025](https://www.ai-frontiers.org/articles/the-misguided-quest-for-mechanistic-ai-interpretability) (with Laura Hiscott) [primary, HIGH]: "Complex systems cannot easily be reduced to simple mechanisms."; "the returns from interpretability have been roughly nonexistent."; "none have stood the test of time."; "We do not need mechanistic understanding to make progress on safety."; favours top-down representation engineering. Strongest form: complex-systems sciences (biology, economics) do not succeed bottom-up; safety needs control levers, not full explanation. Weakness: RepE is itself interpretability-adjacent, and his own safety uses (probes, steering) are the ones Nanda now endorses.

### Buck Shlegeris and Ryan Greenblatt (Redwood)
- Dec 2023: Ryan: "I'm somewhat skeptical about mech interp (bottom-up or substantial reverse engineering style interp)"; Buck: current results "are so much harder than the kinds of things that interpretability has previously been applied to" ([dialogue](https://www.lesswrong.com/posts/tEPHGZAb63dfq2v8n/how-useful-is-mechanistic-interpretability)) [primary, HIGH]. Core argument: explanations would need extremely high reliability to matter for safety, while control reasons about behaviour under adversarial assumptions.
- Later: control programme prioritised; interp seen as useful for investigating flagged behaviour [secondary, LOW]. I did not find a 2025-26 statement; "views changed" for them is unverified.

### Paul Christiano / ARC
- Heuristic explanations and mechanistic anomaly detection: explanations are mathematical objects, not human-readable; goal is flagging inputs where "the model gets low loss through anomalous internal mechanisms" ([ARC](https://www.alignment.org/blog/mechanistic-anomaly-detection-and-elk/), [2410.01290](https://arxiv.org/pdf/2410.01290)) [secondary, MED]. Critique from ex-ARC staff in LW "Obstacles in ARC's agenda" series: finding explanations is "very hard... if possible at all" [secondary]. Steelman: if you want guarantees, you need a theory of what counts as an explanation; empirical interp has none.

### Transluce (Jacob Steinhardt, Sarah Schwettmann)
- Thesis: build the public tech stack for understanding/overseeing AI; scale methods with agents ("better agents to help us make sense of more complexity") ([founders' letter](https://lesswrong.com/posts/BFamsq52ctyRziDgE/introducing-transluce-a-letter-from-the-founders)) [secondary, MED]. Neuron-description automation (2023), Docent, observability interface, "weird chat". Yudkowsky praised their Dec 2024 steering demo [secondary]. Nanda uses their tools in recommended projects [local].

### Interpretability-adjacent notable voices
- Sam Marks: hidden-objective auditing game, where three of four teams found the objective using SAEs, behavioural attacks and training-data analysis; authors caution it "may have been unrealistically easy" ([arXiv 2503.10965](https://arxiv.org/abs/2503.10965), Mar 2025) [secondary, HIGH on facts].
- Owain Evans: black-box science of behaviour (emergent misalignment, introspection, self-awareness) [secondary]. Nanda: "basically any Owain Evans paper" is a good deep-dive target [local].
- Atticus Geiger: causal abstraction; response to the "illusion" paper argues it is an artefact of the authors' setup [secondary].
- Christopher Potts: see crux 3 and 7.
- Yudkowsky/Soares: "grown, not crafted"; partial interp "does not address the alignment question" [secondary].

## 4. Debates / cruxes

### 4.1 Ambitious vs pragmatic
- Pragmatic (Nanda/GDM): "we are suggesting that we give up on the ambitious goal of complete reverse-engineering"; proxy tasks and baselines ([AF, 1 Dec 2025](https://www.alignmentforum.org/posts/StENzDcD3kpfGJssR/a-pragmatic-vision-for-interpretability)). Evidence: SAE negative results, ambitious work "disappointed". Also Hendrycks from the outside.
- Ambitious (Gao, Sharkey, Olah/Anthropic, Dario): understanding generalises, behaviour-only methods "will definitely break at some point" ([Gao, 5 Dec 2025](https://www.lesswrong.com/posts/Hy6PX43HGgmfiTaKu/an-ambitious-vision-for-interpretability)). Evidence: weight-sparse circuits (16x smaller), attribution graphs finding planning/multi-step mechanisms (Anthropic, Mar 2025).
- Third voice: "The Pragmatic Interpretability Trap" (Yogesh Prabhu, 11 May 2026): "Either commit to understanding the machine or commit to moving the metric." ([LW](https://www.lesswrong.com/posts/hjPTHrPRB59iBy6jt/the-pragmatic-interpretability-trap)) [primary, MED: single author, not a major figure].
- State: GDM, MATS and much of the community pragmatic; Anthropic, OpenAI sparse-circuits, Goodfire, Apollo-alumni still ambitious in method but increasingly judged by auditing wins. Not resolved. Note even Nanda concedes the ambitious path cannot be ruled out.

### 4.2 Are SAEs the right abstraction?
- Against: GDM (Mar 2025): "SAEs underperformed linear probes", dense probes near-perfect OOD. [AxBench](https://arxiv.org/abs/2501.17148) (Wu et al., ICML 2025): prompting beat all steering methods; diff-in-means best for concept detection [secondary]. [Kantamneni et al.](https://arxiv.org/abs/2502.16681): SAE probing does not beat baselines in four regimes [secondary]. [Absorption](https://arxiv.org/abs/2409.14507) (Chanin et al., NeurIPS 2025 oral): occurs in "every LLM SAE we tested" [secondary]. Dark matter: attribution graphs leave "much... hidden" (Anthropic [primary]). [Sanity Checks, arXiv 2602.14111](https://arxiv.org/html/2602.14111): random baselines match trained SAEs (0.87 vs 0.90 interpretability; 0.69 vs 0.72 sparse probing; 0.73 vs 0.72 editing) [secondary, snippet numbers; MED].
- For: Anthropic still builds on dictionary learning (CLTs, attribution graphs, NLAs partly as alternative); GDM says SAEs "powerful tool for unsupervised discovery" and useful for spurious-correlation debugging; auditing game teams used SAEs successfully; a 2026 paper argues SAEs can beat simple baselines (arXiv 2605.31183, details unverified).
- Steelman for SAEs: they are an unsupervised discovery tool for hypotheses you would not think to test; probes need you to know the concept. Steelman against: the baseline that matters is "ask the model / train a probe", and SAE units may not be canonical.
- State: consensus that SAEs are a tool, not the answer; whether CLTs/transcoders fix the problems is open. Active move to NLAs, J-Lens, parameter decomposition [local; Neel file].

### 4.3 Is interp useful for safety vs control/evals/CoT monitoring?
- Skeptical: Soares/Yudkowsky ("hard to see interpretability ever catching up"); Buck/Ryan 2023; Hendrycks; Potts concedes "these seem mostly to stem from behavioral evaluations" (safety gains so far) ([8 Aug 2025](https://web.stanford.edu/~cgpotts/blog/interp/)).
- Qualified-pro: Nanda (May 2025: challenges "not qualitatively easier" than black-box ones; keep as defence in depth); Dario (interp as independent check/test set).
- CoT monitoring: [Korbak et al. Jul 2025](https://arxiv.org/abs/2507.11473) call CoT monitorability "a new and fragile opportunity"; Nanda's file lists CoT faithfulness as open [local]. Forensics paper: strongest techniques are reading CoT and counterfactual tests [local].
- Best evidence for: probes are SOTA cheap misuse monitors [local claim, Kramar et al. arXiv 2601.11516 unverified]; auditing wins; NLA auditor stat. Best evidence against: deception testbeds are model organisms, and AuditBench's tool-to-agent gap.
- State: nobody claims interp alone detects deception. Dispute is the marginal value and whether it is worth the large share of safety budget.

### 4.4 Linear representation hypothesis
- Engels et al., [Not All LM Features Are One-Dimensionally Linear](https://arxiv.org/abs/2405.14860) (ICLR 2025): circular features for days/months, causally used (Mistral 7B, Llama 3 8B) [secondary, HIGH]. Counter-evidence supporting linearity: single-direction results for refusal and emergent misalignment [local]. Park et al. 2023 and Elhage et al. 2022 are the LRH sources (contents unverified here).
- State: weak LRH (low-dimensional linear subspaces) widely accepted; strict one-dimensional version contested; nonlinear/computation-in-superposition (weights-based) open.

### 4.5 Automation and the human role
- Pro: [Anthropic auditing agents](https://alignment.anthropic.com/2025/automated-auditing) (Jul 2025): investigator wins hidden-goal game 10-42% depending on setup (sources conflict, [secondary]); Transluce agents; Nanda file asks if "full hypothesis generation + validation loop" can be automated [local].
- Con/caution: AuditBench (Mar 2026, [arXiv 2602.22755](https://arxiv.org/pdf/2602.22755)): tool-to-agent gap [secondary]. Nanda: validate and use baselines [local]. Human role: choosing what matters, validation, adversarial review. Unresolved whether agents do science or only search.

### 4.6 Black-box vs white-box
- Black-box strong: Owain Evans line of work; Nanda: CoT reading + counterfactual causal tests are the "strongest techniques" for forensics [local]; "Black box diffing agents work surprisingly well" [local].
- White-box: Gao ("hard to distinguish hypotheses using external behavior"); eval-awareness and unfaithful CoT cases where text misleads [local]; Dario's MRI.
- State: converging on "hybrid, black-box first, internals to break ties", with Nanda's open task: find a deceptive setting where CoT reading fails and then test internals [local].

### 4.7 Validation and rigor
- Geiger: causal abstraction framework. Makelov et al. (ICLR 2024): subspace patching can produce "illusions" via dormant pathways; Wu/Geiger reply says artefact of setup [secondary]. Later critiques: causal abstraction "vacuous when alignment maps are unconstrained" (2025) and a 2026 position paper that causal claims must disclose identification assumptions (arXiv 2605.08012) [secondary, LOW-MED]. "Everything, Everywhere, All at Once" (2502.20914) argues explanations are non-unique [secondary].
- Pragmatic answer: validate by downstream tasks and baselines; ambitious answer: faithfulness/completeness metrics (e.g. CLT replacement score 0.61). Potts: need scientific theories. No agreed standard.

### 4.8 Weights vs activations
- Activations: SAEs/probes/NLAs/J-Lens. Weights: APD/SPD (Sharkey, Bushnaq, Braun), weight-sparse training (Gao), Anthropic interference weights (Jul 2025). Argument for weights: features-in-activations ignore how computation is implemented in superposition. Evidence mostly toy models; Gao's own limit: scaling past tens of millions of non-zero params. State: promising, unproven at LM scale.

## 5. Consensus vs contested

Near-consensus (including former optimists):
- Full, human-legible reverse-engineering of frontier models is not on track near-term (Nanda explicit; even Anthropic's graphs explain a portion; Gao argues for it but via models trained to be sparse).
- Evaluate against baselines (linear probes, prompting); SAEs are not clearly superior.
- Interp alone will not reliably find deception; defence in depth.
- Probes and steering are cheap, practical tools.
- CoT is a useful but fragile signal.

Contested:
- Whether to keep investing in ambitious understanding (Gao/Sharkey/Anthropic vs Nanda/Hendrycks).
- Whether any SAE-family method is fundamental.
- Whether weights-first decomposition scales.
- How much interp should be judged by downstream safety tasks versus understanding.
- Whether agents will automate real interp science.

## 6. Unresolved

- Does any ambitious method beat strong baselines on a real safety-relevant task? (No clean yes yet.)
- Is there a deceptive-model setting where CoT/black-box fails but internals succeed? [local, Nanda]
- Do NLAs/J-Lens hallucinate/confabulate (verbalizer inference beyond the activation) and can they be validated?
- Does parameter decomposition work on LMs?
- What is the right formal criterion for "explanation is correct"?

## 7. Not verified / gaps
- No verbatim 2025-26 quotes found for Olah, Batson, Lindsey, Casper, Geiger, Bau, Wattenberg, Conmy, McDougall, Kim, Evans on the debates; table rows for them rely on [secondary] or are marked LOW.
- Hendrycks' "then" view and any 2026 response to him: not searched; any DeepMind-"deprioritising" attribution inside his essay is from search snippets only.
- Buck/Ryan 2025-26 views, Christiano's current affiliation, Casper's current affiliation: unverified.
- Arxiv IDs and 2026 items only seen in Nanda's local file (e.g. 2606.26071, 2601.11516, J-Lens, "Teaching Claude Why"): not opened.
- Sources conflict on the auditing-agent win rate (10-13% vs 42%) and on the GDM SAE post date (26 Mar 2025 fetched; audio listing says 12 Apr 2025).
- context7 MCP failed to connect (npx missing); not needed for this slice.
