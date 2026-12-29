# What was found: Robot or sim fault

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Only in papers.

## Signs anyone wants it
The pain is measured, but I found no buyer asking for it. TwinTrial (https://arxiv.org/abs/2612.26425) reports a world model that ranked policies in the correct order yet got 46% of single verdicts wrong, with almost all errors being real successes shown as failures. RoboWorld (https://arxiv.org/html/2607.01060v4) built the split into its scoring because plain pass/fail scoring was misleading. Wayve (https://wayve.ai/thinking/gaia-4/) says it checks whether simulated runs reproduce real outcomes, which shows an in-house need for trust in the simulator, not for this exact tool.

## Who might pay
My inference: companies that sell testing inside learned worlds (One Robot, Fern) and robot-arm or self-driving teams that approve software in such worlds. This is a small group today, and the sellers may prefer to build it themselves.

## What the second check changed
The status holds, but two things change. First, RoboWorld was overstated as 'same': its 0 to 5 score mixes the two causes. Score 4 covers both a near-success by the robot and a world-model failure during contact, and score 0 covers both plain failure and some world-model failures. Second, the first answer missed SC3-Eval, which has a working check for drifting runs, and Reactor's WorldCal, a free company tool that measures how far a whole world model is from reality but does not judge single failed runs. I lower the promise from 3 to 2. The visible mistakes already have published checks. The invisible ones cannot be settled from the failed run alone: Dual-Frontier proves this for its setting, and TwinTrial found the judge's confidence worse than chance on real successes. TwinTrial also reports that repeated real trials agree with each other only 71% of the time, so even a single real retest does not settle one verdict. Its authors suggest replaying real trials through the world model first, which is the simple alternative.

## Closest matches
- [SC3-Eval](https://arxiv.org/abs/2606.18610) (paper, near): Runs robot policies in a video world model, works out from the generated frames which actions they show, and stops the run when those drift from the actions requested; stopping about 5% of runs improved agreement with real results.
- [Reactor WorldCal](https://www.reactor.inc/blog/world-calibration) (company, near): Free code from a company that hosts world models; it trains a classifier to tell real runs from generated ones and reports how different the whole model is from reality, and it needs tens of thousands of real recordings.
- [WorldEcho / WorldSync (Do Robotic World Models Really Follow Actions?)](https://arxiv.org/abs/2608.24885) (paper, near): Checks whether a robot world model's video really follows the commanded actions, including unusual ones, and finds that models trained on expert demonstrations often do not.
- [WorldTruth](https://arxiv.org/abs/2612.11851) (paper, loose): Tests whether robot world models correctly show failed actions as failures, using 506 failure templates; it grades the world model and does not sort a team's own failed tests.
- [Fern (Ishiki Labs)](https://fern.bot/whitepaper) (company, near): Sells hosted test environments for a customer's robot, built with a learned world model or a physics engine, and claims no gap with reality; the pages opened do not describe a check for whose fault a failure was.
- [Antioch](https://antioch.com/blog/series-a) (company, near): Sells robot simulation where teams inspect failures and use real outcomes to keep the simulator accurate; the page does not say it labels each failure as robot or simulator.
- [RoboWorld](https://arxiv.org/html/2607.01060v4) (paper, same): Runs robot policies inside a video world model and has a vision-language model score each run 0 to 5, with separate scores for 'the world model broke before, during or after contact' and for plain failure, because a yes/no score mixes the two up.
- [TwinTrial (Correlation Is Not Agreement)](https://arxiv.org/html/2612.26425) (paper, same): Pairs 419 real robot trials with imagined ones, fits a trust score to predict which imagined verdicts are right, and finds it catches damaged videos but misses clean-looking runs where a real success is shown as a failure.
- [Dual-Frontier: When Can an Agent Trust Its World Model?](https://arxiv.org/abs/2609.26293) (paper, near): Defines the question 'did the agent's decision rule or its world model cause the loss', proves that watching the failed run alone cannot answer it, and proposes spending extra checks before trusting the world model. Tested on controlled models and software-tool tasks, not robots.
- [Counterfactual Debugging the World Model Transfer Gap (NeurIPS 2026 poster)](https://neurips.cc/virtual/2026/poster/155458) (paper, near): Given a real run that went worse than expected, finds which moments of simulator or world-model error actually caused the drop, instead of just the moments that look different.
- [NVIDIA Cosmos Evaluator](https://github.com/NVIDIA/cosmos-evaluator) (open source, loose): Released checks that score generated video for invented or missing movement, misplaced objects and implausible motion; its hallucination check compares against an original video, and the README does not mention judging a robot's failure.
- [One Robot](https://www.onerobot.io/) (company, near): Trains a world model on a customer's robot data and runs the customer's policy inside it to find where the policy fails; the homepage and jobs page say nothing about checking whether the world model caused the failure.

## Turned out not to match
- RoboWorld: near, not same. Its scoring combines robot near-misses and world-model failures in one score, so it gives partial credit and does not cleanly name the cause.
- NVIDIA Cosmos Evaluator: it grades generated video in general and does not judge robot test failures. The first answer already marked it loose.

## World model companies whose pages mention it
- [MirroS (无限镜元)](https://mirros.ai/blog/building-physical-rsi-beyond-the-known-world) (announced only): Its research plan first asks whether the simulated world can reproduce a robot's failure, blaming the world if it cannot and the robot's skill if it can; this is a plan, not a shown tool.
- [MirroS (无限镜元)](https://mirros.ai/blog/building-physical-rsi-beyond-the-known-world) (announced only): The roadmap separates a gap in the world model (it cannot reproduce the failure) from a gap in the robot's skill (it can be reproduced but not solved) before deciding which to improve.

## LLM companies it came from
Mendral, Provally, Gitar, ArmorCode
