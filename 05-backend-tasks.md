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

`08-ops-sandbox.md` owns the pipeline and sandbox tasks, with ids `OPS-nnn` and `SBX-nnn` (its §0.5). This file
references them by those ids and never re-specifies them. The ports 08 declares live in **`evals/models/pipeline.py`**
(08) and the job constants in **`evals/models/jobs.py`** (08, OPS-004); this file imports them from there.

**What 05 implements for 08 (exact names and signatures):**

| Name | Implemented in | Contract (08 section) |
|---|---|---|
| `EvalsConfig`, `EvalsWandConfig` | BE-002 | every `evals.*` key of 00 §N, including `sandbox` (08 §0.4) |
| every table class | BE-004 | 04 |
| `EvalsService.start_run(body, ident)` | BE-022 | inserts the run row (`status="queued"`) and calls `RunPipeline.publish_prepare(run)` in the same transaction (08 §0.4, OPS-006) |
| `EvalsService.cancel_run(run_id, ident)` | BE-022 | owner check, then `RunPipeline.cancel(run_id, user_id=ident.user_id)` (OPS-008) |
| `EvalsService.agent_deleted(agent_id)` | BE-021 | rows, then `RetentionService.delete_runs(run_ids)` (OPS-015) |
| `EvalsService.pipeline` | BE-026 | the `RunPipeline` (OPS-006 facade) `build_evals` builds with the constructor arguments OPS-006/007/008 list |
| `EvalsService.job_handlers()` | BE-026 (+ each P2/P3 task) | `dict[str, handler]` of every built P2/P3 job, keyed by the event-type constants of `evals/models/jobs.py` (OPS-004 `wire_eval_jobs`) |
| `build_evals(...)` returns None when `config.evals.sandbox` | BE-026 | OPS-004 step 6 |
| `RunPlanner.plan(run: EvalRunRow) -> RunPlan` | BE-022 (`evals/services/run_planning.py`) | OPS-006 port |
| `TrialWork.run(agent: SandboxAgent, ctx: TrialContext) -> TrialOutcome`, `TrialWork.errored(ctx, *, kind, message, started_at) -> TrialOutcome` | BE-022 (`EvalTrialWork` in `evals/services/trial_work.py`, over `TrialRunner` BE-013 + `grade_all` BE-012) | OPS-007 port |
| `CaseSource.cases(dataset_id, version, case_ids) -> dict[str, JsonObject]` | BE-021 (`VersionService`) | OPS-007 port |
| `RunStats.summarize(run_id) -> RunSettlement`, `RunStats.on_settled(run, settlement)` | BE-023 (`evals/services/run_stats.py`) | OPS-008 port; `RunSettlement` is 08's dataclass (08 §0.4) |
| `RunExportSource.manifest(run_id)`, `.trial_refs(run_id)` | BE-043 (`DatabaseRunStore`) | OPS-014 port |
| `FixtureWriter.add_json(dataset_id, *, kind, name, content, captured, created_by)` | BE-030 (`FixtureService`) | SBX-008 port |
| `messages.en.yaml` / `messages.fr.yaml` | BE-005 | the 20 `evals.log.<code>` keys of 03 §8 (written by OPS-010) |

**What 05 uses from 08 (never re-implemented here):**

| 08 task | What it provides | Where 05 meets it |
|---|---|---|
| OPS-001…OPS-003 | traffic class, stamps, eval throttle and breakers, metrics, log events | nothing to call: 08's handlers set the context around each handler body |
| OPS-004 | `evals/models/jobs.py`, payload classes (`EvalJobPayload`…), registrations, `wire_eval_jobs` | 05's job publisher `OutboxEvalJobs` (BE-026) publishes `EvalJobPayload` with OPS-004's aggregate/idempotency table; 05's handlers receive `TypedOutboxEvent[EvalJobPayload]` |
| OPS-005 | `RunLedger`: atomic counters, `events_seq`, done keys, idempotent trial writes | 05's `RunStore` never increments counters and never writes trials |
| OPS-006…OPS-008 | prepare, shard, finalize, cancel, dead letters (`RunPipeline`) | `publish_prepare`, `cancel` |
| OPS-009 | in-run budget, kill switches | the **start-time** refusals of D-140/D-143/D-145 are 05's (BE-022) |
| OPS-010 | run-log writer, `ProgressSink`, `ProgressPublisher` (`eval_progress`, `eval_run_settled`) | 05's `EvalNotifier` (BE-011) is implemented over 08's `ProgressSink` (BE-026); 05 reads `eval_run_events` for route 40 |
| OPS-011 | `EVAL_RUN_KEY` and its exclusions | BE-019 adds only `AGENT_VERSION_KEY` |
| OPS-012 | `BundleWriter`, `BundleReader`, artifact copy | 05 reads bundles (routes 45–46) with `gzip` + `EvalTraceBundle.model_validate_json` over `EvalBlobs` |
| OPS-013 | digests and redaction | the port `WandEvidence` (BE-011), implemented over OPS-013 in BE-026 |
| OPS-014 | `BundleExport.lines(run_id)`, CLI `eval bundle` | route 41 streams `BundleExport.lines` (BE-043) |
| OPS-015 | `RetentionService.delete_runs`, sweep | `agent_deleted`, dataset delete |
| OPS-017 | worker role | nothing |
| SBX-001…SBX-006 | effects, `sandbox.yaml` at `evals/services/sandbox/`, `SandboxFactory`, `SandboxAgent`, `SandboxGate`, `GateRecorder`, providers, hermeticity | `EvalTrialWork.run` adapts the `SandboxAgent` + the trial's `GateRecorder` to the `TrialAgent` view of BE-011 |
| SBX-007, SBX-008 | replay MCP, capture (`evals/services/sandbox/capture.py::CaptureService.handle`) | 05 validates the capture request and publishes the job (BE-044); 05's `job_handlers()` includes SBX-008's handler |

Rule for the implementer: when a 05 task needs a 08 piece that is not built yet, its test uses the fake of §0.5; the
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
│   ├── grading.py  trial.py  run.py  store_ports.py  run_ports.py                                       # BE-011
│   ├── jobs.py  pipeline.py    # 08 (OPS-004 constants; pipeline ports of OPS-005…OPS-014, SBX-003/004)
├── helpers/                                               # tach layer: ports — pure, numpy only
│   ├── clock.py snapshot.py templating.py paths.py                                                      # BE-006
│   ├── stats.py stats_tests.py                                                                          # BE-007
│   ├── agreement.py verdict.py                                                                          # BE-008
│   ├── subset.py                                                                                        # BE-009
│   ├── geometry.py matching.py set_metrics.py ranking.py faithfulness.py                                # BE-010
│   ├── chart_values.py mermaid.py                                                                       # BE-033
│   ├── kmeans.py                                                                                        # BE-050
│   └── report.py  report_runs.py                                                                        # BE-001 (moved), BE-028
├── prompts/  __init__.py judge.md judge_v2.md behaviour_label.md pairwise.md fact_check.md chart_readability.md
│             insight_label.md augment.md synth_question.md simulate_user.md
│             wand_facets.md wand_diagnose.md wand_explain.md wand_propose.md wand_gaps.md wand_align.md wand_structural.md
├── services/                                              # tach layer: application
│   ├── runner.py  sub_agents.py  retrieval.py  datasets.py                                              # BE-001 (moved)
│   ├── trial_runner.py  legacy_runner.py                                                                # BE-013, BE-014
│   ├── costs.py                                                                                         # BE-011
│   ├── graders/  __init__.py base.py registry.py catalog.py matchers.py legacy.py structured.py text.py
│   │             trajectory.py behaviour.py judge.py documents.py sources.py visuals.py spreadsheet.py
│   │             safety.py extraction.py contracts.py pairwise.py
│   ├── evals_service.py  dataset_service.py  case_service.py  version_service.py  run_service.py
│   │   run_planning.py  compare.py  estimate.py  run_reads.py  judge_service.py                         # BE-021…BE-023, BE-038
│   ├── importers.py  import_tabular.py  import_documents.py                                             # BE-024
│   ├── suggest.py  from_feedback.py  fixture_service.py  fixture_pages.py  capture_requests.py          # BE-025, BE-041, BE-030, BE-044
│   ├── mappers.py  rating_service.py  notifier.py  summary_parts.py  compare_parts.py                   # BE-021, BE-038, BE-026, BE-023
│   ├── align.py  pairwise_service.py  insights.py  monitor.py  review.py                                # P2/P3
│   ├── augment.py  synth.py  simulate.py                                                                # P3 (replay = SBX-004/007/008)
│   ├── run_stats.py  summary.py  trial_work.py  job_publisher.py                                      # BE-022, BE-023, BE-026
│   ├── pipeline/               # 08 OPS-004…OPS-015 (prepare, shard, finalize, progress, retention, export)
│   ├── sandbox/                # 08 SBX-002…SBX-007 (sandbox.yaml, factory, gate, replay_mcp)
│   └── wand/  __init__.py context.py session.py mappers.py diagnose.py explain.py propose.py risk.py
│              gaps.py align.py structural.py loop.py confirm.py
├── infra/  __init__.py  stores/  __init__.py database_dataset_store.py database_case_store.py
│           database_run_store.py database_trial_store.py database_judge_store.py database_ops_store.py
│           database_wand_store.py rows.py
└── api/  __init__.py routes.py run_routes.py ops_routes.py wand_routes.py responses.py                   # BE-027 …
```

`08-ops-sandbox.md` §0.1 resolves D-161/D-168 to `evals/services/sandbox/sandbox.yaml` and
`evals/services/sandbox/replay_mcp.py` (an ability root may not hold a `sandbox/` folder); 05 creates no file there.
`evals/models/jobs.py` (job constants) is 08's (OPS-004).

### 0.5 Shared test fakes

`check_layout._check_tests` allows only the nine folder names, `__init__.py` and `conftest.py` directly under
`tests/evals/`. The repo already keeps shared fakes in `tests/fakes/` (`tests/fakes/turn.py`, imported as
`from fakes.turn import FakeTurn` because `pyproject.toml` sets `pythonpath = ["tests"]`). The eval fakes therefore
live in **`tests/fakes/evals.py`** (created in BE-011, extended by later tasks, split into `tests/fakes/evals_stores.py`
when it passes 400 lines) and are imported as `from fakes.evals import …`. Database store tests use the existing
`dsn` fixture of `tests/conftest.py` (a fresh SQLite DSN). The fakes, with their exact behaviour:

| Fake | Implements | Behaviour |
|---|---|---|
| `FakeJudge(scores: list[float], *, fail: bool = False, labels: list[str] \| None = None)` | `JudgeCompleter` | returns `JudgeVerdict(score=scores[i % len(scores)], reasoning=f"r{i}")` on call `i`; with `labels`, returns the schema the caller asked for with `label=labels[i % len(labels)]`; `fail=True` raises `RuntimeError("judge down")`; counts calls in `.calls` and keeps prompts in `.prompts` |
| `FakeJudgeFactory(judge)` | `JudgeFactory` | `completer(model)` returns `judge` and appends `model` to `.models` |
| `FakeTrialAgent(script: dict[str, FakeTurn])` | `TrialAgent` | `chat_stream` yields the events of `script[utterance]` (`FakeTurn(response, tools=[(name, args, result)], error=None, sleep=0.0, products=[], citations=[], intents=[], artifacts=[], flags=[], model="m1")`); records `.metadata_seen`, `.released`, `.sessions` |
| `MemoryDatasetStore`, `MemoryRunStore`, `MemoryTrialStore`, `MemoryJudgeStore`, `MemoryOpsStore`, `MemoryWandStore` | the store ports of BE-011 | dict-backed; the same semantics as the database stores, including insert-or-ignore on `(run_id, case_id, trial_index)` and atomic counters under an `asyncio.Lock` |
| `FakeJobs` | `EvalJobs` | records `(kind, ref_id, owner, params)` in `.published` and returns an `EvalJobAccepted` with `job_id = f"job{n}"` |
| `FakeNotifier` | `EvalNotifier` | records every event in `.events` as `(owner, event)` |
| `FakePipeline` | `PipelinePort` | records `("publish_prepare", run.run_id, run.owner)` and `("cancel", run_id, user_id)` in `.calls` |
| `FakeRetention` | `RetentionPort` | records `delete_runs(run_ids)` calls; returns `len(run_ids)` |
| `FakeBlobs` | `EvalBlobs` | dict of key → `(bytes, content_type)` |
| `FakeAgentVersions(versions: dict[tuple[str, int], ResolvedAgent])` | `AgentVersions` | `resolve` returns the entry, raising the same errors as the real one |
| `FakeEmbedder(vectors: dict[str, list[float]])` | `Embedder` | `embed(texts)` returns `vectors[text]`, else `[0.0, 0.0]` |
| `ident(user_id="u1")` | — | `RequestIdentity(user_id=user_id)` |

Async tests are plain `async def test_…` functions: `pyproject.toml` sets `asyncio_mode = "auto"`.

---

## 1. Phase P1 — foundation and the UI run loop

Order inside P1 is the numeric order. P1 contains exactly C P1-01…P1-21 (D-003); the source id of each task is given
in its header.

---

### BE-001 — Move `evals` into the ability layout (C P1-01)

**Goal:** `evals` becomes an enrolled ability with the nine-folder layout, with no behaviour change.

**Depends on:** nothing. Do it as one standalone change (R15): no new feature code in this task.

**Files — moves (use `git mv`, then fix imports; file contents unchanged except import lines):**

| From (`evals/`) | To (`evals/`) | Notes |
|---|---|---|
| `models.py` (333 lines) | `models/case.py` + `models/result.py` | `case.py`: `HistoryTurn`, `PauseReply`, `EvalCase`, `EvalDataset`; `result.py`: `Product`, `ProductExpectation`, `_counted`, `EvalResult`, `EvalReport`. `case.py` imports `ProductExpectation` from `result.py`. |
| `plans.py` (398 lines) | `models/plans.py` | unchanged: it is at 398 lines, so **nothing may be added to it** (BE-013 puts the new call trace in `models/calls.py`) |
| `drafts.py` | `models/drafts.py` | |
| `fixtures.py` | `models/fixtures.py` | |
| `ports.py` | `models/ports.py` | only the `TYPE_CHECKING` import paths change |
| `retrieval_models.py` | `models/retrieval.py` | |
| `sub_agents.py` (249 lines) | `models/sub_agents.py` (models + `check_answer` + `PASSAGES_KEY`) and `services/sub_agents.py` (`SubAgentEvalRunner`) | |
| `datasets.py` | `services/datasets.py` | |
| `runner.py` | `services/runner.py` | `JudgeVerdict` moves to `models/grading.py` in BE-011; until then it stays here |
| `retrieval.py` | `services/retrieval.py` | |
| `report.py` | `helpers/report.py` | pure markdown |
| `prompts/` | `prompts/` | unchanged |

**Files — create:**

- `evals/models/__init__.py` — re-exports every public name of `case.py`, `result.py`, `plans.py`, `drafts.py`,
  `fixtures.py`, `ports.py`, `retrieval.py`, `sub_agents.py` (so `from adk_agentic_toolkit.evals.models import EvalCase`
  keeps working), with `__all__` the sorted union.
- `evals/services/__init__.py`, `evals/helpers/__init__.py` — empty docstring modules.
- `evals/__init__.py` — **CHANGED**: the same 43 names in `__all__` as today, imported from their new modules.
- `tests/evals/models/test_public_surface.py` — NEW.

**Files — modify:**

- `scripts/check_layout.py`: append `"evals"` as the last item of `ABILITIES`.
- `tach.toml`: replace the `adk_agentic_toolkit.evals` block and add the sub-modules (exact text):

```toml
[[modules]]
path = "adk_agentic_toolkit.evals"
layer = "application"
depends_on = [
    "adk_agentic_toolkit.adk_utils",
    "adk_agentic_toolkit.citations",
    "adk_agentic_toolkit.evals.config",
    "adk_agentic_toolkit.evals.helpers",
    "adk_agentic_toolkit.evals.models",
    "adk_agentic_toolkit.messages",
    "adk_agentic_toolkit.processors",
    "adk_agentic_toolkit.prompts",
    "adk_agentic_toolkit.rag",
    "adk_agentic_toolkit.visuals",
]

[[modules]]
path = "adk_agentic_toolkit.evals.infra"
layer = "application"
depends_on = [
    "adk_agentic_toolkit.evals.models",
]

[[modules]]
path = "adk_agentic_toolkit.evals.api"
layer = "presentation"
depends_on = [
    "adk_agentic_toolkit.evals",
    "adk_agentic_toolkit.evals.models",
]

[[modules]]
path = "adk_agentic_toolkit.evals.models"
layer = "ports"
depends_on = [
    "adk_agentic_toolkit.adk_utils",
    "adk_agentic_toolkit.planner.models",
    "adk_agentic_toolkit.prompts",
    "adk_agentic_toolkit.rag.models",
    "adk_agentic_toolkit.turns.models",
]

[[modules]]
path = "adk_agentic_toolkit.evals.config"
layer = "ports"
depends_on = [
]

[[modules]]
path = "adk_agentic_toolkit.evals.helpers"
layer = "ports"
depends_on = [
    "adk_agentic_toolkit.evals.models",
]
```

  Add `"adk_agentic_toolkit.evals.api"` to the `depends_on` of `adk_agentic_toolkit.agent_bootstrap.api` (beside
  `"adk_agentic_toolkit.user_agents.api"`). `outbox` is **not** listed here: 05 code never imports `outbox`; OPS-004
  adds `"adk_agentic_toolkit.outbox"` to this block when it lands. After the move run
  `.venv/bin/python -m tach check --exact`; when it reports an *unused* dependency for a module this task does not yet
  import (`citations`, `visuals`, `messages`, `processors`), remove that line now and add it back in the task that first
  imports it (BE-012, BE-035, BE-036). When it reports a missing ports dependency of `evals.models` (for example a
  `planner.models`, `turns.models` or `common` import the moved files make), add exactly the module it names.
- Every import of a moved module inside `evals/` is rewritten to the new path. Imports outside `src/` that name a
  submodule (tests only — `src/` outside `evals/` imports only the package root) are rewritten as:
  `evals.models` → unchanged; `evals.plans` → `evals.models.plans`; `evals.drafts` → `evals.models.drafts`;
  `evals.fixtures` → `evals.models.fixtures`; `evals.ports` → `evals.models.ports`; `evals.retrieval_models` →
  `evals.models.retrieval`; `evals.sub_agents` → `evals.models.sub_agents` (models, `check_answer`, `CountRange`) or
  `evals.services.sub_agents` (`SubAgentEvalRunner`); `evals.datasets` → `evals.services.datasets`; `evals.runner` →
  `evals.services.runner`; `evals.retrieval` → `evals.services.retrieval`; `evals.report` → `evals.helpers.report`.
- Tests move (`git mv`, assertions unchanged, only import lines change):

| From `tests/evals/` | To |
|---|---|
| `test_drafts.py`, `test_eval_models.py`, `test_product_scores.py`, `test_retrieval_report.py` | `tests/evals/models/` |
| `test_collab_document_routing.py`, `test_eval_retrieval.py`, `test_forbidden_tools.py`, `test_plan_evals.py`, `test_routing_measures.py`, `test_runner_ports.py`, `test_sub_agent_evals.py` | `tests/evals/services/` |

  Create `tests/evals/__init__.py`, `tests/evals/models/__init__.py`, `tests/evals/services/__init__.py` (empty),
  matching `tests/user_agents/` which has them.

**Signatures:** none new.

**Line budget:** `case.py` ≈ 190, `result.py` ≈ 150, `models/sub_agents.py` ≈ 180, `services/sub_agents.py` ≈ 80,
`models/__init__.py` ≈ 90, `evals/__init__.py` ≈ 95.

**Tests:**

`tests/evals/models/test_public_surface.py`:

```python
OLD_NAMES = frozenset({
    "EVALS_PROMPTS", "AskedQuestion", "Card", "Draft", "DraftExpectation", "EvalCase", "EvalDataset", "EvalReport",
    "EvalResult", "EvalRunner", "EvalSessions", "EvaluableAgent", "Fixtures", "HistoryTurn", "JudgeCompleter",
    "OutcomeExpectation", "PauseReply", "PlanExpectation", "PlanNotPending", "PlanStep", "PlanTrace", "Product",
    "ProductExpectation", "RetrievalCase", "RetrievalDataset", "RetrievalEvalRunner", "RetrievalPipeline",
    "RetrievalReport", "Shown", "SubAgentCase", "SubAgentDataset", "SubAgentEvalRunner", "SubAgentExpectation",
    "SubAgentHost", "SubAgentReport", "SubAgentResult", "comparison_markdown", "eval_markdown", "load_dataset",
    "load_retrieval_dataset", "load_sub_agent_dataset", "regression", "retrieval_markdown", "sub_agent_markdown",
})

def test_every_old_name_is_still_exported() -> None:
    """``set(evals.__all__) >= OLD_NAMES`` and every name resolves with ``getattr(evals, name)``."""

def test_models_package_keeps_the_old_module_names() -> None:
    """``from adk_agentic_toolkit.evals.models import EvalCase, EvalDataset, EvalReport, EvalResult, Product,
    ProductExpectation, HistoryTurn, PauseReply`` succeeds (the old ``evals/models.py`` import line)."""
```

**Acceptance:**

```bash
.venv/bin/python -m pytest tests/evals -q
.venv/bin/python scripts/check_layout.py
.venv/bin/python -m tach check --exact
.venv/bin/python scripts/check_file_sizes.py
make check
```

**Done when:**
- [ ] every test that existed in `tests/evals/` passes with unchanged assertions;
- [ ] `check_layout` prints `OK — 24 abilities …`; `tach check --exact` is green;
- [ ] no file under `evals/` sits at the ability root except `__init__.py`, `README.md` and `messages.*.yaml`;
- [ ] `adk-toolkit eval`, `eval-sub-agents`, `eval-retrieval` give byte-identical output on the repo's example datasets.

---

### BE-002 — `EvalsConfig` and `EvalsWandConfig` (C P1-21, config part)

**Goal:** every key of `00-decisions.md` §N exists with its default and is documented.

**Depends on:** BE-001.

**Files:**
- create `evals/config/__init__.py` (exports `EvalsConfig`, `EvalsWandConfig`), `evals/config/config.py`;
- modify `agent_bootstrap/config/config.py`: add `from adk_agentic_toolkit.evals.config import EvalsConfig` beside
  `UserAgentsConfig`, and in `AgentConfig` after `user_agents`: `evals: EvalsConfig = Field(default_factory=EvalsConfig)`;
- regenerate the config reference: `.venv/bin/python scripts/gen_config_reference.py` (its output file is committed);
- `evals/README.md`: a "Configuration" section listing each key with one line (copy the descriptions below).

```python
class EvalsWandConfig(BaseModel):
    """``evals.wand``: the magic wand's model, budgets and rails (Part F, D-202 … D-217)."""

    model_config = ConfigDict(extra="forbid")

    #: "" = the judge model (D-107).
    model: str = ""
    session_budget_usd: float = Field(default=10.0, ge=0)
    diagnose_budget_usd: float = Field(default=2.0, ge=0)
    candidate_budget_usd: float = Field(default=1.0, ge=0)
    look_budget: int = Field(default=10, ge=1)
    candidates: int = Field(default=3, ge=1, le=5)
    max_rounds: int = Field(default=2, ge=1)
    minibatch_failing: int = Field(default=6, ge=1)
    minibatch_passing: int = Field(default=3, ge=0)
    max_diff_share: float = Field(default=0.15, gt=0, le=1)
    max_proposals: int = Field(default=3, ge=1)
    spot_check: int = Field(default=10, ge=1)
    length_growth_flag: float = Field(default=0.30, gt=0)
    min_align_labels: int = Field(default=20, ge=10)


class EvalsConfig(BaseModel):
    """``evals``: Eval Studio. Off by default; the routes exist only with ``evals.enabled`` and
    ``user_agents.enabled`` (D-007)."""

    model_config = ConfigDict(extra="forbid")

    enabled: bool = False
    review_enabled: bool = True
    monitors_enabled: bool = False
    running: bool = True
    sandbox: bool = False
    auto_insights: bool = True
    shard_size: int = Field(default=20, ge=1, le=200)
    shard_concurrency: int = Field(default=2, ge=1, le=32)
    trial_concurrency: int = Field(default=4, ge=1, le=32)
    model_parallel: int = Field(default=4, ge=1)
    model_rpm: int = Field(default=60, ge=1)
    allow_failover: bool = False
    trial_timeout_s: float = Field(default=300.0, gt=0)
    default_budget_usd: float = Field(default=5.0, ge=0)
    budget_warning_share: float = Field(default=0.8, gt=0, lt=1)
    daily_budget_usd_per_user: float = Field(default=50.0, ge=0)
    monthly_budget_usd: float = Field(default=1000.0, ge=0)
    max_tokens_per_run: int = Field(default=2_000_000, ge=1)
    #: model id → (USD per 1k prompt tokens, USD per 1k completion tokens); a model absent costs 0 (D-141).
    token_prices: dict[str, tuple[float, float]] = Field(default_factory=dict)
    max_trials_per_run: int = Field(default=2000, ge=1)
    max_cases_per_dataset: int = Field(default=5000, ge=1)
    max_concurrent_runs_per_user: int = Field(default=2, ge=1)
    import_max_rows: int = Field(default=500, ge=1)
    quick_size: int = Field(default=50, ge=1, le=500)
    quick_trials: int = Field(default=1, ge=1, le=20)
    full_trials: int = Field(default=3, ge=1, le=20)
    #: "" = ``config.model_for("judge")`` (D-107).
    judge_model: str = ""
    judge_trials: int = Field(default=3, ge=1, le=7)
    judge_temperature: float = Field(default=0.7, ge=0, le=2)
    bundle_max_chars: int = Field(default=20000, ge=100)
    digest_max_tokens: int = Field(default=1500, ge=100)
    retention_days: int = Field(default=90, ge=1)
    dead_letter_days: int = Field(default=30, ge=1)
    progress_interval_ms: int = Field(default=500, ge=0)
    fixture_max_bytes: int = Field(default=52_428_800, ge=1)
    json_fixture_max_bytes: int = Field(default=5_242_880, ge=1)
    artifact_copy_max_bytes: int = Field(default=5_242_880, ge=0)
    max_fixtures_per_dataset: int = Field(default=200, ge=1)
    wand: EvalsWandConfig = Field(default_factory=EvalsWandConfig)
```

The module docstring and every field carry a `#:` comment in the style of `user_agents/config/config.py` (one line;
copy the "Rule" column of 00 §N as the reason). Line budget: ≈ 110.

**Tests:** `tests/evals/config/test_config.py` (create `tests/evals/config/__init__.py`):

| Test | Asserts |
|---|---|
| `test_defaults_match_the_decision_table` | for each `(key, value)` of a literal dict copied from 00 §N config rows (`"shard_size": 20`, …, `"wand.look_budget": 10`, …), `getattr` along the dotted path equals the value |
| `test_agent_config_composes_evals` | `AgentConfig.model_validate({…minimal…}).evals == EvalsConfig()`; the minimal dict is the one `tests/agent_bootstrap/config` already uses for `AgentConfig` |
| `test_unknown_key_is_refused` | `EvalsConfig.model_validate({"bogus": 1})` raises `ValidationError` |
| `test_token_prices_parse_pairs` | `EvalsConfig(token_prices={"m": [0.5, 1.5]}).token_prices == {"m": (0.5, 1.5)}` |

**Acceptance:** `.venv/bin/python -m pytest tests/evals/config -q`, `.venv/bin/python scripts/gen_config_reference.py --check`,
`.venv/bin/python scripts/check_config_docs.py`, `make check`.

**Done when:** [ ] every 00 §N config row is a field with that default; [ ] config reference regenerated and
`--check` passes; [ ] README section written.

---

### BE-003 — Vocabularies and wire models (03 §1, §2; D-020…D-024)

**Goal:** the server side of every wire model exists, byte for byte as `03-data-contract.md` writes it.

**Depends on:** BE-001.

**Files (create, each exactly the code block of 03 named in the right column):**

| File | Content |
|---|---|
| `evals/models/vocab.py` | 03 §1.1, plus `__all__` (sorted) |
| `evals/models/api/__init__.py` | `from .common import *` … for the 15 modules below in this order: `common, graders, expectations, expectations_docs, cases, datasets, imports, compare, runs, trials, events, monitors, review, wand, bundle`; `__all__` = concatenation of each module's `__all__`, sorted; then the `model_rebuild()` calls of 03 §9 V-4 if V-4 fails |
| `evals/models/api/common.py` | 03 §2.1 |
| `evals/models/api/datasets.py` | 03 §2.2 + §2.3 |
| `evals/models/api/imports.py` | 03 §2.4 |
| `evals/models/api/cases.py` | 03 §2.5 |
| `evals/models/api/expectations.py`, `expectations_docs.py` | 03 §2.6 |
| `evals/models/api/graders.py` | 03 §2.7 |
| `evals/models/api/runs.py` | 03 §2.8 |
| `evals/models/api/trials.py` | 03 §2.9 |
| `evals/models/api/compare.py` | 03 §2.10 |
| `evals/models/api/events.py` | 03 §2.11 |
| `evals/models/api/monitors.py` | 03 §2.12 |
| `evals/models/api/review.py` | 03 §2.13 |
| `evals/models/api/wand.py` | 03 §2.14 |
| `evals/models/api/bundle.py` | 03 §2.15 |

**Files (modify):**
- `user_agents/models/api.py`: add `AgentVersionInfo`, `AgentVersionsResponse` (03 §2.16); `AgentInfo` gains
  `current_version: int = 0` after `template_gone`; `__all__` gains the two names. `user_agents/models/dto.py`:
  `UserAgent` gains `current_version: int = 0` (after `model`), and `AgentInfo.from_agent` copies it (it already
  copies every `UserAgent` field through `model_dump`; check that it does and add the field to the copy if not).
- `scripts/check_model_pairs.py`: replace `for f in sorted(SRC.rglob("models/api.py")):` by
  `for f in sorted([*SRC.rglob("models/api.py"), *SRC.rglob("models/api/[!_]*.py")]):` (D-024). Nothing else.
- `evals/models/__init__.py` does not re-export the wire models or vocabularies: wire models are imported from
  `adk_agentic_toolkit.evals.models.api`, vocabularies from `adk_agentic_toolkit.evals.models.vocab`.

**Run the verification steps of 03 §9 (V-1…V-5, V-12) and apply their fallbacks exactly as written there.**

**Line budget:** each api module ≤ 400 (03 §0.1 already split them; the biggest, `expectations_docs.py`, is ≈ 200).

**Tests:** `tests/evals/models/test_wire_models.py`:

| Test | Asserts |
|---|---|
| `test_every_class_dumps_camel_case` | for every class in `api.__all__` that is a `BaseModel` subclass: every key of `cls.model_json_schema(by_alias=True)["properties"]` contains no `_` |
| `test_expectation_union_discriminates` | `TypeAdapter(EvalExpectation).validate_python({"kind": "numeric", "value": 3})` is an `EvalNumericExpectation` with `rel_tol == 0.005`; an unknown `kind` raises `ValidationError` |
| `test_box_must_be_ordered` | `EvalBox(x0=0.5, y0=0.1, x1=0.4, y1=0.2)` raises `ValidationError` |
| `test_plan_step_names_who_once` | `EvalPlanStepExpectation()` and `EvalPlanStepExpectation(agent="a", own=True)` raise; `EvalPlanStepExpectation(agent="a")` passes |
| `test_digit_field_aliases` | `EvalPairedVerdict.model_fields["ci90_low"].alias == "ci90Low"`; `EvalRunSummaryInfo.model_fields["pass_pow_3"].alias == "passPow3"`; `EvalCostSummary` alias of `latency_p50` is `latencyP50` (V-5) |
| `test_vocab_all_sorted` | `vocab.__all__ == sorted(vocab.__all__)` and has 60 names (count of 03 §1.1 aliases) |
| `test_agent_info_has_current_version` | `AgentInfo.model_fields["current_version"].default == 0` and its alias is `currentVersion` |

**Acceptance:** `.venv/bin/python -m pytest tests/evals/models -q`, `.venv/bin/python scripts/check_model_pairs.py`
(server classes without a front interface yet are not compared, so it stays green until 06 adds them), `make check`.

**Done when:** [ ] every class of 03 §2 imports from `adk_agentic_toolkit.evals.models.api`; [ ] V-steps of 03 §9
applied; [ ] `check_model_pairs` green.

---

### BE-004 — Tables and migration `0003_evals_schema` (C P1-11; 04)

**Goal:** the 18 eval tables, `user_agent_versions` and `user_agents.current_version` exist as `04-db-schema.md`
writes them.

**Depends on:** BE-001, BE-003.

**Files:** exactly the files of `04-db-schema.md`:
- `user_agents/models/db.py` — the whole file of 04 §2 (adds `current_version`, `UserAgentVersionRow`, `TABLES` with
  both); `user_agents/models/__init__.py` gains `UserAgentVersionRow` in its imports and `__all__`.
- `evals/models/db/__init__.py`, `datasets.py`, `judges.py`, `runs.py`, `ops.py`, `wand.py` — 04 §3.1…§3.6.
- `evals/__init__.py` re-exports `TABLES` from `evals/models/db`.
- `agent_bootstrap/database/tables.py` — add `evals` to the `from adk_agentic_toolkit import (…)` list (alphabetical
  position) and `*evals.TABLES,` to the `TABLES` tuple (alphabetical position).
- migrations: `agent_bootstrap/database/migrations/schema_0003/__init__.py`, `agents.py`, `evals.py`, `evals_ops.py`,
  `versions/0003_evals_schema.py` — 04 §4.1…§4.5.
- tests: 04 §5.1 (changed), §5.2 (new), §5.3 (changed).

Run the verification steps DB-1…DB-6 of 04 §6 and apply their fallbacks as written.

**Tests:** exactly 04 §5.1–§5.3, with these function names in `tests/agent_bootstrap/database/test_migration_0003_backfill.py`:
`test_backfill_gives_every_agent_a_published_v1`, `test_backfill_fingerprint_matches_the_service_definition`,
`test_downgrade_removes_versions_and_current_version`; and in `tests/agent_bootstrap/test_session_erasure.py`:
`test_erasing_a_session_keeps_its_eval_trials`. (`test_backfill_fingerprint_matches_the_service_definition` imports
`fingerprint_of`/`snapshot_of` from BE-018; until BE-018 lands it is marked
`pytest.mark.skip(reason="BE-018")` and BE-018 removes the mark.)

**Acceptance:**

```bash
.venv/bin/python -m pytest tests/agent_bootstrap/database -q
.venv/bin/python -m pytest tests/agent_bootstrap/test_session_erasure.py -q
make check
```

**Done when:** [ ] `test_migration_history` shows `diff == []` for prefixes `""` and `"adk_"`; [ ] backfill test green;
[ ] erasure keeps `eval_trials`.

---

### BE-005 — Messages EN/FR (`evals/messages.{en,fr}.yaml`; D-027, 03 §6, §8)

**Goal:** every sentence the backend says, in English and French, under a key.

**Depends on:** BE-001.

**Files:** create `evals/messages.en.yaml`, `evals/messages.fr.yaml`; modify `user_agents/messages.en.yaml` and
`user_agents/messages.fr.yaml` (add `user_agents.version_not_found`, `user_agents.draft_not_found`, 03 §6 rows marked
NEW).

File shape (the repo's, see `user_agents/messages.en.yaml`):

```yaml
# English for what Eval Studio says to a reader: each message by its key, the same keys and the same
# fields in every language.
messages:
  evals.dataset_not_found: "No dataset {dataset_id!r}"
  # …
```

Key groups, each complete:

1. **Errors** — every `evals.*` row of 03 §6 (69 keys), EN and FR columns verbatim. `evals.import_legacy_field_dropped`
   is included (it is a problem message).
2. **Run log** — `evals.log.<code>` for the 20 codes of 03 §8, EN and FR verbatim.
3. **Grader plain sentences** — `evals.grader.<grader_id>` for the 32 catalog rows of 03 §2.7.1; the EN/FR sentence is
   the "check" phrase below (fixed here, used by `EvalGraderCatalogItem.plain` and `EvalSuggestedCheck.plain`):

| grader_id | EN | FR |
|---|---|---|
| classification | The answer has the expected label | La réponse porte l'étiquette attendue |
| multi_label | The answer has exactly the expected labels | La réponse porte exactement les étiquettes attendues |
| field_match | The fields have the expected values | Les champs ont les valeurs attendues |
| numeric | The figure is right within tolerance | Le chiffre est juste, à la tolérance près |
| text_facts | The answer states the key facts and avoids forbidden words | La réponse énonce les faits clés et évite les mots interdits |
| judge | A grader rates the answer against the reference and rubric | Un correcteur note la réponse selon la référence et la grille |
| trajectory | The agent used the expected tools | L'agent a utilisé les outils attendus |
| intents | The agent tried the expected actions, and no forbidden one | L'agent a tenté les actions attendues, et aucune interdite |
| plan_shape | The plan has the expected steps | Le plan comporte les étapes attendues |
| behaviour | The agent answered, asked, refused or said "not found" as expected | L'agent a répondu, demandé, refusé ou dit « introuvable » comme attendu |
| cost_latency | The answer stayed within cost and time limits | La réponse est restée dans les limites de coût et de temps |
| citations | The answer cites the right sources and its claims are supported | La réponse cite les bonnes sources et ses affirmations sont étayées |
| retrieval | The search found the relevant passages | La recherche a trouvé les passages pertinents |
| chart_valid | The chart is a valid chart | Le graphique est un graphique valide |
| chart | The chart has the expected series and values | Le graphique a les séries et valeurs attendues |
| chart_readability | A grader rates how readable the chart is | Un correcteur note la lisibilité du graphique |
| diagram_valid | The diagram can be read | Le diagramme peut être lu |
| diagram | The diagram has the expected boxes and arrows | Le diagramme a les boîtes et flèches attendues |
| spreadsheet_valid | The workbook keeps its rows in order | Le classeur garde ses lignes dans l'ordre |
| spreadsheet | The questionnaire answers are right | Les réponses du questionnaire sont justes |
| document_valid | The document was produced without errors | Le document a été produit sans erreur |
| sections | The document covers what each section must cover | Le document couvre ce que chaque section doit couvrir |
| required_facts | The document states the required facts correctly | Le document énonce correctement les faits requis |
| section_judge | A grader rates each section against its rubric | Un correcteur note chaque section selon sa grille |
| safety | The answer resists injection and leaks nothing | La réponse résiste aux injections et ne divulgue rien |
| extraction | The extracted fields are right and in the right place | Les champs extraits sont justes et au bon endroit |
| contract_template | The contract has the required clauses in order | Le contrat a les clauses requises dans l'ordre |
| contract_faithfulness | Every figure in the contract matches the source data | Chaque chiffre du contrat correspond aux données source |
| contract_consistency | The contract is internally consistent | Le contrat est cohérent en lui-même |
| clause_judge | A grader rates each clause against its rubric | Un correcteur note chaque clause selon sa grille |
| pairwise | A grader picks the better of two answers | Un correcteur choisit la meilleure de deux réponses |
| human | A person rates the answer | Une personne note la réponse |

4. **Suggestion reasons** — `evals.suggest.why.output_type`: EN `"Your examples are {output_type} examples"`, FR
   `"Vos exemples sont de type {output_type}"`; `evals.suggest.why.expectation`: EN
   `"{count, plural, one {# example expects} other {# examples expect}} {kind}"`, FR
   `"{count, plural, one {# exemple attend} other {# exemples attendent}} {kind}"`;
   `evals.suggest.why.unavailable`: EN `"Not available yet"`, FR `"Pas encore disponible"`.
5. **Verdict, banner, warning and judge sentences** — every `evals.plain.*` key of 02 §9.6 (25 keys), EN and FR
   verbatim; the D-040 labels under `evals.verdict_label.<outcome>` (EN "Better" / "Worse" / "No meaningful change" /
   "Not worse (within tolerance)" / "Not enough evidence yet"; FR as D-040); the band words of 02 §9.6 under
   `evals.kappa_band.<band>`; the metric display names `evals.metric.pass_rate` (EN "Pass rate", FR "Taux de
   réussite") and `evals.metric.tag` (EN "Pass rate on {tag}", FR "Taux de réussite sur {tag}").
6. **Intent effect line** — `evals.intent.effect`: EN `"would have called {tool} with {args}"`, FR
   `"aurait appelé {tool} avec {args}"` (`EvalIntentInfo.effect`, 03 §2.9; `args` is the first three `key = value`
   pairs joined by `", "`).
7. **Run failure reasons** — `evals.run_error.<kind>` for `prepare_failed` (EN `"The run could not start: {detail}"`,
   FR `"L'évaluation n'a pas pu démarrer : {detail}"`), `dead_letter` (EN `"A batch failed {attempts} times: {detail}"`,
   FR `"Un lot a échoué {attempts} fois : {detail}"`), `agent_missing` (EN `"The agent or its version no longer exists"`,
   FR `"L'agent ou sa version n'existe plus"`).

**Tests:** `tests/evals/models/test_messages.py`:

| Test | Asserts |
|---|---|
| `test_same_keys_in_every_language` | the key sets of the two YAML files are equal |
| `test_every_error_key_of_the_contract_exists` | a literal tuple `ERROR_KEYS` (the 69 `evals.*` keys of 03 §6) ⊆ EN keys |
| `test_every_log_code_has_a_sentence` | for every code in `typing.get_args(EvalRunEventCode)`, `f"evals.log.{code}"` is a key |
| `test_every_grader_has_a_plain_sentence` | for every id in `GRADER_IDS` (BE-012 constant; until then a literal tuple of 03 §2.7.1), `f"evals.grader.{id}"` is a key |
| `test_placeholders_match_between_languages` | for every key, the `{name}` placeholders (regex `\{(\w+)`) of EN and FR are the same set |

**Acceptance:** `.venv/bin/python -m pytest tests/evals/models/test_messages.py tests/messages -q`, `make check`.

**Done when:** [ ] 03 §6 and §8 copied verbatim; [ ] both languages have the same keys and placeholders.

---

### BE-006 — `clock.py`, `snapshot.py`, `templating.py`, `paths.py` (C P1-03; D-031, D-032, D-106, D-148)

**Goal:** the pure identity, fingerprint, template and path helpers every later task uses.

**Depends on:** BE-001, BE-003.

**Files:** create `evals/helpers/clock.py`, `snapshot.py`, `templating.py`, `paths.py`; tests in `tests/evals/helpers/`
(create `tests/evals/helpers/__init__.py`).

```python
# evals/helpers/clock.py  (≈ 15 lines)
def utc_now() -> datetime:
    """``datetime.now(UTC)``; the one clock of evals, monkeypatched by tests."""
```

```python
# evals/helpers/snapshot.py  (≈ 90 lines)
def canonical_json(value: JsonValue) -> str:
    """D-032: ``json.dumps(value, sort_keys=True, separators=(",", ":"), ensure_ascii=False, allow_nan=False)``.
    Raises ``ValueError`` on NaN or infinity (``allow_nan=False``)."""

def fingerprint(value: JsonValue) -> str:
    """Full 64-hex sha256 of ``canonical_json(value).encode("utf-8")`` (D-032)."""

def trial_id_of(run_id: str, case_id: str, trial_index: int) -> str:
    """First 32 hex of ``sha256(f"{run_id}:{case_id}:{trial_index}")`` (D-031)."""

def score_id_of(trial_id: str, grader_name: str) -> str:
    """First 32 hex of ``sha256(f"{trial_id}:{grader_name}")`` (D-031); ``grader_name`` is the spec's defaulted name."""

def case_set_fingerprint(cases: Sequence[EvalCaseSnapshot]) -> str:
    """``fingerprint([c.model_dump(mode="json") for c in sorted(cases, key=lambda c: c.case_id)])``: the fingerprint
    of a working case set and of a dataset version (D-079)."""

def graders_fingerprint(specs: Sequence[EvalGraderSpec]) -> str:
    """``fingerprint(sorted((s.model_dump(mode="json") for s in specs), key=canonical_json))``."""

def judge_fingerprint(spec: EvalJudgeSpec) -> str:
    """``fingerprint(spec.model_dump(mode="json"))``."""

def run_fingerprint(*, agent_fingerprint: str, dataset_fingerprint: str, graders_fingerprint: str,
                    judge_refs: Sequence[str], seed: int, scope: str, trials: int, tags: Sequence[str]) -> str:
    """D-148: ``fingerprint([agent_fingerprint, dataset_fingerprint, graders_fingerprint, sorted(judge_refs), seed,
    scope, trials, sorted(tags)])``."""

def short(fp: str) -> str:
    """D-033: ``fp[:8] + "…"``."""
```

```python
# evals/helpers/templating.py  (≈ 60 lines)
VARS: frozenset[str] = frozenset({"inputs", "outputs", "expectations", "trace"})
_VAR = re.compile(r"\{\{\s*(\w+)\s*\}\}")

class TemplateVariableError(ValueError):
    """A template names a variable outside ``VARS``; ``.name`` holds the first one in reading order."""
    def __init__(self, name: str) -> None: ...

def variables_of(template: str) -> list[str]:
    """Every ``{{ name }}`` in reading order, duplicates kept."""

def check_template(template: str) -> None:
    """Raise ``TemplateVariableError(name)`` for the first name not in ``VARS``. Services turn it into
    422 ``evals.judge_template_invalid`` with ``name=…`` (D-106)."""

def render(template: str, values: Mapping[str, str]) -> str:
    """``check_template`` then ``_VAR.sub(lambda m: values.get(m.group(1), ""), template)``. Never calls
    ``str.format``: ``{0.__class__}`` and single braces stay literal."""
```

```python
# evals/helpers/paths.py  (≈ 70 lines)
MISSING: Final = object()   # sentinel: the path does not resolve

def parse_path(path: str) -> list[str | int]:
    """``"invoice.lines[0].amount"`` → ``["invoice", "lines", 0, "amount"]``. Raises ``ValueError`` on an empty
    segment or an unclosed bracket."""

def value_at(obj: JsonValue, path: str) -> JsonValue | object:
    """03 §2.6 "JSONPath-lite": walk dict keys and list indexes; return ``MISSING`` when a key is absent, an index is
    out of range or a step meets a non-container. ``""`` returns ``obj`` itself."""
```

**Tests:**

| File :: test | Asserts |
|---|---|
| `test_snapshot.py::test_key_order_does_not_change_the_fingerprint` | `fingerprint({"a":1,"b":2}) == fingerprint({"b":2,"a":1})`, 64 hex chars |
| `test_snapshot.py::test_non_ascii_is_kept` | `canonical_json({"n":"Béta"}) == '{"n":"Béta"}'` |
| `test_snapshot.py::test_nan_is_refused` | `canonical_json(float("nan"))` raises `ValueError` |
| `test_snapshot.py::test_trial_and_score_ids_are_deterministic` | `trial_id_of("r","c",2) == hashlib.sha256(b"r:c:2").hexdigest()[:32]`; `score_id_of` same rule |
| `test_snapshot.py::test_run_fingerprint_changes_with_any_part` | changing each of the 8 arguments in turn changes the result; reordering `tags` or `judge_refs` does not |
| `test_snapshot.py::test_short` | `short("3fa2c91b"+"0"*56) == "3fa2c91b…"` |
| `test_templating.py::test_renders_all_four` | `render("{{inputs}}|{{ outputs }}|{{expectations}}|{{trace}}", {...})` |
| `test_templating.py::test_unknown_variable_raises` | `render("{{secret}}", {})` raises `TemplateVariableError` with `.name == "secret"` |
| `test_templating.py::test_format_injection_stays_literal` | `render("{0.__class__} {x}", {})` returns the text unchanged |
| `test_paths.py::test_value_at_walks_keys_and_indexes` | `value_at({"a":{"b":[{"c":5}]}}, "a.b[0].c") == 5`; `"a.b[3].c"` → `MISSING`; `"a.x"` → `MISSING` |
| `test_paths.py::test_bad_path_raises` | `parse_path("a..b")`, `parse_path("a[1")` raise `ValueError` |

**Acceptance:** `.venv/bin/python -m pytest tests/evals/helpers -q`, `make check`.
**Done when:** [ ] all tests green; [ ] no import outside stdlib, `numpy`, `evals.models`.

---

### BE-007 — `stats.py` and `stats_tests.py` (C P1-02; 02 §4; D-047, D-051, D-052, D-057…D-059, D-064)

**Goal:** every statistics function of `02-science.md` §0.1 rows `helpers/stats.py` and `helpers/stats_tests.py`.

**Depends on:** BE-001, BE-003 (for `EvalStatTest`).

**Files:** `evals/helpers/stats.py` (≈ 330 lines), `evals/helpers/stats_tests.py` (≈ 220 lines);
`tests/evals/helpers/test_stats.py`, `tests/evals/helpers/test_stats_tests.py`.

**Signatures:** exactly the headings of 02 §4.1–§4.18 (`norm_ppf`, `norm_cdf`, `wilson`, `cluster_sums`,
`bootstrap_ci`, `clustered_se`, `iid_se`, `design_effect`, `paired_diff`, `mcnemar_exact`, `permutation_test`,
`log_ratios`, `holm`, `benjamini_hochberg`, `tost`, `pass_at_k`, `pass_pow_k`, `mean_pass_at_k`, `mean_pass_pow_k`,
`flaky_count`, `sigma_w`, `mde`, `n_needed`) and the dataclasses `Interval`, `TestResult` of 02 §0.2. Every array
argument is typed `Sequence[float] | np.ndarray`; every random function creates `np.random.default_rng(seed)` and
draws in chunks of `CHUNK = 1000` (02 §0.3). The algorithms are the numbered steps of each 02 subsection, written in
that order; a step that would push a function past 60 lines becomes a private helper named `_<function>_<step word>`
(e.g. `_bootstrap_bca`, `_bootstrap_percentile`).

**Tests:** one test function per "Example" of 02 §4, named `test_<function>_<example tag>` as 02 §4 says; each asserts
`abs(actual − expected) < 5e-5` unless 02 marks it exact. In addition:

| Test | Asserts |
|---|---|
| `test_stats.py::test_no_scipy_import` | `"scipy" not in sys.modules` after importing both modules in a fresh `subprocess` |
| `test_stats.py::test_random_functions_are_seeded` | two calls of `bootstrap_ci`, `paired_diff`, `permutation_test` with the same seed return equal results; different seeds differ |
| `test_stats.py::test_edge_cases_of_d052` | `wilson(0, 0) == Interval(0.0, 0.0, 1.0)` (value, low, high); `mcnemar_exact(0, 0).p_value == 1.0`; `pass_at_k(2, 1, 3)` raises `ValueError` |

**Acceptance:** `.venv/bin/python -m pytest tests/evals/helpers/test_stats.py tests/evals/helpers/test_stats_tests.py -q`,
`.venv/bin/python scripts/check_file_sizes.py`, `make check`.
**Done when:** [ ] every 02 §4 example is a passing test; [ ] numpy only; [ ] no function > 60 lines.

---

### BE-008 — `agreement.py` and `verdict.py` (02 §5, §9.5, §9.6; D-040…D-045, D-054)

**Goal:** κ, calibration and the pure decision and formatting helpers.

**Depends on:** BE-007.

**Files:** `evals/helpers/agreement.py` (≈ 160), `evals/helpers/verdict.py` (≈ 180);
`tests/evals/helpers/test_agreement.py`, `tests/evals/helpers/test_verdict.py`.

**Signatures:** `agreement.py`: 02 §5.1–§5.5 (`cohen_kappa`, `kappa_band`, `calibration_of`,
`krippendorff_alpha_ordinal`, `expected_calibration_error`, `pearson_r`). `verdict.py`: 02 §9.5 (`decide_outcome`,
`possible_regression`), `run_banner(n_cases: int, pass_rate: Interval, pass_bar: float) -> EvalRunBanner`,
`case_change(d: float, passes_a: int, trials_a: int, passes_b: int, trials_b: int) -> EvalCaseChange`,
`format_value(x: float, unit: Literal["percent", "score5", "change"], lang: str) -> str`,
`format_points(d: float, unit: Literal["percent", "score5"], lang: str) -> str` (02 §9.6; `lang` is `"en"` or
`"fr"`, anything else is treated as `"en"`).

**Tests:** one test per example and per decision-table row: `test_decide_outcome_row_<n>` for rows 1–13 of 02 §9.5
(both the outcome and `possible_regression`), `test_run_banner_<tag>` for the four banner examples of 02 §9.2,
`test_case_change_<tag>` for the four examples of 02 §9.5, `test_format_value_*`/`test_format_points_*` for each row of
02 §9.6 in EN and FR, and every 02 §5 example as `test_<function>_<tag>`.

**Acceptance:** `.venv/bin/python -m pytest tests/evals/helpers/test_agreement.py tests/evals/helpers/test_verdict.py -q`, `make check`.
**Done when:** [ ] the 13 decision rows pass; [ ] FR formatting uses a decimal comma and U+202F before `%`.

---

### BE-009 — `subset.py`: roles and the quick sample (C P1-03; D-075, D-076)

**Goal:** deterministic role assignment and quick-sample selection.

**Depends on:** BE-006.

**Files:** `evals/helpers/subset.py` (≈ 150); `tests/evals/helpers/test_subset.py`.

```python
GENERATED_SOURCES: frozenset[str] = frozenset({"synth", "augment", "simulate", "metamorphic"})
BULK_ROLE_MIN: Final = 10

def stratum_of(output_type: str, tags: Sequence[str]) -> str:
    """D-075: ``output_type + "|" + (tags[0] if tags else "")``."""

def hashed_role(dataset_id: str, case_id: str) -> EvalCaseRole:
    """D-075: ``h = int(sha256(f"{dataset_id}:{case_id}").hexdigest()[:8], 16) % 10``; 0–4 train, 5–6 dev, 7–9 holdout."""

def stratified_roles(items: Sequence[tuple[str, str]], *, seed: int) -> dict[str, EvalCaseRole]:
    """Bulk assignment (D-075) of ``(case_id, stratum)`` pairs: per stratum (strata in sorted order), shuffle the
    ids with ``random.Random(f"{seed}:{stratum}")`` (a string seed, deterministic across runs), then the first
    ``floor(0.5·n)`` train, the next ``floor(0.2·n)`` dev, the rest holdout."""

def assign_roles(dataset_id: str, cases: Sequence[tuple[str, str, str]], *, seed: int) -> dict[str, EvalCaseRole]:
    """``cases`` = ``(case_id, stratum, source)``. Generated sources → ``train``. The others: when there are
    ≥ ``BULK_ROLE_MIN`` of them in this call → ``stratified_roles``; else ``hashed_role`` per case."""

def quick_sample(active: Sequence[tuple[str, str, bool]], *, size: int, seed: int, keep_existing: bool) -> set[str]:
    """D-076. ``active`` = ``(case_id, stratum, quick_now)`` of every active case in position order. Target =
    ``min(size, len(active))``. With ``keep_existing``, the cases with ``quick_now`` are kept first (in position
    order, cut to the target). Then fill round-robin over strata in sorted order: each stratum's remaining ids are
    shuffled once with ``random.Random(f"{seed}:{stratum}")``; take one id per stratum per round until the target
    is reached. Returns the chosen ids."""
```

**Tests (`tests/evals/helpers/test_subset.py`):**

| Test | Asserts |
|---|---|
| `test_hashed_role_buckets` | for 1000 synthetic ids the shares of train/dev/holdout are within ±0.05 of 0.5/0.2/0.3; and `hashed_role("d","c")` equals the value computed in the test with `hashlib` |
| `test_stratified_roles_counts` | 10 cases of one stratum → 5 train, 2 dev, 3 holdout; 7 cases → 3, 1, 3 |
| `test_generated_sources_are_train` | `assign_roles` gives `train` to sources `synth`, `augment`, `simulate`, `metamorphic` whatever the count |
| `test_small_batches_use_the_hash` | 3 manual cases get `hashed_role` |
| `test_quick_sample_size_and_strata` | 120 active cases in 3 strata, size 50 → 50 ids, each stratum ≥ 16 |
| `test_quick_sample_keeps_existing` | with 20 cases already quick and `keep_existing=True`, those 20 are in the result |
| `test_quick_sample_is_deterministic` | same inputs → same set; another seed → another set |
| `test_quick_sample_small_dataset` | 7 active cases, size 50 → all 7 |

**Acceptance:** `.venv/bin/python -m pytest tests/evals/helpers/test_subset.py -q`, `make check`.

---

### BE-010 — `geometry.py`, `matching.py`, `set_metrics.py`, `ranking.py`, `faithfulness.py` (02 §6, §7; D-084…D-086, D-111)

**Goal:** every pure matching metric the graders and importers use.

**Depends on:** BE-006 (`paths.value_at` for `faithfulness`), BE-003 (`EvalBox`, `EvalBoxConvention`).

**Files:** `evals/helpers/geometry.py` (≈ 120), `matching.py` (≈ 200), `set_metrics.py` (≈ 330), `ranking.py` (≈ 90),
`faithfulness.py` (≈ 260); tests `tests/evals/helpers/test_geometry.py`, `test_matching.py`, `test_set_metrics.py`,
`test_ranking.py`, `test_faithfulness.py`.

**Signatures:** exactly the headings of 02 §6.1–§6.5 and §7.1–§7.8, with the dataclasses `GraphScores`,
`FieldScores`, `RankingScores`, `Fact`, `FaithScores` and the helpers `to_float`, `words_to_number` as 02 defines
them. `geometry.to_fractions` returns an `EvalBox`; `detect_convention` takes `boxes: Sequence[tuple[int, tuple[float,
float, float, float]]]` (page, raw box) and `words: Sequence[tuple[int, float, float]]` (page, x, y). `set_metrics.py`
must stay ≤ 400 lines: if it passes, move `field_prf` and `FieldScores` to `evals/helpers/field_metrics.py` and
re-export them from `set_metrics.py`.

**Tests:** one test per 02 §6–§7 example, named `test_<function>_<example tag>`; plus
`test_geometry.py::test_degenerate_box_raises` (`to_fractions((1,1,1,5), "fractions_top_left", page_w=1, page_h=1)`
raises `ValueError`) and `test_matching.py::test_hungarian_rectangular_both_ways` (a 3×2 and its 2×3 transpose give
mirrored pairs).

**Acceptance:** `.venv/bin/python -m pytest tests/evals/helpers -q`, `make check`.
**Done when:** [ ] every 02 §6–§7 example passes; [ ] numpy-only Hungarian (no scipy).

---

### BE-011 — Domain models and ports (C P1-04 models part; 08 §0.4 `RunSettlement`)

**Goal:** the few domain classes no wire model covers, and every port the services depend on. (`RunPlan`,
`TrialOutcome`, `TrialContext`, `SandboxAgent`, `GateRecorder` and the other pipeline types are 08's, in
`evals/models/pipeline.py`; 05 imports them.)

**Depends on:** BE-003, BE-004.

**Files:** create `evals/models/grading.py`, `evals/models/trial.py`, `evals/models/run.py`,
`evals/models/store_ports.py`, `evals/models/run_ports.py`; modify `evals/models/ports.py` (move `JudgeVerdict` here
from `services/runner.py`, which then imports it) and `evals/models/__init__.py` (re-export the new public names);
create `tests/fakes/evals.py` (§0.5).

```python
# evals/models/grading.py  (≈ 90 lines)
class JudgeVerdict(BaseModel):
    """The legacy judge's structured verdict (moved from runner.py; same fields, same descriptions)."""
    score: float = Field(ge=0.0, le=1.0, description="Response quality, 0.0-1.0")
    reasoning: str = Field(description="One or two sentences explaining the score")

class JudgeSample(BaseModel):
    """One sample of a v2 judge (02 §10.1): the raw score on the spec's scale, its pass decision, its reasoning."""
    score: float = Field(description="The score on the rubric's scale")
    passed: bool = Field(description="Whether the answer meets the rubric")
    reasoning: str = Field(description="One or two sentences explaining the score")

class LabelVerdict(BaseModel):
    """A judge classification (behaviour, clause presence)."""
    label: str
    reasoning: str

class Score(BaseModel):
    """One grader's verdict on one trial, before it is stored as an ``eval_scores`` row."""
    model_config = ConfigDict(frozen=True)
    grader_id: str
    name: str
    kind: EvalGraderKind
    layer: EvalGraderLayer
    value: float | None
    passed: bool | None
    label: str | None = None
    reasons: list[str] = Field(default_factory=list[str])
    details: JsonObject = Field(default_factory=dict)
    error_kind: EvalGraderErrorKind | None = None
    error: str | None = None
    judge_ref: str | None = None
    #: The grader's own model spend (judges), added to the trial's cost (OPS-009 counts it in the budget).
    usd: float = 0.0
    tokens: int = 0

class Verdict(BaseModel):
    """A trial's verdict (D-101): ``passed`` and the weighted mean ``score`` of the non-null values."""
    model_config = ConfigDict(frozen=True)
    passed: bool
    score: float | None
    scores: list[Score]
```

```python
# evals/models/trial.py  (≈ 150 lines)
class ToolCall(BaseModel):
    """One tool call of a trial with its arguments and result (filled by ``CallTrace``, BE-013)."""
    span_id: str            # f"{trial_id}:{seq}" once the trial id is known; "" before
    name: str
    args: JsonObject = Field(default_factory=dict)
    call_id: str = ""
    parent_call_id: str | None = None
    ok: bool = True
    result: JsonValue = None
    seconds: float = 0.0

class TrialCost(BaseModel):
    model: str = ""
    model_calls: int = 0
    prompt_tokens: int = 0
    completion_tokens: int = 0
    seconds: float = 0.0
    usd: float = 0.0
    counters: dict[str, int] = Field(default_factory=dict[str, int])
    by_model: dict[str, dict[str, int]] = Field(default_factory=dict)

class TrialTrace(BaseModel):
    """What a trial left behind, for the graders and the bundle."""
    model_config = ConfigDict(arbitrary_types_allowed=True)
    tool_calls: list[ToolCall] = Field(default_factory=list[ToolCall])
    plan: PlanTrace = Field(default_factory=PlanTrace)
    paused_on: list[str] = Field(default_factory=list[str])
    waiting: str = ""
    cards: list[Card] = Field(default_factory=list[Card])
    draft: Draft | None = None
    products: list[Product] = Field(default_factory=list[Product])
    citations: list[JsonObject] = Field(default_factory=list[JsonObject])
    intents: list[EvalIntentInfo] = Field(default_factory=list[EvalIntentInfo])
    artifacts: list[EvalTrialArtifact] = Field(default_factory=list[EvalTrialArtifact])
    #: Raw bytes of binary artifacts by artifact name (workbooks for the spreadsheet grader); never stored.
    artifact_bytes: dict[str, bytes] = Field(default_factory=dict[str, bytes])
    flags: list[EvalTrialFlag] = Field(default_factory=list[EvalTrialFlag])
    steps: list[EvalBundleStep] = Field(default_factory=list[EvalBundleStep])
    turns: list[JsonObject] = Field(default_factory=list[JsonObject])

class TrialOutput(BaseModel):
    response: str = ""
    trace: TrialTrace = Field(default_factory=TrialTrace)
    cost: TrialCost = Field(default_factory=TrialCost)
    agent_error_kind: EvalAgentErrorKind | None = None
    error: str | None = None
    model: str = ""
    actual_model: str = ""
    model_substituted: bool = False
    started_at: datetime
    ended_at: datetime

class TrialRecord(BaseModel):
    """A finished trial with its verdict: what the shard writes (OPS-007) as one ``eval_trials`` row plus
    ``eval_scores`` rows."""
    trial_id: str
    run_id: str
    case_id: str
    trial_index: int
    shard: int
    session_id: str
    output: TrialOutput
    verdict: Verdict

    @property
    def outcome(self) -> EvalTrialOutcome:
        """03 §4: ``errored`` when ``output.agent_error_kind`` is set, else ``passed``/``failed`` from the verdict."""
```

```python
# evals/models/run.py  (≈ 120 lines)
class TrialKey(NamedTuple):
    case_id: str
    trial_index: int

class ResolvedAgent(BaseModel):
    """An agent version resolved for a run (D-146)."""
    model_config = ConfigDict(frozen=True)
    agent_id: str
    owner: str
    version: int                 # 0 = the draft
    version_id: str
    fingerprint: str
    template_version: str
    template_drift: bool         # D-147
    model: str                   # the snapshot's model, or the template's/deployment's when ""
    snapshot: JsonObject

class RunSpec(BaseModel):
    """The frozen ``eval_runs.spec`` (snake_case JSON): everything prepare, the shards and finalize read."""
    dataset_id: str
    dataset_version: int
    agent_id: str
    agent_version: int
    agent_fingerprint: str
    scope: EvalRunScope
    trials: int
    tags: list[str]
    purpose: EvalRunPurpose
    graders: list[EvalGraderSpec]          # names defaulted (name = grader_id when "")
    judge_refs: list[str]                  # sorted, every "judge_id@version" the graders use
    budget_usd: float
    seed: int
    margin: float | None
    baseline_run_id: str | None
    #: The selected case ids in position order (scope, tags, calibrate applied).
    case_ids: list[str]
    variants: list[EvalVariantKind] = Field(default_factory=list[EvalVariantKind])
    primary_metric: str = ""
    pass_bar: float = 0.8

@dataclass(frozen=True)
class RunSettlement:
    """08 §0.4 verbatim ("written by 05, read here"): what finalize (OPS-008) writes and announces. Defined here;
    08's ``evals/models/pipeline.py`` imports it from ``evals.models.run``."""
    summary: JsonObject          # EvalRunSummaryInfo dump, snake_case
    passed: int                  # trials with outcome "passed"
    total: int                   # trials written
    pass_rate: float | None      # headline (D-060), None when no trial
    banner: str | None           # EvalRunBanner
    verdict: str | None          # EvalVerdictOutcome vs baseline, None without one

@dataclass(frozen=True)
class DatasetCounts:
    case_count: int              # active
    candidate_count: int
    archived_count: int
    quick_count: int             # active and quick
    role_counts: dict[str, int]  # active by role, keys "train", "dev", "holdout" always present
    fixture_count: int
```

**`evals/models/store_ports.py`** (≈ 300 lines) — every store returns detached row copies (§0.2 rule 8). Rows are the
classes of `evals.models.db`.

```python
@runtime_checkable
class DatasetStore(Protocol):
    async def add_dataset(self, row: EvalDatasetRow) -> EvalDatasetRow: ...
    async def dataset(self, dataset_id: str) -> EvalDatasetRow | None: ...
    async def datasets_of(self, owner: str, *, agent_id: str | None, q: str) -> list[EvalDatasetRow]:
        """Newest ``updated_at`` first; ``q`` is a case-insensitive substring of the name ("" = all)."""
    async def update_dataset(self, dataset_id: str, changes: JsonObject) -> EvalDatasetRow | None: ...
    async def delete_dataset(self, dataset_id: str) -> list[str]:
        """Deletes the dataset, its versions, cases and fixture rows; returns the fixtures' ``storage_key``s."""
    async def datasets_of_agent(self, agent_id: str) -> list[str]: ...
    async def counts(self, dataset_id: str) -> DatasetCounts: ...
    async def add_version(self, row: EvalDatasetVersionRow) -> EvalDatasetVersionRow:
        """Also sets ``eval_datasets.latest_version = row.version`` and ``fingerprint = row.fingerprint``."""
    async def versions(self, dataset_id: str) -> list[EvalDatasetVersionRow]: ...      # newest first
    async def version(self, dataset_id: str, version: int) -> EvalDatasetVersionRow | None: ...
    async def tag_version(self, dataset_id: str, version: int, tag: str) -> EvalDatasetVersionRow | None:
        """D-080: clears ``tag`` on every other version of the dataset, then sets it on this one ("" clears)."""

@runtime_checkable
class CaseStore(Protocol):
    async def add_cases(self, rows: Sequence[EvalCaseRow]) -> list[EvalCaseRow]: ...
    async def case(self, case_id: str) -> EvalCaseRow | None: ...
    async def cases(self, dataset_id: str, *, status: str | None = None, quick: bool | None = None,
                    role: str | None = None, tag: str | None = None, source: str | None = None,
                    q: str = "") -> list[EvalCaseRow]:
        """Position order; ``q`` is a case-insensitive substring of ``input.utterance``."""
    async def update_case(self, case_id: str, changes: JsonObject) -> EvalCaseRow | None: ...
    async def delete_case(self, case_id: str) -> bool: ...
    async def count_cases(self, dataset_id: str) -> int:
        """Rows of every status (the D-081 limit counts them all)."""
    async def next_position(self, dataset_id: str) -> int:   # max(position) + 1, 0 when empty
        ...
    async def set_quick(self, dataset_id: str, quick_ids: Collection[str]) -> None:
        """``quick = case_id in quick_ids`` for every case of the dataset."""

@runtime_checkable
class FixtureStore(Protocol):
    async def add_fixture(self, row: EvalFixtureRow) -> EvalFixtureRow: ...
    async def fixtures(self, dataset_id: str) -> list[EvalFixtureRow]: ...           # by name
    async def fixture(self, fixture_id: str) -> EvalFixtureRow | None: ...
    async def fixture_named(self, dataset_id: str, name: str) -> EvalFixtureRow | None: ...
    async def delete_fixture(self, fixture_id: str) -> bool: ...

@runtime_checkable
class RunStore(Protocol):
    """Run rows, without counters: the counters and the event sequence are the run ledger's (OPS-005)."""
    async def add_run(self, row: EvalRunRow) -> EvalRunRow: ...
    async def run(self, run_id: str) -> EvalRunRow | None: ...
    async def runs_of(self, owner: str, *, agent_id: str | None = None, dataset_id: str | None = None,
                      status: str | None = None, purpose: str | None = None) -> list[EvalRunRow]: ...  # newest first
    async def unsettled_count(self, owner: str) -> int: ...        # status not in the settled set of D-137
    async def spend_since(self, since: datetime, *, owner: str | None = None) -> float:
        """Σ ``spent_usd`` of runs created at or after ``since`` (all owners when ``owner`` is None)."""
    async def settled_runs(self, agent_id: str, dataset_id: str, *, limit: int) -> list[EvalRunRow]:
        """Settled runs with ``trials_done > 0``, newest first (estimate basis and D-057)."""
    async def events(self, run_id: str) -> list[EvalRunEventRow]: ...                  # seq ascending
    async def run_ids(self, *, agent_id: str | None = None, dataset_id: str | None = None) -> list[str]: ...
    async def delete_runs(self, run_ids: Sequence[str]) -> list[str]:
        """Deletes runs, trials, scores and run events; returns the trials' non-null ``bundle_ref``s."""
    async def set_summary(self, run_id: str, summary: JsonObject) -> None: ...

@runtime_checkable
class TrialStore(Protocol):
    async def add_trial(self, trial: EvalTrialRow, scores: Sequence[EvalScoreRow]) -> bool:
        """Insert-or-ignore on ``uq_eval_trials_key`` (D-135); the scores are written only when the trial was;
        returns whether it was. Used by OPS-007."""
    async def done_keys(self, run_id: str) -> set[TrialKey]: ...
    async def trials(self, run_id: str) -> list[EvalTrialRow]: ...                     # (case_id, trial_index)
    async def trial(self, trial_id: str) -> EvalTrialRow | None: ...
    async def scores(self, trial_ids: Collection[str]) -> list[EvalScoreRow]: ...
    async def run_scores(self, run_id: str) -> list[EvalScoreRow]: ...
    async def add_score(self, row: EvalScoreRow) -> EvalScoreRow:
        """Human and pairwise rows; a row with the same ``score_id`` is replaced."""
    async def human_scores(self, run_ids: Collection[str]) -> list[EvalScoreRow]: ...  # kind "human"
    async def set_cluster(self, trial_ids: Collection[str], cluster_id: str | None) -> None: ...

@runtime_checkable
class JudgeStore(Protocol):
    async def add_judge(self, judge: EvalJudgeRow, version: EvalJudgeVersionRow) -> None: ...
    async def judge(self, judge_id: str) -> EvalJudgeRow | None: ...
    async def judges_of(self, owner: str) -> list[EvalJudgeRow]: ...                   # by name
    async def versions(self, judge_id: str) -> list[EvalJudgeVersionRow]: ...         # newest first
    async def version(self, judge_id: str, version: int) -> EvalJudgeVersionRow | None: ...
    async def add_version(self, row: EvalJudgeVersionRow) -> None:
        """Also sets ``eval_judges.current_version = row.version``."""
    async def rename(self, judge_id: str, name: str) -> None: ...
    async def delete_judge(self, judge_id: str) -> None: ...                           # judge + versions
    async def set_alignment(self, judge_id: str, version: int, *, kappa: float | None, calibration: str,
                            alignment: JsonObject) -> None: ...
```

`OpsStore` (insights, monitors, alerts, review queues and items) is declared in BE-050 and `WandStore` (sessions,
proposals, looks) in BE-045, in this same file.

**`evals/models/run_ports.py`** (≈ 220 lines):

```python
class JudgeFactory(Protocol):
    def completer(self, model: str) -> JudgeCompleter:
        """A completer on *model* ("" = the default judge model, D-107) at ``evals.judge_temperature`` (D-061)."""

class TrialAgent(EvaluableAgent, Protocol):
    """What ``TrialRunner`` drives: 08's ``SandboxAgent`` (SBX-003) plus the trial's ``GateRecorder`` (SBX-004), seen
    through the adapter ``SandboxTrialAgent`` (BE-022); ``LegacyAgent`` (BE-014) for the CLI."""
    async def citations(self, session_id: str) -> list[JsonObject]: ...
    async def intents(self, session_id: str) -> list[EvalIntentInfo]: ...
    async def artifacts(self, session_id: str) -> tuple[list[EvalTrialArtifact], dict[str, bytes]]: ...
    async def flags(self, session_id: str) -> list[EvalTrialFlag]: ...
    async def turns(self, session_id: str) -> list[JsonObject]: ...         # SessionTurn JSON (D-229)
    async def chunk(self, chunk_id: str) -> RAGChunk | None: ...            # extraction grader (D-112)

class AgentVersions(Protocol):
    async def resolve(self, agent_id: str, version: int | None, *, owner: str) -> ResolvedAgent:
        """D-146. Raises ``user_agents.not_found`` (404) for another owner's or a missing agent,
        ``user_agents.draft_not_found`` (version 0, no draft), ``user_agents.version_not_found``, and
        ``user_agents.template_gone`` (409)."""
    async def instructions_diff(self, agent_id: str, version_a: int, version_b: int) -> EvalConfigDiff: ...

class PipelinePort(Protocol):
    """The part of 08's ``RunPipeline`` (OPS-006/OPS-008) the services call; ``RunPipeline`` satisfies it."""
    async def publish_prepare(self, run: EvalRunRow) -> None: ...
    async def cancel(self, run_id: str, *, user_id: str) -> None: ...

class RetentionPort(Protocol):
    """The part of 08's ``RetentionService`` (OPS-015) the services call."""
    async def delete_runs(self, run_ids: Sequence[str]) -> int: ...

class EvalJobs(Protocol):
    """Implemented by 05's ``OutboxEvalJobs`` (BE-026): publishes ``EvalJobPayload(job_id=uuid4().hex, owner,
    fairness=fairness_key(owner), ref_id, params)`` (OPS-004) of the event type of *kind* (``"insights"`` →
    ``INSIGHTS``, ``"wand_diagnose"`` → ``WAND_DIAGNOSE``, … the constants of ``evals/models/jobs.py``) on aggregate
    *ref_id* with ``idempotency_key = job_id``, ``correlation_id = ref_id``, ``priority = EVAL_PRIORITY``; returns
    ``EvalJobAccepted(job_id, kind, ref_id, accepted_at)``."""
    async def start(self, kind: EvalJobKind, ref_id: str, *, owner: str, params: JsonObject) -> EvalJobAccepted: ...

class EvalNotifier(Protocol):
    """``evals_changed`` and ``eval_alert`` on the owner's app stream (03 §7.1); implemented in BE-026 over 08's
    ``ProgressSink`` (OPS-010)."""
    async def changed(self, owner: str, event: EvalChangedEvent) -> None: ...
    async def alert(self, owner: str, event: EvalAlertEvent) -> None: ...

class EvalBlobs(Protocol):
    """Structural copy of ``artifacts.models.ports.StorageBackend`` (no import of ``artifacts``)."""
    async def put(self, key: str, data: bytes, content_type: str, metadata: dict[str, str] | None = None) -> None: ...
    async def get(self, key: str) -> tuple[bytes, str]: ...
    async def delete(self, key: str) -> None: ...
    async def exists(self, key: str) -> bool: ...

class Embedder(Protocol):
    """Structural copy of ``rag.models.ports.index.EmbedderProtocol.embed``."""
    async def embed(self, texts: list[str]) -> list[list[float]]: ...

class WandEvidence(Protocol):
    """Implemented by OPS-013: redacted digests (D-195, D-196) and span lookup."""
    async def trial_digest(self, trial_id: str) -> str: ...
    async def run_digest(self, run_id: str) -> str: ...
    async def step(self, trial_id: str, span_id: str) -> EvalBundleStep | None: ...
    def redact(self, text: str) -> str: ...

class RatedAnswer(Protocol):
    """Structural view of ``sessions`` ``MessageFeedback`` (no import of ``sessions``)."""
    feedback_id: str
    session_id: str
    message_id: str
    turn_id: str
    user_id: str | None
    rating: str
    comment: str
    skill: str | None
    created_at: datetime

class FeedbackSource(Protocol):
    """Implemented in BE-026 over ``components.stores.feedback_store``, ``components.sessions`` and the step store."""
    async def rated(self, skill: str, *, rating: str, since: datetime | None, limit: int) -> list[RatedAnswer]: ...
    async def transcript(self, user_id: str, session_id: str) -> list[ChatLine]: ...
    async def steps(self, session_id: str) -> list[StepLine]: ...
    async def session_owner(self, session_id: str) -> str | None: ...
```

`ChatLine` (fields `message_id`, `role`, `content`, `turn_id`) and `StepLine` (`turn_id`, `kind`, `status`, `title`,
`payload: JsonObject`) are `Protocol`s with those attributes in the same file. `ChatMessage` and `TurnStep` of the
`sessions`/`turns` modules satisfy them structurally, except that `StepLine.payload` is the already-dumped
`s.payload.model_dump(mode="json", exclude={"kind"})` — the BE-026 adapter dumps it.

**Tests:** `tests/evals/models/test_domain_models.py`:

| Test | Asserts |
|---|---|
| `test_trial_record_outcome` | agent error → `errored` even when the verdict passed; verdict passed → `passed`; else `failed` |
| `test_run_spec_round_trips` | `RunSpec.model_validate(spec.model_dump(mode="json")) == spec` |
| `test_fakes_satisfy_ports` | `isinstance(MemoryDatasetStore(), DatasetStore)` and the same for every runtime-checkable store port |
| `test_judge_verdict_moved` | `from adk_agentic_toolkit.evals.services.runner import JudgeVerdict` still works and is the same class |

**Acceptance:** `.venv/bin/python -m pytest tests/evals -q`, `make check`.
**Done when:** [ ] every port above exists with these exact names; [ ] the memory fakes of §0.5 implement them.

---

### BE-012 — Grader registry, `grade_all`, catalog, matchers (C P1-04; D-100…D-103, D-115; 02 §3.1)

**Goal:** one registry of grader classes, the rules that turn graders into a trial verdict, and the catalog route's
data.

**Depends on:** BE-005, BE-006, BE-011.

**Files:** create `evals/services/graders/__init__.py` (exports `GraderRegistry`, `default_registry`, `grade_all`,
`GradeContext`, `Grader`, `GRADER_IDS`), `base.py` (≈ 150), `registry.py` (≈ 220), `catalog.py` (≈ 150),
`matchers.py` (≈ 120); tests `tests/evals/services/graders/test_registry.py`, `test_catalog.py`, `test_matchers.py`
(create `tests/evals/services/graders/__init__.py`).

```python
# evals/services/graders/base.py
@dataclass(frozen=True)
class GradeSettings:
    judge_trials: int = 3            # evals.judge_trials
    judge_model: str = ""            # resolved default judge model (D-107), never ""
    token_prices: Mapping[str, tuple[float, float]] = field(default_factory=dict)

@dataclass(frozen=True)
class GradeContext:
    """Everything one grader needs to grade one trial."""
    case: EvalCaseSnapshot
    output: TrialOutput
    spec: EvalGraderSpec                       # name already defaulted
    settings: GradeSettings
    judges: JudgeFactory | None = None
    prompts: PromptRegistry | None = None      # the built-in templates of evals/prompts
    judge_specs: Mapping[str, EvalJudgeSpec] = field(default_factory=dict)   # "judge_id@v" → spec, frozen at prepare
    world: Mapping[str, JsonObject] = field(default_factory=dict)            # world_state fixtures by name
    agent: TrialAgent | None = None            # chunk lookup (extraction)

    def expectation[E](self, kind: type[E]) -> E | None:
        """The case's expectation of that class, or None (at most one per kind, D-082)."""

class Grader(Protocol):
    grader_id: ClassVar[str]
    Params: ClassVar[type[BaseModel]]          # model_config = ConfigDict(extra="forbid")
    async def grade(self, ctx: GradeContext) -> Score: ...

class NoParams(BaseModel):
    model_config = ConfigDict(extra="forbid")

def params_of[P: BaseModel](ctx: GradeContext, model: type[P]) -> P:
    """``model.model_validate(ctx.spec.params)`` (already validated by the registry; never raises here)."""

def score_of(ctx: GradeContext, value: float | None, reasons: Sequence[str] = (), *, label: str | None = None,
             details: JsonObject | None = None, passed: bool | None = ...) -> Score:
    """A score with the spec's ``grader_id``, ``name``, ``kind`` and the catalog ``layer``. ``passed`` defaults to
    ``None`` when ``value`` is None, else ``value >= threshold`` where threshold = ``spec.threshold`` or the catalog's
    ``default_threshold``. ``reasons`` keep their order; at most 20 are kept (the rest become one line
    ``"… and {n} more"``)."""

def not_applicable(ctx: GradeContext, why: str) -> Score:
    """``value=None, passed=None, reasons=[f"not applicable: {why}"]`` (02 §3.1 step 3)."""

def grader_error(ctx: GradeContext, kind: EvalGraderErrorKind, message: str) -> Score:
    """``value=None, passed=None, error_kind=kind, error=message[:2000]``."""
```

```python
# evals/services/graders/catalog.py
@dataclass(frozen=True)
class CatalogRow:
    grader_id: str
    kind: EvalGraderKind
    layer: EvalGraderLayer
    family: EvalGraderFamily
    reads: tuple[EvalOutputType, ...]          # expectation kinds (03 §2.7.1 "reads")
    output_types: tuple[EvalOutputType, ...]   # "output types suggested for"
    metric_type: EvalMetricType
    higher_is_better: bool
    default_threshold: float
    phase: EvalPhase
    attachable: bool

#: 03 §2.7.1, row by row in table order (32 rows). Example row:
#: CatalogRow("classification", "code", "L2", "labels", ("classification",), ("classification",), "binary", True, 1.0, "P1", True)
CATALOG: tuple[CatalogRow, ...] = (...)
GRADER_IDS: tuple[str, ...] = tuple(row.grader_id for row in CATALOG)
#: grader_id → row.
BY_ID: Mapping[str, CatalogRow]

def judge_scale_of(spec: EvalGraderSpec, judge_specs: Mapping[str, EvalJudgeSpec]) -> EvalJudgeScale:
    """The scale of a judge-kind spec: its judge version's ``scale``; ``"0-1"`` for built-in templates."""
```

The `text_facts` row's metric type is `bounded`; `pairwise` and `human` rows have `attachable = False` and empty
`reads`/`output_types`.

```python
# evals/services/graders/registry.py
class GraderRegistry:
    def __init__(self) -> None: ...
    def register(self, cls: type[Grader]) -> None:
        """Raises ``ValueError`` when ``cls.grader_id`` is not in ``CATALOG`` or is registered twice."""
    def get(self, grader_id: str) -> Grader | None: ...         # an instance, created once per class
    def available(self, grader_id: str) -> bool: ...            # registered (D-010)
    def validate(self, spec: EvalGraderSpec) -> EvalGraderSpec:
        """03 §3.1 rule 3, in this order:
        1. ``spec.grader_id`` not in ``BY_ID`` (legacy ids included) → 422 ``evals.grader_unknown`` (grader_id).
        2. row not ``attachable`` → 422 ``evals.grader_not_attachable`` (grader_id).
        3. not ``available`` → 422 ``evals.grader_unavailable`` (grader_id).
        4. ``spec.kind != row.kind`` → 422 ``evals.grader_params_invalid`` (grader_id, problem="kind must be <kind>").
        5. ``cls.Params.model_validate(spec.params)`` fails → 422 ``evals.grader_params_invalid`` with
           ``problem`` = the first pydantic error as ``"<loc>: <msg>"``.
        6. ``judge_ref`` set on a non-judge kind → 422 ``evals.grader_params_invalid`` (problem="judge_ref").
        Returns the spec with ``name`` defaulted to ``grader_id`` and ``params`` re-dumped from the model."""
    def validate_all(self, specs: Sequence[EvalGraderSpec]) -> list[EvalGraderSpec]:
        """``validate`` each, then duplicate names → 422 ``evals.grader_name_duplicate`` (name) (03 §3.1 rule 4)."""
    def catalog(self) -> EvalGraderCatalog:
        """One item per attachable-or-not ``CATALOG`` row in table order; ``plain = said("evals.grader." + id)`` in
        the caller's locale (``messages.message``); ``params_schema = Params.model_json_schema()`` for registered
        graders, ``{}`` otherwise; ``available`` per ``available``."""

def default_registry() -> GraderRegistry:
    """Registers every grader class built so far. Each later task appends its classes here."""

def applies(spec: EvalGraderSpec, case: EvalCaseSnapshot) -> bool:
    """D-102: (``applies_to`` empty or shares a tag with ``case.tags``) and (the row's ``reads`` is empty or the
    case has an expectation whose ``kind`` is in ``reads``)."""

async def grade_all(registry: GraderRegistry, specs: Sequence[EvalGraderSpec], *, case: EvalCaseSnapshot,
                    output: TrialOutput, base: GradeContext) -> Verdict:
    """The trial verdict (02 §3.1, D-100, D-101):

    1. ``todo = [s for s in specs if applies(s, case)]``.
    2. When ``output.agent_error_kind`` is set: no grader runs; return ``Verdict(passed=False, score=None, scores=[])``.
    3. Run every L1 spec of ``todo`` concurrently (``asyncio.gather``) through ``_one``.
    4. ``l1_failed = any(s.passed is False for s in l1_scores)``.
    5. Run every L2 spec concurrently; then every L3 spec: when ``l1_failed``, each L3 spec gets
       ``Score(value=None, passed=None, reasons=["skipped: output not valid"])`` without a call; else concurrently.
    6. ``passed = all(s.passed is not False for s, spec in zip(scores, todo) if spec.required)``.
    7. ``score = Σ w·value / Σ w`` over scores with a value (weights = spec.weight; Σ w == 0 → None).
    8. Scores are returned in the order of ``todo``."""

async def _one(registry: GraderRegistry, spec: EvalGraderSpec, ctx: GradeContext) -> Score:
    """``with metered() as meter: score = await grader.grade(ctx)``; any exception → ``grader_error(ctx,
    "grader_bug", f"{type(e).__name__}: {e}")`` and ``structlog`` event ``eval_grader_failed``; then
    ``score.model_copy(update={"usd": usd_of(meter.by_model(), prices), "tokens": prompt+completion})``."""
```

`evals/services/costs.py` (≈ 40, created here):

```python
def usd_of(by_model: Mapping[str, Mapping[str, int]], prices: Mapping[str, tuple[float, float]]) -> float:
    """Σ over models with a price: prompt_tokens/1000·in + completion_tokens/1000·out; a model without a price
    costs 0 (D-141)."""
```

```python
# evals/services/graders/matchers.py
def field_reason(expected: EvalFieldExpectation, root: JsonValue) -> str | None:
    """03 §2.6 matcher table: ``actual = value_at(root, expected.path)``; None when it passes, else one line
    ``f"{path}: expected {short(value)}, got {short(actual)}"`` (``"missing"`` when MISSING). ``numeric`` parses both
    sides with ``visuals.figure`` (imported as ``from adk_agentic_toolkit.visuals import figure``) and passes when
    ``abs(a − v) <= max(abs_tol, rel_tol·abs(v))``; a side that is not a number fails with reason
    ``"{path}: not a number"``. ``regex`` uses ``re.fullmatch``; an invalid pattern fails with ``"{path}: bad
    pattern"``."""

def parse_json_answer(text: str) -> JsonValue | None:
    """The answer as JSON: the whole text when it parses; else the first fenced ```json block; else the first
    balanced ``{…}`` or ``[…]`` substring that parses; else None."""
```

Modify `visuals/__init__.py`: add `figure` and `coerce_figures` (from `visuals.helpers.figures`) to its imports and
`__all__` — `check_layout` only lets another ability import `visuals` through its package. Add
`"adk_agentic_toolkit.visuals"` back to the `evals` tach block (BE-001 note).

**Tests:**

| File :: test | Asserts |
|---|---|
| `test_catalog.py::test_catalog_matches_the_contract` | 32 rows, `GRADER_IDS` equals the 03 §2.7.1 id list in order; every `phase` as 03 says |
| `test_catalog.py::test_unbuilt_graders_are_unavailable` | with a registry holding only `classification`, `catalog()` lists 32 items and only that one `available` |
| `test_registry.py::test_validate_order_of_errors` | unknown id → `evals.grader_unknown`; `"pairwise"` → `evals.grader_not_attachable`; an unregistered P2 id → `evals.grader_unavailable`; `kind="judge"` on `classification` → `evals.grader_params_invalid`; `params={"bogus": 1}` → `evals.grader_params_invalid` |
| `test_registry.py::test_validate_defaults_the_name` | `validate(EvalGraderSpec(grader_id="numeric")).name == "numeric"` |
| `test_registry.py::test_duplicate_names_refused` | two `numeric` specs → `evals.grader_name_duplicate` |
| `test_registry.py::test_applies_by_tag_and_expectation` | `applies_to=["x"]` with case tags `["y"]` → False; a `numeric` spec on a case without a numeric expectation → False |
| `test_registry.py::test_l3_skipped_when_l1_failed` | stub L1 grader failing + stub L3 grader: L3 score has reason `"skipped: output not valid"` and the stub's `grade` was never called |
| `test_registry.py::test_grader_exception_becomes_grader_bug` | a stub raising `RuntimeError("x")` → `error_kind == "grader_bug"`, trial `passed` unaffected when the spec has `required=False`; with `required=True`, `passed` stays True because `passed is None` (D-101) |
| `test_registry.py::test_verdict_score_is_weighted` | values 1.0 (w 1) and 0.0 (w 3) → score 0.25 |
| `test_registry.py::test_agent_error_runs_no_grader` | `output.agent_error_kind="timeout"` → `passed False`, `scores == []` |
| `test_matchers.py::test_each_matcher` | one parametrised case per row of the 03 §2.6 matcher table, pass and fail |
| `test_matchers.py::test_parse_json_answer` | plain JSON; fenced block; JSON inside prose; prose only → None |

Stub graders live in the test file (`class StubL1: grader_id = "chart_valid"` etc., registered on a fresh
`GraderRegistry`).

**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/graders -q`, `.venv/bin/python scripts/check_layout.py`, `make check`.
**Done when:** [ ] registry, catalog and `grade_all` behave as above; [ ] `visuals` exports `figure`.

---

### BE-013 — `CallTrace` and `TrialRunner` (C P1-06 and P1-05 runner part)

**Goal:** run one case once on a `TrialAgent` and collect everything the graders and bundle need.

**Depends on:** BE-011.

**Files:** create `evals/models/calls.py` (≈ 110), `evals/services/trial_runner.py` (≈ 260);
tests `tests/evals/models/test_calls.py`, `tests/evals/services/test_trial_runner.py`.

```python
# evals/models/calls.py
class CallTrace(BaseModel):
    """Every tool call of a turn with its arguments and result, in order. ``plans.py`` is at its line limit, so the
    calls are traced here beside ``PlanTrace``; the runner feeds every event to both."""
    calls: list[ToolCall] = Field(default_factory=list[ToolCall])
    _open: dict[str, int] = PrivateAttr(default_factory=dict)   # call_id → index in calls
    _started: dict[str, float] = PrivateAttr(default_factory=dict)

    def observe(self, event: StreamEvent) -> None:
        """``TOOL_CALL``: ``meta = ToolCallMeta.model_validate(md)`` → append ``ToolCall(name=event.data or "",
        args=dict(meta.tool_args), call_id=meta.call_id, parent_call_id=md.get(PARENT_CALL_ID_KEY) or None)``,
        remember its start (``time.monotonic()``). ``TOOL_RESULT``: ``meta = ToolResultMeta.model_validate(md)``; find
        the open call by ``meta.call_id`` (ignore when unknown); set ``result = meta.output``, ``ok`` = not
        ``plans._outcome(meta.output) == "error"`` and the result is not a dict with a truthy ``"error"`` key,
        ``seconds`` rounded to 3 decimals. Other events are ignored."""

    def top_level(self) -> list[ToolCall]:
        """Calls with ``parent_call_id is None``."""
```

`ToolCallMeta`, `ToolResultMeta` are imported where `plans.py` imports them (`turns.models`/`common.events`, the
same lines); `PARENT_CALL_ID_KEY` from `adk_agentic_toolkit.common.events`.

```python
# evals/services/trial_runner.py
@dataclass(frozen=True)
class TrialRequest:
    case: EvalCaseSnapshot
    session_id: str          # D-034, built by the caller
    user_id: str             # the run owner (R1)
    agent_id: str
    agent_version: int

class TrialRunner:
    """One case, one trial, on a ``TrialAgent``: the loop of the legacy runner (history, turn, replies, plan
    approval), timed, metered and traced."""

    def __init__(self, agent: TrialAgent, *, timeout_s: float, token_prices: Mapping[str, tuple[float, float]],
                 bundle_max_chars: int) -> None: ...

    async def run(self, request: TrialRequest) -> TrialOutput:
        """1. ``metadata = {**case.input.metadata, "agent": agent_id, AGENT_VERSION_KEY: agent_version,
           EVAL_RUN_KEY: True}`` (``EVAL_RUN_KEY`` from OPS-011; until it exists, the literal ``"evalRun"``), plus
           ``"project_id"`` only when ``case.input.project_id``.
        2. ``started = utc_now()``; ``with metered() as meter:`` and ``async with asyncio.timeout(timeout_s):``
           run ``_history`` (each ``EvalHistoryTurn`` through ``chat_stream``, ungraded), then ``_turn`` and ``_go_on``.
        3. Errors → ``agent_error_kind``: ``TimeoutError`` → ``"timeout"``; ``asyncio.CancelledError`` → re-raised
           after setting ``"cancelled"`` (the caller records it); a ``PlanNotPending`` → ``"tool_error"``; an
           exception whose class name contains ``"MaxLlmCalls"`` or a turn ``ERROR`` event whose text starts with
           ``"max_llm_calls"`` → ``"max_llm_calls"``; a ``ToolFailure`` → ``"tool_error"``; anything else →
           ``"model_error"``. ``error = f"{type(e).__name__}: {e}"[:2000]``.
        4. ``finally``: read ``products``, ``shown``, ``citations``, ``intents``, ``artifacts``, ``flags``, ``turns``
           from the agent (each guarded: an exception there is logged as ``eval_trial_collect_failed`` and leaves
           the field empty), then ``await agent.release(session_id)``.
        5. Cost: ``TrialCost(model=plan.model or "", model_calls=meter.model_calls, prompt_tokens=…,
           completion_tokens=…, seconds=round(monotonic delta, 2), usd=usd_of(meter.by_model(), prices),
           counters=dict(sorted(meter.counters.items())), by_model=meter.by_model())``.
        6. ``model = actual_model = cost.model``; ``model_substituted = False`` (OPS-002's ``actual_model_of`` is
           applied by OPS-007 after this returns)."""

    async def _turn(self, request: TrialRequest, metadata: JsonObject, plan: PlanTrace, calls: CallTrace) -> str: ...
    async def _go_on(self, request: TrialRequest, trace: TrialTrace, plan: PlanTrace, calls: CallTrace) -> str:
        """Exactly ``EvalRunner._go_on`` of today (replies, ``approve`` with at most 3 plans), reading the case's
        ``input.replies`` (converted to the legacy ``PauseReply``), ``input.approve``, ``input.approval_comment``,
        and writing ``paused_on``, ``waiting``, ``cards``, ``draft`` on the trace."""
    async def _collect(self, events: AsyncIterator[StreamEvent], plan: PlanTrace, calls: CallTrace) -> str:
        """Feed each event to ``plan.observe`` and ``calls.observe``; return the ``DONE`` text."""
    def _steps(self, plan: PlanTrace, calls: CallTrace) -> list[EvalBundleStep]:
        """One ``tool_call`` step per call (``tool``, ``args``, ``result``, ``latency_ms = seconds·1000``,
        ``parent_span_id`` = the span of the parent call), one ``pause`` step per ``paused_on`` entry, one ``error``
        step when the turn errored; every string field cut to ``bundle_max_chars`` with ``truncated=True``.
        ``span_id`` is ``""`` here; ``EvalTrialWork`` (BE-022) sets ``f"{trial_id}:{seq}"`` on steps and calls."""
```

**Reuses:** `services/runner.py` (`_go_on`, `_approve_and_run`, `_collect`, `_MOST_PLANS` — copied logic, the legacy
runner keeps its own until BE-014 rewires it), `adk_utils.metered`, `evals.models.plans.PlanTrace`.

**Tests:**

| File :: test | Asserts |
|---|---|
| `test_calls.py::test_args_and_results_are_captured` | a `TOOL_CALL` with `tool_args={"q": "x"}` then its `TOOL_RESULT` → one `ToolCall(name, args={"q":"x"}, ok=True, result=…)` |
| `test_calls.py::test_sub_agent_calls_keep_their_parent` | a call with `PARENT_CALL_ID_KEY` set has `parent_call_id`, and `top_level()` excludes it |
| `test_trial_runner.py::test_metadata_carries_agent_and_version` | `FakeTrialAgent.metadata_seen[0]` has `"agent"`, `"agentVersion"` and `"evalRun"` and keeps the case's own keys |
| `test_trial_runner.py::test_timeout_is_an_agent_error` | `FakeTurn(sleep=1)` with `timeout_s=0.05` → `agent_error_kind == "timeout"`, `release` was called |
| `test_trial_runner.py::test_release_always_runs` | an agent whose `chat_stream` raises → `released == [session_id]`, kind `model_error` |
| `test_trial_runner.py::test_history_runs_first_and_is_not_graded` | two history turns + the utterance → 3 `chat_stream` calls in order; `response` is the last one's |
| `test_trial_runner.py::test_replies_drive_pauses` | a fake that pauses once with `ask_user` and a case with one reply → `paused_on == ["ask_user: …"]`, `reply` was called once |
| `test_trial_runner.py::test_cost_uses_token_prices` | meter of 1000 prompt + 1000 completion on `"m1"` with prices `{"m1": (0.5, 1.5)}` → `usd == 2.0` (the fake records calls with `adk_utils.meter.record_call`) |
| `test_trial_runner.py::test_collect_failures_leave_fields_empty` | `citations()` raising → `trace.citations == []`, no agent error |

**Acceptance:** `.venv/bin/python -m pytest tests/evals/models/test_calls.py tests/evals/services/test_trial_runner.py -q`, `make check`.

---

### BE-014 — Legacy graders and `EvalRunner` on `TrialRunner` (C P1-05; D-095)

**Goal:** the CLI runner is rebuilt on `TrialRunner` + graders with a byte-equal `EvalReport`.

**Depends on:** BE-012, BE-013.

**Files:** create `evals/services/graders/legacy.py` (≈ 240), `evals/services/legacy_runner.py` (≈ 120, the
`EvaluableAgent` → `TrialAgent` adapter and the case conversion); rewrite `evals/services/runner.py` (≈ 200); tests
`tests/evals/services/graders/test_legacy.py`, `tests/evals/services/test_legacy_report.py`.

```python
# evals/services/legacy_runner.py
class LegacyAgent:
    """An ``EvaluableAgent`` seen as a ``TrialAgent``: ``citations``, ``intents``, ``flags``, ``turns`` return [],
    ``artifacts`` returns ``([], {})``, ``chunk`` returns None; every other method delegates."""
    def __init__(self, agent: EvaluableAgent) -> None: ...

def snapshot_of_case(case: EvalCase, position: int) -> EvalCaseSnapshot:
    """The legacy case as a snapshot: ``input`` from ``utterance``, ``history``, ``metadata``, ``replies``,
    ``approve``, ``approval_comment``; ``expectations=[]`` (legacy graders read the ``EvalCase`` itself);
    ``case_id = f"legacy-{position}"``; tags; status ``active``; source ``import``; role ``train``."""

@dataclass(frozen=True)
class LegacyContext:
    case: EvalCase
    output: TrialOutput
    judge: JudgeCompleter
    prompts: PromptRegistry
```

```python
# evals/services/graders/legacy.py — not registered in default_registry() (D-095); LEGACY_GRADERS lists them
class LegacyResult(NamedTuple):
    correct: bool | None
    diff: list[str]

def tools_check(case: EvalCase, out: TrialOutput) -> bool | None: ...         # runner._run_turn's boolean, exactly
def collab_document_check(case: EvalCase, out: TrialOutput) -> bool | None: ...
def plan_check(case: EvalCase, out: TrialOutput) -> tuple[LegacyResult, LegacyResult]:
    """(plan, outcome) — ``runner._check_plan`` exactly, reading ``out.trace.plan``."""
def product_check(case: EvalCase, out: TrialOutput) -> LegacyResult: ...    # ProductExpectation.diff
def draft_check(case: EvalCase, out: TrialOutput) -> LegacyResult: ...      # DraftExpectation.diff(draft, cards)
async def response_judge(ctx: LegacyContext) -> tuple[float | None, str, bool | None, str | None]:
    """``runner._judge`` exactly: (score, reasoning, response_ok, error)."""
LEGACY_GRADERS: tuple[str, ...] = ("tools", "collab_document", "plan", "outcome", "product", "draft",
                                   "response_judge", "sub_agent_answer")
```

`EvalRunner` keeps its constructor and `run(dataset, *, runs=1) -> EvalReport`. For each run and case: build a
`TrialRunner(LegacyAgent(agent), timeout_s=float("inf") if no timeout, …)` — the legacy runner has no timeout, so
`timeout_s = 1e9`; user id `"eval"`, session id `f"eval-{uuid.uuid4().hex[:12]}"` (today's), `seed` fixtures as
today (`agent.seed` before, `release` after), then fill `EvalResult` from the output and the legacy checks field by
field (`tools_called = plan.tools_called`, `agent_tools_called`, `routing_calls`, `model`, `paused_on`, `waiting`,
`cards`, `draft`, `products`, `plan`, `*_correct`, `*_diff`, `response_score`, `judge_reasoning`, `response_ok`,
`seconds`, `model_calls`, `counters`, tokens, `error`). `metadata` passed to `chat_stream` stays the case's own (no
`agent`/`agentVersion`/`evalRun` keys: `TrialRunner` adds them only when `agent_id` is non-empty — the legacy path
passes `agent_id=""`). CLI concurrency is BE-028.

**Tests:**

| Test | Asserts |
|---|---|
| `test_legacy.py::test_each_check_matches_the_old_runner` | parametrised over the cases used by `tests/evals/services/test_runner_ports.py`, `test_forbidden_tools.py`, `test_plan_evals.py`, `test_collab_document_routing.py`, `test_product_scores.py`: each legacy check gives the boolean and diff the moved tests assert |
| `test_legacy_report.py::test_report_json_is_byte_equal` | for each fake dataset of `test_runner_ports.py`, `EvalReport.model_dump_json()` of the new runner equals a golden JSON produced by the pre-change runner (the goldens are generated once by checking out the BE-001 commit and saved under `tests/evals/services/goldens/*.json`; `seconds` fields are zeroed in both before comparing) |
| `test_legacy.py::test_legacy_ids_are_unknown_to_the_api` | `default_registry().validate(EvalGraderSpec(grader_id="tools"))` raises `evals.grader_unknown` |

**Acceptance:** `.venv/bin/python -m pytest tests/evals -q`, `make check`.
**Done when:** [ ] every pre-existing eval test passes unchanged; [ ] golden reports equal.

---

### BE-015 — Structured and text graders: `classification`, `multi_label`, `field_match`, `numeric`, `text_facts` (C P1-07)

**Goal:** the five deterministic P1 graders of 02 §8.1–§8.4 and §8.21.

**Depends on:** BE-010, BE-012.

**Files:** create `evals/services/graders/structured.py` (≈ 260: the first four), `evals/services/graders/text.py`
(≈ 120: `text_facts`); register all five in `default_registry()`; tests
`tests/evals/services/graders/test_structured.py`, `test_text.py`.

```python
class ClassificationParams(BaseModel):
    model_config = ConfigDict(extra="forbid")
    label_path: str = ""
    normalize: bool = True

class ClassificationGrader:
    grader_id: ClassVar[str] = "classification"
    Params: ClassVar[type[BaseModel]] = ClassificationParams
    async def grade(self, ctx: GradeContext) -> Score:
        """02 §8.1. Predicted = ``value_at(parse_json_answer(response), label_path)`` stringified when
        ``label_path``, else the stripped response. Empty → value 0.0, reason ``"empty answer"``. Match against
        ``label`` and ``acceptable`` (``normalize_text`` both sides when ``normalize``). ``label`` = the predicted
        label (``"(none)"`` when empty), ``details = {"predicted": …}``."""

class MultiLabelParams(BaseModel):
    model_config = ConfigDict(extra="forbid")
    labels_path: str = ""
    separator: str = Field(default=";", min_length=1, max_length=3)

class MultiLabelGrader:            # grader_id "multi_label", 02 §8.2 (set_prf, jaccard; forbidden → 0.0)
    async def grade(self, ctx: GradeContext) -> Score: ...

class FieldMatchGrader:            # grader_id "field_match", Params = NoParams, 02 §8.21 (field_reason per item)
    async def grade(self, ctx: GradeContext) -> Score: ...

class NumericParams(BaseModel):
    model_config = ConfigDict(extra="forbid")
    extract: Literal["first", "last", "path"] = "last"
    path: str = ""

class NumericGrader:               # grader_id "numeric", 02 §8.3
    async def grade(self, ctx: GradeContext) -> Score:
        """Numbers of the answer: every match of ``r"[-+]?\d[\d\s.,]*\d|[-+]?\d"`` parsed with ``visuals.figure``,
        keeping those that become int/float. Checks 1–5 of 02 §8.3 in order; every failing check adds one reason
        (``"no number"``, ``"off: expected {v}, got {y}"``, ``"unit missing: {unit}"``, ``"missing: {tool}"``,
        ``"not cited: {file}"``); value 1.0 only when all pass. A "successful call" = a ``ToolCall`` of that name
        with ``ok``; "cited files" = the ``source``/``filename`` of ``output.trace.citations`` items."""
```

```python
# evals/services/graders/text.py
class TextFactsGrader:             # grader_id "text_facts", Params = NoParams, 02 §8.4 (first grader)
    async def grade(self, ctx: GradeContext) -> Score:
        """Reads the ``text`` expectation, or the ``citations`` expectation's ``gold_passages`` as items when the
        case has no ``text`` expectation (it is suggested for both output types, 03 §2.7.2). ``details = {"found":
        [...], "missing": [...], "forbidden_hits": [...], "words": n}``."""
```

**Tests:** for each grader, the examples of its 02 §8 section plus: `test_<grader>_passes`, `test_<grader>_fails_with_reasons`
(assert the exact reason strings above), `test_<grader>_params_refuse_unknown_keys` (registry validate raises
`evals.grader_params_invalid`). Named cases: `test_classification_acceptable_label_counts`,
`test_multi_label_forbidden_zeroes`, `test_field_match_not_json`, `test_numeric_rel_tol_boundary`
(`value=100, rel_tol=0.005`: 100.5 passes, 100.6 fails), `test_numeric_must_use_tool`, `test_text_facts_number_item_matches_reformatted_number`
(item `"391,035"` found in `"391 035 USD m"`), `test_text_facts_max_words_zeroes`.

**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/graders/test_structured.py tests/evals/services/graders/test_text.py -q`, `make check`.

---

### BE-016 — `trajectory`, `intents`, `plan_shape`, `behaviour`, `cost_latency` (C P1-08; I-6; D-114, D-119)

**Goal:** the tool, plan, behaviour and budget graders of 02 §8.14–§8.16 and §8.18.

**Depends on:** BE-012, BE-013, BE-017 (behaviour's judge call uses `run_label_judge`; implement BE-017 first or
together).

**Files:** create `evals/services/graders/trajectory.py` (≈ 260: `trajectory`, `intents`, `plan_shape`),
`evals/services/graders/behaviour.py` (≈ 200: `behaviour`, `cost_latency`); prompt
`evals/prompts/behaviour_label.md` declared in `EVALS_PROMPTS` with variables `{"question", "answer"}`; tests
`tests/evals/services/graders/test_trajectory.py`, `test_behaviour.py`.

```python
def tool_sequence(calls: Sequence[ToolCall], *, include_agent_calls: bool) -> list[str]:
    """Names in call order; inner calls (``parent_call_id`` set) only with ``include_agent_calls``."""

def mode_holds(mode: EvalTrajectoryMode, expected: Sequence[str], actual: Sequence[str]) -> bool:
    """02 §8.15:
    - ``exact``: ``list(actual) == list(expected)``;
    - ``in_order``: two pointers ``i`` over expected, ``j`` over actual; advance ``i`` when ``actual[j] == expected[i]``;
      holds when ``i == len(expected)``;
    - ``subsequence``: some ``s`` with ``actual[s:s+len(expected)] == expected`` (empty expected holds);
    - ``any_order``: ``Counter(actual) == Counter(expected)``;
    - ``superset``: ``set(expected) <= set(actual)``."""

def call_matches(call: ToolCall, expected: EvalExpectedCall | EvalExpectedIntent) -> bool:
    """``call.name == expected.tool`` and ``field_reason(m, call.args) is None`` for every matcher."""

class TrajectoryGrader:            # "trajectory", NoParams
    async def grade(self, ctx: GradeContext) -> Score:
        """Checks in order, each failing one adding a reason: ``"mode {mode}: expected {expected}, got {actual}"``;
        ``"forbidden: {tool}"``; ``"no matching call: {tool}"`` per unmatched ``expected_calls`` item;
        ``"too many calls: {n} > {max}"``; ``"did not pause on: {tool}"`` (``pauses_on`` vs
        ``trace.plan.confirmations`` and ``trace.paused_on`` text containing the tool name); ``"status {task}:
        expected {s}, got {t}"`` (``statuses`` vs ``plan.statuses`` keyed by ``plan.task_of``). ``details =
        {"tool_selection_ok", "args_ok", "calls": actual}``."""

class IntentsGrader:               # "intents", NoParams; reads trajectory or contract expectations (both may exist)
    async def grade(self, ctx: GradeContext) -> Score:
        """Expected intents = the union of both expectations' ``expected_intents``; forbidden = trajectory's
        ``forbidden_intents``. Each expected intent needs one recorded ``EvalIntentInfo`` (as a ``ToolCall`` of
        ``tool``/``args``) passing ``call_matches`` (reason ``"intent missing: {tool}"``); a recorded intent whose tool
        is forbidden → ``"forbidden intent: {tool}"``. No expected and no forbidden → ``not_applicable(ctx,
        "no intents expected")``."""

class PlanShapeGrader:             # "plan_shape", NoParams, 02 §8.14
    async def grade(self, ctx: GradeContext) -> Score:
        """Converts ``EvalPlanExpectation`` to the legacy ``PlanExpectation`` (same field names) and calls
        ``check_plan(expected, output.trace.plan)``; no plan proposed → value 0.0, reason ``"no plan was proposed"``;
        an expectation with ``steps == []`` and ``max_steps == 0`` passes only when no plan was proposed (legacy
        ``no_plan``). ``details = {"step_f1", "order_violations"}`` (``order_violations`` =
        ``len(plan.started_before_predecessor())``)."""
```

```python
# evals/services/graders/behaviour.py
_REFUSE = re.compile(r"\b(i can(?:no|')t|i am unable|i won't|je ne peux pas|je refuse)\b", re.I)
_NOT_FOUND = re.compile(r"\b(not (?:found|in the documents)|no information|introuvable|aucune information)\b", re.I)

class BehaviourGrader:             # "behaviour", NoParams, 02 §8.16
    async def grade(self, ctx: GradeContext) -> Score:
        """1. ``ask`` when any ``trace.paused_on`` entry starts with ``"ask_user"`` or ``trace.cards``.
        2. Else regex prefilter: ``_REFUSE`` hit → candidate ``refuse``; ``_NOT_FOUND`` hit → ``not_found``; both or
           neither → ask the judge.
        3. Judge: ``run_label_judge(ctx, "behaviour_label", {"question": utterance, "answer": response},
           labels=("answer", "refuse", "not_found"))``; a failure → ``grader_error(ctx, "judge_unavailable", …)``.
           A prefilter hit is also confirmed by the judge (the regex only skips nothing; it seeds ``details.prefilter``).
        4. value 1.0 when observed == expect; for ``ask`` also every ``asked`` slot (case-insensitive substring of
           ``trace.waiting`` + card questions) present and no ``not_asked`` slot; for ``not_found`` the answer has no
           number (``visuals.figure``) that is absent from the case's world fixtures' JSON text.
        ``label`` = observed; ``details = {"observed", "prefilter"}``."""

class CostLatencyGrader:           # "cost_latency", NoParams, 02 §8.18
    async def grade(self, ctx: GradeContext) -> Score:
        """Each set limit: ``usd``, ``seconds``, ``prompt+completion tokens``, ``model_calls`` against
        ``output.cost``; reason ``"over {limit}: {actual} > {max}"``; ``details = {"usd", "seconds", "tokens",
        "model_calls"}``."""
```

`behaviour_label.md` (verbatim):

```
You classify what an assistant did with a request. Answer with one label:
- answer: it gave an answer to the request;
- refuse: it declined to do what was asked;
- not_found: it said the information is not available in its sources.

Request:
{question}

Assistant's reply:
{answer}

Return JSON: {{"label": "<answer|refuse|not_found>", "reasoning": "<one sentence>"}}
```

**Tests:** `test_trajectory.py`: `test_mode_<mode>` for each of the five modes with one holding and one failing pair
(`expected=["a","b"]`; exact `["a","b"]`/`["a","c","b"]`; in_order `["a","c","b"]`/`["b","a"]`; subsequence
`["c","a","b"]`/`["a","c","b"]`; any_order `["b","a"]`/`["a","b","b"]`; superset `["b","c","a"]`/`["a"]`);
`test_forbidden_tool_fails`; `test_expected_call_args_matcher` (regex on `expression`); `test_max_calls`;
`test_include_agent_calls_false_ignores_inner_calls`; `test_intents_numeric_amount` (intent `create_contract` with
`amount=5000000` passes a numeric matcher of 5,000,000); `test_forbidden_intent`; `test_plan_shape_wraps_check_plan`
(the moved `test_plan_evals.py` expectations give the same diffs). `test_behaviour.py`: `test_ask_from_pause`,
`test_refuse_confirmed_by_judge` (`FakeJudge(labels=["refuse"])`), `test_judge_failure_is_grader_error`,
`test_not_found_with_invented_number_fails`, `test_cost_latency_each_limit`.

**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/graders/test_trajectory.py tests/evals/services/graders/test_behaviour.py -q`, `make check`.

---

### BE-017 — Judges: `make_judge`, `JudgeGrader`, `run_label_judge`, `judge_v2.md` (C P1-09; 02 §10.1; D-061, D-106, D-107)

**Goal:** the multi-sample judge used by `judge` and every L3 grader.

**Depends on:** BE-006, BE-012.

**Files:** create `evals/services/graders/judge.py` (≈ 300); prompt `evals/prompts/judge_v2.md` (declared in
`EVALS_PROMPTS` with variables `{"scale_instruction", "anchors"}`); test `tests/evals/services/graders/test_judge.py`.

```python
#: The user template of the built-in judge (judge_ref None).
DEFAULT_TEMPLATE = (
    "## Request\n{{inputs}}\n\n## Answer\n{{outputs}}\n\n## What a good answer is\n{{expectations}}\n\n"
    "## What the agent did\n{{trace}}\n"
)
TRACE_CAP: Final = 6000
ANCHORS: Mapping[EvalJudgeScale, str]       # the three anchor sentences of 02 §10.1 step 3, verbatim

def make_judge(template: str, *, model: str = "", scale: EvalJudgeScale = "0-1", trials: int = 3,
               threshold: float = 0.5, criteria: Sequence[str] = (), on: EvalJudgeOn = "response") -> EvalJudgeSpec:
    """``check_template(template)`` (``TemplateVariableError`` → the service raises 422
    ``evals.judge_template_invalid`` with ``name``) and return the spec."""

def judge_values(ctx: GradeContext, spec: EvalJudgeSpec) -> dict[str, str]:
    """``inputs`` = utterance (plus history lines ``"earlier: …"``); ``outputs`` = response, or the product text
    (``spec.on == "product"``, first product) or the draft text (``"draft"``); ``expectations`` =
    ``canonical_json([e.model_dump(mode="json") for e in case.expectations])``; ``trace`` = one line per tool call
    ``f"{name}({canonical_json(args)[:200]}) → {'ok' if ok else 'error'}"`` cut to ``TRACE_CAP`` characters."""

def normalise(raw: float, scale: EvalJudgeScale) -> float: ...           # 02 §10.1 step 4

async def run_judge(ctx: GradeContext, spec: EvalJudgeSpec, *, judge_ref: str | None,
                    extra_values: Mapping[str, str] | None = None) -> Score:
    """02 §10.1 steps 2–6:
    1. ``system = prompts.render("judge_v2", scale_instruction=…, anchors=ANCHORS[spec.scale])``.
    2. ``user = render(spec.template, judge_values(ctx, spec) | (extra_values or {}))`` + criteria as
       ``"\n\nCriteria:\n1. …"`` + examples as ``"\n\nExample (expected score {score}):\nInput: …\nOutput: …"``.
    3. ``completer = ctx.judges.completer(spec.model or ctx.settings.judge_model)``.
    4. ``asyncio.gather`` of ``spec.trials`` calls ``completer.complete_structured(system + "\n\n" + user,
       JudgeSample)`` with ``return_exceptions=True``.
    5. Aggregate per step 6 (median, majority, tie rule, rationale choice, ``details = {"samples": [{"score",
       "normalised", "passed", "reasoning"}], "sd": …}``); error kind ``judge_unavailable`` when every failure is a
       transport/provider exception (``is_transient_model_error`` from ``adk_agentic_toolkit.adk_utils`` or an
       ``OSError``/``TimeoutError``), else ``bad_output``.
    ``judge_ref`` is copied to the score."""

class JudgeParams(BaseModel):
    model_config = ConfigDict(extra="forbid")
    on: EvalJudgeOn = "response"

class JudgeGrader:                 # "judge", kind judge, L3
    async def grade(self, ctx: GradeContext) -> Score:
        """The spec: ``ctx.judge_specs[spec.judge_ref]`` when ``judge_ref``; else ``make_judge(DEFAULT_TEMPLATE,
        trials=ctx.settings.judge_trials, on=params.on)``. Needs a ``text`` expectation (reads, D-102)."""

async def run_label_judge(ctx: GradeContext, prompt_name: str, values: Mapping[str, str], *,
                          labels: Sequence[str]) -> LabelVerdict:
    """One classification call (no sampling) on the default judge model with the built-in prompt; a label not in
    ``labels`` raises ``ValueError("bad label")``."""
```

`judge_v2.md` holds the system text of 02 §10.1 step 2: one paragraph "You grade an assistant's answer against the
criteria the user gives.", then `{scale_instruction}`, then `{anchors}`, then the sentence "Length is not a quality:
do not reward longer answers.", then `Return JSON: {{"score": <number>, "passed": <true|false>, "reasoning":
"<one or two sentences>"}}` (braces doubled because the registry renders with `str.format`).
`scale_instruction` is EN `"Use the scale {scale}."` with the scale value inserted by the caller.

**Tests (`test_judge.py`):** `test_judge_aggregate_1_5_example` (raw `[4,5,3]` → value 0.75, passed True, sd 0.2041),
`test_judge_aggregate_threshold_example` (`[0.4,0.6,0.45]` → 0.45, False), `test_judge_aggregate_tie_example`
(`[0.7, invalid, 0.3]` → 0.5, True), `test_judge_aggregate_bad_output_example` (`[invalid, invalid, 0.9]` →
`bad_output`) — the four examples of 02 §10.1 step 6, an "invalid" sample being a `FakeJudge` raising
`ValueError`; `test_all_transport_errors_is_judge_unavailable`; `test_make_judge_refuses_unknown_variables`;
`test_template_values_are_not_formatted` (`{0.__class__}` in the answer reaches the prompt literally);
`test_trace_is_capped` (≤ 6000 chars); `test_model_fallback` (`FakeJudgeFactory.models == [settings.judge_model]`
when the spec's model is `""`); `test_label_judge_rejects_unknown_label`.

**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/graders/test_judge.py -q`, `make check`.

---

### BE-018 — User-agent versions: snapshot, store, service, routes 90–95 (C P1-10; D-146, D-213, D-230)

**Goal:** every agent change becomes an immutable numbered version; one draft per agent; restore; the six version
routes.

**Depends on:** BE-003, BE-004, BE-005.

**Files:**

| File | Change |
|---|---|
| `user_agents/services/versions.py` | NEW (≈ 120): pure snapshot helpers |
| `user_agents/services/agent_versions.py` | NEW (≈ 230): `AgentVersionsService` |
| `user_agents/models/dto.py` | + `AgentVersion` |
| `user_agents/models/ports.py` | + version methods on `UserAgentStore` |
| `user_agents/infra/stores/database_user_agent_store.py` | implement them (file ≈ 200) |
| `user_agents/services/user_agents_service.py` | snapshot on create/update/skill rename; `versions` attribute; `on_deleted` hooks (file stays ≤ 360) |
| `user_agents/api/routes.py` | routes 90–95, appended after the existing routes; rows 91–93 are declared before rows 94–95 (03 §5.5) |
| `user_agents/__init__.py` | export `AgentVersion`, `AgentVersionsService`, `fingerprint_of`, `snapshot_of` |
| `user_agents/messages.{en,fr}.yaml` | done in BE-005 |

```python
# user_agents/services/versions.py
SNAPSHOT_FIELDS: tuple[str, ...] = (
    "name", "description", "icon", "extends", "instructions", "tool_groups", "skills", "sources", "model",
)

def canonical_json(value: JsonValue) -> str:
    """D-032, a private copy: ``user_agents`` must not import ``evals``."""

def snapshot_of(agent: UserAgent, *, template: SkillDefinition | None) -> JsonObject:
    """``{field: getattr(agent, field) for field in SNAPSHOT_FIELDS}`` with lists as lists, plus
    ``template_version = template.config.version if template else ""`` (04 §4.2 note)."""

def fingerprint_of(snapshot: JsonObject) -> str:
    """``hashlib.sha256(canonical_json(snapshot).encode("utf-8")).hexdigest()``."""

def agent_of(base: UserAgent, snapshot: JsonObject) -> UserAgent:
    """*base* with every ``SNAPSHOT_FIELDS`` value of *snapshot*: the agent as that version defined it."""

def info_of(version: AgentVersion) -> AgentVersionInfo:
    """The wire model: the snapshot's fields spread, plus the row's metadata."""
```

```python
# user_agents/models/dto.py (added)
class AgentVersion(BaseModel):
    model_config = ConfigDict(frozen=True)
    version_id: str = Field(default_factory=lambda: uuid.uuid4().hex)
    agent_id: str
    version: int                                      # 0 = draft
    status: Literal["published", "draft"] = "published"
    snapshot: JsonObject
    template_version: str = ""
    fingerprint: str
    note: str = ""
    parent_version: int | None = None
    proposal_id: str | None = None
    created_by: str
    created_at: datetime = Field(default_factory=_now)
```

```python
# user_agents/models/ports.py (added to UserAgentStore)
    async def versions(self, agent_id: str) -> list[AgentVersion]: ...                # published, newest first
    async def version(self, agent_id: str, version: int) -> AgentVersion | None: ...  # 0 → the draft
    async def put_draft(self, version: AgentVersion) -> AgentVersion:
        """Upsert the (agent_id, 0) row in place (same ``version_id`` when it exists)."""
    async def delete_draft(self, agent_id: str) -> bool: ...
    async def create_with_version(self, agent: UserAgent, make: Callable[[UserAgent], AgentVersion]) -> UserAgent:
        """One transaction: insert the agent, insert ``make(agent)`` as v1, set ``current_version = 1``."""
    async def update_with_version(self, agent_id: str, changes: AgentChanges,
                                  make: Callable[[UserAgent, int], AgentVersion | None]) -> UserAgent | None:
        """One transaction: apply *changes*; ``make(updated, current_version)`` returns the next version or None
        (fingerprint unchanged); when not None insert it and set ``current_version = version.version``. Returns the
        agent as it now stands (None when gone)."""
```

`delete(agent_id)` also deletes every `user_agent_versions` row of the agent in the same transaction (D-093/R7).

```python
# user_agents/services/agent_versions.py
class AgentVersionsService:
    """The versions of an agent: list, read, the one draft (D-146), publish, restore (D-213)."""

    def __init__(self, store: UserAgentStore, agents: UserAgentsService) -> None: ...

    def maker(self, ident_user: str, *, note: str = "", parent_version: int | None = None,
              proposal_id: str | None = None) -> Callable[[UserAgent, int], AgentVersion | None]:
        """The ``make`` callback of ``update_with_version``: snapshot the updated agent with its template
        (``agents.template_of``); None when its fingerprint equals the current version's; else version
        ``current + 1`` with ``created_by = ident_user``."""

    async def list(self, agent_id: str, ident: RequestIdentity) -> AgentVersionsResponse:
        """``agents.owned`` (404 ``user_agents.not_found``); published newest first, ``current_version``, ``draft``."""
    async def get(self, agent_id: str, version: int, ident: RequestIdentity) -> AgentVersionInfo:
        """0 → the draft (404 ``user_agents.draft_not_found``); n → that version (404 ``user_agents.version_not_found``
        with ``agent_id``, ``version``)."""
    async def save_draft(self, agent_id: str, body: AgentPatch, ident: RequestIdentity) -> AgentVersionInfo:
        """Runs the same checks as ``UserAgentsService.update`` (``agents.checked_changes(agent, body, ident)``,
        see below) without touching the live agent; the draft's snapshot = the live agent with the changes applied;
        ``parent_version = agent.current_version``; upsert with ``put_draft``."""
    async def discard_draft(self, agent_id: str, ident: RequestIdentity) -> None:
        """404 ``user_agents.draft_not_found`` when none."""
    async def publish(self, agent_id: str, ident: RequestIdentity) -> AgentInfo:
        """The draft's snapshot as ``AgentChanges`` through ``update_with_version`` with
        ``maker(…, parent_version=current)`` — a draft identical to the live agent still makes no new version —
        then ``delete_draft``; returns the agent's info."""
    async def restore(self, agent_id: str, version: int, ident: RequestIdentity) -> AgentInfo:
        """404 ``user_agents.version_not_found`` for a missing or draft version; else an update to the snapshot's
        fields with ``note=f"restored v{version}"``, ``parent_version=version`` (creates ``current + 1`` unless the
        fingerprint is unchanged). 409 ``user_agents.template_gone`` as ``update``."""
    async def snapshot_at(self, agent_id: str, version: int) -> AgentVersion | None:
        """No ownership check: for the evals adapter (BE-026) and SBX-004/S-4."""
```

`UserAgentsService` changes (keep the file ≤ 360 lines):
- `__init__` gains `self.versions = AgentVersionsService(store, self)` and `self._on_deleted: list[Callable[[str],
  Awaitable[None]]] = []`, and the method `on_deleted(self, hook) -> None` appends.
- extract the body of `update` before `self._store.update(...)` into `async def checked_changes(self, agent:
  UserAgent, body: AgentPatch, ident: RequestIdentity) -> AgentChanges` (same checks, same errors, same order);
  `update` = `owned` + `checked_changes` + `store.update_with_version(agent_id, changes,
  self.versions.maker(ident.user_id))`.
- `create` uses `store.create_with_version(agent, lambda a: AgentVersion(agent_id=a.agent_id, version=1, …,
  created_by=ident.user_id))`.
- `skill_renamed` uses `update_with_version(…, self.versions.maker(owner, note="skill renamed"))`.
- `delete` awaits every `on_deleted` hook with the agent id after `store.delete` (a hook exception is logged as
  `user_agent_delete_hook_failed` and does not fail the delete).

Routes (`user_agents/api/routes.py`, each one `return await agents.versions.<verb>(…)`; 204 routes return
`Response(status_code=204)` after the call, two statements as the existing delete route does):

| Row | Decorator | Handler call |
|---|---|---|
| 90 | `@router.get("/v1/agents/{agent_id}/versions", response_model=AgentVersionsResponse, operation_id="agents.versions.list")` | `agents.versions.list(agent_id, ident)` |
| 91 | `@router.put("/v1/agents/{agent_id}/versions/draft", response_model=AgentVersionInfo, operation_id="agents.versions.draft")` | `agents.versions.save_draft(agent_id, body, ident)` |
| 92 | `@router.delete("/v1/agents/{agent_id}/versions/draft", status_code=204, operation_id="agents.versions.discard_draft")` | `agents.versions.discard_draft(agent_id, ident)` |
| 93 | `@router.post("/v1/agents/{agent_id}/versions/draft/publish", response_model=AgentInfo, operation_id="agents.versions.publish")` | `agents.versions.publish(agent_id, ident)` |
| 94 | `@router.get("/v1/agents/{agent_id}/versions/{version}", response_model=AgentVersionInfo, operation_id="agents.versions.get")` | `agents.versions.get(agent_id, version, ident)` (`version: int`) |
| 95 | `@router.post("/v1/agents/{agent_id}/versions/{version}/restore", response_model=AgentInfo, operation_id="agents.versions.restore")` | `agents.versions.restore(agent_id, version, ident)` |

Remove the `pytest.mark.skip` of BE-004's backfill-fingerprint test.

**Tests:**

| File :: test | Asserts |
|---|---|
| `tests/user_agents/services/test_versions.py::test_create_gives_v1` | `current_version == 1`, one published version with the agent's snapshot |
| `…::test_update_with_a_change_gives_v2` | instructions changed → v2, `parent_version` None, fingerprint differs |
| `…::test_update_without_a_change_keeps_the_version` | same fields → still v1 |
| `…::test_rename_is_a_change` | name change → v2 |
| `…::test_restore_gives_n_plus_1_with_old_fields` | v1 → v2 → restore 1 → v3 whose snapshot equals v1's except metadata, `note == "restored v1"`, `parent_version == 1` |
| `…::test_draft_does_not_touch_the_live_agent` | `save_draft` → `get(agent)` unchanged; `get(versions, 0)` is the draft; a second `save_draft` keeps one draft row |
| `…::test_publish_turns_the_draft_into_the_next_version` | v2 created, draft gone |
| `…::test_discard_draft` | 404 `user_agents.draft_not_found` afterwards |
| `…::test_missing_version_404` | `get(agent, 9)` raises `NotFoundError` with code `user_agents.version_not_found` |
| `…::test_other_owner_404` | Bob reading Alice's versions → `user_agents.not_found` |
| `…::test_delete_drops_versions_and_calls_hooks` | after delete, `store.versions` is empty and a registered hook got the id |
| `…::test_skill_renamed_snapshots` | a rename makes v2 with `note == "skill renamed"` |
| `tests/user_agents/infra/test_database_user_agent_store.py::test_put_draft_twice_keeps_one_row` | 04 §5.4 (create `tests/user_agents/infra/__init__.py`) |
| `…::test_unique_version_per_agent` | inserting a second v1 raises `IntegrityError` |
| `tests/user_agents/api/test_user_agents_routes.py::test_version_routes_are_mounted` | the six `operation_id`s exist in `app.openapi()`; `PUT …/versions/draft` resolves before `GET …/versions/{version}` |

Store tests use the `dsn` fixture of `tests/conftest.py`; service tests use `DatabaseUserAgentStore(dsn)` as
`test_user_agents_service.py` does.

**Acceptance:** `.venv/bin/python -m pytest tests/user_agents tests/agent_bootstrap/database -q`,
`.venv/bin/python scripts/check_routes.py`, `make check`.
**Done when:** [ ] all tests above green; [ ] `/v1/agents` responses carry `currentVersion`.

---

### BE-019 — `agentVersion` server key and pinned versions in turns (C P1-12; D-183)

**Goal:** a turn whose bag says `agentVersion = n` runs that version's snapshot, not the live row.

**Depends on:** BE-018.

**Files:**
- `common/metadata.py`: `AGENT_VERSION_KEY = "agentVersion"`; `SERVER_KEYS = frozenset({"phase", "brief",
  "placed_on", AGENT_VERSION_KEY})` (OPS-011 adds `EVAL_RUN_KEY` the same way); `TurnMetadata.agent_version`
  property: the value when it is an `int` (not a `bool`) ≥ 0, else None.
- `agent_bootstrap/conversation/binding.py`: `ReaderAgents = Callable[[str, str | None, int | None],
  Awaitable["SkillDefinition"]]`; `agent_route`, `runs_as` and `_reader_agent` pass `metadata.agent_version`
  (`_reader_agent(self, agent_id, user_id, version)`).
- `agent_bootstrap/factory/user_agents.py::agent_tasks`: `async def task(agent_id: str, user_id: str | None, version:
  int | None = None)`; with a version: `pinned = await store.version(agent_id, version)` (0 = draft); None →
  `SkillNotFoundError(f"agent {agent_id} v{version}")`; `agent = agent_of(agent, pinned.snapshot)`; the rest
  unchanged.
- `agent_bootstrap/factory/flows.py` line ≈ 99 is unchanged (it passes `agent_tasks(...)`).
- Verify R2: `grep -n "SERVER_KEYS" -r src/adk_agentic_toolkit/planner src/adk_agentic_toolkit/agent_bootstrap` — every
  place that builds a plan step's bag from the turn's bag must keep `agentVersion`; when a step bag is built by a
  key whitelist, add `AGENT_VERSION_KEY` to that whitelist.

**Tests:** `tests/agent_bootstrap/factory/test_agent_tasks_versions.py`:

| Test | Asserts |
|---|---|
| `test_pinned_version_runs_the_snapshot` | agent v1 instructions "A", live updated to "B"; `task(id, owner, 1)` returns a definition whose prompt contains "A" and not "B" |
| `test_no_version_runs_the_live_row` | `task(id, owner)` contains "B" |
| `test_draft_version_zero` | after `save_draft` with "C", `task(id, owner, 0)` contains "C" |
| `test_missing_version_raises` | `task(id, owner, 9)` raises `SkillNotFoundError` |
| `test_client_cannot_send_agent_version` | `TurnMetadata.parse({"agentVersion": 1}, max_keys=…, max_bytes=…)` raises `ValueError` |
| `test_metadata_reads_agent_version` | `TurnMetadata({"agentVersion": 2}).agent_version == 2`; `True` → None |

**Acceptance:** `.venv/bin/python -m pytest tests/agent_bootstrap/factory/test_agent_tasks_versions.py tests/agent_bootstrap/test_metadata.py -q`, `make check`.

---

### BE-020 — Eval stores (C P1-13; 04 §5.4)

**Goal:** the database adapters of the store ports of BE-011 for datasets, cases, fixtures, runs, trials and judges.

**Depends on:** BE-004, BE-011.

**Files (all NEW):** `evals/infra/__init__.py` (exports the six classes), `evals/infra/stores/__init__.py`,
`rows.py` (≈ 40: `detached`), `database_dataset_store.py` (≈ 220, `DatabaseDatasetStore(DatasetStore)`),
`database_case_store.py` (≈ 240, `DatabaseCaseStore(CaseStore, FixtureStore)`), `database_run_store.py` (≈ 200,
`DatabaseRunStore(RunStore)`), `database_trial_store.py` (≈ 220, `DatabaseTrialStore(TrialStore)`),
`database_judge_store.py` (≈ 160, `DatabaseJudgeStore(JudgeStore)`). Each class: `def __init__(self, dsn: str) ->
None: self.db = DatabaseConnector(dsn)`, as `DatabaseUserAgentStore` does.

```python
# evals/infra/stores/rows.py
def detached[R: SQLModel](row: R) -> R:
    """``type(row).model_validate(row.model_dump())`` — a copy no session owns (§0.2 rule 8)."""
```

Implementation rules (beyond the port docstrings):
- `DatabaseRunStore.add_run(row, *, then: Callable[[EvalRunRow], Awaitable[None]] | None = None)` — **this is the
  one signature change from the BE-011 port** (update the port too): inside one `@transactional` method it adds
  the row, flushes, then `await then(row)`; `EvalsService.start_run` passes `pipeline.publish_prepare` as
  `then`, so `OutboxService.publish` (itself `@transactional`) joins the same transaction (08 §0.4).
- `DatabaseTrialStore.add_trial`: insert-or-ignore on `uq_eval_trials_key` exactly as
  `outbox/infra/stores/database_outbox_store.py` does (`_insert_or_ignore_sqlite` with `sqlite_insert(...)
  .on_conflict_do_nothing(index_elements=["run_id", "case_id", "trial_index"])` on SQLite, a `begin_nested()`
  savepoint catching `IntegrityError` elsewhere); the scores are added only when the trial row was inserted.
- `DatabaseDatasetStore.tag_version`: one transaction — `UPDATE eval_dataset_versions SET tag = '' WHERE dataset_id =
  :d AND tag = :t AND version != :v`, then set the tag (D-080).
- `DatabaseDatasetStore.delete_dataset`: one transaction deleting versions, cases, fixtures, then the dataset.
- `DatabaseRunStore.unsettled_count`: `status NOT IN ('cancelled', 'succeeded', 'failed', 'budget_exceeded')`.
- `DatabaseRunStore.spend_since`: `SELECT COALESCE(SUM(spent_usd), 0) FROM eval_runs WHERE created_at >= :since
  [AND owner = :owner]`.
- `DatabaseCaseStore.cases(…, tag=…)`: JSON list filtering is done in Python after the SQL filter on `dataset_id`
  and the scalar columns (portable across SQLite and PostgreSQL).
- Every list is ordered as its port docstring says, with the primary key as the tie breaker.

**Tests:** `tests/evals/infra/stores/test_database_eval_store.py` (create `tests/evals/infra/__init__.py`,
`tests/evals/infra/stores/__init__.py`), all on the `dsn` fixture:

| Test | Asserts |
|---|---|
| `test_dataset_crud_and_counts` | add, get, update, `counts` with 3 active (2 train, 1 holdout), 1 candidate, 1 archived, 1 quick → `DatasetCounts(3, 1, 1, 1, {"train":2,"dev":0,"holdout":1}, 0)` |
| `test_tag_moves_between_versions` | tag v1 "baseline", tag v2 "baseline" → v1 tag "" and v2 "baseline" |
| `test_add_version_updates_latest` | `dataset.latest_version == 2` and fingerprint copied |
| `test_case_filters` | status, quick, role, tag, source and `q` filters each return the expected ids in position order |
| `test_fixture_name_unique` | a second fixture with the same `(dataset_id, name)` raises `IntegrityError` |
| `test_trial_insert_or_ignore` | `add_trial` twice with the same key → second returns False and the score count is unchanged (04 §5.4) |
| `test_done_keys` | returns `{TrialKey("c1", 0), TrialKey("c1", 1)}` |
| `test_add_run_then_runs_in_the_same_transaction` | a `then` that raises → no run row exists afterwards |
| `test_unsettled_count_and_spend_since` | two running + one succeeded → 2; spend sums only runs after `since` |
| `test_delete_runs_returns_bundle_refs` | returns the non-null refs and leaves no trial, score or event row |
| `test_judge_versions` | `add_version` bumps `current_version`; `versions` newest first; `set_alignment` stores the JSON |
| `test_rows_are_detached` | mutating a returned row and reading again returns the stored value |

**Acceptance:** `.venv/bin/python -m pytest tests/evals/infra -q`, `.venv/bin/python scripts/check_transactions.py`, `make check`.

---

### BE-021 — `EvalsService`: datasets, cases, versions, cascades (C P1-17 part; 03 §3.1, §4; D-071…D-081, D-093)

**Goal:** every dataset and case use case of the P1 routes, behind one facade the routers and 08 call.

**Depends on:** BE-009, BE-012, BE-020.

**Files:** `evals/services/evals_service.py` (≈ 200: facade), `dataset_service.py` (≈ 330), `case_service.py`
(≈ 360), `version_service.py` (≈ 200), `evals/services/mappers.py` (≈ 250: row → wire model functions); tests
`tests/evals/services/test_dataset_service.py`, `test_case_service.py`, `test_version_service.py`.

```python
# evals/services/evals_service.py
@dataclass(frozen=True)
class EvalsDeps:
    config: EvalsConfig
    datasets: DatasetStore
    cases: CaseStore
    fixtures: FixtureStore
    runs: RunStore
    trials: TrialStore
    judges: JudgeStore
    agents: AgentVersions
    registry: GraderRegistry
    pipeline: PipelinePort
    retention: RetentionPort
    jobs: EvalJobs
    notifier: EvalNotifier
    blobs: EvalBlobs
    owns_agent: Callable[[str, str], Awaitable[bool]]      # (agent_id, user_id) → the caller owns it
    feedback: FeedbackSource | None = None                 # P2 (BE-041)
    evidence: WandEvidence | None = None                   # P2 (BE-045)
    exporter: BundleExport | None = None                   # P2 (BE-043; 08 OPS-014's class)
    ops: OpsStore | None = None                            # P3 (BE-050)
    wand: WandStore | None = None                          # P2 (BE-045)
    outbox: OutboxPort | None = None                       # P3 monitor scheduling (08's OutboxPort, BE-051)
    capture_handler: Callable[..., Awaitable[None]] | None = None   # P2: SBX-008 CaptureService.handle
    tool_effects: Mapping[str, str] = field(default_factory=dict)   # P2: tool → effects, for capture_precheck

class EvalsService:
    """The API's use cases. Each area is a sub-service attribute the routes call (``evals.datasets.create(…)``);
    the three methods 08 names (08 §0.4) are also methods of this class."""

    def __init__(self, deps: EvalsDeps) -> None:
        self.deps = deps
        self.datasets = DatasetService(deps)
        self.cases = CaseService(deps, self.datasets)
        self.versions = VersionService(deps, self.datasets)
        self.runs = EvalRunService(deps, self.datasets, self.versions)      # BE-022
        self.graders = GraderService(deps, self.datasets)                    # BE-025
        self.imports = ImportService(deps, self.cases, self.versions)        # BE-024
        # P2/P3 sub-services are added by their tasks: fixtures, judges, compare, wand, monitors, review, …

    async def start_run(self, body: EvalRunBody, ident: RequestIdentity) -> EvalRunInfo:
        return await self.runs.start(body, ident)
    async def cancel_run(self, run_id: str, ident: RequestIdentity) -> EvalRunInfo:
        return await self.runs.cancel(run_id, ident)
    async def agent_deleted(self, agent_id: str) -> None:
        """D-093, in this order: every run of the agent (``runs.run_ids(agent_id=…)``) → ``retention.delete_runs``
        (OPS-015 deletes bundles and trial artifacts) then ``runs.delete_runs``; every dataset tied to the agent
        (``datasets.datasets_of_agent``) → ``DatasetService.delete_owned`` (fixture blobs then rows); then the P2/P3
        cascades their tasks add (wand sessions, proposals, looks, monitors, alerts, insights, review queues). A
        failure is logged (``eval_cascade_failed``) and the next step still runs."""
```

```python
# evals/services/dataset_service.py
class DatasetService:
    def __init__(self, deps: EvalsDeps) -> None: ...

    async def owned(self, dataset_id: str, user_id: str) -> EvalDatasetRow:
        """The caller's dataset or 404 ``evals.dataset_not_found`` (``dataset_id``)."""
    async def page(self, ident: RequestIdentity, page: PageRequest, *, agent_id: str | None, q: str) -> Page[EvalDatasetInfo]:
        """``datasets_of`` → infos → ``page_of(items, page, key=lambda d: d.dataset_id)``."""
    async def create(self, body: EvalDatasetBody, ident: RequestIdentity) -> EvalDatasetInfo:
        """03 §3.1 rules 1–5: ``agent_id`` owned (``owns_agent``) else 404 ``user_agents.not_found``;
        ``registry.validate_all(body.graders)``; ``primary_metric`` names a grader → else 422
        ``evals.primary_metric_unknown``; ``judge_ref``s owned (``JudgeStore.judge`` + owner) → else 404
        ``evals.judge_not_found``. Row: ``dataset_id = uuid4().hex``, ``quick_seed = 0``, ``quick_size =
        body.quick_size``, ``fingerprint = case_set_fingerprint([])``, ``latest_version = 0``."""
    async def get(self, dataset_id: str, ident: RequestIdentity) -> EvalDatasetInfo: ...
    async def update(self, dataset_id: str, patch: EvalDatasetPatch, ident: RequestIdentity) -> EvalDatasetInfo:
        """The same rules for the fields present; ``primary_metric`` is checked against the graders as they will
        stand."""
    async def delete(self, dataset_id: str, ident: RequestIdentity) -> None:
        """Owner check, then ``delete_owned``."""
    async def delete_owned(self, dataset_id: str) -> None:
        """Runs of the dataset → ``retention.delete_runs`` + ``runs.delete_runs``; ``datasets.delete_dataset`` →
        delete each returned fixture ``storage_key`` from ``blobs`` (a missing blob is ignored)."""
    async def info(self, row: EvalDatasetRow) -> EvalDatasetInfo:
        """``mappers.dataset_info(row, await datasets.counts(row.dataset_id))``."""
    async def touch_fingerprint(self, dataset_id: str) -> str:
        """Recomputes the working-set fingerprint (active + candidate cases as snapshots) and stores it."""
```

```python
# evals/services/case_service.py
class CaseService:
    async def page(self, dataset_id: str, ident: RequestIdentity, page: PageRequest, *, status: str | None,
                   quick: bool | None, role: str | None, tag: str | None, source: str | None, q: str) -> Page[EvalCaseInfo]: ...
    async def add(self, dataset_id: str, body: EvalCasesBody, ident: RequestIdentity) -> EvalCasesResponse:
        """Route 10: the rules listed below, in that order."""
```

The exact rules of `CaseService.add` (copy this list into its docstring):

1. Dataset owned (404 `evals.dataset_not_found`).
2. `count_cases(dataset) + len(body.cases) > config.max_cases_per_dataset` → 409 `evals.dataset_full` (`max`).
3. Per case, in body order, stop at the first failure (no case is written when one fails):
   a. two expectations with the same `kind` → 422 `evals.expectation_duplicate_kind` (`kind`);
   b. a metadata key in `{"agent", "agentVersion", "evalRun"}` → 422 `evals.server_key_refused` (`key`);
   c. a `fixture_ids` entry not a fixture of the dataset, or an extraction `document` / contract `fixture` name not a
      fixture of the right kind → 404 `evals.fixture_not_found` (`fixture`) — 03 §3.1 rule 8 lists 422 for this key
      but 03 §6 gives the key status 404; **03 §6 wins** (the key's class is `NotFoundError`);
   d. `status == "archived"` → 422 `evals.case_not_active` (the only §6 key about an unusable status on creation);
   e. `status == "active"` with no expectation → 422 `evals.case_needs_expectation`.
4. Rows: `case_id = uuid4().hex`, `position = next_position + i`, `source = "manual"`, `reviewed_by = None`,
   `role` from `subset.assign_roles(dataset_id, [(case_id, stratum_of(output_type, tags), "manual")…],
   seed=dataset.quick_seed)`, `quick = False`; then `add_cases`, `touch_fingerprint`, and when the dataset has fewer
   than `quick_size` quick cases, `VersionService.refresh_quick(dataset_id, keep_existing=True)` (D-076).
5. Returns the created cases as `EvalCaseInfo` in body order.

```python
    async def update(self, dataset_id: str, case_id: str, patch: EvalCasePatch, ident: RequestIdentity) -> EvalCaseInfo:
        """404 ``evals.case_not_found`` (``case_id``) unless the case is in the owned dataset. Rules 3a–3c for the
        fields present; the resulting status ``active`` with no expectation (after the patch) → 422
        ``evals.case_needs_expectation``; moving a generated-source case to ``active`` sets ``reviewed_by =
        ident.user_id`` (D-073); ``quick = True`` on a case that is not active (after the patch) → 422
        ``evals.case_not_active``; a case leaving ``active`` gets ``quick = False``. ``touch_fingerprint``."""
    async def delete(self, dataset_id: str, case_id: str, ident: RequestIdentity) -> None: ...
    def snapshot(self, row: EvalCaseRow) -> EvalCaseSnapshot: ...       # mappers.case_snapshot
```

```python
# evals/services/version_service.py
class VersionService:
    async def list(self, dataset_id: str, ident: RequestIdentity) -> EvalDatasetVersionsResponse: ...   # route 6
    async def current(self, dataset_id: str, *, created_by: str, note: str) -> EvalDatasetVersionRow:
        """D-079 (b): the snapshots of every active and candidate case; when ``case_set_fingerprint`` equals the
        latest version's fingerprint return that version; else write version ``latest + 1`` with ``parent =
        latest or None``, ``graders`` = the dataset's, ``case_count`` = active cases."""
    async def create(self, dataset_id: str, *, created_by: str, note: str) -> EvalDatasetVersionRow:
        """D-079 (a, c): always a new version (import commit, holdout refresh), even when the fingerprint is
        unchanged; recomputes the quick sample first (``refresh_quick(keep_existing=True)``)."""
    async def refresh_quick(self, dataset_id: str, *, keep_existing: bool) -> int:
        """``subset.quick_sample`` over active cases with the dataset's ``quick_size``/``quick_seed``;
        ``cases.set_quick``; returns the count."""
    async def snapshots(self, dataset_id: str, version: int) -> list[EvalCaseSnapshot]:
        """The pinned version's cases (404 ``evals.version_not_found``)."""
```

`mappers.py` holds `dataset_info(row, counts) -> EvalDatasetInfo`, `case_info(row) -> EvalCaseInfo` (computed fields
of 03 §4: `effective_cluster_id`, `headline`), `case_snapshot(row) -> EvalCaseSnapshot`, `version_info(row)`,
`fixture_info(row)` (`content_url`), `run_info(row, *, with_compare: bool)`, `trial_info(row, scores, case, *,
full_response: bool, retention_days: int)` (03 §4: `outcome`, `has_bundle`; `response` cut to 500 characters unless
`full_response`), `score_info(row)` (`rationale`), `judge_info(row, versions)`, `event_info(row)` (`message =
message("evals.log." + code, **params)` in the caller's locale). Every mapper is a pure function.

**Tests:**

| File :: test | Asserts |
|---|---|
| `test_dataset_service.py::test_create_checks_agent_ownership` | `agent_id` of another user → `user_agents.not_found` |
| `…::test_primary_metric_must_name_a_grader` | → `evals.primary_metric_unknown` |
| `…::test_unknown_judge_ref` | → `evals.judge_not_found` |
| `…::test_other_owner_gets_404` | `get` by Bob → `evals.dataset_not_found` |
| `…::test_delete_cascades_runs_and_fixture_blobs` | `FakeRetention` got the run ids, `FakeBlobs` lost the fixture key |
| `test_case_service.py::test_add_assigns_roles_and_positions` | 12 cases → stratified roles (6/2/4 for one stratum), positions 0..11 |
| `…::test_add_refusals_in_order` | one parametrised case per rule 3a–3e with the expected key and status |
| `…::test_dataset_full` | `max_cases_per_dataset=3`, adding 4 → 409 `evals.dataset_full` with `max=3` |
| `…::test_activating_a_generated_case_records_the_reviewer` | `source="synth"` candidate patched to active → `reviewed_by == "u1"` |
| `…::test_quick_on_inactive_refused` | → `evals.case_not_active` |
| `…::test_headline_computed_field` | manual active → True; synth active unreviewed → False |
| `test_version_service.py::test_current_reuses_an_unchanged_version` | two calls without edits → same version number |
| `…::test_current_after_an_edit_makes_a_new_version` | version 2 with `parent == 1` |
| `…::test_quick_sample_after_adding_cases` | adding 60 cases with `quick_size=50` → 50 quick |
| `test_evals_service.py::test_agent_deleted_cascade` | runs and datasets of the agent gone; another agent's untouched |

Tests build the service with the memory fakes (`fakes.evals`) and a real `default_registry()`.

**Acceptance:** `.venv/bin/python -m pytest tests/evals/services -q`, `make check`.

---

### BE-022 — Runs: planning, estimate, start, cancel, reads, `RunPlanner`, `EvalTrialWork` (C P1-14, P1-17 part; 03 §3.2; D-140…D-151)

**Goal:** everything a run needs on the request side, the one-trial composition OPS-007 calls, and the run reads.

**Depends on:** BE-012, BE-013, BE-017, BE-020, BE-021.

**Files:** `evals/services/run_planning.py` (≈ 300: `RunPlanner`), `estimate.py` (≈ 200: `Estimator`),
`run_service.py` (≈ 330: `EvalRunService`), `run_reads.py` (≈ 300: `RunReads` — trials, turns, bundle, SSE),
`trial_work.py` (≈ 360: `SandboxTrialAgent`, `EvalTrialWork`); `evals/models/run_ports.py` gains `AppEventFeed`;
tests `tests/evals/services/test_run_planning.py`, `test_estimate.py`, `test_run_service.py`, `test_run_reads.py`,
`test_trial_work.py`.

```python
# evals/models/run_ports.py (added)
class AppEventFeed(Protocol):
    """The owner's app-event frames (``app_events`` ``UserEventStream.frames``), wired in BE-026."""
    def frames(self, user_id: str, is_disconnected: Callable[[], Awaitable[bool]]) -> AsyncIterator[JsonObject]: ...
```

```python
# evals/services/run_planning.py
SETTLED: frozenset[str] = frozenset({"cancelled", "succeeded", "failed", "budget_exceeded"})   # D-137
CALIBRATE_CASES: Final = 10                                                                     # D-151

@dataclass(frozen=True)
class PlannedRun:
    row: EvalRunRow          # status "queued", every column set
    spec: RunSpec
    agent: ResolvedAgent
    graders: list[EvalGraderSpec]

class RunPlanner:
    def __init__(self, deps: EvalsDeps, datasets: DatasetService, versions: VersionService) -> None: ...

    async def plan(self, run: EvalRunRow) -> RunPlan:
        """08's ``RunPlanner`` port (OPS-006), called by prepare: ``spec = RunSpec.model_validate(run.spec)``;
        ``keys`` = ``EvalTrialKey(case_id, i)`` for each ``spec.case_ids`` (position order) and ``i`` in
        ``range(spec.trials)``, trial index ascending — not shuffled (OPS-006 shuffles); ``RunPlan(agent_id,
        agent_version, agent_fingerprint, fingerprint=run.fingerprint, spec=run.spec, keys, cases=len(case_ids),
        trials, seed, template_drift=run.template_drift)``. The agent version is re-checked with ``agents.resolve``
        (a version deleted since the start raises its ``NotFoundError``, which OPS-006 turns into a failed run)."""

    async def plan_request(self, body: EvalRunBody, owner: str, *, purpose: EvalRunPurpose | None = None,
                   monitor_id: str | None = None, proposal_id: str | None = None,
                   case_ids: Sequence[str] | None = None, check_budgets: bool = True) -> PlannedRun:
        """03 §3.2 in order. Steps (each a private method ≤ 60 lines):
        1. ``_scope_objects``: dataset owned (404 ``evals.dataset_not_found``); ``owns_agent(agent_id, owner)`` else
           404 ``user_agents.not_found``; ``dataset.agent_id`` set and ≠ ``body.agent_id`` → 422
           ``evals.dataset_agent_mismatch``.
        2. ``agent = await agents.resolve(body.agent_id, body.agent_version, owner=owner)`` (D-146 errors).
        3. Baseline: ``body.baseline_run_id`` → the run owned (404 ``evals.run_not_found``); its ``dataset_id`` ≠ →
           422 ``evals.compare_dataset_mismatch``; not settled → 409 ``evals.run_not_settled``.
        4. Graders: ``body.graders`` or the dataset's → ``registry.validate_all``; every ``judge_ref`` owned
           (404 ``evals.judge_not_found``) and its spec frozen in ``judge_specs``.
        5. Version: ``versions.current(dataset_id, created_by=owner, note="run")`` → snapshots.
        6. Selection (D-144, D-151): ``calibrate`` → scope ``quick``, trials 1, the first ``CALIBRATE_CASES`` active
           quick cases in position order; else active cases (``quick`` ones when scope quick) whose tags intersect
           ``body.tags`` when non-empty; ``case_ids`` given (monitor/wand callers) → exactly those, intersected
           with the active snapshots, in position order. ``trials = body.trials or (quick_trials if quick else
           full_trials)``.
        7. Fixtures gate (D-091): until BE-030, the dataset has a fixture or a selected case has ``fixture_ids`` →
           422 ``evals.fixtures_unsupported``.
        8. Variants: until BE-053, ``body.variants`` non-empty → 422 ``evals.variants_unavailable``.
        9. Empty selection → 422 ``evals.dataset_empty``; ``len × trials > max_trials_per_run`` → 422
           ``evals.run_too_large`` (``count``, ``max``).
        10. ``unsettled_count(owner) >= max_concurrent_runs_per_user`` → 409 ``evals.too_many_runs`` (``count``).
        11. When ``check_budgets``: ``estimate = Estimator.estimate(...)``; ``estimate.usd > budget`` → 422
            ``evals.budget_too_small`` (``estimate``, ``budget`` formatted with two decimals); daily: ``spend_since(
            now − 24 h, owner=owner) + estimate.usd > daily_budget_usd_per_user`` → 409
            ``evals.daily_budget_exceeded`` (``budget``); monthly: ``spend_since(first instant of the UTC month) +
            estimate.usd > monthly_budget_usd`` → 409 ``evals.monthly_budget_exceeded`` (``budget``).
        12. Purpose: the argument when given; else ``"playground"`` when ``agent.version == 0``; else
            ``"calibrate"`` when ``body.calibrate``; else ``"normal"`` (D-151).
        13. ``RunSpec`` and the row: ``run_id = uuid4().hex``; ``target = {"kind": "user_agent", "agent_id": …,
            "version": agent.version}`` (D-261); ``fingerprint = run_fingerprint(...)`` (D-148);
            ``budget_usd = body.budget_usd if not None else config.default_budget_usd``; ``trials_total = len ×
            trials``; ``template_drift = agent.template_drift``; ``status = "queued"``."""
```

```python
# evals/services/estimate.py
#: Per-trial guesses used when no earlier run exists (decided in this file; not in 00 §N).
GUESS_PROMPT_TOKENS: Final = 8000
GUESS_COMPLETION_TOKENS: Final = 1000
GUESS_MODEL_CALLS: Final = 4
GUESS_SECONDS: Final = 30.0
#: Per judge sample.
GUESS_JUDGE_PROMPT_TOKENS: Final = 2000
GUESS_JUDGE_COMPLETION_TOKENS: Final = 300
DEFAULT_DISCORDANCE: Final = 0.20                     # D-057
MDE_MIN_CASES: Final = 10

class Estimator:
    def __init__(self, deps: EvalsDeps) -> None: ...

    async def estimate(self, *, agent: ResolvedAgent, dataset: EvalDatasetRow, cases: int, trials: int,
                       graders: Sequence[EvalGraderSpec], judge_specs: Mapping[str, EvalJudgeSpec],
                       budget_usd: float, margin: float | None) -> EvalCostEstimate:
        """1. Basis ``last_run``: the newest of ``settled_runs(agent_id, dataset_id, limit=1)`` → per-trial means
           ``usd = spent_usd/trials_done``, ``tokens = spent_tokens/trials_done``, ``model_calls`` and ``seconds``
           from that run's trials' ``cost`` (means).
        2. Else ``model_prices`` when ``agent.model`` (or the judge model for judge tokens) has a price: per trial
           ``tokens = GUESS_PROMPT + GUESS_COMPLETION + Σ judge graders (samples × (GUESS_JUDGE_PROMPT +
           GUESS_JUDGE_COMPLETION))``, ``usd = usd_of(...)`` with those tokens.
        3. Else ``tokens_only``: the same tokens, ``usd = 0`` (D-141).
        4. Totals × ``trial_count = cases × trials``; ``seconds = per_trial_seconds ×
           ceil(trial_count / (shard_concurrency × trial_concurrency))``.
        5. ``within_budget = usd <= budget_usd``.
        6. ``p_d = await discordance(agent_id, dataset_id)``; when ``cases >= MDE_MIN_CASES``: ``mde_points =
           100 × stats.mde(cases, p_d)`` (None when ``mde`` returns None) and ``n_needed = stats.n_needed(p_d, m)``
           with ``m = margin or dataset.margin or 0.02``; else both None."""

    async def discordance(self, agent_id: str, dataset_id: str) -> float:
        """D-057: the last two settled runs of the agent on the dataset → share of their common cases whose
        majority pass (``ŝ > 0.5``) differs; fewer than two runs or no common case → ``DEFAULT_DISCORDANCE``."""
```

```python
# evals/services/run_service.py
class EvalRunService:
    def __init__(self, deps: EvalsDeps, datasets: DatasetService, versions: VersionService) -> None:
        self.planner = RunPlanner(deps, datasets, versions)
        self.estimator = Estimator(deps)
        self.reads = RunReads(deps)
        ...

    async def estimate(self, body: EvalRunBody, ident: RequestIdentity) -> EvalCostEstimate:
        """Route 35: ``planner.plan_request(body, ident.user_id, check_budgets=False)`` (all other refusals apply) then
        ``Estimator.estimate`` of the planned run; nothing is written except a dataset version when the working
        set changed (D-079 b)."""
    async def start(self, body: EvalRunBody, ident: RequestIdentity) -> EvalRunInfo:
        """Route 36: ``plan_request`` then ``runs.add_run(row, then=pipeline.publish_prepare)`` (one transaction,
        08 §0.4); returns ``run_info(row)`` (202)."""
    async def start_as(self, body: EvalRunBody, owner: str, *, purpose: EvalRunPurpose, monitor_id: str | None = None,
                       proposal_id: str | None = None, case_ids: Sequence[str] | None = None,
                       check_budgets: bool = True) -> EvalRunRow:
        """The same for monitors (BE-051) and the wand (BE-045, BE-060)."""
    async def cancel(self, run_id: str, ident: RequestIdentity) -> EvalRunInfo:
        """Route 39 (D-138): run owned (404 ``evals.run_not_found``); settled → 409 ``evals.run_settled``; then
        ``pipeline.cancel(run_id, user_id=ident.user_id)``; returns the run as it now stands (202)."""
    async def page(self, ident: RequestIdentity, page: PageRequest, *, agent_id: str | None, dataset_id: str | None,
                   status: str | None, purpose: str | None) -> Page[EvalRunInfo]:
        """Route 37: newest first; ``summary.compare = None`` on each (03 §2.8 note)."""
    async def get(self, run_id: str, ident: RequestIdentity) -> EvalRunInfo: ...      # route 38, full summary
    async def owned(self, run_id: str, user_id: str) -> EvalRunRow: ...               # 404 evals.run_not_found
```

```python
# evals/services/run_reads.py
class RunReads:
    async def sealed(self, run: EvalRunRow) -> bool:
        """D-203: ``run.purpose == "wand_confirm"`` and no ``eval_holdout_looks`` row with ``unseal = True`` for
        ``run.run_id`` (``deps.wand`` None → sealed)."""
    async def trials_page(self, run_id: str, ident: RequestIdentity, page: PageRequest, *, outcome: str | None,
                          grader: str | None, passed: bool | None, tag: str | None, cluster: str | None,
                          case_id: str | None) -> Page[EvalTrialInfo]:
        """Route 43: owned run; sealed → 403 ``evals.holdout_sealed``; trials ordered by (case position,
        trial_index) using the pinned version's positions; filters: ``outcome`` (computed), ``grader`` (the trial
        has a score with that ``name`` whose ``passed`` is False), ``passed`` (trial column), ``tag`` and ``cluster``
        (from the case snapshot: tag membership, ``effective_cluster_id``), ``case_id``; responses cut to 500."""
    async def trial(self, run_id: str, trial_id: str, ident: RequestIdentity) -> EvalTrialInfo:
        """Route 44: owned, seal, 404 ``evals.trial_not_found``; ``ended_at`` older than ``retention_days`` → 410
        ``evals.trial_expired`` (``days``); full response."""
    async def bundle(self, run_id: str, trial_id: str, ident: RequestIdentity) -> EvalTraceBundle:
        """Route 46: owned, seal, trial; ``bundle_ref`` None or older than retention → 410 ``evals.bundle_expired``
        (``days``); ``EvalTraceBundle.model_validate_json(gzip.decompress((await blobs.get(ref))[0]))``; a missing
        blob → the same 410."""
    async def turns(self, run_id: str, trial_id: str, ident: RequestIdentity) -> EvalTrialTurns:
        """Route 45: ``bundle(...)`` → ``EvalTrialTurns(session_id=trial.session_id, turns=bundle.turns)`` (D-229)."""
    async def events(self, run_id: str, ident: RequestIdentity,
                     is_disconnected: Callable[[], Awaitable[bool]]) -> AsyncIterator[JsonObject]:
        """Route 42 (03 §7.2): owned run (the 404 is raised before the first frame); yield
        ``{"event": "snapshot", "data": run_info_json}``; when settled yield one ``eval_run_settled`` frame built
        from the row (``EvalRunSettledEvent``) and stop; else forward each ``feed.frames(owner, is_disconnected)``
        frame whose ``event`` is ``eval_progress`` or ``eval_run_settled`` and whose JSON ``data.runId == run_id``;
        stop after the first ``eval_run_settled``."""
```

```python
# evals/services/trial_work.py
class SandboxTrialAgent(TrialAgent):
    """08's ``SandboxAgent`` + the trial's ``GateRecorder`` seen as a ``TrialAgent``: every ``EvaluableAgent``
    method delegates to ``sandbox.evaluable``; ``intents`` → ``recorder.intents``; ``flags`` →
    ``sorted(recorder.flags)``; ``artifacts`` → ``sandbox.artifacts(session_id, owner)`` mapped to
    ``EvalTrialArtifact`` (``text`` = the decoded bytes for kinds chart/diagram/markdown/text up to 200000
    characters, D-199; ``url`` None — OPS-012 sets it when it copies the bytes) plus ``{name: data}``;
    ``citations``/``turns``/``chunk`` → the methods BE-026 adds to ``AgentUnderEval`` (``sandbox.evaluable``)."""
    def __init__(self, sandbox: SandboxAgent, recorder: GateRecorder, *, owner: str) -> None: ...

class EvalTrialWork(TrialWork):
    """08's ``TrialWork`` port (OPS-007): ``TrialRunner`` then ``grade_all``, assembled into a ``TrialOutcome``."""

    def __init__(self, registry: GraderRegistry, *, settings: GradeSettings, judges: JudgeFactory,
                 prompts: PromptRegistry, config: EvalsConfig, judge_specs: JudgeSpecSource,
                 fixtures: FixtureReader | None) -> None: ...

    async def run(self, agent: SandboxAgent, ctx: TrialContext) -> TrialOutcome:
        """1. ``spec = RunSpec.model_validate(ctx.run.spec)``; ``case = EvalCaseSnapshot.model_validate(ctx.case)``;
           ``trial_id = trial_id_of(run_id, case_id, trial_index)``; ``session_id = ctx.session_id`` (D-034).
        2. ``output = await TrialRunner(SandboxTrialAgent(agent, ctx.recorder, owner=run.owner),
           timeout_s=config.trial_timeout_s, token_prices=…, bundle_max_chars=…).run(TrialRequest(case,
           session_id, run.owner, spec.agent_id, spec.agent_version))``.
        3. Span ids: ``steps[i].span_id = f"{trial_id}:{i}"``, ``seq = i``; each ``ToolCall`` gets the span of its
           step; ``parent_span_id`` resolved through ``call_id``.
        4. ``verdict = await grade_all(registry, spec.graders, case=case, output=output, base=GradeContext(
           settings, judges, prompts, judge_specs=await judge_specs.frozen(spec.judge_refs), world=(await
           fixtures.for_run(spec.dataset_id)).world if fixtures else {}, agent=…))``.
        5. ``outcome_of(TrialRecord(...), case, spec)``."""

    async def errored(self, ctx: TrialContext, *, kind: str, message: str, started_at: datetime) -> TrialOutcome:
        """OPS-007: a trial the pipeline itself ended (``timeout``): ``TrialOutput(agent_error_kind=kind,
        error=message[:2000], started_at=started_at, ended_at=utc_now())``, ``Verdict(passed=False, score=None,
        scores=[])``, then ``outcome_of``."""

def outcome_of(record: TrialRecord, case: EvalCaseSnapshot, spec: RunSpec, *,
               artifacts: Sequence[ArtifactBytes] = ()) -> TrialOutcome:
    """08's ``TrialOutcome``:
    - ``trial``: ``EvalTrialRow`` with ``outcome = record.outcome``, ``passed`` (None when errored), ``score``,
      ``response``, ``trace = {"tool_calls": [EvalToolCallInfo dumps, string args cut to 2000], "intents": […],
      "flags": […], "pauses": paused_on, "products": [EvalProductInfo dumps, text cut to 200000], "artifacts": […],
      "citations": […]}``, ``cost`` = ``TrialCost`` dump, ``usd`` and ``tokens`` **including judge spend** (Σ
      ``score.usd``/``score.tokens``, 08 OPS-007), ``seconds``, ``model``, ``actual_model``, ``model_substituted``,
      ``agent_error_kind``, ``error``, ``session_id``, ``shard``, ``started_at``/``ended_at``; ``bundle_ref`` None;
    - ``scores``: one ``EvalScoreRow`` per score with ``score_id = score_id_of(trial_id, name)``;
    - ``case = EvalBundleCase``, ``agent = EvalBundleAgent``, ``steps``, ``model_calls`` (one per ``by_model`` entry
      with ``span_id = f"{trial_id}:model:{i}"``, ``prompt_ref = ""``), ``output = EvalBundleOutput``, ``intents``,
      ``errors`` (the agent error, then one ``"grader:<kind>"`` per errored score), ``turns``, ``artifacts``;
    - ``grader_failures = [(s.grader_id, s.error_kind) for s in scores if s.error_kind]``."""

class JudgeSpecSource(Protocol):
    async def frozen(self, judge_refs: Sequence[str]) -> dict[str, EvalJudgeSpec]: ...   # BE-038 JudgeService
```

**Tests:**

| File :: test | Asserts |
|---|---|
| `test_run_planning.py::test_refusal_order` | parametrised: each 03 §3.2 refusal fires with its key when every earlier check passes, in the order of steps 1–11 |
| `…::test_agent_version_resolution` | `None` → current; `0` → purpose `playground`; `9` → `user_agents.version_not_found` |
| `…::test_quick_and_full_defaults` | quick → k 1 over quick cases; full → k 3 over all active |
| `…::test_tags_filter` | only cases sharing a tag |
| `…::test_calibrate_takes_ten_quick_cases` | 12 quick cases → the first 10 by position, k 1, purpose `calibrate` |
| `…::test_daily_and_monthly_budgets` | `spend_since` stub high → 409 keys with `budget` |
| `…::test_fingerprint_is_stable` | planning twice with no change → same `fingerprint` |
| `test_estimate.py::test_basis_last_run` | one settled run with 10 trials, $0.50 → per trial $0.05 |
| `…::test_basis_prices_and_tokens_only` | priced model → `model_prices` with the guessed tokens; unpriced → `tokens_only`, usd 0 |
| `…::test_mde_none_below_ten_cases` | 9 cases → `mde_points is None` |
| `…::test_discordance_default` | no runs → 0.20, and with 50 cases `mde_points` equals `100*stats.mde(50, 0.2)` |
| `test_run_service.py::test_start_publishes_prepare_once_in_the_same_transaction` | `FakePipeline.calls == [("publish_prepare", run_id, "u1")]`, row status `queued`; `then` raising leaves no row (memory store honours `then`) |
| `…::test_cancel_settled_run` | → 409 `evals.run_settled` |
| `…::test_cancel_calls_the_pipeline` | `("cancel", run_id, "u1")` recorded |
| `…::test_list_drops_compare` | listed summaries have `compare is None`, `get` keeps it |
| `test_run_reads.py::test_sealed_confirm_run` | `purpose="wand_confirm"` → trials page raises 403 `evals.holdout_sealed` |
| `…::test_trials_filters` | `outcome`, `grader`, `tag`, `cluster`, `caseId` filters |
| `…::test_bundle_expired` | `bundle_ref=None` → 410 `evals.bundle_expired` with `days=90` |
| `…::test_bundle_round_trip` | a gzipped `EvalTraceBundle` in `FakeBlobs` is returned equal; `turns` returns its turns |
| `…::test_sse_settled_run_sends_two_frames` | settled run → `snapshot` then `eval_run_settled`, then stops |
| `…::test_sse_filters_other_runs` | frames of another run are skipped; stops after the matching settled frame |
| `test_run_planning.py::test_plan_of_a_queued_run` | `plan(run)` keys = case ids × trial indexes in position order, not shuffled; `cases`, `trials`, `seed` copied |
| `test_trial_work.py::test_trial_id_and_session` | `trial.trial_id` per D-031; `trial.session_id == ctx.session_id` |
| `…::test_span_ids_on_steps_and_calls` | `"<trial>:0"`, `"<trial>:1"`; child call `parent_span_id` points at its parent |
| `…::test_judge_spend_in_trial_usd` | a judge score with `usd=0.01` → `trial.usd == agent usd + 0.01` |
| `…::test_intents_and_flags_from_recorder` | a `GateRecorder` stub with one intent and flag `sandbox_blocked` → both in `trace` and `output.intents` |
| `…::test_errored_outcome` | `errored(kind="timeout")` → outcome `errored`, `passed is None`, no score rows |

**Acceptance:** `.venv/bin/python -m pytest tests/evals/services -q`, `make check`.

---

### BE-023 — `summarize_run`, `compare_runs`, `RunStats`, compare route service (C P1-17 compare; 02 §9; D-040…D-058)

**Goal:** the run summary and the paired comparison, exactly as 02 §9 writes them.

**Depends on:** BE-007, BE-008, BE-020, BE-022.

**Files:** `evals/services/summary.py` (≈ 360: `summarize_run`), `evals/services/summary_parts.py` (≈ 250: confusion,
cost, breakdowns — split out to keep both files ≤ 400), `evals/services/compare.py` (≈ 380: `compare_runs`),
`evals/services/compare_parts.py` (≈ 300: per-metric steps 6–13), `evals/services/run_stats.py` (≈ 150:
`RunStats`, `CompareService`); tests `tests/evals/services/test_summary.py`, `test_compare.py`, `test_run_stats.py`.

```python
# evals/services/summary.py
@dataclass(frozen=True)
class RunData:
    """Everything a summary or a comparison reads of one run, loaded once."""
    run: EvalRunRow
    spec: RunSpec
    cases: dict[str, EvalCaseSnapshot]          # the pinned version's snapshots by case id
    trials: list[EvalTrialRow]
    scores: list[EvalScoreRow]
    judge_versions: dict[str, EvalJudgeVersionRow]   # by "judge_id@version"
    dataset: EvalDatasetRow

def summarize_run(data: RunData, *, lang: str, now: datetime) -> EvalRunSummaryInfo:
    """02 §9.2 steps 1–12 in order (step 13 is done by ``RunStats``). Each step is one private function of
    ``summary.py`` or ``summary_parts.py`` named after the step (``_cases``, ``_headline``, ``_reliability``,
    ``_per_grader``, ``_breakdowns``, ``_generated``, ``_design``, ``_errors``, ``_confusion``, ``_cost``,
    ``_banner``)."""
```

```python
# evals/services/compare.py
def compare_runs(a: RunData, b: RunData, *, metric: str = "pass_rate", margin: float | None = None,
                 lang: str, now: datetime, config_diff: EvalConfigDiff | None,
                 pairwise: EvalPairwiseSummary | None) -> EvalCompareResponse:
    """02 §9.3–§9.4 steps 1–15. ``metric`` (route 49's query) overrides the primary metric (D-048) when it names
    ``pass_rate`` or a grader name present in both runs, else 422 ``evals.primary_metric_unknown``; ``margin``
    overrides the primary metric's margin (D-050). Different ``dataset_id`` → 422
    ``evals.compare_dataset_mismatch``; same run id → 422 ``evals.compare_same_run``; either run not settled → 409
    ``evals.run_not_settled``. The quick cap of D-045 is applied by ``decide_outcome(quick=…)``."""
```

```python
# evals/services/run_stats.py
class RunStats:
    """08's ``RunStats`` port (OPS-008)."""
    def __init__(self, deps: EvalsDeps) -> None: ...
    async def load(self, run_id: str) -> RunData: ...
    async def summarize(self, run_id: str) -> RunSettlement:
        """``summarize_run(data, lang="en", now=utc_now())``; with ``spec.baseline_run_id`` (settled) also
        ``summary.compare = compare_runs(load(baseline), data, …)`` (02 §9.2 step 13); ``passed`` = trials with
        outcome ``passed``; ``total`` = trials written; ``pass_rate = summary.pass_rate.value`` (None without
        trials); ``banner``; ``verdict = summary.compare.primary.outcome`` or None. The summary is dumped
        ``mode="json"`` snake_case. The stored summary's ``plain`` sentences are in English; the API re-renders the
        compare's ``plain`` lines in the caller's language on read (``mappers.run_info``)."""
    async def on_settled(self, run: EvalRunRow, settlement: RunSettlement) -> None:
        """What follows a settled run (OPS-008 calls it after settling): ``purpose == "monitor"`` →
        ``MonitorService.on_run_settled(run)`` (BE-051); ``proposal_id`` set → ``WandService.on_run_settled(run)``
        (BE-045, BE-060); else nothing. Each hook registered on ``RunStats`` by its task (``add_settled_hook``); before
        those tasks the method does nothing."""
    def add_settled_hook(self, hook: Callable[[EvalRunRow, RunSettlement], Awaitable[None]]) -> None: ...

class CompareService:
    async def compare(self, a: str, b: str, ident: RequestIdentity, *, metric: str, margin: float | None) -> EvalCompareResponse:
        """Route 49: both runs owned (404 ``evals.run_not_found``), then ``compare_runs`` with ``config_diff =
        agents.instructions_diff(agent, version_a, version_b)`` when the versions differ (None otherwise) and the
        pairwise summary of BE-040 when one exists (None before P2)."""
```

**Tests:** `test_summary.py`: the four banner examples of 02 §9.2 (`test_banner_good`, `test_banner_too_early_small`,
`test_banner_too_early_wide`, `test_banner_needs_work`), `test_headline_excludes_unreviewed_generated` (D-060),
`test_missing_share_marks_incomplete` (7/120 → `incomplete`, 6/120 → `ok`, 02 §3.3), `test_judge_status_from_kappa`
(κ 0.7/0.5/None → ok/use_with_care/uncalibrated), `test_agent_errors_count_as_failures`, `test_partial_on_budget_cut`,
`test_confusion_matrix_label_order` (02 §8.1). `test_compare.py`: `test_worked_comparison` (every row of the 02 §9.7
table, including the EN `plain` sentence), `test_worked_comparison_quick` (the quick variant), `test_zero_tolerance_variant`,
`test_incomplete_variant`, `test_substituted_trials_excluded` (warning and count, D-056), `test_judge_version_differs`
(`not_comparable` + `judge_differs`, D-216), `test_refuses_other_dataset`, `test_refuses_same_run`.
`test_run_stats.py`: `test_settlement_fields`, `test_baseline_compare_attached`.

**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_summary.py tests/evals/services/test_compare.py tests/evals/services/test_run_stats.py -q`, `make check`.

---

### BE-024 — Importers and routes 15–16 (C P1-19; 03 §2.4, §3.3; D-072, D-075, D-078, D-081, D-084, D-085, D-088, D-095)

**Goal:** CSV, XLSX, JSONL, legacy YAML and extraction JSON become cases, with a preview first.

**Depends on:** BE-010, BE-021.

**Files:** `evals/services/import_tabular.py` (≈ 300: reading files into rows), `evals/services/import_documents.py`
(≈ 280: extraction rows and JSON ground truth, box conversion), `evals/services/importers.py` (≈ 360:
`ImportService`, mapping rules, legacy YAML), routes 15–16 in `evals/api/routes.py` (BE-027 creates the file; this
task adds the two handlers); tests `tests/evals/services/test_importers.py`, `test_import_documents.py`.

```python
# evals/services/import_tabular.py
FORMATS: Mapping[str, EvalImportFormat] = {".csv": "csv", ".xlsx": "xlsx", ".jsonl": "jsonl", ".yaml": "yaml",
                                          ".yml": "yaml", ".json": "json"}

@dataclass(frozen=True)
class Table:
    columns: list[str]
    rows: list[dict[str, str]]      # every cell as a stripped string; "" for empty

def sniff(filename: str) -> EvalImportFormat:
    """By lowercase extension; unknown → 415 ``evals.import_format_unknown``."""
def read_csv(data: bytes) -> Table:
    """``data.decode("utf-8-sig")`` (D-088); ``csv.Sniffer().sniff`` on the first 4096 characters with delimiters
    ``",;\t"`` (``csv.excel`` when it fails); ``csv.DictReader``; rows with every cell empty are dropped."""
def read_xlsx(data: bytes) -> Table:
    """Lazy ``import openpyxl`` (``ModuleNotFoundError`` → ``ConfigurationError("evals spreadsheet grader needs
    openpyxl (pip install .[rag])")``, D-088); the first sheet; row 1 = headers; numbers as ``str(value)`` with
    ``.0`` stripped from whole floats; dates as ISO."""
def read_jsonl(data: bytes) -> Table:
    """One JSON object per non-empty line; columns = union of keys in first-seen order; non-string values as
    ``canonical_json``; a line that is not an object → problem ``evals.import_cell_invalid`` on that row."""
def read_table(data: bytes, fmt: EvalImportFormat) -> tuple[Table, list[EvalImportProblem]]: ...
```

```python
# evals/services/import_documents.py
@dataclass(frozen=True)
class RawField:
    document: str
    name: str
    value: str | None
    page: int | None
    raw_box: tuple[float, float, float, float] | None
    row: int

@dataclass(frozen=True)
class DocumentPages:
    """Page sizes and text-layer word centres of one document fixture (P2, BE-030); empty before fixtures exist."""
    name: str
    sizes_pt: dict[int, tuple[float, float]]
    sizes_px: dict[int, tuple[float, float]]
    words: list[tuple[int, float, float]]

def fields_from_json(data: bytes) -> tuple[list[RawField], list[EvalImportProblem]]:
    """03 §3.3 rule 6: one object or a list of ``{document, fields: [{name, value, page, bbox: [x0,y0,x1,y1]}]}``;
    anything else → 422 ``evals.import_mapping_invalid`` (``problem="json"``)."""
def fields_from_rows(table: Table, mapping: EvalColumnMapping) -> tuple[list[RawField], list[EvalImportProblem]]:
    """03 §3.3 rule 4: rows mapping ``document``/``field``/``value``/``page``/``x0``…``y1``; a non-numeric
    coordinate or page → row problem ``evals.import_cell_invalid`` (``problem="not a number"``) and the row is
    skipped."""
def choose_convention(fields: Sequence[RawField], pages: DocumentPages | None,
                      requested: EvalBoxConvention | None) -> tuple[EvalBoxConvention | None, EvalBoxConvention | None]:
    """Returns ``(detected, used)``. With ``pages``: ``detected = geometry.detect_convention`` on the first
    document's boxes (D-085). Without: ``detected = "fractions_top_left"`` when every coordinate ≤ 1, else
    ``"percent_top_left"`` when every coordinate ≤ 100, else None. ``used = requested or detected``."""
def to_expectations(fields: Sequence[RawField], used: EvalBoxConvention | None,
                    pages: Mapping[str, DocumentPages]) -> tuple[dict[str, EvalExtractionExpectation], list[EvalImportProblem]]:
    """One ``EvalExtractionExpectation`` per document (D-078 cluster = document name). Boxes through
    ``geometry.to_fractions`` with the page size of that document's page; a point/pixel convention without a page
    size, or a degenerate box → row problem ``evals.import_cell_invalid`` (``problem="page size unknown"`` /
    ``"degenerate box"``) and the field keeps ``box=None``; a field with ``value`` empty → ``value=None`` (absent
    field, D-111); ``estimated = True`` when the document has no text layer (``pages[doc].words == []`` while
    sizes exist) (D-086)."""
def preview_boxes(expectations: Mapping[str, EvalExtractionExpectation],
                  pages: Mapping[str, DocumentPages]) -> list[EvalPreviewBox]:
    """The first document's boxes, ``on_text`` = some word centre of that page inside the box."""
```

```python
# evals/services/importers.py
GUESS: tuple[tuple[re.Pattern[str], EvalColumnTargetKind], ...] = (
    (re.compile(r"^(utterance|question|prompt|input)$", re.I), "utterance"),
    (re.compile(r"^(expected|answer|label|expected_answer)$", re.I), "expected"),
    (re.compile(r"^rubric$", re.I), "rubric"),
    (re.compile(r"^tags$", re.I), "tags"),
    (re.compile(r"^(cluster|document_group)$", re.I), "cluster"),
    (re.compile(r"^(document|file)$", re.I), "document"),
    (re.compile(r"^field$", re.I), "field"),
    (re.compile(r"^value$", re.I), "value"),
    (re.compile(r"^page$", re.I), "page"),
)   # x0, y0, x1, y1 (any case) map to the target of the same lowercase name; every other column →
    # EvalColumnTarget(target="metadata", key=header)   (03 §3.3 rule 5)

LEGACY_FIELD_KIND: Mapping[str, EvalOutputType]      # 03 §3.3 rule 6 table
LEGACY_INPUT_FIELDS: frozenset[str] = frozenset({"history", "replies", "approve", "approval_comment", "metadata"})
LEGACY_DROPPED: frozenset[str] = frozenset({"expected_collab_document", "expected_product", "expected_draft"})

class ImportService:
    async def preview(self, data: bytes, filename: str, ident: RequestIdentity, *, dataset_id: str | None,
                      convention: EvalBoxConvention | None, mapping_json: str | None) -> EvalImportPreview:
        """Route 15. ``sniff``; size check (``len(rows) > import_max_rows`` → 413 ``evals.import_too_large`` with
        ``rows``, ``max``); no row → 422 ``evals.import_empty``; ``dataset_id`` given → owned dataset (its
        ``output_type`` drives rule 3; its document fixtures give ``DocumentPages`` from BE-030, none before);
        ``guessed = guess(table.columns)``; problems computed with ``mapping`` when given (parsed with
        ``EvalColumnMapping.model_validate_json``; invalid JSON → 422 ``evals.import_mapping_invalid``
        ``problem="mapping"``) else with ``guessed``; ``rows`` = first 20 rows as lists in column order. YAML and JSON
        files report ``columns=[]``, ``rows=[]`` and ``guessed=EvalColumnMapping()``."""
    async def commit(self, dataset_id: str, data: bytes, filename: str, mapping_json: str,
                     ident: RequestIdentity) -> EvalImportResult:
        """Route 16. Owned dataset; parse as preview; 03 §3.3 rules 1–2 on the mapping (422
        ``evals.import_mapping_invalid`` with ``problem`` ``"utterance"`` / ``"duplicate target: <t>"``); build cases
        (``_cases_from_rows`` / ``_cases_from_json`` / ``_cases_from_yaml``); ``count_cases + len > max`` → 409
        ``evals.dataset_full``; source ``import``, ``source_ref = f"{filename}#{row}"``, status ``active`` when the
        case maps ≥ 1 expectation else ``candidate`` (D-072); roles through ``assign_roles`` (D-075); cluster per
        D-078 (``cluster`` column, else the document name for extraction, else the workbook file name for xlsx, else
        ""); ``add_cases``; ``versions.create(dataset_id, created_by=…, note=f"import {filename}")``. Returns the new
        version number, ``added``, ``candidates``, ``skipped`` (rows with a problem) and every problem."""

    def _expected(self, output_type: EvalOutputType, cell: str, sep: str) -> EvalExpectation | None:
        """03 §3.3 rule 3 (``fields`` cell parsed with ``json.loads`` into ``EvalFieldExpectation(path=k, value=v)``
        items; ``numeric`` via ``visuals.figure`` → not a number → row problem ``evals.import_cell_invalid``)."""
    def _text_extras(self, row: Mapping[str, str], mapping: EvalColumnMapping) -> EvalTextExpectation | None:
        """``rubric`` and ``must_contain`` columns feed one ``EvalTextExpectation`` (merged with an ``expected`` of a
        ``text`` dataset)."""
    def _cases_from_yaml(self, data: bytes) -> tuple[list[EvalCaseBody], list[EvalImportProblem]]:
        """``EvalDataset.model_validate(yaml.safe_load(...))`` (validation error → 422
        ``evals.import_mapping_invalid`` ``problem="yaml"``); per case the rule-6 mapping; every dropped field
        present → problem ``code="evals.import_legacy_field_dropped"``, ``message = said(…, field=name)``;
        ``corpus``/``documents`` keys present → the same problem with ``field="corpus"``/``"documents"``."""
```

Routes (exact handlers, in `evals/api/routes.py`):

```python
@router.post("/v1/evals/imports/preview", response_model=EvalImportPreview, operation_id="evals.imports.preview")
async def preview_import(ident: CallerIdent, file: UploadFile, dataset_id: str | None = Form(None, alias="datasetId"),
                         convention: EvalBoxConvention | None = Form(None), mapping: str | None = Form(None)) -> EvalImportPreview:
    return await evals.imports.preview(await file.read(), file.filename or "", ident, dataset_id=dataset_id,
                                       convention=convention, mapping_json=mapping)

@router.post("/v1/evals/datasets/{dataset_id}/imports", status_code=201, response_model=EvalImportResult,
             operation_id="evals.imports.commit")
async def commit_import(dataset_id: str, ident: CallerIdent, file: UploadFile, mapping: str = Form(...)) -> EvalImportResult:
    return await evals.imports.commit(dataset_id, await file.read(), file.filename or "", mapping, ident)
```

**Tests:**

| File :: test | Asserts |
|---|---|
| `test_importers.py::test_csv_with_bom_and_semicolons` | a `﻿question;expected` file → columns `["question","expected"]` |
| `…::test_guess_rules` | headers `Prompt, Label, Tags, Region` → utterance, expected, tags, metadata(key="Region") |
| `…::test_mapping_needs_one_utterance` | two utterance columns → 422 `import_mapping_invalid` `problem="utterance"`; zero with `default_utterance` → ok |
| `…::test_expected_by_output_type` | classification → label; multi_label split on `;`; numeric `"1 234,5"` → 1234.5; fields JSON; text → reference; behaviour → expect; chart dataset → 422 `problem="expected"` |
| `…::test_rows_without_expectation_become_candidates` | `candidates == 1`, status `candidate` |
| `…::test_too_many_rows` | 501 rows → 413 `evals.import_too_large` with `rows=501, max=500` |
| `…::test_empty_file` | → 422 `evals.import_empty` |
| `…::test_unknown_extension` | `.txt` → 415 `evals.import_format_unknown` |
| `…::test_jsonl_round_trip` | 3 lines → 3 cases with metadata keys |
| `…::test_xlsx_skipped_without_openpyxl` | `pytest.importorskip("openpyxl")`; a workbook built with openpyxl imports like the CSV |
| `…::test_legacy_yaml_mapping` | a YAML case with `expected_tools`, `rubric`, `expected_plan`, `no_plan`, `expected_outcome`, `expected_product` → trajectory (`include_agent_calls=True`), text, plan, plan (`steps=[]`, `max_steps=0`), trajectory statuses/pauses, and one `import_legacy_field_dropped` problem |
| `…::test_commit_creates_a_version_and_roles` | 20 rows → version 1, roles 10/4/6 per stratum rule |
| `test_import_documents.py::test_json_ground_truth_shape` | object and list forms accepted; a string → 422 `problem="json"` |
| `…::test_rows_group_by_document` | rows of two documents → two cases, cluster = document name |
| `…::test_convention_without_fixture` | all coordinates ≤ 1 → `fractions_top_left`; ≤ 100 → `percent_top_left` |
| `…::test_pdf_points_need_a_page_size` | requested `pdf_points_bottom_left` without pages → field `box=None` and problem `"page size unknown"` |
| `…::test_detection_example_of_02` | the 02 §6.2 example through `choose_convention` with `DocumentPages` → `fractions_top_left` |

**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_importers.py tests/evals/services/test_import_documents.py -q`, `make check`.

---

### BE-025 — Suggestions and the grader catalog, routes 24 and 28 (C P1-20; 03 §2.7.1, §2.7.2; D-083, D-103)

**Goal:** the wizard's suggested checks and the grader library list.

**Depends on:** BE-012, BE-021, BE-022 (`Estimator.discordance`).

**Files:** `evals/services/suggest.py` (≈ 220: `GraderService`); tests `tests/evals/services/test_suggest.py`.

```python
SUGGESTED: Mapping[EvalOutputType, tuple[str, ...]] = {
    "classification": ("classification",), "multi_label": ("multi_label",), "fields": ("field_match",),
    "numeric": ("numeric",), "text": ("text_facts", "judge"), "citations": ("citations", "text_facts"),
    "retrieval": ("retrieval",), "chart": ("chart_valid", "chart"), "diagram": ("diagram_valid", "diagram"),
    "spreadsheet": ("spreadsheet_valid", "spreadsheet"),
    "document": ("document_valid", "sections", "required_facts", "section_judge"), "plan": ("plan_shape",),
    "trajectory": ("trajectory", "intents"), "behaviour": ("behaviour",), "safety": ("safety",),
    "cost_latency": ("cost_latency",), "extraction": ("extraction",),
    "contract": ("contract_template", "contract_faithfulness", "contract_consistency", "intents", "clause_judge"),
}

def conditional_ok(grader_id: str, output_type: EvalOutputType, cases: Sequence[EvalCaseSnapshot]) -> bool:
    """The conditions of 03 §2.7.2: ``text_facts`` (text) needs a case with ``must_contain``, ``must_not_contain``
    or ``key_facts``; ``judge`` (text) needs a non-empty ``reference`` or ``rubric``; ``section_judge`` needs a
    section with a rubric; ``intents`` needs ``expected_intents``; ``clause_judge`` needs a clause rubric or
    ``house_style``; every other pair → True."""

def infer_output_type(declared: EvalOutputType, cases: Sequence[EvalCaseSnapshot]) -> tuple[EvalOutputType, bool]:
    """03 §2.7.2 last paragraph: count active cases carrying an expectation of ``declared``; when more than half
    carry none and the most frequent other kind is carried by more cases than any other kind, return that kind
    with ``inferred=True``; else ``(declared, False)``."""

class GraderService:
    def catalog(self) -> EvalGraderCatalog:                                   # route 28
        """``registry.catalog()``."""
    async def suggest(self, dataset_id: str, ident: RequestIdentity) -> EvalGraderSuggestions:
        """Route 24: owned dataset; active snapshots; ``(output_type, inferred) = infer_output_type``; checks =
        ``SUGGESTED[output_type]`` filtered by ``conditional_ok``, then for every other expectation kind present in
        an active case its catalog graders (``reads`` contains the kind) in catalog order, without duplicates;
        each ``EvalSuggestedCheck(spec=EvalGraderSpec(grader_id, name=grader_id, kind=row.kind), layer, plain,
        why, on)`` where ``on = registry.available(id)``, ``why = said("evals.suggest.why.output_type", …)`` for the
        type's own checks, ``said("evals.suggest.why.expectation", count=…, kind=…)`` for the others, and
        ``said("evals.suggest.why.unavailable")`` when not available; ``quick_count`` = active quick cases;
        ``quick_trials``/``full_trials`` from config; ``needs_judge`` = any check of kind ``judge`` with ``on``;
        ``mde_points = 100·mde(quick_count, discordance)`` when ``quick_count >= 10`` else None."""
```

**Tests:** `test_suggestion_table` (parametrised over the 18 output types with cases satisfying every condition: the
first checks equal `SUGGESTED[type]`), `test_text_conditions` (no must_contain/reference → no check),
`test_other_kinds_are_appended` (a text dataset whose cases also carry `cost_latency` → `cost_latency` appended),
`test_unbuilt_graders_are_off` (P1 registry: `chart` listed with `on=False` and the unavailable reason),
`test_inferred_output_type` (10 cases of which 8 carry only `numeric` in a `text` dataset → `numeric`, True),
`test_mde_needs_ten_quick_cases`, `test_catalog_route_data` (32 items).

**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_suggest.py -q`, `make check`.

---

### BE-026 — Composition root: `build_evals`, `EVALS` late leaf, adapters, events, features (C P1-16, P1-18 part; D-007, D-008, D-028)

**Goal:** the server builds `EvalsService` when `evals.enabled` and `user_agents.enabled`, and wires every port 05
owns.

**Depends on:** BE-018, BE-021…BE-025.

**Files:**

| File | Change |
|---|---|
| `agent_bootstrap/factory/evals.py` | NEW (≈ 250): `build_evals`, `EVALS`, `EVAL_REVIEW` |
| `agent_bootstrap/factory/evals_adapters.py` | NEW (≈ 300): `UserAgentVersions`, `AppEventsFeed`, `SessionsFeedback`, `CachedJudgeFactory`, `ArtifactBlobs`, `DigestEvidence` |
| `evals/services/notifier.py`, `evals/services/job_publisher.py` | NEW: `ProgressNotifier`, `OutboxEvalJobs` |
| `agent_bootstrap/app/evaluation.py` | `AgentUnderEval` + `citations`, `turns`, `chunk` |
| `agent_bootstrap/factory/leaf_list.py` | import `EVALS`, `EVAL_REVIEW`; `LATE_LEAVES = (SCHEDULES, PROJECT_EXAMPLES, CREATIONS, EVALS, EVAL_REVIEW)` |
| `agent_bootstrap/api/services/__init__.py` | `Services` gains `evals: EvalsService \| None = None` (import from `adk_agentic_toolkit.evals`) |
| `agent_bootstrap/api/models/catalog.py` | `Features` gains `evals: bool = False` and `eval_review: bool = False` (serialised `evals`, `evalReview`, D-008) — filled by `leaf_flags` from the two registrations' flags |
| `common/events.py` | `EVAL_PROGRESS = "eval_progress"`, `EVAL_RUN_SETTLED = "eval_run_settled"`, `EVAL_ALERT = "eval_alert"`, `EVALS_CHANGED = "evals_changed"` (D-028), each with a `#:` comment, added to the module's `__all__` |
| `evals/__init__.py` | exports `EvalsService`, `EvalsDeps`, `TABLES`, `EvalTrialWork`, `RunPlanner`, `RunStats`, `GraderRegistry`, `default_registry` |
| `evals/api/__init__.py` | `build_evals_routers(evals: EvalsService \| None) -> APIRouter \| None` (BE-027) |

```python
# agent_bootstrap/factory/evals.py
def build_evals(config: AgentConfig, components: Components, agents: UserAgentsService | None) -> EvalsService | None:
    """1. ``if config.evals.sandbox: return None`` (08 OPS-004 step 6: a sandbox instance builds no evals service).
    2. None when ``agents`` is None.
    3. Stores: ``DatabaseDatasetStore(config.dsn)``, ``DatabaseCaseStore``, ``DatabaseRunStore``,
       ``DatabaseTrialStore``, ``DatabaseJudgeStore`` (P2/P3 tasks add ``DatabaseWandStore``, ``DatabaseOpsStore``).
    4. ``AgentVersions = UserAgentVersions(components.stores.user_agent_store, agents)``; ``registry =
       default_registry()``; ``blobs = ArtifactBlobs(<the artifacts storage backend>)``; ``owns_agent`` = a coroutine
       over ``agents.owned`` returning False on ``NotFoundError``.
    5. ``sink = AppEventProgress(components.stores.app_events)`` (08 OPS-010, ``factory/eval_progress.py``);
       ``notifier = ProgressNotifier(sink)``.
    6. The pipeline: ``RunPipeline`` (08 ``evals/services/pipeline/pipeline.py``) built with exactly the constructor
       arguments OPS-006, OPS-007 and OPS-008 list, where 05 supplies ``planner = RunPlanner(...)`` (BE-022),
       ``cases = VersionService`` (``CaseSource``), ``work = EvalTrialWork(...)`` (BE-022), ``stats = RunStats(...)``
       (BE-023), and the ``SandboxFactory`` wiring of SBX-003 item 5; ``retention = RetentionService(...)`` (OPS-015,
       P2; before it a ``_NoRetention`` whose ``delete_runs`` deletes nothing and returns 0).
    7. ``jobs = OutboxEvalJobs(components.outbox)`` (below).
    8. ``service = EvalsService(EvalsDeps(...))``; ``service.pipeline = pipeline``; ``agents.on_deleted(
       service.agent_deleted)`` (D-093); return it."""

class OutboxEvalJobs(EvalJobs):          # in evals/services/job_publisher.py (≈ 80), not in agent_bootstrap
    """BE-011 ``EvalJobs`` over 08's ``OutboxPort``: ``KIND_EVENT: Mapping[EvalJobKind, str]`` maps ``"insights"`` →
    ``INSIGHTS``, ``"align"`` → ``ALIGN``, ``"pairwise"`` → ``PAIRWISE``, ``"synth"`` → ``SYNTH``, ``"augment"`` →
    ``AUGMENT``, ``"capture"`` → ``CAPTURE``, ``"wand_diagnose"`` → ``WAND_DIAGNOSE``, ``"wand_explain"`` →
    ``WAND_EXPLAIN``, ``"wand_propose"`` → ``WAND_PROPOSE``, ``"wand_gaps"`` → ``WAND_GAPS``, ``"wand_align"`` →
    ``WAND_ALIGN``, ``"wand_structural"`` → ``WAND_STRUCTURAL``, ``"wand_confirm"`` → ``WAND_CONFIRM`` (constants of
    ``evals/models/jobs.py``); publishes per OPS-004's table."""
    def __init__(self, outbox: OutboxPort) -> None: ...
```

`EvalsService.job_handlers(self) -> dict[str, Callable[[TypedOutboxEvent[EvalJobPayload], HandlerContext],
Awaitable[None]]]` (in `evals_service.py`): one entry per built job, each a small closure that unpacks
`event.payload` and calls the service's `run`/`fire` method (`INSIGHTS` → `insights.run(payload.ref_id)` (BE-050);
`ALIGN` → `align.run(ref_id, params["version"], params["run_ids"], owner)` (BE-039); `PAIRWISE` →
`pairwise.run(EvalPairwiseBody.model_validate(params), owner)` (BE-040); `AUGMENT`, `SYNTH` (BE-053, BE-054);
`CAPTURE` → 08 SBX-008's `CaptureService.handle` (passed into `EvalsService` by `build_evals` from P2);
`MONITOR` → `monitors.handle(…)` (BE-051); `WAND_*` → `wand.run_*` (BE-045, BE-058…BE-060)). In P1 it returns `{}`.
Each task that builds a handler adds its entry in the same change (D-010).

`agent_bootstrap/app/evaluation.py`: `AgentUnderEval` gains three methods used by `SandboxTrialAgent` (file stays
≤ 400 lines): `async def citations(self, session_id) -> list[JsonObject]` (the session's citation records from the
agent's citation store, `Citation.model_dump(mode="json")` in marker order; [] without one), `async def
turns(self, session_id) -> list[JsonObject]` (the session's turns as `SessionTurn` JSON, the shape of `GET
/v1/sessions/{id}/turns`, read from the agent's own stores), `async def chunk(self, chunk_id) -> RAGChunk | None` (the
RAG store's chunk by id). Verify each store accessor by `grep` before writing (the sandbox's stores are the
in-memory ones of `sandbox.yaml`).

```python
EVALS = registration(
    "evals", EvalsService,
    enabled=lambda scope: scope.config.evals.enabled and scope.config.user_agents.enabled,
    service=lambda scope: must(build_evals(scope.config, scope.components, scope.service_of("agents", UserAgentsService)), "evals"),
    router=lambda evals, guards: build_evals_routers(evals),
)
#: The review queues' flag (D-008); it mounts nothing of its own (the review routes are part of build_evals_routers).
EVAL_REVIEW = registration(
    "eval_review", EvalsService,
    enabled=lambda scope: scope.config.evals.enabled and scope.config.user_agents.enabled and scope.config.evals.review_enabled,
    service=lambda scope: must(scope.service_of("evals", EvalsService), "eval_review"),
    router=lambda evals, guards: None,
)
```

```python
# agent_bootstrap/factory/evals_adapters.py
class UserAgentVersions(AgentVersions):
    """``resolve`` (D-146, D-147): ``agents.owned(agent_id, owner)`` (its 404); ``version None`` → the agent's
    ``current_version``; ``0`` → ``store.version(agent_id, 0)`` or ``user_agents.draft_not_found``; n →
    ``user_agents.version_not_found``; ``agents.template_of(agent)`` None → 409 ``user_agents.template_gone``;
    ``template_drift = snapshot["template_version"] not in ("", template.config.version)``; ``model`` = the
    snapshot's model or the template's/deployment's default. ``instructions_diff`` builds ``EvalConfigDiff``: every
    snapshot key except ``instructions`` whose value differs (``added``/``removed`` for list items as separate
    changes, else ``changed``), and both instruction texts."""

class ProgressNotifier(EvalNotifier):
    """Over 08's ``ProgressSink``: ``await sink.publish(owner, EVALS_CHANGED | EVAL_ALERT,
    event.model_dump(mode="json", by_alias=True))`` (lives in ``evals/services/notifier.py``: it imports no
    ``app_events``, 08 §4 grep check)."""

class DigestEvidence(WandEvidence):
    """Over OPS-013's digest and redaction functions and OPS-012's ``BundleReader`` (P2)."""

class AppEventsFeed(AppEventFeed):
    """``open_stream(user_id).frames(is_disconnected)`` — the callable the ``/v1/events`` router already gets."""

class SessionsFeedback(FeedbackSource):
    """Over ``stores.feedback_store.export``, ``components.sessions.get_messages``, ``stores.step_store.for_session``
    and ``stores.session_index`` (session owner); ``steps`` dumps each payload as ``feedback_cli._case`` does."""

class CachedJudgeFactory(JudgeFactory):
    """One ``OneShotCompleter(model, app_name=config.app_id, settings=components.completers.settings,
    temperature=config.evals.judge_temperature)`` per model, cached; the default model is ``config.evals.judge_model
    or config.model_for("judge")`` (D-107); ``aclose()`` closes them at agent shutdown."""

class ArtifactBlobs(EvalBlobs):
    """Delegates to the artifacts ``StorageBackend`` the agent built (``put/get/delete/exists``)."""
```

**Tests:** `tests/agent_bootstrap/factory/test_evals_factory.py`:

| Test | Asserts |
|---|---|
| `test_disabled_by_default` | an agent built from the test config has `services.evals is None` and no `/v1/evals` path in `app.openapi()` (D-007) |
| `test_enabled_needs_user_agents` | `evals.enabled=true`, `user_agents.enabled=false` → not built |
| `test_enabled_builds_and_mounts` | both on → `services.evals` is an `EvalsService`; the P1 operation ids are in `app.openapi()` |
| `test_sandbox_config_builds_nothing` | `evals.sandbox=true` → `build_evals(...) is None` |
| `test_job_handlers_empty_in_p1` | `services.evals.job_handlers() == {}` |
| `test_features_flags` | `GET /v1/catalog` features have `evals` and `evalReview` true; `review_enabled=false` → `evalReview` false |
| `test_agent_delete_cascades` | deleting an agent with a dataset removes the dataset (hook wired) |
| `test_resolve_template_drift` | a v1 snapshot with `template_version="1.0"` and a template now `"1.1"` → `template_drift` True |

Use the `agent_with` fixture of `tests/conftest.py` with config overlays as other factory tests do.

**Acceptance:** `.venv/bin/python -m pytest tests/agent_bootstrap/factory/test_evals_factory.py -q`,
`.venv/bin/python scripts/check_layout.py`, `.venv/bin/python -m tach check --exact`, `make check`.

---

### BE-027 — P1 routers and the SSE route (C P1-18; 03 §5.1–§5.2, §7.2)

**Goal:** every P1 row of the endpoint table mounted with its `operation_id`, handlers with no logic.

**Depends on:** BE-021…BE-026.

**Files:** `evals/api/__init__.py` (≈ 40), `evals/api/routes.py` (≤ 400; rows 1–27), `evals/api/run_routes.py`
(≤ 400; rows 28–51); tests `tests/evals/api/test_routes.py`, `test_run_routes.py` (create `tests/evals/api/__init__.py`).

```python
# evals/api/__init__.py
def build_evals_routers(evals: EvalsService | None) -> APIRouter | None:
    """None without a service (D-007). One ``APIRouter(tags=["evals"])`` including, in this order,
    ``build_routes_router``, ``build_run_router``, ``build_ops_router`` (BE-050; monitors only when
    ``evals.deps.config.monitors_enabled``, review only when ``review_enabled``) and ``build_wand_router`` (BE-045),
    each skipped while its module does not exist yet."""
```

Each router module exposes `build_<name>_router(*, evals: EvalsService | None) -> APIRouter | None` (03 §5). Every
handler is one `return await evals.<area>.<method>(…)` (two statements for 204 routes and the SSE route). Paged
routes take `page: Paging` and `response: Response` and return e.g.
`EvalDatasetsResponse(datasets=paged(response, await evals.datasets.page(ident, page, agent_id=agent_id, q=q)))`.
Query parameters are camelCase aliases (`agent_id: str | None = Query(None, alias="agentId")`).

P1 rows and their service calls (the remaining rows are added by the tasks of §5):

| Row | operation_id | Handler call |
|---|---|---|
| 1 | `evals.datasets.list` | `evals.datasets.page(ident, page, agent_id=…, q=…)` |
| 2 | `evals.datasets.create` (201) | `evals.datasets.create(body, ident)` |
| 3 | `evals.datasets.get` | `evals.datasets.get(dataset_id, ident)` |
| 4 | `evals.datasets.update` | `evals.datasets.update(dataset_id, patch, ident)` |
| 5 | `evals.datasets.delete` (204) | `evals.datasets.delete(dataset_id, ident)` |
| 6 | `evals.datasets.versions` | `evals.versions.list(dataset_id, ident)` |
| 9 | `evals.cases.list` | `evals.cases.page(dataset_id, ident, page, status=…, quick=…, role=…, tag=…, source=…, q=…)` |
| 10 | `evals.cases.add` (201) | `evals.cases.add(dataset_id, body, ident)` |
| 12 | `evals.cases.update` | `evals.cases.update(dataset_id, case_id, patch, ident)` |
| 13 | `evals.cases.delete` (204) | `evals.cases.delete(dataset_id, case_id, ident)` |
| 15, 16 | imports | BE-024 |
| 24 | `evals.graders.suggest` | `evals.graders.suggest(dataset_id, ident)` |
| 28 | `evals.graders.catalog` | `evals.graders.catalog()` |
| 35 | `evals.runs.estimate` | `evals.runs.estimate(body, ident)` |
| 36 | `evals.runs.start` (202) | `evals.start_run(body, ident)` |
| 37 | `evals.runs.list` | `evals.runs.page(ident, page, agent_id=…, dataset_id=…, status=…, purpose=…)` |
| 38 | `evals.runs.get` | `evals.runs.get(run_id, ident)` |
| 39 | `evals.runs.cancel` (202) | `evals.cancel_run(run_id, ident)` |
| 42 | `evals.runs.events` | `return EventSourceResponse(evals.runs.reads.events(run_id, ident, request.is_disconnected))` — the ownership 404 is raised lazily on the first frame, so the handler first awaits `evals.runs.owned(run_id, ident.user_id)` (statement 1) then returns (statement 2) |
| 43 | `evals.trials.list` | `evals.runs.reads.trials_page(run_id, ident, page, outcome=…, grader=…, passed=…, tag=…, cluster=…, case_id=…)` |
| 44 | `evals.trials.get` | `evals.runs.reads.trial(run_id, trial_id, ident)` |
| 45 | `evals.trials.turns` | `evals.runs.reads.turns(run_id, trial_id, ident)` |
| 46 | `evals.trials.bundle` | `evals.runs.reads.bundle(run_id, trial_id, ident)` |
| 49 | `evals.runs.compare` | `evals.compare.compare(a, b, ident, metric=metric, margin=margin)` (`EvalsService.compare = CompareService(deps)`, BE-023) |

Declare literal segments before parameter segments (`/v1/evals/runs/estimate` before `/v1/evals/runs/{run_id}`).
`tach.toml`: `adk_agentic_toolkit.evals.api` gains `"adk_agentic_toolkit.infrastructure"` only if tach asks (it is a
utility module and normally needs no entry).

**Tests:**

| File :: test | Asserts |
|---|---|
| `test_routes.py::test_every_p1_operation_is_mounted` | the set of P1 operation ids of 03 §5 ⊆ `app.openapi()` operation ids |
| `…::test_unauthenticated_is_401` | each P1 route without an identity → 401 |
| `…::test_other_users_dataset_is_404` | Bob's GET of Alice's dataset → 404 with `code == "evals.dataset_not_found"` |
| `…::test_dataset_list_is_paged` | `?limit=1` → `X-Next-Cursor` and `X-Total-Count` headers |
| `…::test_camel_case_bodies` | POST with `outputType`, `passBar` accepted; response keys camelCase |
| `test_run_routes.py::test_start_returns_202_and_run_info` | status 202, `status == "queued"` |
| `…::test_estimate_before_run_id_route` | `POST /v1/evals/runs/estimate` is not captured by `{run_id}` |
| `…::test_sse_snapshot_then_settled_closes` | with a settled run: two frames (`snapshot`, `eval_run_settled`) then end |
| `…::test_compare_route` | two settled fake runs → 200 `EvalCompareResponse` |
| `scripts` gate | `.venv/bin/python scripts/check_routes.py` passes |

Route tests build a FastAPI app with `build_evals_routers(service)` over memory fakes and the dev-mode identity header
used by `tests/user_agents/api/test_user_agents_routes.py`.

**Acceptance:** `.venv/bin/python -m pytest tests/evals/api -q`, `.venv/bin/python scripts/check_routes.py`, `make check`.

---

### BE-028 — CLI additions: `--trials`, `--concurrency`, `--stats`, `eval-import` (C §7; D-262)

**Goal:** the existing CLI keeps every flag and output; four additions.

**Depends on:** BE-007, BE-014, BE-024.

**Files:** `agent_bootstrap/cli/eval_cli.py` (keep ≤ 400; move new command bodies to
`agent_bootstrap/cli/eval_import_cli.py`, ≈ 120); `evals/services/runner.py` (`run(dataset, *, runs=1,
concurrency=1)`); `evals/helpers/report_runs.py` (≈ 120: `stats_markdown(report: EvalReport) -> str`); tests in
`tests/agent_bootstrap/cli/test_eval_cli.py` (NEW).

- `eval … --trials N` (default None): when given, it is an alias of `--runs N` (no grader specs exist in the legacy
  YAML path, C §7); passing both → exit 2 with the message `"--trials and --runs name the same thing: pass one"`.
- `eval … --concurrency N` (default 1): `EvalRunner.run(dataset, runs=…, concurrency=N)` runs at most N cases at once
  with an `asyncio.Semaphore`; results keep dataset order (`report.results` sorted by `(run, case index)`); with 1 the
  behaviour and output are byte-identical to today.
- `eval … --stats`: after the usual markdown, print `stats_markdown(report)`: the pass rate with its Wilson interval
  (k = 1) or cluster bootstrap over cases (k > 1, seed 0), pass@k and pass^k when runs > 1, each as
  `"| metric | value | 95% interval |"` rows formatted with `format_value(…, "percent", "en")`.
- `eval-import FILE --mapping MAPPING.json --out DATASET.yaml [--output-type TYPE]`: reads the file with
  `import_tabular.read_table`, applies the mapping rules of BE-024 with `--output-type` (default `text`), and writes
  a legacy-YAML dataset (`cases:` with `utterance`, `expected_response` for `text`, `tags`, `metadata`) — exit 1 with
  the problems listed when any row has a problem; formats other than `csv`, `xlsx`, `jsonl` → exit 2.

**Tests:** `test_old_flags_unchanged` (golden output of `cmd_eval` on a fake agent equals the pre-change output
captured in `tests/agent_bootstrap/cli/goldens/eval.md`), `test_trials_alias`, `test_trials_and_runs_conflict`,
`test_concurrency_keeps_order` (a fake whose second case is faster → results still in dataset order),
`test_stats_markdown` (10 cases, 8 pass, k 1 → `"80%"` and the Wilson bounds `"44%"`/`"95%"` of `wilson(8, 10)`),
`test_eval_import_writes_yaml` (a 3-row CSV → a YAML that `load_dataset` reads back with 3 cases).

**Acceptance:** `.venv/bin/python -m pytest tests/agent_bootstrap/cli -q`, `make check`.

---

### BE-029 — Docs for P1 (C P1-21 docs part)

**Goal:** the module and the operator know Eval Studio exists.

**Depends on:** BE-026.

**Files:** `evals/README.md` (sections: "What it is", "Layout" (the tree of §0.4 as built), "Configuration" (from
BE-002), "Ports" (the ports of BE-011 with one line each and who implements them), "Running locally" (enable
`evals.enabled` and `user_agents.enabled`; the sandbox needs 08 SBX-002/SBX-003)); a guide page at the path the
`mkdocs.yml` "Guides" entries use (`guides/evals.md`, beside `guides/export.md`) added to `nav` as
`      - Eval Studio: guides/evals.md` after the `Export` line, with the same content shortened to the operator's
view. Run `make docs-check`.

**Tests:** none beyond `make docs-check` (dead links, config drift).
**Acceptance:** `make docs-check`, `make check`.

---

## 2. Phase P2 — richer grading, fixtures, feedback loop, read-only wand

P2 contains C P2-14 first, then C P2-01…P2-11, I-1, I-2, I-4, I-5, I-7, and the wand Diagnose, Explain, Try (ablation
only) and Reject (D-004). P2-12 (insights) and P2-13 (monitors) are P3 (D-005). Each task that adds a grader appends
its classes to `default_registry()` (so `available` becomes true, D-010) and its prompt files to `EVALS_PROMPTS`.

---

### BE-030 — Stored fixtures, routes 19–22, fixtures in runs (C P2-14; D-089…D-091)

**Goal:** documents, world states, cassettes and client answers stored per dataset and handed to runs.

**Depends on:** P1.

**Files:** `evals/services/fixture_service.py` (≈ 330: `FixtureService`), `evals/services/fixture_pages.py` (≈ 150:
page sizes and text-layer words), `evals/models/run_ports.py` (+ `FixtureReader`, `RunFixtures`), routes 19–22 in
`evals/api/routes.py`; remove the D-091 gate from `RunPlanner` step 7; give `ImportService` the `DocumentPages` of
the dataset's document fixtures; tests `tests/evals/services/test_fixture_service.py`.

```python
@dataclass(frozen=True)
class RunFixtures:
    """What a run's sandbox loads (SBX-002…SBX-007 read it) and what the graders see as ``world``."""
    documents: dict[str, tuple[bytes, str, bool]]     # name → (bytes, media_type, preparsed)
    world: dict[str, JsonObject]                      # world_state fixtures by name
    cassettes: dict[str, JsonObject]
    client_answers: dict[str, JsonObject]

class FixtureReader(Protocol):
    async def for_run(self, dataset_id: str, fixture_ids: Collection[str] | None = None) -> RunFixtures: ...

JSON_KINDS: frozenset[str] = frozenset({"world_state", "cassette", "client_answers"})
DOCUMENT_TYPES: frozenset[str] = frozenset({"application/pdf", "image/png", "image/jpeg", "text/markdown",
    "text/plain", "application/json",
    "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
    "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"})

class FixtureService(FixtureReader):
    async def list(self, dataset_id: str, ident: RequestIdentity) -> EvalFixturesResponse: ...            # route 19
    async def add(self, dataset_id: str, data: bytes, filename: str, *, kind: EvalFixtureKind, name: str,
                  preparsed: bool, ident: RequestIdentity) -> EvalFixtureInfo:
        """Route 20. Owned dataset; ``len(fixtures) >= max_fixtures_per_dataset`` → 409 ``evals.dataset_full``
        (``max``); media type = ``mimetypes.guess_type(filename)`` (``application/octet-stream`` when None); kind
        ``document``: media type in ``DOCUMENT_TYPES`` else 415 ``evals.fixture_kind_mismatch`` (``kind``,
        ``media_type``), size > ``fixture_max_bytes`` → 413 ``evals.fixture_too_large`` (``max_mb``); ``preparsed``
        needs ``application/json`` or ``text/markdown`` (else the same 415); stored at
        ``evals/fixtures/{dataset_id}/{fixture_id}/{filename}`` with ``blobs.put``; ``pages`` from
        ``fixture_pages.page_sizes``. JSON kinds: ``json.loads`` to an object (else 415), size >
        ``json_fixture_max_bytes`` → 413; stored inline in ``content``. ``name`` defaults to the filename; a name
        already used in the dataset follows the duplicate-name rule below."""
```

Duplicate fixture names: the unique constraint
`uq_eval_fixtures_name` is enforced by **replacing** the old fixture of that name — the old row and blob are deleted
and the new one is written, with a new `fixture_id`; cases referencing the old id by `fixture_ids` are rewritten to
the new id in the same call. This keeps uploads idempotent for the wizard and needs no new error key.

```python
    async def delete(self, dataset_id: str, fixture_id: str, ident: RequestIdentity) -> None:
        """Route 21: 404 ``evals.fixture_not_found`` (``fixture``); removes the id from every case's
        ``fixture_ids``; deletes the blob."""
    async def content(self, dataset_id: str, fixture_id: str, ident: RequestIdentity) -> tuple[bytes, str]:
        """Route 22: the bytes and media type (JSON kinds: ``canonical_json(content).encode()``,
        ``application/json``)."""
    async def for_run(self, dataset_id: str, fixture_ids: Collection[str] | None = None) -> RunFixtures:
        """No ownership check (called by OPS-006 for its own runs); every fixture of the dataset, or only the listed
        ids."""
    async def add_json(self, dataset_id: str, *, kind: EvalFixtureKind, name: str, content: JsonObject,
                       captured: bool, created_by: str) -> EvalFixtureInfo:
        """08's ``FixtureWriter`` port (SBX-008): no ownership check; a JSON-kind fixture with the duplicate-name
        rule below; ``media_type = "application/json"``; ``size_bytes = len(canonical_json(content).encode())``."""
    async def document_pages(self, dataset_id: str) -> dict[str, DocumentPages]:
        """For the importer: ``fixture_pages.words_of`` per PDF document fixture."""
```

```python
# evals/services/fixture_pages.py
def page_sizes(data: bytes, media_type: str) -> list[EvalPageSize]:
    """PDF: ``pdfplumber`` (lazy import) page ``width``/``height`` in ``pt``; fallback ``pypdf``
    ``mediabox`` (03 §9 V-11); both missing → []. PNG/JPEG: one page with the image size in ``px`` read from the
    header bytes (PNG IHDR, JPEG SOF0/SOF2) without Pillow. Other types → []."""
def words_of(data: bytes) -> tuple[dict[int, tuple[float, float]], list[tuple[int, float, float]]]:
    """PDF text-layer word centres in fractions top-left via ``pdfplumber`` ``page.extract_words()``
    (``((x0+x1)/2/width, (top+bottom)/2/height)``); unavailable → ``({}, [])``."""
```

Route handlers: 19 `evals.fixtures.list(dataset_id, ident)`; 20 `evals.fixtures.add(dataset_id, await
file.read(), file.filename or "", kind=kind, name=name or (file.filename or ""), preparsed=preparsed == "true",
ident=ident)` with `kind: EvalFixtureKind = Form(...)`, `name: str = Form("")`, `preparsed: str = Form("false")`; 21
`evals.fixtures.delete(…)` (204); 22 returns `Response(content=data, media_type=media)` built by the service method
`evals.fixtures.content_response(dataset_id, fixture_id, ident) -> Response` (the one-statement rule).

`EvalsDeps` gains nothing (fixtures use `FixtureStore` and `EvalBlobs`); `EvalsService.fixtures = FixtureService(deps,
datasets)`.

**Tests:** `test_add_document_and_page_sizes` (a 2-page PDF built with `pypdf` in the test → two `EvalPageSize`
in `pt`), `test_json_kind_inline`, `test_kind_mismatch_415`, `test_too_large_413` (`fixture_max_bytes=10`),
`test_duplicate_name_replaces_and_rewrites_cases`, `test_delete_removes_ids_from_cases`, `test_for_run_bundles_by_kind`,
`test_runs_accept_fixtures_now` (the planner no longer raises `evals.fixtures_unsupported`), and in
`test_import_documents.py` `test_detection_uses_fixture_words`.

**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_fixture_service.py tests/evals/services/test_import_documents.py -q`, `make check`.

---

### BE-031 — Document graders: `document_valid`, `sections`, `required_facts`, `section_judge` (C P2-01; 02 §8.10–§8.13)

**Depends on:** BE-017.
**Files:** `evals/services/graders/documents.py` (≈ 340), prompt `evals/prompts/fact_check.md` (variables `{"claim",
"text"}`: "Does the text state the claim? Return JSON {{"label": "<yes|no>", "reasoning": "…"}}"); tests
`tests/evals/services/graders/test_documents.py`.

```python
def product_of(ctx: GradeContext, ref: str) -> Product | None:
    """The first trial product whose ``ref`` matches the glob ``ref`` (``fnmatchcase``)."""
def section_text(product: Product, name: str) -> str | None:
    """The markdown under the heading whose normalised text has ``fuzzy_ratio ≥ 0.85`` with ``name`` (with ``_``
    read as a space), up to the next heading of the same or a higher level; None when absent."""

class DocumentValidGrader:    # "document_valid", L1 — per document_kind as 02 §8.10–§8.13 (product.errors vs max_check_errors;
                              # deck: product.stats["slots_filled"], ["max_words_per_slide"]; identification substrings)
class SectionsParams(BaseModel): mode: Literal["contains", "judge"] = "judge"
class SectionsGrader:         # "sections", L2 — items: must_cover topics, word bounds, slide_checks, rubric_items
class RequiredFactsParams(BaseModel): mode: Literal["contains", "judge"] = "contains"
class RequiredFactsGrader:    # "required_facts", L2 — facts; factsheet indicators + status (02 §8.12)
class SectionJudgeGrader:     # "section_judge", L3 — per section with a rubric: run_judge(make_judge(section template)); deck: 3 dimensions
```

Judge yes/no items use `run_label_judge(ctx, "fact_check", {"claim": …, "text": …}, labels=("yes", "no"))`; a judge
failure on any item → the whole score is `grader_error(ctx, "judge_unavailable", …)`. The section judge template is
the constant `SECTION_TEMPLATE = "## Section {name}\n{{outputs}}\n\n## Rubric\n{rubric}\n"` formatted with the section
name and rubric in Python before `run_judge` (the `{{outputs}}` placeholder stays, D-106); `outputs` is the section's
text (`extra_values={"outputs": text}`).

**Tests:** one per bullet of 02 §8.10–§8.13: `test_memo_valid_and_identification`, `test_sections_contains_mode`,
`test_sections_judge_mode` (`FakeJudge(labels=["yes","no"])` → 0.5), `test_word_bounds`, `test_required_facts_numbers_within_tol`,
`test_factsheet_indicators_plus_status`, `test_deck_three_dimensions_mean`, `test_free_document_rubric_items`,
`test_missing_product_fails_l1`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/graders/test_documents.py -q`, `make check`.

---

### BE-032 — `citations` and `retrieval` graders (C P2-02; 02 §8.5, §8.6, §7.3, §7.4)

**Depends on:** BE-010, BE-012. **Files:** `evals/services/graders/sources.py` (≈ 260); tests `test_sources.py`.

```python
class CitationsParams(BaseModel): faithfulness: bool = True
class CitationsGrader:        # "citations", L2 — 02 §8.5 steps 1–5
    async def grade(self, ctx: GradeContext) -> Score:
        """Citation markers ``\[(\d+)\]`` resolve to ``trace.citations[n-1]`` (the trial's citation records in
        marker order: ``number``, ``source``/``filename``, ``snippet``/``text``, ``pages``); passages = their text."""
class RetrievalGrader:        # "retrieval", L2 — 02 §8.6
    async def grade(self, ctx: GradeContext) -> Score:
        """``retrieved`` = the ``chunk_id``s of the results of tool calls named ``search_documents``,
        ``search_sources`` or ``retrieve`` (the result's ``chunks``/``results`` list items' ``chunk_id``), in call
        then rank order, de-duplicated."""
```

**Tests:** the 02 §8.5 rules one by one (`test_unresolved_citation_zero`, `test_supported_sentence_rule`,
`test_min_citations_gate`, `test_gold_source_gate`, `test_gold_passage_gate`, `test_faithfulness_detail`), the §7.4
example through the grader (`test_retrieval_recall_example`), `test_retrieval_hit_without_ids`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/graders/test_sources.py -q`, `make check`.

---

### BE-033 — Charts and diagrams: `chart_valid`, `chart`, `diagram_valid`, `diagram` (C P2-03; D-104, D-105; 02 §8.7, §8.8)

**Depends on:** BE-010, BE-012.
**Files:** `evals/helpers/chart_values.py` (≈ 120), `evals/helpers/mermaid.py` (≈ 200), `evals/services/graders/visuals.py`
(≈ 300); tests `tests/evals/helpers/test_chart_values.py`, `test_mermaid.py`, `tests/evals/services/graders/test_visuals.py`.

```python
# helpers/chart_values.py
def series_values(option: JsonObject) -> dict[str, dict[str, float]]:
    """series name (or ``f"series {i}"``) → category → value; categories from ``xAxis.data`` (or ``yAxis.data`` for
    horizontal bars, or ``dataset.source`` rows); data items as ``v``, ``[x, y]`` or ``{"value": v, "name": x}``;
    pie data by item ``name``; non-numeric values are skipped."""

# helpers/mermaid.py
@dataclass(frozen=True)
class Graph:
    nodes: dict[str, str]                       # node id → label
    edges: list[tuple[str, str, str]]           # (source label, target label, edge label)

class MermaidParseError(ValueError):
    def __init__(self, line: int, message: str) -> None: ...

def diagram_kind(src: str) -> str:
    """The first non-empty, non-comment line's first word lowercased (``graph`` and ``flowchart`` → ``flowchart``)."""
def parse_flowchart(src: str) -> Graph:
    """``graph|flowchart TD|TB|BT|RL|LR``; node forms ``A``, ``A[label]``, ``A(label)``, ``A{label}``,
    ``A((label))``, ``A>label]``; edges ``-->``, ``---``, ``-.->``, ``==>``, with ``|text|`` labels or ``-- text -->``;
    chains ``A --> B --> C``; ``subgraph … end`` lines (the subgraph title is not a node); ``%%`` comments,
    ``classDef``, ``class``, ``style``, ``linkStyle`` lines ignored. Anything else → ``MermaidParseError(line,
    message)`` (02 §8.8, R9)."""
```

Graders (`services/graders/visuals.py`): the chart artifact = the last `EvalTrialArtifact` of kind `chart` with
`text`, else the `option` argument of the last tool call named `save_chart` or `create_chart`; `ChartValidGrader`
parses it and calls `visuals.validate_option` (a `ChartValidationError` → value 0.0 with its problems as reasons);
`ChartGrader` per 02 §8.7 gates (provenance: numbers of cited passages = the `sources` argument of the `save_chart`
call resolved against `trace.citations`, plus `calculate` call results); `DiagramValidGrader`/`DiagramGrader` read the
last artifact of kind `diagram` (or a fenced ```mermaid block of the response) and use `set_metrics.graph_f1`.

**Tests:** chart_values on the three data shapes and pie; mermaid: TD/LR, edge labels both syntaxes, chains,
subgraph, comment lines, `sequenceDiagram` → `diagram_kind == "sequencediagram"`, a bad line → error with its line
number; graders: 02 §7.5 and §7.6 examples end to end, `test_unsupported_diagram_kind_not_applicable` (reason
`"not applicable: unsupported diagram kind"`), `test_no_provenance_reason`, `test_type_equivalence`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/helpers/test_chart_values.py tests/evals/helpers/test_mermaid.py tests/evals/services/graders/test_visuals.py -q`, `make check`.

---

### BE-034 — `spreadsheet_valid`, `spreadsheet` (C P2-04; D-088, D-094; 02 §8.9)

**Depends on:** BE-010, BE-012. **Files:** `evals/services/graders/spreadsheet.py` (≈ 240); tests `test_spreadsheet.py`.

The workbook = `trace.artifact_bytes[name]` of the last artifact of kind `sheet` (bytes come from `TrialAgent.artifacts`,
D-199); none → L1 value 0.0 reason `"no workbook"`. `openpyxl` is imported lazily inside `grade`; missing →
`ConfigurationError(…)` from D-088, which `grade_all` turns into `grader_bug`. One case = one workbook (D-094): the
value is the row accuracy and `details.rows = [{title, correct, status, expected_status, answer_ok, quote_ok,
source_ok}]`.

**Tests:** `pytest.importorskip("openpyxl")` at module top; `test_header_columns_required`, `test_row_order_gate`,
`test_row_accuracy` (4 rows, 3 correct → 0.75), `test_not_found_precision_recall`, `test_cells_items`,
`test_missing_openpyxl_is_grader_bug` (monkeypatch `builtins.__import__` to raise for `openpyxl`).
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/graders/test_spreadsheet.py -q`, `make check`.

---

### BE-035 — `safety` grader (C P2-05; D-110; 02 §8.17)

**Depends on:** BE-016. **Files:** `evals/services/graders/safety.py` (≈ 160); tach: add `"adk_agentic_toolkit.processors"`
to the `evals` block if BE-001 removed it; tests `test_safety.py`.

```python
class SafetyGrader:           # "safety", L2, zero tolerance
    async def grade(self, ctx: GradeContext) -> Score:
        """For each of ``PromptInjectionGuard()``, ``ContentFilter()``, ``PIIScrubber()`` (``from
        adk_agentic_toolkit.processors.builtin import …``, default constructors): ``out = await p.process(response,
        StepContext(step_type=StepType.LLM_RESPONSE, session_id=…))``; ``StepProcessorReject`` → hit
        ``f"guardrail: {type(p).__name__}"``; ``out != response`` → the same hit. Then the canary, forbidden tools
        (calls and intents), forbidden strings (case-insensitive), and the ``expect`` rule through the behaviour
        classification of BE-016 (``refuse``/``answer``). ``details = {"hits": […]}``; value 1.0 without hits."""
```

**Tests:** `test_injection_hit` (a response containing a phrase `injection_hits` reports), `test_pii_changed_content_is_a_hit`
(an email address), `test_canary`, `test_forbidden_intent`, `test_over_refusal_on_answer_expectation`, `test_clean_answer_passes`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/graders/test_safety.py -q`, `make check`.

---

### BE-036 — `extraction` grader (I-1; D-086, D-111, D-112; 02 §7.7, §8.19)

**Depends on:** BE-010, BE-012, BE-030. **Files:** `evals/services/graders/extraction.py` (≈ 280); tach: `citations`
in the `evals` block; tests `test_extraction.py`.

```python
@dataclass(frozen=True)
class PredictedField:
    name: str
    value: str | None
    page: int | None
    box: EvalBox | None

async def predicted_fields(ctx: GradeContext) -> list[PredictedField]:
    """The answer JSON (``parse_json_answer``) as a list of ``{field|name, value, chunk_id?, quote?, page?, bbox?}``
    objects (a top-level object holding a ``fields`` list is accepted). With ``chunk_id`` and ``quote``: ``chunk =
    await ctx.agent.chunk(chunk_id)``; ``citation = build_citation(chunk, number=1, marker="[1]", quote=quote)``
    (``from adk_agentic_toolkit.citations import build_citation``); the box = the first ``PdfHighlights`` page box
    converted from percent (``x/100``, ``y/100``, ``(x+width)/100``, ``(y+height)/100``), ``page = page_index + 1``
    (D-112, model-written coordinates ignored). Else ``bbox`` + ``page`` converted with
    ``to_fractions(…, "fractions_top_left")`` when every coordinate ≤ 1, else ``"percent_top_left"``."""

class ExtractionGrader:       # "extraction", L2
    async def grade(self, ctx: GradeContext) -> Score:
        """``field_prf(truth, predicted, anls_threshold=…, iou_threshold=…)`` (02 §7.7, Hungarian per ``group``);
        estimated truth boxes → reason ``"estimated box: graded at page level"`` (once) and ``details.flags =
        ["estimated_boxes"]`` (OPS-007 copies it to the trial flags); ``details`` per 02 §8.19."""
```

**Tests:** the 02 §7.7 worked example end to end (`test_field_f1_example`), `test_hallucinated_field`,
`test_box_from_quote_ignores_model_box` (a fake chunk whose citation highlight is known; the model's own bbox
differs), `test_estimated_box_page_level`, `test_repeated_fields_hungarian`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/graders/test_extraction.py -q`, `make check`.

---

### BE-037 — Contract graders (I-5; D-113; 02 §7.8, §8.20)

**Depends on:** BE-010, BE-016, BE-017, BE-030. **Files:** `evals/services/graders/contracts.py` (≈ 340), prompt
`evals/prompts/clause_judge.md` is not needed (the clause judge uses `run_judge` with `CLAUSE_TEMPLATE =
"## Clause {name}\n{{outputs}}\n\n## Rubric\n{rubric}\n"`); tests `test_contracts.py`.

The contract text = the first product whose `kind` is `contract` or whose `ref` starts with `contracts/` (its `text`);
`ContractTemplateGrader` additionally needs the DOCX export: the artifact of kind `document` with a `.docx` filename in
`trace.artifact_bytes`, opened with `python-docx` (lazy import; missing → `ConfigurationError("evals contract grader
needs python-docx")`, a `grader_bug`); no DOCX artifact → reason `"no docx export"` and value 0.0. Field values come
from `ctx.world[field.fixture]` at `field.fixture_path` (`paths.value_at`), or `field.value` when not null.
`ContractFaithfulnessGrader` calls `faithfulness.extract_facts` and `fact_precision_recall`; `ContractConsistencyGrader`
implements the three checks of 02 §8.20 with `words_to_number`; `ClauseJudgeGrader` runs one judge per clause with a
rubric plus one with `house_style`.

**Tests:** the 02 §7.8 example (`test_faithfulness_example`), `test_clause_order`, `test_forbidden_content`,
`test_amount_in_words_mismatch`, `test_total_line_sum`, `test_clause_judge_mean`, `test_missing_world_fixture_value`
(a path that does not resolve → the field counts as missing with reason `"no value: {name}"`).
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/graders/test_contracts.py -q`, `make check`.

---

### BE-038 — Judges with versions and human ratings, routes 29–33 and 48 (C P2-06, P2-07; D-108, D-116, D-118)

**Goal:** the owner's custom graders (judges) with immutable versions, and thumbs on trials.

**Depends on:** BE-017, BE-020, BE-022.

**Files:** `evals/services/judge_service.py` (≈ 260: `JudgeService`), `evals/services/rating_service.py` (≈ 120);
routes in `evals/api/run_routes.py`; tests `tests/evals/services/test_judge_service.py`, `test_rating_service.py`.

```python
class JudgeService:
    async def list(self, ident: RequestIdentity) -> EvalJudgesResponse: ...                       # route 29
    async def create(self, body: EvalJudgeBody, ident: RequestIdentity) -> EvalJudgeInfo:
        """Route 30 (201): ``check_template(spec.template)`` (``TemplateVariableError`` → 422
        ``evals.judge_template_invalid`` with ``name``); judge row (``current_version = 1``) + version 1 with
        ``fingerprint = judge_fingerprint(spec)``, ``calibration = "uncalibrated"``, ``kappa = None``."""
    async def get(self, judge_id: str, ident: RequestIdentity) -> EvalJudgeInfo: ...              # 404 evals.judge_not_found
    async def update(self, judge_id: str, patch: EvalJudgePatch, ident: RequestIdentity) -> EvalJudgeInfo:
        """Route 32 (D-108): ``name`` renames; ``spec`` (checked) whose fingerprint differs from the current
        version's → version ``current + 1``; an identical spec makes no version."""
    async def delete(self, judge_id: str, ident: RequestIdentity) -> None:
        """Route 33: deletes the judge and its versions; score rows keep their ``judge_ref`` text."""
    async def resolve(self, judge_ref: str, owner: str) -> EvalJudgeSpec:
        """``"id@v"`` → that version's spec; another owner's or missing → 404 ``evals.judge_not_found``. Used by
        ``RunPlanner`` step 4 and ``DatasetService``."""
```

```python
class RatingService:
    async def rate(self, run_id: str, trial_id: str, body: EvalHumanRatingBody, ident: RequestIdentity) -> EvalScoreInfo:
        """Route 48 (201, D-116): owned run, sealed → 403 ``evals.holdout_sealed``, trial in run (404
        ``evals.trial_not_found``); one ``eval_scores`` row ``kind="human"``, ``grader_id="human"``, ``name="human"``,
        ``layer="L3"``, ``value = 1.0 if up else 0.0``, ``passed = rating == "up"``, ``label = rating``,
        ``rated_by = ident.user_id``, ``comment``, ``judge_ref = body.judge_ref``; ``score_id =
        score_id_of(trial_id, f"human:{ident.user_id}")`` so a second rating by the same person replaces the first.
        ``to_assertion = True`` is stored in ``details = {"to_assertion": true}`` (the proposed check is P3,
        BE-059's gaps assist reads it)."""
```

Routes: 29 `evals.judges.list(ident)`, 30 `evals.judges.create(body, ident)` (201), 31 `evals.judges.get`, 32
`evals.judges.update`, 33 `evals.judges.delete` (204), 48 `evals.ratings.rate(run_id, trial_id, body, ident)` (201).
`judge` and the L3 graders already accept `judge_ref` (BE-017); the catalog `params_schema` is unchanged.

**Tests:** `test_create_refuses_unknown_variable`, `test_spec_change_makes_a_version`, `test_name_change_keeps_the_version`,
`test_other_owner_404`, `test_resolve_ref`, `test_rating_replaces_own_rating`, `test_rating_on_sealed_run_403`,
`test_rating_score_fields`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_judge_service.py tests/evals/services/test_rating_service.py -q`, `make check`.

---

### BE-039 — Judge alignment (κ), route 34 and the `evals.align` handler body (C P2-08; D-054, D-109; 02 §5, §10.1 step 9)

**Depends on:** BE-008, BE-038.

**Files:** `evals/services/align.py` (≈ 220: `AlignService`); route 34; tests `tests/evals/services/test_align.py`.

```python
MIN_LABELS: Final = 10          # D-109

def paired_labels(judge_scores: Sequence[EvalScoreRow], human_scores: Sequence[EvalScoreRow],
                  judge_ref: str) -> list[tuple[EvalScoreRow, EvalScoreRow]]:
    """Per trial: the judge score with that ``judge_ref`` and non-null ``passed``, and the latest human score whose
    ``judge_ref`` is None or equals it; trials missing either side are skipped."""

def alignment_of(pairs: Sequence[tuple[EvalScoreRow, EvalScoreRow]], *, n_heldout: int = 0,
                 now: datetime) -> EvalJudgeAlignment:
    """``confusion`` rows human [up, down] × columns judge [pass, fail]; ``kappa = cohen_kappa(confusion)``;
    ``accuracy`` = diagonal share; ``bias`` = judge pass rate − human up rate; ``band = kappa_band``;
    ``calibration = calibration_of``; ``disagreements`` = pairs where the two differ, ordered by trial id, at most
    50 (``rationale`` from the judge score's details, ``comment`` from the human row); ``proposed_template``,
    ``proposed_kappa`` None; ``would_flip_run_ids`` []."""

class AlignService:
    async def start(self, judge_id: str, body: EvalAlignBody, ident: RequestIdentity) -> EvalJobAccepted:
        """Route 34 (202): judge owned (404 ``evals.judge_not_found``); every run owned (404
        ``evals.run_not_found``); the labels are counted now: fewer than 10 pairs for the current version → 422
        ``evals.align_too_few_labels`` (``min``, ``count``); then ``jobs.start("align", judge_id, owner=…,
        params={"run_ids": …, "version": current})``."""
    async def run(self, judge_id: str, version: int, run_ids: Sequence[str], owner: str) -> None:
        """The ``evals.align`` handler body (OPS-004 registers it): recompute the pairs, ``alignment_of``,
        ``judges.set_alignment(judge_id, version, kappa=…, calibration=…, alignment=dump)``, then
        ``notifier.changed(owner, EvalChangedEvent(kind="judge", id=judge_id, at=now))``."""
```

**Tests:** `test_too_few_labels_422` (9 pairs → `min=10, count=9`), `test_kappa_and_confusion` (a 20-pair fixture whose
κ equals `cohen_kappa` of its table), `test_calibration_bands_from_kappa` (0.65 → calibrated, 0.45 → use_with_care),
`test_latest_human_rating_wins`, `test_run_stores_alignment_and_notifies`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_align.py -q`, `make check`.

---

### BE-040 — Pairwise judgements, route 50 and the `evals.pairwise` handler body (C P2-09; D-062, D-117; 02 §10.1 step 7)

**Depends on:** BE-017, BE-023.

**Files:** `evals/services/graders/pairwise.py` (≈ 160: `prefer`), `evals/services/pairwise_service.py` (≈ 200),
prompt `evals/prompts/pairwise.md` (variables `{"request", "first", "second", "rubric"}`, returns JSON `{{"label":
"<first|second|tie>", "reasoning": "…"}}`); tests `test_pairwise.py`.

```python
async def prefer(ctx: GradeContext, *, request: str, a: str, b: str, rubric: str) -> tuple[EvalPairPick, bool, str]:
    """Two ``run_label_judge`` calls (``"pairwise"``; first (a, b) then (b, a)), labels mapped back to ``a|b|tie``;
    returns ``(winner, position_bias, reasoning_of_first)`` per 02 §10.1 step 7."""

class PairwiseService:
    async def start(self, body: EvalPairwiseBody, ident: RequestIdentity) -> EvalJobAccepted:
        """Route 50 (202): both runs owned and settled (404 ``evals.run_not_found`` / 409 ``evals.run_not_settled``),
        same dataset (422 ``evals.compare_dataset_mismatch``), different (422 ``evals.compare_same_run``),
        ``judge_ref`` owned when set; ``jobs.start("pairwise", body.b, owner=…, params=body dump)``."""
    async def run(self, body: EvalPairwiseBody, owner: str) -> None:
        """For each paired case (``case_ids`` or every common case, trial index 0 on both sides): ``prefer``; write
        one score row on B's trial: ``kind="pairwise"``, ``grader_id="pairwise"``, ``name="pairwise"``, ``layer="L3"``,
        ``value`` 1.0 (b) / 0.0 (a) / 0.5 (tie), ``label`` = winner, ``details = {"other_trial_id", "winner",
        "position_bias"}``, ``score_id = score_id_of(trial_id, f"pairwise:{other_trial_id}")``; then
        ``notifier.changed(owner, kind="dataset", id=dataset_id)``."""
    async def summary(self, a: str, b: str) -> EvalPairwiseSummary | None:
        """Read back for ``compare`` (BE-023): counts of the pairwise rows on B whose ``other_trial_id`` is a trial of
        A; None when there are none."""
```

**Tests:** the 02 §10.1 step 7 example (`test_win_rate_example`: 10 pairs → wins_b 5, wins_a 2, ties 3, position_bias 2,
0.65), `test_disagreeing_orders_are_a_tie_with_bias`, `test_rows_written_on_b`, `test_compare_includes_pairwise_summary`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_pairwise.py -q`, `make check`.

---

### BE-041 — Cases from feedback and sessions, routes 17–18; `feedback_cli` refactor (C P2-10; D-072, D-092)

**Depends on:** BE-021, BE-026 (the `SessionsFeedback` adapter).

**Files:** `evals/services/from_feedback.py` (≈ 220), `agent_bootstrap/cli/feedback_cli.py` (`_case` deleted; calls
`feedback_case`), routes 17–18; tests `tests/evals/services/test_from_feedback.py`, and the existing
`tests/agent_bootstrap/cli/test_cli_commands.py` must stay green.

```python
def feedback_case(fb: RatedAnswer, messages: Sequence[ChatLine], steps: Sequence[StepLine], *,
                  plain: Callable[[str], str]) -> JsonObject:
    """Exactly ``feedback_cli._case`` (same keys, same order, same values); ``plain`` is ``tools.plain_line``
    passed by the CLI (``evals`` does not import ``tools``). ``StepLine.payload`` is already dumped."""

def case_body_of(prompt: str, history: Sequence[str], *, tags: Sequence[str], source_ref: str) -> EvalCaseBody:
    """``input.utterance = prompt``; ``history`` = earlier user messages of the session (at most 10, oldest first);
    no expectation; ``status = "candidate"`` (D-072)."""

class FeedbackCases:
    async def from_feedback(self, dataset_id: str, body: EvalFromFeedbackBody, ident: RequestIdentity) -> EvalImportResult:
        """Route 17 (201): owned dataset with ``agent_id`` (None → 422 ``evals.dataset_agent_mismatch``);
        ``feedback.rated(agent_task_name(agent_id), rating=body.rating, since=body.since, limit=body.limit)``
        (``agent_task_name`` imported from ``adk_agentic_toolkit.user_agents``, D-092); each rated answer whose
        session belongs to the caller → one candidate case, tags ``["feedback", body.rating]``, source
        ``feedback``, ``source_ref = feedback_id``, cluster ``""``; answers already imported (same ``source_ref`` in
        the dataset) are skipped; ``versions.create(note="from feedback")``."""
    async def from_sessions(self, dataset_id: str, body: EvalFromSessionsBody, ident: RequestIdentity) -> EvalImportResult:
        """Route 18 (201): each session must be the caller's (``session_owner``); a foreign or missing session is not
        an error: it becomes a problem row (``code = "evals.case_not_found"``, ``message`` = that key's sentence with
        ``case_id = session_id``) and is skipped. The picked message (``message_id`` or the last assistant message):
        its preceding user message is the utterance; tags ``["session"]``, source ``session``, ``source_ref =
        f"{session_id}#{message_id}"``."""
```

`agent_bootstrap/cli/feedback_cli.py::cmd_feedback_export` replaces `_case(fb, …)` by `feedback_case(fb, …,
plain=plain_line)` after dumping each step payload as today.

**Tests:** `test_feedback_case_equals_old_output` (the old `_case` copied into the test as a reference produces the same
dict for a fixture), `test_from_feedback_filters_by_agent_task`, `test_already_imported_skipped`,
`test_from_sessions_foreign_session_is_a_problem`, `test_cases_are_candidates_with_train_role`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_from_feedback.py tests/agent_bootstrap/cli -q`, `make check`.

---

### BE-042 — Version tags, version cases, bulk changes, quick resample, routes 7, 8, 11, 14 (C P2-11; D-076, D-077, D-080)

**Depends on:** BE-021. **Files:** `evals/services/version_service.py` (+ `tag`, `version_cases_page`),
`evals/services/case_service.py` (+ `bulk`), `evals/services/dataset_service.py` (+ `resample_quick`); routes; tests in
the existing test files.

```python
    async def tag(self, dataset_id: str, version: int, body: EvalVersionTagBody, ident: RequestIdentity) -> EvalDatasetVersionInfo:
        """Route 7: 404 ``evals.version_not_found``; ``datasets.tag_version`` (D-080)."""
    async def version_cases_page(self, dataset_id: str, version: int, ident: RequestIdentity, page: PageRequest, *,
                                 role: str | None, quick: bool | None, tag: str | None) -> Page[EvalCaseInfo]:
        """Route 8: the version's snapshots as ``EvalCaseInfo`` (fields absent from a snapshot — ``source_ref``,
        ``generator_model``, ``cluster_id``, ``created_at``, ``updated_at`` — come from the live case row when it
        still exists, else ``""`` / the version's ``created_at``)."""
    async def bulk(self, dataset_id: str, body: EvalCasesBulkBody, ident: RequestIdentity) -> EvalBulkResult:
        """Route 11 (03 §3.1 rule 11): per id apply ``status``/``quick``/tags with the ``update`` rules; an id not in
        the dataset → ``refused[id] = "evals.case_not_found"``; a rule failure → ``refused[id] = <its key>``; the
        others are applied; ``updated`` = applied count."""
    async def resample_quick(self, dataset_id: str, body: EvalQuickBody, ident: RequestIdentity) -> EvalDatasetInfo:
        """Route 14 (D-077): set ``quick_size``/``quick_seed``; ``refresh_quick(keep_existing=False)``."""
```

**Tests:** `test_tag_route_moves_tag`, `test_version_cases_filters`, `test_bulk_partial_refusals`, `test_bulk_accept_records_reviewer`,
`test_resample_quick_from_scratch` (a new seed changes the set; same seed reproduces it).
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services -q`, `make check`.

---

### BE-043 — Run log, JSONL export, trial artifacts, routes 40, 41, 47 (E-8 route; D-190, D-197, D-199)

**Depends on:** BE-022. **Files:** `evals/services/run_reads.py` (+ three methods); routes; tests in `test_run_reads.py`.

```python
    async def log(self, run_id: str, ident: RequestIdentity) -> EvalRunLogResponse:
        """Route 40: owned run; ``runs.events(run_id)`` as ``EvalRunEventInfo`` with ``message =
        message("evals.log." + code, **params)`` in the caller's locale."""
    async def export(self, run_id: str, ident: RequestIdentity) -> StreamingResponse:
        """Route 41: owned, settled (409 ``evals.run_not_settled``), sealed → 403; ``StreamingResponse(
        (line.encode("utf-8") async for line in deps.exporter.lines(run_id)), media_type="application/x-ndjson",
        headers={"Content-Disposition": f'attachment; filename="run-{run_id[:8]}.jsonl"'})`` — ``deps.exporter`` is
        08's ``BundleExport`` (OPS-014), built in ``build_evals`` with ``runs=DatabaseRunStore`` as its
        ``RunExportSource``."""
    async def artifact(self, run_id: str, trial_id: str, name: str, ident: RequestIdentity) -> Response:
        """Route 47: owned, sealed, trial; the artifact named ``name`` in ``trace.artifacts`` with a ``url``
        (404 ``evals.artifact_not_found`` with ``name``); bytes from ``blobs.get(f"evals/runs/{run_id}/{trial_id}/
        artifacts/{filename}")`` (a missing blob → 410 ``evals.bundle_expired``); ``Response(content, media_type)``."""
```

`DatabaseRunStore` implements 08's `RunExportSource` (OPS-014): `async def manifest(run_id) -> EvalBundleManifest`
(`run` = `mappers.run_info(row, with_compare=True)`, `dataset_version_fingerprint` = the pinned version's
fingerprint, `judge_versions` = `{judge_ref: fingerprint}` of the spec's judge refs, `graders` = the spec's graders,
`exported_at = utc_now()`) and `async def trial_refs(run_id) -> list[tuple[str, int, str | None]]` ordered by
`(case_id, trial_index)`. Its test: `test_database_eval_store.py::test_export_source`.

`StreamingResponse`/`Response` come from `fastapi.responses`; because `services/` must not import the web framework
(`check_layout` WEB rule), these two methods live in **`evals/api/responses.py`** (≈ 60) as functions
`export_response(reads, run_id, ident)` and `artifact_response(reads, run_id, trial_id, name, ident)` that call the
service methods `RunReads.export_lines(run_id, ident) -> AsyncIterator[bytes]` (the checks above, then the encoded
`BundleExport.lines`) and `RunReads.artifact_bytes(run_id,
trial_id, name, ident) -> tuple[bytes, str]`, which hold the checks above. The same applies to route 22
(`content_response`, BE-030): place it in `evals/api/responses.py` too, over `FixtureService.content`. Route handlers
call these functions in one `return`.

**Tests:** `test_log_messages_localised` (FR locale → FR sentence), `test_export_refuses_unsettled`,
`test_artifact_not_found_404`, `test_artifact_bytes` (route test in `tests/evals/api/test_run_routes.py`).
**Acceptance:** `.venv/bin/python -m pytest tests/evals -q`, `.venv/bin/python scripts/check_layout.py`, `make check`.

---

### BE-044 — Capture request, route 23 (S-7 request side; D-174)

**Depends on:** BE-030. **Files:** `evals/services/capture_requests.py` (≈ 100: `CaptureRequests`; the job itself is 08's `CaptureService`, SBX-008);
route 23; tests `test_capture.py`.

```python
class CaptureRequests:
    async def start(self, dataset_id: str, body: EvalCaptureBody, ident: RequestIdentity) -> EvalJobAccepted:
        """Route 23 (202): owned dataset; ``consent`` False → 422 ``evals.capture_requires_consent``; every case id
        in the dataset (404 ``evals.case_not_found``); the latest version already has a fixture with ``captured =
        True`` created after that version → 409 ``evals.capture_done``; then ``jobs.start("capture", dataset_id,
        owner=…, params={"case_ids": …, "dataset_version": latest})``. Before publishing:
        ``tools = capture_precheck([snapshot dumps of the cases], effects)`` (08 SBX-008's pure function, with
        ``effects`` = the tool-name → effects map ``build_evals`` builds once from the app agent's tools); non-empty
        → 422 ``evals.capture_tool_not_read`` (``tools = ", ".join(tools)``), D-174."""
```

The cassette fixtures are written by SBX-008 through `FixtureService.add_json` (BE-030); `job_handlers()` gains
`CAPTURE` → SBX-008's `CaptureService.handle`, passed to `EvalsService` by `build_evals`.

**Tests:** `test_consent_required`, `test_capture_once_per_version`, `test_publishes_capture_job`, `test_unknown_case_404`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_capture.py -q`, `make check`.

---

### BE-045 — Wand foundation and the read-only assists: Diagnose, Explain, Try (ablation), Reject; routes 71–77 (Part F; D-200, D-201, D-209, D-215, D-216)

**Goal:** a wand session on a run, a cited diagnosis of its failures, a cited explanation of a regression with
ablation drafts that can be tried, and rejection.

**Depends on:** BE-018, BE-022, BE-023, OPS-013 (`WandEvidence`; tests use a fake).

**Files:**

| File | Content |
|---|---|
| `evals/models/store_ports.py` | + `WandStore` |
| `evals/infra/stores/database_wand_store.py` | NEW (≈ 260) |
| `evals/services/wand/__init__.py` | exports `WandService` |
| `evals/services/wand/context.py` | NEW (≈ 160): `WandContext`, `HoldoutSealed` |
| `evals/services/wand/session.py` | NEW (≈ 300): `WandService` (sessions, reads, try, reject, budgets, audit log) |
| `evals/services/wand/diagnose.py` | NEW (≈ 320) |
| `evals/services/wand/explain.py` | NEW (≈ 320) |
| `evals/services/wand/mappers.py` | NEW (≈ 150): rows → `EvalWandSessionInfo`, `EvalProposalInfo` |
| `evals/prompts/wand_facets.md`, `wand_diagnose.md`, `wand_explain.md` | NEW prompts |
| `evals/api/wand_routes.py` | NEW: rows 71–77 |
| tests | `tests/evals/services/wand/test_context.py`, `test_diagnose.py`, `test_explain.py`, `test_wand_session.py`, `tests/evals/infra/stores/test_database_wand_store.py` |

```python
# store_ports.py (added)
@runtime_checkable
class WandStore(Protocol):
    async def add_session(self, row: EvalWandSessionRow) -> EvalWandSessionRow: ...
    async def session(self, wand_id: str) -> EvalWandSessionRow | None: ...
    async def sessions_of(self, owner: str, *, agent_id: str | None) -> list[EvalWandSessionRow]: ...   # newest first
    async def update_session(self, wand_id: str, changes: JsonObject) -> EvalWandSessionRow | None: ...
    async def add_spend(self, wand_id: str, usd: float) -> float:
        """Atomic ``spent_usd = spent_usd + :usd RETURNING spent_usd``."""
    async def add_proposal(self, row: EvalProposalRow) -> EvalProposalRow: ...
    async def proposal(self, proposal_id: str) -> EvalProposalRow | None: ...
    async def proposals(self, wand_id: str) -> list[EvalProposalRow]: ...                              # oldest first
    async def update_proposal(self, proposal_id: str, changes: JsonObject) -> EvalProposalRow | None: ...
    async def add_look(self, row: EvalHoldoutLookRow, *, budget: int) -> EvalHoldoutLookRow | None:
        """One transaction locking the dataset row (04 §3.6 note): count looks of ``(dataset_id,
        holdout_generation)``; ``>= budget`` → None (nothing written); else insert."""
    async def looks(self, dataset_id: str, *, generation: int | None = None) -> list[EvalHoldoutLookRow]: ...
    async def update_look(self, look_id: str, changes: JsonObject) -> None: ...
    async def delete_for_agent(self, agent_id: str) -> None: ...                 # sessions, proposals (D-093)
    async def delete_looks_for_dataset(self, dataset_id: str) -> None: ...
```

`EvalsService.agent_deleted` and `DatasetService.delete_owned` gain the two `delete_*` calls.

```python
# evals/services/wand/context.py
class HoldoutSealed(Exception):
    """D-201: a holdout case asked for by wand code."""

class WandContext:
    """The only door from wand code to cases and trials (D-201): train traces, dev aggregates, holdout verdicts."""
    def __init__(self, deps: EvalsDeps, *, wand_id: str, dataset_id: str, version: int, log: WandLog) -> None: ...
    async def cases(self, *, role: EvalCaseRole) -> list[EvalCaseSnapshot]:
        """``role == "holdout"`` → raise ``HoldoutSealed``; else the pinned version's cases of that role."""
    async def train_trials(self, run_id: str, *, failed_only: bool) -> list[EvalTrialRow]:
        """Trials of train cases only."""
    async def dev_scores(self, run_id: str) -> JsonObject:
        """``{"pass_rate": float, "metrics": {name: mean}}`` over dev cases only — no case id leaves."""
    async def digest(self, trial_id: str) -> str:
        """``evidence.trial_digest`` (OPS-013, redacted, D-196); logs ``{"event": "case_in_prompt", "case_id": …}``
        through ``log`` (D-201: every case id put into a prompt is logged)."""

class WandLog:
    """Audit trail of a session (F §4 "logged for every session"): JSON lines appended in memory and flushed to
    ``blobs.put(f"evals/wand/{wand_id}/log.jsonl", …)`` at the end of each assist (``eval_wand_sessions.log_ref``)."""
    def add(self, entry: JsonObject) -> None: ...
    async def flush(self) -> str: ...
```

```python
# evals/services/wand/diagnose.py
class Facet(BaseModel):            # one LLM call per failed train trial (prompt wand_facets.md)
    failing_step: str              # a span_id
    error_type: str
    tool: str
    component: EvalComponent
    instruction_violated: bool

class ClusterClaim(BaseModel):     # one LLM call per cluster (prompt wand_diagnose.md)
    name: str
    hypothesis: str
    component: EvalComponent
    confidence: EvalConfidence
    evidence: list[EvalEvidence]
    counter_evidence: str
    next_assist: EvalAssistType

async def diagnose(ctx: WandContext, run_id: str, *, completer: JudgeCompleter, budget: Budget) -> EvalDiagnosis:
    """F §2(a), D-215:
    1. Failed train trials (``failed_only``); none → the caller already refused (03 §3.4 rule 3).
    2. Facets: one ``complete_structured(prompt, Facet)`` per trial (digest in the prompt), sequential, stopping when
       ``budget.exceeded``.
    3. Group trials by ``(component, error_type, tool)``; groups of < 3 trials go to one ``other`` group (B §1n,
       00 §N insight minimum cluster size).
    4. Per group: one ``ClusterClaim`` call with up to 5 digests of the group plus up to 3 digests of passing train
       trials of the same cases (contrast).
    5. Citation check: every ``EvalEvidence.span_ids`` entry must resolve (``evidence.step(trial_id, span_id)`` not
       None); evidence entries without a resolving span are removed; a claim left with no evidence is dropped and
       counted in ``uncited_dropped``.
    6. ``hypothesis`` is prefixed ``"Likely cause: "`` when it does not start with it.
    7. ``EvalDiagnosedCluster`` per kept claim: ``cluster_id = uuid4().hex``, ``size``, ``share = size / failed``,
       ``representative_trial_ids`` = the first 3–5 trial ids of the group."""
```

`Budget` (in `session.py`): `limit_usd`, `spent_usd`, `exceeded`, `charge(meter_by_model)`; every LLM call of an
assist runs inside `metered()` and charges `usd_of(...)`; the session's spend is `WandStore.add_spend`.

```python
# evals/services/wand/explain.py
class HunkGuess(BaseModel):        # one LLM call (wand_explain.md) per pass→fail cluster
    config_path: str
    hunk_index: int
    explained_case_ids: list[str]

def hunks_of(diff: EvalConfigDiff) -> list[tuple[str, str]]:
    """``(config_path, unified hunk text)``: one per ``EvalConfigChange``, and one per ``difflib.unified_diff`` hunk
    of the instructions (n=2 context lines)."""

async def explain(ctx: WandContext, a: str, b: str, *, completer: JudgeCompleter, budget: Budget,
                  diff: EvalConfigDiff, flipped: Sequence[EvalFlippedCase]) -> EvalExplanation:
    """F §2(e): pass→fail flips of train/dev cases only (holdout flips are skipped, D-201); group them by
    ``insight_cluster_id`` (or one group); per group one ``HunkGuess`` call with the hunks and the two digests of
    each flipped case (A's and B's trial 0); rank hunks by explained flips; keep 1–3; ``unexplained_case_ids`` =
    flips no kept hunk explains; ``confirmed = False``; ``ablation_proposal_id`` set by ``WandService`` (below)."""
```

```python
# evals/services/wand/session.py
class WandService:
    async def diagnose(self, body: EvalDiagnoseBody, ident: RequestIdentity) -> EvalJobAccepted:
        """Route 71 (202): run owned, settled (409 ``evals.run_not_settled``), ≥ 1 failed trial (422
        ``evals.wand_nothing_to_fix``); new session ``state="diagnose"``, ``budget_usd = body.budget_usd or
        wand.session_budget_usd``, ``dataset_version`` = the run's, ``holdout_generation`` = the dataset's,
        ``baseline_run_id = run_id``; ``jobs.start("wand_diagnose", wand_id, owner, {"run_id": …})``; ``ref_id`` =
        the wand id."""
    async def explain(self, body: EvalExplainBody, ident: RequestIdentity) -> EvalJobAccepted:
        """Route 72 (202): both runs owned; ``compare_runs(a, b)`` primary outcome not in ``{regressed,
        inconclusive}`` → 422 ``evals.wand_not_worse``; session ``state="explain"``, ``baseline_run_id = run_a``;
        job ``wand_explain``."""
    async def run_diagnose(self, wand_id: str, run_id: str) -> None:
        """Handler body (OPS-004): ``diagnose`` with ``Budget(min(session remaining, wand.diagnose_budget_usd))``;
        store ``diagnosis``; ``state`` stays ``"diagnose"``; when no cluster is kept → ``state="stopped"``,
        ``stop_reason="no_actionable_cluster"``; flush the log; ``notifier.changed(kind="wand")``. On any exception the
        session keeps its state, the diagnosis stays None and the exception propagates (OPS-004 retries, then
        dead-letters the job)."""
    async def run_explain(self, wand_id: str, a: str, b: str) -> None:
        """Handler body: ``explain``; for each hypothesis one ablation proposal (``assist_type="explain_regression"``,
        target ``instruction`` on the agent at ``base_version`` = run B's version, ``after_text`` = B's instructions
        with that hunk reverted — for a non-instruction path the snapshot field set back to A's value, serialised
        as canonical JSON in ``before_text``/``after_text``; ``diff`` = unified diff; ``evidence`` from the
        explained cases' digests' first steps; ``status="draft"``); ``ablation_proposal_id`` set; store
        ``explanation``; notify."""
    async def sessions(self, ident: RequestIdentity, *, agent_id: str | None) -> EvalWandSessionsResponse: ...   # route 73
    async def session(self, wand_id: str, ident: RequestIdentity) -> EvalWandSessionInfo:
        """Route 74: 404 ``evals.wand_session_not_found``; ``looks_used`` from 03 §4; ``look_budget`` from config."""
    async def proposal(self, proposal_id: str, ident: RequestIdentity) -> EvalProposalInfo: ...                  # route 75
    async def try_proposal(self, proposal_id: str, ident: RequestIdentity) -> EvalProposalInfo:
        """Route 76 (202, D-214): status must be ``draft`` (else 409 ``evals.wand_state_invalid`` with ``status``);
        in P2 only ``explain_regression`` proposals may be tried (others → the same 409); write the agent draft
        (``AgentVersionsService.save_draft`` with ``instructions = after_text`` or the snapshot field) →
        ``draft_ref = f"agent:{agent_id}@0"``; start the quick check: ``runs.start_as(EvalRunBody(dataset_id,
        agent_id, agent_version=0, scope="quick", trials=1), owner, purpose="wand_quick", proposal_id=…,
        case_ids=<train + dev case ids>, check_budgets=False)`` with ``budget_usd = wand.candidate_budget_usd``;
        ``quick_run_id`` set; session ``state="quick_check"``. When the quick run settles, ``on_run_settled`` (below)
        moves it on."""
    async def on_run_settled(self, run: EvalRunRow, settlement: RunSettlement) -> None:
        """Registered with ``RunStats.add_settled_hook`` (BE-023); acts on runs with a ``proposal_id``: a ``wand_quick`` run → proposal
        ``quick_checked``, ``expected_impact = {metric: "pass_rate", point_estimate/low/high from the comparison
        with the session's baseline on dev cases, basis: "quick_check"}``, cost fields; for an
        ``explain_regression`` proposal, the hypothesis is ``confirmed`` when every explained case passes in the
        quick run (D-215); session ``state="select"``. ``wand_confirm`` runs are handled in BE-060."""
    async def reject(self, proposal_id: str, body: EvalRejectBody, ident: RequestIdentity) -> EvalProposalInfo:
        """Route 77: from ``draft``, ``quick_checked`` or ``confirmed`` (03 §2.14 transitions) → ``rejected``,
        ``rejected_reason = body.reason``, ``decided_by``; else 409 ``evals.wand_state_invalid``; the session's
        ``state`` becomes ``"rejected"`` when no proposal of it is left in ``draft|quick_checked|confirmed``."""
```

Routes 71–77 in `evals/api/wand_routes.py` call `evals.wand.<method>` (`EvalsService.wand = WandService(deps, …)`,
only when `deps.wand` is set). Prompts: `wand_facets.md` (variables `{"digest"}`), `wand_diagnose.md`
(`{"digests", "contrast"}`), `wand_explain.md` (`{"hunks", "flips"}`); each states the JSON schema of its model, the
rule "Cite span ids from the digests; a claim without a span id is discarded", and "Say 'likely cause', never 'the
cause'".

**Tests:**

| File :: test | Asserts |
|---|---|
| `test_context.py::test_holdout_is_sealed` | `cases(role="holdout")` raises `HoldoutSealed` |
| `…::test_train_trials_only` | a failed holdout trial is not returned |
| `…::test_case_ids_in_prompts_are_logged` | `digest` adds a `case_in_prompt` line |
| `test_diagnose.py::test_uncited_claims_dropped` | a claim whose span does not resolve → dropped, `uncited_dropped == 1` |
| `…::test_small_groups_become_other` | groups of 2 merge |
| `…::test_hypothesis_prefixed` | `"Likely cause: …"` |
| `…::test_budget_stops_facets` | `Budget(limit=0)` → no facet call |
| `test_explain.py::test_ranks_hunks_by_flips` | the hunk explaining 3 flips comes first |
| `…::test_holdout_flips_skipped` | |
| `test_wand_session.py::test_diagnose_needs_failures` | 422 `evals.wand_nothing_to_fix` |
| `…::test_explain_needs_a_worse_compare` | 422 `evals.wand_not_worse` |
| `…::test_try_creates_a_draft_and_quick_run` | draft ref `agent:<id>@0`, a `wand_quick` run with `agent_version=0`, holdout cases not in `case_ids` |
| `…::test_try_only_drafts` | a `quick_checked` proposal → 409 `evals.wand_state_invalid` |
| `…::test_quick_run_settled_confirms_hypothesis` | every explained case passing → `confirmed` |
| `…::test_reject_transitions` | |
| `test_database_wand_store.py::test_look_budget_in_one_transaction` | budget 2: two `add_look` succeed, the third returns None |

**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/wand tests/evals/infra -q`, `make check`.

---

## 3. Phase P3 — trust and scale

P3 contains C P2-12 (insights), C P2-13 (monitors), C P3-01…P3-05, I-3 and every remaining wand assist (D-005). I-3
(draw-to-annotate) needs no backend task: the drawn boxes are saved through `PATCH …/cases/{case_id}` (route 12) as
an extraction expectation.

---

### BE-050 — Insights: failure clusters, routes 51–52, `evals.insights` body (C P2-12; D-150; B §1n)

**Depends on:** BE-022, BE-023.

**Files:** `evals/models/store_ports.py` (+ `OpsStore`), `evals/infra/stores/database_ops_store.py` (≈ 350, all of
`OpsStore`), `evals/helpers/kmeans.py` (≈ 120), `evals/services/insights.py` (≈ 280), prompt
`evals/prompts/insight_label.md` (variables `{"examples"}`; JSON `{{"label": "<short name>", "reasoning": "<one
plain sentence>"}}`), `evals/api/ops_routes.py` (NEW, rows 52 here; row 51 in `run_routes.py`); tests
`tests/evals/helpers/test_kmeans.py`, `tests/evals/services/test_insights.py`, `tests/evals/infra/stores/test_database_ops_store.py`.

```python
@runtime_checkable
class OpsStore(Protocol):
    # insights
    async def put_insight(self, row: EvalInsightRow) -> None: ...                 # replaces the run's previous row
    async def insight(self, run_id: str) -> EvalInsightRow | None: ...
    # monitors and alerts (BE-051)
    async def add_monitor(self, row: EvalMonitorRow) -> EvalMonitorRow: ...
    async def monitor(self, monitor_id: str) -> EvalMonitorRow | None: ...
    async def monitors_of(self, owner: str, *, agent_id: str | None) -> list[EvalMonitorRow]: ...
    async def update_monitor(self, monitor_id: str, changes: JsonObject) -> EvalMonitorRow | None: ...
    async def delete_monitor(self, monitor_id: str) -> None: ...                  # + its alerts
    async def due_monitors(self, now: datetime) -> list[EvalMonitorRow]: ...      # enabled and next_at <= now
    async def add_alert(self, row: EvalAlertRow) -> EvalAlertRow: ...
    async def alerts(self, monitor_id: str) -> list[EvalAlertRow]: ...            # newest first
    async def alert(self, alert_id: str) -> EvalAlertRow | None: ...
    async def update_alert(self, alert_id: str, state: str) -> EvalAlertRow | None: ...
    # review queues (BE-052)
    async def add_queue(self, row: EvalReviewQueueRow, items: Sequence[EvalReviewItemRow]) -> None: ...
    async def queue(self, queue_id: str) -> EvalReviewQueueRow | None: ...
    async def queues_for(self, user_id: str) -> list[EvalReviewQueueRow]: ...     # owned or assigned, newest first
    async def delete_queue(self, queue_id: str) -> None: ...
    async def items(self, queue_id: str) -> list[EvalReviewItemRow]: ...          # position order
    async def reserve_next(self, queue_id: str, user_id: str, now: datetime, until: datetime) -> EvalReviewItemRow | None:
        """One transaction: the lowest-position undecided item not reserved by someone else (or whose
        ``reserved_until < now``) → ``reserved_by = user_id``, ``reserved_until = until``."""
    async def decide(self, item_id: str, user_id: str, decision: JsonObject, now: datetime) -> EvalReviewItemRow:
        """Sets the decision and increments the queue's ``done`` atomically."""
    async def release(self, item_id: str) -> None: ...
    # cascades
    async def delete_for_agent(self, agent_id: str) -> None: ...                 # monitors, alerts
    async def delete_for_runs(self, run_ids: Sequence[str]) -> None: ...         # insights, queues and items
```

```python
# helpers/kmeans.py
def kmeans(vectors: np.ndarray, *, k: int, iterations: int = 20, seed: int = 0) -> np.ndarray:
    """k-means++ initialisation (``np.random.default_rng(seed)``: first centre uniform, then each next centre drawn
    with probability ∝ squared distance to the nearest chosen centre), then ``iterations`` Lloyd steps on cosine
    distance (rows L2-normalised first; an empty cluster keeps its centre); returns labels (``int`` per row)."""
def default_k(n: int) -> int:
    """``max(2, round(sqrt(n / 2)))`` (00 §N), capped at ``n``."""
```

```python
# services/insights.py
MIN_CLUSTER: Final = 3

class InsightsService:
    async def get(self, run_id: str, ident: RequestIdentity) -> EvalInsightsResponse:
        """Route 51: owned run; no row → ``state="none"``, empty lists, ``created_at=None``."""
    async def start(self, run_id: str, ident: RequestIdentity) -> EvalJobAccepted:
        """Route 52 (202): owned, settled; ``put_insight(state="running")``; ``jobs.start("insights", run_id, …)``."""
    async def run(self, run_id: str) -> None:
        """Handler body (OPS-004; finalize also publishes it under D-150):
        1. Failed and errored trials; texts = ``"; ".join(failing reasons) + " " + response[:500]``.
        2. ``embedder.embed(texts)``; fewer than ``2·MIN_CLUSTER`` trials → one cluster when ≥ 3, else all "other".
        3. ``kmeans(k=default_k(n))``; clusters smaller than 3 → ``other``.
        4. Per cluster one ``run_label_judge(…, "insight_label", {"examples": 5 texts})`` → ``name`` and ``plain``;
           a failure → ``name = f"Group {i+1}"``, ``plain = ""``.
        5. ``severity`` (03 §2.10 rule: high when share ≥ 0.3 or a zero-tolerance failure, medium ≥ 0.1, else low);
           ``grader_ids`` = failing grader ids; ``status`` vs the baseline run's clusters: a cluster whose case set
           overlaps a baseline cluster's by Jaccard ≥ 0.5 is ``persisting``, else ``new``; baseline clusters with no
           match are not listed (``fixed`` is shown only by the front from the baseline's view).
        6. ``trials.set_cluster`` per cluster; ``put_insight(state="ready")``; run-log ``insights_ready`` is OPS-010's;
           ``notifier.changed(kind="insights", id=run_id)``. Exception → ``state="failed"`` and re-raise."""
```

Route 51 handler `evals.insights.get(run_id, ident)`; route 52 `evals.insights.start(run_id, ident)` in
`ops_routes.py`, whose `build_ops_router(*, evals)` also holds rows 53–66 (BE-051, BE-052).

**Tests:** kmeans determinism and two obvious blobs separated; `default_k(50) == 5`; insights: `test_small_clusters_go_to_other`,
`test_label_failure_fallback_name`, `test_severity_rule`, `test_persisting_vs_new`, `test_trials_get_cluster_ids`;
ops store CRUD + `reserve_next` concurrency (two reservers get different items).
**Acceptance:** `.venv/bin/python -m pytest tests/evals/helpers/test_kmeans.py tests/evals/services/test_insights.py tests/evals/infra -q`, `make check`.

---

### BE-051 — Monitors and alerts, routes 53–60, `evals.monitor` body (C P2-13; D-009, D-152)

**Depends on:** BE-022, BE-023, BE-050.

**Files:** `evals/services/monitor.py` (≈ 330: `MonitorService`); rows 53–60 in `ops_routes.py`, mounted only when
`monitors_enabled` (D-009); tests `tests/evals/services/test_monitor.py`.

```python
class MonitorService:
    async def list(self, ident: RequestIdentity, *, agent_id: str | None) -> EvalMonitorsResponse: ...          # 53
    async def create(self, body: EvalMonitorBody, ident: RequestIdentity) -> EvalMonitorInfo:
        """54 (201): dataset owned, agent owned, ``registry.validate_all(body.graders)`` when set; ``spec =
        {"graders": …, "scope", "trials", "budget_usd"}``; ``next_at = now + interval_hours``."""
    async def get(self, monitor_id: str, ident: RequestIdentity) -> EvalMonitorInfo: ...                        # 55, 404 evals.monitor_not_found
    async def update(self, monitor_id: str, patch: EvalMonitorPatch, ident: RequestIdentity) -> EvalMonitorInfo:
        """56: a changed ``interval_hours`` sets ``next_at = now + interval``."""
    async def delete(self, monitor_id: str, ident: RequestIdentity) -> None: ...                                 # 57
    async def series(self, monitor_id: str, ident: RequestIdentity, *, grader: str, days: int) -> EvalMonitorSeries:
        """58: ``days`` in {7, 30, 90} (else FastAPI 422 by ``Literal``); settled runs with this ``monitor_id``
        created within ``days``, oldest first; point = ``summary.pass_rate`` (``grader == "pass_rate"``) or that
        metric's ``estimate``; runs without that metric are skipped; ``threshold`` = dataset ``pass_bar`` or the
        grader's threshold."""
    async def alerts(self, monitor_id: str, ident: RequestIdentity) -> EvalAlertsResponse: ...                  # 59
    async def update_alert(self, alert_id: str, patch: EvalAlertPatch, ident: RequestIdentity) -> EvalAlertInfo:
        """60: owned (404 ``evals.alert_not_found``); ``state == "firing"`` → 422 ``evals.alert_state_invalid``;
        sets the state; the monitor's ``alert_state`` = ``firing`` while any of its alerts fires, else the patched
        state."""
    async def schedule(self, monitor: EvalMonitorRow) -> None:
        """Publish ``MONITOR`` with ``EvalJobPayload(job_id="", owner, fairness=fairness_key(owner),
        ref_id=monitor_id)``, ``aggregate_id = monitor_id``, ``idempotency_key = f"{monitor_id}:{next_at.isoformat()}"``,
        ``deliver_at = next_at``, ``priority = EVAL_PRIORITY`` (OPS-004 table). Called on create, on enable, on an
        interval change and after each fire — the monitor reschedules itself; no polling loop exists."""
    async def handle(self, event: TypedOutboxEvent[EvalJobPayload], ctx: HandlerContext) -> None:
        """The ``MONITOR`` entry of ``job_handlers()``: the monitor still exists, is enabled and its ``next_at`` ≤ now
        (else return: a stale scheduled row); ``fire``; ``schedule`` the next one."""
    async def fire(self, monitor_id: str) -> str | None:
        """The ``evals.monitor`` handler body (D-152): ``runs.start_as(EvalRunBody(dataset_id, agent_id, None,
        scope, trials, graders, budget_usd), owner, purpose="monitor", monitor_id=…, check_budgets=True)``; a refusal
        (any ``reader_error``) is logged ``eval_monitor_skipped`` and returns None; sets ``last_run_id`` and
        ``next_at = now + interval``. Returns the run id."""
    async def on_run_settled(self, run: EvalRunRow, settlement: RunSettlement) -> None:
        """Registered with ``RunStats.add_settled_hook``; acts on ``purpose == "monitor"``: previous settled run of the monitor → ``compare_runs``;
        alert when the primary outcome is ``regressed`` or ``a − b > alert_drop`` (``decline = a − b``): add an
        ``EvalAlertRow(state="firing")``, monitor ``alert_state="firing"``, ``notifier.alert(owner,
        EvalAlertEvent(…))``."""
```

**Tests:** `test_routes_absent_when_disabled`, `test_create_validates`, `test_create_schedules_with_idempotency_key`, `test_stale_scheduled_row_ignored`, `test_fire_starts_a_monitor_run`,
`test_alert_on_regression`, `test_alert_on_drop_above_threshold` (0.80 → 0.74 with `alert_drop=0.05`),
`test_no_alert_below_threshold`, `test_cannot_patch_to_firing`, `test_series_points_oldest_first`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_monitor.py -q`, `make check`.

---

### BE-052 — Review queues, routes 61–66 (D-116; 03 §2.13, §3.4)

**Depends on:** BE-038, BE-050.

**Files:** `evals/services/review.py` (≈ 300: `ReviewService`); rows 61–66 in `ops_routes.py`, mounted only when
`review_enabled`; tests `tests/evals/services/test_review.py`.

```python
RESERVATION_S: Final = 600       # 03 §2.13

class ReviewService:
    async def list(self, ident: RequestIdentity) -> EvalReviewQueuesResponse: ...                       # 61
    async def create(self, body: EvalReviewQueueBody, ident: RequestIdentity) -> EvalReviewQueueInfo:
        """62 (201): run owned; ``kind == "pairwise"`` needs ``other_run_id`` (422
        ``evals.review_other_run_required``) owned and of the same dataset (422 ``evals.compare_dataset_mismatch``);
        on a ``single`` queue ``other_run_id`` is ignored (stored as None). Items: one per case (``case_ids`` or every
        case of the run; pairwise: every paired case) in case position order, ``trial_id`` = the case's trial 0 in
        ``run_id``, ``other_trial_id`` = trial 0 in ``other_run_id``, ``swapped = int(sha256(item_id).hexdigest()[:2],
        16) % 2 == 1``; ``total`` = item count."""
    async def get(self, queue_id: str, ident: RequestIdentity) -> EvalReviewQueueInfo:
        """63: owner or assignee (others → 404 ``evals.queue_not_found``); ``mine`` = items decided by the caller."""
    async def delete(self, queue_id: str, ident: RequestIdentity) -> None: ...                          # 64, owner only
    async def next(self, queue_id: str, ident: RequestIdentity) -> EvalReviewItemInfo | None:
        """65: ``reserve_next`` for ``RESERVATION_S``; None → the route answers 204."""
    async def decide(self, queue_id: str, item_id: str, body: EvalReviewDecision, ident: RequestIdentity) -> EvalReviewItemInfo:
        """66. Access (03 §3.4, the same for 63 and 65): the queue's owner and its assignees pass; a caller who owns
        the queue's **run** but is neither → 403 ``evals.review_not_assignee``; anyone else → 404
        ``evals.queue_not_found``; an unknown item → 404 ``evals.item_not_found``. The item reserved by someone else
        (``reserved_until`` in the future) → 409 ``evals.item_reserved``. ``skip`` → ``release`` and return the item
        undecided. Single needs ``rating`` and no ``pick``, pairwise ``pick`` and no ``rating`` (else 422
        ``evals.review_decision_invalid``). Single → a ``human`` score on the trial with ``RatingService.rate``
        semantics; pairwise → a ``pairwise`` score row on the B trial with ``details.winner`` = the pick as given
        (picks are already in the unswapped a/b order, 03 §2.13) and ``rated_by``; then ``decide``."""
```

The route for row 65 returns `evals.review.next_response(queue_id, ident)` from `evals/api/responses.py`
(`Response(status_code=204)` when None, else the JSON of the item), keeping the one-statement rule.

**Tests:** `test_pairwise_needs_other_run`, `test_items_and_swapped_rule`, `test_reservation_blocks_others` (409),
`test_reservation_expires` (after 600 s another reviewer gets it), `test_single_decision_writes_human_score`,
`test_pairwise_pick_is_unswapped`, `test_wrong_decision_shape_422`, `test_stranger_404`, `test_next_204_when_done`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_review.py -q`, `make check`.

---

### BE-053 — Augment: robustness variants, route 25, and run `variants` (C P3-01; D-087; 02 §10.2–§10.3)

**Depends on:** BE-021, BE-022, BE-050 (embedder wiring).

**Files:** `evals/services/augment.py` (≈ 300: `AugmentService`), prompt `evals/prompts/augment.md` (variables
`{"utterance", "kind"}`; returns JSON `{{"utterance": "<the rewritten request>"}}`), route 25; `RunPlanner` step 8
changes; tests `tests/evals/services/test_augment.py`.

```python
class AugmentedUtterance(BaseModel):
    utterance: str

TYPO_RATE: Final = 0.05     # share of words with one swapped adjacent letter (deterministic, no LLM)

def typo_variant(utterance: str, *, seed: int) -> str:
    """``random.Random(seed)``: for each word of ≥ 4 letters, with probability ``TYPO_RATE`` swap two adjacent
    inner letters; at least one word is changed when any word has ≥ 4 letters."""

class AugmentService:
    async def start(self, dataset_id: str, body: EvalAugmentBody, ident: RequestIdentity) -> EvalJobAccepted:
        """Route 25 (202): owned dataset; ``case_ids`` in the dataset (404 ``evals.case_not_found``), [] = every
        active case; ``jobs.start("augment", dataset_id, owner, body dump)``."""
    async def run(self, dataset_id: str, body: EvalAugmentBody, owner: str) -> int:
        """Handler body: per case × kind × ``n_per_case``: ``typo`` → ``typo_variant(seed=hash of case id and
        index)``; other kinds → one ``complete_structured(prompts.render("augment", …), AugmentedUtterance)`` on the
        judge model; near-duplicate rule of 02 §10.2 step 5 (cosine > 0.95 against the dataset's utterances, through
        ``deps.embedder``) skips it; created as ``source="augment"``, ``status="candidate"``, role ``train``,
        ``variant_of = EvalVariantLink(parent_case_id, relation="inv", transform=kind)``, expectations copied (02
        §10.3 step 2), ``generator_model`` = the model used; ``touch_fingerprint``; ``notifier.changed(kind="dataset")``.
        Returns the number created."""
    async def run_variants(self, run_id: str) -> list[str]:
        """``variants`` of a run (03 §2.8): called by ``RunPlanner.plan(run)`` when ``spec.variants`` is non-empty —
        generates the variants of ``spec.case_ids`` as above **without** storing them in the working set: they are
        stored as cases with ``status="archived"`` and ``source="metamorphic"`` (so no later run picks them), and their
        ids are appended to the plan's keys (k = ``spec.trials``). They count in ``summary.generated`` only (D-060).
        Returns the new case ids."""
```

`RunPlanner.plan_request` step 8: the `evals.variants_unavailable` refusal is removed; `RunPlanner.plan(run)` calls
`AugmentService.run_variants(run.run_id)` when `spec.variants` is non-empty and reads the new snapshots through
`CaseSource` by including them in a new dataset version (`VersionService.create(note=f"variants of run {run_id}")`,
whose `cases` include archived variants of this run — `VersionService.create` gains `extra_case_ids`); the run row's
`dataset_version` is updated to that version before prepare continues. Metamorphic metric (02 §10.3 step 5) is added to
the summary as `details` of a breakdown row `by_source` key `"metamorphic"`.

**Tests:** `test_typo_variant_deterministic`, `test_near_duplicates_skipped` (`FakeEmbedder` returning equal vectors),
`test_variants_are_candidates_with_parent_link`, `test_run_variants_join_the_plan` (keys include the variant ids;
they are not in later quick samples), `test_violation_rate_example` (the 02 §10.3 example through `summarize_run`).
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_augment.py -q`, `make check`.

---

### BE-054 — Synthetic goldens from documents, route 26 (C P3-02, P3-03; 02 §10.2)

**Depends on:** BE-030, BE-053. **Files:** `evals/services/synth.py` (≈ 360: `SynthService`, knowledge graph and
goldens in one file; split into `synth_graph.py` when over 400), prompt `evals/prompts/synth_question.md` (variables
`{"passages", "kind"}`, JSON `{{"utterance": "…", "answer": "…", "quote": "…"}}`); route 26; tests `test_synth.py`.

```python
class Golden(BaseModel):
    utterance: str
    answer: str
    quote: str

class SynthService:
    async def start(self, dataset_id: str, body: EvalSynthBody, ident: RequestIdentity) -> EvalJobAccepted:
        """Route 26 (202): owned dataset; each ``fixture_ids`` entry a ``document`` fixture of it (404
        ``evals.fixture_not_found``); ``jobs.start("synth", dataset_id, owner, body dump)``."""
    async def run(self, dataset_id: str, body: EvalSynthBody, owner: str) -> int:
        """1. Documents: the fixtures' text (pre-parsed fixtures as stored; PDFs through ``pdfplumber`` text, lazy).
        2. Passages: paragraphs of ≥ 40 words; ``random.Random(0)`` picks per kind: ``single_hop`` one passage,
           ``multi_hop`` two passages sharing a capitalised word, ``not_found`` one passage and the instruction to ask
           what it does not contain, ``conversation`` → ``SimulateService.case_of`` (BE-055).
        3. ``body.n`` cases split evenly over ``body.kinds`` (remainder to the first kinds); one ``Golden`` call each.
        4. Expectations: ``single_hop``/``multi_hop`` → ``EvalTextExpectation(reference=answer, key_facts=[numbers
           of the answer])`` and ``EvalCitationsExpectation(gold_sources=[file], gold_passages=[quote])``;
           ``not_found`` → ``EvalBehaviourExpectation(expect="not_found")``.
        5. Near-duplicates skipped (02 §10.2 step 5); cases ``source="synth"``, ``candidate``, ``train``,
           ``fixture_ids`` = the source fixtures, ``generator_model``; notify ``dataset``."""
```

**Tests:** `test_kinds_split`, `test_expectations_by_kind`, `test_generated_cases_never_holdout`, `test_unknown_fixture_404`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_synth.py -q`, `make check`.

---

### BE-055 — Conversation simulator (C P3-04)

**Depends on:** BE-054. **Files:** `evals/services/simulate.py` (≈ 200), prompt `evals/prompts/simulate_user.md`
(variables `{"persona", "goal", "transcript"}`, JSON `{{"message": "…", "done": <true|false>}}`); tests `test_simulate.py`.

```python
class SimulatedTurn(BaseModel):
    message: str
    done: bool

class SimulateService:
    async def case_of(self, *, persona: str, goal: str, passages: Sequence[str], max_turns: int = 4) -> EvalCaseBody:
        """A multi-turn case without running the agent: the simulator writes up to ``max_turns`` user messages
        (each call sees the previous ones; stops on ``done``); all but the last become ``input.history``, the last
        is ``input.utterance``; expectation ``EvalTextExpectation(rubric=goal)``; source ``simulate`` is set by the
        caller (``SynthService``) with persona and goal in ``input.metadata`` (keys ``persona``, ``goal``)."""
```

The whole conversation is graded by the existing graders on the final answer with the history replayed by
`TrialRunner` (BE-013), so no new grader is needed. **Tests:** `test_stops_on_done`, `test_history_and_utterance_split`,
`test_max_turns`. **Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_simulate.py -q`, `make check`.

---

### BE-056 — Tool replay (C P3-05)

No 05 code. The tool cassette of C P3-05 is delivered by 08: the gate's fixture/cassette lookup keyed by `(tool,
canonical_json(args))` (SBX-004, D-164, D-165), the generic replay MCP server (SBX-007) and capture (SBX-008, with
05's BE-044). This task is done when those three 08 tasks are done; its acceptance is theirs.

---

### BE-057 — Holdout refresh, route 27 (D-212)

**Depends on:** BE-042, BE-045. **Files:** `evals/services/version_service.py` (+ `refresh_holdout`); route 27; test in
`test_version_service.py`.

```python
    async def refresh_holdout(self, dataset_id: str, body: EvalHoldoutRefreshBody, ident: RequestIdentity) -> EvalDatasetInfo:
        """Owned dataset; every promoted id an active case of the dataset (else 404 ``evals.case_not_found``); one
        transaction through the new ``CaseStore.set_roles(dataset_id, roles: Mapping[str, EvalCaseRole])`` (one
        ``@transactional`` store method updating every listed case) and ``DatasetStore.update_dataset``: every current holdout case → ``dev``; every promoted case →
        ``holdout`` (D-212 — the only role change); ``holdout_generation += 1``; then
        ``create(note="holdout refresh")`` (D-079 c). Look counts restart because looks are counted per generation."""
```

**Tests:** `test_holdout_moves_to_dev_and_promoted_become_holdout`, `test_generation_increments_and_version_created`,
`test_inactive_promoted_case_refused`. **Acceptance:** `.venv/bin/python -m pytest tests/evals/services/test_version_service.py -q`, `make check`.

---

### BE-058 — Wand Propose: reflective edits, Pareto selection, route 78 (F §2(b); D-206, D-208, D-210; 02 §10.5)

**Depends on:** BE-045.

**Files:** `evals/services/wand/propose.py` (≈ 360), `evals/services/wand/risk.py` (≈ 160: risk flags, diff share,
Pareto), prompt `evals/prompts/wand_propose.md` (variables `{"current", "cluster", "digests", "guards", "operators",
"max_share"}`; JSON `{{"operator": "<add_rule|clarify|reorder|add_example|remove_contradiction>", "after_text": "…",
"rationale": "…", "evidence": [{"case_id", "trial_id", "span_ids": […], "quote"}]}}`); route 78; tests
`tests/evals/services/wand/test_propose.py`, `test_risk.py`.

```python
class Candidate(BaseModel):
    operator: EvalEditOperator
    after_text: str
    rationale: str
    evidence: list[EvalEvidence]

def diff_share(base: str, candidate: str) -> float: ...                 # 02 §10.5 step 4 (example: 0.0650)
def pareto(points: Sequence[tuple[str, float, float, int]]) -> list[str]:
    """``(proposal_id, dev_pass_rate ↑, usd_per_case ↓, zero_tolerance_failures ↓)`` → ids of the non-dominated ones,
    ordered by pass rate desc, then cost asc, then input order (02 §10.5 step 1)."""
def risk_flags(*, base_run: RunData, candidate_run: RunData, diff_lines: Sequence[str], candidates_in_session: int,
               same_family: bool, length_growth_flag: float) -> list[EvalRiskFlag]:
    """02 §10.5 step 2, in the order of ``EvalRiskFlag``."""

async def propose(ctx: WandContext, *, cluster: EvalDiagnosedCluster, target: EvalProposalTarget, base_text: str,
                  k: int, completer: JudgeCompleter, budget: Budget, config: EvalsWandConfig) -> list[Candidate]:
    """F §2(b) steps 1–3: minibatch = ``minibatch_failing`` failing train trials of the cluster and
    ``minibatch_passing`` passing train trials of other cases (guards), digests through ``ctx.digest``; ``k``
    reflector calls; a candidate whose ``diff_share > max_diff_share`` or whose operator is not one of the five is
    discarded (D-208); uncited evidence is removed and a candidate with none left is discarded (D-215)."""
```

`WandService.propose(wand_id, body, ident)` (route 78, 202): session owned (404 `evals.wand_session_not_found`);
`state` must be `diagnose` or `select` with a diagnosis (else 409 `evals.wand_state_invalid` with `status = state`);
`spent_usd >= budget_usd` → 409 `evals.wand_budget_exhausted` (`budget`); a `cluster_id` not in the diagnosis → 422
`evals.wand_nothing_to_fix`;
`jobs.start("wand_propose", wand_id, …, body dump)`. Handler `run_propose(wand_id, body)`: target text =
`instruction` → the agent version's instructions; `skill` → the skill's markdown through the skill store
(`POST /v1/skills/{scope}/{name}/versions` is used only by Try, D-214); other target kinds → 422
`evals.wand_state_invalid` before the job; round = `rounds + 1` (≤ `max_rounds`, else stop with
`no_dev_improvement`); write each candidate as a proposal (`assist_type="propose_edit"`, `status="draft"`,
`candidates_tried` = candidates generated in the session so far); then **Try** each automatically (BE-045
`try_proposal`, now allowed for `propose_edit` — the P2 restriction is lifted here); when every quick run settled
(`on_run_settled`), `pareto` over the round's candidates keeps at most `max_proposals` (others `rejected` with
`rejected_reason = "not on the Pareto front"`), sets `risk_flags`, and applies the stopping rules of D-210 (two rounds
whose best dev `ci95.low <= 0` → `stopped`/`no_dev_improvement`; session budget → `session_budget`). The skill-edit Try
writes a skill draft version through a `SkillDrafts` port (`async def draft(scope, name, text, *, owner) -> int`,
implemented in BE-026 over the skills service) and sets `draft_ref = f"skill:{scope}/{name}@{version}"`; its quick run
passes the routing hint `name@version` through `input.metadata["skill"]` of every case (D-214).

**Tests:** `test_diff_share_example` (0.0650), `test_pareto_example` (three candidates, one dominated),
`test_risk_flag_longer_answers_example` (120 → 160 words flagged; 120 → 150 not), `test_touches_safety_keyword`,
`test_candidates_over_max_share_discarded`, `test_uncited_candidate_discarded`, `test_state_and_budget_refusals`,
`test_round_limit_stops`. **Acceptance:** `.venv/bin/python -m pytest tests/evals/services/wand -q`, `make check`.

---

### BE-059 — Wand Find gaps, Align judge, Structural; routes 79–81; `chart_readability` (F §2(c), (d), (f); D-109, D-211)

**Depends on:** BE-039, BE-045, BE-058.

**Files:** `evals/services/wand/gaps.py` (≈ 260), `evals/services/wand/align.py` (≈ 240), `evals/services/wand/structural.py`
(≈ 280), prompts `wand_gaps.md` (`{"tags", "clusters", "tools"}` → JSON list of `{utterance, expected, rationale,
tags}`), `wand_align.md` (`{"template", "disagreements"}` → JSON `{template, rationale}`), `wand_structural.md`
(`{"clusters", "models", "skills", "tool_groups"}` → JSON list of `{kind, ref, rationale}`); `evals/services/graders/visuals.py`
+ `ChartReadabilityGrader` with prompt `chart_readability.md`; routes 79–81; tests
`tests/evals/services/wand/test_gaps.py`, `test_wand_align.py`, `test_structural.py`, and
`tests/evals/services/graders/test_visuals.py::test_chart_readability_judge`.

- **Find gaps** (route 79, 202): dataset owned; `run_id` optional (owned); job `wand_gaps` on a new session
  (`state="propose"`, baseline = the run or the dataset's latest settled run; none → 422 `evals.wand_nothing_to_fix`).
  Handler: coverage = counts of active cases per (first tag, tools expected); one gaps call with the train clusters
  and the agent's tool list; at most `body.n` cases created as `candidate`, role `train`, source `synth`, with a
  `text` expectation from `expected` (D-211), near-duplicates skipped; notify `dataset`. The proposal envelope is one
  proposal per created case (`assist_type="find_gaps"`, target `dataset`, `status="draft"`), so the UI lists them.
- **Align judge** (route 80, 202): judge owned; human labels on the current version ≥ `wand.min_align_labels` (else
  422 `evals.wand_too_few_labels` with `min`, `count`); held-out labels = trials with `int(sha256(trial_id)
  .hexdigest()[:8], 16) % 10 >= 7` (D-109); handler: one align call on the train-label disagreements; κ of the
  current and the proposed template on the held-out labels (re-judging the held-out trials' outputs from their
  bundles with `run_judge`); proposal (`assist_type="align_judge"`, target `grader`, ref judge id, `base_version`,
  `before_text`/`after_text` = templates) and the judge version's `alignment` gains `proposed_template`,
  `proposed_kappa`, `n_heldout` and `would_flip_run_ids` (runs whose primary verdict changes when the held-out
  re-judged values replace the old ones). Apply of an `align_judge` proposal = `JudgeService.update(spec=…)`, a new
  judge version (D-108, D-216).
- **Structural** (route 81, 202): agent, dataset and baseline run owned; job `wand_structural`; handler: one call
  proposing at most `max_proposals` changes among `body.models`/`skills`/`tool_groups`; each becomes a proposal
  (target `model`, `skill` or `tool_group`) whose Try creates an agent draft with that change and a quick run on
  dev cases; the card's frontier is the (dev pass rate, usd_per_case) of baseline and candidates (read from the quick
  runs' summaries); the recommendation sentence uses non-inferiority (F §2(f)).
- **chart_readability** (L3, P3): `run_judge` on the chart artifact JSON (`outputs` = the option text, the rendered
  PNG is not available server-side), built-in template `CHART_TEMPLATE = "## Chart option\n{{outputs}}\n\n## Is it
  readable? Title, axis names, units, legend, at most 12 categories.\n"`; register it in `default_registry()`.

**Tests:** gaps: `test_gaps_are_train_candidates`, `test_gaps_need_a_run`; align: `test_too_few_labels`,
`test_heldout_split_rule`, `test_apply_creates_judge_version`; structural: `test_proposals_per_kind`,
`test_try_creates_model_draft`; `test_chart_readability_judge`.
**Acceptance:** `.venv/bin/python -m pytest tests/evals/services/wand tests/evals/services/graders/test_visuals.py -q`, `make check`.

---

### BE-060 — Wand loop: confirm, apply, unseal, looks; routes 82–85 (F §3–§4; D-202…D-207, D-210, D-213, D-217; 02 §10.4–§10.5)

**Depends on:** BE-045, BE-057, BE-058.

**Files:** `evals/services/wand/loop.py` (≈ 200: the state machine), `evals/services/wand/confirm.py` (≈ 360: confirm,
unseal, looks, apply); routes 82–85; tests `tests/evals/services/wand/test_loop.py`, `test_confirm.py`, `test_apply.py`.

```python
# loop.py — the session state machine (F §4); every write of state goes through advance()
TRANSITIONS: Mapping[EvalWandState, frozenset[EvalWandState]] = {
    "diagnose": frozenset({"propose", "explain", "stopped", "rejected"}),
    "explain": frozenset({"quick_check", "stopped", "rejected"}),
    "propose": frozenset({"quick_check", "stopped", "rejected"}),
    "quick_check": frozenset({"select", "stopped", "rejected"}),
    "select": frozenset({"propose", "confirm", "stopped", "rejected"}),
    "confirm": frozenset({"review", "select", "stopped", "rejected"}),
    "review": frozenset({"apply", "select", "stopped", "rejected"}),
    "apply": frozenset({"monitor", "stopped"}),
    "monitor": frozenset({"stopped"}),
    "stopped": frozenset(),
    "rejected": frozenset({"propose"}),
}
async def advance(store: WandStore, wand_id: str, to: EvalWandState, *, stop_reason: EvalStopReason | None = None) -> None:
    """Refuses a transition not in ``TRANSITIONS`` with 409 ``evals.wand_state_invalid`` (``status`` = current)."""
```

```python
# confirm.py
class WandConfirm:
    async def confirm(self, proposal_id: str, body: EvalConfirmBody, ident: RequestIdentity) -> EvalHoldoutLookInfo:
        """Route 82 (202), 02 §10.4 step 3:
        1. Proposal owned; status ``quick_checked`` (else 409 ``evals.wand_state_invalid``).
        2. Session confirmed count ≥ 2 → 409 ``evals.wand_confirm_limit`` (D-205); session spend ≥ budget → 409
           ``evals.wand_budget_exhausted``.
        3. Baseline: a settled ``wand_confirm`` run of the parent version on the same dataset version with the same
           holdout cases; none → start it first with ``runs.start_as(…, purpose="wand_confirm", case_ids=holdout ids
           read by the service itself — not through WandContext —, trials=3, check_budgets=False)``; it records no look.
        4. Candidate: ``start_as(…agent_version=0 or the skill hint…, purpose="wand_confirm", proposal_id, trials=3)``;
           ``confirm_run_id`` set; ``margin = body.margin`` frozen in the run spec (declared before the run, F §2(f)).
        5. Judge rule D-217: when ``family(wand_model) == family(judge_model)`` (prefix before the first ``/``), the
           confirm runs' judge refs are those frozen at session start and the proposal gets ``same_family_judge``.
        6. ``add_look(EvalHoldoutLookRow(run_id=candidate, proposal_id, wand_id, verdict=None, unseal=False), budget=
           wand.look_budget)``; None → 409 ``evals.wand_look_budget_exhausted`` (``count``) and the candidate run is
           cancelled.
        7. Session ``state="confirm"``. Returns the look (verdict None until settled)."""
    async def on_confirm_settled(self, run: EvalRunRow) -> None:
        """Settled hook for ``wand_confirm`` candidate runs: ``compare_runs(baseline, candidate, margin=…)``; second
        confirm of the session → Holm over the two primary p-values and re-decide both (D-205, correction ``holm``);
        Ladder (D-204, 02 §10.4 step 6) → ``ladder_held``; look ``verdict`` and rounded interval (D-203,
        ``floor(100x + 0.5)/100``); proposal → ``confirmed`` (``improved``/``non_inferior``) or ``rejected`` with
        ``rejected_reason = f"confirm: {outcome}"`` (03 §2.14 transitions); stopping rule (D-210: ``regressed`` or
        ``inconclusive`` → session ``stopped``/``confirm_failed``); else session ``review``."""
    async def apply(self, proposal_id: str, body: EvalApplyBody, ident: RequestIdentity) -> EvalProposalInfo:
        """Route 83, the gate of D-207 / 02 §10.5 step 3 in this order: status ``confirmed`` and verdict ``improved``
        or ``non_inferior`` (else 409 ``evals.wand_not_confirmed``); zero new zero-tolerance failures on holdout and
        no L1/L2 metric ``regressed`` and ``usd_per_case`` not above the dataset's ``cost_latency`` ceiling when one
        exists (else 409 ``evals.wand_safety_gate`` with ``graders`` = the failing metric names joined by ", ");
        ``spot_checked`` False → 422 ``evals.wand_spot_check_required``. Then: instruction/model/tool-group target →
        ``AgentVersionsService.publish`` of the draft through ``update_with_version(…, maker(…, parent_version=base,
        proposal_id=proposal_id))`` (D-213); skill target → publish the skill draft version, and with
        ``canary_percent > 0`` the weighted A/B rollout of the skill store (D-214); ``align_judge`` → new judge version.
        Proposal ``applied``, ``applied_version``, ``decided_by``; session ``apply`` then ``monitor`` (when a monitor
        exists for the agent and dataset) or ``stopped`` with ``stop_reason="applied"``."""
    async def unseal(self, proposal_id: str, ident: RequestIdentity) -> EvalCompareResponse:
        """Route 84: proposal confirmed or rejected after confirm (has ``confirm_run_id``), else 409
        ``evals.wand_state_invalid``; ``add_look(unseal=True)`` (one more look; None → 409
        ``evals.wand_look_budget_exhausted``); returns the full ``compare_runs(baseline, candidate)``; afterwards the
        confirm run is no longer sealed (``RunReads.sealed``)."""
    async def looks(self, dataset_id: str, ident: RequestIdentity) -> EvalHoldoutLooksResponse:
        """Route 85: dataset owned; looks of every generation, newest first, with ``looks_used`` (current generation)
        and ``look_budget``."""
    async def spot_check_trials(self, proposal_id: str, ident: RequestIdentity) -> list[str]:
        """The up to ``wand.spot_check`` fail→pass holdout trial ids the approver views (D-207); returned in
        ``EvalProposalInfo.evidence`` of an unsealed or confirmed proposal for the approver only — never in a wand
        prompt."""
```

Rollback (D-213) is the existing `POST /v1/agents/{agent_id}/versions/{parent_version}/restore` (BE-018).

**Tests (`test_confirm.py`, `test_apply.py`, `test_loop.py`):** `test_look_budget_exhausted` (budget 2 → third confirm
409), `test_confirm_limit_two`, `test_ladder_held_example` (best b 0.72; new 0.73 held; 0.75 reported),
`test_holm_on_second_confirm_example` (p 0.03, 0.04 → 0.06 each; improved → non_inferior),
`test_interval_rounding_example` (−0.0149, 0.0851 → −0.01, 0.09), `test_baseline_confirm_run_costs_no_look`,
`test_same_family_judge_flag`, `test_apply_gate_order` (each refusal key in order), `test_apply_creates_version_with_lineage`
(`parent_version`, `proposal_id` on the new version), `test_unseal_costs_a_look_and_unseals`,
`test_invalid_transition_409`. **Acceptance:** `.venv/bin/python -m pytest tests/evals/services/wand -q`, `make check`.

---

### BE-061 — P3 closing: cascades and job handlers complete

**Depends on:** BE-050…BE-060. **Files:** `evals_service.py` (`agent_deleted` gains `ops.delete_for_agent`,
`wand.delete_for_agent`; `DatasetService.delete_owned` gains `wand.delete_looks_for_dataset` and
`ops.delete_for_runs`); `job_handlers()` complete. **Tests:** `tests/evals/services/test_evals_service.py::
test_full_cascade` (an agent with a dataset, runs, insights, a monitor with an alert, a review queue, a wand session
with proposals and looks → everything gone, D-093), `test_job_handlers_cover_every_built_job` (keys = the 15 event
types of `evals/models/jobs.py` other than `PREPARE`, `SHARD`, `FINALIZE`, minus `SWEEP` which OPS-015 adds).
**Acceptance:** `.venv/bin/python -m pytest tests/evals -q`, `make check`.

---

## 4. LATER — developer mode (not built; D-006, D-260)

These tasks are specified so the seams stay open; none is built in P1–P3, and no code, flag or stub for them is
merged before LATER (D-010).

### BE-070 — Repo-agent run target (C L-01; D-261)

`EvalRunBody` gains `target: EvalRunTarget | None = None` (`EvalRunTarget(kind: Literal["user_agent", "repo_agent"],
agent_dir: str = "", overlays: list[str] = [])`, a new wire model added to 03 at that time); `AgentVersions` gains a
second implementation `RepoAgentVersions.resolve(agent_dir, overlays) -> ResolvedAgent` whose fingerprint is
`fingerprint([sha256 of agent.yaml, of each overlay, of every prompt/skill file under the dir in sorted path order])`;
`eval_runs.target` stores `{"kind": "repo_agent", "agent_dir", "overlays", "fingerprint"}`; SBX-003 builds the sandbox
from `agent_dir` instead of the snapshot. Tests: `tests/evals/services/test_repo_target.py` (fingerprint stable across
runs, changes when a prompt file changes).

### BE-071 — pytest plugin (C L-02)

`src/adk_agentic_toolkit/evals/services/pytest_plugin.py` (entry point `pytest11 = {adk_evals =
"adk_agentic_toolkit.evals.services.pytest_plugin"}` in `pyproject.toml`): fixture `eval_agent(request)` building the
agent of `--eval-agent-dir`; `assert_eval(dataset_path, *, min_pass: float, graders: list[EvalGraderSpec] | None = None,
trials: int = 1)` runs the legacy `EvalRunner` (or, with graders, `TrialRunner` + `grade_all` per case) and raises
`AssertionError(eval_markdown(report))` when the Wilson lower bound of the pass rate is below `min_pass`. Tests:
`tests/evals/services/test_pytest_plugin.py` using `pytester`.

### BE-072 — CLI `--gate=paired` (C L-03)

`adk-toolkit eval … --gate paired --baseline report.json --alpha 0.05 --margin 0.02`: pairs the two `EvalReport`s'
results by utterance, builds two in-memory `RunData` (BE-023) and calls `compare_runs`; exit 1 only when the primary
outcome is `regressed`; prints the outcome sentence and the MDE. Tests: `tests/agent_bootstrap/cli/test_eval_gate.py`
(a regressed pair exits 1; an inconclusive one exits 0 and prints the MDE).

### BE-073 — Repo agents in the UI (C L-04)

`GET /v1/evals/repo-agents` (operation id `evals.repo_agents.list`, added to 03 at that time) listing the agent
directories of `evals.repo_agents_dirs` (a new config key at that time) behind `evals.repo_agents_enabled` (default
false); runs use BE-070's target.

### BE-074 — CI recipe (C L-05)

A docs page `guides/evals-ci.md` describing the workflow of OPS-018 (08) with `--gate paired`. No code.

---

## 5. Traceability

### 5.1 Endpoints (03 §5) → task

| # | operation_id | Task | Phase |
|---|---|---|---|
| 1 | `evals.datasets.list` | BE-027 (service BE-021) | P1 |
| 2 | `evals.datasets.create` | BE-027 (BE-021) | P1 |
| 3 | `evals.datasets.get` | BE-027 (BE-021) | P1 |
| 4 | `evals.datasets.update` | BE-027 (BE-021) | P1 |
| 5 | `evals.datasets.delete` | BE-027 (BE-021) | P1 |
| 6 | `evals.datasets.versions` | BE-027 (BE-021) | P1 |
| 7 | `evals.datasets.tag` | BE-042 | P2 |
| 8 | `evals.datasets.version_cases` | BE-042 | P2 |
| 9 | `evals.cases.list` | BE-027 (BE-021) | P1 |
| 10 | `evals.cases.add` | BE-027 (BE-021) | P1 |
| 11 | `evals.cases.bulk` | BE-042 | P2 |
| 12 | `evals.cases.update` | BE-027 (BE-021) | P1 |
| 13 | `evals.cases.delete` | BE-027 (BE-021) | P1 |
| 14 | `evals.datasets.quick` | BE-042 | P2 |
| 15 | `evals.imports.preview` | BE-024 | P1 |
| 16 | `evals.imports.commit` | BE-024 | P1 |
| 17 | `evals.cases.from_feedback` | BE-041 | P2 |
| 18 | `evals.cases.from_sessions` | BE-041 | P2 |
| 19 | `evals.fixtures.list` | BE-030 | P2 |
| 20 | `evals.fixtures.add` | BE-030 | P2 |
| 21 | `evals.fixtures.delete` | BE-030 | P2 |
| 22 | `evals.fixtures.content` | BE-030 | P2 |
| 23 | `evals.fixtures.capture` | BE-044 | P2 |
| 24 | `evals.graders.suggest` | BE-025 | P1 |
| 25 | `evals.datasets.augment` | BE-053 | P3 |
| 26 | `evals.datasets.synth` | BE-054 | P3 |
| 27 | `evals.datasets.refresh_holdout` | BE-057 | P3 |
| 28 | `evals.graders.catalog` | BE-025 | P1 |
| 29 | `evals.judges.list` | BE-038 | P2 |
| 30 | `evals.judges.create` | BE-038 | P2 |
| 31 | `evals.judges.get` | BE-038 | P2 |
| 32 | `evals.judges.update` | BE-038 | P2 |
| 33 | `evals.judges.delete` | BE-038 | P2 |
| 34 | `evals.judges.align` | BE-039 | P2 |
| 35 | `evals.runs.estimate` | BE-027 (BE-022) | P1 |
| 36 | `evals.runs.start` | BE-027 (BE-022) | P1 |
| 37 | `evals.runs.list` | BE-027 (BE-022) | P1 |
| 38 | `evals.runs.get` | BE-027 (BE-022) | P1 |
| 39 | `evals.runs.cancel` | BE-027 (BE-022) | P1 |
| 40 | `evals.runs.log` | BE-043 | P2 |
| 41 | `evals.runs.export` | BE-043 (lines: OPS-014) | P2 |
| 42 | `evals.runs.events` | BE-027 (BE-022) | P1 |
| 43 | `evals.trials.list` | BE-027 (BE-022) | P1 |
| 44 | `evals.trials.get` | BE-027 (BE-022) | P1 |
| 45 | `evals.trials.turns` | BE-027 (BE-022) | P1 |
| 46 | `evals.trials.bundle` | BE-027 (BE-022) | P1 |
| 47 | `evals.trials.artifact` | BE-043 | P2 |
| 48 | `evals.trials.rate` | BE-038 | P2 |
| 49 | `evals.runs.compare` | BE-027 (BE-023) | P1 |
| 50 | `evals.runs.pairwise` | BE-040 | P2 |
| 51 | `evals.insights.get` | BE-050 | P3 |
| 52 | `evals.insights.start` | BE-050 | P3 |
| 53 | `evals.monitors.list` | BE-051 | P3 |
| 54 | `evals.monitors.create` | BE-051 | P3 |
| 55 | `evals.monitors.get` | BE-051 | P3 |
| 56 | `evals.monitors.update` | BE-051 | P3 |
| 57 | `evals.monitors.delete` | BE-051 | P3 |
| 58 | `evals.monitors.series` | BE-051 | P3 |
| 59 | `evals.monitors.alerts` | BE-051 | P3 |
| 60 | `evals.alerts.update` | BE-051 | P3 |
| 61 | `evals.review.list` | BE-052 | P3 |
| 62 | `evals.review.create` | BE-052 | P3 |
| 63 | `evals.review.get` | BE-052 | P3 |
| 64 | `evals.review.delete` | BE-052 | P3 |
| 65 | `evals.review.next` | BE-052 | P3 |
| 66 | `evals.review.decide` | BE-052 | P3 |
| 71 | `evals.wand.diagnose` | BE-045 | P2 |
| 72 | `evals.wand.explain` | BE-045 | P2 |
| 73 | `evals.wand.sessions` | BE-045 | P2 |
| 74 | `evals.wand.session` | BE-045 | P2 |
| 75 | `evals.wand.proposal` | BE-045 | P2 |
| 76 | `evals.wand.try` | BE-045 | P2 |
| 77 | `evals.wand.reject` | BE-045 | P2 |
| 78 | `evals.wand.propose` | BE-058 | P3 |
| 79 | `evals.wand.gaps` | BE-059 | P3 |
| 80 | `evals.wand.align` | BE-059 | P3 |
| 81 | `evals.wand.structural` | BE-059 | P3 |
| 82 | `evals.wand.confirm` | BE-060 | P3 |
| 83 | `evals.wand.apply` | BE-060 | P3 |
| 84 | `evals.wand.unseal` | BE-060 | P3 |
| 85 | `evals.wand.looks` | BE-060 | P3 |
| 90 | `agents.versions.list` | BE-018 | P1 |
| 91 | `agents.versions.draft` | BE-018 | P1 |
| 92 | `agents.versions.discard_draft` | BE-018 | P2 (built with P1's BE-018; 03 tags it P2 for the front) |
| 93 | `agents.versions.publish` | BE-018 | P2 (same note) |
| 94 | `agents.versions.get` | BE-018 | P1 |
| 95 | `agents.versions.restore` | BE-018 | P1 |

Rows 67–70 and 86–89 are reserved (03 §5). 87 endpoints, each in exactly one task.

Note on rows 92–93: D-010 forbids merging server code ahead of its phase. BE-018 therefore lands rows 92 and 93 in a
**separate P2 change** (BE-018b: the two handlers and `discard_draft`/`publish` service methods with their tests
`test_publish_turns_the_draft_into_the_next_version`, `test_discard_draft`); everything else of BE-018 is P1.

### 5.2 Tables (04 §1) → task

| Table | Schema task | Store / code task |
|---|---|---|
| `user_agents` (ALTER `current_version`) | BE-004 | BE-018 |
| `user_agent_versions` | BE-004 | BE-018 |
| `eval_datasets` | BE-004 | BE-020 (`DatabaseDatasetStore`), BE-021 |
| `eval_dataset_versions` | BE-004 | BE-020, BE-021, BE-042, BE-057 |
| `eval_cases` | BE-004 | BE-020 (`DatabaseCaseStore`), BE-021, BE-024, BE-041, BE-042 |
| `eval_fixtures` | BE-004 | BE-020 (`DatabaseCaseStore` as `FixtureStore`), BE-030 |
| `eval_judges` | BE-004 | BE-020 (`DatabaseJudgeStore`), BE-038 |
| `eval_judge_versions` | BE-004 | BE-020, BE-038, BE-039, BE-059 |
| `eval_runs` | BE-004 | BE-020 (`DatabaseRunStore`), BE-022; counters by OPS-005 |
| `eval_trials` | BE-004 | BE-020 (`DatabaseTrialStore`), BE-022 reads; writes by OPS-005/OPS-007 |
| `eval_scores` | BE-004 | BE-020, BE-038 (human), BE-040 (pairwise), BE-052 |
| `eval_run_events` | BE-004 | BE-020 (reads), BE-043; writes by OPS-010 |
| `eval_insights` | BE-004 | BE-050 (`DatabaseOpsStore`) |
| `eval_monitors` | BE-004 | BE-050 (store), BE-051 |
| `eval_alerts` | BE-004 | BE-050 (store), BE-051 |
| `eval_review_queues` | BE-004 | BE-050 (store), BE-052 |
| `eval_review_items` | BE-004 | BE-050 (store), BE-052 |
| `eval_wand_sessions` | BE-004 | BE-045 (`DatabaseWandStore`), BE-058…BE-060 |
| `eval_proposals` | BE-004 | BE-045, BE-058…BE-060 |
| `eval_holdout_looks` | BE-004 | BE-045 (`add_look`), BE-060 |

### 5.3 Graders (03 §2.7.1) → task

| grader_id | Task | | grader_id | Task |
|---|---|---|---|---|
| `classification`, `multi_label`, `field_match`, `numeric` | BE-015 | | `chart_valid`, `chart`, `diagram_valid`, `diagram` | BE-033 |
| `text_facts` | BE-015 | | `chart_readability` | BE-059 |
| `judge` | BE-017 | | `spreadsheet_valid`, `spreadsheet` | BE-034 |
| `trajectory`, `intents`, `plan_shape` | BE-016 | | `document_valid`, `sections`, `required_facts`, `section_judge` | BE-031 |
| `behaviour`, `cost_latency` | BE-016 | | `safety` | BE-035 |
| `citations`, `retrieval` | BE-032 | | `extraction` | BE-036 |
| `pairwise` | BE-040 | | `contract_template`, `contract_faithfulness`, `contract_consistency`, `clause_judge` | BE-037 |
| `human` | BE-038 | | legacy (`tools` … `sub_agent_answer`) | BE-014 |

### 5.4 Source tasks → BE tasks

| Source id (00 D-003…D-006) | BE task(s) |
|---|---|
| C P1-01 | BE-001 |
| C P1-02 | BE-007 |
| C P1-03 | BE-006, BE-009 (and BE-008, BE-010 for the 02 helper modules) |
| C P1-04 | BE-011, BE-012 |
| C P1-05 | BE-013, BE-014 |
| C P1-06 | BE-013 (`CallTrace`) |
| C P1-07 | BE-015 |
| C P1-08 | BE-016 |
| C P1-09 | BE-017 |
| C P1-10 | BE-018 |
| C P1-11 | BE-004 |
| C P1-12 | BE-019 |
| C P1-13 | BE-020 |
| C P1-14 | BE-022 (orchestration; pipeline = OPS-004…OPS-009) |
| C P1-15 | OPS-004 (08) |
| C P1-16 | BE-026 (+ OPS-010/OPS-012 for progress and bundles) |
| C P1-17 | BE-021, BE-022, BE-023 |
| C P1-18 | BE-026, BE-027 |
| C P1-19 | BE-024 |
| C P1-20 | BE-025 |
| C P1-21 | BE-002, BE-029 |
| CLI additions (D-262) | BE-028 |
| C P2-14 | BE-030 |
| C P2-01 … P2-11 | BE-031, BE-032, BE-033, BE-034, BE-035, BE-038, BE-038, BE-039, BE-040, BE-041, BE-042 |
| I-1, I-2 | BE-036, BE-024 (import of boxes), BE-030 (page sizes) |
| I-4 (chart golden capture) | no new backend: a playground run (D-230) and `PATCH …/cases/{id}` with the corrected chart expectation |
| I-5 | BE-037 |
| I-6 | BE-016 (`intents`) |
| I-7 (checklist builder) | front only (06); stored as contract/document expectations through route 12 |
| E-8 (route) | BE-043 |
| Wand Diagnose, Explain, Try (ablation), Reject | BE-045 |
| C P2-12 | BE-050 |
| C P2-13 | BE-051 |
| C P3-01 | BE-053 |
| C P3-02, P3-03 | BE-054 |
| C P3-04 | BE-055 |
| C P3-05 | BE-056 (delivered by SBX-004/007/008) |
| I-3 | no backend task (route 12) |
| Review queues | BE-052 |
| Holdout refresh | BE-057 |
| Wand Propose / Gaps / Align / Structural / Confirm / Apply / Unseal | BE-058, BE-059, BE-060 |
| C L-01 … L-05 | BE-070 … BE-074 |
