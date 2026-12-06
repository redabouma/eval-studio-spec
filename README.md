# Eval Studio — implementation spec

A decision-complete specification for **Eval Studio**, an agent-evaluation feature for
[`adk-agentic-toolkit`](https://github.com/samehbellez/adk-agentic-toolkit) (Google ADK). Business
users can evaluate the agents they build: import ground truth, run it against any version of an agent
in a sealed sandbox, read statistically sound verdicts, compare versions case by case, debug full traces,
and get help improving the agent (the "magic wand").

It is written so that a small model (e.g. Claude Haiku) can implement it task by task **without making
design choices**. Every name, type, default, path and message is fixed in these files.

## Reading order

| File | What it is |
|---|---|
| `00-decisions.md` | Every binding decision, as numbered rules (D-xxx). **Wins over everything else.** |
| `01-overview.md` | Context, plain-language summary, feature benchmark (MLflow, LangSmith, Phoenix, DeepEval, Ragas), challenges |
| `02-science.md` | Why each metric and statistical test, one method per output type, worked numeric examples, papers |
| `03-data-contract.md` | Every API model (pydantic and TypeScript), endpoints, error codes, events, trace bundle schema |
| `04-db-schema.md` | Every table and the Alembic migration |
| `05-backend-tasks.md` | Backend and library tasks, file by file, with tests and acceptance commands |
| `06-frontend-tasks.md` | Angular tasks: components, facades, i18n, charts |
| `07-mock-tasks.md` | The clickable frontend-only mock (fixtures for 3 demo flows), all marked `MOCK(eval-studio)` |
| `08-ops-sandbox.md` | Sharded outbox pipeline, traffic isolation, sandbox, logs, trace bundles, retention |
| `09-user-flows.md` | Click-by-click acceptance walkthroughs (extraction with boxes, PDF to charts, ERP to contracts) |
| `10-test-plan.md` | Every test file and case, with the commands to run |
| `appendix/source-plan.md` | The full research plan these files were derived from (Parts A–K) |

## Rules for the implementing model

1. **Never choose.** If something you need is not specified, stop and ask. Do not invent names, defaults or behaviour.
2. `00-decisions.md` beats `03`/`04`, which beat the task files, which beat the appendix.
3. Work task by task in the order given. Each task ends green on its acceptance command.
4. Respect the repository's gates: Python files ≤ 400 lines, functions ≤ 60 lines; TypeScript files ≤ 300 lines; Angular feature components ≤ 120 lines with no `input()`/`output()`; tach layers; `check_model_pairs.py`.
5. Mock code is always marked `// MOCK(eval-studio): <what>. Remove when <real piece> is live — 07-mock-tasks.md K-x.`

## Phases

**P1** foundations (versioning, graders, stats, sandbox, runs, API) → **P2** guided product for business users
(wizard, run detail, compare, the three reference flows, ops dashboards) → **P3** trust and scale (review
queues, judge alignment, synthesis, simulator, magic wand proposals) → **LATER** developer mode (CLI/CI/pytest, repo agents).
The mock (`07`) can be built first to review the user flows before any backend work.
