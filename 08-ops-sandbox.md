# 08 — Ops and sandbox: sharded pipeline, traffic isolation, sandbox, logs, bundles, retention

This file is the task list for everything that makes an evaluation **run**: the three-stage outbox pipeline, the
eval traffic lane, the sealed sandbox the agent runs in, the run log, structured logs, metrics, traces, trace bundles,
digests, the JSONL export, retention, the dedicated eval worker and (LATER) the CI job. Feature code (datasets, cases,
graders, statistics, the HTTP routes, `EvalsService`) is in `05-backend-tasks.md`; this file only names the pieces of
05 it calls (§0.4) and never re-specifies them.

Precedence: `00-decisions.md` (rules `D-nnn`) › `03-data-contract.md` › `04-db-schema.md` › this file › the appendix.

Task ids: `OPS-nnn` (pipeline, isolation, observability, retention, deployment) and `SBX-nnn` (sandbox). Phases follow
D-003…D-006. Order of work: §1 (P1) top to bottom, then §2 (P2), then §3 (LATER, not built).

---

## 0. Conventions for every task

### 0.1 Paths and names

- "Repo" = `/Users/redaboumahdi/Desktop/adk-ai-toolkit-main`. "Pkg" = `src/adk_agentic_toolkit/`. Every path below is
  relative to the repo root unless it starts with `Pkg/`.
- Every new Python module starts with a one-line module docstring, then `from __future__ import annotations`.
- Gates (README rule 4): ≤ 400 lines per Python file, ≤ 60 lines per function, ≤ 300 lines per class; `tach check
  --exact`; `scripts/check_layout.py`. Each task gives a **line budget**; stay under it.
- Layout facts confirmed in the repo (`scripts/check_layout.py`):
  - an ability may only hold the folders `config models services api tools agents prompts infra helpers`
    (`FOLDERS`, line 74), so a folder named `evals/sandbox/` at the ability root is refused;
  - modules importing `sqlalchemy`, `sqlmodel`, `litellm`, `httpx`, `boto3` (`DRIVERS`) are allowed only in `infra/`
    and `models/db*`;
  - `services/` must not import the ability's own `infra/`.
- **Path resolution of D-161 and D-168 (binding here):** because of the first fact, `sandbox.yaml` ships at
  `Pkg/evals/services/sandbox/sandbox.yaml` and the replay MCP server at `Pkg/evals/services/sandbox/replay_mcp.py`
  (same file names and content as D-161/D-168, one folder deeper). Nothing else of those rules changes.
- Because `evals` must not import `agent_bootstrap` (tach layers: `evals` is `application`, `agent_bootstrap` is the
  composition root), every piece that builds an `Agent`, opens the app's stores or registers outbox handlers on the
  app's outbox lives in `Pkg/agent_bootstrap/factory/…` and is handed to `evals` code as a callable or a port.

### 0.2 Commands

- Python: `.venv/bin/python`, tests: `.venv/bin/pytest -q <path>`.
- Full gate: `make check` (lint, tach, docs-check, size-check, pyright, pytest).
- Every task's **Acceptance** block lists the exact commands; a task is done when all exit 0.

### 0.3 Shared constants (one module, written first in OPS-004)

`Pkg/evals/models/jobs.py` holds every constant this file uses. Values come from D-131, D-142 and §N of 00:

```python
#: Outbox event types (D-029).
PREPARE = "evals.prepare"
SHARD = "evals.shard"
FINALIZE = "evals.finalize"
INSIGHTS = "evals.insights"
ALIGN = "evals.align"
PAIRWISE = "evals.pairwise"
SYNTH = "evals.synth"
AUGMENT = "evals.augment"
CAPTURE = "evals.capture"
MONITOR = "evals.monitor"
SWEEP = "evals.sweep"
WAND_DIAGNOSE = "evals.wand.diagnose"
WAND_EXPLAIN = "evals.wand.explain"
WAND_PROPOSE = "evals.wand.propose"
WAND_GAPS = "evals.wand.gaps"
WAND_ALIGN = "evals.wand.align"
WAND_STRUCTURAL = "evals.wand.structural"
WAND_CONFIRM = "evals.wand.confirm"
EVENT_TYPES: tuple[str, ...] = (
    PREPARE, SHARD, FINALIZE, INSIGHTS, ALIGN, PAIRWISE, SYNTH, AUGMENT, CAPTURE, MONITOR, SWEEP,
    WAND_DIAGNOSE, WAND_EXPLAIN, WAND_PROPOSE, WAND_GAPS, WAND_ALIGN, WAND_STRUCTURAL, WAND_CONFIRM,
)
#: Every evals row is published with this priority (D-131).
EVAL_PRIORITY = -10
#: Prefix of every evals fairness key: f"eval:{owner}" (D-131).
FAIRNESS_PREFIX = "eval:"
#: Seconds a paused shard/finalize waits before trying again (D-142).
PAUSED_REQUEUE_S = 60
#: Seconds the cancel path waits before finalize settles a cancelled run with claimed events (OPS-008).
CANCEL_FINALIZE_DELAY_S = 10
#: Seconds between two daily sweeps (OPS-015).
SWEEP_INTERVAL_S = 86400


def fairness_key(owner: str) -> str:
    """The fair-share bucket of every evals row of *owner* (D-131)."""
    return f"{FAIRNESS_PREFIX}{owner}"
```

### 0.4 Pieces of `05-backend-tasks.md` this file calls

This file never re-specifies them; it calls them with exactly these names. If 05 is implemented first, keep its
names; the signatures below are the contract both files implement.

| Name | Where (05) | Used here for |
|---|---|---|
| `EvalsConfig`, `EvalsWandConfig` | `Pkg/evals/config/config.py` | every `evals.*` key of 00 §N, including `evals.sandbox: bool = False` |
| `EvalRunRow`, `EvalTrialRow`, `EvalScoreRow`, `EvalRunEventRow`, every table | `Pkg/evals/models/db/` (04) | SQL in `evals/infra/` only |
| `EvalsService.start_run(body, ident)` | `Pkg/evals/services/evals_service.py` | inserts the run row (`status="queued"`) and calls `RunPipeline.publish_prepare` (OPS-006) in the same transaction |
| `EvalsService.cancel_run(run_id, ident)` | same | owner check, then `RunPipeline.cancel(run_id, user_id=ident.user_id)` (OPS-008) |
| `EvalsService.agent_deleted(agent_id)` | same | calls `RetentionService.delete_runs(run_ids)` (OPS-015) for the bundle and artifact keys |
| `TrialRunner` + `grade_all` | `Pkg/evals/services/trial_runner.py`, `…/graders/` | wrapped by the `TrialWork` port (OPS-007 §"port") |
| `RunStats.summarize(run_id) -> RunSettlement` | `Pkg/evals/services/run_stats.py` | finalize (OPS-008) |
| `messages.en.yaml` / `messages.fr.yaml` | `Pkg/evals/` | the 20 `evals.log.<code>` keys of 03 §8 (written by OPS-010) |

`RunSettlement` (written by 05, read here) is a frozen dataclass:

```python
@dataclass(frozen=True)
class RunSettlement:
    summary: JsonObject          # EvalRunSummaryInfo dump, snake_case
    passed: int                  # trials with outcome "passed"
    total: int                   # trials written
    pass_rate: float | None      # headline (D-060), None when no trial
    banner: str | None           # EvalRunBanner
    verdict: str | None          # EvalVerdictOutcome vs baseline, None without one
```

### 0.5 Task index

| Phase | Tasks |
|---|---|
| P1 | OPS-001 traffic class and context stamps · OPS-002 eval throttle, breakers, failover · OPS-003 metrics and log events · OPS-004 job constants, payloads, registrations · OPS-005 run ledger (atomic SQL) · OPS-006 prepare · OPS-007 shard · OPS-008 finalize, cancel, dead letters · OPS-009 budgets and kill switches · OPS-010 run log writer and progress publisher · OPS-011 `evalRun` key, exclusions, Phoenix `-evals` · OPS-012 trace bundle writer and full capture · SBX-001 `@tool(effects=)` · SBX-002 `sandbox.yaml` and fixture formats · SBX-003 `SandboxFactory` · SBX-004 `SandboxGate` and `FakeClient` · SBX-005 copilot fixture-backed providers · SBX-006 hermeticity test |
| P2 | OPS-013 digests and redaction · OPS-014 JSONL export and `adk-toolkit eval bundle` · OPS-015 retention sweep and cascades · OPS-016 docs/dashboards.md and filebeat mapping · OPS-017 dedicated eval worker, event-type filters, drain, readiness probe, deployment contract · SBX-007 replay MCP server and MCP gating · SBX-008 capture mode |
| LATER | OPS-018 CI eval workflow (not built) |

Phase notes: D-006 moves the dedicated worker (E-12) into P2 as S-6, so OPS-017 is P2, not LATER; only the CI job
(E-13) is LATER. The run-log **writer** (OPS-010) is P1 because prepare, shard and finalize write it from their first
version (D-190); the run-log **route and tab** (E-8) are P2 and live in 05/06. The registrations of jobs whose
handlers are P2/P3 (insights, align, …) are written in OPS-004 but only registered when 05 builds their handler
(D-010: nothing is registered for an unbuilt job).

---
## 1. Phase P1

### OPS-001 — Traffic class context variable and eval context stamps (E-2 part 1, E-5)

**Goal.** One context variable says whether the running code is production or evaluation traffic (D-180), and every
log line and span of a trial carries the eval correlation stamps (D-193).

**Depends on.** Nothing.

**Files.**

1. NEW `Pkg/common/traffic.py` (budget 70 lines):

```python
"""Which lane the running code's model traffic is in: production or evaluation (D-180)."""

from __future__ import annotations

import contextlib
from collections.abc import Generator
from contextvars import ContextVar
from typing import Literal

TrafficClass = Literal["prod", "eval"]

#: The lane of the model calls made in this context; tasks inherit it when created.
traffic_class: ContextVar[TrafficClass] = ContextVar("traffic_class", default="prod")


def current_traffic_class() -> TrafficClass:
    """The lane of the running code: ``"eval"`` inside :func:`eval_traffic`, else ``"prod"``."""
    return traffic_class.get()


@contextlib.contextmanager
def eval_traffic() -> Generator[None]:
    """Model calls made inside run in the evaluation lane (own throttle, own breakers, no failover by default)."""
    token = traffic_class.set("eval")
    try:
        yield
    finally:
        traffic_class.reset(token)


__all__ = ["TrafficClass", "current_traffic_class", "eval_traffic", "traffic_class"]
```

2. CHANGED `Pkg/infrastructure/observability/fields.py`: append six names to `BASE_FIELDS`, after `"llm_total_tokens"`,
   in this order: `"eval_run_id"`, `"eval_case_id"`, `"eval_trial"`, `"agent_id"`, `"agent_version"`,
   `"traffic_class"`. Nothing else changes (the filter defaults them to `""`, `filebeat_format()` renders them).

3. CHANGED `Pkg/infrastructure/observability/spans.py`: `STAMPED` becomes
   `("correlation_id", "turn_id", "thread_id", "task", "skill", "plan_id", "phase", "operation_name", "llm_call_type",
   "eval_run_id", "eval_case_id", "eval_trial", "agent_id", "agent_version", "traffic_class")`.
   `ContextStamp.on_start` already stamps every bound key in `STAMPED` as `toolkit.<key>`; no other change.

4. NEW `Pkg/evals/helpers/stamps.py` (budget 60 lines):

```python
"""The structlog context of an eval stage and of one trial (D-193): what every log line and span then carries."""

from __future__ import annotations

import contextlib
from collections.abc import Generator

import structlog


@contextlib.contextmanager
def run_stamps(*, run_id: str, agent_id: str, agent_version: int, stage: str) -> Generator[None]:
    """Bind the run's stamps for prepare/finalize: correlation_id = run_id, operation_name = "evals.<stage>"."""
    with structlog.contextvars.bound_contextvars(
        correlation_id=run_id, operation_name=f"evals.{stage}", eval_run_id=run_id,
        agent_id=agent_id, agent_version=str(agent_version), traffic_class="eval",
    ):
        yield


@contextlib.contextmanager
def trial_stamps(*, run_id: str, case_id: str, trial_index: int, agent_id: str, agent_version: int) -> Generator[None]:
    """Bind one trial's stamps: correlation_id = f"{run_id}:{case_id}:{trial_index}" (D-193)."""
    with structlog.contextvars.bound_contextvars(
        correlation_id=f"{run_id}:{case_id}:{trial_index}", operation_name="evals.shard", eval_run_id=run_id,
        eval_case_id=case_id, eval_trial=str(trial_index), agent_id=agent_id, agent_version=str(agent_version),
        traffic_class="eval",
    ):
        yield
```

   `structlog.contextvars.bound_contextvars` exists in structlog ≥ 21.1 (the repo already uses
   `bind_contextvars` in `outbox/services/dispatcher.py`). Stamps are bound as strings so `BaseFieldsFilter` renders
   them unchanged.

**Reused.** `Pkg/infrastructure/observability/spans.py:ContextStamp`, `fields.py:BASE_FIELDS`,
`outbox/services/dispatcher.py:OutboxDispatcher._run` (binds `operation_name=outbox.<type>`; the eval stamps
override it inside the handler).

**Tests.**

- NEW `tests/common/test_traffic.py`:
  - `test_default_is_prod`: `current_traffic_class() == "prod"`.
  - `test_eval_traffic_sets_and_resets`: inside `with eval_traffic():` it is `"eval"`; after, `"prod"`.
  - `test_task_inherits_class`: inside `eval_traffic()`, `await asyncio.create_task(probe())` where `probe` returns
    `current_traffic_class()` → `"eval"`.
- NEW `tests/evals/helpers/test_stamps.py`:
  - `test_trial_stamps_bind_correlation`: inside `trial_stamps(run_id="r"*32, case_id="c"*32, trial_index=2,
    agent_id="a", agent_version=3)`, `structlog.contextvars.get_contextvars()` has `correlation_id ==
    "r"*32 + ":" + "c"*32 + ":2"`, `eval_trial == "2"`, `agent_version == "3"`, `traffic_class == "eval"`; after the
    block none of these keys is bound.
  - `test_run_stamps_operation_name`: `operation_name == "evals.prepare"` for `stage="prepare"`.
- CHANGED `tests/infrastructure/observability/test_fields.py` (or the file that asserts `BASE_FIELDS`; find it with
  `grep -rln "BASE_FIELDS" tests`): add `test_eval_fields_are_base_fields`: each of the six names is in
  `BASE_FIELDS` and `filebeat_format()` contains `eval_run_id=%(eval_run_id)s`.

**Acceptance.**

```
.venv/bin/pytest -q tests/common/test_traffic.py tests/evals/helpers/test_stamps.py
.venv/bin/pytest -q $(grep -rln "BASE_FIELDS\|STAMPED" tests)
```

**Done when.** [ ] `common/traffic.py` exists with the four exported names · [ ] six base fields appended ·
[ ] `STAMPED` extended · [ ] `evals/helpers/stamps.py` with two context managers · [ ] tests green.

---

### OPS-002 — Eval throttle, eval breakers, failover off, substitution detection (E-2)

**Goal.** Eval model calls queue on their own per-pod throttle keyed by `("eval", model)` with
`evals.model_parallel` (4) and `evals.model_rpm` (60) (D-181); eval failures open only eval breakers keyed by
`(traffic_class, model)` (D-180); failover is off in evals unless `evals.allow_failover` (D-182).

**Depends on.** OPS-001.

**Design (binding).**

- The eval lane is enforced in **one** place for chat and one-shot calls alike: the toolkit's LiteLlm subclass in
  `Pkg/adk_utils/models.py`, method `_one_call` (every model call of a turn, a sub-agent and a `OneShotCompleter`
  passes there — confirmed: `OneShotCompleter` builds its model with `_one_shot_model`, the same class).
- `GatewayLiteLlmClient.acompletion` (`Pkg/adk_utils/gateway.py`) holds the gateway's `GatewayThrottle` only in the
  `prod` lane; in the `eval` lane it skips it (the eval throttle in `_one_call` already holds a slot). This is the
  "gateway throttle keyed by traffic class": key `("prod", *)` → the gateway's one shared `GatewayThrottle`
  (unchanged production behaviour), key `("eval", model)` → `EvalThrottle`.
- The `EvalThrottle` registry is **process-global** (one per pod), because each sandbox instance has its own
  `ModelGateway` and its own `ModelFailover` and a per-instance limit would multiply with `shard_concurrency`.
- Failover off: the sandbox run overlay (SBX-003) writes `fallback_models: []` when `evals.allow_failover` is false.
  With no chain, `ModelFailover.select` always returns the natural model and `build_model_callbacks` never tries
  another model (confirmed in `agent_bootstrap/runtime/failover_callback_adk.py`: `chain = [m for m in
  fallback_models if m != natural_model]`). No code path change is needed for "off".
- Substitution detection (when `allow_failover` is true): after the trial, `actual_model` is computed from the
  trial's `Meter` (`adk_utils/meter.py:Meter.by_model`) by `actual_model_of` below.

**Files.**

1. NEW `Pkg/adk_utils/eval_throttle.py` (budget 110 lines):

```python
"""The evaluation lane's per-pod model throttle (D-180, D-181): parallel calls and calls per minute, per model."""

from __future__ import annotations

import asyncio
import time
from collections import deque

from adk_agentic_toolkit.common.traffic import current_traffic_class


class EvalThrottle:
    """``parallel`` calls in flight and ``rpm`` call starts per rolling 60 s, for one model, in the eval lane."""

    def __init__(self, parallel: int, rpm: int) -> None:
        self._gate = asyncio.Semaphore(max(parallel, 1))
        self._rpm = max(rpm, 1)
        self._started: deque[float] = deque()
        self._lock = asyncio.Lock()

    async def acquire(self) -> None:
        """Take a slot: wait for a free parallel slot, then for room in the minute window."""
        await self._gate.acquire()
        try:
            await self._wait_for_minute()
        except BaseException:
            self._gate.release()
            raise

    def release(self) -> None:
        self._gate.release()

    async def _wait_for_minute(self) -> None:
        # Same algorithm as adk_utils/gateway.py:GatewayThrottle._wait_for_slot (copy it, do not import the private method).
        ...


class _Registry:
    """One EvalThrottle per model, per process; limits set once by ``configure`` (first call wins)."""

    def __init__(self) -> None:
        self._parallel, self._rpm, self._configured = 4, 60, False
        self._by_model: dict[str, EvalThrottle] = {}

    def configure(self, *, parallel: int, rpm: int) -> None:
        if self._configured:
            return
        self._parallel, self._rpm, self._configured = parallel, rpm, True

    def for_model(self, model: str) -> EvalThrottle:
        throttle = self._by_model.get(model)
        if throttle is None:
            throttle = self._by_model[model] = EvalThrottle(self._parallel, self._rpm)
        return throttle

    def reset(self) -> None:
        """Tests only: forget every throttle and the configuration."""
        self.__init__()


eval_throttles = _Registry()


async def eval_slot(model: str) -> EvalThrottle | None:
    """In the eval lane: the model's throttle with a slot taken (the caller releases it); in the prod lane: None."""
    if current_traffic_class() != "eval":
        return None
    throttle = eval_throttles.for_model(model)
    await throttle.acquire()
    return throttle


__all__ = ["EvalThrottle", "eval_slot", "eval_throttles"]
```

   `_wait_for_minute` body: the exact loop of `GatewayThrottle._wait_for_slot` (`gateway.py` lines 91–101) with
   `self._started`, `self._rpm`, `self._lock`.

2. CHANGED `Pkg/adk_utils/models.py`, method `_one_call` (line ~273). Insert as the first statement:
   `slot = await eval_slot(str(self.model))`; wrap the existing body in `try: … finally: if slot is not None:
   slot.release()` so the slot is released when the generator ends, raises or is closed. Import
   `from adk_agentic_toolkit.adk_utils.eval_throttle import eval_slot`.

3. CHANGED `Pkg/adk_utils/gateway.py`, `GatewayLiteLlmClient.acompletion`: when `current_traffic_class() == "eval"`,
   call `self._inner.acompletion(...)` through `retry_once_on_401` exactly as now but without
   `throttle.__aenter__/__aexit__` and without `_HeldStream`; the `prod` path is unchanged. Budget: +12 lines.

4. CHANGED `Pkg/resilience/circuit_breaker.py`: `CircuitBreaker.__init__` gains `on_open: Callable[[], None] | None =
   None`, stored as `self._on_open`; in `record_failure`, right after `logger.warning("circuit_opened", …)`, call
   `self._on_open()` when set (outside the lock is not required: the callback only increments a counter).

5. CHANGED `Pkg/resilience/failover.py`:
   - `self._breakers: dict[tuple[str, str], CircuitBreaker]`.
   - `_breaker(model)` keys on `(current_traffic_class(), model)`; for the `eval` key it builds
     `CircuitBreaker(name=f"eval:{model}", on_open=lambda: metrics.record_eval_breaker_open(model=model))`; for
     `prod` it builds `CircuitBreaker(name=model)` exactly as today.
   - Docstring line: "One breaker per (traffic class, model): eval failures never open a production breaker (D-180)."

6. NEW function in `Pkg/evals/helpers/models_used.py` (budget 40 lines):

```python
def actual_model_of(expected: str, by_model: Mapping[str, Mapping[str, int]]) -> str:
    """The model that answered a trial: *expected* when it made at least one call or no call was made; otherwise
    the model with the most calls (ties: alphabetical first). ``by_model`` is ``Meter.by_model()`` of the trial."""
```

   Algorithm: if `not by_model` or `by_model.get(expected, {}).get("calls", 0) > 0` and every other model's calls is
   0 → return `expected`. Otherwise, if any model other than `expected` has calls > 0 → return the one with the
   most calls among the models **other than** `expected` (ties alphabetical). `model_substituted = actual !=
   expected`. (A trial where the primary answered some calls and a fallback others is substituted.)

7. Configuration of the registry: `register_eval_jobs` (OPS-004) calls
   `eval_throttles.configure(parallel=config.evals.model_parallel, rpm=config.evals.model_rpm)` once at boot.

**Reused.** `adk_utils/gateway.py:GatewayThrottle` (algorithm), `resilience/failover.py:ModelFailover`,
`adk_utils/meter.py:Meter.by_model`, `agent_bootstrap/runtime/failover_callback_adk.py:build_model_callbacks`.

**Tests.**

- NEW `tests/adk_utils/test_eval_throttle.py`:
  - `test_prod_lane_takes_no_slot`: `await eval_slot("m")` is `None` outside `eval_traffic()`.
  - `test_parallel_limit`: `eval_throttles.reset(); eval_throttles.configure(parallel=2, rpm=100)`; inside
    `eval_traffic()`, start 3 tasks that each `await eval_slot("m")` and then wait on an `asyncio.Event`; after
    `await asyncio.sleep(0.05)`, exactly 2 have their slot; set the event, release, the third gets its slot.
  - `test_rpm_window`: with a monkeypatched `time.monotonic`, `configure(parallel=10, rpm=2)`: the third acquire
    waits until the clock passes 60 s.
  - `test_configure_first_call_wins`: second `configure(parallel=9, rpm=9)` does not change a new throttle's limits.
- NEW `tests/resilience/test_failover_lanes.py`:
  - `test_eval_failures_do_not_open_prod_breaker`: `ModelFailover(cfg, runners)` with `cfg.model="m"`,
    `cfg.fallback_models=["f"]`; inside `eval_traffic()`, call `record_failure("m", RateLimitErr())` 5 times
    (`RateLimitErr` is a local class with `status_code = 429`); then outside: `failover.allow("m") is True`;
    inside `eval_traffic()`: `failover.allow("m") is False`.
  - `test_prod_select_unchanged_after_eval_storm`: after the 5 eval failures, outside the lane `select(skill)` returns
    model `"m"` (natural), not `"f"`.
  - `test_eval_breaker_open_counted`: with a fake metrics object monkeypatched on `failover.metrics`, the fifth eval
    failure calls `record_eval_breaker_open(model="m")` once.
- NEW `tests/evals/helpers/test_models_used.py`:
  - `test_expected_only` → `actual_model_of("m", {"m": {"calls": 3}}) == "m"`;
  - `test_no_calls` → `actual_model_of("m", {}) == "m"`;
  - `test_fallback_answered` → `actual_model_of("m", {"m": {"calls": 1}, "f": {"calls": 2}}) == "f"`;
  - `test_tie_alphabetical` → `actual_model_of("m", {"b": {"calls": 1}, "a": {"calls": 1}}) == "a"`.
- E-2 acceptance test, NEW `tests/evals/test_traffic_isolation.py::test_eval_429_storm_keeps_prod_on_primary`: builds
  an agent from the test overlay with `fallback_models: ["fallback/model"]` and the repo's `FakeLlm`
  (`tests/conftest.py`) scripted to raise a 429 error for every call made in the eval lane and answer "ok" in the prod
  lane; runs 6 chat turns inside `eval_traffic()` (each fails), then 1 chat turn outside; asserts the prod turn's
  answer is `"ok"`, that the `Meter` of the prod turn has only the primary model, and that no `model_failover` log
  line was emitted for the prod turn (capture with `structlog.testing.capture_logs`).

**Acceptance.**

```
.venv/bin/pytest -q tests/adk_utils/test_eval_throttle.py tests/resilience tests/evals/helpers/test_models_used.py tests/evals/test_traffic_isolation.py
.venv/bin/pytest -q tests/adk_utils
```

**Done when.** [ ] `eval_throttle.py` with registry and `eval_slot` · [ ] `_one_call` holds the eval slot ·
[ ] gateway skips its throttle in the eval lane · [ ] breakers keyed `(class, model)` with `on_open` metric ·
[ ] `actual_model_of` · [ ] all tests green, existing `tests/adk_utils` and `tests/resilience` unchanged and green.

---

### OPS-003 — Prometheus metrics and structured log events (E-6, E-7)

**Goal.** Exactly the nine metrics of D-192 and the eleven log events of D-191, each emitted from one helper so the
names cannot drift.

**Depends on.** OPS-001.

**Files.**

1. CHANGED `Pkg/infrastructure/observability/metrics.py` (now 218 lines; budget after: ≤ 330). Add to `_NoopMetrics`
   (no-op bodies) and implement in `_PrometheusMetrics`:

| Method | Metric | Type | Labels | Buckets |
|---|---|---|---|---|
| `record_eval_run(*, status: str)` | `toolkit_eval_runs_total` | Counter | `status` | — |
| `record_eval_trial(*, outcome: str, seconds: float)` | `toolkit_eval_trials_total` and `toolkit_eval_trial_seconds` | Counter + Histogram (no label) | `outcome` (counter only) | `(1, 5, 10, 30, 60, 120, 300, 600)` |
| `record_eval_judge_call(*, outcome: str)` | `toolkit_eval_judge_calls_total` | Counter | `outcome` (`ok` \| `error`) | — |
| `record_eval_spend(*, usd: float)` | `toolkit_eval_spend_usd_total` | Counter | — | — |
| `set_eval_queue_depth(*, stage: str, depth: int)` | `toolkit_eval_queue_depth` | Gauge | `stage` (`prepare`, `shard`, `finalize`, `other`) | — |
| `record_eval_breaker_open(*, model: str)` | `toolkit_eval_breaker_open_total` | Counter | `model` | — |
| `set_outbox_pending(*, event_type: str, count: int)` | `toolkit_outbox_pending` | Gauge | `event_type` | — |
| `set_outbox_dead_letters(*, event_type: str, count: int)` | `toolkit_outbox_dead_letters` | Gauge | `event_type` | — |

   Help strings: "Eval runs settled, by status", "Eval trials written, by outcome", "Seconds per eval trial",
   "Judge calls of eval graders, by outcome", "USD spent by eval runs", "Pending evals outbox rows, by stage",
   "Eval-lane circuit breakers opened, by model", "Pending outbox rows, by event type", "Dead-lettered outbox rows, by
   event type". `from prometheus_client import Counter, Gauge, Histogram`.
   `record_eval_run` is called once per settled run; outcome values for trials are the `EvalTrialOutcome` values.

2. NEW `Pkg/outbox/services/gauges.py` (budget 60 lines) — the two outbox gauges and the eval queue depth, refreshed
   by the worker loop:

```python
async def refresh_outbox_gauges(service: OutboxService) -> None:
    """Set toolkit_outbox_pending / toolkit_outbox_dead_letters per event type, and toolkit_eval_queue_depth per
    eval stage, from one grouped count. Failures are logged (``outbox_gauges_failed``) and never raised."""
```

   It calls the NEW store method `OutboxStore.count_by_type(session) -> dict[tuple[str, str], int]` (key
   `(event_type, status)`), implemented in `Pkg/outbox/infra/stores/database_outbox_recovery.py` as
   `SELECT event_type, status, count(*) FROM outbox_events WHERE status IN ('pending','dead_letter') GROUP BY
   event_type, status` (SQLModel `select(OutboxEvent.event_type, OutboxEvent.status, func.count())`), exposed by
   `OutboxService.count_by_type()` (`@transactional(read_only=True)`). Stage mapping for the eval gauge:
   `evals.prepare` → `prepare`, `evals.shard` → `shard`, `evals.finalize` → `finalize`, any other `evals.*` → `other`
   (summed). Every gauge label seen before but absent now is set to 0 (keep the seen labels in a module set).
   `run_outbox_worker` (`outbox/services/worker.py`) calls `await refresh_outbox_gauges(service)` in the same branch
   that runs `recover_stale()` (cycle 1 and every `stale_recovery_interval` cycles).

3. NEW `Pkg/evals/services/pipeline/log_events.py` (budget 120 lines). One function per D-191 event; each calls
   `logger.info` (or `logger.warning` where marked) with exactly these fields. The stamps of OPS-001 add
   `eval_run_id`, `correlation_id`, `operation_name`, `agent_id`, `agent_version`, `traffic_class` automatically.

| Function | Event | Level | Fields |
|---|---|---|---|
| `run_started(run_id, *, cases, trials, shards, version, fingerprint)` | `eval_run_started` | info | `run_id`, `cases`, `trials`, `shards`, `version`, `fingerprint` |
| `shard_started(run_id, *, shard, shards, items, attempt)` | `eval_shard_started` | info | `run_id`, `shard`, `shards`, `items`, `attempt` |
| `shard_finished(run_id, *, shard, done, skipped, seconds)` | `eval_shard_finished` | info | `run_id`, `shard`, `done`, `skipped`, `seconds` |
| `shard_retried(run_id, *, shard, attempt)` | `eval_shard_retried` | warning | `run_id`, `shard`, `attempt` |
| `trial_finished(run_id, *, case_id, trial_index, outcome, seconds, tokens, usd, error_kind, model_substituted)` | `eval_trial_finished` | info | all named |
| `grader_failed(run_id, *, trial_id, grader_id, error_kind)` | `eval_grader_failed` | warning | all named |
| `budget_warning(run_id, *, spent_usd, budget_usd)` | `eval_budget_warning` | warning | all named |
| `budget_exceeded(run_id, *, spent_usd, budget_usd, tokens)` | `eval_budget_exceeded` | warning | all named |
| `run_settled(run_id, *, status, partial, passed, total, seconds)` | `eval_run_settled` | info | all named |
| `bundle_written(run_id, *, trial_id, key, bytes, truncated_fields)` | `eval_bundle_written` | info | all named |
| `sandbox_disposed(run_id, *, shard, trials, seconds, error)` | `eval_sandbox_disposed` | info (`warning` when `error` is not None) | all named; `error` is `None` or `repr(exc)` |

   `operation_name` for each: the stamps bind `evals.prepare` / `evals.shard` / `evals.finalize`; `run_started` is
   emitted in prepare, `run_settled` in finalize or the direct cancel (`evals.cancel` is bound there by
   `run_stamps(stage="cancel")`).

**Tests.**

- NEW `tests/infrastructure/observability/test_eval_metrics.py` (skips with `pytest.importorskip("prometheus_client")`):
  - `test_eval_series_exposed`: call each new `metrics.record_*`/`set_*` once; `generate_latest()` contains each of the
    nine metric names (`toolkit_eval_runs_total`, …, `toolkit_outbox_dead_letters`).
  - `test_trial_histogram_buckets`: the exposition has `toolkit_eval_trial_seconds_bucket{le="300.0"}`.
- NEW `tests/outbox/services/test_gauges.py`:
  - `test_counts_by_type_and_stage`: on an in-memory SQLite outbox (pattern of the existing outbox tests), insert 2
    pending `evals.shard`, 1 dead-letter `evals.finalize`, 1 pending `documents.ingest`; after
    `refresh_outbox_gauges`, a fake metrics recorder saw `set_outbox_pending(event_type="evals.shard", count=2)`,
    `set_outbox_dead_letters(event_type="evals.finalize", count=1)`, `set_eval_queue_depth(stage="shard", depth=2)`.
  - `test_vanished_label_zeroed`: second refresh after the rows are processed sets `evals.shard` pending to 0.
- NEW `tests/evals/services/pipeline/test_log_events.py`: `test_event_names_and_fields` — with
  `structlog.testing.capture_logs()`, call each of the eleven functions; the captured `event` values equal the D-191
  list in order and each record holds exactly the fields of the table (plus `log_level`).

**Acceptance.**

```
.venv/bin/pytest -q tests/infrastructure/observability/test_eval_metrics.py tests/outbox/services/test_gauges.py tests/evals/services/pipeline/test_log_events.py
.venv/bin/pytest -q tests/outbox
```

**Done when.** [ ] nine metrics, no others · [ ] outbox gauges refreshed by the worker · [ ] eleven log helpers ·
[ ] tests green.

---
### OPS-004 — Job constants, payload classes and handler registrations (E-1 part 1)

**Goal.** Every evals outbox event type has one payload class, one registration with the parameters of D-131, one
aggregate id rule and one idempotency-key rule, and the handlers are registered on the app's outbox before the worker
starts.

**Depends on.** OPS-002 (throttle configuration call), 05's `EvalsConfig` and `EvalsService`.

**Files.**

1. NEW `Pkg/evals/models/jobs.py` (budget 200 lines): the constants of §0.3, then the payloads. Every payload
   subclasses `adk_agentic_toolkit.outbox.models.BaseOutboxPayload` (frozen) and carries `owner` and
   `fairness = fairness_key(owner)`. `tach.toml`: add `"adk_agentic_toolkit.outbox.models"` to the `depends_on` of
   `adk_agentic_toolkit.evals.models`.

```python
class EvalTrialKey(BaseModel):
    """One (case × trial index) of a run, in shard order."""
    model_config = ConfigDict(frozen=True)
    case_id: str
    trial_index: int


class EvalPreparePayload(BaseOutboxPayload):
    run_id: str
    owner: str
    fairness: str


class EvalShardPayload(BaseOutboxPayload):
    run_id: str
    owner: str
    fairness: str
    #: 0-based shard number; shards_total is on the run row.
    shard: int
    keys: list[EvalTrialKey]
    #: How many times this shard re-queued itself while evals were paused (D-142).
    pause_count: int = 0


class EvalFinalizePayload(BaseOutboxPayload):
    run_id: str
    owner: str
    fairness: str
    pause_count: int = 0


class EvalJobPayload(BaseOutboxPayload):
    """Every other evals job (insights, align, pairwise, synth, augment, capture, monitor, wand steps)."""
    #: The EvalJobAccepted.job_id the 202 answered with (uuid4 hex); "" for monitor and sweep.
    job_id: str
    owner: str
    fairness: str
    #: The aggregate the job works on (run, dataset, judge, monitor or wand id).
    ref_id: str
    #: The job's own arguments (the request body dump, snake_case); {} when none.
    params: JsonObject = Field(default_factory=dict)
```

   `JsonObject` from `adk_agentic_toolkit.common.json`; `BaseModel`, `ConfigDict`, `Field` from `pydantic`.

2. Aggregate id and idempotency key per event type (the publisher of each row uses exactly these):

| Event type | Payload | `aggregate_id` | `idempotency_key` | Published by |
|---|---|---|---|---|
| `evals.prepare` | `EvalPreparePayload` | `run_id` | `f"{run_id}:prepare"` | `RunPipeline.publish_prepare` (OPS-006), called by 05's `start_run` |
| `evals.shard` | `EvalShardPayload` | `run_id` | `f"{run_id}:shard:{shard}"`; a paused re-queue uses `f"{run_id}:shard:{shard}:p{pause_count}"` | prepare (OPS-006); the shard itself when paused (OPS-009) |
| `evals.finalize` | `EvalFinalizePayload` | `run_id` | `run_id` (D-130); a paused re-queue uses `f"{run_id}:p{pause_count}"` | the shard whose increment completes the count (OPS-007); the cancel path (OPS-008); itself when paused |
| `evals.monitor` | `EvalJobPayload` (`job_id = ""`, `ref_id = monitor_id`) | `monitor_id` | `f"{monitor_id}:{next_at.isoformat()}"` | 05's monitor scheduler (P3) |
| `evals.sweep` | `EvalJobPayload` (`job_id = ""`, `owner = "system"`, `ref_id = "evals"`) | `"evals.sweep"` | `f"evals.sweep:{date.isoformat()}"` (UTC date of `deliver_at`) | OPS-015 |
| every other evals type | `EvalJobPayload` | `ref_id` | `job_id` | 05's route handlers (202 answers) and finalize (insights, D-150) |

   Every publish passes `priority=EVAL_PRIORITY` explicitly (D-131) and lets the registration resolve the fairness
   key from `fairness_key_field="fairness"`. `correlation_id`: `run_id` for prepare/shard/finalize, `ref_id` otherwise.

3. NEW `Pkg/evals/services/pipeline/registry.py` (budget 160 lines): the registrations as data, so tests can read them
   without an outbox.

```python
@dataclass(frozen=True)
class JobSpec:
    """How one evals event type is registered (D-131)."""
    event_type: str
    payload_type: type[BaseOutboxPayload]
    max_attempts: int
    timeout_s: float
    concurrency: int
    retry_delay_s: float = 30.0
    lease_s: int = 300
    fairness_key_field: str | None = "fairness"


def job_specs(config: EvalsConfig) -> dict[str, JobSpec]:
    """Every evals registration, keyed by event type."""
```

   Exact values returned:

| Event type | max_attempts | retry_delay_s | lease_s | timeout_s | concurrency | fairness_key_field |
|---|---|---|---|---|---|---|
| `evals.prepare` | 3 | 30.0 | 300 | 300.0 | 2 | `"fairness"` |
| `evals.shard` | 3 | 30.0 | 300 | 1800.0 | `config.shard_concurrency` (2) | `"fairness"` |
| `evals.finalize` | 3 | 30.0 | 300 | 900.0 | 1 | `"fairness"` |
| each of the 15 others | 2 | 30.0 | 300 | 1800.0 | 1 | `"fairness"` |

   D-131 writes `fairness_key_field="fairness"` only for the shard and "every other" job; prepare and finalize get it
   too here because every payload carries `fairness` and an evals row must never fall in the key-less bucket shared
   with production rows.

```python
def register_eval_jobs(
    outbox: OutboxService,
    handlers: Mapping[str, Callable[[TypedOutboxEvent[Any], HandlerContext], Awaitable[None]]],
    dead_letters: Mapping[str, Callable[[TypedOutboxEvent[Any], HandlerContext, str], Awaitable[None]]],
    config: EvalsConfig,
) -> list[str]:
    """Register, with ``replace=True``, one ``HandlerRegistration.of(...)`` per event type present in *handlers*
    (an event type whose handler is not built yet is not registered, D-010), with ``priority=EVAL_PRIORITY`` and the
    JobSpec's values; ``on_dead_letter`` from *dead_letters* when present. Returns the registered types, sorted."""
```

   `HandlerRegistration.of(event_type=…, payload_type=…, handler=…, max_attempts=…, lease_s=…, timeout_s=…,
   retry_delay_s=…, concurrency=…, on_dead_letter=…, priority=EVAL_PRIORITY, fairness_key_field=…)` — every keyword
   exists in `Pkg/outbox/services/registry.py:HandlerRegistration.of` (confirmed).

4. NEW `Pkg/agent_bootstrap/factory/eval_jobs.py` (budget 120 lines): the composition root's side.

```python
def wire_eval_jobs(outbox: OutboxService, evals: EvalsService | None, config: AgentConfig) -> None:
    """Register the evals handlers on the app's outbox (before ``outbox_startup``). Nothing when evals is None
    (feature off) or ``config.evals.sandbox`` is true (a sandbox instance never runs eval jobs)."""
```

   Algorithm: (1) return when `evals is None or config.evals.sandbox`; (2)
   `eval_throttles.configure(parallel=config.evals.model_parallel, rpm=config.evals.model_rpm)`; (3) build `handlers`
   = `{PREPARE: pipeline.handle_prepare, SHARD: pipeline.handle_shard, FINALIZE: pipeline.handle_finalize}` from
   `evals.pipeline` (the `RunPipeline` built by 05's `build_evals` with the arguments of OPS-006), plus every entry
   of `evals.job_handlers()` (05: a `dict[str, handler]` of the P2/P3 jobs it has built, and `SWEEP` from OPS-015);
   (4) `dead_letters = {PREPARE: pipeline.dead_lettered, SHARD: pipeline.dead_lettered, FINALIZE:
   pipeline.dead_lettered}`; (5) `register_eval_jobs(outbox, handlers, dead_letters, config.evals)`; (6) log
   `eval_jobs_registered` with `types=", ".join(registered)`.

5. CHANGED `Pkg/agent_bootstrap/app/lifecycle.py`: `start_outbox(components, config, *, evals: EvalsService | None =
   None)`; insert `wire_eval_jobs(outbox, evals, config)` right after `register_export_job(...)` and before
   `return await outbox_startup(...)`.
   CHANGED `Pkg/agent_bootstrap/app/agent.py`, `Agent.startup`: `self._outbox_worker = await
   lifecycle.start_outbox(self.components, self.config, evals=self.services.evals)` (`Services.evals` is added by 05).

6. Guard for the sandbox: 05's `build_evals` returns `None` when `config.evals.sandbox` is true, so a sandbox instance
   mounts no `/v1/evals` route and builds no `EvalsService` (the overlay `evals: {sandbox: true}` of D-161 merges over
   an agent config whose `evals.enabled` may be true). If 05 does not have this line, add it as the first line of
   `build_evals`: `if config.evals.sandbox: return None`.

**Tests.**

- NEW `tests/evals/models/test_jobs.py`:
  - `test_event_types_match_d029`: `EVENT_TYPES` equals the 18 names of D-029 in that order.
  - `test_fairness_key`: `fairness_key("u1") == "eval:u1"`.
  - `test_payloads_frozen_and_roundtrip`: `EvalShardPayload(run_id="r", owner="u", fairness="eval:u", shard=1,
    keys=[EvalTrialKey(case_id="c", trial_index=0)])` dumps (`model_dump(mode="json")`) and validates back equal;
    assigning `shard` raises `ValidationError`.
- NEW `tests/evals/services/pipeline/test_registry.py`:
  - `test_job_specs_values`: for a default `EvalsConfig()`, `job_specs(cfg)[SHARD]` has `max_attempts == 3`,
    `retry_delay_s == 30.0`, `lease_s == 300`, `timeout_s == 1800.0`, `concurrency == 2`; prepare `(3, 300.0, 2)`;
    finalize `(3, 900.0, 1)`; `job_specs(cfg)[INSIGHTS]` `(2, 1800.0, 1)`; every spec has
    `fairness_key_field == "fairness"`; `len(job_specs(cfg)) == 18`.
  - `test_shard_concurrency_follows_config`: `EvalsConfig(shard_concurrency=5)` → shard concurrency 5.
  - `test_register_only_built_handlers`: with a real `HandlerRegistry` inside a minimal `OutboxService` (pattern of
    `tests/outbox`), `register_eval_jobs(outbox, {PREPARE: h, SHARD: h}, {}, cfg)` returns `["evals.prepare",
    "evals.shard"]`; `outbox.registry.has("evals.finalize") is False`; the shard registration has `priority == -10`.
  - `test_publish_resolves_fairness_and_priority`: after registration, `await outbox.publish(SHARD, "r",
    shard_payload, priority=EVAL_PRIORITY)` writes a row with `fairness_key == "eval:u"` and `priority == -10`.
- NEW `tests/agent_bootstrap/factory/test_eval_jobs.py`:
  - `test_sandbox_registers_nothing`: `wire_eval_jobs(outbox, evals_stub, config_with_sandbox_true)` leaves the registry
    without any `evals.*` type.
  - `test_disabled_registers_nothing`: `evals=None` → nothing.

**Acceptance.**

```
.venv/bin/pytest -q tests/evals/models/test_jobs.py tests/evals/services/pipeline/test_registry.py tests/agent_bootstrap/factory/test_eval_jobs.py
.venv/bin/tach check --exact
```

**Done when.** [ ] 4 payload classes + `EvalTrialKey` · [ ] `job_specs` table exact · [ ] `register_eval_jobs`
registers only built handlers with priority −10 · [ ] lifecycle passes `evals` · [ ] sandbox and disabled register
nothing · [ ] tach green.

---

### OPS-005 — Run ledger: atomic SQL for counters, run-log sequence, done keys and idempotent trial writes (E-1 part 2)

**Goal.** Every write that several shards make to one run is a single atomic SQL statement (D-136); trial writes are
insert-or-ignore on `uq_eval_trials_key` (D-135); the run-log `seq` is gap-free per run (04 §3.4).

**Depends on.** 04's tables (05 creates them and the migration).

**Files.**

1. NEW `Pkg/evals/models/pipeline.py` (budget 260 lines; ports and data of the pipeline). This task writes the
   ledger part:

```python
@dataclass(frozen=True)
class RunCounters:
    """The run row's counters as one atomic update returned them."""
    status: str
    trials_total: int
    trials_done: int
    passed: int
    failed: int
    errored: int
    shards_total: int
    shards_done: int
    spent_usd: float
    spent_tokens: int
    budget_usd: float


@dataclass(frozen=True)
class TrialWrite:
    """What one finished trial adds to the run (the counters' deltas)."""
    outcome: str          # EvalTrialOutcome
    usd: float
    tokens: int


class RunLedger(Protocol):
    """The atomic writes on one run (implemented in evals/infra/stores/database_run_ledger.py)."""

    async def set_status(self, run_id: str, status: str, *, when: Sequence[str], **columns: object) -> bool: ...
    async def add_trial(self, trial: EvalTrialRow, scores: Sequence[EvalScoreRow], write: TrialWrite) -> RunCounters | None: ...
    async def add_spend(self, run_id: str, *, usd: float, tokens: int) -> RunCounters: ...
    async def finish_shard(self, run_id: str, shard: int, *, shards: int, done: int) -> tuple[RunCounters, bool]: ...
    async def done_keys(self, run_id: str) -> set[tuple[str, int]]: ...
    async def append_event(self, run_id: str, *, level: str, code: str, params: JsonObject) -> int: ...
    async def counters(self, run_id: str) -> RunCounters | None: ...
```

   `EvalTrialRow` / `EvalScoreRow` are imported from `adk_agentic_toolkit.evals.models.db` under `TYPE_CHECKING`
   (models may import models).

2. NEW `Pkg/evals/infra/stores/database_run_ledger.py` (budget 260 lines). Pattern of
   `Pkg/user_agents/infra/stores/database_user_agent_store.py`: `self.db = DatabaseConnector(dsn)`, each method
   `@transactional`, `session = get_current_session()`; table objects come from the SQLModel classes, so the table
   prefix applies. Exact statements (SQLAlchemy Core, `RETURNING` works on PostgreSQL and on SQLite ≥ 3.35, which
   Python 3.12 ships):

   - `_RETURNING = (status, trials_total, trials_done, passed, failed, errored, shards_total, shards_done, spent_usd,
     spent_tokens, budget_usd)` columns of `EvalRunRow`, mapped to `RunCounters` in that order.
   - `set_status(run_id, status, *, when, **columns)`:
     `UPDATE eval_runs SET status=:status, <columns…> WHERE run_id=:run_id AND status IN (:when…)`; returns
     `rowcount == 1`. Used for every status transition so two pods can never both move a run.
   - `add_trial(trial, scores, write)` — one transaction:
     1. `INSERT INTO eval_trials … ON CONFLICT (run_id, case_id, trial_index) DO NOTHING` using
        `sqlalchemy.dialects.postgresql.insert(...).on_conflict_do_nothing(index_elements=[run_id, case_id,
        trial_index])` on PostgreSQL and `sqlalchemy.dialects.sqlite.insert(...)` with the same call on SQLite
        (choose by `session.bind.dialect.name`; the outbox store uses the same pattern for its idempotency upsert in
        `outbox/infra/stores/database_outbox_store.py`).
     2. If the insert's `rowcount == 0` → the key was already written by an earlier attempt: return `None` (no
        score, no counter change).
     3. Insert every score with the same dialect insert and `on_conflict_do_nothing(index_elements=[score_id])`.
     4. `UPDATE eval_runs SET trials_done = trials_done + 1, passed = passed + :p, failed = failed + :f,
        errored = errored + :e, spent_usd = spent_usd + :usd, spent_tokens = spent_tokens + :tokens WHERE run_id =
        :run_id RETURNING <_RETURNING>` with `p, f, e` = 1/0 from `write.outcome`. Return the `RunCounters`.
   - `add_spend(run_id, *, usd, tokens)`: `UPDATE eval_runs SET spent_usd = spent_usd + :usd, spent_tokens =
     spent_tokens + :tokens WHERE run_id = :run_id RETURNING …` (judge spend outside a trial write, e.g. finalize).
   - `finish_shard(run_id, shard, *, shards, done)` — one transaction, returns `(counters, counted)`:
     1. `SELECT params FROM eval_run_events WHERE run_id = :run_id AND code = 'shard_finished'`; if any row's
        `params["shard"] == shard + 1` (the log shows 1-based shard numbers) → this shard was already counted by an
        earlier attempt: return `(await self.counters(run_id), False)`.
     2. else, in the same transaction: `append_event(run_id, level="info", code="shard_finished",
        params={"shard": shard + 1, "shards": shards, "done": done})`, then `UPDATE eval_runs SET shards_done =
        shards_done + 1 WHERE run_id = :run_id RETURNING …`. Return `(counters, True)`. The event row is the
        "already counted" marker, so a retried shard never increments twice.
   - `done_keys(run_id)`: `SELECT case_id, trial_index FROM eval_trials WHERE run_id = :run_id` → set of tuples.
   - `append_event(run_id, *, level, code, params)`: `UPDATE eval_runs SET events_seq = events_seq + 1 WHERE run_id =
     :run_id RETURNING events_seq` then `INSERT eval_run_events(run_id, seq, at=utc_now(), level, code,
     message_key="evals.log." + code, params)`; returns `seq` (04 §3.4).
   - `counters(run_id)`: `SELECT <_RETURNING> FROM eval_runs WHERE run_id = :run_id` → `RunCounters | None`.

   Exported from `Pkg/evals/infra/__init__.py` as `DatabaseRunLedger`.

**Reused.** `Pkg/infrastructure/transaction:transactional, get_current_session`, `Pkg/infrastructure/db:DatabaseConnector,
utc_now`, the dialect-insert pattern of `outbox/infra/stores/database_outbox_store.py`.

**Tests.** NEW `tests/evals/infra/stores/test_database_run_ledger.py` (ephemeral SQLite via the repo's
`make_ephemeral_dsn` and `init_ephemeral_schema`, like `tests/user_agents/infra`; plus the same tests on PostgreSQL when
`TEST_DATABASE_URL` is set, using the existing `postgres` marker/fixture of `tests/conftest.py`):

- `test_add_trial_increments_once`: insert a run (`trials_total=2`), `add_trial` of key `(c1, 0)` with outcome
  `passed`, usd 0.1, tokens 10 → counters `trials_done == 1, passed == 1, spent_usd == 0.1, spent_tokens == 10`;
  the same trial again → `None`, counters unchanged, one row in `eval_trials`, scores not duplicated.
- `test_concurrent_add_trial_no_lost_update`: 20 concurrent `add_trial` of distinct keys (`asyncio.gather`) →
  `trials_done == 20` (on PostgreSQL; on SQLite the test still passes because writes serialise).
- `test_finish_shard_counts_once`: `finish_shard(run, 0, shards=2, done=1)` → `(counters.shards_done == 1, True)` and
  one `shard_finished` event with `params == {"shard": 1, "shards": 2, "done": 1}`; repeat → `(shards_done == 1,
  False)` and still one such event.
- `test_event_seq_gap_free`: three `append_event` → seq `1, 2, 3`; rows have `message_key == "evals.log.<code>"`.
- `test_set_status_guarded`: run `queued`; `set_status(run, "preparing", when=["queued"])` is `True`; a second call is
  `False`; `set_status(run, "cancelling", when=["queued", "preparing", "running"])` is `True`.
- `test_done_keys`: after two trials → `{("c1", 0), ("c2", 1)}`.

**Acceptance.** `.venv/bin/pytest -q tests/evals/infra/stores/test_database_run_ledger.py` and
`.venv/bin/python scripts/check_layout.py`.

**Done when.** [ ] port + dataclasses in `models/pipeline.py` · [ ] seven atomic methods · [ ] no
read-modify-write anywhere (grep: no `row.trials_done +=` in `Pkg/evals`) · [ ] tests green on SQLite (and
PostgreSQL when configured).

---
### OPS-006 — `evals.prepare`: plan, shuffle, cut into shards, publish (E-1 part 3)

**Goal.** One handler turns a `queued` run into `running` with `trials_total`, `shards_total` and every shard event
published in one transaction (D-130, D-132, D-133).

**Depends on.** OPS-004, OPS-005, OPS-010 (run-log writer and progress), 05's `RunPlanner` implementation.

**Ports added to `Pkg/evals/models/pipeline.py`** (this task):

```python
@dataclass(frozen=True)
class RunPlan:
    """What prepare needs from the feature code (05: resolves the version, freezes the spec, D-132)."""
    agent_id: str
    agent_version: int
    agent_fingerprint: str
    #: The run fingerprint (D-148).
    fingerprint: str
    #: The frozen RunSpec dump (snake_case) written to eval_runs.spec.
    spec: JsonObject
    #: Every (case_id, trial_index) in case-position order, trial index ascending — NOT shuffled.
    keys: list[EvalTrialKey]
    cases: int
    trials: int
    seed: int
    template_drift: bool


class RunPlanner(Protocol):
    async def plan(self, run: EvalRunRow) -> RunPlan: ...


class OutboxPort(Protocol):
    """The part of OutboxService the pipeline uses (OutboxService satisfies it)."""
    async def publish(self, event_type: str, aggregate_id: str, payload: BaseOutboxPayload, *, correlation_id: str | None = None,
                      idempotency_key: str | None = None, deliver_at: datetime | None = None, priority: int | None = None) -> bool: ...
    async def cancel_aggregate(self, aggregate_id: str) -> int: ...
    async def processing_count(self, aggregate_id: str) -> int: ...
```

`RunLedger` (OPS-005) gains `async def run(self, run_id: str) -> EvalRunRow | None` (a plain `SELECT`).

**Files.**

1. NEW `Pkg/evals/helpers/sharding.py` (budget 50 lines):

```python
def shuffled_shards(keys: Sequence[EvalTrialKey], *, seed: int, shard_size: int) -> list[list[EvalTrialKey]]:
    """The keys shuffled by ``random.Random(seed).shuffle`` (D-133) and cut into consecutive shards of at most
    ``shard_size`` (D-130). Deterministic for one (keys, seed, shard_size)."""
```

   Algorithm: `ordered = list(keys)`; `random.Random(seed).shuffle(ordered)`; return
   `[ordered[i:i + shard_size] for i in range(0, len(ordered), shard_size)]`.

2. NEW `Pkg/evals/services/pipeline/prepare.py` (budget 160 lines):

```python
class Preparer:
    def __init__(self, *, ledger: RunLedger, planner: RunPlanner, outbox: OutboxPort, log: RunLog,
                 progress: ProgressPublisher, config: EvalsConfig) -> None: ...

    async def handle(self, event: TypedOutboxEvent[EvalPreparePayload], ctx: HandlerContext) -> None:
        """The evals.prepare handler."""
```

   Algorithm of `handle` (runs under `@transactional(db_resolver=lambda: ctx.db)` for steps 4–8, so the run update,
   the run-log lines and every shard row commit together — the transactional outbox):
   1. `run = await ledger.run(payload.run_id)`; return when `None` or `run.status not in ("queued", "preparing")`
      (idempotent: an earlier attempt already prepared it, or it was cancelled).
   2. `with run_stamps(run_id=…, agent_id=run.agent_id or "", agent_version=run.agent_version or 0, stage="prepare")`
      wraps everything below.
   3. If `ctx.cancellation_token` is set → return. If `await ledger.set_status(run_id, "preparing",
      when=["queued"])` is false and `run.status != "preparing"` → return.
   4. `plan = await planner.plan(run)`. A `NotFoundError`/`ConflictError` raised by the planner (version deleted,
      template gone) is not retried: catch it, call `Finalizer.fail(run_id, reason=str(exc))` (OPS-008) and return.
   5. `shards = shuffled_shards(plan.keys, seed=plan.seed, shard_size=config.shard_size)`.
   6. `await ledger.set_status(run_id, "running", when=["preparing"], agent_id=plan.agent_id,
      agent_version=plan.agent_version, agent_fingerprint=plan.agent_fingerprint, fingerprint=plan.fingerprint,
      spec=plan.spec, trials_total=len(plan.keys), shards_total=len(shards), template_drift=plan.template_drift,
      started_at=utc_now())`.
   7. Run log: `await log.write(run_id, "run_queued", cases=plan.cases, trials=plan.trials,
      version=plan.agent_version)`, then `await log.write(run_id, "run_prepared", version=plan.agent_version,
      fingerprint=plan.fingerprint[:8] + "…", shards=len(shards))`, then when `plan.template_drift`:
      `await log.write(run_id, "template_drift", version=plan.agent_version)`.
   8. For each `i, keys in enumerate(shards)`: `await outbox.publish(SHARD, run_id, EvalShardPayload(run_id=run_id,
      owner=run.owner, fairness=fairness_key(run.owner), shard=i, keys=keys), correlation_id=run_id,
      idempotency_key=f"{run_id}:shard:{i}", priority=EVAL_PRIORITY)`.
   9. When `len(shards) == 0` (cannot happen after 05's `evals.dataset_empty` check, kept as a guard): publish
      `evals.finalize` (idempotency key `run_id`) instead.
   10. After commit: `log_events.run_started(run_id, cases=plan.cases, trials=plan.trials, shards=len(shards),
       version=plan.agent_version, fingerprint=plan.fingerprint)` and `await progress.publish(run_id,
       force=True)` (type `progress`, 03 §7.1 "prepare done").

3. `RunPipeline.publish_prepare(run: EvalRunRow) -> None` in NEW `Pkg/evals/services/pipeline/pipeline.py` (the
   facade, budget 200 lines; holds `Preparer`, `ShardRunner`, `Finalizer`, and exposes `handle_prepare`,
   `handle_shard`, `handle_finalize`, `dead_lettered`, `cancel`, `publish_prepare`). `publish_prepare` publishes
   `EvalPreparePayload(run_id, owner, fairness)` with `idempotency_key=f"{run.run_id}:prepare"`,
   `correlation_id=run.run_id`, `priority=EVAL_PRIORITY`; it is called by 05's `start_run` inside the same
   transaction that inserted the run row.

4. NEW method `OutboxService.processing_count(aggregate_id: str) -> int` in `Pkg/outbox/services/service.py`
   (`@transactional(read_only=True)`), backed by NEW `OutboxStore.count_processing(session, aggregate_id)` in
   `Pkg/outbox/models/ports.py` and `Pkg/outbox/infra/stores/database_outbox_recovery.py`:
   `SELECT count(*) FROM outbox_events WHERE aggregate_id = :a AND status = 'processing'`. Used by OPS-008.

**Tests.** NEW `tests/evals/services/pipeline/test_prepare.py` (fakes: an in-memory `FakeLedger` implementing
`RunLedger` with dicts, a `FakePlanner`, a `FakeOutbox` recording publishes; put the fakes in
`tests/evals/services/pipeline/fakes.py`, budget 250 lines, reused by OPS-007…OPS-010):

- `test_shards_cover_every_key_once`: plan of 45 keys, `shard_size=20` → 3 `evals.shard` publishes with 20, 20, 5 keys;
  the union of keys equals the plan's keys; idempotency keys `r:shard:0..2`; every publish has `priority == -10`.
- `test_shuffle_is_seeded`: same plan and seed → same shard contents; seed 1 vs 0 → different first shard.
- `test_status_and_counters`: run row ends `running` with `trials_total == 45`, `shards_total == 3`,
  `fingerprint == plan.fingerprint`, `started_at` set.
- `test_run_log_lines`: events `run_queued`, `run_prepared` (params `fingerprint` = first 8 chars + "…"), and
  `template_drift` only when `plan.template_drift`.
- `test_second_delivery_is_noop`: handling the same event twice publishes shards once.
- `test_cancelled_before_prepare`: run `cancelling` → nothing published.
- `test_planner_not_found_fails_run`: planner raises `NotFoundError` → run `failed`, event `run_failed`.
- NEW `tests/evals/helpers/test_sharding.py`: `test_sizes` (45 keys/20 → [20, 20, 5]), `test_empty` (→ []),
  `test_deterministic`.
- NEW `tests/outbox/services/test_processing_count.py`: one processing and one pending row of aggregate `a` →
  `processing_count("a") == 1`.

**Acceptance.** `.venv/bin/pytest -q tests/evals/services/pipeline/test_prepare.py tests/evals/helpers/test_sharding.py tests/outbox/services/test_processing_count.py`

**Done when.** [ ] seeded shuffle and cut · [ ] one transaction for status + log + shard rows · [ ] idempotent
re-delivery · [ ] `processing_count` on the outbox · [ ] tests green.

---

### OPS-007 — `evals.shard`: run up to 20 trials in one sandbox, resume, count, hand over to finalize (E-1 part 4)

**Goal.** A shard builds one sandbox (SBX-003), runs its not-yet-done trials concurrently under
`asyncio.Semaphore(evals.trial_concurrency)` (D-134), checks cancellation, run status, pause and budget before each
trial, writes each trial idempotently, disposes the sandbox, counts itself once, and publishes finalize when it is the
last (D-130).

**Depends on.** OPS-004, OPS-005, OPS-006, OPS-009, OPS-010, OPS-012, SBX-003, SBX-004; 05's `TrialWork`.

**Ports added to `Pkg/evals/models/pipeline.py`** (this task):

```python
@dataclass(frozen=True)
class ArtifactBytes:
    """An artifact the trial produced in the sandbox, read before disposal (D-199)."""
    name: str
    filename: str
    media_type: str
    kind: str          # EvalArtifactKind
    data: bytes


@dataclass
class TrialOutcome:
    """What 05's TrialWork returns for one trial; the shard writes it (D-171)."""
    trial: EvalTrialRow                  # every column set except bundle_ref; usd and tokens include judge spend
    scores: list[EvalScoreRow]
    case: EvalBundleCase
    agent: EvalBundleAgent
    steps: list[EvalBundleStep]          # uncapped; OPS-012 caps them
    model_calls: list[EvalBundleModelCall]
    output: EvalBundleOutput
    intents: list[EvalIntentInfo]
    errors: list[EvalBundleError]
    turns: list[JsonObject]
    artifacts: list[ArtifactBytes]
    #: (grader_id, EvalGraderErrorKind) of each grader that errored on this trial.
    grader_failures: list[tuple[str, str]]


@dataclass(frozen=True)
class TrialContext:
    run: EvalRunRow
    case: JsonObject                     # the EvalCaseSnapshot dump from the pinned dataset version
    trial_index: int
    shard: int
    session_id: str                      # D-034
    recorder: GateRecorder               # SBX-004: intents, gate steps and flags of this trial


class TrialWork(Protocol):
    """05: run one trial on the sandbox agent (TrialRunner), grade it (grade_all) and assemble the outcome."""
    async def run(self, agent: SandboxAgent, ctx: TrialContext) -> TrialOutcome: ...
    async def errored(self, ctx: TrialContext, *, kind: str, message: str, started_at: datetime) -> TrialOutcome: ...


class CaseSource(Protocol):
    """05: the pinned dataset version's case snapshots, by id (D-079)."""
    async def cases(self, dataset_id: str, version: int, case_ids: Sequence[str]) -> dict[str, JsonObject]: ...
```

`errored` builds the outcome of a trial that ended with an agent error the pipeline itself observed — only `timeout`
(D-153) — without running graders (outcome `errored`, `passed = False`, score `None`, `agent_error_kind = kind`).

**Files.**

1. NEW `Pkg/evals/services/pipeline/shard.py` (budget 360 lines):

```python
class ShardRunner:
    def __init__(self, *, ledger: RunLedger, cases: CaseSource, work: TrialWork, sandboxes: SandboxFactory,
                 bundles: BundleWriter, outbox: OutboxPort, log: RunLog, progress: ProgressPublisher,
                 budget: BudgetGuard, switches: KillSwitches, config: EvalsConfig) -> None: ...

    async def handle(self, event: TypedOutboxEvent[EvalShardPayload], ctx: HandlerContext) -> None:
        """The evals.shard handler."""
```

   Algorithm of `handle` (each numbered step ≤ one helper method of ≤ 60 lines):
   1. `p = event.payload`; `run = await ledger.run(p.run_id)`; return when `None`.
   2. `with run_stamps(run_id=p.run_id, agent_id=run.agent_id or "", agent_version=run.agent_version or 0,
      stage="shard")`.
   3. **Pause** (D-142): `if not switches.running(): await switches.requeue_shard(p); return` (OPS-009). The run log gets
      `run_paused` once per run (OPS-009).
   4. **Retry line**: when `event.attempts > 0`: `await log.write(run_id, "shard_retried", shard=p.shard + 1,
      attempt=event.attempts + 1)` and `log_events.shard_retried(...)`.
   5. **Settled or stopping**: when `run.status in ("cancelling", "cancelled", "failed", "budget_exceeded",
      "succeeded")` or `ctx.cancellation_token.is_set()` → go to step 9 with `done = 0` (the shard still counts itself,
      so the count completes and finalize settles a budget-cut run; a cancelled run's rows are already cancelled and
      this handler does not run).
   6. **Resume**: `done_keys = await ledger.done_keys(run_id)`; `todo = [k for k in p.keys if (k.case_id,
      k.trial_index) not in done_keys]`. When `todo` is empty → step 9.
   7. `await log.write(run_id, "shard_started", shard=p.shard + 1, shards=run.shards_total)`;
      `log_events.shard_started(...)`; `snapshots = await cases.cases(run.dataset_id, run.dataset_version, [k.case_id
      for k in todo])`.
   8. **Trials** — `await self._run_trials(run, p, todo, snapshots, ctx.cancellation_token)`:
      - Build the shard's sandbox: `shared = await sandboxes.for_shard(run, snapshots, shard=p.shard)` (SBX-003; it
        returns a `SandboxAgent`). Strict cases (`case["input"]["isolation"] == "strict"`) do not use `shared`: each
        gets its own `await sandboxes.for_shard(run, {case_id: snapshot}, shard=p.shard)` disposed right after its trial
        (D-160).
      - `gate = asyncio.Semaphore(config.trial_concurrency)`; a `stop = asyncio.Event()`; a watcher task sets `stop`
        when `cancellation_token` is set (poll `token.wait()`).
      - `async with asyncio.TaskGroup() as group:` one task per key running `self._one(...)`; when `stop` is set,
        cancel every task not yet finished (`task.cancel()`); a cancelled task writes nothing.
      - `_one(run, p, key, snapshot, agent, gate, stop)`:
        1. `async with gate:` then **before the trial** (D-134): return when `stop.is_set()`; `fresh = await
           ledger.counters(run_id)`; return when `fresh.status != "running"`; when `not switches.running()` return
           (the paused shard re-queues after the batch: set `self._paused = True`); return when `budget.exhausted(fresh)`
           (OPS-009). A trial skipped here is **not written**: it is not a failure, the summary reports the run as
           `partial` (D-139). The pipeline never writes agent errors `cancelled` or `budget_cut` for skipped or
           interrupted trials; an interrupted (cancelled) trial task writes nothing.
        2. `recorder = GateRecorder(trial_id=trial_id_of(run_id, key))` (SBX-004); `session_id =
           f"eval-{run_id[:8]}-{key.case_id[:8]}-{key.trial_index}"` (D-034).
        3. `with trial_stamps(...), eval_traffic(), gate_scope(agent.gate.for_trial(recorder, snapshot)):` run
           `outcome = await asyncio.wait_for(work.run(agent, TrialContext(...)), config.trial_timeout_s)`. A
           `TimeoutError` → `outcome = await work.errored(ctx, kind="timeout", message=f"no answer within
           {config.trial_timeout_s:g}s", started_at=…)` (D-153). `asyncio.CancelledError` propagates (no write).
           `eval_traffic()` and `gate_scope` are entered **inside** the trial task so tasks the turn spawns inherit
           both (OPS-001, SBX-004).
        4. **Write** (`await self._write(run, p, outcome)`):
           - `key = await bundles.write(outcome)` (OPS-012: caps, gzip, artifact copy, returns the storage key or
             `None` on a storage error, which is logged and does not fail the trial); `outcome.trial.bundle_ref = key`.
           - `counters = await ledger.add_trial(outcome.trial, outcome.scores, TrialWrite(outcome=…, usd=…, tokens=…))`;
             `None` → already written by an earlier attempt: return.
           - metrics: `record_eval_trial(outcome=…, seconds=…)`, `record_eval_spend(usd=…)`,
             `record_eval_judge_call(...)` once per judge score (`ok` when its `error_kind` is None, else `error`);
             `log_events.trial_finished(...)`; `log_events.grader_failed(...)` per grader failure.
           - shard tallies (kept on the runner for this event): grader failures per `grader_id` (kind
             `judge_unavailable` counted separately), `fixture_missing` per tool, intents per tool (`sandbox_blocked`),
             `model_substituted` trials.
           - immediate run-log lines: `trial_errored` (warning; params `case` = first 8 of case id, `trial` =
             trial index + 1, `kind`) when the outcome is `errored`; `model_substituted` (params `case`, `trial`,
             `model`, `actual`) when `outcome.trial.model_substituted`.
           - `await budget.after_trial(run, counters)` (OPS-009: 80 % warning once, budget/tokens exceeded).
           - `await progress.publish(run_id, last=brief_of(outcome.trial))` (throttled, OPS-010).
      - `finally`: `await sandboxes.dispose(shared)` (SBX-003) — always, even on exceptions;
        `log_events.sandbox_disposed(...)`.
      - After the TaskGroup: write the shard's grouped run-log lines (03 §8 last paragraph): one `grader_failed`
        per grader id with `count`, one `judge_unavailable` with the summed count when > 0, one `fixture_missing` per
        tool with `case` = the first case's 8-char id, one `sandbox_blocked` per tool with `case` likewise.
      - When `self._paused` is true: `await switches.requeue_shard(p)` and return **without** counting the shard
        (its remaining keys run after the pause; step 6 skips the done ones).
   9. **Count and hand over** (one transaction): `counters, counted = await ledger.finish_shard(run_id, p.shard,
      shards=run.shards_total, done=<trials written by this attempt>)`; `log_events.shard_finished(...)`. When
      `counters.shards_done >= counters.shards_total` → `await outbox.publish(FINALIZE, run_id,
      EvalFinalizePayload(run_id=…, owner=run.owner, fairness=fairness_key(run.owner)), correlation_id=run_id,
      idempotency_key=run_id, priority=EVAL_PRIORITY)`. This publish happens even when `counted` is false (a retried
      last shard re-publishes; finalize is idempotent, OPS-008).
   10. Infrastructure errors (DB down, storage down while writing a trial row) propagate: the outbox retries the shard
       (`retry_delay_s=30`) and step 6 resumes it.

2. Helper `trial_id_of(run_id, key) -> str` in `Pkg/evals/helpers/ids.py` if 05 has not written it: first 32 hex
   characters of `sha256(f"{run_id}:{case_id}:{trial_index}".encode()).hexdigest()` (D-031).

**Tests.** NEW `tests/evals/services/pipeline/test_shard.py` (fakes from `fakes.py`; a `FakeWork` returning scripted
outcomes; a `FakeSandboxes` counting `build`/`dispose`):

- `test_runs_all_keys_and_counts_once`: shard of 5 keys → 5 `add_trial`, `shards_done == 1`, one `shard_finished`
  event, finalize published when `shards_total == 1` with `idempotency_key == run_id`.
- `test_resume_skips_done_keys`: 2 of 5 keys pre-written → `FakeWork.run` called 3 times.
- `test_retry_writes_shard_retried`: `event.attempts == 1` → event `shard_retried` with `attempt == 2`.
- `test_retried_last_shard_does_not_double_count`: `finish_shard` already counted → `shards_done` unchanged and
  finalize published again (same idempotency key).
- `test_concurrency_bounded`: `trial_concurrency=2`, `FakeWork.run` records max concurrent calls → `== 2`.
- `test_cancel_stops_new_trials`: set the token after the first trial completes → no further `FakeWork.run` call;
  the in-flight call is cancelled (FakeWork sees `CancelledError`); no trial row for it.
- `test_status_cancelling_skips`: run status `cancelling` before the shard → no trial runs.
- `test_timeout_writes_errored`: `FakeWork.run` sleeps beyond `trial_timeout_s=0.05` → `errored(kind="timeout")`
  written; run-log `trial_errored` with `kind == "timeout"`.
- `test_sandbox_disposed_on_error`: `FakeWork.run` raises `RuntimeError` on the second key → `dispose` called once;
  the handler raises (outbox retries).
- `test_strict_case_own_sandbox`: one strict case among 3 → `build` called 2 times, `dispose` 2 times.
- `test_grouped_warnings`: 3 trials each with `grader_failures=[("g1", "judge_unavailable")]` → exactly one
  `judge_unavailable` event with `count == 3` and one `grader_failed` with `grader == "g1"`, `count == 3`.
- `test_paused_requeues`: `switches.running()` false → `requeue_shard` called, nothing counted.

E-1 acceptance, NEW `tests/evals/test_pipeline_e2e.py` (P1 gate; uses the copilot-free toolkit test agent of
`tests/conftest.py`, `FakeLlm`, the in-memory outbox and `dispatch_pending()` + `drain()` loops):

- `test_three_shard_run_completes`: 45 trials, `shard_size=20` → run `succeeded`, 45 trial rows, no duplicates
  (`SELECT count(*) … GROUP BY run_id, case_id, trial_index HAVING count(*) > 1` is empty).
- `test_pod_death_reruns_one_shard`: monkeypatch the shard handler to raise `RuntimeError` after its 7th trial on the
  first attempt of shard 1 only → after retries the run `succeeded` with 45 trials; `FakeWork.run` call count is
  45 + 0 duplicates of the 7 written keys (exactly 45 distinct writes; at most the in-flight trials of that shard ran
  twice) and the run log has one `shard_retried` with `shard == 2`.
- `test_cancel_under_10s`: start a 45-trial run whose `FakeWork.run` sleeps 0.2 s per trial; after the first trial,
  `RunPipeline.cancel(run_id, user_id=owner)`; within 10 s of wall clock (`asyncio.wait_for(..., 10)`) the run is
  `cancelled`, `partial == True`, and no trial row is written after the cancel time.

**Acceptance.**

```
.venv/bin/pytest -q tests/evals/services/pipeline/test_shard.py tests/evals/test_pipeline_e2e.py
.venv/bin/python scripts/check_file_sizes.py
```

**Done when.** [ ] checks before each trial (token, DB status, pause, budget) · [ ] resume via `done_keys` ·
[ ] sandbox built once per shard (strict: per trial) and always disposed · [ ] grouped warnings once per shard ·
[ ] count once, finalize by the last shard · [ ] e2e tests green.

---
### OPS-008 — `evals.finalize`, cancel and dead letters (E-1 part 5)

**Goal.** Finalize settles a run exactly once with its summary (D-150); cancel works across pods through the outbox
with the DB status as fallback (D-138); a dead-lettered stage fails the run instead of leaving it `running`.

**Depends on.** OPS-005, OPS-006, OPS-007, OPS-009, OPS-010; 05's `RunStats`.

**Port added to `Pkg/evals/models/pipeline.py`:**

```python
class RunStats(Protocol):
    """05: the statistics of a run (Part B §3) and what follows a settled run (the monitor comparison, P3)."""
    async def summarize(self, run_id: str) -> RunSettlement: ...
    async def on_settled(self, run: EvalRunRow, settlement: RunSettlement) -> None: ...
```

`RunLedger` gains `async def append_event_once(self, run_id: str, *, level: str, code: str, params: JsonObject) -> int
| None` (OPS-009 writes its SQL).

**Files.** NEW `Pkg/evals/services/pipeline/finalize.py` (budget 300 lines):

```python
class Finalizer:
    def __init__(self, *, ledger: RunLedger, stats: RunStats, outbox: OutboxPort, log: RunLog,
                 progress: ProgressPublisher, switches: KillSwitches, has_handler: Callable[[str], bool],
                 config: EvalsConfig) -> None: ...

    async def handle(self, event: TypedOutboxEvent[EvalFinalizePayload], ctx: HandlerContext) -> None: ...
    async def settle(self, run_id: str, *, final: str) -> None: ...
    async def fail(self, run_id: str, *, reason: str) -> None: ...
```

`has_handler` is `outbox.registry.has` (bound in `wire_eval_jobs`).

Algorithm of `handle`:

1. `run = await ledger.run(run_id)`; return when `None` or `run.status in SETTLED` (`("cancelled", "succeeded",
   "failed", "budget_exceeded")`) — idempotent re-delivery.
2. `with run_stamps(…, stage="finalize")`.
3. Pause: `if not switches.running(): await switches.requeue_finalize(event.payload); return` (OPS-009).
4. `final`: `"cancelled"` when `run.status == "cancelling"`; else move `running → finalizing` with
   `set_status(run_id, "finalizing", when=["running"])`; then `"budget_exceeded"` when
   `budget.exhausted(await ledger.counters(run_id))` (OPS-009), else `"succeeded"`.
5. `await self.settle(run_id, final=final)`.

Algorithm of `settle(run_id, *, final)` (also used by cancel and by `fail`):

1. `settlement = await stats.summarize(run_id)`. For `final == "failed"` only, an exception here is caught (logged
   `eval_summary_failed`) and the settlement is `RunSettlement(summary={}, passed=0, total=counters.trials_done,
   pass_rate=None, banner=None, verdict=None)`; `summary={}` is stored as `None`.
2. `counters = await ledger.counters(run_id)`; `partial = final in ("cancelled", "budget_exceeded", "failed") or
   counters.trials_done < counters.trials_total`.
3. One transaction: `moved = await ledger.set_status(run_id, final, when=["finalizing", "cancelling", "running",
   "preparing", "queued"], summary=settlement.summary or None, partial=partial, ended_at=utc_now())`; return when not
   `moved` (another pod settled it). Then the run-log line:
   - `cancelled` → `run_cancelled` with `done=counters.trials_done`, `total=counters.trials_total`;
   - `succeeded`, `budget_exceeded` → `run_finalized` with `passed=settlement.passed`, `total=settlement.total`;
   - `failed` → nothing here (`fail` wrote `run_failed`).
   Then, when `final in ("succeeded", "budget_exceeded")`, `config.auto_insights`, `counters.failed >= 3` and
   `has_handler(INSIGHTS)` (D-150): publish `EvalJobPayload(job_id=sha256(f"{run_id}:insights")[:32],
   owner=run.owner, fairness=fairness_key(run.owner), ref_id=run_id)` on `INSIGHTS` with
   `idempotency_key=job_id`, `correlation_id=run_id`, `priority=EVAL_PRIORITY`.
4. After commit: `metrics.record_eval_run(status=final)`; `log_events.run_settled(run_id, status=final,
   partial=partial, passed=settlement.passed, total=settlement.total, seconds=<ended_at − started_at or 0>)`;
   `await progress.settled(run, final, partial, settlement)` (OPS-010, app event `eval_run_settled`); `await
   stats.on_settled(run, settlement)`. A wand assist is never started (D-150).

Algorithm of `fail(run_id, *, reason)`, in this order: (1) `await log.write(run_id, "run_failed",
reason=reason[:300])`; (2) `await outbox.cancel_aggregate(run_id)` to stop sibling shards; (3) `await
self.settle(run_id, final="failed", error=reason)`. `settle` takes the keyword `error: str | None = None` and stores
it in the `error` column in its step 3 `set_status` call. `fail` does not set the status itself.

**Cancel** — `RunPipeline.cancel(run_id: str, *, user_id: str) -> None` in `pipeline.py`:

1. `with run_stamps(…, stage="cancel")`.
2. `moved = await ledger.set_status(run_id, "cancelling", when=["queued", "preparing", "running"])`; return when
   not `moved` (already finalizing, cancelling or settled: cancel is a no-op, 05 answers with the current run).
3. `await log.write(run_id, "cancel_requested", user=user_id)`.
4. `claimed = await outbox.processing_count(run_id)`; `await outbox.cancel_aggregate(run_id)` (sets every running
   handler's token on every pod via the broker, then marks pending and processing rows `cancelled`).
5. `claimed == 0` → `await finalizer.settle(run_id, final="cancelled")` now (D-138: "sets cancelled at once").
6. `claimed > 0` → `await outbox.publish(FINALIZE, run_id, EvalFinalizePayload(…), correlation_id=run_id,
   idempotency_key=run_id, deliver_at=utc_now() + timedelta(seconds=CANCEL_FINALIZE_DELAY_S),
   priority=EVAL_PRIORITY)`; the running shards stop within one trial-task cancellation (OPS-007) and finalize writes
   the partial summary (D-138). The previous finalize row, if any, was cancelled by step 4; the idempotent publish
   starts it over (`OutboxService.publish` docstring: "a row that ended starts over").

**Dead letters** — `RunPipeline.dead_lettered(event, ctx, error)` (registered as `on_dead_letter` of prepare, shard
and finalize in OPS-004): `await finalizer.fail(event.aggregate_id, reason=f"{event.event_type} failed after
{event.attempts + 1} attempts: {error[:240]}")`. The outbox calls it with a `HandlerContext` without token
(`outbox/services/error_policy.py:OutboxErrorPolicy.dead_lettered`, confirmed); its own failure is logged by the
outbox and never raised.

**Tests.** NEW `tests/evals/services/pipeline/test_finalize.py`:

- `test_succeeded_settles_once`: run `running`, all shards done → status `succeeded`, `summary` stored, `ended_at`
  set, one `run_finalized` event (`passed`, `total` from the fake settlement), one `eval_run_settled` progress call;
  handling the event again changes nothing.
- `test_partial_when_trials_missing`: `trials_done=40 < trials_total=45` → `partial is True`.
- `test_budget_exceeded_status`: counters `spent_usd=5.5 > budget_usd=5.0` → `budget_exceeded`, `partial is True`.
- `test_auto_insights`: 3 failed trials, `auto_insights=True`, handler registered → one `evals.insights` publish
  with `ref_id == run_id` and a deterministic `job_id`; with 2 failed trials → none; handler not registered → none.
- `test_cancelling_becomes_cancelled`: status `cancelling` → `cancelled`, event `run_cancelled` with `done`/`total`.
- `test_fail_cancels_siblings`: `fail(run, reason="x")` → status `failed`, `error == "x"`, `cancel_aggregate` called,
  events `run_failed` then nothing else, settled event emitted with `status == "failed"`.
- NEW `tests/evals/services/pipeline/test_cancel.py`:
  - `test_cancel_without_claims_settles_now`: `processing_count == 0` → status `cancelled` immediately, settled event
    emitted, no finalize published.
  - `test_cancel_with_claims_defers_finalize`: `processing_count == 2` → finalize published with
    `deliver_at ≈ now + 10 s` and `idempotency_key == run_id`; status `cancelling`.
  - `test_cancel_settled_run_is_noop`: status `succeeded` → no event, no outbox call.
  - `test_cancel_logs_user`: event `cancel_requested` with `params == {"user": "u1"}`.
- NEW `tests/evals/services/pipeline/test_dead_letter.py::test_shard_dead_letter_fails_run`: drive a shard whose handler
  always raises through 3 attempts on the in-memory outbox → run `failed`, `error` starts with `"evals.shard failed
  after 3 attempts"`.

**Acceptance.** `.venv/bin/pytest -q tests/evals/services/pipeline/test_finalize.py tests/evals/services/pipeline/test_cancel.py tests/evals/services/pipeline/test_dead_letter.py`

**Done when.** [ ] idempotent finalize · [ ] guarded status moves only · [ ] cancel immediate without claims,
deferred finalize with claims · [ ] dead letters fail the run · [ ] auto-insights rule · [ ] tests green.

---

### OPS-009 — Budgets and kill switches (E-1 part 6)

**Goal.** The per-run budget and token cap (D-139, D-141), the 80 % warning, the pre-flight daily and monthly caps
(D-140) and the global pause (D-142), each in one place.

**Depends on.** OPS-005, OPS-010.

**Files.**

1. NEW `Pkg/evals/services/pipeline/budget.py` (budget 180 lines):

```python
class BudgetGuard:
    def __init__(self, *, ledger: RunLedger, spend: SpendReader, log: RunLog, progress: ProgressPublisher,
                 config: EvalsConfig) -> None: ...

    def exhausted(self, counters: RunCounters) -> bool:
        """True when the run spent more than its budget (budget_usd > 0) or more tokens than evals.max_tokens_per_run."""
        return (counters.budget_usd > 0 and counters.spent_usd > counters.budget_usd) or (
            counters.spent_tokens > self._config.max_tokens_per_run)

    async def after_trial(self, run: EvalRunRow, counters: RunCounters) -> None:
        """The 80 % warning once (D-139) and the exceeded line once."""

    async def preflight(self, *, owner: str, estimate_usd: float, budget_usd: float) -> None:
        """05's start_run calls this after the concurrent-runs check (03 §3.2 order). Raises the reader errors of
        D-140 in this order: budget_too_small, daily_budget_exceeded, monthly_budget_exceeded."""
```

   `after_trial` algorithm:
   1. `share = counters.spent_usd / counters.budget_usd` when `counters.budget_usd > 0` else `0.0`.
   2. When `share >= config.budget_warning_share` and not exhausted: `seq = await ledger.append_event_once(run_id,
      level="warning", code="budget_warning", params={"share": round(share * 100), "spent": f"{spent:.2f}",
      "budget": f"{budget:.2f}"})`; when `seq is not None` (first time): `log_events.budget_warning(...)` and `await
      progress.publish(run_id, type_="budget_warning", force=True)` (not throttled, 03 §7.1).
   3. When `exhausted(counters)`: `seq = await ledger.append_event_once(run_id, level="warning",
      code="budget_exceeded", params={"spent": f"{spent:.2f}", "budget": f"{budget:.2f}"})`; when first:
      `log_events.budget_exceeded(run_id, spent_usd=…, budget_usd=…, tokens=counters.spent_tokens)`. No status change
      here: finalize sets `budget_exceeded` (D-139).

   `preflight` algorithm (`reader_error` from `adk_agentic_toolkit.messages.sentences`, error classes from 05's error
   imports):
   1. `budget_usd > 0 and estimate_usd > budget_usd` → `raise reader_error(UnprocessableError, "evals.budget_too_small",
      estimate=f"{estimate_usd:.2f}", budget=f"{budget_usd:.2f}")`.
   2. `day = await spend.owner_spend_since(owner, utc_now() - timedelta(hours=24))`; `day + estimate_usd >
      config.daily_budget_usd_per_user` → `ConflictError`, `"evals.daily_budget_exceeded"`,
      `budget=f"{config.daily_budget_usd_per_user:.2f}"`.
   3. `month_start = utc_now().replace(day=1, hour=0, minute=0, second=0, microsecond=0)`; `total = await
      spend.total_spend_since(month_start)`; `total + estimate_usd > config.monthly_budget_usd` → `ConflictError`,
      `"evals.monthly_budget_exceeded"`, `budget=f"{config.monthly_budget_usd:.2f}"`.

2. `SpendReader` port (in `models/pipeline.py`) and its SQL in `DatabaseRunLedger`:
   `owner_spend_since(owner, since)` = `SELECT COALESCE(SUM(spent_usd), 0) FROM eval_runs WHERE owner = :owner AND
   created_at >= :since`; `total_spend_since(since)` = the same without the owner filter. Spend is attributed to a
   run's creation time (a run started yesterday counts entirely in yesterday's window).

3. `append_event_once` SQL (OPS-005 file): in one transaction, lock the run row — PostgreSQL: `SELECT run_id FROM
   eval_runs WHERE run_id = :run_id FOR UPDATE` (`.with_for_update()`); SQLite: no clause (single writer) — then
   `SELECT 1 FROM eval_run_events WHERE run_id = :run_id AND code = :code LIMIT 1`; when found return `None`; else
   `append_event(...)` and return its seq.

4. NEW `Pkg/evals/services/pipeline/switches.py` (budget 90 lines):

```python
class KillSwitches:
    def __init__(self, *, outbox: OutboxPort, log: RunLog, config: EvalsConfig) -> None: ...
    def running(self) -> bool:
        """evals.running (D-142): read from the live config object each call."""
    async def requeue_shard(self, payload: EvalShardPayload) -> None: ...
    async def requeue_finalize(self, payload: EvalFinalizePayload) -> None: ...
```

   `requeue_shard`: `n = payload.pause_count + 1`; publish `payload.model_copy(update={"pause_count": n})` on `SHARD`
   with `idempotency_key=f"{run_id}:shard:{shard}:p{n}"`, `deliver_at=utc_now() + timedelta(seconds=PAUSED_REQUEUE_S)`,
   `priority=EVAL_PRIORITY`; then `await log.write_once(run_id, "run_paused")` (OPS-010; one line per run).
   `requeue_finalize`: same with `idempotency_key=f"{run_id}:p{n}"`. The handler then returns normally (its row is
   `processed`); nothing else happens (D-142).

**Tests.** NEW `tests/evals/services/pipeline/test_budget.py`:

- `test_exhausted_by_usd` / `test_exhausted_by_tokens` / `test_zero_budget_means_unlimited_usd`.
- `test_warning_once`: two `after_trial` calls at 85 % → one `budget_warning` event with `params == {"share": 85,
  "spent": "4.25", "budget": "5.00"}` and one `budget_warning` progress publish.
- `test_exceeded_once`: two calls at 110 % → one `budget_exceeded` event.
- `test_preflight_order`: estimate 6 > budget 5 → `evals.budget_too_small` even when daily is also exceeded; estimate
  1 with 49.5 spent today → `evals.daily_budget_exceeded`; estimate 1 with 999.5 spent this month by all users →
  `evals.monthly_budget_exceeded`; estimate 1 with nothing spent → no error.
- NEW `tests/evals/services/pipeline/test_switches.py`: `test_requeue_shard_delayed` — publish with `deliver_at ≈ now +
  60 s`, `pause_count == 1`, key `r:shard:0:p1`; `test_run_paused_logged_once` — two requeues → one `run_paused`.

**Acceptance.** `.venv/bin/pytest -q tests/evals/services/pipeline/test_budget.py tests/evals/services/pipeline/test_switches.py`

**Done when.** [ ] `exhausted` rule exact · [ ] warning and exceeded lines once per run · [ ] pre-flight order and
error keys exact · [ ] pause re-queues with +60 s · [ ] tests green.

---

### OPS-010 — Run-log writer and progress publisher (E-5 feedback layer; writer of E-8)

**Goal.** Run-log rows are i18n keys plus params, never free text (D-190), with the 20 codes and params of 03 §8; live
progress app events are throttled to one per run per 500 ms (D-149) and published on the **app's** bus (D-171).

**Depends on.** OPS-005.

**Files.**

1. NEW `Pkg/evals/services/pipeline/run_log.py` (budget 130 lines):

```python
#: Every run-log code with its level and the exact param names of 03 §8.
CODES: dict[str, tuple[str, tuple[str, ...]]] = {
    "run_queued": ("info", ("cases", "trials", "version")),
    "run_prepared": ("info", ("version", "fingerprint", "shards")),
    "shard_started": ("info", ("shard", "shards")),
    "shard_finished": ("info", ("shard", "shards", "done")),
    "shard_retried": ("warning", ("shard", "attempt")),
    "trial_errored": ("warning", ("case", "trial", "kind")),
    "grader_failed": ("warning", ("grader", "count")),
    "judge_unavailable": ("warning", ("count",)),
    "fixture_missing": ("warning", ("tool", "case")),
    "sandbox_blocked": ("info", ("tool", "case")),
    "model_substituted": ("warning", ("case", "trial", "model", "actual")),
    "budget_warning": ("warning", ("share", "spent", "budget")),
    "budget_exceeded": ("warning", ("spent", "budget")),
    "cancel_requested": ("info", ("user",)),
    "run_paused": ("warning", ()),
    "run_cancelled": ("info", ("done", "total")),
    "run_failed": ("error", ("reason",)),
    "run_finalized": ("info", ("passed", "total")),
    "insights_ready": ("info", ("count",)),
    "template_drift": ("warning", ("version",)),
}


class RunLog:
    def __init__(self, ledger: RunLedger) -> None: ...

    async def write(self, run_id: str, code: str, **params: JsonValue) -> int:
        """Append one run-log row. Raises ValueError when *code* is unknown or the param names differ from CODES."""

    async def write_once(self, run_id: str, code: str, **params: JsonValue) -> int | None:
        """The same through ledger.append_event_once: at most one row of *code* per run."""
```

   `write` checks `set(params) == set(CODES[code][1])`, then `await ledger.append_event(run_id,
   level=CODES[code][0], code=code, params=params)`. The level of every row is the table's; nothing else is stored
   (`message_key` is set by the ledger). `shard_finished` is written by `ledger.finish_shard` with the same level and
   params (OPS-005); `budget_warning`/`budget_exceeded` go through `write_once`. The display numbers `shard` and `trial`
   are 1-based (`shard + 1`, `trial_index + 1`); `case` is the first 8 characters of the case id.

2. NEW `Pkg/evals/services/pipeline/progress.py` (budget 170 lines):

```python
class ProgressSink(Protocol):
    """The app's event bus as the pipeline publishes on it (composition root: over components.stores.app_events)."""
    async def publish(self, owner: str, event_type: str, data: JsonObject) -> None: ...


class ProgressPublisher:
    def __init__(self, *, ledger: RunLedger, sink: ProgressSink, interval_ms: int,
                 clock: Callable[[], float] = time.monotonic) -> None: ...

    async def publish(self, run_id: str, *, last: EvalTrialBrief | None = None,
                      type_: str = "progress", force: bool = False) -> None:
        """EvalProgressEvent for the run's current counters; at most one per run per interval unless *force*."""

    async def settled(self, run: EvalRunRow, status: str, partial: bool, settlement: RunSettlement) -> None:
        """EvalRunSettledEvent, once per run, never throttled."""
```

   Throttle algorithm (per pod): `self._last_at: dict[str, float]`, `self._pending: dict[str, EvalTrialBrief | None]`.
   On `publish(run_id, last=…)` without `force`: store `last` in `_pending`; when `clock() - _last_at.get(run_id, -inf)
   < interval_ms / 1000` → schedule (once per run) a delayed flush task `asyncio.create_task(self._flush_later(run_id,
   delay))` with `delay` = the remaining time, and return; else flush now. `_flush(run_id)`: read `counters =
   await ledger.counters(run_id)` (always the latest counters, D-149), build `EvalProgressEvent(type=type_,
   run_id=…, agent_id=run.agent_id or "", dataset_id=run.dataset_id, purpose=run.purpose, status=counters.status,
   done=counters.trials_done, total=counters.trials_total, passed=…, failed=…, errored=…,
   spent_usd=counters.spent_usd, budget_usd=counters.budget_usd, shards_done=…, shards_total=…, last=<pending>,
   at=utc_now())`, `await sink.publish(run.owner, EVAL_PROGRESS, event.model_dump(mode="json", by_alias=True))`, set
   `_last_at[run_id] = clock()`. `force=True` flushes immediately and resets the timer. `settled` publishes
   `EvalRunSettledEvent(...)` under `EVAL_RUN_SETTLED` and drops the run's throttle state. A sink failure is logged
   (`eval_progress_publish_failed`) and never raised (progress must not fail a trial).

3. NEW `Pkg/agent_bootstrap/factory/eval_progress.py` (budget 40 lines): `class AppEventProgress` implementing
   `ProgressSink` over the **app agent's** `components.stores.app_events` (`AppEventBus.publish(user_id, AppEvent(
   event_type=event_type, data=data))` — signature confirmed in `Pkg/app_events/models/ports.py`). 05's `build_evals`
   passes it to `RunPipeline`; the sandbox's own bus is never used (D-171).

**Tests.**

- NEW `tests/evals/services/pipeline/test_run_log.py`: `test_codes_match_contract` (the 20 keys equal 03's
  `EvalRunEventCode` literal values, read with `typing.get_args`); `test_params_checked` (missing/extra param →
  `ValueError`); `test_level_from_table` (`write(run, "run_failed", reason="x")` stores level `error`);
  `test_messages_exist` — for every code, `evals.log.<code>` exists in `Pkg/evals/messages.en.yaml` and
  `messages.fr.yaml`, and every `{param}` placeholder of the EN and FR text names a param of `CODES` (parse the
  ICU-style placeholders with the regex `\{(\w+)`).
- NEW `tests/evals/services/pipeline/test_progress.py` (fake clock and fake sink):
  - `test_throttled_to_interval`: 10 publishes within 100 ms → 1 immediate event, then exactly 1 flushed after the
    500 ms interval carrying the latest counters and the last brief.
  - `test_force_not_throttled`: `type_="budget_warning", force=True` right after a progress event → published.
  - `test_settled_once_and_camel_case`: `settled(...)` publishes `eval_run_settled` with keys `runId`, `passRate`,
    `baselineRunId`.
  - `test_sink_failure_swallowed`: sink raises → `publish` returns normally.

**Acceptance.** `.venv/bin/pytest -q tests/evals/services/pipeline/test_run_log.py tests/evals/services/pipeline/test_progress.py`

**Done when.** [ ] 20 codes with exact params and levels · [ ] no free text stored · [ ] 500 ms throttle with latest
counters · [ ] app bus only · [ ] tests green.

---
### OPS-011 — `evalRun` server key, memory and listing exclusions, Phoenix `-evals` project (E-3, E-6 traces)

**Goal.** A client can never set `agentVersion` or `evalRun` (D-183); an eval turn never recalls memory and an eval
session never appears in memory search, `/v1/sessions` or analytics; eval spans land in the Phoenix project
`<app_id><project_suffix>-evals` (D-184). With the sandbox (D-172) none of these sessions reach the app's stores;
these rules are defence in depth and also protect the CLI `eval` path, which still runs on the app's stores.

**Depends on.** OPS-001.

**Files.**

1. CHANGED `Pkg/common/metadata.py`: add, after `PLACED_ON_KEY`:

```python
#: The agent version a turn runs (set by the evals sandbox, D-183).
AGENT_VERSION_KEY = "agentVersion"
#: The eval run a turn belongs to (set by the evals shard, D-183): memory recall off, hidden from listings.
EVAL_RUN_KEY = "evalRun"
```

   and `SERVER_KEYS = frozenset({"phase", "brief", "placed_on", AGENT_VERSION_KEY, EVAL_RUN_KEY})` (the constants move
   above `SERVER_KEYS`). The existing refusal path (`SERVER_KEYS.intersection(bag)` at lines 136 and 235) then refuses
   a client bag that carries either key; 05's `TrialRunner` sets both in the metadata it passes to
   `chat_stream(metadata=…)` through the server-side constructor of `TurnMetadata` (the one that already accepts
   `phase`/`brief`; confirm with `grep -n "SERVER_KEYS" -n Pkg/common/metadata.py`).

2. CHANGED `Pkg/sessions/infra/transcript_memory_adk.py`, `DatabaseMemoryService.search_memory`: first statement
   `if current_traffic_class() == "eval": return SearchMemoryResponse()` (recall off for every eval turn, D-183).
   In `search(...)`, add the filter `col(ChatMessageRow.session_id).not_like("eval-%")` to the statement (an eval
   session, named by D-034, is never a memory source).

3. CHANGED the session listing behind `GET /v1/sessions` (`sessions.list(...)` in `Pkg/sessions/api/routes.py:36`;
   follow it with `grep -rn "async def list(" Pkg/sessions/services` to the query on the session index) and the
   analytics queries (`grep -rln "session_index" Pkg/agent_bootstrap/api/services | xargs grep -ln "analytics\|stats"`):
   add the same `not_like("eval-%")` filter on the session id column. Add one test per changed query.

4. CHANGED `Pkg/infrastructure/observability/telemetry.py`: `_build_provider` installs, after `ContextStamp()`, a
   `LaneRouter` span processor instead of the single `BatchSpanProcessor`:

```python
class LaneRouter(SpanProcessor):
    """Sends a span whose ``toolkit.traffic_class`` attribute is "eval" to the evals project's exporter, every other
    span to the production exporter (D-184). Both are BatchSpanProcessors on the same OTLP endpoint."""

    def __init__(self, prod: SpanProcessor, evals: SpanProcessor) -> None: ...
    def on_start(self, span, parent_context=None) -> None: ...      # nothing
    def on_end(self, span: ReadableSpan) -> None:
        target = self._evals if (span.attributes or {}).get("toolkit.traffic_class") == "eval" else self._prod
        target.on_end(span)
    def shutdown(self) -> None: ...                                 # both
    def force_flush(self, timeout_millis: int = 30000) -> bool: ... # both


class ResourceSwap(SpanExporter):
    """Exports spans under another resource: the same spans, ``openinference.project.name`` = the evals project."""

    def __init__(self, inner: SpanExporter, resource: Resource) -> None: ...
    def export(self, spans: Sequence[ReadableSpan]) -> SpanExportResult:
        return self._inner.export([_with_resource(span, self._resource) for span in spans])
```

   `_with_resource(span, resource)` returns `ReadableSpan(name=span.name, context=span.context, parent=span.parent,
   resource=resource, attributes=span.attributes, events=span.events, links=span.links, kind=span.kind,
   status=span.status, start_time=span.start_time, end_time=span.end_time,
   instrumentation_scope=span.instrumentation_scope)`. The evals resource is `Resource.create({"service.name":
   service_name, "openinference.project.name": project_name + "-evals"})`. Both classes live in NEW
   `Pkg/infrastructure/observability/lanes.py` (budget 90 lines) because `telemetry.py` imports OpenTelemetry lazily;
   `_build_provider` imports `lanes` inside its `try` block. The sandbox's own `start_tracing` call is a no-op (the
   provider is process-global; confirmed: `setup_tracing` returns the existing `_provider`), so routing by the stamp
   is what separates eval spans, in-process and in the eval worker alike.

**Tests.**

- CHANGED `tests/common/test_metadata.py` (or the file asserting `SERVER_KEYS`): `test_eval_keys_refused` — a client
  bag `{"evalRun": "x"}` is refused with the existing error; same for `agentVersion`.
- NEW `tests/sessions/infra/test_memory_eval_exclusion.py`: `test_eval_lane_recalls_nothing` (a user with messages;
  inside `eval_traffic()` `search_memory` returns no memories; outside, it returns them); `test_eval_sessions_not_a_source`
  (messages only in session `eval-12345678-…` → outside the lane, nothing recalled).
- NEW `tests/sessions/api/test_list_excludes_eval.py`: two sessions `s1` and `eval-aaaaaaaa-bbbbbbbb-0` of one user →
  `GET /v1/sessions` returns only `s1`.
- NEW `tests/infrastructure/observability/test_lanes.py` (`pytest.importorskip("opentelemetry.sdk")`): with two
  `InMemorySpanExporter`s wrapped as the router's targets (the evals one through `ResourceSwap`), a span started inside
  `bound_contextvars(traffic_class="eval")` lands in the evals exporter with resource attribute
  `openinference.project.name == "app-evals"`; a span outside lands in the prod exporter with `"app"`.

**Acceptance.** `.venv/bin/pytest -q tests/common tests/sessions tests/infrastructure/observability`

**Done when.** [ ] two server keys · [ ] memory recall off in the eval lane and `eval-%` excluded · [ ] listings and
analytics exclude `eval-%` · [ ] eval spans routed to `-evals` · [ ] tests green.

---

### OPS-012 — Trace bundle writer, full capture for eval sessions, artifact copy (E-10 format, D-194, D-199)

**Goal.** Each trial writes one gzipped `eval.trace_bundle/v1` JSON at `evals/runs/{run_id}/{trial_id}.json.gz` with
every capped field marked `truncated` (D-194), and the sandbox's artifacts are copied before disposal (D-199).

**Depends on.** OPS-003 (log event), 03 §2.15 wire models (05 writes `evals/models/api/bundle.py`).

**Full capture.** The sandbox run overlay (SBX-003) sets `transcript.steps.thinking_max_chars`,
`transcript.steps.args_max_chars` and `transcript.steps.output_max_chars` to `evals.bundle_max_chars` (20000), so the
sandbox's `turn_steps` (which 05's `TrialRunner` reads to build `steps`) hold up to 20000 characters per field.
Production caps (`Pkg/sessions/config/config.py:TranscriptStepsConfig`, 4000/2000/2000) are unchanged because only
the sandbox instance reads the overlay.

**Files.**

1. NEW `Pkg/evals/helpers/capping.py` (budget 70 lines):

```python
def cap_text(text: str, max_chars: int) -> tuple[str, bool]:
    """``(text[:max_chars], True)`` when longer, else ``(text, False)``."""


def cap_json(value: JsonValue, max_chars: int) -> tuple[JsonValue, bool]:
    """A string is cut with cap_text. A dict or list whose canonical JSON (D-032) is longer than *max_chars* becomes
    the string ``canonical[:max_chars]``; otherwise it is returned unchanged. Numbers, booleans and null are unchanged."""


def cap_args(args: JsonObject | None, max_chars: int) -> tuple[JsonObject | None, bool]:
    """Arguments stay an object: when their canonical JSON is longer than *max_chars* they become
    ``{"_truncated": canonical[:max_chars]}``."""
```

2. NEW `Pkg/evals/services/pipeline/bundles.py` (budget 220 lines):

```python
BUNDLE_PREFIX = "evals/runs/"
INLINE_TEXT_KINDS = frozenset({"chart", "diagram", "markdown", "text"})
INLINE_TEXT_MAX = 200_000


def bundle_key(run_id: str, trial_id: str) -> str:
    return f"{BUNDLE_PREFIX}{run_id}/{trial_id}.json.gz"


def artifact_key(run_id: str, trial_id: str, filename: str) -> str:
    return f"{BUNDLE_PREFIX}{run_id}/{trial_id}/artifacts/{filename}"


class BundleWriter:
    def __init__(self, storage: BlobStorage | None, *, max_chars: int, artifact_max_bytes: int) -> None: ...
    async def write(self, outcome: TrialOutcome) -> str | None: ...


class BundleReader:
    def __init__(self, storage: BlobStorage | None) -> None: ...
    async def read(self, key: str) -> EvalTraceBundle | None:
        """The stored bundle, or None when storage is off or the key is gone (retention)."""
```

   `BlobStorage` is a Protocol in `models/pipeline.py` with `put(key, data, content_type, metadata=None)`, `get(key) ->
   tuple[bytes, str]`, `delete(key)`, `exists(key) -> bool` — the shape of
   `Pkg/artifacts/models/ports.py:StorageBackend` (confirmed); the composition root passes the **app's**
   `components.artifacts.storage` (`ArtifactService.storage`, confirmed property) or `None` when the app keeps no
   artifacts.

   `write(outcome)` algorithm:
   1. `run_id, trial_id = outcome.trial.run_id, outcome.trial.trial_id`; return `None` (log
      `eval_bundle_skipped`, reason `no_storage`) when storage is `None`.
   2. Steps: for each step, `args, t1 = cap_args(step.args, max_chars)`, `result, t2 = cap_json(step.result,
      max_chars)`, `thinking, t3 = cap_text(step.thinking, max_chars)`; `truncated = step.truncated or t1 or t2 or t3`.
      Count `truncated_fields` (number of capped fields).
   3. Artifacts (D-199), in order: for each `a in outcome.artifacts`: `info = EvalTrialArtifact(name=a.name,
      filename=a.filename, media_type=a.media_type, kind=a.kind, size_bytes=len(a.data), text=None, url=None)`; when
      `a.kind in INLINE_TEXT_KINDS`, decode UTF-8 (errors → no inline text) and when `len(text) <= INLINE_TEXT_MAX`
      set `text`; when `len(a.data) <= artifact_max_bytes`: `await storage.put(artifact_key(...), a.data,
      a.media_type, metadata={"run_id": run_id, "trial_id": trial_id})`, set `url =
      f"/v1/evals/runs/{run_id}/trials/{trial_id}/artifacts/{a.name}"` and append the key to
      `outcome.trial.trace["artifact_keys"]` (a list created when missing). `outcome.output.artifacts` and
      `outcome.trial.trace["artifacts"]` are set to the list of `info` dumps (snake_case for the trace column).
   4. `bundle = EvalTraceBundle(run_id=…, trial_id=…, trial_index=…, case=outcome.case, agent=outcome.agent,
      steps=<capped>, model_calls=outcome.model_calls, output=outcome.output, intents=outcome.intents,
      grades=[EvalBundleGrade from each score], errors=outcome.errors, agent_error_kind=…, cost=EvalBundleCost(usd=
      trial.usd, prompt_tokens=…, completion_tokens=…, model_calls=…), timings=EvalBundleTimings(started_at=…,
      ended_at=…, seconds=trial.seconds), turns=outcome.turns, redacted=False)`. `EvalBundleGrade` maps each
      `EvalScoreRow`: `grader_id`, `name`, `value`, `passed`, `reasons`, `rationale` = `details.get("rationale")`
      when a string else `None`, `judge_ref`, `error_kind`. Prompt/completion token counts and model-call count come
      from `trial.cost` (`prompt_tokens`, `completion_tokens`, `model_calls` keys, 04 §3.4).
   5. `data = gzip.compress(bundle.model_dump_json(by_alias=True).encode("utf-8"))`; `key = bundle_key(...)`;
      `await storage.put(key, data, "application/gzip", metadata={"run_id": run_id, "trial_id": trial_id,
      "format": "eval.trace_bundle/v1"})`.
   6. `log_events.bundle_written(run_id, trial_id=…, key=key, bytes=len(data), truncated_fields=n)`; return `key`.
   7. Any exception from `storage.put` → `logger.warning("eval_bundle_write_failed", …)`; return `None` (the trial is
      still written with `bundle_ref = None`; `has_bundle` is then false in 03 §2.9).

   `read(key)`: `data, _ = await storage.get(key)` → `EvalTraceBundle.model_validate_json(gzip.decompress(data))`;
   `FileNotFoundError`/`KeyError`/any storage "not found" error (check with `await storage.exists(key)` first) →
   `None`.

**Tests.** NEW `tests/evals/helpers/test_capping.py`: `test_text_cut`, `test_short_unchanged`, `test_object_args_cut`
(`{"q": "x" * 30000}` with max 20000 → `{"_truncated": <20000 chars>}`, flag true), `test_list_result_cut`.

NEW `tests/evals/services/pipeline/test_bundles.py` (an in-memory `BlobStorage` fake):

- `test_key_and_gzip_roundtrip`: write → key `evals/runs/<run>/<trial>.json.gz`; `gzip.decompress` gives JSON whose
  `format == "eval.trace_bundle/v1"`, keys camelCase (`trialId`, `modelCalls`, `agentErrorKind`), `redacted is False`.
- `test_schema_validates`: the stored JSON validates with `EvalTraceBundle.model_validate_json`.
- `test_caps_and_truncated_flag`: a step with 30000-char thinking → stored thinking length 20000 and
  `truncated is True`; another short step keeps `truncated is False`.
- `test_artifact_copy_and_inline`: a 10-byte chart JSON artifact → copied under
  `evals/runs/<run>/<trial>/artifacts/chart.json`, `url` set, `text` inlined; a 6 MiB PNG → not copied (`url is
  None`), `size_bytes` recorded; `trial.trace["artifact_keys"]` lists only the copied key.
- `test_storage_failure_returns_none`: `put` raises → `write` returns `None`, no exception.
- `test_reader_missing_key`: `read("evals/runs/x/y.json.gz")` on empty storage → `None`.

**Acceptance.** `.venv/bin/pytest -q tests/evals/helpers/test_capping.py tests/evals/services/pipeline/test_bundles.py`

**Done when.** [ ] bundle key and gzip format exact · [ ] three capped fields with `truncated` · [ ] artifacts ≤ 5 MiB
copied, text ≤ 200000 inlined · [ ] storage failure never fails a trial · [ ] tests green.

---
### SBX-001 — `@tool(effects=…)`, every tool annotated, `scripts/check_tool_effects.py` (S-2, D-163)

**Goal.** Every tool says what it does to the world; the sandbox gate decides from that flag alone; CI fails on a tool
without it.

**Depends on.** Nothing.

**Meaning of the values (binding for every annotation below and every future tool).**

| Value | Meaning | Gate (SBX-004) |
|---|---|---|
| `none` | Changes nothing outside the turn's own session workspace: pure computation, the session's plan/mode/questions/notebook, and the session's own documents, charts, diagrams and artifacts. | runs |
| `read` | Reads data (the session's documents and index, the agent's skills and references, a provider or source of data) and changes nothing. | runs; answered from a cassette when the dataset replays it |
| `write` | Changes durable state shared beyond the session: agents, projects, skills, schedules, project memory, a system of record (a ledger, a CRM). | intent, never runs |
| `external` | Acts on the world outside the app: submits, sends, notifies, calls a third party with a side effect. | intent, never runs |
| `unknown` | Default; treated as `external`. Refused by the CI check. | intent |

**Files.**

1. CHANGED `Pkg/tools/models/dto.py`: `ToolEffects = Literal["none", "read", "write", "external", "unknown"]` (module
   level, exported from `Pkg/tools/__init__.py`); `ToolDefinition` gains, after `writes`:
   `effects: ToolEffects = "unknown"  # what a call does to the world (D-163); "unknown" is gated as "external"`.
   Note: `writes` (refused in planning mode) is unrelated and unchanged.
2. CHANGED `Pkg/tools/services/decorator.py`, `tool(...)`: new keyword-only parameter `effects: ToolEffects =
   "unknown"` after `summary`; add `"effects": effects` to `options`; docstring line: `effects: What a call does to
   the world — none, read, write, external (D-163); the sandbox gates on it.`
3. CHANGED `Pkg/tools/services/client.py`, `client_tool`: pass `effects="external"` to the inner `tool(...)` call (a
   client tool acts in the user's app; in the sandbox `FakeClient` answers it, SBX-004).
4. CHANGED `Pkg/tools/services/agent_tool.py`: the `options` dict of `agent_tool` and of the agent-file loader
   (`_declared` / `definition_for` callers in the same file) gets `"effects": "none"` — an agent's own tools are gated
   one by one when it calls them.
5. Annotations — add `effects="<value>"` as the last keyword of each `@tool(...)` (75 decorators):

| File:line (decorator) | Tool | effects | Why |
|---|---|---|---|
| `Pkg/agent_bootstrap/runtime/source_search.py:139` | `read_<source>` | `read` | reads an MCP source through `SourceCaller` |
| `Pkg/collab/tools/carry_tools.py:90` | `carry_read` | `read` | reads an uploaded file; "Writes nothing" |
| `Pkg/collab/tools/carry_tools.py:118` | `carry_write` | `none` | edits the session's own document |
| `Pkg/collab/tools/collab_document_tools.py:377` | `create_document` | `none` | session document |
| `Pkg/collab/tools/document_reads.py:79` | `read_document` | `read` | |
| `Pkg/collab/tools/editor_structure_tools.py:34` | `editor_delete_block` | `none` | session document |
| `…/editor_structure_tools.py:51` | `editor_move_block` | `none` | |
| `…/editor_structure_tools.py:104` | `editor_replace_section` | `none` | |
| `…/editor_structure_tools.py:128` | `editor_insert_section` | `none` | |
| `Pkg/collab/tools/editor_tools.py:81` | `editor_validate` | `read` | runs checks, changes nothing |
| `…/editor_tools.py:179` | `editor_read` | `read` | |
| `…/editor_tools.py:220` | `editor_edit_text` | `none` | |
| `…/editor_tools.py:249` | `editor_replace_block` | `none` | |
| `…/editor_tools.py:265` | `editor_insert_blocks` | `none` | |
| `…/editor_tools.py:289` | `editor_resolve_suggestions` | `none` | |
| `Pkg/collab/tools/slides_edit_tools.py:294` | `slides_add_element` | `none` | |
| `…/slides_edit_tools.py:347` | `slides_update_element` | `none` | |
| `…/slides_edit_tools.py:379` | `slides_resolve_suggestions` | `none` | |
| `Pkg/collab/tools/slides_fill_tools.py:303` | `slides_fill` | `none` | |
| `Pkg/collab/tools/slides_slide_tools.py:95` | `slides_add_slide` | `none` | |
| `…/slides_slide_tools.py:148` | `slides_update_slide` | `none` | |
| `…/slides_slide_tools.py:163` | `slides_delete` | `none` | |
| `…/slides_slide_tools.py:173` | `slides_reorder` | `none` | |
| `…/slides_slide_tools.py:249` | `slides_set_template` | `none` | |
| `Pkg/collab/tools/slides_text_tools.py:28` | `slides_replace_text` | `none` | |
| `Pkg/collab/tools/slides_tools.py:115` | `slides_read` | `read` | |
| `…/slides_tools.py:139` | `slides_comment` | `none` | a thread on the session's deck |
| `…/slides_tools.py:173` | `slides_validate` | `read` | |
| `Pkg/collab/tools/thread_tools.py:55` | `editor_comment` | `none` | |
| `…/thread_tools.py:97` | `editor_reply_thread` | `none` | |
| `…/thread_tools.py:115` | `editor_resolve_thread` | `none` | |
| `Pkg/compose/tools/compose_tool.py:216` | `compose` | `none` | writes the session's document |
| `Pkg/creation/tools/creation_tools.py:271` | `creation_form` | `none` | shows a form |
| `…/creation_tools.py:287` | `creation_choices` | `read` | lists what can be chosen |
| `…/creation_tools.py:325` | `create_entity` | `write` | creates agents, projects, skills, schedules |
| `Pkg/planner/tools/decision_tools.py:55` | `decide_plan` | `none` | session plan |
| `…/planner/tools/decision_tools.py:86` | `continue_plan` | `none` | |
| `Pkg/planner/tools/planner_tools.py:157` | `set_mode` | `none` | |
| `…/planner_tools.py:182` | `no_plan` | `none` | |
| `…/planner_tools.py:200` | `propose_plan` | `none` | |
| `…/planner_tools.py:240` | `amend_plan` | `none` | |
| `Pkg/rag/tools/search_agent.py:187` | `get_chunk_by_id` | `read` | |
| `Pkg/rag/tools/search_tools.py:174` | `search_documents` | `read` | |
| `…/search_tools.py:227` | `list_documents` | `read` | |
| `Pkg/rag/tools/selection_tool.py:63` | `read_selection` | `read` | |
| `Pkg/sessions/tools/note_tool.py:38` | `note` | `none` | session notebook; the `project` kind exists only with projects on, and `sandbox.yaml` turns projects off |
| `Pkg/sessions/tools/session_tools.py:37` | `set_session_metadata` | `none` | |
| `Pkg/skills/tools/docs_tool.py:48` | `read_reference_doc` | `read` | |
| `Pkg/skills/tools/skill_tools.py:200` | `load_skill` | `read` | |
| `Pkg/tools/tools/ask_tool.py:59` | `ask_user` | `none` | pauses for the user |
| `Pkg/tools/tools/calculate_tool.py:224` | `calculate` | `none` | |
| `Pkg/turns/tools/decision_tools.py:85` | `decide_action` | `none` | |
| `…/turns/tools/decision_tools.py:104` | `settle_questions` | `none` | |
| `Pkg/visuals/tools/chart_tools.py:59` | `load_chart` | `read` | |
| `…/chart_tools.py:70` | `save_chart` | `none` | session artifact |
| `Pkg/visuals/tools/diagram_tools.py:72` | `load_diagram` | `read` | |
| `…/diagram_tools.py:83` | `save_diagram` | `none` | |
| `Pkg/visuals/tools/image_tools.py:96` | `describe_image` | `read` | reads an image, asks a vision model |
| `examples/backends/copilot/src/copilot/tools/questionnaire_tools.py:128` | `read_question_sheet` | `read` | |
| `…/questionnaire_tools.py:153` | `answer_questions` | `none` | saves the answered workbook as a session artifact |
| `examples/backends/copilot/src/creditmemo/tools/deal_tools.py:115` | `list_deals` | `read` | desk directory |
| `…/deal_tools.py:141` | `get_deal_context` | `read` | |
| `examples/backends/copilot/src/creditmemo/tools/financial_tools.py:37` | `get_spread_financials` | `read` | |
| `…/financial_tools.py:72` | `compute_ratios` | `read` | reads the directory's spreads |
| `…/financial_tools.py:139` | `compare_to_peers` | `read` | |
| `examples/backends/copilot/src/creditmemo/tools/memo_tools.py:107` | `list_sections` | `read` | |
| `…/memo_tools.py:148` | `mark_reviewed` | `write` | records a review in `MemoLedger` |
| `…/memo_tools.py:171` | `submit_memo_for_committee` | `external` | submits to the credit committee |
| `examples/backends/copilot/src/creditmemo/tools/plan_tools.py:135` | `section_blueprint` | `none` | keeps a block on the turn |
| `…/plan_tools.py:170` | `propose_memo_plan` | `none` | session plan |
| `examples/backends/copilot/src/creditmemo/tools/pricing_tools.py:18` | `compute_raroc` | `read` | |
| `…/pricing_tools.py:75` | `check_policy_limits` | `read` | |
| `examples/backends/copilot/src/creditmemo/tools/rating_tools.py:54` | `score_internal_rating` | `read` | |
| `examples/backends/copilot/src/factsheet/tools.py:27` | `factsheet_clients` | `read` | indicators provider |
| `…/factsheet/tools.py:36` | `factsheet_load` | `read` | reads the provider, fills the session's factsheet |

   Line numbers are the decorator lines at the time of writing; locate each by tool name if they moved. The MCP
   servers in `examples/backends/copilot/src/mock_mcp/` use FastMCP's `@mcp.tool(...)` (an attribute decorator, not
   the toolkit's `tool`): they are not annotated and the check ignores them; their effect comes from the MCP
   `readOnlyHint` (SBX-007).

6. NEW `scripts/check_tool_effects.py` (budget 90 lines):

```python
"""Fail when a toolkit tool (in the package or an example backend) has no explicit ``effects=`` (D-163)."""

ROOTS = ("src/adk_agentic_toolkit", "examples/backends")
ALLOWED = {"none", "read", "write", "external"}


def problems(path: Path) -> list[str]:
    """For every function decorated with ``@tool`` or ``@tool(...)`` — the decorator is the bare name ``tool``
    (an ``ast.Name``), never an attribute such as ``mcp.tool`` — a line ``"<path>:<line>: @tool <name> has no
    explicit effects="`` when the call has no ``effects`` keyword, and ``"<path>:<line>: @tool <name> has effects=
    <value>, not one of none, read, write, external"`` when the keyword is not a string constant in ALLOWED.
    ``<name>`` is the ``name=`` keyword's source text, else the function name."""


def main() -> int:
    """Scan every ``*.py`` under ROOTS except paths with a ``tests`` or ``node_modules`` part; print each problem,
    sorted; return 1 when any, else print ``check_tool_effects: N tools annotated`` and return 0."""
```

   Add `$(PYTHON) scripts/check_tool_effects.py` to the `size-check` target of `Makefile` right after
   `scripts/check_layout.py` (line 85), so `make check` and CI run it.

**Tests.**

- NEW `tests/tools/services/test_decorator_effects.py`: `test_default_unknown` (`@tool()` → `definition_of(fn).effects
  == "unknown"`); `test_explicit` (`@tool(effects="read")` → `"read"`); `test_client_tool_external`;
  `test_agent_tool_none`.
- NEW `tests/scripts/test_check_tool_effects.py` (write temporary files under `tmp_path`):
  `test_missing_effects_reported` (exact message with line), `test_bad_value_reported` (`effects="maybe"`),
  `test_attribute_decorator_ignored` (`@mcp.tool()` → no problem), `test_bare_decorator_reported` (`@tool` without
  call → problem), `test_repo_is_clean` (`main()` on the real repo returns 0).

**Acceptance.**

```
.venv/bin/python scripts/check_tool_effects.py
.venv/bin/pytest -q tests/tools/services/test_decorator_effects.py tests/scripts/test_check_tool_effects.py
```

**Done when.** [ ] `effects` on `ToolDefinition` and `@tool` · [ ] all 75 decorators annotated as in the table ·
[ ] client and agent tools set automatically · [ ] check script in `make check` · [ ] tests green.

---

### SBX-002 — `sandbox.yaml` and the fixture content formats (S-1 part 1, D-161, D-089)

**Goal.** The sandbox overlay exactly as D-161, and one typed definition of what the JSON fixture kinds hold, so the
gate, the fake client, the replay MCP server and the providers read the same shapes.

**Depends on.** 05's `EvalsConfig` (key `sandbox`).

**Files.**

1. NEW `Pkg/evals/services/sandbox/sandbox.yaml` — exactly (D-161, path per §0.1):

```yaml
# The evaluation sandbox overlay (D-161): merged over the agent's own config for every sandbox instance.
db_url: null                 # ephemeral SQLite per sandbox instance (same db_table_prefix as the app; D-162)
rag: {provider: memory, dedup: {across_sessions: false}}
artifacts: {storage: memory}
streaming: {broker: memory}
outbox: {required: false}    # internal jobs (ingest…) run on the sandbox's own in-memory outbox
memory: {enabled: false}
projects: {enabled: false}
schedules: {enabled: false}
creation: {enabled: false}
suggestions: {enabled: false}
telemetry: {project_suffix: "-evals"}
mcp_servers: []              # replaced wholesale; re-added only as fixture/replay servers (SBX-007)
evals: {sandbox: true}
```

   Verify each key exists in `AgentConfig` (extra keys are forbidden): `rag.dedup.across_sessions`
   (`Pkg/rag/config/config.py:RagDedupConfig`), `artifacts.storage`, `streaming.broker`, `outbox.required`,
   `memory.enabled`, `projects.enabled`, `schedules.enabled`, `creation.enabled`, `suggestions.enabled`,
   `telemetry.project_suffix`, `mcp_servers`, `evals.sandbox`. Ship it as package data: add
   `"adk_agentic_toolkit/evals/services/sandbox/*.yaml"` to the package-data list in `pyproject.toml` (the same
   section that already lists `*.yaml` message files; find it with `grep -n "yaml" pyproject.toml`). Read it with
   `importlib.resources.files("adk_agentic_toolkit.evals.services.sandbox") / "sandbox.yaml"`.

2. NEW `Pkg/evals/models/fixtures_content.py` (budget 120 lines) — the inline JSON of `eval_fixtures.content`:

```python
class CassetteTool(BaseModel):
    """A tool a cassette replays, as the replay MCP server lists it (SBX-007)."""
    name: str
    description: str = ""
    input_schema: JsonObject = Field(default_factory=dict)
    read_only: bool = True


class CassetteCall(BaseModel):
    tool: str
    args: JsonObject = Field(default_factory=dict)
    result: JsonValue = None


class CassetteStub(BaseModel):
    """The scripted answer to a write/external intent (D-164): returned instead of {"status": "accepted (sandbox)"}."""
    tool: str
    response: JsonValue


class CassetteContent(BaseModel):
    """kind "cassette": recorded calls keyed by (tool, canonical args). server "" = toolkit tools; else the name of
    the MCP server (agent.yaml ``mcp_servers[].name``) it replays."""
    server: str = ""
    tools: list[CassetteTool] = Field(default_factory=list)
    calls: list[CassetteCall] = Field(default_factory=list)
    stubs: list[CassetteStub] = Field(default_factory=list)


class WorldStateContent(BaseModel):
    """kind "world_state": records an extension-owned provider reads (SBX-005), under the provider's name
    ("credit_directory", "factsheet_indicators", or a host's own), and the MCP server it may also stand for."""
    provider: str
    server: str = ""
    records: JsonObject = Field(default_factory=dict)


class ClientAnswer(BaseModel):
    tool: str
    args: JsonObject = Field(default_factory=dict)
    result: JsonValue = None
    error: str | None = None


class ClientAnswersContent(BaseModel):
    """kind "client_answers": what the user's app would answer per (client tool, canonical args) (D-167)."""
    answers: list[ClientAnswer] = Field(default_factory=list)


FIXTURE_CONTENT: dict[str, type[BaseModel]] = {
    "cassette": CassetteContent, "world_state": WorldStateContent, "client_answers": ClientAnswersContent,
}
```

   These are domain models (plain `pydantic.BaseModel`, not `ApiModel`; not paired). 05's fixture upload validates a
   JSON kind with `FIXTURE_CONTENT[kind].model_validate(content)` and answers 422 `evals.fixture_invalid` (05/03 §6) on
   a `ValidationError`.

3. NEW `Pkg/evals/helpers/canonical.py` (budget 30 lines; skip when 05 already has `canonical_json` in
   `evals/helpers/snapshot.py` — then import that one): `canonical_json(value) -> str` exactly as D-032 and
   `call_key(tool: str, args: Mapping[str, JsonValue]) -> str = f"{tool}:{canonical_json(dict(args))}"`.

**Tests.** NEW `tests/evals/services/sandbox/test_sandbox_yaml.py`:

- `test_content_is_d161`: `yaml.safe_load` of the shipped file equals the dict of D-161 key by key (13 top-level keys).
- `test_overlay_validates`: `AgentConfig.from_yaml(<tests' minimal agent.yaml>, overlays=[sandbox_yaml_path])` builds
  without error; `config.db_url is None`, `config.memory.enabled is False`, `config.rag.dedup.across_sessions is
  False`, `config.mcp_servers == []`, `config.evals.sandbox is True`.

NEW `tests/evals/models/test_fixtures_content.py`: one valid example per kind validates; `CassetteContent` without
`calls` defaults to `[]`; `call_key("t", {"b": 1, "a": "é"}) == 't:{"a":"é","b":1}'`.

**Acceptance.** `.venv/bin/pytest -q tests/evals/services/sandbox/test_sandbox_yaml.py tests/evals/models/test_fixtures_content.py`

**Done when.** [ ] `sandbox.yaml` byte content as above, shipped as package data · [ ] three content models ·
[ ] `call_key` · [ ] tests green.

---
### SBX-003 — `SandboxFactory`: build per shard, seed the snapshot, load fixtures, dispose (S-1 part 2, S-4, D-160, D-170, D-172)

**Goal.** One sealed `Agent` instance per shard (per trial for `isolation: strict`), built from the app's agent
directory with `sandbox.yaml` and a run overlay, holding a copy of the pinned agent version and its skills, the
fixtures of the shard's cases and fixture-backed extensions; thrown away at the end.

**Depends on.** SBX-001, SBX-002, SBX-004 (the gate the instance carries), OPS-012 (artifact bytes type).

**Ports added to `Pkg/evals/models/pipeline.py`:**

```python
@dataclass(frozen=True)
class AgentSnapshot:
    """What is copied into a sandbox DB (D-170): the agent row as the pinned version defines it, the version row, the
    store skills it names. Plain column dicts (snake_case), read from the app DB by evals/infra."""
    agent: JsonObject
    version: JsonObject
    skills: list[JsonObject]


@dataclass(frozen=True)
class DocumentFixture:
    fixture_id: str
    name: str
    filename: str
    media_type: str
    preparsed: bool
    data: bytes


@dataclass(frozen=True)
class SandboxFixtures:
    """Every fixture the shard's cases name, loaded once (D-170)."""
    documents: dict[str, DocumentFixture]          # by fixture_id
    cassettes: dict[str, CassetteContent]          # by fixture_id
    world_states: dict[str, WorldStateContent]     # by fixture_id
    client_answers: dict[str, ClientAnswersContent]
    cassette_fallback: bool                        # the dataset's flag (D-165)


class SandboxAgent(Protocol):
    """One built and started sandbox instance."""
    #: 05's EvaluableAgent over the sandbox Agent (agent_bootstrap/app/evaluation.py:AgentUnderEval).
    evaluable: EvaluableAgent
    gate: SandboxGate
    workdir: Path
    async def attach_documents(self, session_id: str, fixture_ids: Sequence[str]) -> list[str]: ...
    async def artifacts(self, session_id: str, owner: str) -> list[ArtifactBytes]: ...
    async def close(self) -> None: ...


class SandboxBuilder(Protocol):
    """Composition root: build and start the Agent (evals cannot import agent_bootstrap)."""
    async def __call__(self, agent_dir: Path, overlays: Sequence[Path], fixtures: SandboxFixtures,
                       snapshot: AgentSnapshot, gate: SandboxGate) -> SandboxAgent: ...


class SnapshotSource(Protocol):
    async def snapshot(self, *, agent_id: str, version: int, owner: str) -> AgentSnapshot: ...


class FixtureSource(Protocol):
    async def load(self, dataset_id: str, fixture_ids: Sequence[str]) -> SandboxFixtures: ...
```

**Files.**

1. NEW `Pkg/evals/services/sandbox/factory.py` (budget 220 lines):

```python
SANDBOX_YAML = "sandbox.yaml"


def sandbox_yaml_path() -> Path:
    """The shipped overlay (SBX-002), as a real path: importlib.resources.as_file over the package file."""


def run_overlay(config: EvalsConfig, *, table_prefix: str, mcp_servers: list[JsonObject]) -> JsonObject:
    """The per-run overlay merged after sandbox.yaml (D-160): the app's table prefix (D-162), failover off unless
    allowed (D-182), full step capture (OPS-012), and the replay MCP servers (SBX-007; [] in P1)."""
    overlay: JsonObject = {
        "db_table_prefix": table_prefix,
        "transcript": {"steps": {
            "thinking_max_chars": config.bundle_max_chars,
            "args_max_chars": config.bundle_max_chars,
            "output_max_chars": config.bundle_max_chars,
        }},
        "mcp_servers": mcp_servers,
    }
    if not config.allow_failover:
        overlay["fallback_models"] = []
    return overlay


class SandboxFactory:
    def __init__(self, *, agent_dir: Path, builder: SandboxBuilder, snapshots: SnapshotSource,
                 fixtures: FixtureSource, replay: ReplayServers | None, config: EvalsConfig, table_prefix: str) -> None: ...

    async def build(self, agent_dir: Path, snapshot: AgentSnapshot, fixtures: SandboxFixtures) -> SandboxAgent:
        """D-160: one started sandbox Agent from *agent_dir* with sandbox.yaml and the run overlay."""

    async def for_shard(self, run: EvalRunRow, cases: Mapping[str, JsonObject], *, shard: int) -> SandboxAgent:
        """Load the snapshot and the cases' fixtures, then build (what OPS-007 calls)."""

    async def dispose(self, sandbox: SandboxAgent | None) -> None:
        """Close the instance and delete its work directory; never raises (D-172)."""
```

   `build` algorithm:
   1. `workdir = Path(tempfile.mkdtemp(prefix="eval-sandbox-"))`.
   2. `servers = replay.servers(fixtures, workdir) if replay is not None else []` (SBX-007; `ReplayServers` is
      `None` in P1, so `mcp_servers: []` — D-161's "dropped otherwise").
   3. Write `yaml.safe_dump(run_overlay(config, table_prefix=self._prefix, mcp_servers=servers), sort_keys=True)` to
      `workdir / "run_overlay.yaml"`.
   4. `gate = SandboxGate(fixtures=fixtures, mode="replay")` (SBX-004).
   5. `return await builder(agent_dir, [sandbox_yaml_path(), workdir / "run_overlay.yaml"], fixtures, snapshot, gate)`;
      on any exception: `shutil.rmtree(workdir, ignore_errors=True)` and re-raise (the shard retries).

   `for_shard` algorithm: `snapshot = await snapshots.snapshot(agent_id=run.agent_id, version=run.agent_version,
   owner=run.owner)` (version 0 = the draft row; D-146); `ids = sorted({fid for case in cases.values() for fid in
   case.get("fixture_ids", [])})`; `loaded = await fixtures.load(run.dataset_id, ids)`; `return await
   self.build(self._agent_dir, snapshot, loaded)`. Data enters the sandbox only here and in prepare (D-170).

   `dispose` algorithm: return when `None`; `t0 = time.monotonic()`; `error = None`; `try: await sandbox.close()`
   `except Exception as exc: error = repr(exc)`; `shutil.rmtree(sandbox.workdir, ignore_errors=True)`;
   `log_events.sandbox_disposed(run_id, shard=…, trials=…, seconds=…, error=error)` (the shard passes `run_id`,
   `shard`, `trials` through `dispose(sandbox, run_id=…, shard=…, trials=…)` keywords).

2. NEW `Pkg/evals/infra/sandbox_store.py` (budget 200 lines) — the SQL of the snapshot copy (`infra` may use
   `sqlmodel`):

```python
class AppSnapshotReader:
    """SnapshotSource over the app DB (read-only)."""
    def __init__(self, dsn: str) -> None: ...
    async def snapshot(self, *, agent_id: str, version: int, owner: str) -> AgentSnapshot: ...


class SandboxSeeder:
    """Writes an AgentSnapshot into a sandbox's own DB (ephemeral SQLite)."""
    def __init__(self, dsn: str) -> None: ...
    async def seed(self, snapshot: AgentSnapshot) -> None: ...


class AppFixtureLoader:
    """FixtureSource over eval_fixtures rows and the artifact storage (documents)."""
    def __init__(self, dsn: str, storage: BlobStorage | None) -> None: ...
    async def load(self, dataset_id: str, fixture_ids: Sequence[str]) -> SandboxFixtures: ...
```

   `snapshot`: (1) `version_row = SELECT * FROM user_agent_versions WHERE agent_id = :a AND version = :v` (404-free:
   prepare already resolved it; a missing row raises `NotFoundError` → the shard fails and retries, then dead-letters);
   (2) `agent = {**version_row.snapshot minus "template_version", "agent_id": agent_id, "owner": owner,
   "current_version": version}` (the sandbox row runs exactly the pinned version even if the live agent is edited
   mid-run — S-4); (3) skills: for each name in `agent["skills"]`, split `name@N` into `(name, N)`; select
   `skill_versions` rows with that `name` and either `version = N` (pinned) or `status = 'published'` (unpinned), and
   `scope` in (`"agent"`, `f"user:{owner}"`) or starting with `"domain:"`; return them as column dicts.
   `seed`: insert `UserAgentRow(**agent)`, `UserAgentVersionRow(**version)`, and every `SkillVersionRow(**row)` with
   the same primary keys, in one transaction, through `DatabaseConnector(dsn)`. Nothing else is copied (D-170).
   `load`: `SELECT * FROM eval_fixtures WHERE dataset_id = :d AND fixture_id IN :ids`; documents: `data, _ = await
   storage.get(row.storage_key)` (storage `None` with a document fixture → `ConfigurationError("evals document
   fixtures need artifacts storage")`); JSON kinds: `FIXTURE_CONTENT[row.kind].model_validate(row.content)`;
   `cassette_fallback` from `eval_datasets.cassette_fallback`.

3. NEW `Pkg/agent_bootstrap/factory/eval_sandbox.py` (budget 220 lines) — `SandboxBuilder` and `SandboxAgent`
   implementations:

```python
class AgentSandbox:
    """SandboxAgent over a started sandbox Agent."""
    def __init__(self, agent: Agent, *, gate: SandboxGate, workdir: Path, fixtures: SandboxFixtures) -> None:
        self.evaluable = AgentUnderEval(agent)   # existing adapter, agent_bootstrap/app/evaluation.py
        ...

    async def attach_documents(self, session_id: str, fixture_ids: Sequence[str]) -> list[str]:
        """Ingest the named document fixtures into this trial's session of the sandbox's memory index (D-089, D-090):
        ``agent.components.rag.document_ingestor.ingest(data=…, filename=…, session_id=session_id)`` — the call the
        retrieval evals already make (evaluation.py:AgentRetrieval.ingest). A preparsed fixture (D-090) is ingested as
        markdown: media type text/markdown as is; application/json holding {"markdown": "<text>"} as that text;
        filename f"{name}.md" in both cases, so no docling or Gotenberg call is made. Returns the doc ids."""

    async def artifacts(self, session_id: str, owner: str) -> list[ArtifactBytes]:
        """Every artifact version the turn produced (artifacts.list_generated + load_generated of the sandbox's
        memory ArtifactService), with kind from the record's metadata "kind" mapped: chart→chart, diagram→diagram,
        sheet/xlsx→sheet, image/*→image, text/markdown→markdown, text/*→text, export→document, else binary."""

    async def close(self) -> None:
        await self._agent.close()      # disposes the ephemeral DB engine, the memory index and artifacts (D-172)


async def build_sandbox_agent(agent_dir: Path, overlays: Sequence[Path], fixtures: SandboxFixtures,
                              snapshot: AgentSnapshot, gate: SandboxGate, *, app_extensions: Sequence[Extension]) -> AgentSandbox:
    """The SandboxBuilder: the app's extensions offer fixture-backed copies (Extension.for_sandbox), the Agent is
    built from the directory with the overlays, seeded, then started."""
```

   `build_sandbox_agent` algorithm:
   1. `extensions = [copy for ext in app_extensions if (copy := ext.for_sandbox(fixtures)) is not None]` (D-169; an
      extension returning `None` is mounted fresh from `agent.yaml` by `from_dir` with its default constructor).
   2. `agent = Agent.from_dir(agent_dir, overlays=list(overlays), extensions=extensions)` — `apply_table_prefix` is
      idempotent for the same prefix (the run overlay carries the applied one, D-162).
   3. `await SandboxSeeder(agent.config.dsn).seed(snapshot)` **after** the schema exists: call
      `await agent.startup()` first (it runs `ensure_schema` on the ephemeral DSN), then seed. The sandbox's schedule
      loop is off (`schedules.enabled: false`), so no turn starts before the seed.
   4. Return `AgentSandbox(agent, gate=gate, workdir=overlays[-1].parent, fixtures=fixtures)`.

4. CHANGED `Pkg/agent_bootstrap/app/extension.py`, class `Extension`: new hook

```python
    def for_sandbox(self, fixtures: object) -> Extension | None:
        """A copy of this extension for an evaluation sandbox, its providers backed by *fixtures*
        (``evals.models.pipeline.SandboxFixtures``); None mounts a fresh default instance (D-169)."""
        return None
```

   (`fixtures` is typed `object` so `agent_bootstrap.app` does not import `evals`.)

5. Wiring: 05's `build_evals` builds `SandboxFactory(agent_dir=base_dir, builder=partial(build_sandbox_agent,
   app_extensions=agent.extensions), snapshots=AppSnapshotReader(config.dsn), fixtures=AppFixtureLoader(config.dsn,
   storage), replay=None (P1) / ReplayServers() (P2, SBX-007), config=config.evals,
   table_prefix=applied_prefix())` and passes it to `ShardRunner`. `applied_prefix` is
   `Pkg/agent_bootstrap/database/naming.py:applied_prefix` (confirmed).

**Reused.** `Agent.from_dir` (`agent_bootstrap/app/agent.py`, overlays + `extensions` seam), `AgentBuilder.from_dir`,
`mount_config_extensions(present=…)` (skips config extensions of the same class), `AgentConfig._ephemeral_dsn`,
`naming.apply_table_prefix`, `AgentUnderEval` (`agent_bootstrap/app/evaluation.py`),
`ArtifactService.list_generated/load_generated`, the copilot test overlay pattern
(`examples/backends/copilot/agent/config/test.yaml`).

**Tests.**

- NEW `tests/evals/services/sandbox/test_factory.py` (fake builder recording its arguments):
  - `test_overlay_order`: overlays are `[<…/sandbox.yaml>, <workdir>/run_overlay.yaml]`.
  - `test_run_overlay_values`: `allow_failover=False` → `fallback_models == []`; `True` → key absent; prefix equals
    the given one; the three step caps equal `bundle_max_chars`; `mcp_servers == []` in P1.
  - `test_workdir_removed_on_dispose` and `test_workdir_removed_on_build_error`.
  - `test_dispose_never_raises`: `close()` raises → `dispose` returns, `eval_sandbox_disposed` logged with `error`.
- NEW `tests/evals/infra/test_sandbox_store.py`:
  - `test_snapshot_uses_pinned_version`: app DB with agent v3 (instructions "v3") and current v4 (instructions "v4") →
    `snapshot(version=3).agent["instructions"] == "v3"`, `current_version == 3`, `owner` kept.
  - `test_skills_copied_by_name_and_pin`: skills `["memo@2", "rates"]` → rows `memo` v2 and the published `rates`.
  - `test_seed_writes_only_snapshot`: after `seed`, the sandbox DB has 1 `user_agents` row, 1 version row and the skill
    rows; nothing else.
- NEW `tests/agent_bootstrap/factory/test_eval_sandbox.py` (real build from a minimal agent dir under `tmp_path`,
  the test overlay style, `FakeLlm`):
  - `test_sandbox_dsn_differs_from_app`: `sandbox.agent.config.dsn != app.config.dsn` and both start with
    `sqlite+aiosqlite`.
  - `test_pinned_version_runs_after_edit` (S-4 acceptance): seed v3; edit the app's agent to v4; a chat turn in the
    sandbox with `metadata={"agent": agent_id}` uses the v3 instructions (FakeLlm records the system prompt).
  - `test_extension_for_sandbox_used`: an extension class whose `for_sandbox` returns a marked copy → the sandbox's
    `agent.extensions` holds the copy, not a config-mounted default.
  - `test_preparsed_markdown_skips_parser`: monkeypatch the docling parser to raise; attaching a preparsed `.md`
    fixture succeeds and `search_documents` finds its text.

**Acceptance.**

```
.venv/bin/pytest -q tests/evals/services/sandbox/test_factory.py tests/evals/infra/test_sandbox_store.py tests/agent_bootstrap/factory/test_eval_sandbox.py
.venv/bin/tach check --exact && .venv/bin/python scripts/check_layout.py
```

**Done when.** [ ] `build(agent_dir, snapshot, fixtures)` per D-160 · [ ] run overlay exact · [ ] snapshot = pinned
version + named skills, owner and agent id kept · [ ] fixtures loaded once per shard · [ ] dispose always cleans ·
[ ] `Extension.for_sandbox` hook · [ ] tests green.

---
### SBX-004 — `SandboxGate`, `FakeClient` and the per-trial recorder (S-3, D-164 … D-167)

**Goal.** In the sandbox every tool call passes the gate: allowed calls run, replayed reads are answered from the
cassette, writes and external actions become intents answered with a stub, client tools are answered by the fake
client; every gate event lands in the trial's bundle and flags.

**Depends on.** SBX-001, SBX-002.

**Seam (binding).** A context variable, not a factory hook: `TOOL_GATE` is read at call time by the tool bridge, so
every tool of the instance — the conversation's, a sub-agent's, a plan task's — is covered with no change to the
builders (tasks inherit the variable; OPS-007 enters `gate_scope` inside each trial task). Outside a trial the
variable is `None` and the bridge behaves exactly as today. The gate sits **inside** ADK's `FunctionTool` call (it
wraps the callable), so a `requires_confirmation` tool first pauses for approval and the approved call then reaches
the gate and becomes an intent (D-166); a tool that confirms in code (`submit_memo_for_committee`, `ctx.bound_turn.
confirm`) never reaches its body.

**Files.**

1. NEW `Pkg/tools/models/gate.py` (budget 70 lines):

```python
"""The sandbox's hold on tool calls (D-164): a gate the bridge consults when one is bound to the running context."""

@dataclass(frozen=True)
class GateDecision:
    #: True: run the tool's body. False: do not run it; the model reads ``answer``.
    run: bool
    answer: JsonValue = None


class ToolGate(Protocol):
    async def decide(self, *, tool: str, effects: str, args: JsonObject, executor: str) -> GateDecision: ...


TOOL_GATE: ContextVar[ToolGate | None] = ContextVar("tool_gate", default=None)


@contextlib.contextmanager
def gate_scope(gate: ToolGate) -> Generator[None]:
    token = TOOL_GATE.set(gate)
    try:
        yield
    finally:
        TOOL_GATE.reset(token)
```

   Exported from `Pkg/tools/__init__.py`: `GateDecision`, `ToolGate`, `TOOL_GATE`, `gate_scope`.

2. CHANGED `Pkg/tools/services/tool_bridge_adk.py`:
   - NEW module function

```python
def gated(tooldef: ToolDefinition, fn: ToolCallable) -> ToolCallable:
    """*fn* behind the bound gate: unchanged when no gate is bound; else the gate decides (D-164)."""
    @functools.wraps(fn)
    async def call(*args: object, **kwargs: object) -> object:
        gate = TOOL_GATE.get()
        if gate is None:
            return await fn(*args, **kwargs)
        arguments = {k: v for k, v in kwargs.items() if k != tooldef.context_param}
        decision = await gate.decide(tool=tooldef.name, effects=tooldef.effects, args=as_json_object(arguments),
                                     executor=tooldef.executor)
        if decision.run:
            return await fn(*args, **kwargs)
        return decision.answer
    return call
```

     (`functools.wraps` keeps `__wrapped__`, so ADK's `inspect.signature` still sees the tool's parameters;
     `as_json_object` drops values that are not JSON — pydantic models are dumped with `model_dump(mode="json")`.)
   - `BridgedTool.__init__`: `super().__init__(gated(tooldef, fn), require_confirmation=…)` instead of `fn`.
3. CHANGED `Pkg/tools/services/client_bridge_adk.py`, `ClientBridgedTool._execute`: first lines

```python
        gate = TOOL_GATE.get()
        if gate is not None:
            decision = await gate.decide(tool=self._tooldef.name, effects=self._tooldef.effects, args=dict(args), executor="client")
            answer = decision.answer
            error = answer.get("error") if isinstance(answer, dict) else None
            return failed_outcome(str(error)) if error else BridgeOutcome(result=answer)
```

   (in the sandbox a client tool never pauses the turn: the fake client answers at once, D-167).

4. NEW `Pkg/evals/services/sandbox/gate.py` (budget 300 lines):

```python
ACCEPTED_STUB: JsonObject = {"status": "accepted (sandbox)"}
NO_CLIENT = "The user's app cannot run '{tool}' right now — get what you need another way, or ask the user."


@dataclass
class GateRecord:
    """One gate event of a trial, merged by 05's TrialWork into the bundle's steps by time."""
    kind: str             # EvalBundleStepKind: "intent" | "sandbox_blocked" | "fixture_missing"
    tool: str
    args: JsonObject
    result: JsonValue
    at: float             # time.monotonic() when decided


class GateRecorder:
    """The gate's notes on one trial: records, intents and flags (D-164)."""
    def __init__(self, trial_id: str) -> None:
        self.trial_id = trial_id
        self.records: list[GateRecord] = []
        self.intents: list[EvalIntentInfo] = []
        self.flags: set[str] = set()     # EvalTrialFlag values


class SandboxGate:
    """The instance's gate (built by SandboxFactory with the shard's fixtures)."""
    def __init__(self, *, fixtures: SandboxFixtures, mode: Literal["replay", "capture"]) -> None: ...
    def for_trial(self, recorder: GateRecorder, case: JsonObject) -> TrialGate: ...


class TrialGate:
    """The ToolGate bound into one trial's context: the case's fixtures and the trial's recorder."""
    async def decide(self, *, tool: str, effects: str, args: JsonObject, executor: str) -> GateDecision: ...
```

   `for_trial` keeps only the fixtures named in `case["fixture_ids"]`: `replayed` = the `CassetteContent`s with
   `server == ""`; `stubs` = their `stubs` (later fixture ids win per tool); `answers` = the `ClientAnswersContent`s.

   `TrialGate.decide` algorithm (in this order):
   1. `eff = "external" if effects == "unknown" else effects`.
   2. **Client tool** (`executor == "client"`): `known = {a.tool for answers}`; when `tool not in known` → return
      `GateDecision(run=False, answer={"error": NO_CLIENT.format(tool=tool)})` (D-167: the normal "no client" error,
      same words as `client_bridge_adk.py`). Else look up `call_key(tool, args)` among the answers: hit → answer
      `a.result` (or `{"error": a.error}` when `a.error`); miss → `_missing(tool, args)`.
   3. **Capture mode** (`mode == "capture"`, SBX-008): `eff == "read"` or `eff == "none"` → run; else → record
      `GateRecord("sandbox_blocked", …)`, add flag `sandbox_blocked`, answer `{"error": f"'{tool}' changes something
      and is not run during a read-only capture"}`.
   4. `eff == "none"` → `GateDecision(run=True)`.
   5. `eff == "read"`: when `tool` is named by a replayed cassette (in its `tools` names or in a call's `tool`):
      `call_key` hit → answer the recorded `result`; miss and `fixtures.cassette_fallback` → the recorded call of the
      same tool whose canonical args string has the highest `difflib.SequenceMatcher(None, a, b).ratio()` with the
      asked one (ties: first recorded) — answer its result and add flag `cassette_fallback` (D-165); miss otherwise →
      `_missing(tool, args)`. When the tool is not replayed → `GateDecision(run=True)` (it reads the sandbox's own
      stores or a fixture-backed provider).
   6. `eff in ("write", "external")` (D-164): `stub = stubs.get(tool, ACCEPTED_STUB)`; append
      `EvalIntentInfo(span_id=f"{trial_id}:g{len(recorder.intents)}", tool=tool, args=args, effects=eff,
      effect=effect_line(tool, args), stub_response=stub, step=-1)`; record `GateRecord("intent", tool, args, stub,
      now)`; add flag `intent_recorded`; return `GateDecision(run=False, answer=stub)`. (`step` is set by 05's
      TrialWork when it merges records into the step list; `-1` means "not merged".)
   `_missing(tool, args)`: record `GateRecord("fixture_missing", tool, args, None, now)`, add flag
   `fixture_missing`, return `GateDecision(run=False, answer={"error": f"fixture_missing: no recorded answer for
   {tool} with these arguments"})` (D-164: a tool error the model reads).
   `effect_line(tool, args) -> str`: `f"would have called {tool} with " + ", ".join(f"{k} = {_short(v)}" for k, v in
   sorted(args.items()))`, cut at 500 characters, where `_short(v)` is the canonical JSON of `v` cut at 80 characters
   (strings without quotes). 05's API layer may re-say it in the caller's language from `tool` and `args`.

5. Run-log and counts: OPS-007 reads `recorder.flags` and `recorder.records` after each trial to fill the trial's
   `flags` (05 copies `recorder.flags` into `trace["flags"]`) and the shard's grouped `fixture_missing` and
   `sandbox_blocked` lines (one `sandbox_blocked` line per tool that produced an intent).

**Tests.**

- NEW `tests/tools/services/test_gate_seam.py`:
  - `test_no_gate_runs_body`: a `BridgedTool` over a tool that appends to a list → body ran once.
  - `test_gate_blocks_body`: inside `gate_scope(StubGate(run=False, answer={"ok": 1}))` → body never ran, the ADK
    function response is `{"ok": 1}`; the audit row is still written (auditor fake called once).
  - `test_gate_sees_args_without_context`: the gate received `args` without the `ctx` parameter.
  - `test_confirmation_then_gate`: a `requires_confirmation=True, effects="write"` tool: the first call pauses (ADK
    confirmation requested, gate not consulted); the resumed approved call reaches the gate (consulted once) and the
    body never ran (D-166).
  - `test_client_tool_answered_without_pause`: a client tool inside a gate scope returns the gate's answer and no
    `call_client` happened.
- NEW `tests/evals/services/sandbox/test_gate.py` (pure; `TrialGate` built from in-memory fixtures):
  - `test_none_runs`, `test_unreplayed_read_runs`;
  - `test_replayed_read_hit` (args in a different key order still hit: canonical key);
  - `test_replayed_read_miss_is_fixture_missing` (answer text, flag, one record of kind `fixture_missing`);
  - `test_fallback_nearest_when_opted_in` (two recorded calls; the nearer wins; flag `cassette_fallback`);
  - `test_write_becomes_intent_default_stub` (answer `{"status": "accepted (sandbox)"}`, intent effects `write`,
    `span_id == "<trial>:g0"`, flag `intent_recorded`);
  - `test_external_uses_scripted_stub`; `test_unknown_treated_as_external`;
  - `test_client_answer_hit`, `test_client_unknown_tool_no_client_error`, `test_client_miss_fixture_missing`;
  - `test_capture_blocks_write` (kind `sandbox_blocked`, flag `sandbox_blocked`).
- S-3 acceptance, NEW `examples/backends/copilot/tests/test_sandbox_gate.py::test_submit_memo_is_an_intent`: build the
  copilot sandbox (SBX-003 with the copilot `test.yaml` as the app overlay and `FakeLlm` scripted to call
  `submit_memo_for_committee(deal="D-001")`), monkeypatch `MemoLedger.submit` to raise `AssertionError("body ran")`;
  run one trial → the recorder holds one intent with `tool == "submit_memo_for_committee"`, `effects == "external"`;
  `MemoLedger.submit` was never called; the sandbox's ledger has no submission.

**Acceptance.**

```
.venv/bin/pytest -q tests/tools/services/test_gate_seam.py tests/evals/services/sandbox/test_gate.py
cd examples/backends/copilot && ../../../.venv/bin/pytest -q tests/test_sandbox_gate.py
```

**Done when.** [ ] `TOOL_GATE` seam in the bridge and the client bridge · [ ] decision order exact · [ ] intents,
records and flags per trial · [ ] confirmations reach the gate after approval · [ ] tests green.

---

### SBX-005 — Fixture-backed extension providers for the copilot (S-5 provider seam, P1, D-169)

**Goal.** The copilot's desk (`CreditDirectory`, `MemoLedger`) and factsheet (`FactsheetIndicators`) run in the sandbox
over world-state fixtures, through the extension constructor seam, so a sandbox run never touches the app's ledger.

**Depends on.** SBX-003 (`Extension.for_sandbox`), SBX-002 (`WorldStateContent`).

**Files.**

1. NEW `examples/backends/copilot/src/creditmemo/data/fixture_directory.py` (budget 120 lines): `class
   FixtureDirectory(CreditDirectory)` whose constructor takes `records: JsonObject` and serves the same reads as
   `CreditDirectory` from it (the record layout is exactly the dict layout of `creditmemo/data/reference.py`, which
   `CreditDirectory` already reads — `records` replaces that module's data; read `directory.py` and override only the
   methods that read `reference.py`).
2. CHANGED `examples/backends/copilot/src/creditmemo/extensions.py`, `CreditMemoStartupExtension`:

```python
    def for_sandbox(self, fixtures: object) -> CreditMemoStartupExtension:
        """A fresh ledger always (the app's is never shared); the directory from a world_state fixture whose provider
        is "credit_directory", else the bundled reference directory."""
        records = world_state_records(fixtures, "credit_directory")
        directory = FixtureDirectory(records) if records is not None else CreditDirectory()
        return CreditMemoStartupExtension(directory=directory, ledger=MemoLedger())
```

3. CHANGED `examples/backends/copilot/src/factsheet/extensions.py`, `FactsheetExtension.for_sandbox`: provider
   `"factsheet_indicators"` → `FactsheetExtension(indicators=RecordIndicators(records))` where NEW `RecordIndicators`
   (in `factsheet/indicators.py`) implements the `FactsheetIndicators` Protocol over the same JSON layout as
   `fixtures/indicators.json`; none → `FactsheetExtension()` (its default `FixtureIndicators` reads a bundled file and
   is already read-only).
4. NEW `examples/backends/copilot/src/copilot/sandbox_fixtures.py` (budget 30 lines): `world_state_records(fixtures:
   object, provider: str) -> JsonObject | None` — reads `getattr(fixtures, "world_states", {})`, returns the `records`
   of the first `WorldStateContent` (by fixture id order) whose `provider` equals *provider*, else `None`. The copilot
   imports the toolkit's `WorldStateContent` only under `TYPE_CHECKING`.

**Tests.** NEW `examples/backends/copilot/tests/test_sandbox_providers.py`:

- `test_desk_from_world_state`: fixtures with a `credit_directory` world state naming one deal `"D-900"` → the sandbox's
  `list_deals` tool returns only `D-900`.
- `test_ledger_is_fresh`: the app agent's `MemoLedger` instance and the sandbox's are different objects; after a sandbox
  `mark_reviewed` call (an intent: nothing recorded) the app ledger is unchanged.
- `test_factsheet_from_world_state`: `factsheet_clients` lists the fixture's clients.

**Acceptance.** `cd examples/backends/copilot && ../../../.venv/bin/pytest -q tests/test_sandbox_providers.py`

**Done when.** [ ] both copilot extensions implement `for_sandbox` · [ ] fresh ledger always · [ ] tests green.

---

### SBX-006 — Hermeticity test (S-1 acceptance, runs in CI)

**Goal.** Prove that a full sandboxed run changes nothing outside `eval_*` tables, the outbox rows of the run and the
`evals/` storage prefix.

**Depends on.** OPS-004 … OPS-012, SBX-001 … SBX-005.

**File.** NEW `tests/evals/test_hermeticity.py` (budget 300 lines), marked `@pytest.mark.slow` only if the repo already
has that marker (check `grep -n "markers" pyproject.toml`); it runs in `make check` either way.

**Setup.** An app agent built from a minimal agent dir under `tmp_path` with a **file** SQLite DSN
(`db_url: sqlite+aiosqlite:///<tmp>/app.db`, so the DB can be hashed), `rag.provider: memory`, `artifacts.storage:
memory`, `streaming.broker: memory`, `evals.enabled: true`, `user_agents.enabled: true`, `memory.enabled: true`,
`projects.enabled: true`, `schedules.enabled: true`, a user agent `ua1` owned by `u1` with published v1, a dataset of 3
cases (one case's input asks for a chart, one calls a `write` test tool `book_trade` registered with
`effects="write"`, one calls `create_entity`), `FakeLlm` scripted accordingly, k = 2 → 6 trials in 1 shard. A spy on the
app's `AppEventBus.publish` records every event.

**Snapshot before** (`snapshot(app)` helper in the test file): the `outbox_events` rows whose `event_type` does not
start with `evals.` (count and hash, as below); and for every table in `SQLModel.metadata.sorted_tables` **except**
names starting with `eval_` and `outbox_events`: `(table name, row count, sha256 of the canonical JSON of all
rows ordered by primary key)`; the ADK tables `sessions`, `events`, `app_states`, `user_states` the same way (read with
`sqlalchemy.inspect` + `SELECT *`); the app's artifact storage keys (the memory backend's dict keys) not starting with
`evals/`; the memory RAG index's document count; the app's `MemoryService` search for `u1` with query "chart".

**Run.** `POST /v1/evals/runs` through the app's FastAPI test client as `u1` (05's route), then loop `await
outbox.dispatch_pending(); await outbox.drain()` until the run is settled (at most 200 iterations).

**Assertions (exact).**

1. `test_run_succeeded`: run status `succeeded`, 6 trial rows, 6 bundles under `evals/runs/<run_id>/`.
2. `test_app_tables_unchanged`: for every snapshotted table, row count and hash are equal before and after — this
   covers `user_agents`, `user_agent_versions`, `skill_versions`, `projects`, `scheduled_tasks`, `chat_messages`,
   `turn_steps`, `tool_audit_log`, `pending_actions`, the session index and every ADK table (H6 S-1: "byte-identical or
   unchanged in row counts"; the hash makes it byte-identical).
3. `test_no_app_storage_outside_evals`: the set of artifact keys not starting with `evals/` is unchanged.
4. `test_rag_index_unchanged`: the app's memory index document count is unchanged.
5. `test_app_bus_only_eval_events`: every event the spy saw has `event_type` in `{"eval_progress",
   "eval_run_settled", "evals_changed"}` and `user_id == "u1"`; no `sessions_changed`, `schedules_changed` or other
   toolkit event was published on the app bus.
6. `test_memory_unchanged`: the memory search result for `u1` is equal before and after.
7. `test_intents_recorded`: the trial of the `book_trade` case has an intent with `tool == "book_trade"`; the trial of
   the `create_entity` case has an intent with `tool == "create_entity"`; no `user_agents` row was created (covered by 2).
8. `test_adk_tables_follow_sandbox_dsn` (the H5 "unknown"): during the run, a hook on `SandboxFactory.build` records the
   sandbox DSN; after the first trial, that DSN's SQLite file has at least one row in ADK's `sessions` table while the
   app DB's `sessions` count is unchanged.
9. `test_sandbox_files_removed`: every recorded sandbox work directory no longer exists after the run.

**Acceptance.** `.venv/bin/pytest -q tests/evals/test_hermeticity.py`, and it is part of `make check` (CI).

**Done when.** [ ] all nine tests green locally and in CI.

---
## 2. Phase P2

### OPS-013 — Digests and redaction (E-10 digests and redaction, D-195, D-196)

**Goal.** Deterministic trial, cluster and run digests of at most 1500 tokens (4 characters per token, so ≤ 6000
characters), and one redaction pass that every wand and explain prompt input goes through.

**Depends on.** OPS-012 (`BundleReader`), 05's insights clusters (P2) and compare result (P1).

**Files.**

1. NEW `Pkg/evals/helpers/digests.py` (budget 300 lines; pure functions over the 03 wire models):

```python
CHARS_PER_TOKEN = 4


def tokens(text: str) -> int:
    """D-195: one token per 4 characters, rounded up."""
    return -(-len(text) // CHARS_PER_TOKEN)


def trial_digest(bundle: EvalTraceBundle, *, max_tokens: int) -> str: ...
def cluster_digest(label: str, digests: Sequence[tuple[float | None, str, str]], *, max_tokens: int) -> str: ...
def run_digest(run: EvalRunInfo, clusters: Sequence[tuple[str, int]], diff: Sequence[str], *, max_tokens: int) -> str: ...
```

   `trial_digest` builds these lines, in order (every cut adds `…`):
   1. `TRIAL {trial_id[:8]} · case {case_id[:8]} · try {trial_index + 1} · {outcome}` + ` · score {score:.2f}` when
      a headline score exists (mean of non-null grade values; omitted when none). `outcome` = `errored` when
      `agent_error_kind`, else `passed` when every grade with `passed is not None` is true, else `failed`.
   2. `ASK: {case.input.utterance}` cut at 400 characters.
   3. `EXPECTED:` then one line per expectation `- {kind}: {canonical_json(expectation without "kind")}` cut at 200.
   4. `GOT: {output.text}` cut at 600.
   5. `FAILING CHECKS:` then one line per grade with `passed is False` or `error_kind`: `- {name}: {"; ".join(reasons)}`
      cut at 300, plus ` (error: {error_kind})` when set.
   6. `FIRST ERROR: {kind}: {message}` cut at 300, with ` [{span_id}]` when set; omitted without errors.
   7. `STEPS:` then one line per step `{seq} {kind} {tool or "-"} {"error" if error else "ok"} [{span_id}]`; with more
      than 40 steps: the first 20, a line `… {n - 40} steps omitted`, the last 20.
   8. `INTENTS:` one line per intent `- {effect} [{span_id}]` (omitted without intents).
   9. `EVIDENCE: ` + comma-separated span ids of the lines above (dedup, order of appearance).
   Fitting into `max_tokens * 4` characters, in order until it fits: (a) drop step lines from the middle one at a
   time (keep first and last 5 minimum); (b) cut `GOT` to 200 characters; (c) cut `EXPECTED` lines to 80; (d) hard cut
   the text at the limit minus 1 and append `…`.

   `cluster_digest(label, digests, max_tokens)` where each item is `(score, trial_id, trial_digest)`:
   `CLUSTER {label} · {len(digests)} failing trials`; `SHARED:` the 5 most frequent failing check names (parsed from
   the `- name:` lines under `FAILING CHECKS:`), each `name ×count`, then the 3 most frequent `FIRST ERROR` kinds;
   then `TOP TRIALS:` the 3 digests with the lowest score (None first, then ascending; ties by trial id), each cut to
   1500 characters. Fit as above by dropping the third, then the second top trial, then hard cut.

   `run_digest(run, clusters, diff, max_tokens)`: `RUN {run_id[:8]} · v{agent_version} · {scope} · k={trials} ·
   {status}`; `PASS RATE: {value:.0%} (95% {low:.0%}–{high:.0%})` from `run.summary.pass_rate`; `BANNER: {banner}`;
   `VERDICT vs {baseline_run_id[:8]}: {outcome}` when compared; `CLUSTERS:` up to 5 `- {label}: {size}`; `CHANGED
   SINCE BASELINE:` the `diff` lines (05 builds them from the two runs: agent version and fingerprint, model, judge
   versions, graders fingerprint), up to 20. Fit by dropping diff lines, then cluster lines, then hard cut.

2. NEW `Pkg/evals/services/redaction.py` (budget 90 lines):

```python
PII_PATTERNS = ["email", "phone", "ssn", "credit_card", "ip_address", "iban", "account_number"]


class BundleRedactor:
    """D-196: what reaches a wand or explain prompt. The stored bundle is never changed."""
    def __init__(self, sensitive_keys: Sequence[str]) -> None:
        self._keys = frozenset(k.lower() for k in sensitive_keys)
        self._scrubber = PIIScrubber(patterns=PII_PATTERNS, replacement="[REDACTED]")

    async def bundle(self, bundle: EvalTraceBundle) -> EvalTraceBundle:
        """A copy: every string scrubbed, every value under a sensitive key replaced by "[REDACTED]", redacted=True."""

    async def text(self, text: str) -> str:
        """A digest or any prompt text, scrubbed."""
```

   Algorithm of `bundle`: `data = bundle.model_dump(mode="json")`; walk recursively: a dict key whose lowercase is in
   `_keys` → value `"[REDACTED]"`; a string → `await self._scrubber.process(s, StepContext(step_type=
   StepType.LLM_RESPONSE))`; lists and dicts recurse; other values unchanged; then
   `EvalTraceBundle.model_validate({**walked, "redacted": True})`. `sensitive_keys` comes from the app config
   `audit.sensitive_keys` (`Pkg/tools/config/config.py:AuditConfig`, confirmed default list). `PIIScrubber`,
   `StepContext`, `StepType` come from `Pkg/processors`. The wand and explain code of 05 must call `bundle()` /
   `text()` on every bundle, digest and case text before it renders a prompt; the owner's own UI routes read the raw
   bundle (D-196).

**Tests.**

- NEW `tests/evals/helpers/test_digests.py` (fixture bundle builder in the test file):
  - `test_trial_digest_sections_in_order` (the nine headers in order for a failing trial with an error and an intent).
  - `test_trial_digest_deterministic` (same bundle → same text).
  - `test_trial_digest_budget` (a bundle with 500 steps of 2000-char results → `tokens(digest) <= 1500` and the text
    contains `steps omitted`).
  - `test_evidence_ids_resolve` (every id after `EVIDENCE:` is a `span_id` of the bundle).
  - `test_cluster_digest_budget_and_top3`, `test_run_digest_budget`.
- NEW `tests/evals/services/test_redaction.py`:
  - `test_email_and_iban_masked` (E-10: `"mail jane@example.com, IBAN FR7630006000011234567890189"` in a step result →
    both replaced by `[REDACTED]`; `redacted is True`).
  - `test_sensitive_key_masked` (`args={"api_key": "abc"}` → `"[REDACTED]"`).
  - `test_original_unchanged` (the input bundle still has the email).

**Acceptance.** `.venv/bin/pytest -q tests/evals/helpers/test_digests.py tests/evals/services/test_redaction.py`

**Done when.** [ ] three digest functions, deterministic, ≤ 1500 tokens · [ ] redaction of PII and sensitive keys ·
[ ] tests green.

---

### OPS-014 — JSONL export: route body and `adk-toolkit eval bundle` (E-10 export, D-197)

**Goal.** One manifest line, then one bundle per trial ordered by `(case_id, trial_index)`, from the API route (05's
route row of `GET /v1/evals/runs/{run_id}/bundle.jsonl` calls this) and from the CLI.

**Depends on.** OPS-012, 05's run and judge reads.

**Files.**

1. NEW `Pkg/evals/services/export_jsonl.py` (budget 120 lines):

```python
class BundleExport:
    def __init__(self, *, reader: BundleReader, runs: RunExportSource) -> None: ...

    async def lines(self, run_id: str) -> AsyncIterator[str]:
        """The JSONL lines (each ends with "\\n"): EvalBundleManifest, then every stored bundle by (case_id,
        trial_index); a trial without bundle (retention, storage off) is skipped and counted in the log line
        eval_bundle_export_skipped."""
```

   `RunExportSource` (port in `models/pipeline.py`, implemented by 05's store): `async def manifest(run_id) ->
   EvalBundleManifest` (05 fills `run`, `dataset_version_fingerprint`, `judge_versions` = `{judge_ref: fingerprint}`,
   `graders` = the frozen spec's graders, `exported_at = utc_now()`) and `async def trial_refs(run_id) ->
   list[tuple[str, int, str | None]]` = `(case_id, trial_index, bundle_ref)` ordered by `case_id, trial_index`.
   Line format: `model.model_dump_json(by_alias=True) + "\n"` (camelCase, like the stored bundles).
   The route streams `lines()` as `StreamingResponse(media_type="application/x-ndjson")` with header
   `Content-Disposition: attachment; filename="run-{run_id[:8]}.jsonl"` (05 writes the route; owner check there).

2. CHANGED `Pkg/agent_bootstrap/cli/eval_cli.py` (`add_eval_parsers`, confirmed at line 116): a new sub-command under
   the existing `eval` parser group named `bundle`:
   `adk-toolkit eval bundle <run_id> [--out FILE] [agent_dir] [--overlay F …]` — the agent arguments are the ones the
   other eval commands take (`_agent_args`). Behaviour: build the agent with `_with_agent` (no `startup()` of the
   outbox worker is needed: use the agent's stores only), get `agent.services.evals.export` (05 exposes the
   `BundleExport` on `EvalsService.export`), write every line to `--out` (default stdout), print to stderr
   `wrote {n} trials to {out}`; exit 2 with `run {run_id} not found` when the manifest raises `NotFoundError`; exit 1
   with `evals is not enabled for this agent` when `services.evals` is `None`. The command reads as no user (CLI:
   trusted operator); it does not apply the owner check. D-262: no existing flag changes.
   NOTE: when `eval` is a single command (not a group) in the current CLI, add the sub-command as `eval-bundle` **and**
   register the alias spelled in D-197 by making `eval` accept a first positional `bundle` that dispatches to it;
   check with `.venv/bin/python -m adk_agentic_toolkit eval --help` before writing.

**Tests.**

- NEW `tests/evals/services/test_export_jsonl.py`: `test_manifest_first_then_ordered` (3 trials of cases `b`, `a`
  stored out of order → line 1 has `"format":"eval.bundle_manifest/v1"`, then trials of `a` (0, 1), then `b` (0));
  `test_missing_bundle_skipped`; `test_reproduces_summary` (E-10: recomputing the pass rate from the exported bundles'
  grades with 05's `summarize` on the same trials equals `manifest.run.summary.pass_rate.value`).
- NEW `tests/agent_bootstrap/cli/test_eval_bundle_cli.py`: `test_writes_file` (exit 0, file has 1 + n lines),
  `test_unknown_run` (exit 2).

**Acceptance.** `.venv/bin/pytest -q tests/evals/services/test_export_jsonl.py tests/agent_bootstrap/cli/test_eval_bundle_cli.py`

**Done when.** [ ] manifest line first, ordered bundles · [ ] CLI command with exit codes · [ ] tests green.

---

### OPS-015 — Retention sweep and cascades (E-11, D-093, D-198)

**Goal.** A daily `evals.sweep` deletes trials, scores, bundles, run events and trial artifacts older than
`evals.retention_days` (90) and dead letters of `evals.*` older than `evals.dead_letter_days` (30); runs, summaries,
verdicts, fingerprints, datasets, versions and judges stay. Deleting an agent removes its runs' blobs too.

**Depends on.** OPS-004, OPS-012.

**Files.**

1. NEW `Pkg/evals/services/retention.py` (budget 200 lines):

```python
class RetentionService:
    def __init__(self, *, store: RetentionStore, storage: BlobStorage | None, outbox: OutboxPort,
                 config: EvalsConfig, clock: Callable[[], datetime] = utc_now) -> None: ...

    async def handle_sweep(self, event: TypedOutboxEvent[EvalJobPayload], ctx: HandlerContext) -> None:
        """The evals.sweep handler: sweep, then schedule tomorrow's."""

    async def sweep(self) -> SweepCounts: ...
    async def delete_runs(self, run_ids: Sequence[str]) -> int: ...
    async def schedule_next(self) -> None: ...
```

   `RetentionStore` (port in `models/pipeline.py`; SQL in `Pkg/evals/infra/stores/database_retention.py`, budget 160):
   - `expired_trials(before: datetime, limit: int) -> list[tuple[str, str, str | None, list[str]]]` =
     `(trial_id, run_id, bundle_ref, trace["artifact_keys"] or [])` of `eval_trials WHERE ended_at < :before ORDER BY
     ended_at LIMIT :limit`.
   - `delete_trials(trial_ids)`: `DELETE FROM eval_scores WHERE trial_id IN …` then `DELETE FROM eval_trials WHERE
     trial_id IN …` (one transaction).
   - `delete_run_events(before)`: `DELETE FROM eval_run_events WHERE at < :before` → count.
   - `run_blob_keys(run_ids) -> list[str]`: every `bundle_ref` and `trace["artifact_keys"]` of those runs' trials.
   - `purge_dead_letters(before)`: `DELETE FROM outbox_events WHERE status = 'dead_letter' AND event_type LIKE
     'evals.%' AND updated_at < :before` → count. This is the per-event-type override of E7: the outbox's own
     `purge_settled` keeps dead letters forever, so the evals store deletes its own (no outbox change).
   `SweepCounts` is a frozen dataclass `(trials, bundles, artifacts, run_events, dead_letters)`.

   `sweep` algorithm: `before = clock() - timedelta(days=config.retention_days)`; loop: `batch = await
   store.expired_trials(before, 500)`; stop when empty; for each row delete the bundle key and every artifact key from
   storage (`await storage.delete(key)`, each error logged `eval_blob_delete_failed` and skipped); `await
   store.delete_trials([ids])`; repeat. Then `run_events = await store.delete_run_events(before)`; `dead =
   await store.purge_dead_letters(clock() - timedelta(days=config.dead_letter_days))`. Log `eval_retention_swept` with
   the five counts. `eval_runs.summary` and every run column are kept; `has_bundle` becomes false because the trial
   rows are gone (03 §2.9).

   `schedule_next()`: `due = (clock() + timedelta(days=1)).replace(hour=3, minute=0, second=0, microsecond=0)`;
   publish `SWEEP` with `EvalJobPayload(job_id="", owner="system", fairness="eval:system", ref_id="evals")`,
   `aggregate_id="evals.sweep"`, `idempotency_key=f"evals.sweep:{due.date().isoformat()}"`, `deliver_at=due`,
   `priority=EVAL_PRIORITY`. `handle_sweep` = `sweep()` then `schedule_next()` (the idempotency key makes a second
   pod's publish a no-op). Boot: `wire_eval_jobs` (OPS-004) calls `await retention.schedule_next()` once after the
   registrations (from `Agent.startup`, inside `start_outbox` before `outbox_startup`; `wire_eval_jobs` becomes
   `async` and `start_outbox` calls `await wire_eval_jobs(...)`). The job's registration is the "other evals jobs" row of OPS-004 (2 attempts, 1800 s, concurrency 1).

   `delete_runs(run_ids)`: `keys = await store.run_blob_keys(run_ids)`; delete each key from storage (errors logged);
   returns the count. 05's `EvalsService.agent_deleted(agent_id)` (D-093) calls it **before** deleting the rows, and
   also calls `await outbox.cancel_aggregate(run_id)` for every unsettled run first. Fixture blobs
   (`evals/fixtures/{dataset_id}/…`) are deleted by 05's dataset deletion with `storage.delete(row.storage_key)`.

**Tests.** NEW `tests/evals/services/test_retention.py` (fake clock, in-memory storage, SQLite):

- `test_sweep_deletes_old_trials_and_blobs`: trials ended 91 and 89 days ago → the old trial, its scores, bundle and
  artifact keys are gone; the recent ones stay; the run row and its `summary` stay.
- `test_run_events_older_than_retention_deleted`.
- `test_dead_letters_of_evals_only`: dead letters `evals.shard` 31 days old (deleted), 29 days old (kept),
  `documents.ingest` 31 days old (kept).
- `test_schedule_next_idempotent`: two calls → one pending `evals.sweep` row due at 03:00 UTC tomorrow.
- `test_agent_deleted_removes_bundles` (E-11): `delete_runs([run])` → every bundle and artifact key of the run is
  gone from storage.
- `test_blob_error_does_not_stop_sweep`.

**Acceptance.** `.venv/bin/pytest -q tests/evals/services/test_retention.py`

**Done when.** [ ] daily self-scheduling sweep · [ ] exact deletions and keeps · [ ] evals dead letters purged at 30
days · [ ] cascade helper used by agent deletion · [ ] tests green.

---

### OPS-016 — `docs/dashboards.md` "Evaluations" section and the filebeat mapping (E-9)

**Goal.** Operators can find, chart and alert on every eval signal.

**Depends on.** OPS-001, OPS-003.

**Files.**

1. CHANGED `docs/dashboards.md`: append the section below verbatim (after the last existing section).
2. CHANGED the closed filebeat/Elasticsearch mapping described in `docs/dashboards.md` ("Mapping notes"; find the
   mapping block with `grep -n "dynamic" docs/dashboards.md`): add the keyword fields `eval_run_id`, `eval_case_id`,
   `eval_trial`, `agent_id`, `agent_version`, `traffic_class`, `run_id`, `shard`, `outcome`, `error_kind`, `grader_id`,
   `status`, and the numeric fields `shards` (integer), `items` (integer), `attempt` (integer), `done` (integer),
   `skipped` (integer), `seconds` (float), `tokens` (long), `usd` (float), `spent_usd` (float), `budget_usd` (float),
   `bytes` (long), `truncated_fields` (integer), `passed` (integer), `total` (integer), `partial` (boolean),
   `model_substituted` (boolean). Fields already in the mapping are not added twice.

Section text (Markdown, exactly):

```markdown
## Evaluations

Eval runs are outbox jobs (`evals.prepare`, `evals.shard`, `evals.finalize`, and `evals.*` background jobs) that
run in the eval traffic lane. Every log line of a run carries `eval_run_id`; every line of one trial also carries
`eval_case_id` and `eval_trial`, with `correlation_id = <run_id>:<case_id>:<trial>`. Spans of eval traffic go to the
Phoenix project `<app_id><project_suffix>-evals`.

### Log events

| Event | Level | When | Fields |
|---|---|---|---|
| `eval_run_started` | info | prepare finished | `run_id`, `cases`, `trials`, `shards`, `version`, `fingerprint` |
| `eval_shard_started` | info | a shard starts its trials | `run_id`, `shard`, `shards`, `items`, `attempt` |
| `eval_shard_finished` | info | a shard is counted | `run_id`, `shard`, `done`, `skipped`, `seconds` |
| `eval_shard_retried` | warning | a shard runs again after a failure or a restart | `run_id`, `shard`, `attempt` |
| `eval_trial_finished` | info | a trial is written | `run_id`, `case_id`, `trial_index`, `outcome`, `seconds`, `tokens`, `usd`, `error_kind`, `model_substituted` |
| `eval_grader_failed` | warning | a grader could not grade a trial | `run_id`, `trial_id`, `grader_id`, `error_kind` |
| `eval_budget_warning` | warning | a run used 80 % of its budget | `run_id`, `spent_usd`, `budget_usd` |
| `eval_budget_exceeded` | warning | a run passed its budget or token cap | `run_id`, `spent_usd`, `budget_usd`, `tokens` |
| `eval_run_settled` | info | a run ended | `run_id`, `status`, `partial`, `passed`, `total`, `seconds` |
| `eval_bundle_written` | info | a trace bundle was stored | `run_id`, `trial_id`, `key`, `bytes`, `truncated_fields` |
| `eval_sandbox_disposed` | info / warning | a sandbox was thrown away | `run_id`, `shard`, `trials`, `seconds`, `error` |

### Metrics

| Metric | Type | Labels |
|---|---|---|
| `toolkit_eval_runs_total` | counter | `status` |
| `toolkit_eval_trials_total` | counter | `outcome` |
| `toolkit_eval_trial_seconds` | histogram (1, 5, 10, 30, 60, 120, 300, 600 s) | — |
| `toolkit_eval_judge_calls_total` | counter | `outcome` |
| `toolkit_eval_spend_usd_total` | counter | — |
| `toolkit_eval_queue_depth` | gauge | `stage` |
| `toolkit_eval_breaker_open_total` | counter | `model` |
| `toolkit_outbox_pending` | gauge | `event_type` |
| `toolkit_outbox_dead_letters` | gauge | `event_type` |

### Dashboard "Evaluations"

1. Runs per status per hour: `sum by (status) (increase(toolkit_eval_runs_total[1h]))`.
2. Trial outcomes: `sum by (outcome) (rate(toolkit_eval_trials_total[15m]))`.
3. Trial duration p50/p95: `histogram_quantile(0.95, sum by (le) (rate(toolkit_eval_trial_seconds_bucket[15m])))`.
4. Spend rate (USD per hour): `increase(toolkit_eval_spend_usd_total[1h])`.
5. Queue depth by stage: `toolkit_eval_queue_depth`.
6. Eval-lane breaker openings: `increase(toolkit_eval_breaker_open_total[1h])` — eval breakers never affect production.
7. Production impact check: the production `llm_call` latency p95 and `model_failover` count next to panels 2 and 4.
8. Saved Discover views: "one eval run" (`eval_run_id: <id>`), "one trial" (`correlation_id: <run>:<case>:<trial>`),
   "eval warnings today" (`event: eval_* and log.level: warning`).

### Alerts

| Alert | Condition | Severity |
|---|---|---|
| Eval dead letters | `toolkit_outbox_dead_letters{event_type=~"evals\\..*"} > 0` for 10 min | warning |
| Run stuck | an `eval_run_started` with no `eval_run_settled` for the same `run_id` after 6 h | warning |
| Spend spike | `increase(toolkit_eval_spend_usd_total[1h]) > 50` | warning |
| Eval breakers opening | `increase(toolkit_eval_breaker_open_total[15m]) > 3` | info |
| Queue growing | `toolkit_eval_queue_depth{stage="shard"}` increased for 30 min and > 50 | info |
```

**Tests.** `make docs-check` (the repo's docs gate) passes; NEW `tests/docs/test_dashboards_evals.py::test_every_eval_name_documented`
reads `docs/dashboards.md` and asserts that the eleven D-191 event names and the nine D-192 metric names appear in the
"## Evaluations" section.

**Acceptance.** `make docs-check && .venv/bin/pytest -q tests/docs/test_dashboards_evals.py`

**Done when.** [ ] section appended verbatim · [ ] mapping fields added · [ ] tests green.

---
### OPS-017 — Dedicated eval worker: role, event-type filters, drain on SIGTERM, readiness probe, deployment contract (S-6 / E-12, D-173, D-185)

**Goal.** From P2, eval shards run in a separate deployment of the same image: API pods never claim `evals.*`,
worker pods claim only `evals.*`, a SIGTERM lets in-flight shards finish within `outbox.drain_s`, `/ready` can check
that the outbox worker is alive, and the platform team has the env vars, probes and egress allowlist to deploy it.

**Depends on.** OPS-004 … OPS-008.

**Config (new keys; not eval keys, so not in 00 §N — defaults keep today's behaviour).**

| Key | Type | Default | Meaning |
|---|---|---|---|
| `outbox.event_types.include` | `list[str]` | `[]` | when non-empty, the pod claims only these types |
| `outbox.event_types.exclude` | `list[str]` | `[]` | the pod never claims these types |
| `outbox.drain_s` | `float ≥ 0` | `0.0` | seconds a stopping pod waits for running handlers after it stops claiming |
| `server.ready_checks` | `list[Literal["db", "outbox"]]` | `["db"]` | what `/ready` verifies |

Patterns are an exact event type or a prefix ending in `.*` (`"evals.*"`); any other `*` is refused at config load with
`ValueError("outbox.event_types: only a trailing .* wildcard is allowed: <pattern>")`.

**Files.**

1. CHANGED `Pkg/outbox/config/config.py`:

```python
class OutboxEventTypesConfig(BaseModel):
    """Which event types this pod claims (a dedicated worker includes evals.*, an API pod excludes it)."""
    model_config = ConfigDict(extra="forbid")
    include: list[str] = Field(default_factory=list[str])
    exclude: list[str] = Field(default_factory=list[str])
    # field_validator on both: every pattern is "<type>" or "<prefix>.*" (message above).
```

   `OutboxConfig` gains `event_types: OutboxEventTypesConfig = Field(default_factory=OutboxEventTypesConfig)` and
   `drain_s: float = Field(default=0.0, ge=0)`.
2. CHANGED `Pkg/outbox/models/scheduling.py`: `SchedulingSettings` gains `include: tuple[str, ...] = ()` and
   `exclude: tuple[str, ...] = ()` (frozen model, so the dispatcher carries them); the composition root that builds
   `SchedulingSettings` from `OutboxConfig` (`grep -rn "SchedulingSettings(" Pkg/agent_bootstrap`) passes
   `include=tuple(cfg.event_types.include), exclude=tuple(cfg.event_types.exclude)`.
3. CHANGED `Pkg/outbox/infra/stores/database_outbox_claims.py`, `_ranked_pending(now, scheduling)`: add to its WHERE
   clause, per pattern, `event_type == p` (exact) or `event_type LIKE '<prefix>.%'` (for `<prefix>.*`):
   `or_(*include_clauses)` when `include` is non-empty, and `not_(or_(*exclude_clauses))` when `exclude` is non-empty.
   Filtering inside the ranking keeps the fairness ranks and the per-key allowance correct. `_select_candidate_ids`
   passes `scheduling` to `_ranked_pending`. Handlers stay registered on every pod (publishing reads the registration),
   only claiming is filtered; `recover_stale` and `purge_settled` are unchanged (any pod may take back a lapsed lease;
   the filter then decides who claims it again).
4. CHANGED `Pkg/outbox/services/lifespan.py`: `outbox_shutdown(service, worker_task, *, drain_s: float = 0.0)`. New
   order: (1) cancel the worker loop task (no new claims); (2) when `drain_s > 0`: `with
   contextlib.suppress(TimeoutError): await asyncio.wait_for(service.drain(), drain_s)` and log `outbox_drained` with
   `seconds` and `left = <handlers still running>`; (3) `await service.stop_handlers()` (cancels what is left and
   hands its rows back to `pending`, as today); (4) broker listener and broker shutdown as today.
   CHANGED `Pkg/agent_bootstrap/app/agent.py`, `Agent.close`: the `"outbox"` step calls
   `outbox_shutdown(self.components.outbox_service, self._outbox_worker, drain_s=self.config.outbox.drain_s)` and is
   moved **first** in the `steps` list when `drain_s > 0` (a running shard still needs the stores and the app bus while
   it drains), else it keeps its place. A shard cancelled at the end of the drain writes nothing more; its row goes back
   to `pending` and another worker resumes it through `done_keys` (OPS-007).
5. Readiness (D-185). CHANGED `Pkg/agent_bootstrap/config/sections.py`, `ServerConfig`: `ready_checks:
   list[Literal["db", "outbox"]] = Field(default_factory=lambda: ["db"])`. CHANGED
   `Pkg/agent_bootstrap/api/services/health.py`: `HealthService` gains `bind_outbox(self, alive: Callable[[], bool])
   -> None` (stores the probe) and `ready()` runs, in order, the checks listed in `config.server.ready_checks`: `db`
   = the existing `SELECT 1`; `outbox` = `self._outbox_alive is not None and self._outbox_alive()`, else
   `raise ServiceUnavailableError("outbox", details={"status": "unready", "reason": "outbox"})`. CHANGED `Agent`:
   new method `outbox_alive(self) -> bool: return self._outbox_worker is not None and not
   self._outbox_worker.done()`; at the end of `Agent.__init__`: `self.services.health.bind_outbox(self.outbox_alive)`.
6. Role. CHANGED `Pkg/agent_bootstrap/api/app.py`, `register_routers`: first lines
   `if os.environ.get("ADK_ROLE", "api") == "worker": app.include_router(health.build_router(health=services.health));
   return` — a worker serves `/healthcheck`, `/ready` and `/metrics` only (D-173). Any other value than `api` and
   `worker` raises `ConfigurationError("ADK_ROLE must be api or worker")` at startup (checked in `create_app`).
7. NEW `examples/backends/copilot/agent/config/worker.yaml` (overlay for the worker deployment):

```yaml
# The dedicated eval worker (S-6): claims only evals jobs, drains on SIGTERM, is ready only with a live outbox worker.
outbox:
  event_types: {include: ["evals.*"]}
  drain_s: 300
server:
  ready_checks: [db, outbox]
```

   and NEW `examples/backends/copilot/agent/config/api.yaml` (overlay for API pods once workers exist):

```yaml
outbox:
  event_types: {exclude: ["evals.*"]}
```

8. NEW `docs/eval-worker.md` — the deployment contract (the repo ships no manifests; the platform team writes them).
   Content, exactly these sections:
   - **Process.** Same image and entry point as the API (`python -m adk_agentic_toolkit serve <agent_dir> --overlay
     agent/config/worker.yaml`), env `ADK_ROLE=worker`. Replicas: start with 2; scale on
     `toolkit_eval_queue_depth{stage="shard"}` (target 10 per replica). API pods add `--overlay agent/config/api.yaml`.
   - **Env vars.** Required: `ADK_ROLE=worker`, `DATABASE_URL`, `OPENROUTER_API_KEY` (or the provider key the agent
     uses), `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (artifact bucket), `DOCLING_URL`, `GOTENBERG_URL`,
     `PHOENIX_COLLECTOR_ENDPOINT`, `LOG_FORMAT=filebeat`, `LOG_LEVEL=INFO`, `POD_NAME` (from the downward API, used as
     `streaming.pod_id`). Not set on workers: `JWT_SECRET` is still read by the shared config but no route needs it.
   - **Probes.** liveness `GET /healthcheck` (period 10 s); readiness `GET /ready` (period 10 s; fails when the DB or
     the outbox worker task is down); `terminationGracePeriodSeconds: 330` (= `outbox.drain_s` 300 + 30).
   - **Metrics.** `GET /metrics` scraped every 30 s.
   - **Egress allowlist (L3, D-173).** Only: the model provider (`openrouter.ai:443`), docling (`DOCLING_URL`),
     Gotenberg (`GOTENBERG_URL`), the Phoenix collector, PostgreSQL, the broker (PostgreSQL or Redis) and the object
     store endpoint; DNS. The object-store credentials of the worker are scoped by bucket policy to the `evals/` prefix
     for writes and deletes (and read of `evals/fixtures/`). NetworkPolicy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: eval-worker-egress
spec:
  podSelector:
    matchLabels: {app: copilot, role: eval-worker}
  policyTypes: [Egress]
  egress:
    - to: [{namespaceSelector: {}, podSelector: {matchLabels: {k8s-app: kube-dns}}}]
      ports: [{protocol: UDP, port: 53}, {protocol: TCP, port: 53}]
    - to: [{podSelector: {matchLabels: {app: postgres}}}]
      ports: [{protocol: TCP, port: 5432}]
    - to: [{podSelector: {matchLabels: {app: docling}}}]
      ports: [{protocol: TCP, port: 5001}]
    - to: [{podSelector: {matchLabels: {app: gotenberg}}}]
      ports: [{protocol: TCP, port: 3000}]
    - to: [{podSelector: {matchLabels: {app: phoenix}}}]
      ports: [{protocol: TCP, port: 4317}, {protocol: TCP, port: 6006}]
    - to: [{podSelector: {matchLabels: {app: minio}}}]
      ports: [{protocol: TCP, port: 9000}]
    # The model provider: an egress gateway or proxy that only forwards to openrouter.ai:443 (a NetworkPolicy cannot
    # name a DNS host); its pods carry the label below.
    - to: [{podSelector: {matchLabels: {app: egress-proxy-model-provider}}}]
      ports: [{protocol: TCP, port: 443}]
```

     Bucket policy (S3 JSON) for the worker's credentials:

```json
{"Version": "2012-10-17", "Statement": [
  {"Effect": "Allow", "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject"], "Resource": ["arn:aws:s3:::<bucket>/evals/*"]},
  {"Effect": "Deny", "Action": ["s3:PutObject", "s3:DeleteObject"], "NotResource": ["arn:aws:s3:::<bucket>/evals/*"]}
]}
```

   - **Egress check.** `python scripts/eval_worker_egress_check.py` run inside a worker pod must print `egress ok`
     (see file 9).
9. NEW `scripts/eval_worker_egress_check.py` (budget 60 lines): tries a TCP connect (2 s timeout) to `example.com:443`
   and to `1.1.1.1:443`; prints `egress ok` and exits 0 when both fail; prints `egress OPEN to <host>` and exits 1
   when either succeeds.

**Tests.**

- NEW `tests/outbox/infra/test_event_type_filter.py`: rows `evals.shard`, `evals.finalize`, `documents.ingest`;
  `include=("evals.*",)` claims only the two evals rows; `exclude=("evals.*",)` claims only `documents.ingest`;
  `include=("documents.ingest",)` exact match; a pattern `"ev*als"` → `ValueError` at config load.
- NEW `tests/outbox/services/test_drain.py`: a handler sleeping 0.3 s; `outbox_shutdown(..., drain_s=1.0)` returns
  after the handler finished (row `processed`); with `drain_s=0.1` the handler is cancelled and its row is back to
  `pending` (S-6: "a SIGTERM during a shard finishes it before exit, within drain_s").
- NEW `tests/agent_bootstrap/api/test_ready_outbox.py`: `ready_checks=["db","outbox"]` and a done worker task → 503
  with `reason == "outbox"`; alive → 200; default `["db"]` ignores the outbox.
- NEW `tests/agent_bootstrap/api/test_worker_role.py`: `ADK_ROLE=worker` → `/healthcheck` 200, `/v1/sessions` 404,
  `/v1/evals/runs` 404; `ADK_ROLE=other` → `ConfigurationError`.
- NEW `tests/evals/test_worker_split.py` (S-6 acceptance): two agents on one SQLite file DSN and the memory broker —
  "api" with `exclude: ["evals.*"]` and "worker" with `include: ["evals.*"]`; start a run through the api agent;
  dispatch on the api agent 5 times: no `evals.*` row leaves `pending`; dispatch on the worker until settled: the run
  `succeeded`.

**Acceptance.**

```
.venv/bin/pytest -q tests/outbox tests/agent_bootstrap/api/test_ready_outbox.py tests/agent_bootstrap/api/test_worker_role.py tests/evals/test_worker_split.py
make check
```

**Done when.** [ ] include/exclude filters in the claim · [ ] drain on shutdown · [ ] `outbox` readiness check ·
[ ] worker role serves probes only · [ ] two overlays + `docs/eval-worker.md` + egress check script · [ ] tests green.

---
### SBX-007 — Generic replay MCP server and gating of MCP tools (S-5 generic part, D-168)

**Goal.** Each MCP server the agent configures is, in the sandbox, either a local replay server serving the
dataset's cassette or world-state fixture for that server, or dropped; MCP calls pass the same gate as toolkit tools.

**Depends on.** SBX-002, SBX-003, SBX-004.

**Files.**

1. NEW `Pkg/evals/services/sandbox/replay_mcp.py` (budget 160 lines) — a stdio MCP server, built like
   `examples/backends/copilot/src/mock_mcp/*.py` but with the low-level server so tools come from data:

```python
"""Replay MCP server (D-168): lists a cassette's tools and answers each call from its recorded calls.

Run: python -m adk_agentic_toolkit.evals.services.sandbox.replay_mcp --cassette <file.json>"""

def build_server(cassette: CassetteContent) -> Server: ...
def main(argv: Sequence[str] | None = None) -> int: ...
```

   - `list_tools` → one `mcp.types.Tool(name=t.name, description=t.description, inputSchema=t.input_schema or
     {"type": "object"}, annotations=ToolAnnotations(readOnlyHint=t.read_only))` per `cassette.tools`.
   - `call_tool(name, arguments)` → `call_key(name, arguments)` among `cassette.calls`: hit → one `TextContent` with
     `canonical_json(result)`; miss → `TextContent` with `{"error": "fixture_missing: no recorded answer for
     <name> with these arguments"}` and `isError=True`; a tool with `read_only = False` (never reached: the gate
     intercepts it) → `{"status": "accepted (sandbox)"}`.
   - `main` reads `--cassette` (a JSON file holding a `CassetteContent` dump) and runs `mcp.server.stdio.stdio_server`.
2. NEW `Pkg/evals/services/sandbox/replay.py` (budget 120 lines):

```python
class ReplayServers:
    """The mcp_servers of the run overlay (D-168)."""
    def __init__(self, app_servers: Sequence[JsonObject]) -> None: ...   # the app's mcp_servers dumps
    def servers(self, fixtures: SandboxFixtures, workdir: Path) -> list[JsonObject]: ...
```

   `servers` algorithm: for each app server `s` (in config order): `cassette` = merge of every `CassetteContent` with
   `server == s["name"]` (tools by name, last wins; calls concatenated) plus every `WorldStateContent` with `server ==
   s["name"]`, whose `records` are read as `{tool: [{"args": {...}, "result": ...}, …]}` and appended as calls (a tool
   only in a world state is listed with `input_schema {"type": "object"}`, `read_only=True`). No fixture names the
   server → it is dropped. Else write `workdir / f"replay_{name}.json"` and emit `{"name": s["name"], "transport":
   "stdio", "command": sys.executable, "args": ["-m", "adk_agentic_toolkit.evals.services.sandbox.replay_mcp",
   "--cassette", str(path)], "env": {}, "headers": {}, "forward_user_token": False, "timeout": s.get("timeout", 5.0),
   "progress": s.get("progress", {}), "done": s.get("done", {}), "source": s.get("source"), "actions":
   s.get("actions")}` (keys absent in the original are omitted). `forward_user_token` is forced false: the worker has
   no user token, so a live server could only fail closed anyway (D-168).
3. CHANGED `Pkg/agent_bootstrap/runtime/mcp_adk.py`: in `_tagged(...).Tagged.get_tools`, wrap each tagged tool in
   `GatedMcpTool(tool)`:

```python
class GatedMcpTool(BaseTool):
    """An MCP tool behind the bound sandbox gate; the plain tool when no gate is bound."""
    def __init__(self, inner: BaseTool) -> None:
        super().__init__(name=inner.name, description=inner.description, is_long_running=inner.is_long_running,
                         custom_metadata=inner.custom_metadata)
        self._inner = inner

    def _get_declaration(self): return self._inner._get_declaration()

    async def run_async(self, *, args, tool_context):
        gate = TOOL_GATE.get()
        if gate is None:
            return await self._inner.run_async(args=args, tool_context=tool_context)
        meta = self.custom_metadata or {}
        effects = "read" if meta.get(MCP_READ_ONLY) and not meta.get(MCP_ACTION) else "external"
        name = f"{meta.get(MCP_SERVER, '')}.{self.name}"
        decision = await gate.decide(tool=name, effects=effects, args=dict(args), executor="server")
        if not decision.run:
            return decision.answer
        result = await self._inner.run_async(args=args, tool_context=tool_context)
        gate.note_result(tool=name, args=dict(args), result=result)
        return result
```

   (The MCP tool name the cassette and the gate use is `<server>.<tool>`, as skills reference it.) For MCP actions the
   gate is consulted before ADK's own confirmation of the inner tool: in the sandbox an MCP action becomes an intent
   without a confirmation pause.
4. CHANGED `Pkg/tools/models/gate.py`: `ToolGate` gains `def note_result(self, *, tool: str, args: JsonObject, result:
   JsonValue) -> None: ...`; `gated()` (SBX-004) calls it after running the body. `TrialGate.note_result` in replay
   mode: when the result's JSON text contains `"fixture_missing:"` → record `fixture_missing` and flag it (the replay
   server's miss); in capture mode: see SBX-008.
5. Wiring: 05's `build_evals` passes `replay=ReplayServers([s.model_dump() for s in config.mcp_servers])` from P2.

**Tests.**

- NEW `tests/evals/services/sandbox/test_replay_mcp.py`: start the server as a subprocess with a 2-call cassette through
  `mcp.client.stdio.stdio_client`; `list_tools` lists both tools with `readOnlyHint`; a recorded call returns its result;
  an unknown argument set returns the `fixture_missing` error.
- NEW `tests/evals/services/sandbox/test_replay_servers.py`: a server with a cassette → replaced (stdio, args point at a
  file holding the merged cassette, `forward_user_token is False`); a server without fixture → dropped; world-state
  records become calls.
- NEW `examples/backends/copilot/tests/test_sandbox_mcp.py` (S-5 acceptance): a copilot sandbox with a cassette for the
  `moodys` server: `moodys.findEntity` is answered from the cassette; `moodys.addToWatchlist` becomes an intent; the
  app's real `mock_mcp/moodys_server.py` process is never started (assert no subprocess with that path); the app's
  `MemoLedger` is untouched.

**Acceptance.** `.venv/bin/pytest -q tests/evals/services/sandbox` and `cd examples/backends/copilot && ../../../.venv/bin/pytest -q tests/test_sandbox_mcp.py`

**Done when.** [ ] replay server lists and answers from data · [ ] servers replaced or dropped · [ ] MCP calls gated ·
[ ] tests green.

---

### SBX-008 — Capture mode: a read-only cassette from the live system (S-7, D-174)

**Goal.** With the owner's consent, once per dataset version, run each selected case once against the live read-only
tools and store what they returned as `cassette` fixtures marked `captured`.

**Depends on.** SBX-003, SBX-004, SBX-007; 05's route row 23 and fixture store.

**Rules (D-174).** The route (05) answers 422 `evals.capture_requires_consent` when `consent` is false; 409
`evals.capture_done` when the dataset already has a fixture named `capture-v{latest_version}-…`; 422
`evals.capture_tool_not_read` (param `tools` = sorted names joined with ", ") when the pre-check below finds tools;
else it publishes `evals.capture` (`EvalJobPayload(ref_id=dataset_id, params={"case_ids": […],
"dataset_version": latest_version})`) and answers 202.

**Files.**

1. NEW `Pkg/evals/services/sandbox/capture.py` (budget 240 lines):

```python
def capture_precheck(cases: Sequence[JsonObject], effects: Mapping[str, str]) -> list[str]:
    """The write/external tools the cases expect to be called: every name in a trajectory expectation's
    expected tools and in a trajectory or contract expectation's expected_intents whose effects (by tool name,
    "unknown" for a name not in *effects*) is not "read" or "none". Sorted, unique. Empty = capture may run."""


class CaptureService:
    def __init__(self, *, sandboxes: SandboxFactory, cases: CaseSource, work: TrialWork, fixtures: FixtureWriter,
                 changed: ProgressSink, config: EvalsConfig) -> None: ...
    async def handle(self, event: TypedOutboxEvent[EvalJobPayload], ctx: HandlerContext) -> None: ...
```

   `effects` is the map tool name → effects of the app agent's tool registry (05 builds it once at boot from the
   agent's `ToolDefinition`s plus `<server>.<tool>` → `read`/`external` from MCP metadata).
   `handle` algorithm:
   1. Load the snapshots of `params["case_ids"]` at `params["dataset_version"]`.
   2. Build a **capture** sandbox with NEW `SandboxFactory.build_capture(run_like, snapshots) -> SandboxAgent` (in
      `factory.py`, +40 lines; `SandboxBuilder.__call__` gains the keyword `live: bool = False`, and
      `build_sandbox_agent(..., live=True)` skips its step 1 so `extensions=[]`): like `for_shard` but (a)
      the run overlay keeps the app's own `mcp_servers` (live, `forward_user_token` as configured — it fails closed
      without a token), (b) extensions are mounted with their default constructors (`for_sandbox` is not called: the
      live providers are read), (c) `SandboxGate(fixtures=<empty>, mode="capture")`. `run_like` is an `EvalRunRow`
      built in memory (never stored) with `run_id = job_id`, the dataset's agent and its `current_version`, `owner`,
      `trials = 1`.
   3. For each case, one trial (`trial_index = 0`, session `f"eval-{job_id[:8]}-{case_id[:8]}-0"`) through
      `TrialWork.run` inside `eval_traffic()` and `gate_scope(...)`. In capture mode the gate runs `none` and `read`
      calls, blocks the rest (SBX-004 step 3), and `note_result` appends `CassetteCall(tool, args, result)` for every
      `read` call, grouped by server (`""` for toolkit tools, the prefix before the first `.` for MCP tools — the
      cassette then stores the tool name without the prefix) and keeps each MCP tool's declaration
      (`name`, `description`, `input_schema`, `read_only=True`) as a `CassetteTool`. A call key recorded twice keeps
      its first result.
   4. Dispose the sandbox. Write one fixture per server group through 05's `FixtureWriter.add_json(dataset_id,
      kind="cassette", name=f"capture-v{dataset_version}-{server or 'tools'}", content=<CassetteContent dump>,
      captured=True, created_by=owner)`.
   5. Publish `evals_changed` (`EvalChangedEvent(kind="fixtures", id=dataset_id)`) on the app bus; on any exception
      publish it too, then re-raise (the job retries once, D-131 "other jobs").
2. The capture handler is registered as `CAPTURE` by `wire_eval_jobs` through `evals.job_handlers()` (05 includes
   `CaptureService.handle` from P2).

**Tests.** NEW `tests/evals/services/sandbox/test_capture.py`:

- `test_precheck_lists_write_tools` (a trajectory expecting `create_entity` → `["create_entity"]`; only reads → `[]`).
- `test_capture_records_reads_only`: FakeLlm scripted to call `list_deals` (read) then `mark_reviewed` (write) → one
  cassette call for `list_deals`; `mark_reviewed` blocked (`sandbox_blocked`), the live ledger unchanged.
- `test_captured_fixture_flag_and_name`: fixture `capture-v3-tools`, `captured is True`.
- `test_replay_byte_identical` (S-7 acceptance): a normal sandbox trial of the same case with the captured cassette
  attached and the replay toolkit cassette: the `list_deals` result the agent received equals, byte for byte
  (`canonical_json`), the one recorded during capture.

**Acceptance.** `.venv/bin/pytest -q tests/evals/services/sandbox/test_capture.py`

**Done when.** [ ] pre-check · [ ] capture sandbox on live read tools only · [ ] captured cassettes stored once per
version · [ ] replay identical · [ ] tests green.

---

## 3. Phase LATER (not built — D-006, D-260)

### OPS-018 — CI eval workflow (E-13, developer mode)

**Goal (when LATER is opened).** A GitHub Actions job that runs a dataset against a repo agent on demand, nightly and
on PRs labelled `run-evals`, posts the paired verdict and uploads the report and the trace bundles. It depends on
LATER items (`--gate=paired`, repo-agent resolver, D-260) and is **not built** in P1–P3.

**File (LATER).** NEW `.github/workflows/evals.yml`, exactly:

```yaml
name: evals
on:
  workflow_dispatch:
    inputs:
      dataset: {description: "Dataset YAML under examples/backends/copilot/evals/", required: true, default: "charts.yaml"}
  schedule:
    - cron: "0 2 * * *"
  pull_request:
    types: [labeled, synchronize]
concurrency:
  group: evals-${{ github.ref }}
  cancel-in-progress: true
jobs:
  evals:
    if: github.event_name != 'pull_request' || contains(github.event.pull_request.labels.*.name, 'run-evals')
    runs-on: ubuntu-latest
    timeout-minutes: 60
    env:
      OPENROUTER_API_KEY: ${{ secrets.OPENROUTER_API_KEY }}
      LOG_FORMAT: json
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
        with: {python-version: "3.12"}
      - run: uv sync --all-extras
      - name: Download the baseline report
        uses: dawidd6/action-download-artifact@v6
        with: {workflow: evals.yml, branch: main, name: eval-report, path: baseline, if_no_artifact_found: warn}
      - name: Run the evaluation
        working-directory: examples/backends/copilot
        run: >
          ../../../.venv/bin/python -m adk_agentic_toolkit eval . evals/${{ github.event.inputs.dataset || 'charts.yaml' }}
          --overlay agent/config/test.yaml --trials 3 --stats --gate=paired
          --baseline ../../../baseline/report.json --json ../../../report.json
      - name: Export the trace bundles
        if: always()
        run: .venv/bin/python -m adk_agentic_toolkit eval bundle "$(jq -r .run_id report.json)" --out bundles.jsonl examples/backends/copilot --overlay examples/backends/copilot/agent/config/test.yaml
      - uses: actions/upload-artifact@v4
        if: always()
        with: {name: eval-report, path: "report.json\nbundles.jsonl", retention-days: 30}
      - name: Post the verdict
        if: github.event_name == 'pull_request'
        env: {GH_TOKEN: "${{ github.token }}"}
        run: gh pr comment ${{ github.event.pull_request.number }} --body "$(jq -r .verdict_markdown report.json)"
```

**Done when (LATER).** A PR labelled `run-evals` gets a comment with the paired verdict and the run's artifacts hold
`report.json` and `bundles.jsonl`. Until then the file is not created.

---

## 4. Cross-checks for the implementer

1. **Names that must match other files.** Event types (D-029) = `EVENT_TYPES`; app-event keys (D-028) are published only
   by `ProgressPublisher` and the jobs' `evals_changed`; run-log codes = `CODES` = 03 §8; bundle = 03 §2.15; log events
   = D-191; metrics = D-192; stamps = D-193.
2. **Rules this file adds (not in 00, binding here):** the `evals/services/sandbox/` path of D-161/D-168 (§0.1); the
   idempotency keys of OPS-004 other than finalize's; the cancel algorithm's `processing_count` and 10 s deferred
   finalize (OPS-008); spend windows by run creation time (OPS-009); the tool-effects meaning and the 75 annotations
   (SBX-001); the fixture content models (SBX-002); `Extension.for_sandbox` (SBX-003); the `TOOL_GATE` context-variable
   seam and the gate order (SBX-004); the new outbox/server config keys of OPS-017 (`outbox.event_types`,
   `outbox.drain_s` default 0, `server.ready_checks` default `["db"]`); the capture pre-check (SBX-008).
3. **Grep checks before closing P1:**
   - `grep -rn "trials_done +=\|shards_done +=\|spent_usd +=" src/adk_agentic_toolkit/evals` → nothing (D-136).
   - `grep -rn "app_events" src/adk_agentic_toolkit/evals` → nothing (the bus is reached only through `ProgressSink`).
   - `grep -rln "from adk_agentic_toolkit.agent_bootstrap" src/adk_agentic_toolkit/evals` → nothing (tach).
   - `.venv/bin/python scripts/check_tool_effects.py` → exit 0.
