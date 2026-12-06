# 05 — Backend and library tasks

Every backend task of Eval Studio, in the order to build them, file by file. Each task names the files, the exact
signatures (with types and docstrings that state behaviour, edge cases and the error keys raised), a code skeleton for
every non-trivial algorithm, what existing code it reuses, the tests (file, function, assertion) and the acceptance
commands. Rules `D-nnn` are in `00-decisions.md`; wire names, endpoints and error keys are in `03-data-contract.md`;
tables are in `04-db-schema.md`; formulas and their numeric test vectors are in `02-science.md`. The precedence order
is `00` > `03` > `04` > this file > `appendix/source-plan.md` (D-002).

Contents:

- §0 How to use this file (commands, gates, conventions, the seam with `08-ops-sandbox.md`, the target layout, shared
  test fakes)
- §1 Phase P1 — foundation and the UI run loop (BE-001 … BE-029)
- §2 Phase P2 — richer grading, fixtures, feedback loop, read-only wand (BE-030 … BE-046)
- §3 Phase P3 — trust and scale (BE-050 … BE-061)
- §4 LATER — developer mode (BE-070 … BE-074; not built, D-006)
- §5 Traceability (every endpoint `operation_id` → task; every table → task; every decision area → task)

---

## 0. How to use this file

### 0.1 Paths and commands

- "Repo" is `/Users/redaboumahdi/Desktop/adk-ai-toolkit-main`. Every path below is relative to the repo root.
- "Package" is `src/adk_agentic_toolkit/`; a path written `evals/...` means `src/adk_agentic_toolkit/evals/...`.
- Every command runs from the repo root with the repo's virtualenv: `.venv/bin/python …`.
- `make check` is the full CI gate (`lint layers docs-check size-check typecheck cov`); `make check-fast` is the inner
  loop. A task is done only when its own test command **and** `make check` are green.

| Gate | Command | What it enforces |
|---|---|---|
| sizes | `.venv/bin/python scripts/check_file_sizes.py` | ≤ 400 lines per file, ≤ 60 lines per function, ≤ 300 per class |
| layout | `.venv/bin/python scripts/check_layout.py` | the nine folders of an ability; folder import rules; tests mirror the folders |
| layers | `.venv/bin/python -m tach check --exact` | the four tach layers and every `depends_on` |
| routes | `.venv/bin/python scripts/check_routes.py` | a handler is one `return` calling a service (two statements for SSE); no `if/try/raise/for/with` |
| transactions | `.venv/bin/python scripts/check_transactions.py` | every `get_current_session()` sits in a `@transactional` function |
| model pairs | `.venv/bin/python scripts/check_model_pairs.py` | server wire models and front interfaces of the same name have the same camelCase fields |
| types | `make typecheck` | pyright strict on `src/` |

### 0.2 Conventions every task follows

1. Every new module starts with a one-line docstring, then `from __future__ import annotations`, and ends with
   `__all__` listing its public names in alphabetical order.
2. Errors a reader sees are raised as `raise reader_error(<Class>, "<key>", **fields)` with
   `from adk_agentic_toolkit.messages import reader_error` (defined in `messages/sentences.py`, D-027) and the classes
   from `adk_agentic_toolkit.common.errors` (`NotFoundError`, `ConflictError`, `GoneError`, `PayloadTooLargeError`,
   `UnsupportedMediaTypeError`, `UnprocessableError`, `AuthorizationError`). The key and its status are exactly those
   of `03-data-contract.md` §6; the `**fields` are exactly the placeholders of its EN sentence.
3. Ownership failures always raise the resource's `*_not_found` key (404), never 403, except the two 403 keys of 03 §6
   (`evals.holdout_sealed`, `evals.review_not_assignee`).
4. Ids: `uuid4().hex` (D-031), except `trial_id` and code/judge `score_id`, which come from
   `evals/helpers/snapshot.py::trial_id_of` and `score_id_of` (BE-006).
5. Time: `datetime.now(UTC)` through the module function `evals/helpers/clock.py::utc_now()` (BE-006) so tests can
   monkeypatch one function.
6. Every database function lives in `evals/infra/stores/*`, is decorated with `@transactional` (or
   `@transactional(read_only=True)`) from `adk_agentic_toolkit.infrastructure.transaction`, and takes its session from
   `get_current_session()`. Services never import `sqlalchemy`/`sqlmodel` (`check_layout` DRIVERS rule).
7. A service method that must commit two store writes together (a run row and its outbox event; a trial and its
   scores) is itself decorated with `@transactional`: the stores' `@transactional` methods join the ambient
   transaction (the pattern of `outbox/services/service.py::OutboxService.publish` and
   `artifacts/services/service.py`).
8. Stores return **detached copies** of rows, built with `type(row).model_validate(row.model_dump())`, never a row
   bound to a session.
9. Wire models are the `Eval*` classes of `03-data-contract.md` §2, imported from
   `adk_agentic_toolkit.evals.models.api`. The domain code uses those same classes for specs, cases and expectations
   (`EvalGraderSpec`, `EvalCaseSnapshot`, `EvalExpectation`); a new domain class exists only where no wire model fits
   (BE-011).
10. Literal vocabularies come only from `adk_agentic_toolkit.evals.models.vocab` (03 §1.1). A test never compares to a
    string that is not in that file or in 03.
11. A grader never raises to its caller: `grade_all` (BE-012) turns any exception into a score with
    `error_kind = "grader_bug"` (D-115).
12. Numbers from formulas are never rounded in storage (02 §0.4).
13. A function that would exceed 60 lines is split into private helpers named in the task; the skeletons below are
    already cut that way.

### 0.3 The seam with `08-ops-sandbox.md`

`08-ops-sandbox.md` owns the infrastructure tasks named in `00-decisions.md` D-003…D-006 by their source ids. This
file references them by those ids, written **`08:E-n`** and **`08:S-n`**, and never re-specifies them:

| Id | What 08 builds | What 05 provides to it / calls from it |
|---|---|---|
| `08:E-1` | `evals/services/jobs.py`: the payload classes, `HandlerRegistration`s (D-131) of every `evals.*` event type (D-029), `register_eval_jobs(outbox, …)`, the shard counter wiring, the dead-letter handler, and the class `OutboxEvalJobs` implementing the port `EvalJobs` (BE-011) | 05's handler bodies: `EvalRunService.prepare/run_shard/finalize` (BE-022), `InsightsService.run` (BE-050), `AlignService.run` (BE-039), `PairwiseService.run` (BE-040), `SynthService.run` (BE-054), `AugmentService.run` (BE-053), `CaptureService.run` (BE-044), `MonitorService.fire` (BE-051), `WandService.run_*` (BE-045, BE-058…BE-060) |
| `08:E-2` | the `traffic_class` context variable, `EvalThrottle`, eval breakers, failover off | nothing: 08's handlers set the class around the whole handler body, so every task created inside (trials, judges, wand calls) inherits it |
| `08:E-3` | `evalRun` effects (memory recall off, hidden from listings and analytics) | BE-019 adds the key `EVAL_RUN_KEY` to `SERVER_KEYS`; BE-022 sets it on every eval turn |
| `08:E-4`…`E-7` | structured log events, correlation stamps, Prometheus metrics | the port `TrialObserver` (BE-011); 05 calls it at the points listed in BE-022; 05 ships a `NullTrialObserver` |
| `08:E-8` | run-log *writing* rules (one warning per shard per kind) | `RunStore.add_event` (BE-020) and `RunLog` (BE-022) are 05's; 08 only calls them |
| `08:E-10` | the bundle writer, digests, redaction, gzip storage | the port `BundleSink` (BE-011); 05 calls `BundleSink.write` once per trial and `BundleSink.read` for routes 45/46/41 |
| `08:E-11` | `evals.sweep` retention and dead-letter purge | 05's `EvalsService.agent_deleted` (BE-021) and store deletes (BE-020) |
| `08:E-12`/`S-6` | dedicated worker role, event-type filters, drain, ready check | nothing |
| `08:S-1` | `sandbox.yaml`, `SandboxFactory.build`, instance disposal | the port `TrialAgent` (BE-011): 08's sandbox instance is wrapped as a `TrialAgent` and handed to `EvalRunService.run_shard` |
| `08:S-2`, `S-3` | `@tool(effects=…)`, `check_tool_effects.py`, `SandboxGate`, intents | `TrialAgent.intents()` / `flags()` return what the gate recorded; graders `intents` (BE-016) and `safety` (BE-035) read them |
| `08:S-4` | copy of the frozen agent snapshot and skills into the sandbox store | the snapshot comes from `AgentVersions.snapshot(agent_id, version)` (BE-018) |
| `08:S-5`, `S-7` | replay MCP server, fixture-backed providers, capture execution | `FixtureReader` port (BE-011) and `CaptureService` (BE-044) |
| `08:E-9`, `E-13` | dashboards doc, CI eval job (LATER) | nothing |

Rule for the implementer: when a 05 task needs a 08 piece that is not built yet, the test uses the fake of §0.5; the
production wiring of that piece is done by the 08 task, not by the 05 task.

### 0.4 Target layout of `evals/` after all P1–P3 tasks

```
src/adk_agentic_toolkit/evals/
├── __init__.py                 # public surface: the 43 legacy names + new services (BE-001, BE-026)
├── README.md
├── messages.en.yaml            # BE-005
├── messages.fr.yaml            # BE-005
├── config/  __init__.py  config.py                       # BE-002
├── models/                                                # tach layer: ports
│   ├── __init__.py
│   ├── vocab.py                                           # BE-003 (03 §1.1)
│   ├── api/  __init__.py common.py datasets.py imports.py cases.py expectations.py expectations_docs.py
│   │         graders.py runs.py trials.py compare.py events.py monitors.py review.py wand.py bundle.py   # BE-003
│   ├── db/   __init__.py datasets.py judges.py runs.py ops.py wand.py                                    # BE-004
│   ├── case.py  result.py  plans.py  drafts.py  sub_agents.py  retrieval.py  fixtures.py  ports.py      # BE-001 (moved)
│   ├── calls.py                # BE-013: CallTrace (tool calls with args and results)
│   ├── grading.py  trial.py  run.py                                                                     # BE-011
│   ├── store_ports.py  run_ports.py                                                                     # BE-011
├── helpers/                                               # tach layer: ports — pure, numpy only
│   ├── clock.py snapshot.py templating.py paths.py                                                      # BE-006
│   ├── stats.py stats_tests.py                                                                          # BE-007
│   ├── agreement.py verdict.py                                                                          # BE-008
│   ├── subset.py                                                                                        # BE-009
│   ├── geometry.py matching.py set_metrics.py ranking.py faithfulness.py                                # BE-010
│   ├── chart_values.py mermaid.py                                                                       # BE-033
│   ├── kmeans.py                                                                                        # BE-050
│   └── report.py  report_runs.py                                                                        # BE-001 (moved), BE-028
├── prompts/  __init__.py judge.md judge_v2.md behaviour_label.md pairwise.md section_judge.md clause_judge.md
│             chart_readability.md fact_check.md insight_label.md augment.md synth_question.md simulate_user.md
│             wand_facets.md wand_diagnose.md wand_explain.md wand_propose.md wand_gaps.md wand_align.md wand_structural.md
├── services/                                              # tach layer: application
│   ├── runner.py  sub_agents.py  retrieval.py  datasets.py                                              # BE-001 (moved)
│   ├── trial_runner.py  legacy_runner.py                                                                # BE-013, BE-014
│   ├── costs.py                                                                                         # BE-011
│   ├── graders/  __init__.py base.py registry.py catalog.py matchers.py legacy.py structured.py text.py
│   │             trajectory.py behaviour.py judge.py documents.py sources.py visuals.py spreadsheet.py
│   │             safety.py extraction.py contracts.py pairwise.py
│   ├── evals_service.py  dataset_service.py  case_service.py  run_service.py  run_planning.py
│   │   run_summary.py  compare.py  estimate.py  run_reads.py  judge_service.py                         # BE-021…BE-023, BE-038
│   ├── importers.py  import_tabular.py  import_documents.py                                             # BE-024
│   ├── suggest.py  from_feedback.py  fixture_service.py  capture.py                                     # BE-025, BE-041, BE-030, BE-044
│   ├── align.py  pairwise_service.py  insights.py  monitor.py  review.py                                # P2/P3
│   ├── augment.py  synth.py  simulate.py  replay.py                                                     # P3
│   ├── jobs.py                 # 08:E-1
│   ├── sandbox/                # 08:S-1, S-3 (factory.py, gate.py …)
│   └── wand/  __init__.py context.py session.py diagnose.py explain.py propose.py gaps.py align.py
│              structural.py loop.py confirm.py
├── infra/  __init__.py  stores/  __init__.py database_dataset_store.py database_run_store.py
│           database_trial_store.py database_judge_store.py database_ops_store.py database_wand_store.py rows.py
└── api/  __init__.py routes.py run_routes.py ops_routes.py wand_routes.py sse.py                         # BE-027 …
```

`D-161` places `sandbox.yaml` and `replay_mcp.py` under `evals/sandbox/`; `check_layout._check_structure` refuses a
folder named `sandbox` at the ability root. That placement belongs to 08 (`08:S-1`, `08:S-5`); 05 creates no file
there.

### 0.5 Shared test fakes (`tests/evals/fakes.py` is not allowed — fakes live in a folder)

`check_layout._check_tests` allows only the nine folder names, `__init__.py` and `conftest.py` directly under
`tests/evals/`. Shared fakes therefore live in **`tests/evals/services/fakes.py`** (created in BE-011 and extended by
later tasks) and are imported as `from tests.evals.services.fakes import …` (BE-001 creates
`tests/evals/__init__.py` and `tests/evals/services/__init__.py`). The fakes, with their exact behaviour:

| Fake | Implements | Behaviour |
|---|---|---|
| `FakeJudge(scores: list[float], *, fail: bool = False, labels: list[str] \| None = None)` | `JudgeCompleter` | returns `JudgeVerdict(score=scores[i % len(scores)], reasoning=f"r{i}")` on call `i`; with `labels`, returns the schema the caller asked for with `label=labels[i % len(labels)]`; `fail=True` raises `RuntimeError("judge down")`; counts calls in `.calls` and keeps prompts in `.prompts` |
| `FakeJudgeFactory(judge)` | `JudgeFactory` | `completer(model)` returns `judge` and appends `model` to `.models` |
| `FakeTrialAgent(script: dict[str, FakeTurn])` | `TrialAgent` | `chat_stream` yields the events of `script[utterance]` (`FakeTurn(response, tools=[(name, args, result)], error=None, sleep=0.0, products=[], citations=[], intents=[], artifacts=[], flags=[], model="m1")`); records `.metadata_seen`, `.released`, `.sessions` |
| `MemoryDatasetStore`, `MemoryRunStore`, `MemoryTrialStore`, `MemoryJudgeStore`, `MemoryOpsStore`, `MemoryWandStore` | the store ports of BE-011 | dict-backed; the same semantics as the database stores, including insert-or-ignore on `(run_id, case_id, trial_index)` and atomic counters under an `asyncio.Lock` |
| `FakeJobs` | `EvalJobs` | records `(kind, ref_id, owner, params)` in `.published`; `prepare()` records `("prepare", run_id, owner, {})`; `cancel()` returns `self.cancel_result` (default 0) |
| `FakeProgress` | `ProgressSink` | records every event in `.events` as `(owner, event)` |
| `FakeBundles` | `BundleSink` | keeps bundles in a dict; `write` returns `f"evals/runs/{run_id}/{trial_id}.json.gz"` |
| `FakeBlobs` | `EvalBlobs` | dict of key → `(bytes, content_type)` |
| `FakeAgentVersions(versions: dict[tuple[str, int], ResolvedAgent])` | `AgentVersions` | `resolve` returns the entry, raising the same errors as the real one |
| `FakeEmbedder(vectors: dict[str, list[float]])` | `Embedder` | `embed(texts)` returns `vectors[text]`, else `[0.0, 0.0]` |
| `ident(user_id="u1")` | — | `RequestIdentity(user_id=user_id)` |

Every async test uses `pytest.mark.asyncio` exactly as the existing `tests/user_agents/services/test_user_agents_service.py` does.

---
