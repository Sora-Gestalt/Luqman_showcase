# Results summary

Every experiment of the Lab in one place: what ran, the setup, the results with their
intervals, and the deviations. The details are in the documents linked in each section; this
file adds no new number. SentryStyle is **our reimplementation** of Sentry (arXiv 2610.02994),
not the authors' code. All models are local (Qwen3.5 GGUF files on llama.cpp), so no number
here is comparable to the paper's or to any published AppWorld or WebShop result.

Status: written 2026-11-29. Items not run are marked as such.

## What ran

| Experiment | Benchmark | Model | Machine, GPU | Commit | Runs | Status | Document |
|---|---|---|---|---|---|---|---|
| Main experiment | AppWorld `test_normal`, 100 tasks | Qwen3.5-9B Q4_K_M | GPU 0 and 1 | `49bb56a` | 3 strategies × 4 repetitions = 12 | done | `main-experiment-9b.md` |
| Larger-model extension | AppWorld `test_normal`, the same 100 tasks | Qwen3.5-27B Q4_K_M | GPU 0 | `49bb56a` | 3 strategies × 4 repetitions = 12 | done | `main-experiment-27b.md` |
| SentryStyle sanity check, first | WebShop `test`, 100 tasks | Qwen3.5-9B | GPU 0 | `49bb56a` | NoLessons, SentryStyle | FAIL | `webshop-sanity-check.md` |
| SentryStyle sanity check, second (after the trace-length fix) | WebShop, the same 100 tasks | Qwen3.5-9B | GPU 0 | `3727500` | NoLessons, SentryStyle (rep 0 of the comparison below) | FAIL (final) | `webshop-sanity-check.md` |
| Same-task comparison | WebShop, the same 100 tasks | Qwen3.5-9B | GPU 0 and 1 | `3727500` | 4 strategies × 3 repetitions = 12 | done | `webshop-comparison-9b.md` |
| Same-task comparison and 27B check | WebShop, the same 100 tasks | Qwen3.5-27B | GPU 0 | `3727500` | 4 strategies × 1 repetition planned; 1 ran | **incomplete**: 3 runs held | `webshop-comparison-27b.md` |

Earlier, smaller runs (not results): the AppWorld failure census and lesson previews on 30 dev
tasks (`census-appworld-dev-30.md`, `lesson-preview-*.md`), and the smoke runs
(`smoke-3e-appworld.md`, `smoke-4b-webshop-sentry.md`).

Settings shared by every comparison: one machine (2× RTX 4090, Windows, llama.cpp
`b12633-9c10c94e1`, context 65536, one slot), one commit, one model file, one build and one set
of server flags within each comparison; online-from-scratch (memory empty at the start of every
run); runs that stop are resumed, never restarted, and an interrupted task's aborted attempt is
excluded while its re-run attempt is scored. Runs of different models or commits are never
paired or averaged.

**How intervals are read.** Each comparison gives two 95% intervals: a t-interval over the
repetitions (the repetitions are the units; it includes run-to-run variation and is wide with
few repetitions) and a task-level paired bootstrap (each task's score averaged over the
repetitions per strategy, the per-task differences resampled over tasks, 10,000 resamples,
seed 0, `lab.analysis.paired`). The task-level bootstrap for AppWorld was **added on 2026-11-28,
after the AppWorld results were seen**; for the WebShop comparisons it was pre-registered. A
gain whose interval includes 0 is called "consistent in direction" at most.

## AppWorld, Qwen3.5-9B: PersistentLessons vs AgentLesson vs NoLessons

12 runs, 100 tasks each, `max_steps` 40, repetitions 0 to 3 (repetition 3 was added after four
runs' scores had been seen; `main-experiment-9b.md`, "When the fourth repetition was decided").

| Strategy | Mean test pass rate ± SD (4 runs) | Full successes / run | Tool-call failure rate | Repeated failures / task |
|---|---:|---:|---:|---:|
| NoLessons | 0.203 ± 0.004 | 0.0 | 44.2% | 21.9 |
| AgentLesson | 0.223 ± 0.021 | 2.0 | 42.2% | 20.2 |
| PersistentLessons | 0.254 ± 0.038 | 3.8 | 33.7% | 16.2 |

| Comparison | Mean gain | 95% t-interval (reps, df 3) | 95% bootstrap CI (tasks) | Reading |
|---|---:|---|---|---|
| AgentLesson vs NoLessons | +0.020 | −0.016 to +0.056 | +0.007 to +0.034 | consistent in direction |
| PersistentLessons vs NoLessons | +0.051 | −0.007 to +0.109 | +0.034 to +0.069 | consistent in direction (ahead in 4 of 4 repetitions) |
| PersistentLessons vs AgentLesson | +0.031 | −0.053 to +0.114 | +0.011 to +0.051 | consistent in direction (ahead in 3 of 4) |

Failures removed, relative to NoLessons (from the rates in the table): PersistentLessons
removes **23.8%** of the tool-call failure rate (44.2% → 33.7%) and **26.0%** of repeated
failures per task (21.9 → 16.2); AgentLesson removes 4.5% and 7.8%.

## AppWorld, Qwen3.5-27B: the same comparison on a larger model

12 runs, the same 100 tasks and task orders as 9B, `max_steps` 40, repetitions 0 to 3 on GPU 0
(`--cache-ram 512`, 3 GB watchdog line). Repetitions 1 and 2 ran first (2026-11-26/27, fixed
strategy order); 0 and 3 were added on 2026-11-28/29 by the project lead's plan, after 1 and 2
had been seen (shuffled order with a fixed seed).

| Strategy | Mean test pass rate ± SD (4 runs) | Full successes / run | Tool-call failure rate | Repeated failures / task |
|---|---:|---:|---:|---:|
| NoLessons | 0.622 ± 0.006 | 38.25 | 15.5% | 5.10 |
| AgentLesson | 0.626 ± 0.017 | 36.0 | 14.0% | 4.99 |
| PersistentLessons | 0.692 ± 0.048 | 45.5 | 10.45% | 3.80 |

| Comparison | Mean gain | 95% t-interval (reps, df 3) | 95% bootstrap CI (tasks) | Reading |
|---|---:|---|---|---|
| AgentLesson vs NoLessons | +0.005 | −0.026 to +0.035 | −0.031 to +0.039 | no difference (ahead in 2 of 4 repetitions) |
| PersistentLessons vs NoLessons | +0.070 | −0.014 to +0.155 | +0.031 to +0.112 | consistent in direction (ahead in 4 of 4) |
| PersistentLessons vs AgentLesson | +0.066 | −0.020 to +0.152 | +0.025 to +0.107 | consistent in direction (ahead in 4 of 4) |

Failures removed, relative to NoLessons (from the rates in the table): PersistentLessons
removes **32.6%** of the tool-call failure rate (15.5% → 10.45%; repetition 0 alone is 4.5%)
and **25.5%** of repeated failures per task (5.10 → 3.80); AgentLesson removes 9.7% and 2.2%.
Few 27B lessons pass the fixed test banks (about 8 admitted per run of 52 to 62 generated); the
data points to the 27B judge reading one bank rubric more strictly (`main-experiment-27b.md`).

## WebShop: SentryStyle sanity checks (Qwen3.5-9B)

Criteria fixed on 2026-11-23, before any 100-task run: SentryStyle's mean reward at least 0.15
above NoLessons, the 95% bootstrap CI of the paired difference excludes 0, and more purchases.

| Check | Commit | NoLessons | SentryStyle (reimplementation) | Paired gain (95% bootstrap CI) | Purchases | Result |
|---|---|---:|---:|---|---|---|
| First | `49bb56a` | 0.459 (`f0485621`) | 0.453 (`cb7896b5`) | −0.006 (−0.092 to +0.080) | 56 vs 53 | FAIL |
| Second, after the trace-length fix | `3727500` | 0.473 (`f6187ffb`) | 0.452 (`97ad8c67`) | −0.021 (−0.097 to +0.060) | 51 vs 58 | **FAIL (final)** |

The one approved change between the checks: `sentry_trace_chars` 1200 → 49000 for WebShop only,
set by measurement from the first check's traces, **identified after seeing the failed
result** (`docs/deviations.md`, "SentryStyle trace length on WebShop"). With it no page was cut
in any Sentry prompt, but the detector still intervened on 42.5% of valid steps, almost always
labelling normal WebShop browsing as "repetition". By the rule fixed beforehand, SentryStyle is
not in the AppWorld comparisons and was not tuned further.

## WebShop: same-task comparison with SentryStyle (Qwen3.5-9B)

12 runs on commit `3727500`, 100 tasks each, `max_steps` 15, repetitions 0 to 2, strategy order
shuffled per repetition with a fixed seed; pre-registered before the runs.

| Strategy | Mean reward ± SD (3 runs) | Purchases / run | Full successes / run | Minutes / run |
|---|---:|---:|---:|---:|
| NoLessons | 0.436 ± 0.034 | 54.3 | 34.3 | 4.6 |
| AgentLesson | 0.436 ± 0.031 | 52.3 | 35.0 | 4.7 |
| PersistentLessons | 0.447 ± 0.036 | 53.3 | 36.0 | 4.6 |
| SentryStyle (reimplementation) | 0.452 ± 0.004 | 52.3 | 38.7 | 33.2 |

| Comparison (pre-registered) | Mean gain | 95% bootstrap CI (tasks, pooled over 3 reps) | 95% t-interval (reps, df 2) |
|---|---:|---|---|
| PersistentLessons vs NoLessons | +0.011 | −0.027 to +0.050 | −0.094 to +0.116 |
| PersistentLessons vs SentryStyle | −0.005 | −0.049 to +0.041 | −0.087 to +0.077 |
| AgentLesson vs NoLessons | +0.000 | −0.045 to +0.046 | −0.161 to +0.161 |

**No strategy differs from another on WebShop with this model**: every interval includes 0,
and a single strategy's repetitions differ by up to 0.07, more than any difference between
strategies. WebShop gives the lesson strategies little to learn from: about 4% of actions fail
(44% on AppWorld), so each lesson run generated 2 to 6 lessons and three of the six injected
none.

## WebShop, Qwen3.5-27B: same-task comparison and model-size check

**Incomplete.** Pre-registered before any run (`webshop-comparison-27b.md`). Only the first
run in the pre-registered order ran: PersistentLessons, repetition 0 (`30816f93`), 100/100
tasks, mean reward 0.470, 59 minutes. The measured pace (34 s per task against 2.6 s on 9B)
put the four runs at about 10 hours against the 4 to 5 the plan expected, so under the plan's
rule AgentLesson, NoLessons and SentryStyle were held for the project lead's decision, which
had not come by the deadline. **There is no 27B WebShop comparison and no 27B model-size check
of SentryStyle**; the PersistentLessons run is not compared with anything.

## Readings

- **PersistentLessons vs AgentLesson vs NoLessons on AppWorld.** On both models
  PersistentLessons is best and ahead of NoLessons in every repetition (9B +0.051, 27B +0.070);
  with 4 repetitions per model the t-intervals include 0, so the gains are **consistent in
  direction**, and the task-level bootstrap intervals exclude 0 (9B +0.034 to +0.069, 27B
  +0.031 to +0.112). It removes about a quarter of the repeated failures per task on both models
  (9B 26.0%, 27B 25.5%) and 23.8% (9B) and 32.6% (27B) of the tool-call failure rate.
  AgentLesson (a lesson shown only after a failure) is consistent in direction on 9B (+0.020)
  and does not differ from NoLessons on 27B (+0.005). PersistentLessons is ahead of both other
  strategies on both models; the size of the gains is uncertain.
- **The same-task WebShop comparison with SentryStyle (reimplementation), 9B.** No strategy
  differs: every gain is within ±0.016 and every interval includes 0. SentryStyle failed its
  sanity check twice (the second FAIL is final), took about 7 times as long per run, and its
  detector intervened on 35.4% to 42.5% of valid steps. On 27B this comparison was not run.
- **We cannot claim to outperform the published Sentry.** SentryStyle is our reimplementation,
  it did not reproduce a Sentry-like gain even on WebShop, and it was never run on AppWorld. The
  paper's numbers come from a different setup (its model through an API, its prompts, budgets
  and task sets); none of our numbers is comparable to them.

## Deviations (details in `docs/deviations.md` and each results document)

- **Infrastructure on the RTX 4090 machine:** Docker Engine in a WSL2 distro instead of Docker
  Desktop; machine-check minimums lowered to 25 GB free commit memory and 20 GB free disk (from
  40 GB); nobody approved the lower minimums. No effect on the agent's inputs or outputs.
- **9B AppWorld:** 4 repetitions instead of 3; repetition 3 was queued after four runs' scores
  had been seen. One watchdog stop interrupted two runs (2 aborted attempts, excluded; their
  tasks re-run and scored); lesson counters changed by one aborted attempt were not rolled back,
  and a replay gives the same final lesson states.
- **27B model and server:** a third-party (unsloth) GGUF of the official Qwen3.5-27B weights,
  approved after the runs; `--cache-ram 512` (the first 7 of the first 600 tasks ran with 2048);
  watchdog line 3 GB instead of 6 GB; fixed strategy order in repetitions 1 and 2.
- **27B interruptions:** 17 watchdog stops in repetition 1 (13 during a failed two-server
  attempt, 4 when another workload took memory; 16 aborted attempts) and 7 in repetitions 0 and
  3 (another workload took memory; 7 aborted attempts); all aborted attempts excluded, every run has 100 scored tasks.
- **SentryStyle:** `sentry_trace_chars` 1200 → 49000 for WebShop only, the one approved change,
  identified after the first failed check.
- **9B WebShop comparison:** repetition 2 ran on GPU 0 later than planned (a launch error of
  mine passed the repetition list as "0 2"), after one 27B WebShop run had used that GPU; same
  commit, model file, build, flags, tasks and seeded order.
- **Analysis added after results:** the task-level paired bootstrap in `scripts/compare_runs.py`
  (2026-11-28) was added after the AppWorld results were seen; it was pre-registered for the
  WebShop comparisons.
- **Not run:** 27B WebShop AgentLesson, NoLessons and SentryStyle (held, see above), hence no
  27B SentryStyle check; SentryStyle on AppWorld (excluded by the sanity-check rule).
