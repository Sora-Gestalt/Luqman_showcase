<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/logo-light.svg">
    <img src="brand/logo.svg" alt="Luqman" width="150">
  </picture>
</p>

<h1 align="center">Luqman · لقمان</h1>

<p align="center">
  <b>A research Lab where AI agents learn from their failed tool calls, using local language models only.</b><br>
  <a href="FINDINGS.md">Findings</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#diagrams">Diagrams</a> ·
  <a href="#documents">Documents</a> ·
  <a href="#team">Team</a> ·
  <a href="#affiliation">Affiliation</a>
</p>

---

AI agents that call tools fail often, and they repeat the same mistakes from task to task: they
guess API names, forget to log in, or send malformed arguments. Luqman records every failed tool
call, finds patterns across them, writes a short **lesson**, **tests it before the agent may see
it**, refines it when it nearly passes, and retires it when it keeps failing in use. Then it
measures whether the lessons help, by comparing strategies on the same tasks, model and code.

> This is a showcase of the project: its design, diagrams, findings and documents. The source code
> is kept private.

## Demo



https://github.com/user-attachments/assets/3d48ff08-0832-44ac-9438-34c9ca5f0c47





## Findings

On **AppWorld**, keeping tested lessons always in the agent's context (**PersistentLessons**) had
the highest average score with both local models, ahead of the baseline in all 4 repetitions on
each, with about **25% fewer repeated failures** per task. The size of the gain is uncertain, and
on **WebShop** no difference between strategies was established.

| AppWorld, test pass rate | Qwen3.5-9B | Qwen3.5-27B |
|---|---:|---:|
| NoLessons (baseline) | 0.203 | 0.622 |
| AgentLesson | 0.223 | 0.626 |
| **PersistentLessons** | **0.254** | **0.692** |

Every 95% interval over repetitions includes 0, so these gains are consistent in direction, not
confirmed. Full results, intervals and limits: **[FINDINGS.md](FINDINGS.md)**.

| Detailed report | Contents |
|---|---|
| [Results summary](results/summary.md) | Every experiment in one place |
| [AppWorld, Qwen3.5-9B](results/main-experiment-9b.md) | The main comparison, 4 repetitions |
| [AppWorld, Qwen3.5-27B](results/main-experiment-27b.md) | The same comparison on a larger model |
| [SentryStyle sanity check](results/webshop-sanity-check.md) | Two pre-registered checks, both failed |
| [WebShop, Qwen3.5-9B](results/webshop-comparison-9b.md) | All four strategies on the same tasks |
| [WebShop, Qwen3.5-27B](results/webshop-comparison-27b.md) | Incomplete: 1 of 4 runs |

These reports were written during the experiments and mention files of the private code.

## The four strategies

| Strategy | What the agent gets |
|---|---|
| **NoLessons** | Nothing is learned (baseline) |
| **AgentLesson** | One tested lesson, right after a matching failure |
| **PersistentLessons** | The same, plus the active lessons always in its context |
| **SentryStyle** | A detector, repairs and a playbook of verified recoveries: our reimplementation of [Sentry](https://arxiv.org/abs/2610.02994), not the authors' code |

## Architecture

Every strategy and benchmark runs through **one Agent Loop**. Three parts are plug-ins: the
**strategy**, the **benchmark adapter** and the **model client**, so a new method or benchmark is
added without changing the core. One local model (Qwen3.5 on llama.cpp) plays every role: the
agent, the lesson writer, the judge and Sentry's detector. Every step, tool call, lesson and test
is stored in MongoDB, so each reported number traces back to raw records.

<p align="center"><img src="diagrams/overview-en.svg" alt="System overview" width="900"></p>

| Component | In Luqman |
|---|---|
| LLM | Qwen3.5 (9B or 27B, 4-bit) on a local llama.cpp server, OpenAI-compatible API |
| Tools | AppWorld's 457 APIs, WebShop search and click, and user-defined demonstration tools |
| Benchmarks | AppWorld 0.1.3.post1 and WebShop, each in Docker behind a small HTTP bridge |
| Backend | Python: Experiment Runner, Agent Loop, strategies, lesson system, rule-based failure classifier |
| Storage | MongoDB 7: runs, steps, tool calls, lessons, versions, tests, injections, playbook |
| Frontend | Streamlit dashboard (English and Arabic) with a JavaScript action feed |

### How a lesson is made

<p align="center"><img src="diagrams/generate-en.svg" alt="Lesson generation" width="820"></p>
<p align="center"><img src="diagrams/testing-en.svg" alt="Lesson testing" width="820"></p>
<p align="center"><img src="diagrams/lifecycle-en.svg" alt="Lesson lifecycle" width="820"></p>

## Diagrams

Each diagram is also available in Arabic: replace `-en` with `-ar` in its file name.

| Diagram | Shows |
|---|---|
| [System overview](diagrams/overview-en.svg) | The Lab's components and what runs outside it |
| [Request to result](diagrams/request-en.svg) | How a typed request reaches a result |
| [Agent Loop](diagrams/loop-en.svg) | One task, and the five points where a strategy can act |
| [Experiment Runner](diagrams/runner-en.svg) | Checkpoints after every task, and resume |
| [Failure capture](diagrams/capture-en.svg) | Recorder, rule-based classifier and category map |
| [Lesson generation](diagrams/generate-en.svg) | From a batch of failures to a candidate lesson |
| [Lesson testing](diagrams/testing-en.svg) | Two levels of tests before a lesson may be used |
| [Lesson lifecycle](diagrams/lifecycle-en.svg) | Candidate, active, deactivated, refined, discarded |
| [Using lessons](diagrams/inject-en.svg) | After a failure, and always on |
| [SentryStyle](diagrams/sentry-en.svg) | Our reimplementation of Sentry |
| [Model roles](diagrams/roles-en.svg) | One local model, four roles |
| [Benchmark adapters](diagrams/benchmarks-en.svg) | AppWorld, WebShop and custom tools |
| [Data model](diagrams/data-en.svg) | What MongoDB stores |
| [Dashboard](diagrams/dashboard-en.svg) | Pages, commands and data |
| [Deployment](diagrams/deploy-en.svg) | What runs where |
| [Evaluation](diagrams/evaluation-en.svg) | How a comparison is measured |
| [Next design (proposed)](diagrams/future-design-en.svg) | Lessons + a silent-error detector + RAG; not built |

## Documents

| Document | Language |
|---|---|
| [Project documentation](documents/Luqman-Documentation-Bilingual.pdf): overview and PRD, architecture, tech stack, testing and results, team | English and Arabic |
| [English only](documents/Luqman-Documentation-English.pdf) · [Arabic only](documents/Luqman-Documentation-Arabic.pdf) | |
| [Diagram atlas](documents/Luqman-Diagram-Atlas.pdf): every diagram, the UML pack and the dashboard screens | English and Arabic |

## Principles

- **Local models only:** no paid or hosted AI API at runtime.
- **Lessons are tested before use**, and a lesson that keeps failing is retired.
- **Fair comparison:** the same tasks, order, model, code and machine for every strategy; runs of
  different models, machines or commits are never paired.
- **No hidden tuning:** thresholds live in config; pass criteria were fixed before checks ran;
  changes made after seeing a result are recorded as such.
- **Strategies never see the score**, and every result traces back to stored records.

## Team

| Member | Role |
|---|---|
| **Nawaf Al Taleb** · نواف ال طالب · [LinkedIn](https://www.linkedin.com/in/nawaf-al-taleb-19a693371/) | Planning, design and architecture; directed the Lab's implementation; dashboard and bilingual interface; experiment decisions; next design; documentation and demo |
| **Rashid Binkulaib** · راشد بن كليب · [LinkedIn](https://www.linkedin.com/in/rashid-binkulaib-578061388/) | Project idea and management; ran the experiments on the RTX 4090 machine |
| **Hisham Aleissa** · هشام العيسى · [LinkedIn](https://www.linkedin.com/in/hisham-aleissa/) | Project PRD document |
| **Raed Aljohany** · رائد الجهني · [LinkedIn](https://www.linkedin.com/in/raed-aljohany-3669a63ba/) | Tech stack and decisions document |
| **Abdulmalik Alqahtani** · عبدالملك القحطاني · [LinkedIn](https://www.linkedin.com/in/devabdulmalik/) | Testing document |

The code was written with AI coding agents under the team's direction.

## Affiliation

<p>
  <img src="brand/tuwaiq-club.png" alt="Tuwaiq Club" height="72">
  &nbsp;&nbsp;
  <img src="brand/tuwaiq-academy.png" alt="Tuwaiq Academy" height="72">
</p>

Developed within the **Artificial Intelligence Track**, **Tuwaiq Club – King Saud University**,
supported by **Tuwaiq Academy**, under the leadership of **Meshal Alrashed**, AI Track Lead.

طُوِّر ضمن مسار الذكاء الاصطناعي في نادي طويق بجامعة الملك سعود، بدعم من أكاديمية طويق، وبقيادة مشعل الراشد، قائد مسار الذكاء الاصطناعي.

## Acknowledgements

- **Sentry:** *Learning to Recover from LLM Agent Failures at Test Time*
  ([arXiv 2610.02994](https://arxiv.org/abs/2610.02994)). SentryStyle is our reimplementation.
- The **AppWorld** and **WebShop** benchmarks, **llama.cpp** and **Qwen3.5**, which the Lab runs
  but does not redistribute.

## License

Copyright © 2026 the Luqman team. All rights reserved.

This repository is public so that its documentation, diagrams and findings can be read. No license
is granted: its contents may not be copied, modified, distributed or used without the team's
written permission. Third-party benchmarks, models and libraries remain under their own licenses.
