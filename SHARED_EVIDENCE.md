# What was found: Which test results should you believe?

From the sweep on 28 December 2026. AI agents did the searching and judging, and nobody was interviewed. Only a few of these sources were reopened by hand, so check one before you quote it.

**Verdict:** Research question, not a business, 2 out of 5. How sure: medium.

## The version worth testing
Drop the promise to say which single verdict is right. Study a small check instead: replay a team's existing real robot trials through its world model, report task by task how often and in which direction the model is wrong, then choose the few extra real trials that best show whether the model can be used for that task at all.

## Closest company or paper
The closest paper is TwinTrial (16 December 2026, https://arxiv.org/html/2612.26425). It pairs 419 real trials with imagined ones, tests a trust score for each verdict, and already recommends replaying real trials to check a world model first. It does not choose which real trials to run next. The closest company is One Robot (YC Winter 2026, https://www.ycombinator.com/companies/one-robot/jobs/LDM2P6d-founding-machine-learning-eval-layer). It sells world models for robot testing and is hiring someone to 'build confidence layers'. I read the whole advert: the role is about models that classify and verify robot behaviour. It does not mention checking the world model's own mistakes, so the gap is not shown to be closed.

## Who might pay
No confirmed buyer. The most plausible is a robot company that uses a world model built by someone else. Only one such customer turned up, Fern's unnamed one, and it settled the question with 2,000 paired real-robot episodes in a week. World-model sellers such as Fern or One Robot might want outside proof of their claims, but none was found asking for it. 1X measures this itself. Runway's head of robotics is quoted as a user of Positronic's paid outside robot testing, which is a different product.

## Biggest risk
A handful of ordinary real trials does the job better. In TwinTrial's data, 3 real trials per robot program and task, then guessing the majority result, would be right about 78% of the time (my recalculation from the paper's counts). The world models were right 39-61% of the time when replaying real motion. At Positronic's list price of $12 per two-minute real episode, those 63 trials cost about $760.

## The judge's reasons
The problem is real and measured, but the product as first described does not hold up.

**What is real**
- In TwinTrial, world models matched the real result only 47.5-52.3% of the time when the robot program acted inside the imagined world. Repeated real trials matched each other 71.4% of the time.
- SC3-Eval, a stronger system, still matched the type of real outcome in only 56% of cases on average.

**Why it is not worth testing as a business**
- **The simple fix wins on the only direct evidence.** I re-did the second skeptic's sums from TwinTrial's tables and they hold. Always guessing 'success' is right 66% of the time, and 3 real trials per case gives about 78%. The world model's verdicts are so weakly tied to reality (correlation about 0.09 to 0.19) that mixing them in would save at most about 1-4% of real trials.
- **Trust scores barely work.** Keeping the 70% most valid runs raised agreement from 52.3% to 55.8%. The combined score reached 0.62 on unseen tasks for one model and 0.48 for another, where 0.5 is chance.
- **No buyer was found.** Those with the problem check it themselves or pay for real-robot tests. Runway says ranking is what matters most in practice when choosing robot programs, and TwinTrial's model ranked its three programs correctly despite the wrong verdicts.

**Where I disagree with the skeptics**
- The first treated One Robot's advert as a company building the main part of this idea. The advert reads more like work on the model that scores the videos. It is a warning sign, not proof the idea is taken.
- The third said suppliers are already building this as a feature. The same advert is the main support for that, so it is weaker than stated.

**Why I did not drop it**
- The main evidence is one new preprint, with one robot setup and three robot programs. A better world model could change the picture.
- Choosing real trials wisely is published without world models (20-40% fewer trials). Mixing real and simulated trials is published with ordinary physics simulators (20-25% fewer). I found no paper that does both with a learned world model, though I ran only three searches.

**Not checked**
- No buyer interviews and no patent search.
- I did not open every source the skeptics used. The wider list of companies rests on their work and round 2.

## The three attacks
### It isn't new: wounds it

Every part of the idea has already been published, and a funded company is hiring to build the main part. I found nobody who does or sells the whole thing, so this wounds the idea but does not kill it.

1) A COMPANY IS BUILDING THE TRUST LAYER.
- One Robot (Y Combinator Winter 2026; says it is backed by Accel) trains world models on customers' robot data and runs their policies inside them.
- Its 'Founding Machine Learning - Eval Layer' job advert says the hire will own modelling work 'that makes the eval trustworthy' and will 'Build confidence layers: Convert model outputs into trustworthy signals the customer can act on.' It also plans a data engine that improves with each customer's deployments and corrections.
- Round 2 recorded that One Robot's homepage and jobs page say nothing about checking the world model. That holds for those two pages, but this advert on the YC site changes the picture.
- Limit: this is a hiring plan, not a shown product. The advert does not say the confidence signal separates world-model error from robot error. It may only cover the judge model that scores the videos.

2) SPLITTING 'ROBOT'S FAULT' FROM 'SIMULATED WORLD'S FAULT' IS PUBLISHED, WITH PUBLIC CODE IN ONE CASE.
- WM-Cov (July 2026, driving) is an evaluation layer meant to work with any world model or simulator. It labels each run as a valid driving failure, a duplicate, a run that did not follow the request, or an artifact of the generator or simulator, and it works within a test budget. A public code package exists.
- Limit: the labels come from rules plus an author check, not from real vehicle runs. Its largest failure pool comes from a conventional traffic simulator.
- 'Beyond Simulation' (August 2025, driving) defines a 'simulation confusion rate' and a 'policy confusion rate' to show whether poor performance in a scenario came from the world model or the driving policy.
- RoboWorld (July 2026, robot arms) gives world-model breakdowns their own scores, separate from plain failure.

3) 'WHICH VERDICTS TO BELIEVE' IS THE EXACT QUESTION OF TWINTRIAL (16 December 2026).
- It pairs 419 real trials with imagined ones and fits a trust score for each verdict. It also recommends first auditing a world model by replaying real trials from the target setup.

4) 'WINS ONLY BY EXPLOITING THE MODEL' IS HANDLED IN TRAINING.
- Odyssey's PROWL-2 compares imagined runs with recorded real ones and keeps the badly wrong ones out of policy training.
- 'Policy-Aware Simulator Learning' (May 2026) trains an opposing policy to find where the learned simulator is most wrong.

5) 'AS FEW REAL RUNS AS POSSIBLE' IS AN ACTIVE LINE OF STATISTICS WORK.
- SureSim (October 2025) reports saving 20-25% of hardware trials, and names video world models and choosing the most useful real trials as next steps.
- Sim2Val (CoRL 2025) and two 2026 'betting' papers address the same need.
- Limit: these estimate average success rates, not single verdicts, and SureSim's tests used a physics simulator.

6) BETTER-FUNDED PLAYERS ARE CLOSE.
- XDOF (Series B, a16z portfolio) advertised on 17 November 2026 for someone to measure 'how well simulation results predict real-world performance' and improve it, with partner-facing reports. The advert names ordinary simulators, not learned worlds.
- Runway says closing the gap on absolute calibration is 'an active area of work'.

WHY IT IS NOT DEAD: the hardest part is unsolved. TwinTrial's combined trust score did little better than chance on unseen tasks, at 0.29 to 0.62 where 0.5 is chance. It misses clean-looking runs where a real success is shown as a failure.

A WARNING FOR THE IDEA: repeated real trials agreed with each other only 71% of the time, so no tool can promise a correct verdict on every single run.

### A simpler fix works: wounds it

The plain fix is to run a few real trials per task, stop early with a sequential test, and use a scanned-scene physics simulator for bulk ranking. On the published numbers this beats trying to rescue single verdicts from a learned world model.

1. SINGLE VERDICTS ARE WORSE THAN A ONE-LINE RULE. TwinTrial (419 paired real trials, three policies, seven tasks) reports 39-61% agreement with real outcomes when replaying the real motion. It reports 47.5-52.3% when the policy acts inside the world model.
- The robot really succeeded in 278 of 419 trials (66%), or 247 of 419 (59%) under the 30-second rule used for the second setting. My arithmetic: always guessing 'success' therefore beats every world model tested in both settings.
- Also my arithmetic, from the paper's per-task counts: take 3 random real trials per policy-task pair (63 in total) and guess the majority for the rest. Expected accuracy is about 78%. One real trial per pair gives about 74%. These use the 'success at any time' label, so compare them with the 39-61% figure.

2. THE TRUST SCORE ITSELF HAS BEEN TRIED AND MOSTLY FAILED. In the same paper, keeping only the more trusted half of closed-loop runs raised agreement to at most 58.6%. A fitted trust score tested on unseen tasks predicted correct verdicts with AUROC 0.62 at best (0.5 is chance), and below chance for several models. The scoring model was most confident on the clean-looking wrong failures. A signal that worked for one world model misled on another. The authors list three further signals they did not test.

3. IT IS NOT ONLY ONE WEAK MODEL. SC3-Eval, a stronger evaluator with 0.98 correlation on familiar tasks, matched the real outcome category in only 56% of closed-loop cases on average, and 53% for real successes. Its built-in rule, a fixed threshold that stops about 5% of runs, moved correlation from 0.956 to 0.984 on familiar tasks and from 0.853 to 0.870 on a new one. That cheap check already ships inside the evaluator.

4. SINGLE REAL OUTCOMES ARE NOISY TOO. Repeating the same real trial agreed with itself only 71% of the time (95% interval 56-87%). A tool that certifies one verdict is aiming at a moving target; success rates are the sensible unit.

5. FEW REAL SAVINGS FROM MIXING IN THE WORLD MODEL. The standard way to combine a cheap simulator with a few real trials cuts the real trials needed by at most the squared correlation between the two (Sim2Val). TwinTrial's closed-loop error rates imply a correlation of about 0.09-0.19, so at most roughly 1-4% fewer real trials (my calculation from yes/no verdicts; a soft score might do somewhat better). SureSim got over 20-25% with an ordinary physics simulator. Sequential testing with partial-credit scoring needs no simulator and saved up to 50% on hardware (up to 70% in simulation).

6. BLAMING ROBOT OR WORLD. WorldFailBench found seven world models misjudged how often each failure type occurs by 16-34 percentage points, against 6 points when the reference simulator was simply rerun. They hardly preserved where policies fail (correlation -0.12 to 0.10, against 0.90 for the rerun). Dual-Frontier proves that watching the failed run alone cannot settle whose fault it was. The plain answer is to rerun that start on the real robot, which also settles the verdict.

7. EXPLOITING THE MODEL'S MISTAKES. Teams already handle this with training habits and a real side-by-side test. WoVR uses shorter imagined runs from key moments and refreshes the world model; Franka success rose from 51.1% to 80.0%, against 64.5% for the method without those guards. Fern's customer settled the question with 2,000 paired real episodes on two robots in one week.

8. BULK RANKING HAS AN ORDINARY ALTERNATIVE. PolaRiS scans a scene with under 20 minutes of human work and runs normal physics. It averaged 0.9 correlation with reality and beat the Ctrl-World video model head to head. AutoEval cut human time for real tests by over 99%, with about 850 episodes in 24 hours.

WHY NOT 'KILLS IT'. Newer world models match or slightly beat PolaRiS on policy ranking by their makers' own reports (RoboWorld 0.989, Runway 0.986 on the shared subset). PolaRiS needs a scan per scene plus extra training of the policy on simulated data. I found no published single-trial agreement figure for a physics simulator, so I cannot say physics is better at individual verdicts. The key single-verdict evidence comes mainly from one lab's setup with three policies.

### Nobody would pay: wounds it

Short version: as a standalone product this has almost nobody to sell to. The few teams with the problem check it themselves, the suppliers are building it as a feature, and running the real robot is cheap enough to cap the price. I did not mark it 'kills_it' because my searches show no visible buyer, which is not proof that none exists, and because one supplier is spending salary money on exactly this function.

1. WHO WOULD BUY, AND HOW MANY.
- The buyer must already run robot software inside a learned world model and act on the results.
- From pages opened by me or in round 2, I can name about a dozen: 1X, Google DeepMind's Gemini Robotics team, Runway, Wayve, Waabi (its simulator may not count as a pure world model), GigaAI, AgiBot, Odyssey, World Labs/SceniX, One Robot, Fern, and one unnamed Fern customer. This is my own count, not a market figure.
- Nearly all of them make the world model themselves. The natural customer, a robot company using someone else's world model, appears only once: Fern's unnamed customer.

2. THEY ALREADY DO IT THEMSELVES.
- 1X measures how often its world model's single pass/fail calls match reality. One task scored 63%, rising to 71% with more data.
- Wayve checks whether simulated runs reproduce real outcomes, at three levels.
- Waabi compares simulated drives with identical real ones and published its own 99.7% realism score.

3. THE SUPPLIER IS BUILDING IT AS A FEATURE.
- One Robot (two people, YC Winter 2026) advertises a $150K-$275K founding job. The duties include making its evaluation trustworthy and building 'confidence layers' that turn model outputs into signals customers can act on.
- That is this idea, bundled into the simulator the customer already buys.

4. THE MAIN DECISION OFTEN DOES NOT NEED IT.
- Teams mostly ask which version is better. 1X calculates that a world model right only 70% of the time still picks the better of two policies 90% of the time when their true gap is 15 points.
- TwinTrial, the idea's own best evidence, ranked its three policies in the right order despite 46% wrong verdicts.
- Repeated real trials agreed with each other only 71% of the time, so a single verdict is weak evidence even on real hardware.
- Against my side: TwinTrial's ranking got much worse at the level of individual tasks (0.61 instead of 1.0), so per-task decisions still suffer.

5. REALITY IS CHEAP ENOUGH TO CAP THE PRICE.
- Positronic sells real-robot episodes at $12 each (two minutes), pay as you go, on the same type of Franka arm setup TwinTrial used.
- At that price, TwinTrial's 419 real trials would cost about $5,000 (my arithmetic).
- SureSim, a published method for mixing simulated and real trials, saves a little over 20-25% of hardware effort. That is roughly $1,000-$1,300 on a test of that size.
- The cap is looser for a custom robot, a home setting or dangerous tests. 1X says fully evaluating every checkpoint is prohibitively expensive.

6. THE MOST TELLING CUSTOMER BOUGHT REAL-ROBOT TESTING.
- Runway's Andy Chen is first-listed author of the post claiming 0.95 agreement between Runway's world model and reality. He is now quoted on Positronic's homepage as a user of its outside evaluation while training.
- Fern's customer also insisted on real robots: 2,000 paired episodes.

7. THE PRODUCT BARELY WORKS YET.
- In TwinTrial's realistic setting, discarding the 30% least valid runs raised agreement only from 52.3% to 55.8%.
- A trust signal that worked for one world model did not carry over to another, so each customer and model needs fresh real trials. That makes it a labour-heavy service, not software.

8. NEIGHBOURS.
- Free pieces exist: Reactor's WorldCal code, WorldOracle's scoring service, and a published five-level checklist for accrediting world models.
- Patronus AI, which began in LLM evaluation, raised $50M in June 2026 for simulated training worlds and named AI labs' internal evaluation teams as its biggest competitors. That is a shift in emphasis, not a failure.
- SceniX, a robot simulation company, was bought by World Labs in July 2026.
- I found no company that tried to sell this exact check and closed.


## Sources
- https://arxiv.org/html/2612.26425: TwinTrial: 419 paired real trials. Agreement with reality is 39-61% on replay and 47.5-52.3% when the robot program acts inside the model, against 71.4% between repeated real trials. Trust scores give small gains and must be checked for each world model. Its per-task success counts let me confirm the 66% and 78% baselines. It lists three further trust signals it did not test.
- https://www.ycombinator.com/companies/one-robot/jobs/LDM2P6d-founding-machine-learning-eval-layer: One Robot is hiring to train models that classify and verify robot behaviour and to 'build confidence layers' for customers. It does not mention telling world-model mistakes from robot mistakes. Team size is 2; pay is $150K-$275K; no date is shown.
- https://www.onerobot.io/: One Robot's homepage sells world models trained on a customer's data to find where robot programs fail. It says nothing about checking whether the world model itself is wrong.
- https://arxiv.org/html/2606.18610: SC3-Eval: a stronger world-model evaluator with 0.929 correlation at the level of whole robot programs, but only 56% average match on the type of outcome. A simple cut-off that stops drifting runs is already built in.
- https://positronic.ro/pricing: A two-minute real-robot episode costs $12 on a Franka or two-arm robot, pay as you go. This limits what a trust tool could charge for common robot setups.
- https://positronic.ro: Runway's head of robotics, Andy Chen, is quoted using Positronic's outside evaluation while training. Buyers do pay for outside robot testing, but not for a check on world-model verdicts.
- https://runway.com/research/accelerating-robot-policy-evaluation: Runway (February 2026) reports 0.95 correlation over eight robot programs. It says ranking matters most in practice and that matching absolute success rates is still being worked on.
- https://fern.bot/case-studies/rl-in-the-world-model: The one clear customer using someone else's world model wanted proof on real robots and got it from 2,000 paired, human-rated episodes on two robots over a week.
- https://www.1x.tech/discover/redwood-ai-world-model: 1X checks its own world model against real runs and says a 70%-accurate model still picks the better of two robot programs 90% of the time when the true gap is 15%.
- https://www.1x.tech/1x-world-model.pdf: 1X measured its own agreement with reality at 63.06%, rising to 71.17% with more data. It says fully testing every model on real robots is prohibitively expensive, which supports the wider need.
- https://arxiv.org/abs/2510.04354: SureSim (abstract read): combines a few paired real trials with many physics-simulator runs and saves over 20-25% of hardware effort. It estimates average success, not single verdicts.
- https://arxiv.org/html/2506.20553v2: Sim2Val: the saving in real trials is limited by the squared correlation between simulated and real results. I used this to confirm the 1-4% ceiling for TwinTrial's models.
- https://arxiv.org/abs/2607.14439: A July 2026 paper (abstract read) that picks the most informative real robot trials and typically saves at least 20-40% over random testing across 2,331 real evaluations. The abstract mentions no world model.
- https://arxiv.org/abs/2612.16633: Positronic's PhAIL paper (abstract read): a scheduler picks the next most informative real run, over 3,800 real trials. A neighbour that already sells testing has part of the trial-picking method.
- https://arxiv.org/abs/2609.26293: Dual-Frontier (abstract read): proves that watching a failed run alone cannot settle whether the agent or its world model was at fault, so extra checks are needed.
- https://arxiv.org/abs/2608.00298: WM-Cov (abstract read): for driving tests, separates valid failures from duplicates, partial runs and simulator artifacts under a test budget. The sorting idea is published for driving.
- https://www.onerobot.io/jobs: The company's own jobs page repeats the general evaluation-platform pitch but does not mention confidence layers, which explains why round 2 missed it.
- https://discourse.openrobotics.org/t/founding-machine-learning-world-models-at-one-robot-io-sf-ca/59929: A related One Robot job posted 18 November 2026, showing the company was still hiring and describing itself as building the evaluation layer, with real customer data and real failures.
- https://github.com/cuijianxun/wm-cov: The public code package for WM-Cov exists; its README was read. It contains analysis and selection scripts plus derived data tables, not a finished product.
- https://arxiv.org/html/2508.01922v1: Beyond Simulation (August 2025): defines simulation confusion and policy confusion rates and says they help show whether poor performance in a scenario is due to the world model or the driving policy. It covers traffic movement models, not robot video.
- https://arxiv.org/html/2607.01060v4: RoboWorld (July 2026): its 0-5 scoring gives separate scores to world-model failure before, on or during contact, and to plain failure.
- https://odyssey.ml/introducing-prowl-2: Odyssey's PROWL-2 compares imagined runs with recorded real ones, keeps badly wrong runs out of policy training and sends them for world-model repair. Shown on StarCraft and simulated four-legged robots, not real robots.
- https://arxiv.org/abs/2605.29032: Policy-Aware Simulator Learning (May 2026): trains an opposing policy to find where a learned simulator is most wrong and picks new data there. It names the problem of policies exploiting model errors. Tested on continuous control tasks.
- https://arxiv.org/html/2510.04354v1: SureSim (October 2025): combines a few paired real trials with many simulated ones to bound real performance, using physics simulation. It names video world models and choosing the most useful real trials as future directions.
- https://suresim-robot-eval.github.io: The SureSim project page reports saving 20-25% of hardware evaluations, and says that when real and simulated results match poorly, real-only testing gives the tightest bounds.
- https://arxiv.org/abs/2506.20553: Sim2Val (CoRL 2025): uses paired simulated and real results to cut the number of real trials needed for a confident average, shown for driving and four-legged robots.
- https://arxiv.org/abs/2604.24018: Betting for Sim-to-Real Performance Evaluation (April 2026): another method for estimating real performance when real trials are scarce.
- https://arxiv.org/abs/2608.21572: Betting for Sim-to-Real Performance Certificates (August 2026): shifts trust among many simulators as real outcomes arrive and tightens the guaranteed range on average performance. It does not judge single verdicts.
- https://jobs.a16z.com/jobs/xdofai/eb508f6e-26fe-40f4-8fd8-1fc429d6eef1--member-of-technical-staff-evaluations: XDOF (Series B, a16z portfolio) advert dated 17 November 2026: measure how well simulation results predict real performance, improve that match, analyse failures and report to partners. It names MuJoCo and Isaac Sim, not learned world models.
- https://neurips.cc/virtual/2026/poster/155458: Counterfactual Debugging (NeurIPS 2026): given a real run that did worse than expected, finds which world-model errors caused the drop. It covers part of the fault question, starting from a real run.
- https://raw.githubusercontent.com/isaac-sim/IsaacLab-Arena/main/README.md: NVIDIA's open robot-evaluation framework asks for contributions of 'sim-to-real validated evaluation methods'. In the parts read, I found no per-verdict trust check and no split between world-model and robot fault, so it does not support a claim that NVIDIA will ship this within a year.
- https://arxiv.org/html/2610.33565: WorldFailBench: seven world models misestimate failure-type frequencies by 15.9-33.5 points (6.1 for rerunning the reference). Failure-stage correlation is -0.123 to 0.095, against 0.903 for the rerun. Good success-rate agreement does not carry over to diagnosing failures. The main results use a simulator as the reference, with a smaller real G1 robot section.
- https://arxiv.org/html/2512.16881v2: PolaRiS: a scanned scene plus ordinary physics gives average correlation 0.9 with real results (worst scene 0.81) and 0.98 with RoboArena. It beats the Ctrl-World video model, which mis-ranked policies because of hallucinated contact. Under 20 minutes of human effort per scene, but it needs extra training of policies on simulated data.
- https://arxiv.org/html/2603.13616v1: N-SCORE: early-stopping comparison of robot policies using partial-credit scores. Reports savings of up to 50% on hardware and 70% in simulation, checked on over 4,500 hardware runs, with no world model needed.
- https://arxiv.org/html/2503.10966v4: STEP: an early-stopping test for comparing two robot policies; needs up to 32% fewer trials than earlier sequential methods.
- https://arxiv.org/html/2503.24278v2: AutoEval: automated real-robot testing with learned resets and a learned success checker. About 850 episodes in 24 hours with 3 human interventions, over 99% less human time, and closer to human-run results than earlier simulators. Motors needed cooling breaks, and it was shown on a few table-top scenes.
- https://arxiv.org/html/2602.13977: WoVR: limits exploitation of world-model errors during training through shorter imagined runs from key moments and refreshing the world model. Real Franka success rose from 51.1% to 80.0%, against 64.5% for the earlier method.
- https://neurips.cc/virtual/2026/166141: HALT (workshop abstract): a wrapper for any world model that reports how many steps ahead it can be trusted, with a statistical guarantee. The abstract names five environments and no real robots. A published method already near the trust part of the idea.
- https://neurips.cc/virtual/2026/159503: Workshop abstract with a negative result: a pre-registered trust signal for imagined runs flagged bad plans precisely, but acting on it gave no detectable benefit. Tested in small grid worlds only.
- https://runwayml.com/research/accelerating-robot-policy-evaluation: Evidence against my side: Runway says its world model reaches 0.95 correlation over eight policies and 0.986 on the subset shared with PolaRiS, slightly above PolaRiS's 0.98. Self-reported by the vendor.
- https://arxiv.org/abs/2511.04665: Abstract only: scanned-scene physics simulation also correlates strongly with real results on soft objects (plush toys, rope), which weakens the claim that only learned world models can handle them.
- https://wayve.ai/thinking/gaia-4/: Wayve measures its own simulator on outcome, closed-loop and component agreement with real driving, so the check is done in-house.
- https://waabi.ai/simulator-realism-the-new-safety-standard-for-the-av-industry/: Waabi compares simulated drives with identical real ones and reports its own 99.7% realism score. It also says the industry has largely neglected measuring simulator realism, which is a small point in the idea's favour.
- https://www.ycombinator.com/companies/ishiki-labs: Fern lists two staff and says customers have run over 900,000 simulated rollouts, so some paid or trial use of learned simulators exists. No customer count or price is given.
- https://antioch.com/blog/series-a: Antioch raised $32M (total $40.5M) for robot simulation that uses real outcomes to keep the simulator accurate. It says fully learned world models do not yet have the data to work reliably across most real systems, which suggests few such users today.
- https://www.reactor.inc/blog/world-calibration: Reactor gives away code that measures how different a world model's runs are from real ones. It does not judge single verdicts.
- https://arxiv.org/abs/2607.07196: A July 2026 workshop paper proposes a five-level checklist for accrediting a world model before its verdicts count as safety evidence, starting with driving. It supports the narrower version, but it is a paper and not a paying buyer.
- https://arxiv.org/abs/2512.10675: Google's Gemini Robotics team evaluates its own robot policies inside its own Veo-based world model, another likely buyer that builds in-house.
- https://siliconangle.com/2026/06/25/patronus-ai-grabs-50m-funding-stress-test-ai-agents-simulated-environments: Patronus AI, the closest LLM comparison, raised $50M for simulated environments. Its chief executive says its biggest competitors are AI labs' internal model evaluation teams.
- https://dealroom.co/news/140205-fei-fei-lis-world-labs-buys-scenix-to-push-into-robotics/: World Labs bought the robot simulation company SceniX in July 2026 on undisclosed terms, moving a neighbouring supplier inside a world-model maker.
- https://www.ycombinator.com/companies/robocurve: Robocurve (YC Summer 2026) says labs evaluate in-house. It sells or builds real-world robot tests, not checks of world-model verdicts.
- https://www.ycombinator.com/companies/instance: Instance / Most Robotic (YC Summer 2026) launched a tool that judges success from robot video, tested on 10,000+ human-labelled episodes. It targets the pain teams describe today, which is watching and resetting real robots.
- https://jobs.generalcatalyst.com/companies/luma-ai/jobs/88000539-simulation-researcher-engineer: A Luma AI job (posted July 2026, now closed) to build the test harness showing whether its world model is good enough to train robots on. World-model makers hire for this rather than buy it.
