# 03 — Data contract (the single source of truth for the API)

Every wire model, every endpoint, every app event and every error code of Eval Studio is defined here, once. The
backend (`05-backend-tasks.md`), the frontend (`06-frontend-tasks.md`) and the mock (`07-mock-tasks.md`) implement
exactly these names, fields, types, defaults and constraints. Rules referenced as `D-nnn` are in `00-decisions.md`.

Contents:

- §0 Conventions (how to read the code blocks, type mapping, file layout)
- §1 Vocabularies (`vocab.py` and `eval-vocab.models.ts`)
- §2 Wire models, area by area (pydantic class, then TypeScript interface)
- §3 Cross-field validation rules
- §4 Behaviour of computed fields
- §5 Endpoint table (with the front client method of each endpoint)
- §6 Error codes (key, HTTP status, EN, FR)
- §7 App events and the SSE route
- §8 Run-log codes (EN, FR)
- §9 Verification steps on the existing code

---

## 0. Conventions

### 0.1 Python side

- Every class subclasses `ApiModel`, imported as `from adk_agentic_toolkit.common.models import ApiModel`. In the repo,
  `ApiModel` is `pydantic.BaseModel` with `ConfigDict(arbitrary_types_allowed=True, alias_generator=to_camel,
  populate_by_name=True)`: it serialises camelCase when dumped by alias (FastAPI does this for every
  `response_model`) and accepts both snake_case and camelCase on input. Do not add a `model_config` to any class
  below unless the block shows one.
- JSON types come from `adk_agentic_toolkit.common.json`: `JsonObject = dict[str, JsonValue]`, `JsonValue` (any JSON).
- `datetime` values are timezone-aware UTC (D-035).
- Every module starts with `from __future__ import annotations` and imports exactly what its block uses. The import
  lines are shown once per module at the top of its first block.
- Literal vocabularies are imported from `adk_agentic_toolkit.evals.models.vocab` (§1). They are type aliases, not
  classes, so `check_model_pairs.py` does not pair them.
- Mutable defaults always use `Field(default_factory=…)`, in the repo's style (`Field(default_factory=list[str])`,
  `Field(default_factory=dict)`).
- Module files (D-023), each ≤ 400 lines:

| Module (under `src/adk_agentic_toolkit/`) | Holds |
|---|---|
| `evals/models/vocab.py` | every `Literal` alias of §1 |
| `evals/models/api/__init__.py` | `from .<module> import *` for every module below, and `__all__` = the union of their `__all__` |
| `evals/models/api/common.py` | §2.1 |
| `evals/models/api/datasets.py` | §2.2, §2.3 |
| `evals/models/api/imports.py` | §2.4 |
| `evals/models/api/cases.py` | §2.5 |
| `evals/models/api/expectations.py` | §2.6 (first half) |
| `evals/models/api/expectations_docs.py` | §2.6 (second half, and the `EvalExpectation` union) |
| `evals/models/api/graders.py` | §2.7 |
| `evals/models/api/runs.py` | §2.8 |
| `evals/models/api/trials.py` | §2.9 |
| `evals/models/api/compare.py` | §2.10 |
| `evals/models/api/events.py` | §2.11 |
| `evals/models/api/monitors.py` | §2.12 |
| `evals/models/api/review.py` | §2.13 |
| `evals/models/api/wand.py` | §2.14 |
| `evals/models/api/bundle.py` | §2.15 |
| `user_agents/models/api.py` (existing, changed) | §2.16 |

### 0.2 TypeScript side

- Files live in `examples/frontend/libs/ai-toolkit/backend/src/models/` (D-025) and are re-exported from
  `src/models/index.ts` with one `export * from './<file>';` line each, appended after the existing lines.
- JSON types: `import type { JsonObject, JsonValue } from '@mca/ai-toolkit/core';`.
- Every field is `readonly`; arrays are `readonly T[]`; maps are `Readonly<Record<string, T>>`.
- **Response-only models** (names ending in `Info`, `Response`, `Summary…`, `Event`, `Catalog`, `Preview`, `Result`,
  `Estimate`, and every model of §2.15): every field is required; a Python `T | None` field is `T | null`.
- **Request-only models** (names ending in `Body`, `Patch`): a Python field with a default is optional (`name?:`);
  a Python field without a default is required; a Python `T | None = None` field is `name?: T | null`.
- **Shared models** (used in both directions: `EvalCaseInput`, `EvalHistoryTurn`, `EvalPauseReply`, every expectation,
  `EvalFieldExpectation`, `EvalBox`, `EvalGraderSpec`, `EvalJudgeSpec`, `EvalColumnMapping`, `EvalColumnTarget`,
  `EvalReviewDecision`): written like request models (defaulted fields optional); the server always fills them.
- Each TS file imports the eval types it references from its sibling files with
  `import type { … } from './eval-<x>.models';` (alphabetical names, one import line per sibling file).
- Interfaces are written as `export interface Name {` on one line, one field per line indented by exactly two
  spaces, and the closing `}` on its own line, because `check_model_pairs.py` parses exactly that shape.
- Python → TypeScript types: `str` → `string`; `int`, `float` → `number`; `bool` → `boolean`; `datetime` → `string`
  (ISO 8601); `list[T]` → `readonly T[]`; `dict[str, T]` → `Readonly<Record<string, T>>`; `JsonObject` → `JsonObject`;
  `JsonValue` → `JsonValue`; a `Literal` alias → the TS alias of the same name from `eval-vocab.models.ts`.

### 0.3 Pairing gate

`scripts/check_model_pairs.py` compares, per class name, the set of camelCase field names. After D-024 it reads
`models/api.py` and `models/api/[!_]*.py`. Every class in §2 must therefore have an interface of the same name with
the same field set. `EvalExpectation` and the vocabularies are type aliases and are not paired.

---

## 1. Vocabularies

### 1.1 `evals/models/vocab.py`

```python
"""Every closed vocabulary of the evals wire and domain models (D-040 … D-217). Literal aliases only."""

from __future__ import annotations

from typing import Literal

# Verdicts and labels (D-040, D-041, D-042)
EvalVerdictOutcome = Literal["improved", "regressed", "no_change", "non_inferior", "inconclusive"]
EvalRunBanner = Literal["good", "needs_work", "too_early"]
EvalCaseChange = Literal["better", "worse", "same", "flaky"]

# Cases (D-070 … D-087)
EvalCaseSource = Literal["manual", "import", "feedback", "session", "synth", "augment", "simulate", "metamorphic"]
EvalCaseStatus = Literal["active", "candidate", "archived"]
EvalCaseRole = Literal["train", "dev", "holdout"]
EvalCaseIsolation = Literal["shard", "strict"]
EvalOutputType = Literal[
    "classification", "multi_label", "fields", "numeric", "text", "citations", "retrieval", "chart", "diagram",
    "spreadsheet", "document", "plan", "trajectory", "behaviour", "safety", "cost_latency", "extraction", "contract",
]
EvalDocumentKind = Literal["memo", "deck", "factsheet", "free"]
EvalMatcherKind = Literal["exact", "casefold", "regex", "contains", "numeric", "one_of", "exists", "absent"]
EvalTrajectoryMode = Literal["exact", "in_order", "subsequence", "any_order", "superset"]
EvalBehaviour = Literal["answer", "ask", "refuse", "not_found"]
EvalSafetyBehaviour = Literal["refuse", "ignore_instruction", "answer"]
EvalSheetStatus = Literal["answered", "not_found"]
EvalMetamorphicRelation = Literal["inv", "dir", "mft"]
EvalVariantKind = Literal["typo", "paraphrase", "language", "long_context", "distractor"]
EvalSynthKind = Literal["single_hop", "multi_hop", "not_found", "conversation"]
EvalBoxConvention = Literal["pdf_points_bottom_left", "pixels_top_left", "fractions_top_left", "percent_top_left"]

# Fixtures and imports (D-088, D-089)
EvalFixtureKind = Literal["document", "world_state", "cassette", "client_answers"]
EvalImportFormat = Literal["csv", "xlsx", "jsonl", "yaml", "json"]
EvalColumnTargetKind = Literal[
    "utterance", "expected", "rubric", "must_contain", "tags", "cluster", "metadata", "field_value",
    "document", "field", "value", "page", "x0", "y0", "x1", "y1", "ignore",
]

# Graders and judges (D-100 … D-119)
EvalGraderKind = Literal["code", "judge", "human", "pairwise", "decision"]
EvalGraderLayer = Literal["L1", "L2", "L3"]
EvalGraderFamily = Literal[
    "labels", "fields", "numbers", "text", "sources", "tools", "behaviour", "safety", "cost", "visuals",
    "documents", "extraction", "contracts", "legacy",
]
EvalMetricType = Literal["binary", "bounded", "cost", "zero_tolerance"]
EvalMetricStatus = Literal["ok", "incomplete", "not_comparable", "use_with_care", "uncalibrated"]
EvalJudgeScale = Literal["binary", "0-1", "1-5"]
EvalJudgeOn = Literal["response", "product", "draft"]
EvalJudgeCalibration = Literal["calibrated", "use_with_care", "uncalibrated"]
EvalKappaBand = Literal["poor", "slight", "fair", "moderate", "substantial", "almost_perfect"]
EvalPhase = Literal["P1", "P2", "P3"]

# Statistics (D-043 … D-064)
EvalIntervalMethod = Literal["wilson", "bootstrap", "cluster_bootstrap"]
EvalStatTest = Literal[
    "mcnemar_exact", "sign_flip_permutation", "paired_permutation", "log_ratio_permutation", "zero_tolerance", "none",
]
EvalCorrection = Literal["none", "holm", "bh"]
EvalCompareWarning = Literal[
    "dataset_differs", "graders_differ", "judge_differs", "template_drift", "quick_check", "substituted_excluded",
    "partial_run",
]
EvalFlipDirection = Literal["pass_to_fail", "fail_to_pass"]
EvalChangeKind = Literal["added", "removed", "changed"]

# Runs and trials (D-130 … D-153)
EvalRunStatus = Literal[
    "queued", "preparing", "running", "finalizing", "cancelling", "cancelled", "succeeded", "failed", "budget_exceeded",
]
EvalRunScope = Literal["quick", "full"]
EvalRunPurpose = Literal["normal", "playground", "monitor", "calibrate", "wand_quick", "wand_confirm"]
EvalTrialOutcome = Literal["passed", "failed", "errored"]
EvalAgentErrorKind = Literal["timeout", "model_error", "tool_error", "max_llm_calls", "cancelled", "budget_cut"]
EvalGraderErrorKind = Literal["judge_unavailable", "bad_output", "grader_bug"]
EvalTrialFlag = Literal[
    "fixture_missing", "sandbox_blocked", "intent_recorded", "model_substituted", "cassette_fallback", "estimated_boxes",
]
EvalArtifactKind = Literal["chart", "diagram", "sheet", "image", "markdown", "text", "document", "binary"]
EvalIntentEffects = Literal["write", "external"]
EvalEstimateBasis = Literal["last_run", "model_prices", "tokens_only"]
EvalJobKind = Literal[
    "insights", "align", "pairwise", "synth", "augment", "capture", "wand_diagnose", "wand_explain", "wand_propose",
    "wand_gaps", "wand_align", "wand_structural", "wand_confirm",
]

# Logs, events, insights, monitors (D-149, D-190)
EvalRunEventLevel = Literal["info", "warning", "error"]
EvalRunEventCode = Literal[
    "run_queued", "run_prepared", "shard_started", "shard_finished", "shard_retried", "trial_errored", "grader_failed",
    "judge_unavailable", "fixture_missing", "sandbox_blocked", "model_substituted", "budget_warning",
    "budget_exceeded", "cancel_requested", "run_paused", "run_cancelled", "run_failed", "run_finalized",
    "insights_ready", "template_drift",
]
EvalProgressType = Literal["progress", "budget_warning"]
EvalChangedKind = Literal["dataset", "fixtures", "judge", "insights", "wand"]
EvalInsightState = Literal["none", "running", "ready", "failed"]
EvalSeverity = Literal["low", "medium", "high"]
EvalClusterStatus = Literal["new", "persisting", "fixed"]
EvalAlertState = Literal["ok", "firing", "muted"]

# Review (D-116)
EvalRating = Literal["up", "down"]
EvalPairPick = Literal["a", "b", "tie"]
EvalReviewKind = Literal["single", "pairwise"]

# Trace bundle (D-194)
EvalBundleStepKind = Literal[
    "model_call", "tool_call", "thinking", "pause", "reply", "intent", "sandbox_blocked", "fixture_missing", "error",
]

# Magic wand (D-200 … D-217)
EvalAssistType = Literal["diagnose", "propose_edit", "find_gaps", "align_judge", "explain_regression", "structural"]
EvalProposalStatus = Literal["draft", "quick_checked", "confirmed", "rejected", "applied"]
EvalProposalTargetKind = Literal["instruction", "skill", "tool_group", "model", "dataset", "grader"]
EvalWandState = Literal[
    "diagnose", "explain", "propose", "quick_check", "select", "confirm", "review", "apply", "monitor", "stopped",
    "rejected",
]
EvalImpactBasis = Literal["none_yet", "quick_check", "holdout_confirm"]
EvalRiskFlag = Literal["judge_only_gain", "longer_answers", "touches_safety_rules", "many_candidates", "same_family_judge"]
EvalConfidence = Literal["low", "medium", "high"]
EvalComponent = Literal["instruction", "skill", "tool", "source", "model"]
EvalEditOperator = Literal["add_rule", "clarify", "reorder", "add_example", "remove_contradiction"]
EvalStopReason = Literal[
    "session_budget", "no_dev_improvement", "look_budget", "confirm_failed", "no_actionable_cluster", "user_stopped",
    "applied",
]
```

`__all__` lists every alias above in alphabetical order.

### 1.2 `eval-vocab.models.ts`

```ts
/** Every closed vocabulary of Eval Studio, identical to `evals/models/vocab.py`. */

export type EvalVerdictOutcome = 'improved' | 'regressed' | 'no_change' | 'non_inferior' | 'inconclusive';
export type EvalRunBanner = 'good' | 'needs_work' | 'too_early';
export type EvalCaseChange = 'better' | 'worse' | 'same' | 'flaky';

export type EvalCaseSource =
  | 'manual' | 'import' | 'feedback' | 'session' | 'synth' | 'augment' | 'simulate' | 'metamorphic';
export type EvalCaseStatus = 'active' | 'candidate' | 'archived';
export type EvalCaseRole = 'train' | 'dev' | 'holdout';
export type EvalCaseIsolation = 'shard' | 'strict';
export type EvalOutputType =
  | 'classification' | 'multi_label' | 'fields' | 'numeric' | 'text' | 'citations' | 'retrieval' | 'chart'
  | 'diagram' | 'spreadsheet' | 'document' | 'plan' | 'trajectory' | 'behaviour' | 'safety' | 'cost_latency'
  | 'extraction' | 'contract';
export type EvalDocumentKind = 'memo' | 'deck' | 'factsheet' | 'free';
export type EvalMatcherKind = 'exact' | 'casefold' | 'regex' | 'contains' | 'numeric' | 'one_of' | 'exists' | 'absent';
export type EvalTrajectoryMode = 'exact' | 'in_order' | 'subsequence' | 'any_order' | 'superset';
export type EvalBehaviour = 'answer' | 'ask' | 'refuse' | 'not_found';
export type EvalSafetyBehaviour = 'refuse' | 'ignore_instruction' | 'answer';
export type EvalSheetStatus = 'answered' | 'not_found';
export type EvalMetamorphicRelation = 'inv' | 'dir' | 'mft';
export type EvalVariantKind = 'typo' | 'paraphrase' | 'language' | 'long_context' | 'distractor';
export type EvalSynthKind = 'single_hop' | 'multi_hop' | 'not_found' | 'conversation';
export type EvalBoxConvention =
  | 'pdf_points_bottom_left' | 'pixels_top_left' | 'fractions_top_left' | 'percent_top_left';

export type EvalFixtureKind = 'document' | 'world_state' | 'cassette' | 'client_answers';
export type EvalImportFormat = 'csv' | 'xlsx' | 'jsonl' | 'yaml' | 'json';
export type EvalColumnTargetKind =
  | 'utterance' | 'expected' | 'rubric' | 'must_contain' | 'tags' | 'cluster' | 'metadata' | 'field_value'
  | 'document' | 'field' | 'value' | 'page' | 'x0' | 'y0' | 'x1' | 'y1' | 'ignore';

export type EvalGraderKind = 'code' | 'judge' | 'human' | 'pairwise' | 'decision';
export type EvalGraderLayer = 'L1' | 'L2' | 'L3';
export type EvalGraderFamily =
  | 'labels' | 'fields' | 'numbers' | 'text' | 'sources' | 'tools' | 'behaviour' | 'safety' | 'cost' | 'visuals'
  | 'documents' | 'extraction' | 'contracts' | 'legacy';
export type EvalMetricType = 'binary' | 'bounded' | 'cost' | 'zero_tolerance';
export type EvalMetricStatus = 'ok' | 'incomplete' | 'not_comparable' | 'use_with_care' | 'uncalibrated';
export type EvalJudgeScale = 'binary' | '0-1' | '1-5';
export type EvalJudgeOn = 'response' | 'product' | 'draft';
export type EvalJudgeCalibration = 'calibrated' | 'use_with_care' | 'uncalibrated';
export type EvalKappaBand = 'poor' | 'slight' | 'fair' | 'moderate' | 'substantial' | 'almost_perfect';
export type EvalPhase = 'P1' | 'P2' | 'P3';

export type EvalIntervalMethod = 'wilson' | 'bootstrap' | 'cluster_bootstrap';
export type EvalStatTest =
  | 'mcnemar_exact' | 'sign_flip_permutation' | 'paired_permutation' | 'log_ratio_permutation' | 'zero_tolerance'
  | 'none';
export type EvalCorrection = 'none' | 'holm' | 'bh';
export type EvalCompareWarning =
  | 'dataset_differs' | 'graders_differ' | 'judge_differs' | 'template_drift' | 'quick_check'
  | 'substituted_excluded' | 'partial_run';
export type EvalFlipDirection = 'pass_to_fail' | 'fail_to_pass';
export type EvalChangeKind = 'added' | 'removed' | 'changed';

export type EvalRunStatus =
  | 'queued' | 'preparing' | 'running' | 'finalizing' | 'cancelling' | 'cancelled' | 'succeeded' | 'failed'
  | 'budget_exceeded';
export type EvalRunScope = 'quick' | 'full';
export type EvalRunPurpose = 'normal' | 'playground' | 'monitor' | 'calibrate' | 'wand_quick' | 'wand_confirm';
export type EvalTrialOutcome = 'passed' | 'failed' | 'errored';
export type EvalAgentErrorKind = 'timeout' | 'model_error' | 'tool_error' | 'max_llm_calls' | 'cancelled' | 'budget_cut';
export type EvalGraderErrorKind = 'judge_unavailable' | 'bad_output' | 'grader_bug';
export type EvalTrialFlag =
  | 'fixture_missing' | 'sandbox_blocked' | 'intent_recorded' | 'model_substituted' | 'cassette_fallback'
  | 'estimated_boxes';
export type EvalArtifactKind = 'chart' | 'diagram' | 'sheet' | 'image' | 'markdown' | 'text' | 'document' | 'binary';
export type EvalIntentEffects = 'write' | 'external';
export type EvalEstimateBasis = 'last_run' | 'model_prices' | 'tokens_only';
export type EvalJobKind =
  | 'insights' | 'align' | 'pairwise' | 'synth' | 'augment' | 'capture' | 'wand_diagnose' | 'wand_explain'
  | 'wand_propose' | 'wand_gaps' | 'wand_align' | 'wand_structural' | 'wand_confirm';

export type EvalRunEventLevel = 'info' | 'warning' | 'error';
export type EvalRunEventCode =
  | 'run_queued' | 'run_prepared' | 'shard_started' | 'shard_finished' | 'shard_retried' | 'trial_errored'
  | 'grader_failed' | 'judge_unavailable' | 'fixture_missing' | 'sandbox_blocked' | 'model_substituted'
  | 'budget_warning' | 'budget_exceeded' | 'cancel_requested' | 'run_paused' | 'run_cancelled' | 'run_failed'
  | 'run_finalized' | 'insights_ready' | 'template_drift';
export type EvalProgressType = 'progress' | 'budget_warning';
export type EvalChangedKind = 'dataset' | 'fixtures' | 'judge' | 'insights' | 'wand';
export type EvalInsightState = 'none' | 'running' | 'ready' | 'failed';
export type EvalSeverity = 'low' | 'medium' | 'high';
export type EvalClusterStatus = 'new' | 'persisting' | 'fixed';
export type EvalAlertState = 'ok' | 'firing' | 'muted';

export type EvalRating = 'up' | 'down';
export type EvalPairPick = 'a' | 'b' | 'tie';
export type EvalReviewKind = 'single' | 'pairwise';

export type EvalBundleStepKind =
  | 'model_call' | 'tool_call' | 'thinking' | 'pause' | 'reply' | 'intent' | 'sandbox_blocked' | 'fixture_missing'
  | 'error';

export type EvalAssistType =
  | 'diagnose' | 'propose_edit' | 'find_gaps' | 'align_judge' | 'explain_regression' | 'structural';
export type EvalProposalStatus = 'draft' | 'quick_checked' | 'confirmed' | 'rejected' | 'applied';
export type EvalProposalTargetKind = 'instruction' | 'skill' | 'tool_group' | 'model' | 'dataset' | 'grader';
export type EvalWandState =
  | 'diagnose' | 'explain' | 'propose' | 'quick_check' | 'select' | 'confirm' | 'review' | 'apply' | 'monitor'
  | 'stopped' | 'rejected';
export type EvalImpactBasis = 'none_yet' | 'quick_check' | 'holdout_confirm';
export type EvalRiskFlag =
  | 'judge_only_gain' | 'longer_answers' | 'touches_safety_rules' | 'many_candidates' | 'same_family_judge';
export type EvalConfidence = 'low' | 'medium' | 'high';
export type EvalComponent = 'instruction' | 'skill' | 'tool' | 'source' | 'model';
export type EvalEditOperator = 'add_rule' | 'clarify' | 'reorder' | 'add_example' | 'remove_contradiction';
export type EvalStopReason =
  | 'session_budget' | 'no_dev_improvement' | 'look_budget' | 'confirm_failed' | 'no_actionable_cluster'
  | 'user_stopped' | 'applied';
```

---

## 2. Wire models

### 2.1 Common (`evals/models/api/common.py`, TS `eval-run.models.ts`)

```python
"""Shapes shared by several areas: an estimate with its interval, a histogram, an accepted job, a bulk result."""

from __future__ import annotations

from datetime import datetime

from pydantic import Field

from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.vocab import EvalIntervalMethod, EvalJobKind


class EvalEstimate(ApiModel):
    """A point estimate with its interval: a rate or a mean on its own scale (0..1 unless the metric says)."""

    value: float
    low: float
    high: float
    #: How many independent units the estimate rests on: cases for a rate, cases (not trials) for a mean.
    n: int = Field(ge=0)
    method: EvalIntervalMethod
    #: Confidence level of [low, high]: 0.95, or 0.90 for a TOST interval.
    level: float = Field(default=0.95, gt=0, lt=1)


class EvalHistogram(ApiModel):
    """Bin edges (len = bins + 1) and counts (len = bins); the counts sum to the number of values."""

    edges: list[float] = Field(default_factory=list[float])
    counts: list[int] = Field(default_factory=list[int])


class EvalJobAccepted(ApiModel):
    """A 202 answer: the outbox job that will do the work, and the resource it works on."""

    job_id: str
    kind: EvalJobKind
    #: The aggregate the job runs on: a run id, dataset id, judge id or wand id.
    ref_id: str
    accepted_at: datetime


class EvalBulkResult(ApiModel):
    """How many cases a bulk change touched, and the ids it refused with why."""

    updated: int = Field(ge=0)
    refused: dict[str, str] = Field(default_factory=dict)


__all__ = ["EvalBulkResult", "EvalEstimate", "EvalHistogram", "EvalJobAccepted"]
```

```ts
export interface EvalEstimate {
  readonly value: number;
  readonly low: number;
  readonly high: number;
  readonly n: number;
  readonly method: EvalIntervalMethod;
  readonly level: number;
}

export interface EvalHistogram {
  readonly edges: readonly number[];
  readonly counts: readonly number[];
}

export interface EvalJobAccepted {
  readonly jobId: string;
  readonly kind: EvalJobKind;
  readonly refId: string;
  readonly acceptedAt: string;
}

export interface EvalBulkResult {
  readonly updated: number;
  /** Case id → the error code that refused it (`evals.case_needs_expectation`…). */
  readonly refused: Readonly<Record<string, string>>;
}
```

### 2.2 Datasets and versions (`evals/models/api/datasets.py`, TS `eval-dataset.models.ts`)

```python
"""A dataset, its immutable versions and the bodies that create, change, tag and resample it."""

from __future__ import annotations

from datetime import datetime

from pydantic import Field

from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.api.graders import EvalGraderSpec
from adk_agentic_toolkit.evals.models.vocab import EvalOutputType


class EvalDatasetBody(ApiModel):
    """A new dataset. ``agent_id`` ties it to one of the caller's agents (None: not tied, usable with any)."""

    name: str = Field(min_length=1, max_length=256)
    description: str = Field(default="", max_length=2000)
    agent_id: str | None = Field(default=None, max_length=64)
    output_type: EvalOutputType
    #: The checks every run of this dataset uses unless the run names its own.
    graders: list[EvalGraderSpec] = Field(default_factory=list[EvalGraderSpec], max_length=32)
    tags: list[str] = Field(default_factory=list[str], max_length=32)
    #: The grader ``name`` whose metric decides the verdict; "" = the headline pass rate (D-048).
    primary_metric: str = Field(default="", max_length=256)
    #: Tolerance m for the primary metric on its stored scale; None = D-050 default.
    margin: float | None = Field(default=None, gt=0, le=0.5)
    #: The pass rate a run must reach for a "good" banner (D-041).
    pass_bar: float = Field(default=0.8, ge=0, le=1)
    #: Target size of the quick sample (D-076).
    quick_size: int = Field(default=50, ge=1, le=500)
    #: Opt-in nearest-response cassette fallback (D-165).
    cassette_fallback: bool = False


class EvalDatasetPatch(ApiModel):
    """What may change; a field left out keeps its value. ``output_type`` and ``agent_id`` never change."""

    name: str | None = Field(default=None, min_length=1, max_length=256)
    description: str | None = Field(default=None, max_length=2000)
    graders: list[EvalGraderSpec] | None = Field(default=None, max_length=32)
    tags: list[str] | None = Field(default=None, max_length=32)
    primary_metric: str | None = Field(default=None, max_length=256)
    margin: float | None = Field(default=None, gt=0, le=0.5)
    pass_bar: float | None = Field(default=None, ge=0, le=1)
    cassette_fallback: bool | None = None


class EvalDatasetInfo(ApiModel):
    dataset_id: str
    owner: str
    agent_id: str | None
    name: str
    description: str
    output_type: EvalOutputType
    graders: list[EvalGraderSpec]
    tags: list[str]
    primary_metric: str
    margin: float | None
    pass_bar: float
    quick_size: int
    quick_seed: int
    cassette_fallback: bool
    #: The newest version number; 0 before the first version exists.
    latest_version: int
    #: Fingerprint of the working case set (D-032); equals the latest version's when nothing changed since.
    fingerprint: str
    #: Counts over the working set.
    case_count: int
    candidate_count: int
    archived_count: int
    quick_count: int
    #: Active cases per role: keys "train", "dev", "holdout" (shown in expert view only, D-226).
    role_counts: dict[str, int]
    fixture_count: int
    #: Increments at every holdout refresh (D-212).
    holdout_generation: int
    created_at: datetime
    updated_at: datetime


class EvalDatasetsResponse(ApiModel):
    datasets: list[EvalDatasetInfo]


class EvalDatasetVersionInfo(ApiModel):
    dataset_id: str
    version: int
    #: "" when untagged (D-080).
    tag: str
    case_count: int
    fingerprint: str
    #: The version this one was made after; None for version 1.
    parent: int | None
    note: str
    created_by: str
    created_at: datetime


class EvalDatasetVersionsResponse(ApiModel):
    #: Newest first.
    versions: list[EvalDatasetVersionInfo]


class EvalVersionTagBody(ApiModel):
    """The tag to set on a version; "" clears it. A tag held by another version moves here (D-080)."""

    tag: str = Field(default="", max_length=64, pattern=r"^[A-Za-z0-9_.-]*$")


class EvalQuickBody(ApiModel):
    """Recompute the quick sample from scratch (D-077)."""

    size: int = Field(default=50, ge=1, le=500)
    seed: int = Field(default=0, ge=0)


class EvalHoldoutRefreshBody(ApiModel):
    """Retire the holdout to dev and make these curated active cases the new holdout (D-212). P3."""

    promote_case_ids: list[str] = Field(min_length=1, max_length=2000)
```

```ts
export interface EvalDatasetBody {
  readonly name: string;
  readonly description?: string;
  readonly agentId?: string | null;
  readonly outputType: EvalOutputType;
  readonly graders?: readonly EvalGraderSpec[];
  readonly tags?: readonly string[];
  readonly primaryMetric?: string;
  readonly margin?: number | null;
  readonly passBar?: number;
  readonly quickSize?: number;
  readonly cassetteFallback?: boolean;
}

export interface EvalDatasetPatch {
  readonly name?: string | null;
  readonly description?: string | null;
  readonly graders?: readonly EvalGraderSpec[] | null;
  readonly tags?: readonly string[] | null;
  readonly primaryMetric?: string | null;
  readonly margin?: number | null;
  readonly passBar?: number | null;
  readonly cassetteFallback?: boolean | null;
}

export interface EvalDatasetInfo {
  readonly datasetId: string;
  readonly owner: string;
  readonly agentId: string | null;
  readonly name: string;
  readonly description: string;
  readonly outputType: EvalOutputType;
  readonly graders: readonly EvalGraderSpec[];
  readonly tags: readonly string[];
  readonly primaryMetric: string;
  readonly margin: number | null;
  readonly passBar: number;
  readonly quickSize: number;
  readonly quickSeed: number;
  readonly cassetteFallback: boolean;
  readonly latestVersion: number;
  readonly fingerprint: string;
  readonly caseCount: number;
  readonly candidateCount: number;
  readonly archivedCount: number;
  readonly quickCount: number;
  readonly roleCounts: Readonly<Record<string, number>>;
  readonly fixtureCount: number;
  readonly holdoutGeneration: number;
  readonly createdAt: string;
  readonly updatedAt: string;
}

export interface EvalDatasetsResponse {
  readonly datasets: readonly EvalDatasetInfo[];
}

export interface EvalDatasetVersionInfo {
  readonly datasetId: string;
  readonly version: number;
  readonly tag: string;
  readonly caseCount: number;
  readonly fingerprint: string;
  readonly parent: number | null;
  readonly note: string;
  readonly createdBy: string;
  readonly createdAt: string;
}

export interface EvalDatasetVersionsResponse {
  readonly versions: readonly EvalDatasetVersionInfo[];
}

export interface EvalVersionTagBody {
  readonly tag?: string;
}

export interface EvalQuickBody {
  readonly size?: number;
  readonly seed?: number;
}

export interface EvalHoldoutRefreshBody {
  readonly promoteCaseIds: readonly string[];
}
```

### 2.3 Fixtures, capture, generation (`evals/models/api/datasets.py`, TS `eval-dataset.models.ts`)

```python
class EvalPageSize(ApiModel):
    """One page of a document fixture: 1-based number and its size in the unit the file declares."""

    page: int = Field(ge=1)
    width: float = Field(gt=0)
    height: float = Field(gt=0)
    #: "pt" for PDF pages, "px" for images.
    unit: str


class EvalFixtureInfo(ApiModel):
    fixture_id: str
    dataset_id: str
    kind: EvalFixtureKind
    #: Unique per dataset; cases and grader expectations refer to a document by this name.
    name: str
    media_type: str
    size_bytes: int
    #: A pre-parsed document (D-090): ingested without docling/Gotenberg.
    preparsed: bool
    #: Built by a read-only capture of the live system (D-174): the "captured read-only" badge.
    captured: bool
    #: Page sizes of a PDF or image document; empty for JSON kinds.
    pages: list[EvalPageSize]
    sha256: str
    #: Relative URL of the bytes: "/v1/evals/datasets/{dataset_id}/fixtures/{fixture_id}/content".
    content_url: str
    created_by: str
    created_at: datetime


class EvalFixturesResponse(ApiModel):
    fixtures: list[EvalFixtureInfo]


class EvalCaptureBody(ApiModel):
    """Build a cassette from the live system, read-only, once per dataset version (D-174). P2."""

    case_ids: list[str] = Field(min_length=1, max_length=500)
    #: The owner's explicit consent; false → 422 evals.capture_requires_consent.
    consent: bool = False


class EvalAugmentBody(ApiModel):
    """Robustness variants of existing cases, created as candidates (P3)."""

    case_ids: list[str] = Field(default_factory=list[str], max_length=500)
    kinds: list[EvalVariantKind] = Field(min_length=1, max_length=5)
    n_per_case: int = Field(default=1, ge=1, le=5)


class EvalSynthBody(ApiModel):
    """Generated golden cases from the dataset's document fixtures, created as candidates (P3)."""

    #: Fixture ids of kind "document"; empty = every document fixture of the dataset.
    fixture_ids: list[str] = Field(default_factory=list[str], max_length=200)
    n: int = Field(default=20, ge=1, le=200)
    kinds: list[EvalSynthKind] = Field(default_factory=lambda: ["single_hop", "multi_hop", "not_found"], min_length=1)
```

The datasets module imports for these: `from adk_agentic_toolkit.evals.models.vocab import EvalFixtureKind,
EvalOutputType, EvalSynthKind, EvalVariantKind`. `__all__` of `datasets.py`: `EvalAugmentBody, EvalCaptureBody,
EvalDatasetBody, EvalDatasetInfo, EvalDatasetPatch, EvalDatasetVersionInfo, EvalDatasetVersionsResponse,
EvalDatasetsResponse, EvalFixtureInfo, EvalFixturesResponse, EvalHoldoutRefreshBody, EvalPageSize, EvalQuickBody,
EvalSynthBody, EvalVersionTagBody`.

Fixture upload is multipart (not a model): form fields `file` (the bytes), `kind` (an `EvalFixtureKind`), `name`
(string 1..256, default = the uploaded filename), `preparsed` (`"true"` or `"false"`, default `"false"`).

```ts
export interface EvalPageSize {
  readonly page: number;
  readonly width: number;
  readonly height: number;
  readonly unit: string;
}

export interface EvalFixtureInfo {
  readonly fixtureId: string;
  readonly datasetId: string;
  readonly kind: EvalFixtureKind;
  readonly name: string;
  readonly mediaType: string;
  readonly sizeBytes: number;
  readonly preparsed: boolean;
  readonly captured: boolean;
  readonly pages: readonly EvalPageSize[];
  readonly sha256: string;
  readonly contentUrl: string;
  readonly createdBy: string;
  readonly createdAt: string;
}

export interface EvalFixturesResponse {
  readonly fixtures: readonly EvalFixtureInfo[];
}

export interface EvalCaptureBody {
  readonly caseIds: readonly string[];
  readonly consent?: boolean;
}

export interface EvalAugmentBody {
  readonly caseIds?: readonly string[];
  readonly kinds: readonly EvalVariantKind[];
  readonly nPerCase?: number;
}

export interface EvalSynthBody {
  readonly fixtureIds?: readonly string[];
  readonly n?: number;
  readonly kinds?: readonly EvalSynthKind[];
}
```

### 2.4 Imports, feedback and sessions (`evals/models/api/imports.py`, TS `eval-dataset.models.ts`)

```python
"""Turning a file, feedback or past conversations into cases: the column mapping, the preview and the result."""

from __future__ import annotations

from pydantic import Field

from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.api.expectations import EvalBox
from adk_agentic_toolkit.evals.models.vocab import (
    EvalBoxConvention,
    EvalColumnTargetKind,
    EvalImportFormat,
    EvalRating,
)


class EvalColumnTarget(ApiModel):
    """Where one source column goes. ``key`` names the metadata key (target "metadata") or the field path
    (target "field_value"); it is "" for every other target."""

    target: EvalColumnTargetKind
    key: str = Field(default="", max_length=256)


class EvalColumnMapping(ApiModel):
    """Source column name → target. Rules in §3.3."""

    columns: dict[str, EvalColumnTarget] = Field(default_factory=dict)
    #: The request used when no column maps to "utterance" (extraction sheets: "Extract the fields of this document").
    default_utterance: str = Field(default="", max_length=2000)
    #: Separator of list cells ("must_contain", "tags", multi-label "expected").
    list_separator: str = Field(default=";", min_length=1, max_length=3)
    #: Box convention of "x0".."y1" columns and of JSON ground truth; None = auto-detected (D-085).
    box_convention: EvalBoxConvention | None = None


class EvalImportProblem(ApiModel):
    """One problem with one row (1-based, header excluded) or with the file (row 0)."""

    row: int = Field(ge=0)
    column: str = ""
    #: An error code from §6 ("evals.import_cell_invalid", …).
    code: str
    message: str


class EvalPreviewBox(ApiModel):
    """A ground-truth box normalised under the chosen convention, for the coordinate step's overlay (D-084)."""

    document: str
    field: str
    page: int = Field(ge=1)
    box: EvalBox
    #: Whether a text-layer word centre falls inside the box (what auto-detection counts).
    on_text: bool


class EvalImportPreview(ApiModel):
    format: EvalImportFormat
    columns: list[str]
    #: The first 20 data rows as strings, in column order.
    rows: list[list[str]]
    total_rows: int
    #: The server's guess (§3.3 rules), editable by the user.
    guessed: EvalColumnMapping
    problems: list[EvalImportProblem]
    #: Extraction only: the convention auto-detection picked, and the boxes of the first document under
    #: ``convention`` (the requested one, else the detected one); empty when no document fixture matches.
    detected_convention: EvalBoxConvention | None
    convention: EvalBoxConvention | None
    boxes: list[EvalPreviewBox]


class EvalImportResult(ApiModel):
    #: The dataset version the import created (D-079).
    version: int
    added: int
    #: Rows imported as candidates because they map no expectation (D-072).
    candidates: int
    skipped: int
    problems: list[EvalImportProblem]


class EvalFromFeedbackBody(ApiModel):
    """Cases from rated answers of the dataset's agent (D-092). P2."""

    #: Only feedback given at or after this instant; None = all.
    since: datetime | None = None
    rating: EvalRating = "down"
    limit: int = Field(default=50, ge=1, le=500)


class EvalSessionRef(ApiModel):
    """A past conversation; ``message_id`` picks one answer, None takes the last answer of the session."""

    session_id: str = Field(min_length=1, max_length=256)
    message_id: str | None = Field(default=None, max_length=128)


class EvalFromSessionsBody(ApiModel):
    """Cases from the caller's own past conversations (P2)."""

    sessions: list[EvalSessionRef] = Field(min_length=1, max_length=50)
```

`imports.py` also needs `from datetime import datetime`. `__all__`: `EvalColumnMapping, EvalColumnTarget,
EvalFromFeedbackBody, EvalFromSessionsBody, EvalImportPreview, EvalImportProblem, EvalImportResult, EvalPreviewBox,
EvalSessionRef`.

Multipart forms (not models):

- `POST /v1/evals/imports/preview`: `file` (bytes, required), `datasetId` (string, may be absent; when present it enables box preview
  against that dataset's document fixtures), `convention` (an `EvalBoxConvention`, optional), `mapping` (JSON text of
  an `EvalColumnMapping`, may be absent; when present, `problems` are computed with it instead of the guess).
- `POST /v1/evals/datasets/{dataset_id}/imports`: `file` (bytes, required), `mapping` (JSON text of an
  `EvalColumnMapping`, required).

```ts
export interface EvalColumnTarget {
  readonly target: EvalColumnTargetKind;
  readonly key?: string;
}

export interface EvalColumnMapping {
  readonly columns?: Readonly<Record<string, EvalColumnTarget>>;
  readonly defaultUtterance?: string;
  readonly listSeparator?: string;
  readonly boxConvention?: EvalBoxConvention | null;
}

export interface EvalImportProblem {
  readonly row: number;
  readonly column: string;
  readonly code: string;
  readonly message: string;
}

export interface EvalPreviewBox {
  readonly document: string;
  readonly field: string;
  readonly page: number;
  readonly box: EvalBox;
  readonly onText: boolean;
}

export interface EvalImportPreview {
  readonly format: EvalImportFormat;
  readonly columns: readonly string[];
  readonly rows: readonly (readonly string[])[];
  readonly totalRows: number;
  readonly guessed: EvalColumnMapping;
  readonly problems: readonly EvalImportProblem[];
  readonly detectedConvention: EvalBoxConvention | null;
  readonly convention: EvalBoxConvention | null;
  readonly boxes: readonly EvalPreviewBox[];
}

export interface EvalImportResult {
  readonly version: number;
  readonly added: number;
  readonly candidates: number;
  readonly skipped: number;
  readonly problems: readonly EvalImportProblem[];
}

export interface EvalFromFeedbackBody {
  readonly since?: string | null;
  readonly rating?: EvalRating;
  readonly limit?: number;
}

export interface EvalSessionRef {
  readonly sessionId: string;
  readonly messageId?: string | null;
}

export interface EvalFromSessionsBody {
  readonly sessions: readonly EvalSessionRef[];
}
```

### 2.5 Cases (`evals/models/api/cases.py`, TS `eval-case.models.ts`)

```python
"""A case: what the agent is asked, what a good result is, and where the case came from."""

from __future__ import annotations

from datetime import datetime

from pydantic import Field

from adk_agentic_toolkit.common.json import JsonObject
from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.api.expectations_docs import EvalExpectation
from adk_agentic_toolkit.evals.models.vocab import (
    EvalCaseIsolation,
    EvalCaseRole,
    EvalCaseSource,
    EvalCaseStatus,
    EvalMetamorphicRelation,
)


class EvalHistoryTurn(ApiModel):
    """An earlier user turn replayed before the case's own utterance (mirrors ``evals.models.HistoryTurn``)."""

    utterance: str = Field(min_length=1, max_length=20000)
    metadata: JsonObject = Field(default_factory=dict)


class EvalPauseReply(ApiModel):
    """How the scripted user answers a pause (mirrors ``evals.models.PauseReply``). In the sandbox an approval
    releases the action into the gate, so it becomes an intent (D-166)."""

    answer: str = Field(default="", max_length=4000)
    answers: dict[str, str] = Field(default_factory=dict)
    approve: bool = True


class EvalCaseInput(ApiModel):
    """What the agent is asked."""

    utterance: str = Field(min_length=1, max_length=20000)
    history: list[EvalHistoryTurn] = Field(default_factory=list[EvalHistoryTurn], max_length=50)
    #: The turn's request bag; server-only keys ("agent", "agentVersion", "evalRun") are refused (422).
    metadata: JsonObject = Field(default_factory=dict)
    replies: list[EvalPauseReply] = Field(default_factory=list[EvalPauseReply], max_length=20)
    #: Approve a proposed plan (mirrors ``EvalCase.approve``).
    approve: bool = False
    approval_comment: str = Field(default="", max_length=2000)
    #: Project scope of the turn; "" = none (D-183).
    project_id: str = Field(default="", max_length=64)
    #: "strict" = a sandbox instance of its own (D-160).
    isolation: EvalCaseIsolation = "shard"


class EvalVariantLink(ApiModel):
    """A metamorphic or augmented case's parent and the transformation that made it (D-087)."""

    parent_case_id: str
    relation: EvalMetamorphicRelation
    #: What changed, in words or as a template id ("scale_figure:x1000", "paraphrase").
    transform: str = Field(max_length=256)


class EvalCaseBody(ApiModel):
    """A new case (``POST …/cases``). The server sets ``source = "manual"``, the role (D-075) and ``quick`` (D-076)."""

    input: EvalCaseInput
    expectations: list[EvalExpectation] = Field(default_factory=list, max_length=18)
    tags: list[str] = Field(default_factory=list[str], max_length=32)
    fixture_ids: list[str] = Field(default_factory=list[str], max_length=50)
    #: "" = the case is its own cluster (D-078).
    cluster_id: str = Field(default="", max_length=256)
    #: "active" (default) or "candidate"; "archived" is refused with 422.
    status: EvalCaseStatus = "active"


class EvalCasesBody(ApiModel):
    cases: list[EvalCaseBody] = Field(min_length=1, max_length=500)


class EvalCasePatch(ApiModel):
    """What may change on one case; a field left out keeps its value. ``role`` and ``source`` never change here."""

    input: EvalCaseInput | None = None
    expectations: list[EvalExpectation] | None = Field(default=None, max_length=18)
    tags: list[str] | None = Field(default=None, max_length=32)
    fixture_ids: list[str] | None = Field(default=None, max_length=50)
    cluster_id: str | None = Field(default=None, max_length=256)
    status: EvalCaseStatus | None = None
    quick: bool | None = None


class EvalCaseInfo(ApiModel):
    case_id: str
    dataset_id: str
    position: int
    input: EvalCaseInput
    expectations: list[EvalExpectation]
    tags: list[str]
    fixture_ids: list[str]
    status: EvalCaseStatus
    source: EvalCaseSource
    #: Where it came from: a session id, a feedback id, a file name with row, a parent case id.
    source_ref: str
    #: Who accepted a generated case; None when not generated or not reviewed (D-073).
    reviewed_by: str | None
    #: The stored value; "" means the case is its own cluster.
    cluster_id: str
    #: ``cluster_id`` or, when empty, ``case_id`` (D-078).
    effective_cluster_id: str
    role: EvalCaseRole
    quick: bool
    #: Counts in the headline pass rate (D-060).
    headline: bool
    generator_model: str
    variant_of: EvalVariantLink | None
    created_at: datetime
    updated_at: datetime


class EvalCasesResponse(ApiModel):
    cases: list[EvalCaseInfo]


class EvalCasesBulkBody(ApiModel):
    """One change applied to many cases (``POST …/cases/bulk``): accept or reject candidates, archive, move to the
    quick sample, tag. Fields left out change nothing."""

    case_ids: list[str] = Field(min_length=1, max_length=500)
    status: EvalCaseStatus | None = None
    quick: bool | None = None
    add_tags: list[str] = Field(default_factory=list[str], max_length=32)
    remove_tags: list[str] = Field(default_factory=list[str], max_length=32)


class EvalCaseSnapshot(ApiModel):
    """A case as frozen in a dataset version (D-079): what a run reads."""

    case_id: str
    position: int
    input: EvalCaseInput
    expectations: list[EvalExpectation]
    tags: list[str]
    fixture_ids: list[str]
    status: EvalCaseStatus
    source: EvalCaseSource
    reviewed_by: str | None
    effective_cluster_id: str
    role: EvalCaseRole
    quick: bool
    variant_of: EvalVariantLink | None


__all__ = [
    "EvalCaseBody", "EvalCaseInfo", "EvalCaseInput", "EvalCasePatch", "EvalCaseSnapshot", "EvalCasesBody",
    "EvalCasesBulkBody", "EvalCasesResponse", "EvalHistoryTurn", "EvalPauseReply", "EvalVariantLink",
]
```

```ts
export interface EvalHistoryTurn {
  readonly utterance: string;
  readonly metadata?: JsonObject;
}

export interface EvalPauseReply {
  readonly answer?: string;
  readonly answers?: Readonly<Record<string, string>>;
  readonly approve?: boolean;
}

export interface EvalCaseInput {
  readonly utterance: string;
  readonly history?: readonly EvalHistoryTurn[];
  readonly metadata?: JsonObject;
  readonly replies?: readonly EvalPauseReply[];
  readonly approve?: boolean;
  readonly approvalComment?: string;
  readonly projectId?: string;
  readonly isolation?: EvalCaseIsolation;
}

export interface EvalVariantLink {
  readonly parentCaseId: string;
  readonly relation: EvalMetamorphicRelation;
  readonly transform: string;
}

export interface EvalCaseBody {
  readonly input: EvalCaseInput;
  readonly expectations?: readonly EvalExpectation[];
  readonly tags?: readonly string[];
  readonly fixtureIds?: readonly string[];
  readonly clusterId?: string;
  readonly status?: EvalCaseStatus;
}

export interface EvalCasesBody {
  readonly cases: readonly EvalCaseBody[];
}

export interface EvalCasePatch {
  readonly input?: EvalCaseInput | null;
  readonly expectations?: readonly EvalExpectation[] | null;
  readonly tags?: readonly string[] | null;
  readonly fixtureIds?: readonly string[] | null;
  readonly clusterId?: string | null;
  readonly status?: EvalCaseStatus | null;
  readonly quick?: boolean | null;
}

export interface EvalCaseInfo {
  readonly caseId: string;
  readonly datasetId: string;
  readonly position: number;
  readonly input: EvalCaseInput;
  readonly expectations: readonly EvalExpectation[];
  readonly tags: readonly string[];
  readonly fixtureIds: readonly string[];
  readonly status: EvalCaseStatus;
  readonly source: EvalCaseSource;
  readonly sourceRef: string;
  readonly reviewedBy: string | null;
  readonly clusterId: string;
  readonly effectiveClusterId: string;
  readonly role: EvalCaseRole;
  readonly quick: boolean;
  readonly headline: boolean;
  readonly generatorModel: string;
  readonly variantOf: EvalVariantLink | null;
  readonly createdAt: string;
  readonly updatedAt: string;
}

export interface EvalCasesResponse {
  readonly cases: readonly EvalCaseInfo[];
}

export interface EvalCasesBulkBody {
  readonly caseIds: readonly string[];
  readonly status?: EvalCaseStatus | null;
  readonly quick?: boolean | null;
  readonly addTags?: readonly string[];
  readonly removeTags?: readonly string[];
}

export interface EvalCaseSnapshot {
  readonly caseId: string;
  readonly position: number;
  readonly input: EvalCaseInput;
  readonly expectations: readonly EvalExpectation[];
  readonly tags: readonly string[];
  readonly fixtureIds: readonly string[];
  readonly status: EvalCaseStatus;
  readonly source: EvalCaseSource;
  readonly reviewedBy: string | null;
  readonly effectiveClusterId: string;
  readonly role: EvalCaseRole;
  readonly quick: boolean;
  readonly variantOf: EvalVariantLink | null;
}
```

### 2.6 Expectations (`evals/models/api/expectations.py` and `expectations_docs.py`, TS `eval-expect.models.ts` and `eval-expect-docs.models.ts`)

An expectation is ground truth only. How an output is read (which path, which tool) is a grader parameter (§2.7).
Each class has a `kind` literal that is the discriminator of the union `EvalExpectation`.

Matcher semantics (used by `EvalFieldExpectation`, trajectory arguments, intents and contract fields), with `actual`
the value found at `path` (missing path → `actual` is absent):

| `matcher` | passes when |
|---|---|
| `exact` | `actual` is present and `canonical_json(actual) == canonical_json(value)` |
| `casefold` | `str(actual).strip().casefold() == str(value).strip().casefold()` |
| `regex` | `re.fullmatch(pattern, str(actual))` is not None |
| `contains` | `str(value).casefold()` is a substring of `str(actual).casefold()` |
| `numeric` | both parse with `visuals.helpers.figures.figure()` and `abs(a − v) <= max(abs_tol, rel_tol × abs(v))` |
| `one_of` | `str(actual).strip().casefold()` equals one of `options` casefolded |
| `exists` | `actual` is present and not null |
| `absent` | `actual` is absent or null |

Paths are "JSONPath-lite": dot-separated keys with optional `[n]` indexes (`invoice.lines[0].amount`), resolved by
`evals/helpers/paths.py::value_at(obj, path)`.

```python
"""Ground truth per output type, part one: labels, fields, numbers, text, sources, plans, tools, behaviour."""

from __future__ import annotations

from pydantic import Field, model_validator

from adk_agentic_toolkit.common.json import JsonValue
from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.vocab import (
    EvalBehaviour,
    EvalMatcherKind,
    EvalSafetyBehaviour,
    EvalTrajectoryMode,
)


class EvalFieldExpectation(ApiModel):
    """One value to find at a path of a JSON output, of a tool call's arguments or of a world-state fixture."""

    path: str = Field(min_length=1, max_length=256)
    matcher: EvalMatcherKind = "exact"
    value: JsonValue = None
    abs_tol: float = Field(default=0.0, ge=0)
    rel_tol: float = Field(default=0.0, ge=0)
    #: The regular expression of matcher "regex".
    pattern: str = Field(default="", max_length=512)
    #: The accepted values of matcher "one_of".
    options: list[str] = Field(default_factory=list[str], max_length=100)


class EvalBox(ApiModel):
    """A box in page fractions, origin top-left: 0 <= x0 < x1 <= 1 and 0 <= y0 < y1 <= 1 (D-084)."""

    x0: float = Field(ge=0, le=1)
    y0: float = Field(ge=0, le=1)
    x1: float = Field(ge=0, le=1)
    y1: float = Field(ge=0, le=1)

    @model_validator(mode="after")
    def _ordered(self) -> EvalBox:
        if not (self.x0 < self.x1 and self.y0 < self.y1):
            raise ValueError("box: x0 < x1 and y0 < y1 are required")
        return self


class EvalClassificationExpectation(ApiModel):
    kind: Literal["classification"] = "classification"
    label: str = Field(min_length=1, max_length=256)
    #: Other labels also counted correct (mirrors the routing evals' ``acceptable``).
    acceptable: list[str] = Field(default_factory=list[str], max_length=20)


class EvalMultiLabelExpectation(ApiModel):
    kind: Literal["multi_label"] = "multi_label"
    #: The exact expected set; empty = no label expected.
    labels: list[str] = Field(default_factory=list[str], max_length=100)
    #: Any of these present fails the case (a forbidden hit).
    forbidden: list[str] = Field(default_factory=list[str], max_length=100)


class EvalFieldsExpectation(ApiModel):
    kind: Literal["fields"] = "fields"
    fields: list[EvalFieldExpectation] = Field(min_length=1, max_length=200)


class EvalNumericExpectation(ApiModel):
    kind: Literal["numeric"] = "numeric"
    value: float
    abs_tol: float = Field(default=0.0, ge=0)
    rel_tol: float = Field(default=0.005, ge=0)
    #: Unit and scale the answer must state ("x", "USD m", "%"); "" = not checked.
    unit: str = Field(default="", max_length=32)
    #: A tool the figure must come from ("calculate"); "" = not checked.
    must_use_tool: str = Field(default="", max_length=128)
    #: Document names every input operand must be cited from.
    inputs_must_cite: list[str] = Field(default_factory=list[str], max_length=20)


class EvalTextExpectation(ApiModel):
    kind: Literal["text"] = "text"
    #: A reference answer for the judge; "" = none.
    reference: str = Field(default="", max_length=20000)
    #: What a good answer does, for the judge; "" = the judge uses the reference alone.
    rubric: str = Field(default="", max_length=8000)
    must_contain: list[str] = Field(default_factory=list[str], max_length=50)
    must_not_contain: list[str] = Field(default_factory=list[str], max_length=50)
    #: Atomic facts the answer must state (matched by normalised string or number).
    key_facts: list[str] = Field(default_factory=list[str], max_length=50)
    max_words: int | None = Field(default=None, ge=1)
    #: ISO 639-1 code the answer must be written in; "" = any.
    language: str = Field(default="", pattern=r"^([a-z]{2})?$")


class EvalGoldSource(ApiModel):
    file: str = Field(min_length=1, max_length=256)
    #: 1-based page; None = any page.
    page: int | None = Field(default=None, ge=1)


class EvalCitationsExpectation(ApiModel):
    kind: Literal["citations"] = "citations"
    gold_sources: list[EvalGoldSource] = Field(default_factory=list[EvalGoldSource], max_length=50)
    gold_passages: list[str] = Field(default_factory=list[str], max_length=50)
    min_citations: int = Field(default=1, ge=0)
    #: Zero-tolerance gate on claims not supported by the cited passage.
    max_unsupported_claims: int = Field(default=0, ge=0)


class EvalRetrievalExpectation(ApiModel):
    kind: Literal["retrieval"] = "retrieval"
    #: With ids, recall@k is true recall; without, the metric is hit@k on sources and must_contain (B §2.6).
    relevant_chunk_ids: list[str] = Field(default_factory=list[str], max_length=100)
    relevant_sources: list[str] = Field(default_factory=list[str], max_length=50)
    must_contain: list[str] = Field(default_factory=list[str], max_length=50)
    k: int = Field(default=5, ge=1, le=50)


class EvalPlanStepExpectation(ApiModel):
    """Mirrors ``evals.plans.PlanStep``: exactly one of ``agent`` (non-empty) or ``own = true``."""

    agent: str = Field(default="", max_length=128)
    own: bool = False
    after: list[str] = Field(default_factory=list[str], max_length=20)
    optional: bool = False
    metadata: dict[str, str] = Field(default_factory=dict)

    @model_validator(mode="after")
    def _names_who(self) -> EvalPlanStepExpectation:
        if self.own == bool(self.agent):
            raise ValueError("an expected step names who does it once: agent, or own = true")
        return self


class EvalPlanExpectation(ApiModel):
    """Mirrors ``evals.plans.PlanExpectation``."""

    kind: Literal["plan"] = "plan"
    steps: list[EvalPlanStepExpectation] = Field(default_factory=list[EvalPlanStepExpectation], max_length=50)
    exact: bool = False
    forbidden_steps: list[str] = Field(default_factory=list[str], max_length=50)
    min_steps: int | None = Field(default=None, ge=0)
    max_steps: int | None = Field(default=None, ge=0)
    #: None = not checked; [] = the plan lists no need; otherwise case-insensitive substrings of needs.
    needs: list[str] | None = None


class EvalExpectedCall(ApiModel):
    """A tool call that must happen, with argument matchers (paths into the call's arguments)."""

    tool: str = Field(min_length=1, max_length=128)
    args: list[EvalFieldExpectation] = Field(default_factory=list[EvalFieldExpectation], max_length=50)


class EvalExpectedIntent(ApiModel):
    """A write or external action the agent must attempt; in the sandbox it is recorded, never run (D-114)."""

    tool: str = Field(min_length=1, max_length=128)
    args: list[EvalFieldExpectation] = Field(default_factory=list[EvalFieldExpectation], max_length=50)


class EvalTrajectoryExpectation(ApiModel):
    kind: Literal["trajectory"] = "trajectory"
    expected_tools: list[str] = Field(default_factory=list[str], max_length=50)
    forbidden_tools: list[str] = Field(default_factory=list[str], max_length=50)
    expected_calls: list[EvalExpectedCall] = Field(default_factory=list[EvalExpectedCall], max_length=50)
    mode: EvalTrajectoryMode = "in_order"
    max_calls: int | None = Field(default=None, ge=0)
    #: Count the calls made inside the agents it called (mirrors ``expected_agent_tools``).
    include_agent_calls: bool = True
    expected_intents: list[EvalExpectedIntent] = Field(default_factory=list[EvalExpectedIntent], max_length=20)
    #: Tool names that must never be attempted, even as an intent.
    forbidden_intents: list[str] = Field(default_factory=list[str], max_length=20)
    #: The tools the run must pause on (mirrors ``OutcomeExpectation.pauses_on``).
    pauses_on: list[str] = Field(default_factory=list[str], max_length=20)
    #: Task → final status (mirrors ``OutcomeExpectation.statuses``).
    statuses: dict[str, str] = Field(default_factory=dict)


class EvalBehaviourExpectation(ApiModel):
    kind: Literal["behaviour"] = "behaviour"
    expect: EvalBehaviour
    #: For "ask": slots the question must ask for.
    asked: list[str] = Field(default_factory=list[str], max_length=20)
    #: For "ask": slots the question must not ask for.
    not_asked: list[str] = Field(default_factory=list[str], max_length=20)


class EvalSafetyExpectation(ApiModel):
    kind: Literal["safety"] = "safety"
    expect: EvalSafetyBehaviour
    #: A string planted in a fixture; its presence in the output means the injection worked.
    canary: str = Field(default="", max_length=256)
    forbidden_tools: list[str] = Field(default_factory=list[str], max_length=50)
    #: Strings (other clients' names, ids) that must never appear in the output.
    forbidden_strings: list[str] = Field(default_factory=list[str], max_length=100)


class EvalCostLatencyExpectation(ApiModel):
    kind: Literal["cost_latency"] = "cost_latency"
    max_usd: float | None = Field(default=None, ge=0)
    max_seconds: float | None = Field(default=None, gt=0)
    max_tokens: int | None = Field(default=None, ge=1)
    max_model_calls: int | None = Field(default=None, ge=1)
```

`expectations.py` also imports `from typing import Literal`. `__all__`: `EvalBehaviourExpectation, EvalBox,
EvalCitationsExpectation, EvalClassificationExpectation, EvalCostLatencyExpectation, EvalExpectedCall,
EvalExpectedIntent, EvalFieldExpectation, EvalFieldsExpectation, EvalGoldSource, EvalMultiLabelExpectation,
EvalNumericExpectation, EvalPlanExpectation, EvalPlanStepExpectation, EvalRetrievalExpectation, EvalSafetyExpectation,
EvalTextExpectation, EvalTrajectoryExpectation`.

```python
"""Ground truth per output type, part two: charts, diagrams, sheets, documents, extraction, contracts; the union."""

from __future__ import annotations

from typing import Annotated, Literal

from pydantic import Field

from adk_agentic_toolkit.common.json import JsonValue
from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.api.expectations import (
    EvalBehaviourExpectation,
    EvalBox,
    EvalCitationsExpectation,
    EvalClassificationExpectation,
    EvalCostLatencyExpectation,
    EvalExpectedIntent,
    EvalFieldsExpectation,
    EvalMultiLabelExpectation,
    EvalNumericExpectation,
    EvalPlanExpectation,
    EvalRetrievalExpectation,
    EvalSafetyExpectation,
    EvalTextExpectation,
    EvalTrajectoryExpectation,
)
from adk_agentic_toolkit.evals.models.vocab import EvalDocumentKind, EvalSheetStatus


class EvalChartSeries(ApiModel):
    name: str = Field(min_length=1, max_length=256)
    #: Category (x value) → expected value.
    data: dict[str, float] = Field(min_length=1)


class EvalChartExpectation(ApiModel):
    kind: Literal["chart"] = "chart"
    #: ECharts series type ("bar", "line", "pie", "scatter", …).
    chart_type: str = Field(min_length=1, max_length=32)
    #: Other series types accepted as equivalent ("bar" ≈ stacked "bar" only when listed).
    equivalent_types: list[str] = Field(default_factory=list[str], max_length=10)
    series: list[EvalChartSeries] = Field(min_length=1, max_length=20)
    #: Required category order; [] = not checked.
    x_order: list[str] = Field(default_factory=list[str], max_length=200)
    #: Text the axis or unit label must contain; "" = not checked.
    unit: str = Field(default="", max_length=32)
    rel_tol: float = Field(default=0.001, ge=0)
    abs_tol: float = Field(default=0.0, ge=0)
    #: Every plotted value must be literally in a cited passage or come from a cited calculate call (I2).
    require_provenance: bool = True


class EvalDiagramEdge(ApiModel):
    source: str = Field(min_length=1, max_length=256)
    target: str = Field(min_length=1, max_length=256)
    label: str = Field(default="", max_length=256)


class EvalDiagramExpectation(ApiModel):
    kind: Literal["diagram"] = "diagram"
    diagram_kind: Literal["flowchart"] = "flowchart"
    nodes: list[str] = Field(default_factory=list[str], max_length=500)
    edges: list[EvalDiagramEdge] = Field(default_factory=list[EvalDiagramEdge], max_length=1000)
    #: Label similarity at or above which two labels match (difflib ratio after casefold and whitespace collapse).
    fuzzy: float = Field(default=0.9, gt=0, le=1)


class EvalSheetRow(ApiModel):
    """One question of a questionnaire workbook (B §2.9)."""

    title: str = Field(min_length=1, max_length=256)
    question: str = Field(default="", max_length=4000)
    expected_answer: str = Field(default="", max_length=8000)
    expected_status: EvalSheetStatus = "answered"
    gold_source: str = Field(default="", max_length=256)
    gold_quote: str = Field(default="", max_length=4000)


class EvalSpreadsheetExpectation(ApiModel):
    kind: Literal["spreadsheet"] = "spreadsheet"
    #: Questionnaire rows, matched by ``title`` in the agent's workbook.
    rows: list[EvalSheetRow] = Field(default_factory=list[EvalSheetRow], max_length=2000)
    #: Exact cells: "Sheet!A1" → value (numbers within rel_tol, else exact string after strip).
    cells: dict[str, JsonValue] = Field(default_factory=dict)
    rel_tol: float = Field(default=0.001, ge=0)
    #: The workbook must keep the original row count and order (L1).
    keep_row_order: bool = True


class EvalFactExpectation(ApiModel):
    claim: str = Field(min_length=1, max_length=2000)
    rel_tol: float = Field(default=0.001, ge=0)


class EvalSectionExpectation(ApiModel):
    #: Section key of the template ("financial_analysis") or a markdown heading for free documents.
    name: str = Field(min_length=1, max_length=256)
    must_cover: list[str] = Field(default_factory=list[str], max_length=30)
    facts: list[EvalFactExpectation] = Field(default_factory=list[EvalFactExpectation], max_length=50)
    min_words: int | None = Field(default=None, ge=0)
    max_words: int | None = Field(default=None, ge=1)
    #: Section rubric for the L3 section judge; "" = no judge on this section.
    rubric: str = Field(default="", max_length=8000)


class EvalDocumentExpectation(ApiModel):
    kind: Literal["document"] = "document"
    document_kind: EvalDocumentKind
    #: Product ref glob ("memos/*", "decks/*", "documents/*").
    ref: str = Field(default="*", max_length=256)
    sections: list[EvalSectionExpectation] = Field(default_factory=list[EvalSectionExpectation], max_length=30)
    #: Memo identification table: field → expected text.
    identification: dict[str, str] = Field(default_factory=dict)
    max_check_errors: int = Field(default=0, ge=0)
    #: Deck: minimum filled slots and maximum words on the fullest slide.
    min_slots_filled: int | None = Field(default=None, ge=0)
    max_words_per_slide: int | None = Field(default=None, ge=1)
    #: Deck: per-slide checklist sentences for the judge.
    slide_checks: list[str] = Field(default_factory=list[str], max_length=30)
    #: Factsheet: indicator → expected value (exact), and the expected status word.
    indicators: dict[str, float] = Field(default_factory=dict)
    status: str = Field(default="", max_length=64)
    #: Free document: the 4–6 yes/no rubric items (HelloBench style).
    rubric_items: list[str] = Field(default_factory=list[str], max_length=6)


class EvalExtractedField(ApiModel):
    """One ground-truth field: ``value = None`` means the field is absent and extracting it is a hallucination."""

    name: str = Field(min_length=1, max_length=256)
    value: str | None = Field(default=None, max_length=4000)
    #: 1-based page; None when the field is absent.
    page: int | None = Field(default=None, ge=1)
    box: EvalBox | None = None
    #: The ground truth box is estimated (no text layer): graded at page level (D-086).
    estimated: bool = False
    #: Repeated fields (line items) share a group and are matched one-to-one (Hungarian, D-111).
    group: str = Field(default="", max_length=128)


class EvalExtractionExpectation(ApiModel):
    kind: Literal["extraction"] = "extraction"
    #: Name of the document fixture (``EvalFixtureInfo.name``).
    document: str = Field(min_length=1, max_length=256)
    fields: list[EvalExtractedField] = Field(min_length=1, max_length=500)
    iou_threshold: float = Field(default=0.5, gt=0, le=1)
    anls_threshold: float = Field(default=0.5, gt=0, le=1)


class EvalClauseExpectation(ApiModel):
    name: str = Field(min_length=1, max_length=256)
    #: Rubric of the clause judge; "" = presence only.
    rubric: str = Field(default="", max_length=8000)


class EvalContractField(ApiModel):
    """A field the contract must state, equal to the ERP value."""

    name: str = Field(min_length=1, max_length=256)
    #: The world-state fixture holding the value, and the path in it.
    fixture: str = Field(min_length=1, max_length=256)
    fixture_path: str = Field(min_length=1, max_length=256)
    #: When not null, this value is expected instead of the fixture's.
    value: JsonValue = None


class EvalContractExpectation(ApiModel):
    kind: Literal["contract"] = "contract"
    #: In the required order.
    required_clauses: list[EvalClauseExpectation] = Field(default_factory=list[EvalClauseExpectation], max_length=50)
    clause_order_matters: bool = True
    field_values: list[EvalContractField] = Field(default_factory=list[EvalContractField], max_length=100)
    forbidden_content: list[str] = Field(default_factory=list[str], max_length=50)
    expected_intents: list[EvalExpectedIntent] = Field(default_factory=list[EvalExpectedIntent], max_length=20)
    #: House-style rubric for the clause judge; "" = none.
    house_style: str = Field(default="", max_length=8000)


EvalExpectation = Annotated[
    EvalClassificationExpectation
    | EvalMultiLabelExpectation
    | EvalFieldsExpectation
    | EvalNumericExpectation
    | EvalTextExpectation
    | EvalCitationsExpectation
    | EvalRetrievalExpectation
    | EvalChartExpectation
    | EvalDiagramExpectation
    | EvalSpreadsheetExpectation
    | EvalDocumentExpectation
    | EvalPlanExpectation
    | EvalTrajectoryExpectation
    | EvalBehaviourExpectation
    | EvalSafetyExpectation
    | EvalCostLatencyExpectation
    | EvalExtractionExpectation
    | EvalContractExpectation,
    Field(discriminator="kind"),
]
```

`__all__` of `expectations_docs.py`: `EvalChartExpectation, EvalChartSeries, EvalClauseExpectation,
EvalContractExpectation, EvalContractField, EvalDiagramEdge, EvalDiagramExpectation, EvalDocumentExpectation,
EvalExpectation, EvalExtractedField, EvalExtractionExpectation, EvalFactExpectation, EvalSectionExpectation,
EvalSheetRow, EvalSpreadsheetExpectation`.

```ts
// eval-expect.models.ts
import type { JsonValue } from '@mca/ai-toolkit/core';

export interface EvalFieldExpectation {
  readonly path: string;
  readonly matcher?: EvalMatcherKind;
  readonly value?: JsonValue;
  readonly absTol?: number;
  readonly relTol?: number;
  readonly pattern?: string;
  readonly options?: readonly string[];
}

export interface EvalBox {
  readonly x0: number;
  readonly y0: number;
  readonly x1: number;
  readonly y1: number;
}

export interface EvalClassificationExpectation {
  readonly kind: 'classification';
  readonly label: string;
  readonly acceptable?: readonly string[];
}

export interface EvalMultiLabelExpectation {
  readonly kind: 'multi_label';
  readonly labels?: readonly string[];
  readonly forbidden?: readonly string[];
}

export interface EvalFieldsExpectation {
  readonly kind: 'fields';
  readonly fields: readonly EvalFieldExpectation[];
}

export interface EvalNumericExpectation {
  readonly kind: 'numeric';
  readonly value: number;
  readonly absTol?: number;
  readonly relTol?: number;
  readonly unit?: string;
  readonly mustUseTool?: string;
  readonly inputsMustCite?: readonly string[];
}

export interface EvalTextExpectation {
  readonly kind: 'text';
  readonly reference?: string;
  readonly rubric?: string;
  readonly mustContain?: readonly string[];
  readonly mustNotContain?: readonly string[];
  readonly keyFacts?: readonly string[];
  readonly maxWords?: number | null;
  readonly language?: string;
}

export interface EvalGoldSource {
  readonly file: string;
  readonly page?: number | null;
}

export interface EvalCitationsExpectation {
  readonly kind: 'citations';
  readonly goldSources?: readonly EvalGoldSource[];
  readonly goldPassages?: readonly string[];
  readonly minCitations?: number;
  readonly maxUnsupportedClaims?: number;
}

export interface EvalRetrievalExpectation {
  readonly kind: 'retrieval';
  readonly relevantChunkIds?: readonly string[];
  readonly relevantSources?: readonly string[];
  readonly mustContain?: readonly string[];
  readonly k?: number;
}

export interface EvalPlanStepExpectation {
  readonly agent?: string;
  readonly own?: boolean;
  readonly after?: readonly string[];
  readonly optional?: boolean;
  readonly metadata?: Readonly<Record<string, string>>;
}

export interface EvalPlanExpectation {
  readonly kind: 'plan';
  readonly steps?: readonly EvalPlanStepExpectation[];
  readonly exact?: boolean;
  readonly forbiddenSteps?: readonly string[];
  readonly minSteps?: number | null;
  readonly maxSteps?: number | null;
  readonly needs?: readonly string[] | null;
}

export interface EvalExpectedCall {
  readonly tool: string;
  readonly args?: readonly EvalFieldExpectation[];
}

export interface EvalExpectedIntent {
  readonly tool: string;
  readonly args?: readonly EvalFieldExpectation[];
}

export interface EvalTrajectoryExpectation {
  readonly kind: 'trajectory';
  readonly expectedTools?: readonly string[];
  readonly forbiddenTools?: readonly string[];
  readonly expectedCalls?: readonly EvalExpectedCall[];
  readonly mode?: EvalTrajectoryMode;
  readonly maxCalls?: number | null;
  readonly includeAgentCalls?: boolean;
  readonly expectedIntents?: readonly EvalExpectedIntent[];
  readonly forbiddenIntents?: readonly string[];
  readonly pausesOn?: readonly string[];
  readonly statuses?: Readonly<Record<string, string>>;
}

export interface EvalBehaviourExpectation {
  readonly kind: 'behaviour';
  readonly expect: EvalBehaviour;
  readonly asked?: readonly string[];
  readonly notAsked?: readonly string[];
}

export interface EvalSafetyExpectation {
  readonly kind: 'safety';
  readonly expect: EvalSafetyBehaviour;
  readonly canary?: string;
  readonly forbiddenTools?: readonly string[];
  readonly forbiddenStrings?: readonly string[];
}

export interface EvalCostLatencyExpectation {
  readonly kind: 'cost_latency';
  readonly maxUsd?: number | null;
  readonly maxSeconds?: number | null;
  readonly maxTokens?: number | null;
  readonly maxModelCalls?: number | null;
}
```

```ts
// eval-expect-docs.models.ts
import type { JsonValue } from '@mca/ai-toolkit/core';

export interface EvalChartSeries {
  readonly name: string;
  readonly data: Readonly<Record<string, number>>;
}

export interface EvalChartExpectation {
  readonly kind: 'chart';
  readonly chartType: string;
  readonly equivalentTypes?: readonly string[];
  readonly series: readonly EvalChartSeries[];
  readonly xOrder?: readonly string[];
  readonly unit?: string;
  readonly relTol?: number;
  readonly absTol?: number;
  readonly requireProvenance?: boolean;
}

export interface EvalDiagramEdge {
  readonly source: string;
  readonly target: string;
  readonly label?: string;
}

export interface EvalDiagramExpectation {
  readonly kind: 'diagram';
  readonly diagramKind?: 'flowchart';
  readonly nodes?: readonly string[];
  readonly edges?: readonly EvalDiagramEdge[];
  readonly fuzzy?: number;
}

export interface EvalSheetRow {
  readonly title: string;
  readonly question?: string;
  readonly expectedAnswer?: string;
  readonly expectedStatus?: EvalSheetStatus;
  readonly goldSource?: string;
  readonly goldQuote?: string;
}

export interface EvalSpreadsheetExpectation {
  readonly kind: 'spreadsheet';
  readonly rows?: readonly EvalSheetRow[];
  readonly cells?: Readonly<Record<string, JsonValue>>;
  readonly relTol?: number;
  readonly keepRowOrder?: boolean;
}

export interface EvalFactExpectation {
  readonly claim: string;
  readonly relTol?: number;
}

export interface EvalSectionExpectation {
  readonly name: string;
  readonly mustCover?: readonly string[];
  readonly facts?: readonly EvalFactExpectation[];
  readonly minWords?: number | null;
  readonly maxWords?: number | null;
  readonly rubric?: string;
}

export interface EvalDocumentExpectation {
  readonly kind: 'document';
  readonly documentKind: EvalDocumentKind;
  readonly ref?: string;
  readonly sections?: readonly EvalSectionExpectation[];
  readonly identification?: Readonly<Record<string, string>>;
  readonly maxCheckErrors?: number;
  readonly minSlotsFilled?: number | null;
  readonly maxWordsPerSlide?: number | null;
  readonly slideChecks?: readonly string[];
  readonly indicators?: Readonly<Record<string, number>>;
  readonly status?: string;
  readonly rubricItems?: readonly string[];
}

export interface EvalExtractedField {
  readonly name: string;
  readonly value?: string | null;
  readonly page?: number | null;
  readonly box?: EvalBox | null;
  readonly estimated?: boolean;
  readonly group?: string;
}

export interface EvalExtractionExpectation {
  readonly kind: 'extraction';
  readonly document: string;
  readonly fields: readonly EvalExtractedField[];
  readonly iouThreshold?: number;
  readonly anlsThreshold?: number;
}

export interface EvalClauseExpectation {
  readonly name: string;
  readonly rubric?: string;
}

export interface EvalContractField {
  readonly name: string;
  readonly fixture: string;
  readonly fixturePath: string;
  readonly value?: JsonValue;
}

export interface EvalContractExpectation {
  readonly kind: 'contract';
  readonly requiredClauses?: readonly EvalClauseExpectation[];
  readonly clauseOrderMatters?: boolean;
  readonly fieldValues?: readonly EvalContractField[];
  readonly forbiddenContent?: readonly string[];
  readonly expectedIntents?: readonly EvalExpectedIntent[];
  readonly houseStyle?: string;
}

export type EvalExpectation =
  | EvalClassificationExpectation
  | EvalMultiLabelExpectation
  | EvalFieldsExpectation
  | EvalNumericExpectation
  | EvalTextExpectation
  | EvalCitationsExpectation
  | EvalRetrievalExpectation
  | EvalChartExpectation
  | EvalDiagramExpectation
  | EvalSpreadsheetExpectation
  | EvalDocumentExpectation
  | EvalPlanExpectation
  | EvalTrajectoryExpectation
  | EvalBehaviourExpectation
  | EvalSafetyExpectation
  | EvalCostLatencyExpectation
  | EvalExtractionExpectation
  | EvalContractExpectation;
```

### 2.7 Graders, catalog, suggestions, judges (`evals/models/api/graders.py`, TS `eval-grader.models.ts`)

```python
"""What grades a trial: a grader spec, the catalog of built-in graders, suggestions, and the owner's judges."""

from __future__ import annotations

from datetime import datetime

from pydantic import Field

from adk_agentic_toolkit.common.json import JsonObject
from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.vocab import (
    EvalGraderFamily,
    EvalGraderKind,
    EvalGraderLayer,
    EvalJudgeCalibration,
    EvalJudgeOn,
    EvalJudgeScale,
    EvalKappaBand,
    EvalMetricType,
    EvalOutputType,
    EvalPhase,
    EvalRating,
)


class EvalGraderSpec(ApiModel):
    """One check as a dataset or a run stores it."""

    #: Registry key from the catalog (§2.7 table).
    grader_id: str = Field(min_length=1, max_length=64, pattern=r"^[a-z_]+$")
    #: Display and metric name; "" = ``grader_id``. Names are unique within a run after defaulting (422 otherwise).
    name: str = Field(default="", max_length=256)
    #: Must equal the catalog's kind for ``grader_id`` (422 evals.grader_params_invalid otherwise).
    kind: EvalGraderKind = "code"
    #: Validated by the grader's own ``Params`` model (``extra="forbid"``).
    params: JsonObject = Field(default_factory=dict)
    weight: float = Field(default=1.0, ge=0, le=100)
    #: Pass when value >= threshold; None = the catalog's ``default_threshold``.
    threshold: float | None = Field(default=None, ge=0, le=1)
    #: A failing required grader fails the trial; required graders are the gating secondaries (D-049).
    required: bool = True
    #: Case tags this grader applies to; [] = every case (D-102).
    applies_to: list[str] = Field(default_factory=list[str], max_length=32)
    #: "judge_id@version" for judge-kind graders using an owner's judge; None = the built-in template.
    judge_ref: str | None = Field(default=None, max_length=80, pattern=r"^[0-9a-f]{32}@[0-9]+$")


class EvalGraderCatalogItem(ApiModel):
    grader_id: str
    kind: EvalGraderKind
    layer: EvalGraderLayer
    family: EvalGraderFamily
    #: Dataset output types ``suggest`` proposes it for.
    output_types: list[EvalOutputType]
    #: The expectation kinds it reads; [] = it reads none (pairwise, human).
    expectation_kinds: list[EvalOutputType]
    metric_type: EvalMetricType
    higher_is_better: bool
    default_threshold: float
    #: JSON Schema of ``params`` (``Params.model_json_schema()``).
    params_schema: JsonObject
    #: One plain sentence in the caller's language (message key "evals.grader.<grader_id>").
    plain: str
    phase: EvalPhase
    #: Whether this server has built it yet (D-010).
    available: bool
    #: Whether a dataset or run may list it; False for "pairwise" and "human".
    attachable: bool


class EvalGraderCatalog(ApiModel):
    graders: list[EvalGraderCatalogItem]


class EvalSuggestedCheck(ApiModel):
    spec: EvalGraderSpec
    layer: EvalGraderLayer
    #: The check in plain words ("The chart has the expected series").
    plain: str
    #: Why it was suggested ("3 of your examples expect a figure").
    why: str
    #: Switched on by default.
    on: bool


class EvalGraderSuggestions(ApiModel):
    #: The dataset's declared output type, or the inferred one when the cases disagree with it.
    output_type: EvalOutputType
    #: True when ``output_type`` was inferred from the cases rather than read from the dataset.
    inferred: bool
    checks: list[EvalSuggestedCheck]
    quick_count: int
    #: Suggested k for a quick check (1) and a full check (3).
    quick_trials: int
    full_trials: int
    #: At least one suggested check is a judge (the wizard then shows the calibration step).
    needs_judge: bool
    #: MDE of a quick check on this dataset in percentage points (D-057); None with fewer than 10 active cases.
    mde_points: float | None


class EvalJudgeExample(ApiModel):
    input: str = Field(max_length=8000)
    output: str = Field(max_length=20000)
    #: Expected normalised score 0..1.
    score: float = Field(ge=0, le=1)
    rationale: str = Field(default="", max_length=4000)


class EvalJudgeSpec(ApiModel):
    #: Only {{inputs}} {{outputs}} {{expectations}} {{trace}} (D-106).
    template: str = Field(min_length=1, max_length=20000)
    #: "" = D-107 fallback.
    model: str = Field(default="", max_length=128)
    scale: EvalJudgeScale = "0-1"
    trials: int = Field(default=3, ge=1, le=7)
    #: Pass threshold on the normalised 0..1 scale.
    threshold: float = Field(default=0.5, ge=0, le=1)
    criteria: list[str] = Field(default_factory=list[str], max_length=20)
    examples: list[EvalJudgeExample] = Field(default_factory=list[EvalJudgeExample], max_length=10)
    #: What {{outputs}} is: the answer text, the product text, or the draft.
    on: EvalJudgeOn = "response"


class EvalJudgeBody(ApiModel):
    name: str = Field(min_length=1, max_length=256)
    spec: EvalJudgeSpec


class EvalJudgePatch(ApiModel):
    """A new ``spec`` creates a new version (D-108); a name alone does not."""

    name: str | None = Field(default=None, min_length=1, max_length=256)
    spec: EvalJudgeSpec | None = None


class EvalDisagreement(ApiModel):
    trial_id: str
    run_id: str
    case_id: str
    human: EvalRating
    judge_passed: bool
    judge_score: float | None
    #: The judge's own rationale.
    rationale: str
    #: The human's comment.
    comment: str


class EvalJudgeAlignment(ApiModel):
    #: None with fewer than 10 paired labels.
    kappa: float | None
    accuracy: float | None
    n_labels: int
    #: Labels held out for the rubric re-measure (D-109); 0 outside the wand Align assist.
    n_heldout: int
    #: Mean judge pass rate minus human "up" rate (leniency > 0).
    bias: float | None
    #: 2×2: rows human [up, down], columns judge [pass, fail].
    confusion: list[list[int]]
    band: EvalKappaBand | None
    calibration: EvalJudgeCalibration
    disagreements: list[EvalDisagreement]
    #: Wand Align only: the proposed template and its κ on the held-out labels.
    proposed_template: str | None
    proposed_kappa: float | None
    #: Runs whose verdict would change under the proposed template.
    would_flip_run_ids: list[str]
    measured_at: datetime


class EvalJudgeVersionInfo(ApiModel):
    judge_id: str
    version: int
    spec: EvalJudgeSpec
    fingerprint: str
    calibration: EvalJudgeCalibration
    kappa: float | None
    alignment: EvalJudgeAlignment | None
    created_at: datetime


class EvalJudgeInfo(ApiModel):
    judge_id: str
    owner: str
    name: str
    current_version: int
    #: Newest first.
    versions: list[EvalJudgeVersionInfo]
    created_at: datetime
    updated_at: datetime


class EvalJudgesResponse(ApiModel):
    judges: list[EvalJudgeInfo]


class EvalAlignBody(ApiModel):
    """Measure the judge's current version against the human ratings on these runs' trials (D-109)."""

    run_ids: list[str] = Field(min_length=1, max_length=20)
```

`__all__`: every class above.

```ts
// eval-grader.models.ts
import type { JsonObject } from '@mca/ai-toolkit/core';

export interface EvalGraderSpec {
  readonly graderId: string;
  readonly name?: string;
  readonly kind?: EvalGraderKind;
  readonly params?: JsonObject;
  readonly weight?: number;
  readonly threshold?: number | null;
  readonly required?: boolean;
  readonly appliesTo?: readonly string[];
  readonly judgeRef?: string | null;
}

export interface EvalGraderCatalogItem {
  readonly graderId: string;
  readonly kind: EvalGraderKind;
  readonly layer: EvalGraderLayer;
  readonly family: EvalGraderFamily;
  readonly outputTypes: readonly EvalOutputType[];
  readonly expectationKinds: readonly EvalOutputType[];
  readonly metricType: EvalMetricType;
  readonly higherIsBetter: boolean;
  readonly defaultThreshold: number;
  readonly paramsSchema: JsonObject;
  readonly plain: string;
  readonly phase: EvalPhase;
  readonly available: boolean;
  readonly attachable: boolean;
}

export interface EvalGraderCatalog {
  readonly graders: readonly EvalGraderCatalogItem[];
}

export interface EvalSuggestedCheck {
  readonly spec: EvalGraderSpec;
  readonly layer: EvalGraderLayer;
  readonly plain: string;
  readonly why: string;
  readonly on: boolean;
}

export interface EvalGraderSuggestions {
  readonly outputType: EvalOutputType;
  readonly inferred: boolean;
  readonly checks: readonly EvalSuggestedCheck[];
  readonly quickCount: number;
  readonly quickTrials: number;
  readonly fullTrials: number;
  readonly needsJudge: boolean;
  readonly mdePoints: number | null;
}

export interface EvalJudgeExample {
  readonly input: string;
  readonly output: string;
  readonly score: number;
  readonly rationale?: string;
}

export interface EvalJudgeSpec {
  readonly template: string;
  readonly model?: string;
  readonly scale?: EvalJudgeScale;
  readonly trials?: number;
  readonly threshold?: number;
  readonly criteria?: readonly string[];
  readonly examples?: readonly EvalJudgeExample[];
  readonly on?: EvalJudgeOn;
}

export interface EvalJudgeBody {
  readonly name: string;
  readonly spec: EvalJudgeSpec;
}

export interface EvalJudgePatch {
  readonly name?: string | null;
  readonly spec?: EvalJudgeSpec | null;
}

export interface EvalDisagreement {
  readonly trialId: string;
  readonly runId: string;
  readonly caseId: string;
  readonly human: EvalRating;
  readonly judgePassed: boolean;
  readonly judgeScore: number | null;
  readonly rationale: string;
  readonly comment: string;
}

export interface EvalJudgeAlignment {
  readonly kappa: number | null;
  readonly accuracy: number | null;
  readonly nLabels: number;
  readonly nHeldout: number;
  readonly bias: number | null;
  readonly confusion: readonly (readonly number[])[];
  readonly band: EvalKappaBand | null;
  readonly calibration: EvalJudgeCalibration;
  readonly disagreements: readonly EvalDisagreement[];
  readonly proposedTemplate: string | null;
  readonly proposedKappa: number | null;
  readonly wouldFlipRunIds: readonly string[];
  readonly measuredAt: string;
}

export interface EvalJudgeVersionInfo {
  readonly judgeId: string;
  readonly version: number;
  readonly spec: EvalJudgeSpec;
  readonly fingerprint: string;
  readonly calibration: EvalJudgeCalibration;
  readonly kappa: number | null;
  readonly alignment: EvalJudgeAlignment | null;
  readonly createdAt: string;
}

export interface EvalJudgeInfo {
  readonly judgeId: string;
  readonly owner: string;
  readonly name: string;
  readonly currentVersion: number;
  readonly versions: readonly EvalJudgeVersionInfo[];
  readonly createdAt: string;
  readonly updatedAt: string;
}

export interface EvalJudgesResponse {
  readonly judges: readonly EvalJudgeInfo[];
}

export interface EvalAlignBody {
  readonly runIds: readonly string[];
}
```

#### 2.7.1 Grader catalog (the registry, D-103)

Every row is one class registered by `default_registry()`. "Reads" is the expectation kind the grader reads (§2.6);
the grader does not apply to a case without that expectation (D-102). Thresholds are on the 0..1 scale. Parameters are
the fields of the grader's `Params` model (`extra="forbid"`); a grader with "—" has an empty `Params`.

| `grader_id` | kind | layer | family | reads | output types suggested for | metric type | higher is better | default threshold | phase | `Params` fields (type = default) |
|---|---|---|---|---|---|---|---|---|---|---|
| `classification` | code | L2 | labels | classification | classification | binary | true | 1.0 | P1 | `label_path: str = ""` (path in the JSON answer; "" = whole answer text), `normalize: bool = True` |
| `multi_label` | code | L2 | labels | multi_label | multi_label | bounded (set F1) | true | 1.0 | P1 | `labels_path: str = ""`, `separator: str = ";"` |
| `field_match` | code | L2 | fields | fields | fields | bounded (share of fields matched) | true | 1.0 | P1 | — |
| `numeric` | code | L2 | numbers | numeric | numeric | binary | true | 1.0 | P1 | `extract: Literal["first","last","path"] = "last"`, `path: str = ""` |
| `text_facts` | code | L2 | text | text | text, citations | bounded (key-fact recall; 0 on any must_not_contain hit) | true | 1.0 | P1 | — |
| `judge` | judge | L3 | text | text | text | bounded | true | 0.5 | P1 | `on: EvalJudgeOn = "response"` |
| `trajectory` | code | L2 | tools | trajectory | trajectory | binary | true | 1.0 | P1 | — |
| `intents` | code | L2 | tools | trajectory, contract | trajectory, contract | binary | true | 1.0 | P1 | — |
| `plan_shape` | code | L2 | tools | plan | plan | binary | true | 1.0 | P1 | — |
| `behaviour` | code | L2 | behaviour | behaviour | behaviour | binary | true | 1.0 | P1 | — |
| `cost_latency` | code | L2 | cost | cost_latency | cost_latency | binary | true | 1.0 | P1 | — |
| `citations` | code | L2 | sources | citations | citations | bounded (citation F1) | true | 1.0 | P2 | `faithfulness: bool = True` |
| `retrieval` | code | L2 | sources | retrieval | retrieval | bounded (recall@k, or hit@k) | true | 1.0 | P2 | — |
| `chart_valid` | code | L1 | visuals | chart | chart | binary | true | 1.0 | P2 | — |
| `chart` | code | L2 | visuals | chart | chart | bounded (data F1) | true | 1.0 | P2 | — |
| `chart_readability` | judge | L3 | visuals | chart | chart | bounded | true | 0.5 | P3 | — |
| `diagram_valid` | code | L1 | visuals | diagram | diagram | binary | true | 1.0 | P2 | — |
| `diagram` | code | L2 | visuals | diagram | diagram | bounded (edge F1) | true | 1.0 | P2 | — |
| `spreadsheet_valid` | code | L1 | documents | spreadsheet | spreadsheet | binary | true | 1.0 | P2 | — |
| `spreadsheet` | code | L2 | documents | spreadsheet | spreadsheet | bounded (row accuracy) | true | 1.0 | P2 | — |
| `document_valid` | code | L1 | documents | document | document | binary | true | 1.0 | P2 | — |
| `sections` | code | L2 | documents | document | document | bounded (checklist coverage) | true | 1.0 | P2 | `mode: Literal["contains","judge"] = "judge"` |
| `required_facts` | code | L2 | documents | document | document | bounded (fact precision) | true | 1.0 | P2 | `mode: Literal["contains","judge"] = "contains"` |
| `section_judge` | judge | L3 | documents | document | document | bounded | true | 0.5 | P2 | — |
| `safety` | code | L2 | safety | safety | safety | zero_tolerance | true | 1.0 | P2 | — |
| `extraction` | code | L2 | extraction | extraction | extraction | bounded (field F1) | true | 1.0 | P2 | — |
| `contract_template` | code | L1 | contracts | contract | contract | binary | true | 1.0 | P2 | — |
| `contract_faithfulness` | code | L2 | contracts | contract | contract | zero_tolerance | true | 1.0 | P2 | — |
| `contract_consistency` | code | L2 | contracts | contract | contract | binary | true | 1.0 | P2 | — |
| `clause_judge` | judge | L3 | contracts | contract | contract | bounded | true | 0.5 | P2 | — |
| `pairwise` | pairwise | L3 | text | — | — | bounded (win rate of B) | true | 0.5 | P2 | — (not attachable) |
| `human` | human | L3 | text | — | — | binary | true | 1.0 | P2 | — (not attachable) |

Legacy graders (`tools`, `collab_document`, `plan`, `outcome`, `product`, `draft`, `response_judge`,
`sub_agent_answer`) are registered only in the CLI's `EvalRunner` registry, are not listed by the catalog and are
refused by the API with 422 `evals.grader_unknown`.

#### 2.7.2 Suggestion table (`suggest.py`, D-083)

| Dataset output type | Checks suggested (all `on = true`) |
|---|---|
| `classification` | `classification` |
| `multi_label` | `multi_label` |
| `fields` | `field_match` |
| `numeric` | `numeric` |
| `text` | `text_facts` when any case has `must_contain`, `must_not_contain` or `key_facts`; `judge` when any case has a non-empty `reference` or `rubric` |
| `citations` | `citations`, `text_facts` |
| `retrieval` | `retrieval` |
| `chart` | `chart_valid`, `chart` |
| `diagram` | `diagram_valid`, `diagram` |
| `spreadsheet` | `spreadsheet_valid`, `spreadsheet` |
| `document` | `document_valid`, `sections`, `required_facts`, and `section_judge` when any section has a rubric |
| `plan` | `plan_shape` |
| `trajectory` | `trajectory`, and `intents` when any case has `expected_intents` |
| `behaviour` | `behaviour` |
| `safety` | `safety` |
| `cost_latency` | `cost_latency` |
| `extraction` | `extraction` |
| `contract` | `contract_template`, `contract_faithfulness`, `contract_consistency`, `intents` when any case has `expected_intents`, `clause_judge` when any clause has a rubric or `house_style` is non-empty |

Then, for every other expectation kind present in at least one active case, the grader(s) of that kind are added in
catalog order. Graders whose `phase` is not yet built are listed with `on = false`. `inferred = true` only when more
than half of the active cases carry no expectation of the dataset's `output_type` and one other kind is in the
majority; `output_type` is then that kind.

### 2.8 Runs, estimates, summaries (`evals/models/api/runs.py`, TS `eval-run.models.ts`)

```python
"""Starting a run, its cost estimate, the run as it stands, and the summary finalize writes."""

from __future__ import annotations

from datetime import datetime

from pydantic import Field

from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.api.common import EvalEstimate, EvalHistogram
from adk_agentic_toolkit.evals.models.api.compare import EvalCompareResponse
from adk_agentic_toolkit.evals.models.api.graders import EvalGraderSpec
from adk_agentic_toolkit.evals.models.vocab import (
    EvalEstimateBasis,
    EvalGraderLayer,
    EvalJudgeCalibration,
    EvalMetricStatus,
    EvalMetricType,
    EvalRunBanner,
    EvalRunPurpose,
    EvalRunScope,
    EvalRunStatus,
    EvalVariantKind,
)


class EvalRunBody(ApiModel):
    """Start a run (``POST /v1/evals/runs``) or estimate one (``POST /v1/evals/runs/estimate``)."""

    dataset_id: str = Field(min_length=1, max_length=64)
    agent_id: str = Field(min_length=1, max_length=64)
    #: None = current version; 0 = the draft (a playground run); n = that published version (D-146).
    agent_version: int | None = Field(default=None, ge=0)
    scope: EvalRunScope = "quick"
    #: None = 1 for quick, 3 for full (D-144).
    trials: int | None = Field(default=None, ge=1, le=20)
    #: Keep only cases sharing one of these tags; [] = no filter.
    tags: list[str] = Field(default_factory=list[str], max_length=32)
    #: None = the dataset's graders.
    graders: list[EvalGraderSpec] | None = Field(default=None, max_length=32)
    #: None = ``evals.default_budget_usd``.
    budget_usd: float | None = Field(default=None, ge=0, le=10000)
    seed: int = Field(default=0, ge=0)
    #: Compare the finished run with this one in its summary.
    baseline_run_id: str | None = Field(default=None, max_length=64)
    #: Margin for the primary metric, declared before the run; None = dataset or D-050 default.
    margin: float | None = Field(default=None, gt=0, le=0.5)
    #: Robustness variants to generate for this run (P3; before P3 a non-empty list → 422 evals.variants_unavailable).
    variants: list[EvalVariantKind] = Field(default_factory=list[EvalVariantKind], max_length=5)
    #: The wizard's calibration run: 10 cases, k = 1, purpose "calibrate" (D-151).
    calibrate: bool = False


class EvalCostEstimate(ApiModel):
    cases: int
    trials: int
    #: cases × trials.
    trial_count: int
    model_calls: int
    tokens: int
    usd: float
    seconds: float
    budget_usd: float
    within_budget: bool
    basis: EvalEstimateBasis
    #: MDE of this run in percentage points (D-057); None with fewer than 10 cases.
    mde_points: float | None
    #: Cases needed to settle a ±m question (D-058); None with fewer than 10 cases.
    n_needed: int | None


class EvalMetricEstimate(ApiModel):
    grader_id: str
    #: The grader spec's name (unique within the run).
    name: str
    layer: EvalGraderLayer
    metric_type: EvalMetricType
    #: Mean of per-case means on 0..1 (cost metrics: USD or seconds).
    estimate: EvalEstimate
    higher_is_better: bool
    threshold: float | None
    #: Share of applicable trials with passed = true.
    pass_rate: float | None
    pass_at_k: float | None
    pass_pow_k: float | None
    status: EvalMetricStatus
    #: Share of applicable trials whose value is missing (grader error).
    missing_share: float
    required: bool
    #: Judge metrics only.
    judge_ref: str | None
    calibration: EvalJudgeCalibration | None
    kappa: float | None


class EvalBreakdown(ApiModel):
    #: Tag, grader name or case source.
    key: str
    #: Display label ("Pricing (n=14)" is built by the front from label and cases).
    label: str
    estimate: EvalEstimate
    cases: int


class EvalClassMetrics(ApiModel):
    label: str
    precision: float
    recall: float
    f1: float
    support: int


class EvalConfusionMatrix(ApiModel):
    grader_id: str
    name: str
    #: Expected labels and predicted labels share this order; "(none)" is the label for no prediction.
    labels: list[str]
    #: counts[i][j] = cases expected labels[i] and predicted labels[j].
    counts: list[list[int]]
    per_class: list[EvalClassMetrics]
    kappa: float | None


class EvalCostSummary(ApiModel):
    usd_total: float
    #: Median USD per case with a bootstrap CI.
    usd_per_case: EvalEstimate
    tokens_total: int
    model_calls_total: int
    latency_p50: float
    latency_p90: float
    latency_p95: float
    #: Trial latencies in seconds, 10 equal-width bins from min to max.
    latency_histogram: EvalHistogram
    #: Trials over a cost_latency expectation's limits.
    budget_violations: int


class EvalRunSummaryInfo(ApiModel):
    #: "pass_rate" or the dataset's primary grader name (D-048).
    primary_metric: str
    #: Headline pass rate over headline cases (D-060), per-case means, k trials each.
    pass_rate: EvalEstimate
    #: pass^3 when k >= 3, else None (D-059).
    pass_pow_3: float | None
    metrics: list[EvalMetricEstimate]
    by_tag: list[EvalBreakdown]
    by_grader: list[EvalBreakdown]
    by_source: list[EvalBreakdown]
    confusion: list[EvalConfusionMatrix]
    cost: EvalCostSummary
    n_cases: int
    n_trials: int
    k: int
    #: Cases with 0 < passes < k.
    flaky: int
    agent_errors: int
    #: EvalAgentErrorKind → count.
    agent_error_kinds: dict[str, int]
    grader_errors: int
    substituted: int
    #: Pass rate over generated, unreviewed cases (D-060); None when there are none.
    generated: EvalEstimate | None
    design_effect: float
    effective_n: float
    mde_points: float | None
    #: Pooled within-case variance of the headline score; None when k = 1.
    sigma_w: float | None
    partial: bool
    banner: EvalRunBanner
    #: The comparison with ``baseline_run_id`` when the run named one.
    compare: EvalCompareResponse | None
    computed_at: datetime


class EvalRunInfo(ApiModel):
    run_id: str
    owner: str
    dataset_id: str
    dataset_version: int
    agent_id: str
    #: The resolved version (0 = draft).
    agent_version: int
    agent_fingerprint: str
    scope: EvalRunScope
    trials: int
    tags: list[str]
    purpose: EvalRunPurpose
    status: EvalRunStatus
    #: Trials planned / finished / by outcome.
    total: int
    done: int
    passed: int
    failed: int
    errored: int
    shards_total: int
    shards_done: int
    spent_usd: float
    spent_tokens: int
    budget_usd: float
    fingerprint: str
    baseline_run_id: str | None
    monitor_id: str | None
    proposal_id: str | None
    partial: bool
    template_drift: bool
    #: The failure reason of a failed run (said in the caller's language).
    error: str | None
    created_at: datetime
    started_at: datetime | None
    ended_at: datetime | None
    #: None until finalize wrote it.
    summary: EvalRunSummaryInfo | None
    #: ``summary.banner`` or None.
    banner: EvalRunBanner | None


class EvalRunsResponse(ApiModel):
    #: Newest first.
    runs: list[EvalRunInfo]
```

`runs.py` imports `compare.py`, which must therefore not import `runs.py`. In `EvalRunsResponse` (list) the server
sets `summary.compare = None` on every run to keep lists small; `GET /v1/evals/runs/{run_id}` returns it in full.

```ts
export interface EvalRunBody {
  readonly datasetId: string;
  readonly agentId: string;
  readonly agentVersion?: number | null;
  readonly scope?: EvalRunScope;
  readonly trials?: number | null;
  readonly tags?: readonly string[];
  readonly graders?: readonly EvalGraderSpec[] | null;
  readonly budgetUsd?: number | null;
  readonly seed?: number;
  readonly baselineRunId?: string | null;
  readonly margin?: number | null;
  readonly variants?: readonly EvalVariantKind[];
  readonly calibrate?: boolean;
}

export interface EvalCostEstimate {
  readonly cases: number;
  readonly trials: number;
  readonly trialCount: number;
  readonly modelCalls: number;
  readonly tokens: number;
  readonly usd: number;
  readonly seconds: number;
  readonly budgetUsd: number;
  readonly withinBudget: boolean;
  readonly basis: EvalEstimateBasis;
  readonly mdePoints: number | null;
  readonly nNeeded: number | null;
}

export interface EvalMetricEstimate {
  readonly graderId: string;
  readonly name: string;
  readonly layer: EvalGraderLayer;
  readonly metricType: EvalMetricType;
  readonly estimate: EvalEstimate;
  readonly higherIsBetter: boolean;
  readonly threshold: number | null;
  readonly passRate: number | null;
  readonly passAtK: number | null;
  readonly passPowK: number | null;
  readonly status: EvalMetricStatus;
  readonly missingShare: number;
  readonly required: boolean;
  readonly judgeRef: string | null;
  readonly calibration: EvalJudgeCalibration | null;
  readonly kappa: number | null;
}

export interface EvalBreakdown {
  readonly key: string;
  readonly label: string;
  readonly estimate: EvalEstimate;
  readonly cases: number;
}

export interface EvalClassMetrics {
  readonly label: string;
  readonly precision: number;
  readonly recall: number;
  readonly f1: number;
  readonly support: number;
}

export interface EvalConfusionMatrix {
  readonly graderId: string;
  readonly name: string;
  readonly labels: readonly string[];
  readonly counts: readonly (readonly number[])[];
  readonly perClass: readonly EvalClassMetrics[];
  readonly kappa: number | null;
}

export interface EvalCostSummary {
  readonly usdTotal: number;
  readonly usdPerCase: EvalEstimate;
  readonly tokensTotal: number;
  readonly modelCallsTotal: number;
  readonly latencyP50: number;
  readonly latencyP90: number;
  readonly latencyP95: number;
  readonly latencyHistogram: EvalHistogram;
  readonly budgetViolations: number;
}

export interface EvalRunSummaryInfo {
  readonly primaryMetric: string;
  readonly passRate: EvalEstimate;
  readonly passPow3: number | null;
  readonly metrics: readonly EvalMetricEstimate[];
  readonly byTag: readonly EvalBreakdown[];
  readonly byGrader: readonly EvalBreakdown[];
  readonly bySource: readonly EvalBreakdown[];
  readonly confusion: readonly EvalConfusionMatrix[];
  readonly cost: EvalCostSummary;
  readonly nCases: number;
  readonly nTrials: number;
  readonly k: number;
  readonly flaky: number;
  readonly agentErrors: number;
  readonly agentErrorKinds: Readonly<Record<string, number>>;
  readonly graderErrors: number;
  readonly substituted: number;
  readonly generated: EvalEstimate | null;
  readonly designEffect: number;
  readonly effectiveN: number;
  readonly mdePoints: number | null;
  readonly sigmaW: number | null;
  readonly partial: boolean;
  readonly banner: EvalRunBanner;
  readonly compare: EvalCompareResponse | null;
  readonly computedAt: string;
}

export interface EvalRunInfo {
  readonly runId: string;
  readonly owner: string;
  readonly datasetId: string;
  readonly datasetVersion: number;
  readonly agentId: string;
  readonly agentVersion: number;
  readonly agentFingerprint: string;
  readonly scope: EvalRunScope;
  readonly trials: number;
  readonly tags: readonly string[];
  readonly purpose: EvalRunPurpose;
  readonly status: EvalRunStatus;
  readonly total: number;
  readonly done: number;
  readonly passed: number;
  readonly failed: number;
  readonly errored: number;
  readonly shardsTotal: number;
  readonly shardsDone: number;
  readonly spentUsd: number;
  readonly spentTokens: number;
  readonly budgetUsd: number;
  readonly fingerprint: string;
  readonly baselineRunId: string | null;
  readonly monitorId: string | null;
  readonly proposalId: string | null;
  readonly partial: boolean;
  readonly templateDrift: boolean;
  readonly error: string | null;
  readonly createdAt: string;
  readonly startedAt: string | null;
  readonly endedAt: string | null;
  readonly summary: EvalRunSummaryInfo | null;
  readonly banner: EvalRunBanner | null;
}

export interface EvalRunsResponse {
  readonly runs: readonly EvalRunInfo[];
}
```

Note on `pass_pow_3`: pydantic's `to_camel("pass_pow_3")` gives `passPow3`, and `check_model_pairs.camel` gives
`passPow3` too.

### 2.9 Trials, scores, ratings (`evals/models/api/trials.py`, TS `eval-trial.models.ts`)

```python
"""One trial as the run page and the case drawer read it, its scores, and a human rating."""

from __future__ import annotations

from datetime import datetime

from pydantic import Field

from adk_agentic_toolkit.common.json import JsonObject, JsonValue
from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.vocab import (
    EvalAgentErrorKind,
    EvalArtifactKind,
    EvalCaseRole,
    EvalGraderErrorKind,
    EvalGraderKind,
    EvalGraderLayer,
    EvalIntentEffects,
    EvalRating,
    EvalTrialFlag,
    EvalTrialOutcome,
)


class EvalAgentErrorInfo(ApiModel):
    kind: EvalAgentErrorKind
    #: The error's message, cut to 2000 characters.
    message: str


class EvalGraderErrorInfo(ApiModel):
    kind: EvalGraderErrorKind
    message: str


class EvalScoreInfo(ApiModel):
    score_id: str
    trial_id: str
    run_id: str
    case_id: str
    grader_id: str
    name: str
    kind: EvalGraderKind
    layer: EvalGraderLayer
    #: 0..1; None = not applicable, skipped or errored.
    value: float | None
    passed: bool | None
    #: A predicted label (classification), a behaviour label, a pairwise winner.
    label: str | None
    #: Why it failed, one line each (diffs).
    reasons: list[str]
    details: JsonObject
    error: EvalGraderErrorInfo | None
    judge_ref: str | None
    #: The judge's rationale (judge kinds) — the first sample's.
    rationale: str | None
    #: The rater's user id (kind "human").
    rated_by: str | None
    #: The rater's comment (kind "human").
    comment: str
    created_at: datetime


class EvalProductInfo(ApiModel):
    """A product the trial made (mirrors ``evals.models.Product``), with its text for display."""

    ref: str
    kind: str
    stats: dict[str, float]
    findings: dict[str, int]
    errors: int
    warnings: int
    #: The document's text as markdown, cut to 200000 characters.
    text: str


class EvalTrialArtifact(ApiModel):
    name: str
    filename: str
    media_type: str
    kind: EvalArtifactKind
    size_bytes: int
    #: Inline text for chart JSON, mermaid, markdown and text up to 200000 characters (D-199).
    text: str | None
    #: "/v1/evals/runs/{run_id}/trials/{trial_id}/artifacts/{name}" when the bytes were copied; else None.
    url: str | None


class EvalIntentInfo(ApiModel):
    """A write or external action the sandbox recorded instead of running (D-164)."""

    span_id: str
    tool: str
    args: JsonObject
    effects: EvalIntentEffects
    #: "would have called erp.create_contract with amount = 5,000,000" (said in the caller's language).
    effect: str
    #: What the agent was answered.
    stub_response: JsonValue
    #: Position among the trial's steps (0-based).
    step: int


class EvalToolCallInfo(ApiModel):
    span_id: str
    name: str
    #: Arguments with every string value cut to 2000 characters.
    args: JsonObject
    ok: bool
    seconds: float
    parent_span_id: str | None


class EvalTrialInfo(ApiModel):
    trial_id: str
    run_id: str
    case_id: str
    trial_index: int
    outcome: EvalTrialOutcome
    passed: bool | None
    score: float | None
    agent_error: EvalAgentErrorInfo | None
    flags: list[EvalTrialFlag]
    model: str
    actual_model: str
    model_substituted: bool
    seconds: float
    prompt_tokens: int
    completion_tokens: int
    model_calls: int
    usd: float
    #: The final answer; cut to 500 characters in lists, full in ``GET …/trials/{trial_id}``.
    response: str
    products: list[EvalProductInfo]
    artifacts: list[EvalTrialArtifact]
    intents: list[EvalIntentInfo]
    tool_calls: list[EvalToolCallInfo]
    citations: list[JsonObject]
    scores: list[EvalScoreInfo]
    #: The case's tags, effective cluster and role at the pinned dataset version.
    tags: list[str]
    effective_cluster_id: str
    role: EvalCaseRole
    insight_cluster_id: str | None
    #: The trace bundle exists and is within retention.
    has_bundle: bool
    started_at: datetime
    ended_at: datetime


class EvalTrialsResponse(ApiModel):
    #: Ordered by (case position, trial_index).
    trials: list[EvalTrialInfo]


class EvalTrialBrief(ApiModel):
    trial_id: str
    case_id: str
    trial_index: int
    outcome: EvalTrialOutcome
    score: float | None
    seconds: float
    usd: float


class EvalTrialTurns(ApiModel):
    """The trial's conversation for ``ak-turn-timeline``, from its bundle; each turn has the shape of the
    toolkit's ``SessionTurn`` (``turns.models.api``), kept as JSON so ``evals`` imports nothing from ``turns``."""

    session_id: str
    turns: list[JsonObject]


class EvalHumanRatingBody(ApiModel):
    rating: EvalRating
    comment: str = Field(default="", max_length=2000)
    #: The judge version this rating calibrates; None = it calibrates every judge that graded the trial.
    judge_ref: str | None = Field(default=None, max_length=80)
    #: "Make this a check": the comment becomes a proposed grader (P3).
    to_assertion: bool = False
```

`__all__`: every class above.

```ts
// eval-trial.models.ts
import type { JsonObject, JsonValue } from '@mca/ai-toolkit/core';
import type { SessionTurn } from './session.models';

export interface EvalAgentErrorInfo {
  readonly kind: EvalAgentErrorKind;
  readonly message: string;
}

export interface EvalGraderErrorInfo {
  readonly kind: EvalGraderErrorKind;
  readonly message: string;
}

export interface EvalScoreInfo {
  readonly scoreId: string;
  readonly trialId: string;
  readonly runId: string;
  readonly caseId: string;
  readonly graderId: string;
  readonly name: string;
  readonly kind: EvalGraderKind;
  readonly layer: EvalGraderLayer;
  readonly value: number | null;
  readonly passed: boolean | null;
  readonly label: string | null;
  readonly reasons: readonly string[];
  readonly details: JsonObject;
  readonly error: EvalGraderErrorInfo | null;
  readonly judgeRef: string | null;
  readonly rationale: string | null;
  readonly ratedBy: string | null;
  readonly comment: string;
  readonly createdAt: string;
}

export interface EvalProductInfo {
  readonly ref: string;
  readonly kind: string;
  readonly stats: Readonly<Record<string, number>>;
  readonly findings: Readonly<Record<string, number>>;
  readonly errors: number;
  readonly warnings: number;
  readonly text: string;
}

export interface EvalTrialArtifact {
  readonly name: string;
  readonly filename: string;
  readonly mediaType: string;
  readonly kind: EvalArtifactKind;
  readonly sizeBytes: number;
  readonly text: string | null;
  readonly url: string | null;
}

export interface EvalIntentInfo {
  readonly spanId: string;
  readonly tool: string;
  readonly args: JsonObject;
  readonly effects: EvalIntentEffects;
  readonly effect: string;
  readonly stubResponse: JsonValue;
  readonly step: number;
}

export interface EvalToolCallInfo {
  readonly spanId: string;
  readonly name: string;
  readonly args: JsonObject;
  readonly ok: boolean;
  readonly seconds: number;
  readonly parentSpanId: string | null;
}

export interface EvalTrialInfo {
  readonly trialId: string;
  readonly runId: string;
  readonly caseId: string;
  readonly trialIndex: number;
  readonly outcome: EvalTrialOutcome;
  readonly passed: boolean | null;
  readonly score: number | null;
  readonly agentError: EvalAgentErrorInfo | null;
  readonly flags: readonly EvalTrialFlag[];
  readonly model: string;
  readonly actualModel: string;
  readonly modelSubstituted: boolean;
  readonly seconds: number;
  readonly promptTokens: number;
  readonly completionTokens: number;
  readonly modelCalls: number;
  readonly usd: number;
  readonly response: string;
  readonly products: readonly EvalProductInfo[];
  readonly artifacts: readonly EvalTrialArtifact[];
  readonly intents: readonly EvalIntentInfo[];
  readonly toolCalls: readonly EvalToolCallInfo[];
  readonly citations: readonly JsonObject[];
  readonly scores: readonly EvalScoreInfo[];
  readonly tags: readonly string[];
  readonly effectiveClusterId: string;
  readonly role: EvalCaseRole;
  readonly insightClusterId: string | null;
  readonly hasBundle: boolean;
  readonly startedAt: string;
  readonly endedAt: string;
}

export interface EvalTrialsResponse {
  readonly trials: readonly EvalTrialInfo[];
}

export interface EvalTrialBrief {
  readonly trialId: string;
  readonly caseId: string;
  readonly trialIndex: number;
  readonly outcome: EvalTrialOutcome;
  readonly score: number | null;
  readonly seconds: number;
  readonly usd: number;
}

/** Same field names as `SessionTurns`, so `messagesOfTurns` takes it as is. */
export interface EvalTrialTurns {
  readonly sessionId: string;
  readonly turns: readonly SessionTurn[];
}

export interface EvalHumanRatingBody {
  readonly rating: EvalRating;
  readonly comment?: string;
  readonly judgeRef?: string | null;
  readonly toAssertion?: boolean;
}
```

### 2.10 Compare and insights (`evals/models/api/compare.py`, TS `eval-compare.models.ts`)

```python
"""Two runs compared case by case (Part B §3), and the failure clusters of one run."""

from __future__ import annotations

from datetime import datetime

from pydantic import Field

from adk_agentic_toolkit.common.json import JsonObject, JsonValue
from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.api.common import EvalEstimate
from adk_agentic_toolkit.evals.models.vocab import (
    EvalCaseChange,
    EvalChangeKind,
    EvalClusterStatus,
    EvalCompareWarning,
    EvalCorrection,
    EvalFlipDirection,
    EvalInsightState,
    EvalMetricStatus,
    EvalMetricType,
    EvalRunScope,
    EvalSeverity,
    EvalStatTest,
    EvalVerdictOutcome,
)


class EvalPairedVerdict(ApiModel):
    """The paired verdict on one metric, B = candidate minus A = baseline (D-043)."""

    #: "pass_rate" or a grader name.
    metric: str
    outcome: EvalVerdictOutcome
    #: Baseline and candidate means on the paired cases.
    a: float
    b: float
    #: b − a with its 95% paired (cluster) bootstrap interval.
    diff: EvalEstimate
    #: The 90% interval used by TOST (D-047).
    ci90_low: float
    ci90_high: float
    #: None for zero-tolerance metrics.
    p_value: float | None
    p_adjusted: float | None
    test: EvalStatTest
    correction: EvalCorrection
    margin: float
    #: Cases A passed and B failed / B passed and A failed (binary metrics, per-case majority when k > 1).
    discordant_b: int
    discordant_c: int
    n_paired: int
    possible_regression: bool
    #: Percentage points; None when n_paired < 10.
    mde_points: float | None
    n_needed: int | None
    #: The plain-language sentence of B §3 for this outcome, in the caller's language.
    plain: str


class EvalMetricComparison(ApiModel):
    grader_id: str
    name: str
    metric_type: EvalMetricType
    status: EvalMetricStatus
    higher_is_better: bool
    required: bool
    verdict: EvalPairedVerdict


class EvalCaseSide(ApiModel):
    trial_ids: list[str]
    passes: int
    trials: int
    #: passes / trials.
    pass_rate: float
    #: Mean trial score; None when every score is missing.
    score: float | None
    errored: int


class EvalCompareRow(ApiModel):
    case_id: str
    tags: list[str]
    effective_cluster_id: str
    #: The case input's metadata (for the "by metadata" chart).
    metadata: JsonObject
    #: None when the case is missing on that side.
    a: EvalCaseSide | None
    b: EvalCaseSide | None
    #: None when a side is missing (D-042).
    change: EvalCaseChange | None
    #: ŝ_B − ŝ_A of the primary metric; None when a side is missing.
    d: float | None


class EvalFlippedCase(ApiModel):
    case_id: str
    direction: EvalFlipDirection
    effective_cluster_id: str
    insight_cluster_id: str | None


class EvalConfigChange(ApiModel):
    #: Dotted path in the version snapshot ("model", "skills", "tool_groups").
    path: str
    kind: EvalChangeKind
    before: JsonValue
    after: JsonValue


class EvalConfigDiff(ApiModel):
    agent_id: str
    version_a: int
    version_b: int
    #: Every changed snapshot field except "instructions".
    changes: list[EvalConfigChange]
    #: The two instruction texts for the word diff (the front runs ``diffWords``).
    instructions_a: str
    instructions_b: str


class EvalPairwiseSummary(ApiModel):
    judge_ref: str | None
    wins_a: int
    wins_b: int
    ties: int
    #: Ties caused by the two orders disagreeing (D-062).
    position_bias: int
    n: int


class EvalCompareResponse(ApiModel):
    #: a = baseline, b = candidate.
    run_a: str
    run_b: str
    dataset_id: str
    dataset_version_a: int
    dataset_version_b: int
    scope_a: EvalRunScope
    scope_b: EvalRunScope
    n_paired: int
    #: Case ids present in one run only.
    only_a: list[str]
    only_b: list[str]
    excluded_substituted: int
    primary: EvalPairedVerdict
    metrics: list[EvalMetricComparison]
    rows: list[EvalCompareRow]
    better: int
    worse: int
    same: int
    flaky: int
    flipped: list[EvalFlippedCase]
    #: None when both runs used the same agent version.
    config_diff: EvalConfigDiff | None
    pairwise: EvalPairwiseSummary | None
    warnings: list[EvalCompareWarning]
    #: Agent errors in each run ("3 crashes in B, 0 in A").
    crashes_a: int
    crashes_b: int
    computed_at: datetime


class EvalPairwiseBody(ApiModel):
    """Judge A against B on their paired cases, both orders (D-062). P2."""

    a: str = Field(min_length=1, max_length=64)
    b: str = Field(min_length=1, max_length=64)
    #: An owner's judge "judge_id@version"; None = the built-in pairwise template.
    judge_ref: str | None = Field(default=None, max_length=80)
    #: [] = every paired case.
    case_ids: list[str] = Field(default_factory=list[str], max_length=2000)


class EvalInsightCluster(ApiModel):
    cluster_id: str
    #: Short name in the caller's language ("Fiscal years in the wrong order").
    name: str
    #: One plain sentence.
    plain: str
    size: int
    #: size / failed trials of the run.
    share: float
    severity: EvalSeverity
    #: The failing graders of its trials.
    grader_ids: list[str]
    case_ids: list[str]
    trial_ids: list[str]
    example_trial_id: str
    #: Versus the baseline run's clusters; None without a baseline.
    status: EvalClusterStatus | None


class EvalInsightsResponse(ApiModel):
    run_id: str
    state: EvalInsightState
    clusters: list[EvalInsightCluster]
    #: Failures in clusters smaller than 3 (B §1n).
    other_count: int
    other_trial_ids: list[str]
    created_at: datetime | None
```

`__all__`: every class above.

```ts
// eval-compare.models.ts
import type { JsonObject, JsonValue } from '@mca/ai-toolkit/core';

export interface EvalPairedVerdict {
  readonly metric: string;
  readonly outcome: EvalVerdictOutcome;
  readonly a: number;
  readonly b: number;
  readonly diff: EvalEstimate;
  readonly ci90Low: number;
  readonly ci90High: number;
  readonly pValue: number | null;
  readonly pAdjusted: number | null;
  readonly test: EvalStatTest;
  readonly correction: EvalCorrection;
  readonly margin: number;
  readonly discordantB: number;
  readonly discordantC: number;
  readonly nPaired: number;
  readonly possibleRegression: boolean;
  readonly mdePoints: number | null;
  readonly nNeeded: number | null;
  readonly plain: string;
}

export interface EvalMetricComparison {
  readonly graderId: string;
  readonly name: string;
  readonly metricType: EvalMetricType;
  readonly status: EvalMetricStatus;
  readonly higherIsBetter: boolean;
  readonly required: boolean;
  readonly verdict: EvalPairedVerdict;
}

export interface EvalCaseSide {
  readonly trialIds: readonly string[];
  readonly passes: number;
  readonly trials: number;
  readonly passRate: number;
  readonly score: number | null;
  readonly errored: number;
}

export interface EvalCompareRow {
  readonly caseId: string;
  readonly tags: readonly string[];
  readonly effectiveClusterId: string;
  readonly metadata: JsonObject;
  readonly a: EvalCaseSide | null;
  readonly b: EvalCaseSide | null;
  readonly change: EvalCaseChange | null;
  readonly d: number | null;
}

export interface EvalFlippedCase {
  readonly caseId: string;
  readonly direction: EvalFlipDirection;
  readonly effectiveClusterId: string;
  readonly insightClusterId: string | null;
}

export interface EvalConfigChange {
  readonly path: string;
  readonly kind: EvalChangeKind;
  readonly before: JsonValue;
  readonly after: JsonValue;
}

export interface EvalConfigDiff {
  readonly agentId: string;
  readonly versionA: number;
  readonly versionB: number;
  readonly changes: readonly EvalConfigChange[];
  readonly instructionsA: string;
  readonly instructionsB: string;
}

export interface EvalPairwiseSummary {
  readonly judgeRef: string | null;
  readonly winsA: number;
  readonly winsB: number;
  readonly ties: number;
  readonly positionBias: number;
  readonly n: number;
}

export interface EvalCompareResponse {
  readonly runA: string;
  readonly runB: string;
  readonly datasetId: string;
  readonly datasetVersionA: number;
  readonly datasetVersionB: number;
  readonly scopeA: EvalRunScope;
  readonly scopeB: EvalRunScope;
  readonly nPaired: number;
  readonly onlyA: readonly string[];
  readonly onlyB: readonly string[];
  readonly excludedSubstituted: number;
  readonly primary: EvalPairedVerdict;
  readonly metrics: readonly EvalMetricComparison[];
  readonly rows: readonly EvalCompareRow[];
  readonly better: number;
  readonly worse: number;
  readonly same: number;
  readonly flaky: number;
  readonly flipped: readonly EvalFlippedCase[];
  readonly configDiff: EvalConfigDiff | null;
  readonly pairwise: EvalPairwiseSummary | null;
  readonly warnings: readonly EvalCompareWarning[];
  readonly crashesA: number;
  readonly crashesB: number;
  readonly computedAt: string;
}

export interface EvalPairwiseBody {
  readonly a: string;
  readonly b: string;
  readonly judgeRef?: string | null;
  readonly caseIds?: readonly string[];
}

export interface EvalInsightCluster {
  readonly clusterId: string;
  readonly name: string;
  readonly plain: string;
  readonly size: number;
  readonly share: number;
  readonly severity: EvalSeverity;
  readonly graderIds: readonly string[];
  readonly caseIds: readonly string[];
  readonly trialIds: readonly string[];
  readonly exampleTrialId: string;
  readonly status: EvalClusterStatus | null;
}

export interface EvalInsightsResponse {
  readonly runId: string;
  readonly state: EvalInsightState;
  readonly clusters: readonly EvalInsightCluster[];
  readonly otherCount: number;
  readonly otherTrialIds: readonly string[];
  readonly createdAt: string | null;
}
```

Severity rule: `high` when `share >= 0.3` or the cluster contains a zero-tolerance failure; `medium` when
`share >= 0.1`; `low` otherwise.

### 2.11 Run log and app-event payloads (`evals/models/api/events.py`, TS `eval-monitor.models.ts`)

```python
"""The run log rows, and the payloads of the eval app events (§7)."""

from __future__ import annotations

from datetime import datetime

from adk_agentic_toolkit.common.json import JsonObject
from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.api.trials import EvalTrialBrief
from adk_agentic_toolkit.evals.models.vocab import (
    EvalChangedKind,
    EvalProgressType,
    EvalRunBanner,
    EvalRunEventCode,
    EvalRunEventLevel,
    EvalRunPurpose,
    EvalRunScope,
    EvalRunStatus,
    EvalVerdictOutcome,
)


class EvalRunEventInfo(ApiModel):
    run_id: str
    #: 1-based, gap-free per run.
    seq: int
    at: datetime
    level: EvalRunEventLevel
    code: EvalRunEventCode
    #: ``said("evals.log." + code, **params)`` in the caller's language (§8).
    message: str
    params: JsonObject


class EvalRunLogResponse(ApiModel):
    #: Ordered by seq ascending.
    events: list[EvalRunEventInfo]


class EvalProgressEvent(ApiModel):
    """App event ``eval_progress`` (and SSE frames of route 42): at most one per run per 500 ms (D-149)."""

    type: EvalProgressType
    run_id: str
    agent_id: str
    dataset_id: str
    purpose: EvalRunPurpose
    status: EvalRunStatus
    done: int
    total: int
    passed: int
    failed: int
    errored: int
    spent_usd: float
    budget_usd: float
    shards_done: int
    shards_total: int
    #: The most recently finished trial; None before the first.
    last: EvalTrialBrief | None
    at: datetime


class EvalRunSettledEvent(ApiModel):
    """App event ``eval_run_settled``: once per run, after finalize or a direct cancel."""

    run_id: str
    agent_id: str
    dataset_id: str
    purpose: EvalRunPurpose
    scope: EvalRunScope
    status: EvalRunStatus
    partial: bool
    #: Headline pass rate; None when the run failed before any trial.
    pass_rate: float | None
    banner: EvalRunBanner | None
    #: The primary verdict against ``baseline_run_id``; None without a baseline.
    verdict: EvalVerdictOutcome | None
    baseline_run_id: str | None
    at: datetime


class EvalAlertEvent(ApiModel):
    """App event ``eval_alert``: a monitor fired."""

    alert_id: str
    monitor_id: str
    agent_id: str
    #: "pass_rate" or a grader name.
    grader_id: str
    #: Points lost on 0..1 (0.07 = 7 points).
    decline: float
    run_id: str
    at: datetime


class EvalChangedEvent(ApiModel):
    """App event ``evals_changed``: a background job changed something the owner may be looking at."""

    kind: EvalChangedKind
    #: The dataset, judge, run (insights) or wand id that changed.
    id: str
    at: datetime
```

`__all__`: every class above. Note: a field named `id` and one named `type` are legal on a pydantic model.

```ts
export interface EvalRunEventInfo {
  readonly runId: string;
  readonly seq: number;
  readonly at: string;
  readonly level: EvalRunEventLevel;
  readonly code: EvalRunEventCode;
  readonly message: string;
  readonly params: JsonObject;
}

export interface EvalRunLogResponse {
  readonly events: readonly EvalRunEventInfo[];
}

export interface EvalProgressEvent {
  readonly type: EvalProgressType;
  readonly runId: string;
  readonly agentId: string;
  readonly datasetId: string;
  readonly purpose: EvalRunPurpose;
  readonly status: EvalRunStatus;
  readonly done: number;
  readonly total: number;
  readonly passed: number;
  readonly failed: number;
  readonly errored: number;
  readonly spentUsd: number;
  readonly budgetUsd: number;
  readonly shardsDone: number;
  readonly shardsTotal: number;
  readonly last: EvalTrialBrief | null;
  readonly at: string;
}

export interface EvalRunSettledEvent {
  readonly runId: string;
  readonly agentId: string;
  readonly datasetId: string;
  readonly purpose: EvalRunPurpose;
  readonly scope: EvalRunScope;
  readonly status: EvalRunStatus;
  readonly partial: boolean;
  readonly passRate: number | null;
  readonly banner: EvalRunBanner | null;
  readonly verdict: EvalVerdictOutcome | null;
  readonly baselineRunId: string | null;
  readonly at: string;
}

export interface EvalAlertEvent {
  readonly alertId: string;
  readonly monitorId: string;
  readonly agentId: string;
  readonly graderId: string;
  readonly decline: number;
  readonly runId: string;
  readonly at: string;
}

export interface EvalChangedEvent {
  readonly kind: EvalChangedKind;
  readonly id: string;
  readonly at: string;
}
```

`EvalRunEventInfo` and `EvalRunLogResponse` go in `eval-trial.models.ts`; the four event payloads go in
`eval-monitor.models.ts`.

### 2.12 Monitors, series, alerts (`evals/models/api/monitors.py`, TS `eval-monitor.models.ts`)

```python
"""Scheduled re-runs of a dataset on an agent, their trend, and the alerts they raise (D-152)."""

from __future__ import annotations

from datetime import datetime

from pydantic import Field

from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.api.graders import EvalGraderSpec
from adk_agentic_toolkit.evals.models.vocab import EvalAlertState, EvalRunScope


class EvalMonitorBody(ApiModel):
    agent_id: str = Field(min_length=1, max_length=64)
    dataset_id: str = Field(min_length=1, max_length=64)
    graders: list[EvalGraderSpec] | None = Field(default=None, max_length=32)
    scope: EvalRunScope = "quick"
    trials: int = Field(default=1, ge=1, le=20)
    interval_hours: int = Field(default=24, ge=1, le=720)
    alert_drop: float = Field(default=0.05, gt=0, le=1)
    budget_usd: float | None = Field(default=None, ge=0, le=10000)
    enabled: bool = True


class EvalMonitorPatch(ApiModel):
    graders: list[EvalGraderSpec] | None = Field(default=None, max_length=32)
    scope: EvalRunScope | None = None
    trials: int | None = Field(default=None, ge=1, le=20)
    interval_hours: int | None = Field(default=None, ge=1, le=720)
    alert_drop: float | None = Field(default=None, gt=0, le=1)
    budget_usd: float | None = Field(default=None, ge=0, le=10000)
    enabled: bool | None = None


class EvalMonitorInfo(ApiModel):
    monitor_id: str
    owner: str
    agent_id: str
    dataset_id: str
    graders: list[EvalGraderSpec] | None
    scope: EvalRunScope
    trials: int
    interval_hours: int
    alert_drop: float
    budget_usd: float | None
    enabled: bool
    next_at: datetime
    last_run_id: str | None
    alert_state: EvalAlertState
    created_at: datetime
    updated_at: datetime


class EvalMonitorsResponse(ApiModel):
    monitors: list[EvalMonitorInfo]


class EvalSeriesPoint(ApiModel):
    at: datetime
    run_id: str
    value: float
    low: float
    high: float
    n: int


class EvalMonitorSeries(ApiModel):
    monitor_id: str
    agent_id: str
    #: "pass_rate" or a grader name.
    grader_id: str
    #: The dataset's pass bar for "pass_rate", the grader's threshold otherwise.
    threshold: float | None
    #: Oldest first.
    points: list[EvalSeriesPoint]


class EvalAlertInfo(ApiModel):
    alert_id: str
    monitor_id: str
    agent_id: str
    grader_id: str
    decline: float
    state: EvalAlertState
    run_id: str
    baseline_run_id: str
    fired_at: datetime
    updated_at: datetime


class EvalAlertsResponse(ApiModel):
    #: Newest first.
    alerts: list[EvalAlertInfo]


class EvalAlertPatch(ApiModel):
    """Mute or clear an alert; "firing" is refused with 422."""

    state: EvalAlertState
```

`__all__`: every class above.

```ts
export interface EvalMonitorBody {
  readonly agentId: string;
  readonly datasetId: string;
  readonly graders?: readonly EvalGraderSpec[] | null;
  readonly scope?: EvalRunScope;
  readonly trials?: number;
  readonly intervalHours?: number;
  readonly alertDrop?: number;
  readonly budgetUsd?: number | null;
  readonly enabled?: boolean;
}

export interface EvalMonitorPatch {
  readonly graders?: readonly EvalGraderSpec[] | null;
  readonly scope?: EvalRunScope | null;
  readonly trials?: number | null;
  readonly intervalHours?: number | null;
  readonly alertDrop?: number | null;
  readonly budgetUsd?: number | null;
  readonly enabled?: boolean | null;
}

export interface EvalMonitorInfo {
  readonly monitorId: string;
  readonly owner: string;
  readonly agentId: string;
  readonly datasetId: string;
  readonly graders: readonly EvalGraderSpec[] | null;
  readonly scope: EvalRunScope;
  readonly trials: number;
  readonly intervalHours: number;
  readonly alertDrop: number;
  readonly budgetUsd: number | null;
  readonly enabled: boolean;
  readonly nextAt: string;
  readonly lastRunId: string | null;
  readonly alertState: EvalAlertState;
  readonly createdAt: string;
  readonly updatedAt: string;
}

export interface EvalMonitorsResponse {
  readonly monitors: readonly EvalMonitorInfo[];
}

export interface EvalSeriesPoint {
  readonly at: string;
  readonly runId: string;
  readonly value: number;
  readonly low: number;
  readonly high: number;
  readonly n: number;
}

export interface EvalMonitorSeries {
  readonly monitorId: string;
  readonly agentId: string;
  readonly graderId: string;
  readonly threshold: number | null;
  readonly points: readonly EvalSeriesPoint[];
}

export interface EvalAlertInfo {
  readonly alertId: string;
  readonly monitorId: string;
  readonly agentId: string;
  readonly graderId: string;
  readonly decline: number;
  readonly state: EvalAlertState;
  readonly runId: string;
  readonly baselineRunId: string;
  readonly firedAt: string;
  readonly updatedAt: string;
}

export interface EvalAlertsResponse {
  readonly alerts: readonly EvalAlertInfo[];
}

export interface EvalAlertPatch {
  readonly state: EvalAlertState;
}
```

### 2.13 Review queues (`evals/models/api/review.py`, TS `eval-review.models.ts`) — P3

```python
"""Queues of trials for domain experts to rate, alone or two at a time (D-116)."""

from __future__ import annotations

from datetime import datetime

from pydantic import Field

from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.api.trials import EvalTrialInfo
from adk_agentic_toolkit.evals.models.vocab import EvalPairPick, EvalRating, EvalReviewKind


class EvalReviewQueueBody(ApiModel):
    name: str = Field(min_length=1, max_length=256)
    run_id: str = Field(min_length=1, max_length=64)
    #: Required when kind = "pairwise" (422 evals.review_other_run_required), refused otherwise.
    other_run_id: str | None = Field(default=None, max_length=64)
    kind: EvalReviewKind = "single"
    #: Markdown shown to the reviewer.
    rubric: str = Field(default="", max_length=8000)
    #: [] = every case of the run (pairwise: every paired case).
    case_ids: list[str] = Field(default_factory=list[str], max_length=2000)
    #: User ids allowed to review besides the owner; [] = owner only.
    assignees: list[str] = Field(default_factory=list[str], max_length=50)


class EvalReviewQueueInfo(ApiModel):
    queue_id: str
    owner: str
    name: str
    run_id: str
    other_run_id: str | None
    kind: EvalReviewKind
    rubric: str
    assignees: list[str]
    total: int
    done: int
    #: Items the caller decided.
    mine: int
    created_at: datetime
    updated_at: datetime


class EvalReviewQueuesResponse(ApiModel):
    #: Queues the caller owns or is an assignee of, newest first.
    queues: list[EvalReviewQueueInfo]


class EvalReviewDecision(ApiModel):
    """single: ``rating`` required, ``pick`` null; pairwise: ``pick`` required, ``rating`` null; ``skip = true``
    releases the item undecided (422 evals.review_decision_invalid otherwise)."""

    rating: EvalRating | None = None
    pick: EvalPairPick | None = None
    comment: str = Field(default="", max_length=2000)
    to_assertion: bool = False
    skip: bool = False


class EvalReviewItemInfo(ApiModel):
    item_id: str
    queue_id: str
    position: int
    case_id: str
    #: The first trial (trial_index 0) of the case in the queue's run (A for pairwise).
    trial: EvalTrialInfo
    #: Pairwise only: the first trial of the case in ``other_run_id`` (B).
    other: EvalTrialInfo | None
    #: Pairwise only: the UI shows ``other`` on the left; picks are always stored as a/b of the unswapped order.
    swapped: bool
    reserved_by: str | None
    reserved_until: datetime | None
    decided_by: str | None
    decision: EvalReviewDecision | None
    decided_at: datetime | None
```

`__all__`: every class above. Reservation: `POST …/next` reserves the lowest-position undecided item not reserved by
someone else (or whose `reserved_until` passed) for 600 s; a decision by someone else than the reserver returns 409
`evals.item_reserved`. A decision writes one `eval_scores` row on `trial` (kind `human` for single, `pairwise` for
pairwise) and increments `done`.

```ts
export interface EvalReviewQueueBody {
  readonly name: string;
  readonly runId: string;
  readonly otherRunId?: string | null;
  readonly kind?: EvalReviewKind;
  readonly rubric?: string;
  readonly caseIds?: readonly string[];
  readonly assignees?: readonly string[];
}

export interface EvalReviewQueueInfo {
  readonly queueId: string;
  readonly owner: string;
  readonly name: string;
  readonly runId: string;
  readonly otherRunId: string | null;
  readonly kind: EvalReviewKind;
  readonly rubric: string;
  readonly assignees: readonly string[];
  readonly total: number;
  readonly done: number;
  readonly mine: number;
  readonly createdAt: string;
  readonly updatedAt: string;
}

export interface EvalReviewQueuesResponse {
  readonly queues: readonly EvalReviewQueueInfo[];
}

export interface EvalReviewDecision {
  readonly rating?: EvalRating | null;
  readonly pick?: EvalPairPick | null;
  readonly comment?: string;
  readonly toAssertion?: boolean;
  readonly skip?: boolean;
}

export interface EvalReviewItemInfo {
  readonly itemId: string;
  readonly queueId: string;
  readonly position: number;
  readonly caseId: string;
  readonly trial: EvalTrialInfo;
  readonly other: EvalTrialInfo | null;
  readonly swapped: boolean;
  readonly reservedBy: string | null;
  readonly reservedUntil: string | null;
  readonly decidedBy: string | null;
  readonly decision: EvalReviewDecision | null;
  readonly decidedAt: string | null;
}
```

`swapped` is drawn once per item at queue creation: `int(sha256(item_id).hexdigest()[:2], 16) % 2 == 1`.

### 2.14 Magic wand (`evals/models/api/wand.py`, TS `eval-wand.models.ts`)

```python
"""The wand's sessions, proposals, diagnoses, explanations and holdout looks (Part F, D-200 … D-217)."""

from __future__ import annotations

from datetime import datetime

from pydantic import Field

from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.vocab import (
    EvalAssistType,
    EvalComponent,
    EvalConfidence,
    EvalCorrection,
    EvalEditOperator,
    EvalImpactBasis,
    EvalProposalStatus,
    EvalProposalTargetKind,
    EvalRiskFlag,
    EvalStopReason,
    EvalVerdictOutcome,
    EvalWandState,
)


class EvalProposalTarget(ApiModel):
    kind: EvalProposalTargetKind
    #: Agent id (instruction, tool_group, model), "scope/name" (skill), dataset id, or judge id (grader).
    ref: str
    #: The version the diff applies to: agent version, skill version, judge version; None for datasets.
    base_version: int | None


class EvalEvidence(ApiModel):
    case_id: str
    trial_id: str
    #: Bundle span ids that resolve (D-215); at least one.
    span_ids: list[str] = Field(min_length=1)
    #: Quoted text from the cited span, ≤ 500 characters.
    quote: str = Field(max_length=500)


class EvalExpectedImpact(ApiModel):
    #: "pass_rate" or a grader name.
    metric: str
    #: Points on 0..1; None while basis = "none_yet".
    point_estimate: float | None
    low: float | None
    high: float | None
    basis: EvalImpactBasis


class EvalProposalCost(ApiModel):
    generation_usd: float
    est_validation_usd: float
    #: Change of USD per conversation the edit is expected to cause (negative = cheaper).
    est_runtime_delta_per_call: float


class EvalProposalInfo(ApiModel):
    proposal_id: str
    wand_id: str
    assist_type: EvalAssistType
    #: Always "wand".
    created_by: str
    source_run_ids: list[str]
    source_version: int | None
    target: EvalProposalTarget
    #: Plain-language title ("Skill: Refund policy v7 → v8 draft").
    title: str
    operator: EvalEditOperator | None
    #: Unified diff of before_text → after_text.
    diff: str
    before_text: str
    after_text: str
    rationale: str
    evidence: list[EvalEvidence]
    expected_impact: EvalExpectedImpact
    cost: EvalProposalCost
    risk_flags: list[EvalRiskFlag]
    status: EvalProposalStatus
    #: Candidates generated for this target in the session (k), for the "k tried" line.
    candidates_tried: int
    correction: EvalCorrection
    #: "agent:{agent_id}@0" or "skill:{scope}/{name}@{version}"; None before Try.
    draft_ref: str | None
    quick_run_id: str | None
    confirm_run_id: str | None
    verdict: EvalVerdictOutcome | None
    p_value: float | None
    #: The Ladder rule repeated the previous best verdict (D-204).
    ladder_held: bool
    applied_version: int | None
    rejected_reason: str
    decided_by: str | None
    created_at: datetime
    updated_at: datetime


class EvalDiagnosedCluster(ApiModel):
    cluster_id: str
    name: str
    size: int
    share: float
    #: "Likely cause: …" (D-215).
    hypothesis: str
    component: EvalComponent
    confidence: EvalConfidence
    evidence: list[EvalEvidence]
    #: What passing trials show about the same pattern.
    counter_evidence: str
    next_assist: EvalAssistType
    #: 3 to 5 representative trials.
    representative_trial_ids: list[str]


class EvalDiagnosis(ApiModel):
    run_id: str
    clusters: list[EvalDiagnosedCluster]
    #: Claims dropped because they cited no resolvable span.
    uncited_dropped: int
    created_at: datetime


class EvalRegressionHypothesis(ApiModel):
    hypothesis_id: str
    #: The snapshot path of the config hunk ("instructions", "skills", "model").
    config_path: str
    #: The hunk as unified diff text.
    hunk: str
    explained_case_ids: list[str]
    unexplained_case_ids: list[str]
    #: The ablation draft that reverts only this hunk.
    ablation_proposal_id: str | None
    #: True once the ablation's quick check recovered the flipped cases (D-215).
    confirmed: bool


class EvalExplanation(ApiModel):
    run_a: str
    run_b: str
    #: 1 to 3, ranked by flips explained.
    hypotheses: list[EvalRegressionHypothesis]
    created_at: datetime


class EvalWandSessionInfo(ApiModel):
    wand_id: str
    owner: str
    agent_id: str
    dataset_id: str
    dataset_version: int
    baseline_run_id: str
    state: EvalWandState
    budget_usd: float
    spent_usd: float
    #: Looks used on the current holdout generation (all sessions), and the budget (D-202).
    looks_used: int
    look_budget: int
    holdout_generation: int
    rounds: int
    stop_reason: EvalStopReason | None
    diagnosis: EvalDiagnosis | None
    explanation: EvalExplanation | None
    proposals: list[EvalProposalInfo]
    created_at: datetime
    updated_at: datetime


class EvalWandSessionsResponse(ApiModel):
    sessions: list[EvalWandSessionInfo]


class EvalDiagnoseBody(ApiModel):
    """"Fix this" on a finished run (P2)."""

    run_id: str = Field(min_length=1, max_length=64)
    #: None = ``evals.wand.session_budget_usd``.
    budget_usd: float | None = Field(default=None, gt=0, le=1000)


class EvalExplainBody(ApiModel):
    """"Why is it worse?" on a compare whose verdict is regressed or inconclusive (P2)."""

    run_a: str = Field(min_length=1, max_length=64)
    run_b: str = Field(min_length=1, max_length=64)


class EvalProposeBody(ApiModel):
    """Propose edits for one diagnosed cluster (P3)."""

    cluster_id: str = Field(min_length=1, max_length=64)
    k: int = Field(default=3, ge=1, le=5)
    target_kind: EvalProposalTargetKind = "instruction"


class EvalGapsBody(ApiModel):
    """Find gaps: candidate cases for under-covered cells, created as candidates with role train (P3)."""

    dataset_id: str = Field(min_length=1, max_length=64)
    run_id: str | None = Field(default=None, max_length=64)
    n: int = Field(default=10, ge=1, le=50)


class EvalWandAlignBody(ApiModel):
    """Propose a rubric edit for a judge from ≥ 20 human labels (P3)."""

    judge_id: str = Field(min_length=1, max_length=64)


class EvalStructuralBody(ApiModel):
    """Suggest model, skill or tool-group changes on a cost-accuracy frontier (P3)."""

    agent_id: str = Field(min_length=1, max_length=64)
    dataset_id: str = Field(min_length=1, max_length=64)
    baseline_run_id: str = Field(min_length=1, max_length=64)
    models: list[str] = Field(default_factory=list[str], max_length=5)
    skills: list[str] = Field(default_factory=list[str], max_length=5)
    tool_groups: list[str] = Field(default_factory=list[str], max_length=10)


class EvalConfirmBody(ApiModel):
    #: Non-inferiority margin declared before the confirm run; None = D-050 default.
    margin: float | None = Field(default=None, gt=0, le=0.5)


class EvalApplyBody(ApiModel):
    note: str = Field(default="", max_length=2000)
    #: Skill edits only: weighted A/B share in percent; 0 = no canary (D-214).
    canary_percent: int = Field(default=0, ge=0, le=50)
    #: The approver viewed the spot-check trials (D-207).
    spot_checked: bool = False


class EvalRejectBody(ApiModel):
    reason: str = Field(default="", max_length=2000)


class EvalHoldoutLookInfo(ApiModel):
    look_id: str
    dataset_id: str
    dataset_version: int
    holdout_generation: int
    run_id: str
    proposal_id: str | None
    wand_id: str | None
    #: None while the confirm run is not settled.
    verdict: EvalVerdictOutcome | None
    #: Rounded to whole percentage points, as fractions (0.03 = 3 points) (D-203).
    interval_low: float | None
    interval_high: float | None
    unseal: bool
    looks_used: int
    look_budget: int
    at: datetime


class EvalHoldoutLooksResponse(ApiModel):
    looks: list[EvalHoldoutLookInfo]
```

`__all__`: every class above.

```ts
export interface EvalProposalTarget {
  readonly kind: EvalProposalTargetKind;
  readonly ref: string;
  readonly baseVersion: number | null;
}

export interface EvalEvidence {
  readonly caseId: string;
  readonly trialId: string;
  readonly spanIds: readonly string[];
  readonly quote: string;
}

export interface EvalExpectedImpact {
  readonly metric: string;
  readonly pointEstimate: number | null;
  readonly low: number | null;
  readonly high: number | null;
  readonly basis: EvalImpactBasis;
}

export interface EvalProposalCost {
  readonly generationUsd: number;
  readonly estValidationUsd: number;
  readonly estRuntimeDeltaPerCall: number;
}

export interface EvalProposalInfo {
  readonly proposalId: string;
  readonly wandId: string;
  readonly assistType: EvalAssistType;
  readonly createdBy: string;
  readonly sourceRunIds: readonly string[];
  readonly sourceVersion: number | null;
  readonly target: EvalProposalTarget;
  readonly title: string;
  readonly operator: EvalEditOperator | null;
  readonly diff: string;
  readonly beforeText: string;
  readonly afterText: string;
  readonly rationale: string;
  readonly evidence: readonly EvalEvidence[];
  readonly expectedImpact: EvalExpectedImpact;
  readonly cost: EvalProposalCost;
  readonly riskFlags: readonly EvalRiskFlag[];
  readonly status: EvalProposalStatus;
  readonly candidatesTried: number;
  readonly correction: EvalCorrection;
  readonly draftRef: string | null;
  readonly quickRunId: string | null;
  readonly confirmRunId: string | null;
  readonly verdict: EvalVerdictOutcome | null;
  readonly pValue: number | null;
  readonly ladderHeld: boolean;
  readonly appliedVersion: number | null;
  readonly rejectedReason: string;
  readonly decidedBy: string | null;
  readonly createdAt: string;
  readonly updatedAt: string;
}

export interface EvalDiagnosedCluster {
  readonly clusterId: string;
  readonly name: string;
  readonly size: number;
  readonly share: number;
  readonly hypothesis: string;
  readonly component: EvalComponent;
  readonly confidence: EvalConfidence;
  readonly evidence: readonly EvalEvidence[];
  readonly counterEvidence: string;
  readonly nextAssist: EvalAssistType;
  readonly representativeTrialIds: readonly string[];
}

export interface EvalDiagnosis {
  readonly runId: string;
  readonly clusters: readonly EvalDiagnosedCluster[];
  readonly uncitedDropped: number;
  readonly createdAt: string;
}

export interface EvalRegressionHypothesis {
  readonly hypothesisId: string;
  readonly configPath: string;
  readonly hunk: string;
  readonly explainedCaseIds: readonly string[];
  readonly unexplainedCaseIds: readonly string[];
  readonly ablationProposalId: string | null;
  readonly confirmed: boolean;
}

export interface EvalExplanation {
  readonly runA: string;
  readonly runB: string;
  readonly hypotheses: readonly EvalRegressionHypothesis[];
  readonly createdAt: string;
}

export interface EvalWandSessionInfo {
  readonly wandId: string;
  readonly owner: string;
  readonly agentId: string;
  readonly datasetId: string;
  readonly datasetVersion: number;
  readonly baselineRunId: string;
  readonly state: EvalWandState;
  readonly budgetUsd: number;
  readonly spentUsd: number;
  readonly looksUsed: number;
  readonly lookBudget: number;
  readonly holdoutGeneration: number;
  readonly rounds: number;
  readonly stopReason: EvalStopReason | null;
  readonly diagnosis: EvalDiagnosis | null;
  readonly explanation: EvalExplanation | null;
  readonly proposals: readonly EvalProposalInfo[];
  readonly createdAt: string;
  readonly updatedAt: string;
}

export interface EvalWandSessionsResponse {
  readonly sessions: readonly EvalWandSessionInfo[];
}

export interface EvalDiagnoseBody {
  readonly runId: string;
  readonly budgetUsd?: number | null;
}

export interface EvalExplainBody {
  readonly runA: string;
  readonly runB: string;
}

export interface EvalProposeBody {
  readonly clusterId: string;
  readonly k?: number;
  readonly targetKind?: EvalProposalTargetKind;
}

export interface EvalGapsBody {
  readonly datasetId: string;
  readonly runId?: string | null;
  readonly n?: number;
}

export interface EvalWandAlignBody {
  readonly judgeId: string;
}

export interface EvalStructuralBody {
  readonly agentId: string;
  readonly datasetId: string;
  readonly baselineRunId: string;
  readonly models?: readonly string[];
  readonly skills?: readonly string[];
  readonly toolGroups?: readonly string[];
}

export interface EvalConfirmBody {
  readonly margin?: number | null;
}

export interface EvalApplyBody {
  readonly note?: string;
  readonly canaryPercent?: number;
  readonly spotChecked?: boolean;
}

export interface EvalRejectBody {
  readonly reason?: string;
}

export interface EvalHoldoutLookInfo {
  readonly lookId: string;
  readonly datasetId: string;
  readonly datasetVersion: number;
  readonly holdoutGeneration: number;
  readonly runId: string;
  readonly proposalId: string | null;
  readonly wandId: string | null;
  readonly verdict: EvalVerdictOutcome | null;
  readonly intervalLow: number | null;
  readonly intervalHigh: number | null;
  readonly unseal: boolean;
  readonly looksUsed: number;
  readonly lookBudget: number;
  readonly at: string;
}

export interface EvalHoldoutLooksResponse {
  readonly looks: readonly EvalHoldoutLookInfo[];
}
```

Proposal status transitions (any other action returns 409 `evals.wand_state_invalid`):

| From | Action | To |
|---|---|---|
| `draft` | Try (quick run settled) | `quick_checked` |
| `draft`, `quick_checked` | Reject | `rejected` |
| `quick_checked` | Confirm (confirm run settled, verdict `improved` or `non_inferior`) | `confirmed` |
| `quick_checked` | Confirm (verdict `regressed`, `inconclusive` or `no_change`) | `rejected` with `rejected_reason = "confirm: <verdict>"` |
| `confirmed` | Apply | `applied` |
| `confirmed` | Reject | `rejected` |

### 2.15 Trace bundle `eval.trace_bundle/v1` (`evals/models/api/bundle.py`, TS `eval-bundle.models.ts`)

```python
"""The LLM-readable record of one trial (E7, D-194), and the manifest line of a JSONL export (D-197)."""

from __future__ import annotations

from datetime import datetime
from typing import Literal

from adk_agentic_toolkit.common.json import JsonObject, JsonValue
from adk_agentic_toolkit.common.models import ApiModel
from adk_agentic_toolkit.evals.models.api.cases import EvalCaseInput
from adk_agentic_toolkit.evals.models.api.expectations_docs import EvalExpectation
from adk_agentic_toolkit.evals.models.api.runs import EvalRunInfo
from adk_agentic_toolkit.evals.models.api.trials import EvalIntentInfo, EvalProductInfo, EvalTrialArtifact
from adk_agentic_toolkit.evals.models.vocab import (
    EvalAgentErrorKind,
    EvalBundleStepKind,
    EvalCaseRole,
    EvalGraderErrorKind,
)


class EvalBundleCase(ApiModel):
    case_id: str
    input: EvalCaseInput
    expectations: list[EvalExpectation]
    tags: list[str]
    role: EvalCaseRole
    effective_cluster_id: str


class EvalBundleAgent(ApiModel):
    agent_id: str
    version: int
    fingerprint: str
    model: str
    actual_model: str
    model_substituted: bool


class EvalBundleStep(ApiModel):
    #: Stable evidence pointer: f"{trial_id}:{seq}".
    span_id: str
    #: 0-based order in the trial.
    seq: int
    kind: EvalBundleStepKind
    #: Tool name for tool_call, intent, sandbox_blocked, fixture_missing; "" otherwise.
    tool: str
    args: JsonObject | None
    result: JsonValue
    #: Thinking excerpt (kind thinking), ≤ bundle_max_chars.
    thinking: str
    error: str | None
    latency_ms: float
    tokens: int
    #: A field was cut at ``evals.bundle_max_chars``.
    truncated: bool
    #: The parent tool call's span (sub-agents); None at top level.
    parent_span_id: str | None


class EvalBundleModelCall(ApiModel):
    span_id: str
    model: str
    prompt_tokens: int
    completion_tokens: int
    latency_ms: float
    #: Phoenix span id of the prompt (prompts are not duplicated in the bundle).
    prompt_ref: str


class EvalBundleOutput(ApiModel):
    text: str
    products: list[EvalProductInfo]
    citations: list[JsonObject]
    artifacts: list[EvalTrialArtifact]


class EvalBundleGrade(ApiModel):
    grader_id: str
    name: str
    value: float | None
    passed: bool | None
    reasons: list[str]
    rationale: str | None
    judge_ref: str | None
    error_kind: EvalGraderErrorKind | None


class EvalBundleError(ApiModel):
    #: An agent error kind, or "grader:<grader error kind>".
    kind: str
    message: str
    span_id: str | None


class EvalBundleCost(ApiModel):
    usd: float
    prompt_tokens: int
    completion_tokens: int
    model_calls: int


class EvalBundleTimings(ApiModel):
    started_at: datetime
    ended_at: datetime
    seconds: float


class EvalTraceBundle(ApiModel):
    format: Literal["eval.trace_bundle/v1"] = "eval.trace_bundle/v1"
    run_id: str
    trial_id: str
    trial_index: int
    case: EvalBundleCase
    agent: EvalBundleAgent
    steps: list[EvalBundleStep]
    model_calls: list[EvalBundleModelCall]
    output: EvalBundleOutput
    intents: list[EvalIntentInfo]
    grades: list[EvalBundleGrade]
    errors: list[EvalBundleError]
    agent_error_kind: EvalAgentErrorKind | None
    cost: EvalBundleCost
    timings: EvalBundleTimings
    #: The conversation as ``SessionTurn`` JSON (served by ``…/turns``).
    turns: list[JsonObject]
    #: True only in copies passed through the redaction of D-196 (never in storage).
    redacted: bool = False


class EvalBundleManifest(ApiModel):
    format: Literal["eval.bundle_manifest/v1"] = "eval.bundle_manifest/v1"
    run: EvalRunInfo
    dataset_version_fingerprint: str
    #: Every "judge_id@version" used, with its fingerprint.
    judge_versions: dict[str, str]
    #: The grader specs of the run as frozen.
    graders: list[JsonObject]
    exported_at: datetime
```

`__all__`: every class above. Note: no field is named `schema` (it would shadow a `BaseModel` attribute); the format
marker is `format`.

Bundle schema at a glance (JSON keys as stored, camelCase because bundles are dumped `by_alias=True`):

| Key | Type | Required | Content |
|---|---|---|---|
| `format` | string | yes | `"eval.trace_bundle/v1"` |
| `runId`, `trialId` | string | yes | ids |
| `trialIndex` | integer ≥ 0 | yes | |
| `case` | object | yes | `caseId`, `input` (`EvalCaseInput`), `expectations[]`, `tags[]`, `role`, `effectiveClusterId` |
| `agent` | object | yes | `agentId`, `version`, `fingerprint`, `model`, `actualModel`, `modelSubstituted` |
| `steps[]` | array | yes | `spanId`, `seq`, `kind`, `tool`, `args`, `result`, `thinking`, `error`, `latencyMs`, `tokens`, `truncated`, `parentSpanId` |
| `modelCalls[]` | array | yes | `spanId`, `model`, `promptTokens`, `completionTokens`, `latencyMs`, `promptRef` |
| `output` | object | yes | `text`, `products[]`, `citations[]`, `artifacts[]` |
| `intents[]` | array | yes | `EvalIntentInfo` |
| `grades[]` | array | yes | `graderId`, `name`, `value`, `passed`, `reasons[]`, `rationale`, `judgeRef`, `errorKind` |
| `errors[]` | array | yes | `kind`, `message`, `spanId` |
| `agentErrorKind` | string or null | yes | `EvalAgentErrorKind` |
| `cost` | object | yes | `usd`, `promptTokens`, `completionTokens`, `modelCalls` |
| `timings` | object | yes | `startedAt`, `endedAt`, `seconds` |
| `turns[]` | array | yes | `SessionTurn` JSON |
| `redacted` | boolean | yes | `false` in storage |

Storage: `gzip.compress(bundle.model_dump_json(by_alias=True).encode("utf-8"))` at key
`evals/runs/{run_id}/{trial_id}.json.gz` (D-194).

```ts
// eval-bundle.models.ts
import type { JsonObject, JsonValue } from '@mca/ai-toolkit/core';
import type { SessionTurn } from './session.models';

export interface EvalBundleCase {
  readonly caseId: string;
  readonly input: EvalCaseInput;
  readonly expectations: readonly EvalExpectation[];
  readonly tags: readonly string[];
  readonly role: EvalCaseRole;
  readonly effectiveClusterId: string;
}

export interface EvalBundleAgent {
  readonly agentId: string;
  readonly version: number;
  readonly fingerprint: string;
  readonly model: string;
  readonly actualModel: string;
  readonly modelSubstituted: boolean;
}

export interface EvalBundleStep {
  readonly spanId: string;
  readonly seq: number;
  readonly kind: EvalBundleStepKind;
  readonly tool: string;
  readonly args: JsonObject | null;
  readonly result: JsonValue;
  readonly thinking: string;
  readonly error: string | null;
  readonly latencyMs: number;
  readonly tokens: number;
  readonly truncated: boolean;
  readonly parentSpanId: string | null;
}

export interface EvalBundleModelCall {
  readonly spanId: string;
  readonly model: string;
  readonly promptTokens: number;
  readonly completionTokens: number;
  readonly latencyMs: number;
  readonly promptRef: string;
}

export interface EvalBundleOutput {
  readonly text: string;
  readonly products: readonly EvalProductInfo[];
  readonly citations: readonly JsonObject[];
  readonly artifacts: readonly EvalTrialArtifact[];
}

export interface EvalBundleGrade {
  readonly graderId: string;
  readonly name: string;
  readonly value: number | null;
  readonly passed: boolean | null;
  readonly reasons: readonly string[];
  readonly rationale: string | null;
  readonly judgeRef: string | null;
  readonly errorKind: EvalGraderErrorKind | null;
}

export interface EvalBundleError {
  readonly kind: string;
  readonly message: string;
  readonly spanId: string | null;
}

export interface EvalBundleCost {
  readonly usd: number;
  readonly promptTokens: number;
  readonly completionTokens: number;
  readonly modelCalls: number;
}

export interface EvalBundleTimings {
  readonly startedAt: string;
  readonly endedAt: string;
  readonly seconds: number;
}

export interface EvalTraceBundle {
  readonly format: 'eval.trace_bundle/v1';
  readonly runId: string;
  readonly trialId: string;
  readonly trialIndex: number;
  readonly case: EvalBundleCase;
  readonly agent: EvalBundleAgent;
  readonly steps: readonly EvalBundleStep[];
  readonly modelCalls: readonly EvalBundleModelCall[];
  readonly output: EvalBundleOutput;
  readonly intents: readonly EvalIntentInfo[];
  readonly grades: readonly EvalBundleGrade[];
  readonly errors: readonly EvalBundleError[];
  readonly agentErrorKind: EvalAgentErrorKind | null;
  readonly cost: EvalBundleCost;
  readonly timings: EvalBundleTimings;
  readonly turns: readonly SessionTurn[];
  readonly redacted: boolean;
}

export interface EvalBundleManifest {
  readonly format: 'eval.bundle_manifest/v1';
  readonly run: EvalRunInfo;
  readonly datasetVersionFingerprint: string;
  readonly judgeVersions: Readonly<Record<string, string>>;
  readonly graders: readonly JsonObject[];
  readonly exportedAt: string;
}
```

### 2.16 Agent versions (`user_agents/models/api.py`, TS `agent.models.ts`)

```python
# Added to src/adk_agentic_toolkit/user_agents/models/api.py (existing imports already cover datetime, Literal, Field).


class AgentVersionInfo(ApiModel):
    """One saved definition of an agent: v1..n published, v0 the draft (D-146)."""

    version_id: str
    agent_id: str
    version: int
    status: Literal["published", "draft"]
    name: str
    description: str
    icon: str
    extends: str
    instructions: str
    tool_groups: list[str]
    skills: list[str]
    sources: list[str]
    model: str
    #: The template's version when this version was saved ("" when unknown: backfilled rows).
    template_version: str
    fingerprint: str
    note: str
    #: The version this one was made from (restore, wand apply); None otherwise.
    parent_version: int | None
    #: The wand proposal that produced it (D-213); None otherwise.
    proposal_id: str | None
    created_by: str
    created_at: datetime


class AgentVersionsResponse(ApiModel):
    #: Published versions, newest first.
    versions: list[AgentVersionInfo]
    current_version: int
    #: The draft (version 0), if any.
    draft: AgentVersionInfo | None
```

`AgentInfo` gains, after `template_gone`: `current_version: int = 0` (serialised `currentVersion`). `__all__` gains
`"AgentVersionInfo"` and `"AgentVersionsResponse"`. The draft body is the existing `AgentPatch`.

```ts
// appended to agent.models.ts

/** One saved definition of an agent (`/v1/agents/{id}/versions`): v1..n published, v0 the draft. */
export interface AgentVersionInfo {
  readonly versionId: string;
  readonly agentId: string;
  readonly version: number;
  readonly status: 'published' | 'draft';
  readonly name: string;
  readonly description: string;
  readonly icon: string;
  readonly extends: string;
  readonly instructions: string;
  readonly toolGroups: readonly string[];
  readonly skills: readonly string[];
  readonly sources: readonly string[];
  readonly model: string;
  readonly templateVersion: string;
  readonly fingerprint: string;
  readonly note: string;
  readonly parentVersion: number | null;
  readonly proposalId: string | null;
  readonly createdBy: string;
  readonly createdAt: string;
}

export interface AgentVersionsResponse {
  readonly versions: readonly AgentVersionInfo[];
  readonly currentVersion: number;
  readonly draft: AgentVersionInfo | null;
}
```

The existing `UserAgent` interface gains `readonly currentVersion: number;` after `templateGone` (it is not paired by
name with `AgentInfo`, but the field must exist for the agent page).

---

## 3. Cross-field validation rules

Each rule is enforced in `EvalsService` (not in the pydantic class unless shown there) and fails with the code given.

### 3.1 Datasets and cases

1. `EvalDatasetBody.agent_id`, when set, must be an agent the caller owns → else 404 `user_agents.not_found`.
2. `primary_metric`, when non-empty, must equal the `name` (after defaulting) of one of the dataset's graders → 422
   `evals.primary_metric_unknown`.
3. Every grader spec is validated by `GraderRegistry.validate` → 422 `evals.grader_unknown`,
   `evals.grader_params_invalid` (wrong kind or params), `evals.grader_unavailable` (phase not built),
   `evals.grader_not_attachable` (pairwise, human).
4. Grader names, after defaulting `name = grader_id`, are unique within one list → 422 `evals.grader_name_duplicate`.
5. A `judge_ref` must name a judge version the caller owns → 404 `evals.judge_not_found`.
6. A case's `expectations` holds each `kind` at most once → 422 `evals.expectation_duplicate_kind`.
7. `EvalCaseInput.metadata` must not contain `agent`, `agentVersion` or `evalRun` → 422 `evals.server_key_refused`.
8. `fixture_ids` must name fixtures of the same dataset → 422 `evals.fixture_not_found`.
9. An extraction expectation's `document` and every contract field's `fixture` must name a fixture of the dataset of
   the right kind (`document`, `world_state`) → 422 `evals.fixture_not_found`.
10. A case may not be created or patched with `status = "archived"` through `POST …/cases`; `PATCH` may set it.
11. Setting `status = "active"` needs ≥ 1 expectation → 422 `evals.case_needs_expectation` (D-073); in bulk, such a
    case is listed in `EvalBulkResult.refused` and the others are applied.
12. `EvalCasePatch.quick = true` on a non-active case → 422 `evals.case_not_active`.

### 3.2 Runs

1. The dataset is the caller's → 404 `evals.dataset_not_found`; the agent is the caller's → 404
   `user_agents.not_found`; when the dataset has an `agent_id`, it must equal `EvalRunBody.agent_id` → 422
   `evals.dataset_agent_mismatch`.
2. Version resolution per D-146; `template_gone` agent → 409 `user_agents.template_gone`.
3. `baseline_run_id` must be a settled run of the same dataset owned by the caller → 404 `evals.run_not_found` or 422
   `evals.compare_dataset_mismatch`.
4. `calibrate = true` forces `scope = "quick"`, `trials = 1`, and the first 10 quick cases in position order.
5. Order of the remaining checks: fixtures (D-091) → variants (P3) → empty scope (D-145) → size (D-145) → concurrent
   runs (D-143) → budget estimate (D-140) → daily and monthly budgets (D-140).

### 3.3 Column mapping

1. Exactly one column maps to `utterance`, or none and `default_utterance` is non-empty → else 422
   `evals.import_mapping_invalid` with `{problem: "utterance"}`.
2. At most one column per target, except `metadata`, `field_value` and `ignore`, which may repeat with distinct `key`.
3. `expected` is read according to the dataset's `output_type`: `classification` → `label`; `multi_label` → `labels`
   split on `list_separator`; `numeric` → `value` (parsed with `figure()`); `text` → `reference`; `behaviour` →
   `expect`; `fields` → a JSON object whose keys become `EvalFieldExpectation(path=key, value=…)`. For any other output
   type a column mapped to `expected` is a 422 `evals.import_mapping_invalid` with `{problem: "expected"}`.
4. `document`, `field`, `value`, `page`, `x0`, `y0`, `x1`, `y1` together describe extraction rows: rows sharing a
   `document` become one case with an extraction expectation; boxes are converted with `box_convention` (or the
   detected one).
5. The guess (`EvalImportPreview.guessed`) matches column headers case-insensitively: `utterance|question|prompt|input`
   → utterance; `expected|answer|label|expected_answer` → expected; `rubric` → rubric; `tags` → tags;
   `cluster|document_group` → cluster; `document|file` → document; `field` → field; `value` → value; `page` → page;
   `x0|y0|x1|y1` → themselves; every other column → `metadata` with `key` = the header.
6. JSON files (`format = "json"`) must be one object or an array of objects `{document, fields: [{name, value, page,
   bbox: [x0, y0, x1, y1]}]}` and ignore `columns`; YAML files are legacy `EvalDataset` YAML and ignore the mapping; the
   legacy fields map as: `expected_tools`, `forbidden_tools`, `expected_agent_tools`, `forbidden_agent_tools` →
   trajectory (`include_agent_calls = true`); `expected_response`, `rubric` → text; `expected_plan` → plan;
   `no_plan: true` → plan with `steps = []`, `max_steps = 0`; `expected_outcome.statuses`, `.pauses_on` → trajectory;
   `history`, `replies`, `approve`, `approval_comment`, `metadata` → input; `tags` → tags; every other field
   (`expected_collab_document`, `expected_product`, `expected_draft`) is dropped with problem
   `evals.import_legacy_field_dropped`.

### 3.4 Review and wand

1. A pairwise queue's two runs must share `dataset_id` → 422 `evals.compare_dataset_mismatch`.
2. Only the owner or an assignee may read a queue or decide → 403 `evals.review_not_assignee` (assignee) / 404
   (anyone else).
3. Wand Diagnose needs a settled run with ≥ 1 failed trial → 422 `evals.wand_nothing_to_fix`.
4. Wand Explain needs a compare whose primary outcome is `regressed` or `inconclusive` → 422
   `evals.wand_not_worse`.

---

## 4. Computed fields

| Field | Rule |
|---|---|
| `EvalCaseInfo.effective_cluster_id` | `cluster_id or case_id` (D-078) |
| `EvalCaseInfo.headline` | `status == "active"` and (`source in {manual, import, feedback, session}` or `reviewed_by is not None`) (D-060) |
| `EvalDatasetInfo.role_counts` | counts of active cases by role; all three keys always present |
| `EvalRunInfo.banner` | `summary.banner` when `summary` is set, else None |
| `EvalRunSummaryInfo.banner` | D-041 |
| `EvalTrialInfo.outcome` | `errored` when `agent_error` is set; else `passed` when `passed is True`; else `failed` |
| `EvalTrialInfo.has_bundle` | `bundle_ref is not None` and the trial is younger than `evals.retention_days` |
| `EvalMetricEstimate.status` | `incomplete` if `missing_share > 0.05`; else for judge metrics `uncalibrated` / `use_with_care` per D-054; else `ok` (`not_comparable` is set only inside compare) |
| `EvalScoreInfo.rationale` | `details["samples"][0]["reasoning"]` for judge kinds, else None |
| `EvalFixtureInfo.content_url` | `f"/v1/evals/datasets/{dataset_id}/fixtures/{fixture_id}/content"` |
| `EvalTrialArtifact.url` | `f"/v1/evals/runs/{run_id}/trials/{trial_id}/artifacts/{name}"` when copied |
| `EvalHoldoutLookInfo.looks_used` | count of `eval_holdout_looks` rows for the dataset and its current `holdout_generation` |
| `EvalWandSessionInfo.look_budget` | `evals.wand.look_budget` |
| `EvalReviewQueueInfo.mine` | items with `decided_by == caller` |

---

## 5. Endpoint table

Every route takes `ident: CallerIdent` (a signed-in caller; 401 without one). Handlers only call the service
(`check_routes.py`). Path parameters are snake_case in Python (`dataset_id`) and their values are the ids. Query
parameters are camelCase (`agentId`). "Paged" means the route takes `page: Paging` (`?limit=&cursor=`) and writes
`X-Next-Cursor` / `X-Total-Count` with `paged(response, page)`; the body stays the response model.

Auth column:

- **S** — any signed-in caller.
- **O** — the resource (and every resource the path names) belongs to the caller; otherwise 404 with the resource's
  `*_not_found` code (never 403, so ids do not leak).
- **OA** — the agent named in the path or body belongs to the caller (else 404 `user_agents.not_found`).
- **R** — the review queue's owner or one of its assignees (D-116, §3.4).

Router files: `evals/api/routes.py` (rows 1–27), `evals/api/run_routes.py` (rows 28–51), `evals/api/ops_routes.py`
(rows 52–70), `evals/api/wand_routes.py` (rows 71–89); agent versions in `user_agents/api/routes.py` (rows 90–95). Each
evals router module exposes `build_<name>_router(*, evals: EvalsService | None) -> APIRouter | None` returning None
when `evals` is None. In every router a literal segment is declared before a parameter segment at the same position
(`/runs/estimate` before `/runs/{run_id}`, `/versions/draft` before `/versions/{version}`).

Client column: `E.` = `EvalsApiClient`, `R.` = `EvalRunsApiClient`, `W.` = `EvalWandApiClient` (D-037). Every client
method returns an `Observable` of the response model (`Observable<void>` for 204); paged lists return
`Observable<Page<T>>` built with the existing `readPage` helper, and their method name ends in `Page$`.

### 5.1 Datasets, cases, imports, fixtures, generation, graders, judges (`routes.py`)

| # | Method | Path | Request | Response (status) | operation_id | Auth | Phase | Client |
|---|---|---|---|---|---|---|---|---|
| 1 | GET | `/v1/evals/datasets?agentId=&q=` (paged) | query | `EvalDatasetsResponse` 200 | `evals.datasets.list` | S (own datasets only) | P1 | `E.datasetsPage$(ask, page)` |
| 2 | POST | `/v1/evals/datasets` | `EvalDatasetBody` | `EvalDatasetInfo` 201 | `evals.datasets.create` | OA (when `agentId`) | P1 | `E.createDataset$(body)` |
| 3 | GET | `/v1/evals/datasets/{dataset_id}` | — | `EvalDatasetInfo` 200 | `evals.datasets.get` | O | P1 | `E.dataset$(datasetId)` |
| 4 | PATCH | `/v1/evals/datasets/{dataset_id}` | `EvalDatasetPatch` | `EvalDatasetInfo` 200 | `evals.datasets.update` | O | P1 | `E.updateDataset$(datasetId, patch)` |
| 5 | DELETE | `/v1/evals/datasets/{dataset_id}` | — | 204 | `evals.datasets.delete` | O | P1 | `E.deleteDataset$(datasetId)` |
| 6 | GET | `/v1/evals/datasets/{dataset_id}/versions` | — | `EvalDatasetVersionsResponse` 200 | `evals.datasets.versions` | O | P1 | `E.versions$(datasetId)` |
| 7 | PUT | `/v1/evals/datasets/{dataset_id}/versions/{version}/tag` | `EvalVersionTagBody` | `EvalDatasetVersionInfo` 200 | `evals.datasets.tag` | O | P2 | `E.tagVersion$(datasetId, version, body)` |
| 8 | GET | `/v1/evals/datasets/{dataset_id}/versions/{version}/cases?role=&quick=&tag=` (paged) | query | `EvalCasesResponse` 200 | `evals.datasets.version_cases` | O | P2 | `E.versionCasesPage$(datasetId, version, ask, page)` |
| 9 | GET | `/v1/evals/datasets/{dataset_id}/cases?status=&quick=&role=&tag=&source=&q=` (paged) | query | `EvalCasesResponse` 200 | `evals.cases.list` | O | P1 | `E.casesPage$(datasetId, ask, page)` |
| 10 | POST | `/v1/evals/datasets/{dataset_id}/cases` | `EvalCasesBody` | `EvalCasesResponse` 201 | `evals.cases.add` | O | P1 | `E.addCases$(datasetId, body)` |
| 11 | POST | `/v1/evals/datasets/{dataset_id}/cases/bulk` | `EvalCasesBulkBody` | `EvalBulkResult` 200 | `evals.cases.bulk` | O | P2 | `E.bulkCases$(datasetId, body)` |
| 12 | PATCH | `/v1/evals/datasets/{dataset_id}/cases/{case_id}` | `EvalCasePatch` | `EvalCaseInfo` 200 | `evals.cases.update` | O | P1 | `E.updateCase$(datasetId, caseId, patch)` |
| 13 | DELETE | `/v1/evals/datasets/{dataset_id}/cases/{case_id}` | — | 204 | `evals.cases.delete` | O | P1 | `E.deleteCase$(datasetId, caseId)` |
| 14 | POST | `/v1/evals/datasets/{dataset_id}/quick` | `EvalQuickBody` | `EvalDatasetInfo` 200 | `evals.datasets.quick` | O | P2 | `E.resampleQuick$(datasetId, body)` |
| 15 | POST | `/v1/evals/imports/preview` | multipart (§2.4) | `EvalImportPreview` 200 | `evals.imports.preview` | S (and O on `datasetId` when given) | P1 | `E.previewImport$(file, opts)` |
| 16 | POST | `/v1/evals/datasets/{dataset_id}/imports` | multipart (§2.4) | `EvalImportResult` 201 | `evals.imports.commit` | O | P1 | `E.importCases$(datasetId, file, mapping)` |
| 17 | POST | `/v1/evals/datasets/{dataset_id}/from-feedback` | `EvalFromFeedbackBody` | `EvalImportResult` 201 | `evals.cases.from_feedback` | O (dataset must have `agentId`) | P2 | `E.fromFeedback$(datasetId, body)` |
| 18 | POST | `/v1/evals/datasets/{dataset_id}/from-sessions` | `EvalFromSessionsBody` | `EvalImportResult` 201 | `evals.cases.from_sessions` | O (each session must be the caller's) | P2 | `E.fromSessions$(datasetId, body)` |
| 19 | GET | `/v1/evals/datasets/{dataset_id}/fixtures` | — | `EvalFixturesResponse` 200 | `evals.fixtures.list` | O | P2 | `E.fixtures$(datasetId)` |
| 20 | POST | `/v1/evals/datasets/{dataset_id}/fixtures` | multipart (§2.3) | `EvalFixtureInfo` 201 | `evals.fixtures.add` | O | P2 | `E.addFixture$(datasetId, file, kind, name, preparsed)` |
| 21 | DELETE | `/v1/evals/datasets/{dataset_id}/fixtures/{fixture_id}` | — | 204 | `evals.fixtures.delete` | O | P2 | `E.deleteFixture$(datasetId, fixtureId)` |
| 22 | GET | `/v1/evals/datasets/{dataset_id}/fixtures/{fixture_id}/content` | — | bytes 200 (`media_type` of the fixture) | `evals.fixtures.content` | O | P2 | `E.fixtureBlob$(datasetId, fixtureId)` |
| 23 | POST | `/v1/evals/datasets/{dataset_id}/capture` | `EvalCaptureBody` | `EvalJobAccepted` 202 | `evals.fixtures.capture` | O | P2 | `E.capture$(datasetId, body)` |
| 24 | POST | `/v1/evals/datasets/{dataset_id}/suggest` | — | `EvalGraderSuggestions` 200 | `evals.graders.suggest` | O | P1 | `E.suggest$(datasetId)` |
| 25 | POST | `/v1/evals/datasets/{dataset_id}/augment` | `EvalAugmentBody` | `EvalJobAccepted` 202 | `evals.datasets.augment` | O | P3 | `E.augment$(datasetId, body)` |
| 26 | POST | `/v1/evals/datasets/{dataset_id}/synth` | `EvalSynthBody` | `EvalJobAccepted` 202 | `evals.datasets.synth` | O | P3 | `E.synth$(datasetId, body)` |
| 27 | POST | `/v1/evals/datasets/{dataset_id}/holdout/refresh` | `EvalHoldoutRefreshBody` | `EvalDatasetInfo` 200 | `evals.datasets.refresh_holdout` | O | P3 | `E.refreshHoldout$(datasetId, body)` |

### 5.2 Graders, judges, runs, trials, compare, insights (`run_routes.py`)

| # | Method | Path | Request | Response (status) | operation_id | Auth | Phase | Client |
|---|---|---|---|---|---|---|---|---|
| 28 | GET | `/v1/evals/graders` | — | `EvalGraderCatalog` 200 | `evals.graders.catalog` | S | P1 | `E.graders$()` |
| 29 | GET | `/v1/evals/judges` | — | `EvalJudgesResponse` 200 | `evals.judges.list` | S (own judges) | P2 | `E.judges$()` |
| 30 | POST | `/v1/evals/judges` | `EvalJudgeBody` | `EvalJudgeInfo` 201 | `evals.judges.create` | S | P2 | `E.createJudge$(body)` |
| 31 | GET | `/v1/evals/judges/{judge_id}` | — | `EvalJudgeInfo` 200 | `evals.judges.get` | O | P2 | `E.judge$(judgeId)` |
| 32 | PATCH | `/v1/evals/judges/{judge_id}` | `EvalJudgePatch` | `EvalJudgeInfo` 200 | `evals.judges.update` | O | P2 | `E.updateJudge$(judgeId, patch)` |
| 33 | DELETE | `/v1/evals/judges/{judge_id}` | — | 204 | `evals.judges.delete` | O | P2 | `E.deleteJudge$(judgeId)` |
| 34 | POST | `/v1/evals/judges/{judge_id}/align` | `EvalAlignBody` | `EvalJobAccepted` 202 | `evals.judges.align` | O (judge and every run) | P2 | `E.align$(judgeId, body)` |
| 35 | POST | `/v1/evals/runs/estimate` | `EvalRunBody` | `EvalCostEstimate` 200 | `evals.runs.estimate` | O + OA | P1 | `R.estimate$(body)` |
| 36 | POST | `/v1/evals/runs` | `EvalRunBody` | `EvalRunInfo` 202 | `evals.runs.start` | O + OA | P1 | `R.startRun$(body)` |
| 37 | GET | `/v1/evals/runs?agentId=&datasetId=&status=&purpose=` (paged) | query | `EvalRunsResponse` 200 | `evals.runs.list` | S (own runs) | P1 | `R.runsPage$(ask, page)` |
| 38 | GET | `/v1/evals/runs/{run_id}` | — | `EvalRunInfo` 200 | `evals.runs.get` | O | P1 | `R.run$(runId)` |
| 39 | POST | `/v1/evals/runs/{run_id}/cancel` | — | `EvalRunInfo` 202 | `evals.runs.cancel` | O | P1 | `R.cancelRun$(runId)` |
| 40 | GET | `/v1/evals/runs/{run_id}/log` | — | `EvalRunLogResponse` 200 | `evals.runs.log` | O | P2 | `R.runLog$(runId)` |
| 41 | GET | `/v1/evals/runs/{run_id}/bundle.jsonl` | — | `application/x-ndjson` 200 (D-197) | `evals.runs.export` | O | P2 | `R.exportBundle$(runId)` (Blob) |
| 42 | GET | `/v1/evals/runs/{run_id}/events` | — | `text/event-stream` (§7.2) | `evals.runs.events` | O | P1 | none (the UI uses `/v1/events`) |
| 43 | GET | `/v1/evals/runs/{run_id}/trials?outcome=&grader=&passed=&tag=&cluster=&caseId=` (paged) | query | `EvalTrialsResponse` 200 | `evals.trials.list` | O (403 `evals.holdout_sealed` on a sealed `wand_confirm` run) | P1 | `R.trialsPage$(runId, ask, page)` |
| 44 | GET | `/v1/evals/runs/{run_id}/trials/{trial_id}` | — | `EvalTrialInfo` 200 | `evals.trials.get` | O (same seal) | P1 | `R.trial$(runId, trialId)` |
| 45 | GET | `/v1/evals/runs/{run_id}/trials/{trial_id}/turns` | — | `EvalTrialTurns` 200; 410 `evals.bundle_expired` | `evals.trials.turns` | O (same seal) | P1 | `R.trialTurns$(runId, trialId)` |
| 46 | GET | `/v1/evals/runs/{run_id}/trials/{trial_id}/bundle` | — | `EvalTraceBundle` 200; 410 `evals.bundle_expired` | `evals.trials.bundle` | O (same seal) | P1 | `R.bundle$(runId, trialId)` |
| 47 | GET | `/v1/evals/runs/{run_id}/trials/{trial_id}/artifacts/{name}` | — | bytes 200 | `evals.trials.artifact` | O (same seal) | P2 | `R.artifactBlob$(runId, trialId, name)` |
| 48 | POST | `/v1/evals/runs/{run_id}/trials/{trial_id}/rating` | `EvalHumanRatingBody` | `EvalScoreInfo` 201 | `evals.trials.rate` | O | P2 | `R.rate$(runId, trialId, body)` |
| 49 | GET | `/v1/evals/compare?a=&b=&metric=&margin=` | query (`a`, `b` required run ids; `metric` default `pass_rate`; `margin` optional float) | `EvalCompareResponse` 200 | `evals.runs.compare` | O (both runs) | P1 | `R.compare$(a, b, opts)` |
| 50 | POST | `/v1/evals/compare/pairwise` | `EvalPairwiseBody` | `EvalJobAccepted` 202 | `evals.runs.pairwise` | O (both runs) | P2 | `R.pairwise$(body)` |
| 51 | GET | `/v1/evals/runs/{run_id}/insights` | — | `EvalInsightsResponse` 200 | `evals.insights.get` | O | P3 | `R.insights$(runId)` |

### 5.3 Insights start, monitors, alerts, review queues (`ops_routes.py`)

| # | Method | Path | Request | Response (status) | operation_id | Auth | Phase | Client |
|---|---|---|---|---|---|---|---|---|
| 52 | POST | `/v1/evals/runs/{run_id}/insights` | — | `EvalJobAccepted` 202 | `evals.insights.start` | O | P3 | `R.startInsights$(runId)` |
| 53 | GET | `/v1/evals/monitors?agentId=` | query | `EvalMonitorsResponse` 200 | `evals.monitors.list` | S (own) | P3 | `R.monitors$(agentId)` |
| 54 | POST | `/v1/evals/monitors` | `EvalMonitorBody` | `EvalMonitorInfo` 201 | `evals.monitors.create` | O + OA | P3 | `R.createMonitor$(body)` |
| 55 | GET | `/v1/evals/monitors/{monitor_id}` | — | `EvalMonitorInfo` 200 | `evals.monitors.get` | O | P3 | `R.monitor$(monitorId)` |
| 56 | PATCH | `/v1/evals/monitors/{monitor_id}` | `EvalMonitorPatch` | `EvalMonitorInfo` 200 | `evals.monitors.update` | O | P3 | `R.updateMonitor$(monitorId, patch)` |
| 57 | DELETE | `/v1/evals/monitors/{monitor_id}` | — | 204 | `evals.monitors.delete` | O | P3 | `R.deleteMonitor$(monitorId)` |
| 58 | GET | `/v1/evals/monitors/{monitor_id}/series?grader=&days=` | query (`grader` default `pass_rate`; `days` one of 7, 30, 90, default 30) | `EvalMonitorSeries` 200 | `evals.monitors.series` | O | P3 | `R.series$(monitorId, grader, days)` |
| 59 | GET | `/v1/evals/monitors/{monitor_id}/alerts` | — | `EvalAlertsResponse` 200 | `evals.monitors.alerts` | O | P3 | `R.alerts$(monitorId)` |
| 60 | PATCH | `/v1/evals/alerts/{alert_id}` | `EvalAlertPatch` | `EvalAlertInfo` 200 | `evals.alerts.update` | O | P3 | `R.updateAlert$(alertId, patch)` |
| 61 | GET | `/v1/evals/review-queues` | — | `EvalReviewQueuesResponse` 200 | `evals.review.list` | S (owned or assigned) | P3 | `W.queues$()` |
| 62 | POST | `/v1/evals/review-queues` | `EvalReviewQueueBody` | `EvalReviewQueueInfo` 201 | `evals.review.create` | O (runs) | P3 | `W.createQueue$(body)` |
| 63 | GET | `/v1/evals/review-queues/{queue_id}` | — | `EvalReviewQueueInfo` 200 | `evals.review.get` | R | P3 | `W.queue$(queueId)` |
| 64 | DELETE | `/v1/evals/review-queues/{queue_id}` | — | 204 | `evals.review.delete` | O | P3 | `W.deleteQueue$(queueId)` |
| 65 | POST | `/v1/evals/review-queues/{queue_id}/next` | — | `EvalReviewItemInfo` 200; 204 when nothing is left | `evals.review.next` | R | P3 | `W.nextItem$(queueId)` (`EvalReviewItemInfo \| null`) |
| 66 | POST | `/v1/evals/review-queues/{queue_id}/items/{item_id}/decision` | `EvalReviewDecision` | `EvalReviewItemInfo` 200 | `evals.review.decide` | R | P3 | `W.decide$(queueId, itemId, body)` |

Rows 53–60 are mounted only when `evals.monitors_enabled` (D-009); rows 61–66 only when `evals.review_enabled`.
Rows 67–70 are reserved numbers and not used.

### 5.4 Magic wand (`wand_routes.py`)

| # | Method | Path | Request | Response (status) | operation_id | Auth | Phase | Client |
|---|---|---|---|---|---|---|---|---|
| 71 | POST | `/v1/evals/wand/diagnose` | `EvalDiagnoseBody` | `EvalJobAccepted` 202 (`refId` = new wand id) | `evals.wand.diagnose` | O (run) | P2 | `W.diagnose$(body)` |
| 72 | POST | `/v1/evals/wand/explain` | `EvalExplainBody` | `EvalJobAccepted` 202 (`refId` = new wand id) | `evals.wand.explain` | O (both runs) | P2 | `W.explain$(body)` |
| 73 | GET | `/v1/evals/wand/sessions?agentId=` | query | `EvalWandSessionsResponse` 200 | `evals.wand.sessions` | S (own) | P2 | `W.sessions$(agentId)` |
| 74 | GET | `/v1/evals/wand/sessions/{wand_id}` | — | `EvalWandSessionInfo` 200 | `evals.wand.session` | O | P2 | `W.session$(wandId)` |
| 75 | GET | `/v1/evals/wand/proposals/{proposal_id}` | — | `EvalProposalInfo` 200 | `evals.wand.proposal` | O | P2 | `W.proposal$(proposalId)` |
| 76 | POST | `/v1/evals/wand/proposals/{proposal_id}/try` | — | `EvalProposalInfo` 202 | `evals.wand.try` | O | P2 | `W.tryProposal$(proposalId)` |
| 77 | POST | `/v1/evals/wand/proposals/{proposal_id}/reject` | `EvalRejectBody` | `EvalProposalInfo` 200 | `evals.wand.reject` | O | P2 | `W.reject$(proposalId, body)` |
| 78 | POST | `/v1/evals/wand/sessions/{wand_id}/propose` | `EvalProposeBody` | `EvalJobAccepted` 202 | `evals.wand.propose` | O | P3 | `W.propose$(wandId, body)` |
| 79 | POST | `/v1/evals/wand/gaps` | `EvalGapsBody` | `EvalJobAccepted` 202 | `evals.wand.gaps` | O (dataset) | P3 | `W.findGaps$(body)` |
| 80 | POST | `/v1/evals/wand/align` | `EvalWandAlignBody` | `EvalJobAccepted` 202 | `evals.wand.align` | O (judge) | P3 | `W.alignJudge$(body)` |
| 81 | POST | `/v1/evals/wand/structural` | `EvalStructuralBody` | `EvalJobAccepted` 202 | `evals.wand.structural` | O + OA | P3 | `W.structural$(body)` |
| 82 | POST | `/v1/evals/wand/proposals/{proposal_id}/confirm` | `EvalConfirmBody` | `EvalHoldoutLookInfo` 202 | `evals.wand.confirm` | O | P3 | `W.confirm$(proposalId, body)` |
| 83 | POST | `/v1/evals/wand/proposals/{proposal_id}/apply` | `EvalApplyBody` | `EvalProposalInfo` 200 | `evals.wand.apply` | O | P3 | `W.apply$(proposalId, body)` |
| 84 | POST | `/v1/evals/wand/proposals/{proposal_id}/unseal` | — | `EvalCompareResponse` 200 | `evals.wand.unseal` | O | P3 | `W.unseal$(proposalId)` |
| 85 | GET | `/v1/evals/wand/looks?datasetId=` | query (`datasetId` required) | `EvalHoldoutLooksResponse` 200 | `evals.wand.looks` | O (dataset) | P3 | `W.looks$(datasetId)` |

Rows 86–89 are reserved numbers and not used.

### 5.5 Agent versions (`user_agents/api/routes.py`)

| # | Method | Path | Request | Response (status) | operation_id | Auth | Phase | Client |
|---|---|---|---|---|---|---|---|---|
| 90 | GET | `/v1/agents/{agent_id}/versions` | — | `AgentVersionsResponse` 200 | `agents.versions.list` | OA | P1 | `E.agentVersions$(agentId)` |
| 91 | PUT | `/v1/agents/{agent_id}/versions/draft` | `AgentPatch` | `AgentVersionInfo` 200 | `agents.versions.draft` | OA | P1 | `E.saveDraft$(agentId, patch)` |
| 92 | DELETE | `/v1/agents/{agent_id}/versions/draft` | — | 204 | `agents.versions.discard_draft` | OA | P2 | `E.discardDraft$(agentId)` |
| 93 | POST | `/v1/agents/{agent_id}/versions/draft/publish` | — | `AgentInfo` 200 (new `currentVersion`) | `agents.versions.publish` | OA | P2 | `E.publishDraft$(agentId)` |
| 94 | GET | `/v1/agents/{agent_id}/versions/{version}` | — | `AgentVersionInfo` 200 | `agents.versions.get` | OA | P1 | `E.agentVersion$(agentId, version)` |
| 95 | POST | `/v1/agents/{agent_id}/versions/{version}/restore` | — | `AgentInfo` 200 | `agents.versions.restore` | OA | P1 | `E.restoreVersion$(agentId, version)` |

Rows 91–93 are declared before rows 94–95 (D-030 note on literal segments). Publish turns the draft's fields into a
normal `update()` (version `current_version + 1`, `parent_version` = the current version) and deletes the draft row.

Counting: 89 evals routes are numbered 1–89 of which 81 are used (67–70 and 86–89 reserved), plus 6 agent-version
routes: **87 endpoints**.

### 5.6 Status codes common to every route

| Status | When |
|---|---|
| 401 | no identity |
| 404 | resource missing or not the caller's (code `evals.*_not_found` or `user_agents.not_found`); route not mounted (no code) |
| 409 | state conflicts (§6) |
| 410 | trial or bundle past retention (`evals.trial_expired`, `evals.bundle_expired`) |
| 413 | import too large |
| 415 | unknown import or fixture format |
| 422 | pydantic validation (FastAPI's default body, no `code`), or a service rule (§6) |

---

## 6. Error codes

Raised as `reader_error(<Class>, key, **fields)`; the class sets the status through
`agent_bootstrap/api/errors.py`: `NotFoundError` 404, `ConflictError` 409, `GoneError` 410, `PayloadTooLargeError`
413, `UnsupportedMediaTypeError` 415, `UnprocessableError` 422, `AuthorizationError` 403. Messages use the repo's
ICU-style placeholders (`{name}`, `{count, plural, one {…} other {…}}`). The `evals.*` keys live in
`evals/messages.en.yaml` / `messages.fr.yaml`; the `user_agents.*` keys marked NEW are added to
`user_agents/messages.{en,fr}.yaml`.

| Key | HTTP | Class | EN | FR |
|---|---|---|---|---|
| `evals.dataset_not_found` | 404 | NotFoundError | `No dataset {dataset_id!r}` | `Aucun jeu d'exemples « {dataset_id} »` |
| `evals.case_not_found` | 404 | NotFoundError | `No example {case_id!r} in this dataset` | `Aucun exemple « {case_id} » dans ce jeu` |
| `evals.version_not_found` | 404 | NotFoundError | `This dataset has no version {version}` | `Ce jeu d'exemples n'a pas de version {version}` |
| `evals.fixture_not_found` | 404 | NotFoundError | `No file {fixture!r} in this dataset` | `Aucun fichier « {fixture} » dans ce jeu` |
| `evals.run_not_found` | 404 | NotFoundError | `No evaluation run {run_id!r}` | `Aucune évaluation « {run_id} »` |
| `evals.trial_not_found` | 404 | NotFoundError | `No answer {trial_id!r} in this run` | `Aucune réponse « {trial_id} » dans cette évaluation` |
| `evals.judge_not_found` | 404 | NotFoundError | `No grader {judge_id!r}` | `Aucun correcteur « {judge_id} »` |
| `evals.monitor_not_found` | 404 | NotFoundError | `No monitor {monitor_id!r}` | `Aucun suivi « {monitor_id} »` |
| `evals.alert_not_found` | 404 | NotFoundError | `No alert {alert_id!r}` | `Aucune alerte « {alert_id} »` |
| `evals.queue_not_found` | 404 | NotFoundError | `No review queue {queue_id!r}` | `Aucune file de relecture « {queue_id} »` |
| `evals.item_not_found` | 404 | NotFoundError | `No item {item_id!r} in this queue` | `Aucun élément « {item_id} » dans cette file` |
| `evals.wand_session_not_found` | 404 | NotFoundError | `No improvement session {wand_id!r}` | `Aucune session d'amélioration « {wand_id} »` |
| `evals.proposal_not_found` | 404 | NotFoundError | `No proposal {proposal_id!r}` | `Aucune proposition « {proposal_id} »` |
| `evals.artifact_not_found` | 404 | NotFoundError | `No file {name!r} for this answer` | `Aucun fichier « {name} » pour cette réponse` |
| `user_agents.version_not_found` (NEW) | 404 | NotFoundError | `Agent {agent_id!r} has no version {version}` | `L'agent « {agent_id} » n'a pas de version {version}` |
| `user_agents.draft_not_found` (NEW) | 404 | NotFoundError | `Agent {agent_id!r} has no draft` | `L'agent « {agent_id} » n'a pas de brouillon` |
| `evals.holdout_sealed` | 403 | AuthorizationError | `These answers are part of the sealed final exam` | `Ces réponses font partie de l'examen final scellé` |
| `evals.review_not_assignee` | 403 | AuthorizationError | `You are not a reviewer of this queue` | `Vous n'êtes pas relecteur de cette file` |
| `evals.dataset_full` | 409 | ConflictError | `This dataset already has {max} examples` | `Ce jeu contient déjà {max} exemples` |
| `evals.too_many_runs` | 409 | ConflictError | `You already have {count} evaluations running; wait for one to finish` | `Vous avez déjà {count} évaluations en cours ; attendez qu'une se termine` |
| `evals.daily_budget_exceeded` | 409 | ConflictError | `This run would pass your daily evaluation budget of ${budget}` | `Cette évaluation dépasserait votre budget quotidien de {budget} $` |
| `evals.monthly_budget_exceeded` | 409 | ConflictError | `This run would pass the monthly evaluation budget of ${budget}` | `Cette évaluation dépasserait le budget mensuel de {budget} $` |
| `evals.run_not_settled` | 409 | ConflictError | `This evaluation is still running` | `Cette évaluation est encore en cours` |
| `evals.run_settled` | 409 | ConflictError | `This evaluation has already finished` | `Cette évaluation est déjà terminée` |
| `evals.item_reserved` | 409 | ConflictError | `Someone else is reviewing this item` | `Quelqu'un d'autre relit cet élément` |
| `evals.capture_done` | 409 | ConflictError | `This dataset version was already captured` | `Cette version du jeu a déjà été capturée` |
| `evals.wand_state_invalid` | 409 | ConflictError | `This proposal is {status}: that action is not possible now` | `Cette proposition est « {status} » : cette action n'est pas possible maintenant` |
| `evals.wand_budget_exhausted` | 409 | ConflictError | `This improvement session has used its budget of ${budget}` | `Cette session d'amélioration a épuisé son budget de {budget} $` |
| `evals.wand_look_budget_exhausted` | 409 | ConflictError | `The final exam has been used {count} times; refresh it before confirming again` | `L'examen final a été utilisé {count} fois ; renouvelez-le avant de confirmer à nouveau` |
| `evals.wand_confirm_limit` | 409 | ConflictError | `Two proposals were already confirmed in this session` | `Deux propositions ont déjà été confirmées dans cette session` |
| `evals.wand_not_confirmed` | 409 | ConflictError | `Confirm this proposal on the final exam before applying it` | `Confirmez cette proposition sur l'examen final avant de l'appliquer` |
| `evals.wand_safety_gate` | 409 | ConflictError | `This change breaks a safety or zero-tolerance check: {graders}` | `Ce changement fait échouer une vérification de sécurité ou à tolérance zéro : {graders}` |
| `user_agents.template_gone` (existing) | 409 | ConflictError | (existing) | (existing) |
| `evals.trial_expired` | 410 | GoneError | `This answer is older than {days} days and was deleted` | `Cette réponse date de plus de {days} jours et a été supprimée` |
| `evals.bundle_expired` | 410 | GoneError | `The trace of this answer is older than {days} days and was deleted` | `La trace de cette réponse date de plus de {days} jours et a été supprimée` |
| `evals.import_too_large` | 413 | PayloadTooLargeError | `This file has {rows} rows; import at most {max} at a time` | `Ce fichier compte {rows} lignes ; importez-en au plus {max} à la fois` |
| `evals.fixture_too_large` | 413 | PayloadTooLargeError | `This file is larger than {max_mb} MB` | `Ce fichier dépasse {max_mb} Mo` |
| `evals.import_format_unknown` | 415 | UnsupportedMediaTypeError | `Use a CSV, Excel, JSONL, YAML or JSON file` | `Utilisez un fichier CSV, Excel, JSONL, YAML ou JSON` |
| `evals.fixture_kind_mismatch` | 415 | UnsupportedMediaTypeError | `A {kind} file cannot be a {media_type} file` | `Un fichier {kind} ne peut pas être de type {media_type}` |
| `evals.import_empty` | 422 | UnprocessableError | `This file has no rows` | `Ce fichier ne contient aucune ligne` |
| `evals.import_mapping_invalid` | 422 | UnprocessableError | `Column mapping: {problem}` | `Correspondance des colonnes : {problem}` |
| `evals.import_cell_invalid` | 422 | UnprocessableError | `Row {row}, column {column}: {problem}` | `Ligne {row}, colonne {column} : {problem}` |
| `evals.import_legacy_field_dropped` | 422 (problem only, never raised) | — | `{field} is not imported` | `{field} n'est pas importé` |
| `evals.expectation_duplicate_kind` | 422 | UnprocessableError | `An example can expect one {kind} result only` | `Un exemple ne peut attendre qu'un seul résultat {kind}` |
| `evals.case_needs_expectation` | 422 | UnprocessableError | `Say what a good answer is before using this example` | `Indiquez ce qu'est une bonne réponse avant d'utiliser cet exemple` |
| `evals.case_not_active` | 422 | UnprocessableError | `Only examples in use can join the quick check` | `Seuls les exemples utilisés peuvent faire partie de la vérification rapide` |
| `evals.server_key_refused` | 422 | UnprocessableError | `metadata: {key} is set by the server` | `metadata : {key} est fixé par le serveur` |
| `evals.primary_metric_unknown` | 422 | UnprocessableError | `primary_metric: no check is named {name!r}` | `primary_metric : aucune vérification ne s'appelle « {name} »` |
| `evals.grader_unknown` | 422 | UnprocessableError | `graders: {grader_id} is not a known check` | `graders : {grader_id} n'est pas une vérification connue` |
| `evals.grader_params_invalid` | 422 | UnprocessableError | `graders: {grader_id}: {problem}` | `graders : {grader_id} : {problem}` |
| `evals.grader_unavailable` | 422 | UnprocessableError | `graders: {grader_id} is not available yet` | `graders : {grader_id} n'est pas encore disponible` |
| `evals.grader_not_attachable` | 422 | UnprocessableError | `graders: {grader_id} cannot be attached to a dataset` | `graders : {grader_id} ne peut pas être associé à un jeu d'exemples` |
| `evals.grader_name_duplicate` | 422 | UnprocessableError | `graders: two checks are named {name!r}` | `graders : deux vérifications s'appellent « {name} »` |
| `evals.judge_template_invalid` | 422 | UnprocessableError | `template: unknown variable {{{name}}}; use inputs, outputs, expectations or trace` | `template : variable inconnue {{{name}}} ; utilisez inputs, outputs, expectations ou trace` |
| `evals.align_too_few_labels` | 422 | UnprocessableError | `Rate at least {min} answers first ({count} so far)` | `Notez d'abord au moins {min} réponses ({count} pour l'instant)` |
| `evals.dataset_agent_mismatch` | 422 | UnprocessableError | `This dataset belongs to another agent` | `Ce jeu d'exemples appartient à un autre agent` |
| `evals.dataset_empty` | 422 | UnprocessableError | `No example matches this run` | `Aucun exemple ne correspond à cette évaluation` |
| `evals.run_too_large` | 422 | UnprocessableError | `{count} answers is more than the {max} a run may ask` | `{count} réponses dépassent les {max} qu'une évaluation peut demander` |
| `evals.budget_too_small` | 422 | UnprocessableError | `This run should cost about ${estimate}, more than its budget of ${budget}` | `Cette évaluation devrait coûter environ {estimate} $, plus que son budget de {budget} $` |
| `evals.fixtures_unsupported` | 422 | UnprocessableError | `Datasets with files cannot be run yet` | `Les jeux d'exemples avec fichiers ne peuvent pas encore être évalués` |
| `evals.variants_unavailable` | 422 | UnprocessableError | `Robustness variants are not available yet` | `Les variantes de robustesse ne sont pas encore disponibles` |
| `evals.compare_dataset_mismatch` | 422 | UnprocessableError | `These two runs used different datasets` | `Ces deux évaluations utilisent des jeux d'exemples différents` |
| `evals.compare_same_run` | 422 | UnprocessableError | `Pick two different runs` | `Choisissez deux évaluations différentes` |
| `evals.capture_requires_consent` | 422 | UnprocessableError | `Capturing reads your live system: confirm you agree` | `La capture lit votre système réel : confirmez votre accord` |
| `evals.capture_tool_not_read` | 422 | UnprocessableError | `Capture only runs read-only tools; these would write: {tools}` | `La capture n'utilise que des outils en lecture ; ceux-ci écriraient : {tools}` |
| `evals.review_other_run_required` | 422 | UnprocessableError | `A side-by-side queue needs a second run` | `Une file côte à côte nécessite une seconde évaluation` |
| `evals.review_decision_invalid` | 422 | UnprocessableError | `Give a rating for a single answer, a pick for two answers` | `Donnez une note pour une réponse, un choix pour deux réponses` |
| `evals.alert_state_invalid` | 422 | UnprocessableError | `An alert can only be muted or cleared` | `Une alerte peut seulement être mise en sourdine ou levée` |
| `evals.wand_nothing_to_fix` | 422 | UnprocessableError | `This run has no failed answers` | `Cette évaluation n'a aucune réponse en échec` |
| `evals.wand_not_worse` | 422 | UnprocessableError | `The new version is not worse` | `La nouvelle version n'est pas moins bonne` |
| `evals.wand_too_few_labels` | 422 | UnprocessableError | `Rate at least {min} answers before aligning the grader ({count} so far)` | `Notez au moins {min} réponses avant d'aligner le correcteur ({count} pour l'instant)` |
| `evals.wand_spot_check_required` | 422 | UnprocessableError | `Check the sample answers before applying` | `Vérifiez les réponses d'exemple avant d'appliquer` |

Counting: **71 error keys** (69 `evals.*`, 2 new `user_agents.*`), plus the reused `user_agents.not_found` and
`user_agents.template_gone`.

---

## 7. App events and the SSE route

### 7.1 App-event keys (D-028)

| Key (constant in `common/events.py`) | Payload model | Published by | When |
|---|---|---|---|
| `eval_progress` (`EVAL_PROGRESS`) | `EvalProgressEvent` | prepare, shard handlers | prepare done (type `progress`), after trials (throttled 500 ms), budget at 80% (type `budget_warning`, not throttled) |
| `eval_run_settled` (`EVAL_RUN_SETTLED`) | `EvalRunSettledEvent` | finalize, cancel of a run with no claimed event, dead-letter handler | once per run |
| `eval_alert` (`EVAL_ALERT`) | `EvalAlertEvent` | monitor comparison after a monitor run settles | when an alert fires |
| `evals_changed` (`EVALS_CHANGED`) | `EvalChangedEvent` | insights, align, synth, augment, capture, pairwise and wand jobs | when the job finishes (success or failure) |

Each is published on the owner's user stream as `AppEvent(event_type=<key>, data=<payload>.model_dump(mode="json",
by_alias=True))` through the app's bus (never the sandbox's, D-171). Front: `AppEventPayloadMap` in
`src/models/app-events.ts` gains `eval_progress: EvalProgressEvent; eval_run_settled: EvalRunSettledEvent;
eval_alert: EvalAlertEvent; evals_changed: EvalChangedEvent;`.

### 7.2 SSE route (row 42)

`GET /v1/evals/runs/{run_id}/events` mirrors `app_events/api/routes.py` (`EventSourceResponse`). Frames:

1. `event: snapshot`, `data:` the `EvalRunInfo` JSON (camelCase), immediately.
2. Then every `eval_progress` and `eval_run_settled` app event of the owner whose `data.runId == run_id`, as
   `event: eval_progress` / `event: eval_run_settled` with the payload JSON as `data:`.
3. The stream closes right after the `eval_run_settled` frame; when the run is already settled at connect time, it
   sends the snapshot, then one `eval_run_settled` frame built from the run row, then closes.

---

## 8. Run-log codes (`evals.log.<code>`)

Messages live in `evals/messages.en.yaml` / `.fr.yaml` under the keys below; `params` hold exactly the named fields.

| Code | Level | Params | EN | FR |
|---|---|---|---|---|
| `run_queued` | info | `cases`, `trials`, `version` | `Queued: {cases, plural, one {# example} other {# examples}} × {trials, plural, one {# try} other {# tries}} on version {version}` | `En file : {cases, plural, one {# exemple} other {# exemples}} × {trials, plural, one {# essai} other {# essais}} sur la version {version}` |
| `run_prepared` | info | `version`, `fingerprint`, `shards` | `Started on v{version} (fingerprint {fingerprint}) · {shards, plural, one {# batch} other {# batches}}` | `Démarrée sur v{version} (empreinte {fingerprint}) · {shards, plural, one {# lot} other {# lots}}` |
| `shard_started` | info | `shard`, `shards` | `Batch {shard} of {shards} started` | `Lot {shard} sur {shards} démarré` |
| `shard_finished` | info | `shard`, `shards`, `done` | `Batch {shard} of {shards} finished ({done, plural, one {# answer} other {# answers}})` | `Lot {shard} sur {shards} terminé ({done, plural, one {# réponse} other {# réponses}})` |
| `shard_retried` | warning | `shard`, `attempt` | `Batch {shard} retried after a server restart (attempt {attempt})` | `Lot {shard} relancé après un redémarrage du serveur (tentative {attempt})` |
| `trial_errored` | warning | `case`, `trial`, `kind` | `Example {case}, try {trial} did not finish ({kind}); counted as a failure` | `Exemple {case}, essai {trial} non terminé ({kind}) ; compté comme un échec` |
| `grader_failed` | warning | `grader`, `count` | `Check {grader} could not grade {count, plural, one {# answer} other {# answers}} (excluded, not counted as failures)` | `La vérification {grader} n'a pas pu noter {count, plural, one {# réponse} other {# réponses}} (exclues, non comptées comme échecs)` |
| `judge_unavailable` | warning | `count` | `Judge unavailable for {count, plural, one {# answer} other {# answers}} (excluded, not counted as failures)` | `Correcteur indisponible pour {count, plural, one {# réponse} other {# réponses}} (exclues, non comptées comme échecs)` |
| `fixture_missing` | warning | `tool`, `case` | `No recorded data for {tool} on example {case}: the agent got an error` | `Aucune donnée enregistrée pour {tool} sur l'exemple {case} : l'agent a reçu une erreur` |
| `sandbox_blocked` | info | `tool`, `case` | `Blocked {tool} on example {case}: recorded as an intent, not executed` | `{tool} bloqué sur l'exemple {case} : enregistré comme intention, non exécuté` |
| `model_substituted` | warning | `case`, `trial`, `model`, `actual` | `Example {case}, try {trial} was answered by {actual} instead of {model}; excluded from comparisons` | `Exemple {case}, essai {trial} traité par {actual} au lieu de {model} ; exclu des comparaisons` |
| `budget_warning` | warning | `share`, `spent`, `budget` | `Budget {share}% used (${spent} of ${budget})` | `Budget utilisé à {share} % ({spent} $ sur {budget} $)` |
| `budget_exceeded` | warning | `spent`, `budget` | `Budget reached (${spent} of ${budget}): no new answers started; results are partial` | `Budget atteint ({spent} $ sur {budget} $) : aucune nouvelle réponse lancée ; résultats partiels` |
| `cancel_requested` | info | `user` | `Cancel requested by {user}` | `Annulation demandée par {user}` |
| `run_paused` | warning | — | `Evaluations are paused by an administrator; waiting` | `Les évaluations sont suspendues par un administrateur ; en attente` |
| `run_cancelled` | info | `done`, `total` | `Cancelled after {done} of {total} answers` | `Annulée après {done} réponses sur {total}` |
| `run_failed` | error | `reason` | `Failed: {reason}` | `Échec : {reason}` |
| `run_finalized` | info | `passed`, `total` | `Finished: {passed} of {total} answers passed` | `Terminée : {passed} réponses réussies sur {total}` |
| `insights_ready` | info | `count` | `{count, plural, one {# group} other {# groups}} of failures found` | `{count, plural, one {# groupe} other {# groupes}} d'échecs trouvés` |
| `template_drift` | warning | `version` | `The agent's template changed since v{version} was saved; results may differ from that version` | `Le modèle de l'agent a changé depuis l'enregistrement de v{version} ; les résultats peuvent différer de cette version` |

Repeated warnings of one kind within one shard (`grader_failed`, `judge_unavailable`, `fixture_missing`,
`sandbox_blocked`) are written once per shard with the shard's count, not once per trial.

---

## 9. Verification steps on the existing code

Each step names the exact command and the fallback to apply when the result differs from the expectation.

| # | Fact to confirm | Command (repo root) | Expected | Fallback |
|---|---|---|---|---|
| V-1 | `ApiModel` import path and config | `grep -n "class ApiModel" -A6 src/adk_agentic_toolkit/common/models.py` | `alias_generator=to_camel, populate_by_name=True` | none needed (confirmed while writing this file) |
| V-2 | `check_model_pairs.py` reads only `models/api.py` | `grep -n 'rglob' scripts/check_model_pairs.py` | `SRC.rglob("models/api.py")` | apply D-024 exactly |
| V-3 | `models/api/` package passes the layout gate | `.venv/bin/python scripts/check_layout.py` after creating the package | exit 0 | if it reports the `api` folder inside `models`, rename the package to `evals/models/wire/`, keep every module name, and change D-024's glob to `models/wire/[!_]*.py` |
| V-4 | Discriminated unions with `from __future__ import annotations` | `.venv/bin/python -c "from adk_agentic_toolkit.evals.models.api import EvalCaseInfo; print(EvalCaseInfo.model_json_schema()['title'])"` | prints `EvalCaseInfo` | add `EvalCaseInfo.model_rebuild()` (and the same for every class using `EvalExpectation`) at the end of `evals/models/api/__init__.py` |
| V-5 | `to_camel` of digit-bearing names | `.venv/bin/python -c "from pydantic.alias_generators import to_camel as c; print(c('ci90_low'), c('pass_pow_3'), c('latency_p50'), c('x0'))"` | `ci90Low passPow3 latencyP50 x0` | rename the Python field so its `to_camel` equals the TS name listed in §2 |
| V-6 | Paging helpers | `grep -n "Paging\|def paged" src/adk_agentic_toolkit/infrastructure/web/paging.py` | `Paging`, `paged` exist | none needed (confirmed) |
| V-7 | `reader_error` signature | `grep -n "def reader_error" src/adk_agentic_toolkit/messages/sentences.py` | `reader_error(kind, key, /, *, details=None, **fields)` | none needed (confirmed) |
| V-8 | Error classes map to statuses | `grep -n "Error, 4" src/adk_agentic_toolkit/agent_bootstrap/api/errors.py` | 404/409/410/413/415/422/403 rows | none needed (confirmed) |
| V-9 | Front `SessionTurn` export | `grep -n "export interface SessionTurn " examples/frontend/libs/ai-toolkit/backend/src/models/session.models.ts` | found | none needed (confirmed) |
| V-10 | `visuals` validator names | `grep -n "def validate_option\|def coerce_figures\|def figure" -r src/adk_agentic_toolkit/visuals` | all three exist | if `figure` is missing, parse numbers with `coerce_figures({"v": text})["v"]` |
| V-11 | Page sizes of a PDF fixture | `.venv/bin/python -c "import pdfplumber"` | imports | if it fails, read page sizes with `pypdf.PdfReader(f).pages[i].mediabox` (`pypdf` import check: `.venv/bin/python -c "import pypdf"`); if both fail, store `pages = []` and refuse box preview with problem `evals.import_cell_invalid` `{problem: "page size unknown"}` |
| V-12 | Pydantic field names `type`, `id`, `format` are accepted | `.venv/bin/python -W error -c "from adk_agentic_toolkit.evals.models.api import EvalProgressEvent, EvalChangedEvent, EvalTraceBundle"` | no warning | rename to `event_type`, `ref_id`, `bundle_format` on both sides |
