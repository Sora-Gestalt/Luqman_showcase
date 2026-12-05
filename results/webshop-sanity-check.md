# WebShop sanity check for SentryStyle

SentryStyle is a **reimplementation** of Sentry (arXiv 2610.02994), not the authors' code.

## Criteria (fixed before the check ran)

Approved by the project lead on 2026-11-23, after the 30-task NoLessons baseline
(`965467b2649f4e2599c9f878c7f7a91a`, mean reward 0.399) and before any 100-task run.

**Runs.** NoLessons and SentryStyle, online-from-scratch, the same 100 WebShop tasks and order
(seeded sample of goal indices 0..499), `max_steps` 15, 1 repetition each, local Qwen3.5-9B
Q4_K_M for every role. Both runs use the same machine, GPU and commit.

**Pass requires all three:**
1. SentryStyle's mean reward is at least **0.15** above NoLessons (about half the paper's
   +0.298 gain; the paper's 2.75x ratio cannot apply because the Lab baseline is higher).
2. The 95% confidence interval of the task-by-task reward difference excludes 0.
3. SentryStyle completes a purchase in more tasks than NoLessons.

**If it fails:** SentryStyle is not tuned until it passes. The traces are inspected for
implementation errors, the findings are reported, and the options go to the project lead.

A pass means SentryStyle produces a Sentry-like gain on this easier task set. It does not mean
the paper's numbers were reproduced.

Score with `uv run python scripts/check_webshop_sanity.py <no_lessons_run_id> <sentry_run_id>`.

## Status: FAIL (RTX 4090 machine, 2026-11-26)

The check was started on the development PC (GTX 1080 Ti) and **stopped by the project lead's
decision** because it was too slow: SentryStyle had finished 9 of 100 tasks after about 25 minutes.
It moved to the 2x RTX 4090 machine, where both runs were repeated (result below).

- Development PC, NoLessons, 100 tasks: mean reward **0.403** (run
  `96e7333f9d834ffeb6576de36dbcc943`, commit `8f82191`). Reference only: it must not be paired with
  a SentryStyle run from another machine.
- Development PC, SentryStyle: **incomplete, 9 of 100 tasks** (run
  `b363f43a5c54407fb8ff7051f75cdf1a`). Not a result; do not use its scores.

## Result: FAIL

- Machine: worker 0 (RTX 4090, driver 610.88, llama.cpp `b12633-9c10c94e1`,
  Qwen3.5-9B Q4_K_M, context 65536). Commit `49bb56a`, clean tree. Both runs on the same GPU,
  same 100 seeded tasks and order, repetition 0, online-from-scratch, `max_steps` 15.
- NoLessons run `f0485621b9084ba7b0e6da4bd5de48e0` (4.6 min); SentryStyle (reimplementation) run
  `cb7896b5bd06418585ad7d3a2e41e3f1` (44.9 min). Both completed 100/100, no task errors.

`scripts/check_webshop_sanity.py` output:

```text
NoLessons: tasks=100 mean_reward=0.459 full_success=34 bought=53 mean_steps=10.6 task_errors=0 minutes=4.5
SentryStyle (reimplementation): tasks=100 mean_reward=0.453 full_success=38 bought=56 mean_steps=10.3 task_errors=0 minutes=34.8
paired gain -0.006; 95% bootstrap CI -0.092 to +0.080
tasks better/same/worse: 13/69/18
criterion 1, gain >= 0.15: False
criterion 2, CI excludes 0: False
criterion 3, more purchases (56 vs 53): True
SentryStyle steps by repair: {'none': 545, 'soft': 409, 'hard': 74}; playbook entries: 87
RESULT: FAIL
```

Per the rule above, SentryStyle is not tuned and is **not used for comparison** in the main
experiments. The 30-task NoLessons baselines on this machine (same commit) were 0.56 (worker 0)
and 0.48 (worker 1), inside the old PC's range (0.399, approx. 95% CI 0.235 to 0.563).

### Trace inspection (no code changed)

No code defect was found in the routing (invalid actions go to hard repair, valid ones to the
detector, repaired actions are validated). The failure comes from how the reimplementation's
settings meet WebShop:

1. **The detector intervenes on 43% of valid steps** (409 of 954; 64 of 100 tasks; up to 12 in
   one task), almost always "progress / repetition" (364 labels), from step 3 on. Its evidence
   reads plausibly but treats normal WebShop behaviour as failure: refined searches are called
   loops, and clicking an option (a colour or size) returns an almost identical page, which the
   detector reads as "the click had no effect".
2. **What the detector sees is clipped**: each observation is cut to `sentry_trace_chars` = 1200
   characters (head and tail, a Lab choice), and 566 of 1028 WebShop pages are longer (median
   1344), so the middle of result lists is hidden.
3. **Soft repairs rarely help**: 168 of 409 replace one search with another, the rest mostly
   swap navigation and item clicks; 14% leave the action unchanged. The 18 worse tasks lost 11.35
   reward in total, e.g. task 438 (NoLessons 1.00, SentryStyle 0.04) where a repair replaced a
   correct "Back to Search" path and the agent later bought the wrong item.
4. **Verification mostly cannot finish**: 328 of 409 windows (H = 10) were cut short by the end
   of the task (at most 15 steps); 87 were judged resolved and became playbook entries.

Options for the project lead (any change to SentryStyle's settings after this result needs
approval and must be recorded): keep SentryStyle out of the comparison; or approve specific
changes (for example a larger `sentry_trace_chars` for WebShop pages) and re-run this check once
on one GPU (about 50 minutes) before SentryStyle may enter the main experiments.

## Second check (after the trace-length fix)

**This is the only allowed re-run at 9B. A second FAIL is final**: no further fixes or re-runs
at 9B, and SentryStyle stays out of the AppWorld comparison (it is still reported in the
descriptive WebShop comparison, `webshop-comparison-9b.md`).

- Change: `sentry_trace_chars` 1200 → 49000 for WebShop only, nothing else
  (`docs/deviations.md`, "SentryStyle trace length on WebShop"), found by inspecting the
  failed check above, i.e. after seeing its result.
- Runs: NoLessons and SentryStyle (reimplementation), repetition 0 of the 9B WebShop
  comparison, on the commit that contains only that change, worker 0, the same RTX 4090, model
  file, llama.cpp build and flags, the same 100 seeded tasks and order, online-from-scratch,
  `max_steps` 15. Same script and criteria (`scripts/check_webshop_sanity.py`, unchanged).

### Result: FAIL (final)

- Machine: worker 0 (RTX 4090), llama.cpp `b12633-9c10c94e1`, Qwen3.5-9B
  Q4_K_M, context 65536, `scripts/start-model-server.ps1` defaults (the same model file, build
  and flags as the first check). Commit `3727500` (the trace-length fix only), clean tree.
- WebShop image `lab-webshop:64fa2a5` rebuilt on 2026-11-28 with the dashboard's `/reset`
  change, image id `b7c0bfb80eec` (official goals 0, 7 and 321 reset and step exactly as on
  the old image; `/health` 6910 goals). The first check ran on the image before the rebuild.
- Runs, both on the same GPU, the same 100 seeded tasks in the same order as the first check
  (checked: identical schedule), repetition 0, online-from-scratch, `max_steps` 15, as part of
  repetition 0 of the 9B WebShop comparison (strategy order: PersistentLessons, AgentLesson,
  NoLessons, SentryStyle): NoLessons `f6187ffbc315484c84f226729b7f8ed7`, SentryStyle
  (reimplementation) `97ad8c672fce49a9b09baf289e5de746`. Both completed 100/100, no task
  errors, no aborted attempts.

`scripts/check_webshop_sanity.py` output (unchanged script and criteria):

```text
NoLessons: tasks=100 mean_reward=0.473 full_success=38 bought=58 mean_steps=10.1 task_errors=0 minutes=4.3
SentryStyle (reimplementation): tasks=100 mean_reward=0.452 full_success=38 bought=51 mean_steps=10.4 task_errors=0 minutes=32.8
paired gain -0.021; 95% bootstrap CI -0.097 to +0.060
tasks better/same/worse: 12/71/17
criterion 1, gain >= 0.15: False
criterion 2, CI excludes 0: False
criterion 3, more purchases (51 vs 58): False
SentryStyle steps by repair: {'none': 549, 'soft': 406, 'hard': 86}; playbook entries: 40
RESULT: FAIL
```

**This second FAIL is final.** No further fixes or re-runs at 9B. SentryStyle stays out of the
AppWorld comparison; it is reported in the descriptive WebShop comparison
(`webshop-comparison-9b.md`).

SentryStyle details, from the stored traces (read-only; first check in brackets):

| Item | Second check | (First check) |
|---|---|---|
| Interventions (soft repairs) on valid steps | 406 of 955 = 42.5%, in 57 tasks | (409 of 954 = 42.9%, 64 tasks) |
| Failure types | progress 400, grounding 6 | (progress 374, grounding 35) |
| Labels | repetition 395, planning stall 159, over-exploration 71, termination miscalibration 19, reasoning-action mismatch 6, hallucination 4, objective drift 1 | (repetition 364, planning stall 154, over-exploration 85, reasoning-action mismatch 29, hallucination 26, termination 9, objective drift 9) |
| Hard repairs (invalid actions) | 86 | (74) |
| Observations or actions still cut | **0** (0 over 49,000 characters) | (566 observations over 1,200) |
| Verification windows finished / cut short by the task end | 97 / 309 | (81 / 328) |
| 10-step window text over the limit | 0 (longest 27,699 characters before the verifier's reason, which is capped at 4,096 tokens) | (almost all over 1,200) |
| Playbook entries (verified recoveries) | 40 | (87) |
| Time per task | 0.33 min (32.8 min for 100 tasks) | (0.35 min, 34.8 min) |

Trace reading (no change made): with the whole pages visible, the detector intervenes as often
as before and still mostly calls normal WebShop browsing "repetition"; the verifier now sees
the full pages and accepted fewer recoveries (40 against 87); SentryStyle bought on fewer tasks
than NoLessons (51 against 58).

## 27B check (model-size check)

**Not run.** The pre-registered 27B WebShop comparison (`webshop-comparison-27b.md`) was to
supply this check's NoLessons and SentryStyle runs (Qwen3.5-27B, a different model from the
paper's, so never a reproduction and never paired with a 9B run). Its first run
(PersistentLessons) measured 34 s per task, which put the NoLessons and SentryStyle pair at
about 8 hours against the 2.5 to 3 hours expected, more than double, so both runs were held for
the project lead's decision. No decision had come by the deadline (2026-11-29); there is no 27B
result for this check.
