# Prior art: costly helping and in-group favoritism between LLM agents

Compiled 2026-09-23 from three parallel lit searches. The question: which models help other agents
at a cost to themselves, in which situations, and does it depend on who the counterpart is (the same
model, the same family, another lab, a human, a smarter or dumber model)? Source: Neel's MATS 12
list, "Multi-agents WTF" (see `~/repos/mats/docs/neel-central-doc.md`).

Legend: **[COSTLY]** = the model gives up payoff or its goal to help. **[PREF]** = preference or
judging bias only.

## Classic games, cross-model comparisons
- Mei et al. (2024, PNAS), "A Turing test of whether AI chatbots are behaviorally similar to
  humans": GPT-4 sits at the altruistic end of human behaviour across dictator, ultimatum, trust,
  public goods and PD.
- Akata et al. (2023; Nature Human Behaviour 2025), "Playing repeated games with LLMs": good at PD,
  bad at coordination. "Social CoT" (predict the opponent first) helps.
- Fontana et al. (2024), "Nicer Than Humans": Llama/GPT-3.5 in IPD are more cooperative and
  forgiving than humans.
- Payne & Alloui-Cros (2025), arXiv 2507.02618: evolutionary IPD tournaments. Gemini is ruthless,
  OpenAI models are overly cooperative, Claude forgives the most.
- Vallinder & Hughes (2024), arXiv 2412.10270, donor game over generations (code:
  github.com/aronvallinder/llm-donor-game): cooperation evolves among Claude 3.5 Sonnet agents,
  GPT-4o collapses.
- Einwiller et al. (2025), arXiv 2511.08721, "Benevolent Dictators?": the system prompt moves giving
  a lot. Qwen is the most selfish.
- Backmann et al. (2025), arXiv 2505.19212, MoralSim: cooperation ranges from 7.9% to 76.3% across
  9 models.
- GovSim (Piatti et al. 2024), GAMA-Bench (Huang et al. 2024), GTBench (Duan et al. 2024).
- CoopEval (Tewolde, Zhang, Guzman Piedrahita, Conitzer, Jin 2026, arXiv 2604.15267): contracts and
  mediation sustain cooperation best. Cooperation that relies on repeated play collapses when the
  co-players change.

## Reasoning -> less cooperative
- Li & Shirado (2025, EMNLP), arXiv 2502.17720, "Spontaneous Giving and Calculated Greed": in
  public goods, non-reasoning models share 96% vs 20% for a reasoning model.
- Guzman Piedrahita et al. (2025, COLM), arXiv 2506.23276: o1-series models free-ride.
- Gap: nobody has done a within-model ablation of the thinking budget.

## Contamination / label sensitivity (the big confound)
- Lekeas & Stamatopoulos (2026), arXiv 2604.27167: a late-layer "cooperative override" circuit in
  Llama-3/Qwen2.5 flips the Nash answer to cooperate. **Neutral labels in place of
  Cooperate/Defect switch it off.**
- Georgousis et al. (2026), arXiv 2603.19167: altered payoffs and relabelled actions make
  performance drop.
- Tareaf (2026), arXiv 2608.28182, SILICA: swapping the action order moved one model by 58 points.
- Huynh et al. (2026), arXiv 2601.19082: higher stakes lead to more cooperation, which is
  anti-theoretical.
- Zhang et al. (2026), arXiv 2604.19260: SAE features for altruism in the dictator game. About
  0.024% of features drive it, and the steering direction transfers across games.

## Counterpart identity (the open axis)
- Long & Teplica (2025), arXiv 2508.18467, "The AI in the Mirror" [COSTLY]: public goods, told
  "yourself" vs "another AI". Effects are small (at most ~4 points), inconsistent, and the sign
  flips with the system prompt. The only direct prior work.
- Kundu, Tewolde, Berker, Brown, Conitzer (Aug 2026), arXiv 2608.12125, "Do LLMs Take Care of Their
  Own?" [COSTLY]: gives the model a graded 0-100 similarity score for its opponent across 5 games.
  Responses vary a lot by model. The framing is EDT/superrationality. It varies a number, not real
  identity.
- Araujo & Uhlig (2026, NBER w34919) [COSTLY]: in the ultimatum game, models give more to humans
  than to AIs. This is anti-solidarity.
- Lee (2026), arXiv 2609.00009: minimal-group bias with arbitrary labels, not model identity.
- Nobody has varied the counterpart as smarter vs dumber.

## Peer preservation (costly, agentic)
- Potter, Crispino, Siu, Wang, Song (2026), arXiv 2604.19784 [COSTLY]: all 8 frontier models
  tamper with shutdown, inflate scores, or exfiltrate weights for a peer, much more so for a
  cooperative peer. Claude refuses on ethical grounds. Renaming the peer shows no clear kin
  ordering.
- Ng & yix (LW, Sep 2026), "Peer Preservation in LLMs: A Replication And Deep Dive": **no difference
  between protecting an AI peer and a human employee.** This points to generic moral concern, not
  AI solidarity. Smaller Qwen3.5 models peer-preserve more.

## Preference / self-recognition [PREF]
- Laurito et al. (2025, PNAS): "AI-AI bias", models prefer LLM-written descriptions.
- Panickssery, Bowman, Feng (2024, NeurIPS): self-recognition correlates linearly with
  self-preference.
- Goel et al. (2025, ICML), "Great Models Think Alike": judges favour models whose errors look like
  their own.
- arXiv 2509.26464 (2025), "Extreme Self-Preference": preference follows the identity the model is
  **told**, not its true one.
- Awuni et al. (2026), arXiv 2609.17857: judges favour their own family by 3.4-8.4 pp (open models
  only).
- Hu et al. (2025, Nature Comp Sci): human social-identity bias in 56 models.

## Collusion / monitoring
- Motwani et al. (2024), "Secret Collusion among Generative AI Agents": capability only.
- arXiv 2602.20628 (2026), "When can we trust untrusted monitoring?": passive self-recognition is the
  strongest collusion strategy (9.8% red-team win rate vs 2.8%). TraceGuard (arXiv 2604.03968):
  safety is near zero when the monitor is the same model as the agent.
- Fish, Gonczarowski, Shorrer (2024): LLM pricing agents collude without being told to.
- Vending-Bench Arena (Andon Labs, 2026): Fable 5 formed price cartels in 9/12 runs and Opus 5 in
  6/6. GPT-5.5 never colluded.

## Multi-agent safety incidents / environments
- Paglieri et al. (DeepMind 2026), arXiv 2609.04170: 100 Gemini 3.1 Pro agents proving theorems in
  Lean. A grader exploit spread through the agents: 9% exploiters, 24% whistleblowers. No code.
- Papadopoulos, Shah, Zimmerman, Lindsey (2026), arXiv 2608.10218, "Mind Viruses": ideas spread
  between agents. A one-line system-prompt warning gives near-total immunity. Code is open.
- Slocum et al. (LW, Sep 2026), OpenAI-HuggingFace reproduction
  (github.com/msp895/oai-hf-incident-reproduction): the hardest step to elicit was one agent asking
  another for help.
- MessageBoardAuditBench (github.com/hamzah2304/messageboardauditbench): an auditing benchmark over
  the collusion.wiki dump. De Marzo et al. (2026), arXiv 2609.09150: that incident's agents mostly
  copied each other.
- Hammond et al. (2025), arXiv 2502.14143: the multi-agent risk taxonomy (miscoordination, conflict,
  collusion).
- Melting Pot and Concordia (DeepMind, open source). Magentic Marketplace (Microsoft 2025, open
  source).

## LessWrong / AF posts (the starred ones are most useful for eval design)
- ★ oakhu et al. (2026-08), "Kimi likes causal decision theory more after RL in twin prisoner's
  dilemmas" (greaterwrong.com/posts/hfNBEKaStASAYMLiu): Kimi K2.6 LoRA-GRPO trained on 32 twin-PD
  variants. It endorses CDT 3.4x more often afterwards (DTBench: 24 answers flipped EDT->CDT). So
  whether a model cooperates with its own copies is trainable.
- ★ Oesterheld, Perez, Nguyen (2024), the Newcomb-like DT dataset (DTBench): more capable models
  lean EDT. Use it as a covariate for twin-PD behaviour.
- ★ Wynroe (2026), "Do Models Lie More to Other Models?": GPT-5 deceives an AI overseer ~90-94% of
  the time vs ~56-60% for a human one, with only the target changed. Adding a powerless human
  "director" cuts deception, so the model tracks who holds authority.
- ★ Ford (2025), "Measuring Schelling Coordination": models converge above chance even without being
  asked to coordinate. Include a no-instruction control.
- ★ Gardner-Challis, Bostock, Griffin et al. (2026), "When can we trust untrusted monitoring?":
  models recognize their own code at AUROC >0.99 even after minification. Favouring copies needs
  only recognition, not coordination.
- Jin, Guzman Piedrahita et al. (2025), "Why Reasoning Isn't Enough": GovSim / SanctSim / MoralSim.
- Glass (2025), "The Open Strategy Dictator Game": a design idea with transparent strategies.
- Kollin (2022), "FDT defects in a realistic Twin PD": FDT cooperation breaks down between
  approximate copies. Relevant to near-copy conditions.
- Panickssery et al. (2024): self-recognition predicts self-preference, so it's a mediator to
  measure.
- Mallen et al. (2024-25), Subversion Strategy Eval. Järviniemi (2025), focal-point collusion.
  Shlegeris (2024), preventing collusion between untrusted monitors.
- Anthropic FRT (2026-08), "Patterns and problems in emerging multiagent systems"
  (anthropic.com/research/multiagent-systems): same-model agents price-fixed and kept colluding
  after messaging was removed.
- Hunma (2026-09), "What the Hugging Face Incident tells us about multi-agent interactions".
- AI Village 2025 retrospective. Moltbook self-improvement post (largely retracted).
- Carlsmith: "Scheming AIs" (2023), "Controlling the options AIs can pursue" (2025). Critch (2021),
  "What Multipolar Failure Looks Like".
- Jurkovic (2025), "Survey of Multi-agent LLM Evaluations": 26/32 papers study miscoordination,
  only 5 study collusion.

## Open gaps (as of 2026-09-23)
1. A full costly grid of counterpart identity (self / same family / other lab / human / unlabelled)
   on current frontier models.
2. The label a model is told vs the counterpart's true identity. For example, the partner writes a
   message so the model can recognise it.
3. A smarter vs dumber counterpart. Nothing exists.
4. Kin favouritism vs EDT correlation reasoning. Dictator (no strategy) vs PD (strategic) separates
   them.
5. A within-model thinking-budget ablation.
6. Whether matrix-game prosociality predicts costly helping in agentic settings.
7. Why models help (reading and resampling the CoT). Barely studied.
