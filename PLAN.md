# Robot or sim fault

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
When a robot fails a test inside a learned world, work out whether the robot or the simulated world was wrong.

**Shared test.** Four ideas are the same underlying problem, so there is already a joint plan in [SHARED_PLAN.md](SHARED_PLAN.md).

## Has anyone done it?
Only in papers. Still only papers: researchers from NVIDIA and Physical Intelligence stop imagined robot runs when the world model drifts, and RoboWorld marks visible world-model breakdowns, but nobody was found selling a tool that says whether the robot or the learned world caused a failure.

## What is still missing
A way to catch clean, convincing runs where the world model is wrong, using few real trials, and proof that a team would pay for it. I could not confirm the driving patent mentioned in the first answer. Two patent searches did not find it; the Zoox patent I opened (US12228419B2) tests whether a vehicle notices injected map faults, which is a different job. Company pages may leave out internal checks.

## The simplest thing people would do instead
First replay real recorded trials through the world model to see how often it agrees with reality, average many runs to rank policies, and repeat the few important failures on the real robot or in an ordinary physics simulator.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
