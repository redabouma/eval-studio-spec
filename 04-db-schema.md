# 04 — Database schema and migration `0003_evals_schema`

Every table Eval Studio adds or changes, as the exact SQLModel classes the code declares, then the Alembic migration
that builds exactly those tables, then the tests that prove it. Rules `D-nnn` are in `00-decisions.md`; wire models
are in `03-data-contract.md`.

Contents: §0 conventions · §1 table summary · §2 `user_agents` changes · §3 eval tables (SQLModel code) · §4 migration
code · §5 tests · §6 verification steps.

---

## 0. Conventions (taken from the repo)

- No foreign keys anywhere; ids are indexed plain columns; cascades are done by services (D-093).
- Ids are `String(64)` (values are 32-hex `uuid4().hex` or derived ids, D-031; agent ids are 36-char uuid strings).
  User ids (`owner`, `created_by`, `rated_by`…) are `String(256)` like `user_agents.owner`.
- A short `str` with `Field(max_length=n)` maps to `AutoString(n)` = `VARCHAR(n)`; the migration writes
  `sa.String(n)`. Long text is `sa_column=Column(Text, nullable=…)` / `sa.Text()`.
- JSON columns are `sa_column=Column(JSON, nullable=…)` (`from sqlalchemy import JSON`, as `user_agents` does) and
  `sa.JSON()` in the migration.
- Timestamps are `UtcDateTime` (`adk_agentic_toolkit.infrastructure.db`). `created_at` uses `created_at_column()`
  (NOT NULL, `server_default=func.now()`), `updated_at` uses `updated_at_column()` (same, plus `onupdate=utc_now`);
  the migration writes `sa.Column("created_at", UtcDateTime(), server_default=sa.func.now(), nullable=False)`.
- `int` → `sa.Integer()`, `float` → `sa.Float()`, `bool` → `sa.Boolean()`; a Python `T | None` field is nullable,
  every other field is NOT NULL.
- Server defaults are declared only where the migration needs them for existing rows (`user_agents.current_version`)
  and on timestamps; JSON list columns also carry `server_default="[]"` and JSON object columns `server_default="{}"`
  as the repo's `user_agents.sources` does. The migration test compares types, not server defaults
  (`compare_type=True` only), but the migration still writes the same server defaults.
- Index and constraint names are declared bare (`ix_eval_runs_owner`) and the migration wraps every table, index and
  constraint name in `t(...)` (`naming.table_name`), so `db_table_prefix` applies.
- Each module starts with the repo's header for table modules:

  ```python
  from __future__ import annotations

  # SQLModel types ``__tablename__`` as a ``declared_attr``; assigning the plain table name is the documented usage.
  # pyright: reportAssignmentType=false
  ```

- `eval_trials` is the only new table with a `session_id` column; it carries
  `{"info": {OUTLIVES_SESSION: "a trial's record outlives the sandbox session it ran in"}}` so a session erase never
  deletes it (C R8). No other new table has a `session_id` column; the wand table's key is named `wand_id` for that
  reason.

---

## 1. Table summary

| # | Table | SQLModel class | Module | PK | Unique | Indexes | Erasure |
|---|---|---|---|---|---|---|---|
| 0 | `user_agents` (ALTER) | `UserAgentRow` | `user_agents/models/db.py` | `agent_id` | — | `ix_user_agents_owner` (existing) | — |
| 1 | `user_agent_versions` | `UserAgentVersionRow` | `user_agents/models/db.py` | `version_id` | `uq_user_agent_versions_agent_version (agent_id, version)` | `ix_user_agent_versions_agent (agent_id, created_at)` | no `session_id` |
| 2 | `eval_datasets` | `EvalDatasetRow` | `evals/models/db/datasets.py` | `dataset_id` | — | `ix_eval_datasets_owner (owner, agent_id)` | — |
| 3 | `eval_dataset_versions` | `EvalDatasetVersionRow` | `evals/models/db/datasets.py` | `(dataset_id, version)` | — | — | — |
| 4 | `eval_cases` | `EvalCaseRow` | `evals/models/db/datasets.py` | `case_id` | — | `ix_eval_cases_dataset (dataset_id, position)`, `ix_eval_cases_status (dataset_id, status)` | — |
| 5 | `eval_fixtures` | `EvalFixtureRow` | `evals/models/db/datasets.py` | `fixture_id` | `uq_eval_fixtures_name (dataset_id, name)` | `ix_eval_fixtures_dataset (dataset_id)` | — |
| 6 | `eval_judges` | `EvalJudgeRow` | `evals/models/db/judges.py` | `judge_id` | — | `ix_eval_judges_owner (owner)` | — |
| 7 | `eval_judge_versions` | `EvalJudgeVersionRow` | `evals/models/db/judges.py` | `(judge_id, version)` | — | — | — |
| 8 | `eval_runs` | `EvalRunRow` | `evals/models/db/runs.py` | `run_id` | — | `ix_eval_runs_owner (owner, created_at)`, `ix_eval_runs_agent (agent_id, agent_version)`, `ix_eval_runs_dataset (dataset_id)`, `ix_eval_runs_status (status)` | — |
| 9 | `eval_trials` | `EvalTrialRow` | `evals/models/db/runs.py` | `trial_id` | `uq_eval_trials_key (run_id, case_id, trial_index)` | `ix_eval_trials_run (run_id)`, `ix_eval_trials_ended (ended_at)` | `OUTLIVES_SESSION` |
| 10 | `eval_scores` | `EvalScoreRow` | `evals/models/db/runs.py` | `score_id` | — | `ix_eval_scores_trial (trial_id)`, `ix_eval_scores_run_grader (run_id, grader_id)`, `ix_eval_scores_judge (judge_ref)` | — |
| 11 | `eval_run_events` | `EvalRunEventRow` | `evals/models/db/runs.py` | `(run_id, seq)` | — | `ix_eval_run_events_at (at)` | — |
| 12 | `eval_insights` | `EvalInsightRow` | `evals/models/db/ops.py` | `insight_id` | — | `ix_eval_insights_run (run_id)` | — |
| 13 | `eval_monitors` | `EvalMonitorRow` | `evals/models/db/ops.py` | `monitor_id` | — | `ix_eval_monitors_due (enabled, next_at)`, `ix_eval_monitors_owner (owner, agent_id)` | — |
| 14 | `eval_alerts` | `EvalAlertRow` | `evals/models/db/ops.py` | `alert_id` | — | `ix_eval_alerts_monitor (monitor_id, fired_at)` | — |
| 15 | `eval_review_queues` | `EvalReviewQueueRow` | `evals/models/db/ops.py` | `queue_id` | — | `ix_eval_review_queues_owner (owner)` | — |
| 16 | `eval_review_items` | `EvalReviewItemRow` | `evals/models/db/ops.py` | `item_id` | — | `ix_eval_review_items_queue (queue_id, position)` | — |
| 17 | `eval_wand_sessions` | `EvalWandSessionRow` | `evals/models/db/wand.py` | `wand_id` | — | `ix_eval_wand_sessions_owner (owner, agent_id)` | — |
| 18 | `eval_proposals` | `EvalProposalRow` | `evals/models/db/wand.py` | `proposal_id` | — | `ix_eval_proposals_wand (wand_id, created_at)` | — |
| 19 | `eval_holdout_looks` | `EvalHoldoutLookRow` | `evals/models/db/wand.py` | `look_id` | — | `ix_eval_holdout_looks_dataset (dataset_id, holdout_generation)` | — |

19 new tables and 1 altered table. Registration: `agent_bootstrap/database/tables.py` adds
`from adk_agentic_toolkit import evals` to its imports and `*evals.TABLES` to its tuple (C §2.8), where
`evals/__init__.py` re-exports `TABLES` from `evals/models/db/__init__.py`. The `user_agents.TABLES` tuple gains
`table_of(UserAgentVersionRow)`.

Phase of first use (all tables are created by migration 0003 in P1, D-003): rows 1–11 P1; 5 (fixtures), 15–16 only in
P2/P3 code; 12–14 P3; 17–19 P2 (diagnose/explain) and P3.

---

## 2. `user_agents` changes (`src/adk_agentic_toolkit/user_agents/models/db.py`)

The whole file after the change:

```python
"""The ``user_agents`` rows: the agents readers made, and every saved version of each."""

from __future__ import annotations

from datetime import datetime

from sqlalchemy import JSON, Column, Index, Table, Text, UniqueConstraint
from sqlmodel import Field, SQLModel

from adk_agentic_toolkit.common.json import JsonObject
from adk_agentic_toolkit.infrastructure.db import created_at_column, table_of, updated_at_column, utc_now


class UserAgentRow(SQLModel, table=True):
    """One agent: whose it is, what it is called, the template it lays over and what it adds to it."""

    __tablename__ = "user_agents"  # type: ignore[assignment]
    __table_args__ = (Index("ix_user_agents_owner", "owner"),)

    agent_id: str = Field(max_length=64, primary_key=True)
    owner: str = Field(max_length=256)
    name: str = Field(max_length=256)
    description: str = Field(default="", sa_column=Column(Text, nullable=False))
    icon: str = Field(default="", max_length=64)
    extends: str = Field(max_length=64)
    instructions: str = Field(default="", sa_column=Column(Text, nullable=False))
    tool_groups: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False, server_default="[]"))
    skills: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False))
    sources: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False, server_default="[]"))
    model: str = Field(default="", max_length=128)
    #: The published version the agent runs; 0 before its first version (D-146).
    current_version: int = Field(default=0, sa_column_kwargs={"server_default": "0"})
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())
    updated_at: datetime = Field(default_factory=utc_now, sa_column=updated_at_column())


class UserAgentVersionRow(SQLModel, table=True):
    """One saved definition of an agent: v1..n published, v0 its single draft."""

    __tablename__ = "user_agent_versions"  # type: ignore[assignment]
    __table_args__ = (
        UniqueConstraint("agent_id", "version", name="uq_user_agent_versions_agent_version"),
        Index("ix_user_agent_versions_agent", "agent_id", "created_at"),
    )

    version_id: str = Field(max_length=64, primary_key=True)
    agent_id: str = Field(max_length=64)
    version: int
    #: "published" | "draft".
    status: str = Field(default="published", max_length=16)
    #: ``versions.snapshot_of(agent)``: name, description, icon, extends, instructions, tool_groups, skills,
    #: sources, model, template_version.
    snapshot: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False))
    template_version: str = Field(default="", max_length=64, sa_column_kwargs={"server_default": ""})
    #: sha256 of canonical_json(snapshot), 64 hex (D-032).
    fingerprint: str = Field(max_length=64)
    note: str = Field(default="", sa_column=Column(Text, nullable=False, server_default=""))
    parent_version: int | None = Field(default=None)
    proposal_id: str | None = Field(default=None, max_length=64)
    created_by: str = Field(max_length=256)
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())


#: The module's tables, for the composition root's registry and migrations.
TABLES: tuple[Table, ...] = (table_of(UserAgentRow), table_of(UserAgentVersionRow))

__all__ = ["TABLES", "UserAgentRow", "UserAgentVersionRow"]
```

Draft rule (D-146): the draft is the row with `version = 0`, `status = "draft"`; `put_draft` updates it in place
(same `version_id`) or inserts it; the unique constraint guarantees one draft per agent.

---

## 3. Eval tables (`src/adk_agentic_toolkit/evals/models/db/`)

### 3.1 `evals/models/db/__init__.py`

```python
"""The evals tables, in creation order (the migration creates them in this order and drops them in reverse)."""

from __future__ import annotations

from sqlalchemy import Table

from adk_agentic_toolkit.evals.models.db.datasets import EvalCaseRow, EvalDatasetRow, EvalDatasetVersionRow, EvalFixtureRow
from adk_agentic_toolkit.evals.models.db.judges import EvalJudgeRow, EvalJudgeVersionRow
from adk_agentic_toolkit.evals.models.db.ops import (
    EvalAlertRow,
    EvalInsightRow,
    EvalMonitorRow,
    EvalReviewItemRow,
    EvalReviewQueueRow,
)
from adk_agentic_toolkit.evals.models.db.runs import EvalRunEventRow, EvalRunRow, EvalScoreRow, EvalTrialRow
from adk_agentic_toolkit.evals.models.db.wand import EvalHoldoutLookRow, EvalProposalRow, EvalWandSessionRow
from adk_agentic_toolkit.infrastructure.db import table_of

TABLES: tuple[Table, ...] = tuple(
    table_of(model)
    for model in (
        EvalDatasetRow, EvalDatasetVersionRow, EvalCaseRow, EvalFixtureRow,
        EvalJudgeRow, EvalJudgeVersionRow,
        EvalRunRow, EvalTrialRow, EvalScoreRow, EvalRunEventRow,
        EvalInsightRow, EvalMonitorRow, EvalAlertRow, EvalReviewQueueRow, EvalReviewItemRow,
        EvalWandSessionRow, EvalProposalRow, EvalHoldoutLookRow,
    )
)

__all__ = [
    "TABLES", "EvalAlertRow", "EvalCaseRow", "EvalDatasetRow", "EvalDatasetVersionRow", "EvalFixtureRow",
    "EvalHoldoutLookRow", "EvalInsightRow", "EvalJudgeRow", "EvalJudgeVersionRow", "EvalMonitorRow",
    "EvalProposalRow", "EvalReviewItemRow", "EvalReviewQueueRow", "EvalRunEventRow", "EvalRunRow", "EvalScoreRow",
    "EvalTrialRow", "EvalWandSessionRow",
]
```

### 3.2 `evals/models/db/datasets.py`

```python
"""Datasets, their immutable versions, their cases and their fixtures."""

from __future__ import annotations

# SQLModel types ``__tablename__`` as a ``declared_attr``; assigning the plain table name is the documented usage.
# pyright: reportAssignmentType=false
from datetime import datetime

from sqlalchemy import JSON, Column, Index, Text, UniqueConstraint
from sqlmodel import Field, SQLModel

from adk_agentic_toolkit.common.json import JsonObject
from adk_agentic_toolkit.infrastructure.db import created_at_column, updated_at_column, utc_now


class EvalDatasetRow(SQLModel, table=True):
    """A dataset: its owner, the agent it is tied to, its checks and its quick-sample settings."""

    __tablename__ = "eval_datasets"
    __table_args__ = (Index("ix_eval_datasets_owner", "owner", "agent_id"),)

    dataset_id: str = Field(max_length=64, primary_key=True)
    owner: str = Field(max_length=256)
    agent_id: str | None = Field(default=None, max_length=64)
    name: str = Field(max_length=256)
    description: str = Field(default="", sa_column=Column(Text, nullable=False))
    #: An EvalOutputType.
    output_type: str = Field(max_length=32)
    #: list of EvalGraderSpec dumps (snake_case).
    graders: list[JsonObject] = Field(default_factory=list, sa_column=Column(JSON, nullable=False, server_default="[]"))
    tags: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False, server_default="[]"))
    primary_metric: str = Field(default="", max_length=256)
    margin: float | None = Field(default=None)
    pass_bar: float = Field(default=0.8)
    quick_size: int = Field(default=50)
    quick_seed: int = Field(default=0)
    cassette_fallback: bool = Field(default=False)
    latest_version: int = Field(default=0)
    #: Fingerprint of the working case set.
    fingerprint: str = Field(default="", max_length=64)
    holdout_generation: int = Field(default=0)
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())
    updated_at: datetime = Field(default_factory=utc_now, sa_column=updated_at_column())


class EvalDatasetVersionRow(SQLModel, table=True):
    """An immutable snapshot of a dataset's cases and checks (D-079): what a run reads."""

    __tablename__ = "eval_dataset_versions"

    dataset_id: str = Field(max_length=64, primary_key=True)
    version: int = Field(primary_key=True)
    fingerprint: str = Field(max_length=64)
    #: "" when untagged; unique per dataset by service rule (D-080).
    tag: str = Field(default="", max_length=64)
    #: list of EvalCaseSnapshot dumps (snake_case), active and candidate cases.
    cases: list[JsonObject] = Field(default_factory=list, sa_column=Column(JSON, nullable=False))
    graders: list[JsonObject] = Field(default_factory=list, sa_column=Column(JSON, nullable=False))
    case_count: int = Field(default=0)
    parent: int | None = Field(default=None)
    note: str = Field(default="", sa_column=Column(Text, nullable=False))
    created_by: str = Field(max_length=256)
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())


class EvalCaseRow(SQLModel, table=True):
    """One case of a dataset's working set."""

    __tablename__ = "eval_cases"
    __table_args__ = (
        Index("ix_eval_cases_dataset", "dataset_id", "position"),
        Index("ix_eval_cases_status", "dataset_id", "status"),
    )

    case_id: str = Field(max_length=64, primary_key=True)
    dataset_id: str = Field(max_length=64)
    position: int
    #: EvalCaseInput dump (snake_case).
    input: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False))
    #: list of EvalExpectation dumps (snake_case, with "kind").
    expectations: list[JsonObject] = Field(default_factory=list, sa_column=Column(JSON, nullable=False, server_default="[]"))
    tags: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False, server_default="[]"))
    fixture_ids: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False, server_default="[]"))
    #: "active" | "candidate" | "archived".
    status: str = Field(default="active", max_length=16)
    #: An EvalCaseSource.
    source: str = Field(default="manual", max_length=16)
    source_ref: str = Field(default="", max_length=256)
    reviewed_by: str | None = Field(default=None, max_length=256)
    #: "" = the case is its own cluster (A5.4).
    cluster_id: str = Field(default="", max_length=256)
    #: "train" | "dev" | "holdout" (A5.12).
    role: str = Field(default="train", max_length=8)
    quick: bool = Field(default=False)
    generator_model: str = Field(default="", max_length=128)
    #: EvalVariantLink dump, or None.
    variant_of: JsonObject | None = Field(default=None, sa_column=Column(JSON, nullable=True))
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())
    updated_at: datetime = Field(default_factory=utc_now, sa_column=updated_at_column())


class EvalFixtureRow(SQLModel, table=True):
    """A document, world state, cassette or client-answers file a dataset's cases replay (D-089)."""

    __tablename__ = "eval_fixtures"
    __table_args__ = (
        UniqueConstraint("dataset_id", "name", name="uq_eval_fixtures_name"),
        Index("ix_eval_fixtures_dataset", "dataset_id"),
    )

    fixture_id: str = Field(max_length=64, primary_key=True)
    dataset_id: str = Field(max_length=64)
    #: An EvalFixtureKind.
    kind: str = Field(max_length=16)
    name: str = Field(max_length=256)
    media_type: str = Field(max_length=128)
    size_bytes: int
    #: Artifact-storage key "evals/fixtures/{dataset_id}/{fixture_id}/{filename}"; "" for inline JSON kinds.
    storage_key: str = Field(default="", max_length=512)
    #: Inline JSON content for world_state, cassette and client_answers; None for documents.
    content: JsonObject | None = Field(default=None, sa_column=Column(JSON, nullable=True))
    preparsed: bool = Field(default=False)
    captured: bool = Field(default=False)
    #: list of EvalPageSize dumps.
    pages: list[JsonObject] = Field(default_factory=list, sa_column=Column(JSON, nullable=False, server_default="[]"))
    sha256: str = Field(max_length=64)
    created_by: str = Field(max_length=256)
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())
```

### 3.3 `evals/models/db/judges.py`

```python
"""The owner's judges and their immutable versions (D-108)."""

from __future__ import annotations

# SQLModel types ``__tablename__`` as a ``declared_attr``; assigning the plain table name is the documented usage.
# pyright: reportAssignmentType=false
from datetime import datetime

from sqlalchemy import JSON, Column, Index
from sqlmodel import Field, SQLModel

from adk_agentic_toolkit.common.json import JsonObject
from adk_agentic_toolkit.infrastructure.db import created_at_column, updated_at_column, utc_now


class EvalJudgeRow(SQLModel, table=True):
    __tablename__ = "eval_judges"
    __table_args__ = (Index("ix_eval_judges_owner", "owner"),)

    judge_id: str = Field(max_length=64, primary_key=True)
    owner: str = Field(max_length=256)
    name: str = Field(max_length=256)
    current_version: int = Field(default=1)
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())
    updated_at: datetime = Field(default_factory=utc_now, sa_column=updated_at_column())


class EvalJudgeVersionRow(SQLModel, table=True):
    __tablename__ = "eval_judge_versions"

    judge_id: str = Field(max_length=64, primary_key=True)
    version: int = Field(primary_key=True)
    #: EvalJudgeSpec dump.
    spec: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False))
    fingerprint: str = Field(max_length=64)
    kappa: float | None = Field(default=None)
    #: An EvalJudgeCalibration (D-054).
    calibration: str = Field(default="uncalibrated", max_length=16)
    #: EvalJudgeAlignment dump, or None.
    alignment: JsonObject | None = Field(default=None, sa_column=Column(JSON, nullable=True))
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())
```

### 3.4 `evals/models/db/runs.py`

```python
"""Runs, their trials, the scores of each trial, and the run log."""

from __future__ import annotations

# SQLModel types ``__tablename__`` as a ``declared_attr``; assigning the plain table name is the documented usage.
# pyright: reportAssignmentType=false
from datetime import datetime

from sqlalchemy import JSON, Column, Index, Text, UniqueConstraint
from sqlmodel import Field, SQLModel

from adk_agentic_toolkit.common.json import JsonObject
from adk_agentic_toolkit.infrastructure.db import OUTLIVES_SESSION, UtcDateTime, created_at_column, utc_now


class EvalRunRow(SQLModel, table=True):
    """One run: agent version × dataset version, frozen spec, counters updated atomically (D-136)."""

    __tablename__ = "eval_runs"
    __table_args__ = (
        Index("ix_eval_runs_owner", "owner", "created_at"),
        Index("ix_eval_runs_agent", "agent_id", "agent_version"),
        Index("ix_eval_runs_dataset", "dataset_id"),
        Index("ix_eval_runs_status", "status"),
    )

    run_id: str = Field(max_length=64, primary_key=True)
    owner: str = Field(max_length=256)
    dataset_id: str = Field(max_length=64)
    dataset_version: int
    #: Nullable for developer mode (LATER, D-261); always set for user-agent runs.
    agent_id: str | None = Field(default=None, max_length=64)
    agent_version: int | None = Field(default=None)
    agent_fingerprint: str = Field(default="", max_length=64)
    #: {"kind": "user_agent", "agent_id": …, "version": …} (D-261).
    target: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False))
    #: The frozen RunSpec: graders, judge refs, case keys order seed, budget, margin, tags, scope, trials.
    spec: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False))
    #: "quick" | "full".
    scope: str = Field(max_length=8)
    trials: int
    tags: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False, server_default="[]"))
    #: An EvalRunPurpose (D-151).
    purpose: str = Field(default="normal", max_length=16)
    fingerprint: str = Field(default="", max_length=64)
    #: An EvalRunStatus (D-137).
    status: str = Field(default="queued", max_length=24)
    trials_total: int = Field(default=0)
    trials_done: int = Field(default=0)
    passed: int = Field(default=0)
    failed: int = Field(default=0)
    errored: int = Field(default=0)
    shards_total: int = Field(default=0)
    shards_done: int = Field(default=0)
    spent_usd: float = Field(default=0.0)
    spent_tokens: int = Field(default=0)
    budget_usd: float = Field(default=0.0)
    #: Last run-log sequence number used (D-190): incremented atomically per event.
    events_seq: int = Field(default=0)
    partial: bool = Field(default=False)
    template_drift: bool = Field(default=False)
    #: EvalRunSummaryInfo dump, or None until finalize.
    summary: JsonObject | None = Field(default=None, sa_column=Column(JSON, nullable=True))
    error: str | None = Field(default=None, sa_column=Column(Text, nullable=True))
    baseline_run_id: str | None = Field(default=None, max_length=64)
    monitor_id: str | None = Field(default=None, max_length=64)
    proposal_id: str | None = Field(default=None, max_length=64)
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())
    started_at: datetime | None = Field(default=None, sa_column=Column(UtcDateTime(), nullable=True))
    ended_at: datetime | None = Field(default=None, sa_column=Column(UtcDateTime(), nullable=True))


class EvalTrialRow(SQLModel, table=True):
    """One (case × trial index) of a run. Its sandbox session is disposed; the row outlives it (C R8)."""

    __tablename__ = "eval_trials"
    __table_args__ = (
        UniqueConstraint("run_id", "case_id", "trial_index", name="uq_eval_trials_key"),
        Index("ix_eval_trials_run", "run_id"),
        Index("ix_eval_trials_ended", "ended_at"),
        {"info": {OUTLIVES_SESSION: "a trial's record outlives the sandbox session it ran in"}},
    )

    trial_id: str = Field(max_length=64, primary_key=True)
    run_id: str = Field(max_length=64)
    case_id: str = Field(max_length=64)
    trial_index: int
    #: 0-based shard number the trial was planned in.
    shard: int = Field(default=0)
    session_id: str = Field(max_length=256)
    #: An EvalTrialOutcome.
    outcome: str = Field(max_length=16)
    passed: bool | None = Field(default=None)
    score: float | None = Field(default=None)
    response: str = Field(default="", sa_column=Column(Text, nullable=False))
    #: Brief trace: tool_calls (args cut to 2000 chars), intents (sandbox intents live here), flags, pauses,
    #: products, artifacts, citations.
    trace: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False, server_default="{}"))
    #: TrialCost dump: model, model_calls, prompt_tokens, completion_tokens, seconds, usd, counters.
    cost: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False, server_default="{}"))
    usd: float = Field(default=0.0)
    seconds: float = Field(default=0.0)
    tokens: int = Field(default=0)
    model: str = Field(default="", max_length=128)
    actual_model: str = Field(default="", max_length=128)
    model_substituted: bool = Field(default=False)
    #: An EvalAgentErrorKind, or None.
    agent_error_kind: str | None = Field(default=None, max_length=32)
    error: str | None = Field(default=None, sa_column=Column(Text, nullable=True))
    #: Artifact-storage key "evals/runs/{run_id}/{trial_id}.json.gz", or None (D-194).
    bundle_ref: str | None = Field(default=None, max_length=512)
    insight_cluster_id: str | None = Field(default=None, max_length=64)
    started_at: datetime = Field(sa_column=Column(UtcDateTime(), nullable=False))
    ended_at: datetime = Field(sa_column=Column(UtcDateTime(), nullable=False))


class EvalScoreRow(SQLModel, table=True):
    """One grader's (or one human's, or one pairwise judgement's) verdict on one trial."""

    __tablename__ = "eval_scores"
    __table_args__ = (
        Index("ix_eval_scores_trial", "trial_id"),
        Index("ix_eval_scores_run_grader", "run_id", "grader_id"),
        Index("ix_eval_scores_judge", "judge_ref"),
    )

    score_id: str = Field(max_length=64, primary_key=True)
    trial_id: str = Field(max_length=64)
    run_id: str = Field(max_length=64)
    case_id: str = Field(max_length=64)
    grader_id: str = Field(max_length=64)
    name: str = Field(max_length=256)
    #: An EvalGraderKind.
    kind: str = Field(max_length=16)
    #: "L1" | "L2" | "L3".
    layer: str = Field(max_length=4)
    value: float | None = Field(default=None)
    passed: bool | None = Field(default=None)
    label: str | None = Field(default=None, max_length=256)
    reasons: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False, server_default="[]"))
    details: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False, server_default="{}"))
    #: An EvalGraderErrorKind, or None.
    error_kind: str | None = Field(default=None, max_length=32)
    error: str | None = Field(default=None, sa_column=Column(Text, nullable=True))
    #: "judge_id@version" (80 = 32 + 1 + up to 47 digits).
    judge_ref: str | None = Field(default=None, max_length=80)
    #: The human rater (kind "human"); C's column "by" is renamed (a reserved SQL word).
    rated_by: str | None = Field(default=None, max_length=256)
    comment: str = Field(default="", sa_column=Column(Text, nullable=False))
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())


class EvalRunEventRow(SQLModel, table=True):
    """One line of the run log (E5, D-190): an i18n key and its params, never free text."""

    __tablename__ = "eval_run_events"
    __table_args__ = (Index("ix_eval_run_events_at", "at"),)

    run_id: str = Field(max_length=64, primary_key=True)
    seq: int = Field(primary_key=True)
    at: datetime = Field(default_factory=utc_now, sa_column=Column(UtcDateTime(), nullable=False))
    #: "info" | "warning" | "error".
    level: str = Field(max_length=8)
    #: An EvalRunEventCode.
    code: str = Field(max_length=48)
    #: "evals.log." + code.
    message_key: str = Field(max_length=96)
    params: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False, server_default="{}"))
```

`seq` assignment: `UPDATE eval_runs SET events_seq = events_seq + 1 WHERE run_id = :run_id RETURNING events_seq`,
then insert the event with that value, in one transaction.

### 3.5 `evals/models/db/ops.py`

```python
"""Failure clusters, monitors and their alerts, review queues and their items."""

from __future__ import annotations

# SQLModel types ``__tablename__`` as a ``declared_attr``; assigning the plain table name is the documented usage.
# pyright: reportAssignmentType=false
from datetime import datetime

from sqlalchemy import JSON, Column, Index, Text
from sqlmodel import Field, SQLModel

from adk_agentic_toolkit.common.json import JsonObject
from adk_agentic_toolkit.infrastructure.db import UtcDateTime, created_at_column, updated_at_column, utc_now


class EvalInsightRow(SQLModel, table=True):
    __tablename__ = "eval_insights"
    __table_args__ = (Index("ix_eval_insights_run", "run_id"),)

    insight_id: str = Field(max_length=64, primary_key=True)
    run_id: str = Field(max_length=64)
    #: An EvalInsightState.
    state: str = Field(default="running", max_length=16)
    #: list of EvalInsightCluster dumps.
    clusters: list[JsonObject] = Field(default_factory=list, sa_column=Column(JSON, nullable=False, server_default="[]"))
    other_count: int = Field(default=0)
    other_trial_ids: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False, server_default="[]"))
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())


class EvalMonitorRow(SQLModel, table=True):
    __tablename__ = "eval_monitors"
    __table_args__ = (
        Index("ix_eval_monitors_due", "enabled", "next_at"),
        Index("ix_eval_monitors_owner", "owner", "agent_id"),
    )

    monitor_id: str = Field(max_length=64, primary_key=True)
    owner: str = Field(max_length=256)
    agent_id: str = Field(max_length=64)
    dataset_id: str = Field(max_length=64)
    #: {"graders": [...] | None, "scope": …, "trials": …, "budget_usd": … | None}.
    spec: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False))
    interval_hours: int = Field(default=24)
    alert_drop: float = Field(default=0.05)
    enabled: bool = Field(default=True)
    next_at: datetime = Field(sa_column=Column(UtcDateTime(), nullable=False))
    last_run_id: str | None = Field(default=None, max_length=64)
    #: An EvalAlertState.
    alert_state: str = Field(default="ok", max_length=16)
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())
    updated_at: datetime = Field(default_factory=utc_now, sa_column=updated_at_column())


class EvalAlertRow(SQLModel, table=True):
    __tablename__ = "eval_alerts"
    __table_args__ = (Index("ix_eval_alerts_monitor", "monitor_id", "fired_at"),)

    alert_id: str = Field(max_length=64, primary_key=True)
    monitor_id: str = Field(max_length=64)
    owner: str = Field(max_length=256)
    agent_id: str = Field(max_length=64)
    #: "pass_rate" or a grader name.
    grader_id: str = Field(max_length=256)
    #: Points lost on 0..1 ("drop" is a reserved SQL word).
    decline: float
    #: An EvalAlertState.
    state: str = Field(default="firing", max_length=16)
    run_id: str = Field(max_length=64)
    baseline_run_id: str = Field(max_length=64)
    fired_at: datetime = Field(default_factory=utc_now, sa_column=Column(UtcDateTime(), nullable=False))
    updated_at: datetime = Field(default_factory=utc_now, sa_column=updated_at_column())


class EvalReviewQueueRow(SQLModel, table=True):
    __tablename__ = "eval_review_queues"
    __table_args__ = (Index("ix_eval_review_queues_owner", "owner"),)

    queue_id: str = Field(max_length=64, primary_key=True)
    owner: str = Field(max_length=256)
    name: str = Field(max_length=256)
    run_id: str = Field(max_length=64)
    other_run_id: str | None = Field(default=None, max_length=64)
    #: "single" | "pairwise".
    kind: str = Field(default="single", max_length=16)
    rubric: str = Field(default="", sa_column=Column(Text, nullable=False))
    assignees: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False, server_default="[]"))
    total: int = Field(default=0)
    done: int = Field(default=0)
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())
    updated_at: datetime = Field(default_factory=utc_now, sa_column=updated_at_column())


class EvalReviewItemRow(SQLModel, table=True):
    __tablename__ = "eval_review_items"
    __table_args__ = (Index("ix_eval_review_items_queue", "queue_id", "position"),)

    item_id: str = Field(max_length=64, primary_key=True)
    queue_id: str = Field(max_length=64)
    position: int
    case_id: str = Field(max_length=64)
    trial_id: str = Field(max_length=64)
    other_trial_id: str | None = Field(default=None, max_length=64)
    swapped: bool = Field(default=False)
    reserved_by: str | None = Field(default=None, max_length=256)
    reserved_until: datetime | None = Field(default=None, sa_column=Column(UtcDateTime(), nullable=True))
    decided_by: str | None = Field(default=None, max_length=256)
    #: EvalReviewDecision dump, or None.
    decision: JsonObject | None = Field(default=None, sa_column=Column(JSON, nullable=True))
    decided_at: datetime | None = Field(default=None, sa_column=Column(UtcDateTime(), nullable=True))
```

### 3.6 `evals/models/db/wand.py`

```python
"""Wand sessions, their proposals, and the holdout looks that enforce the look budget (Part F, D-202)."""

from __future__ import annotations

# SQLModel types ``__tablename__`` as a ``declared_attr``; assigning the plain table name is the documented usage.
# pyright: reportAssignmentType=false
from datetime import datetime

from sqlalchemy import JSON, Column, Index, Text
from sqlmodel import Field, SQLModel

from adk_agentic_toolkit.common.json import JsonObject
from adk_agentic_toolkit.infrastructure.db import UtcDateTime, created_at_column, updated_at_column, utc_now


class EvalWandSessionRow(SQLModel, table=True):
    __tablename__ = "eval_wand_sessions"
    __table_args__ = (Index("ix_eval_wand_sessions_owner", "owner", "agent_id"),)

    #: Named wand_id, not session_id, so session erasure never touches it.
    wand_id: str = Field(max_length=64, primary_key=True)
    owner: str = Field(max_length=256)
    agent_id: str = Field(max_length=64)
    dataset_id: str = Field(max_length=64)
    dataset_version: int
    baseline_run_id: str = Field(max_length=64)
    #: An EvalWandState.
    state: str = Field(max_length=16)
    budget_usd: float
    spent_usd: float = Field(default=0.0)
    #: The dataset's holdout generation when the session started.
    holdout_generation: int = Field(default=0)
    rounds: int = Field(default=0)
    #: An EvalStopReason, or None.
    stop_reason: str | None = Field(default=None, max_length=32)
    #: EvalDiagnosis dump, or None.
    diagnosis: JsonObject | None = Field(default=None, sa_column=Column(JSON, nullable=True))
    #: EvalExplanation dump, or None.
    explanation: JsonObject | None = Field(default=None, sa_column=Column(JSON, nullable=True))
    #: Artifact-storage key "evals/wand/{wand_id}/log.jsonl" of the audit log (every prompt, response, case id).
    log_ref: str | None = Field(default=None, max_length=512)
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())
    updated_at: datetime = Field(default_factory=utc_now, sa_column=updated_at_column())


class EvalProposalRow(SQLModel, table=True):
    __tablename__ = "eval_proposals"
    __table_args__ = (Index("ix_eval_proposals_wand", "wand_id", "created_at"),)

    proposal_id: str = Field(max_length=64, primary_key=True)
    wand_id: str = Field(max_length=64)
    owner: str = Field(max_length=256)
    #: An EvalAssistType.
    assist_type: str = Field(max_length=24)
    #: An EvalProposalStatus.
    status: str = Field(default="draft", max_length=16)
    #: EvalProposalTarget dump.
    target: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False))
    title: str = Field(max_length=256)
    #: An EvalEditOperator, or None.
    operator: str | None = Field(default=None, max_length=24)
    diff: str = Field(default="", sa_column=Column(Text, nullable=False))
    before_text: str = Field(default="", sa_column=Column(Text, nullable=False))
    after_text: str = Field(default="", sa_column=Column(Text, nullable=False))
    rationale: str = Field(default="", sa_column=Column(Text, nullable=False))
    evidence: list[JsonObject] = Field(default_factory=list, sa_column=Column(JSON, nullable=False, server_default="[]"))
    expected_impact: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False))
    cost: JsonObject = Field(default_factory=dict, sa_column=Column(JSON, nullable=False))
    risk_flags: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False, server_default="[]"))
    source_run_ids: list[str] = Field(default_factory=list[str], sa_column=Column(JSON, nullable=False, server_default="[]"))
    source_version: int | None = Field(default=None)
    candidates_tried: int = Field(default=1)
    #: "none" | "holm".
    correction: str = Field(default="none", max_length=8)
    draft_ref: str | None = Field(default=None, max_length=256)
    quick_run_id: str | None = Field(default=None, max_length=64)
    confirm_run_id: str | None = Field(default=None, max_length=64)
    verdict: str | None = Field(default=None, max_length=16)
    p_value: float | None = Field(default=None)
    ladder_held: bool = Field(default=False)
    applied_version: int | None = Field(default=None)
    rejected_reason: str = Field(default="", sa_column=Column(Text, nullable=False))
    decided_by: str | None = Field(default=None, max_length=256)
    created_at: datetime = Field(default_factory=utc_now, sa_column=created_at_column())
    updated_at: datetime = Field(default_factory=utc_now, sa_column=updated_at_column())


class EvalHoldoutLookRow(SQLModel, table=True):
    """One confirmation (or unseal) on a dataset's holdout; their count per generation is the look budget."""

    __tablename__ = "eval_holdout_looks"
    __table_args__ = (Index("ix_eval_holdout_looks_dataset", "dataset_id", "holdout_generation"),)

    look_id: str = Field(max_length=64, primary_key=True)
    owner: str = Field(max_length=256)
    dataset_id: str = Field(max_length=64)
    dataset_version: int
    holdout_generation: int
    run_id: str = Field(max_length=64)
    proposal_id: str | None = Field(default=None, max_length=64)
    wand_id: str | None = Field(default=None, max_length=64)
    #: An EvalVerdictOutcome, or None until the confirm run settles.
    verdict: str | None = Field(default=None, max_length=16)
    interval_low: float | None = Field(default=None)
    interval_high: float | None = Field(default=None)
    unseal: bool = Field(default=False)
    at: datetime = Field(default_factory=utc_now, sa_column=Column(UtcDateTime(), nullable=False))
```

The look budget check and the insert of the look row happen in one transaction that first locks the dataset row
(`SELECT … FROM eval_datasets WHERE dataset_id = :id FOR UPDATE` on PostgreSQL; on SQLite the transaction's write
lock serialises it).

### 3.7 Column → wire mapping notes

| Wire field | Column |
|---|---|
| `EvalRunInfo.total / done` | `eval_runs.trials_total / trials_done` |
| `EvalCaseInfo.effective_cluster_id` | computed from `eval_cases.cluster_id` / `case_id` |
| `EvalTrialInfo.intents`, `tool_calls`, `flags`, `products`, `artifacts`, `citations` | keys of `eval_trials.trace` |
| `EvalTrialInfo.prompt_tokens`, `completion_tokens`, `model_calls` | keys of `eval_trials.cost` |
| `EvalTrialInfo.agent_error` | `agent_error_kind` + `error` |
| `EvalScoreInfo.error` | `error_kind` + `error` |
| `EvalMonitorInfo.graders`, `scope`, `trials`, `budget_usd` | keys of `eval_monitors.spec` |
| `EvalAlertEvent.decline`, `EvalAlertInfo.decline` | `eval_alerts.decline` |
| `EvalHoldoutLookInfo.looks_used`, `look_budget` | computed (03 §4) |

---

## 4. Migration `0003_evals_schema`

Files (all NEW), under `src/adk_agentic_toolkit/agent_bootstrap/database/migrations/`:

- `schema_0003/__init__.py`
- `schema_0003/agents.py` — `user_agents.current_version`, `user_agent_versions`, the backfill, and their revert
- `schema_0003/evals.py` — datasets, cases, fixtures, judges, runs, trials, scores, run events
- `schema_0003/evals_ops.py` — insights, monitors, alerts, review queues and items, wand sessions, proposals, looks
- `versions/0003_evals_schema.py` — the revision

The migration imports nothing from the models (migrations are frozen). Revision id `0003_evals_schema` is 17
characters (≤ 32, the `version_num` column).

### 4.1 `schema_0003/__init__.py`

```python
"""What ``0003_evals_schema`` adds: agent versions (with the backfill of v1) and the evals tables."""

from adk_agentic_toolkit.agent_bootstrap.database.migrations.schema_0003 import agents, evals, evals_ops

__all__ = ["agents", "evals", "evals_ops"]
```

### 4.2 `schema_0003/agents.py`

```python
"""DDL and data of revision ``0003_evals_schema`` for agents: the current version column, the versions table, and
one published v1 for every agent that exists (so every agent has a version an evaluation can pin)."""

from __future__ import annotations

import hashlib
import json
from typing import Any
from uuid import uuid4

import sqlalchemy as sa
from alembic import op

from adk_agentic_toolkit.agent_bootstrap.database.naming import table_name as t
from adk_agentic_toolkit.infrastructure.db import UtcDateTime

#: The fields a version snapshots — the same keys, in the same meaning, as ``user_agents.services.versions.snapshot_of``.
SNAPSHOT_FIELDS: tuple[str, ...] = (
    "name", "description", "icon", "extends", "instructions", "tool_groups", "skills", "sources", "model",
)


def upgrade_agents() -> None:
    with op.batch_alter_table(t("user_agents")) as batch:
        batch.add_column(sa.Column("current_version", sa.Integer(), nullable=False, server_default="0"))
    op.create_table(
        t("user_agent_versions"),
        sa.Column("version_id", sa.String(64), nullable=False),
        sa.Column("agent_id", sa.String(64), nullable=False),
        sa.Column("version", sa.Integer(), nullable=False),
        sa.Column("status", sa.String(16), nullable=False),
        sa.Column("snapshot", sa.JSON(), nullable=False),
        sa.Column("template_version", sa.String(64), nullable=False, server_default=""),
        sa.Column("fingerprint", sa.String(64), nullable=False),
        sa.Column("note", sa.Text(), nullable=False, server_default=""),
        sa.Column("parent_version", sa.Integer(), nullable=True),
        sa.Column("proposal_id", sa.String(64), nullable=True),
        sa.Column("created_by", sa.String(256), nullable=False),
        sa.Column("created_at", UtcDateTime(), server_default=sa.func.now(), nullable=False),
        sa.PrimaryKeyConstraint("version_id"),
        sa.UniqueConstraint("agent_id", "version", name=t("uq_user_agent_versions_agent_version")),
    )
    op.create_index(t("ix_user_agent_versions_agent"), t("user_agent_versions"), ["agent_id", "created_at"])
    _backfill()


def downgrade_agents() -> None:
    op.drop_table(t("user_agent_versions"))
    with op.batch_alter_table(t("user_agents")) as batch:
        batch.drop_column("current_version")


def canonical_json(value: Any) -> str:
    """D-032: sorted keys, no whitespace, non-ASCII kept, NaN refused."""
    return json.dumps(value, sort_keys=True, separators=(",", ":"), ensure_ascii=False, allow_nan=False)


def _snapshot(row: Any) -> dict[str, Any]:
    snapshot: dict[str, Any] = {field: row[field] for field in SNAPSHOT_FIELDS}
    for field in ("tool_groups", "skills", "sources"):
        snapshot[field] = list(snapshot[field] or [])
    snapshot["template_version"] = ""
    return snapshot


def _backfill() -> None:
    """One published v1 per agent, made by its owner when it was last changed; every agent then runs v1."""
    agents = sa.table(
        t("user_agents"),
        sa.column("agent_id", sa.String()),
        sa.column("owner", sa.String()),
        sa.column("name", sa.String()),
        sa.column("description", sa.Text()),
        sa.column("icon", sa.String()),
        sa.column("extends", sa.String()),
        sa.column("instructions", sa.Text()),
        sa.column("tool_groups", sa.JSON()),
        sa.column("skills", sa.JSON()),
        sa.column("sources", sa.JSON()),
        sa.column("model", sa.String()),
        sa.column("updated_at", UtcDateTime()),
        sa.column("current_version", sa.Integer()),
    )
    versions = sa.table(
        t("user_agent_versions"),
        sa.column("version_id", sa.String()),
        sa.column("agent_id", sa.String()),
        sa.column("version", sa.Integer()),
        sa.column("status", sa.String()),
        sa.column("snapshot", sa.JSON()),
        sa.column("template_version", sa.String()),
        sa.column("fingerprint", sa.String()),
        sa.column("note", sa.Text()),
        sa.column("parent_version", sa.Integer()),
        sa.column("proposal_id", sa.String()),
        sa.column("created_by", sa.String()),
        sa.column("created_at", UtcDateTime()),
    )
    conn = op.get_bind()
    rows = conn.execute(sa.select(agents)).mappings().all()
    for row in rows:
        snapshot = _snapshot(row)
        conn.execute(
            versions.insert().values(
                version_id=uuid4().hex,
                agent_id=row["agent_id"],
                version=1,
                status="published",
                snapshot=snapshot,
                template_version="",
                fingerprint=hashlib.sha256(canonical_json(snapshot).encode("utf-8")).hexdigest(),
                note="",
                parent_version=None,
                proposal_id=None,
                created_by=row["owner"],
                created_at=row["updated_at"],
            )
        )
    if rows:
        conn.execute(agents.update().values(current_version=1))
```

`user_agents/services/versions.py::snapshot_of(agent, template=…)` returns exactly
`{name, description, icon, extends, instructions, tool_groups, skills, sources, model, template_version}` with lists as
lists and `template_version = template.version if template else ""`, and `fingerprint_of(snapshot)` is
`hashlib.sha256(canonical_json(snapshot).encode("utf-8")).hexdigest()` with the same `canonical_json` (D-032), so a
backfilled v1 and a v1 made by the service for the same agent (with no template) have the same fingerprint.

### 4.3 `schema_0003/evals.py`

```python
"""DDL of revision ``0003_evals_schema``: datasets, their versions, cases and fixtures, judges, runs, trials, scores
and the run log."""

from __future__ import annotations

import sqlalchemy as sa
from alembic import op

from adk_agentic_toolkit.agent_bootstrap.database.naming import table_name as t
from adk_agentic_toolkit.infrastructure.db import UtcDateTime

#: Creation order (a downgrade drops in reverse).
TABLES: tuple[str, ...] = (
    "eval_datasets",
    "eval_dataset_versions",
    "eval_cases",
    "eval_fixtures",
    "eval_judges",
    "eval_judge_versions",
    "eval_runs",
    "eval_trials",
    "eval_scores",
    "eval_run_events",
)


def create() -> None:
    _datasets()
    _cases()
    _judges()
    _runs()
    _trials()
    _scores()
    _run_events()


def _created() -> sa.Column:
    return sa.Column("created_at", UtcDateTime(), server_default=sa.func.now(), nullable=False)


def _updated() -> sa.Column:
    return sa.Column("updated_at", UtcDateTime(), server_default=sa.func.now(), nullable=False)


def _datasets() -> None:
    """A dataset and its immutable versions."""
    op.create_table(
        t("eval_datasets"),
        sa.Column("dataset_id", sa.String(64), nullable=False),
        sa.Column("owner", sa.String(256), nullable=False),
        sa.Column("agent_id", sa.String(64), nullable=True),
        sa.Column("name", sa.String(256), nullable=False),
        sa.Column("description", sa.Text(), nullable=False),
        sa.Column("output_type", sa.String(32), nullable=False),
        sa.Column("graders", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("tags", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("primary_metric", sa.String(256), nullable=False),
        sa.Column("margin", sa.Float(), nullable=True),
        sa.Column("pass_bar", sa.Float(), nullable=False),
        sa.Column("quick_size", sa.Integer(), nullable=False),
        sa.Column("quick_seed", sa.Integer(), nullable=False),
        sa.Column("cassette_fallback", sa.Boolean(), nullable=False),
        sa.Column("latest_version", sa.Integer(), nullable=False),
        sa.Column("fingerprint", sa.String(64), nullable=False),
        sa.Column("holdout_generation", sa.Integer(), nullable=False),
        _created(),
        _updated(),
        sa.PrimaryKeyConstraint("dataset_id"),
    )
    op.create_index(t("ix_eval_datasets_owner"), t("eval_datasets"), ["owner", "agent_id"])
    op.create_table(
        t("eval_dataset_versions"),
        sa.Column("dataset_id", sa.String(64), nullable=False),
        sa.Column("version", sa.Integer(), nullable=False),
        sa.Column("fingerprint", sa.String(64), nullable=False),
        sa.Column("tag", sa.String(64), nullable=False),
        sa.Column("cases", sa.JSON(), nullable=False),
        sa.Column("graders", sa.JSON(), nullable=False),
        sa.Column("case_count", sa.Integer(), nullable=False),
        sa.Column("parent", sa.Integer(), nullable=True),
        sa.Column("note", sa.Text(), nullable=False),
        sa.Column("created_by", sa.String(256), nullable=False),
        _created(),
        sa.PrimaryKeyConstraint("dataset_id", "version"),
    )


def _cases() -> None:
    """The working set of cases, and the fixtures they replay."""
    op.create_table(
        t("eval_cases"),
        sa.Column("case_id", sa.String(64), nullable=False),
        sa.Column("dataset_id", sa.String(64), nullable=False),
        sa.Column("position", sa.Integer(), nullable=False),
        sa.Column("input", sa.JSON(), nullable=False),
        sa.Column("expectations", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("tags", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("fixture_ids", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("status", sa.String(16), nullable=False),
        sa.Column("source", sa.String(16), nullable=False),
        sa.Column("source_ref", sa.String(256), nullable=False),
        sa.Column("reviewed_by", sa.String(256), nullable=True),
        sa.Column("cluster_id", sa.String(256), nullable=False),
        sa.Column("role", sa.String(8), nullable=False),
        sa.Column("quick", sa.Boolean(), nullable=False),
        sa.Column("generator_model", sa.String(128), nullable=False),
        sa.Column("variant_of", sa.JSON(), nullable=True),
        _created(),
        _updated(),
        sa.PrimaryKeyConstraint("case_id"),
    )
    op.create_index(t("ix_eval_cases_dataset"), t("eval_cases"), ["dataset_id", "position"])
    op.create_index(t("ix_eval_cases_status"), t("eval_cases"), ["dataset_id", "status"])
    op.create_table(
        t("eval_fixtures"),
        sa.Column("fixture_id", sa.String(64), nullable=False),
        sa.Column("dataset_id", sa.String(64), nullable=False),
        sa.Column("kind", sa.String(16), nullable=False),
        sa.Column("name", sa.String(256), nullable=False),
        sa.Column("media_type", sa.String(128), nullable=False),
        sa.Column("size_bytes", sa.Integer(), nullable=False),
        sa.Column("storage_key", sa.String(512), nullable=False),
        sa.Column("content", sa.JSON(), nullable=True),
        sa.Column("preparsed", sa.Boolean(), nullable=False),
        sa.Column("captured", sa.Boolean(), nullable=False),
        sa.Column("pages", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("sha256", sa.String(64), nullable=False),
        sa.Column("created_by", sa.String(256), nullable=False),
        _created(),
        sa.PrimaryKeyConstraint("fixture_id"),
        sa.UniqueConstraint("dataset_id", "name", name=t("uq_eval_fixtures_name")),
    )
    op.create_index(t("ix_eval_fixtures_dataset"), t("eval_fixtures"), ["dataset_id"])


def _judges() -> None:
    """The owner's judges and their immutable versions."""
    op.create_table(
        t("eval_judges"),
        sa.Column("judge_id", sa.String(64), nullable=False),
        sa.Column("owner", sa.String(256), nullable=False),
        sa.Column("name", sa.String(256), nullable=False),
        sa.Column("current_version", sa.Integer(), nullable=False),
        _created(),
        _updated(),
        sa.PrimaryKeyConstraint("judge_id"),
    )
    op.create_index(t("ix_eval_judges_owner"), t("eval_judges"), ["owner"])
    op.create_table(
        t("eval_judge_versions"),
        sa.Column("judge_id", sa.String(64), nullable=False),
        sa.Column("version", sa.Integer(), nullable=False),
        sa.Column("spec", sa.JSON(), nullable=False),
        sa.Column("fingerprint", sa.String(64), nullable=False),
        sa.Column("kappa", sa.Float(), nullable=True),
        sa.Column("calibration", sa.String(16), nullable=False),
        sa.Column("alignment", sa.JSON(), nullable=True),
        _created(),
        sa.PrimaryKeyConstraint("judge_id", "version"),
    )


def _runs() -> None:
    """A run: agent version × dataset version, its frozen spec and its atomic counters."""
    runs = t("eval_runs")
    op.create_table(
        runs,
        sa.Column("run_id", sa.String(64), nullable=False),
        sa.Column("owner", sa.String(256), nullable=False),
        sa.Column("dataset_id", sa.String(64), nullable=False),
        sa.Column("dataset_version", sa.Integer(), nullable=False),
        sa.Column("agent_id", sa.String(64), nullable=True),
        sa.Column("agent_version", sa.Integer(), nullable=True),
        sa.Column("agent_fingerprint", sa.String(64), nullable=False),
        sa.Column("target", sa.JSON(), nullable=False),
        sa.Column("spec", sa.JSON(), nullable=False),
        sa.Column("scope", sa.String(8), nullable=False),
        sa.Column("trials", sa.Integer(), nullable=False),
        sa.Column("tags", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("purpose", sa.String(16), nullable=False),
        sa.Column("fingerprint", sa.String(64), nullable=False),
        sa.Column("status", sa.String(24), nullable=False),
        sa.Column("trials_total", sa.Integer(), nullable=False),
        sa.Column("trials_done", sa.Integer(), nullable=False),
        sa.Column("passed", sa.Integer(), nullable=False),
        sa.Column("failed", sa.Integer(), nullable=False),
        sa.Column("errored", sa.Integer(), nullable=False),
        sa.Column("shards_total", sa.Integer(), nullable=False),
        sa.Column("shards_done", sa.Integer(), nullable=False),
        sa.Column("spent_usd", sa.Float(), nullable=False),
        sa.Column("spent_tokens", sa.Integer(), nullable=False),
        sa.Column("budget_usd", sa.Float(), nullable=False),
        sa.Column("events_seq", sa.Integer(), nullable=False),
        sa.Column("partial", sa.Boolean(), nullable=False),
        sa.Column("template_drift", sa.Boolean(), nullable=False),
        sa.Column("summary", sa.JSON(), nullable=True),
        sa.Column("error", sa.Text(), nullable=True),
        sa.Column("baseline_run_id", sa.String(64), nullable=True),
        sa.Column("monitor_id", sa.String(64), nullable=True),
        sa.Column("proposal_id", sa.String(64), nullable=True),
        _created(),
        sa.Column("started_at", UtcDateTime(), nullable=True),
        sa.Column("ended_at", UtcDateTime(), nullable=True),
        sa.PrimaryKeyConstraint("run_id"),
    )
    op.create_index(t("ix_eval_runs_owner"), runs, ["owner", "created_at"])
    op.create_index(t("ix_eval_runs_agent"), runs, ["agent_id", "agent_version"])
    op.create_index(t("ix_eval_runs_dataset"), runs, ["dataset_id"])
    op.create_index(t("ix_eval_runs_status"), runs, ["status"])


def _trials() -> None:
    """Trials: they outlive their sandbox session (``OUTLIVES_SESSION`` on the model)."""
    trials = t("eval_trials")
    op.create_table(
        trials,
        sa.Column("trial_id", sa.String(64), nullable=False),
        sa.Column("run_id", sa.String(64), nullable=False),
        sa.Column("case_id", sa.String(64), nullable=False),
        sa.Column("trial_index", sa.Integer(), nullable=False),
        sa.Column("shard", sa.Integer(), nullable=False),
        sa.Column("session_id", sa.String(256), nullable=False),
        sa.Column("outcome", sa.String(16), nullable=False),
        sa.Column("passed", sa.Boolean(), nullable=True),
        sa.Column("score", sa.Float(), nullable=True),
        sa.Column("response", sa.Text(), nullable=False),
        sa.Column("trace", sa.JSON(), nullable=False, server_default="{}"),
        sa.Column("cost", sa.JSON(), nullable=False, server_default="{}"),
        sa.Column("usd", sa.Float(), nullable=False),
        sa.Column("seconds", sa.Float(), nullable=False),
        sa.Column("tokens", sa.Integer(), nullable=False),
        sa.Column("model", sa.String(128), nullable=False),
        sa.Column("actual_model", sa.String(128), nullable=False),
        sa.Column("model_substituted", sa.Boolean(), nullable=False),
        sa.Column("agent_error_kind", sa.String(32), nullable=True),
        sa.Column("error", sa.Text(), nullable=True),
        sa.Column("bundle_ref", sa.String(512), nullable=True),
        sa.Column("insight_cluster_id", sa.String(64), nullable=True),
        sa.Column("started_at", UtcDateTime(), nullable=False),
        sa.Column("ended_at", UtcDateTime(), nullable=False),
        sa.PrimaryKeyConstraint("trial_id"),
        sa.UniqueConstraint("run_id", "case_id", "trial_index", name=t("uq_eval_trials_key")),
    )
    op.create_index(t("ix_eval_trials_run"), trials, ["run_id"])
    op.create_index(t("ix_eval_trials_ended"), trials, ["ended_at"])


def _scores() -> None:
    """Every grader's, human's and pairwise judge's verdict on a trial."""
    scores = t("eval_scores")
    op.create_table(
        scores,
        sa.Column("score_id", sa.String(64), nullable=False),
        sa.Column("trial_id", sa.String(64), nullable=False),
        sa.Column("run_id", sa.String(64), nullable=False),
        sa.Column("case_id", sa.String(64), nullable=False),
        sa.Column("grader_id", sa.String(64), nullable=False),
        sa.Column("name", sa.String(256), nullable=False),
        sa.Column("kind", sa.String(16), nullable=False),
        sa.Column("layer", sa.String(4), nullable=False),
        sa.Column("value", sa.Float(), nullable=True),
        sa.Column("passed", sa.Boolean(), nullable=True),
        sa.Column("label", sa.String(256), nullable=True),
        sa.Column("reasons", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("details", sa.JSON(), nullable=False, server_default="{}"),
        sa.Column("error_kind", sa.String(32), nullable=True),
        sa.Column("error", sa.Text(), nullable=True),
        sa.Column("judge_ref", sa.String(80), nullable=True),
        sa.Column("rated_by", sa.String(256), nullable=True),
        sa.Column("comment", sa.Text(), nullable=False),
        _created(),
        sa.PrimaryKeyConstraint("score_id"),
    )
    op.create_index(t("ix_eval_scores_trial"), scores, ["trial_id"])
    op.create_index(t("ix_eval_scores_run_grader"), scores, ["run_id", "grader_id"])
    op.create_index(t("ix_eval_scores_judge"), scores, ["judge_ref"])


def _run_events() -> None:
    """The run log: i18n keys and params, never free text."""
    events = t("eval_run_events")
    op.create_table(
        events,
        sa.Column("run_id", sa.String(64), nullable=False),
        sa.Column("seq", sa.Integer(), nullable=False),
        sa.Column("at", UtcDateTime(), nullable=False),
        sa.Column("level", sa.String(8), nullable=False),
        sa.Column("code", sa.String(48), nullable=False),
        sa.Column("message_key", sa.String(96), nullable=False),
        sa.Column("params", sa.JSON(), nullable=False, server_default="{}"),
        sa.PrimaryKeyConstraint("run_id", "seq"),
    )
    op.create_index(t("ix_eval_run_events_at"), events, ["at"])
```

### 4.4 `schema_0003/evals_ops.py`

```python
"""DDL of revision ``0003_evals_schema``: failure clusters, monitors and alerts, review queues, and the magic wand."""

from __future__ import annotations

import sqlalchemy as sa
from alembic import op

from adk_agentic_toolkit.agent_bootstrap.database.naming import table_name as t
from adk_agentic_toolkit.infrastructure.db import UtcDateTime

#: Creation order (a downgrade drops in reverse).
TABLES: tuple[str, ...] = (
    "eval_insights",
    "eval_monitors",
    "eval_alerts",
    "eval_review_queues",
    "eval_review_items",
    "eval_wand_sessions",
    "eval_proposals",
    "eval_holdout_looks",
)


def create() -> None:
    _insights()
    _monitors()
    _review()
    _wand_sessions()
    _proposals()
    _looks()


def _created() -> sa.Column:
    return sa.Column("created_at", UtcDateTime(), server_default=sa.func.now(), nullable=False)


def _updated() -> sa.Column:
    return sa.Column("updated_at", UtcDateTime(), server_default=sa.func.now(), nullable=False)


def _insights() -> None:
    op.create_table(
        t("eval_insights"),
        sa.Column("insight_id", sa.String(64), nullable=False),
        sa.Column("run_id", sa.String(64), nullable=False),
        sa.Column("state", sa.String(16), nullable=False),
        sa.Column("clusters", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("other_count", sa.Integer(), nullable=False),
        sa.Column("other_trial_ids", sa.JSON(), nullable=False, server_default="[]"),
        _created(),
        sa.PrimaryKeyConstraint("insight_id"),
    )
    op.create_index(t("ix_eval_insights_run"), t("eval_insights"), ["run_id"])


def _monitors() -> None:
    monitors, alerts = t("eval_monitors"), t("eval_alerts")
    op.create_table(
        monitors,
        sa.Column("monitor_id", sa.String(64), nullable=False),
        sa.Column("owner", sa.String(256), nullable=False),
        sa.Column("agent_id", sa.String(64), nullable=False),
        sa.Column("dataset_id", sa.String(64), nullable=False),
        sa.Column("spec", sa.JSON(), nullable=False),
        sa.Column("interval_hours", sa.Integer(), nullable=False),
        sa.Column("alert_drop", sa.Float(), nullable=False),
        sa.Column("enabled", sa.Boolean(), nullable=False),
        sa.Column("next_at", UtcDateTime(), nullable=False),
        sa.Column("last_run_id", sa.String(64), nullable=True),
        sa.Column("alert_state", sa.String(16), nullable=False),
        _created(),
        _updated(),
        sa.PrimaryKeyConstraint("monitor_id"),
    )
    op.create_index(t("ix_eval_monitors_due"), monitors, ["enabled", "next_at"])
    op.create_index(t("ix_eval_monitors_owner"), monitors, ["owner", "agent_id"])
    op.create_table(
        alerts,
        sa.Column("alert_id", sa.String(64), nullable=False),
        sa.Column("monitor_id", sa.String(64), nullable=False),
        sa.Column("owner", sa.String(256), nullable=False),
        sa.Column("agent_id", sa.String(64), nullable=False),
        sa.Column("grader_id", sa.String(256), nullable=False),
        sa.Column("decline", sa.Float(), nullable=False),
        sa.Column("state", sa.String(16), nullable=False),
        sa.Column("run_id", sa.String(64), nullable=False),
        sa.Column("baseline_run_id", sa.String(64), nullable=False),
        sa.Column("fired_at", UtcDateTime(), nullable=False),
        _updated(),
        sa.PrimaryKeyConstraint("alert_id"),
    )
    op.create_index(t("ix_eval_alerts_monitor"), alerts, ["monitor_id", "fired_at"])


def _review() -> None:
    queues, items = t("eval_review_queues"), t("eval_review_items")
    op.create_table(
        queues,
        sa.Column("queue_id", sa.String(64), nullable=False),
        sa.Column("owner", sa.String(256), nullable=False),
        sa.Column("name", sa.String(256), nullable=False),
        sa.Column("run_id", sa.String(64), nullable=False),
        sa.Column("other_run_id", sa.String(64), nullable=True),
        sa.Column("kind", sa.String(16), nullable=False),
        sa.Column("rubric", sa.Text(), nullable=False),
        sa.Column("assignees", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("total", sa.Integer(), nullable=False),
        sa.Column("done", sa.Integer(), nullable=False),
        _created(),
        _updated(),
        sa.PrimaryKeyConstraint("queue_id"),
    )
    op.create_index(t("ix_eval_review_queues_owner"), queues, ["owner"])
    op.create_table(
        items,
        sa.Column("item_id", sa.String(64), nullable=False),
        sa.Column("queue_id", sa.String(64), nullable=False),
        sa.Column("position", sa.Integer(), nullable=False),
        sa.Column("case_id", sa.String(64), nullable=False),
        sa.Column("trial_id", sa.String(64), nullable=False),
        sa.Column("other_trial_id", sa.String(64), nullable=True),
        sa.Column("swapped", sa.Boolean(), nullable=False),
        sa.Column("reserved_by", sa.String(256), nullable=True),
        sa.Column("reserved_until", UtcDateTime(), nullable=True),
        sa.Column("decided_by", sa.String(256), nullable=True),
        sa.Column("decision", sa.JSON(), nullable=True),
        sa.Column("decided_at", UtcDateTime(), nullable=True),
        sa.PrimaryKeyConstraint("item_id"),
    )
    op.create_index(t("ix_eval_review_items_queue"), items, ["queue_id", "position"])


def _wand_sessions() -> None:
    sessions = t("eval_wand_sessions")
    op.create_table(
        sessions,
        sa.Column("wand_id", sa.String(64), nullable=False),
        sa.Column("owner", sa.String(256), nullable=False),
        sa.Column("agent_id", sa.String(64), nullable=False),
        sa.Column("dataset_id", sa.String(64), nullable=False),
        sa.Column("dataset_version", sa.Integer(), nullable=False),
        sa.Column("baseline_run_id", sa.String(64), nullable=False),
        sa.Column("state", sa.String(16), nullable=False),
        sa.Column("budget_usd", sa.Float(), nullable=False),
        sa.Column("spent_usd", sa.Float(), nullable=False),
        sa.Column("holdout_generation", sa.Integer(), nullable=False),
        sa.Column("rounds", sa.Integer(), nullable=False),
        sa.Column("stop_reason", sa.String(32), nullable=True),
        sa.Column("diagnosis", sa.JSON(), nullable=True),
        sa.Column("explanation", sa.JSON(), nullable=True),
        sa.Column("log_ref", sa.String(512), nullable=True),
        _created(),
        _updated(),
        sa.PrimaryKeyConstraint("wand_id"),
    )
    op.create_index(t("ix_eval_wand_sessions_owner"), sessions, ["owner", "agent_id"])


def _proposals() -> None:
    proposals = t("eval_proposals")
    op.create_table(
        proposals,
        sa.Column("proposal_id", sa.String(64), nullable=False),
        sa.Column("wand_id", sa.String(64), nullable=False),
        sa.Column("owner", sa.String(256), nullable=False),
        sa.Column("assist_type", sa.String(24), nullable=False),
        sa.Column("status", sa.String(16), nullable=False),
        sa.Column("target", sa.JSON(), nullable=False),
        sa.Column("title", sa.String(256), nullable=False),
        sa.Column("operator", sa.String(24), nullable=True),
        sa.Column("diff", sa.Text(), nullable=False),
        sa.Column("before_text", sa.Text(), nullable=False),
        sa.Column("after_text", sa.Text(), nullable=False),
        sa.Column("rationale", sa.Text(), nullable=False),
        sa.Column("evidence", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("expected_impact", sa.JSON(), nullable=False),
        sa.Column("cost", sa.JSON(), nullable=False),
        sa.Column("risk_flags", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("source_run_ids", sa.JSON(), nullable=False, server_default="[]"),
        sa.Column("source_version", sa.Integer(), nullable=True),
        sa.Column("candidates_tried", sa.Integer(), nullable=False),
        sa.Column("correction", sa.String(8), nullable=False),
        sa.Column("draft_ref", sa.String(256), nullable=True),
        sa.Column("quick_run_id", sa.String(64), nullable=True),
        sa.Column("confirm_run_id", sa.String(64), nullable=True),
        sa.Column("verdict", sa.String(16), nullable=True),
        sa.Column("p_value", sa.Float(), nullable=True),
        sa.Column("ladder_held", sa.Boolean(), nullable=False),
        sa.Column("applied_version", sa.Integer(), nullable=True),
        sa.Column("rejected_reason", sa.Text(), nullable=False),
        sa.Column("decided_by", sa.String(256), nullable=True),
        _created(),
        _updated(),
        sa.PrimaryKeyConstraint("proposal_id"),
    )
    op.create_index(t("ix_eval_proposals_wand"), proposals, ["wand_id", "created_at"])


def _looks() -> None:
    looks = t("eval_holdout_looks")
    op.create_table(
        looks,
        sa.Column("look_id", sa.String(64), nullable=False),
        sa.Column("owner", sa.String(256), nullable=False),
        sa.Column("dataset_id", sa.String(64), nullable=False),
        sa.Column("dataset_version", sa.Integer(), nullable=False),
        sa.Column("holdout_generation", sa.Integer(), nullable=False),
        sa.Column("run_id", sa.String(64), nullable=False),
        sa.Column("proposal_id", sa.String(64), nullable=True),
        sa.Column("wand_id", sa.String(64), nullable=True),
        sa.Column("verdict", sa.String(16), nullable=True),
        sa.Column("interval_low", sa.Float(), nullable=True),
        sa.Column("interval_high", sa.Float(), nullable=True),
        sa.Column("unseal", sa.Boolean(), nullable=False),
        sa.Column("at", UtcDateTime(), nullable=False),
        sa.PrimaryKeyConstraint("look_id"),
    )
    op.create_index(t("ix_eval_holdout_looks_dataset"), looks, ["dataset_id", "holdout_generation"])
```

### 4.5 `versions/0003_evals_schema.py`

```python
"""Agent versions (with a published v1 backfilled for every agent) and the Eval Studio tables.

Schema plus one data step: ``user_agents`` gains ``current_version`` and every existing agent gets its v1 in
``user_agent_versions`` (``migrations/schema_0003/agents.py``); then the evals tables are created
(``schema_0003/evals.py``, ``schema_0003/evals_ops.py``).

Revision ID: 0003_evals_schema
Revises: 0002_toolkit_schema
Create Date: 2026-12-06
"""

from __future__ import annotations

from collections.abc import Sequence

from alembic import op

from adk_agentic_toolkit.agent_bootstrap.database.migrations.schema_0003 import agents, evals, evals_ops
from adk_agentic_toolkit.agent_bootstrap.database.naming import table_name

revision: str = "0003_evals_schema"
down_revision: str | None = "0002_toolkit_schema"
branch_labels: Sequence[str] | None = None
depends_on: Sequence[str] | None = None


def upgrade() -> None:
    agents.upgrade_agents()
    evals.create()
    evals_ops.create()


def downgrade() -> None:
    for name in reversed((*evals.TABLES, *evals_ops.TABLES)):
        op.drop_table(table_name(name))
    agents.downgrade_agents()
```

Every function in §4.2–§4.5 is ≤ 60 lines (`check_file_sizes.py`); `_proposals` (≈ 45 lines) is the longest.

---

## 5. Tests

### 5.1 `tests/agent_bootstrap/database/test_migration_history.py` (CHANGED)

Two assertions change; the script and everything else stay:

```python
    assert result["applied"] == ["0003_evals_schema", "0002_toolkit_schema", "0001_toolkit_baseline"]
```

and in `test_every_revision_id_fits_the_version_table_s_column`:

```python
    assert revisions == ["0003_evals_schema", "0002_toolkit_schema", "0001_toolkit_baseline"]
```

What the unchanged parts then prove, for both prefixes `""` and `"adk_"`:

- `result["diff"] == []`: the 19 new tables, the new column and every index and unique constraint built by
  0003 match the SQLModel classes of §2–§3 exactly (names, column types, nullability). A mismatch shows up as an
  `add_column`, `remove_index`, `modify_type` or `modify_nullable` entry naming the table.
- `result["left"] == []`: the downgrade drops everything 0003 created and removes `current_version`, and 0002/0001
  downgrade the rest.
- Every revision id is ≤ 32 characters.

Command: `.venv/bin/python -m pytest tests/agent_bootstrap/database/test_migration_history.py -q`.

### 5.2 `tests/agent_bootstrap/database/test_migration_0003_backfill.py` (NEW)

Runs in a subprocess like the history test (the prefix is process-wide), with prefix `""`:

1. `command.upgrade(config, "0002_toolkit_schema")` on a fresh SQLite file.
2. Insert two `user_agents` rows with plain SQL: agent `a1` (owner `u1`, name `Alpha`, extends `analyst`,
   instructions `Be brief`, tool_groups `["charts"]`, skills `["s1"]`, sources `[]`, model `""`, description `""`,
   icon `""`) and agent `a2` (owner `u2`, name `Béta`, extends `""`, every list empty).
3. `command.upgrade(config, "head")`.
4. Assert: `SELECT current_version FROM user_agents` is `1` for both; `user_agent_versions` has exactly two rows, one
   per agent, each with `version = 1`, `status = 'published'`, `created_by` = the agent's owner, `template_version =
   ''`, `note = ''`, `parent_version IS NULL`; each `fingerprint` equals
   `hashlib.sha256(canonical_json(snapshot).encode()).hexdigest()` recomputed in the test from the inserted values
   with the ten snapshot keys of §4.2; the `snapshot` of `a2` keeps `"Béta"` unescaped.
5. `command.downgrade(config, "0002_toolkit_schema")`; assert `user_agent_versions` no longer exists and
   `user_agents` has no `current_version` column (`sa.inspect(engine).get_columns`).
6. Assert also that `user_agents.services.versions.fingerprint_of(snapshot_of(agent_a1, template=None))` equals the
   backfilled fingerprint of `a1` (one definition of a fingerprint).

Command: `.venv/bin/python -m pytest tests/agent_bootstrap/database/test_migration_0003_backfill.py -q`.

### 5.3 `tests/agent_bootstrap/test_session_erasure.py` (CHANGED)

Add one case: insert an `eval_trials` row with `session_id = "eval-12345678-abcdef01-0"` and a `turn_steps` row with
the same session id; erase the session through `SessionRows.erase_session`; assert the `turn_steps` row is gone and the
`eval_trials` row remains (its table carries `OUTLIVES_SESSION`).

### 5.4 Store tests that depend on this schema (listed here, written in 05)

- `tests/evals/infra/stores/test_database_eval_store.py`: insert-or-ignore on `uq_eval_trials_key` (a second insert of
  the same key changes nothing), `done_keys`, atomic `shards_done` increment returning `(shards_done, shards_total)`,
  `events_seq` increment, the unique `uq_eval_fixtures_name`.
- `tests/user_agents/infra/test_database_user_agent_store.py` (CHANGED): `put_draft` twice keeps one row with
  `version = 0`; `uq_user_agent_versions_agent_version` refuses a second v1.

---

## 6. Verification steps

| # | Fact to confirm | Command (repo root) | Expected | Fallback |
|---|---|---|---|---|
| DB-1 | Migration files layout | `ls src/adk_agentic_toolkit/agent_bootstrap/database/migrations/versions` | `0001_toolkit_baseline.py 0002_toolkit_schema.py __init__.py` before the change | if a `0003_*` already exists, stop and ask: the revision id and `down_revision` of this spec would collide |
| DB-2 | `sa_column_kwargs={"server_default": "0"}` works with the repo's sqlmodel | `.venv/bin/python -c "from adk_agentic_toolkit.user_agents.models.db import UserAgentRow as R; print(R.__table__.c.current_version.server_default.arg)"` | `0` | declare it as `current_version: int = Field(default=0, sa_column=Column(Integer, nullable=False, server_default="0"))` |
| DB-3 | `batch_alter_table` add/drop on `user_agents` under both prefixes | the history test (§5.1) | passes | on a PostgreSQL-only failure use `op.add_column(t("user_agents"), …)` / `op.drop_column(t("user_agents"), "current_version")` outside a batch (as `schema_0002/changes.py::_approvals` does) |
| DB-4 | `models/db/` folder accepted by the layout gate | `.venv/bin/python scripts/check_layout.py` | exit 0 (`is_table` accepts `db` as a folder) | if it reports a structure error for the `db` folder, stop and ask (one `db.py` would exceed 400 lines) |
| DB-5 | Erasure honours `info` set through `__table_args__` dict | `grep -n "OUTLIVES_SESSION" src/adk_agentic_toolkit/agent_bootstrap/database/erasure.py` | the erase loop skips tables whose `info` has the key | none expected (confirmed on `tool_audit_log`) |
| DB-6 | JSON result processing on `sa.table()` columns in the backfill | the backfill test (§5.2) | lists come back as Python lists | wrap reads in `json.loads(value) if isinstance(value, str) else value` for `tool_groups`, `skills`, `sources` |
