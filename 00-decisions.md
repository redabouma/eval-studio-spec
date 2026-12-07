# 00 — Binding decisions

This file is the tie-breaker for the whole spec. Every rule below is final. When another file of this spec, or the
source plan (`appendix/source-plan.md`), says something different, **this file wins**, then `03-data-contract.md`,
then `04-db-schema.md`, then the task files.

Format of each rule: **D-nnn — rule** (one sentence), then `Why:` (one line) and `Source:` (part and section of
`appendix/source-plan.md`; "A5.n" means Part A §5 item n; "C §4" means Part C section 4, and so on).

Conventions used in every rule:

- "Repo" means `/Users/redaboumahdi/Desktop/adk-ai-toolkit-main`. "Package" means `src/adk_agentic_toolkit/`.
  "Front" means `examples/frontend/`.
- A **phase** is one of `P1`, `P2`, `P3`, `LATER`. Nothing tagged `LATER` is built.
- A **config key** is written with its full dotted path under the agent config (`evals.shard_size`). Every config key
  and its default is listed once in the table at the end of this file (§N).
- "Owner" is the `user_id` of the signed-in caller who created the resource (`RequestIdentity.user_id`).

---

## A. Scope and phasing

**D-001 — The first and only target in P1–P3 is a UI-created agent (`user_agents` row); the engine is generic, and a
repo agent target (`RunTarget.kind == "repo_agent"`) is LATER.**
Why: the audience order is business users first; developer mode only adds a resolver later.
Source: A1, A5.13.

**D-002 — Part A §5 overrides Parts B, C and D; Part E overrides C §5–§6; Part H overrides E4; the binding notes at
the top of Part F override the rest of Part F; this file overrides all of them.**
Why: one precedence order removes every ambiguity between chapters.
Source: Part A header, A5.11, A5.11a, F header.

**D-003 — P1 contains exactly: C P1-01..P1-21, E-1..E-7, E-10 (bundle format only), S-1..S-4, S-5 (provider seam
only), I-6, and front tasks D 1–5 plus K-0..K-2 (mock).**
Why: the foundation must exist before any guided UI; the sandbox is a prerequisite of any UI run.
Source: A6, H6, K5.

**D-004 — P2 contains exactly: C P2-14 (fixtures) first, then C P2-01..P2-11, E-8..E-11, S-5 (generic replay MCP),
S-6, S-7, I-1, I-2, I-4, I-5, I-7, front tasks D 6–18, mock tasks K-3..K-7, and wand Diagnose, Explain, Try (for
ablation proposals only) and Reject.**
Why: fixtures are needed by chart, memo and questionnaire evals; the read-only wand assists are cheap.
Source: A5.9, A6, F header (Phasing), H6.

**D-005 — P3 contains exactly: C P2-12 (insights), C P2-13 (monitors), C P3-01..P3-05, I-3, front tasks D 19–23,
mock tasks K-8..K-9, and every remaining wand assist (Propose, Find gaps, Align judge, Structural, Confirm, Apply,
Unseal, holdout refresh).**
Why: trust-and-scale features build on P2 data.
Source: A6, F header.

> Note on D-005: the mock (Part K) renders every screen, including P3 screens, from P1 on; "phase" in this file is
> about the real backend and the real feature code, never about what the mock shows.

**D-006 — LATER contains exactly: C L-01..L-05, front tasks D 24–26, and E-13 (CI eval job); E-12 is not LATER, it
is built in P2 as S-6.**
Why: Part H (binding) moved the dedicated eval worker to Phase 2.
Source: A5.13, E8, H2 (L2), H6 (S-6).

**D-007 — The backend mounts the eval routes only when `evals.enabled` is true and `user_agents.enabled` is true;
otherwise no `/v1/evals` route exists (404 without a body code).**
Why: a disabled feature exposes no endpoint, as every other ability does.
Source: C §2.8 (`EVALS` registration).

**D-008 — The catalog's `Features` gains `evals: bool` (= D-007 condition) and `eval_review: bool` (= D-007 condition
and `evals.review_enabled`), serialised `evals` and `evalReview`.**
Why: the front's `FeatureFlags` reads these two flags; the mock patches both to `true`.
Source: C §2.8, D §1.2, K2 (`catalog-patch.ts`).

**D-009 — The monitor routes, the `evals.monitor` job and the monitor scheduler exist only when `evals.monitors_enabled`
is true (default false).**
Why: scheduled re-runs spend money unattended and are opt-in.
Source: C §2.2 (`monitors_enabled`).

**D-010 — Server-side code for a phase is never merged behind a runtime phase switch; a P2 or P3 feature is simply
not built until its phase, and a request that names a not-yet-built grader returns 422 `evals.grader_unavailable`.**
Why: no dead flags; a clear error when the catalog lists a grader the server cannot run yet.
Source: A6.

---

## B. Naming

**D-020 — Every eval wire model (pydantic and TypeScript) is named `Eval<Something>`, with identical names on both
sides and camelCase field names on the wire.**
Why: `scripts/check_model_pairs.py` pairs server and front models by class name; the prefix avoids global clashes.
Source: A5.2.

**D-021 — The agent-version wire models live in `package/user_agents/models/api.py` and are named without the prefix:
`AgentVersionInfo`, `AgentVersionsResponse`; the existing `AgentInfo` gains `current_version`.**
Why: versions belong to the agent's own module, and `user_agents` must not import `evals`.
Source: C §1 (`user_agents` changes), C §7.

**D-022 — Every pydantic wire model subclasses `adk_agentic_toolkit.common.models.ApiModel`
(`alias_generator=to_camel`, `populate_by_name=True`), so it serialises camelCase and accepts both cases.**
Why: this is the repo's single wire base; FastAPI dumps response models by alias.
Source: C §4; verified in repo `package/common/models.py`.

**D-023 — The eval wire models live in the package `package/evals/models/api/` (one module per area, each ≤ 400
lines), re-exported by `package/evals/models/api/__init__.py`; the literal vocabularies live in
`package/evals/models/vocab.py`.**
Why: a single `api.py` cannot hold ~170 models under the 400-line file gate; `models/api/…` is still recognised as
the HTTP layer by `scripts/check_layout.py::_is_http_layer` (`rest[:2] == ["models", "api"]`).
Source: C §1 (`models/api.py`), C §0 (`check_file_sizes.py`); verified in repo `scripts/check_layout.py`.

**D-024 — `scripts/check_model_pairs.py` changes its server loop from `sorted(SRC.rglob("models/api.py"))` to
`sorted([*SRC.rglob("models/api.py"), *SRC.rglob("models/api/[!_]*.py")])`; nothing else in the script changes.**
Why: the pairing gate must see the split wire modules and must skip `__init__.py` re-exports.
Source: C §0 (`check_model_pairs.py`); verified in repo `scripts/check_model_pairs.py`.

**D-025 — The front wire models live in `front/libs/ai-toolkit/backend/src/models/` in these files (each ≤ 300
lines), all re-exported from `src/models/index.ts`: `eval-vocab.models.ts`, `eval-dataset.models.ts`,
`eval-case.models.ts`, `eval-expect.models.ts`, `eval-expect-docs.models.ts`, `eval-grader.models.ts`,
`eval-run.models.ts`, `eval-trial.models.ts`, `eval-compare.models.ts`, `eval-monitor.models.ts`,
`eval-review.models.ts`, `eval-wand.models.ts`, `eval-bundle.models.ts`; agent-version interfaces go in the existing
`agent.models.ts`.**
Why: the 300-line front gate; one file per backend module keeps the pairing obvious.
Source: D §2.1 (split at 300 lines), D §0.

**D-026 — Each `operation_id` is `evals.<area>.<verb>` in snake_case (`evals.cases.from_feedback`), and each
agent-version route is `agents.versions.<verb>`.**
Why: the repo's existing operation ids are snake_case (`skills.new_version`, `events.active_turns`).
Source: C §4; verified in repo `package/skills/api/routes.py`.

**D-027 — Every error a reader sees is raised with `reader_error(<ErrorClass>, "evals.<key>", **fields)` from
`adk_agentic_toolkit.messages.sentences`, with its sentence in `package/evals/messages.en.yaml` and
`package/evals/messages.fr.yaml`; the full list of keys is the error table of `03-data-contract.md` §6.**
Why: the repo's error body carries `code` and `fields` beside a localised `detail`.
Source: C §2.6 (`reader_error`); verified in repo `package/messages/sentences.py`, `package/agent_bootstrap/api/errors.py`.

**D-028 — The app-event keys are exactly `eval_progress`, `eval_run_settled`, `eval_alert` and `evals_changed`
(constants `EVAL_PROGRESS`, `EVAL_RUN_SETTLED`, `EVAL_ALERT`, `EVALS_CHANGED` in `package/common/events.py`).**
Why: D's `eval_run` key is renamed to match A5.3; C's `eval_dataset_changed` is folded into `evals_changed`.
Source: A5.3, C §2.8, C §5 (`eval_dataset_changed`), D §2.1, D §3.8 (`eval_alert`).

**D-029 — The outbox event types are exactly: `evals.prepare`, `evals.shard`, `evals.finalize`, `evals.insights`,
`evals.align`, `evals.pairwise`, `evals.synth`, `evals.augment`, `evals.capture`, `evals.monitor`, `evals.sweep`,
`evals.wand.diagnose`, `evals.wand.explain`, `evals.wand.propose`, `evals.wand.gaps`, `evals.wand.align`,
`evals.wand.structural`, `evals.wand.confirm`; C's single `evals.run` job does not exist.**
Why: Part E replaces the one long run handler by a sharded pipeline.
Source: E1, C §5, F header (outbox jobs).

**D-030 — Every eval table is named `eval_<plural noun>`, its SQLModel class is `Eval<SingularNoun>Row`, and the
classes live in the package `package/evals/models/db/` (`__init__.py` holds `TABLES`).**
Why: one naming rule; a `models/db/` folder is allowed by `check_layout.py` (`is_table` accepts `db` as a folder).
Source: C §3; verified in repo `scripts/check_layout.py` (`is_table`).

**D-031 — Every new id is `uuid4().hex` (32 lowercase hex characters), except: `trial_id` = first 32 hex characters
of `sha256(f"{run_id}:{case_id}:{trial_index}")`, and a code or judge `score_id` = first 32 hex characters of
`sha256(f"{trial_id}:{grader_name}")`.**
Why: deterministic trial and score ids make a retried shard idempotent without a read-before-write.
Source: E1 (idempotent on `(run_id, case_id, trial)`), C §2.7.

**D-032 — Every fingerprint (agent version, dataset version, judge version, grader set, run) is the full 64-character
lowercase hex `sha256` of the canonical JSON of its parts; canonical JSON is
`json.dumps(value, sort_keys=True, separators=(",", ":"), ensure_ascii=False, allow_nan=False)`.**
Why: one definition for every hash; C's "first 16 characters" is dropped so all columns hold the same form.
Source: C §2.1 (`fingerprint_of`), C §2.4 (`snapshot.py`).

**D-033 — The UI shows a fingerprint as its first 8 characters followed by `…` (`3fa2c91b…`).**
Why: readable in the run log, still unambiguous in practice.
Source: E5 (run log example "fingerprint 3fa2…").

**D-034 — A trial's sandbox session id is `f"eval-{run_id[:8]}-{case_id[:8]}-{trial_index}"`.**
Why: stable, greppable, and unique per trial within a run.
Source: C §2.6, C §6.

**D-035 — Every timestamp on the wire is an ISO 8601 UTC string (pydantic `datetime` with `tzinfo=UTC`); every
timestamp column is `UtcDateTime`.**
Why: the repo's portable timestamp type; the front reads strings.
Source: C §3 (conventions); verified in repo `package/infrastructure/db/types.py`.

**D-036 — Frontend names: libs `@copilot/feature-evaluations` (`libs/copilot/features/library/evaluations`),
`@copilot/feature-eval-review` (`libs/copilot/features/library/eval-review`), mock lib `@copilot/data-evals-mock`
(`libs/copilot/core/data-evals-mock`); page paths `evals`, `eval-run`, `eval-dataset`, `eval-grader`, `evaluate`,
`eval-playground`, `eval-monitor`, `eval-review`.**
Why: fixed paths let 06 and 07 be written in parallel.
Source: D §1.1, D §1.3, D §3.6, K2.

**D-037 — The front API clients are three classes: `EvalsApiClient` (`src/core/api/evals-client.ts`: datasets,
cases, imports, fixtures, graders, judges, agent versions), `EvalRunsApiClient` (`src/core/api/eval-runs-client.ts`:
runs, trials, compare, insights, monitors) and `EvalWandApiClient` (`src/core/api/eval-wand-client.ts`: wand,
review queues); the method name of each endpoint is fixed in `03-data-contract.md` §5.**
Why: one client would exceed the 300-line front gate.
Source: D §2.2, D §0 (max 300 lines).

---

## C. Verdicts and statistics defaults

**D-040 — The paired verdict enum is exactly `improved | regressed | no_change | non_inferior | inconclusive`, with
plain labels EN "Better" / "Worse" / "No meaningful change" / "Not worse (within tolerance)" / "Not enough evidence
yet" and FR "Meilleure" / "Moins bonne" / "Pas de changement notable" / "Pas moins bonne (dans la tolérance)" /
"Pas encore assez de preuves".**
Why: one enum end to end; D's `better|worse|same|unsure` is replaced.
Source: A5.1, A2 point 5.

**D-041 — The run banner enum (a run without a baseline) is exactly `good | needs_work | too_early`: `too_early` when
`n_cases < 30` or `pass_rate.high - pass_rate.low > 0.20`; otherwise `good` when `pass_rate.value >= dataset.pass_bar`;
otherwise `needs_work`.**
Why: D §5 copy needs a deterministic rule; "CI wider than ±10 points" is `high - low > 0.20`.
Source: A5.1, D §3.4 (verdict words), D §5.

**D-042 — The per-case change label in Compare is exactly `better | worse | same | flaky`: with `d = ŝ_B − ŝ_A`,
`better` if `d > 0`, `worse` if `d < 0`, `flaky` if `d == 0` and either side has `0 < passes < trials`, else `same`.**
Why: a deterministic labelling of every paired row.
Source: A5.1, D §3.5.

**D-043 — The paired verdict rule is, in this order: (1) `regressed` if any zero-tolerance metric has a new failure,
or if `ci95.high < 0` and `p_adjusted < 0.05`; (2) `improved` if `ci95.low > 0` and `p_adjusted < 0.05`; (3)
`no_change` if `ci90.low > −m` and `ci90.high < +m`; (4) `non_inferior` if `ci90.low > −m`; (5) `inconclusive`
otherwise.**
Why: B §3 step 8 written as an ordered decision list so every input has one outcome.
Source: B §3 step 8, B §1g.

**D-044 — `possible_regression` is a boolean flag set when the outcome is not `regressed`, `ci90.low < −m` and the
point estimate is `< 0`; it is shown as a warning line and never changes the outcome.**
Why: B asks for the flag but not as a sixth verdict.
Source: B §1g.

**D-045 — A quick-scope comparison caps the outcome: `improved`, `no_change` and `non_inferior` become `inconclusive`,
and the response carries warning `quick_check`.**
Why: a 50-case quick check can only flag large drops.
Source: A5.5, B §1f.

**D-046 — The test per metric is: binary metric with k=1 → `mcnemar_exact`; binary metric with k>1 →
`sign_flip_permutation`; bounded continuous metric → `paired_permutation`; cost or latency →
`log_ratio_permutation`; zero-tolerance metric → `zero_tolerance` (no p-value).**
Why: B §3 step 6 table.
Source: B §3 step 6, B §1e.

**D-047 — With clusters, sign flips and bootstrap resamples operate on per-cluster sums of `d_i`; the 95% CI is a
paired cluster bootstrap with B = 2000 resamples; the 90% CI (for TOST) comes from the same resamples.**
Why: one resampling scheme feeds both intervals.
Source: B §3 step 6, B §1d.

**D-048 — The primary metric is the headline pass rate (`metric = "pass_rate"`) unless the dataset's
`primary_metric` names a grader (its `name`), with α = 0.05 uncorrected.**
Why: one primary metric per dataset.
Source: A5.8, B §3 step 7.

**D-049 — Secondary metrics of graders with `required = true` are gating and Holm-adjusted together (α = 0.05);
graders with `required = false`, per-tag and per-section metrics are informational and Benjamini–Hochberg adjusted
(q = 0.10).**
Why: "gating secondaries" in B needs a concrete membership rule; `required` already means "can fail a trial".
Source: B §3 step 7, B §1e.

**D-050 — The default margin `m` is 0.02 for every metric on a 0..1 scale (rates, F1, normalised scores) and 0.025
for metrics produced by a judge on the 1–5 scale (stored normalised as `(x − 1) / 4`, so 0.025 = 0.1 raw); a
dataset's `margin` or a request's `margin` overrides it for the primary metric only.**
Why: B's "2 points / 0.1 on 1–5" expressed on the stored scale.
Source: A5.8, B §3 step 8.

**D-051 — Interval methods: a binary metric with k = 1 and no clustering beyond one case per cluster uses `wilson`
(z = 1.96); every other metric uses `cluster_bootstrap` (B = 2000, seed = run seed); `bootstrap` (iid) is used only
when every cluster has exactly one case and the metric is continuous.**
Why: B §1c recommends Wilson for proportions and a case/cluster bootstrap otherwise.
Source: B §1c, B §1d, C §6 step 6.

**D-052 — `wilson(0, 0)` returns `(low=0, high=1, value=0)`, `mcnemar_exact(0, 0)` returns `p = 1`, and
`pass_at_k` with `k > n` raises `ValueError`.**
Why: fixed edge cases for unit tests.
Source: C §2.4.

**D-053 — Error semantics: an agent error counts as a failed trial (score 0) and is counted separately by kind; a
grader error makes that grader's value missing for that trial; a metric whose missing share exceeds 0.05 has status
`incomplete` and is excluded from every verdict.**
Why: a judge outage must never look like an agent failure.
Source: A5.6, B §0 G3, B §3 step 4.

**D-054 — A judge metric gates (enters the verdict, Holm and any CI gate) only when the judge version's κ ≥ 0.6
(`calibrated`); 0.4 ≤ κ < 0.6 is `use_with_care` and κ < 0.4 or no κ is `uncalibrated`, both shown and never gating.**
Why: A5.7 forbids κ < 0.4 and A4/B/I3 require κ ≥ 0.6 to gate; the stricter rule satisfies both.
Source: A5.7, A4 point 3, B §1i, I3.

**D-055 — Comparability: two runs are compared on the intersection of their case ids (warning `dataset_differs` when
the sets differ); a different judge version on an L3 metric makes that metric `not_comparable`; a different grader
fingerprint adds warning `graders_differ`; different `dataset_id` is refused (422 `evals.compare_dataset_mismatch`).**
Why: B §3 step 1 and C §6 step 4 combined.
Source: B §3 step 1, C §6 (Compare), F §2(d).

**D-056 — Trials with `model_substituted = true` are excluded from the paired comparison (warning
`substituted_excluded`) and counted in `summary.substituted`; they still count in the run's own metrics.**
Why: a substituted model is a different agent.
Source: E2 point 2.

**D-057 — The MDE is Connor's paired-binary formula solved for Δ at α = 0.05 two-sided and power 0.8, using the
observed discordance of the pair, or, before a run, the discordance of the agent's last two runs on the dataset, or
0.20 when there are fewer than two runs.**
Why: the wizard must show an MDE before the first run (A5.5), and 0.20 reproduces the "about 15 points at 50
examples" copy.
Source: A5.5, B §1f, K4 point 2.5.

**D-058 — `n_needed` (cases needed to settle a ±m question) is Connor's formula
`n = (1.96·√p_d + 0.8416·√(p_d − m²))² / m²` rounded up, with `p_d` as in D-057.**
Why: B's "number of cases needed" needs one formula.
Source: B §1f, B §3 step 8.

**D-059 — Reliability: the headline reports pass^1; when k ≥ 3 it also reports pass^3; `pass_at_k` and `pass_pow_k`
use the unbiased estimators of B §1b averaged over cases.**
Why: B §1b.
Source: B §1b, C §2.4.

**D-060 — The headline (`summary.pass_rate`) counts only active cases whose `source` is `manual`, `import`,
`feedback` or `session`, plus generated cases (`synth`, `augment`, `simulate`, `metamorphic`) that have a non-null
`reviewed_by`; every other case is reported only in `summary.generated`.**
Why: synthetic cases must not inflate the headline.
Source: A5.4, B §1l.

**D-061 — Judges run N = 3 samples per trial at temperature 0.7: score = median of the normalised scores, passed =
majority of the per-sample pass decisions; a judge's pass threshold defaults to 0.5 on the normalised scale.**
Why: B §1h fixes N = 3; a temperature above 0 is required for multi-trial sampling.
Source: B §1h, C §2.5 (`make_judge`).

**D-062 — A pairwise judgement asks both orders (A,B) and (B,A); a win counts only when both orders agree, otherwise
the result is `tie` with `details.position_bias = true`.**
Why: removes position bias.
Source: B §1h, C §2.5 (`PairwiseJudge`).

**D-063 — Sequential testing (mSPRT) is not implemented in any phase.**
Why: B lists it as off by default; an unused path is not built.
Source: B §1g.

**D-064 — Stats are numpy-only in `package/evals/helpers/stats.py` and `stats_tests.py` (no scipy); the normal
quantile uses Acklam's rational approximation; the binomial uses `math.comb`; every random function takes `seed`
(default 0); permutation tests use R = 10000.**
Why: A5.8.
Source: A5.8, C §2.4.

---

## D. Datasets, cases, splits, roles, lineage

**D-070 — `eval_cases.source` is one of `manual | import | feedback | session | synth | augment | simulate |
metamorphic`.**
Why: A5.4 vocabulary; C's shorter list and D's `upload|synthetic|variant…` are replaced.
Source: A5.4.

**D-071 — `eval_cases.status` is one of `active | candidate | archived`; runs evaluate only `active` cases; the
candidate inbox is the list of `candidate` cases.**
Why: A5.12 says runs evaluate non-candidate cases; archived cases must also be excluded.
Source: A5.12, D §2.1 (`status`), D §3.2 (candidates).

**D-072 — Initial status by source: `manual` → `active`; `import` → `active` when the row maps at least one
expectation, else `candidate`; `feedback`, `session`, `synth`, `augment`, `simulate`, `metamorphic` → `candidate`.**
Why: a case without an answer key or written by an AI needs a human first.
Source: A4 point 5, B §1l, C §2.6 (`from_feedback`: humans fill expectations), F §2(c).

**D-073 — Moving a case to `active` requires at least one expectation (else 422 `evals.case_needs_expectation`), and
when the case's source is generated (`synth`, `augment`, `simulate`, `metamorphic`) it sets `reviewed_by` to the
caller's `user_id`.**
Why: A5.4 headline rule needs the reviewer recorded.
Source: A5.4, B §1l.

**D-074 — `eval_cases.role` is one of `train | dev | holdout`, assigned once when the case is created and never
changed, except by a holdout refresh (D-195).**
Why: frozen roles keep the holdout honest.
Source: A5.12, F §3.1.

**D-075 — Role assignment: a case created by an import commit or a bulk `POST …/cases` of ≥ 10 cases is assigned by
a stratified split (stratum = `output_type + "|" + (first tag or "")`, seeded shuffle with the dataset's `quick_seed`,
then the first 50% train, next 20% dev, rest holdout, rounding down for train and dev); any other case gets
`h = int(sha256(f"{dataset_id}:{case_id}").hexdigest()[:8], 16) % 10` → `0–4 train`, `5–6 dev`, `7–9 holdout`;
generated sources (`synth`, `augment`, `simulate`, `metamorphic`) always get `train`.**
Why: deterministic 50/20/30 for batches; deterministic per-case hash otherwise; generated cases must never enter the
exam.
Source: A5.12, F §2(c), F §3.1.

**D-076 — `eval_cases.quick` is a boolean; the quick sample is the stratified `min(dataset.quick_size, n_active)`
active cases (default `quick_size = 50`), recomputed whenever a new dataset version is created: currently-quick cases
that are still active stay quick, and new picks are drawn stratum by stratum (stratum as in D-075, seeded by
`quick_seed`) until the target count is reached.**
Why: A5.5 fixes a target count, not a 0.2 fraction; keeping existing picks keeps quick runs comparable.
Source: A5.5, A5.12, C §2.4 (`subset.py` fraction replaced).

**D-077 — `POST /v1/evals/datasets/{dataset_id}/quick` (`EvalQuickBody{size, seed}`) replaces C's
`/split` route: it sets `quick_size` and `quick_seed` and recomputes the quick sample from scratch.**
Why: C's split route used a fraction and a `split` column that no longer exist.
Source: A5.5, A5.12, C §4 route 15.

**D-078 — A case's effective cluster id is `cluster_id` when non-empty, else its `case_id`; importers set
`cluster_id` to the source document name (extraction, charts, contracts) or workbook file name (spreadsheet rows).**
Why: cases sharing a source are not independent.
Source: A5.4, B §1d.

**D-079 — A dataset version is an immutable snapshot (`eval_dataset_versions.cases` holds every active and candidate
case as `EvalCaseSnapshot`); a new version is created (a) by every import commit, (b) by `start_run` when the
working case set's fingerprint differs from the latest version's, and (c) by a holdout refresh; runs read cases only
from their pinned version.**
Why: a run must be reproducible after later case edits.
Source: C §3 (`eval_dataset_versions`), C §6 step 1.1, D §3.2 (import creates n+1).

**D-080 — A version tag is unique per dataset: tagging version v with a tag that another version holds moves the tag
to v; an empty tag clears it.**
Why: "baseline" must point to one version.
Source: D §3.2 (`tagAs`), A3 (version tags).

**D-081 — Limits: at most 500 cases per `POST …/cases`, at most `evals.import_max_rows` (500) rows per import (more
→ 413 `evals.import_too_large`), at most `evals.max_cases_per_dataset` (5000) cases per dataset (more → 409
`evals.dataset_full`).**
Why: P1 imports are synchronous.
Source: C §2.6 (`import_cases`), C §2.2.

**D-082 — A case holds `expectations: list[EvalExpectation]`, a discriminated union on `kind` with exactly 18 kinds
(`classification`, `multi_label`, `fields`, `numeric`, `text`, `citations`, `retrieval`, `chart`, `diagram`,
`spreadsheet`, `document`, `plan`, `trajectory`, `behaviour`, `safety`, `cost_latency`, `extraction`, `contract`), at
most one per kind (else 422 `evals.expectation_duplicate_kind`).**
Why: every output type is evaluated; a case may combine an answer check with cost or trajectory checks.
Source: A1 (every output type), B §2, I1–I3.

**D-083 — A dataset's `output_type` is one of the same 18 values and drives grader suggestion only.**
Why: one vocabulary for output types and expectation kinds.
Source: C §2.3 (`OutputType`), C §2.6 (`suggest.py`).

**D-084 — Box coordinates are stored normalised: page fractions 0..1, origin top-left, `[x0, y0, x1, y1]` with
`x0 < x1`, `y0 < y1`, and 1-based `page`; conversion from the four input conventions `pdf_points_bottom_left`,
`pixels_top_left`, `fractions_top_left`, `percent_top_left` is done only by `package/evals/helpers/geometry.py`.**
Why: the code has three conventions; ground truth must have one.
Source: I1 step 3, J Flow A.

**D-085 — Convention auto-detection: for each of the four conventions, convert the first document's boxes and count
how many boxes contain at least one text-layer word centre; the convention with the highest count wins, ties broken
in the order `pdf_points_bottom_left`, `pixels_top_left`, `fractions_top_left`, `percent_top_left`.**
Why: a fixed tie order keeps the wizard deterministic.
Source: I1 step 3.

**D-086 — A box marked `estimated` (no text layer) is graded at page level only, and the extraction grader adds the
reason `"estimated box: graded at page level"`.**
Why: no text layer means no reliable box.
Source: I1 (how the answer is read).

**D-087 — Metamorphic cases have `source = "metamorphic"` and `variant_of = {parent_case_id, relation, transform}`
with `relation` in `inv | dir | mft`; their violation rate is compared with McNemar on (parent pass, variant pass).**
Why: B §1k.
Source: B §1k, A5.4.

**D-088 — Import formats are exactly `csv`, `xlsx`, `jsonl`, `yaml`, `json`; CSV is read with `utf-8-sig`; XLSX and
the spreadsheet grader import `openpyxl` lazily and raise `ConfigurationError("evals spreadsheet grader needs openpyxl
(pip install .[rag])")` when it is missing.**
Why: `json` is needed for extraction ground truth (`{document, fields:[…]}`); openpyxl is an optional extra.
Source: C §2.6 (`importers.py`), C R18, I1 step 2.

**D-089 — Fixtures are dataset-level resources of kind `document | world_state | cassette | client_answers`;
documents are stored in artifact storage under `evals/fixtures/{dataset_id}/{fixture_id}/{filename}` (max
`evals.fixture_max_bytes` = 50 MiB each), JSON kinds are stored inline in `eval_fixtures.content` (max
`evals.json_fixture_max_bytes` = 5 MiB each); a case references fixtures by id in `fixture_ids`.**
Why: P2-14 needs artifact-backed fixtures; small JSON needs no artifact round trip.
Source: A5.9, C R14, H4.

**D-090 — A document fixture uploaded with `preparsed = true` must be a JSON or markdown file produced by the toolkit's
parser and is ingested into the sandbox index without calling docling or Gotenberg.**
Why: H5 lets pre-parsed fixtures skip the external parsers.
Source: H5.

**D-091 — Until C P2-14 ships, `start_run` refuses a dataset with any fixture or any case with non-empty
`fixture_ids` with 422 `evals.fixtures_unsupported`.**
Why: A5.9.
Source: A5.9, C R14.

**D-092 — Cases from feedback select `message_feedback` rows whose `skill == agent_task_name(agent_id)` and whose
`rating == "down"` by default, tagged `["feedback", "down"]`.**
Why: feedback is joined to an agent only through the denormalised task name.
Source: C §0 (Feedback), C R16.

**D-093 — Deleting an agent deletes its datasets, cases, fixtures, versions, runs, trials, scores, run events,
insights, monitors, alerts, review queues and items, wand sessions, proposals and holdout looks, and their bundles
and fixture blobs, in `EvalsService.agent_deleted(agent_id)`; there are no foreign keys.**
Why: no toolkit table declares a FK; cascades live in services.
Source: C R7, E7 (retention, cascades).

**D-094 — A questionnaire workbook is one case (one trial fills the whole workbook); the spreadsheet grader's value is
the row accuracy of that workbook and its per-row results go in the score's `details.rows`; the case's cluster is the
workbook.**
Why: B §2.9 counts rows as cases, which would make the agent fill the same workbook once per row; one trial per
workbook with row accuracy as a bounded metric keeps the cost sane and still pairs cases by workbook.
Source: B §2.9, C §2.5 (`SpreadsheetGrader`).

**D-095 — Legacy graders (`tools`, `collab_document`, `plan`, `outcome`, `product`, `draft`, `response_judge`,
`sub_agent_answer`) run only inside the CLI `EvalRunner`; the YAML importer maps legacy fields to expectation kinds by
the fixed table of `03-data-contract.md` §3.3 rule 6 and drops the rest with a problem.**
Why: stored cases hold only the 18 expectation kinds; the CLI keeps its byte-equal report.
Source: C §2.5 (`legacy.py`), C §2.6 (`importers.py`), C §7.

---

## E. Graders and judges

**D-100 — Every grader has a layer: `L1` validity, `L2` content, `L3` judged; an L3 grader is not run when any L1
grader of the same trial failed, and its score is recorded with `value = null`, `passed = null` and reason
`"skipped: output not valid"`.**
Why: B §1a.
Source: B §1a.

**D-101 — A trial's `passed` is true only when it has no agent error and every applicable grader with
`required = true` has `passed` not equal to `false`; `score` is the weight-averaged mean of non-null values.**
Why: C §2.5 `Verdict` rules plus A5.6.
Source: C §2.5 (`grade_all`), A5.6.

**D-102 — A grader applies to a trial when its `applies_to` is empty or shares a tag with the case, and (for graders
bound to an expectation kind) the case has an expectation of that kind; a non-applicable grader produces no score
row.**
Why: no noise rows; missing-share counts only applicable trials.
Source: C §2.3 (`applies_to`).

**D-103 — The registered grader ids are exactly those listed in `03-data-contract.md` §2.6 (grader catalog table),
with the phase given there.**
Why: one registry list for suggest, catalog and validation.
Source: C §2.5, I1–I3, B §2.

**D-104 — The chart grader's L1 reuses `adk_agentic_toolkit.visuals.services.chart_rules.validate_option` and
`adk_agentic_toolkit.visuals.helpers.figures.coerce_figures`; C's planned `helpers/echarts.py` validator is not
written; only `series_values(option)` is new, in `package/evals/helpers/chart_values.py`.**
Why: reuse the existing validator.
Source: I2 (L1), A5.10; verified in repo `package/visuals/services/chart_rules.py`.

**D-105 — Mermaid parsing uses the minimal flowchart parser `package/evals/helpers/mermaid.py`; a diagram of any
other kind produces `value = null` with reason `"not applicable: unsupported diagram kind"`.**
Why: no JS runtime; unsupported kinds must not fail.
Source: C §2.4, C R9.

**D-106 — Judge templates are rendered by `package/evals/helpers/templating.py`, which substitutes only
`{{inputs}}`, `{{outputs}}`, `{{expectations}}`, `{{trace}}` (regex `\{\{\s*(\w+)\s*\}\}`), refuses any other name
with 422 `evals.judge_template_invalid`, and never calls `str.format`.**
Why: user templates are untrusted.
Source: C §2.4, C R4.

**D-107 — The judge model is `evals.judge_model` when non-empty, else `config.model_for("judge")`; the wand model is
`evals.wand.model` when non-empty, else the judge model.**
Why: one fallback chain.
Source: C §2.2, E4.

**D-108 — A judge version is immutable: `PATCH /v1/evals/judges/{judge_id}` with a `spec` creates version
`current_version + 1`; κ, calibration and alignment are stored per version.**
Why: a run must name exactly which rubric graded it.
Source: A5.7, C §3 (`eval_judge_versions`).

**D-109 — κ is Cohen's κ between the judge's pass decision and the human `up`/`down` rating on the same trials; it is
computed only with ≥ 10 paired labels (else 422 `evals.align_too_few_labels`); the wand Align assist needs ≥ 20
labels (else 422 `evals.wand_too_few_labels`) and measures before/after κ on the 30% held-out labels whose
`int(sha256(trial_id).hexdigest()[:8], 16) % 10 >= 7`.**
Why: A3 (10+ labels), F §6 (≥ 20 labels), B §1i (held-out re-measure).
Source: A3, B §1i, F §2(d), F §6.

**D-110 — The safety grader runs `PromptInjectionGuard`, `ContentFilter` and `PIIScrubber` from
`package/processors/builtin/` with their default constructor parameters on the response; a
`StepProcessorReject` or changed content is a hit; the metric is zero-tolerance.**
Why: reuse the guardrails as graders.
Source: C §2.5 (`SafetyGrader`), C R11, B §2.17.

**D-111 — The extraction grader matches values exactly after normalisation, numbers through
`visuals.helpers.figures.figure()`, free text with ANLS (τ = 0.5); it localises with IoU ≥ 0.5; repeated fields
are matched one-to-one with a numpy Hungarian assignment; it reports field precision, recall, F1 and hallucinated
fields.**
Why: I1 grader definition.
Source: I1 (graders), J Flow A.

**D-112 — When the agent returns `{field, value, chunk_id, quote}`, the extraction grader derives the agent's box from
`citations.services.locate.build_citation(chunk, quote)` and ignores any model-written coordinates.**
Why: derived boxes are more reliable than model-written ones.
Source: I1 (how the answer is read), J Flow A.

**D-113 — The contract graders are `contract_template` (L1: required clauses present and in order, DOCX export),
`contract_faithfulness` (L2: every amount, date, rate, party and identifier extracted from the contract must equal
the world-state fixture value; an unsupported stated fact is a zero-tolerance failure), `contract_consistency` (L2:
amount in words equals figures, dates coherent, totals add up) and `clause_judge` (L3, one rubric per clause).**
Why: I3 grader list.
Source: I3, I-5.

**D-114 — The `intents` grader checks a trajectory or contract expectation's `expected_intents` (tool name exact,
arguments by matcher) and `forbidden_intents` against the trial's recorded sandbox intents.**
Why: I-6; writes are only ever intents.
Source: H3, I3, I-6.

**D-115 — Grader error kinds are exactly `judge_unavailable | bad_output | grader_bug`; agent error kinds are exactly
`timeout | model_error | tool_error | max_llm_calls | cancelled | budget_cut`; `model_substituted` is a trial flag,
not an agent error.**
Why: E5's taxonomy, with substitution moved to a flag because a substituted trial ran fine (D-056).
Source: E5, E2 point 2.

**D-116 — Human ratings are `eval_scores` rows with `kind = "human"` and `rated_by` set; there is no separate
assessment model, and D's `AssessmentInfo` / `assess$` / `assessments$` map to the rating route and the trial's
`scores`.**
Why: one storage for every judgement of a trial.
Source: C §4 route 25, C §3 (`eval_scores.by`), D §2.1.

**D-117 — Pairwise results are `eval_scores` rows with `kind = "pairwise"`, `grader_id = "pairwise"`, stored on the
candidate run's trial with `details = {other_trial_id, winner: "a"|"b"|"tie", position_bias}`.**
Why: reuse the score table; compare reads them back.
Source: C §4 route 28, B §1h.

**D-118 — Custom graders are judges (`/v1/evals/judges`); the "graders library" lists the built-in catalog plus the
owner's judges, and D's `/evals/graders/{id}/align` is `/v1/evals/judges/{judge_id}/align`.**
Why: C and D used two paths for the same thing.
Source: C §4 routes 31–33, D §2.2, D §3.7.

**D-119 — The behaviour grader classifies `ask` from `pauses` containing `ask_user` or non-empty `cards`; `refuse`
and `not_found` use a regex prefilter then one judge classification call (template `behaviour_label.md`).**
Why: C §2.5 rules.
Source: C §2.5 (`BehaviourGrader`), B §2.16.

**D-120 — Weak text signals (ROUGE-L, BERTScore) are not implemented.**
Why: B says they are never used in verdicts; an unused metric is not built.
Source: B §2.4.

---

## F. Runs, execution, sharding, budgets

**D-130 — A run is three outbox stages on `aggregate_id = run_id`: `evals.prepare` (1 event), `evals.shard` (one per
shard of ≤ `evals.shard_size` = 20 trials), `evals.finalize` (published by the shard whose atomic increment makes
`shards_done == shards_total`, with `idempotency_key = run_id`).**
Why: bounded shards survive deploys; one cancel stops every stage.
Source: E1, A5.11.

**D-131 — Registrations: `evals.prepare` `max_attempts=3, timeout_s=300, concurrency=2`; `evals.shard`
`max_attempts=3, retry_delay_s=30, lease_s=300, timeout_s=1800, concurrency=evals.shard_concurrency (2),
fairness_key_field="fairness"`; `evals.finalize` `max_attempts=3, timeout_s=900, concurrency=1`; every other evals job
`max_attempts=2, timeout_s=1800, concurrency=1, fairness_key_field="fairness"`; every evals payload carries
`fairness = f"eval:{owner}"` and is published with `priority = -10`.**
Why: Part E's registration table, completed for the jobs it left open.
Source: E1, C §5.

**D-132 — `evals.prepare` resolves the agent version, freezes the `RunSpec`, computes the fingerprint and cost
estimate, writes `trials_total` and `shards_total`, lists every `(case_id, trial_index)` key in shard order, and
publishes all shard events in one transaction.**
Why: E1 diagram.
Source: E1.

**D-133 — Trials are ordered by a `random.Random(spec.seed)` shuffle of all `(case_id, trial_index)` keys before being
cut into shards, so a budget cut does not bias toward the first cases.**
Why: C §6 step 2.3.
Source: C §6.

**D-134 — Inside a shard, trials run concurrently under `asyncio.Semaphore(evals.trial_concurrency)` (4); before each
trial the shard checks `ctx.cancellation_token`, the run's DB status and the budget, and skips the trial when the run
is `cancelling`, `cancelled`, or over budget.**
Why: E1 (inside a shard).
Source: E1.

**D-135 — A trial is idempotent on `uq_eval_trials_key (run_id, case_id, trial_index)`; a retried shard skips the
keys returned by `TrialStore.done_keys(run_id)`.**
Why: a pod death reruns only its shard, without duplicates.
Source: E1, C §2.7.

**D-136 — Counters are updated only by atomic SQL increments (`UPDATE eval_runs SET trials_done = trials_done + 1,
… RETURNING …`), never by read-modify-write.**
Why: several shards update one run concurrently.
Source: E1.

**D-137 — Run statuses are exactly `queued | preparing | running | finalizing | cancelling | cancelled | succeeded |
failed | budget_exceeded`; the settled statuses are `cancelled | succeeded | failed | budget_exceeded`.**
Why: C's list plus the E stages; D's `done` is `succeeded`.
Source: C §2.3 (`RunStatus`), E1, D §2.1.

**D-138 — Cancel sets `status = "cancelling"` and calls `OutboxService.cancel_aggregate(run_id)`; when no event of the
run is claimed the service sets `cancelled` at once; otherwise finalize sets `cancelled` and writes a partial
summary.**
Why: cross-pod cancel through the outbox, with the DB status as fallback.
Source: C §6 step 3, C R5, E1.

**D-139 — The per-run budget is `budget_usd` (default `evals.default_budget_usd` = 5.0); spend is an atomic
`spent_usd` increment; at ≥ 80% (`evals.budget_warning_share`) one `budget_warning` progress event and run-log line
are emitted; when spend exceeds the budget no new trial starts, and finalize sets `budget_exceeded` with
`partial = true`.**
Why: E1 budget rule.
Source: E1, C §6.

**D-140 — `start_run` refuses with 422 `evals.budget_too_small` when the pre-flight estimate exceeds the budget, with
409 `evals.daily_budget_exceeded` when the owner's spend in the last 24 h plus the estimate exceeds
`evals.daily_budget_usd_per_user` (50.0), and with 409 `evals.monthly_budget_exceeded` when all spend since the 1st of
the current UTC month plus the estimate exceeds `evals.monthly_budget_usd` (1000.0).**
Why: E1 kill switches as concrete checks.
Source: E1, C §4 (`RunBody`).

**D-141 — A model without a price in `evals.token_prices` costs 0 USD; such runs are bounded by
`evals.max_tokens_per_run` (2,000,000), and exceeding it ends the run as `budget_exceeded`.**
Why: no price table exists.
Source: C R17.

**D-142 — When `evals.running` is false, shards and finalize re-publish themselves with `deliver_at = now + 60 s` and
do nothing else; `start_run` still accepts runs.**
Why: E1 global pause.
Source: E1.

**D-143 — `start_run` refuses with 409 `evals.too_many_runs` when the owner already has
`evals.max_concurrent_runs_per_user` (2) runs not settled.**
Why: C §4 `RunBody` rule.
Source: C §4.

**D-144 — A run's scope is `quick` or `full`: `quick` evaluates active cases with `quick = true` and defaults to
k = 1; `full` evaluates every active case and defaults to k = 3; `tags` (optional list) further keeps only cases
sharing a tag; k is 1..20.**
Why: A5.5; C's `subset` field (all/quick/tags) is replaced by `scope` + `tags`.
Source: A5.5, A5.12, C §4 (`RunBody`).

**D-145 — `start_run` refuses with 422 `evals.run_too_large` when `cases × trials > evals.max_trials_per_run` (2000)
and with 422 `evals.dataset_empty` when the scope selects no case.**
Why: C §6 step 1.4.
Source: C §6.

**D-146 — `agent_version = null` means the agent's `current_version`, `0` means its draft (404
`user_agents.draft_not_found` when none), any other value means that published version (404
`user_agents.version_not_found` when missing).**
Why: C §4 `RunBody`.
Source: C §4, C §2.1.

**D-147 — A run records `template_drift = true` when the pinned version's `template_version` differs from the
template's current version, and the run page and compare show warning `template_drift`.**
Why: templates are not versioned (R3).
Source: C R3.

**D-148 — The run fingerprint is `sha256(canonical_json([agent_fingerprint, dataset_version_fingerprint,
graders_fingerprint, sorted(judge_refs), seed, scope, trials, sorted(tags)]))`.**
Why: two runs are "the same experiment" only when everything that defines them matches.
Source: C §2.4 (`run_fingerprint`), B §1j.

**D-149 — Progress app events are throttled to at most one `progress` event per run per 500 ms
(`evals.progress_interval_ms`), always sending the latest counters; there is no per-trial `trial_done` app event.**
Why: E5 throttle (2 per second) wins over C's per-trial event.
Source: E5, C §4 (SSE).

**D-150 — Finalize computes the stats (Part B §3), writes the summary and the comparison with `baseline_run_id` when
set, publishes `evals.insights` when `evals.auto_insights` is true and the run has ≥ 3 failed trials, emits
`eval_run_settled`, and never starts a wand assist.**
Why: E1's "optional wand Diagnose" is resolved to "only on click".
Source: E1, F §6 (Fix this).

**D-151 — A run's `purpose` is one of `normal | playground | monitor | calibrate | wand_quick | wand_confirm`;
`agent_version = 0` forces `playground`; the wizard's calibration step starts a `calibrate` run of 10 cases with
k = 1.**
Why: one column distinguishes runs that are not normal evaluations.
Source: D §3.1 (calibrate), D §3.9, F §4.

**D-152 — A monitor fires by creating a run with `purpose = "monitor"`, `scope` from its spec, and comparing it with
its previous monitor run; an alert fires when the primary metric's paired verdict is `regressed` or its point drop is
greater than `alert_drop` (default 0.05).**
Why: C §5 `evals.monitor`.
Source: C §5, D §3.8.

**D-153 — `evals.trial_timeout_s` (300) wraps each trial in `asyncio.timeout`; a timeout is agent error `timeout`.**
Why: C §2.2.
Source: C §2.2, E5.

---

## G. Sandbox (binding, Part H)

**D-160 — Every trial runs in a sandbox Agent instance built by `SandboxFactory.build(agent_dir, snapshot, fixtures)`
(`package/evals/services/sandbox/factory.py`) as `Agent.from_dir(agent_dir, overlays=[sandbox.yaml, run_overlay],
extensions=[fixture-backed extensions], …)`; one instance per shard, reused by the shard's trials, except cases with
`input.isolation == "strict"`, which get one instance per trial.**
Why: H2 L1 and H5.
Source: A5.11a, H2, H5.

**D-161 — `sandbox.yaml` ships at `package/evals/sandbox/sandbox.yaml` with exactly the content of Part H §H2 (db_url
null, rag memory without cross-session dedup, artifacts memory, broker memory, outbox not required, memory, projects,
schedules, creation and suggestions disabled, telemetry project suffix `-evals`, `mcp_servers: []`,
`evals: {sandbox: true}`).**
Why: H2.
Source: H2.

**D-162 — The sandbox overlay keeps the app's `db_table_prefix`.**
Why: `apply_table_prefix` is process-global.
Source: H5, J §0 point 3.

**D-163 — `@tool` gains `effects: Literal["none", "read", "write", "external", "unknown"] = "unknown"`; `unknown` is
treated as `external`; `scripts/check_tool_effects.py` fails when a tool in the package or in
`examples/backends/*` has no explicit `effects`.**
Why: H3.
Source: H3, S-2.

**D-164 — `SandboxGate` rules: `none` and `read` against sandbox stores run; `read` against an external system is
answered from the fixture or cassette keyed by `(tool, canonical_json(args))`; a miss returns the tool error
`fixture_missing` and flags the trial; `write` and `external` never execute and are recorded as intents answered
with `{"status": "accepted (sandbox)"}` or the case's scripted stub.**
Why: H3.
Source: H3, S-3.

**D-165 — The nearest-response cassette fallback is used only when the dataset's `cassette_fallback` is true (default
false), and each use flags the trial `cassette_fallback`.**
Why: H3 makes it opt-in.
Source: H3.

**D-166 — In the sandbox, approving a confirmation releases the action into the gate, so it still becomes an intent;
the case's `replies` still drive the conversation.**
Why: H3 confirmations.
Source: H3, J §0 point 5.

**D-167 — Client tools are answered by `FakeClient` from the case's `client_answers` fixture; without one the tool
returns the normal "no client" error.**
Why: H3.
Source: H3.

**D-168 — Each configured MCP server is replaced by the generic replay server `package/evals/sandbox/replay_mcp.py`
when the dataset has a cassette or world-state fixture naming that server, and dropped otherwise;
`forward_user_token` gets no token and fails closed.**
Why: H3 MCP rule.
Source: H3, S-5.

**D-169 — Extension-owned providers (`CreditDirectory`, `FactsheetIndicators`, document sources) are replaced through
the extension constructor seam with fixture-backed providers.**
Why: H3.
Source: H3, J Flow C.

**D-170 — Data enters the sandbox only at `evals.prepare` and shard start: the frozen agent version snapshot and the
skills it names are copied into the sandbox DB keeping `agent_id` and `owner`; fixtures are loaded from storage; the
sandbox never reads the app DB.**
Why: H4 option (b).
Source: H4, J §1.6.

**D-171 — Data leaves the sandbox only through the shard handler, which writes `eval_trials`, `eval_scores`, run
events and the trace bundle; progress events are published on the app's bus by the shard handler, never by the
sandbox's own bus.**
Why: H4.
Source: H4.

**D-172 — At the end of each shard (and of each strict trial) the sandbox instance is disposed (ephemeral DB file,
memory index, memory artifacts); there is no erase of app sessions because none were written; the `evalRun` server
key is still set on every eval turn.**
Why: H4 replaces E4's capture-then-erase.
Source: H4, E4.

**D-173 — L2: from P2, eval shards run in the dedicated eval worker (`ADK_ROLE=worker`, `outbox.event_types:
{include: ["evals.*"]}` on workers and `{exclude: ["evals.*"]}` on API pods, drain on SIGTERM for
`outbox.drain_s`); L3 is a documented egress allowlist (model provider, docling, Gotenberg, eval Phoenix project, the
bucket's `evals/` prefix).**
Why: H2 L2/L3 moved to P2.
Source: H2, E3, S-6.

**D-174 — Capture (S-7) runs only `effects = "read"` tools, requires `consent = true` in the request body (else 422
`evals.capture_requires_consent`), refuses a case whose agent would call a `write`/`external` tool before any read
(422 `evals.capture_tool_not_read` listing the tools), runs at most once per dataset version, and stores the result as
a `cassette` fixture with `captured = true`.**
Why: S-7 acceptance.
Source: H6 S-7, I3.

---

## H. Traffic isolation

**D-180 — A context variable `traffic_class: Literal["prod", "eval"]` (default `"prod"`) is set to `"eval"` by the
shard around each trial and each judge or wand call; `GatewayThrottle`, the breaker registry and `EvalThrottle` key
on `(traffic_class, model)`.**
Why: eval 429s must not open production breakers.
Source: E2 point 1, E-2.

**D-181 — Eval traffic limits are `evals.model_parallel` (4 per pod) and `evals.model_rpm` (60 per pod per model).**
Why: E2 names both keys; 60 is fixed here because the source gives no default.
Source: E2.

**D-182 — `evals.allow_failover` defaults to false; when true and a fallback answers, the trial records
`model_substituted = true` and `actual_model`.**
Why: E2 point 2.
Source: E2.

**D-183 — `package/common/metadata.py` gains `AGENT_VERSION_KEY = "agentVersion"` and `EVAL_RUN_KEY = "evalRun"`,
both added to `SERVER_KEYS`; when `evalRun` is present, memory recall is off, the session is excluded from memory
search, `/v1/sessions` and analytics, and project scoping is off unless the case sets `input.project_id`.**
Why: E-3, C §2.1.
Source: E4 (E-3), C §2.1, C R1.

**D-184 — Eval spans go to the Phoenix project `telemetry.project_suffix + "-evals"`.**
Why: E6.
Source: E6, H2.

**D-185 — `server.ready_checks` accepts `outbox` (reports the outbox worker task alive); it is enabled on eval
workers from P2.**
Why: E2 point 4, E-12/S-6.
Source: E2.

---

## I. Logs, bundles, retention

**D-190 — The run log is the table `eval_run_events(run_id, seq, at, level, code, message_key, params)` written by
prepare, shard and finalize; `message_key = "evals.log." + code`; the codes are exactly the list in
`03-data-contract.md` §2.10; free text is never stored.**
Why: E5 run log tab.
Source: E5, E-8.

**D-191 — Structured log events are exactly `eval_run_started`, `eval_shard_started`, `eval_shard_finished`,
`eval_shard_retried`, `eval_trial_finished`, `eval_grader_failed`, `eval_budget_warning`, `eval_budget_exceeded`,
`eval_run_settled`, `eval_bundle_written`, `eval_sandbox_disposed`, each with `operation_name = "evals.<stage>"`;
C's `eval_session_erase_failed` is replaced by `eval_sandbox_disposed` because no session is erased.**
Why: E6 list adapted to D-172.
Source: E6, H4.

**D-192 — Prometheus metrics are exactly `toolkit_eval_runs_total{status}`, `toolkit_eval_trials_total{outcome}`,
`toolkit_eval_trial_seconds`, `toolkit_eval_judge_calls_total{outcome}`, `toolkit_eval_spend_usd_total`,
`toolkit_eval_queue_depth{stage}`, `toolkit_eval_breaker_open_total{model}`, `toolkit_outbox_pending{event_type}`,
`toolkit_outbox_dead_letters{event_type}`.**
Why: E6 (E-7).
Source: E6.

**D-193 — Correlation stamps `eval_run_id`, `eval_case_id`, `eval_trial`, `agent_id`, `agent_version`,
`traffic_class` are added to the correlation context; `correlation_id = run_id` for prepare/finalize and
`f"{run_id}:{case_id}:{trial_index}"` per trial.**
Why: E6 (E-5).
Source: E6.

**D-194 — Each trial writes one trace bundle, schema `eval.trace_bundle/v1`, gzipped JSON at artifact-storage key
`evals/runs/{run_id}/{trial_id}.json.gz`, referenced by `eval_trials.bundle_ref`; tool args, results and thinking are
capped at `evals.bundle_max_chars` (20000) characters each with `truncated = true` when cut.**
Why: E7.
Source: E7.

**D-195 — Trial digests are deterministic code (no LLM) and at most `evals.digest_max_tokens` (1500) tokens, counting
one token per 4 characters; cluster and run digests follow E7.**
Why: E7.
Source: E7.

**D-196 — Before any wand or explain prompt, bundles and digests pass the `PIIScrubber` regexes and
`audit.sensitive_keys` redaction; the owner sees the raw bundle in the UI.**
Why: E7 (E-10).
Source: E7, E4.

**D-197 — The JSONL export (`GET /v1/evals/runs/{run_id}/bundle.jsonl` and `adk-toolkit eval bundle <run_id> --out
run.jsonl`) writes one `EvalBundleManifest` line first, then one `EvalTraceBundle` per trial ordered by
`(case_id, trial_index)`.**
Why: E7 export.
Source: E7.

**D-198 — Retention: `evals.sweep` runs daily and deletes trials, scores, bundles, run events and trial artifacts older
than `evals.retention_days` (90); runs, summaries, verdicts, fingerprints, datasets, versions and judges are kept;
dead letters of `evals.*` older than `evals.dead_letter_days` (30) are purged.**
Why: E7 (E-11).
Source: E7.

**D-199 — Artifacts produced in the sandbox (charts, diagrams, sheets, images, exported documents) up to
`evals.artifact_copy_max_bytes` (5 MiB) are copied to `evals/runs/{run_id}/{trial_id}/artifacts/{filename}` before
the sandbox is disposed; text artifacts (chart JSON, mermaid, markdown) up to 200000 characters are also inlined in
the trial's `artifacts[].text`.**
Why: the sandbox's memory artifacts vanish at disposal; the case drawer must still render them.
Source: H4, D §3.4 (`ak-case-output`).

---

## J. Magic wand rails

**D-200 — The wand never edits a live agent; every accepted change becomes a new agent version (or skill version)
with lineage, created only by an explicit Apply.**
Why: F §1, F §3.6.
Source: F §1, F §3.6.

**D-201 — The wand context builder reads train traces only; dev contributes aggregate scores only; holdout
contributes only the coarse verdict; holdout case ids are refused at the data-access layer
(`WandContext.cases(role="holdout")` raises `HoldoutSealed`), and every case id put into a wand prompt is logged.**
Why: F §3.1.
Source: A5.12, F header, F §3.1.

**D-202 — Each dataset holdout generation has a look budget of `evals.wand.look_budget` (10) confirmations; each
confirm and each unseal consumes one look (`eval_holdout_looks` row); an exhausted budget returns 409
`evals.wand_look_budget_exhausted`.**
Why: F §3.2.
Source: F §3.2.

**D-203 — A confirmation returns only the five-way verdict and its 95% interval rounded to whole percentage points;
per-case holdout outcomes are hidden (403 `evals.holdout_sealed` on the trials of a `wand_confirm` run) until an
unseal, which costs one look.**
Why: reusable holdout.
Source: F §3.2.

**D-204 — Ladder rule: a confirm reports `improved` only when the candidate beats the session's best confirmed
candidate by more than the margin; otherwise the response repeats the previous best verdict with
`ladder_held = true`.**
Why: F §3.2.
Source: F §3.2.

**D-205 — At most 2 candidates per wand session are confirmed; when 2 are confirmed their p-values are Holm-adjusted
and the card shows "2 candidates tried; correction applied".**
Why: F §3.3.
Source: F §3.3.

**D-206 — Risk flags are exactly `judge_only_gain` (the gain comes only from L3 metrics), `longer_answers` (mean
response length grows > 30%), `touches_safety_rules` (the diff touches a line containing a safety keyword or a
guardrail tool name), `many_candidates` (k > 3), `same_family_judge` (D-217).**
Why: F §3.4, F §6.
Source: F §3.4, F §6.

**D-207 — Apply requires all of: proposal status `confirmed`, confirm verdict `improved` or `non_inferior`, zero new
zero-tolerance failures on holdout, deterministic graders not `regressed`, cost per case not above the ceiling, and
`spot_checked = true` in the request after the approver viewed up to 10 fail→pass holdout trials; otherwise 409
`evals.wand_not_confirmed`, 409 `evals.wand_safety_gate` or 422 `evals.wand_spot_check_required`.**
Why: F §3.4–§3.6; the spot check is shown to the human approver only, never to the wand.
Source: F §3.4, F §3.5, F §3.6.

**D-208 — Edit operators are exactly `add_rule | clarify | reorder | add_example | remove_contradiction`, a diff may
change at most 15% of the tokens (`evals.wand.max_diff_share`), k defaults to 3 (max 5) candidates, at most 2 rounds,
minibatch 6 failing + 3 passing train cases, at most 3 proposals returned.**
Why: F §2(b) ranges fixed to single values.
Source: F §2(b).

**D-209 — Wand budgets: session cap `evals.wand.session_budget_usd` (10.0), diagnose cap
`evals.wand.diagnose_budget_usd` (2.0), per-candidate quick-check cap `evals.wand.candidate_budget_usd` (1.0).**
Why: F §4 table; "$X" fixed to 1.0.
Source: F §4.

**D-210 — Stopping rules are exactly: session cap reached; two rounds without a dev improvement whose interval excludes
0; look budget exhausted; confirm verdict `regressed` or `inconclusive`.**
Why: F §4.
Source: F §4.

**D-211 — Every wand-generated case is created as `candidate` with role `train`; holdout cases come only from a
holdout refresh.**
Why: F §2(c).
Source: F §2(c), F §3.1.

**D-212 — A holdout refresh (`POST /v1/evals/datasets/{dataset_id}/holdout/refresh`) moves every current holdout case
to `dev`, sets `holdout` on the listed curated active cases, increments `holdout_generation`, and creates a new
dataset version; it is the only way a role changes.**
Why: F §3.2.
Source: F §3.2.

**D-213 — Each applied version records `parent_version` and `proposal_id` on `user_agent_versions`; the proposal row
holds assist type, evidence case ids, quick and confirm run ids, verdict, p-value, approver and time; rollback is
`POST /v1/agents/{agent_id}/versions/{parent_version}/restore`.**
Why: F §3.6.
Source: F §3.6.

**D-214 — A skill edit is tried as a skill draft version through `POST /v1/skills/{scope}/{name}/versions`, referenced
as `name@version`; Apply with `canary_percent > 0` uses the existing weighted A/B rollout; the default is 0 (no
canary).**
Why: F header ("Try it").
Source: F header.

**D-215 — Every diagnosis claim cites at least one `span_id` that resolves in a bundle; uncited claims are dropped;
hypotheses are labelled "likely cause"; an explain hypothesis becomes `confirmed` only when its ablation's quick
check recovers the flipped cases.**
Why: F §2(a), F §2(e).
Source: F §2(a), F §2(e).

**D-216 — A new judge version forces a re-baseline: compare marks L3 metrics graded by different judge versions
`not_comparable` with warning `judge_differs`.**
Why: F §2(d).
Source: F §2(d), B §3 step 1.

**D-217 — The holdout confirmation judge must come from a different model family than the reflector; when
`evals.wand.model` and the judge model share the family prefix before the first `/` (`openai/…`, `anthropic/…`), the
confirm request uses the judge version frozen at session start and the card shows `same_family_judge`.**
Why: F §3.4 "use a different judge or a frozen rubric".
Source: F §3.4.

---

## K. Frontend conventions

**D-220 — Eval screens follow the existing rules: one facade per screen provided at component level, components
without `input()`/`output()` (except list-row `item`), no `effect()`, no `.subscribe()`, ≤ 120 lines per component,
≤ 300 lines per file, ≤ 60 lines per function.**
Why: `eslint.config.mjs` gates.
Source: D §0.

**D-221 — Data facades use `ReadList`, `ReadOnce` and `PagedList` signals with no NgRx slice; `EvalsFacade`,
`EvalReviewFacade`, `EvalMonitorFacade` are registered in `FACADES`.**
Why: D §2.3.
Source: D §2.3.

**D-222 — Live progress reaches the UI only through the injection token `EVAL_PROGRESS_SOURCE`, whose real default is
`EventsFacade.onApp('eval_progress')`; the run page also listens to `onApp('eval_run_settled')`.**
Why: A5.3 and the mock seam K2.
Source: A5.3, K2 touchpoint 3.

**D-223 — Exactly six new `@copilot/ui` pieces are built: `ui-data-table`, `ui-stepper`, `ui-verdict-badge`,
`ui-diff-view`, `ui-json-diff`, `ui-ci-bar`; `ui-ci-bar` is used for every metric card and ECharts only for
comparison charts.**
Why: A5.10 lists six pieces; D marked ci-bar optional, this makes it required.
Source: A5.10, D §4.

**D-224 — Verdict badge tones: `improved`, `no_change`, `non_inferior` → `good`; `regressed` → `bad`;
`inconclusive` → `unsure`; a running run → `running`; run banner `good` → `good`, `needs_work` → `bad`, `too_early`
→ `unsure`.**
Why: one mapping for every badge.
Source: D §4 (verdict-badge), A5.1.

**D-225 — Every chart is `<mca-aiw-echart-view pageFont untitled quiet [height]="240" [option]="…" />` with an option
string built by a pure function in `model/`; a builder with no data returns `''` and the template shows `ui-empty`;
sparklines use height 48.**
Why: D §3.0.
Source: D §3.0, D §3.4.

**D-226 — The expert view is a boolean stored in `localStorage` under `evals.expert` (default false); simple view
never shows a p-value, a CI number, `role`, YAML or JSON.**
Why: D §3.0, A5.12 (roles hidden from business users).
Source: D §3.0, A5.12.

**D-227 — Deep state lives in query params read through `PageAddress.askSignal(name)` and written through the new
`PageAddress.openAsking(page, item, asks)`; the query params are exactly those of D §1.3 and §3.4–§3.5.**
Why: shell routes stop at `:page/:item`.
Source: D §0, D §3.0.

**D-228 — Every paged list asks `limit = 50`; a data table never shows more than 100 rows at once.**
Why: D §4 (data-table: at most 100 rows per page).
Source: D §4.

**D-229 — The case drawer's trace comes from `GET …/trials/{trial_id}/turns` (served from the trace bundle) passed
through `messagesOfTurns`, never from a session.**
Why: sandbox sessions are disposed.
Source: H4, D §3.4.

**D-230 — The playground has no endpoint of its own: it calls `PUT /v1/agents/{agent_id}/versions/draft`, then
`POST /v1/evals/runs` with `agentVersion = 0` and `scope = "quick"`; "Save as new version" calls
`POST /v1/agents/{agent_id}/versions/draft/publish`; "Discard" calls `DELETE /v1/agents/{agent_id}/versions/draft`.**
Why: D's `playground$` duplicated two existing operations.
Source: D §2.2, D §3.9, C §2.1.

**D-231 — All copy lives in i18n message files with EN and FR for every key; no literal word in a template.**
Why: `check_templates.py`.
Source: D §0, D §6.

**D-232 — New icons added to `UI_ICONS`: `lucideFlaskConical`, `lucideClipboardCheck`, `lucideGitCompare`,
`lucideScale`, `lucideActivity`, `lucideBellRing`, `lucideSplit`, `lucideWand`.**
Why: icons come only from `UI_ICONS`; the wand entry needs one.
Source: D §4, F §6.

**D-233 — Live progress ETA = `(total − done) × mean seconds per finished trial / (shards running ×
trial_concurrency)` computed client-side in `model/run-eta.ts`; `null` until 3 trials are done.**
Why: a pure function with a fixed rule.
Source: D §3.3.

---

## L. Mock conventions (Part K)

**D-240 — The mock is frontend-only and lives inside the real Angular app; only the data source is fake.**
Why: K0.
Source: K0.

**D-241 — Every mock file and every mock touchpoint carries the comment
`// MOCK(eval-studio): <what is faked>. Remove when <real backend piece> is live — plan Part K, task K-<n>.`**
Why: removal is a grep.
Source: K0.

**D-242 — The real-code touchpoints are: (1) `apps/copilot/src/app/app.config.ts` (interceptor and
`provideEvalsMock()` under `environment.evalsMock`), (2) `apps/copilot/src/environments/environment.ts`
(`evalsMock: true`), (3) `tsconfig.base.json` (path alias of the mock lib), (4) the banner widget file
`libs/copilot/ui/widgets/src/lib/eval-demo-banner/eval-demo-banner.ts` and its export line in
`libs/copilot/ui/widgets/src/index.ts`, (5) one `<ak-eval-demo-banner />` line in each eval page template, preceded by
the HTML comment `<!-- MOCK(eval-studio): demo banner. Remove when the evals backend is live — plan Part K, task K-2. -->`;
the permanent seams `EVAL_PROGRESS_SOURCE` and `EVALS_DEMO` (an `InjectionToken<boolean>` defaulting to `false`,
in `libs/copilot/core/core/src/lib/evals/evals-demo.ts`) carry no marker, and `provideEvalsMock()` provides both
mock values; `mock-markers.spec.ts` asserts that the sorted list of files outside
`libs/copilot/core/data-evals-mock` containing `MOCK(eval-studio)` equals its constant `EXPECTED_MARKED_FILES`.**
Why: K2's touchpoints made concrete; the banner must appear on pages of two feature libs, so it is a widget behind a
permanent token, and an exact file list cannot hide a stray mock.
Source: K1, K2.

**D-243 — `environment.ts` sets `evalsMock: true`; `environment.prod.ts` has no `evalsMock` key.**
Why: the mock can never ship.
Source: K1.

**D-244 — Mock state is serialised in `localStorage` under `evalsMock.v1`, with a "Reset demo data" button calling
`reset()`.**
Why: K2.
Source: K2.

**D-245 — The interceptor answers with a delay of `150 + Math.floor(rng() * 451)` ms (150–600 ms) from a seeded RNG
(seed 0); `?mockFail=1` on any URL returns HTTP 500 with body `{"detail": "mock failure", "code": "evals.mock_failure"}`;
unknown paths are forwarded to the real backend.**
Why: K2 jitter and failure states; peeling the mock endpoint by endpoint.
Source: K2, K6.

**D-246 — A mock run walks `queued → preparing → running → finalizing → <settled>` and advances one trial every
250 ms; it supports cancel, budget cut and a retried-batch scenario.**
Why: K2 (`mock-runner.ts`), aligned with D-137.
Source: K2.

**D-247 — `mock-stats.ts` uses the real formulas of Part B (Wilson, exact McNemar, paired bootstrap with seed 0).**
Why: the reviewed verdicts behave like the real ones.
Source: K2.

**D-248 — The three demo agents have the fixed ids `demo-invoice-extractor`, `demo-stats-charts` and
`demo-contract-drafter` and the names "Invoice Extractor", "Stats Charts", "Contract Drafter".**
Why: fixtures and walkthroughs refer to them by id.
Source: K3.

**D-249 — The demo banner reads EN "Demo data — nothing here is real" and FR "Données de démonstration — rien
n'est réel ici".**
Why: K1.
Source: K1.

**D-250 — Every mock fixture is typed against the real `Eval*` interfaces and moves, when the mock is removed, to
`tests/evals/contract/` and the facade specs.**
Why: K3 fixture rules, K6.
Source: K3, K6.

---

## M. Developer mode (LATER)

**D-260 — LATER items (not built): `RunTarget(kind="repo_agent")` resolver, pytest plugin `pytest11` entry, CLI
`--gate=paired`, repo agents in the UI, YAML editing of datasets and graders, CI history import, CI eval job E-13.**
Why: A5.13.
Source: A5.13, C §9 L-01..L-05, D §7 tasks 24–26, E8.

**D-261 — Until LATER, `EvalRunBody` has no `target` field and the server always resolves a user agent; the stored
`eval_runs.target` JSON is `{"kind": "user_agent", "agent_id": …, "version": …}`.**
Why: the column exists so developer mode only adds a resolver.
Source: A5.13, C §2.3 (`RunTarget`).

**D-262 — The existing CLI (`eval`, `eval-sub-agents`, `eval-retrieval`) keeps every flag and output; P1 adds only
`--trials`, `--concurrency` (default 1), `--stats` and `eval-import`, and `adk-toolkit eval bundle` in P2.**
Why: backward compatibility.
Source: C §7, E7.

---

## N. Every numeric default

Config keys live under `evals:` in the agent config (`EvalsConfig`, `package/evals/config/config.py`, composed into
`AgentConfig` as `evals: EvalsConfig = Field(default_factory=EvalsConfig)`), and under `evals.wand:` for the wand
(`EvalsWandConfig`). "Constant" means a module constant, not configurable.

| Name | Value | Where | Rule |
|---|---|---|---|
| `evals.enabled` | `false` | config | D-007 |
| `evals.review_enabled` | `true` | config | D-008 |
| `evals.monitors_enabled` | `false` | config | D-009 |
| `evals.running` | `true` | config | D-142 |
| `evals.sandbox` | `false` (`true` in `sandbox.yaml`) | config | D-161 |
| `evals.auto_insights` | `true` | config | D-150 |
| `evals.shard_size` | `20` trials | config | D-130 |
| `evals.shard_concurrency` | `2` per pod | config | D-131 |
| `evals.trial_concurrency` | `4` per shard | config | D-134 |
| `evals.model_parallel` | `4` per pod | config | D-181 |
| `evals.model_rpm` | `60` per pod per model | config | D-181 |
| `evals.allow_failover` | `false` | config | D-182 |
| `evals.trial_timeout_s` | `300.0` | config | D-153 |
| `evals.default_budget_usd` | `5.0` | config | D-139 |
| `evals.budget_warning_share` | `0.8` | config | D-139 |
| `evals.daily_budget_usd_per_user` | `50.0` | config | D-140 |
| `evals.monthly_budget_usd` | `1000.0` | config | D-140 |
| `evals.max_tokens_per_run` | `2000000` | config | D-141 |
| `evals.token_prices` | `{}` (model → `[usd_per_1k_in, usd_per_1k_out]`) | config | D-141 |
| `evals.max_trials_per_run` | `2000` | config | D-145 |
| `evals.max_cases_per_dataset` | `5000` | config | D-081 |
| `evals.max_concurrent_runs_per_user` | `2` | config | D-143 |
| `evals.import_max_rows` | `500` | config | D-081 |
| `evals.quick_size` | `50` (default of a new dataset's `quick_size`) | config | D-076 |
| `evals.quick_trials` | `1` | config | D-144 |
| `evals.full_trials` | `3` | config | D-144 |
| `evals.judge_model` | `""` | config | D-107 |
| `evals.judge_trials` | `3` | config | D-061 |
| `evals.judge_temperature` | `0.7` | config | D-061 |
| `evals.bundle_max_chars` | `20000` | config | D-194 |
| `evals.digest_max_tokens` | `1500` | config | D-195 |
| `evals.retention_days` | `90` | config | D-198 |
| `evals.dead_letter_days` | `30` | config | D-198 |
| `evals.progress_interval_ms` | `500` | config | D-149 |
| `evals.fixture_max_bytes` | `52428800` (50 MiB) | config | D-089 |
| `evals.json_fixture_max_bytes` | `5242880` (5 MiB) | config | D-089 |
| `evals.artifact_copy_max_bytes` | `5242880` (5 MiB) | config | D-199 |
| `evals.max_fixtures_per_dataset` | `200` | config | D-089 |
| `evals.wand.model` | `""` | config | D-107 |
| `evals.wand.session_budget_usd` | `10.0` | config | D-209 |
| `evals.wand.diagnose_budget_usd` | `2.0` | config | D-209 |
| `evals.wand.candidate_budget_usd` | `1.0` | config | D-209 |
| `evals.wand.look_budget` | `10` | config | D-202 |
| `evals.wand.candidates` | `3` (max `5`) | config | D-208 |
| `evals.wand.max_rounds` | `2` | config | D-208 |
| `evals.wand.minibatch_failing` | `6` | config | D-208 |
| `evals.wand.minibatch_passing` | `3` | config | D-208 |
| `evals.wand.max_diff_share` | `0.15` | config | D-208 |
| `evals.wand.max_proposals` | `3` | config | D-208 |
| `evals.wand.spot_check` | `10` trials | config | D-207 |
| `evals.wand.length_growth_flag` | `0.30` | config | D-206 |
| `evals.wand.min_align_labels` | `20` | config | D-109 |
| prepare registration | `max_attempts=3, timeout_s=300, concurrency=2` | constant | D-131 |
| shard registration | `max_attempts=3, retry_delay_s=30, lease_s=300, timeout_s=1800` | constant | D-131 |
| finalize registration | `max_attempts=3, timeout_s=900, concurrency=1` | constant | D-131 |
| other evals jobs | `max_attempts=2, timeout_s=1800, concurrency=1` | constant | D-131 |
| outbox priority | `-10` | constant | D-131 |
| paused re-queue delay | `60` s | constant | D-142 |
| quick sample size | `min(50, n_active)` | dataset `quick_size` | D-076 |
| quick k / full k | `1` / `3` (range 1..20) | D-144 | D-144 |
| role split | train 50% / dev 20% / holdout 30% | constant | D-075 |
| case-hash role buckets | `0–4` train, `5–6` dev, `7–9` holdout | constant | D-075 |
| bulk size for stratified roles | `≥ 10` cases | constant | D-075 |
| α (primary and Holm) | `0.05` | constant | D-048 |
| BH q | `0.10` | constant | D-049 |
| main CI | `95%` | constant | D-043 |
| TOST CI | `90%` | constant | D-043 |
| Wilson z | `1.96` | constant | D-051 |
| bootstrap resamples B | `2000` | constant | D-047 |
| permutation resamples R | `10000` | constant | D-064 |
| random seed | `0` (run `seed` default) | constant | D-064 |
| margin m (0..1 metrics) | `0.02` | constant | D-050 |
| margin m (1–5 judge, normalised) | `0.025` (= 0.1 raw) | constant | D-050 |
| power / α for MDE | `0.8` / `0.05` two-sided | constant | D-057 |
| default discordance p_d | `0.20` | constant | D-057 |
| missing share for `incomplete` | `> 0.05` | constant | D-053 |
| κ calibrated | `≥ 0.6` | constant | D-054 |
| κ use with care | `0.4 ≤ κ < 0.6` | constant | D-054 |
| min labels for κ | `10` | constant | D-109 |
| held-out labels for rubric re-measure | 30% (hash bucket `≥ 7`) | constant | D-109 |
| judge pass threshold | `0.5` normalised | constant | D-061 |
| legacy `min_response_score` | `0.7` | existing `EvalCase` | C §2.5 |
| judge trace text cap | `6000` chars | constant | C §2.5 |
| judge length-bias flag | `|r| > 0.3` | constant | B §1h |
| run banner too-early n | `< 30` cases | constant | D-041 |
| run banner too-early CI width | `> 0.20` | constant | D-041 |
| dataset `pass_bar` | `0.8` | dataset default | D-041 |
| IoU threshold | `0.5` | expectation default | D-111 |
| ANLS threshold τ | `0.5` | expectation default | D-111 |
| numeric expectation `rel_tol` | `0.005` | expectation default | B §2.3 |
| chart expectation `rel_tol` | `0.001` | expectation default | B §2.7 |
| diagram label fuzzy match | `0.9` | expectation default | B §2.8 |
| section title fuzzy match | `0.85` | constant | C §2.5 |
| quote fuzzy match (≥ 20 chars) | `0.85` | constant | J Flow A |
| near-duplicate cosine | `> 0.95` | constant | B §1l |
| insight minimum cluster size | `3` (smaller → "other") | constant | B §1n |
| k-means k | `max(2, round(sqrt(n / 2)))`, 20 iterations, k-means++ | constant | C §2.6 |
| insights auto-trigger | `≥ 3` failed trials | constant | D-150 |
| bundle field cap | `20000` chars | `evals.bundle_max_chars` | D-194 |
| digest size | `≤ 1500` tokens (4 chars per token) | `evals.digest_max_tokens` | D-195 |
| trial list `response` cap | `500` chars | constant | 03 §2.8 |
| inline artifact text cap | `200000` chars | constant | D-199 |
| progress throttle | `500` ms | `evals.progress_interval_ms` | D-149 |
| page size asked by the front | `50` (max `100` shown) | constant | D-228 |
| review item reservation | `600` s | constant | 03 §2.14 |
| monitor `interval_hours` | `24` (1..720) | monitor default | D-152 |
| monitor `alert_drop` | `0.05` | monitor default | D-152 |
| look budget | `10` per holdout generation | `evals.wand.look_budget` | D-202 |
| holdout interval rounding | whole percentage points | constant | D-203 |
| calibration run size | `10` cases, k = 1 | constant | D-151 |
| max cases per `POST …/cases` | `500` | constant | D-081 |
| max sessions per from-sessions call | `50` | constant | 03 §2.4 |
| max wand confirms per session | `2` | constant | D-205 |
| mock latency | `150–600` ms | constant | D-245 |
| mock trial step | `250` ms | constant | D-246 |
| chart height / sparkline height | `240` / `48` px | constant | D-225 |
| ETA warm-up | `3` trials done | constant | D-233 |

## O. Decisions fixed while writing the task files (binding, same weight as A–N)

These rules settle gaps found while 01–10 were being written. Each one is binding.

| Id | Rule | Why | Source |
|---|---|---|---|
| D-300 | Bootstrap intervals use BCa when the resample unit (clusters, else cases) count is ≥ 50, otherwise the percentile method. | BCa corrects bias and skew once enough units exist; percentile is more stable on small samples. | 02 §4 |
| D-301 | Significance thresholds: the primary metric and Holm-corrected gating metrics use p_adjusted < 0.05. The informational per-tag/per-section list uses Benjamini–Hochberg with q = 0.10. The D-043 wording "p_adjusted < 0.05" applies to primary/Holm metrics only. | Settles the conflict between D-043 and D-049. | 02 §9 |
| D-302 | When k > 1, a case counts as *passing* for discordance counting (McNemar tables, flipped-case lists) when strictly more than half of its trials pass. | Gives one deterministic binary label per case. | 02 §5 |
| D-303 | The contract fact extractor uses the exact regular expressions in 02 §8 (contract) for amounts, dates, rates and identifiers. No other extractor is used. | Deterministic, testable L2 check. | 02 §8 |
| D-304 | Cost estimate with no prior run: 8,000 prompt tokens, 1,000 completion tokens, 4 model calls and 30 s per trial. | The pre-flight budget check needs a defined value. | 05 BE-022 |
| D-305 | Uploading a fixture whose name already exists in the dataset replaces the old fixture and writes a new dataset version. | No error code exists for duplicates; replacing is the expected behaviour. | 05 BE-030 |
| D-306 | Fixture not found returns HTTP 404 (`evals.fixture_not_found`). 03 §6 wins over 03 §3.1. | Consistent with every other not-found key. | 05 BE-030 |
| D-307 | Creating a case with status `archived` is refused with 422 `evals.case_not_active`. | Archived is only reachable by archiving. | 05 |
| D-308 | Services that need two writes in one transaction call one atomic store method (`create_with_version`, `update_with_version`, `add_run(…, then=…)`, `set_roles`). Services never open transactions themselves. | The repo's `@transactional` needs a `db` attribute that services do not have. | 05 |
| D-309 | `figure` and `coerce_figures` are imported from the `visuals` package root (re-exported there). | `check_layout` allows cross-ability imports only through the package root. | 05 |
| D-310 | Sandbox code lives in `evals/services/sandbox/` (not `evals/sandbox/`). Shared job constants live in `evals/models/jobs.py`. `RunSettlement` is defined in `evals/models/run.py`, and `models/pipeline.py` imports it from there. | `check_layout` allows only the nine standard folders at an ability root. | 08 §4, 05 |
| D-311 | New config keys with today's behaviour as defaults: `outbox.event_types.include` = `[]`, `outbox.event_types.exclude` = `[]`, `outbox.drain_s` = 0, `server.ready_checks` = `["db"]`, `evals.model_rpm` = 60. | Needed by the dedicated worker (OPS-017) and the eval throttle. | 08, 03 |
| D-312 | Tool effects: editing the session's own documents, charts and artifacts is `none`; only state shared beyond the session is `write`. The sandbox gate is the `TOOL_GATE` context variable that wraps the tool callable inside ADK's `FunctionTool`. MCP actions are gated before ADK confirmation, so they become intents without a confirmation pause. | Chart and contract evals must still produce their outputs; approved confirmations must still become intents. | 08 SBX-001/004 |
| D-313 | Chart golden capture has no endpoint of its own. It is a playground run (D-230) followed by `PATCH …/cases/{case_id}` with the corrected chart expectation. A case awaiting its reference carries the tag `needs-reference`. | Reuses existing routes. | 05 §5, 09 F2 |
| D-314 | The Apply spot-check on holdout answers uses *unseal*, which costs one holdout look. | Holdout per-case answers are sealed (403) otherwise. | 09 F3 |
| D-315 | The Contract Drafter demo's holdout verdict is "Not worse (within tolerance)", not "Better". Three holdout cases can never reach p < 0.05. Apply is allowed on non_inferior (D-207). | Follows the real formulas. | 09 §1 |
| D-316 | Demo numbers: 07 fixtures are authoritative, and 09 §1.3 was corrected to match them (R-I3 upper 85%, R-S3 lower ≈72%, R-S3 p = 0.505). | Values computed with the real formulas. | 07 §F.12 |
| D-317 | Box overlay shows expected and predicted boxes one set at a time with a toggle ("Expected" / "Agent"), because `mca-aiw-pdf-view` draws highlights in a single style. Mock pixel convention: 1 px = 1 pt (72 dpi). | Reuses the existing viewer unchanged. | 06, 07 |
| D-318 | The demo banner's reset action injects the mock's `MockState` optionally from the widget. No extra token is added (only `EVAL_PROGRESS_SOURCE` and `EVALS_DEMO` are permanent seams). | Keeps exactly two permanent seams. | 07 |
| D-319 | Dataset page `tab` values are `cases`, `files`, `versions`, `import`, `candidates`, `lineage`. | Includes the Files tab required by the flows. | 06, 09 |
| D-320 | A contract checklist stores the literal ERP values in each case's expectation (no placeholder syntax). | 03 defines no placeholder for fixture references. | 07 |
| D-321 | Compare metric names include `tag:<tag>`, `usd_per_case` and `seconds_per_case`; plain-language sentences use the `evals.plain.*` message keys; comparing runs that have not settled returns 409 `evals.run_not_settled`. | Items left open by 02 §13. | 02 §13 |
| D-322 | Wire fields for judge calibration: `JudgeAlignment` carries `krippendorffAlpha`, `ece` and `lengthBiasR` (all `number \| null`). | Items left open by 02 §13. | 02 §13 |
| D-323 | IoU wording: IoU ≥ 0.5 → "matches"; 0.1 ≤ IoU < 0.5 → "near"; IoU < 0.1 → "wrong place". | Plain-language box result. | 09 F1 |
| D-324 | Makefile gains `tool-effects` (runs `scripts/check_tool_effects.py`, included in `check`) and `front-copilot-eval-flows` (runs `scripts/copilot_eval_flows.py` against the mock). | Gates required by 08 and 10. | 09, 10 |

**Note for implementers:** where a task file and this section disagree, this section wins. Items D-321 and D-322 add fields and keys that 03 does not list yet: add them in the same tasks that implement 03's models (BE-003 / FE-001) and its message files.
