# WebShop same-task comparison (Qwen3.5-9B): pre-registration

**Written and pushed before any of these runs started (2026-11-28).** Results are added below
the line at the end; nothing above it changes after a result is seen.

Purpose: the first comparison of our lesson strategies and SentryStyle (a reimplementation of
Sentry, arXiv 2610.02994, not the authors' code) on the **same** WebShop tasks, and the one
approved 9B re-check of SentryStyle after the trace-length fix. This comparison is
**descriptive**: it is not a reproduction of the paper and its numbers are not comparable to the
paper's.

## Runs

| Setting | Value |
|---|---|
| Machine | the experiment machine (2x RTX 4090), the only machine for every run here |
| Commit | `3727500` (the SentryStyle trace-length fix, alone in its commit), clean tree |
| Model, server | Qwen3.5-9B Q4_K_M, llama.cpp `b12633-9c10c94e1`, `scripts/start-model-server.ps1` defaults (context 65536, 1 slot, all layers on GPU, `--cache-ram 2048`, `--ctx-checkpoints 4`, `--jinja`) |
| Config | `config/default.yaml` + `config/webshop.yaml` + `results/workers/worker-N.yaml` |
| Benchmark | WebShop (commit `64fa2a5`), split `test` (goals 0 to 499), the same 100 seeded tasks as the sanity checks |
| WebShop image | `lab-webshop:64fa2a5` rebuilt with the dashboard's `/reset` change before these runs (official goals unchanged); image id recorded with the results |
| Step budget | `max_steps` 15 (repairs do not count) |
| Protocol | online-from-scratch: memory starts empty in every run |
| Strategies | NoLessons, SentryStyle (reimplementation), PersistentLessons, AgentLesson |
| Repetitions | 0, 1 and 2 (task order per repetition; the same order for every strategy of a repetition) |
| GPU | all strategies of a repetition on one GPU: repetitions 0 and 2 on GPU 0 (worker 0), repetition 1 on GPU 1 (worker 1) |
| Strategy order | shuffled per repetition with `System.Random(7919 + repetition)` in `scripts/rtx4090.ps1`: rep 0 PersistentLessons, AgentLesson, NoLessons, SentryStyle; rep 1 SentryStyle, NoLessons, AgentLesson, PersistentLessons; rep 2 SentryStyle, PersistentLessons, NoLessons, AgentLesson |
| Failures | a run that stops (model server down) is resumed, never restarted; an interrupted task is re-run from the start and its aborted attempt is excluded |

## Sanity re-check (inside repetition 0)

Repetition 0's NoLessons and SentryStyle runs are the approved 9B re-check of SentryStyle,
scored with `scripts/check_webshop_sanity.py` (unchanged) and its fixed criteria: gain >= 0.15,
95% bootstrap CI excludes 0, more purchases. This is the only 9B re-check. A second FAIL is
final: SentryStyle stays out of the AppWorld comparison, but it is still reported here. Recorded
in `webshop-sanity-check.md`, "Second check".

## Primary comparisons

Metric: WebShop reward per task (0 to 1), mean over tasks.

1. PersistentLessons vs NoLessons
2. PersistentLessons vs SentryStyle (reimplementation)
3. AgentLesson vs NoLessons

For each: the mean paired gain and a **task-level paired bootstrap 95% CI pooled over the
repetitions**: each task's reward is averaged over the 3 repetitions per strategy, the per-task
differences are taken, and they are resampled over tasks (`lab.analysis.paired.paired_bootstrap`,
10,000 resamples, seed 0). Also reported: the per-repetition paired gains and their 95%
t-interval over the 3 repetitions (df = 2), next to the bootstrap, never in its place. A gain
whose interval includes 0 is reported as "consistent in direction" at most.

## Secondary metrics (per strategy, mean over runs)

Purchases (tasks that ended with a buy), full successes (reward 1.0), invalid actions, steps per
task, run time. For SentryStyle also: interventions on valid steps, labels, hard and soft
repairs, verification windows finished and cut short, playbook entries, and the number of
observations or windows that were still cut (expected 0).

## What will not be done

No change to any strategy, threshold, test bank, task or criterion after a result is seen; no
re-run for a better result; no pairing with runs from another model, machine or commit.

---

## Results

Recorded 2026-11-28. All 12 runs completed 100/100 tasks on commit `3727500` (clean tree), no
task errors, no aborted attempts. WebShop image `b7c0bfb80eec` for every run (containers
recreated before the first run). Report: `scripts/compare_runs.py --benchmark webshop --model
qwen3.5-9b-q4_k_m --commit 3727500 --min-tasks 100` (the task-level bootstrap in it was added on
2026-11-28 after the AppWorld results were seen, before these runs; it is the pre-registered
primary statistic here).

**What differed from the plan above:** repetition 2 was meant to follow repetition 0 on GPU 0
directly. A launch error (the repetition list was passed as "0 2") ran only repetition 0, so
repetition 2 ran on GPU 0 later, from 21:57 to 22:51, after one 27B WebShop run had used that GPU.
Same commit, model file, build, flags (the 9B server was started fresh), worker overlay, tasks
and seeded order. Strategy orders, as logged: rep 0 PersistentLessons, AgentLesson, NoLessons,
SentryStyle; rep 1 SentryStyle, NoLessons, AgentLesson, PersistentLessons; rep 2 SentryStyle,
PersistentLessons, NoLessons, AgentLesson.

### Mean reward per run

| Strategy | Rep 0 (GPU 0) | Rep 1 (GPU 1) | Rep 2 (GPU 0) | Mean ± SD |
|---|---:|---:|---:|---:|
| NoLessons | 0.473 | 0.431 | 0.405 | 0.436 ± 0.034 |
| AgentLesson | 0.403 | 0.442 | 0.464 | 0.436 ± 0.031 |
| PersistentLessons | 0.474 | 0.406 | 0.462 | 0.447 ± 0.036 |
| SentryStyle (reimplementation) | 0.452 | 0.449 | 0.457 | 0.452 ± 0.004 |

### Primary comparisons

| Comparison | Gain per repetition | Mean gain | 95% bootstrap CI (tasks, pooled over 3 reps) | Tasks better / same / worse | 95% t-interval (reps, df 2) |
|---|---|---:|---|---|---|
| PersistentLessons vs NoLessons | +0.001, −0.025, +0.058 | +0.011 | −0.027 to +0.050 | 24 / 53 / 23 | −0.094 to +0.116 |
| PersistentLessons vs SentryStyle | +0.021, −0.042, +0.006 | −0.005 | −0.049 to +0.041 | 20 / 52 / 28 | −0.087 to +0.077 |
| AgentLesson vs NoLessons | −0.070, +0.011, +0.059 | +0.000 | −0.045 to +0.046 | 18 / 50 / 32 | −0.161 to +0.161 |

Also in the report: SentryStyle vs NoLessons +0.016 (bootstrap −0.028 to +0.063, t −0.074 to
+0.106) and PersistentLessons vs AgentLesson +0.011 (bootstrap −0.035 to +0.057).

**Reading: on WebShop with this model, no strategy differs from another.** Every interval
includes 0 and every mean gain is at most 0.016 in either direction; the differences between
repetitions of one strategy (up to 0.07) are larger than the differences between strategies.

### Secondary metrics (mean per run over the 3 repetitions)

| Strategy | Purchases | Full successes | Invalid actions (steps) | Steps per task | Minutes per run | Tool-call failure rate | Lesson versions generated / admitted per run |
|---|---:|---:|---:|---:|---:|---:|---|
| NoLessons | 54.3 | 34.3 | 44.3 | 10.25 | 4.6 | 4.3% | – |
| AgentLesson | 52.3 | 35.0 | 49.3 | 10.40 | 4.7 | 4.7% | 4.7 / 2.7 |
| PersistentLessons | 53.3 | 36.0 | 37.3 | 10.25 | 4.6 | 3.6% | 3.0 / 0.7 |
| SentryStyle | 52.3 | 38.7 | 79.0 | 10.49 | 33.2 | 5.1% | – |

Invalid actions count steps whose proposed action the environment would not accept; for
SentryStyle they are the steps sent to hard repair. WebShop gives the lesson strategies little
to learn from: about 4% of actions fail (against 44% on AppWorld), so each run generates 2 to 6
lessons and admits 0 to 6 versions; three of the six lesson runs injected nothing.

### SentryStyle (reimplementation) details

| | Rep 0 | Rep 1 | Rep 2 |
|---|---|---|---|
| Interventions on valid steps | 406 / 955 (42.5%) | 380 / 986 (38.5%) | 343 / 970 (35.4%) |
| Failure types | progress 400, grounding 6 | progress 368, grounding 12 | progress 332, grounding 11 |
| Most frequent labels | repetition 395, planning stall 159, over-exploration 71 | repetition 354, planning stall 141, over-exploration 54 | repetition 318, planning stall 138, over-exploration 64 |
| Hard repairs | 86 | 68 | 83 |
| Observations, actions or windows still cut | 0 | 0 | 0 |
| Verification windows finished / cut short | 97 / 309 | 90 / 290 | 78 / 265 |
| Playbook entries | 40 | 70 | 88 |
| Minutes per task | 0.33 | 0.35 | 0.31 |

Repetition 0's NoLessons/SentryStyle pair is the 9B re-check: FAIL, final
(`webshop-sanity-check.md`, "Second check"). SentryStyle is a reimplementation of Sentry (arXiv
2610.02994); none of these numbers is comparable to the paper's.
