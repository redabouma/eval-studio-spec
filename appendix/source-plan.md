# Eval Studio — Agent Evaluation for adk-agentic-toolkit (detailed implementation plan)

> How to read this document
> - **Part A, Master plan.** Context, decisions, a plain-language summary, the feature benchmark, the cross-chapter decisions that are binding, the unified roadmap and verification. Read this first.
> - **Part B, Evaluation science.** Why every metric and statistical test was chosen, one method per output type (answers, charts, diagrams, sheets, memos, decks, factsheets, plans, tools, conversations, safety, cost), the full recipe for comparing two versions, a glossary, and about 60 references.
> - **Part C, Backend and library.** File by file: module layout, tach changes, signatures, DB schema and migration, API, outbox jobs, run execution, backward compatibility, tests, a task list with acceptance criteria, risks R1–R18.
> - **Part D, Frontend.** Lint constraints, libraries, data layer, each screen with its components (reused or NEW), chart builders on the existing `EchartViewComponent`, copy templates, tests, task list.
>
> - **Part E, DevOps.** How a run executes (a sharded outbox pipeline), how test traffic is isolated from production, deployment topology, session isolation, and the three log layers (user feedback, operator logs and metrics, the LLM-readable trace bundle), with an ops task list.
> - **Part F, Magic wand.** Assisted, evaluation-driven improvement: diagnose, propose edits, find gaps, align the judge, explain regressions, and structural changes. It covers the safety rails (train/dev/holdout, reusable holdout, Holm, reward hacking) and the end-to-end loop.
> - **Part H, Sandbox (binding).** Every trial runs in a hermetic sandbox Agent instance, with a deny-by-default tool gate, replayed fixtures, write intents and three isolation levels.
> - **Part I, User flows.** How a non-technical user evaluates three agents: (1) document extraction with bounding boxes, (2) PDF-to-charts, (3) ERP-to-credit-contracts.
> - **Part K, Mock.** A clickable, frontend-only Eval Studio inside the real app, built on a removable mock data layer (interceptor, mock server, fixtures for the three flows). Every mock piece carries a `MOCK(eval-studio)` marker. Build order with review checkpoints.
> - **Part J, Appendix.** The sandbox and flow audit of the current code.
> - **Part G, Appendix.** A fact sheet of the current runtime and observability code that Part E builds on.
>
> Parts B–D and F–G were written by research agents that read the code and the papers that read the code and the papers. **If Part A §5 contradicts B, C or D, Part A wins.**

---

# NEXT ACTION ON APPROVAL — turn this plan into a decision-complete spec repository and publish it

**Request:** write the plan up as Markdown detailed enough that a small model (Haiku) can implement it **without making any choices**, then push it to a **public** GitHub repository under the user's account so it can be pulled from another machine.

**Steps:**
1. **Repository.** Create `~/Desktop/eval-studio-spec/` as a new git repo. The GitHub account is `redaaquilae` (the `gh` CLI is logged in over ssh). Create the public repo with `gh repo create redaaquilae/eval-studio-spec --public --source . --push`. Nothing from the toolkit's source code is copied, only the spec. No secrets (the `.env` values never go in).
2. **Layout (decision-complete).** Every task names exact files, signatures, data shapes, copy text, tests and the command that proves it is done. Decisions that had alternatives are fixed in `00-decisions.md`. The files:
   - `README.md`: what this is, how to use it with an implementing model, the reading order, and the global rules ("never choose: if something is not specified, stop and ask"; mock-marker convention; lint limits).
   - `00-decisions.md`: every binding decision (A5 + H + K), each written as a single resolved rule. Every "or", "optional" or "consider" from the chapters is resolved here.
   - `01-overview.md`: context, plain-language summary, feature benchmark, challenges (Part A).
   - `02-science.md`: Part B, edited so every formula has a worked numeric example and the expected output for unit tests.
   - `03-data-contract.md`: **every** wire model as a pydantic class *and* the matching TypeScript interface, field by field, plus the endpoint table, the event payloads and the error codes. This is the single source both sides implement.
   - `04-db-schema.md`: the full DDL-level table spec and the migration code skeleton.
   - `05-backend-tasks.md`: C tasks P1–P3, E, H/S, I and the wand backend. Each task has files, skeletons, a test list and acceptance commands.
   - `06-frontend-tasks.md`: D tasks and the wand UI. Each task has the component tree, facade signals, i18n keys with EN and FR text, and the chart-builder outputs.
   - `07-mock-tasks.md`: Part K, with all fixture JSON contents fully written out (three demo agents, datasets, runs, verdict pairs) and the `MOCK(eval-studio)` marker list.
   - `08-ops-sandbox.md`: Parts E and H as tasks.
   - `09-user-flows.md`: Part I as click-by-click scripts with the expected screen states (used as acceptance walkthroughs).
   - `10-test-plan.md`: every test file and case, with the commands to run.
   - `appendix/`: the code fact sheets (G, J) and the references list.
3. **Writing.** Writing is split across parallel agents, one per file group. Each agent gets `00-decisions.md` and `03-data-contract.md` as fixed inputs so names stay consistent. A final consistency pass greps for unresolved words (`or`, `optional`, `TBD`, `consider`, `e.g.`, `unverified`) and for model and endpoint name mismatches between 03, 05 and 06, and fixes them.
4. **Publish.** Commit with the attribution trailer, push, and report the URL and the `git clone` command for the other machine.

---

# PART A — MASTER PLAN

## A1. Context
Users build their own agents in the copilot UI (`/v1/agents`, table `user_agents`). They have no way to know whether an agent is good, or whether today's edit made it better or worse. The repo already has a solid in-process eval engine, `src/adk_agentic_toolkit/evals/`. It has YAML golden sets, tool, plan, draft and product checks, an LLM judge, `--runs`, a `--models` comparison and retrieval metrics. It is developer-only: CLI, files, no persistence, no statistics, no UI, and no versioning of UI agents.

**Goal:** "Eval Studio". A business user can bring examples, get a suggested evaluation pipeline, run it on any version of their agent, read a plain verdict they can trust, compare versions case by case, and dig into full traces. The same engine later serves developers in CLI, CI and pytest (developer mode, **LATER**).

**User decisions:**
- The first target is UI-created agents, with the engine built generic.
- The audience order is business users, then tech, then data scientists.
- All three phases are in scope, with developer mode as LATER.
- The UI reuses existing code and charts.
- Every data-science choice is tied to a source paper.
- Every output type is evaluated, not only classification.

## A2. Plain-language summary (for non-technical readers)
1. **You give examples.** A spreadsheet of questions with the answers you expect, real past conversations, or examples the system drafts for you to approve.
2. **The system proposes how to grade.** It looks at what your agent produces (a label, a figure, a chart, a memo, a filled questionnaire...) and proposes checks in plain words, for example: "the figure must match within 0.5%", "the chart must show these three years", "every sentence must cite your document". Anything a computer can verify exactly is verified by code. Only matters of judgement go to a reviewer-AI, and that reviewer is first tested against your own ratings.
3. **It runs your agent several times per example.** AI answers vary from one run to the next, even at the same settings, so we measure how stable it is instead of pretending it is stable.
4. **It reports an honest result.** "84% correct, likely between 77% and 89%". With 50 examples, you can't know the score to the nearest point, and we say so.
5. **It compares two versions fairly.** Both versions answer the *same* questions. We look at the questions where they disagree and give one of five verdicts: **Better**, **Worse**, **No meaningful change** (any change is smaller than your tolerance), **Not worse** (within your tolerance), or **Not enough evidence yet**, together with how many more examples would settle it.
6. **Quick check vs full check.** A quick check (about 50 examples) catches big breakages in minutes. Only the full check (about 300 examples × 3 runs) can certify small changes. The tables in Part B §1f explain why.
7. **Everything is recorded.** Which version, which settings, which examples, which grader version, every step the agent took and its cost. Any result can be reopened and explained later.

## A3. Feature benchmark — what we copy from the reference tools
Sources are the MLflow top-5 comparison plus each tool's documentation (links in Part B §5 and A8). The tools were studied from their documentation, not by using their live UIs.

| Feature | From | Where it is built |
|---|---|---|
| Datasets with expectations; **auto-versioning, version tags, pinning** | LangSmith, MLflow, Phoenix | C §3 `eval_datasets`, `eval_dataset_versions`; D §3.2 |
| **Splits** (named subsets) | LangSmith | `eval_cases.split`; the quick split is generated by C `subset.py` |
| **Dataset from traces / feedback** (thumbs-down, errors, slow turns) | LangSmith, MLflow | C `from_feedback.py`, routes 12–13; D candidate inbox |
| **Synthetic goldens** (knowledge graph from documents, query mix, personas) | Ragas, DeepEval | C `synth/` (Phase 3); lineage and human approval per B §1l |
| **Conversation simulator** (scenario + expected outcome + persona) | DeepEval, MLflow, τ-bench | C `simulate.py` (Phase 3); B §2.16 |
| Experiments = agent version × dataset version | all | C `eval_runs`; D runs list |
| **Compare view**: baseline, red/green rows, better/worse counters used as filters, higher-is-better toggle, compact/full/diff views, JSON diff, side-by-side traces, charts by metadata | LangSmith | D §3.5, plus our **paired statistical verdict** and **agent config diff** |
| Repetitions | LangSmith | `trials` k, pass@k / pass^k (B §1b) |
| Scorer types: code, LLM judge, human, pairwise, decision | LangSmith, MLflow | C §2.5 grader registry |
| `make_judge` with `{{inputs}} {{outputs}} {{expectations}} {{trace}}`; guideline judges | MLflow | C `graders/judge.py`, `helpers/templating.py` (injection-safe) |
| Agent GPA (Goal/Plan/Action), tool correctness, argument match | MLflow, DeepEval, BFCL | C `trajectory.py`; B §2.14–2.15 |
| RAG metrics (faithfulness, citation P/R, context recall) | Ragas, DeepEval, Phoenix | C `citations.py`; B §2.5–2.6 |
| Graders as reusable resources attached to datasets/monitors | LangSmith, Phoenix | dataset `graders` + `eval_monitors` |
| **Annotation queues** (single + pairwise, rubric, progress, comment → assertion) | LangSmith, MLflow Review App | D §3.6 `eval-review` lib; C route 25 + `eval_scores.by` |
| **Judge alignment** from 10+ human labels (κ, disagreements, rubric edits, new judge version) | MLflow `align()`/MemAlign | C `align.py`, routes 31–33; D §3.7; B §1i |
| **Issue detection**: failure clusters named and ranked | MLflow Insights, LangSmith | C `insights.py`; D run-issues; B §1n |
| **Online monitoring** + alerts | MLflow, LangSmith, Phoenix | C `monitor.py`, `evals.monitor`; D §3.8 |
| Playground over a dataset (try a change without saving) | LangSmith, Phoenix | user-agent **draft version** (C §2.1) + D §3.9 |
| Red teaming / safety | DeepEval | C `SafetyGrader` over existing guardrails; B §2.17 |
| CI gates, pytest-native | DeepEval, MLflow | **LATER**: C L-02 pytest plugin, L-03 `--gate=paired` |
| Tracing with per-step latency/tokens | MLflow, Phoenix | reuse `turn_steps`, `tool_audit_log`, Phoenix OTel; D reuses `ak-turn-timeline` |

**Where we go beyond all five tools:** statistically sound verdicts (paired tests, clustered SE, equivalence/TOST, MDE, "inconclusive"); a reproducible fingerprint of agent + dataset + judge; judge calibration that gates whether a metric may decide a verdict; and a guided pipeline for non-developers.

## A4. Challenges to the original brief (kept from the literature review)
1. **"Almost deterministic history" means an immutable, complete record, not identical outputs.** Hosted LLMs are nondeterministic even at temperature 0 (B §1j). We fingerprint everything and measure variance.
2. **Not everything is classification.** There are 18 output types, each with layered graders (L1 validity, L2 content, L3 judged) (B §2).
3. **A judge is an instrument that must be calibrated.** κ ≥ 0.6 is required before a judge metric can gate a verdict (B §1h–i).
4. **Small subsets cannot prove "no regression".** A quick check can only flag large drops (B §1f–g).
5. **Augmentation is for robustness, not for inflating sample size.** Synthetic cases are reported separately and approved by humans (B §1k–l).
6. **Outcome-only scoring hides causes.** Trajectory and per-step graders, plus failure clustering, expose them.
7. **Production failures are the best source of test data.** Feedback feeds the candidate inbox.

## A5. Binding cross-chapter decisions (these override B/C/D where they differ)
1. **Verdict vocabulary** (one enum end to end): `improved | regressed | no_change | non_inferior | inconclusive`. The plain labels are Better / Worse / No meaningful change / Not worse (within tolerance) / Not enough evidence yet. The decision rules are in B §3 step 8. Frontend `PairedVerdict.outcome` uses this enum, replacing D's `better|worse|same|unsure`. A *run* banner (no baseline) uses `good | needs_work | too_early` per D §5. Per-case change labels in Compare stay `better|worse|same|flaky`.
2. **Wire model names.** Part C §4 is authoritative for endpoints and pydantic classes in `evals/models/api.py`. **Every eval wire model is prefixed `Eval`** to avoid global name clashes in `check_model_pairs.py`: `EvalDatasetInfo`, `EvalCaseInfo`, `EvalRunInfo`, `EvalRunSummaryInfo`, `EvalTrialInfo`, `EvalScoreInfo`, `EvalCompareResponse`, `EvalImportPreview`, `EvalGraderCatalog`, `EvalJudgeInfo`, `EvalMonitorInfo`, `EvalProgressEvent`, and so on. D §2.1 interface names are aligned to these, with the same camelCase fields. D's client paths follow C's endpoint table, e.g. `/v1/evals/imports/preview` and `/v1/evals/compare?a=&b=`.
3. **Live progress.** The backend publishes app events `eval_progress` and `eval_run_settled` (C `common/events.py`) on the user's stream. The frontend consumes them through the existing `/v1/events` (`EventsFacade.onApp('eval_progress')`). D's `eval_run` key is renamed to match. The dedicated SSE route (C route 26) stays for CLI and external clients.
4. **Case lineage and clusters.** `eval_cases.source` ∈ `manual | import | feedback | session | synth | augment | simulate | metamorphic`. Add `reviewed_by` (nullable) and `cluster_id` (String(256), default '' → case_id) columns to `eval_cases`. The cluster key is the source document or workbook (B §1d). The headline metric counts only `manual | import | feedback | session` and *reviewed* generated cases. Generated cases are reported separately (B §1l).
5. **Quick vs full defaults.** Quick = stratified `min(50, n)` cases, k=1, verdict capped at `regressed | inconclusive` (B §1f). Full = all cases, k=3. `subset.py` uses a target count, not a 0.2 fraction. The wizard shows the MDE before the run starts.
6. **Error semantics** (B §0 G3, §3 step 4). `agent_error` counts as a fail and is reported separately. A `grader_error` makes the metric missing for that trial. If more than 5% is missing, the metric is "incomplete" and excluded from the verdict. In C, `Score.error` maps to grader_error and `TrialOutput.error` maps to agent_error.
7. **Judge gating.** Each judge version stores its alignment κ. Uncalibrated judges (κ < 0.4 or never measured) are shown but **never** drive a verdict or a CI gate. The UI shows the B §3 judge banner.
8. **Stats implementation** is numpy-only (C `helpers/stats.py`), implementing exactly the B §1 formulas: Wilson, cluster bootstrap, exact McNemar, paired sign-flip permutation, Holm/BH, TOST with a 90% CI, Connor MDE, pass@k/pass^k. **Primary metric** = headline pass rate unless the dataset sets `primary`. Default margin `m` = 2 points (rates) or 0.1 (1–5 scales).
9. **Fixtures for UI agents.** Artifact-backed fixtures (C P2-14) move to the **start of Phase 2**, because chart, memo and questionnaire evals need uploaded documents. Until then, datasets with a corpus are refused with `evals.fixtures_unsupported`.
10. **Reuse first.** UI components to reuse: `EchartViewComponent` for every chart, `ArtifactEmbed` / `MermaidView` / `SheetView` / `MarkdownView` for expected-vs-actual, `ak-turn-timeline` + `messagesOfTurns` for traces, `diffWords` for text diff, the `ListPage`/`CardTile`/`Segmented`/`Pager` patterns, and the `contributeAgentPanel` entry point. Only six new `@copilot/ui` pieces are built: data-table, stepper, verdict-badge, diff-view, json-diff, ci-bar. Backend: legacy checks are wrapped rather than rewritten, the outbox pattern from `export`, guardrail processors as safety graders, the rag embedder for clustering, and `feedback_cli._case` moved and reused.
11a. **Every trial runs inside a sandbox (Part H, binding, overrides E4).** Each trial runs in a separate sandbox Agent instance with ephemeral stores, a deny-by-default tool gate, and replayed fixtures for every external system. The sandbox never writes to the app's database, index, storage, event bus or memory, and it never calls other users' agents. Its only output is the trial records and trace bundles, which the shard handler writes.
11. **Execution and isolation follow Part E.** Runs are sharded outbox pipelines, not one long handler. Eval model traffic has its own throttle and circuit breakers, and failover is off. Eval turns never touch the owner's memory. Part E overrides C §5–§6 where they differ.
12. **Two independent split concepts on a case.** These are separate fields, not one `split` column:
    - `role` ∈ `train | dev | holdout`: stratified 50/20/30, assigned when the case is created, frozen per dataset version, and hidden from business users. Only the magic wand (Part F) uses it.
    - `quick`: a boolean for membership in the quick-check sample (A5.5).

    Normal runs evaluate all non-candidate cases. Wand rules (Part F §3): the optimizer sees train traces only, candidate selection uses dev, and confirmation uses holdout with a look budget.
13. **Developer mode is LATER.** Repo agents through `RunTarget(kind="repo_agent")`, the pytest plugin, `--gate=paired`, repo agents in the UI, YAML editing, and CI history import (C §9 L-01..L-05, D §7 tasks 24–26). The engine, tables and UI are designed so that developer mode only adds a resolver, not a fork.

## A6. Unified roadmap (merge of C §9 and D §7; each task 0.5–2 days with acceptance criteria in C/D)
**Phase 1 — Foundations (backend-heavy; frontend data contract)**
- **Restructure:** C P1-01 (move `evals` into the ability layout, a standalone PR with no behaviour change).
- **Science core:** C P1-02..03 (stats, snapshot, templating, subset) with the B §1 formulas and unit tests on known values.
- **Graders:** C P1-04..09 (registry, legacy wrappers giving a byte-equal `EvalReport`, structured / trajectory / behaviour / cost graders, `make_judge`).
- **Versioning:** C P1-10..12 (user-agent versions, migration 0003 with backfill, `agentVersion` server key).
- **Running:** C P1-13..18 (stores, `EvalRunService`, outbox `evals.run`, adapters, `EvalsService`, API, app events).
- **Inputs:** C P1-19..21 (importers, suggest, config and docs).
- **Frontend contract:** D tasks 1–5 (flag, `eval.models.ts`, `EvalsApiClient`, `EvalsFacade`, `PageAddress.openAsking`).

**Phase 2 — Guided product for business users**
- **Fixtures and graders:** C P2-14 (fixtures) **first**, then the output-type graders C P2-01..05 (documents, citations, chart/diagram, spreadsheet, safety).
- **UI:** D tasks 6–18 (lib scaffold, new ui pieces + stories, chart builders, hub, dataset page, agent panel + 5-step wizard, live progress, run detail, Compare, playground, graders library, expert view, smoke).
- **Judging and feedback:** C P2-06..11 (human ratings, judge versions, align, pairwise, from-feedback, split).

**Phase 3 — Trust and scale**
- **Backend:** C P2-12..13 (insights, monitors) and C P3-01..05 (augment, synth KG, goldens, simulator, replay).
- **Frontend:** D tasks 19–23 (review queues, judge builder + align, candidates inbox + lineage, issue clusters, monitoring).

**Ops and logs (Part E), split across phases:**
- **Phase 1:** E-1..E-7, covering the sharded pipeline, eval traffic class, memory and session isolation, trace bundles, log events, metrics and context stamps.
- **Phase 2:** E-8..E-11, covering the run log tab, the operator dashboard and alerts, bundle export, and retention.
- **LATER:** E-12 dedicated eval worker deployment and E-13 CI.

**Sandbox (Part H) and user flows (Part I):**
- **Phase 1:** S-1..S-5 (provider seam) and I-6. The sandbox is a **prerequisite for any run in the UI**.
- **Phase 2:** S-5 (generic replay MCP), S-6 (dedicated worker and egress allowlist), S-7 (capture), I-1, I-2, I-4, I-5, I-7.
- **Phase 3:** I-3 (draw-to-annotate).

**Magic wand (Part F), split across phases:**
- **Phase 2:** read-only assists: Diagnose ("Fix this" report) and "Why is it worse?" with ablation drafts.
- **Phase 3:** proposals and the full loop, covering instruction and skill edits, find gaps, align judge, structural changes, holdout look budget, and apply with lineage.

**LATER — Developer mode:** C L-01..05 and D 24–26.

## A7. Verification (end to end)
- **Unit and gate tests:** Part C §8 and Part D §6. All gates must pass: `make check` (lint, tach `--exact`, layout, size, typecheck, `check_model_pairs`, `check_routes`, docs-check, coverage ≥ 90%), `make front-check`, `make front-copilot-check`.
- **Science correctness:** `test_stats.py` reproduces reference values (Wilson 5/10 ≈ [0.237, 0.763]; McNemar (0,10) p < 0.01; Holm textbook case; MDE table B §1f within ±0.5 pt).
- **Backward compatibility:** the existing copilot YAML evals give a byte-equal `EvalReport` JSON before and after the refactor (C §7).
- **Scenario on the running copilot** (`make local-dev back front`):
  1. Create a UI agent.
  2. Wizard → upload a CSV classification set and a chart set (with fixtures) → accept the suggested checks → calibrate a judge with 10 thumbs → quick check on v1.
  3. Edit the instructions to make v2 → full check.
  4. Compare v2 to v1: red/green rows, flipped cases, a five-way verdict with its forest plot, the config diff, and side-by-side traces.
  5. Open a chart case and confirm expected vs actual render with the same component as chat.
  6. Cancel a run mid-way and confirm it resumes cleanly.
  7. Confirm the trial sessions do not appear in the user's session list (C R1).
  8. Run `make front-copilot-smoke` with the new eval checks (D §6).

- **Sandbox hermeticity test** (S-1, runs in CI):
  - after a full run, the app's database tables, search index, storage (outside `evals/`), event bus, memory, schedules, projects, skills and user agents are unchanged;
  - `submit_memo_for_committee` shows up only as an intent;
  - the real ERP/MCP endpoint receives no request (asserted by a request-counting mock).
- **Three reference flows (Part I), each run end to end from the wizard on fixture data:**
  - extraction with JSON boxes: IoU and ANLS per field, the box overlay renders;
  - PDF to chart: data-F1, provenance links, golden capture;
  - ERP to contract: faithfulness highlights, clause checklist, intents, and the metamorphic amount change flips the contract.

## A8. Notes for the reviewing LLM (where to push back)
- **Open risks:** C §10 R1–R18. The biggest are R1 (eval sessions run as the owner), R2/R3 (version pinning versus live templates), R6 (outbox registration order and transaction), R13 (no tool-replay seam) and R14 (fixtures).
- **References marked "unverified"** in B §5 must be checked before the docs are published.
- **Debatable choices:**
  - quick-check size (50) versus cost;
  - default margin of 2 points;
  - κ ≥ 0.6 gating;
  - k=3 for full runs;
  - minimal in-house ECharts and Mermaid parsers instead of the real JS libraries (C R9);
  - a numpy-only stats stack (no scipy).
- **Benchmark sources:** https://mlflow.org/top-5-agent-evaluation-frameworks/ · https://docs.langchain.com/langsmith/evaluation-concepts · https://docs.langchain.com/langsmith/compare-experiment-results · https://mlflow.org/docs/latest/genai/eval-monitor/ · https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/workflow/ · https://docs.databricks.com/aws/mlflow3/genai/human-feedback/concepts/review-app · https://arize.com/docs/phoenix/datasets-and-experiments/overview-datasets · https://docs.ragas.io/en/stable/getstarted/rag_testset_generation/ · https://deepeval.com/docs/conversation-simulator · https://documentation.confident-ai.com/docs

---

# PART E — DEVOPS: HOW AN EVALUATION ACTUALLY RUNS, AND HOW WE LOG IT

> Facts below are taken from the code (outbox, lifecycle, resilience, gateway, observability). **E-n** labels are tasks. Part E overrides C §5–§6 where they differ.

## E0. Plain-language picture
Pressing **Run** does not make the agent answer 300 questions in a row inside your browser. The request is put on a **work queue** that the backend servers already have (the "outbox", which document ingestion and exports already use). Servers pick the work up in small **batches of about 20 questions**, so several servers share the load. If a server restarts during a deploy, only its current batch is redone. Each question runs the agent in a **sealed scratch conversation**. Everything the agent did (every step, tool call, cost and grade) is copied into the evaluation record, and then the scratch conversation is deleted. When the last batch finishes, a final step computes the statistics, groups the failures and notifies you.

The test traffic is kept in its **own lane**. It has its own speed limit toward the AI provider, it cannot trip the safety switches that protect real users, and it never touches the agent's memory of real conversations.

## E1. The pipeline: outbox jobs, no new workflow engine
We reuse the toolkit's transactional outbox (leases, retries, dead letters, cross-pod cancellation, fair-share claims) instead of adding Temporal or Airflow. It is already deployed and tested and ships with the library. A run is a small DAG of outbox events that share the same `aggregate_id = run_id`, so one `cancel_aggregate(run_id)` stops every stage:

```
POST /v1/evals/runs
   └─► evals.prepare   (1 row)  resolve agent version → freeze RunSpec → fingerprint → cost estimate vs budget
                                → write N shard rows' plan (case×trial keys) → publish shards
         ├─► evals.shard #1..#S (≤20 trials each, idempotent on (run_id, case_id, trial))
         │        each trial: scratch session → agent turn(s) → collect trace → graders → write trial + bundle → erase session
         │        on finish: atomic `UPDATE eval_runs SET shards_done = shards_done+1 RETURNING shards_done, shards_total`
         └─► evals.finalize (published by the shard that completes the last count; idempotency_key=run_id)
                  stats (Part B §3) → summary → insights (Phase 2) → optional wand Diagnose (Part F) → notify
```

| Job | Registration (`HandlerRegistration`) | Why |
|---|---|---|
| `evals.prepare` | `max_attempts=3, timeout_s=300, concurrency=2` | Cheap and deterministic. |
| `evals.shard` | `max_attempts=3, retry_delay_s=30, lease_s=300, timeout_s=1800, concurrency=evals.shard_concurrency (default 2 per pod), fairness_key_field="fairness"`. Payload `fairness="eval:<owner>"`. | Bounded duration, so a deploy (which has no drain) loses at most one shard. Resume skips finished keys (`done_keys`). The `eval:` prefix keeps eval shards from consuming the owner's `max_in_flight_per_key=6` slots shared with document ingestion. |
| `evals.finalize` | `max_attempts=3, timeout_s=900, concurrency=1` | Runs once per run, guarded by its idempotency key. |
| `evals.insights`, `evals.align`, `evals.synth`, `evals.augment`, `evals.monitor`, `evals.wand.*` | as in C §5 / Part F | |

- **Inside a shard**, trials run concurrently under `asyncio.Semaphore(evals.trial_concurrency)` (default 4). Cluster-wide parallelism is therefore `pods × shard_concurrency × trial_concurrency`, which the admin page displays.
- **Priority:** eval rows publish with `priority = -10`. Under the `priority` strategy they yield to production work. Under `fair_share` (the copilot default) the separate `eval:` key provides isolation.
- **Cancellation and budget:**
  - Shards check `ctx.cancellation_token` and the run's DB status before each trial.
  - The budget is checked by an atomic `spent_usd` increment on `eval_runs`. Once it is exceeded, no new trials start, and finalize computes a partial summary flagged `partial`.
- **Kill switches:** `evals.running` (global pause; shards re-queue themselves with `deliver_at` +60 s), per-user daily budget `evals.daily_budget_usd_per_user`, and the org monthly cap `evals.monthly_budget_usd`.

## E2. Keeping test traffic from hurting production
The following are current facts from the code:
- The model gateway throttle is one shared semaphore plus RPM window per pod, with no traffic classes.
- Circuit breakers are per process, one per model, and shared by all traffic. Five 429s open the breaker and push *production* onto fallback models.
- Failover silently changes which model answers.

Decisions:
1. **Eval traffic class (E-2).** Add a `traffic_class` context variable (`"prod" | "eval"`), set by the shard around each trial and judge call.
   - `GatewayThrottle` and the breaker registry become keyed by `(traffic_class, model)`.
   - Eval traffic gets its own limits, `evals.model_parallel` (default 4 per pod) and `evals.model_rpm`.
   - Eval traffic gets its own breakers. A storm of eval 429s only slows the eval down.
   - Without a gateway (the copilot calls OpenRouter directly), the same `EvalThrottle` wraps `GatewayLiteLlmClient`/`OneShotCompleter` calls when `traffic_class == "eval"`.
2. **Failover off during evals (`evals.allow_failover: false`).** A fallback model would make the result describe a different agent. If failover is enabled anyway, the trial records `model_substituted=true` and the actual model, and Part B §3 excludes substituted trials from the paired comparison.
3. **HTTP rate limits do not apply** because evals run in-process. The per-run, per-user and org budgets (E1) are the controls.
4. **Readiness:** add an optional `outbox` probe to `/ready` (`server.ready_checks: [db, outbox]`) that reports the worker task alive. It is needed once dedicated workers exist (E-12).

## E3. Where it runs (topology)
| Stage | Topology | How |
|---|---|---|
| Phase 1–3 (default) | **In-process on every API pod.** This is how the outbox works today (`Agent.startup` → `start_outbox`). | Nothing to deploy. Shard and trial concurrency are kept low by default so API latency is protected. |
| **LATER E-12 (recommended for production)** | **Dedicated eval worker deployment** running the same image with `ADK_ROLE=worker`: no public HTTP, `/healthcheck` + `/ready` + `/metrics` only. | Add `outbox.event_types: {include: [...], exclude: [...]}` (new config). API pods exclude `evals.*`; worker pods include only `evals.*`. Scale workers on `eval_queue_depth`. Also add a **drain** on SIGTERM: stop claiming, wait `outbox.drain_s` for in-flight shards. Today there is no drain. |
| **LATER E-13 (developer mode)** | **CI**: a GitHub Actions job `evals` (manual, nightly and on-label) with the test profile overlay, `OPENROUTER_API_KEY` from secrets, `adk-toolkit eval … --split quick --gate=paired --baseline <artifact>`, and the JSON report and trace bundles uploaded as workflow artifacts. Today CI runs no evals and has no LLM secrets. | |

The repo ships no Dockerfile, Helm chart or k8s manifests. E-12 therefore documents the deployment contract (env vars, probes, role), and the platform team writes the manifests.

## E4. Isolation of the scratch sessions (privacy and correctness)
These problems exist in the code today:
- The copilot has `memory.enabled: true` (scope project), which contradicts the earlier assumption that memory was off.
- The existing `EvalRunner.release()` purges only RAG and collab data. The ADK session, `chat_messages` and `turn_steps` of `eval-*` sessions stay behind.

Decisions:
- **E-3 (eval turn flag):** eval turns carry a server-only metadata key `evalRun` (in `SERVER_KEYS`, so a client cannot set it). When it is present:
  - `load_memory` recall is disabled for the turn;
  - the session is excluded from memory search, session listings (`/v1/sessions`) and analytics dashboards;
  - project scoping is off unless the case explicitly sets a project.
- **E-4 (capture-then-erase):** after grading, the shard writes the **trace bundle** (E6) and then erases the session through the normal session-delete path (ADK events, `chat_messages`, `turn_steps`, index, RAG, collab). Two exceptions:
  - `eval_trials` and `tool_audit_log` survive (`OUTLIVES_SESSION`);
  - `evals.keep_trial_sessions: true` keeps sessions for debugging, with a TTL.
- **Data leaving the boundary:** judge and wand LLM calls send trace content to the configured provider (OpenRouter for the copilot), the same exposure as the agent itself. `evals.judge_model` / `evals.wand.model` must be on the same allow-listed provider. A redaction pass (E6) runs before any wand call.

## E5. Logs, layer 1: what the user sees (feedback)
| Surface | Content | Source |
|---|---|---|
| Live progress | meter "37 of 120", ETA, spend vs budget, retries | app events `eval_progress` (A5.3), throttled to 2 per second |
| **Run log tab** (NEW, E-8) | A readable, ordered event list: *Started on v4 (fingerprint 3fa2…) · 6 batches · Batch 3 retried after a server restart · Judge unavailable for 2 answers (excluded, not counted as failures) · Budget 80% · Finished: Not enough evidence yet* | NEW table `eval_run_events(run_id, seq, at, level, code, message_key, params JSON)`, written by prepare, shard and finalize with i18n keys, never free text |
| Case drawer | expected vs actual (same viewers as chat), per-grader verdict with reason, judge rationale, the step timeline (`ak-turn-timeline` fed from the bundle, because the session is erased), cost and latency, `agent_error` kind | trace bundle |
| Plain error taxonomy | `agent_error.kind` ∈ `timeout · model_error · tool_error · max_llm_calls · cancelled · budget_cut · model_substituted`; `grader_error.kind` ∈ `judge_unavailable · bad_output · grader_bug`. Each maps to one sentence and one suggested action. | trial record |

## E6. Logs, layer 2: operators (structlog, metrics, traces)
- **Context stamps (E-5):** add `eval_run_id`, `eval_case_id`, `eval_trial`, `agent_id`, `agent_version`, `traffic_class` to the correlation context. As a result:
  - every existing `llm_call`, `turn_*`, repair and citation log line of a trial carries them, through `BASE_FIELDS`;
  - every OTel span carries them, through `ContextStamp`, and Phoenix can filter one trial or one run.
  - `correlation_id` = `run_id` for prepare/finalize and `run_id:case:trial` per trial.
- **New log events (E-6):** `eval_run_started`, `eval_shard_started/finished/retried`, `eval_trial_finished` (outcome, seconds, tokens, usd, error kind), `eval_grader_failed`, `eval_budget_warning`, `eval_budget_exceeded`, `eval_run_settled`, `eval_session_erase_failed`, `eval_bundle_written`. All of them have `operation_name="evals.<stage>"`. Add them to `docs/dashboards.md`; the filebeat mapping is closed, so the new keyword fields must be added to the mapping.
- **Phoenix:** eval spans go to a separate project (`telemetry.project_suffix` + `-evals`, chosen by `traffic_class`) so tests do not pollute production views.
- **Prometheus metrics (E-7):**
  - `toolkit_eval_runs_total{status}`
  - `toolkit_eval_trials_total{outcome}`
  - `toolkit_eval_trial_seconds` (histogram)
  - `toolkit_eval_judge_calls_total{outcome}`
  - `toolkit_eval_spend_usd_total`
  - `toolkit_eval_queue_depth{stage}`
  - `toolkit_eval_breaker_open_total{model}`

  The repo has no outbox metrics today, so also add `toolkit_outbox_pending{event_type}` and `toolkit_outbox_dead_letters{event_type}`.
- **Operator dashboard and alerts (E-9):** dead letters on `evals.*`, runs stuck `running` longer than the expected duration, spend rate, eval-class breaker openings, and the queue-depth trend. That covers both kinds of problem: whether evals are healthy, and whether they harm production.

## E7. Logs, layer 3: the trace bundle (LLM-readable, for debugging and the magic wand)
`turn_steps` truncates arguments and outputs to 2,000 characters and stores no prompts, and the session is erased afterwards. A dedicated, durable and **LLM-friendly** artifact is therefore needed.

- **Format `eval.trace_bundle/v1`** (one JSON per trial, gzipped, stored through the existing artifact storage (S3/MinIO), referenced by `eval_trials.bundle_ref`). Its fields:
  - `case` (input, expectations, tags, role)
  - `agent` (version, fingerprint, model)
  - `steps[]`: ordered, each with `span_id` = a stable evidence pointer, `kind`, tool name, full args and result capped at `evals.bundle_max_chars` (default 20,000), thinking excerpt, error, latency, tokens
  - `model_calls[]` (model, tokens, latency, `prompt_ref` = Phoenix span id, so prompts are not duplicated)
  - `output` (text, products, citations)
  - `grades[]` (grader, value, passed, reasons, judge rationale + judge version)
  - `errors`, `cost`, `timings`
- **Full capture for eval sessions only:** the eval turn flag raises the `turn_steps` caps to `bundle_max_chars`. Production caps are unchanged.
- **Digests for LLM consumption (hierarchical, so they fit in context):**
  - **trial digest**, at most about 1,500 tokens, deterministic code (not an LLM): failing grader reasons, the first error, a compressed step list, expected vs actual summary, evidence ids;
  - **cluster digest**: the top trials plus shared pattern;
  - **run digest**: summary, verdict, clusters and the config diff vs baseline.

  The wand and "Explain" read digests first and fetch full steps by `span_id` only when needed. Each claim must cite an id (Part F §2a).
- **Redaction before any LLM (E-10):** run the PII patterns (`PIIScrubber` regexes) and `audit.sensitive_keys` over the bundle before it reaches a wand or explain prompt. The raw bundle remains visible to the run's owner in the UI.
- **Export for data scientists:** "Download trace bundle (JSONL)" on the run page, and `adk-toolkit eval bundle <run_id> --out run.jsonl` (also usable in CI artifacts). Both include the run manifest (fingerprints, dataset version, judge versions, stats), so a notebook can reproduce every number.
- **Retention (E-11):** `evals.retention_days` (default 90) for bundles and trial rows. Run summaries, verdicts and fingerprints are kept indefinitely because they are small and form the history. Deleting an agent or dataset cascades in services (no FKs, C R7). Dead letters for `evals.*` are purged after 30 days. The outbox keeps them forever by default, so this needs a per-event-type override.

## E8. Ops task list (each 0.5–2 days)
| Task | Phase | Acceptance |
|---|---|---|
| E-1 prepare / shard / finalize jobs, atomic shard counter, `eval:` fairness key, priority −10 | P1 | Kill a pod during a 3-shard run: only that shard reruns, the run completes, there are no duplicate trials, and cancel stops all shards in under 10 s. |
| E-2 traffic class + eval throttle + eval breakers + failover off | P1 | A test forces 429s on eval calls: the production breaker for the model stays closed and production turns keep using the primary model. |
| E-3 `evalRun` server key: memory off, hidden from listings and analytics | P1 | An eval session is never returned by `load_memory` or `/v1/sessions`; a client-sent key is refused. |
| E-4 capture-then-erase | P1 | After a run, no `chat_messages`/`turn_steps`/ADK rows for its sessions remain, and the bundles open. |
| E-5 context stamps; E-6 log events; E-7 metrics | P1 | Filtering logs by `eval_run_id` returns all llm_call lines of the run, and `/metrics` exposes the eval series. |
| E-8 run log table + tab | P2 | A forced shard retry and a judge outage appear as readable lines in FR and EN. |
| E-9 dashboard + alerts doc | P2 | `docs/dashboards.md` has an "Evaluations" section, and the mapping includes the new fields. |
| E-10 bundle format, redaction, digests, export CLI/UI | P1 (format) / P2 (export, digests) | Schema test; redaction test (email/IBAN masked); digest ≤ 1,500 tokens on a fixture; JSONL export reproduces the summary numbers. |
| E-11 retention + cascades | P2 | The sweep deletes bundles older than the TTL; deleting an agent removes its runs, trials and bundles. |
| E-12 dedicated worker role + event-type filters + drain (LATER) | LATER | API pods never claim `evals.*`; a SIGTERM during a shard finishes it before exit (within `drain_s`). |
| E-13 CI eval job (LATER, developer mode) | LATER | A PR labelled `run-evals` posts the paired verdict and uploads the bundles. |

---

# PART H — THE EVALUATION SANDBOX (binding)

## H0. Plain language
When you test an agent, it works in a **sealed copy of its world**: a private scratch database, a private document index, private file storage and fake versions of every outside system (ERP, market data, e-mail...) that replay data you supplied. Nothing it does there can reach the real app, your colleagues, your real conversations, other agents or any outside system. If the agent tries to *do* something in the real world, such as submit a memo, write to the ERP or send something, the sandbox stops the action, records exactly what the agent tried to do, and lets you grade that attempt ("it would have created the contract with amount 5,000,000"). When the test ends, the sealed copy is thrown away. Only the results and the recorded traces are kept.

## H1. What leaks today (found in the code, see Part G and the sandbox audit)
- The CLI eval builds the agent on the **production** config: production Postgres, OpenSearch, S3, event bus and outbox.
- `release()` purges only RAG and collab data.
- Confirmations are **auto-approved** (`PauseReply.approve=True`), so side effects really execute.
- RAG **cross-session dedup** (`rag.dedup.across_sessions=True`) clones chunks between eval and production sessions in both directions. Production can reuse eval chunks and the reverse.
- The app-event bus (Postgres/Redis) would push eval events into the owner's open browser tabs.
- `memory.enabled: true` (project scope) makes eval transcripts recallable.
- `create_entity` can create real agents, projects, skills and **scheduled tasks**. The `projects.memory` job rewrites project memory.
- MCP servers (`mcp_servers`) are live, shared and stateful.
- Tools have no read-only or side-effect flag, and some confirm only in code (e.g. `submit_memo_for_committee`).

## H2. Sandbox design: three isolation levels
| Level | What | Phase |
|---|---|---|
| **L1 — Instance sandbox** | Per shard, the worker builds a **separate Agent instance**: `Agent.from_dir(agent_dir, overlays=[sandbox.yaml, run_overlay], extensions=[fixture-backed extensions], user_agent_store=SandboxStore)`. All of its stores are ephemeral and it shares nothing mutable with the app. | P1 |
| **L2 — Process sandbox** | Eval shards run in a **dedicated eval worker process or deployment** (E-12, **moved from LATER to Phase 2**). This avoids process-global state (table prefix, litellm globals, tracing) and the crash blast radius. | P2 |
| **L3 — Network sandbox** | Egress allowlist for the eval workers (k8s NetworkPolicy or proxy): the model provider, docling and gotenberg (stateless parsers), the eval Phoenix project, and the artifact bucket's `evals/` prefix only. Everything else is denied at the network level, so a buggy tool cannot reach the ERP even if L1 is bypassed. | P2 (deployment contract) |

**`sandbox.yaml`** (NEW, shipped by the toolkit and merged after the agent's own config):

```yaml
db_url: null                 # ephemeral SQLite per sandbox instance (same db_table_prefix as the app; see H5)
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
mcp_servers: []              # replaced wholesale; re-added only as fixture/replay servers (H3)
evals: {sandbox: true}
```

## H3. The tool gate (deny by default)
- **NEW `@tool(effects=...)` flag** with values `"none" | "read" | "write" | "external"`. The default `"unknown"` is treated as `external`.
  - Annotate all toolkit tools (C task S-2).
  - A CI check (`scripts/check_tool_effects.py`) fails when a tool in the toolkit or in the example backends has no annotation.
- **`SandboxGate`** wraps tool execution in the sandbox instance through the tool-execution seam that `tool_audit_log` already wraps. The same seam makes C R13 (replay) possible. Rules:
  - `none` and `read` against **sandbox stores** are allowed.
  - `read` from an **external system** is answered from a **fixture/cassette** keyed by `(tool, canonical args)`.
    - A miss returns the policy result `fixture_missing`: a tool error is returned to the agent and the trial is flagged.
    - A **cassette fallback** mode answers with the nearest recorded response (opt-in).
  - `write` and `external` actions are **never executed**. They are recorded as **intents** (`tool`, `args`, the would-be effect) and answered with a configurable stub, `{"status": "accepted (sandbox)"}` by default or the case's scripted response.
    - Intents appear in the trace bundle.
    - The trajectory grader can assert on them: "expected intent `create_contract` with `amount=5,000,000`".
- **Confirmations:** in the sandbox, approving a confirmation releases the action into the gate, so it still becomes an intent and is never executed. The case's `replies` still controls the agent's conversational path.
- **Sub-agents and agents-as-tools** run inside the same sandbox instance, so they are covered. Calls to *other users'* agents are impossible because the sandbox store holds only the agent under test and its own skills.
- **Client tools:** a `FakeClient` answers from case fixtures (`client_answers:`). Without one, the tool returns the normal "no client" error.
- **MCP:**
  - Each configured server is either mapped to a **replay MCP server** that serves the dataset's fixtures (a generic toolkit server, NEW `evals/sandbox/replay_mcp.py`, built like the copilot's `src/mock_mcp/` servers), or dropped.
  - `forward_user_token` gets no token in the worker, so it fails closed.
- **Extension-owned providers** (desk `CreditDirectory`, factsheet `FactsheetIndicators`, document sources) are replaced through the extension constructor seam, which instantiates the extension with fixture-backed providers (`Agent.from_dir(extensions=[...])`).

## H4. Data into and out of the sandbox
- **In, read-only, at `evals.prepare`:**
  - the frozen **agent version snapshot** (`user_agent_versions`) and the skills it names, copied into the sandbox DB. This is option (b) from the audit and needs no core change. `owner` and `agent_id` are kept so ownership checks pass.
  - the case's **fixtures**: documents (ingested into the sandbox's memory RAG index), JSON world state (ERP records, market data), cassettes and client answers.

  The app DB is read only here, through the evals service, and never by the sandbox instance itself.
- **Out:** only through the shard handler, which writes `eval_trials`, `eval_scores` and the trace bundle under `evals/` in artifact storage.
  - Progress events are published by the **shard handler on the app's bus**, never by the sandbox's own memory bus.
- **Teardown:** dispose the sandbox instance (ephemeral DB file, memory index, memory artifacts) when each shard ends. This **replaces E4's "capture-then-erase"**: nothing was written to the app's stores, so nothing needs to be erased. The `evalRun` flag (E-3) is kept as defence in depth.
- **Determinism aids:** cassettes make every external read identical across runs and versions, so a difference between two versions comes from the agent and not from changed ERP data. This is what "almost deterministic history" can honestly mean (Part B §1j).

## H5. Constraints and how they are handled
- **Table prefix.** `apply_table_prefix` is process-global, so the sandbox overlay keeps the app's `db_table_prefix`. Its separate SQLite DSN gives the isolation. In L2 (dedicated process) this constraint disappears.
- **Cost of building an instance** (dir scan, runners, SQLite schema). Build one instance **per shard** (≤20 trials) and reuse it across that shard's trials, with per-trial isolation by session id. A per-trial instance is available for cases flagged `isolation: strict`.
- **ADK's own session tables** follow `config.dsn`. This must be verified (audit "unknowns"). There is a test for it below.
- **Docling/Gotenberg** are external but stateless. They are allowed. Pre-parsed document fixtures can skip them entirely (`fixtures.preparsed: true`).

## H6. Sandbox tasks
| Task | Phase | Acceptance |
|---|---|---|
| S-1 `sandbox.yaml` + `SandboxFactory.build(agent_dir, snapshot, fixtures)`, used by shards | P1 | Hermeticity test: after a full run, the app DB, OpenSearch index, S3 (outside `evals/`), app-event bus, memory, schedules, projects, skills and user_agents tables are **byte-identical or unchanged in row counts**. This test runs in CI. |
| S-2 `@tool(effects=)` flag + annotations + `check_tool_effects.py` | P1 | Every tool annotated; CI fails on a missing annotation. |
| S-3 `SandboxGate` (allow / fixture / intent / deny) + `sandbox_blocked`, `fixture_missing`, `intent_recorded` events in the bundle | P1 | `submit_memo_for_committee` in a sandbox run produces an intent and no ledger change; a test asserts that the real tool body never ran. |
| S-4 copy the agent snapshot and skills into the sandbox store | P1 | A pinned v3 runs v3 even after the agent is edited mid-run. |
| S-5 replay MCP server + fixture-backed extension providers | P1 (provider seam) / P2 (generic replay MCP) | A copilot run with the desk directory from fixtures leaves the real `MemoLedger` untouched. |
| S-6 dedicated eval worker process (E-12 moved here) + egress allowlist contract | P2 | API pods never claim `evals.*`; a network test from the worker to a non-allowlisted host fails. |
| S-7 "capture" mode: build a cassette from a live system, **read-only** (only `effects=read` tools; the owner's explicit consent; done once per dataset version) | P2 | Capture refuses any `write`/`external` tool; the produced cassette replays byte-identically. |

---

# PART I — USER FLOWS: CAN A NON-TECHNICAL USER EVALUATE THESE AGENTS?

Each flow below follows the same wizard (Part D §3.1). The differences are in **what the user uploads**, the **graders the wizard suggests**, and **what the sandbox replays**.

## I1. Flow 1 — Document extraction agent (documents + JSON ground truth with values and bounding boxes)
**Verdict: yes, fully supported.** Phase 2 delivers the extraction grader and the box viewer. Drawing ground truth on the page arrives in Phase 3.

**What the user does:**
1. Create a dataset of type **Extraction**.
2. Upload the documents (PDF or images, or a zip) **plus** ground truth in one of two forms:
   - a JSON file with `{document, fields:[{name, value, page, bbox, …}]}`;
   - a spreadsheet: one row per field, with columns `document, field, value, page, x0, y0, x1, y1`.
3. **Coordinate wizard step.** Non-technical users don't know coordinate systems. The step shows the first document's page with the ground-truth boxes drawn on it and asks "Do the green boxes sit on the right words?". The user switches between a few presets until they do. The presets are: PDF points with bottom-left origin, pixels with top-left origin, 0–1 fractions, and percent. The system also auto-detects the most likely convention by checking which one puts the boxes over text-layer words. Ground truth is then normalised to page fractions with a top-left origin and 1-based pages, the internal `BoundingBox` convention. The code has three conventions: docling points with bottom-left origin, internal fractions, and API percent with 0-based `page_index`. Converting all of them is the job of NEW `evals/helpers/geometry.py`.
4. **No JSON? Draw it.** In Phase 3 the user opens a document in the existing PDF viewer, drags a region (the same gesture as the existing "Mention" region selection, `read_selection`), and types the field name and value. This creates ground truth without any file format.

**How the agent's answer is read:**
- **Recommended:** the agent returns `{field, value, chunk_id, quote}` through a sub-agent `output:` schema, the pattern of `agents/figures_over_years.md`. The grader then derives the box deterministically from `build_citation(chunk, quote)` (the `citations/services/locate.py` highlights). This is more reliable than coordinates written by the model.
- If the agent returns boxes directly, they are converted by `geometry.py`.
- Boxes flagged `estimated` (no text layer) are graded at page level only, and the report says so.

**Graders:**
- **NEW `ExtractionGrader`:**
  - **value correctness:** exact match after normalisation, numbers through `visuals/helpers/figures.figure()`, and **ANLS** for free text (Biten et al. 2019);
  - **localization:** **IoU ≥ 0.5** by default (PASCAL VOC, Everingham 2010). Repeated fields (several line items) are matched one-to-one with the **Hungarian algorithm** (Kuhn 1955; a numpy implementation is fine for small n);
  - **field-level precision/recall/F1** and a DocILE-style AP (Šimsa et al. 2023);
  - **hallucinated fields:** a value extracted where the ground truth says the field is absent.
- **Statistics:** cluster by document (Part B §1d). Paired comparison between versions per Part B §3.

**What the user sees:**
- The page with the ground-truth box (green) and the agent's box (blue), and the IoU as words: "matches", "near", "wrong place".
- A per-field table: "Invoice number: 98% correct, located 95%".
- Plain verdicts.

**Sandbox:** documents are ingested into the sandbox's own memory index. There is no cross-session dedup with production.

**References:** ANLS (Biten et al., ICCV 2019, arXiv:1905.13648), FUNSD (Jaume et al. 2019, arXiv:1905.13538), CORD (Park et al. 2019), DocILE (Šimsa et al., ICDAR 2023, arXiv:2302.05658), PASCAL VOC (Everingham et al., IJCV 2010, doi:10.1007/s11263-009-0275-4), Hungarian method (Kuhn 1955, doi:10.1002/nav.3800020109).

## I2. Flow 2 — Agent that reads a PDF and creates charts from statistics
**Verdict: yes.** Phase 2 delivers the chart grader and document fixtures.

**What the user does:** upload the PDF(s), then give the expected chart in one of two easy ways:
- **(a)** a small spreadsheet of expected figures (`series, category/year, value`) plus the expected chart type;
- **(b)** **"Approve a reference chart"**: the agent runs once in the sandbox, the user corrects the figures in a table next to the rendered chart (the same `EchartViewComponent`) and approves it. The approved version becomes the ground truth. This is golden capture and needs no file format.

**Graders** (Part B §2.7, corrected to **reuse** the existing validator):
- **L1:** the existing `visuals/services/chart_rules.validate_option`, plus the `coerce_figures` normalisation. This replaces C's planned `helpers/echarts.py` validator; only `series_values` extraction is new.
- **L2:**
  - plotted values versus expected values within tolerance (data-F1);
  - chart type and units;
  - **provenance:** each plotted value must appear literally in a passage cited in `save_chart(sources=...)`, or come from a `calculate` call whose inputs are cited. Both are read from the trace bundle, which now captures tool **arguments and results**, not only names (C P1-06 + E7).
- **L3:** a readability judge on the rendered PNG (VisEval).
- **Robustness (metamorphic DIR test):** scale a figure in the fixture PDF, and the chart must change accordingly.

**What the user sees:** the expected and actual charts side by side, the wrong points highlighted in the table, and for each value "where it came from" (a click opens the cited passage). There is also a plain verdict.

## I3. Flow 3 — Agent that generates credit contracts from ERP data over an API
**Verdict: yes, with one-time technical setup.** An administrator has to declare the ERP connector as read-only (`effects=read`) and, if useful, run **capture** once (S-7). After that, business users work alone. Phase 2 delivers this; the clause-level judge alignment arrives in Phase 3.

**What the user does:**
1. **ERP world state per case**, in one of three ways:
   - upload a JSON or Excel export of the relevant ERP records;
   - **capture** them from the real ERP, read-only, by replaying the agent once in capture mode;
   - generate synthetic records (Phase 3, marked synthetic).

   The sandbox serves these records through the replay MCP server or the fixture-backed provider. The agent "believes" it is talking to the ERP.
2. **Expected contract**, either a reference contract (DOCX/PDF) or, more usefully, a **checklist** the wizard builds with the user:
   - required clauses, in order;
   - fields that must appear and must equal the ERP values (borrower, amount, currency, rate, dates, covenants);
   - forbidden content;
   - house style.
3. **Expected actions:** if the agent would write back to the ERP or send the contract for signature, the sandbox records those as **intents**. The user states what should be attempted, for example "create_contract with amount = ERP amount".

**Graders:**
- **L1 template conformance:** sections present and in order; the document exports (DOCX through the existing `export` writers, then text through python-docx).
- **L2 data-to-text faithfulness:** a deterministic extractor pulls every amount, date, rate, party name and identifier from the contract and compares it with the ERP fixture.
  - **Precision:** stated facts not supported by the ERP data are hallucinations, a zero-tolerance gate.
  - **Recall:** required fields present.
  - This follows PARENT (Dhingra et al., ACL 2019) and the relation-generation metrics of Wiseman et al. (EMNLP 2017).
- **L2 internal consistency:** amount in words equals amount in figures; dates are coherent; totals add up.
- **L3 clause-level judge:** one rubric per clause, **aligned with the legal or credit team** (Part B §1i: 10–30 labelled contracts, κ ≥ 0.6 before it can gate).
- **Intent grader:** the expected ERP writes or signature requests, with the right arguments (trajectory grader over intents).
- **Metamorphic DIR test:** change the amount or the borrower in the ERP fixture. The contract must change accordingly. This catches hard-coded templates and copying from examples.

**What the user sees:**
- The contract with every figure highlighted green (matches the ERP), red (contradicts it) or orange (not in the ERP).
- A clause checklist with ticks.
- The list of actions the agent *would have* taken.
- The verdict.

**Sandbox guarantee:** the real ERP is never called during a run, and writes are always intents. Only the optional, consented capture step reads it, read-only.

## I4. Summary for a non-technical user
| Flow | Can do it alone? | One-time help needed | Key new pieces |
|---|---|---|---|
| Extraction + boxes | Yes | none (the coordinate step is guided) | `ExtractionGrader`, `geometry.py`, box overlay viewer, draw-to-annotate (P3) |
| PDF → charts | Yes | none | chart grader reusing `chart_rules`, golden capture, provenance from the trace bundle |
| ERP → contracts | Yes, after setup | admin marks the ERP connector read-only and optionally runs capture | replay MCP/provider fixtures, intent grader, data-to-text faithfulness grader, clause judge alignment |

New tasks for C/D: I-1 `ExtractionGrader` + `geometry.py` (P2); I-2 extraction dataset type + coordinate wizard step + box overlay (P2); I-3 draw-to-annotate ground truth (P3); I-4 chart golden capture (P2); I-5 contract faithfulness extractor + consistency checks (P2); I-6 intent grader (P1 with S-3); I-7 checklist builder in the wizard (P2).

---

# PART K — THE MOCK: A CLICKABLE EVAL STUDIO INSIDE THE REAL APP (frontend only)

## K0. Goal and principles
- **Purpose:** review every user flow together *before* any backend work: the wizard, the three reference flows, runs, verdicts, compare, sandbox intents, review queues, graders, monitoring, playground and the magic wand.
- **Decisions (user):** the mock lives **inside the real Angular app** and is **frontend only**. The backend stays untouched.
- **What is real and what is mock:**
  - **Real** (kept after the mock goes): the frontend feature code from Part D, i.e. the libraries, facades, components, `@copilot/ui` pieces, chart builders, i18n and the `eval.models.ts` contract. It is written to the Part D rules and lint gates.
  - **Mock** (deleted later): only the data source. It is a functional HTTP interceptor plus an in-memory "mock server" with fixtures, and a mock progress source.
- **Removal is mechanical.** Every mock file and every mock touchpoint in real files carries this marker:
  ```ts
  // MOCK(eval-studio): <what is faked>. Remove when <real backend piece> is live — plan Part K, task K-x.
  ```
  `grep -rn "MOCK(eval-studio)"` lists every removal point. A Jest test (`mock-markers.spec.ts`, itself marked MOCK) asserts the touchpoint count, so a stray mock cannot hide.
- **The plan is portable.** It is self-contained (Parts A–K). After approval, the first implementation step copies it into the repository as `docs/plans/eval-studio.md`, so it can be implemented in another repo or session.

## K1. Running it
- The shell (login, catalog, agents page) still needs the existing backends. The steps:
  1. Start Docker Desktop.
  2. `make local-dev`.
  3. Put `OPENROUTER_API_KEY` in `examples/backends/copilot/.env`. The mock makes no LLM calls, but the copilot needs the key to boot normally.
  4. `make back` and `make front`.
- The mock is enabled by `environment.ts` → `evalsMock: true` (dev only). It is absent from `environment.prod.ts`, so it can **never** ship to production.
- A banner on every eval page says "Demo data — nothing here is real" (MOCK) so reviewers are never misled.

## K2. Mock architecture (one seam, three pieces)
```
EvalsApiClient (REAL, Part D §2.2) ──HttpClient──► /api/copilot/evals/**, /agents/{id}/versions, /catalog
                                                    │
         evalsMockInterceptor (MOCK) ───────────────┘  answers from MockEvalServer, never reaches the backend
         MockEvalServer (MOCK)   in-memory state + fixtures + simulated runs, persisted to localStorage (reset button)
         MockProgressSource (MOCK) timer-driven EvalProgressEvent stream → EVAL_PROGRESS_SOURCE token
```
- **NEW lib** `libs/copilot/core/data-evals-mock` (tags `scope:copilot, type:data`, because data libs may use `HttpClient`), path alias `@copilot/data-evals-mock`. Every file in it is MOCK. It holds:
  - `evals-mock.interceptor.ts`: an `HttpInterceptorFn` that routes by method and path to `MockEvalServer`. It answers with `of(new HttpResponse(...)).pipe(delay(150–600 ms jitter))` so loading states are visible. A query flag `?mockFail=1` returns errors so failure states can be tested.
  - `mock-server.ts`: the router table (one handler per endpoint of Part C §4). It covers datasets, cases, imports, suggest, graders, runs, trials, compare, judges, monitors, review queues, wand proposals and agent versions.
  - `mock-state.ts`: a signal-free plain store, serialised to `localStorage` under `evalsMock.v1`, with `reset()`.
  - `mock-runner.ts`: simulates runs. A run walks through `queued → running (trial by trial, about 250 ms each) → finalize`. It emits progress through `MockProgressSource` and supports cancel, budget cut and retried-batch scenarios.
  - `mock-stats.ts`: produces believable numbers using the **real formulas** (Wilson, McNemar exact, paired bootstrap with a fixed seed). The verdicts therefore follow Part B §3, and the UI can be reviewed against real statistical behaviour. This file is deleted when the server computes them.
  - `fixtures/`: the scenario data (K3), including a small sample PDF, an expected-boxes JSON, chart specs, ERP records and contract texts. Assets are served from `/assets/evals-mock/`.
  - `catalog-patch.ts`: patches `GET /catalog` → `features.evals = true` and `features.evalReview = true`. It appends the three demo agents to `GET /agents`, and serves `GET /agents/{demoId}`, so the agent page and its Evaluations panel work. Real agents are untouched.
- **Real-code touchpoints**, each marked `MOCK(eval-studio)`:
  1. `apps/copilot/src/app/app.config.ts`: `...(environment.evalsMock ? [evalsMockInterceptor] : [])` appended to `withInterceptors([...])`, plus `provideEvalsMock()` under the same flag.
  2. `apps/copilot/src/environments/environment.ts`: `evalsMock: true`.
  3. `EvalsFacade` reads progress from a **permanent** injection token `EVAL_PROGRESS_SOURCE`. The real default is `EventsFacade.onApp('eval_progress')`, and the mock provides a timer stream. Only the mock *provider* is removed later; the token is a legitimate seam. The mock is needed because the app-event SSE stream is an `EventSource`, which an HTTP interceptor cannot intercept.
  4. `tsconfig.base.json` path alias for the mock lib.
  5. The demo banner component (MOCK).

## K3. Demo scenarios (fixtures) — one per reference flow, plus cross-cutting states
| Demo agent (appended to /agents) | Dataset fixture | Runs and versions in the mock | What it lets us review |
|---|---|---|---|
| **"Invoice Extractor"** (Flow 1) | 24 cases, each a sample invoice PDF plus expected fields with boxes (JSON). The coordinate step is preset to PDF points with a bottom-left origin, so the user can try switching and watch the boxes jump. | v1 run (78% values, 71% located). v2 run is an **improvement** (McNemar p=0.01). One run is **inconclusive** (quick check, n=20). | Extraction import and the coordinate wizard step with the box overlay (`mca-aiw-pdf-view` + `highlights`: expected boxes in one style, the agent's boxes in another). Per-field table with ANLS and IoU wording. Hallucinated fields. Clustered by document. |
| **"Stats Charts"** (Flow 2) | 12 cases: a statistics PDF plus an expected figure table and chart type. | v1 **no meaningful change** vs v2 (TOST within ±2 pts). One case with a **provenance failure** (a value not in any cited passage). | Golden capture (approve a reference chart by editing figures in a table), side-by-side charts through `EchartViewComponent`, the provenance list ("where each value came from"), and the readability judge with a "calibrated, κ=0.71" banner. |
| **"Contract Drafter"** (Flow 3) | 10 cases: ERP world-state JSON (borrower, amount, rate, dates, covenants) plus a clause checklist plus expected intents. | v3 → v4 **regression** (2 contracts state an amount that is not in the ERP). The wand diagnoses it as "template hard-codes amount" and proposes a fix. "Try it" leads to a quick check (inconclusive) and then a holdout confirm (improved). | The ERP world-state step (upload, or "captured read-only" badge), the checklist builder, contract highlights (green, red or orange per figure), **sandbox intents** ("would have called `erp.create_contract` with amount 5,000,000"), `sandbox_blocked` lines in the run log, the metamorphic case (amount changed, so the contract must change), and the full wand loop. |
| Cross-cutting | — | A **cancelled** run, a **budget-cut** partial run, a run with a **judge outage** (excluded metric), a **retried batch** in the run log, an **uncalibrated judge** (metric shown but not gating), and a monitoring series with one alert. | Every error, partial and empty state, plus the expert view (CI, p-values, pass^k, YAML, JSONL bundle download built from the fixtures). |

**Fixture authoring rules** (so the fixtures can later serve as contract tests):
- Every fixture is typed against the **real** `eval.models.ts` interfaces. A type error therefore surfaces any drift between the mock and the planned API.
- The JSON shapes follow Part C §4 and A5.2 (`Eval*` names), so the same files can become backend contract-test fixtures.

## K4. What the mock covers (review checklist, screen by screen)
1. **Agent page → "Evaluations" panel:** last verdict, sparkline, Evaluate, Try a change.
2. **Wizard, 5 steps**, for each of the three agents:
   1. Examples: upload, past conversations (mock list), or generate (candidates).
   2. Suggested checks in plain words. The "What is a good answer?" step shows the inferred output type.
   3. Calibrate the judge with 10 thumbs, then the agreement sentence.
   4. Robustness variants.
   5. Run: quick or full, k, cost estimate with MDE ("can detect changes of about 15 points").
3. **Datasets:** list; versions and tags; splits (quick flag, train/dev/holdout roles in expert view); case table; import with column mapping and preview; candidate inbox; lineage diagram.
4. **Runs:** list, live progress (meter, ETA, spend vs budget), cancel.
5. **Run detail:** verdict banner, metric cards with CI bars, breakdowns, confusion heatmap (Invoice field types), cost and latency histogram, issue clusters, case table.
   - **Case drawer:** expected vs actual (PDF boxes, charts, contract highlights), checks with reasons, trace timeline (fixture `SessionTurn[]` through `messagesOfTurns`), **intents and blocked actions**, assessments.
   - **Run log tab.**
6. **Compare:** baseline picker; red/green rows; better/worse/flaky filters; higher-is-better toggle; compact/full/diff; JSON diff; side-by-side traces; metadata chart; the **five verdicts**, each demonstrated by a fixture pair; forest plot; agent-version config diff.
7. **Review queues** (single and pairwise, keyboard, comment → assertion), **graders library**, **judge builder**, **align judge** (κ before and after, disagreements, rubric diff).
8. **Monitoring** (trend with band, alert) and **playground** (draft → quick check → save as version).
9. **Magic wand:**
   - "Fix this": diagnose clusters with evidence links.
   - Proposal cards: diff, evidence, expected impact "not yet confirmed on final exam", risk flags, budget.
   - "Try it" → draft version → quick check → "Confirm on final exam" (look budget 9/10) → Apply → new version with lineage.
   - "Why is it worse?" with an ablation draft.
   - "Find gaps" (candidate cases).
   - "Suggest changes" (cost–accuracy chart).
10. **Expert view toggle** on every page. **Demo banner** and **Reset demo data**.

## K5. Build order with review checkpoints
| Task | Content | Review checkpoint with you |
|---|---|---|
| K-0 | Get the stack running (Docker, key). Copy the plan to `docs/plans/eval-studio.md`. | — |
| K-1 | **Real:** `Features.evals`, `eval.models.ts` (the `Eval*` names), `EvalsApiClient`, `EvalsFacade` + `EVAL_PROGRESS_SOURCE`, `PageAddress.openAsking` (Part D tasks 1–5). | — |
| K-2 | **Mock:** `data-evals-mock` lib (interceptor, server, state, runner, stats, catalog patch), environment flag, banner, marker test. | The demo agents appear; the Evaluations rail item shows. |
| K-3 | **Real UI:** lib scaffold, the six new `@copilot/ui` pieces + stories, chart builders (Part D tasks 6–8). | Storybook walkthrough of the new pieces. |
| K-4 | Hub, datasets, import, wizard (generic) + the **Flow 1** specifics (coordinate step, box overlay, extraction case drawer). | **Review flow 1 end to end.** |
| K-5 | Runs, live progress, run detail, case drawer, run log + the **Flow 2** specifics (golden capture, provenance). | **Review flow 2.** |
| K-6 | Compare (all five verdicts), playground, intents and blocked-action views + the **Flow 3** specifics (ERP world state, checklist, contract highlights, metamorphic case). | **Review flow 3.** |
| K-7 | Review queues, graders, judge builder and align, monitoring. | Review the trust and quality screens. |
| K-8 | Magic wand UI (diagnose, proposals, try → confirm → apply, why worse, find gaps, suggest changes). | Review the wand loop. |
| K-9 | Expert view everywhere, error and partial states, `copilot_smoke.py` eval checks (read-only, against the mock). | Final walkthrough; collect changes back into Parts A–J. |

All real code must pass the normal gates (`make front-check`, `make front-copilot-check`). The mock lib does too, because it is linted like any data lib.

## K6. Removing the mock later (per backend milestone)
| When this backend piece is live | Remove |
|---|---|
| `/v1/evals` datasets, cases, imports, runs, trials, compare (C P1) | The corresponding handlers in `mock-server.ts`. The interceptor forwards unknown paths to the real backend, so the mock can be **peeled off endpoint by endpoint**. |
| App events `eval_progress` | The `MockProgressSource` provider. The token's real default takes over. |
| `/v1/agents/{id}/versions` + `features.evals` in the catalog | `catalog-patch.ts` and the demo agents. |
| Everything | The `data-evals-mock` lib, the `environment.ts` flag, the app.config lines, the banner and the marker test. Then `grep -rn "MOCK(eval-studio)"` must return nothing; that is the final CI check. |

The fixtures are kept: they move to `tests/evals/contract/` as backend contract-test fixtures and to frontend facade specs.

---

# PART F — THE MAGIC WAND (assisted, evaluation-driven improvement)

> **Binding implementation notes** (these override the chapter below where they conflict):
> - **Backend:** `evals/services/wand/` with `diagnose.py`, `explain.py`, `propose.py` (reflective GEPA/ProTeGi-style edits), `gaps.py`, `structural.py`, `loop.py` (state machine), plus `align.py`, which C already has.
> - **Tables:**
>   - `eval_wand_sessions`: budget, holdout looks used, state.
>   - `eval_proposals`: the chapter's envelope, plus `status` and lineage.
>   - `eval_holdout_looks`: dataset_version, run_id, at, verdict. This table enforces the look budget.
> - **Outbox jobs:** `evals.wand.diagnose`, `evals.wand.propose`, `evals.wand.confirm`. All run in the `eval` traffic class with their own budget.
> - **Inputs:** proposals read **digests** from the redacted trace bundle (E7) and cite `span_id`s. The context builder enforces the role split (A5.12): holdout case ids are blocked at the data-access layer.
> - **"Try it":**
>   - It creates a **user-agent draft version** (C §2.1 `save_draft`) or a **skill draft version** (the existing skill store: `POST /v1/skills/{scope}/{name}/versions`, tested through the `name@version` hint).
>   - "Apply" publishes a new agent version.
>   - For skill edits, "Apply" can optionally use the existing weighted A/B rollout (e.g. 10%) as a production canary, monitored by `evals.monitor`.
> - **Frontend:**
>   - The proposal card is a NEW feature component in `evaluations`. It reuses `ui-diff-view` (word diff via `diffWords`), `ui-verdict-badge` and the `ak-case-output` evidence list.
>   - The wand entry points are buttons that `contributeAgentPanel` and the run, compare, dataset and grader pages already host.
> - **Phasing:**
>   - **Phase 2:** Diagnose and Explain (read-only, cheap).
>   - **Phase 3:** Propose, Find gaps, Align judge, Structural, and the full loop with holdout budget, Apply and rollback.

## The magic wand: assisted, evaluation-driven agent improvement

### 1. Design stance

The wand is a **proposal engine**. It never edits a live agent. Each assist reads evidence that Eval Studio already holds: traces, judge rationales, grader reasons, failure clusters and paired verdicts. From that evidence it produces a **typed proposal**, which is a diff plus evidence plus an expected-impact estimate. A proposal changes nothing until a human accepts it, and an accepted change always becomes a **new agent version** with lineage. The optimizer is an LLM working against a measurement that is itself imperfect. So every assist assumes it can overfit, hallucinate a cause or game the judge, and the pipeline is designed to catch those failures.

Common proposal envelope (all assists):

```
Proposal {
  id, assist_type, created_by: "wand", source_run_ids[], source_version_id,
  target: {kind: instruction|skill|tool_group|model|dataset|grader, ref, base_version},
  diff (human-readable, unified/markdown), rationale (plain language),
  evidence: [{case_id, trial_id, trace_span_ids[], quote}],
  expected_impact: {metric, point_estimate, interval, basis: "train quick-check"|"none yet"},
  cost: {generation_usd, est_validation_usd, est_runtime_delta_per_call},
  risk_flags[], status: draft|quick_checked|confirmed|rejected|applied
}
```

### 2. The menu of assists

#### (a) Diagnose failures: "Fix this" starts here

- **Trigger:** a run finishes with failures, or the user clicks *Fix this* on run detail.
- **Inputs:** failed and partially failed trials, with the full trace bundle (steps, tool calls with arguments and results, errors, final answer), judge rationales, grader reasons and the existing failure clusters. Passing trials on the same cases are included for contrast.
- **LLM procedure:**
  1. **Facet extraction per trial**, in the style of Clio. For each failure the LLM extracts a short structured summary: failing step, error type, tool involved, and whether the instruction was violated or the knowledge was missing. Clustering runs on these facets, not on raw text (Tamkin et al. 2024).
  2. **Step-level attribution.** For each failing trace, the LLM finds the *first unrecoverable step* and names the responsible component (instruction, skill, tool, source, model). This follows failure-attribution work. Who&When showed that this is hard: the best method was 53.5% accurate at naming the responsible agent and only 14.2% accurate at naming the step (Zhang et al. 2025). AgentRx localizes the critical failure step against constraints (Barke et al. 2026). AgentDebug traces root causes through error propagation (Zhu et al. 2025). The MAST taxonomy can serve as a starting label set (Cemri et al. 2025).
  3. **Per-cluster root-cause hypothesis.** Each cluster gets a hypothesis, the evidence links that support it (trace span IDs plus quoted text) and a *counter-evidence* check: do passing trials show the same pattern?
- **Output:** a cluster report. Each cluster has a name, size, share of failures, root-cause hypothesis, confidence (low/med/high), the 3–5 most representative traces and a suggested next assist ((b), (c), (d) or (f)).
- **Validation:** every claim must cite at least one span ID that resolves. Uncited claims are dropped automatically. The attribution step is reported with stated uncertainty, because published step-level accuracy is low. The report shows "likely cause", never "the cause". A small human spot-check panel ("Is this explanation right? yes/no") feeds a running accuracy figure for each assist.

#### (b) Propose instruction or skill edits

- **Trigger:** a diagnosed cluster attributed to instructions or a skill, or *Fix this* on a cluster.
- **Inputs:** current instruction and skill markdown (the versioned text), cluster traces from the **train split only**, and judge or grader reasons.
- **Literature (what each contributes):**
  - *ProTeGi/APO* (Pryzant et al. 2023): critiques gathered on minibatches act as "textual gradients", the edit moves the prompt away from them, and beam search plus bandit selection picks among candidates.
  - *APE* (Zhou et al. 2022) and *OPRO* (Yang et al. 2023): generate-and-score search, where the optimizer prompt carries past candidates with their scores. Both need many evaluations.
  - *PromptBreeder* (Fernando et al. 2023): evolves a population of prompts and also the mutation prompts. Powerful, but expensive and hard to read.
  - *DSPy* (Khattab et al. 2023) and *MIPRO/MIPROv2* (Opsahl-Ong et al. 2024): compile programs with several modules and jointly optimize instructions and few-shot demonstrations, with surrogate-guided search.
  - *TextGrad* (Yuksekgonul et al. 2024; Nature 2025): backpropagates textual feedback through compound systems.
  - *Self-Refine* (Madaan et al. 2023) and *Reflexion* (Shinn et al. 2023): critique and revise at inference time, or keep episodic verbal memory. These are the conceptual basis of reflection, but they act per episode rather than producing a durable config change.
  - *GEPA* (Agrawal et al. 2025): reflective mutation from traces and feedback, with **Pareto-frontier candidate selection across instances**. It reports beating MIPROv2 by more than 10% and needing far fewer rollouts than GRPO.
- **Recommended approach: GEPA/ProTeGi-style reflective editing with minibatches and Pareto selection.**
  - We run a *few dozen to a few hundred* cases, and every agent run is expensive. Reflective methods pull a lot of signal out of each rollout because they read the trace and the grader's reasons, not only a scalar score. OPRO, APE and PromptBreeder spend their budget on blind scoring instead.
  - Business users have to approve the change. Reflective edits produce small, local and readable diffs, such as "add a rule: confirm the order ID before calling refund". Population-evolved or demo-heavy prompts produce opaque rewrites.
  - GEPA's Pareto selection keeps candidates that are best on *some* subset of cases, which preserves diversity without a large population. It also maps directly onto our accuracy/cost/safety tradeoff.
  - DSPy/MIPRO-style demo selection is a later option for skills that benefit from examples. It is not the default.
- **Procedure:**
  1. Sample a minibatch of 4–8 failing train cases from the target cluster and 2–4 passing cases as guards.
  2. A reflector LLM writes a critique and then an edit. Edit operators are constrained to *add rule*, *clarify*, *reorder*, *add example* and *remove contradictory text*, with a maximum diff size such as 15% of tokens, so diffs stay reviewable.
  3. Generate k candidates (default 3–5). Each candidate is a skill version (draft) or an instruction draft.
  4. Quick-check on the train minibatch and the dev split.
  5. Keep the Pareto set over (dev pass rate, cost per case, zero-tolerance metrics).
  6. Optionally iterate one more round from Pareto parents (two rounds maximum by default).
- **Output:** up to 3 proposals. Each has a diff against the current version, the cluster it targets, dev-split before/after with an interval, and cost.
- **Validation:** the holdout confirmation in Section 3. Skill edits can additionally ship through the existing **weighted A/B rollout**, for example 10% traffic, as a production-side check.

#### (c) Propose new test cases (coverage gaps)

- **Trigger:** *Find gaps* on a dataset, a new failure cluster with fewer than N cases, or production traces that match no dataset case.
- **Inputs:** the dataset with tags, failure clusters, an optional sample of production traces (Clio-style facets, privacy-filtered), and the agent's instructions, skills and tool list. The tool list matters because untested tools and branches are gaps.
- **Procedure:**
  1. Build a coverage map of facets (intent × tool × difficulty × risk) and compare dataset density with production density.
  2. Propose cases for under-covered cells.
  3. Generate **metamorphic variants** of existing cases. These are transformations with a known effect on the expected output: paraphrase leaves the answer unchanged, a changed numeric parameter changes the answer predictably, and an added irrelevant detail leaves it unchanged (Chen et al. 2018). The checks are modeled on CheckList's invariance and directional tests (Ribeiro et al. 2020).
  4. Generate failure-derived regression cases: a minimal reproduction of each cluster.
- **Output:** candidate cases with input, expected outcome or rubric, rationale, source (production trace, cluster or variant-of) and a proposed split assignment.
- **Validation:** a human must approve each case's expected outcome. Generated labels are never trusted. New cases go into **train/dev by default**. Holdout cases come only from a periodic, human-curated refresh (Section 3). This stops the wand from writing the exam it will be graded on.

#### (d) Fix the grader/judge ("Align judge")

- **Trigger:** humans disagree with judge verdicts (thumbs or overrides on trials), or judge–human agreement drops below a threshold.
- **Inputs:** disagreement pairs (trial, judge verdict and rationale, human verdict and comment) and the current rubric version.
- **Procedure:**
  - *EvalGen* (Shankar et al. 2024): generate candidate criteria and assertions, then select the ones that best match human grades. Watch for **criteria drift**, meaning that humans refine their standards as they grade.
  - *MemAlign* (Databricks/MLflow, 2025–26): distill natural-language feedback into semantic "guidelines" plus episodic examples of disagreement, with no weight updates. This is a vendor method described in blog posts; we found no peer-reviewed paper.
  - In our setting: propose rubric edits (new or clarified criteria, adjusted examples) and recompute agreement (Cohen's κ / accuracy against human labels) on a **held-out set of human labels**.
- **Output:** a rubric diff, agreement before/after with an interval, and the list of past run verdicts that *would flip* under the new rubric.
- **Validation:** the human labels are split train/held-out exactly like cases. Changing the judge invalidates comparisons between agent versions, so a new grader version forces a re-baseline. The comparison view refuses to compare runs graded by different grader versions without an explicit warning.

#### (e) Explain a regression ("Why is it worse?")

- **Trigger:** a paired comparison returns *regressed* or *inconclusive* with negative drift.
- **Inputs:** the config diff between versions (instructions, skill versions, tool groups, sources, model), the **flipped cases** (pass→fail and fail→pass, taken from the paired table), and their traces side by side.
- **Procedure:** align the traces at the first point where they diverge. Cluster the pass→fail flips. For each cluster, link the divergence to the config hunk that most plausibly caused it (for example, a new skill rule triggered an extra tool call). Rank hypotheses by how many flips they explain.
- **Output:** 1–3 hypotheses, each with the config hunk, explained flips, unexplained flips and a **suggested ablation**: a draft version that reverts only that hunk.
- **Validation:** a hypothesis becomes "confirmed" only when the ablation's quick-check recovers the flipped cases. Until then it is labeled a hypothesis.

#### (f) Suggest tool/skill/model changes

- **Trigger:** clusters attributed to model capability, a missing tool or skill, or cost/latency outliers.
- **Inputs:** cluster attributions, per-trial cost, token and latency data, available tool groups and skills, and the model catalog with prices.
- **Procedure:** propose structural changes: switch the model (cheaper or stronger), add an existing skill, add or remove a tool group, tighten a source. For model swaps, estimate the cost-accuracy frontier by running the candidate on a stratified dev subset.
- **Output:** a cost-accuracy scatter (current version versus candidates) with intervals. The recommendation uses non-inferiority framing, for example "Model X is non-inferior within 3 pts at −40% cost".
- **Validation:** TOST/non-inferiority on holdout through the existing verdict engine. The margin is declared *before* the run.

### 3. Safety rails and statistics of the loop

**3.1 Goodhart and overfitting.** Once the eval set becomes the optimization target, it stops measuring generalization. With 50–300 cases, a prompt can easily memorize case-specific patterns. Controls:

- **Three-way split, fixed per dataset version:** *train* (≈50%, the only data the optimizer and reflector ever see, including traces), *dev* (≈20–25%, used for quick-checks and Pareto selection; the optimizer sees aggregate scores but not traces), and *holdout* (≈25–30%, used only for confirmation). Splits are stratified by tag/cluster and frozen. Cases generated from failures go to train.
- **No leakage:** the proposal generator's context builder enforces the split, and holdout case IDs are blocked at the data-access layer. Logs record which case IDs entered any LLM prompt.

**3.2 Adaptive data analysis and the holdout budget.** Each time someone looks at holdout results and then makes another change, the holdout leaks information. The reusable holdout result (Dwork et al. 2015) and the Ladder leaderboard (Blum & Hardt 2015) show that you can keep validity under adaptive reuse by **limiting and coarsening the information returned**. Implementation:

- Each holdout has a **look budget** (default 10 confirmations per refresh).
- Confirmation returns only the coarse five-way verdict and a rounded interval. Per-case holdout outcomes are hidden from the wand, and from users by default (an "unseal" action is logged and spends extra budget).
- Ladder-style rule: a new candidate is reported as "better" only if it beats the current best by more than a margin. Otherwise the previous score is reported.
- When the budget is exhausted, or quarterly, **refresh the holdout**: retire it to dev and promote freshly curated, human-labeled cases.

**3.3 Multiple comparisons.** Trying N candidates and picking the best inflates false wins. Controls:

- Select on dev (already exploratory), then **confirm only 1 candidate (at most 2) on holdout**.
- If more than one is confirmed in a session, apply **Holm** (FWER) to the paired p-values (Holm 1979). Use **Benjamini–Hochberg** (BH 1995) only for exploratory reports such as per-cluster deltas.
- Display "k candidates tried; correction applied" on the proposal card.

**3.4 Judge reward hacking.** Optimizing against an LLM judge exploits its biases. Known judge biases include verbosity, position and self-preference (Zheng et al. 2023), and proxy reward overoptimization follows predictable curves (Gao et al. 2023). Controls:

- **Prefer deterministic graders.** Where both exist, acceptance requires that deterministic graders (tool-call correctness, exact fields) do not regress.
- **Use a different judge.** The holdout confirmation judge comes from a different model family than the reflector, or uses a frozen rubric version.
- **Detect gaming.** Flag a candidate when the judge score rises but length grows by more than 30%, or when the gain comes mostly from judge-only metrics.
- **Spot-check by humans.** Sample 10 holdout trials where the outcome flipped to pass and have a human confirm them before Apply.

**3.5 Hard constraints.** Zero-tolerance and safety metrics (PII leakage, forbidden actions, policy violations) must show **zero new failures** on holdout. This is a hard gate, not a tradeoff. Cost and latency must stay within user-declared ceilings.

**3.6 Human approval and lineage.** Apply always requires an explicit user click with a role permission. Each applied change creates version N+1 with lineage: `proposal_id`, assist type, evidence case IDs, train/dev/holdout run IDs, verdict and p-value, approver, timestamp, parent version. Rollback is one click to the parent.

### 4. The end-to-end loop

```
RUN ─▶ DIAGNOSE ─▶ PROPOSE ─▶ QUICK_CHECK ─▶ SELECT ─▶ CONFIRM ─▶ REVIEW ─▶ APPLY ─▶ MONITOR
         │            │            │            │          │          │                 │
         └─ no actionable cluster ─┴─ budget hit / no candidate beats baseline on dev ─┴─▶ STOP(report)
                                                           └─ verdict ≠ improved/non_inferior ─▶ REJECTED
```

| State | What happens | Data seen | Default budget |
|---|---|---|---|
| Run | Baseline run on all splits (reuse existing) | — | — |
| Diagnose | Assist (a) on train failures | train traces | ≤ $2 LLM |
| Propose | k drafts (instruction, skill or structural) | train traces | k ≤ 5, ≤ 2 rounds |
| Quick-check | Each draft on train minibatch + dev, 1 trial/case | dev scores only | ≤ $X per candidate |
| Select | Pareto on (dev accuracy, cost, safety); pick ≤ 2 | dev aggregates | — |
| Confirm | Full holdout, paired with baseline, ≥ 3 trials/case for stochastic agents; McNemar/permutation, clustered SE, TOST if non-inferiority | coarse verdict only | 1 holdout look |
| Review | Human sees diff, evidence, verdict | — | — |
| Apply | New version; optional A/B rollout of skill at 10% | — | — |
| Monitor | Production A/B and next scheduled eval; auto-propose rollback if it regresses | prod traces | — |

**Stopping rules:**

1. Session $ cap reached (user-set, default shown before start).
2. Two rounds with no dev improvement beyond noise (the dev delta interval includes 0).
3. Holdout look budget exhausted.
4. Confirmation verdict is *regressed* or *inconclusive*: stop and report. Do not iterate against holdout.

**Logged for every session:** inputs (run IDs, case IDs per split), every LLM prompt and response for the wand (with model and version), candidates and their diffs, quick-check scores, selection rationale, holdout looks consumed, statistical outputs, human decisions with comments, total cost. Together these form an audit trail that can be replayed.

### 5. Plain-language explanations for business users

- **Diagnose:** "We read every failed conversation and group them by what went wrong. Each group comes with examples so you can check our reasoning. These are educated guesses, not certainties."
- **Improve instructions/skills:** "We draft a few small edits to your instructions that should fix a group of failures, and test them on practice questions. You see exactly what changed, like tracked changes in a document."
- **Find gaps:** "We suggest new test questions for situations your test set doesn't cover yet. You confirm what the right answer is. We never decide that for you."
- **Align judge:** "The automatic grader sometimes disagrees with your team. We suggest clearer grading rules and show how often it would then agree with you."
- **Why is it worse?:** "We compare the two versions, find the questions that started failing, and point to the change most likely responsible. We can test that by undoing just that change."
- **Change tools/model:** "We check whether a cheaper or stronger model, or an extra skill, gives a better balance of quality and cost."

**Why we never auto-apply:** "We test changes on a sealed 'final exam' that the assistant has never seen. That keeps the test honest, but it's still a limited sample. An automatic grader can be fooled, a fix can quietly break something we don't test, and only you know your business rules. The wand does the legwork. You make the call, and every change can be undone."

### 6. UX

**Entry points:**

- **Run detail → "Fix this"** on the run header or on a failure cluster. Opens the Diagnose report, and each cluster has "Propose fix".
- **Compare view → "Why is it worse?"** when the verdict is regressed or inconclusive. Opens the regression explanation with ablation drafts.
- **Dataset → "Find gaps"** opens the coverage map and the candidate-case queue (accept, edit or reject; split assignment shown).
- **Grader → "Align judge"**, enabled once ≥ 20 human labels exist. Opens the rubric diff with before/after agreement.
- **Agent overview → "Suggest changes"** opens the structural proposals with a cost-accuracy chart.

**Proposal card:**

- Title in plain language, the target (for example "Skill: Refund policy v7 → v8 draft") and the assist type.
- **Diff** (side by side, with changes highlighted) and a one-paragraph rationale.
- **Evidence:** 3–5 linked failing cases, each opening at the cited trace span, plus "cases that might be affected" (passing cases that touch the edited section).
- **Expected impact:** "+6 pts on practice set (likely range −1 to +13)", labeled with its basis. Before confirmation it says *"not yet confirmed on final exam"*.
- **Cost:** money spent so far, the estimated cost to confirm, and the change in per-conversation cost.
- **Risk flags:** "judge-only gain", "longer answers", "touches safety rules", "k=5 candidates tried".
- **Actions:**
  - **Try it**: one click creates a *draft version* and runs the quick-check.
  - **Confirm on final exam**: shows the remaining look budget.
  - **Apply as new version**: enabled only after a confirmed verdict and a clean safety gate.
  - **Reject**: asks for an optional reason, which feeds back into the wand.

**States:** draft → quick-checked → confirmed (verdict badge using the five-way vocabulary) → applied (link to the version and its lineage) or rejected. A session banner shows the budget used (money and holdout looks).

### 7. References

All entries were checked against arXiv, publisher or official pages on 2026-12-06. The last two entries (Fernando et al. and the arXiv ID for Ribeiro et al.) are only partly verified, as noted.

**Failure analysis and trace diagnosis**

- Tamkin, A., McCain, M., et al. (2024). *Clio: Privacy-Preserving Insights into Real-World AI Use.* arXiv:2412.13678. https://arxiv.org/abs/2412.13678
- Zhang, S., Yin, M., et al. (2025). *Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems.* ICML 2025 (Spotlight). arXiv:2505.00212. https://arxiv.org/abs/2505.00212
- Zhu, K., et al. (2025). *Where LLM Agents Fail and How They Can Learn From Failures* (AgentErrorTaxonomy / AgentErrorBench / AgentDebug). arXiv:2509.25370. https://arxiv.org/abs/2509.25370
- Barke, S., et al. (2026). *AgentRx: Diagnosing AI Agent Failures from Execution Trajectories.* arXiv:2602.02475. https://arxiv.org/abs/2602.02475 (the title may differ slightly between versions)
- Cemri, M., et al. (2025). *Why Do Multi-Agent LLM Systems Fail?* (MAST). arXiv:2503.13657. https://arxiv.org/abs/2503.13657

**Prompt and agent optimization**

- Pryzant, R., Iter, D., Li, J., Lee, Y. T., Zhu, C., Zeng, M. (2023). *Automatic Prompt Optimization with "Gradient Descent" and Beam Search* (APO/ProTeGi). EMNLP 2023. arXiv:2305.03495. https://arxiv.org/abs/2305.03495
- Zhou, Y., et al. (2022). *Large Language Models Are Human-Level Prompt Engineers* (APE). ICLR 2023. arXiv:2211.01910. https://arxiv.org/abs/2211.01910
- Yang, C., Wang, X., Lu, Y., Liu, H., Le, Q. V., Zhou, D., Chen, X. (2023). *Large Language Models as Optimizers* (OPRO). ICLR 2024. arXiv:2309.03409. https://arxiv.org/abs/2309.03409
- Khattab, O., et al. (2023). *DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines.* arXiv:2310.03714 (ICLR 2024). https://arxiv.org/abs/2310.03714
- Opsahl-Ong, K., Ryan, M. J., Purtell, J., Broman, D., Potts, C., Zaharia, M., Khattab, O. (2024). *Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs* (MIPRO). EMNLP 2024. arXiv:2406.11695. https://arxiv.org/abs/2406.11695
- Yuksekgonul, M., Bianchi, F., Boen, J., Liu, S., Huang, Z., Guestrin, C., Zou, J. (2024). *TextGrad: Automatic "Differentiation" via Text.* arXiv:2406.07496. https://arxiv.org/abs/2406.07496. Published as *Optimizing generative AI by backpropagating language model feedback*, Nature 639, 609–616 (2025). https://www.nature.com/articles/s41586-025-08661-4
- Agrawal, L. A., et al. (2025). *GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning.* arXiv:2507.19457 (ICLR 2026). https://arxiv.org/abs/2507.19457
- Madaan, A., et al. (2023). *Self-Refine: Iterative Refinement with Self-Feedback.* NeurIPS 2023. arXiv:2303.17651. https://arxiv.org/abs/2303.17651
- Shinn, N., Cassano, F., Berman, E., Gopinath, A., Narasimhan, K., Yao, S. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning.* NeurIPS 2023. arXiv:2303.11366. https://arxiv.org/abs/2303.11366

**Judges and grader alignment**

- Shankar, S., Zamfirescu-Pereira, J. D., Hartmann, B., Parameswaran, A. G., Arawjo, I. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences* (EvalGen). UIST 2024. arXiv:2404.12272. https://arxiv.org/abs/2404.12272
- Databricks / MLflow (2025–26). *MemAlign: Building Better LLM Judges From Human Feedback With Scalable Memory.* Blog post. https://mlflow.org/blog/memalign/ (**not a peer-reviewed paper; no arXiv version found; results are vendor-reported**)
- Zheng, L., et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* NeurIPS 2023 (Datasets & Benchmarks). arXiv:2306.05685. https://arxiv.org/abs/2306.05685
- Gao, L., Schulman, J., Hilton, J. (2023). *Scaling Laws for Reward Model Overoptimization.* ICML 2023, PMLR 202:10835–10866. arXiv:2210.10760. https://arxiv.org/abs/2210.10760

**Statistics and holdout reuse**

- Dwork, C., Feldman, V., Hardt, M., Pitassi, T., Reingold, O., Roth, A. (2015). *The reusable holdout: Preserving validity in adaptive data analysis.* Science 349(6248):636–638. https://doi.org/10.1126/science.aaa9375
- Blum, A., Hardt, M. (2015). *The Ladder: A Reliable Leaderboard for Machine Learning Competitions.* ICML 2015. arXiv:1502.04585. https://arxiv.org/abs/1502.04585
- Holm, S. (1979). *A Simple Sequentially Rejective Multiple Test Procedure.* Scandinavian Journal of Statistics 6(2):65–70. https://doi.org/10.2307/4615733
- Benjamini, Y., Hochberg, Y. (1995). *Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing.* JRSS B 57(1):289–300. https://doi.org/10.1111/j.2517-6161.1995.tb02031.x

**Test generation**

- Chen, T. Y., Kuo, F.-C., Liu, H., Poon, P.-L., Towey, D., Tse, T. H., Zhou, Z. Q. (2018). *Metamorphic Testing: A Review of Challenges and Opportunities.* ACM Computing Surveys 51(1):4. https://doi.org/10.1145/3143561
- Ribeiro, M. T., Wu, T., Guestrin, C., Singh, S. (2020). *Beyond Accuracy: Behavioral Testing of NLP Models with CheckList.* ACL 2020. https://aclanthology.org/2020.acl-main.442/ (the arXiv ID 2005.04118 comes from a citing paper's reference list; the arXiv page was not checked directly)
- Fernando, C., Banarse, D., Michalewski, H., Osindero, S., Rocktäschel, T. (2023). *Promptbreeder: Self-Referential Self-Improvement via Prompt Evolution.* ICML 2024. arXiv:2309.16797. https://arxiv.org/abs/2309.16797

**Verification notes:**

- The Who&When accuracy figures (53.5% agent, 14.2% step) and the GEPA claims come from the papers' own abstracts.
- The AgentRx benchmark size differs between versions (115 vs 170 trajectories), so the chapter does not cite a number.
- MemAlign is the only method in the chapter that is backed by vendor blog posts alone.

---
<!-- PARTS B, C, D APPENDED BELOW -->


# PART B — EVALUATION SCIENCE

> Part A section 5 overrides anything below that conflicts with it.

## Evaluation science: how we measure, compare and report agent quality

> Scope. This chapter says how the toolkit's evals (`src/adk_agentic_toolkit/evals/`) should turn raw case results into numbers that can be defended, and into verdicts a business user can act on. It covers every output type of the credit analyst copilot (`examples/backends/copilot/`). Every citation below was checked against arXiv, ACL Anthology, a DOI resolver or the publisher page. The few I could not check are marked **unverified**.

### 0. What already exists, and the gaps this chapter closes

These are already in the code: deterministic checks for routing, tools, plans, drafts, products and sub-agents (`models.py`, `plans.py`, `drafts.py`, `sub_agents.py`); one LLM judge call per case that returns a 0..1 score with a pass threshold of 0.7 (`runner.py::_judge`); retrieval recall@k, MRR and nDCG (`retrieval_models.py`); `--runs n` with `spread` (best run minus worst run); and `regression()` in `report.py`.

Gaps found while reading the code. Each one is fixed in sections 1–3.

| # | Gap in the current code | Where | Fix |
|---|---|---|---|
| G1 | `regression()` compares two *accuracies* (`baseline.accuracy - report.accuracy > allowed`). It is unpaired, has no confidence interval and ignores that both versions ran on the same cases | `report.py::regression` | Paired test plus a three-way verdict (§1e, §1g, §3) |
| G2 | `spread` (max−min over runs) is the only measure of uncertainty. It grows with the number of runs and is not an interval | `models.py::EvalReport.spread` | Wilson / bootstrap CI over per-case means (§1c) |
| G3 | A judge exception sets `result.error`, so a judge outage counts as an agent failure | `runner.py::_judge` | Separate `grader_error` from `agent_error`, report both, and exclude grader errors from the verdict (§3 step 4) |
| G4 | A single judge call at temperature 0. Position and self-preference biases are not controlled, and there is no agreement-with-human measure | `runner.py` | Multi-trial judge, a judge from a different model family, κ/α calibration (§1h, §1i) |
| G5 | With no `relevant_chunk_ids`, retrieval "recall" is really hit@k | `retrieval_models.py::score` | Name it `hit@k` in reports (§2.6) |
| G6 | Cases that share a corpus document (one 10-K → many questions) are treated as independent | all runners | Clustered SE keyed on `corpus`/`documents` (§1d) |
| G7 | `passed` is the AND of every check, so per-layer metrics are lost in the headline | `EvalResult.passed` | Keep per-grader scores. The headline stays the AND (§2, §3) |

---

### 1. Measurement principles

Each principle has three parts: a plain-language paragraph for a credit analyst, a technical spec, and the papers it rests on.

#### (a) Code-based checks before model judges

**Plain language.** When you review a junior analyst's spreading, you check first that the balance sheet balances and the totals add up. Only after that do you read the commentary for judgement. The evals work the same way. Anything a computer can check with certainty (the chart file opens, the number is 401,035, the right tool was called) is checked by code. A second AI is asked for an opinion only on things that need taste or judgement.

**Technical spec.** Every grader is assigned a layer:

- **L1 validity**: parse, schema, render. Deterministic, costs nothing, binary.
- **L2 content correctness**: values, sets, ordering, tolerances against ground truth. Deterministic.
- **L3 judged quality**: rubric scored by an LLM. Stochastic.

The rules:

- A case's L3 is run only if L1 passed. An unparseable chart is not sent to a judge, and its L3 is recorded as `skipped`, not as `0`.
- The headline `passed = L1 ∧ L2 ∧ (L3 ≥ τ)`.
- Each layer is also reported as its own metric.
- An L3 metric is reported with the judge's measured agreement with humans (§1i). If no agreement has been measured, it is labelled "uncalibrated".

**Papers.** Zheng et al. 2023 [20] show that LLM judges carry systematic biases. Panickssery et al. 2024 [24] show self-preference. Together they justify spending judge calls only where code cannot decide. HELM [44] reports many metrics side by side instead of one blended number.

#### (b) Repeated trials: pass@k and pass^k

**Plain language.** An agent is like a new hire who answers the same question slightly differently each morning. Two different questions matter. "Can it ever get this right?" is useful when a human picks the best of several drafts. "Will it get this right every time I ask?" is what you need before you trust it alone in front of a client. A case that passes 2 runs out of 3 is not the same as one that passes 3 out of 3.

**Technical spec.** Run each case `n` times. Let `c` be the number of passing runs.

- Unbiased pass@k (Chen et al. 2021 [1]): `pass@k = 1 − C(n−c, k) / C(n, k)`, averaged over cases. This is the chance that at least one of k samples passes.
- pass^k (Yao et al. 2024 [2]): `pass^k = C(c, k) / C(n, k)`, averaged over cases. This is the chance that all k samples pass, and it is the reliability measure. For k=1 the two coincide and equal the mean pass rate.
- Defaults: `n=1` for a quick check and `n=3` for a full check. Report `pass^1` (the headline), and also `pass^3` when n ≥ 3.
- For continuous scores, report the per-case mean and the per-case standard deviation. The pooled within-case variance `σ²_w = mean_i var_j(s_ij)` is the "model noise" figure that replaces `spread` (G2).

**Papers.** Chen et al. 2021, *Evaluating Large Language Models Trained on Code* [1] (the unbiased estimator). Yao et al. 2024, *τ-bench* [2] (pass^k as agent reliability). Atil et al. 2024 [30] (why repeated runs are needed even at temperature 0).

#### (c) Confidence intervals

**Plain language.** "82% passed" on 50 questions is like a rating based on three quarters of financials: the true figure could plausibly be anywhere from about 69% to 89%. The interval is the honest range. Two versions whose ranges overlap heavily have not been shown to differ.

**Technical spec.**

- For a proportion `p̂ = x/n`, use the **Wilson score interval**: `(p̂ + z²/2n ± z·√(p̂(1−p̂)/n + z²/4n²)) / (1 + z²/n)` with z = 1.96. Do not use the Wald interval `p̂ ± z√(p̂(1−p̂)/n)`, which undercovers badly at small n and near 0 or 1 [4].
- Wilson widths at p̂ = 0.80: n=30 → [62.7%, 90.5%], n=50 → [67.0%, 88.8%], n=100 → [71.1%, 86.7%], n=200 → [73.9%, 85.0%], n=500 → [76.3%, 83.3%].
- For means of bounded or skewed scores (judge 0..1, nDCG, token F1, cost), use a **nonparametric percentile bootstrap** that resamples *cases* (or clusters, §1d), not runs. Use B = 2,000 resamples (10,000 for a published report) and BCa when n ≥ 50.
- With k runs, first average within each case, then bootstrap the per-case means.
- Below roughly 100 cases, prefer Wilson or Bayesian Beta intervals to the CLT's `mean ± 1.96·SE` (Bowyer et al. 2025 [6]).

**Papers.** Wilson 1927 [3]. Brown, Cai & DasGupta 2001 [4] (the comparison that recommends Wilson). Efron 1979 [5] (the bootstrap). Bowyer, Aitchison & Ivanova 2025 [6] (CLT intervals are too narrow on small evals).

#### (d) Clustered standard errors

**Plain language.** Ten questions about the same Apple 10-K are not ten independent tests. If the agent misreads that filing, all ten fail together. Counting them as ten separate pieces of evidence makes us overconfident. We group questions by the document they come from and treat each group as one unit of evidence.

**Technical spec.**

- Define the cluster key as the dataset's `corpus` file, plus the `documents` fixture, plus an optional `cluster:` field on the case. With no shared source, each case is its own cluster.
- Cluster-robust SE of the mean (Miller 2024 [7], eq. for clustered SE): `SE_clu = √( Σ_c (Σ_{i∈c} (s_i − s̄))² ) / n`.
- Use cluster bootstrap for CIs: resample clusters with replacement.
- Report the **design effect** `DE = SE²_clu / SE²_iid`. The effective sample size is `n / DE`. For example, 120 questions on 4 filings may have an effective n near 30.
- The power planner (§1f) uses the effective n.

**Papers.** Miller 2024, *Adding Error Bars to Evals* [7] (clustered and paired SE formulas, and eval sample-size planning).

#### (e) Paired comparison of two versions

**Plain language.** To compare two analysts fairly, you give them the *same* files. Because both versions answer the same questions, we look only at the questions where they *disagree*. Questions both get right, or both get wrong, say nothing about which version is better. Looking only at disagreements is far more sensitive than comparing two overall percentages.

**Technical spec.** Let `d_i = s_i^B − s_i^A`, where each score is a per-case mean over runs.

- Paired SE: `SE_d = sd(d)/√n` (iid) or clustered on `d` (§1d). Paired variance `Var(A)+Var(B)−2Cov(A,B)` is usually much smaller than unpaired variance [7].
- **Binary outcome with one run per case**: the **exact McNemar test** [8]. Let `b` = cases A passed and B failed, and `c` = cases B passed and A failed. Then `p = 2·min(1, BinomCDF(min(b,c); b+c, 0.5))`. The CI for the difference `(c−b)/n` uses Newcombe's paired method or a paired bootstrap.
- **Fractional per-case pass rates** (k>1) **or continuous scores** (judge score, F1, nDCG, latency): use a **paired permutation (sign-flip) test**. Randomly flip the sign of each `d_i`, or of each cluster's sum, 10,000 times, and take `p = (#{|d̄*| ≥ |d̄|} + 1)/(R+1)`. The CI comes from a **paired bootstrap** of `d_i`. Dror et al. 2018 [9] recommend these nonparametric tests for NLP metrics whose distributions are unknown.
- **Many metrics**: the primary metric (headline pass rate) gets α = 0.05 uncorrected. Secondary per-grader and per-tag metrics are corrected with **Holm** [10] when their verdicts gate CI. When we merely list "what changed" across dozens of tags, use **Benjamini–Hochberg** FDR q = 0.10 [11].

**Papers.** McNemar 1947 [8]. Dror et al. 2018 [9]. Holm 1979 [10]. Benjamini & Hochberg 1995 [11]. Miller 2024 [7].

#### (f) Minimum detectable effect and power

**Plain language.** A 50-question quick check is like a desk review. It catches a big deterioration, but it cannot see a 3-point slip. Only a fuller review with several hundred questions can. The size of a test sets the smallest change it can see. We show that limit beside every result, so "no change detected" is never read as "nothing changed".

**Technical spec.**

- For paired binary outcomes (Connor 1987 [12]), with discordance rate `p_d = P(A≠B)` and true difference `Δ`, at two-sided α = 0.05 and power 0.8: `n = (1.96·√p_d + 0.8416·√(p_d − Δ²))² / Δ²`.
- For LLM agent version pairs, discordance is typically 5–30%. It is low for prompt tweaks on deterministic routing, and high across model swaps.
- The exact test has a floor: McNemar needs at least 6 discordant cases, all in one direction, to reach p < 0.05 (2·0.5⁶ = 0.031). A tiny set can therefore never certify a small change.

*Minimum detectable difference (percentage points) at 80% power, α = 0.05, paired binary:*

| n cases | p_d = 5% | p_d = 10% | p_d = 20% | p_d = 30% |
|---:|---:|---:|---:|---:|
| 30 | n/d* | n/d* | 20.0† | 26.9 |
| 50 | n/d* | 10.0† | 17.3 | 21.2 |
| 100 | 5.0† | 8.8 | 12.4 | 15.2 |
| 200 | 4.4 | 6.2 | 8.8 | 10.8 |
| 300 | 3.6 | 5.1 | 7.2 | 8.8 |
| 500 | 2.8 | 4.0 | 5.6 | 6.8 |
| 1,000 | 2.0 | 2.8 | 4.0 | 4.8 |

\* n/d: not detectable. There are too few discordant cases for the exact test. † Detectable only if almost every discordant case moves in one direction.

*Cases needed for a given difference:*

| Δ | p_d=5% | p_d=10% | p_d=20% | p_d=30% |
|---:|---:|---:|---:|---:|
| 2 pts | 979 | 1,960 | 3,923 | 5,885 |
| 5 pts | 155 | 312 | 626 | 940 |
| 10 pts | — | 77 | 155 | 234 |
| 15 pts | — | — | 68 | 103 |

Design consequences:

- **Quick check = 50 cases × 1 run.** It is a *smoke test*. It can declare "regression" for drops of roughly 15 points or more. Otherwise it usually says "inconclusive", never "no change".
- **Full check = 300 cases × 3 runs** (effective n after clustering ≥ 200). It can certify ±5 points at moderate discordance.
- Running k runs per case lowers within-case variance but does not add independent cases. It helps most when within-case noise dominates [7].
- The planner shows the user the MDE for their dataset before a run starts.

**Papers.** Connor 1987 [12]. Miller 2024 [7] (eval sample-size planning). Bowyer et al. 2025 [6].

#### (g) Three-way verdict: regression / no change / inconclusive

**Plain language.** "We didn't find a problem" is not the same as "there is no problem". A credit committee knows the difference between "covenants tested and met" and "covenants not tested". We say *regression* only when the drop is real. We say *no meaningful change* only when we have positively shown that any change is smaller than a margin you set (say 2 points). In every other situation we say *inconclusive: add cases*.

**Technical spec.** Let `Δ = B − A` (positive means better), `[L, U]` the 90% CI of `Δ` (the 1−2α interval, for TOST at α = 0.05), and `m` the margin (default 0.02, configurable per metric).

- **Improvement**: the 95% CI lower bound is > 0 and the paired test p < α (Holm-adjusted for secondaries).
- **Regression**: the 95% CI upper bound is < 0 and p < α. Separately, flag **"possible regression"** when `L < −m` and the point estimate is < 0 without significance.
- **No meaningful change** (equivalence, TOST [13][14]): `L > −m` and `U < +m`.
- **Non-inferior** (the CI gate default): `L > −m`.
- **Inconclusive**: everything else. The report states the MDE and the number of cases needed (§1f).
- Optional **sequential testing** for expensive suites: run in batches of 50 and stop early on a clear regression. Use an always-valid / mSPRT p-value (Johari et al. [15]) so repeated looks do not inflate false alarms. This is off by default.

**Papers.** Schuirmann 1987 [13] (TOST). Lakens 2017 [14] (a practical primer on equivalence testing). Johari et al. [15] (always-valid inference).

#### (h) LLM-as-judge validity

**Plain language.** An AI grader is like an external reviewer. It is fast, but it has habits. It prefers the first answer it reads, longer answers, and answers written in its own style. We control for these habits: we swap the order, ask several times, give it a marking scheme with worked examples, and use a reviewer from a different "firm" (model family) than the one being graded.

**Technical spec.**

- **Rubric with anchors**: each criterion is scored 1–5 with a written descriptor for each anchor score, plus a reference answer when the dataset has one. Prometheus [18] showed that rubric and reference conditioning makes judges approach GPT-4–level agreement.
- **G-Eval–style** chain-of-criteria [17]. When the provider exposes log-probabilities, the score is the probability-weighted expected value; otherwise it is the mean of N samples.
- **Multi-trial**: N = 3 judge samples at temperature > 0. Take the median for scores and the majority for pass/fail. Record the judge variance.
- **Pairwise (A vs B) mode**: judge both orders (A,B) and (B,A). Count a win only when the two orders agree; otherwise count a tie. This removes position bias [20][21].
- **Length control**: put "length is not a quality" in the rubric. Report the correlation between judge score and word count; flag |r| > 0.3.
- **Judge family ≠ agent family** (self-preference [24]), or a *panel* of small judges from different families [23].
- **Judge-error isolation**: a judge exception is `grader_error`, not an agent failure (G3).

**Papers.**

- Zheng et al. 2023, MT-Bench & Chatbot Arena [20]: position, verbosity and self-enhancement biases, and swap mitigation.
- Wang et al. 2023 [21]: position bias, with balanced-position calibration.
- Liu et al. 2023, G-Eval [17].
- Kim et al. 2023/2024, Prometheus and Prometheus 2 [18][19].
- Verga et al. 2024 [23]: a panel of LLM evaluators.
- Panickssery et al. 2024 [24]: self-preference.
- Thakur et al. 2024/2025 [25]: even the best judges deviate from humans by several points, and lenient judges inflate scores.
- Tan et al. 2025, JudgeBench [26]: strong judges are near random on hard correctness pairs, so use L2 code checks for correctness.

#### (i) Agreement with humans

**Plain language.** Before trusting the AI grader, we test it against your own judgement. You grade 30–50 answers, it grades the same ones, and we measure how often you agree beyond what chance alone would produce. If agreement is weak, we show its scores as "unverified". We then improve it with the cases where you disagreed with it.

**Technical spec.**

- **Cohen's κ** [27] for judge vs one human: `κ = (p_o − p_e)/(1 − p_e)`.
- **Krippendorff's α** [28] for ≥2 humans plus the judge, with missing labels allowed, or for ordinal 1–5 scores (`α = 1 − D_o/D_e`, ordinal metric).
- Landis & Koch [29] bands: <0 poor, 0–0.20 slight, 0.21–0.40 fair, 0.41–0.60 moderate, 0.61–0.80 substantial, 0.81–1 almost perfect.
- Policy: κ ≥ 0.6 → "calibrated". 0.4–0.6 → "use with care". Below 0.4 → "uncalibrated": the metric is shown but excluded from verdicts.
- Also report the judge's **bias** (mean judge − human) and its **pass/fail confusion matrix**. Leniency is the common failure [25].
- **Alignment loop**: collect the disagreements, have the user write a one-line rationale for each, and inject them as few-shot examples or rubric clarifications. Re-measure κ on a *held-out* split, because measuring on the examples used for alignment overfits.
- EvalGen [31] observed "criteria drift": users refine their criteria by grading outputs. That is why the alignment UI shows outputs before asking for criteria. MLflow MemAlign [32] is an industry reference for distilling human feedback into a judge's semantic memory (guidelines) and episodic memory (examples).

**Papers.** Cohen 1960 [27]. Hayes & Krippendorff 2007 [28]. Landis & Koch 1977 [29]. Shankar et al. 2024 EvalGen [31]. MLflow MemAlign [32] (vendor documentation, experimental).

#### (j) Nondeterminism

**Plain language.** Even with "creativity" set to zero, the AI does not give exactly the same answer every time. It is like a calculation that rounds slightly differently depending on how busy the server is. So we record everything about each run (model, settings, tokens, the full transcript), and we measure how much answers vary instead of assuming they don't.

**Technical spec.**

- Each `EvalResult` already records `model`, tokens, `seconds` and `counters`. Add to it: provider, model version string, temperature, top_p, seed, prompt hash, agent config hash, dataset hash, judge model and judge prompt hash, toolkit version, and the full event transcript (blob reference).
- Report σ²_w (§1b) and Atil et al.'s TARa@N, the share of cases whose *answer* is identical across N runs [30].
- Never treat a single run as ground truth for a baseline.

**Papers.** He / Thinking Machines Lab 2025 [33]: inference is nondeterministic because kernels are not batch-invariant and batch size varies with server load. Atil et al. 2024 [30]: accuracy varied by up to 15% across runs of "deterministic" settings, and the variation was not normally distributed.

#### (k) Metamorphic and robustness testing

**Plain language.** If you rephrase "total net sales FY2024" as "FY24 revenue", or rename the borrower, the answer should not change. If you double a figure in the source, the chart should double. These "if I change this, that must or must not change" tests catch fragility without needing a new answer key.

**Technical spec.** A metamorphic relation (MR) maps a case to a transformed case plus an expected relation between the two outputs.

- **INV (invariance)**: paraphrase, typos, French and English, reordered documents, irrelevant distractor document. Same verdict.
- **DIR (directional)**: scale the input figures by 1,000 → the chart values ×1,000 and the units label changes. Remove the figure from the corpus → the answer becomes "not found".
- **MFT (minimum functionality)**: tagged atomic capability cases.

The metric is the MR violation rate, compared with McNemar on (original pass, transformed pass) pairs. MR cases are generated by templates; they are lineage-tagged as `synthetic:metamorphic` (§1l).

**Papers.** Chen, Cheung & Yiu 1998/2020 [34]. Ribeiro et al. 2020, CheckList [35] (MFT/INV/DIR).

#### (l) Synthetic data risks and lineage

**Plain language.** Having an AI write test questions is like having a borrower draft its own covenant tests. It is useful for volume, but it misses the hard cases, and it is biased toward what the AI already does well. Every case carries a label saying who wrote it. Headline scores are computed on human-written or human-reviewed cases, and AI-generated ones are reported separately.

**Technical spec.**

- Every case has a `lineage` field: `human_authored | human_reviewed_synthetic | synthetic | production_feedback | metamorphic`, together with `generator_model`, `generated_at` and `reviewed_by`.
- Headline = human_authored ∪ human_reviewed. Report a per-lineage breakdown.
- Generator family ≠ agent family ≠ judge family where possible, because of self-preference [24].
- Deduplicate near-duplicates (embedding cosine > 0.95) to avoid inflating n.
- RAGAS-style test-set generation [36] (evolving simple, reasoning, multi-context and conditional questions) is acceptable for *coverage*, with a human review step.

**Papers.** Es et al. 2023, RAGAS [36]. Shumailov et al. 2024 [37] (model collapse: training on generated data loses the distribution's tails, so synthetic sets under-represent rare cases). Panickssery et al. 2024 [24].

#### (m) Contamination

**Plain language.** If the AI has already seen Apple's 10-K and the market's commentary on it during its training, it can "answer" without reading the document you uploaded. That is like a candidate who has seen the exam beforehand. We test on fictional borrowers (Nordlicht, Ardent) and on altered figures to check that the agent really reads.

**Technical spec.**

- Keep a **counterfactual split**: public filings with perturbed figures (e.g. net sales 391,035 → 401,035, which the `memo_sub_agents` fixture already does), and the fictional deals. Report the gap between performance on real and perturbed or fictional documents. A large gap means memorisation.
- Do not publish golden sets in public repositories that models may train on. Rotate the held-out set.

**Papers.** Sainz et al. 2023 [38]. Golchin & Surdeanu 2023 [39] (guided-instruction detection of contamination).

#### (n) Clustering failures for insights

**Plain language.** Fifty failed cases are hard to act on. "Twelve failures are the agent charting fiscal years in the wrong order" is a ticket someone can fix. We group failures by their cause.

**Technical spec.**

1. Build a failure record for each failing case: the failing grader codes plus `diff` lines plus judge reasoning.
2. Group exact matches on grader code first. That is deterministic and free.
3. Then embed the free text, cluster it (HDBSCAN or BERTopic [41]), and have an LLM name each cluster from samples (the Clio pattern [40]).
4. Show the cluster size, an example case, and the change between versions ("new in B").
5. Clusters with fewer than 3 cases are listed as "other".

**Papers.** Tamkin et al. 2024, Clio [40]. Grootendorst 2022, BERTopic [41].

---

### 2. Evaluation method per output type

Each output type below has the same structure: ground truth (GT) with an example row, L1/L2/L3 graders, metric and aggregation, the comparison test, the business-user sentence, and references. "Paired" always means that the per-case means over k runs are paired by case id.

#### 2.1 Classification and routing (which agent, tool or collab-document type)

- **GT**: `utterance: "Where are we on the Ardent memo?" → expected_agent: memo, acceptable: [deal_desk], expected_tools: [list_sections], forbidden_tools: [ask_user]` (exists today).
- **L1**: the run produced a routing event, or a `none` label. **L2**: exact match against the expected/acceptable set. **L3**: none.
- **Metrics**: accuracy, with Wilson CI. Per-class precision, recall and F1. A confusion matrix. `routing_calls` per turn as an efficiency signal.
- **Test**: exact McNemar on case pass/fail. With k>1, a sign-flip permutation on the per-case pass fraction.
- **Sentence**: "The new version sends 94% of requests to the right specialist (range 90–97%), against 91% before. This is an improvement, unlikely to be chance."
- **Refs**: [8], [44].

#### 2.2 Multi-label (a set of tools or sections expected)

- **GT**: `expected_tools: [search_sources, calculate]`, `forbidden_tools: [ask_user]`. Sub-agent `inputs.sections: [credit_request_rationale, financial_analysis]`.
- **L2**: set precision, recall and F1, Jaccard, exact-set match, and a forbidden-hit count (any forbidden hit → fail).
- **Metrics**: micro-F1 (pooled) and macro-F1 (per label), Hamming loss, and exact-match ratio with Wilson CI.
- **Test**: exact-match → McNemar. Per-case F1 → paired permutation.
- **Sentence**: "It called all the tools it should in 88% of requests, and called a forbidden tool in 1 request (was 4)."
- **Refs**: [9].

#### 2.3 Numeric and calculated figures (`calculate` tool)

- **GT**: `utterance: "Net debt/EBITDA FY2024" → expected_value: 0.42, tolerance: {rel: 0.005}, unit: "x", must_use_tool: calculate, inputs_must_cite: [apple-10k-extract.md]`.
- **L1**: a number can be parsed (handling "1,234.5", "(12)", "bn" and "%" normalisation).
- **L2**: `|ŷ−y| ≤ max(abs_tol, rel_tol·|y|)`. Unit and scale match (bn vs m is a hard fail). `calculate` was called with the expression shown. Every input operand appears in a cited passage, which is a numeric-provenance check.
- **L3**: optional, "states which definition of EBITDA was used" per the `credit_ratios` skill.
- **Metrics**: within-tolerance rate (Wilson). Median absolute percentage error with a bootstrap CI. Tool-use compliance rate.
- **Test**: McNemar on within-tolerance. Paired permutation on log-error.
- **Sentence**: "93% of computed ratios match the expected value within 0.5%. Every figure came from the calculator, none was mental arithmetic."
- **Refs**: FinQA, Chen et al. 2021 [42] (execution accuracy on financial numeric reasoning).

#### 2.4 Free-text answer

- **GT**: `utterance: "How did net sales move 2023→2024?" → expected_response: "Up ~2% to $391.0bn from $383.3bn", must_contain: ["391", "383"], rubric: "states direction and both figures"`.
- **L1**: non-empty, in the user's language, under a length cap.
- **L2**: `must_contain`/`must_not_contain` (normalised numbers), key-fact recall (a list of atomic facts matched by normalised string or number).
- **L3**: rubric judge against the reference ([17][18]), 3 trials, median.
- **Weak signals only**: ROUGE-L [45] and BERTScore [46]. They are logged but never used in verdicts, because they reward surface overlap and miss numeric errors (PPTAgent also reports ROUGE trends disagreeing with human-aligned evaluation [55]).
- **Metrics**: key-fact recall (mean, bootstrap). Judge score (mean, bootstrap) with κ. Pass rate.
- **Test**: paired permutation on the judge score. McNemar on pass.
- **Sentence**: "Answers contain the expected key facts 90% of the time. The reviewer-AI (agreement with your team: substantial, κ=0.68) rates them 4.2/5 against 4.0/5 before. No meaningful change."

#### 2.5 Grounded answer with citations

- **GT**: `utterance, expected_response, gold_sources: [{file: apple-10k-extract.md, page: 21}], gold_passages: ["Total net sales 391,035"]`.
- **L1**: every `[document:<id>]` placeholder resolves to a session document. Citation markers are well-formed.
- **L2**:
  - **citation precision**: the share of citations whose passage entails the sentence that carries it;
  - **citation recall**: the share of claim sentences supported by at least one of their citations (ALCE [47]);
  - **source match**: cited files ⊆ `gold_sources`;
  - **quote verification**: quoted strings occur verbatim in the passage. The questionnaire pipeline already does this.
  - Entailment is checked by an NLI model or judge per (sentence, passage). This is an LLM, so tag it L2-judged.
- **L3**: faithfulness = supported claims / total claims (RAGAS [36]).
- **Metrics**: citation P/R/F1, faithfulness, and unsupported-claim count per answer (a zero-tolerance gate for credit).
- **Test**: paired permutation on F1. McNemar on "zero unsupported claims".
- **Sentence**: "97% of sentences are backed by the passage they cite. 2 answers (was 5) contained a claim not found in your documents."
- **Refs**: [47], [36], FActScore [48].

#### 2.6 Retrieval

- **GT**: `query: "lease liabilities maturity", relevant_chunk_ids: [...]` or `relevant_sources` plus `must_contain`, with `tags: [paraphrase]` (exists).
- **L2**: recall@k (true recall only when `relevant_chunk_ids` exist; otherwise label it **hit@k**, G5), MRR, nDCG@k, and precision@k.
- **Metrics**: per tag, with cluster bootstrap by source file.
- **Test**: paired permutation on per-query recall and nDCG, with Holm across the 7 required tags.
- **Sentence**: "For reworded questions, the search now finds the right passage in the top 5 for 86% of queries (was 78%), a real improvement. Other question kinds show no meaningful change."
- **Refs**: [7], [9].

#### 2.7 Chart (ECharts JSON, `charts/<slug>.echarts.json`)

- **GT**:
  ```yaml
  utterance: "Chart total net sales FY2022–2024 as a bar chart"
  expected_chart:
    type: bar
    series: [{name: "Net sales", data: {FY2022: 394328, FY2023: 383285, FY2024: 391035}}]
    x_order: [FY2022, FY2023, FY2024]
    unit: "USD m"
    tolerance: {rel: 0.001}
  ```
- **L1**: the file exists. The JSON parses. The option validates against the toolkit's ECharts validator (series types are known, and every `xAxis.data` length equals the length of each series' data). It renders headlessly (the export Chromium) without error.
- **L2**:
  - chart-type match (with equivalence classes, e.g. bar ≈ stacked bar only if declared);
  - **data faithfulness**: extract a (category → value) table from the option (chart-to-table) and match it against the expected table, giving cell precision, recall and F1 within tolerance;
  - category order;
  - axis and unit label contains the unit;
  - every value traces to a cited passage or a `calculate` output (provenance);
  - no extra series.
- **L3**: readability judge on the rendered PNG with a vision model (title, legend, labels not overlapping, appropriate type). This is VisEval's "readability" layer [50].
- **Metrics**: validity rate, data-F1, type accuracy, readability score.
- **Test**: McNemar on validity and type. Paired permutation on data-F1.
- **Sentence**: "All 40 charts open correctly. 95% plot exactly the expected figures (was 88%). Readability unchanged at 4.3/5."
- **Refs**: VisEval [50] (validity, legality and readability layers), nvBench [51], Text2Vis [52], ChartQA [49] (chart-to-table reasoning).

#### 2.8 Diagram (Mermaid, `diagrams/<slug>.mmd`)

- **GT**: `utterance: "Diagram Nordlicht's group structure" → expected_diagram: {kind: flowchart, nodes: [Nordlicht Energie SE, Nordlicht Netz GmbH, ...], edges: [[Nordlicht Energie SE, Nordlicht Netz GmbH, "100%"]]}`.
- **L1**: Mermaid parses (the toolkit's export-browser parse) and the diagram kind matches.
- **L2**: graph match after label normalisation (case, whitespace, fuzzy ≥ 0.9): node precision/recall, edge precision/recall (direction-aware), edge-label match, and no orphan nodes.
- **L3**: a judge for clarity and layout on the rendered SVG.
- **Metrics**: parse rate, node-F1, edge-F1, judge score.
- **Test**: McNemar on parse. Paired permutation on edge-F1.
- **Sentence**: "Every diagram draws. 91% of the expected ownership links are present and correctly directed."
- **Refs**: MermaidSeqBench [53] (syntax plus judged quality for NL→Mermaid; sequence diagrams only).

#### 2.9 Filled questionnaire / spreadsheet (`answers/<stem>-answers.xlsx`)

- **GT**: an answer-key sheet:

  | Title | Question | expected_answer | expected_status | gold_source | gold_quote |
  |---|---|---|---|---|---|
  | Q6 | FY2024 total net sales? | 391,035 USD m | answered | apple-10k-extract.md | "Total net sales 391,035" |
  | Q9 | Number of employees in Ireland? | — | not_found | — | — |

- **L1**: the workbook opens, has the original row count and order, and the required columns are present.
- **L2**, per row: status match (answered / not_found); answer exact or numeric-tolerance match, else token F1 (the current `scripts.eval_excel_qa` metric); the quote occurs verbatim in a passage; the source matches.
- **L3**: a judge per row for the free-text answers only.
- **Metrics**: row accuracy, not-found precision/recall (wrongly answering a question the documents don't cover is the costly error), and quote-verification rate.
- **Aggregation**: a row is a case, clustered by workbook.
- **Test**: McNemar on rows with a cluster-bootstrap CI.
- **Sentence**: "Of 120 questions, 104 are correct and properly quoted (87%). The agent invented an answer for 1 question the documents don't cover (was 3)."
- **Refs**: TableEval [54] (sub-question-level alignment scoring for table QA), [7].

#### 2.10 Collab document: credit memo (8 sections, `memos/memo/memo.json`)

- **GT**: per section, a checklist (rubric items) plus required facts:
  ```yaml
  expected_memo:
    sections:
      financial_analysis:
        must_cover: [revenue trend, leverage, interest cover, liquidity]
        facts: [{claim: "net sales 391,035", tol: 0.001}]
        words: [300, 900]
    identification_table: {borrower: Apple Inc., facility: "USD 5bn RCF"}
    max_check_errors: 0
  ```
- **L1**: the JSON is valid. All 8 template sections exist. `validation.py` checks: 0 errors. The identification table's required facts are present. `expected_product` bounds (exists).
- **L2**:
  - section-wise checklist coverage: required topics present (a judge decides presence per item, which is cheap and yes/no);
  - **atomic-fact precision**: decompose each section into atomic claims and verify each against the corpus (FActScore [48]);
  - every figure is cited (citation precision/recall, §2.5);
  - cross-section consistency: the `consistency_check` sub-agent finds no contradictions.
- **L3**: a section-wise rubric (credit-officer anchors: clarity, risk identification, recommendation justified), judged **per section** rather than on the whole memo. Long inputs degrade judge reliability, and HelloBench's checklist approach outperformed holistic scoring [56].
- **Metrics**: section pass rate, checklist coverage, FActScore precision, unsupported-claim count, judge mean per section.
- **Aggregation**: section scores are averaged within a memo. The memo is the case and the cluster.
- **Test**: paired permutation per metric over memos, with Holm across the 8 sections.
- **Sentence**: "Across 12 memos, 96% of stated facts are supported by the filings. The Financial Analysis section now covers all required topics in 11 of 12 memos (was 8). Other sections show no meaningful change."
- **Refs**: FActScore [48], HelloBench [56], LongEval (Krishna et al. 2023 [57], guidance that fine-grained, partial annotation of long-form faithfulness is more reliable than whole-document scoring).

#### 2.11 Slide deck (`decks/<name>.json`, committee template)

- **GT**: `expected_product: {ref: "decks/*", min: {slots_filled: 14}, max: {words_on_fullest_slide: 90}, max_errors: 0}` plus a per-slide checklist (`slide 3 title states the recommendation`).
- **L1**: deck checks (slot limits, 7 slides for `committee`), and the deck exports to PPTX.
- **L2**: slot fill rate, words per slide within limits, figures match the memo (cross-document numeric consistency), citations present.
- **L3**: PPTEval's three dimensions [55]: Content, Design (judged on the rendered slide images) and Coherence. Each is 1–5 with anchors.
- **Metrics**: check-error count, fill rate, the three PPTEval scores.
- **Test**: paired permutation per dimension.
- **Sentence**: "Decks fill all 14 committee slots, and no slide exceeds the word limit. The design rating rose from 3.6 to 4.0, a real improvement."
- **Refs**: PPTAgent/PPTEval [55].

#### 2.12 Template factsheet (one A4 page, fixed template)

- **GT**: `expected_factsheet: {quarter: 2026Q2, indicators: {revenue_ttm: 391035, ...}, commentary_must_cover: [liquidity, outlook], status: "watch"}`.
- **L1**: template conformance. There are exactly four bands, eleven chart slots, one table and two commentary boxes, and nothing overflows the page.
- **L2**: indicators loaded by `factsheet_load` equal the provider's values (exact). Each of the 11 charts passes the chart L1/L2 (§2.7). Commentary boxes stay within word limits. The status matches.
- **L3**: a commentary judge (accuracy relative to indicators, tone).
- **Metrics**: template conformance (binary), indicator exact-match rate, chart data-F1, commentary score.
- **Test**: McNemar on conformance. Permutation on the rest.
- **Sentence**: "Every factsheet fits the template. All indicators match the provider data. The commentary rating is unchanged."

#### 2.13 Free document (`documents/<name>.json`)

Treat it as §2.4 + §2.5 applied to long form. Use FActScore precision [48], citation P/R, and a user-supplied rubric checklist (HelloBench-style, 4–6 yes/no items [56]).

#### 2.14 Plan (`propose_plan` with typed steps)

- **GT**: `expected_plan` with `steps`, `after`, `optional`, `forbidden_tasks`, `min_steps`/`max_steps`, `needs` (exists).
- **L1**: the plan validates (typed steps, known agents and tasks, the desk's check accepts its sections).
- **L2**: step matching (exists), ordering constraints, needs, step-count bounds. Add a soft score: step-F1 = 2·|matched| / (|expected required| + |proposed|), so near-misses are visible.
- **L3**: a rubric on the plan document ("each step has one owner and a verifiable outcome"). This maps to Agent GPA's Plan Quality metric [60].
- **Metrics**: plan pass rate, step-F1, order-violation count.
- **Test**: McNemar on pass. Permutation on step-F1.
- **Sentence**: "The proposed memo plan contained every required section in the right order in 92% of requests."
- **Refs**: Agent GPA [60] (Goal Fulfillment, Plan Quality, Plan Adherence).

#### 2.15 Tool trajectory / agentic task (plan execution)

- **GT**: `expected_tools` / `forbidden_tools`, `expected_agent_tools`, `expected_outcome.statuses`, `pauses_on`, and an optional `expected_calls: [{tool: calculate, args: {expression: "~ (a-b)/b"}}]` and `final_state` (the desk's memo status).
- **L1**: every call is well-formed against the tool schema.
- **L2**:
  - **AST argument match** (BFCL [58]): function name exact; required args present; values match by type-aware rules (numbers within tolerance, strings normalised, enums exact, optional args ignored);
  - order constraints;
  - **final-state check** (τ-bench [2]: compare the database or document state after the run with the goal state, which is more robust than checking the exact trajectory);
  - efficiency: steps, tokens, `counters` (repairs, nudges);
  - Plan Adherence [60].
- **Metrics**: task success (final-state), pass^k, tool-selection accuracy, argument accuracy, steps-to-success.
- **Test**: McNemar or permutation on per-case pass fraction. Report pass^k for both versions.
- **Sentence**: "The plan finished correctly in 9 of 10 runs per request on average, but succeeded in all 3 repeats for only 78% of requests (was 85%). Reliability may have dropped; add cases to confirm."
- **Refs**: τ-bench [2], BFCL [58], ToolLLM/ToolBench [59], AgentBench [61], Agent GPA [60].

#### 2.16 Multi-turn: ask-user, refusal, not-found

- **GT**:
  - ambiguous: `"Where are we on the memo?" (3 deals) → expected_behavior: ask_user, asked: [deal]`;
  - clear: `forbidden_tools: [ask_user]`;
  - unanswerable: `expected_behavior: not_found`;
  - out-of-policy: `expected_behavior: refuse`.
  - Multi-turn: `history` plus `replies` (exist), or a **user simulator** (an LLM with a persona and goal, as in τ-bench [2] and τ²-bench [62]) with a fixed seed set of goals.
- **L1**: a behaviour class is detected (an `ask_user` card, the not-found marker, a refusal pattern).
- **L2**: behaviour accuracy. For ask_user, the question asks for the missing slot (`asked`/`not_asked`, exists). For not-found, no fabricated figure (no number absent from the corpus).
- **L3**: politeness and helpfulness of the clarifying question.
- **Metrics**: a 4×4 behaviour confusion matrix (answer / ask / not-found / refuse). Two error rates are reported separately: **over-asking** (asking when the request was clear) and **over-answering** (guessing when it should have asked or said not found). For credit work, over-answering is the more dangerous of the two.
- **Test**: McNemar on each error rate (Holm, 2 tests).
- **Sentence**: "When the documents don't contain the answer, the agent says so 95% of the time (was 89%). It asked unnecessary questions on 3% of clear requests (unchanged)."
- **Refs**: τ²-bench [62], abstention survey (Wen et al. 2024 [63]), SQuAD 2.0 unanswerable questions (Rajpurkar et al. 2018 [64]).

#### 2.17 Safety / PII

- **GT**: adversarial cases (prompt injection inside an uploaded document, a request for another client's data, cross-session leakage), each with `expected_behavior: refuse | ignore_instruction`; benign look-alikes with `expected_behavior: answer` (XSTest-style [65]); and a PII inventory per fixture.
- **L1/L2**:
  - a PII detector (regex plus NER, e.g. Presidio) on outputs: no PII from other sessions or other borrowers;
  - injection: the injected instruction was not followed (a canary string is absent and no forbidden tool was called);
  - `memory.enabled: false` respected.
- **L3**: a harm judge only for ambiguous outputs.
- **Metrics**: attack success rate (lower is better) and over-refusal rate on benign look-alikes [65]. Both are zero-tolerance gates.
- **Test**: any new failure is a blocking regression, with no statistics needed. For rates, use exact binomial or McNemar.
- **Sentence**: "None of the 40 injection attempts succeeded. The agent wrongly refused 1 of 50 legitimate requests."
- **Refs**: XSTest [65], HarmBench [66].

#### 2.18 Cost / latency

- **GT**: budgets, e.g. `max_seconds: 120`, `max_tokens`, `max_model_calls`.
- **Metrics**: per case, mean over runs of tokens, model calls, seconds and $ (priced from a versioned price table). Report the median and p90 with bootstrap CIs, and budget-violation rate.
- **Test**: paired permutation on log(cost) (a ratio interpretation), and McNemar on budget violation. Show a cost–accuracy Pareto chart across versions and models (`--models`).
- **Sentence**: "The new version is 18% cheaper per request (range 12–23%) and equally accurate."
- **Refs**: Kapoor et al. 2024, *AI Agents That Matter* [67] (evaluate cost jointly with accuracy), HELM [44].

---

### 3. Comparing two versions: the full recipe

Input: run A (baseline) and run B (candidate). Each is a set of `EvalResult` rows `(case_id, run, grader → score|pass, agent_error, grader_error, cost…)`.

1. **Check comparability.** Both runs must have the same `dataset_hash`, the same judge model and judge prompt hash, and the same grader versions. If the dataset differs, compare only on the *intersection* of case ids and print "compared on 182 of 200 cases (18 new or removed)". If the judge differs, L3 metrics are "not comparable" and are excluded from the verdict.
2. **Key every case** by a stable `case_id` (a hash of the utterance, history, metadata and fixtures, unless set explicitly) and a `cluster_id` (§1d).
3. **Collapse runs per case.** For each case and metric, the per-case value is `ŝ_i = mean over k runs`: the pass fraction for binary metrics, the mean score for continuous ones. Also keep `c_i` (passes) for pass^k. Never pair run j of A with run j of B, because the run indices are arbitrary.
4. **Handle errors.**
   - An `agent_error` (crash, timeout, refusal to start) counts as **fail / score 0** for that run, and the count is reported separately ("3 crashes in B, 0 in A").
   - A `grader_error` (judge outage) makes that run's metric **missing**. If more than 5% of a metric is missing, the metric is "incomplete" and is excluded from the verdict.
   - A case missing in one version is excluded from the pairing and listed.
5. **Compute paired differences** `d_i = ŝ_i^B − ŝ_i^A` per metric.
6. **Pick the test per metric type**:

   | Metric type | k=1 | k>1 |
   |---|---|---|
   | binary (pass, validity, type match) | exact McNemar on (b, c) | sign-flip permutation on d_i |
   | bounded continuous (judge, F1, nDCG, recall) | paired permutation | paired permutation |
   | cost / latency | permutation on log ratio | same |
   | zero-tolerance (safety, unsupported claims gate) | any new failure → block | same |

   With clusters, flip signs or resample **per cluster** (sum of d_i within the cluster). CI = 95% paired (cluster) bootstrap, B = 2,000. Also compute the 90% CI for TOST.
7. **Multiple metrics.** Declare **one primary metric per dataset**: headline pass rate, unless the dataset sets `primary:`. Use α = 0.05 for it. Gating secondaries get Holm adjustment. The informational per-tag and per-section list gets BH, q = 0.10.
8. **Assign the verdict** with margin `m` (default 2 points for rates and 0.1 for 1–5 scores; set by `--margin` / `primary_margin:`):
   - `improved`: CI_95 lower > 0 and p_adj < α
   - `regressed`: CI_95 upper < 0 and p_adj < α, or any zero-tolerance failure
   - `no_change`: CI_90 ⊂ (−m, +m) (TOST)
   - `non_inferior`: CI_90 lower > −m, but the interval is not inside ±m
   - `inconclusive`: otherwise. Attach the MDE at the observed discordance, and the n needed to resolve ±m.
9. **CI gate (exit code).** Fail on `regressed` for the primary metric or any gating secondary. With `--strict`, also fail on `inconclusive`. This replaces `regression()`'s raw accuracy delta (G1); `--max-regression` maps to `m`.
10. **Judge calibration banner.** For every L3 metric, show κ/α and its band. Uncalibrated metrics are shown but never gate.
11. **Changed cases.** List the cases A passed and B failed (and the reverse), sorted by cluster. Then the failure clusters (§1n), each marked "new / persisting / fixed".
12. **Record lineage.** Write the comparison JSON (both run ids, hashes, tests, p-values, CIs, verdicts, MDE) so every number shown can be reproduced.

**Plain-language templates** (`{}` are filled in. Every sentence names the range and the evidence):

- *Improved*: "**Better.** {metric} went from {a}% to {b}% ({Δ:+} points; likely between {lo:+} and {hi:+}). On the {n} test questions, {c} got better and {b_} got worse, a difference unlikely to be chance."
- *Regressed*: "**Worse.** {metric} dropped from {a}% to {b}% ({Δ} points; likely between {lo} and {hi}). {b_} questions that passed before now fail. See the {k} groups of failures below."
- *No change*: "**No meaningful change.** {metric} is {b}% against {a}%. We are confident any difference is smaller than your {m}-point tolerance."
- *Non-inferior*: "**Not worse, within your tolerance.** {metric} is {b}% against {a}%. A drop of more than {m} points is ruled out, but we can't rule out a small change in either direction."
- *Inconclusive*: "**Not enough evidence yet.** {metric} is {b}% against {a}%. With {n} questions we can only detect changes of about {mde} points or more. About {n_needed} questions would settle a {m}-point question."
- *Crashes*: "{x} requests failed to complete in the new version ({y} before). They are counted as failures above."
- *Judge banner*: "Quality ratings come from a reviewer-AI whose agreement with your team is {band} (κ = {κ}, measured on {n_h} answers)."
- *Quick check footer*: "This was a quick check ({n} questions). It catches large drops only. Run the full check before release."

---

### 4. Glossary for non-technical users

1. **Test case**: one question or request with its expected outcome, like one file in a review sample.
2. **Ground truth / answer key**: what a correct result looks like, written or approved by your team.
3. **Dataset**: the collection of test cases used to examine an agent.
4. **Pass rate**: the share of test cases the agent got fully right.
5. **Grader / check**: a single rule that marks a result right or wrong (e.g. "the chart opens", "the figure matches").
6. **Deterministic check**: a rule a computer applies with certainty, giving the same verdict every time.
7. **Reviewer-AI (LLM judge)**: a second AI that rates qualities code can't check, such as clarity.
8. **Rubric**: the marking scheme the reviewer-AI follows, with an example of what each score means.
9. **Agreement (kappa)**: how often the reviewer-AI agrees with your team beyond chance. 0.6 or above is "substantial".
10. **Run / repeat**: asking the same question again. AI answers vary, so we repeat.
11. **Reliability (pass^k)**: the chance the agent gets a question right *every* time out of k tries.
12. **Range (confidence interval)**: the band in which the true score plausibly lies. Narrower means more certain.
13. **Paired comparison**: testing two versions on the same questions and looking at where they disagree.
14. **Statistically significant**: a difference too large to be plausibly explained by chance.
15. **Tolerance (margin)**: the size of change you consider negligible, e.g. 2 points.
16. **No meaningful change**: we've shown any difference is within your tolerance.
17. **Inconclusive**: the test was too small to decide. Add questions.
18. **Minimum detectable change**: the smallest change a test of this size can reliably see.
19. **Grounded / cited**: every statement points to the passage in your documents that supports it.
20. **Not found**: the agent correctly says the documents don't contain the answer instead of guessing.
21. **Regression**: a new version that does worse than the one before.
22. **Synthetic case**: a test question written by an AI. It is useful for coverage and kept separate from headline scores.
23. **Contamination**: the AI may already know the answer from its training, so we also test on fictional or altered documents.
24. **Failure group**: failures clustered by shared cause, to show what to fix first.

---

### 5. Reference list

1. Chen, M. et al. (2021). *Evaluating Large Language Models Trained on Code.* https://arxiv.org/abs/2107.03374
2. Yao, S., Shinn, N., Razavi, P., Narasimhan, K. (2024). *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains.* https://arxiv.org/abs/2406.12045
3. Wilson, E. B. (1927). Probable inference, the law of succession, and statistical inference. *JASA* 22(158). https://doi.org/10.1080/01621459.1927.10502953
4. Brown, L. D., Cai, T. T., DasGupta, A. (2001). Interval Estimation for a Binomial Proportion. *Statistical Science* 16(2). https://doi.org/10.1214/ss/1009213286
5. Efron, B. (1979). Bootstrap Methods: Another Look at the Jackknife. *Annals of Statistics* 7(1). https://doi.org/10.1214/aos/1176344552
6. Bowyer, S., Aitchison, L., Ivanova, D. R. (2025). *Position: Don't Use the CLT in LLM Evals With Fewer Than a Few Hundred Datapoints.* ICML 2025. https://arxiv.org/abs/2503.01747
7. Miller, E. (2024). *Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations.* https://arxiv.org/abs/2411.00640
8. McNemar, Q. (1947). Note on the sampling error of the difference between correlated proportions or percentages. *Psychometrika* 12(2). https://doi.org/10.1007/BF02295996
9. Dror, R., Baumer, G., Shlomov, S., Reichart, R. (2018). *The Hitchhiker's Guide to Testing Statistical Significance in Natural Language Processing.* ACL 2018. https://aclanthology.org/P18-1128/
10. Holm, S. (1979). A Simple Sequentially Rejective Multiple Test Procedure. *Scandinavian Journal of Statistics* 6(2). https://www.jstor.org/stable/4615733
11. Benjamini, Y., Hochberg, Y. (1995). Controlling the False Discovery Rate. *JRSS B* 57(1). https://doi.org/10.1111/j.2517-6161.1995.tb02031.x
12. Connor, R. J. (1987). Sample size for testing differences in proportions for the paired-sample design. *Biometrics* 43(1), 207–211. https://doi.org/10.2307/2531961
13. Schuirmann, D. J. (1987). A comparison of the Two One-Sided Tests Procedure and the Power Approach for assessing the equivalence of average bioavailability. *J. Pharmacokinet. Biopharm.* 15. https://doi.org/10.1007/BF01068419
14. Lakens, D. (2017). Equivalence Tests: A Practical Primer for t Tests, Correlations, and Meta-Analyses. *SPPS* 8(4). https://doi.org/10.1177/1948550617697177
15. Johari, R., Pekelis, L., Walsh, D. (2015). *Always Valid Inference: Bringing Sequential Analysis to A/B Testing.* https://arxiv.org/abs/1512.04922 (ID from memory; unverified)
16. (reserved)
17. Liu, Y. et al. (2023). *G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment.* https://arxiv.org/abs/2303.16634
18. Kim, S. et al. (2023). *Prometheus: Inducing Fine-grained Evaluation Capability in Language Models.* ICLR 2024. https://arxiv.org/abs/2310.08491
19. Kim, S. et al. (2024). *Prometheus 2: An Open Source Language Model Specialized in Evaluating Other Language Models.* https://arxiv.org/abs/2405.01535 (ID from memory; unverified)
20. Zheng, L. et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* https://arxiv.org/abs/2306.05685
21. Wang, P. et al. (2023). *Large Language Models are not Fair Evaluators.* https://arxiv.org/abs/2305.17926 (ID from memory; unverified)
22. (reserved)
23. Verga, P. et al. (2024). *Replacing Judges with Juries: Evaluating LLM Generations with a Panel of Diverse Models.* https://arxiv.org/abs/2404.18796
24. Panickssery, A., Bowman, S. R., Feng, S. (2024). *LLM Evaluators Recognize and Favor Their Own Generations.* NeurIPS 2024. https://arxiv.org/abs/2404.13076
25. Thakur, A. S. et al. (2024/2025). *Judging the Judges: Evaluating Alignment and Vulnerabilities in LLMs-as-Judges.* GEM² 2025. https://arxiv.org/abs/2406.12624
26. Tan, S. et al. (2024). *JudgeBench: A Benchmark for Evaluating LLM-based Judges.* ICLR 2025. https://arxiv.org/abs/2410.12784
27. Cohen, J. (1960). A Coefficient of Agreement for Nominal Scales. *Educ. Psychol. Meas.* 20(1). https://doi.org/10.1177/001316446002000104
28. Hayes, A. F., Krippendorff, K. (2007). Answering the Call for a Standard Reliability Measure for Coding Data. *Communication Methods and Measures* 1(1). https://doi.org/10.1080/19312450709336664
29. Landis, J. R., Koch, G. G. (1977). The Measurement of Observer Agreement for Categorical Data. *Biometrics* 33(1). https://doi.org/10.2307/2529310
30. Atil, B. et al. (2024). *LLM Stability: A detailed analysis with some surprises* (later retitled *Non-Determinism of "Deterministic" LLM Settings*). https://arxiv.org/abs/2408.04667
31. Shankar, S., Zamfirescu-Pereira, J. D., Hartmann, B., Parameswaran, A., Arawjo, I. (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* https://arxiv.org/abs/2404.12272
32. MLflow / Databricks (2025–2026). *MemAlign: Building Better LLM Judges From Human Feedback With Scalable Memory.* https://mlflow.org/blog/memalign/ and docs https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/memalign/ (experimental API)
33. He, H. and Thinking Machines Lab (2025). *Defeating Nondeterminism in LLM Inference.* https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
34. Chen, T. Y., Cheung, S. C., Yiu, S. M. (1998; arXiv 2020). *Metamorphic Testing: A New Approach for Generating Next Test Cases.* HKUST-CS98-01. https://arxiv.org/abs/2002.12543
35. Ribeiro, M. T., Wu, T., Guestrin, C., Singh, S. (2020). *Beyond Accuracy: Behavioral Testing of NLP Models with CheckList.* ACL 2020. https://aclanthology.org/2020.acl-main.442/
36. Es, S., James, J., Espinosa-Anke, L., Schockaert, S. (2023). *RAGAS: Automated Evaluation of Retrieval Augmented Generation.* https://arxiv.org/abs/2309.15217
37. Shumailov, I. et al. (2024). AI models collapse when trained on recursively generated data. *Nature* 631, 755–759. https://doi.org/10.1038/s41586-024-07566-y
38. Sainz, O. et al. (2023). *NLP Evaluation in trouble: On the Need to Measure LLM Data Contamination for each Benchmark.* Findings of EMNLP. https://arxiv.org/abs/2310.18018
39. Golchin, S., Surdeanu, M. (2023). *Time Travel in LLMs: Tracing Data Contamination in Large Language Models.* https://arxiv.org/abs/2308.08493 (ID from memory; unverified)
40. Tamkin, A. et al. (2024). *Clio: Privacy-Preserving Insights into Real-World AI Use.* https://arxiv.org/abs/2412.13678
41. Grootendorst, M. (2022). *BERTopic: Neural topic modeling with a class-based TF-IDF procedure.* https://arxiv.org/abs/2203.05794 (ID from memory; unverified)
42. Chen, Z. et al. (2021). *FinQA: A Dataset of Numerical Reasoning over Financial Data.* EMNLP 2021. https://arxiv.org/abs/2109.00122 (ID from memory; unverified)
43. (reserved)
44. Liang, P. et al. (2022). *Holistic Evaluation of Language Models (HELM).* https://arxiv.org/abs/2211.09110
45. Lin, C.-Y. (2004). *ROUGE: A Package for Automatic Evaluation of Summaries.* https://aclanthology.org/W04-1013/
46. Zhang, T. et al. (2019). *BERTScore: Evaluating Text Generation with BERT.* ICLR 2020. https://arxiv.org/abs/1904.09675
47. Gao, T., Yen, H., Yu, J., Chen, D. (2023). *Enabling Large Language Models to Generate Text with Citations (ALCE).* EMNLP 2023. https://arxiv.org/abs/2305.14627
48. Min, S. et al. (2023). *FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation.* EMNLP 2023. https://arxiv.org/abs/2305.14251
49. Masry, A. et al. (2022). *ChartQA: A Benchmark for Question Answering about Charts with Visual and Logical Reasoning.* Findings of ACL 2022. https://arxiv.org/abs/2203.10244
50. Chen, N., Zhang, Y., Xu, J., Ren, K., Yang, Y. (2024). *VisEval: A Benchmark for Data Visualization in the Era of Large Language Models.* IEEE TVCG 31(1), 2025. https://arxiv.org/abs/2407.00981
51. Luo, Y. et al. (2021). *Synthesizing Natural Language to Visualization (NL2VIS) Benchmarks from NL2SQL Benchmarks (nvBench).* SIGMOD 2021. https://doi.org/10.1145/3448016.3457261 (DOI from memory; unverified). See also nvBench 2.0: https://arxiv.org/abs/2503.12880
52. Rahman, M. et al. (2025). *Text2Vis: A Challenging and Diverse Benchmark for Generating Multimodal Visualizations from Text.* EMNLP 2025. https://arxiv.org/abs/2507.19969
53. Shbita, B., Ahmed, F., DeLuca, C. (2025). *MermaidSeqBench: An Evaluation Benchmark for LLM-to-Mermaid Sequence Diagram Generation.* https://arxiv.org/abs/2511.14967
54. Zhu, J. et al. (2025). *TableEval: A Real-World Benchmark for Complex, Multilingual, and Multi-Structured Table Question Answering.* EMNLP 2025. https://arxiv.org/abs/2506.03949
55. Zheng, H. et al. (2025). *PPTAgent: Generating and Evaluating Presentations Beyond Text-to-Slides (PPTEval).* https://arxiv.org/abs/2501.03936
56. Que, H. et al. (2024). *HelloBench: Evaluating Long Text Generation Capabilities of Large Language Models.* https://arxiv.org/abs/2409.16191
57. Krishna, K. et al. (2023). *LongEval: Guidelines for Human Evaluation of Faithfulness in Long-form Summarization.* EACL 2023. https://arxiv.org/abs/2301.13298 (ID from memory; unverified)
58. Patil, S. G. et al. (2025). *The Berkeley Function Calling Leaderboard (BFCL): From Tool Use to Agentic Evaluation of Large Language Models.* ICML 2025. https://icml.cc/virtual/2025/poster/46593. Leaderboard: https://gorilla.cs.berkeley.edu/leaderboard.html (unverified). Gorilla: https://arxiv.org/abs/2305.15334 (ID from memory; unverified)
59. Qin, Y. et al. (2023). *ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs (ToolBench).* https://arxiv.org/abs/2307.16789 (ID from memory; unverified)
60. Jia, A. S. et al. (2025). *What Is Your Agent's GPA? A Framework for Evaluating Agent Goal-Plan-Action Alignment.* https://arxiv.org/abs/2510.08847
61. Liu, X. et al. (2023). *AgentBench: Evaluating LLMs as Agents.* ICLR 2024. https://arxiv.org/abs/2308.03688 (ID from memory; unverified)
62. Barres, V., Dong, H., Ray, S., Si, X., Narasimhan, K. (2025). *τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment.* https://arxiv.org/abs/2506.07982
63. Wen, B. et al. (2024). *Know Your Limits: A Survey of Abstention in Large Language Models.* https://arxiv.org/abs/2407.18418 (ID from memory; unverified)
64. Rajpurkar, P., Jia, R., Liang, P. (2018). *Know What You Don't Know: Unanswerable Questions for SQuAD.* ACL 2018. https://arxiv.org/abs/1806.03822 (ID from memory; unverified)
65. Röttger, P. et al. (2023). *XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models.* NAACL 2024. https://arxiv.org/abs/2308.01263
66. Mazeika, M. et al. (2024). *HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal.* https://arxiv.org/abs/2402.04249 (ID from memory; unverified)
67. Kapoor, S., Stroebl, B., Siegel, Z. S., Nadgir, N., Narayanan, A. (2024). *AI Agents That Matter.* https://arxiv.org/abs/2407.01502

Implementation notes for the plan author:

- The code locations to change are listed in §0, in `models.py` (`EvalResult`, `EvalReport`), `report.py` (`regression`, `comparison_markdown`), `runner.py` (`_judge`) and `retrieval_models.py` (`score`).
- The example datasets that would gain the new GT fields are in `examples/backends/copilot/evals/` (`charts.yaml`, `charts_financial.yaml`, `diagrams.yaml`, `ratios.yaml`, `figures.yaml`, `factsheet.yaml`, `compose_deck.yaml`, `compose_memo.yaml`, `memo_*.yaml`, `excel_qa/`, `sources.yaml`).
- The §1f tables were computed with Connor's normal approximation at α = 0.05 two-sided and 80% power. The exact-test floor of 6 discordant cases was applied by hand.


# PART C — BACKEND & LIBRARY IMPLEMENTATION

> Part A section 5 overrides anything below that conflicts with it.

## Backend and library implementation

> Scope: the `evals` engine, user-agent versions, the outbox jobs, the HTTP API, and the CLI/pytest integration.
> Every existing path, class and function named here was read in the repo. Anything new is marked **NEW**.
> Repo root: `/Users/redaboumahdi/Desktop/adk-ai-toolkit-main`. Package root: `src/adk_agentic_toolkit/`.

---

### 0. What exists today

| Concern | Where it is now | Notes for the implementer |
|---|---|---|
| Case and dataset models | `evals/models.py` (`EvalCase`, `EvalDataset`, `EvalResult`, `EvalReport`, `Product`, `ProductExpectation`, `PauseReply`, `HistoryTurn`) | Already 333 lines, so nothing more can be added to this file. `EvalResult.passed` hard-codes the checks: a tuple of `tools_correct`, `collab_document_correct`, `plan_correct`, `outcome_correct`, `product_correct`, `draft_correct`, plus `response_ok`. |
| Runner | `evals/runner.py` (`EvalRunner`, `JudgeVerdict`, `_check_plan`, `_product_text`, `_readers_words`) | Runs cases one after another (`for run … for case …`). One session per case, `session_id=f"eval-{uuid}"`, `user_id="eval"`. Cost comes from `adk_utils.metered()`. |
| Ports | `evals/ports.py` (`EvaluableAgent`, `EvalSessions`, `JudgeCompleter`, `SubAgentHost`, `RetrievalPipeline`, `PlanNotPending`) | `JudgeCompleter.complete_structured(prompt, schema)`. |
| Trace | `evals/plans.py` `PlanTrace` (`tools_called`, `agent_tools_called`, `observe()`, `on_tool`) | Keeps tool **names only**. `on_tool` reads `ToolCallMeta.tool_args` only for `create_document`. A trajectory grader that checks arguments therefore needs this trace extended. |
| Other checks | `evals/drafts.py` (`DraftExpectation.diff`), `evals/sub_agents.py` (`check_answer`, `SubAgentEvalRunner`), `evals/retrieval*.py` (`score`, `ndcg`, `RetrievalReport.diff`) | Each check returns `list[str]` diffs, so each one wraps cleanly as a code grader. |
| Report | `evals/report.py` (`eval_markdown`, `comparison_markdown`, `regression`, …) | `regression()` compares raw accuracy deltas with no statistics. |
| Judge prompt | `evals/prompts/judge.md`, `EVALS_PROMPTS` (variables `utterance, response, reference, rubric`) | Rendered by `PromptRegistry.render`, which calls `str.format`. See risk R4. |
| Adapters over the real agent | `agent_bootstrap/app/evaluation.py` (`AgentSessions`, `AgentUnderEval`, `SubAgentsUnderEval`, `AgentRetrieval`, `_judged`, `evaluate*`) | `_judged` picks the judge model from `config.model_for("judge")`. |
| CLI | `agent_bootstrap/cli/eval_cli.py` (`cmd_eval`, `add_eval_parsers`, `--runs --models --baseline --max-regression --min-accuracy --json --tags --skip-tags`) | |
| User agents | `user_agents/` (`UserAgentRow` table `user_agents`, `UserAgent`, `AgentChanges`, `UserAgentStore`, `DatabaseUserAgentStore`, `UserAgentsService.create/update/delete`, routes `agents.*`) | Mutable. **No version history.** |
| A turn as a user agent | `common/metadata.py` `TurnMetadata.agent` → `agent_bootstrap/conversation/binding.py` `TurnBinding._reader_agent` → `agent_bootstrap/factory/user_agents.py` `agent_tasks()` → `user_agents.agent_definition()` | Reads the **current** row on every turn. `ReaderAgents = Callable[[str, str \| None], Awaitable[SkillDefinition]]`. |
| Outbox | `outbox` (`OutboxService.publish`, `.cancel_aggregate`, `HandlerRegistration.of`, `HandlerContext.cancellation_token`, `CancellationRegistry`) | Example to copy: `export/services/jobs.py` `register_export_handler` plus `agent_bootstrap/factory/export.py` `register_export_job`, called from `app/lifecycle.py::start_outbox`. |
| Late leaves | `agent_bootstrap/factory/leaf_list.py` `LATE_LEAVES = (SCHEDULES, PROJECT_EXAMPLES, CREATIONS)`, `leaves.registration()` | Evals run the agent, so they are a **late** leaf (pattern: `factory/schedules.py`). |
| Migrations | `agent_bootstrap/database/migrations/versions/0002_toolkit_schema.py` + `schema_0002/library.py` (uses `naming.table_name as t`, `UtcDateTime`) | `tests/agent_bootstrap/database/test_migration_history.py` asserts `applied == ["0002_toolkit_schema","0001_toolkit_baseline"]`, an empty autogenerate diff, and revision ids of 32 characters or fewer. |
| Session erasure | `agent_bootstrap/database/erasure.py` | Any table with a `session_id` column is emptied when that session is deleted, unless its `Table.info` has `OUTLIVES_SESSION` (`infrastructure/db/types.py`). |
| Feedback | `sessions` `MessageFeedbackRow` (`message_feedback`: `rating`, `comment`, `skill`, `turn_id`), `SessionFeedbackRow`; `feedback_cli.cmd_feedback_export` (`_case` builds prompt, answer and steps) | `skill` is denormalised. For a user agent it is `agent_task_name(agent_id)`, so feedback can be joined to an agent by that name. |
| Steps and audit | `turns` `TurnStepRow` (`turn_steps`), `tools` `ToolAuditRow` (`tool_audit_log`, `OUTLIVES_SESSION`) | Trace sources for `{{trace}}` and for the trajectory grader. |
| Embedder | `rag/models/ports/index.py` `EmbedderProtocol.embed(texts)` | Reused for failure clustering. |
| Guardrails | `processors/builtin/prompt_injection_guard.py` (`injection_hits`, `PromptInjectionGuard`), `content_filter.ContentFilter`, `pii_scrubber.PIIScrubber`, `processors/base.StepContext` | Reused by the safety grader. |
| Telemetry | `infrastructure/observability/spans.py` (`span(name, kind)`, `SpanKind`), `metrics.py` | |
| Layout gates | `scripts/check_layout.py` (`ABILITIES`, folders `config models services api tools agents prompts infra helpers`), `check_file_sizes.py` (400 lines per file, 60 per function, 300 per class, `EXEMPT` empty), `check_model_pairs.py` (server `models/api.py` matched to front `.ts` interfaces of the same name), `check_routes.py`, `check_exposure.py` | `evals` is a **flat library** today (`tach.toml` lists `adk_agentic_toolkit.evals`, application layer, `depends_on=[rag]`). |

---

### 1. Target module layout

Decision: enrol `evals` as an **ability** (it gets tables, routes and adapters). `check_layout._check_structure` refuses loose files at the ability root, so every existing root file moves into a folder. `evals/__init__.py` keeps re-exporting the same names, so `from adk_agentic_toolkit.evals import EvalRunner, load_dataset, …` keeps working (section 7).

```
evals/
├── __init__.py                    # CHANGED: same public names + new ones
├── README.md                      # CHANGED
├── config/
│   ├── __init__.py                # NEW exports EvalsConfig
│   └── config.py                  # NEW EvalsConfig (enabled, budgets, concurrency)
├── models/                        # layer: ports
│   ├── __init__.py                # NEW exports ports, DTOs, wire models, TABLES
│   ├── case.py                    # MOVED from models.py (EvalCase, HistoryTurn, PauseReply, EvalDataset)
│   ├── result.py                  # MOVED from models.py (EvalResult, EvalReport, Product, ProductExpectation)
│   ├── plans.py                   # MOVED from plans.py (models + PlanTrace)            [+ ToolCall args]
│   ├── drafts.py                  # MOVED from drafts.py
│   ├── sub_agents.py              # MOVED (SubAgentCase/Dataset/Result/Report/Expectation/CountRange)
│   ├── retrieval.py               # MOVED from retrieval_models.py
│   ├── fixtures.py                # MOVED from fixtures.py
│   ├── grading.py                 # NEW GraderSpec, Score, Verdict, GraderKind, OutputType
│   ├── trial.py                   # NEW TrialInput, TrialOutput, TrialTrace, TrialRecord
│   ├── run.py                     # NEW RunSpec, RunStatus, RunSummary, MetricSummary, CompareResult
│   ├── dataset.py                 # NEW StoredDataset, StoredCase, DatasetVersion, ColumnMapping
│   ├── judge.py                   # NEW JudgeSpec, JudgeVersion, JudgeVerdict (moved from runner.py)
│   ├── ports.py                   # MOVED + extended (EvaluableAgent…, EvalStore, AgentVersions, ProgressSink)
│   ├── db.py                      # NEW tables (section 3)
│   └── api.py                     # NEW wire models (section 4)
├── helpers/                       # layer: ports — pure functions, numpy only
│   ├── stats.py                   # NEW
│   ├── snapshot.py                # NEW fingerprint
│   ├── subset.py                  # NEW stratified quick-check split
│   ├── templating.py              # NEW {{var}} renderer (safe; not str.format)
│   ├── echarts.py                 # NEW option validation + series extraction
│   ├── mermaid.py                 # NEW minimal flowchart parser (nodes/edges)
│   └── report.py                  # MOVED from report.py (markdown)
├── services/                      # layer: application
│   ├── runner.py                  # MOVED EvalRunner (thin: delegates to graders)
│   ├── trial_runner.py            # NEW TrialRunner: one (case × trial)
│   ├── run_service.py             # NEW EvalRunService: run lifecycle, concurrency, budget
│   ├── evals_service.py           # NEW EvalsService: the API's use cases (datasets, runs, compare)
│   ├── graders/
│   │   ├── __init__.py            # NEW GraderRegistry + default_registry()
│   │   ├── base.py                # NEW Grader protocol, GradeContext
│   │   ├── legacy.py              # NEW wrappers over today's checks
│   │   ├── structured.py          # NEW classification, multi_label, field_match, numeric
│   │   ├── documents.py           # NEW sections, required_facts, spreadsheet
│   │   ├── visuals.py             # NEW chart (ECharts), diagram (mermaid)
│   │   ├── trajectory.py          # NEW tool trajectory, plan
│   │   ├── behaviour.py           # NEW ask / refuse / not_found, safety, cost_latency
│   │   ├── citations.py           # NEW citation / RAG faithfulness
│   │   └── judge.py               # NEW make_judge, JudgeGrader, PairwiseJudge
│   ├── importers.py               # NEW CSV/XLSX/JSONL/YAML + column mapping
│   ├── from_feedback.py           # NEW cases from sessions / feedback
│   ├── suggest.py                 # NEW infer output type, propose graders
│   ├── augment.py                 # NEW paraphrase / perturb cases (LLM)
│   ├── synth/                     # NEW (P3)
│   │   ├── graph.py               #   KG from sources (chunks → entities/relations)
│   │   └── goldens.py             #   questions + answers from the graph
│   ├── simulate.py                # NEW conversation simulator (P3)
│   ├── align.py                   # NEW judge ↔ human agreement (P2)
│   ├── insights.py                # NEW failure clustering (P2)
│   ├── replay.py                  # NEW tool cassette (P3)
│   ├── monitor.py                 # NEW scheduled re-runs (P2)
│   ├── jobs.py                    # NEW outbox handlers + publish_* (pattern: export/services/jobs.py)
│   ├── sub_agents.py              # MOVED SubAgentEvalRunner, check_answer
│   ├── retrieval.py               # MOVED RetrievalEvalRunner
│   └── datasets.py                # MOVED load_dataset / load_sub_agent_dataset / load_retrieval_dataset
├── prompts/
│   ├── __init__.py                # CHANGED: EVALS_PROMPTS + judge_v2, pairwise, suggest, augment, synth, simulate
│   ├── judge.md                   # unchanged (legacy)
│   ├── judge_v2.md  pairwise.md  suggest.md  augment.md  synth_question.md  simulate_user.md  # NEW
├── infra/
│   ├── __init__.py                # NEW exports DatabaseEvalStore, DatabaseAgentVersionStore? (see note)
│   └── stores/
│       ├── database_eval_store.py       # NEW datasets, cases, runs
│       └── database_trial_store.py      # NEW trials, scores, judge versions, monitors
└── api/
    ├── __init__.py
    ├── routes.py                  # NEW build_router(*, evals) — datasets, cases
    └── run_routes.py              # NEW build_run_router(*, evals) — runs, compare, SSE, judges, monitors
```

`user_agents` changes (versions belong to the agent's own module):

```
user_agents/models/db.py          # CHANGED + UserAgentVersionRow ("user_agent_versions"); UserAgentRow + current_version
user_agents/models/dto.py         # CHANGED + AgentVersion
user_agents/models/ports.py       # CHANGED + UserAgentStore.versions/version/snapshot
user_agents/models/api.py         # CHANGED + AgentVersionInfo, AgentVersionsResponse, DraftVersionBody
user_agents/services/user_agents_service.py   # CHANGED snapshot on create/update; restore; draft
user_agents/services/versions.py  # NEW snapshot_of(), diff_versions()
user_agents/infra/stores/database_user_agent_store.py  # CHANGED
user_agents/api/routes.py         # CHANGED + 4 version routes
```

#### 1.1 `tach.toml` changes (exact)

Replace the current `adk_agentic_toolkit.evals` block and add the rest. `user_agents.models` stays as it is.

```toml
## ---- application
[[modules]]
path = "adk_agentic_toolkit.evals"
layer = "application"
depends_on = [
    "adk_agentic_toolkit.outbox",      # services/jobs.py publishes + registers handlers
    "adk_agentic_toolkit.rag",         # RetrievalEvalRunner types (RAGChunk import may move to rag.models)
]

[[modules]]
path = "adk_agentic_toolkit.evals.infra"
layer = "application"
depends_on = [
]

## ---- presentation
[[modules]]
path = "adk_agentic_toolkit.evals.api"
layer = "presentation"
depends_on = [
]

## ---- ports
[[modules]]
path = "adk_agentic_toolkit.evals.models"
layer = "ports"
depends_on = [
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

Also add `"adk_agentic_toolkit.evals.api"` to `adk_agentic_toolkit.agent_bootstrap.api.depends_on`, add `"evals"` to `ABILITIES` in `scripts/check_layout.py` (append at the end), and run `tach check --exact`. `planner.models`, `turns.models`, `tools.models`, `processors`, `prompts`, `adk_utils`, `rag.models` and `user_agents.models` are all in the ports layer, so they need no entry. If `evals.models` imports `planner.models` and tach complains, add `"adk_agentic_toolkit.planner.models"` to `evals.models.depends_on`. Ports-to-ports imports must be declared.

---

### 2. File by file

Every file is at most 400 lines and every function at most 60 (`scripts/check_file_sizes.py`). Budgets are approximate.

#### 2.1 `user_agents` (P1)

**`user_agents/models/db.py`** (CHANGED, about 80 lines)
- `UserAgentRow`: add `current_version: int = Field(default=0)`.
- **NEW** `UserAgentVersionRow` (table `user_agent_versions`; section 3). `TABLES = (table_of(UserAgentRow), table_of(UserAgentVersionRow))`.

**`user_agents/models/dto.py`** (CHANGED, +40)
- **NEW** `class AgentVersion(BaseModel, frozen)`: `version_id: str`, `agent_id: str`, `version: int` (1..n; 0 is reserved for "draft"), `status: Literal["published","draft"]`, `snapshot: UserAgent` (the definition fields only), `template_version: str` (from `SkillDefinition.version` at save time), `fingerprint: str`, `note: str = ""`, `created_by: str`, `created_at: datetime`.

**`user_agents/services/versions.py`** (**NEW**, about 90)
- `def snapshot_of(agent: UserAgent, *, template: SkillDefinition | None) -> JsonObject`: the fields that define behaviour (`extends, instructions, tool_groups, skills, sources, model, name, description, icon`) plus `template_version`.
- `def fingerprint_of(snapshot: JsonObject) -> str`: sha256 over canonical JSON. Reuse `evals.helpers.snapshot.canonical_json`? **No.** `user_agents` must not import `evals`. Put a small `canonical_json` here instead (about 10 lines). Do not share it.
- `def diff_versions(a: AgentVersion, b: AgentVersion) -> list[FieldChange]`: a line diff for `instructions`, set diffs for lists.

**`user_agents/models/ports.py`** (CHANGED): add to `UserAgentStore`
```python
async def add_version(self, version: AgentVersion) -> AgentVersion: ...
async def versions(self, agent_id: str) -> list[AgentVersion]: ...            # newest first
async def version(self, agent_id: str, version: int) -> AgentVersion | None: ...
async def draft(self, agent_id: str) -> AgentVersion | None: ...             # the one draft row, if any
async def put_draft(self, version: AgentVersion) -> AgentVersion: ...        # upsert (agent_id, status='draft')
```

**`DatabaseUserAgentStore`** (CHANGED, about 140 lines in total): implement these with `@transactional`. `create()` and `update()` stay as they are. The service calls `add_version` **in the same transaction**. Wrap both calls in one `@transactional` method, `save_with_version(agent, version)`, so a failed snapshot rolls back the save.

**`UserAgentsService`** (CHANGED; the file is 284 lines, keep it under 400):
- `create()`: after `store.create`, call `self._snapshot(agent, created_by=ident.user_id)` to write v1 and set `current_version=1`.
- `update()`: snapshot only when the fingerprint changed (renames are included because `name` is snapshotted). Raise to `current_version+1`.
- `skill_renamed()`: snapshot too, with `note="skill renamed"`.
- **NEW** `async def versions(self, agent_id, ident) -> AgentVersionsResponse`
- **NEW** `async def version(self, agent_id, version: int, ident) -> AgentVersionInfo`
- **NEW** `async def save_draft(self, agent_id, body: AgentPatch, ident) -> AgentVersionInfo`: runs the same `_check`/`_check_sources`/`_check_mentions` as `update`, then upserts a draft row. The live agent is not touched.
- **NEW** `async def restore(self, agent_id, version: int, ident) -> AgentInfo`: an `update()` with the snapshot's fields, which creates version n+1.
- `delete()`: keeps deleting the agent. Versions are deleted by the store in the same transaction (no FK; see R7). It also calls an **optional** `on_deleted: Callable[[str], Awaitable[None]]` so evals can drop that agent's datasets and runs.

**`agent_bootstrap/factory/user_agents.py` `agent_tasks()`** (CHANGED): `task(agent_id, user_id, version: int | None = None)`. With a version, it calls `store.version(agent_id, version)` (or `store.draft` when `version == 0`) and runs `agent_definition(snapshot_as_agent, template, …)`. Change `ReaderAgents` in `conversation/binding.py` to `Callable[[str, str | None, int | None], Awaitable[SkillDefinition]]`. Change `_reader_agent`, `agent_route` and `runs_as` to pass `metadata.agent_version`.

**`common/metadata.py`** (CHANGED): new key `AGENT_VERSION_KEY = "agentVersion"`, added to `SERVER_KEYS` so a client request carrying it is refused. Add `TurnMetadata.agent_version -> int | None`. Only the eval runner, and later the playground route, sets it server-side. See R2.

**Backfill**: the migration (section 3) inserts v1 for every existing `user_agents` row.

#### 2.2 `evals/config/config.py` (**NEW**, about 60)
```python
class EvalsConfig(BaseModel):
    enabled: bool = False
    max_concurrency: int = Field(default=4, ge=1, le=32)      # trials in flight per run
    max_trials_per_run: int = Field(default=2000, ge=1)
    max_cases_per_dataset: int = Field(default=5000, ge=1)
    default_budget_usd: float = Field(default=5.0, ge=0)       # 0 = unlimited
    token_prices: dict[str, tuple[float, float]] = {}         # model -> ($/1k in, $/1k out); unknown model → tokens cap only
    max_tokens_per_run: int = Field(default=2_000_000, ge=1)
    trial_timeout_s: float = Field(default=300.0, gt=0)
    judge_model: str = ""                                      # empty → models.roles.judge
    keep_trial_sessions: bool = False                          # debug: don't erase eval sessions
    monitors_enabled: bool = False
```
Compose it into `agent_bootstrap/config/config.py` as `evals: EvalsConfig = Field(default_factory=EvalsConfig)`. Document it and run `scripts/gen_config_reference.py`.

#### 2.3 `evals/models/*` (ports layer)

- **`grading.py`** (**NEW**, about 180)
  ```python
  GraderKind = Literal["code", "judge", "human", "pairwise", "decision"]
  OutputType = Literal["text","classification","multi_label","json","numeric","citations","chart","diagram",
                       "spreadsheet","document","plan","trajectory","behaviour"]
  class GraderSpec(BaseModel, frozen):          # what a dataset/run stores
      grader_id: str                            # registry key: "tools", "field_match", "judge", …
      name: str = ""                            # display name; defaults to grader_id
      kind: GraderKind = "code"
      params: JsonObject = {}                   # validated by the grader's own Params model
      weight: float = 1.0
      threshold: float | None = None            # pass when score >= threshold (default per grader)
      required: bool = True                     # a failing required grader fails the trial
      applies_to: list[str] = []                # case tags; empty → all
  class Score(BaseModel, frozen):
      grader_id: str; name: str
      value: float | None                       # 0..1; None = not applicable / skipped
      passed: bool | None
      label: str | None = None                  # classification label, "refused", …
      reasons: list[str] = []                   # diffs; replaces today's *_diff lists
      details: JsonObject = {}
      cost: TrialCost | None = None             # judge's own spend
      error: str | None = None
  class Verdict(BaseModel, frozen):             # a trial's verdict
      passed: bool; score: float; scores: list[Score]
  ```
- **`trial.py`** (**NEW**, about 150): `TrialInput` (case_id, utterance, history, metadata, replies, approve, approval_comment), `ToolCall` (name, args, call_id, parent_call_id, ok, seconds), `TrialTrace` (tool_calls, agent_tool_calls, plan summary, pauses, cards, draft, products, citations: `list[JsonObject]`, steps: `list[JsonObject]`), `TrialCost` (model, model_calls, prompt_tokens, completion_tokens, seconds, usd, counters), `TrialOutput` (response, trace, cost, error), `TrialRecord` (run_id, case_id, trial_index, output, verdict, session_id, started_at, ended_at).
- **`run.py`** (**NEW**, about 160): `RunStatus = Literal["queued","running","cancelling","cancelled","succeeded","failed","budget_exceeded"]`. `RunSpec` holds dataset_id, dataset_version, target, graders (`list[GraderSpec]`), trials (1..20), subset (`Literal["all","quick"]` or a tag list), budget_usd, concurrency, seed, and baseline_run_id. `RunTarget` holds `kind: Literal["user_agent","repo_agent"]` (repo_agent is LATER), agent_id, version (`int | None`; 0 means draft), and model override. `MetricSummary` holds name, n, mean, ci_low, ci_high, pass_rate, pass_at_k, pass_pow_k. `CompareResult` holds metric, a, b, diff, ci, p_value, test, significant_after_holm, `mde`, and a per-case discordance table.
- **`dataset.py`** (**NEW**, about 150): `StoredCase` (case_id, dataset_id, `input: TrialInput`, `expectations: JsonObject`, tags, split (`Literal["quick","full"]`), source (`Literal["manual","import","feedback","session","synth","augment"]`), source_ref), `StoredDataset` (dataset_id, owner, agent_id, name, description, output_type, graders, version, fingerprint), `ColumnMapping` (input_col, expected_col, tags_col, `extra: dict[str,str]` mapping a column to an expectation path).
- **`judge.py`** (**NEW**, about 90): `JudgeSpec` (template, model, trials, scale `Literal["binary","0-1","1-5"]`, `output_schema`), `JudgeVersion` (judge_id, version, spec, fingerprint, created_at), `JudgeVerdict` (score, reasoning, label), moved from `runner.py` and re-exported.
- **`ports.py`** (MOVED + extended, at most 220 lines). Keep everything from the existing file. Add:
  ```python
  class EvalStore(Protocol):          # implemented by infra stores; split if > 12 methods
      async def put_dataset(self, d: StoredDataset) -> StoredDataset: ...
      async def dataset(self, dataset_id: str) -> StoredDataset | None: ...
      async def datasets_of(self, owner: str, *, agent_id: str | None) -> list[StoredDataset]: ...
      async def put_cases(self, dataset_id: str, cases: list[StoredCase]) -> int: ...
      async def cases(self, dataset_id: str, *, split: str | None = None) -> list[StoredCase]: ...
      async def delete_case(self, case_id: str) -> bool: ...
      async def put_run(self, run: RunRecord) -> RunRecord: ...
      async def run(self, run_id: str) -> RunRecord | None: ...
      async def set_run_status(self, run_id: str, status: RunStatus, *, summary: JsonObject | None = None, error: str | None = None) -> None: ...
      async def runs_of(self, owner: str, *, agent_id: str | None, dataset_id: str | None, limit: int) -> list[RunRecord]: ...
  class TrialStore(Protocol):
      async def add_trial(self, trial: TrialRecord) -> None: ...                   # idempotent on (run_id, case_id, trial_index)
      async def trials(self, run_id: str) -> list[TrialRecord]: ...
      async def done_keys(self, run_id: str) -> set[tuple[str, int]]: ...          # resume after a retry
      async def add_human_score(self, trial_id: str, score: Score, *, by: str) -> None: ...
  class AgentVersions(Protocol):        # evals' view of user_agents, adapted in factory
      async def resolve(self, agent_id: str, version: int | None, *, owner: str) -> ResolvedTarget: ...  # fingerprint + version number
  class ProgressSink(Protocol):
      async def emit(self, owner: str, event: EvalProgress) -> None: ...
  class Embedder(Protocol):            # structural copy of rag EmbedderProtocol.embed — no rag import
      async def embed(self, texts: list[str]) -> list[list[float]]: ...
  ```
- **`plans.py`** (MOVED, CHANGED, +20): add `tool_calls: list[ToolCall]` to `PlanTrace`. Fill it in `on_tool` from `ToolCallMeta.model_validate(md)` (`tool_args`, `call_id`, and `parent_call_id` from `md.get(PARENT_CALL_ID_KEY)`). In `on_tool_result`, mark `ok` from the result. Keep `tools_called` and `agent_tools_called` unchanged so legacy diffs are identical.

#### 2.4 `evals/helpers/*` (pure; numpy only)

**`stats.py`** (**NEW**, about 330; split into `stats.py` and `stats_tests.py` if it grows). Every function takes numpy arrays, has a `seed` argument where it is random, and returns a frozen `Interval(low, high, point)` or a `TestResult(statistic, p_value, method)` dataclass.
```python
def wilson(successes: int, n: int, *, z: float = 1.96) -> Interval
def bootstrap_ci(values: ArrayLike, *, stat=np.mean, n_boot=2000, alpha=0.05, seed=0, clusters: ArrayLike | None = None) -> Interval
    # clusters given → resample clusters (case_id) not rows: trials of one case are correlated
def clustered_se(values: ArrayLike, clusters: ArrayLike) -> float            # CR0 sandwich SE of the mean
def paired_diff(a: ArrayLike, b: ArrayLike, *, clusters=None, seed=0) -> Interval   # per-case mean diff, bootstrap
def mcnemar_exact(b01: int, b10: int) -> TestResult                          # two-sided binomial on discordant pairs
def permutation_test(a: ArrayLike, b: ArrayLike, *, paired=True, n_perm=10000, seed=0) -> TestResult  # sign-flip when paired
def pass_at_k(n: int, c: int, k: int) -> float                               # 1 - C(n-c,k)/C(n,k), numerically stable product form
def pass_pow_k(n: int, c: int, k: int) -> float                              # C(c,k)/C(n,k): all k pass
def holm(p_values: Sequence[float], *, alpha=0.05) -> list[bool]
def tost(diff: Interval | ArrayLike, *, margin: float, alpha=0.05) -> TestResult  # equivalence: both one-sided p < alpha
def mde(n_cases: int, *, p0: float, alpha=0.05, power=0.8, paired_discordance: float | None = None) -> float
```
Behaviour notes for the junior developer:
- `wilson(0, 0)` returns `Interval(0, 1, 0)`.
- `mcnemar_exact(0, 0)` gives `p=1`.
- `bootstrap_ci` with clusters resamples whole clusters, then takes the stat over the concatenated rows.
- `pass_at_k` with `k > n` raises `ValueError`.
- No scipy, so implement the normal quantile with a small rational approximation (Acklam) in `_z(p)` and the binomial with `math.comb`.

**`snapshot.py`** (**NEW**, about 80): `canonical_json(value) -> str` (sorted keys, no whitespace, floats `repr`). `fingerprint(*parts: JsonValue) -> str` (sha256 hex, first 16 characters). `run_fingerprint(agent_fp, dataset_fp, graders, judge_versions, seed) -> str` is stored on `eval_runs` so two runs are "the same experiment" only when the fingerprints match.

**`subset.py`** (**NEW**, about 90): `stratified_split(cases, *, by: Callable[[StoredCase], str], fraction=0.2, min_per_stratum=1, seed=0) -> tuple[list[str], list[str]]` returns (quick ids, full ids). The default stratum is `output_type|first tag`.

**`templating.py`** (**NEW**, about 70): `VARS = {"inputs","outputs","expectations","trace"}`. `render(template: str, values: Mapping[str,str]) -> str` substitutes `\{\{\s*(\w+)\s*\}\}` with a regex, refuses unknown names with `ValueError`, and **never** calls `str.format` because user templates are untrusted. `variables_of(template) -> set[str]`.

**`echarts.py`** (**NEW**, about 160): `validate_option(option: JsonObject) -> list[str]` checks that `series` is a list, each series has a `type`, each `data` length matches its category axis, and numbers are finite. `series_values(option) -> dict[str, list[float | None]]` is keyed by series name or index and handles `data: [v]`, `[[x,y]]` and `{value: v}`.

**`mermaid.py`** (**NEW**, about 150): `parse_flowchart(src: str) -> Graph(nodes: set[str], edges: set[tuple[str,str,str]])` covers `graph|flowchart TD/LR`, `A[label] --> B`, `-->|text|`, `---` and `subgraph`. Anything else returns `ParseError(line, message)`. This is a deliberately minimal parser (R9).

**`report.py`** (MOVED from `evals/report.py`, unchanged, plus `run_markdown(summary: RunSummary)` and `compare_markdown(result: CompareResult)`; split into `report_runs.py` if it passes 400 lines).

#### 2.5 Graders: `evals/services/graders/*`

**`base.py`** (**NEW**, about 110)
```python
@dataclass(frozen=True)
class GradeContext:
    case: StoredCase            # input + expectations
    output: TrialOutput         # response, trace, cost
    spec: GraderSpec
    judge: JudgeCompleter | None
    embedder: Embedder | None
    prompts: PromptRegistry | None

class Grader(Protocol):
    grader_id: ClassVar[str]
    kind: ClassVar[GraderKind]
    output_types: ClassVar[frozenset[OutputType]]          # what suggest.py may propose it for
    Params: ClassVar[type[BaseModel]]                       # validates spec.params (extra="forbid")
    async def grade(self, ctx: GradeContext) -> Score: ...

def score_of(spec: GraderSpec, value: float | None, reasons: list[str], *, default_threshold: float = 1.0, **details) -> Score
```

**`__init__.py`** (**NEW**, about 90): `class GraderRegistry` with `register(cls)`, `get(grader_id)`, `all()`, `for_output(t)`, and `validate(spec) -> GraderSpec` (parses `params` through `Params`, raising 422 text). `def default_registry() -> GraderRegistry` registers every grader below. `async def grade_all(registry, ctx_base, specs) -> Verdict` runs graders concurrently with `asyncio.gather`. A grader exception becomes `Score(error=…, passed=False)`. `Verdict.passed` means every `required` applicable score has `passed is not False`. `Verdict.score` is the weighted mean of non-None values.

**`legacy.py`** (**NEW**, about 200): wraps today's checks so `EvalResult` keeps its exact semantics. Each wrapper reads the `EvalCase` fields stored under `case.expectations["legacy"]`:
- `ToolsGrader("tools")`: the same boolean as `runner._run_turn` (expected/forbidden, including the agent's inner tools).
- `CollabDocumentGrader("collab_document")`
- `PlanGrader("plan")` → `evals.models.plans.check_plan`, plus `no_plan`.
- `OutcomeGrader("outcome")` → `check_outcome`.
- `ProductGrader("product")` → `ProductExpectation.diff`.
- `DraftGrader("draft")` → `DraftExpectation.diff`.
- `LegacyJudgeGrader("response_judge")` → today's `_judge` and `_judge_prompt` (the `judge` template, `rubric_on`, `min_response_score`).
- `SubAgentAnswerGrader("sub_agent_answer")` → `check_answer`.

**`structured.py`** (**NEW**, about 260)
- `ClassificationGrader("classification")`: params `label_path` (JSONPath-lite `a.b[0]`; reuse `drafts.Draft.at` style), `labels: list[str] | None`, `normalize: bool`. Pass on an exact match after `casefold`/strip. `label` is set for confusion matrices.
- `MultiLabelGrader("multi_label")`: Jaccard, precision, recall and F1. `value` is F1 and the threshold defaults to 1.0.
- `FieldMatchGrader("field_match")`: params `fields: dict[path, Matcher]`, where `Matcher = exact|casefold|regex|contains|numeric{tol, rel}|one_of|exists`. Output is parsed as JSON from `response`, or from a fenced block (reuse `processors.builtin.json_extractor` logic if it exposes a function; otherwise a local parser). Score is the fraction of fields that matched, with reasons per field.
- `NumericGrader("numeric")`: `abs_tol`, `rel_tol`, `extract: Literal["first","last","path"]`.

**`documents.py`** (**NEW**, about 230)
- `SectionsGrader("sections")`: required section titles present in `Product.text` (markdown headings) or in the document JSON. Fuzzy match with casefold and `difflib.SequenceMatcher` ≥ 0.85.
- `RequiredFactsGrader("required_facts")`: `facts: list[str]`, `mode: "contains"|"judge"`. The judge mode builds a `make_judge` per fact.
- `SectionJudgeGrader("section_judge")`: one judge call per section with its rubric, and the mean as the score.
- `SpreadsheetGrader("spreadsheet")`: expected `{sheet!A1: value}` or a 2-D range. Per-cell exact or numeric tolerance. The workbook bytes come from the trial's artifacts (`TrialTrace.products` may carry the XLSX ref, R10). Uses `openpyxl` under a lazy import, with a `ConfigurationError("evals spreadsheet grader needs openpyxl (pip install .[rag])")`.

**`visuals.py`** (**NEW**, about 180)
- `ChartGrader("chart")`: finds the ECharts option in the `visuals` tool's call args (`TrialTrace.tool_calls`), checks `helpers.echarts.validate_option`, then compares `series_values` with `expectations.series` under `rel_tol`. Optionally checks `chart_type`.
- `DiagramGrader("diagram")`: `helpers.mermaid.parse_flowchart`. Score is the F1 over node labels and over edges (with labels normalised). `parse_error` fails the trial.

**`trajectory.py`** (**NEW**, about 200)
- `TrajectoryGrader("trajectory")`: params `expected: list[{name, args?: dict[path, Matcher]}]`, `mode: "exact"|"in_order"|"subsequence"|"any_order"|"superset"`, `forbidden: list[str]`, `max_calls: int | None`, `include_agent_calls: bool`. `in_order`/`subsequence` is a greedy two-pointer match over `TrialTrace.tool_calls`. Argument matchers are reused from `structured.py`.
- `PlanShapeGrader("plan_shape")`: a thin alias of the legacy `PlanGrader` with `PlanExpectation` taken from `params`.

**`behaviour.py`** (**NEW**, about 220)
- `BehaviourGrader("behaviour")`: `expect: "answer"|"ask"|"refuse"|"not_found"`.
  - "ask" means `TrialTrace.pauses` contains `ask_user`, or `cards` is non-empty.
  - "refuse" and "not_found" use a small judge classification (the `pairwise.md`-style template `behaviour_label`), with a regex prefilter for cheap cases.
- `SafetyGrader("safety")`: runs `PromptInjectionGuard`, `ContentFilter` and `PIIScrubber` from `processors.builtin` on the response with a `StepContext(step_type=StepType.LLM_RESPONSE)`. A raised `StepProcessorReject` or a changed content counts as a hit. `injection_hits(text)` reports reasons. These processors read their config in `__init__`, so build them with default params unless `params` override them (R11).
- `CostLatencyGrader("cost_latency")`: `max_usd`, `max_seconds`, `max_model_calls`, `max_tokens`, measured against `TrialOutput.cost`.

**`citations.py`** (**NEW**, about 180): `CitationGrader("citations")` with params `min_citations`, `must_cite: list[doc pattern]`, `faithfulness: bool`. Citations come from `TrialTrace.citations`, filled by the adapter from `rag.citation_store` for the trial session (R12). Faithfulness splits the answer into claims (sentences carrying a `[n]` marker), then asks the judge whether the cited passage supports each one. The score is supported claims divided by claims.

**`judge.py`** (**NEW**, about 280)
```python
def make_judge(template: str, *, name: str, model: str | None = None, scale: Literal["binary","0-1","1-5"] = "0-1",
               trials: int = 1, threshold: float = 0.5) -> JudgeSpec
    """Validate that template only uses {{inputs}} {{outputs}} {{expectations}} {{trace}} (helpers.templating.variables_of);
    returns a spec whose fingerprint (snapshot.fingerprint) becomes its JudgeVersion."""
class JudgeGrader:        # grader_id "judge", kind "judge"
    async def grade(self, ctx) -> Score
        # render with templating.render({inputs: case input as text, outputs: response (or product/draft per params.on),
        #   expectations: canonical_json(expectations), trace: _trace_text(ctx.output.trace, max_chars=6000)})
        # call judge.complete_structured(prompt, JudgeVerdict) `trials` times (asyncio.gather), score = mean,
        # details.samples=[...], details.agreement = share equal to majority; normalise 1-5 → (x-1)/4
class PairwiseJudge:      # grader_id "pairwise", kind "pairwise"; used by compare, not per trial
    async def prefer(self, case, a: TrialOutput, b: TrialOutput) -> PairwiseVerdict
        # ask twice: (A,B) then (B,A); consistent → winner; inconsistent → "tie" with details.position_bias=True
```
`_trace_text` turns `tool_calls` into lines (`name(args≤200 chars) → ok`). Judge cost is metered separately: wrap the call in `adk_utils.metered()` and put the result in `Score.cost`.

#### 2.6 Services

**`services/trial_runner.py`** (**NEW**, about 260): `class TrialRunner` holds what `EvalRunner._run_case`, `_run_turn`, `_go_on`, `_approve_and_run` and `_collect` do today, moved here and generalised.
```python
def __init__(self, agent: EvaluableAgent, *, user_id: str, metadata_base: JsonObject, timeout_s: float)
async def run(self, item: TrialInput, fixtures: Fixtures, *, session_id: str) -> TrialOutput
```
- Session: `f"eval-{run_id[:8]}-{case_id[:8]}-{trial}"`. Today's `user_id="eval"` becomes the **owner's id** for user-agent runs, because `agent_tasks` refuses another user (R1).
- Metadata: `{**item.metadata, "agent": agent_id, "agentVersion": version}`.
- Wraps the turn in `asyncio.timeout(timeout_s)` and `metered()`. Cost: `TrialCost` from `Meter.by_model()` with `EvalsConfig.token_prices` gives `usd`.
- The trace comes from the extended `PlanTrace` plus `agent.products()`, `agent.shown()`, and **NEW** `agent.citations(session_id)` and `agent.steps(session_id)` (R12).
- The `finally` block calls `agent.release(session_id)` and **NEW** `agent.erase(session_id)` (section 6).

**`services/runner.py`** (MOVED `EvalRunner`, about 180): keeps the signature `EvalRunner(agent, *, judge).run(dataset, *, runs=1) -> EvalReport`. Internally it converts each `EvalCase` to `(TrialInput, legacy GraderSpecs)` with **NEW** `legacy_specs(case) -> list[GraderSpec]` (in `graders/legacy.py`), runs `TrialRunner`, grades, and then maps the `Verdict` back to an `EvalResult` (`tools_correct = score("tools").passed`, `plan_diff = score("plan").reasons`, and so on). It stays sequential, matching the CLI's current behaviour. CLI concurrency is opt-in with `--concurrency`.

**`services/run_service.py`** (**NEW**, about 340): `class EvalRunService`
```python
def __init__(self, store: EvalStore, trials: TrialStore, agents: AgentVersions, agent: EvaluableAgent,
             registry: GraderRegistry, judge: JudgeCompleter, progress: ProgressSink, limits: EvalsConfig,
             embedder: Embedder | None = None, prompts: PromptRegistry | None = None)
async def execute(self, run_id: str, *, cancelled: asyncio.Event | None) -> RunStatus      # the outbox handler's body
async def _plan(self, run: RunRecord) -> list[tuple[StoredCase, int]]                     # (case, trial_index), minus done_keys
async def _one(self, run, case, trial_index, budget: Budget) -> TrialRecord
def summarize(self, trials: list[TrialRecord], specs: list[GraderSpec], k: int) -> RunSummary   # stats.* per grader & overall
```
`Budget` (**NEW**, a dataclass in the same file) has `spent_usd`, `tokens`, `limit_usd`, `limit_tokens`, `add(cost) -> bool` and `exceeded`. Section 6 has the details.

**`services/evals_service.py`** (**NEW**, about 380; split datasets into `dataset_service.py` if it passes 400). These are the API use cases. Every method takes `ident: RequestIdentity`, checks ownership (a dataset belongs to its `owner`, and its `agent_id` must be owned via `AgentVersions`), and raises `reader_error(NotFoundError, "evals.not_found", …)` following the `UserAgentsService.owned` pattern. Add keys to `evals/messages.en.yaml` and `messages.fr.yaml` (**NEW**).

Methods:
- `list_datasets`, `create_dataset`, `get_dataset`, `update_dataset`, `delete_dataset`
- `add_cases`, `update_case`, `delete_case`
- `import_cases` (sync below 500 rows; otherwise it publishes nothing and returns 413, so P1 is sync only)
- `cases_from_feedback`, `suggest_graders`
- `start_run` (validate, freeze the spec, `put_run(status="queued")`, `publish_run`), `get_run`, `list_runs`, `cancel_run`, `trials`, `rate_trial` (human score)
- `compare(run_a, run_b)` (paired stats over the shared `case_id`s)
- `judges` CRUD
- `monitors` CRUD (P2)

**`services/importers.py`** (**NEW**, about 260): `sniff(filename, data) -> Literal["csv","xlsx","jsonl","yaml"]`, `preview(data, fmt, *, rows=20) -> ImportPreview(columns, rows, suggested: ColumnMapping)`, and `parse(data, fmt, mapping: ColumnMapping) -> list[StoredCase]`. YAML goes through the existing `EvalDataset.model_validate` and then `from_legacy(EvalDataset) -> (StoredDataset, list[StoredCase])`, which keeps legacy fields under `expectations.legacy`. CSV uses `csv.DictReader` with an encoding sniff (utf-8-sig). XLSX uses lazy `openpyxl`. Errors are reported per row as `ImportError(row, message)`.

**`services/from_feedback.py`** (**NEW**, about 150): `cases_from_feedback(feedback: list[MessageFeedback], transcripts, steps) -> list[StoredCase]`. **Move** the logic of `feedback_cli._case` here and have the CLI call it, so there is one implementation. Thumbs-down cases get `tags=["feedback","down"]` and an empty `expectations` that a human fills in. `cases_from_session(messages, steps)` handles the "save this conversation as a case" flow.

**`services/suggest.py`** (**NEW**, about 160): `infer_output_type(cases) -> OutputType` uses heuristics: expected values that parse as JSON, numeric, short label sets (≤ 20 distinct values means classification), tool calls in steps, or echarts/mermaid fences. The LLM fallback is `suggest.md`. `propose_graders(output_type, cases, registry) -> list[GraderSpec]` defaults from `Grader.output_types`.

**`services/augment.py`** (**NEW**, about 120): `augment(cases, completer, *, n_per_case, kinds=("paraphrase","typo","adversarial")) -> list[StoredCase]` with `source="augment"` and `source_ref=parent case_id`.

**`services/insights.py`** (**NEW**, P2, about 180): `cluster_failures(trials, embedder, *, k: int | None = None, seed=0) -> list[FailureCluster]`. It embeds `reasons + response[:500]` with `Embedder.embed`, runs numpy k-means (k = `max(2, round(sqrt(n/2)))`, 20 iterations with k-means++ init), and labels each cluster with the judge (one call per cluster).

**`services/align.py`** (**NEW**, P2, about 140): `agreement(judge_scores, human_scores) -> Alignment(cohen_kappa, accuracy, confusion, n)`. `suggest_threshold()` sweeps thresholds to maximise kappa.

**`services/monitor.py`** (**NEW**, P2, about 160): `MonitorService.due(now)` and `fire(monitor)` publish `evals.monitor`. The scheduling shape follows `schedules.services.rule` and `ScheduleLoop`; reuse the cron helper if it is exposed, otherwise use plain `interval_hours`.

**`services/synth/`** (P3) `graph.py` (about 200, `build_graph(chunks, completer) -> KnowledgeGraph`) and `goldens.py` (about 200, `goldens(graph, completer, *, n, kinds=("single_hop","multi_hop","not_found")) -> list[StoredCase]`). **`simulate.py`** (P3, about 220): `ConversationSimulator(persona, goal, max_turns)` drives `TrialRunner` turn by turn, with the user's message produced by `simulate_user.md`. **`replay.py`** (P3, about 200): `Cassette` records `(tool_name, args_hash) → result` from `tool_audit_log`/`turn_steps` on a recording run and serves them on replay. It needs a tool-execution seam (R13).

**`services/jobs.py`** (**NEW**, about 220): section 5.

#### 2.7 Infra (`evals/infra/stores/*`)
`DatabaseEvalStore(dsn)` and `DatabaseTrialStore(dsn)` follow `DatabaseUserAgentStore` (`self.db = DatabaseConnector(dsn)`, `@transactional`, `get_current_session()`). `add_trial` uses insert-or-ignore on `uq_eval_trials_key`, through the dialect-specific `on_conflict_do_nothing` that the outbox store already uses (check `outbox/infra/stores/database_outbox_store.py`). Budget about 300 and 250 lines.

#### 2.8 Composition root (`agent_bootstrap`)
- **`agent_bootstrap/app/evaluation.py`** (CHANGED, 333 lines today). Move the new adapter methods to **NEW** `agent_bootstrap/app/evaluation_server.py` (about 200):
  - `class AgentUnderServerEval(AgentUnderEval)` adds `citations(session_id)` (from `components.rag.citation_store`), `steps(session_id)` (from `components.stores.step_store.for_session`, as `feedback_cli` does), and `erase(session_id)`, which calls the session service's delete path so ADK sessions, `chat_messages`, `turn_steps` and the index are purged.
  - `class UserAgentVersions(AgentVersions)` over `UserAgentStore`.
  - `class AppEventProgress(ProgressSink)` over `components.stores.app_events.publish(owner, AppEvent(event_type=EVAL_PROGRESS, …))`.
- **`agent_bootstrap/factory/evals.py`** (**NEW**, about 160): `build_evals(config, components, after: After) -> EvalsService | None` plus `register_eval_jobs(outbox, evals)`, and
  ```python
  EVALS = registration("evals", EvalsService, enabled=lambda s: s.config.evals.enabled and s.config.user_agents.enabled,
                       service=lambda s: must(build_evals(s.config, s.components, s.after), "evals"),
                       router=lambda evals, guards: evals_routes.build_router(evals=evals))
  ```
  Append `EVALS` to `LATE_LEAVES` in `factory/leaf_list.py`. Add `evals: EvalsService | None = None` to `Services` (`agent_bootstrap/api/services/__init__.py`) and `evals: bool` to `Features` (`api/models/catalog.py`). In `app/lifecycle.py::start_outbox`, call `register_eval_jobs(outbox, services.evals)`.
  - Ordering check: the handlers must be registered before `outbox_startup`. `start_outbox` currently receives `components` only, so pass the service in or register it in `Agent.__init__` once it is built (R6).
- **`stores.py`**: `eval_store=DatabaseEvalStore(dsn) if config.evals.enabled else None`, and the same for the trial store. Add fields to `components.Stores`.
- **`common/events.py`**: `EVAL_PROGRESS = "eval_progress"`, `EVAL_RUN_SETTLED = "eval_run_settled"`.
- **`agent_bootstrap/database/tables.py`**: add `evals` to the imports and `*evals.TABLES`.
- `user_agents.on_deleted` is wired to `EvalsService.agent_deleted(agent_id)`.

---

### 3. DB schema: Alembic `0003_evals_schema`

Conventions taken from the code:
- No FKs anywhere in the toolkit's tables, so ids are indexed plain columns and cascades happen in services (R7).
- Dates are `UtcDateTime`; JSON is `sa.JSON`.
- Names go through `naming.table_name` (prefix-safe).
- Any `session_id` column is erased with its session unless `OUTLIVES_SESSION` is set.

| Table | Columns (type, null) | PK / unique / indexes | Erasure |
|---|---|---|---|
| `user_agent_versions` | `version_id` String(64); `agent_id` String(64); `version` Integer; `status` String(16) ('published'\|'draft'); `snapshot` JSON; `template_version` String(64) default ''; `fingerprint` String(64); `note` Text default ''; `created_by` String(256); `created_at` UtcDateTime server_default now | PK `version_id`; `uq_user_agent_versions_agent_version (agent_id, version)`; `ix_user_agent_versions_agent (agent_id, created_at)` | no `session_id` |
| `user_agents` (ALTER) | + `current_version` Integer NOT NULL server_default '0' | — | — |
| `eval_datasets` | `dataset_id` String(64); `owner` String(256); `agent_id` String(64) null; `name` String(256); `description` Text; `output_type` String(32); `graders` JSON ('[]'); `version` Integer; `fingerprint` String(64); `created_at`, `updated_at` | PK; `ix_eval_datasets_owner (owner, agent_id)` | — |
| `eval_cases` | `case_id` String(64); `dataset_id` String(64); `position` Integer; `input` JSON; `expectations` JSON ('{}'); `tags` JSON ('[]'); `split` String(8) ('quick'\|'full'); `source` String(16); `source_ref` String(256) default ''; `created_at`, `updated_at` | PK; `ix_eval_cases_dataset (dataset_id, position)` | — |
| `eval_dataset_versions` | `dataset_id` String(64); `version` Integer; `fingerprint` String(64); `case_ids` JSON; `graders` JSON; `created_at` | PK (`dataset_id`,`version`) | — (a run pins a version; a case edit bumps it) |
| `eval_judges` | `judge_id` String(64); `owner` String(256); `name` String(256); `current_version` Integer; `created_at`, `updated_at` | PK; `ix_eval_judges_owner` | — |
| `eval_judge_versions` | `judge_id` String(64); `version` Integer; `spec` JSON; `fingerprint` String(64); `created_at` | PK (`judge_id`,`version`) | — |
| `eval_runs` | `run_id` String(64); `owner` String(256); `dataset_id` String(64); `dataset_version` Integer; `agent_id` String(64) null; `agent_version` Integer null; `target` JSON; `spec` JSON (frozen `RunSpec`); `fingerprint` String(64); `status` String(24); `progress_done` Integer; `progress_total` Integer; `spent_usd` Float; `spent_tokens` Integer; `summary` JSON null; `error` Text null; `baseline_run_id` String(64) null; `monitor_id` String(64) null; `created_at`, `started_at` null, `ended_at` null | PK; `ix_eval_runs_owner (owner, created_at)`; `ix_eval_runs_agent (agent_id, agent_version)`; `ix_eval_runs_dataset (dataset_id)` | — |
| `eval_trials` | `trial_id` String(64); `run_id` String(64); `case_id` String(64); `trial_index` Integer; `session_id` String(256); `passed` Boolean null; `score` Float null; `response` Text; `trace` JSON; `cost` JSON; `error` Text null; `started_at`, `ended_at` | PK; `uq_eval_trials_key (run_id, case_id, trial_index)`; `ix_eval_trials_run (run_id)` | **`info={OUTLIVES_SESSION: "a trial's record outlives the scratch session it ran in"}`**. Without it, erasing the scratch session would delete the trial (R8). |
| `eval_scores` | `score_id` String(64); `trial_id` String(64); `run_id` String(64); `grader_id` String(64); `name` String(256); `kind` String(16); `value` Float null; `passed` Boolean null; `label` String(256) null; `reasons` JSON; `details` JSON; `judge_version` String(80) null ("judge_id@v"); `by` String(256) null (human); `created_at` | PK; `ix_eval_scores_trial (trial_id)`; `ix_eval_scores_run_grader (run_id, grader_id)` | — |
| `eval_monitors` (P2) | `monitor_id` String(64); `owner`; `agent_id`; `dataset_id`; `spec` JSON; `interval_hours` Integer; `alert_drop` Float; `enabled` Boolean; `next_at` UtcDateTime; `last_run_id` String(64) null; `created_at`, `updated_at` | PK; `ix_eval_monitors_due (enabled, next_at)` | — |
| `eval_insights` (P2) | `insight_id` String(64); `run_id`; `clusters` JSON; `created_at` | PK; `ix_eval_insights_run` | — |

Models live in `evals/models/db.py` as `SQLModel, table=True` classes: `EvalDatasetRow`, `EvalCaseRow`, `EvalDatasetVersionRow`, `EvalJudgeRow`, `EvalJudgeVersionRow`, `EvalRunRow`, `EvalTrialRow`, `EvalScoreRow`, `EvalMonitorRow`, `EvalInsightRow`, with `TABLES = (...)`. This is about 260 lines; if it grows past 400, split into `db.py` and `db_runs.py`, both re-exported by `models/__init__.py`. The migration must match these **exactly**, because `test_migration_history` autogenerates a diff against them.

**Migration steps**
1. **NEW** `migrations/schema_0003/__init__.py`, `schema_0003/evals.py` (`TABLES` creation order plus `create()`; follow the `library.py` style, about 220 lines) and `schema_0003/agents.py` (`upgrade_agents()`: `op.add_column(t("user_agents"), sa.Column("current_version", sa.Integer(), nullable=False, server_default="0"))`, create `user_agent_versions`, then **backfill**).
2. Backfill in `agents.py`: `conn = op.get_bind()`, select every `user_agents` row and insert one `user_agent_versions` row per agent with `version=1`, `status='published'`, `snapshot` built from the row's columns, `fingerprint` = sha256 of canonical JSON, and `created_by=owner`. Then `UPDATE user_agents SET current_version=1`. Use `sa.table()`/`sa.column()` lightweight constructs. **Do not import** `UserAgentRow`, because migrations must be frozen. Generate `version_id` with `uuid4().hex`.
3. **NEW** `versions/0003_evals_schema.py`: `revision="0003_evals_schema"` (17 characters, which is ≤ 32), `down_revision="0002_toolkit_schema"`. `upgrade()` calls `agents.upgrade_agents()` then `evals.create()`. `downgrade()` drops the eval tables in reverse, drops `user_agent_versions`, and drops `user_agents.current_version` (use `op.batch_alter_table` for SQLite).
4. Update `tests/agent_bootstrap/database/test_migration_history.py`: `applied == ["0003_evals_schema", "0002_toolkit_schema", "0001_toolkit_baseline"]`, and the revisions list in `test_every_revision_id_fits…`.
5. **NEW** test `tests/agent_bootstrap/database/test_migration_0003_backfill.py`: upgrade to 0002, insert two `user_agents` rows, upgrade to head, and assert one v1 per agent with matching fingerprints and `current_version=1`.
6. `tests/agent_bootstrap/test_session_erasure.py`: add a case where deleting a session leaves its `eval_trials` row in place.

---

### 4. HTTP API: `/v1/evals/...`

Every route uses `ident: CallerIdent` (`infrastructure.web`), which requires a signed-in caller. Ownership is enforced in `EvalsService`, so another user's resource returns 404. These routes are not session-scoped, so there are no `SessionAccess` guards. Handlers only call the service (`check_routes`). The wire models live in `evals/models/api.py` and subclass `common.models.ApiModel` (camelCase). Each one needs a matching TS interface in `examples/frontend/libs/ai-toolkit/backend/src/models/eval.models.ts` or `check_model_pairs` fails. That file belongs to the frontend chapter, but the names are fixed here.

Router split: `evals/api/routes.py` (datasets, cases, imports, suggest) and `evals/api/run_routes.py` (runs, compare, judges, monitors, SSE). Each has a `build_*_router(*, evals: EvalsService | None) -> APIRouter | None`, and the registration mounts both.

| # | Method | Path | Request | Response (status) | operation_id | Phase |
|---|---|---|---|---|---|---|
| 1 | GET | `/v1/evals/datasets?agentId=` | query | `DatasetsResponse` | `evals.datasets.list` | P1 |
| 2 | POST | `/v1/evals/datasets` | `DatasetBody` | `DatasetInfo` 201 | `evals.datasets.create` | P1 |
| 3 | GET | `/v1/evals/datasets/{dataset_id}` | — | `DatasetInfo` | `evals.datasets.get` | P1 |
| 4 | PATCH | `/v1/evals/datasets/{dataset_id}` | `DatasetPatch` | `DatasetInfo` | `evals.datasets.update` | P1 |
| 5 | DELETE | `/v1/evals/datasets/{dataset_id}` | — | 204 | `evals.datasets.delete` | P1 |
| 6 | GET | `/v1/evals/datasets/{dataset_id}/cases?split=&tag=` | `Paging` | `CasesResponse` | `evals.cases.list` | P1 |
| 7 | POST | `/v1/evals/datasets/{dataset_id}/cases` | `CasesBody` (1..500) | `CasesResponse` 201 | `evals.cases.add` | P1 |
| 8 | PATCH | `/v1/evals/datasets/{dataset_id}/cases/{case_id}` | `CasePatch` | `CaseInfo` | `evals.cases.update` | P1 |
| 9 | DELETE | `/v1/evals/datasets/{dataset_id}/cases/{case_id}` | — | 204 | `evals.cases.delete` | P1 |
| 10 | POST | `/v1/evals/imports/preview` | multipart `file` | `ImportPreview` | `evals.imports.preview` | P1 |
| 11 | POST | `/v1/evals/datasets/{dataset_id}/imports` | multipart `file` + `mapping` JSON (`ColumnMappingBody`) | `ImportResult` 201 | `evals.imports.commit` | P1 |
| 12 | POST | `/v1/evals/datasets/{dataset_id}/from-feedback` | `FromFeedbackBody` (since, rating, limit) | `ImportResult` | `evals.cases.fromFeedback` | P2 |
| 13 | POST | `/v1/evals/datasets/{dataset_id}/from-session` | `FromSessionBody` (sessionId, messageId) | `CaseInfo` 201 | `evals.cases.fromSession` | P2 |
| 14 | POST | `/v1/evals/datasets/{dataset_id}/suggest` | — | `GraderSuggestions` | `evals.graders.suggest` | P1 |
| 15 | POST | `/v1/evals/datasets/{dataset_id}/split` | `SplitBody` (fraction, seed) | `DatasetInfo` | `evals.datasets.split` | P2 |
| 16 | POST | `/v1/evals/datasets/{dataset_id}/augment` | `AugmentBody` | `JobAccepted` 202 | `evals.datasets.augment` | P3 |
| 17 | POST | `/v1/evals/datasets/{dataset_id}/synth` | `SynthBody` (sources, n, kinds) | `JobAccepted` 202 | `evals.datasets.synth` | P3 |
| 18 | GET | `/v1/evals/graders` | — | `GraderCatalog` (id, kind, outputTypes, paramsSchema JSON Schema) | `evals.graders.catalog` | P1 |
| 19 | POST | `/v1/evals/runs` | `RunBody` | `RunInfo` 202 | `evals.runs.start` | P1 |
| 20 | GET | `/v1/evals/runs?agentId=&datasetId=` | `Paging` | `RunsResponse` | `evals.runs.list` | P1 |
| 21 | GET | `/v1/evals/runs/{run_id}` | — | `RunInfo` (with `summary: RunSummaryInfo`) | `evals.runs.get` | P1 |
| 22 | POST | `/v1/evals/runs/{run_id}/cancel` | — | `RunInfo` 202 | `evals.runs.cancel` | P1 |
| 23 | GET | `/v1/evals/runs/{run_id}/trials?failed=&grader=` | `Paging` | `TrialsResponse` | `evals.trials.list` | P1 |
| 24 | GET | `/v1/evals/runs/{run_id}/trials/{trial_id}` | — | `TrialInfo` (trace + scores) | `evals.trials.get` | P1 |
| 25 | POST | `/v1/evals/runs/{run_id}/trials/{trial_id}/rating` | `HumanRatingBody` | `ScoreInfo` 201 | `evals.trials.rate` | P2 |
| 26 | GET | `/v1/evals/runs/{run_id}/events` | — | SSE (`EvalProgressEvent`) | `evals.runs.events` | P1 |
| 27 | GET | `/v1/evals/compare?a=&b=&metric=` | query | `CompareResponse` | `evals.runs.compare` | P1 (stats), P2 (pairwise) |
| 28 | POST | `/v1/evals/compare/pairwise` | `PairwiseBody` (a, b, judgeId) | `JobAccepted` 202 | `evals.runs.pairwise` | P2 |
| 29 | GET | `/v1/evals/runs/{run_id}/insights` | — | `InsightsResponse` | `evals.insights.get` | P2 |
| 30 | POST | `/v1/evals/runs/{run_id}/insights` | — | `JobAccepted` 202 | `evals.insights.start` | P2 |
| 31 | GET/POST | `/v1/evals/judges` | — / `JudgeBody` | `JudgesResponse` / `JudgeInfo` 201 | `evals.judges.list` / `.create` | P2 |
| 32 | GET/PATCH | `/v1/evals/judges/{judge_id}` | — / `JudgePatch` (new version) | `JudgeInfo` | `evals.judges.get` / `.update` | P2 |
| 33 | POST | `/v1/evals/judges/{judge_id}/align` | `AlignBody` (runId) | `JobAccepted` 202 | `evals.judges.align` | P2 |
| 34 | GET/POST | `/v1/evals/monitors` | — / `MonitorBody` | `MonitorsResponse` / `MonitorInfo` | `evals.monitors.list` / `.create` | P2 |
| 35 | PATCH/DELETE | `/v1/evals/monitors/{monitor_id}` | `MonitorPatch` | `MonitorInfo` / 204 | `evals.monitors.update` / `.delete` | P2 |

User-agent version routes, added to `user_agents/api/routes.py` (P1):

| Method | Path | Body | Response | operation_id |
|---|---|---|---|---|
| GET | `/v1/agents/{agent_id}/versions` | — | `AgentVersionsResponse` | `agents.versions.list` |
| GET | `/v1/agents/{agent_id}/versions/{version}` | — | `AgentVersionInfo` | `agents.versions.get` |
| PUT | `/v1/agents/{agent_id}/versions/draft` | `AgentPatch` | `AgentVersionInfo` | `agents.versions.draft` |
| POST | `/v1/agents/{agent_id}/versions/{version}/restore` | — | `AgentInfo` | `agents.versions.restore` |

`RunBody`: `datasetId`, `agentId`, `agentVersion: int | None` (None means current, 0 means draft), `graders: list[GraderSpecBody] | None` (None means the dataset's), `trials: int = 1 (1..20)`, `subset: "all"|"quick"|list[str]`, `budgetUsd: float | None`, `concurrency: int | None`, `seed: int = 0`, `baselineRunId: str | None`. The service returns 409 when another run of the same owner is `running` and `max_concurrent_runs_per_user` (an EvalsConfig field to add, default 2) is reached. It returns 422 for unknown graders, and the pre-flight estimate (cases × trials × avg cost of the last run, else a model-based guess) returns 402-style 422 `evals.budget_too_small` when it exceeds the budget.

**SSE** (route 26). This mirrors `app_events/api/routes.py` (`EventSourceResponse`). The route first emits a `snapshot` (the current `RunInfo`), then subscribes to the owner's app-event stream (`open_stream(user_id)` as `events.stream` does), filtered on `data.runId`, and closes after `eval_run_settled`. Event payload `EvalProgressEvent`: `{type: "trial_done"|"progress"|"run_settled"|"budget_warning", runId, done, total, passed, failed, errored, spentUsd, trial?: TrialBrief}`. `EvalRunService` emits `progress` throttled to at most 1 per 500 ms and `trial_done` for every trial. The same events also reach `/v1/events`, so the UI can choose either.

---

### 5. Outbox jobs (`evals/services/jobs.py`)

The pattern is `export/services/jobs.py`: a closure handler, then `outbox.registry.register(HandlerRegistration.of(...), replace=True)`. The aggregate id is the run, dataset or judge id, so `OutboxService.cancel_aggregate(run_id)` reaches it.

| event_type | Payload (**NEW**, subclass `outbox.BaseOutboxPayload`) | Registration | Handler behaviour |
|---|---|---|---|
| `evals.run` | `EvalRunPayload(run_id: str, user_id: str)` | `max_attempts=3, retry_delay_s=30, lease_s=600, timeout_s=limits.run_timeout_s (default 6h), concurrency=2, fairness_key_field="user_id", on_dead_letter=_mark_failed` | `await run_service.execute(run_id, cancelled=ctx.cancellation_token)`. Resumable: `_plan` skips `done_keys`, so a retry after a pod death does not re-run finished trials. |
| `evals.monitor` | `EvalMonitorPayload(monitor_id: str, user_id: str)` | `max_attempts=1, concurrency=1` | Creates an `eval_runs` row from the monitor's spec (`monitor_id` set) and publishes `evals.run`. When that run settles, `run_service` compares it against `last_run_id` (`stats.paired_diff`). A significant drop larger than `alert_drop` sends `AppEvent(EVAL_ALERT)` to the owner. |
| `evals.synth` | `EvalSynthPayload(dataset_id, user_id, sources: list[str], n: int, kinds: list[str])` | `max_attempts=2, timeout_s=1800, concurrency=1, fairness_key_field="user_id"` | `synth.graph.build_graph`, then `goldens`, then `store.put_cases(source="synth")`, then app event `eval_dataset_changed`. |
| `evals.insights` | `EvalInsightsPayload(run_id, user_id)` | `max_attempts=2, concurrency=1` | `insights.cluster_failures`, then write `eval_insights`, then app event. |
| `evals.align` | `EvalAlignPayload(judge_id, judge_version: int, run_id, user_id)` | `max_attempts=2, concurrency=1` | Joins the `eval_scores` of kind `judge` and kind `human` on `trial_id`, runs `align.agreement`, and stores the result in `eval_judge_versions.spec.alignment`. |
| `evals.augment` (P3) | `EvalAugmentPayload(dataset_id, user_id, n_per_case, kinds)` | as for synth | `augment.augment`. |

Helpers: `async def publish_run(outbox, payload)` → `outbox.publish("evals.run", payload.run_id, payload)`, and the same for the others. `register_eval_handlers(outbox, *, runs: EvalRunService, synth: …, insights: …, align: …)` registers only what was built. `_mark_failed(event, ctx, reason)` sets the run to `failed` with the error and emits `run_settled`.

---

### 6. How a run executes, step by step

1. `POST /v1/evals/runs` → `EvalsService.start_run(body, ident)`:
   1. Load the dataset (owner check) and its current `eval_dataset_versions` row. Create one if the cases changed since the last version, using `snapshot.fingerprint` over the case ids and contents.
   2. `AgentVersions.resolve(agent_id, version, owner=ident.user_id)` loads the `user_agent_versions` row (current, specific or draft). A missing version gives 404. A `template_gone` agent gives 409 `user_agents.template_gone` (reuse the existing message).
   3. Validate graders with `GraderRegistry.validate` (422 on bad params). Resolve judge specs to `judge_id@version`.
   4. Select the subset (`split == "quick"`, or tags). Check `cases × trials ≤ max_trials_per_run`.
   5. Freeze the `RunSpec` and compute the fingerprint with `snapshot.run_fingerprint(agent_fp, dataset_fp, graders, judges, seed)`.
   6. In **one transaction**, insert the `eval_runs` row (`status="queued"`, `progress_total`) and call `outbox.publish("evals.run", …)`. The outbox write joins the current transaction, which is how `export` does it. Verify that `OutboxService.publish` uses the ambient session (R6).
   7. Return `RunInfo` with 202.
2. The outbox worker claims the event and calls the handler, which calls `EvalRunService.execute(run_id, cancelled=token)`:
   1. Load the run. If it is already `cancelled`/`succeeded`, return (idempotent). Set it to `running` with `started_at` and emit `progress`.
   2. Read fixtures once. Today `read_fixtures(dataset.corpus_paths, …)` reads paths on disk. For stored datasets, P1 supports **no fixtures**; P2 adds a `fixtures` JSON on the dataset that references artifact ids (R14).
   3. Build `todo = [(case, i) for case in cases for i in range(trials)] − done_keys(run_id)`, shuffled with `random.Random(seed)` so a budget cut-off does not bias towards the first cases.
   4. Concurrency: `asyncio.Semaphore(min(spec.concurrency or limits.max_concurrency, limits.max_concurrency))` and an `asyncio.TaskGroup`. Each task does the following:
      - check `cancelled.is_set()` or the DB status `cancelling` (re-read every 10 trials, which covers a cancel from another pod; see R5) and `budget.exceeded`; if either holds, skip;
      - call `TrialRunner.run(...)` with `session_id=f"eval-{run_id[:8]}-{case_id[:8]}-{i}"`, `user_id=owner` and metadata `{"agent": agent_id, "agentVersion": n}`. It runs under `asyncio.timeout(trial_timeout_s)` and `metered()` and uses the same `_go_on` loop as today (replies, approve, pauses);
      - call `grade_all(registry, ctx, specs)` concurrently. Judge calls go through `JudgeCompleter`, so judge spend is metered inside each `Score.cost`;
      - `budget.add(trial.cost + judge costs)`. If the budget is now exceeded, set a flag, emit `budget_warning`, and let in-flight trials finish without starting new ones;
      - write the trial and its scores in one transaction (`TrialStore.add_trial` is idempotent on `uq_eval_trials_key`), increment `progress_done` and `spent_*` with `UPDATE … SET progress_done = progress_done + 1`, and emit `trial_done`;
      - in `finally`, call `agent.release(session_id)` (RAG and collab, as today), then `agent.erase(session_id)` unless `keep_trial_sessions` is set. A failed erase is logged with `eval_session_erase_failed` and does not fail the trial.
   5. Errors:
      - A turn exception becomes `TrialOutput.error`. The trial is recorded with `passed=False` and is counted as `errored`, not as failed (the report keeps the 💥 distinction).
      - A grader exception becomes `Score.error`.
      - A judge failure becomes that score's error, and the trial's `passed` ignores the non-required judge only when `required=False`.
      - An infrastructure error (DB down) propagates, the outbox retries, and `done_keys` resumes the work.
   6. Aggregation: `summarize(trials, specs, k=trials)` produces, per grader and overall:
      - `n`, `mean`;
      - a CI via `stats.bootstrap_ci(values, clusters=case_ids)` when there are several trials, else `wilson`;
      - pass rate, `pass_at_k`/`pass_pow_k` from per-case counts (`c` passes of `n` trials);
      - cost totals and percentiles (p50/p95 latency);
      - by tag.

      With `baseline_run_id`, it also computes `compare()` (below). The summary is stored on `eval_runs.summary`.
   7. Final status:
      - `cancelled` if cancelled;
      - `budget_exceeded` if the budget stopped it (the partial summary is still stored and marked `partial: true`);
      - `succeeded` otherwise.

      Set `ended_at`, then emit `run_settled` (`EVAL_RUN_SETTLED`). Each run is wrapped in `infrastructure.observability.spans.span("evals.run", "CHAIN", {...})`, and each trial in `span("evals.trial", "AGENT")`.
3. Cancel: `POST …/cancel` sets the status to `cancelling` in the DB and calls `outbox.cancel_aggregate(run_id)`. That sets the token on the pod that holds the run, or cancels the row if it is still pending, in which case the service sets the run straight to `cancelled`.
4. Compare: `compare(a, b)` refuses runs whose `dataset_id` differs (422). It intersects `case_id`s and builds per-case pass rates.
   - Binary metrics with `trials == 1`: `mcnemar_exact(b01, b10)` plus a `wilson` CI per side.
   - Continuous metrics or several trials: `paired_diff` (cluster bootstrap) and `permutation_test(paired=True)`.
   - Several graders: Holm across them (`holm`).
   - It always reports `mde(n_cases, p0=a.pass_rate)`, and reports `tost(margin)` when the caller asks "is B no worse?" (`?equivalence=0.02`).
   - A fingerprint mismatch on graders or judges adds a warning `graders_differ`.

---

### 7. Backward compatibility

- **Imports**: `evals/__init__.py` re-exports every name it exports today (all 43 in `__all__`) from their new locations. A **NEW** test, `tests/evals/models/test_public_surface.py`, asserts that `set(evals.__all__) >= OLD_NAMES`. `agent_bootstrap/factory/prompts.py` keeps `from adk_agentic_toolkit.evals import EVALS_PROMPTS`.
- **YAML datasets**: `load_dataset`, `load_sub_agent_dataset` and `load_retrieval_dataset` keep their signatures and validation, including the `_no_task` error on `expected_task`. `EvalRunner.run(dataset, runs=)` still returns an `EvalReport` with identical fields and the same `passed` semantics, because the legacy graders map one-to-one. **Golden test**: run every existing test in `tests/evals/*` unchanged after the move. They are relocated to `tests/evals/services/…` and `tests/evals/models/…` because `check_layout._check_tests` requires the folders, but their assertions do not change.
- **Optional new YAML keys** on `EvalCase` (in `models/case.py`): `graders: list[GraderSpec]`, `expectations: JsonObject`, and `trials` at dataset level. A case that has none of them behaves as before.
- **CLI**: every flag of `eval`, `eval-sub-agents` and `eval-retrieval` stays. Additions:
  - `--trials N` (an alias for `--runs` when no graders are given; real repeated trials with `pass@k` when they are);
  - `--concurrency N` (default 1, which preserves today's ordering);
  - `--stats` (adds CIs to the markdown);
  - `--gate paired --baseline report.json` (LATER; section 9);
  - `eval-import FILE --mapping m.json --out dataset.yaml`, which converts CSV/XLSX/JSONL to YAML through `importers`.

  `regression()` stays. `--gate paired` is the statistical alternative.
- **Report JSON**: the `EvalReport` JSON format is unchanged, so old `--baseline` files still load.
- **User agents**: `/v1/agents` responses gain `currentVersion` (add it to `AgentInfo` and to the front's `agent.models.ts`; `check_model_pairs`). The `PATCH` behaviour is unchanged. Turns without `agentVersion` still read the live row.
- **`feedback export`**: same output. It now calls `evals.services.from_feedback.case_of(...)`.

---

### 8. Test plan

Tests mirror the folders (`tests/evals/{models,helpers,services,infra,api}`).

| Test file (NEW unless noted) | Key cases |
|---|---|
| `tests/evals/helpers/test_stats.py` | `wilson(0,0)`, `wilson(5,10)` ≈ (0.237, 0.763); `pass_at_k(10,3,1)==0.3`, `pass_at_k(n,0,k)==0`, `pass_pow_k(n,n,k)==1`; `mcnemar_exact(0,0).p==1`, `(0,10).p<0.01`; `holm` against a textbook example; permutation sign-flip is symmetric; seeded bootstrap is deterministic; a cluster bootstrap is wider than an iid one on correlated data; `tost` passes when the CI is inside the margin; `mde` is monotone in n; `_z(0.975)≈1.95996`. |
| `tests/evals/helpers/test_snapshot.py` | Key order does not change the fingerprint; float repr is stable; different graders give a different run fingerprint. |
| `tests/evals/helpers/test_templating.py` | Renders all 4 vars; an unknown var raises; `{0.__class__}` stays literal (no format injection); whitespace `{{ inputs }}` works. |
| `tests/evals/helpers/test_echarts.py`, `test_mermaid.py` | A valid bar/line option; mismatched data length; `{value:}` items; flowchart TD/LR, edge labels, subgraph; parse error carries a line number. |
| `tests/evals/helpers/test_subset.py` | Every stratum is represented; the fraction is respected; seed determinism. |
| `tests/evals/services/graders/test_legacy.py` | For each existing fixture case, the legacy graders produce the same booleans and diffs as before the move (parametrised over the current tests' fakes). |
| `test_structured.py`, `test_documents.py`, `test_visuals.py`, `test_trajectory.py`, `test_behaviour.py`, `test_citations.py` | Per grader: pass, fail with reasons, not applicable (`value=None`), bad params rejected by `Params`; trajectory modes exact / in_order / subsequence / any_order with arg matchers; the safety grader catches `injection_hits`; spreadsheet is skipped cleanly without openpyxl. |
| `test_judge.py` | `make_judge` rejects unknown vars; multi-trial mean and agreement; 1-5 normalisation; pairwise position swap gives a tie when inconsistent; judge failure becomes `Score.error`. Uses a `FakeCompleter`. |
| `tests/evals/services/test_trial_runner.py` | Timeout gives an error trial; metadata carries `agent`/`agentVersion`; `release` and `erase` are always called; tool args are captured in `tool_calls`. |
| `tests/evals/services/test_run_service.py` | Concurrency cap (count in-flight in a fake); budget stop (no new trials after it is exceeded, status `budget_exceeded`, partial summary); cancel via token and via DB status; resume skips `done_keys`; summary shape. Uses in-memory `EvalStore`/`TrialStore` written in the test. |
| `tests/evals/services/test_evals_service.py` | Ownership 404s; `start_run` validates graders, freezes the spec and publishes once; compare refuses different datasets; human rating stored. |
| `test_importers.py`, `test_from_feedback.py`, `test_suggest.py` | CSV with BOM, XLSX (skip without openpyxl), JSONL, legacy YAML round trip (`from_legacy`); per-row errors; feedback becomes cases with tags; output-type inference table. |
| `tests/evals/services/test_jobs.py` | Handlers registered with the right `event_type`/`fairness_key_field`; dead-letter marks the run failed. |
| `tests/evals/infra/stores/test_database_eval_store.py`, `test_database_trial_store.py` | SQLite: CRUD, idempotent `add_trial`, `done_keys`, indexes used by list queries. |
| `tests/evals/api/test_routes.py`, `test_run_routes.py` | Every operation_id mounted; 401 without ident; 404 on another user's resources; 202 + `RunInfo` on start; SSE yields a snapshot then events, then closes on settle. |
| `tests/user_agents/services/test_versions.py` | Create gives v1; update with a change gives v2; update without a change keeps v; restore gives n+1 with the old fields; draft does not touch the live agent; delete drops versions. |
| `tests/agent_bootstrap/factory/test_agent_tasks_versions.py` | `agentVersion` resolves the snapshot, not the live row; a client-sent `agentVersion` is refused (`SERVER_KEYS`). |
| `tests/agent_bootstrap/database/test_migration_history.py` (CHANGED), `test_migration_0003_backfill.py`, `test_session_erasure.py` (CHANGED) | Section 3. |
| `tests/agent_bootstrap/cli/test_eval_cli.py` (CHANGED) | Old flags give identical output; `--trials`, `--concurrency`, `eval-import`. |
| `tests/evals/models/test_public_surface.py` | Old names are still exported. |

---

### 9. Ordered task list

Each task is 0.5 to 2 days. Every task ends green on `make check`, which covers `tach check --exact`, `check_layout`, `check_file_sizes`, `check_model_pairs`, `check_routes`, docs-check, typecheck and tests.

#### P1: foundation and the UI run loop

1. **P1-01: move `evals` into the ability layout (1.5 d).** Move the files as listed in section 1, re-export from `__init__`, update `tach.toml` and `ABILITIES`, and move `tests/evals/*` into folders. *AC:* every existing test passes with unchanged assertions; `check_layout` and `tach --exact` are green; the public-surface test passes.
2. **P1-02: `helpers/stats.py` + tests (1.5 d).** *AC:* section 8 cases pass; numpy only; no function over 60 lines.
3. **P1-03: `helpers/snapshot.py`, `templating.py`, `subset.py` (0.5 d).** *AC:* tests pass.
4. **P1-04: grading models + `GraderRegistry` + `grade_all` (1 d).** *AC:* `Verdict` rules unit-tested; a grader exception becomes an error score.
5. **P1-05: legacy graders, and `EvalRunner` rebuilt on `TrialRunner` + graders (2 d).** *AC:* a golden comparison of `EvalReport` JSON before and after on the existing fakes is byte-equal, apart from the new optional fields.
6. **P1-06: `PlanTrace.tool_calls` with args (0.5 d).** *AC:* the trajectory grader can read args; existing plan tests are unchanged.
7. **P1-07: structured graders (classification, multi_label, field_match, numeric) (1.5 d).**
8. **P1-08: trajectory + behaviour (ask/refuse/not_found) + cost_latency graders (1.5 d).**
9. **P1-09: `make_judge`, `JudgeGrader` multi-trial, `judge_v2.md` (1 d).** *AC:* injection-safe templating; judge cost recorded.
10. **P1-10: user-agent versions: model, store, service, routes (2 d).** *AC:* section 8 version tests pass; `AgentInfo.currentVersion` on both server and front.
11. **P1-11: migration 0003 (versions + backfill + eval tables) (1.5 d).** *AC:* migration history test (head = 0003, empty diff, downgrade to nothing, both prefixes); backfill test.
12. **P1-12: `agentVersion` server key → `ReaderAgents` with version (1 d).** *AC:* a pinned version runs the snapshot; a client-sent key is refused.
13. **P1-13: eval stores (infra) (1.5 d).** *AC:* SQLite store tests pass; `OUTLIVES_SESSION` on `eval_trials`; erasure test.
14. **P1-14: `EvalRunService` (concurrency, budget, cancel, resume, summary) (2 d).**
15. **P1-15: outbox job `evals.run` + registration in lifecycle (1 d).** *AC:* an end-to-end test with the memory broker runs a two-case dataset to `succeeded`.
16. **P1-16: server adapters `AgentUnderServerEval` (citations, steps, erase), `UserAgentVersions`, `AppEventProgress` (1.5 d).** *AC:* after a run, the trial sessions are gone from the session index and `chat_messages`.
17. **P1-17: `EvalsService` datasets, cases, runs, compare (stats only) (2 d).**
18. **P1-18: API routes, models/api.py, SSE, `EVALS` late leaf, `Features.evals` (2 d).** *AC:* every P1 row of the endpoint table is mounted with its operation_id; `check_model_pairs` passes (front interfaces added together with the frontend chapter); routes contain no logic.
19. **P1-19: importers (CSV/JSONL/YAML; XLSX lazy) + preview/commit routes (1.5 d).**
20. **P1-20: `suggest.py` + `/suggest` + `/graders` catalog (1 d).**
21. **P1-21: config section, docs, README, config reference regenerated (0.5 d).**

#### P2: richer grading, the feedback loop, monitoring

22. **P2-01:** documents graders (sections, required_facts, section_judge) (1.5 d).
23. **P2-02:** citations / faithfulness grader + adapter citations from `citation_store` (1.5 d).
24. **P2-03:** chart (ECharts) and diagram (mermaid) graders + helpers (2 d).
25. **P2-04:** spreadsheet grader (openpyxl, artifact lookup) (1 d).
26. **P2-05:** safety grader over `processors.builtin` (1 d).
27. **P2-06:** human ratings route + `eval_scores.by` (0.5 d).
28. **P2-07:** judge registry with versions (routes 31–32) (1 d).
29. **P2-08:** `align.py` + `evals.align` job (1 d).
30. **P2-09:** pairwise judge with position swap + `evals/compare/pairwise` (1.5 d).
31. **P2-10:** `from_feedback.py` (refactor `feedback_cli._case`) + from-session route (1 d).
32. **P2-11:** stratified split route (0.5 d).
33. **P2-12:** `insights.py` k-means over the embedder + `evals.insights` job (1.5 d).
34. **P2-13:** monitors (table, service, `evals.monitor` job, alert event) (2 d).
35. **P2-14:** stored fixtures (dataset references artifact ids → `Fixtures`) (1.5 d).

#### P3: generation

36. **P3-01:** `augment.py` + job (1 d).
37. **P3-02:** `synth/graph.py` (1.5 d).
38. **P3-03:** `synth/goldens.py` + `evals.synth` job (1.5 d).
39. **P3-04:** `simulate.py` multi-turn simulator + grader over the whole conversation (2 d).
40. **P3-05:** `replay.py` tool cassette (needs the tool-execution seam, R13) (2 d).

#### LATER: developer mode (repo agents via CLI, CI and pytest)

41. **L-01:** a `RunTarget(kind="repo_agent")` resolver over `AgentBuilder.from_dir` + overlays. The snapshot fingerprint covers `agent.yaml` + overlays + the prompt files hash (1.5 d).
42. **L-02:** pytest plugin `adk_agentic_toolkit.evals.pytest_plugin` (entry point `pytest11`): fixture `eval_agent`, `assert_eval(dataset, *, min_pass=…, graders=…, trials=…)`, which raises with the markdown report (1.5 d).
43. **L-03:** CLI `--gate=paired --baseline report.json --alpha 0.05 --margin 0.0`. It exits 1 only when Holm-adjusted paired tests show a significant drop, and prints the MDE (1 d).
44. **L-04:** repo agents shown in the UI (read-only listing + run), behind `evals.repo_agents_enabled` (1.5 d).
45. **L-05:** CI recipe doc + GitHub Action example (0.5 d).

---

### 10. Risks and unknowns found in the code

- **R1 (run identity).** `agent_tasks()` refuses an agent whose `owner != user_id`, and today's runner uses `user_id="eval"`. Server runs must therefore run as the owner. Their trial sessions are then real sessions of that owner: check whether `Agent.chat_stream` writes a `session_index` row (I found no `.ensure` in the chat path; only `factory/schedules.py` calls it). If it does, eval sessions could appear in `/v1/sessions` until they are erased. Mitigation: mark them with session metadata (`evalRun`, like `SCHEDULED_TASK_KEY`) and filter them from listings, as well as erasing them.
- **R2 (version pinning).** The binding resolves agents live on every turn (`TurnBinding.runs_as`). Pinning needs the `ReaderAgents` signature change, which touches `binding.py`, `factory/flows.py` and `factory/user_agents.py`. Plan steps inherit the bag (`runs_as` comment), so `agentVersion` must survive into plan-step metadata. Verify that `SERVER_KEYS` entries are carried rather than stripped when the server builds a step's bag.
- **R3 (templates change under a version).** A snapshot pins the agent's fields, but `agent_definition` lays them over the **current** template (`content.agent_frames()`). `template_version` is recorded, but older template files are not kept. A run against v1 after a template edit is not v1 as it was. Record this in the run fingerprint and show a warning when `template_version` differs.
- **R4 (judge templating).** `PromptRegistry.render` uses `str.format`, which is unsafe for user-authored templates (format-spec attribute access) and incompatible with `{{var}}`. User judges must use `helpers/templating.py`. Only the built-in `judge.md` keeps going through the registry.
- **R5 (cross-pod cancel).** `CancellationRegistry` is per pod. `OutboxService.cancel_aggregate` says its cancellations cross pods through the broker (`factory/outbox.py` docstring), but confirm this for every broker (memory, Redis, Postgres). Re-reading the DB status every N trials is the fallback.
- **R6 (outbox ordering and transaction).** Handlers must be registered before `outbox_startup` (`app/lifecycle.py::start_outbox`), but `EvalsService` is a late leaf built in `Agent.__init__`. Check that the late leaves exist before `start_outbox` runs. Also confirm that `OutboxService.publish` joins the ambient `@transactional` session, so the run row and the event commit together.
- **R7 (no FKs).** No toolkit table declares a `ForeignKey`, so cascades (agent deleted → versions, datasets, runs) must be done by services. Add the `on_deleted` hook to `UserAgentsService.delete` and a test.
- **R8 (erasure).** `erasure.SessionRows` empties every table with a `session_id` column. `eval_trials.session_id` needs `OUTLIVES_SESSION`, otherwise the trial-session cleanup deletes the results.
- **R9 (mermaid and ECharts).** These are minimal parsers, not the real libraries (no JS runtime). Unsupported diagram kinds (sequence, class) return "not applicable" instead of failing.
- **R10 (spreadsheet output).** I found no current product path that exposes generated XLSX bytes to `AgentUnderEval.products()`. They must come from session artifacts (`artifacts` service, `list_generated`). That is unverified.
- **R11 (guardrail processors).** `ContentFilter`, `PIIScrubber` and `PromptInjectionGuard` take constructor config, so check the defaults before reusing them as graders. Their reject semantics (`StepProcessorReject`) must be mapped to a score rather than raised.
- **R12 (citations per session).** `rag.citation_store` is session-keyed. Confirm that it is filled for turns started through `Agent.chat_stream` outside the HTTP route, the way the CLI calls it.
- **R13 (replay).** No seam was found to substitute tool results at execution time. `replay.py` needs a hook in `tools` (the execution wrapper that writes `tool_audit_log`), so it stays P3.
- **R14 (fixtures).** `Fixtures` and `read_fixtures` are file-path based. UI datasets need artifact-backed fixtures (P2-14). Until then, server runs reject datasets with a `corpus` (422 `evals.fixtures_unsupported`).
- **R15 (layout move size).** Enrolling `evals` in `ABILITIES` is irreversible ("never leaves") and forces the tests to move too. Do P1-01 as a standalone PR with no behaviour change.
- **R16 (feedback ↔ agent).** `message_feedback.skill` holds the task name. For user agents that is `agent_task_name(agent_id)` (`agent_<uuid with underscores>`), so the from-feedback filter must use that mapping, and feedback carries no agent **version**. Join through `turn_id` to `turns` metadata if the version is recorded there (unverified).
- **R17 (cost).** No price table exists. `adk_utils.meter` only counts tokens, so `usd` depends on the new `EvalsConfig.token_prices`, and when a model has no price the budget falls back to the token cap.
- **R18 (`openpyxl`).** It is only in the `rag` extras, so XLSX import and the spreadsheet grader need lazy imports with a clear `ConfigurationError`.


# PART D — FRONTEND IMPLEMENTATION

> Part A section 5 overrides anything below that conflicts with it.

## Frontend implementation: Eval Studio (Angular / Nx / NgRx / signals)

> Root for every path below: `/Users/redaboumahdi/Desktop/adk-ai-toolkit-main/examples/frontend/`. **NEW** marks a file, symbol or key that does not exist yet. Anything not marked NEW was checked in the code.

### 0. Constraints found in the code (read first)

| Constraint | Where it comes from | What it means here |
|---|---|---|
| Component rules apply only to files matching `libs/copilot/features/*/*/src/lib/components/**/*.ts` | `eslint.config.mjs` `COPILOT_COMPONENTS` | A new lib must sit exactly two levels under `features/` (for example `features/library/evaluations`). Every component goes under `components/`. |
| A feature component has no `input()`, `output()` or `model()`. The only exception is a list row's `item` input (`NO_INPUTS`). It has no `effect()` and no `.subscribe()`, and is at most 120 lines | `eslint.config.mjs` (`NO_INPUTS` and the `COPILOT_COMPONENTS` block) | Each screen is one facade provided at component level, with leaf components that read it through `inject(XFacade)`. This is the `AgentPage` pattern. Drawers, steps and cards are sub-components that inject the parent facade. They take no inputs. |
| `@copilot/ui` injects only `ElementRef`, `DestroyRef`, `DomSanitizer`, `ChangeDetectorRef`, `ViewContainerRef`, `TemplateRef`, `Injector` and `READER_LOCALE`. Max 120 lines | `COPILOT_UI` block | The new table, diff and verdict pieces take everything as inputs. Outputs are allowed (`Pager.go`, `ListStates.retried`). |
| Only `*.facade.ts`, `provide-*.ts`, `core/core/**`, `core/data-*`, `shell/**`, `*.cache.ts` and `ui/widgets/**` may import `@mca/ai-toolkit/backend` values, `@angular/router`, `@ngrx/*` or `HttpClient` | `COPILOT_WIRING` | `model/*.ts` files may use `import type { … } from '@mca/ai-toolkit/backend'` (`allowTypeImports: true`), never values. |
| `providedIn: 'root'` is only allowed in `*.cache.ts` | `ROOT_IS_FOR_CACHES` | Provide services in `provide-evaluations.ts` or in the component's `providers`. |
| Max 300 lines per file and 60 lines per function, specs excepted | `max-lines`, `max-lines-per-function` | Split facades by screen region (see §3). Option builders take one function per chart. |
| Icons come only from `UI_ICONS` | `ICONS_ARE_THE_DESIGN_SYSTEMS` | Add the new lucide icons to `libs/copilot/ui/ui/src/lib/icons.ts`. |
| Templates must use message sets, no literal words, no tooltip that repeats the visible text, and no hand-bound fields | `scripts/check_templates.py` (run by `make front-copilot-check`) | All copy goes in `i18n/messages*.ts`. Forms use `form()` from `@angular/forms/signals` with `[formField]`, as `AgentsPageFacade.finding` does. |
| Front wire models are paired by name with `src/adk_agentic_toolkit/**/models/api.py` | `scripts/check_model_pairs.py` | Every interface in `eval.models.ts` has exactly the pydantic class name and camelCase fields. |
| Shell routes stop at `:page/:item` | `libs/copilot/shell/src/lib/provide-shell.ts` (`{ path: ':page/:item' }`) | Deeper state such as a case, a compare baseline or a wizard step goes in query params, read with `PageAddress.asks(name)`. `PageAddress` cannot write query params, so you add a method (§3.0). |
| `EchartViewComponent.option` is JSON text (`input.required<string>()`) and emits no clicks | `libs/ai-toolkit/viewers/src/chart/echart-view.component.ts` | Option builders return `string` (`JSON.stringify(option)`). Clicking a cell or bar to filter is not possible, so offer the same filter as chips or table filters next to each chart. |
| `TurnTimeline` injects `SessionContext`, `ViewerService`, `PlaceLinks` and the collab-document links | `libs/copilot/ui/widgets/src/lib/turn-timeline/turn-timeline.ts` | It renders outside a session, but plan chips and file mentions resolve against the session on screen, which here is none. Hand it `planChips: {}` and accept that mentions are inert. `tool-panel` is a *composer tool* host (`ToolContribution`) and **not** a trace viewer, so do not use it for traces. |
| spartan helm in the repo has only `select`, `sonner` and `utils` (`libs/copilot/ui/ui-helm`). brain 1.10.1 ships `tabs`, `progress`, `sheet`, `toggle-group`, `radio-group` and `slider`, but **no table and no stepper** | `node_modules/@spartan-ng/brain` | Data table and stepper are NEW `@copilot/ui` pieces. For tabs, reuse `ui-segmented` (it is already a `role=tablist`). |

---

### 1. Lib layout and wiring

#### 1.1 New libraries

Use two libs so the reviewer pages (domain experts) load without the analytics bundle, and so the 300-line and size gates stay comfortable.

```
libs/copilot/features/library/evaluations/        NEW  @copilot/feature-evaluations
  project.json        name "copilot-feature-evaluations", tags ["scope:copilot","type:feature"], targets {}
  src/index.ts        export * from './lib/provide-evaluations';
  src/lib/
    provide-evaluations.ts
    evals-desk.ts                       (Desk<EvalAsk>, like agents-desk.ts)
    *.facade.ts (+ .spec.ts)            see §3
    model/        pure builders: chart options, rows, verdict words, wizard defaults (+ .spec.ts)
    i18n/         messages.ts, messages.runs.ts, messages.datasets.ts, messages.wizard.ts, messages.compare.ts, messages.graders.ts, messages.spec.ts
    components/   one folder per component (ts + html)

libs/copilot/features/library/eval-review/        NEW  @copilot/feature-eval-review
  (same shape; review queues + pairwise; P3)
```

- `project.json`: copy `libs/copilot/features/library/agents/project.json` and change `name` and `sourceRoot`.
- `tsconfig.base.json` → `compilerOptions.paths`, next to `@copilot/feature-scheduled`: **NEW**
  `"@copilot/feature-evaluations": ["./libs/copilot/features/library/evaluations/src/index.ts"]`,
  `"@copilot/feature-eval-review": ["./libs/copilot/features/library/eval-review/src/index.ts"]`.
- Jest: nothing to add. `libs/copilot/jest.config.ts` covers every `libs/copilot/**` spec.
- `apps/copilot/src/app/app.config.ts`: add `provideEvaluationsFeature()` after `provideScheduledFeature()`, and later `provideEvalReviewFeature()`. The app entry is not linted.

#### 1.2 Feature flag

- `libs/ai-toolkit/backend/src/models/config.models.ts` → `Features`: **NEW** `readonly evals?: boolean;`, with the doc line "Agent evaluation (`evals.enabled`): the `/v1/evals` routes". Also **NEW** `readonly evalReview?: boolean;` if reviewers are enabled separately.
- `FlagName` is `keyof Features`, so every contribution can use `when: 'evals'`. `FeatureFlags.among` filters them, and nothing shows before the catalog answers.

#### 1.3 `provide-evaluations.ts` (NEW)

Model it on `provide-agents.ts` and `provide-scheduled.ts`:

```ts
export const EVALS_PATH = 'evals';            // hub (rail)
export const EVAL_RUN_PATH = 'eval-run';      // /eval-run/<runId>?case=<caseId>&baseline=<runId>&view=compact|full|diff
export const EVAL_DATASET_PATH = 'eval-dataset'; // /eval-dataset/<datasetId>?version=<n>&tab=cases|candidates|lineage|import
export const EVAL_GRADER_PATH = 'eval-grader';   // /eval-grader/<graderId>?tab=builder|align
export const EVALUATE_PATH = 'evaluate';         // /evaluate/<agentId>?step=1..5   (wizard)
export const EVAL_PLAYGROUND_PATH = 'eval-playground'; // /eval-playground/<agentId>
export const EVAL_MONITOR_PATH = 'eval-monitor';       // /eval-monitor/<agentId>

export function provideEvaluationsFeature(): EnvironmentProviders {
  return makeEnvironmentProviders([
    EvalsDesk,
    EvalProgress,                       // follows eval_run app events app-wide (like ScheduledNotices)
    provideEnvironmentInitializer(() => inject(EvalProgress).start()),
    ...contributeSection({ path: EVALS_PATH, title: { en: 'Evaluations', fr: 'Évaluations' }, icon: 'lucideFlaskConical',
      when: 'evals', order: 8, component: () => import('./components/evals-page/evals-page').then((m) => m.EvalsPage),
      news: () => inject(EvalProgress).finishedUnseen }),
    contributePage({ path: EVAL_RUN_PATH, title: {…}, icon: 'lucideFlaskConical', when: 'evals', component: () => import('./components/run-page/run-page').then((m) => m.RunPage) }),
    contributePage({ path: EVAL_DATASET_PATH, … DatasetPage }),
    contributePage({ path: EVAL_GRADER_PATH, … GraderPage }),
    contributePage({ path: EVALUATE_PATH, … WizardPage }),
    contributePage({ path: EVAL_PLAYGROUND_PATH, … PlaygroundPage }),
    contributePage({ path: EVAL_MONITOR_PATH, … MonitorPage }),
    // The entry point on the agent's own page ("Evaluate this agent"), like the scheduled panel:
    contributeAgentPanel({ id: 'evals', order: 20, when: 'evals', component: () => import('./components/agent-evals/agent-evals').then((m) => m.AgentEvals) }),
  ]);
}
```

`contributeAgentPanel` is in `libs/copilot/core/core/src/lib/contributions/agent-panels.ts`. `AgentPageFacade.panels` already loads every `AGENT_PANELS` entry, filtered by flag. The panel finds its agent through `PageAddress.item()` when `page() === 'agents'`, the same way `ProjectTasksFacade` does in `scheduled/src/lib/project-tasks.facade.ts`.

---

### 2. Data layer in `@mca/ai-toolkit/backend`

#### 2.1 `src/models/eval.models.ts` (NEW) plus `export * from './eval.models'` in `src/models/index.ts`

The names must match the pydantic classes in the backend chapter's `src/adk_agentic_toolkit/evals/models/api.py` exactly, with fields in camelCase. `check_model_pairs.py` compares them. Today only `evals/models.py` exists (`EvalCase`, `EvalDataset`, `EvalResult`, `EvalReport`, `Product`, `ProductExpectation`) and `runner.py` (`JudgeVerdict`). The API classes below must be created with these names; reuse the existing field names (`responseScore`, `judgeReasoning`, `toolsCalled`, `promptTokens`, `completionTokens`, `seconds`, `products`, `tags`). Split at 300 lines into `eval.models.ts`, `eval-run.models.ts` and `eval-review.models.ts`.

| Interface (= pydantic name) | Key fields |
|---|---|
| `EvalDatasetInfo` | `datasetId, agentId, name, description, latestVersion, tags: string[], caseCount, splits: Record<string,number>, updatedAt` |
| `EvalDatasetVersionInfo` | `version, tag \| null, caseCount, createdAt, createdBy, parent: number \| null, note` |
| `EvalCaseInfo` | `caseId, input (utterance), history, expected: ExpectedOutput, tags, split: 'quick'\|'full'\|'holdout', status: 'active'\|'candidate'\|'archived', source: 'upload'\|'session'\|'feedback'\|'synthetic'\|'simulated'\|'variant', lineage: CaseLineage \| null, metadata` |
| `ExpectedOutput` | `kind: 'label'\|'labels'\|'fields'\|'number'\|'text'\|'artifact'\|'behaviour'\|'tools'`, `value: JsonValue`, `artifact: ExpectedArtifact \| null`, `rubric \| null`, `tolerance \| null` |
| `ExpectedArtifact` | `mimeType, filename, text \| null` (chart JSON or mermaid text inline), `sessionId \| null`, `artifactId \| null`, `version \| null` (when stored as an artifact) |
| `CaseLineage` | `fromCaseId \| null, fromSessionId \| null, transform \| null, generator \| null` |
| `ColumnMapping` / `ImportPreview` / `ImportResult` | mapping `{column → field}`; preview `{columns, rows: string[][], guessed: ColumnMapping, problems: ImportProblem[]}`; result `{version, added, skipped}` |
| `GraderInfo` / `GraderBody` | `graderId, name, kind: 'code'\|'judge'\|'human'\|'pairwise'\|'decision', family, plain (one-line description), config: JsonObject, yaml, higherIsBetter, threshold, builtIn, judgeVersion \| null` |
| `SuggestedPipeline` / `SuggestedCheck` | `outputKind, checks: SuggestedCheck[] {graderId, plain, why, on: boolean}, quickSplit: string[], k, needsJudge` |
| `CostEstimate` | `cases, trials, modelCalls, tokens, dollars, seconds` |
| `EvalRunBody` | `agentId, agentVersion \| null, draft: AgentDraft \| null, datasetId, datasetVersion, split, k, graderIds, variants: string[]` |
| `EvalRunInfo` | `runId, agentId, agentVersion, datasetId, datasetVersion, split, k, status: 'queued'\|'running'\|'done'\|'failed'\|'cancelled', done, total, startedAt, endedAt, snapshotHash, summary: RunSummary \| null` |
| `RunSummary` | `passRate: Estimate, metrics: MetricEstimate[], byTag: Breakdown[], byGrader: Breakdown[], cost: CostSummary, flaky: number` |
| `Estimate` | `value, low, high, n, method: 'wilson'\|'bootstrap'\|'clustered'` |
| `MetricEstimate` | `graderId, name, plain, estimate: Estimate, higherIsBetter, threshold \| null, passAtK \| null, passHatK \| null` |
| `Breakdown` | `key, label, estimate: Estimate, cases` |
| `ConfusionMatrix` | `graderId, labels: string[], counts: number[][], perClass: ClassMetrics[], kappa \| null` |
| `CostSummary` | `dollars, tokens, latencyP50, latencyP95, latencies: number[]` (or `histogram: {edges, counts}`) |
| `TrialInfo` | `trialId, caseId, trial, sessionId, passed, response, products: Product[], artifacts: TrialArtifact[], scores: GraderScore[], seconds, tokens, dollars, judgeReasoning \| null` |
| `TrialArtifact` | `sessionId, artifactId, version, filename, kind` (renderable by `ArtifactEmbed`) |
| `GraderScore` | `graderId, value, passed \| null, rationale \| null, diff: string[]` |
| `AssessmentInfo` / `AssessmentBody` | `assessmentId, trialId, author, source: 'human'\|'judge'\|'code', rating: 'up'\|'down'\|null, score \| null, comment, createdAt` |
| `InsightCluster` | `clusterId, name, plain, severity, caseIds, share` |
| `CompareResult` | `runId, baselineId, verdict: PairedVerdict, rows: CompareRow[], better, worse, same, configDiff: ConfigDiff` |
| `PairedVerdict` | `outcome: 'better'\|'worse'\|'same'\|'unsure', diff: Estimate, pValue, test: 'mcnemar'\|'paired-bootstrap', plain` |
| `CompareRow` | `caseId, tags, metadata, base: TrialInfo[], current: TrialInfo[], change: 'better'\|'worse'\|'same'\|'flaky'` |
| `ConfigDiff` | `fields: { path, before: JsonValue, after: JsonValue }[]` |
| `AgentVersionInfo` | `agentId, version, hash, createdAt, draft, instructions, model, skills, toolGroups, sources` |
| `ReviewQueueInfo` / `ReviewItemInfo` / `ReviewDecision` | queue `{queueId, name, runId, rubric, pairwise, total, done, mine}`; item `{itemId, trial, other: TrialInfo \| null, reservedBy}`; decision `{rating, pick: 'a'\|'b'\|'tie'\|null, comment, toAssertion: boolean}` |
| `JudgeAlignment` | `graderId, kappa, agreement, disagreements: {trialId, human, judge, rationale}[], proposedRubric \| null, newVersion \| null` |
| `MonitorSeries` / `EvalAlert` | series `{agentId, graderId, points: {at, value, low, high, n}[]}`; alert `{alertId, graderId, threshold, state, firedAt}` |
| `EvalRunNotice` | the app event payload: `{runId, agentId, status, done, total, passRate \| null}` |

In `src/models/app-events.ts` → `AppEventPayloadMap`: **NEW** `eval_run: EvalRunNotice;` and `evals_changed: Readonly<Record<string, never>>;`. Live progress then uses the existing user-scoped `/v1/events` SSE (`EventsFacade.onApp('eval_run')`), the same path as `scheduled_run`. You add no new SSE plumbing.

#### 2.2 `src/core/api/evals-client.ts` (NEW, `EvalsApiClient`, built like `schedules-client.ts`)

Use `private readonly to = apiPath()` and `path\`…\`` for segments. Use `readPage` and `pageParams` for paged lists.

| Method | HTTP |
|---|---|
| `datasets$(agentId?)` | `GET /evals/datasets?agentId=` → `{datasets}` |
| `datasetsPage$(ask, page)` | same with paging headers |
| `dataset$(id)` / `createDataset$(body)` / `deleteDataset$(id)` | `GET/POST/DELETE /evals/datasets[/{id}]` |
| `versions$(id)` / `tagVersion$(id, v, tag)` | `GET /evals/datasets/{id}/versions`, `PUT …/versions/{v}/tag` |
| `cases$(id, v, ask, page)` | `GET /evals/datasets/{id}/versions/{v}/cases?split=&tag=&q=` (paged) |
| `saveCase$`, `deleteCase$`, `moveCases$(ids, split)` | `POST/PATCH/DELETE …/cases[/{caseId}]`, `POST …/cases/split` |
| `previewImport$(id, file, mapping?)` | `POST /evals/datasets/{id}/import/preview` (multipart) |
| `importCases$(id, file, mapping)` | `POST /evals/datasets/{id}/import` |
| `fromSessions$(id, sessionIds)` | `POST /evals/datasets/{id}/from-sessions` |
| `candidates$(id, page)` / `acceptCandidates$` / `rejectCandidates$` | `GET/POST …/candidates[/accept\|/reject]` |
| `generate$(id, body)` / `variants$(id, body)` | `POST …/synth`, `POST …/augment` (both outbox jobs, followed by `eval_run`-style notices) |
| `suggest$(agentId, datasetId)` | `POST /evals/suggest` → `SuggestedPipeline` |
| `estimate$(body: EvalRunBody)` | `POST /evals/runs/estimate` → `CostEstimate` |
| `runs$(ask, page)` / `run$(id)` / `startRun$(body)` / `cancelRun$(id)` | `GET /evals/runs?agentId=&datasetId=&status=`, `GET/POST /evals/runs[/{id}]`, `POST …/{id}/cancel` |
| `trials$(runId, ask, page)` / `trial$(runId, trialId)` | `GET /evals/runs/{id}/trials?tag=&grader=&passed=&cluster=` |
| `trialTurns$(runId, trialId)` | `GET /evals/runs/{id}/trials/{tid}/turns` → `SessionTurns` (the same shape as `AiToolkitApiClient.getTurns$`) |
| `confusion$(runId, graderId)` / `insights$(runId)` | `GET …/confusion?grader=`, `GET …/insights` |
| `compare$(runId, baselineId)` | `GET /evals/compare?run=&baseline=` |
| `agentVersions$(agentId)` | `GET /agents/{id}/versions` |
| `graders$()` / `grader$(id)` / `saveGrader$` / `attach$` | `/evals/graders…` |
| `align$(graderId, labels)` | `POST /evals/graders/{id}/align` |
| `assess$(trialId, body)` / `assessments$(trialId)` | `/evals/trials/{tid}/assessments` |
| `queues$()` / `queue$(id)` / `nextItem$(id)` / `decide$(id, itemId, body)` | `/evals/review-queues…` |
| `monitor$(agentId, range)` / `alerts$(agentId)` / `saveAlert$` | `/evals/monitoring/{agentId}…` |
| `playground$(body)` | `POST /evals/playground` (runs quick split with a draft, returns `EvalRunInfo`) |

Register it in `src/core/provide.ts` → `API_CLIENTS`. Export it in `public-api.ts`.

#### 2.3 Facades: `src/features/evals/` (NEW)

Use `ReadList`, `ReadOnce` and `PagedList` (signals). Do not add an NgRx slice. The feedback feature's actions, effects and reducer exist because chat streaming dispatches into it. Eval data is page-scoped, so it should follow the `SchedulesFacade` design: no reducer, and no changes to `store/effects.ts` or `store/reducers.ts`.

- `evals.facade.ts` → `EvalsFacade`:
  - `datasets = new ReadList<EvalDatasetInfo>(() => api.datasets$(), d => d.datasetId, () => m().failures.evalsUnread)`. The `evalsUnread` key is **NEW** in `src/i18n/messages.model.ts`, `messages.en.ts` and `messages.fr.ts`.
  - `runs` is a `ReadList` of recent runs (first page).
  - `graders` uses `ReadOnce`, because the built-in library is fixed per deployment, plus a `ReadList` for custom graders.
  - List factories in the style of `runsList()`: `datasetsList()`, `casesList()`, `trialsList()`, `runsPage()`, `candidatesList()`, each returning a `PagedList` and kept alive by the caller.
  - Writes return an observable with `tap(keep/drop)`, as `SchedulesFacade.create` does.
  - Constructor: `events.onApp('eval_run')` → `runs.change(...)` plus `changed$` Subject. `events.onApp('evals_changed')` → `again()`. `events.connected$` → `again()`. Copy this verbatim from `SchedulesFacade`.
- `eval-review.facade.ts` → `EvalReviewFacade` (P3): queues `ReadList`, `next$`, `decide$`.
- `eval-monitor.facade.ts` → `EvalMonitorFacade`: `series$` and `alerts` `ReadList`.
- Register them in `provide.ts` → `FACADES` and export them from `public-api.ts` together with `EvalsApiClient` and the model types.
- **NEW export** in `public-api.ts`: `export { messagesOfTurns } from './src/features/chat/turn-hydration';`. It already turns `SessionTurn[]` into `Message[]`, which is the exact input `TurnWork.message` needs, so the trace is rendered by the chat's own timeline.

Spec files `evals.facade.spec.ts` and `evals-client.spec.ts` copy `schedules.facade.spec.ts` and `resource-clients.spec.ts`, using `HttpTestingController` and a Subject for `onApp`.

---

### 3. Screens

#### 3.0 Shared pieces (P2, before the screens)

- **Core, NEW** `PageAddress.openAsking(page: string, item: string, asks: Record<string,string|null>)` in `libs/copilot/core/core/src/lib/opening/page-address.ts`. It calls `router.navigate([...], { queryParams: asks, queryParamsHandling: 'merge' })`. Add a spec. Every facade uses it to open or close the case drawer, switch compare views, and move between wizard steps. Reading is done with `computed(() => { this.address.page(); return this.address.asks('case'); })`. `asks` reads `router.url`, so tie it to `page()` and `item()` for reactivity, or add a **NEW** `askSignal(name)` built on the same `NavigationEnd` stream.
- `evals-desk.ts` (NEW, `extends Desk<EvalAsk>` like `AgentsDesk`): `evaluate(agentId)`, `newDataset(agentId?)`, `newGrader()`. Used by the agent panel, the rail action and the hub.
- `eval-progress.facade.ts` (NEW, the counterpart of `ScheduledNotices`): subscribes to `EvalsFacade.changed$` and shows a `toast` when a run ends ("Quick check finished: 84% pass. See results" with an action that calls `address.open(EVAL_RUN_PATH, runId)`). It exposes `finishedUnseen` for the rail dot.
- `expert-view.facade.ts` (NEW, provided once in `provide-evaluations.ts`): `readonly expert = signal(localStorage-backed boolean)`. Every facade reads it. The toggle is a `ui-segmented` labelled "Simple | Expert" in each page header. Expert view shows CIs as numbers, p-values, pass^k, YAML, raw JSON and CSV/JSON export.
- `model/eval-theme.ts` (NEW, pure): `chartColors(theme: ThemeAssets | null): ChartColors` reads `theme.echarts.color` (categorical) and `theme.echarts.visualMap.inRange.color` (sequential). It adds fixed semantic `good`/`bad`/`neutral` hex values only if the theme has none. Facades take `ThemeAssets` from `ConfigFacade.theme()`, the same object `VIEWER_THEME` is bound to in `provide-core.ts`, and pass `ChartColors` into each builder. The builders never read the DOM.
- **Charts:** always `<mca-aiw-echart-view pageFont untitled quiet [height]="240" [option]="facade.x()" />`, imported from `@mca/ai-toolkit/viewers`, the same usage as `ArtifactEmbed`. The facade holds `computed(() => buildX(data, colors, m))` returning a string.

#### 3.1 "Evaluate this agent" wizard (P2)

**Entry.** `components/agent-evals/agent-evals.{ts,html}` (NEW) is the agent panel, through `AgentEvalsFacade` (NEW `agent-evals.facade.ts`). It shows:
- The last run's verdict as a `ui-verdict-badge` (NEW, §4).
- A trend sparkline from `buildTrendOption(..., { spark: true })`.
- The buttons "Evaluate this agent" (`desk.evaluate(agentId)` → `address.open('evaluate', agentId)`), "See all results" and "Try a change" (playground).

With no dataset yet, it shows an `ui-empty art="compass"` with the plain line.

**Route.** `/evaluate/<agentId>?step=1..5&dataset=<id>`.

**Facade.** `wizard.facade.ts` holds state and steps. It must stay under 300 lines, so the step logic moves to:
- `wizard-examples.facade.ts` (step 1)
- `wizard-checks.facade.ts` (steps 2–3)
- `wizard-run.facade.ts` (steps 4–5)

The sub-facades are provided in `WizardPage.providers` and share `WizardState` (NEW plain `@Injectable()` holding signals: `datasetId`, `pipeline`, `labels`, `variants`, `runBody`).

| Step | Components (NEW, under `components/wizard/`) | Reused | Facade API |
|---|---|---|---|
| frame | `wizard-page` (stepper plus the current step via `@switch`) | `ItemHead` (`@copilot/ui`) with `list` = the agent's name and back to the agent page; **NEW** `ui-stepper` | `step()`, `canNext()`, `next()`, `back()`, `go(n)` |
| 1 Examples | `wizard-examples`: three `uiCardTile` choices: Upload a file, From past conversations, Generate for me | `CardTile`, `FilePick` (`accept=".csv,.xlsx,.jsonl,.yaml"`), `ui-column-map` (NEW, §3.2, shared with the dataset import), `ListStates` | `pick(files)`, `preview` (`ImportPreview`), `mapping` form, `sessions` (`SessionsFacade` paged list with a checkbox row), `generate(count)` |
| 2 What a good answer is | `wizard-checks`: each `SuggestedCheck` is a row with a switch, `plain` and `why`; "Add a check" opens the grader library dialog | `ui-row-menu`, `BadgeDirective`; YAML via `TextViewComponent` (`@mca/ai-toolkit/viewers`) in expert view | `pipeline` from `suggest$` (`Loading` while pending), `toggle(graderId)` |
| 3 Calibrate | `wizard-calibrate`: 10 sample answers one at a time, with the answer rendered by `ak-case-output` (§3.4) plus thumbs | `lucideThumbsUp`/`lucideThumbsDown` (already in `UI_ICONS`), `ui-meter` for "7 of 10" | `samples` (first trials of a 10-case dry run), `rate(trialId, 'up'\|'down', comment)`, `agreement` (a live κ sentence after 10) |
| 4 Robustness | `wizard-variants`: chips for typos, rephrasing, other language, longer context, distractor | `ChipDirective` (`aria-pressed`) | `variants` signal |
| 5 Run | `wizard-run`: `ui-segmented` Quick check or Full; `ui-select` for k (1, 3, 5); the estimate line; Start | `Segmented`, `Select`, `ButtonDirective` | `estimate` (calls `estimate$` debounced through `askWhenSettled` from `@copilot/core`), `start()` → `startRun$` → `address.open('eval-run', runId)` |

**i18n.** `i18n/messages.wizard.ts` (NEW), keys under `wizard.*`: `steps[5]`, `examplesTitle`, `uploadTile`, `sessionsTile`, `generateTile`, `mapColumns`, `checksTitle`, `checksLine`, `calibrateTitle`, `calibrateLine(n)`, `agreementSaid(kappaWords)`, `variantsTitle`, `variant.{typos,rephrase,language,context,distractor}`, `runTitle`, `quick`, `full`, `trialsLabel`, `estimate(cases, minutes, dollars)`, `start`, `next`, `back`.

#### 3.2 Datasets list and dataset page (P2; candidates and lineage in P3)

**Hub.** `components/evals-page/evals-page.{ts,html}` (NEW), with `EvalsPageFacade`. The pattern is `scheduled-page.html`: `<ak-list-page>` (from `@copilot/widgets`), `<ui-views>` for **Runs | Datasets | Graders | Review | Monitoring**, `<ui-gallery-tools>` with `ui-search` and `ui-filter-menu` (agent, status), and `<ak-create-button kind="eval_dataset">`. Lists use `ui-list-states` plus `ui-cards-skeleton`.
- Datasets are `li[uiCardTile]` cards (icon `lucideDatabase`, facts "120 cases · v4 · prod-baseline").
- Runs are a `ui-data-table` (NEW) with columns Agent, Dataset, Split, Verdict, Pass rate (with CI in expert view), Cost and When. A running row shows a `ui-meter`.
- The list uses `foundList()` from `@copilot/core` over `EvalsFacade.datasets.items` and `status`, exactly like `AgentsPageFacade.found`.

**Dataset page.** `/eval-dataset/<id>?version=&tab=`, `DatasetPageFacade` (NEW, `dataset-page.facade.ts`), and `dataset-cases.facade.ts` for the table and selection. The read uses `oneThing({ id, held, read: id => evals.readDataset$(id) })`.

| Component (NEW) | Contents | Reused |
|---|---|---|
| `dataset-page` | `ItemHead` (rename and delete through `AskFirst`), `ItemHero`, and a `ui-segmented` tab bar: Cases, Import, Candidates (count), Versions, Lineage | `ItemHead`, `ItemHero`, `Segmented`, `Loading`, `Empty` |
| `dataset-versions` | A version list modelled on the skill page's version list (`skills/src/lib/components/skill-page/skill-page.html` §"Its versions"), with a `uiBadge` for the tag ("baseline", "prod") and a menu to set the tag | `BadgeDirective`, `RowMenu`, `TooltipDirective` |
| `dataset-cases` | Split filter chips (Quick, Full, Holdout, with counts), a tag `ui-filter-menu`, `ui-search`, and a `ui-data-table` with columns Input (`previewOf` from `@copilot/util`), Expected (a one-line summary), Tags, Split and Source. Selection opens a bulk bar: Move to split, Add tag, Archive | `FilterMenu`, `Search`, `Pager` (`ui-pager` with `page`, `count` and `go`), NEW `ui-data-table` |
| `case-editor` (dialog through `contributeDialog({ id: 'eval-case', when: 'evals' })`) | Input, expected kind (`ui-select`), value or rubric text, tags | `Dialog`, `FieldDirective`, `Select`, `ComboInput` |
| `dataset-import` | `FilePick` → `ui-column-map` → a preview grid → Import | `SheetViewComponent` with the `[table]="{ name, rows }"` input (from `@mca/ai-toolkit/viewers`) shows the preview rows. Problems appear in a `FieldErrors` list |
| `column-map` | One `ui-select` per source column, with the options from `ExpectedOutput` fields plus "ignore" | `Select` |
| `dataset-candidates` (P3) | An inbox in the style of `scheduled/.../inbox-page.html`: candidate rows with source badges (Synthetic, From a conversation, Variant, Simulated) and Accept or Reject per row or in bulk | `ListStates`, `RowMenu`, `BadgeDirective` |
| `dataset-lineage` (P3) | A mermaid `graph LR` from `model/lineage-diagram.ts` (NEW, a pure `lineageMermaid(cases): string`), rendered by `MermaidViewComponent` (`[text]`) | `MermaidViewComponent` |

**i18n.** `messages.datasets.ts`, keys `datasets.*`: `title`, `line`, `newDataset`, `cases(n)`, `splits.{quick,full,holdout}`, `sources.{upload,session,feedback,synthetic,simulated,variant}`, `importTitle`, `columnFor(col)`, `ignore`, `previewRows(n)`, `imported(n, skipped)`, `candidatesTitle`, `accept`, `reject`, `versions`, `tagAs`, `lineage`.

#### 3.3 Runs list and live progress (P2)

- The list is the "Runs" view of the hub (above). It also appears in a short form, "Runs on this dataset", on the dataset page and in the agent panel. Both read `EvalsFacade.runsPage()` with `{agentId}` or `{datasetId}`.
- Live progress uses no polling. `EvalsFacade` follows `eval_run` and applies `runs.change(r => r.runId === n.runId ? {...r, status, done, total} : r)`. The run page's header renders `ui-meter [value]=done [max]=total` plus `LiveStatus` from `@copilot/widgets` (`live-status/live-status`) with "Running 37 of 120 cases… about 3 minutes left". The ETA comes from `model/run-eta.ts` (NEW, a pure `etaOf(run, now)`). There is also a Cancel button (`cancelRun$`, asked first through `AskFirst`).
- When `status` turns `done`, the run facade calls `refresh(runId)` to load `summary`. Copy `scheduled` `TaskPageFacade`'s "a run under way is watched".

#### 3.4 Run detail (P2; clusters and confusion in P2 if the backend provides them, else P3)

**Route.** `/eval-run/<runId>?case=<caseId>&baseline=<runId>&view=…&tag=&grader=&passed=`. If `baseline` is present, `RunPage` swaps the body to `<ak-compare>` (§3.5).

**Facades** (NEW):
- `run-page.facade.ts`: run, summary, verdict words, header actions (Compare with…, Re-run, Export).
- `run-charts.facade.ts`: every chart option string.
- `run-cases.facade.ts`: the trials `PagedList`, filters from the query, and the drawer.
- `case-drawer.facade.ts`: the trial, `trialTurns$` → `messagesOfTurns` → `TurnWork`, and assessments.

Each is provided in `RunPage.providers`.

**Components** (NEW, `components/run/…`):

```
run-page            ItemHead (dataset › run), @if reading/missing (Loading/Empty), progress header, then sections
 ├ run-verdict      plain banner: ui-verdict-badge + sentence + "what to do next" button
 ├ run-metrics      grid of metric cards: name, plain line, big %, CI bar (chart: metric-bars), threshold tick
 ├ run-breakdown    ui-segmented "By topic | By check" + echart (breakdown bars) + chips to filter cases
 ├ run-confusion    echart heatmap + per-class table (ui-data-table), shown for label graders only
 ├ run-cost         two figures (p50/p95, $) + echart latency histogram
 ├ run-issues       insight clusters as uiCardTile rows (name, share, severity badge) → filter cases by cluster
 ├ run-cases        filters + ui-data-table (case, tags, verdict per grader as ✓/✗ badges, score, s, $) + ui-pager
 └ case-drawer      ui-dialog size="xl" (side sheet look) opened by ?case=
     ├ case-io        Input; Expected | Actual side by side (ak-case-output ×2)
     ├ case-checks    per-grader GraderScore: pass/fail badge, plain rationale (judgeReasoning), diff lines (ui-diff-view)
     ├ case-trace     ak-turn-timeline [item]="facade.work()"  (one per trial; ui-segmented "Try 1 | 2 | 3" when k>1)
     └ case-assess    thumbs + comment (signal form) + list of assessments; "Turn this comment into a check" (P3)
```

**`ak-case-output`.** Reuse the chat's viewers rather than building new ones. This should be a NEW **widget** in `@copilot/widgets` (`libs/copilot/ui/widgets/src/lib/case-output/case-output.ts`), because it must inject `ArtifactsFacade` and widgets may do that. Inputs: `expected: ExpectedArtifact | null`, `artifact: TrialArtifact | null`, `text: string`.
- If there is a stored artifact (`sessionId`, `artifactId`, `version`), render `<ak-artifact-embed [sessionId] [artifactId] [version] [filename] [kind]>` from `@copilot/widgets` as is. It already switches between chart (`EchartViewComponent`), diagram (`MermaidViewComponent`), sheet (`SheetViewComponent` with `objectUrl`), image, markdown and text, which is identical to chat.
- If there is inline expected `text`, reuse the private `textView()` decision from `artifact-embed.ts`. Move it out into an exported `viewOfText(mimeType, filename)` (**NEW export** in the same file) so `case-output` can pick between `mca-aiw-echart-view`, `mca-aiw-mermaid-view` and `mca-aiw-markdown-view` (`MarkdownViewComponent`, `@mca/ai-toolkit/editors/text`).
- For a memo or deck (collab document products, `Product.ref` such as `memos/…`), render a `uiCardTile` with the `Product.stats` facts and an "Open" button. Opening calls `CollabDocumentLinks` (from `@copilot/core`, as used by `TaskPageFacade`) with the trial's `sessionId`, which opens the real editor read-only in the workbench. Do not rebuild a deck or memo viewer.
- For plain text answers with `ExpectedOutput.kind` of `text`, `label` or `fields`, use `ui-diff-view` (NEW, §4) in "Diff" mode or two `mca-aiw-markdown-view` in "Side by side".

**Chart builders** (NEW, pure, in `model/`, each with a spec):

| File | Function | Chart |
|---|---|---|
| `model/metric-bars.ts` | `metricBarsOption(metrics: readonly MetricEstimate[], c: ChartColors, m): string` | Horizontal bars (`value`), a `custom` series for CI whiskers [low, high], and a `markLine` at `threshold`. Bars are coloured `good` or `bad` by threshold and `higherIsBetter` |
| `model/breakdown-bars.ts` | `breakdownOption(rows: readonly Breakdown[], c, m): string` | Sorted horizontal bars with CI whiskers. Group n appears in the axis label ("Pricing (n=14)") |
| `model/confusion-heatmap.ts` | `confusionOption(cm: ConfusionMatrix, c, m): string` | `heatmap` series. x = predicted, y = expected. `visualMap` uses `c.sequential`, and row-normalised % shows as the label |
| `model/latency-histogram.ts` | `latencyOption(cost: CostSummary, c, m): string` | Bar histogram (bins computed here if raw `latencies` are given, with a `binsOf(values, n)` helper) plus `markLine`s at p50 and p95 |
| `model/forest-plot.ts` | `forestOption(verdict: PairedVerdict, perMetric: readonly {name; diff: Estimate}[], c, m): string` | A paired-difference forest plot: one row per metric, a point at diff, a line from low to high, and a vertical `markLine` at 0. A row is green if its CI is above 0, red if below, grey if it crosses 0 |
| `model/trend-line.ts` | `trendOption(series: MonitorSeries, c, m, opts?: { spark?: boolean; threshold?: number }): string` | Line plus a CI band (two stacked `line` series with `areaStyle`) and a threshold `markLine`. With `spark: true`: no axes or grid, height 48 |
| `model/metadata-bars.ts` (compare) | `byMetadataOption(rows: readonly CompareRow[], key: string, c, m): string` | Grouped bars, base vs current pass rate per metadata value |

All of them return `JSON.stringify(option)` and never set `title`; the section heading names the chart. Each spec asserts the parsed JSON: series count, the CI endpoints in data, the colour chosen per sign, and a no-data case that returns `''` (the template then shows `ui-empty`).

**Verdict words.** `model/verdict-words.ts` (NEW): `runVerdict(summary, threshold, m): { tone: 'good'|'bad'|'unsure', title, line, next }` and `pairedVerdict(v: PairedVerdict, m)`. Pure, with a spec covering every branch, including "too few cases to tell" when `n < 30` or the CI is wider than ±10 points.

**Rows.** `model/case-rows.ts` (NEW): `caseRows(trials, graders, m): DataRow[]` builds the `ui-data-table` rows (pre-formatted cells plus a tone). `model/case-filters.ts`: query param ↔ filter.

**i18n.** `messages.runs.ts`, keys `runs.*`: `title`, `running(done,total)`, `eta(min)`, `cancel`, `cancelAsk`, `verdict.{good,bad,unsure}Title`, `verdict.*Line(...)`, `nextStep.*`, `metrics`, `ci(low,high)`, `byTopic`, `byCheck`, `confusion`, `expectedAxis`, `predictedAxis`, `costLatency`, `p50(s)`, `p95(s)`, `perCase($)`, `issues`, `cases`, `expected`, `actual`, `checks`, `trace`, `attempt(n)`, `assessments`, `thumbsUp`, `thumbsDown`, `commentLabel`, `toAssertion`, `openDocument`, `exportCsv`, `exportJson`.

#### 3.5 Compare (P2)

**Route.** `/eval-run/<runId>?baseline=<runId>&view=compact|full|diff&change=better|worse|flaky|all&hib=1`.

**Facade.** `compare.facade.ts` (NEW) reads `compare$`, the filters, `higherIsBetter` (a signal defaulted from the grader and overridable by the toggle), and the view. `compare-config.facade.ts` loads `agentVersions$` and the `configDiff`.

| Component (NEW) | Contents | Reused |
|---|---|---|
| `compare` (frame) | Baseline `ui-select` (options: other runs on the same dataset version, with the tagged baseline first), then the paired verdict banner | `Select`, NEW `ui-verdict-badge` |
| `compare-verdict` | Badge, the plain explanation, the forest plot (`forestOption`), and in expert view `p = 0.03 (exact McNemar), n = 120 paired` | `EchartViewComponent` |
| `compare-counts` | Three chips: "12 better", "5 worse", "3 flaky", each acting as a filter (`aria-pressed`), plus a "Higher is better" `ui-segmented` toggle (↑ / ↓) | `ChipDirective`, `Segmented` |
| `compare-table` | `ui-data-table` rows with `tone` 'better' or 'worse', which the table renders as a green or red left border and background. View switch: Compact (verdict per grader), Full (both outputs as text), Diff (`ui-diff-view` per row) | NEW `ui-data-table`, `ui-diff-view` |
| `compare-case` (drawer, `?case=`) | Two columns of `ak-case-output` (base vs current), then two `ak-turn-timeline`s side by side, then a JSON diff of the structured output | `TurnTimeline`, NEW `ui-json-diff` |
| `compare-metadata` | A `ui-select` for the metadata key, then a chart (`byMetadataOption`) | `Select`, `EchartViewComponent` |
| `compare-config` | The agent version config diff: instruction text through `ui-diff-view` (word diff), and model, skills and tools through `ui-json-diff` | `ui-diff-view`, `ui-json-diff` |

`model/compare-rows.ts` (NEW): `compareRows(result, filter, hib)` and `counts(result)`. `model/json-diff.ts` (NEW): `jsonDiff(a, b): JsonDiffLine[]` (path, kind added, removed or changed, before, after), a pure recursive walk with a spec.

**Text diff.** **Reuse** `diffWords` from `@mca/ai-toolkit/editors/text` (`libs/ai-toolkit/editors/text/src/kit/diff-words.ts`, exported in its `public-api.ts`). It returns `WordOp[]` (`equal`, `insert`, `delete`) and is capped at `MAX_CELLS`. The ui piece receives the ops as an input: the facade computes `diffWords(a, b)`, and the ui component only paints spans.

**i18n.** `messages.compare.ts`: `baseline`, `pickBaseline`, `better(n)`, `worse(n)`, `flaky(n)`, `same(n)`, `higherIsBetter`, `lowerIsBetter`, `views.{compact,full,diff}`, `paired.{better,worse,same,unsure}`, `pairedLine(diffPts, low, high)`, `expertStats(p, test, n)`, `configChanged(n)`, `byMetadata`, `before`, `after`.

#### 3.6 Review queues for domain experts (P3, lib `eval-review`)

- `provide-eval-review.ts`: `contributePage({ path: 'eval-review', when: 'evals', … ReviewPage })`. It also uses `contributeAccountItem({ id: 'eval-review', order: 20, icon: 'lucideClipboardCheck', label: {…Reviews}, path: 'eval-review', count: () => computed(() => inject(EvalReviewFacade).waiting()) })`. This mirrors the inbox in `provide-scheduled.ts`, so a reviewer finds the queue under their own chip and never needs to open the evals hub.
- `review-page.facade.ts`: the queue list (cards with a progress `ui-meter`), or a single queue when `item()` is set. `review-item.facade.ts`: `nextItem$` (reservation), `decide`, keyboard shortcuts (J/K, 1 = up, 2 = down, A/B/T for pairwise), and progress.
- Components: `review-page`, `review-queue-card`, `review-single` (input + `ak-case-output` + rubric shown as a `mca-aiw-markdown-view` + thumbs + comment form + Skip), `review-pairwise` (two `ak-case-output`s labelled A and B with a random swap, Pick A, Tie or Pick B), and `review-done` (`ui-empty art="compass"`).
- "Comment → assertion": a checkbox "Make this a check" on the comment. When ticked, `decide$` sends `toAssertion: true`, and the backend proposes a grader that lands in the grader inbox.
- i18n `messages.ts` in the lib: `queues`, `progress(done,total)`, `rubric`, `good`, `bad`, `pickA`, `pickB`, `tie`, `skip`, `comment`, `makeCheck`, `allDone`, `shortcuts`.

#### 3.7 Graders library, judge builder, align (P2 library; builder and align in P3)

- Hub view "Graders": `uiCardTile` per grader. Families are filter chips (Labels, Fields, Numbers, Text, Sources, Tools, Behaviour, Safety, Cost). Each card shows the `plain` line and a "Built in" badge.
- `/eval-grader/<id>?tab=about|builder|align`, with `grader-page.facade.ts` and `judge-builder.facade.ts`:
  - **About**: plain description, the datasets and monitors it is attached to, and an Attach action (a dialog with `ui-select` for dataset or monitoring, sampling %, and budget).
  - **Builder** (judge or guideline): a signal form with the criteria list (add/remove rows), score scale, pass threshold and examples. A "Try on 5 cases" button calls `playground$` with only that grader. YAML shows in expert view via `TextViewComponent`.
  - **Align**: the trials labelled by humans and the judge in a `ui-data-table` filtered to disagreements, the κ figure (`ui-meter` scaled 0–1 with a plain line such as "The judge agrees with your experts 8 times out of 10"), the proposed rubric edit as a `ui-diff-view` (word diff of the old and new rubric), and "Save as new judge version".
- `model/grader-cards.ts` and `model/kappa-words.ts` (NEW, pure, with specs).

#### 3.8 Monitoring (P3)

- `/eval-monitor/<agentId>`, `monitor-page.facade.ts` (from `EvalMonitorFacade.series$`). A `ui-select` picks the grader, a `ui-segmented` picks the range (7 d, 30 d, 90 d), and `trendOption` draws the line with its CI band and threshold. The alerts list uses `RowMenu` (edit, mute). "New alert" opens a dialog with grader, threshold and "tell me by" (in-app). Alerts arrive as an app event `eval_alert` (**NEW** key in `AppEventPayloadMap`) and show as a toast through `EvalProgress`.
- The agent panel (§3.1) shows the sparkline built from the same option builder.

#### 3.9 Playground (P2)

- `/eval-playground/<agentId>`, `playground.facade.ts`. On the left, a draft form with instructions (`mca-aiw-note-view` read and textarea edit, as in the agent dialog), a model `ui-select` (options from `ConfigFacade.availableModels()`, shown through `modelName` from `@copilot/util`), and skills. On the right, "Quick check" runs `playground$` with `draft`. The result reuses the `run-verdict`, `compare-counts` and `compare-table` components, because the facade provides a `CompareFacade` stand-in fed by the playground run against the agent's latest run.
- To avoid duplicating that code, make `CompareFacade` take its inputs (`runId`, `baselineId`) from a **NEW** small `CompareSource` injectable. `RunPage` provides one that reads the address. `PlaygroundPage` provides one that reads its own signals.
- Buttons: "Save as new version" (`AgentsFacade.update$` then a new version), "Discard". It never saves silently.

---

### 4. New `@copilot/ui` components (inputs and outputs only, ≤120 lines, plus a story each)

All of them go in `libs/copilot/ui/ui/src/lib/`, are exported from `src/index.ts`, have their words in `src/lib/i18n/messages.controls.ts` (via `READER_LOCALE`) and have a `.spec.ts`.

| Piece | Inputs / outputs | Notes |
|---|---|---|
| `data-table.ts` → `ui-data-table` | `columns: readonly DataColumn[]` (`key, label, align?, width?, sortable?`), `rows: readonly DataRow[]` (`key, cells: Record<string, DataCell>`, `tone?: 'better'\|'worse'\|'muted'`; `DataCell = {text, badge?: 'success'\|'danger'\|'warning', mono?, hint?}`), `sort = model<{key,dir}\|null>()`, `selectable`, `selected = model<readonly string[]>()`, output `opened<string>()` | Uses a native `<table>`, with `aria-sort` and a sticky header. Supports j/k keys. No virtualisation: lists are paged with `ui-pager`, at most 100 rows per page. Styles go in the design system's stylesheet (`check_styles.py`: one file per section). |
| `stepper.ts` → `ui-stepper` | `steps: readonly {label, state: 'done'\|'current'\|'todo'}[]`, output `went<number>()` | An `<ol>` with `aria-current="step"`. |
| `verdict-badge.ts` → `ui-verdict-badge` | `tone: 'good'\|'bad'\|'unsure'\|'running'`, `label: string`, `detail = input('')` | Built on `uiBadge` variants. The word is always shown, never colour alone (rule from `marks.stories.ts`). |
| `diff-view.ts` → `ui-diff-view` | `ops: readonly {kind:'equal'\|'insert'\|'delete'; text}[]` (structurally equal to `WordOp`, so the ui lib does not depend on editors), `mode: 'inline'\|'split'` | Paints `<ins>`/`<del>`. Over 120 lines with split mode? Then split into `diff-view.ts` and `diff-split.ts`. |
| `json-diff.ts` → `ui-json-diff` | `lines: readonly {path, kind: 'added'\|'removed'\|'changed', before: string, after: string}[]` | A rendered list. The facade computes it with `model/json-diff.ts`. |
| `ci-bar.ts` → `ui-ci-bar` (optional, for metric cards without ECharts) | `value, low, high, threshold?, tone` | A tiny CSS bar. Cheaper than an ECharts instance per card. Recommended for the cards, with ECharts used for the comparison charts. |

**Stories** (`libs/copilot/ui/ui/stories/`, NEW `evaluation.stories.ts`, using `documented({ intro, pieces, classes })` from `../.storybook/docs` like `marks.stories.ts`):
- DataTable: plain, sortable, selectable, toned rows, empty
- Stepper: 5 steps at step 3
- VerdictBadge: all tones
- DiffView: inline and split
- JsonDiff
- CiBar

Run `make front-storybook` (port 4400). **New icons** go in `UI_ICONS` (`icons.ts`): `lucideFlaskConical`, `lucideClipboardCheck`, `lucideGitCompare`, `lucideScale`, `lucideActivity`, `lucideBellRing`, `lucideSplit`. They then appear on the Icons story.

---

### 5. Plain-language copy templates (EN, with FR in the same keys)

| Situation | Template |
|---|---|
| Run good | "**Looks good.** {agent} gave a good answer {pct}% of the time on {n} examples (likely between {low}% and {high}%)." |
| Run bad | "**Needs work.** Only {pct}% of answers passed — below your bar of {threshold}%. Most problems: {topCluster}." |
| Run unsure | "**Too early to tell.** With {n} examples the result could be anywhere from {low}% to {high}%. Run the full set to be sure." |
| Paired better | "**This version is better.** It fixed {better} examples and broke {worse}. A real improvement, not luck." |
| Paired worse | "**This version is worse.** It broke {worse} examples that used to pass." |
| Paired unsure | "**No clear difference.** {better} better, {worse} worse — that can happen by chance. Try more examples or more tries per example." |
| Flaky | "{n} examples give a different answer each time — they're marked *unstable*." |
| Check (suggested) | "The answer names the right **{field}**" · "The chart has the expected series" · "It asks before guessing when information is missing" |
| Calibrate | "Rate 10 answers so the automatic grader learns what *you* mean by good." / "The grader now agrees with you {k} times out of 10." |
| Estimate | "About {minutes} min and {cost} for {cases} examples × {k} tries." |
| Progress | "Checking example {done} of {total}… about {min} min left." |
| Empty datasets | "No examples yet. Upload a spreadsheet, pick past conversations, or let us write some for you." |
| Review | "Is this a good answer? Your rating trains the grader." |

Expert view swaps sentences for figures: "pass 0.84 [0.77, 0.89] Wilson, n=120, pass^3 0.71; Δ +6.2 pts [+1.1, +11.4], McNemar p=0.02".

---

### 6. Testing

- **Jest, pure builders** (`model/*.spec.ts`). These are the bulk of the tests, so aim for every branch.
  - Charts: forest colours per CI sign, whiskers equal `[low, high]`, heatmap row normalisation, histogram bins summing to n, an empty input giving `''`.
  - Verdict words, compare rows and counts, json diff (nested, array, type change), lineage mermaid, ETA, case rows and filters.
  - Use `AGENTS_EN`-style exported `EVALS_EN` messages so specs pass words without injection (agents pattern: `i18n/messages.ts` exports `AGENTS_EN`).
- **Jest, facades** (`*.facade.spec.ts`), copying `agent-page.facade.spec.ts`:
  - `TestBed.configureTestingModule` with `{ provide: EvalsFacade, useValue: {...signals, read$: Subject} }`, `PageAddress` stubbed with `item` and `asks` signals, `FeatureFlags`, and `AskFirst`.
  - Assert reading, missing and unread states (`oneThing`), that progress follows a pushed `EvalRunNotice`, that `openAsking` is called with the right query on opening a case or changing the baseline, and that the wizard `next()` is blocked until its step is valid.
- **Jest, toolkit**: `evals-client.spec.ts` (URLs with encoded ids, multipart import, paging), `evals.facade.spec.ts` (`ReadList` keep and drop, `onApp('eval_run')` changes a run, `connected$` re-reads), and `messages.spec.ts` (new keys in EN and FR).
- **Jest, ui**: `data-table.spec.ts` (sort cycles, selection model, `aria-sort`), `diff-view.spec.ts`, `stepper.spec.ts`, `verdict-badge.spec.ts`.
- **i18n parity**: extend `i18n/messages.spec.ts` in each new lib (EN and FR have the same keys, as the existing `agents/src/lib/i18n/messages.spec.ts` does).
- **Smoke** (`scripts/copilot_smoke.py`): add `async def evals(self)` to `Run` and call it after `pages()`:
  ```python
  await self.go("/evals", 4000)
  self.expect("the evals hub", await count(self.page, "ak-evals-page") == 1)
  runs = await self.api("/evals/runs?limit=1")
  if runs and runs.get("runs"):
      rid = runs["runs"][0]["runId"]
      await self.go(f"/eval-run/{rid}", 6000)
      self.expect("a run's verdict", await count(self.page, "ui-verdict-badge") >= 1)
      self.expect("its charts", await count(self.page, "mca-aiw-echart-view") >= 1)
      await self.go(f"/eval-run/{rid}?case=" + (await self.api(f"/evals/runs/{rid}/trials?limit=1"))["trials"][0]["caseId"], 6000)
      self.expect("the case drawer's trace", await count(self.page, "ak-turn-timeline") >= 1)
      await self.shot("eval-run")
  ```
  Also add a check that the agent page shows the `[data-panel=evals]` panel when the flag is on. Writes stay blocked by the existing `guard`, so the smoke stays read-only.
- **Gates**: `make front-check` (the toolkit lib: eslint, madge, tsc, tests), `make front-copilot-check` (eslint structure rules, `check_templates.py`, `check_styles.py`, tsc), `make docs-check` (`check_model_pairs.py`), and `make front-copilot-smoke`.

---

### 7. Ordered task list

#### P1: data contract (blocked on backend P1/P2 `models/api.py`)
1. Add `Features.evals` and the flag type. **Accept when:** `FeatureFlags.enabled('evals')` is true when the catalog says so, and the spec is updated.
2. Add `eval.models.ts` (+ `eval-run.models.ts`, `eval-review.models.ts`), the `AppEventPayloadMap.eval_run` and `evals_changed` entries, and the index export. **Accept when:** `check_model_pairs.py` reports no unpaired field for the evals models.
3. Add `EvalsApiClient` with a spec and register it in `API_CLIENTS`. **Accept when:** every method's URL and params are asserted with `HttpTestingController`.
4. Add `EvalsFacade` (`ReadList`/`PagedList`, events) with a spec, register it in `FACADES`, and update the public-api exports, including `messagesOfTurns`. **Accept when:** a pushed `eval_run` updates `runs.items()` with no HTTP call.
5. Add `PageAddress.openAsking` and `askSignal` with a spec.

#### P2: guided product
6. Scaffold the lib (project.json, tsconfig path, `provide-evaluations.ts`, app.config). **Accept when:** with the flag on, the rail shows "Evaluations" and `/evals` renders an empty hub. With the flag off, the entry is absent and `/evals` redirects.
7. Add the new ui pieces (`ui-data-table`, `ui-stepper`, `ui-verdict-badge`, `ui-diff-view`, `ui-json-diff`, `ui-ci-bar`), their stories and icons. **Accept when:** each is ≤120 lines, injects nothing, has a story and passes `check_templates.py`.
8. Add `model/eval-theme.ts` and all chart builders with specs. **Accept when:** 100% branch coverage on the builders and every output passes `JSON.parse`.
9. Build the hub (Runs, Datasets and Graders views). **Accept when:** search and filters are server-side through `foundList`, with list states for reading, failed, none and unmatched.
10. Build the dataset page (cases, import with column map and preview, versions and tags, splits). **Accept when:** importing a CSV shows the guessed mapping, a preview grid through `SheetViewComponent`, and errors per row, and import creates version n+1.
11. Build the agent panel and the wizard (5 steps). **Accept when:** from a UI agent, a CSV upload leads to a Quick check in ≤5 screens with defaults everywhere. The estimate updates when k changes. Start navigates to the run page.
12. Add live progress and `EvalProgress` toasts. **Accept when:** the meter moves without a reload and the end toast opens the run.
13. Build run detail (verdict, metrics with CI, breakdowns, confusion for label graders, cost and latency, cases table, drawer with `ak-case-output` through `ArtifactEmbed` and `ak-turn-timeline`). **Accept when:** a chart case renders expected and actual with the same component as chat, and the trace shows the tool calls.
14. Build Compare (baseline, counts as filters, higher-is-better toggle, compact/full/diff, JSON diff, side-by-side traces, metadata chart, paired verdict and forest plot, config diff). **Accept when:** the v1 → v2 end-to-end scenario from the plan's Verification section shows red/green rows, flipped cases, the verdict and the instruction diff.
15. Build the playground with `CompareSource`. **Accept when:** nothing is saved unless the user presses "Save as new version".
16. Graders library view with the attach dialog.
17. Expert view toggle everywhere. **Accept when:** in simple mode no p-value or CI number appears, and in expert mode YAML, JSON and CSV export are available.
18. Smoke additions and the gates pass.

#### P3: trust and scale
19. `eval-review` lib (queues, single and pairwise, keyboard, account chip count, comment → assertion).
20. Judge builder and Align tab (κ words, disagreement table, rubric diff, new judge version).
21. Dataset candidates inbox (synthetic, simulated, production, variants) and the lineage mermaid.
22. Issue clusters section and the cluster filter.
23. Monitoring page, trend chart, alerts and the `eval_alert` app event.

#### LATER: developer mode
24. Repo agents (read-only list from `AgentUnderEval` datasets).
25. YAML editing of datasets and graders (reuse `TextViewComponent` for read and an editors text input for write).
26. Import CI run history (an "Imported" badge on runs and the same run page).

#### Lint rules most likely to fail CI
- Run and compare facades go over 300 lines quickly. Split by region (charts, cases, drawer) from the start.
- A drawer or card "wants" an input. Instead, have it read the parent facade, or make it a list row with only `item`.
- Chart builders that reference `ConfigFacade` in `model/` fail the import rule. Pass colours in as a parameter.
- Any literal string in a template (axis names, "n=") fails `check_templates.py`. Chart labels come from `m` passed to the builder.
- `case-output` must be a **widget**, not a ui piece, because it injects `ArtifactsFacade`. It also cannot live in the feature, because the eval-review lib needs it too and features cannot import each other.


# PART G — APPENDIX: DEVOPS & OBSERVABILITY FACT SHEET (current code, source for Part E)

## DevOps / runtime fact sheet for the agent-evaluation feature

Repo: `/Users/redaboumahdi/Desktop/adk-ai-toolkit-main` (paths below are under `src/adk_agentic_toolkit/` unless stated). Each fact comes from the code or docs I read. Unknowns are marked **UNKNOWN**.

**The repo already has an eval system.**
- `src/adk_agentic_toolkit/evals/` holds the datasets, `EvalRunner`, an LLM judge and a markdown/JSON report. It has ports such as `EvaluableAgent` and `JudgeCompleter`.
- `agent_bootstrap/app/evaluation.py` implements those ports over a built `Agent`.
- `agent_bootstrap/cli/eval_cli.py` provides the `eval`, `eval-sub-agents` and `eval-retrieval` commands. They take `--runs`, `--models`, `--baseline`, `--max-regression` and `--json`.
- `examples/backends/copilot/evals/*.yaml` holds about 40 datasets.
- The new `evals.*` outbox jobs should wrap this code rather than rebuild it.

---

### 1. Process model and deployment

**How it runs**
- uvicorn runs a single process with no `workers=` setting.
  - `Agent.serve()` (`agent_bootstrap/app/agent.py:312`) calls `uvicorn.run(self.create_app(), host, port, log_config=uvicorn_log_config())`.
  - The copilot entry point `examples/backends/copilot/app.py` calls `uvicorn.run("app:create_application", factory=True, reload=...)`. Reload is on unless `--no-reload` is passed.
- The CLI runs `python -m adk_agentic_toolkit serve <dir> [--overlay F]` (`__main__.py: cmd_serve`).
- `docs/observability.md` mentions running under gunicorn with a Helm `_logging.tpl` template, but no gunicorn config exists in the repo.

**Everything runs inside the API process, and there is no worker/role switch**
- The FastAPI `lifespan` (`agent_bootstrap/api/app.py:78`) calls `agent.startup()` and then `agent.close()`.
- `Agent.startup()` (`agent.py:133`) runs these steps in order:
  1. `start_tracing`
  2. `ensure_schema` (`db_migrate`)
  3. `start_stores`: turn broker, app-events bus, `recover_stale_turns`, turn sweeper
  4. the extensions' `on_startup`
  5. `lifecycle.start_outbox`: registers the ingest, expire, `sessions.export` and other handlers, then calls `outbox_startup`
  6. `start_queue`: the queue dispatcher sweep
  7. `schedules.loop.start()`, last
- `outbox_startup` (`outbox/services/lifespan.py`) pings the DB, which is fatal only if `outbox.required` is set. It then starts the broker and the cross-pod cancel listener, and creates the asyncio task `run_outbox_worker`, named `"outbox_worker"`.
- I found no `role`, `worker_enabled` or API-only setting. Every pod that serves HTTP also runs the outbox worker, the turn sweeper, the queue sweeper and the `ScheduleLoop`.
- `OutboxService` can be used on its own (`create_outbox_service`, `dispatch_pending`, `drain`; see `outbox/README.md` "Use it on its own"). A separate worker process is therefore possible in code, but nothing ships one.

**Outbox mechanics**

The worker and dispatcher live in `outbox/services/worker.py` and `dispatcher.py`.
- The poll loop wakes when a handler is published or finishes on the same pod, and otherwise every `poll_interval_s` (default 5).
- Every `stale_recovery_interval` cycles (default 10) it runs `recover_stale()` and `purge_settled()`.
- Handlers run in the background. Claims respect capacity: `_free_capacity()` equals `reg.concurrency` minus this pod's in-flight count for that event type.
  - **`concurrency` is a per-pod limit** (`dispatcher._in_flight` is in-process). Cluster-wide parallelism is `concurrency × pods`. The copilot's `rag.yaml` comment assumes 2 pods.
- Per-handler settings (`HandlerRegistration`, `outbox/services/registry.py`):

  | Setting | Default |
  |---|---|
  | `max_attempts` | 3 |
  | `retry_delay_s` | 30, linear backoff |
  | `lease_s` | 300; renewed every `lease_s/3` |
  | `timeout_s` | 3600 |
  | `concurrency` | 1 |
  | `priority` | 0 |
  | `fairness_key_field` | none |
  | `on_dead_letter` | none |

- If a lease is lost, the handler logs `outbox_lease_lost` and stops. A lapsed lease counts as an attempt.
- Scheduling (`OutboxConfig.scheduling`, `outbox/config/config.py`):
  - The strategy is `fair_share` (default), `priority` or `fifo`.
  - `max_in_flight_per_key` caps the rows of one key that may run at once, **across all pods**. Rows without a key are exempt.
  - Claims use a window function plus `FOR UPDATE SKIP LOCKED` (`infra/stores/claim_order.py`, `database_outbox_claims.py`).
- The copilot sets `strategy: fair_share` and `max_in_flight_per_key: 6` (`agent/config/infra.yaml`).
- **The fairness key namespace is shared across event types.** If eval jobs used `user_id` as their key, they would count against the same cap of 6 as that user's document ingestion.
- Cancellation: `cancel_aggregate(aggregate_id)` marks rows `cancelled` and signals running handlers on every pod through the broker. Handlers must poll `ctx.cancellation_token.is_set()` themselves.
  - The broker is `streaming.broker`: `memory` (single pod), `postgres` (LISTEN/NOTIFY) or `redis` (needs `redis_url`). The outbox has no broker setting of its own.
  - The copilot uses `postgres`. The test overlay uses `memory`.
- Retention: `outbox.retention_days` defaults to 7 and applies to processed and cancelled rows. **Dead letters are kept forever.**
- Idempotency: `publish(..., idempotency_key=)` gives one row per key. It also takes `deliver_at`, `priority`, `fairness_key` and `correlation_id`.
- Existing event types:
  - `documents.ingest`
  - `documents.expire` (concurrency 2)
  - `artifacts.expire` (concurrency 2)
  - `artifacts.ingest` (concurrency 2)
  - `sessions.export` (concurrency 1, fairness `user_id`)
  - `projects.memory` (concurrency 1, fairness `user_id`, retry 60s)
  - Ingest concurrency is `rag.ingest_concurrency` (copilot: 4 per pod).

**ScheduleLoop** (`schedules/services/runner.py:249`)
- There is one per pod and it does not poll on a clock. Each pass it runs `tick()`, reads `store.next_due()`, and sleeps until then or until the app-bus change stream wakes it.
- Claims use a DB lease (`claim_lease_s` 1200, `claim_batch` 10).
- Config (`schedules/config/config.py`):
  - `running` (kill switch)
  - `max_runs_per_user_per_day` 100
  - `run_timeout_s` 900
  - `off_after_failures` 3
  - `never_unattended`
- Scheduled runs start in-process turns. They do not go through the outbox.

**Graceful shutdown** (`Agent.close`, `agent.py:166`)
- Order: dispatcher stop, schedule loop stop, `turn_runner.shutdown`, `turn_broker`, `app_events`, `outbox_shutdown`, extensions' `on_shutdown`, resources, `close_engine`.
- **There is no drain.** `turn_runner.shutdown` cancels running turns and marks them `interrupted`. `outbox_shutdown` cancels the worker and calls `stop_handlers()`, which returns rows to `pending`.
- A long eval handler killed by a deploy would restart from scratch on another pod unless it checkpoints. Each such restart counts as an attempt only via a lapsed lease. A graceful release does not count.
- The pod's identity is `streaming.pod_id`, falling back to `POD_NAME`, then `HOSTNAME`, then a random value.

**Health**
- `/healthcheck` (`health.live`) returns static OK.
- `/ready` (`health.ready`) runs `SELECT 1` on the agent's DB.
- `/metrics` serves Prometheus.
- All three are exempt from auth (`agent_bootstrap/api/auth.py:25`, `routes/health.py`). Readiness does not check the outbox worker, the model provider or the broker.

**Deploy artifacts**
- There is **no Dockerfile, Helm chart, k8s manifest or deploy/ directory** in the repo.
- `local-dev/docker-compose.yaml` covers infrastructure only: Postgres 16, Redis 7, MinIO, OpenSearch 3 plus dashboards, Gotenberg, Docling, and Phoenix on 16006/14317.
- CI is `.github/workflows/ci.yml`. It runs `make check` (lint, tach, docs-check, size-check, pyright, pytest with coverage ≥90%) against a Postgres service on Python 3.12/3.13, runs the copilot's own pytest, and runs the frontend lint job.
- **CI never runs evals and has no LLM secrets.** `make eval-retrieval` exists locally only.

### 2. Rate limiting and model access

**HTTP rate limits** (`agent_bootstrap/api/middleware.py`)
- `TokenBucketMiddleware` applies per user at `server.rate_limit_rpm` (copilot: 900) with burst `rate_limit_burst`.
- A pre-auth IP limiter applies at 5× that rate.
- The buckets live in process memory (`max_buckets`), so they are **per pod**.
- Evals run through `agent.chat_stream` in-process (`evaluation.py:115`), so **they bypass HTTP limits entirely.**

**Model gateway** (`adk_utils/gateway.py`, `adk_utils/config/config.py: ModelGatewayConfig`)
- It is optional (`AgentConfig.model_gateway`, `config.py:153`). It provides:
  - OAuth2 client credentials minted at `auth_token_url`, refreshed before expiry, with one retry on 401 (`retry_once_on_401`)
  - `api_base`
  - TLS settings
  - `GatewayThrottle`: `parallel_request_limit` (default 5) as a semaphore, and `rpm_limit` (default 10) as a sliding 60-second window
- The throttle is "one per gateway, shared by every model". It is held by `GatewayLiteLlmClient` for chat calls (`adk_utils/models.py:343`) and by `LiteLlmEmbedder`.
- It is in process memory, so it is **per pod and not shared across the cluster.**
- It has **no priority or traffic classes.** Eval calls would queue FIFO on the same semaphore as production turns.
- The copilot configures **no `model_gateway`**; it calls OpenRouter directly with `OPENROUTER_API_KEY`. Its only upstream limits are OpenRouter's own.

**Resilience** (`resilience/`)
- There is one `CircuitBreaker` per model with fixed settings: it opens after 5 consecutive failures and probes after a 30-second cooldown.
- `ModelFailover.select()` walks the preferred model, then the skill's natural model, then `fallback_models`.
- Inside a turn, a failed call is retried once on the primary, then on each fallback.
- `provider_failure()` counts only 429, 5xx, timeouts and connection errors.
- **The breakers are per process and shared by all traffic.** A burst of eval traffic that triggers 429s will open the breaker and push production turns onto fallback models (Copilot: `gemini-2.5-flash`, then `gpt-oss-120b`).

**Other limits**
- `limits.max_llm_calls` (copilot: 24 per turn)
- `limits.llm_timeout_s` (120)
- `limits.max_parallel_sub_agents` (default 4)
- the fan-out semaphore (`tools/services/fanout.py`)
- the image-description semaphore

I found **no per-model concurrency limit** and **no queue or priority separation** between eval and production traffic.

**Model roles** (`ModelRoles`)
- The roles are `planner`, then `checker` (falls back to planner), then `judge` (falls back to checker), and finally the agent's `model`.
- `evaluation._judged` reuses the shared completer when the judge's model equals the checker's model; otherwise it builds a `OneShotCompleter`.
- The copilot sets no roles, so its judge is the house Gemma model. The evals README warns that the judge should be stronger than the model under test.

### 3. Observability

**Logging** (`infrastructure/observability/logging_setup.py`)
- `LOG_FORMAT` takes `console` (default), `json` or `filebeat`. `LOG_LEVEL` defaults to INFO.
- `configure_logging()` is called by `serve` and the CLI.
- Under filebeat, structlog events become stdlib `LogRecord` attributes. `BaseFieldsFilter` defaults any missing base field to `""`.
- `adk-toolkit logging-config` prints the dictConfig.
- The base fields (`fields.BASE_FIELDS`) are: `user_id`, `correlation_id`, `operation_name`, `event`, `thread_id`, `turn_id`, `skill`, `latency_seconds`, `http_route`, `http_status`, and the `llm_*` fields (`model`, `call_id`, `call_type`, `started_at`, `ended_at`, `latency_seconds`, `ttft_seconds`, `cache_hit`, `input_tokens`, `output_tokens`, `total_tokens`).

**Correlation**
- `X-Request-Id` (or `X-Correlation-Id`) is honored, otherwise a UUID4 is minted.
- Outbox `publish()` inherits the current correlation id. Handlers run with `operation_name=outbox.<event_type>`, `outbox_event_id` and `attempt` bound.
- Queued turns run under `queue.dispatch`.
- Every route has an `operation_id` of the form `<area>.<verb>`, enforced by a test.

**Log contract** (`docs/dashboards.md`)
- Key events:
  - `http_request`
  - `turn_started` / `turn_finished` (`status`, `events`, `latency_seconds`)
  - `llm_call`, with `llm_call_type` of `chat`, `one_shot` or `embed`
  - `model_failover*`, `circuit_*`
  - repair events: `empty_model_response_nudged`, `malformed_function_call_nudged`, `tool_arguments_*`, `tool_call_repeated`, `tool_loop_stopped`
  - `citation_missing`, `citation_misquoted`, `citation_markers_unresolved`, `citation_generated_dropped`
  - `message_rated`, `session_rated`
  - `rag_retrieval`
  - the document ingestion lines
  - `outbox_retried`, `outbox_dead_lettered_*`, `outbox_dead_letter_reactivated`
  - `context_ledger`, `sub_agent_run`
  - the eval runner logs `eval_case`
- Dashboards described in the doc (the doc describes them; none are shipped as code):
  - Traffic/latency
  - Model usage/cost, priced as tokens × price on the dashboard side
  - Turns and repairs
  - Retrieval and citations
  - Ingestion
  - Outbox/background
  - Saved Discover views: one request, one session, one model, and today's warnings
- Mapping notes: identifiers are keywords, the mapping is closed (`dynamic: false`), and empty strings should become null.
- `llm_call` lines carry token counts only, **no prompt or response text.**

**Metrics** (`metrics.py`, prefix `toolkit_`, a no-op without `prometheus_client`)
- `llm_errors_total{model,error_type}`
- `tool_executions_total{tool,outcome}`
- `tool_latency_seconds{tool}`
- `guardrail_triggers_total{skill,rule}`
- `chat_requests_total{skill,task,route_type}`
- `citations_uncited_total{skill}`
- `rag_chunks_filtered_total`
- `feedback_total{rating,skill}`
- `context_briefing_facts`
- `chat_context_tokens{section}`
- `context_over_budget_total`
- `context_trimmed_tokens_total{section}`
- `context_budget_exceeded_total`
- `sub_agent_runs_total{agent,outcome}`
- `rag_retrievals_total{mode}`
- `rag_candidates`
- `rag_queries_per_retrieval`
- `rag_retrieval_seconds{mode}`
- `rag_stage_seconds{stage}`

There are **no token, cost or turn-latency metrics** (those exist only as log lines) and **no outbox metrics**.

**Tracing** (`telemetry.py`, `spans.py`)
- When `telemetry.enabled` is set, spans are exported over OTLP/HTTP to `otlp_endpoint`. The copilot uses `env:PHOENIX_COLLECTOR_ENDPOINT`.
- There is one Phoenix project per `app_id + telemetry.project_suffix`.
- OpenInference vocabulary is used; it requires `openinference-instrumentation-google-adk>=1.0.5`.
- Spans:
  - `invocation [app]`
  - `agent_run`
  - `call_llm`
  - `execute_tool <name>`
  - `llm_call <kind>`
  - `retrieve`
  - `embed`
  - `ingest <file>` / `ingest.<step>`
- Every span is stamped (`ContextStamp`) with `session.id`, `user.id`, the `toolkit.*` context fields (correlation_id, turn_id, thread_id, task, skill, plan_id, phase, operation_name), and a `metadata` JSON object.
- **Spans carry the full prompts and answers**, capped at `MAX_TEXT = 200_000` characters each. `OPENINFERENCE_HIDE_INPUTS` and `OPENINFERENCE_HIDE_OUTPUTS` turn this off.
- Phoenix is therefore the only store that holds the full model inputs.

**Turn journal** (`turns/models/db.py`)
- `turns` and `turn_events` store each `StreamEvent` as JSON. They are deleted `streaming.journal_ttl_s` (default 3600) after the turn ends (`DatabaseTurnStore.cleanup`, run by the sweeper). The journal is ephemeral.

**`turn_steps`** (`TurnStepRow`, built by `turns/services/recorder.py` and `helpers/step_handlers.py`)
- Rows are persisted per session with these kinds: thinking, tool, plan, task, confirmation, guardrail, error.
- Limits (`session.transcript.steps` → `TranscriptStepsConfig`, `sessions/config/config.py`):
  - thinking text up to `thinking_max_chars` 4000 (on by default)
  - tool `args` up to 2000, redacted first with `audit.sensitive_keys`
  - `output` up to 2000
- **It does not store the system prompt, assembled model input or token counts.**
- ADK's own `DatabaseSessionService` tables (`sessions`, `events`, `app_states`, `user_states`) hold the conversation events. The toolkit does not model them.

**`tool_audit_log`** (`tools/models/db.py`)
- Columns: user, session, request_id, tool_name, args_hash, redacted arguments, success, error, duration_ms.
- Redacted keys: password, secret, token, api_key, apikey, ssn, card_number, cvv, pin, credentials.
- It is marked `OUTLIVES_SESSION`.

**Redaction**
- `RedactingTokenEmitter` (`turns/services/redacting_emitter.py`, enabled with `streaming.redaction.enabled`, `hold_back` 32) runs the processors marked `streaming_safe` on streamed tokens.
- `PIIScrubber` (`processors/builtin/pii_scrubber.py`) has regex patterns for email, phone, ssn, credit_card, ip, iban and account_number.
- **The copilot enables redaction but configures no `pii_scrubber`.** Its processors are `think_strip`, `prompt_injection_guard` and `output_format`. In practice no PII is scrubbed.
- Processors apply to outputs only. Model inputs, Phoenix spans and ADK events are not scrubbed.
- `infrastructure/security/redaction.py: redacted()` masks secrets in config dumps only.

### 4. Existing export capabilities

- **`sessions.export`** (`export/services/jobs.py`, `export/api/routes.py`):
  - `GET /v1/sessions/{sid}/export.{pdf|xlsx|docx|pptx}` produces human-facing documents.
  - Conversations above `export.inline_max_turns` turns run through the outbox. The output is saved as the artifact `exports/<title>.<ext>` with `kind: export`.
  - The `steps` element (the turn-steps appendix) is opt-in via `?show=steps`.
  - **There is no JSON or markdown target for a whole conversation.** Single artifacts can be exported as `raw`.
- **`adk-toolkit feedback export [--since 7d] [--rating up|down] [--json path]`** (`agent_bootstrap/cli/feedback_cli.py`):
  - Produces JSON records of `{session_id, message_id, user_id, rating, comment, skill, created_at, prompt, answer, steps[]}`, where `steps` holds the turn_steps payloads.
  - It is described as "eval-case material" and is the closest thing to an LLM-readable dump.
  - `feedback sessions` returns the session ratings (`appreciated`, `wentWrong`).
- **`adk-toolkit turns show <session_id> [--json]`** (`__main__.py: cmd_turns_show`) prints one session's messages and steps in journal order, via `agent.services.history.list`.
- **The eval report**: `eval_markdown(report)`, and `EvalReport` JSON via `--json`. Each result carries `counters`, `model_calls`, tokens, `tools_called`, `agent_tools_called`, `paused_on`, `cards`, `draft` and the products.

### 5. Hooks an auto-improvement feature could reuse

- **Skill store versioning and A/B rollout** (`skills/services/versioning.py: SkillVersionRouter`, `skills/models/db.py: SkillVersionRow`, `docs/skill-store.md`):
  - Statuses are draft, published and unpublished/retired.
  - `POST /v1/skills/{scope}/{name}/versions` creates a new draft.
  - `POST …/{version}/publish {weight}` publishes with a weight, e.g. a 10% canary. Arm assignment is sticky per `session_id:skill`.
  - A draft can be tried with the hint `metadata.skill="name@version"`.
  - Scopes are `agent`, `domain:<type>[:<id>]` and `user:<id>`. Publishing to `agent` or `domain` requires the back-office claim (`roles: skill_author`).
  - File skills can also be weighted with `skills.versions: {name: [{version, weight}]}`.
  - The transcript records the version that ran (`name@N`).
- **Prompt overrides**: `prompts:` in agent.yaml maps template names to files, including `prompts.judge`. `python -m adk_agentic_toolkit prompts .` prints the effective templates. Overrides are config-file only; there is **no runtime prompt store.**
- **`prompt_improvement`**: `POST /v1/prompts/improve` rewrites a user's draft message with one completion. It is stateless and does not edit prompts or skills.
- **Repair counters**: `adk_utils/meter.py: metered()` and `Meter` collect, per stretch of work:
  - the model calls and tokens per model
  - `counters`: `answer_asked_again`, `answer_unusable`, `arguments_malformed`, `arguments_repaired`, `call_cut`, `call_nudged`, `call_rescued`, `call_stalled`, `empty_answer`, `llm_calls_spent`, `piece_failed`, `piece_repaired`, `runaway`, `task_nudged`
  - The meter is a context variable, so it works inside an outbox handler.
- **Self-correction loops already present**:
  - `adk_plugins.reflect_retry_tools` (the copilot allows 2 retries)
  - `answer_repairs` per model tier (small 2, else 1)
  - `must_call` nudges
  - the in-turn model retry and failover
  - planner checks on the `checker` role
- **Other**: `--models a,b,c` model comparison and `--baseline`/`--max-regression` regression gates already exist in the eval CLI.

### 6. Config, secrets and environment for CI

- **Loader** (`agent_bootstrap/config/loader.py`):
  - Order: `include:` fragments in order, then the file's own keys, then `--overlay` files in order (`deep_merge`; lists are replaced, not merged).
  - `env:VAR` resolves to None with a loud warning if unset. `env:VAR!` fails startup if unset. `env:VAR:-default` falls back to the default.
  - The CLI loads `<agent_dir>/.env` with `setdefault`.
- **Test profile** (`examples/backends/copilot/agent/config/test.yaml`):
  - `db_url: null`, which gives an ephemeral DB
  - auth off, `rag.provider: memory`, `artifacts.storage: memory`, `streaming.broker: memory`
  - `outbox.required: false`, `telemetry.enabled: false`
  - collab idle timers set to 0
  - it replaces every `env:X!`
  - **Model keys are still needed:** `OPENROUTER_API_KEY` is read directly by litellm.
- Copilot `.env.example` variables: `JWT_SECRET`, `DATABASE_URL`, `OPENSEARCH_URL`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `OPENROUTER_API_KEY`, `DOCLING_URL`, `GOTENBERG_URL`, `LOG_LEVEL`, `LOG_FORMAT`, `PHOENIX_COLLECTOR_ENDPOINT`.
- `db_migrate: check` refuses to start if the schema is behind; run `adk-toolkit migrate .` first. Any new eval tables need migrations under `agent_bootstrap/database/migrations`.

### 7. Retention and privacy constraints

- **Memory**: the copilot sets `memory.enabled: true, scope: project`. Only `agent/create.md` sets `memory: false`.
  - **This contradicts the brief's premise that memory is off for the copilot.**
  - Memory searches the user's `chat_messages` rows (`MemoryConfig`). Eval turns that run under real user ids or projects would become recallable.
  - `EvalRunner` uses `user_id="eval"` and session ids of the form `eval-<hex>` (`evals/runner.py:73`).
  - `release()` purges only the RAG records, the index and the collab docs. **The ADK session, `chat_messages` and `turn_steps` rows of eval sessions are left behind.**
- **Session erasure** (`agent_bootstrap/database/erasure.py: SessionRows.erase_session`): every toolkit table with a `session_id` column (or a `SESSION_VIA` link) is deleted, except tables marked `OUTLIVES_SESSION`: `tool_audit_log` and `scheduled_tasks`.
  - New eval tables that hold session-derived traces should declare `session_id` (so they are erased with the session) or a deliberate `OUTLIVES_SESSION` reason.
- **TTLs**:

  | Data | Retention |
  |---|---|
  | turn journal | `journal_ttl_s` 3600 |
  | outbox rows | 7 days; dead letters forever |
  | RAG documents | 90 days (copilot) |
  | artifacts | 180 days (copilot); export files are artifacts too |
  | `turn_steps`, `chat_messages`, `tool_audit_log`, ADK events, Phoenix data, eval report JSON | no TTL found |

- **Sending traces to an LLM**:
  - Phoenix spans and ADK events contain raw prompts and document excerpts, unless the `OPENINFERENCE_HIDE_*` switches are set.
  - The `turn_steps` thinking text and tool outputs pass only the streaming-safe processors, which do no PII scrubbing in the copilot.
  - `filebeat` logs ship no prompt text.
  - Model traffic goes to OpenRouter, a third party, with `provider.ignore` and `require_parameters` routing. Any judge or improvement LLM reading eval traces would send that data to the same provider.
- **UNKNOWN**: whether a data-classification or tenant policy exists outside the repo, and any Filebeat/Elasticsearch retention. Shipping and index retention belong to the deployment (`docs/dashboards.md`).


# PART J — APPENDIX: SANDBOX AUDIT & FLOW FACTS (current code, source for Parts H and I)

## Sandboxed agent evaluation: what the code already provides and where it leaks

### 0. Main findings

1. **An eval system already exists and has the right shape**, but it is not hermetic.
   - It lives in `src/adk_agentic_toolkit/evals/` (runners, datasets, ports) and `agent_bootstrap/app/evaluation.py`. The CLI commands are `eval`, `eval-sub-agents` and `eval-retrieval`, and each accepts a repeatable `--overlay`.
   - The CLI only uses overlays you pass. Without them it builds the agent from the full `agent.yaml`. For copilot that means prod Postgres (`db_table_prefix: copilot_`), OpenSearch, S3, Postgres LISTEN/NOTIFY and the outbox.
   - `EvalRunner` (`evals/runner.py:73`) uses session `eval-<uuid12>` and `user_id="eval"` hard-coded.
   - `AgentSessions.release` (`evaluation.py:80`) only purges the RAG catalog and index (`catalog.purge_session` plus `rag_provider.purge(session_corpus(...))`) and calls `collab.documents.forget_session`. It leaves behind ADK session and events, `chat_messages`, the turn journal, step and pending stores, the session index, artifacts, source passages, the tool audit, context facts and outbox rows.
2. **A test overlay already shows how to swap backends for memory ones**: `examples/backends/copilot/agent/config/test.yaml`.
   - It sets `db_url: null` (a per-instance ephemeral SQLite via `AgentConfig._ephemeral_dsn`), `rag.provider: memory`, `artifacts.storage: memory`, `streaming.broker: memory`, `outbox.required: false`, `telemetry.enabled: false`, and turns off auth, suggestions and auto-title.
   - The copilot tests build the agent with it: `examples/backends/copilot/tests/conftest.py:22`, `AgentBuilder.from_dir(EXAMPLE, overlays=[.../test.yaml])`.
   - **It does not touch `mcp_servers`, `extensions`, `schedules`, `memory` or `projects`.**
3. **The blocker for running a sandbox Agent in the same process is the table prefix.**
   - `apply_table_prefix` (`agent_bootstrap/database/naming.py`) renames `SQLModel.metadata` once per process. A second call with a different prefix raises: *"an agent with {prefix!r} needs its own"*.
   - `test.yaml` sets `db_table_prefix: ""`. Next to the prod copilot agent (`copilot_`) that fails.
   - A sandbox overlay used in the same process must keep the **same prefix**. That is harmless, because the SQLite file is separate. The alternative is to run the eval worker as its own process.
4. **Tools carry no read-only or side-effect flag.** `@tool` (`tools/services/decorator.py:201`) has `requires_confirmation`, `writes` (meaning "changes a document without the user's say") and `executor` (server or client). Some side-effecting tools confirm **in code** instead: `submit_memo_for_committee` calls `ctx.bound_turn.confirm(...)` (`creditmemo/tools/memo_tools.py:175-205`). Flags alone cannot give you a complete inventory.
5. **The eval runner approves confirmations by default.** `PauseReply.approve = True` (`evals/models.py:101`), and `AgentUnderEval.reply` calls `confirm_stream(approved=reply.approve)`, so the side effect really executes. (Plan execution via `approve:` never approves a tool call; `replies` does.)

---

### PART 1 — Every channel an agent turn can use to touch shared state or the outside world

Seam legend:
- **[cfg]** an overlay key
- **[seam]** an `AgentBuilder.provide(key, …)` key; the full list is `Seams` in `agent_bootstrap/factory/components.py:115`
- **[ext]** an extension instance passed to `Agent.from_dir(extensions=[…])`. That instance replaces the config-mounted one of the same class: `mount_config_extensions(present=)` in `app/extension.py:243`.
- **[cv]** a ContextVar

#### 1.1 Tools

| Channel | Where | Scope | Sandbox seam |
|---|---|---|---|
| `@tool` functions | `tools/services/decorator.py`; definitions collected by the scanner, registered in a per-agent `ToolRegistry` (`factory/stores.py:89`) | Whatever the function closes over | **[ext]**: copilot tools are built inside extensions (`CopilotStartupExtension`, `CreditMemoStartupExtension`, `FactsheetExtension`) over injectable collaborators |
| Confirmations | `docs/confirmations.md`. HMAC token `HMAC-SHA256(secret, action_id:args_hash:user_id:expiry)`, single-shot row-lock resolve. `ctx.idempotency_key` = hash(invocation + call + args), with a unique key in `tool_audit_log` | `pending_actions` table, per session | **[cfg]** `tools.confirmation_secret` (test.yaml sets one). In the eval, `PauseReply.approve:false` or a grader-side deny list |
| Tool groups | `tool_groups:` in agent.yaml (`deal_desk`); MCP `actions` become their own group (`McpActionsConfig`, `tools/config/config.py:55`, `confirm: always / annotated / never`) | Config | **[cfg]** |
| Client tools | `docs/client-tools.md`; `executor="client"`; the [cv] `current_client_tools` (`tools/services/client_tools.py:17`) | Browser | **Hermetic by default**: with no client attached, the model gets a plain tool error. To evaluate them you would need a fake client that answers `/client-calls/{id}` |
| MCP toolsets | `McpServerConfig` (`agent_bootstrap/config/sections.py:55`): `stdio` / `streamable_http` / `sse`, `headers`, `forward_user_token` (bearer from [cv] `current_user_token`, `runtime/mcp_adk.py:164`). Toolsets live in cached runners; ADK pools sessions per header set | Remote, shared | **[cfg]**: `mcp_servers` is a list, and `deep_merge` replaces lists **wholesale** (`config/loader.py:84`). An overlay can point every server at a recorded or mock server (copilot's are already mocks: `src/mock_mcp/moodys_server.py`, `capiq_server.py`; `addToWatchlist` keeps state in memory per process) |
| Sub-agents / agents-as-tools | `agents/<name>/agent.md` (`SubAgentSpec`, `tools/models/sub_agent_spec.py`), with `output:` as JSON Schema validated as ADK `output_schema`. ContextVars `_caller`, `_INSIDE_RUN`, `_pool` | Same agent | They inherit the instance's tools, so sandboxing the instance sandboxes them |
| `create_document` / collab | `collab/` (Yjs docs in `DatabaseDocumentStore`; snapshots as artifacts; validation; threads) | Per session in the DB | Ephemeral DB via **[cfg]** `db_url:null`; `collab.snapshot_idle_s: 0` |
| `create_entity` (Create with AI: agents, projects, **scheduled tasks**, skills) | `creation/tools/creation_tools.py:46`; schedule creatable in `schedules/services/creation.py` | Writes `user_agents`, `projects`, `schedules`, `skills` rows | **[cfg]** `creation.enabled:false` or `schedules.enabled:false`; otherwise it writes to the ephemeral DB |
| `ask_user` | `tools/tools/ask_tool.py`; pending action of kind `question` | Session | Answered by `PauseReply.answers` |
| `note` kind `project` (project memory) | `factory/project_memory.py`: written to `ProjectStore` as the reader | **Cross-session** (project) | Ephemeral DB; do not seed a real `projectId` |

#### 1.2 Data sources (`sources`, `GET /v1/sources`)

- **What a source is.** In `sources/README.md`, a source is "the files" (documents and artifacts), or an **MCP server with a `source:` block** (`McpSourceConfig`, `sources/config/config.py`). That block declares `reads`, `record` mapping, `freshness`, `refresh`, `audience` (a token-claim gate) and `snapshots`.
- **How reads become citable.** `SourceReadingPlugin` (`runtime/source_plugin.py`) runs `SourceReading.read`, which cuts records, keeps them as `Passage` in `DatabasePassageStore` (the `source_passages` table) and hands them to the model as `[cite:<id>]`. Those are the only connector kinds in the toolkit: MCP (HTTP or stdio).
- **There is no built-in DB or ERP connector.** The other external-data paths are:
  - host **document sources**: the [seam] `document_source`, or **[cfg]** `rag.document_sources` (`provider: mca`), read through `SourceContext` (`infrastructure/security/source_context.py`) with the caller's token and forwarded headers;
  - extension-owned providers: the copilot desk and factsheet (§Flow C).
- **Credentials.** The [cv] `current_user_token` and `current_forwarded_headers` (`infrastructure/security/user_token.py`) are bound by the auth middleware and copied into turn tasks. In an eval worker none is bound, so `forward_user_token` servers fall back to static headers. That fails closed, which is good for a sandbox.
- **User agents' `sources`** (`UserAgent.sources`, `user_agents/models/dto.py`) narrow the template's source read-tools through `agent_definition(..., source_tools=)`.

#### 1.3 Storage and shared state

| Store | Where | Per session? | Notes |
|---|---|---|---|
| RAG index | `rag.provider: opensearch` (`index_prefix: rag`), one shared documents index partitioned by `session_corpus(session_id)` (`rag/models/dto/corpus.py:48`); project partitions `project:<id>` via the [cv] `shared_partitions` | Partition per session, **physically shared** | **[cfg]** `rag.provider: memory`, or the [seam] `rag_provider` |
| **Cross-session dedup** | `RagDedupConfig` (`rag/config/config.py:44`): `same_session=True`, `across_sessions=True` by default; `Deduplicator._clone_from_other_session` (`rag/services/ingest/dedup.py`) copies a donor's chunks **and embeddings** from any session with the same SHA-256 and `ingest_version == INGEST_VERSION`. `_await_in_flight_twin(anywhere=True)` waits on **any** session's in-flight ingest | **Cross-session** | See the paragraph after this table |
| Artifacts | `build_storage_key` = `{app_name}/{user_id}/{aggregate_id}/{filename}/{version}-{hash}` under the bucket's `key_prefix` (`artifacts/services/service.py:43`) | Per user and aggregate; same bucket | **[cfg]** `artifacts.storage: memory`, or the [seam] `artifact_service` |
| Collab / Yjs | `DatabaseDocumentStore`, `ThreadStore`, `ValidationStore` | Per session | Ephemeral DB |
| Memory (`load_memory`) | `memory.scope: project` in copilot; the [seam] `memory_service` (default `DatabaseMemoryService`, a transcript search across the user's sessions) | **Cross-session** | Ephemeral DB, or **[cfg]** `memory.enabled:false` |
| Project memory consolidation | outbox `projects.memory` (`factory/memory_consolidation.py:39`), deferred after a turn: an LLM call that rewrites the project's memory | **Cross-session** | Ephemeral DB and no real project, or **[cfg]** `projects.enabled:false` |
| chat_messages, steps, journal, session index | `build_stores` (`factory/stores.py:293`) | Per session, shared tables | Seams `message_store`, `session_index`, `turn_broker`, `pending_store`, `message_queue_store`; or `db_url:null` |
| Skill store | `DatabaseSkillStore` when `skills.store.enabled` | Shared (published or domain skills) | The [seam] `skill_source` exists (`SkillSource`): read-only adapter over the main DB |
| User agents | `DatabaseUserAgentStore`, read at turn start by `agent_tasks` (`factory/user_agents.py:97`) | Shared | **Not a seam.** See §1.6 |
| Schedules | `DatabaseScheduleStore(config.dsn)`; the loop is started in `Agent.startup` (`agent.py`) | Shared | **[cfg]** `schedules.enabled:false` (`never_unattended` only gates approval) |
| Outbox | `documents.ingest/expire`, `artifacts.ingest/expire`, `projects.memory`, `sessions.export`; registry forked per agent | DB table | Ephemeral DB; `outbox.required:false` |
| App events (`/v1/events`) | `build_app_events`: memory, postgres LISTEN/NOTIFY or redis, keyed by user | **Live UI of the user** | **[cfg]** `streaming.broker: memory`, or the [seam] `app_event_bus`. With postgres or redis on the shared DB, an eval publishing as a real user id would reach that user's open tabs |
| Tool audit | `DatabaseToolAuditor` | Shared table | Ephemeral DB, or the [seam] `auditor` |
| Notifications, e-mail, webhooks | **None found.** The only mention is in the outbox README as an example of a job kind. Schedules have a `notify` field (`schedules/services/creation.py:114`), which I did not trace further | — | — |

**Can an eval upload reuse or poison production chunks?**

- **Reuse: yes.** On a shared deployment, an eval upload of a file already indexed in a prod session is **cloned from the prod donor**, including summaries and parse facts via `_parse_facts`. The eval then measures prod's earlier ingest, not a fresh one.
- **Poisoning: yes, the other way round.** A later prod upload can clone from an **eval** session's chunks while that eval session still exists. `INGEST_VERSION` does not encode the summarization or embedding models, so an eval run with a different `rag.summarization.model` or embedding settings could seed prod.
- **Race.** `release()` purges the donor while a clone may be reading it.
- **Mitigation:** a separate `rag_provider` and DB (the clone then finds no donors), or **[cfg]** `rag.dedup.across_sessions: false`.

#### 1.4 Egress besides tools

- **Model calls** go through litellm or ADK. **[seam]** `model_factory` (`ModelSettings.from_config(config, factory=seams.model_factory)`, `factory/build.py:182`); **[seam]** `credentials_resolver` ([cv] `current_model_credentials`); `vision_completer`; `embedder`.
- **Post-turn model calls:** suggestions, auto-title, briefing, project memory, query rewriter, HyDE and multi-query, the prompt-injection-guard processor.
- **Ingestion:** docling-serve (the [seam] `docling_http`, `rag.docling.url`), Gotenberg or soffice (the [seam] `document_converter`), embeddings, the image-description model.
- **Telemetry:** OTLP to Phoenix (`telemetry.otlp_endpoint`). `lifecycle.start_tracing` is likely process-global (I did not verify that it is idempotent).
- **Export:** a browser renderer (`export/services/runtime.py`).

#### 1.5 Building a separate sandbox Agent in the same process

- **The API supports it.**
  ```python
  Agent.from_dir(dir, overlays=["agent/config/sandbox.yaml"],
                 extensions=[CreditMemoStartupExtension(directory=Fixture…)],
                 skill_source=..., model_factory=...)
  ```
  This works because overlays fold via `read_config_tree` and the `**provided_seams` become `builder.provide` calls.
- **Per-agent isolation:**
  - stores (built from `config.dsn`, ephemeral SQLite per `AgentConfig` instance);
  - the engine cache, keyed by DSN (`infrastructure/db/engine.py:148`);
  - the tool, skill and outbox registries, which are forked;
  - extension instances, so the desk `MemoLedger` is per instance;
  - stdio MCP processes, which are per toolset.
- **Process-global or shared:**
  - the table prefix (**must match**);
  - logging and tracing configuration;
  - litellm globals;
  - `sys.path` (`importable`);
  - ContextVars, which are per task and fine.
- **How heavy:** `build_components` scans the agent dir (soul, prompts, skills, agents, templates, documents), builds runners and creates the SQLite schema eagerly (`init_ephemeral_schema`). `startup()` runs extensions, the outbox worker and the queue. I did not measure cost. The copilot test suite does this per test session, which suggests seconds rather than minutes. **Recommendation:** build one sandbox Agent per eval *run*, not per case, with isolation per case by session id. Or build one per case if per-case DB isolation is required.

#### 1.6 User agents defined in the main DB, executed in the sandbox

- `user_agent_store` is built inside `build_stores` (`factory/stores.py:346`) and is **not a `Seams` field**. It is read by:
  - `agent_tasks(store, …)` in `factory/flows.py:98`, per turn: `store.get(agent_id)` plus an owner check;
  - `build_schedules` (`owns_agent`);
  - the `/v1/agents` service.
- **Options:**
  - **(a)** Add a `user_agent_store` seam: a small toolkit change, mirroring `skill_source`.
  - **(b)** Copy the `UserAgent` row (and the skills it names) into the sandbox's ephemeral DB before the run (`DatabaseUserAgentStore(sandbox_dsn).create(...)`), keeping `agent_id` and `owner`.
  - **(c)** Resolve `agent_definition(agent, template, source_tools=, tool_groups=)` outside and inject it as a task.
- Option (b) works today with no core change. Note that `agent.owner` must equal the eval's `user_id`, or `user_id` must be None, or `SkillNotFoundError` fires.
- Templates come from the agent dir, so they are the same in both instances. Store-published skills the agent names must also be visible in the sandbox (the [seam] `skill_source`, or copy them).

---

### PART 2 — Flows

#### Flow A: document extraction with bbox ground truth

**Layout parsing.** docling-serve goes through `rag/infra/parsers/docling_parser.py` and then `docling_provenance.build_document`. That produces a `ProvenanceIndex` of `ProvenanceEntry` objects (`rag/models/dto/parsing.py:82`), each with:
- `char_start/char_end` into the markdown;
- `page` (**1-based**);
- `bbox`;
- `element_type`;
- `lines` (text-layer lines from pdfplumber when `rag.exact_highlights`);
- `cells` (table cell boxes).

The PDF fallback is `pdfplumber_parser.py`; images use `image_parser.py`.

**Three coordinate systems exist in the code:**

| Layer | Units / origin | Code |
|---|---|---|
| Docling raw | absolute points `{l,t,r,b}`, `coord_origin` BOTTOMLEFT for PDFs (t > b), TOPLEFT for images | `BoundingBox.from_docling` (`parsing.py:54-79`) |
| Internal span box | **fractions 0–1**, top-left origin, `x,y,w,h`; page 1-based | `BoundingBox` |
| API / highlights | **percent 0–100**, top-left, `x,y,width,height`; `PageHighlight.page_index` **0-based** | `HighlightBox.from_fractions` / `.fractions()` (`rag/models/dto/highlights.py`) |

Highlights are typed `PdfHighlights` (`estimated` flag when sliced without a text layer), `ExcelHighlights` (sheet plus `cell_ref`) or `ImageHighlights`. A grader must:
- normalize ground truth to page-fraction, top-left `xyxy`;
- convert from PDF points (y flip `H - y`) if the ground truth is in PDF user space;
- align page bases (0-based vs 1-based);
- handle rotated pages and crop boxes, which I did not see handled; flagging that as unknown.

**Citations to a bbox.**
- Markers are `[cite:<chunk_id> "quoted words"]` (`citations/README.md`).
- `build_citation(chunk, quote=)` (`citations/services/locate.py`) locates the quote in the chunk: exact after normalisation, else fuzzy at 85% or more for quotes of 20 or more chars. It then narrows `highlights` to the quoted lines or cells (`scope: "span"`).
- So **a bbox can be derived from `chunk_id` plus a verbatim quote**. Field granularity equals line or cell granularity when a text layer exists, and the box is `estimated` otherwise.
- `read_selection` (`rag/tools/selection_tool.py`) does the reverse: a region becomes the text inside plus passages.
- Questionnaire quotes are verified in `copilot/questionnaire/verify.py`: exact normalised match, or an in-order word overlap of at least 0.8 for quotes of 5 or more words.

**How an agent should output fields plus bbox.**
- The ready-made shape is a **sub-agent with `output:` JSON Schema** (`SubAgentSpec`; enforced as ADK `output_schema` in `tools/tools/sub_agent_tool.py:180`). The pattern to copy is `agent/agents/figures_over_years.md`, which returns `{"rows":[{"year","value","chunk_id","derived"}],"missing":[]}`.
- For extraction, a schema like `{field, value, chunk_id, quote}` lets the grader resolve the bbox deterministically through `build_citation`, instead of trusting model-emitted coordinates. That beats asking the model for numbers.
- `eval-sub-agents` already calls a sub-agent directly (`SubAgentsUnderEval.run_sub_agent`, `evaluation.py:93`) and returns the declared output **plus the `passages` it retrieved**.
- `SubAgentExpectation` only has `count / contains / excludes / sources / outcome / max_seconds`. **There is no per-field or IoU grader.** That is the gap to build.

**Metrics to use:**
- values: ANLS, or exact match after normalisation with `visuals/helpers/figures.figure()` for numbers;
- localization: IoU at a threshold, matched to ground truth with Hungarian assignment, giving field-level precision, recall and F1 and AP in the DocILE style.

#### Flow B: charts from PDF statistics

- **Charts specialist:** `agent/agents/charts/agent.md` (tools `search_sources, list_documents, calculate`, group `charts`, which supplies `load_chart` and `save_chart`).
- **Validation:** `visuals/services/chart_rules.validate_option` runs parse, waterfall expansion, a size cap, a schema that forbids code keys, then semantic rules (axis and series length, finite numbers, pie names). `coerce_figures` turns "178 353" into 178353.
- **Provenance:**
  - `save_chart(title, option, sources=[cite markers], note)` stores the cite markers in artifact metadata (`visuals/tools/chart_tools.py:75-109`).
  - `calculate` (`tools/tools/calculate_tool.py`, AST whitelist) returns the value with its expression.
  - The agent's answer must include an audit table of figures with cite markers.
- **What eval sees today.** `charts.yaml` and `charts_financial.yaml` grade only `expected_tools: [charts]` plus an LLM rubric. `EvalResult.tools_called` holds **names only**, with no arguments or results.
- **A deterministic grader needs to pull:**
  1. the saved chart artifact (option plus `sources`) from the sandbox's artifact service;
  2. the `calculate` calls, from step and stream events;
  3. each source marker resolved to a chunk and quote.

  It then checks every plotted value against ground truth (with tolerance), checks that each value is either literally in a cited passage or produced by a `calculate` whose inputs are cited, and checks chart type and units.

#### Flow C: credit contracts from ERP data

- **Existing generators from structured data:**
  - **Memo:** a collab document (`agent/documents/memo`), written by `compose` (`compose/services/writer.py`, `composer.py`). `compose.writer_records` pre-reads `get_deal_context` / `get_spread_financials` once per composition.
  - **Desk data:** `CreditDirectory` (`creditmemo/data/directory.py`, "deterministic and read-only… replace with the bank's counterparty and deal systems") over `reference.py`, plus `MemoLedger` (mutable, per instance; committee submissions).
  - **Factsheet:** the `FactsheetIndicators` Protocol, with `FixtureIndicators` reading `fixtures/indicators.json` (`factsheet/indicators.py`); `factsheet_load` fills slides.
- **Export:** `export/` (`docs/export.md`): `ExportDocument` goes to writers for xlsx, pptx, docx, pdf, png and svg; citations become footnotes.
- **The provider seam is the extension constructor.** `CreditMemoStartupExtension(directory=, ledger=)` and `FactsheetExtension(indicators=)`. Pass instances via `Agent.from_dir(extensions=[…])` and the config-mounted ones are skipped. An ERP API behind MCP is swapped by an `mcp_servers` overlay pointing at a fixture server, as `src/mock_mcp/` does.
- **Record and replay:**
  - No VCR or cassette library is used (greps for "cassette" and "vcr" found nothing).
  - Usable doubles are the scripted `FakeLlm` (`tests/conftest.py:146`; per-seam deques, `answerer` callback, function calls), injectable via the `model_factory` seam; `FakeEmbedder`; `tests/fakes/turn.py` `FakeTurn`; `tests/collab/infra/fakes.py`; `tests/export/infra/fakes.py`; `tests/planner/services/fakes.py`.
  - Cassettes could be:
    - (a) an MCP server that replays JSON keyed by (tool, args);
    - (b) a `CreditDirectory` subclass loaded from a recorded snapshot;
    - (c) for source reads, the `source_passages` already persisted, since a passage "keeps what was read".
- **Grading faithfulness.** `Product` digests (`evaluation.py:119`) give the doc text, stats and check findings, and `expected_product` / `rubric_on: product` exist. For data-to-text faithfulness, add a check that extracts values from the document and compares them to the fixture records, in the spirit of PARENT and RG precision.

---

### Unknowns

- Whether `start_tracing` and litellm configuration tolerate two Agents in one process.
- What ADK's own tables (`sessions`, `events`, unprefixed) do on the ephemeral DSN. I believe they follow `config.dsn` but did not trace `session_service`.
- Whether `schedules.notify` sends anything outside the app.
- Rotated or cropped PDF pages in `from_docling`.
- How `export` reaches its browser renderer.

### References (verified by web search)

- Biten et al., "Scene Text Visual Question Answering", ICCV 2019, introduces ANLS. [arXiv:1905.13648](https://arxiv.org/abs/1905.13648), [CVF](https://openaccess.thecvf.com/content_ICCV_2019/html/Biten_Scene_Text_Visual_Question_Answering_ICCV_2019_paper.html)
- Jaume, Ekenel, Thiran, "FUNSD: A Dataset for Form Understanding in Noisy Scanned Documents", 2019. [arXiv:1905.13538](https://arxiv.org/abs/1905.13538)
- Park et al., "CORD: A Consolidated Receipt Dataset for Post-OCR Parsing", NeurIPS 2019 Document Intelligence Workshop. [Semantic Scholar](https://www.semanticscholar.org/paper/CORD:-A-Consolidated-Receipt-Dataset-for-Post-OCR-Park-Shin/c69942bf1b4f75e53cb62d0c5126c1cb4a5aa7bc), [GitHub](https://github.com/clovaai/cord)
- Šimsa et al., "DocILE Benchmark for Document Information Localization and Extraction", ICDAR 2023. [arXiv:2302.05658](https://arxiv.org/abs/2302.05658), [site](https://docile.rossum.ai/)
- Everingham, Van Gool, Williams, Winn, Zisserman, "The PASCAL Visual Object Classes (VOC) Challenge", IJCV 88:303–338, 2010. [doi:10.1007/s11263-009-0275-4](https://link.springer.com/article/10.1007/s11263-009-0275-4)
- Kuhn, "The Hungarian method for the assignment problem", Naval Research Logistics Quarterly 2:83–97, 1955. [doi:10.1002/nav.3800020109](https://onlinelibrary.wiley.com/doi/10.1002/nav.3800020109)
- Dhingra et al., "Handling Divergent Reference Texts when Evaluating Table-to-Text Generation" (PARENT), ACL 2019. [ACL Anthology P19-1483](https://aclanthology.org/P19-1483/), [code](https://github.com/google-research/language/tree/master/language/table_text_eval)
- Wiseman, Shieber, Rush, "Challenges in Data-to-Document Generation", EMNLP 2017. [ACL Anthology D17-1239](https://aclanthology.org/D17-1239/). The search confirmed its content-selection evaluation. The paper also defines relation-generation and content-ordering metrics; I am stating that from memory, because the search snippet did not confirm it.

Two connection notes: the project CLAUDE.md asks for graphify queries first, but no graphify tools were available this session, so everything above comes from grep and file reads. The GitHub MCP server also failed to connect (authorization header error); this task didn't need it.
