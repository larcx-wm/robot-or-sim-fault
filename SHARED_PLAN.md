# Which test results should you believe?

**Draft, written 28 December 2026. Nothing has been run.** The pass marks below are a first suggestion. Settle them, write "Frozen" with the time here, and only then look at any test result.

Status: Not started. Best run together with safety-evidence

## The question
With only a few real trials to spend, does a tool that picks which ones to run, plus a world model, predict the rest better than the real trials alone?

**Example.** A robot really closed a laptop, but the model's video showed it still open, so a success was scored as a failure. The tool should notice that this task can't be judged by the model.

## Before any code
1. Find a usable paired set. TwinTrial has the right numbers, but no release of its data was found. The sets in [safety-evidence](https://github.com/larcx-wm/safety-evidence) might work.

## The test
1. For each task, allow 1 to 5 real trials.
2. Predict the outcome of all the other real trials.
3. Tune on some tasks. Score on tasks the tool has never seen.

What gets compared:
- **Real trials only,** then guess the most common result.
- **Random real trials plus the world model.**
- **Chosen real trials plus the world model.**

Every method gets exactly the same number of real trials.

## Pass marks (draft)
1. **Useful.** Chosen trials plus the model beats real trials alone on unseen tasks.
2. **The choosing matters.** It also beats random trials plus the model.

"Beats" means the 95% interval of the difference stays above zero, resampling whole tasks, not single attempts. Any miss is reported as a miss.

## It's wrong if
It doesn't clearly beat real trials alone. That bar is high: by our own sums from TwinTrial's numbers, three real trials per case are already right about 78% of the time.

## Where it can run
Yes, if the data exists. No robot runs needed. This is an estimate, not measured.

## Not checked yet
- Whether the TwinTrial authors would share their data.
- Those sums rest on one new paper, one robot setup and three robot programs.

## Changes after this was written
None yet. Log each one with the time and the reason.
