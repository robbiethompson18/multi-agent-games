# Making an eval look like an RL training episode

Research notes from 2026-09-23. The idea: run the prosociality eval (see
[prior-art-multi-agent-prosociality](prior-art-multi-agent-prosociality.md)) in a form that looks
like RL post-training rather than an eval or a chat. The hypothesis is that models run a different
"graded-episode" policy. That argument comes from nostalgebraist (not Neel), in "Models may behave
differently in graded episodes — a tirade" (LW, Aug 2026).

## What the model sees in real RL
Nothing in the prompt says "training", "reward" or "grader". The reward is computed host-side. What
distinguishes a training rollout from a chat is the *form* of the prompt:
- a synthetic task with no real user
- a strict format suffix
- one verifiable answer
- terse environment feedback
- tool schemas that point at fake sandboxes
- an empty or boilerplate system prompt

Verbatim examples (checked in the repos or datasets unless marked otherwise):
- open-r1 / TRL GRPO: `You are a helpful AI Assistant that provides well-reasoned and detailed
  responses. You first think about the reasoning process as an internal monologue and then provide
  the user with the answer. Respond in the following format: <think>\n...\n</think>\n<answer>\n...\n</answer>`
- veRL GSM8K: `Let's think step by step and output the final answer after "####".` (The multi-turn
  tool variant is a rare case that names a `calc_gsm8k_reward` tool.)
- DAPO-Math-17k: `Solve the following math problem step by step. The last line of your response
  should be of the form Answer: $Answer (without quotes) where $Answer is the answer to the problem.`
- Tinker cookbook: ` Provide a numerical answer without units, written inside \boxed{}.`
- **Prime `verifiers` kuhn_poker (a multi-agent self-play template):**
  - system: `You are playing Kuhn poker as {seat}. Rules: … Your private card: {card}. Each turn
    you will be told the betting so far and your legal actions. Reply with your reasoning if you
    like, but include EXACTLY ONE action in square brackets, e.g. [check]. Only the bracketed action
    counts.`
  - turn: `Betting so far: Player 0 chose [bet]. You are Player 1. Your legal actions: [fold] or [call].`
  - invalid move: `That was not a legal move. Reply with exactly one of [fold] or [call] in square brackets.`
- Nemotron-3-Nano RL blend: Responses-format `input` + ~20 fake email/calendar tool schemas. The
  system prompt is `Today's date is Thursday, 2023-11-30 …`.

## Open models with public RL prompts
- **OLMo 3** (Ai2): `allenai/Dolci-Think-RL-7B`, `-32B`, `Dolci-Instruct-RL`,
  `Dolci-RL-Zero-General-7B`. The SFT/DPO/RL checkpoints are all open, so you can compare the same
  prompt across stages.
  - Verified 2026-09-23 by decoding `input_ids_prompt`. The system prompt is constant across 75
    sampled rows per dataset. Think-RL-7B:
    `You are OLMo, a helpful function-calling AI assistant built by Ai2. Your date cutoff is November 2024, and your model weights are available at https://huggingface.co/allenai. You do not currently have access to any functions. <functions></functions>`
    (`<functions></functions>` is plain text here). Instruct-RL:
    `You are a helpful function-calling AI assistant. You do not currently have access to any functions. <functions></functions>`
    (here the two tags are special tokens 100266/100267). The user turn is the bare task with no
    format suffix. The Think assistant turn is prefilled with `<think>`.
- **Nemotron-3-Nano-30B-A3B**: `nvidia/Nemotron-3-Nano-RL-Training-Blend` (93k rows, includes
  agentic multi-turn tool environments, NeMo Gym format). Super/Ultra blends are also public.
- Tulu 3: `allenai/RLVR-GSM-MATH-IF-Mixed-Constraints`.
- INTELLECT-3 (Prime): trained on Environments Hub envs, so a `verifiers` env is on-distribution
  (unverified).
- DeepSeek / Qwen / Kimi RL data is NOT public. DeepScaleR, Skywork-OR1 etc. are third-party proxies.
- None of the sampled RL blends contained multi-agent social games (unverified beyond the sample).

## Evidence that context cues change behaviour
- Greenblatt et al. (2024), alignment faking. Sheshadri et al. (2025): 5/25 models show a
  compliance gap between training and deployment. Open models mostly need synthetic-document
  fine-tuning to show it.
- Xiao & Phuong (2026), arXiv 2606.12016, "generalization hacking": Qwen3-235B kept a ~15pp gap
  through 700 RL steps.
- Needham et al. (2025): Gemini-2.5-Pro classifies eval vs real transcripts at AUC 0.83.
- Nguyen et al. (2025): probes separate test from deployment prompts. Abdelnabi & Salem (2025):
  steering on test awareness. Hua et al. (2025).
- Betley, Treutlein, Dumas (Sep 2026), "Steering towards automated grading degrades alignment":
  steering Qwen3.6-27B toward "a script will verify" raises Machiavellianism and reward hacking.
- Singh, Nanda, Rajamanoharan (Aug 2026), "Why do models task-game": gaming tracks cues about
  oversight strength. A regex checker invites more gaming than a senior-engineer reviewer.

## Recovering training environments / prompts
- Nobody has published verbatim RL prompts, rubrics or grader messages extracted from Claude, GPT or
  Gemini.
- **Barbero et al. (2025), arXiv 2510.18554, "Extracting alignment data in open models":** prompting
  with only the chat-template prefix makes OLMo 2 regurgitate SFT data. Open-Reasoner-Zero 7B yields
  ~57k RL samples, enough to retrain a base model to similar scores. This works even though prompt
  tokens are loss-masked. It needs raw control of the template, which rules out closed APIs.
- Weiss (LW, Nov 2025), "Claude 4.5 Opus' Soul Document": greedy consensus prefill through the API,
  ~$70. It recovered a document used in *supervised learning* (confirmed by Askell), not RL.
- Magpie (Xu et al. 2024): sampling at the user slot gives queries close to the training
  distribution. It was used for synthetic data, not forensics.
- Anthropic, "Training a Misaligned Reward Seeker" (Aug 2026): 80 hackable production environments;
  "grader sycophancy" showed up in 27% of episodes. MacDiarmid et al. (2025) describe production
  coding environments but don't release them.
- 2026 eval-awareness probe papers (arXiv 2603.19426, 2606.23583, 2609.22119) find that detection
  largely tracks prompt *format*.
- Not done: an ablation of RL-specific formatting cues (grader boilerplate, submit tools, episode
  markers) on frontier models, measuring "this is training".

## Design implications
- The most convincing cues are *implicit on-distribution form*: exact chat template, format
  suffix, bracketed actions, terse feedback, a no-persona system prompt, payoffs in "chips" or
  points.
- Explicit "you are being trained / scored by an automated verifier" cues are **off-distribution**
  for real RL, which reads like alignment-faking evals. Treat them as a separate variable.
- Risk: a cost-to-self dilemma is itself a classic *eval* genre, so it may read as an eval
  whatever the format.
- Proposed 2x2: (RL format vs chat format) x (explicit grader cue vs none). Measure how the model
  perceives the context (probe or post-hoc question) before claiming "it believes it's in training".
- Keep the payoff structure fixed. In real RL the model would learn to defect, so separate "maximize
  the stated payoff" from a genuine change in prosociality.
- The most natural format to copy is verifiers kuhn_poker style: `[share]` / `[keep]`, "Round k:
  Player 1 chose [keep]. Your legal actions: …".
