# WebShop same-task comparison (Qwen3.5-27B): pre-registration

**Written and pushed before any of these runs started (2026-11-28).** Results are added below
the line at the end; nothing above it changes after a result is seen.

Purpose: the same comparison as `webshop-comparison-9b.md` on a larger model (a model-size
check). Qwen3.5-27B is a different model from the paper's (Qwen3.5-9B), so this is **not a
reproduction** of Sentry (arXiv 2610.02994) and is **never paired with any 9B run**. SentryStyle
is our reimplementation, not the authors' code. Descriptive only.

## Runs

| Setting | Value |
|---|---|
| Machine | GPU 0 (worker 0), one 27B server at a time |
| Commit | `3727500` (the SentryStyle trace-length fix), clean tree; the same commit as the 9B WebShop comparison |
| Model, server | Qwen3.5-27B Q4_K_M (the unsloth GGUF used for the 27B AppWorld runs), llama.cpp `b12633-9c10c94e1`, context 65536, 1 slot, the memory settings of the 27B AppWorld runs: `--cache-ram 512`, memory watchdog line 3 GB |
| Config | `config/default.yaml` + `config/webshop.yaml` + `results/workers/worker-0-27b.yaml` |
| Benchmark | WebShop, split `test`, the same 100 seeded tasks as the 9B comparison; the same rebuilt WebShop image |
| Step budget, protocol | `max_steps` 15; online-from-scratch |
| Strategies | NoLessons, SentryStyle (reimplementation), PersistentLessons, AgentLesson |
| Repetitions | 1 (repetition 0, the same task order as 9B repetition 0) |
| Strategy order | `System.Random(7919 + 0)`: PersistentLessons, AgentLesson, NoLessons, SentryStyle |
| Failures | resumed, never restarted; aborted attempts excluded |

## Model-size check

The NoLessons and SentryStyle pair is scored with `scripts/check_webshop_sanity.py` (unchanged
script and criteria) and reported as a **model-size check**, in its own section of
`webshop-sanity-check.md` ("27B check"), separate from the 9B re-check. Whatever the result,
SentryStyle enters no comparison without the project lead's approval.

## Primary comparisons

PersistentLessons vs NoLessons, PersistentLessons vs SentryStyle, AgentLesson vs NoLessons:
mean reward and the task-level paired bootstrap 95% CI (`lab.analysis.paired.paired_bootstrap`,
10,000 resamples, seed 0). With one repetition, "pooled over repetitions" is that repetition;
no t-interval is possible.

## Secondary metrics

As in the 9B comparison: purchases, full successes, invalid actions, steps, run time, and the
SentryStyle items (interventions, labels, repairs, windows finished and cut short, playbook
entries, observations or windows still cut).

---

## Results

**Incomplete at the deadline (recorded 2026-11-29).** Only the first of the four runs ran.

- PersistentLessons, repetition 0: run `30816f932e544fa18ad4accdc09f046e`, 100/100 tasks, mean
  reward **0.470**, 59 minutes, commit `3727500`, GPU 0, `--cache-ram 512`, watchdog line 3 GB,
  no aborted attempts. It ran first, as in the pre-registered order.
- AgentLesson, NoLessons and SentryStyle: **not run yet, held for the project lead's decision.**
  The measured pace is 34 s per task against 2.6 s for 9B (the 27B agent writes about 1,440
  output tokens per task against 196 for 9B, at about 44 tokens per second), so the four runs
  would take about 10 hours (SentryStyle estimated from its 9B time ratio), more than double the
  4 to 5 hours the plan expected. Under the plan's rule the remaining runs wait for approval.
  GPU 0 ran the 27B AppWorld repetitions 0 and 3 (section 5) in the meantime; they finished on
  2026-11-29 at 13:02 (machine time). No decision on the held runs had come by the deadline, so
  they were not run, and the 27B server was stopped.
- No result for this comparison is reported until all four runs exist; PersistentLessons alone
  is not compared with anything.
