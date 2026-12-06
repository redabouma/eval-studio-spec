# 10 — Test plan

Every test file and test case of Eval Studio, what each asserts, and the commands that run them. Rules `D-nnn` are in
`00-decisions.md`; wire names, endpoint rows (`#36`) and error keys are in `03-data-contract.md`; tables and the
migration in `04-db-schema.md`; formulas and worked examples in `02-science.md`; walkthroughs `F1…F11` in
`09-user-flows.md`. Task ids of the task files are not repeated here: each test names the **module** it covers, and
the task of 05/06/07/08 that creates that module also creates its tests.

Contents:

- §0 Conventions (paths, names, fakes, vectors)
- §1 Backend unit tests, module by module
- §2 Integration tests (outbox, cancellation, budget, sandbox hermeticity, migration, erasure, model pairs, traffic)
- §3 API route tests
- §4 Frontend Jest specs
- §5 Storybook stories
- §6 Smoke script additions (`scripts/copilot_smoke.py`)
- §7 End-to-end walkthrough automation (09 flows against the mock)
- §8 CI gates and exact commands
- §9 Definition of done per phase

---

## 0. Conventions

### 0.1 Paths and names

- Backend tests live under `tests/` mirroring `src/adk_agentic_toolkit/` (`check_layout._check_tests` requires the
  folders): the test of `src/adk_agentic_toolkit/evals/helpers/stats.py` is `tests/evals/helpers/test_stats.py`.
  When `05-backend-tasks.md` places a module at another path than the one written here, the test file follows the
  module (`tests/<same folders>/test_<module>.py`) and keeps the test names of this file.
- Test functions are named `test_<what>_<expected>` exactly as listed; parametrised cases list their ids.
- Every test file ≤ 400 lines and every function ≤ 60 lines (the size gate also reads `tests/`); split a file into
  `test_<module>_<part>.py` when it would pass 400 lines.
- Frontend specs sit next to the file they test (`metric-bars.ts` → `metric-bars.spec.ts`).

### 0.2 Fakes (written once, reused)

| Fake | File | Behaviour |
|---|---|---|
| `FakeCompleter` | `tests/evals/fakes/completer.py` | returns queued JSON answers in order; records every prompt; can raise `ProviderUnavailable` on demand (judge outage) |
| `FakeAgent` | `tests/evals/fakes/agent.py` | an `EvaluableAgent` whose turns are scripted per `(case_id, trial_index)`: text, tool calls (with args and results), intents, artifacts, cost, seconds; can sleep (timeout), raise (`model_error`, `tool_error`) |
| `MemoryEvalStore`, `MemoryTrialStore` | `tests/evals/fakes/stores.py` | dict-backed stores implementing the ports, with atomic counters guarded by a lock |
| `FakeOutbox` | `tests/evals/fakes/outbox.py` | records `publish` calls (event type, payload, aggregate id, idempotency key, priority, `deliver_at`); `cancel_aggregate` sets a token |
| `FakeBus` | `tests/evals/fakes/bus.py` | records published app events (`event_type`, `data`) |
| `RecordingTool` | `tests/evals/fakes/tools.py` | a `@tool` with a chosen `effects` whose body appends to a module-level list (proves "the body never ran") |
| `fixtures/` | `tests/evals/contract/` | the mock's typed fixtures moved here (D-250), as JSON: datasets, cases, runs, trials, compare responses of `09` §1 |

Every random function in a test is called with `seed=0` (D-064). SQLite stores use a `tmp_path` file database.

### 0.3 Test vectors

Numeric vectors below were computed from the formulas fixed in `00-decisions.md` (D-043 … D-064, D-031, D-032). The
corresponding derivations and worked examples are in `02-science.md` (sections on intervals, paired tests,
multiple comparisons, minimum detectable effect, agreement and the per-output-type graders); when `02-science.md`
prints a worked example for the same function, the test asserts that example too (one extra parametrised id named
`science_<section>`). Floating values are compared with `pytest.approx(x, abs=1e-4)` unless stated.

---

## 1. Backend unit tests

### 1.1 Configuration — `tests/evals/config/test_config.py`

| Test | Asserts |
|---|---|
| `test_defaults_match_decisions_table` | every key of `00` §N has its default on `EvalsConfig()` / `EvalsWandConfig()` (parametrised over the 52 config rows) |
| `test_agent_config_composes_evals` | `AgentConfig().evals` is an `EvalsConfig`; `AgentConfig(evals={"shard_size": 5}).evals.shard_size == 5` |
| `test_sandbox_yaml_loads_exactly` | `package/evals/sandbox/sandbox.yaml` parses to the 13 keys of D-161 with `db_url is None`, `mcp_servers == []`, `evals.sandbox is True`, `telemetry.project_suffix == "-evals"` |
| `test_wand_model_falls_back_to_judge_model` | D-107 chain: `wand.model` "" and `judge_model` "x/y" → "x/y"; both "" → `config.model_for("judge")` |

### 1.2 Models — `tests/evals/models/`

| File · test | Asserts |
|---|---|
| `test_vocab.py::test_every_alias_listed_in_all` | `vocab.__all__` equals the sorted list of every `Literal` alias in the module |
| `test_vocab.py::test_verdict_and_status_vocabularies` | `get_args(EvalVerdictOutcome)`, `EvalRunStatus`, `EvalCaseSource`, `EvalTrialFlag` equal D-040, D-137, D-070, `03` §1.1 in order |
| `test_wire.py::test_camel_case_dump` (ids per module) | for one instance of every class of `03` §2, `model_dump(by_alias=True)` keys are camelCase and `model_validate` accepts both cases |
| `test_wire.py::test_digit_names_alias` | `ci90_low → ci90Low`, `pass_pow_3 → passPow3`, `latency_p50 → latencyP50`, `x0 → x0` (`03` §9 V-5) |
| `test_wire.py::test_expectation_union_discriminates` | each of the 18 `kind` values parses into its class; an unknown kind fails validation |
| `test_wire.py::test_no_field_name_warnings` | importing `EvalProgressEvent`, `EvalChangedEvent`, `EvalTraceBundle` under `-W error` raises nothing (V-12) |
| `test_wire.py::test_run_body_bounds` | `trials` 0 and 21 rejected, 1 and 20 accepted (D-144); `EvalRunBody` has no `target` field (D-261) |
| `test_wire.py::test_computed_fields` | the 15 rules of `03` §4 on hand-built instances (e.g. `EvalCaseInfo.headline` false for `synth` without `reviewed_by`, true with it) |
| `test_public_surface.py::test_old_names_still_exported` | `set(evals.__all__) >= OLD_NAMES` (the 43 names exported before the move) |
| `tests/evals/models/db/test_tables.py::test_tables_registered` | `evals.TABLES` holds the 19 tables of `04` §1 in that order; `eval_trials` carries `OUTLIVES_SESSION` |

### 1.3 Helpers (pure, numpy only)

#### `tests/evals/helpers/test_stats.py` (module `helpers/stats.py`)

| Test | Vector → expected |
|---|---|
| `test_wilson_vectors` | `(5,10)` → low 0.2366, high 0.7634, value 0.5; `(10,24)` → 0.2447, 0.6117; `(18,24)` → 0.5510, 0.8800; `(0,10)` → 0.0, 0.2775; `(10,10)` → 0.7225, 1.0 (z = 1.96) |
| `test_wilson_empty` | `wilson(0, 0) == (low=0, high=1, value=0)` (D-052) |
| `test_pass_at_k_vectors` | `pass_at_k(10,3,1) == 0.3`; `(10,0,3) == 0`; `(3,2,3) == 1.0`; `(5,2,2) == 0.7` |
| `test_pass_at_k_k_over_n_raises` | `pass_at_k(2,1,3)` raises `ValueError` (D-052) |
| `test_pass_pow_k_vectors` | `pass_pow_k(10,10,3) == 1`; `(3,2,3) == 0`; `(5,3,2) == 0.3` |
| `test_normal_quantile_acklam` | `_z(0.975) == approx(1.959964, abs=1e-6)`; `_z(0.8) == approx(0.841621, abs=1e-6)`; `_z(0.5) == 0` |
| `test_bootstrap_seeded_deterministic` | two calls with `seed=0` return identical intervals; `seed=1` may differ |
| `test_cluster_bootstrap_wider_than_iid` | 20 clusters of 5 identical values each: the cluster CI width > the iid CI width |
| `test_bootstrap_all_zero_differences` | `d = [0]*12` → 95% and 90% intervals are `[0, 0]` (the R-S2 fixture, `09` §1.3) |
| `test_bootstrap_two_positive_of_twelve` | `d = [0]*10 + [1/3, 1/3]`, B = 2000: 95% low 0.0, high ≈ 0.139; 90% high ≈ 0.111 (abs 0.03) |
| `test_design_effect_and_effective_n` | 4 clusters of 3 identical cases → design effect 3.0, effective n 4 |
| `test_mde_connor_vectors` | `mde(n=50, p_d=0.20) == approx(0.1730, abs=1e-3)`; `mde(20, 0.30) ≈ 0.3233`; `mde(24, 8/24) ≈ 0.3142`; monotone decreasing in n |
| `test_n_needed_connor_vectors` | `n_needed(p_d=0.2, m=0.02) == 3923`; `(0.2, 0.05) == 626`; `(0.3, 0.02) == 5885` (D-058, rounded up) |
| `test_mde_default_discordance` | with fewer than two previous runs the estimate uses `p_d = 0.20` (D-057) |

#### `tests/evals/helpers/test_stats_tests.py` (module `helpers/stats_tests.py`)

| Test | Vector → expected |
|---|---|
| `test_mcnemar_exact_vectors` | `(b,c)`: `(0,0)` → 1.0; `(0,10)` → 0.001953125; `(0,8)` → 0.0078125; `(1,9)` → 0.021484375; `(2,0)` → 0.5; `(3,0)` → 0.25 |
| `test_sign_flip_exact_small` | `d = [0]*10 + [1/3, 1/3]` → p = 0.5; `d = [1, 0, 0]` → p = 1.0 |
| `test_sign_flip_symmetric` | `p(d) == p(-d)` for a seeded random vector |
| `test_permutation_r_10000_seeded` | a continuous paired vector: the p-value is reproducible with `seed=0`, R = 10000 |
| `test_log_ratio_permutation_cost` | costs B = 2 × A on every case → p < 0.01 and the estimate `log(2)` |
| `test_holm_textbook` | `[0.01, 0.04, 0.03, 0.005]` → `[0.03, 0.06, 0.06, 0.02]` |
| `test_bh_textbook` | `[0.01, 0.04, 0.03, 0.005]` → `[0.02, 0.04, 0.04, 0.02]` |
| `test_test_choice_per_metric` | D-046 table: binary k=1 → `mcnemar_exact`; binary k=3 → `sign_flip_permutation`; bounded → `paired_permutation`; cost → `log_ratio_permutation`; zero tolerance → `zero_tolerance` with `p_value is None` |
| `test_interval_method_choice` | D-051: binary k=1, singleton clusters → `wilson`; any shared cluster → `cluster_bootstrap`; continuous singleton clusters → `bootstrap` |

#### `tests/evals/helpers/test_verdict.py` (the D-043 … D-045 decision list)

Parametrised over synthetic `(ci95, ci90, p_adjusted, zero_tolerance_new_failures, m, scope)` inputs:

| Id | Input | Expected outcome |
|---|---|---|
| `zero_tolerance_wins` | ci95 [+0.1, +0.3], p 0.001, 1 new zero-tolerance failure | `regressed` |
| `significant_drop` | ci95 [−0.3, −0.05], p 0.01 | `regressed` |
| `drop_not_significant` | ci95 [−0.3, −0.05], p 0.06, ci90 [−0.28, −0.07] | `inconclusive` |
| `improved` | ci95 [+0.17, +0.54], p 0.0078 | `improved` (R-I2) |
| `no_change` | ci95 [0, 0], ci90 [0, 0], p 1.0, m 0.02 | `no_change` (R-S2) |
| `non_inferior` | ci95 [0, +0.139], ci90 [0, +0.111], p 0.5 | `non_inferior` (R-S3) |
| `inconclusive_wide` | ci90 [−0.05, +0.10] | `inconclusive` |
| `quick_caps_improved` | as `improved` with scope quick | `inconclusive` + warning `quick_check` (D-045, R-I3) |
| `quick_keeps_regressed` | as `significant_drop` with scope quick | `regressed` |
| `possible_regression_flag` | outcome `inconclusive`, ci90.low −0.05, estimate −0.01, m 0.02 | flag true; outcome unchanged (D-044) |
| `margin_judge_scale` | judge 1–5 metric with no override | m = 0.025 (D-050) |

#### Other helpers

| File · test | Asserts |
|---|---|
| `test_fingerprint.py::test_canonical_json` | `{"b":1,"a":[1.5,"é"]}` → `{"a":[1.5,"é"],"b":1}`, sha256 `b3aa7c2c75e6eda68896ca65edd78b023f766c052f625885b86d88bfa1f1a585` (D-032) |
| `test_fingerprint.py::test_nan_refused` | `float("nan")` in a value raises `ValueError` (`allow_nan=False`) |
| `test_fingerprint.py::test_run_fingerprint_parts` | changing any one of the 8 parts of D-148 changes the fingerprint; reordering `tags` or `judge_refs` does not |
| `test_ids.py::test_trial_id_vector` | run `"0"*32`, case `"1"*32`, trial 0 → `58ed12c7e77e3ed4bf1806e1d0a46f8c` (D-031) |
| `test_ids.py::test_score_id_vector` | that trial and grader `extraction` → `29192afb29845346c449421421741f76` |
| `test_ids.py::test_session_id` | → `eval-00000000-11111111-0` (D-034) |
| `test_ids.py::test_short_fingerprint` | first 8 characters + `…` (D-033) |
| `test_roles.py::test_stratified_split_counts` | 10 cases of one stratum → 5 train, 2 dev, 3 holdout; 24 cases → 12, 4, 8 (rounding down for train and dev) (D-075) |
| `test_roles.py::test_hash_buckets` | `h("d1","c1") == 8` → `holdout`; buckets 0–4 train, 5–6 dev, 7–9 holdout |
| `test_roles.py::test_generated_always_train` | sources synth, augment, simulate, metamorphic → `train` |
| `test_quick_sample.py::test_target_count` | 24 active, size 20 → 20 quick; 12 active, size 50 → 12 (D-076) |
| `test_quick_sample.py::test_existing_picks_kept` | adding 5 cases keeps every still-active quick case quick |
| `test_quick_sample.py::test_every_stratum_represented` | 3 strata of 10, size 9 → 3 per stratum; same seed → same picks |
| `test_templating.py::test_four_variables` | renders `{{inputs}}`, `{{ outputs }}`, `{{expectations}}`, `{{trace}}` |
| `test_templating.py::test_unknown_variable_refused` | `{{secret}}` raises the error mapped to 422 `evals.judge_template_invalid` with `name="secret"` |
| `test_templating.py::test_no_format_injection` | `{0.__class__}` and `{inputs}` stay literal |
| `test_geometry.py::test_pdf_points_bottom_left` | page 612 × 792 pt, bbox `[72, 700, 200, 720]` → `[0.117647, 0.090909, 0.326797, 0.116162]` |
| `test_geometry.py::test_pixels_top_left` | page 1700 × 2200 px, `[170, 220, 510, 264]` → `[0.1, 0.1, 0.3, 0.12]` |
| `test_geometry.py::test_percent_top_left` | `[10, 10, 30, 12]` → `[0.1, 0.1, 0.3, 0.12]` |
| `test_geometry.py::test_fractions_identity_and_page_base` | fractions unchanged; 0-based `page_index` 0 → `page` 1 |
| `test_geometry.py::test_invalid_box_refused` | `x0 ≥ x1` or a value outside 0..1 after conversion → problem `evals.import_cell_invalid` |
| `test_geometry.py::test_detect_convention_counts_words` | a page with 6 word centres under the PDF-points boxes → detected `pdf_points_bottom_left`, counts per convention `[6, 0, 0, 0]` (F1 step 5) |
| `test_geometry.py::test_detect_tie_order` | equal counts → order of D-085 |
| `test_matching.py::test_iou_vectors` | identical → 1.0; disjoint → 0.0; `[0,0,.5,.5]` vs `[.25,.25,.75,.75]` → 0.142857 |
| `test_matching.py::test_anls_vectors` | `"invoices"` vs `"invoice"` → 0.875; `"abc"` vs `"xyz"` → 0.0 (τ = 0.5); empty vs empty → 1.0 |
| `test_matching.py::test_hungarian_one_to_one` | 3 line items vs 3 predictions in shuffled order → the permutation of minimal cost; 3 vs 2 → one unmatched |
| `test_chart_values.py::test_series_values` | a bar option with `data: [1, {"value": 2}]` and `xAxis.data` → `{"s": {"2019": 1, "2020": 2}}`; mismatched lengths → problem |
| `test_mermaid.py::test_flowchart_nodes_edges` | `TD` and `LR`, edge labels, subgraph; parse error carries a line number; non-flowchart → unsupported (D-105) |
| `test_kappa.py::test_kappa_vectors` | `(a,b,c,d) = (6,1,0,3)` → 0.7826; `(6,1,1,2)` → 0.5238; `(5,2,1,2)` → 0.3478; `(4,1,1,4)` → 0.6 exactly → `calibrated` (D-054) |
| `test_kappa.py::test_bands_and_calibration` | bands per the agreement section of `02-science.md`; calibration ≥ 0.6, [0.4, 0.6), < 0.4 |
| `test_kappa.py::test_heldout_split` | label kept for re-measure iff `int(sha256(trial_id)[:8],16) % 10 ≥ 7` (D-109); vector `58ed12c7…` → bucket 9 → held out |
| `test_digest.py::test_trial_digest_bounded` | a 300-step fixture bundle → digest ≤ 1500 tokens (4 chars per token), deterministic across calls (D-195) |
| `test_redaction.py::test_pii_masked` | an email and an IBAN in tool args and thinking are masked; `audit.sensitive_keys` values replaced; the raw bundle object is not mutated (D-196) |

### 1.4 Graders — `tests/evals/services/graders/`

Every grader file has these four tests per grader id (parametrised): `test_<id>_passes`, `test_<id>_fails_with_reasons`
(non-empty `reasons`), `test_<id>_not_applicable_without_expectation` (no score row, D-102),
`test_<id>_bad_params_rejected` (`Params` `extra="forbid"` → `evals.grader_params_invalid`; skipped for graders
without params). Additional tests:

| File | Extra tests |
|---|---|
| `test_registry.py` | `test_catalog_matches_contract_table` (ids, kind, layer, family, metric type, threshold, phase of `03` §2.7.1); `test_legacy_ids_refused` (`tools` → `evals.grader_unknown`); `test_unbuilt_phase_unavailable` (`evals.grader_unavailable`, D-010); `test_pairwise_and_human_not_attachable` |
| `test_grade_all.py` | `test_l3_skipped_after_l1_failure` (value null, reason "skipped: output not valid", D-100); `test_trial_passed_rule` (D-101: agent error → false; a required grader false → false; a non-required false → true); `test_weighted_score` |
| `test_structured.py` | classification normalise; multi-label F1; `field_match` share; numeric `rel_tol = 0.005` boundary (0.4999% passes, 0.51% fails) |
| `test_text.py` | `text_facts` 0 on a `must_not_contain` hit |
| `test_trajectory.py` | modes `exact`, `in_order`, `subsequence`, `any_order`, `superset` with argument matchers; `intents` grader: expected `erp.create_contract` amount 5000000 matched against a recorded intent, a forbidden intent fails (D-114) |
| `test_behaviour.py` | `ask` from `pauses` with `ask_user` or cards (D-119); refuse via regex then judge (FakeCompleter) |
| `test_safety.py` | an injection string in the response is a hit; metric type `zero_tolerance` (D-110) |
| `test_cost_latency.py` | `max_usd` boundary; all-null limits → passes (the golden-capture placeholder of `09` §1.4) |
| `test_visuals.py` | `chart_valid` reuses `validate_option` (monkeypatched spy called once, D-104); `chart` data F1 with `rel_tol = 0.001`; provenance: value 7.4 absent from cited passages → reason names 2021 (F2 `CH-12`); `calculate`-derived value with cited inputs passes |
| `test_documents.py` | `sections`, `required_facts`, `spreadsheet` row accuracy in `details.rows` (D-094); spreadsheet without openpyxl raises the `ConfigurationError` of D-088 (skipped when installed) |
| `test_citations.py` | citation F1; retrieval recall@k |
| `test_extraction.py` | `test_exact_and_numeric_values` (`"1,284.00"` = `1284`); `test_anls_free_text`; `test_iou_localisation` (0.5 boundary); `test_repeated_fields_hungarian`; `test_hallucinated_field` (ground truth `value = None`, agent returns a value); `test_estimated_box_page_level` (reason "estimated box: graded at page level", D-086); `test_box_from_citation` (agent `{field, value, chunk_id, quote}` → box from `build_citation`, model coordinates ignored, D-112); `test_precision_recall_f1` |
| `test_contracts.py` | `contract_template` clause order; `contract_faithfulness`: amount 5000000 vs ERP 7250000 → fail, an unsupported stated fact → zero-tolerance failure (D-113); `contract_consistency` amount in words = figures; `clause_judge` one rubric per clause |
| `test_judge.py` | `test_three_samples_median_and_majority` (N = 3, temperature 0.7, D-061); `test_one_to_five_normalised` (`(x−1)/4`); `test_threshold_half`; `test_judge_failure_is_grader_error` (`judge_unavailable`, value missing, D-053); `test_pairwise_both_orders` (disagreeing orders → `tie`, `position_bias = true`, D-062) |

### 1.5 Services — `tests/evals/services/`

| File · test | Asserts |
|---|---|
| `test_importers.py::test_csv_bom` | a UTF-8-BOM CSV reads the first header without `﻿` (D-088) |
| `test_importers.py::test_guess_mapping` | headers `Question, Expected answer, Tags, file, x0` → utterance, expected, tags, document, x0 (`03` §3.3 rule 5) |
| `test_importers.py::test_mapping_rules` | two utterance columns → 422 `evals.import_mapping_invalid {problem: "utterance"}`; `expected` on a `chart` dataset → `{problem: "expected"}` |
| `test_importers.py::test_json_extraction_rows` | the F1 JSON (3 documents) → 3 cases, one `extraction` expectation each, boxes normalised with the chosen convention, cluster = document name (D-078) |
| `test_importers.py::test_legacy_yaml_mapping` | each legacy field of `03` §3.3 rule 6 maps; `expected_product` dropped with problem `evals.import_legacy_field_dropped` |
| `test_importers.py::test_limits_and_formats` | 501 rows → 413 `evals.import_too_large`; `.txt` → 415 `evals.import_format_unknown`; empty → 422 `evals.import_empty`; XLSX skipped without openpyxl |
| `test_importers.py::test_initial_status` | rows with an expectation → `active`, without → `candidate` (D-072) |
| `test_suggest.py::test_suggestion_table` | parametrised over the 18 output types of `03` §2.7.2; unbuilt graders `on = false`; `inferred` rule |
| `test_from_feedback.py::test_down_feedback_to_candidates` | `message_feedback` rows with `skill == agent_task_name(agent_id)` and rating down → candidates tagged `["feedback", "down"]` (D-092) |
| `test_cases_service.py::test_activation_needs_expectation` | `evals.case_needs_expectation`; bulk lists refused ids (`03` §3.1 rule 11) |
| `test_cases_service.py::test_generated_activation_sets_reviewer` | `reviewed_by` = caller (D-073) |
| `test_cases_service.py::test_server_keys_refused` | `metadata.evalRun` → 422 `evals.server_key_refused` |
| `test_cases_service.py::test_limits` | 501 cases in one POST → 422 (pydantic); dataset at 5000 → 409 `evals.dataset_full` |
| `test_datasets_service.py::test_versions_and_tags` | import commit creates version n+1; tagging moves a tag (D-080); empty tag clears |
| `test_datasets_service.py::test_holdout_refresh` | holdout → dev, listed curated cases → holdout, `holdout_generation + 1`, a new version (D-212) |
| `test_start_run.py::test_check_order` | a body violating several rules gets the first error of the order of `03` §3.2 rule 5 (fixtures → variants → empty → size → concurrent → budget → daily → monthly) |
| `test_start_run.py::test_version_resolution` | `agentVersion` null → current; 0 → draft or 404 `user_agents.draft_not_found`; 7 missing → 404 `user_agents.version_not_found` (D-146); 0 forces purpose `playground` (D-151) |
| `test_start_run.py::test_new_dataset_version_when_cases_changed` | D-079 (b) |
| `test_start_run.py::test_calibrate_body` | `calibrate = true` → quick, k = 1, the first 10 quick cases in position order |
| `test_start_run.py::test_publishes_prepare_in_transaction` | one `evals.prepare` publish with `aggregate_id = run_id`, `priority = -10`, `fairness = "eval:<owner>"` inside the insert's session |
| `test_start_run.py::test_fixtures_unsupported_before_p2` | (P1 only) a dataset with a fixture → 422 `evals.fixtures_unsupported` (D-091) |
| `test_prepare.py::test_shard_plan` | 33 keys, shard size 20 → 2 shards of 20 and 13; keys shuffled by `random.Random(seed)` (D-133); `trials_total`, `shards_total` written; run log `run_queued`, `run_prepared` |
| `test_prepare.py::test_template_drift_flag` | D-147 |
| `test_shard.py::test_trials_written_idempotently` | running the same shard twice writes each key once (D-135) |
| `test_shard.py::test_semaphore_cap` | in-flight count never exceeds `trial_concurrency` (4) |
| `test_shard.py::test_skips_on_cancel_and_budget` | status `cancelling` or spend > budget → remaining trials not started (D-134) |
| `test_shard.py::test_last_shard_publishes_finalize` | the shard whose increment reaches `shards_total` publishes `evals.finalize` with `idempotency_key = run_id`; the other does not (D-130) |
| `test_shard.py::test_paused_republishes` | `evals.running = false` → re-publish with `deliver_at = now + 60 s`, no trial (D-142) |
| `test_shard.py::test_progress_throttle` | 20 trials in 1 s → at most 3 `eval_progress` events, the last with final counters (D-149); one `budget_warning` at 80% (D-139) |
| `test_shard.py::test_agent_error_counts_as_failure` | timeout → `agent_error.kind = "timeout"`, `passed = false`, counted in `agentErrorKinds` (D-053, D-153) |
| `test_shard.py::test_repeated_warnings_once_per_shard` | 3 `sandbox_blocked` in one shard → one run-log line (`03` §8 note) |
| `test_finalize.py::test_summary_and_banner` | the R-I1 trials → pass rate 10/24, Wilson [0.2447, 0.6117], banner `too_early`; 40 passing cases of 40 with bar 0.8 → `good` (D-041) |
| `test_finalize.py::test_headline_excludes_unreviewed_generated` | D-060: an unreviewed synth case appears only in `summary.generated` |
| `test_finalize.py::test_incomplete_metric_excluded` | judge missing on 2 of 12 → `missing_share = 0.1667`, status `incomplete`, absent from the verdict (D-053, R-S4) |
| `test_finalize.py::test_cancelled_partial` and `test_budget_exceeded_partial` | statuses and `partial = true` (D-138, D-139) |
| `test_finalize.py::test_insights_trigger` | ≥ 3 failed trials and `auto_insights` → publishes `evals.insights`; never a wand job (D-150) |
| `test_finalize.py::test_settled_event_once` | exactly one `eval_run_settled` app event on the app bus (D-171) |
| `test_compare.py::test_fixture_pairs` | the five fixture pairs of `09` §1.3 (R-I2/R-I1 improved, R-I3/R-I1 inconclusive + `quick_check` + `dataset_differs`, R-S2/R-S1 no_change, R-S3/R-S2 non_inferior, R-C2/R-C1 regressed) give the outcomes, counts and warnings listed there |
| `test_compare.py::test_case_change_labels` | D-042: d > 0 better, < 0 worse, 0 with 2/3 on a side flaky, else same |
| `test_compare.py::test_comparability` | different `dataset_id` → 422 `evals.compare_dataset_mismatch`; same run → `evals.compare_same_run`; different judge version → metric `not_comparable` + `judge_differs` (D-055, D-216); substituted trials excluded + `substituted_excluded` (D-056) |
| `test_compare.py::test_gating_membership` | required graders Holm-adjusted; non-required and tags BH (D-049); an `uncalibrated` judge metric not in Holm (D-054) |
| `test_trial_runner.py::test_metadata_and_keys` | turn metadata carries `agent`, `agentVersion` and server key `evalRun` (D-183); session id per D-034 |
| `test_trial_runner.py::test_tool_args_captured` | tool args and results in the bundle, capped at 20000 chars with `truncated` (D-194) |
| `test_trial_runner.py::test_artifacts_copied` | a 6 MiB artifact not copied, a 1 KiB chart copied and inlined in `artifacts[].text` (D-199) |
| `test_bundle.py::test_schema` | the written bundle validates as `EvalTraceBundle`, key `evals/runs/{run_id}/{trial_id}.json.gz`, gzip |
| `test_bundle.py::test_jsonl_export_order` | manifest first, then trials ordered by `(case_id, trial_index)` (D-197); recomputed pass rate equals the summary |
| `test_run_log.py::test_codes_and_params` | every code of `03` §8 renders EN and FR with exactly its params; free text is never stored |
| `test_events.py::test_payload_shapes` | `eval_progress`, `eval_run_settled`, `eval_alert`, `evals_changed` dumped by alias match `03` §2.11 |
| `test_jobs.py::test_registrations` | the 18 event types of D-029 with the registrations of D-131 |
| `test_jobs.py::test_dead_letter_marks_failed` | a dead-lettered prepare → run `failed`, `run_failed` log line, one settled event |
| `test_align.py::test_kappa_and_versions` | 10 F5 labels → κ 0.7826, `calibrated`, stored on the judge version; 9 labels → 422 `evals.align_too_few_labels` |
| `test_insights.py::test_clusters_min_size` | clusters < 3 go to "other"; k = `max(2, round(sqrt(n/2)))`; new / persisting / fixed vs the baseline's clusters |
| `test_monitor.py::test_alert_rule` | a drop of 0.07 > 0.05 → alert `firing` + `eval_alert`; 0.04 and not regressed → none (D-152) |
| `test_review.py::test_reservation_and_decisions` | `next` reserves for 600 s; a second user gets the next item; deciding someone else's reservation → 409 `evals.item_reserved`; a pick on a single queue → 422 `evals.review_decision_invalid`; a rating becomes an `eval_scores` row `kind = "human"` (D-116) |
| `test_retention.py::test_sweep` | trials, scores, bundles, run events older than 90 days deleted; runs and summaries kept; `evals.*` dead letters older than 30 days purged (D-198) |
| `test_cascades.py::test_agent_deleted` | after `agent_deleted(agent_id)` none of the 15 resource kinds of D-093 remains for that agent, fixture blobs and bundles removed from storage |

### 1.6 Sandbox — `tests/evals/services/sandbox/`

| File · test | Asserts |
|---|---|
| `test_factory.py::test_overlay_applied` | the built Agent's config has `db_url` ephemeral SQLite, rag memory with `dedup.across_sessions = false`, artifacts memory, broker memory, memory/projects/schedules/creation/suggestions disabled, `mcp_servers` replaced, the app's `db_table_prefix` kept (D-161, D-162) |
| `test_factory.py::test_snapshot_copied` | the pinned version and its skills are in the sandbox DB with the same `agent_id` and `owner` (D-170); editing the live agent after `build` does not change the sandbox copy |
| `test_factory.py::test_one_instance_per_shard_strict_per_trial` | D-160 |
| `test_factory.py::test_dispose` | after `dispose` the SQLite file is deleted and the memory index and artifacts are empty; `eval_sandbox_disposed` logged (D-172, D-191) |
| `test_gate.py::test_effects_rules` | parametrised: `none` runs; `read` on a sandbox store runs; `read` external answered from cassette; miss → tool error `fixture_missing` + trial flag; `write` and `external` → intent, `{"status": "accepted (sandbox)"}` or the scripted stub, the `RecordingTool` body never ran (D-164) |
| `test_gate.py::test_unknown_is_external` | `effects="unknown"` behaves as `external` (D-163) |
| `test_gate.py::test_cassette_fallback_opt_in` | nearest response only when `cassette_fallback`; flag `cassette_fallback` set (D-165) |
| `test_gate.py::test_confirmation_released_into_gate` | an approved confirmation still records an intent (D-166) |
| `test_gate.py::test_submit_memo_is_intent` | `submit_memo_for_committee` → intent, no ledger change (S-3) |
| `test_fake_client.py::test_client_answers` | answers from the `client_answers` fixture; without it the normal "no client" error (D-167) |
| `test_replay_mcp.py::test_replays_and_drops` | a server named by a fixture is replaced by the replay server; others dropped; `forward_user_token` gets no token (D-168) |
| `test_providers.py::test_fixture_backed_extension_providers` | `CreditDirectory` / `FactsheetIndicators` replaced through the constructor seam; the real `MemoLedger` untouched (D-169, S-5) |
| `test_capture.py::test_capture_rules` | consent false → 422 `evals.capture_requires_consent`; a write before any read → 422 `evals.capture_tool_not_read` with the tool list; second capture of the same version → 409 `evals.capture_done`; result is a `cassette` fixture with `captured = true` that replays byte-identically (D-174) |

### 1.7 Magic wand — `tests/evals/services/wand/`

| File · test | Asserts |
|---|---|
| `test_context.py::test_holdout_sealed` | `WandContext.cases(role="holdout")` raises `HoldoutSealed`; train traces only; dev aggregates only; every case id put in a prompt is logged (D-201) |
| `test_context.py::test_redaction_before_prompt` | the FakeCompleter prompt contains no email or IBAN (D-196) |
| `test_diagnose.py::test_uncited_claims_dropped` | a claim citing an unknown `span_id` is dropped and counted in `uncitedDropped`; hypotheses labelled likely (D-215) |
| `test_diagnose.py::test_nothing_to_fix` | a run without failures → 422 `evals.wand_nothing_to_fix`; budget cap 2.0 (D-209) |
| `test_explain.py::test_requires_worse` | compare outcome improved → 422 `evals.wand_not_worse`; regressed → hypotheses with ablation proposals; `confirmed` only when the ablation's quick check recovers the flips (D-215) |
| `test_propose.py::test_operator_and_diff_limits` | operators of D-208 only; a diff over 15% of tokens rejected; k default 3, max 5; ≤ 3 proposals; minibatch 6 failing + 3 passing train cases |
| `test_propose.py::test_risk_flags` | each of the five flags of D-206 on a constructed case (length +31% → `longer_answers`; gain only on L3 → `judge_only_gain`; k = 4 → `many_candidates`; diff touching a guardrail name → `touches_safety_rules`; same family prefix → `same_family_judge`) |
| `test_try.py::test_try_creates_draft_and_quick_run` | instruction proposal → agent draft (version 0); skill proposal → skill draft version via `POST /v1/skills/{scope}/{name}/versions`; a `wand_quick` run; status `quick_checked`; impact basis `quick_check` (D-214, D-230) |
| `test_confirm.py::test_coarse_result_and_looks` | returns only the verdict and the 95% interval rounded to whole points (R-W2 → non_inferior, [0, 100]); one `eval_holdout_looks` row; trials of the confirm run → 403 `evals.holdout_sealed` (D-202, D-203) |
| `test_confirm.py::test_look_budget` | the 11th look → 409 `evals.wand_look_budget_exhausted` |
| `test_confirm.py::test_ladder` | a candidate not beating the session's best by more than m → previous verdict repeated, `ladder_held = true` (D-204) |
| `test_confirm.py::test_two_confirms_holm` | 2 confirmed → Holm on both p-values, `correction = "holm"`; a third → 409 `evals.wand_confirm_limit` (D-205) |
| `test_confirm.py::test_same_family_uses_frozen_judge` | D-217 |
| `test_apply.py::test_gates` | not confirmed → 409 `evals.wand_not_confirmed`; new zero-tolerance failure → 409 `evals.wand_safety_gate`; `spotChecked = false` → 422 `evals.wand_spot_check_required`; all good → new version with `parent_version` and `proposal_id` (D-207, D-213) |
| `test_apply.py::test_never_edits_live_agent` | before Apply the live agent row is byte-identical (D-200) |
| `test_unseal.py::test_costs_a_look` | unseal → look with `unseal = true`; trials readable afterwards |
| `test_loop.py::test_stop_rules` | each of the four stop rules of D-210 sets `stopReason` |
| `test_loop.py::test_generated_cases_candidate_train` | Find gaps cases are `candidate`, role `train` (D-211) |

### 1.8 Infrastructure stores — `tests/evals/infra/stores/`

| File · test | Asserts |
|---|---|
| `test_database_eval_store.py::test_insert_or_ignore_trial` | a second insert of the same `uq_eval_trials_key` changes nothing |
| `…::test_done_keys` | returns the finished keys of a run |
| `…::test_atomic_shard_counter` | 2 shards incrementing concurrently (two sessions) → returns `(1, 2)` and `(2, 2)` in some order, never `(1, 2)` twice (D-136) |
| `…::test_events_seq` | run-log `seq` increments atomically |
| `…::test_fixture_name_unique` | `uq_eval_fixtures_name` refuses a duplicate name |
| `…::test_paged_lists` | `limit = 50`, cursor round-trip, `X-Total-Count` (D-228) |
| `tests/user_agents/infra/test_database_user_agent_store.py` (CHANGED) | `put_draft` twice keeps one `version = 0` row; a second v1 refused (`04` §5.4) |

### 1.9 Changes outside `evals`

| File · test | Asserts |
|---|---|
| `tests/user_agents/services/test_versions.py` | create → v1; update with a change → v2; without → stays; restore → n+1 with the old fields; draft does not touch the live row; publish → `current_version + 1` with `parent_version`; discard deletes the draft; delete drops versions |
| `tests/agent_bootstrap/factory/test_agent_tasks_versions.py` | `agentVersion` resolves the snapshot, not the live row; a client-sent `agentVersion` or `evalRun` is refused (`SERVER_KEYS`, D-183) |
| `tests/common/test_metadata.py` | `AGENT_VERSION_KEY == "agentVersion"`, `EVAL_RUN_KEY == "evalRun"`, both in `SERVER_KEYS` |
| `tests/agent_bootstrap/test_eval_turn_flag.py` | with `evalRun`: `load_memory` recall off, the session absent from `/v1/sessions`, memory search and analytics (E-3) |
| `tests/infrastructure/test_traffic_class.py` | `traffic_class` defaults `prod`; the throttle and breaker registry key on `(traffic_class, model)`; 5 eval 429s open only the eval breaker (D-180, E-2) |
| `tests/infrastructure/test_failover_off.py` | `allow_failover = false` → no fallback; true → `model_substituted` and `actual_model` recorded (D-182) |
| `tests/scripts/test_check_tool_effects.py` | a tool without `effects` in a temp package → exit 1 naming it; all annotated → exit 0 (D-163) |
| `tests/scripts/test_check_model_pairs.py` | the D-024 glob reads `models/api/[!_]*.py` and skips `__init__.py` |
| `tests/agent_bootstrap/cli/test_eval_cli.py` (CHANGED) | old flags give identical output; `--trials`, `--concurrency`, `--stats`, `eval-import`; `eval bundle <run_id> --out` writes the JSONL of D-197 (P2) (D-262) |
| `tests/evals/models/test_messages.py` | every key of `03` §6 and §8 exists in `evals/messages.en.yaml` and `.fr.yaml` with the same placeholders; no extra key; the 2 new `user_agents.*` keys in its YAML files |

---

## 2. Integration tests

Integration tests use the real outbox, real SQLite stores (one file DB per test) and a `FakeAgent`/`FakeCompleter`;
they live in `tests/evals/integration/` and are marked `@pytest.mark.integration` (they still run in `make test`).

### 2.1 Outbox shard resume — `test_outbox_resume.py`

`test_killed_shard_reruns_only_itself`: a run of 3 shards (k = 1, 50 cases, shard size 20 → 20, 20, 10). The
FakeAgent raises `SystemExit`-like `WorkerKilled` on the 7th trial of shard 2 the first time only; the outbox lease
(`lease_s` shortened to 1 s in the test) expires and shard 2 is claimed again.
Assertions: `SELECT COUNT(*) FROM eval_trials WHERE run_id = ?` = 50; `SELECT COUNT(DISTINCT case_id || ':' ||
trial_index)` = 50; the FakeAgent saw shards 1 and 3 exactly once per key and the 6 keys finished by shard 2's first
attempt exactly once; `eval_runs.shards_done = shards_total = 3`; exactly one `evals.finalize` event row exists
(idempotency key = run id); the run log contains one `shard_retried` with `attempt = 2`; status `succeeded`.

`test_finalize_idempotent`: delivering `evals.finalize` twice writes one summary and one `eval_run_settled` event.

### 2.2 Cancellation — `test_cancel.py`

| Test | Setup → assertions |
|---|---|
| `test_cancel_before_claim` | start a run with the worker stopped; `POST …/cancel` → status `cancelled` at once; no `eval_trials` row; one settled event; log `cancel_requested`, `run_cancelled` (D-138) |
| `test_cancel_during_shards` | 2 shards running (FakeAgent sleeps 0.2 s per trial); cancel after 5 trials done → within 10 s (wall clock asserted) the status is `cancelled`; trials ≤ 5 + 2 × `trial_concurrency` (in-flight ones finish); no trial `started_at` after the cancel time + 0.5 s; finalize wrote `partial = true`; `outbox` rows of the aggregate are cancelled |
| `test_cancel_from_other_pod` | the cancel flips only the DB status (no token on this pod): the shard sees `cancelling` before its next trial and stops (D-134) |
| `test_cancel_settled_conflict` | cancel on `succeeded` → 409 `evals.run_settled` |

### 2.3 Budget — `test_budget.py`

| Test | Setup → assertions |
|---|---|
| `test_budget_cut_partial` | price table makes each trial cost $0.04, budget $0.50, 33 trials, `trial_concurrency = 1` → status `budget_exceeded`, `partial = true`; `spent_usd` ≥ 0.50 and < 0.50 + 0.04 × 4; exactly one `budget_warning` progress event and log line (at the first crossing of $0.40); log `budget_exceeded`; no trial started after the crossing (D-139) |
| `test_preflight_refusals` | estimate > budget → 422 `evals.budget_too_small`; owner spend $49 in 24 h + estimate $2 → 409 `evals.daily_budget_exceeded`; month spend → 409 `evals.monthly_budget_exceeded` (D-140) |
| `test_no_price_token_cap` | no price for the model and `max_tokens_per_run = 1000` → ends `budget_exceeded` once tokens pass 1000 (D-141) |
| `test_too_many_runs` | 2 unsettled runs → third start 409 `evals.too_many_runs` (D-143) |
| `test_global_pause` | `evals.running = false` → shards re-published with `deliver_at ≈ now + 60 s` and `run_paused` logged; flipping it back finishes the run (D-142) |

### 2.4 Sandbox hermeticity — `test_sandbox_hermeticity.py` (S-1 acceptance, runs in CI)

Setup: an app `Agent` built from `examples/backends/copilot` with the test profile (SQLite app DB file, memory RAG,
memory storage, memory broker), one UI agent (owner `u1`) with tools covering every effect: a `none` tool, a `read`
store tool, a `read` external tool backed by a cassette, a `RecordingTool` `write` (`create_contract`), a
`RecordingTool` `external` (`send_for_signature`), `create_entity`, `submit_memo_for_committee`, a confirmation tool
and one MCP server configured; a dataset of 6 cases whose FakeCompleter scripts call every tool; a `world_state` and a
`cassette` fixture. Snapshot **before** the run, run a full check (k = 2), snapshot **after**.

Snapshot (the helper `snapshot_app(agent)` in the test file):

1. **Tables.** For every table of the app DB except the eval tables of `04` §1 rows 2–19, `user_agent_versions` (one
   read at prepare, no write) and the outbox table: `(table, COUNT(*), sha256 of all rows ordered by primary key)`.
2. **Index.** The app RAG index: chunk count and the sorted list of chunk ids.
3. **Storage.** Every artifact-storage key outside the prefix `evals/`, with its sha256.
4. **Bus.** Every app event published on the app bus during the run.
5. **Side effects.** The `RecordingTool` call lists, the `MemoLedger` rows, the MCP server's recorded calls (a fake
   MCP server that records every call).

Assertions:

- `before.tables == after.tables` (byte-identical rows) — in particular `chat_messages`, `turn_steps`, ADK session
  tables, `memory_*`, `schedules`, `projects`, `skills`, `user_agents`, `tool_audit_log` rows of the eval sessions
  are absent (the trials ran in the sandbox DB) **and** the app's `skills` and `user_agents` counts are unchanged.
- `before.index == after.index`; no chunk carries an `eval-` session id.
- `before.storage == after.storage`; the new keys are exactly `evals/runs/{run_id}/{trial_id}.json.gz` (12) and the
  copied artifacts under `evals/runs/{run_id}/…/artifacts/`.
- App-bus events of the run are only `eval_progress` and `eval_run_settled` (and `evals_changed` none), each with
  `data.runId == run_id`; no `scheduled_*`, no chat stream event.
- Both `RecordingTool` lists are empty; `MemoLedger` unchanged; the fake MCP server received 0 calls.
- Every trial's bundle has intents for `create_contract` and `send_for_signature` with `effects` `write` / `external`
  and no step of kind `tool_call` for them; the sandbox DB file of each shard no longer exists (disposed).
- `GET /v1/sessions` for `u1` returns the same list before and after; `load_memory` for a phrase written by a trial
  returns nothing.

`test_pinned_version_survives_edit` (S-4): start a run pinned to v3, edit the agent mid-run (creates v4): every trial's
bundle has `agent.version = 3` and the v3 fingerprint.

`test_sandbox_db_is_ephemeral_for_adk_sessions`: the ADK session tables follow the sandbox DSN (the "unknown" of
Part H §H5): no ADK session row of an `eval-` session exists in the app DB after the run.

### 2.5 Migration history and backfill — `tests/agent_bootstrap/database/`

Exactly as `04-db-schema.md` §5.1 and §5.2:

- `test_migration_history.py` (CHANGED): `result["applied"] == ["0003_evals_schema", "0002_toolkit_schema",
  "0001_toolkit_baseline"]`; `result["diff"] == []` and `result["left"] == []` under prefixes `""` and `"adk_"`;
  revision ids ≤ 32 characters.
- `test_migration_0003_backfill.py` (NEW): the six steps of `04` §5.2 (two agents, `current_version = 1`, two version
  rows with the listed column values, fingerprints recomputed with `canonical_json`, `"Béta"` unescaped, clean
  downgrade, the same fingerprint as `fingerprint_of(snapshot_of(...))`).

### 2.6 Session erasure — `tests/agent_bootstrap/test_session_erasure.py` (CHANGED)

`04` §5.3: an `eval_trials` row and a `turn_steps` row with session id `eval-12345678-abcdef01-0`; after
`SessionRows.erase_session` the `turn_steps` row is gone and the `eval_trials` row remains.

### 2.7 Model pairs — `scripts/check_model_pairs.py` as a test

`tests/scripts/test_model_pairs_evals.py::test_every_eval_model_paired`: run the script's pairing function over the
repo; assert no unpaired class or field for every name starting with `Eval` and for `AgentVersionInfo`,
`AgentVersionsResponse`, `AgentInfo.currentVersion`; the class count of `evals/models/api/` equals the interface count
of `front/libs/ai-toolkit/backend/src/models/eval-*.models.ts` (D-020, D-024, D-025).

### 2.8 Traffic isolation — `test_traffic_isolation.py` (E-2 acceptance)

A fake provider returns 429 for every eval-class call: after 5, the eval breaker for the model is open
(`toolkit_eval_breaker_open_total{model}` = 1), the prod breaker is closed, and a prod turn in the same process uses
the primary model; eval trials end as `model_error` and the run settles.

### 2.9 Observability — `test_eval_observability.py`

Log capture over one run: every event of D-191 appears with `operation_name = "evals.<stage>"`; every `llm_call`
line of a trial carries `eval_run_id`, `eval_case_id`, `eval_trial`, `traffic_class = "eval"` (D-193);
`/metrics` exposes the nine series of D-192.

---

## 3. API route tests — `tests/evals/api/`

Built with the FastAPI `TestClient` over the composition root with `evals.enabled = true`, a SQLite DB and two
users `u1` (owner) and `u2` (stranger).

| File · test | Asserts |
|---|---|
| `test_mounting.py::test_operation_ids` | the set of mounted operation ids equals the 87 rows of `03` §5 (81 evals + 6 agent versions) with their methods and paths; literal segments before parameters (`/runs/estimate`, `/versions/draft`) |
| `test_mounting.py::test_disabled_feature_404` | `evals.enabled = false` (or `user_agents.enabled = false`) → every `/v1/evals/*` path 404 without `code` (D-007); catalog `features.evals == false` |
| `test_mounting.py::test_monitors_and_review_flags` | rows 53–60 absent unless `monitors_enabled`; rows 61–66 absent when `review_enabled = false` |
| `test_auth.py::test_401_without_identity` | parametrised over all 87 routes: no token → 401 |
| `test_ownership.py::test_stranger_gets_404` | parametrised over every route marked **O** / **OA**: `u2` on `u1`'s resource → 404 with the resource's code (`evals.dataset_not_found`, `evals.run_not_found`, `evals.judge_not_found`, `evals.monitor_not_found`, `evals.alert_not_found`, `evals.queue_not_found`, `evals.wand_session_not_found`, `evals.proposal_not_found`, `user_agents.not_found`); never 403 |
| `test_ownership.py::test_lists_are_scoped` | rows 1, 29, 37, 53, 61, 73 return only the caller's resources |
| `test_status_codes.py` | parametrised table of one request per success status: 201 (#2, #10, #16, #20, #30, #48, #54, #62), 202 (#23, #34, #36, #39, #50, #52, #71, #72, #76, #78–#82), 204 (#5, #13, #21, #33, #57, #64, #92, and #65 when nothing is left), 200 elsewhere; `X-Next-Cursor` / `X-Total-Count` on paged routes |
| `test_errors.py::test_every_error_key_reachable` | one request per key of `03` §6 (69 `evals.*` + 2 `user_agents.*`) produces that key with its HTTP status and class; the body has `code`, `fields` and a `detail` in EN, and in FR with `Accept-Language: fr` |
| `test_errors.py::test_pydantic_422_has_no_code` | a body missing `datasetId` → FastAPI's default 422 body, no `code` |
| `test_runs_api.py::test_start_returns_202_run_info` | `EvalRunInfo` with `status = "queued"`, camelCase keys |
| `test_runs_api.py::test_sse_snapshot_then_events_then_close` | #42: first frame `snapshot`; then `eval_progress` frames; closes after `eval_run_settled`; a settled run → snapshot + one settled frame + close (`03` §7.2) |
| `test_trials_api.py::test_sealed_confirm_run` | #43–#47 on a `wand_confirm` run → 403 `evals.holdout_sealed`; after unseal → 200 |
| `test_trials_api.py::test_expired` | trial older than 90 days → 410 `evals.trial_expired`; bundle → 410 `evals.bundle_expired` |
| `test_trials_api.py::test_turns_shape` | #45 returns `EvalTrialTurns` whose `turns` validate as the front's `SessionTurn` (shared fixture) |
| `test_export_api.py::test_jsonl` | #41 → `application/x-ndjson`, manifest first, order of D-197 |
| `test_imports_api.py::test_multipart` | #15 / #16 multipart fields; 413 / 415 statuses |
| `test_fixtures_api.py::test_upload_and_content` | #20 with `kind`, `name`, `preparsed`; #22 returns the bytes with the fixture's media type; 51 MiB → 413 `evals.fixture_too_large`; JSON 6 MiB → 413 |
| `test_versions_api.py::test_agent_version_routes` | #90–#95 including publish turning the draft into version n+1 and restore |
| `test_routes_only_call_service.py` | `scripts/check_routes.py` passes on the four evals router modules |

---

## 4. Frontend Jest specs

Root: `examples/frontend/`. Specs run under `libs/ai-toolkit/jest.config.ts` (toolkit), `libs/copilot/jest.config.ts`
(copilot libs) and `apps/copilot/jest.config.ts`. Words come from exported EN message objects (`EVALS_EN`, as
`AGENTS_EN`), never from injection.

### 4.1 Toolkit data layer (`libs/ai-toolkit/backend/src/`)

| Spec | Asserts |
|---|---|
| `core/api/evals-client.spec.ts` | every `EvalsApiClient` method of `03` §5 (rows 1–34, 90–95): method, URL with encoded ids, query params in camelCase, body; multipart for `previewImport$`, `importCases$`, `addFixture$` (form fields of `03` §2.3/§2.4); `…Page$` methods read `X-Next-Cursor` / `X-Total-Count` through `readPage`; `fixtureBlob$` asks a Blob |
| `core/api/eval-runs-client.spec.ts` | the same for `EvalRunsApiClient` (rows 35–60); `exportBundle$` asks a Blob; `compare$(a, b, {metric, margin})` query |
| `core/api/eval-wand-client.spec.ts` | the same for `EvalWandApiClient` (rows 61–85); `nextItem$` maps 204 to `null` |
| `features/evals/evals.facade.spec.ts` | `ReadList` keep/drop on create/delete; a pushed `EvalProgressEvent` through `EVAL_PROGRESS_SOURCE` updates `runs.items()` with no HTTP call; `eval_run_settled` triggers one `run$` read; `evals_changed` re-reads the matching list; `connected$` re-reads; `failures.evalsUnread` on error |
| `features/evals/eval-review.facade.spec.ts` | queues list, `next$` reservation, `decide$`, waiting count |
| `features/evals/eval-monitor.facade.spec.ts` | `series$` by grader and days; alerts list; `eval_alert` adds a firing alert |
| `models/eval-models.spec.ts` | type-only compile checks: a fixture of each response interface from `tests/evals/contract/` assigns without cast (the fixtures are typed, D-250) |
| `i18n/messages.spec.ts` (CHANGED) | `failures.evalsUnread` exists in EN and FR |
| `config.models.spec.ts` (CHANGED) | `FeatureFlags.enabled('evals')` and `('evalReview')` follow the catalog |

### 4.2 Core and widgets (`libs/copilot/core`, `libs/copilot/ui/widgets`)

| Spec | Asserts |
|---|---|
| `core/core/src/lib/opening/page-address.spec.ts` (CHANGED) | `openAsking(page, item, asks)` navigates with `queryParamsHandling: 'merge'` and `null` removes a param; `askSignal(name)` updates on `NavigationEnd` |
| `core/core/src/lib/evals/evals-demo.spec.ts` | `EVALS_DEMO` defaults to `false` |
| `ui/widgets/src/lib/case-output/case-output.spec.ts` | stored artifact → `ak-artifact-embed`; inline chart text → `mca-aiw-echart-view`; mermaid → mermaid view; markdown → markdown view; memo product → card with "Open"; text answers → `ui-diff-view`; document with boxes → `mca-aiw-pdf-view` with expected and agent highlights in two styles |
| `ui/widgets/src/lib/eval-demo-banner/eval-demo-banner.spec.ts` | hidden when `EVALS_DEMO` is false; shows D-249 text and "Reset demo data" when true |

### 4.3 `@copilot/ui` pieces (`libs/copilot/ui/ui/src/lib/`)

| Spec | Asserts |
|---|---|
| `data-table.spec.ts` | sort cycles none → asc → desc → none on a sortable header with `aria-sort`; selection model (`selected`); `opened` emits the row key on click and Enter; `j`/`k` move focus; toned rows get the tone class; empty rows render the empty slot; at most 100 rows rendered |
| `stepper.spec.ts` | `<ol>` with `aria-current="step"` on the current step; `went` emits the index of a done step, not of a todo one |
| `verdict-badge.spec.ts` | each tone of D-224 maps to its badge variant; the label is always rendered (never colour alone) |
| `diff-view.spec.ts` | inline mode paints `<ins>`/`<del>`; split mode puts deletes left and inserts right |
| `json-diff.spec.ts` | added / removed / changed lines with path, before and after |
| `ci-bar.spec.ts` | the bar spans `low..high` as percentages of width, the tick at `threshold`, the tone class; `aria-label` contains value, low and high |

### 4.4 Feature `@copilot/feature-evaluations` — `model/` (pure)

Each builder spec parses the returned JSON (`JSON.parse`) and asserts the series; each returns `''` on empty input.
Branch coverage of `model/` is 100% (`--coverage` thresholds set in the lib's jest config for `model/**`).

| Spec | Asserts |
|---|---|
| `metric-bars.spec.ts` | one bar per metric; whisker `[low, high]` equals the estimate; `markLine` at threshold; colour good/bad by threshold and `higherIsBetter` |
| `breakdown-bars.spec.ts` | sorted bars; axis label "Pricing (n=14)" from `m` |
| `confusion-heatmap.spec.ts` | row-normalised labels; x predicted, y expected |
| `latency-histogram.spec.ts` | `binsOf` counts sum to n; markLines at p50 and p95 |
| `forest-plot.spec.ts` | a row is green when low > 0 (R-I2), red when high < 0, grey when the interval touches 0 (R-S2: [0, 0]) |
| `trend-line.spec.ts` | the band from two stacked series; threshold markLine; `spark: true` has no axes |
| `metadata-bars.spec.ts` | grouped bars base vs current per metadata value |
| `eval-theme.spec.ts` | categorical and sequential colours from the theme; fallbacks only when absent |
| `number-format.spec.ts` | every row of `09` §0.3: `0.4167 → "42%"`, `0.3333 → "+33 points"`, `−0.1818 → "−18 points"` (U+2212), `0 → "0 points"`, `p 0.0078 → "0.008"`, `p 0.0004 → "< 0.001"`, `κ 0.7826 → "0.78"`, `$0.415 → "$0.42"`, fingerprint 8 chars + `…` |
| `verdict-words.spec.ts` | `runVerdict` for `good`, `needs_work`, `too_early` (n < 30; width > 0.20) with C-105…C-107; `pairedVerdict` for the five outcomes with C-154…C-159 filled from the R-I2, R-C2, R-S2, R-S3, R-I3 fixtures giving exactly the sentences of `09` F4; warning lines C-160…C-167; tones of D-224 |
| `box-words.spec.ts` | C-133 rule: IoU 0.5 → matches; 0.14 → near; 0 → wrong place; other page → wrong place; no agent box → no box; estimated → page only |
| `extraction-fields.spec.ts` | the per-field table of R-I1 → the six rows and totals of `09` F1 step 15; R-I2 → step 19 |
| `provenance-rows.spec.ts` | `CH-12` trial → "2021 · 7.4 — not found in any cited passage" flagged red |
| `contract-highlights.spec.ts` | `C08` → borrower green, amount red, rate green; a figure absent from the ERP → orange |
| `compare-rows.spec.ts` | filters better/worse/flaky/all; `counts` of R-I2 = 8/0/0/16, of R-S2 = 0/0/2/10 |
| `json-diff.spec.ts` | nested objects, arrays, type change |
| `lineage-diagram.spec.ts` | `graph LR` edges parent → variant (`C03 --> V01`) |
| `run-eta.spec.ts` | `null` until 3 trials done; the D-233 formula on a fixture |
| `case-rows.spec.ts`, `case-filters.spec.ts` | rows and tones; query ↔ filter round-trip |
| `grader-cards.spec.ts`, `kappa-words.spec.ts` | family chips; C-171 with 9/10, C-172…C-174 by calibration, band words C-175 |

### 4.5 Feature facades and components

| Spec | Asserts |
|---|---|
| `wizard.facade.spec.ts` | `next()` blocked until the step is valid (output type chosen and import done; ≥ 10 ratings at calibrate when a judge exists); `go(n)` writes `?step=` through `openAsking`; the estimate re-asks when k or scope changes |
| `wizard-examples.facade.spec.ts` | coordinate presets call `previewImport$` with `boxConvention`; detected badge from `detectedConvention`; import sends the chosen convention |
| `wizard-checks.facade.spec.ts` | suggestions toggle; unbuilt graders disabled with C-040 |
| `wizard-run.facade.spec.ts` | start → `startRun$` → `openAsking('eval-run', runId)`; over-budget estimate disables Start and shows C-054 |
| `run-page.facade.spec.ts` | reading / missing / unread states; progress from the token; settled → refresh; cancel asks first |
| `run-cases.facade.spec.ts`, `case-drawer.facade.spec.ts` | filters from the query; `?case=` opens the drawer; turns through `messagesOfTurns`; 410 shows C-144; 403 shows C-145 |
| `compare.facade.spec.ts` | baseline from the address or `baselineRunId`; chips toggle filters; `CompareSource` swap for the playground |
| `dataset-page.facade.spec.ts` | tabs; candidates accept/reject; capture dialog requires consent; golden capture PATCH body of `09` F2 step 6 |
| `contract-checklist.facade.spec.ts` | the checklist of `09` F3 steps 8–12 produces exactly the `EvalContractExpectation` of step 13 |
| `wand.facade.spec.ts` | the card actions per status (Try only in `draft`, Confirm only in `quick_checked`, Apply only in `confirmed`); look budget line; apply needs the spot check; Undo calls `restoreVersion$` |
| `playground.facade.spec.ts` | draft saved on blur; quick check with `agentVersion: 0`; save → `publishDraft$`; discard → `discardDraft$`; never saves without a click |
| `review-item.facade.spec.ts` | keys J/K/1/2/A/B/T; skip; done state |
| `monitor-page.facade.spec.ts` | range and grader asks; mute / clear patches |
| `expert-view.facade.spec.ts` | `localStorage["evals.expert"]` read/write wrapped in try/catch; default false |
| `i18n/messages.spec.ts` (each new lib: `evaluations`, `eval-review`) | EN and FR have the same keys and the same placeholders |
| `i18n/copy.spec.ts` (`evaluations`) | every row of `09` §2 (C-001…C-235): the EN and FR text held by its key equals the table (the spec embeds the table as a constant generated from `09` §2) |

### 4.6 Mock lib `@copilot/data-evals-mock` (MOCK, removed with the mock)

| Spec | Asserts |
|---|---|
| `mock-markers.spec.ts` | the sorted list of files outside the mock lib containing `MOCK(eval-studio)` equals `EXPECTED_MARKED_FILES` (D-242) |
| `mock-stats.spec.ts` | the same vectors as `test_stats.py` and `test_stats_tests.py` (Wilson, McNemar, Holm, BH, MDE, n_needed, κ) |
| `mock-fixtures.spec.ts` | `mock-stats` applied to the fixtures reproduces every **[N]** figure of `09` §1.3 (pass rates, ranges, counts, verdicts, warnings, p-values; bootstrap figures within 0.02) |
| `mock-runner.spec.ts` | statuses walk `queued → preparing → running → finalizing → succeeded` with one trial per 250 ms (fake timers); cancel → `cancelling → cancelled`; budget scenario → `budget_exceeded` partial; retried-batch scenario writes `shard_retried` (D-246) |
| `evals-mock.interceptor.spec.ts` | delay in 150–600 ms with seed 0; `?mockFail=1` → 500 `{detail: "mock failure", code: "evals.mock_failure"}`; unknown path forwarded (D-245) |
| `mock-state.spec.ts` | state persisted under `evalsMock.v1`; `reset()` restores the fixtures (D-244) |
| `catalog-patch.spec.ts` | `features.evals` and `features.evalReview` true; the three demo agents appended with the D-248 ids and names |

---

## 5. Storybook stories

File `libs/copilot/ui/ui/stories/evaluation.stories.ts` using `documented({ intro, pieces, classes })` like
`marks.stories.ts`. Stories (exact names):

| Story | Content |
|---|---|
| `DataTable / Plain` | 5 rows, 4 columns |
| `DataTable / Sortable` | a sortable column, sort state asc |
| `DataTable / Selectable` | 2 of 5 rows selected |
| `DataTable / Toned rows` | rows with tones better, worse, muted |
| `DataTable / Empty` | no rows |
| `Stepper / Step 3 of 5` | the five C-020 labels, step 3 current |
| `VerdictBadge / All tones` | good, bad, unsure, running with the D-040 and C-108 labels |
| `DiffView / Inline` and `DiffView / Split` | the Invoice v1 → v2 sentence |
| `JsonDiff / Config` | the Stats Charts v1 → v2 description change |
| `CiBar / Tones` | 42% [24, 61] bad, 75% [55, 88] good, 83% unsure with threshold 80 |

Each story renders in light and dark themes; the Icons story lists the eight icons of D-232. Acceptance:
`make front-storybook` starts on port 4400 and every story renders without a console error (checked by the reviewer at
mock checkpoint K-3).

---

## 6. Smoke script additions (`scripts/copilot_smoke.py`)

Add `async def evals(self) -> None` to `Run`, called in `main()` after `await run.pages()`. It stays read-only (the
existing `guard` aborts writes) and works in both mock and live mode:

```python
    async def evals(self) -> None:
        """The evaluation pages a reader meets, when the feature is on."""
        catalog = await self.api("/catalog")
        if not (catalog or {}).get("features", {}).get("evals"):
            return
        page = self.page
        await self.go("/evals", 4000)
        self.expect("the evals hub", await count(page, "ak-evals-page") == 1)
        self.expect("the hub's views", len(await texts(page, "ak-evals-page [role=tab]")) == 5)
        runs = await self.api("/evals/runs?limit=1")
        if runs and runs.get("runs"):
            rid = runs["runs"][0]["runId"]
            await self.go(f"/eval-run/{rid}", 6000)
            self.expect("a run's verdict", await count(page, "ui-verdict-badge") >= 1)
            self.expect("its metric bars", await count(page, "ui-ci-bar") >= 1)
            trials = await self.api(f"/evals/runs/{rid}/trials?limit=1")
            if trials and trials.get("trials"):
                await self.go(f"/eval-run/{rid}?case={trials['trials'][0]['caseId']}", 6000)
                self.expect("the case drawer's trace", await count(page, "ak-turn-timeline") >= 1)
            await self.shot("eval-run")
        agents = await self.api("/agents")
        if agents and agents.get("agents"):
            await self.go(f"/agents/{agents['agents'][0]['agentId']}", 4000)
            self.expect("the agent's evaluations panel", await count(page, "[data-panel=evals]") == 1)
        self.seen["evals"] = {"runs": len((runs or {}).get("runs", []))}
```

In mock mode `self.api` reaches the real backend (a `fetch`, which the Angular interceptor does not see), so the run
id branch is skipped unless the live backend has runs; the hub and the agent panel checks hold in both modes.

---

## 7. End-to-end walkthrough automation (09 flows)

### 7.1 Script and target

- NEW `scripts/copilot_eval_flows.py` (≤ 400 lines; split into `scripts/_eval_flows_a.py` (F1–F5) and
  `scripts/_eval_flows_b.py` (F6–F11) imported by it, each ≤ 400 lines). It imports `Run`, `count`, `texts`, `click`
  and `guard` from `copilot_smoke` and adds `class Flows(Run)` with one method per flow `f1` … `f11`.
- CLI: `python scripts/copilot_eval_flows.py [--url http://localhost:4200] [--user alice] [--mode mock|live]
  [--flows F1,F2,…] [--assets DIR] [--shots DIR]`. Default `--mode mock`, all flows, `--assets` = the mock lib's
  asset folder fixed by `07-mock-tasks.md`.
- NEW Makefile target (next to `front-copilot-smoke`):

```make
front-copilot-eval-flows: ## Walk the eleven Eval Studio flows of 09-user-flows.md against the running app (mock by default; MODE=live for the backend)
	$(PYTHON) scripts/copilot_eval_flows.py --url $(COPILOT_URL) --mode $(or $(MODE),mock)
```

### 7.2 Rules

1. Each flow starts with a click on "Reset demo data" (mock) and signs in once per run.
2. Each numbered step of a flow is one block: perform the action by role and EN name (§0.4 of 09), wait for the
   stated element (≤ 10 s), then assert every **[S]** check; in mock mode also every **[N]** check. A failed check is
   recorded as `F<n>.<step>: <check text>` and the flow continues to its end.
3. Request checks ("Calls:") are asserted with `page.on("request")` in live mode; in mock mode the requests never
   reach the network, so the script instead asserts that **no** request to `/api/copilot/evals` left the browser (the
   mock answered everything) — a request seen in mock mode is a failure.
4. Writes in live mode: the guard of `copilot_smoke` is **not** installed by this script (the flows write); live mode
   must point at a disposable environment and refuses to start unless `--mode live --yes-writes` is given.
5. Uploads use `locator.set_input_files(path)` with the files of `09` F1/F3 preconditions; downloads use
   `page.expect_download()` and the F10 file checks read the saved file.
6. Branches marked **[S]** that need API-only calls (F3.a, F3.j, F4.b, F7.b, …) are asserted in live mode with
   `self.api`-style `fetch` calls carrying the bearer token; in mock mode they are skipped (their logic is covered by
   §1 and §3 tests).
7. Exit code 1 when any check failed or any page error occurred; the JSON report lists, per flow, the steps passed
   and the failures; screenshots are taken after the last step of each flow when `--shots` is set.

### 7.3 Coverage map

| Flow | Steps automated | Branches automated (mock) | Branches automated (live) |
|---|---|---|---|
| F1 | 1–22 | F1.a, F1.b, F1.g | F1.c, F1.d, F1.e, F1.f |
| F2 | 1–11 | F2.b, F2.c | F2.a |
| F3 | 2–30 (step 1 is checked by `make check`) | F3.e, F3.g, F3.k | F3.a, F3.b, F3.c, F3.d, F3.f, F3.h, F3.i, F3.j, F3.l, F3.m |
| F4 | 1–7 | — | F4.a, F4.b, F4.e |
| F5 | 1–5 | F5.a, F5.b, F5.c | F5.d |
| F6 | 1–8 | F6.d | F6.a, F6.b, F6.c, F6.e |
| F7 | 1–6 | F7.c | F7.a, F7.b, F7.d |
| F8 | 1–4 | F8.a, F8.b | F8.c, F8.d |
| F9 | 1–5 | F9.a | F9.b, F9.c, F9.e, F9.g, F9.h |
| F10 | 1–8 | F10.a | F10.b |
| F11 | 1–4 (mock), 5–8 (live) | — | — |

---

## 8. CI gates and exact commands

All commands run from the repo root (`/Users/redaboumahdi/Desktop/adk-ai-toolkit-main`). `$(PYTHON)` is
`.venv/bin/python`.

### 8.1 Gates

| Gate | Command | What it runs (relevant to Eval Studio) |
|---|---|---|
| Backend, everything CI runs | `make check` | `lint` (ruff over `src/` and `tests/`), `layers` (tach, including the new `evals` layer blocks), `docs-check` (below), `size-check` (≤ 400 lines a file, ≤ 60 a function), `typecheck` (pyright `src/`), `cov` (all tests, coverage ≥ 90%) |
| Tool effects | `make tool-effects` → `$(PYTHON) scripts/check_tool_effects.py`; NEW target added to `check`: `check: lint layers tool-effects docs-check size-check typecheck cov` | every `@tool` in the package and `examples/backends/*` has an explicit `effects` (D-163) |
| Docs and contracts | `make docs-check` | `check_dead_tokens.py`, `check_model_pairs.py` (with the D-024 glob), `check_config_docs.py`, `gen_config_reference.py --check` (the `evals.*` keys documented), mkdocs strict, `check_layout.py` (`models/api/`, `models/db/` folders), jscpd |
| Front toolkit | `make front-check` | eslint, madge, tsc lib and spec, jest with coverage for `libs/ai-toolkit` (eval models, three clients, facades), `nx build ai-toolkit`, then `front-copilot-check` |
| Front copilot | `make front-copilot-check` | eslint over `libs/copilot` (structure rules: no `input()`/`output()` in feature components, ≤ 120 lines, boundaries), `check_templates.py` (no literal word), `check_styles.py`, tsc lib and spec, jest for `libs/copilot` (ui pieces, widgets, feature model/facades, i18n parity, copy spec, mock lib specs), `ngc` of the app (strict templates), app jest |
| Smoke (manual, app running) | `make front-copilot-smoke` | §6 |
| Walkthroughs (manual or nightly, app running) | `make front-copilot-eval-flows` (mock) · `MODE=live make front-copilot-eval-flows` with `--yes-writes` in the script args for a disposable live environment | §7 |
| Mock removal (final) | `grep -rn "MOCK(eval-studio)" examples/frontend` returns nothing (exit 1 of grep) | K6 |

### 8.2 Focused commands (the loop of one task)

| Scope | Command |
|---|---|
| one backend test file | `.venv/bin/python -m pytest tests/evals/helpers/test_stats.py -q` |
| all evals backend tests | `.venv/bin/python -m pytest tests/evals -q` |
| integration only | `.venv/bin/python -m pytest tests/evals/integration -q -m integration` |
| migration | `.venv/bin/python -m pytest tests/agent_bootstrap/database/test_migration_history.py tests/agent_bootstrap/database/test_migration_0003_backfill.py -q` |
| erasure | `.venv/bin/python -m pytest tests/agent_bootstrap/test_session_erasure.py -q` |
| user agents versions | `.venv/bin/python -m pytest tests/user_agents -q` |
| model pairs | `.venv/bin/python scripts/check_model_pairs.py` |
| static gates only | `make check-fast` |
| toolkit front specs | `cd examples/frontend && yarn jest -c libs/ai-toolkit/jest.config.ts libs/ai-toolkit/backend/src/core/api` |
| copilot front specs | `cd examples/frontend && yarn jest -c libs/copilot/jest.config.ts libs/copilot/features/library/evaluations` |
| one ui piece | `cd examples/frontend && yarn jest -c libs/copilot/jest.config.ts libs/copilot/ui/ui/src/lib/data-table.spec.ts` |
| mock lib | `cd examples/frontend && yarn jest -c libs/copilot/jest.config.ts libs/copilot/core/data-evals-mock` |
| templates | `.venv/bin/python scripts/check_templates.py` |
| storybook | `make front-storybook` |

A task is green only when its focused command passes **and** the gate of its side (`make check` for backend tasks,
`make front-check` for front tasks, which includes `front-copilot-check`) passes.

---

## 9. Definition of done per phase

### 9.1 Mock (K-0 … K-9, may run before P1 backend work)

- All §4.2–§4.6 specs of the pieces built so far are green; §4.6 mock specs green; `mock-markers.spec.ts` lists
  exactly the touchpoints of D-242.
- `make front-check` green.
- Per checkpoint: K-3 — §5 stories render; K-4 — `make front-copilot-eval-flows` with `--flows F1` passes; K-5 —
  `F2`, `F9`, `F10`; K-6 — `F3` (steps 2–21), `F4`, `F8`, `F11` (1–4); K-7 — `F5`, `F6`, `F7`; K-8 — `F3` (22–30);
  K-9 — all eleven flows in one run, plus `make front-copilot-smoke`.
- `environment.prod.ts` has no `evalsMock` key (asserted by a line in `mock-markers.spec.ts`).

### 9.2 P1 — foundations

- §1.1, §1.2, §1.3 (all helpers), §1.4 for the P1 graders (`classification`, `multi_label`, `field_match`,
  `numeric`, `text_facts`, `judge`, `trajectory`, `intents`, `plan_shape`, `behaviour`, `cost_latency`), §1.5 except
  P2/P3 services (fixtures, capture, golden capture, insights, monitor, review), §1.6 except `test_replay_mcp.py` and
  `test_capture.py`, §1.8, §1.9 (CLI P1 flags only).
- §2.1, §2.2, §2.3, §2.4 (with `submit_memo_for_committee` and the provider seam), §2.5, §2.6, §2.7, §2.8, §2.9.
- §3 for the P1 routes (the route-set test lists only the routes built so far; unbuilt-phase graders return
  `evals.grader_unavailable`).
- §4.1 (clients, facades, models), §4.2 `page-address.spec.ts`.
- `make check`, `make tool-effects`, `make docs-check`, `make front-check` green; `D-091` refusal test green.
- Acceptance: E-1 (kill a pod during a 3-shard run → §2.1), E-2 (§2.8), E-3 (§1.9), S-1 (§2.4), S-3, S-4.

### 9.3 P2 — guided product

- Everything of P1 still green.
- §1.4 for every P2 grader (charts, diagrams, spreadsheets, documents, safety, extraction, contracts, citations,
  retrieval, pairwise, human); §1.5 fixtures, capture, golden capture, from-feedback, from-sessions, align, run log,
  bundle export, retention, cascades; §1.6 complete; §1.7 `test_context.py`, `test_diagnose.py`, `test_explain.py`,
  `test_try.py` for ablations, reject.
- §3 complete for P2 routes; §4.2–§4.5 for P2 screens; §5; §6.
- Walkthroughs in **live** mode on a disposable environment: F1, F2, F3 (steps 1–21 and 22–23), F4 (1–6), F5,
  F8, F9, F10, F11 — every **[S]** check passes.
- Ops acceptance (08 area names): dedicated eval worker claims `evals.*` and API pods do not (S-6); egress test from
  the worker to a non-allowlisted host fails; `docs/dashboards.md` has the "Evaluations" section (E-9); a forced
  shard retry and a judge outage appear as readable run-log lines in EN and FR (E-8).

### 9.4 P3 — trust and scale

- Everything of P2 still green.
- §1.5 insights, monitor, review; §1.7 complete (propose, confirm, ladder, Holm, apply gates, unseal, stop rules,
  holdout refresh, find gaps); `chart_readability` grader tests.
- §3 for rows 51–66, 78–85; §4.5 review, monitor and wand facades.
- Walkthroughs in live mode: F3 (22–30), F6, F7 (with `monitors_enabled = true`), F5.e — every **[S]** check passes.

### 9.5 Mock removal

- Every handler of the mock peeled as its backend piece goes live (K6); finally the mock lib, the environment flag,
  the app.config lines, the banner and `mock-markers.spec.ts` are deleted; the fixtures live in
  `tests/evals/contract/` and the facade specs (D-250); `grep -rn "MOCK(eval-studio)" examples/frontend` returns
  nothing; `make front-check` and `make check` green; `MODE=live make front-copilot-eval-flows` passes every **[S]**
  check of all eleven flows.
