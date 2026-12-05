# Findings

What the Lab's experiments show, in brief. Every number comes from the reports in
[`results/`](results/); the full write-up is in the [project documentation](documents/Luqman-Documentation-English.pdf).
SentryStyle is **our reimplementation** of Sentry ([arXiv 2610.02994](https://arxiv.org/abs/2610.02994)),
not the authors' code. All models ran locally (Qwen3.5 GGUF on llama.cpp, two RTX 4090 GPUs), so
no number here is comparable to the Sentry paper or to any published benchmark result.

## In one sentence

On AppWorld, keeping tested lessons always in the agent's context (PersistentLessons) gave the
highest average score with both local models, ahead of the baseline in every repetition, but the
size of the gain is uncertain, and on WebShop no difference between strategies was established.

## AppWorld (100 tasks per run, 4 repetitions per model)

Score: the average share of each task's tests that passed (not the share of tasks completed).

| Strategy | Qwen3.5-9B | Qwen3.5-27B |
|---|---:|---:|
| NoLessons (baseline) | 0.203 | 0.622 |
| AgentLesson (lesson after a failure) | 0.223 | 0.626 |
| **PersistentLessons** (lessons always in context) | **0.254** | **0.692** |

| PersistentLessons vs NoLessons | 9B | 27B |
|---|---|---|
| Mean gain | +0.051 | +0.070 |
| Repetitions ahead | 4 of 4 | 4 of 4 |
| 95% interval over repetitions | −0.007 to +0.109 | −0.014 to +0.155 |
| 95% interval over tasks* | +0.034 to +0.069 | +0.031 to +0.112 |
| Repeated failures per task | 21.9 → 16.2 (−26.0%) | 5.10 → 3.80 (−25.5%) |
| Run time per run | 1.26 h → 1.66 h (+32%) | 2.01 h → 1.99 h |

\* Added after the results were seen. So were the fourth 9B repetition and 27B repetitions 0 and 3.
Every interval over repetitions includes 0, so the gains are consistent in direction, not confirmed.

AgentLesson gained +0.020 on 9B (ahead in 4 of 4) and +0.005 on 27B (ahead in 2 of 4).

## WebShop (Qwen3.5-9B, 100 tasks per run, 3 repetitions)

| Strategy | Mean reward | Minutes per run |
|---|---:|---:|
| NoLessons | 0.436 | 4.6 |
| AgentLesson | 0.436 | 4.7 |
| PersistentLessons | 0.447 | 4.6 |
| SentryStyle (reimplementation) | 0.452 | 33.2 |

No difference between strategies was established: every interval includes 0. About 4% of
WebShop actions fail, against 44% on AppWorld, which may explain why lessons had little to learn
from there; that explanation was not tested. The 27B WebShop comparison ran 1 of 4 runs and has no result.

## SentryStyle sanity check (WebShop, 9B)

Criteria fixed before the check: a gain of at least 0.15, a 95% interval excluding 0, and more purchases.

| Check | Gain (95% interval) | Purchases | Result |
|---|---|---|---|
| First | −0.006 (−0.092 to +0.080) | 56 vs 53 | Fail |
| Second, after one approved correction (no page text cut) | −0.021 (−0.097 to +0.060) | 51 vs 58 | Fail (final) |

So SentryStyle was not used in the AppWorld comparison, and we make no claim about the published Sentry.

## Limits

- **Cause not isolated:** no placebo text was tested, and the effect of learned lessons was not
  separated from the knowledge in our fixed test banks.
- **Tool errors only:** lessons learn from failures that return an error, so silent mistakes are missed.
- **One model in every role:** it writes, judges and uses the lessons.
- **Small scale:** 3 to 4 repetitions, one model family compressed to 4 bits, one experiment machine.
- **Short memory:** each run starts empty; longer runs and new kinds of tasks were not tested.

## Next

A proposed design (not built) combines tested lessons, a detector inspired by Sentry for silent
mistakes, and retrieval-augmented generation (RAG): [diagram](diagrams/future-design-en.svg).
