# 06 — Frontend tasks (Angular / Nx / signals)

Every task below is written so that it can be implemented without a design choice. Names, paths, signatures, words
and tests are fixed. When something you need is missing, stop and ask (README rule 1). `00-decisions.md` and
`03-data-contract.md` win over this file; this file wins over `appendix/source-plan.md` Part D.
The user-visible copy that `09-user-flows.md` §2 fixes (C-001…C-235) is bound to the i18n keys of this file by the
map of §7.4; the demo data the screens show is `07-mock-tasks.md` §F (contract: 09 §1).

Contents:

- §0 Conventions (root, commands, file rules, how a task is written)
- §1 Screen map: routes, query params, page components, facades
- §2 Screen states (loading / empty / error / partial) and the expert view
- §3 P1 — data contract (FE-001 … FE-009)
- §4 P2 — guided product (FE-010 … FE-041), including the three reference flows
- §5 P3 — trust and scale (FE-050 … FE-057)
- §6 LATER — developer mode (FE-090 … FE-092, not built)
- §7 i18n catalogue: every key, EN and FR
- §8 Chart builders: signatures, option skeletons, spec cases
- §9 Gates checklist per task family

---

## 0. Conventions

### 0.1 Root and abbreviations

- `F/` = `/Users/redaboumahdi/Desktop/adk-ai-toolkit-main/examples/frontend/`. Every path below without a leading
  `/` is relative to `F/`.
- `TK/` = `F/libs/ai-toolkit/backend/` (package `@mca/ai-toolkit/backend`).
- `EV/` = `F/libs/copilot/features/library/evaluations/src/lib/` (package `@copilot/feature-evaluations`).
- `RV/` = `F/libs/copilot/features/library/eval-review/src/lib/` (package `@copilot/feature-eval-review`).
- `UI/` = `F/libs/copilot/ui/ui/src/lib/` (package `@copilot/ui`).
- `WG/` = `F/libs/copilot/ui/widgets/src/lib/` (package `@copilot/widgets`).
- `CORE/` = `F/libs/copilot/core/core/src/lib/` (package `@copilot/core`).
- "03 §x" means a section of `03-data-contract.md`; "D-nnn" a rule of `00-decisions.md`; "MK-nnn" a task of
  `07-mock-tasks.md`.

### 0.2 Commands

| What | Command (run from `F/` unless it starts with `make`, which runs from the repo root) |
|---|---|
| One toolkit spec | `yarn jest -c libs/ai-toolkit/jest.config.ts <spec path>` |
| One copilot spec | `yarn jest -c libs/copilot/jest.config.ts <spec path>` |
| Lint one path | `yarn eslint <path>` |
| Toolkit gates | `make front-check` |
| Copilot gates (eslint structure rules, `check_templates.py`, `check_styles.py`, tsc, jest) | `make front-copilot-check` |
| Model pairing (`check_model_pairs.py`) and docs | `make docs-check` |
| Storybook (port 4400) | `make front-storybook` |
| Smoke (needs `make front`, backends or the mock) | `make front-copilot-smoke` |
| Serve the app | `make front` |

### 0.3 Rules every file obeys (from `eslint.config.mjs`, verified)

1. A file is at most 300 lines (blank lines and comments not counted); a function at most 60 lines; specs, stories
   and `.storybook` are exempt.
2. A feature component (`libs/copilot/features/*/*/src/lib/components/**/*.ts`) is at most 120 lines, calls no
   `input()`, `output()`, `model()` (only a list row may have `readonly item = input.required<T>()`), no `effect()`,
   no `.subscribe(`. It injects exactly one facade as `protected readonly facade = inject(XFacade);` (and, when the
   template needs it, `protected readonly expert = inject(ExpertView).expert;`).
3. A `@copilot/ui` piece (`UI/**`) is at most 120 lines and injects only `ElementRef`, `DestroyRef`, `DomSanitizer`,
   `ChangeDetectorRef`, `ViewContainerRef`, `TemplateRef`, `Injector`, `READER_LOCALE`.
4. Only `*.facade.ts`, `provide-*.ts`, `libs/copilot/core/core/**`, `libs/copilot/core/data-*/**`, `*.cache.ts` and
   `libs/copilot/ui/widgets/**` import values from `@mca/ai-toolkit/backend`, `@angular/common/http`,
   `@angular/router`, `@ngrx/*`. A `model/*.ts` file uses `import type { … } from '@mca/ai-toolkit/backend';` only.
5. `providedIn: 'root'` only in `*.cache.ts`. Feature services are provided in `provide-evaluations.ts` (app-wide) or
   in a page component's `providers` (page-scoped).
6. Icons are named strings from `UI_ICONS` only (`<ng-icon name="lucideX" />`); nothing imports `@ng-icons/lucide`
   outside `UI/icons.ts`.
7. No literal word in a template: every visible text, `aria-label`, `uiTooltip`, `placeholder` comes from a message
   set (`facade.m().key`), checked by `scripts/check_templates.py`. Chart axis names and labels come from the `m`
   given to the builder.
8. No hand-bound field: a form field is `[formField]="facade.form.x"` (signal form, `form()` from
   `@angular/forms/signals`) or a two-way `[(value)]` on a design-system control. No `ngModel`.
9. A class written by hand that a design-system piece owns is refused (`ui-badge` → `uiBadge`, `ui-segmented` →
   `<ui-segmented>`, `ui-card-tile` → `li[uiCardTile]`, `ui-gallery-tools`, `ui-views`, a native `<select>` →
   `<ui-select>`, a native `<dialog>` → `<ui-dialog>`).
10. Every component is `changeDetection: ChangeDetectionStrategy.OnPush`, standalone, with `templateUrl` when its
    template is more than 6 lines, `template:` otherwise.

### 0.4 How a task is written

Each task has: **Goal**, **Phase**, **Depends on**, **Files** (with exact content rules), **Tests** (spec path, test
names in `it('…')` form, assertions), **Acceptance** (commands that must exit 0), **Done when** (what a reviewer
sees). A component block gives: selector, files, the facade it injects, the signals it reads, and an HTML skeleton
that uses only real tags. Text between `{{ }}` in skeletons names the message key; `facade.m()` is the screen's
message signal.

### 0.5 Words for the same things everywhere

| Concept | UI word EN | UI word FR | Code name |
|---|---|---|---|
| dataset | examples set / "Examples" | jeu d'exemples | `EvalDatasetInfo` |
| case | example | exemple | `EvalCaseInfo` |
| trial | try / answer | essai / réponse | `EvalTrialInfo` |
| grader | check | vérification | `EvalGraderSpec` |
| judge | automatic grader | correcteur automatique | `EvalJudgeInfo` |
| holdout | final exam | examen final | role `holdout` |
| fixture | file | fichier | `EvalFixtureInfo` |
| run | evaluation | évaluation | `EvalRunInfo` |
| wand | Improve | Améliorer | `EvalWandSessionInfo` |

### 0.6 Number formatting (one module, `EV/model/eval-format.ts`, FE-018)

- Percent: `pct(x) = Math.round(x * 100)` shown with `%` (EN `84%`, FR `84 %`).
- Points: `pts(x) = (x * 100).toFixed(1)` with a sign (`+6.2`, `−1.0`, minus sign U+2212).
- Money: EN `$0.42`, FR `0,42 $` with 2 decimals; under 0.01 shown as `< $0.01` / `< 0,01 $`.
- Seconds: under 60 `12.3 s`; else `m min s s` (`3 min 05 s`).
- Fingerprint: first 8 characters + `…` (D-033).
- p-value: `p < 0.001` when below 0.001, else 3 decimals (`p = 0.012`); FR uses a comma.
- Dates: `Intl.DateTimeFormat(locale, { dateStyle: 'medium', timeStyle: 'short' })`.

---

## 1. Screen map

### 1.1 Pages (D-036) and their query params (D-227)

| Path constant | Address | Page component (selector) | Page facade | Query params (exact) |
|---|---|---|---|---|
| `EVALS_PATH = 'evals'` | `/evals` | `EvalsPage` (`ak-evals-page`) | `EvalsPageFacade` | none |
| `EVAL_RUN_PATH = 'eval-run'` | `/eval-run/<runId>` | `RunPage` (`ak-run-page`) | `RunPageFacade` | `case` (case id: opens the drawer), `baseline` (run id: switches the body to Compare), `view` (`compact`\|`full`\|`diff`, default `compact`), `tag`, `grader`, `passed` (`true`\|`false`), `change` (`better`\|`worse`\|`flaky`\|`all`, default `all`), `hib` (`1` = higher is better forced, `0` = lower is better; absent = from the grader) |
| `EVAL_DATASET_PATH = 'eval-dataset'` | `/eval-dataset/<datasetId>` | `DatasetPage` (`ak-dataset-page`) | `DatasetPageFacade` | `version` (number; absent = latest), `tab` (`cases`\|`files`\|`import`\|`versions`\|`candidates`\|`lineage`, default `cases`) |
| `EVAL_GRADER_PATH = 'eval-grader'` | `/eval-grader/<graderId or judgeId>` | `GraderPage` (`ak-grader-page`) | `GraderPageFacade` | `tab` (`about`\|`builder`\|`align`, default `about`) |
| `EVALUATE_PATH = 'evaluate'` | `/evaluate/<agentId>` | `WizardPage` (`ak-wizard-page`) | `WizardFacade` | `step` (`1`..`5`, default `1`), `dataset` (dataset id once chosen) |
| `EVAL_PLAYGROUND_PATH = 'eval-playground'` | `/eval-playground/<agentId>` | `PlaygroundPage` (`ak-playground-page`) | `PlaygroundFacade` | none |
| `EVAL_MONITOR_PATH = 'eval-monitor'` | `/eval-monitor/<agentId>` | `MonitorPage` (`ak-monitor-page`) | `MonitorPageFacade` | none |
| `EVAL_REVIEW_PATH = 'eval-review'` (in `@copilot/feature-eval-review`) | `/eval-review`, `/eval-review/<queueId>` | `ReviewPage` (`ak-review-page`) | `ReviewPageFacade` | none |

The `tab` values `files` and `versions` extend Part D §1.3 (which lists `cases|candidates|lineage|import`) because
§3.2 of Part D shows a Versions tab and Part I needs a files tab; the parameter names are exactly D-227's.

State that is **not** in the address (local signals of the page facade): the hub's view (Runs/Datasets/Graders/
Review/Monitoring), the run page's section tab (Overview/Examples/Log), the cluster filter of the cases table, the
try index in the drawer, the wand dialog (opened through `WandDesk`).

### 1.2 Contributions (`EV/provide-evaluations.ts`, FE-010)

| Contribution | Values |
|---|---|
| `contributeSection` | `path: EVALS_PATH`, `title: { en: 'Evaluations', fr: 'Évaluations' }`, `icon: 'lucideFlaskConical'`, `when: 'evals'`, `order: 8`, `component: () => import('./components/evals-page/evals-page').then((m) => m.EvalsPage)`, `news: () => inject(EvalProgress).finishedUnseen`, `action: { label: { en: 'Evaluate an agent', fr: 'Évaluer un agent' }, icon: 'lucidePlus', run: () => inject(EvalsDesk).pickAgent() }` |
| `contributePage` ×6 | `EVAL_RUN_PATH` (`{ en: 'Evaluation', fr: 'Évaluation' }`, `lucideFlaskConical`, `RunPage`), `EVAL_DATASET_PATH` (`{ en: 'Examples', fr: 'Exemples' }`, `lucideDatabase`, `DatasetPage`), `EVAL_GRADER_PATH` (`{ en: 'Check', fr: 'Vérification' }`, `lucideScale`, `GraderPage`), `EVALUATE_PATH` (`{ en: 'Evaluate', fr: 'Évaluer' }`, `lucideFlaskConical`, `WizardPage`), `EVAL_PLAYGROUND_PATH` (`{ en: 'Try a change', fr: 'Essayer un changement' }`, `lucideSplit`, `PlaygroundPage`), `EVAL_MONITOR_PATH` (`{ en: 'Monitoring', fr: 'Suivi' }`, `lucideActivity`, `MonitorPage`); each `when: 'evals'` |
| `contributeAgentPanel` | `{ id: 'evals', order: 20, when: 'evals', component: () => import('./components/agent-evals/agent-evals').then((m) => m.AgentEvals) }` |
| `contributeDialog` | `{ id: 'eval-case', when: 'evals', component: … CaseEditor }`, `{ id: 'eval-wand', when: 'evals', component: … WandDialog }`, `{ id: 'eval-attach', when: 'evals', component: … GraderAttach }`, `{ id: 'eval-agent-pick', when: 'evals', component: … AgentPick }` |
| Services | `EvalsDesk`, `WandDesk`, `ExpertView`, `EvalProgress`, `provideEnvironmentInitializer(() => inject(EvalProgress).start())` |

`provide-eval-review.ts` (FE-050): `contributePage({ path: EVAL_REVIEW_PATH, title: { en: 'Reviews', fr: 'Relectures' }, icon: 'lucideClipboardCheck', when: 'evalReview', component: … ReviewPage })` and
`contributeAccountItem({ id: 'eval-review', order: 20, icon: 'lucideClipboardCheck', label: { en: 'Reviews', fr: 'Relectures' }, path: EVAL_REVIEW_PATH, when: 'evalReview', count: () => inject(EvalReviewFacade).waiting })`.

### 1.3 Component tree (evaluations lib)

```
evals-page ─┬ hub-runs        (EvalsPageFacade)
            ├ hub-datasets
            ├ hub-graders
            ├ hub-review
            └ hub-monitoring
agent-evals                   (AgentEvalsFacade)
agent-pick (dialog)           (AgentPickFacade)
dataset-page ─┬ dataset-cases     (DatasetCasesFacade)
              ├ dataset-files     (DatasetFilesFacade)
              ├ dataset-import ─┬ column-map        (ImportFacade)
              │                 └ coordinate-step   (CoordinateFacade)
              ├ dataset-versions  (DatasetPageFacade)
              ├ dataset-candidates (P3, CandidatesFacade)
              └ dataset-lineage    (P3, LineageFacade)
case-editor (dialog)          (CaseEditorFacade)
wizard-page ─┬ wizard-examples   (WizardExamplesFacade + ImportFacade)
             ├ wizard-checks     (WizardChecksFacade)
             │   ├ coordinate-step (extraction)
             │   ├ wizard-golden   (chart; GoldenFacade)
             │   └ wizard-checklist (contract; ChecklistFacade)
             ├ wizard-calibrate  (WizardCalibrateFacade)
             ├ wizard-variants   (WizardRunFacade)
             └ wizard-run        (WizardRunFacade)
run-page ─┬ run-progress      (RunPageFacade)
          ├ run-verdict       (RunPageFacade)
          ├ run-metrics       (RunPageFacade)
          ├ run-breakdown     (RunChartsFacade)
          ├ run-confusion     (RunChartsFacade)
          ├ run-cost          (RunChartsFacade)
          ├ run-fields        (RunFieldsFacade; extraction only)
          ├ run-issues        (P3, RunIssuesFacade)
          ├ run-cases         (RunCasesFacade)
          ├ run-log           (RunLogFacade)
          ├ case-drawer ─┬ case-io        (CaseDrawerFacade)
          │              ├ case-checks
          │              ├ case-extraction (ExtractionViewFacade)
          │              ├ case-chart      (ChartViewFacade)
          │              ├ case-contract   (ContractViewFacade)
          │              ├ case-intents
          │              ├ case-trace
          │              └ case-assess
          └ compare ─┬ compare-verdict (CompareFacade)
                     ├ compare-counts
                     ├ compare-table
                     ├ compare-metadata
                     ├ compare-config  (CompareConfigFacade)
                     └ compare-case    (CompareCaseFacade)
playground-page               (PlaygroundFacade, provides CompareSource)
grader-page ─┬ grader-about   (GraderPageFacade)
             ├ judge-builder  (P3 JudgeBuilderFacade)
             └ judge-align    (P3 AlignFacade)
grader-attach (dialog)        (GraderAttachFacade)
monitor-page ─┬ monitor-alerts (MonitorPageFacade)  P3
wand-dialog ─┬ wand-session-bar (WandFacade)
             ├ wand-diagnosis
             ├ wand-explain
             ├ proposal-card   (row: item = EvalProposalInfo)
             ├ wand-gaps       (P3)
             └ wand-structural (P3)
expert-toggle                 (ExpertView)
```

---

## 2. Screen states and the expert view

### 2.1 States per screen

Each state is drawn with the named piece; the words are keys of §7.

| Screen | Loading | Empty | Error | Partial / special |
|---|---|---|---|---|
| Hub, Runs view | `ui-list-states` `[waiting]` = `<ui-rows-skeleton [count]="5">` | `ui-empty art="compass"` title `hub.noRunsTitle`, line `hub.noRunsLine`, action button `hub.evaluateAgent` | `ui-list-states` failed = `hub.runsUnread`, Try again | unmatched (search/filter): `hub.noRunMatches` + Show everything; a running row shows `ui-meter` and `ui-verdict-badge tone="running"` |
| Hub, Datasets view | `<ui-cards-skeleton [count]="4">` | `ui-empty art="documents"` `datasets.noneTitle` / `datasets.noneLine` | failed `datasets.unread` | unmatched `datasets.noMatches` |
| Hub, Graders view | `<ui-cards-skeleton [count]="6">` | never empty (built-in catalog) | failed `graders.unread` | a grader with `available = false` shows `uiBadge="neutral"` `graders.comingSoon` and its card is `off` |
| Hub, Review view | rows skeleton | `ui-empty art="people"` `review.noneTitle` | failed `review.unread` | — |
| Hub, Monitoring view | cards skeleton | `ui-empty art="compass"` `monitor.noneTitle` / `monitor.noneLine` | failed `monitor.unread` | — |
| Agent panel | `ui-loading compact` | `ui-empty art="compass" compact` `panel.noneTitle` / `panel.noneLine` with button `panel.evaluate` | `panel.unread` + Try again | last run still running: meter + live line |
| Dataset page | `ui-loading art="sheet"` `dataset.loading` | — | `oneThing` state `missing` → `ui-empty art="missing"` `dataset.missing`; `unread` → `ui-empty art="trouble"` `dataset.unread` + Try again | — |
| Dataset cases tab | rows skeleton | `ui-empty art="documents"` `cases.noneTitle` / `cases.noneLine` (buttons: Add an example, Import a file) | failed `cases.unread` | unmatched `cases.noMatches`; candidates exist → line `cases.candidatesWaiting(n)` with a link to tab `candidates` |
| Dataset files tab | rows skeleton | `ui-empty art="documents"` `files.noneTitle` | failed `files.unread` | a captured cassette shows `uiBadge="accent"` `files.captured` |
| Import (dataset and wizard step 1) | `ui-loading art="sheet"` `import.reading` while preview | — (before a file: the file pick) | the request's `detail` in a `<p uiHelp [error]="true">` line; 413 → `import.tooLarge`, 415 → `import.unknownFormat` | `problems` listed per row (first 20) under the preview; extraction → coordinate step |
| Wizard | each step's own; frame shows `ui-loading` until the agent is read | agent missing → `ui-empty art="missing"` `wizard.agentMissing` | step error line `<p uiHelp [error]="true">` | Next disabled until the step is valid (§FE-026 table) |
| Run page | `ui-loading art="chart"` `run.loading` | — | missing → `run.missing`; unread → `run.unread` | queued/preparing/running/finalizing/cancelling: progress header and no summary; `partial` → banner line `run.partialLine`; `budget_exceeded` → `run.budgetCut`; `failed` → `ui-empty art="trouble"` with `run.failedLine(error)`; metric `incomplete` → card muted with `run.incomplete`; `uncalibrated`/`use_with_care` judge → badge `run.uncalibrated` / `run.useWithCare` and line `run.notGating` |
| Run cases table | rows skeleton | `cases.noTrials` | `cases.trialsUnread` | filters active and nothing → `cases.noTrialMatches` + Show everything |
| Case drawer | `ui-loading compact` | — | 410 `evals.bundle_expired` → `drawer.expired(days)`; 403 `evals.holdout_sealed` → `ui-empty art="locked"` `drawer.sealed` | trial errored → `drawer.agentError(kind)` line with the plain sentence of §7.6 |
| Run log | rows skeleton | `log.none` | `log.unread` | — |
| Compare | `ui-loading art="chart"` | — | 422 `evals.compare_dataset_mismatch` → `ui-empty art="trouble"` with the server sentence | warnings shown as a list of `<p uiHelp [error]="true">` lines with `compare.warning.<code>`; `onlyA`/`onlyB` non-empty → `compare.notPaired(n)` |
| Playground | `ui-loading` | agent has no run yet → `play.noBaseline` (the quick check still runs, no compare) | save refused → server sentence | running → progress header reused |
| Grader page | `ui-loading` | — | missing/unread as dataset | judge with κ null → `align.noLabelsYet` |
| Monitor page | `ui-loading art="chart"` | no monitor → `ui-empty` `monitor.noneTitle` + button `monitor.create` | `monitor.unread` | series empty → `ui-empty compact` `monitor.noPoints` |
| Review page | rows skeleton | no queue → `review.noneTitle`; queue done → `review-done` (`ui-empty art="compass"` `review.allDone`) | `review.unread`; 409 `evals.item_reserved` → toast `review.reserved` and next item | — |
| Wand dialog | `ui-loading art="search"` `wand.thinking` while state is `diagnose`/`explain`/`propose` with no result | `wand.nothingFound` when `diagnosis.clusters` is empty | 409/422 server sentence in a `<p uiHelp [error]="true">` line | `stopReason` set → banner `wand.stopped.<reason>`; budget used ≥ 80% → `ui-meter` tone near |

### 2.2 Expert view (D-226)

`ExpertView.expert` (`localStorage['evals.expert']`, default `false`) is toggled by `ak-expert-toggle` in every page
header (a `ui-segmented` with `expert.simple` | `expert.expert`).

| Place | Simple view | Expert view adds |
|---|---|---|
| Run verdict | banner sentence (§7 `verdict.*`) | the line `expert.runStats(passRate, low, high, method, n, passPow3)` e.g. `pass 0.54 [0.35, 0.72] Wilson, n=24` |
| Metric cards | big % and `ui-ci-bar` (no numbers on the bar), threshold tick | the interval as numbers `[35%, 72%]`, `missingShare`, `status`, κ |
| Run header | — | fingerprint (8 chars), dataset version, seed, design effect, effective n, MDE |
| Breakdown chart | bars + whiskers | n per group in the axis label (always) and the CI numbers in the tooltip |
| Cases table | columns Example, Result, Checks, Time, Cost | adds columns Role (`train`/`dev`/`holdout`), Cluster, Score |
| Case drawer | checks with reasons | raw score values, judge samples JSON (`mca-aiw-text-view` with `prettyJson`), the trace bundle JSON |
| Compare verdict | sentence and forest plot | `expert.pairedStats(diff, low, high, test, p, n)` e.g. `Δ +37.5 pts [+12.5, +58.3], McNemar p = 0.012, n = 24` and per metric p / p adjusted / correction |
| Dataset cases | Example, Expected, Tags, Source, Quick | Role column, cluster column, expectation JSON in the case editor |
| Wizard step 2 | checks as sentences | the grader spec list as YAML (`mca-aiw-text-view`), grader ids |
| Run page actions | — | "Export JSONL" (`R.exportBundle$`), "Download CSV" (cases table rows), "Download JSON" (summary) |
| Wand proposal | expected impact sentence | p-value, correction, candidates tried, raw diff |

Simple view never shows a p-value, a CI number, a role, YAML or JSON (D-226). The spec of every facade that builds
words asserts both views (FE-040).

---
## 3. P1 — data contract

### FE-001 — Feature flags and the agent's current version

- **Goal:** the catalog's `evals` and `evalReview` flags reach `FeatureFlags`; `UserAgent` carries `currentVersion`.
- **Phase:** P1. **Depends on:** nothing.
- **Files:**
  - `TK/src/models/config.models.ts` → in `interface Features`, after `skillStore`, add:
    ```ts
      /** Agent evaluation (`evals.enabled` and `user_agents.enabled`): the `/v1/evals` routes (D-008). */
      readonly evals?: boolean;
      /** Review queues for domain experts (`evals.review_enabled`): the `/v1/evals/review-queues` routes (D-008). */
      readonly evalReview?: boolean;
    ```
  - `TK/src/models/agent.models.ts` → in `interface UserAgent`, after `templateGone`, add
    `  /** The published version the agent runs (03 §2.16); 0 before the first save of a version. */` and
    `  readonly currentVersion: number;`. Fix every object literal typed `UserAgent` in specs of both libraries by
    adding `currentVersion: 1` (find them with `grep -rln "templateGone:" libs --include=*.spec.ts`).
- **Tests:** `CORE/flags/feature-flags.spec.ts` (create if absent) — `it('turns evals on when the catalog says so')`:
  provide `ConfigFacade` with `features = signal({ …minimal Features…, evals: true })`, `collabDocuments = signal([])`;
  assert `TestBed.inject(FeatureFlags).enabled('evals')()` is `true` and `enabled('evalReview')()` is `false`.
- **Acceptance:** `yarn jest -c libs/copilot/jest.config.ts libs/copilot/core/core/src/lib/flags`; `make front-check`.
- **Done when:** `FlagName` accepts `'evals'` and `'evalReview'` (it is `keyof Features`).

### FE-002 — Wire models

- **Goal:** every interface and vocabulary of 03 §1.2 and §2 exists on the front with the exact names and fields.
- **Phase:** P1. **Depends on:** FE-001.
- **Files** (D-025; each ≤ 300 lines; content = the TypeScript blocks of 03 copied verbatim, in the order 03 shows
  them, each file starting with a one-line `/** … */` doc comment saying what it holds):

| File (`TK/src/models/`) | Holds (03 section) |
|---|---|
| `eval-vocab.models.ts` | §1.2, every `export type Eval…` |
| `eval-run.models.ts` | §2.1 (`EvalEstimate`, `EvalHistogram`, `EvalJobAccepted`, `EvalBulkResult`) and §2.8 (`EvalRunBody` … `EvalRunsResponse`) |
| `eval-dataset.models.ts` | §2.2, §2.3, §2.4 |
| `eval-case.models.ts` | §2.5 |
| `eval-expect.models.ts` | §2.6 first block (`EvalFieldExpectation` … `EvalCostLatencyExpectation`) |
| `eval-expect-docs.models.ts` | §2.6 second block (`EvalChartSeries` … `EvalContractExpectation`, and `export type EvalExpectation = …`) |
| `eval-grader.models.ts` | §2.7 |
| `eval-trial.models.ts` | §2.9 |
| `eval-compare.models.ts` | §2.10 |
| `eval-monitor.models.ts` | §2.11 and §2.12 |
| `eval-review.models.ts` | §2.13 |
| `eval-wand.models.ts` | §2.14 |
| `eval-bundle.models.ts` | §2.15 |
| `agent.models.ts` (existing) | §2.16 appended at the end |

  - Imports: each file imports the types it names from its siblings with one `import type { … } from './eval-x.models';`
    line per sibling, names alphabetical (03 §0.2); JSON types from `@mca/ai-toolkit/core`; `SessionTurn` from
    `./session.models`. Cycles are type-only and allowed by madge (`import type` is erased); if
    `yarn madge --circular` reports one, move the offending `import type` to the end of the import block — never
    merge files.
  - `TK/src/models/index.ts`: append, in this order, `export * from './eval-vocab.models';` and one line for each
    file of the table above (vocab, run, dataset, case, expect, expect-docs, grader, trial, compare, monitor, review,
    wand, bundle).
  - `TK/src/models/app-events.ts`: add `import { EvalAlertEvent, EvalChangedEvent, EvalProgressEvent, EvalRunSettledEvent } from './eval-monitor.models';`
    and, at the end of `AppEventPayloadMap`, the four entries:
    ```ts
      /** A run moved: counts, spend, the last answer (throttled, 03 §7.1). */
      eval_progress: EvalProgressEvent;
      /** A run ended: its status and headline (once per run). */
      eval_run_settled: EvalRunSettledEvent;
      /** A monitor's alert fired. */
      eval_alert: EvalAlertEvent;
      /** An eval job ended (insights, align, synth, augment, capture, pairwise, wand). */
      evals_changed: EvalChangedEvent;
    ```
  - `TK/src/features/evals/eval-asks.ts` (NEW; front-only query shapes, not paired):
    ```ts
    import type { EvalBoxConvention, EvalCaseRole, EvalCaseSource, EvalCaseStatus, EvalColumnMapping, EvalRunPurpose, EvalRunStatus, EvalTrialOutcome } from '../../models';

    export interface EvalDatasetsAsk { readonly agentId?: string; readonly q?: string; }
    export interface EvalCasesAsk {
      readonly status?: EvalCaseStatus; readonly quick?: boolean; readonly role?: EvalCaseRole; readonly tag?: string;
      readonly source?: EvalCaseSource; readonly q?: string;
    }
    export interface EvalVersionCasesAsk { readonly role?: EvalCaseRole; readonly quick?: boolean; readonly tag?: string; }
    export interface EvalRunsAsk { readonly agentId?: string; readonly datasetId?: string; readonly status?: EvalRunStatus; readonly purpose?: EvalRunPurpose; }
    export interface EvalTrialsAsk {
      readonly outcome?: EvalTrialOutcome; readonly grader?: string; readonly passed?: boolean; readonly tag?: string;
      readonly cluster?: string; readonly caseId?: string;
    }
    export interface EvalPreviewOptions { readonly datasetId?: string; readonly convention?: EvalBoxConvention | null; readonly mapping?: EvalColumnMapping | null; }
    export interface EvalCompareOptions { readonly metric?: string; readonly margin?: number | null; }
    /** Query params of an ask: only the keys set, booleans as 'true'/'false'. */
    export function askParams(ask: object): Record<string, string> {
      return Object.fromEntries(Object.entries(ask).filter(([, v]) => v !== undefined && v !== null && v !== '').map(([k, v]) => [k, String(v)]));
    }
    ```
- **Tests:**
  - `TK/src/models/eval-models.spec.ts`: `it('types a full extraction case')` builds an `EvalCaseInfo` literal with an
    `EvalExtractionExpectation` (compile-time check; asserts `expectations[0].kind === 'extraction'`);
    `it('narrows the expectation union by kind')` uses a `switch (e.kind)` with all 18 cases and a `never` default.
  - `TK/src/features/evals/eval-asks.spec.ts`: `askParams({ quick: true, role: 'dev', tag: '' })` equals
    `{ quick: 'true', role: 'dev' }`.
- **Acceptance:** `make front-check`; after the backend P1 models exist, `make docs-check` prints `… pairs, 0 differ`.
- **Done when:** `import { EvalRunInfo, EvalVerdictOutcome } from '@mca/ai-toolkit/backend'` compiles in a copilot lib.

### FE-003 — `EvalsApiClient`

- **Goal:** one client for datasets, cases, imports, fixtures, generation, graders, judges, agent versions (D-037).
- **Phase:** P1. **Depends on:** FE-002.
- **File:** `TK/src/core/api/evals-client.ts`, built like `schedules-client.ts` (`private readonly http = inject(HttpClient);`
  `private readonly to = apiPath();`, segments through the `path` tag). Every method below, with its URL (relative to
  `apiBase`; the backend's `/v1` is the proxy's), its HTTP verb, and what it returns. Paged methods use
  `{ params: { ...askParams(ask), ...pageParams(page) }, observe: 'response' }` and
  `map((r) => readPage(r, EMPTY)), map((read) => ({ ...read, body: read.body.<listKey> }))`, returning
  `Observable<Paged<readonly T[]>>` so a `PagedList` takes them as a `PageReader`.

| # (03 §5) | Method signature | Verb and URL | Body / params | Returns |
|---|---|---|---|---|
| 1 | `datasetsPage$(ask: EvalDatasetsAsk, page: PageQuery): Observable<Paged<readonly EvalDatasetInfo[]>>` | GET `/evals/datasets` | `askParams(ask)` + page | body key `datasets` |
| 1 | `datasets$(ask: EvalDatasetsAsk = {}): Observable<readonly EvalDatasetInfo[]>` | GET `/evals/datasets` | `askParams(ask)`, `limit=100` | `answer.datasets` |
| 2 | `createDataset$(body: EvalDatasetBody): Observable<EvalDatasetInfo>` | POST `/evals/datasets` | body | as is |
| 3 | `dataset$(datasetId: string): Observable<EvalDatasetInfo>` | GET `/evals/datasets/${datasetId}` | — | as is |
| 4 | `updateDataset$(datasetId: string, patch: EvalDatasetPatch): Observable<EvalDatasetInfo>` | PATCH same | patch | as is |
| 5 | `deleteDataset$(datasetId: string): Observable<void>` | DELETE same | — | void |
| 6 | `versions$(datasetId: string): Observable<readonly EvalDatasetVersionInfo[]>` | GET `…/${datasetId}/versions` | — | `answer.versions` |
| 7 | `tagVersion$(datasetId: string, version: number, body: EvalVersionTagBody): Observable<EvalDatasetVersionInfo>` | PUT `…/versions/${version}/tag` | body | as is |
| 8 | `versionCasesPage$(datasetId: string, version: number, ask: EvalVersionCasesAsk, page: PageQuery): Observable<Paged<readonly EvalCaseInfo[]>>` | GET `…/versions/${version}/cases` | ask + page | key `cases` |
| 9 | `casesPage$(datasetId: string, ask: EvalCasesAsk, page: PageQuery): Observable<Paged<readonly EvalCaseInfo[]>>` | GET `…/${datasetId}/cases` | ask + page | key `cases` |
| 10 | `addCases$(datasetId: string, body: EvalCasesBody): Observable<readonly EvalCaseInfo[]>` | POST `…/cases` | body | `answer.cases` |
| 11 | `bulkCases$(datasetId: string, body: EvalCasesBulkBody): Observable<EvalBulkResult>` | POST `…/cases/bulk` | body | as is |
| 12 | `updateCase$(datasetId: string, caseId: string, patch: EvalCasePatch): Observable<EvalCaseInfo>` | PATCH `…/cases/${caseId}` | patch | as is |
| 13 | `deleteCase$(datasetId: string, caseId: string): Observable<void>` | DELETE `…/cases/${caseId}` | — | void |
| 14 | `resampleQuick$(datasetId: string, body: EvalQuickBody): Observable<EvalDatasetInfo>` | POST `…/quick` | body | as is |
| 15 | `previewImport$(file: File, opts: EvalPreviewOptions = {}): Observable<EvalImportPreview>` | POST `/evals/imports/preview` | `FormData`: `file`; `datasetId` when set; `convention` when non-null; `mapping` = `JSON.stringify(mapping)` when non-null | as is |
| 16 | `importCases$(datasetId: string, file: File, mapping: EvalColumnMapping): Observable<EvalImportResult>` | POST `…/${datasetId}/imports` | `FormData`: `file`, `mapping` (JSON text) | as is |
| 17 | `fromFeedback$(datasetId: string, body: EvalFromFeedbackBody): Observable<EvalImportResult>` | POST `…/from-feedback` | body | as is |
| 18 | `fromSessions$(datasetId: string, body: EvalFromSessionsBody): Observable<EvalImportResult>` | POST `…/from-sessions` | body | as is |
| 19 | `fixtures$(datasetId: string): Observable<readonly EvalFixtureInfo[]>` | GET `…/fixtures` | — | `answer.fixtures` |
| 20 | `addFixture$(datasetId: string, file: File, kind: EvalFixtureKind, name: string, preparsed = false): Observable<EvalFixtureInfo>` | POST `…/fixtures` | `FormData`: `file`, `kind`, `name`, `preparsed` (`'true'`/`'false'`) | as is |
| 21 | `deleteFixture$(datasetId: string, fixtureId: string): Observable<void>` | DELETE `…/fixtures/${fixtureId}` | — | void |
| 22 | `fixtureBlob$(datasetId: string, fixtureId: string): Observable<Blob>` | GET `…/fixtures/${fixtureId}/content` | `responseType: 'blob'` | Blob |
| 23 | `capture$(datasetId: string, body: EvalCaptureBody): Observable<EvalJobAccepted>` | POST `…/capture` | body | as is |
| 24 | `suggest$(datasetId: string): Observable<EvalGraderSuggestions>` | POST `…/suggest` | `{}` | as is |
| 25 | `augment$(datasetId: string, body: EvalAugmentBody): Observable<EvalJobAccepted>` | POST `…/augment` | body | as is |
| 26 | `synth$(datasetId: string, body: EvalSynthBody): Observable<EvalJobAccepted>` | POST `…/synth` | body | as is |
| 27 | `refreshHoldout$(datasetId: string, body: EvalHoldoutRefreshBody): Observable<EvalDatasetInfo>` | POST `…/holdout/refresh` | body | as is |
| 28 | `graders$(): Observable<EvalGraderCatalog>` | GET `/evals/graders` | — | as is |
| 29 | `judges$(): Observable<readonly EvalJudgeInfo[]>` | GET `/evals/judges` | — | `answer.judges` |
| 30 | `createJudge$(body: EvalJudgeBody): Observable<EvalJudgeInfo>` | POST `/evals/judges` | body | as is |
| 31 | `judge$(judgeId: string): Observable<EvalJudgeInfo>` | GET `/evals/judges/${judgeId}` | — | as is |
| 32 | `updateJudge$(judgeId: string, patch: EvalJudgePatch): Observable<EvalJudgeInfo>` | PATCH same | patch | as is |
| 33 | `deleteJudge$(judgeId: string): Observable<void>` | DELETE same | — | void |
| 34 | `align$(judgeId: string, body: EvalAlignBody): Observable<EvalJobAccepted>` | POST `/evals/judges/${judgeId}/align` | body | as is |
| 90 | `agentVersions$(agentId: string): Observable<AgentVersionsResponse>` | GET `/agents/${agentId}/versions` | — | as is |
| 91 | `saveDraft$(agentId: string, patch: AgentPatch): Observable<AgentVersionInfo>` | PUT `/agents/${agentId}/versions/draft` | patch | as is |
| 92 | `discardDraft$(agentId: string): Observable<void>` | DELETE `/agents/${agentId}/versions/draft` | — | void |
| 93 | `publishDraft$(agentId: string): Observable<UserAgent>` | POST `/agents/${agentId}/versions/draft/publish` | `{}` | as is |
| 94 | `agentVersion$(agentId: string, version: number): Observable<AgentVersionInfo>` | GET `/agents/${agentId}/versions/${version}` | — | as is |
| 95 | `restoreVersion$(agentId: string, version: number): Observable<UserAgent>` | POST `/agents/${agentId}/versions/${version}/restore` | `{}` | as is |

  The table's `datasets$` (non-paged, limit 100) is the reader of `EvalsFacade`'s dataset `ReadList`.
  Note: 03 §5 names the agent model of rows 93/95 `AgentInfo`; the front's name of that model is `UserAgent`.
- **Register:** `TK/src/core/provide.ts` → `API_CLIENTS` gains `EvalsApiClient, EvalRunsApiClient, EvalWandApiClient`
  (one line, after `ExportApiClient`); `TK/public-api.ts` gains
  `export { EvalsApiClient } from './src/core/api/evals-client';` (and the two others in FE-004/005) and
  `export * from './src/features/evals/eval-asks';`.
- **Tests:** `TK/src/core/api/evals-client.spec.ts` (copy the setup of `resource-clients.spec.ts`:
  `provideHttpClient()`, `provideHttpClientTesting()`, `{ provide: AI_TOOLKIT_BACKEND_CONFIG, useValue: { apiBase: '/api' } }`):
  - `it('encodes ids as one segment')`: `dataset$('a/b')` requests `/api/evals/datasets/a%2Fb`.
  - `it('reads a page of cases with its headers')`: `casesPage$('d1', { quick: true }, { limit: 50 })` requests
    `/api/evals/datasets/d1/cases?quick=true&limit=50`; flush `{ cases: [CASE] }` with headers `X-Next-Cursor: c2`,
    `X-Total-Count: 120`; assert `{ body: [CASE], next: 'c2', total: 120 }`.
  - `it('posts an import preview as multipart')`: the request body is a `FormData` with `file`, `datasetId`,
    `convention` = `pdf_points_bottom_left`, and no `mapping` key when none is given.
  - `it('reads a fixture as a blob')`: `request.responseType === 'blob'`.
  - `it('saves a draft with PUT')`, `it('publishes the draft')`: verbs and URLs of rows 91, 93.
  - one `it` per remaining row asserting verb and URL (table-driven: an array of `[name, call, verb, url]`).
- **Acceptance:** `yarn jest -c libs/ai-toolkit/jest.config.ts libs/ai-toolkit/backend/src/core/api/evals-client.spec.ts`; `make front-check`.
- **Done when:** the file is ≤ 300 lines with every row of the table on `EvalsApiClient` (03 fixes them there). Keep
  each method's doc comment to one line; put the private helpers `form(fields: Record<string, string | Blob>): FormData`
  and `listOf<T>(key)` at the end of the file.

### FE-004 — `EvalRunsApiClient`

- **Phase:** P1. **Depends on:** FE-002. **File:** `TK/src/core/api/eval-runs-client.ts`.

| # | Method signature | Verb and URL | Notes |
|---|---|---|---|
| 35 | `estimate$(body: EvalRunBody): Observable<EvalCostEstimate>` | POST `/evals/runs/estimate` | |
| 36 | `startRun$(body: EvalRunBody): Observable<EvalRunInfo>` | POST `/evals/runs` | |
| 37 | `runsPage$(ask: EvalRunsAsk, page: PageQuery): Observable<Paged<readonly EvalRunInfo[]>>` | GET `/evals/runs` | key `runs` |
| 37 | `runs$(ask: EvalRunsAsk = {}): Observable<readonly EvalRunInfo[]>` | GET `/evals/runs` | `limit=50`, `answer.runs` |
| 38 | `run$(runId: string): Observable<EvalRunInfo>` | GET `/evals/runs/${runId}` | |
| 39 | `cancelRun$(runId: string): Observable<EvalRunInfo>` | POST `/evals/runs/${runId}/cancel` | body `{}` |
| 40 | `runLog$(runId: string): Observable<readonly EvalRunEventInfo[]>` | GET `/evals/runs/${runId}/log` | `answer.events` |
| 41 | `exportBundle$(runId: string): Observable<Blob>` | GET `/evals/runs/${runId}/bundle.jsonl` | `responseType: 'blob'` |
| 43 | `trialsPage$(runId: string, ask: EvalTrialsAsk, page: PageQuery): Observable<Paged<readonly EvalTrialInfo[]>>` | GET `/evals/runs/${runId}/trials` | key `trials` |
| 44 | `trial$(runId: string, trialId: string): Observable<EvalTrialInfo>` | GET `…/trials/${trialId}` | |
| 45 | `trialTurns$(runId: string, trialId: string): Observable<EvalTrialTurns>` | GET `…/trials/${trialId}/turns` | |
| 46 | `bundle$(runId: string, trialId: string): Observable<EvalTraceBundle>` | GET `…/trials/${trialId}/bundle` | |
| 47 | `artifactBlob$(runId: string, trialId: string, name: string): Observable<Blob>` | GET `…/trials/${trialId}/artifacts/${name}` | blob |
| 48 | `rate$(runId: string, trialId: string, body: EvalHumanRatingBody): Observable<EvalScoreInfo>` | POST `…/trials/${trialId}/rating` | |
| 49 | `compare$(a: string, b: string, opts: EvalCompareOptions = {}): Observable<EvalCompareResponse>` | GET `/evals/compare` | params `a`, `b`, `metric` when set, `margin` when non-null |
| 50 | `pairwise$(body: EvalPairwiseBody): Observable<EvalJobAccepted>` | POST `/evals/compare/pairwise` | |
| 51 | `insights$(runId: string): Observable<EvalInsightsResponse>` | GET `/evals/runs/${runId}/insights` | |
| 52 | `startInsights$(runId: string): Observable<EvalJobAccepted>` | POST `/evals/runs/${runId}/insights` | body `{}` |
| 53 | `monitors$(agentId: string): Observable<readonly EvalMonitorInfo[]>` | GET `/evals/monitors` | param `agentId`; `answer.monitors` |
| 54 | `createMonitor$(body: EvalMonitorBody): Observable<EvalMonitorInfo>` | POST `/evals/monitors` | |
| 55 | `monitor$(monitorId: string): Observable<EvalMonitorInfo>` | GET `/evals/monitors/${monitorId}` | |
| 56 | `updateMonitor$(monitorId: string, patch: EvalMonitorPatch): Observable<EvalMonitorInfo>` | PATCH same | |
| 57 | `deleteMonitor$(monitorId: string): Observable<void>` | DELETE same | |
| 58 | `series$(monitorId: string, grader = 'pass_rate', days: 7 \| 30 \| 90 = 30): Observable<EvalMonitorSeries>` | GET `…/${monitorId}/series` | params `grader`, `days` |
| 59 | `alerts$(monitorId: string): Observable<readonly EvalAlertInfo[]>` | GET `…/${monitorId}/alerts` | `answer.alerts` |
| 60 | `updateAlert$(alertId: string, patch: EvalAlertPatch): Observable<EvalAlertInfo>` | PATCH `/evals/alerts/${alertId}` | |

- **Tests:** `TK/src/core/api/eval-runs-client.spec.ts`: `it('asks a compare with its margin')` →
  `/api/evals/compare?a=r1&b=r2&metric=pass_rate&margin=0.05`; `it('omits a null margin')`; `it('reads the trials of a run a page at a time')`;
  `it('downloads the bundle as a blob')`; table-driven verb/URL check of every row.
- **Acceptance:** as FE-003.

### FE-005 — `EvalWandApiClient`

- **Phase:** P1 (methods of P2/P3 routes exist from P1; the server answers 404 until built). **Depends on:** FE-002.
- **File:** `TK/src/core/api/eval-wand-client.ts`.

| # | Method signature | Verb and URL | Notes |
|---|---|---|---|
| 61 | `queues$(): Observable<readonly EvalReviewQueueInfo[]>` | GET `/evals/review-queues` | `answer.queues` |
| 62 | `createQueue$(body: EvalReviewQueueBody): Observable<EvalReviewQueueInfo>` | POST `/evals/review-queues` | |
| 63 | `queue$(queueId: string): Observable<EvalReviewQueueInfo>` | GET `/evals/review-queues/${queueId}` | |
| 64 | `deleteQueue$(queueId: string): Observable<void>` | DELETE same | |
| 65 | `nextItem$(queueId: string): Observable<EvalReviewItemInfo \| null>` | POST `…/${queueId}/next` | `observe: 'response'`; status 204 → `null`, else `body` |
| 66 | `decide$(queueId: string, itemId: string, body: EvalReviewDecision): Observable<EvalReviewItemInfo>` | POST `…/${queueId}/items/${itemId}/decision` | |
| 71 | `diagnose$(body: EvalDiagnoseBody): Observable<EvalJobAccepted>` | POST `/evals/wand/diagnose` | |
| 72 | `explain$(body: EvalExplainBody): Observable<EvalJobAccepted>` | POST `/evals/wand/explain` | |
| 73 | `sessions$(agentId: string): Observable<readonly EvalWandSessionInfo[]>` | GET `/evals/wand/sessions` | param `agentId`; `answer.sessions` |
| 74 | `session$(wandId: string): Observable<EvalWandSessionInfo>` | GET `/evals/wand/sessions/${wandId}` | |
| 75 | `proposal$(proposalId: string): Observable<EvalProposalInfo>` | GET `/evals/wand/proposals/${proposalId}` | |
| 76 | `tryProposal$(proposalId: string): Observable<EvalProposalInfo>` | POST `…/proposals/${proposalId}/try` | body `{}` |
| 77 | `reject$(proposalId: string, body: EvalRejectBody): Observable<EvalProposalInfo>` | POST `…/reject` | |
| 78 | `propose$(wandId: string, body: EvalProposeBody): Observable<EvalJobAccepted>` | POST `/evals/wand/sessions/${wandId}/propose` | |
| 79 | `findGaps$(body: EvalGapsBody): Observable<EvalJobAccepted>` | POST `/evals/wand/gaps` | |
| 80 | `alignJudge$(body: EvalWandAlignBody): Observable<EvalJobAccepted>` | POST `/evals/wand/align` | |
| 81 | `structural$(body: EvalStructuralBody): Observable<EvalJobAccepted>` | POST `/evals/wand/structural` | |
| 82 | `confirm$(proposalId: string, body: EvalConfirmBody): Observable<EvalHoldoutLookInfo>` | POST `…/proposals/${proposalId}/confirm` | |
| 83 | `apply$(proposalId: string, body: EvalApplyBody): Observable<EvalProposalInfo>` | POST `…/apply` | |
| 84 | `unseal$(proposalId: string): Observable<EvalCompareResponse>` | POST `…/unseal` | body `{}` |
| 85 | `looks$(datasetId: string): Observable<readonly EvalHoldoutLookInfo[]>` | GET `/evals/wand/looks` | param `datasetId`; `answer.looks` |

- **Tests:** `TK/src/core/api/eval-wand-client.spec.ts`: `it('reads no item when the queue is done')` (flush status
  204 → emits `null`); `it('confirms with its margin')`; table-driven verbs/URLs.
- **Acceptance:** as FE-003.

### FE-006 — `EVAL_PROGRESS_SOURCE` and `EvalsFacade`

- **Goal:** the shared eval state of the app: datasets, recent runs, the grader catalog, judges, live progress and
  settled runs (D-221, D-222).
- **Phase:** P1. **Depends on:** FE-003, FE-004, FE-009 (`evalsUnread`).
- **Files:**
  - `TK/src/features/evals/eval-progress-source.ts`:
    ```ts
    import { inject, InjectionToken } from '@angular/core';
    import { Observable } from 'rxjs';
    import type { EvalProgressEvent } from '../../models/eval-monitor.models';
    import { EventsFacade } from '../connection/events.facade';

    /**
     * Where live progress of runs comes from (D-222): the user's app-event stream by default; a demo provides its own
     * stream (07 MK-008). The run page follows only this; it never polls.
     */
    export const EVAL_PROGRESS_SOURCE = new InjectionToken<Observable<EvalProgressEvent>>('eval-progress-source', {
      factory: () => inject(EventsFacade).onApp('eval_progress'),
    });
    ```
  - `TK/src/features/evals/evals.facade.ts` — the full class:
    ```ts
    @Injectable()
    export class EvalsFacade {
      private readonly api = inject(EvalsApiClient);
      private readonly runsApi = inject(EvalRunsApiClient);
      private readonly m = injectBackendMessages();
      private readonly datasetList = new ReadList<EvalDatasetInfo>(() => this.api.datasets$(), (d) => d.datasetId, () => this.m().failures.evalsUnread);
      private readonly runList = new ReadList<EvalRunInfo>(() => this.runsApi.runs$(), (r) => r.runId, () => this.m().failures.evalsUnread);
      private readonly judgeList = new ReadList<EvalJudgeInfo>(() => this.api.judges$(), (j) => j.judgeId, () => this.m().failures.evalsUnread);
      private readonly catalogHeld = signal<EvalGraderCatalog | null>(null);
      private readonly catalogRead = new ReadOnce(() => this.api.graders$(), (read) => this.catalogHeld.set(read));
      private readonly progressHeld = signal<Readonly<Record<string, EvalProgressEvent>>>({});
      private readonly settledSubject = new Subject<string>();
      private readonly changedSubject = new Subject<EvalChangedEvent>();

      /** The reader's datasets (whole list, first 100). */
      readonly datasets: Signal<readonly EvalDatasetInfo[]> = this.datasetList.items;
      readonly datasetsStatus: Signal<Status> = this.datasetList.status;
      /** The reader's 50 latest runs, newest first. */
      readonly runs: Signal<readonly EvalRunInfo[]> = this.runList.items;
      readonly runsStatus: Signal<Status> = this.runList.status;
      readonly judges: Signal<readonly EvalJudgeInfo[]> = this.judgeList.items;
      readonly judgesStatus: Signal<Status> = this.judgeList.status;
      /** The grader catalog; null until read. */
      readonly catalog: Signal<EvalGraderCatalog | null> = this.catalogHeld.asReadonly();
      /** The latest progress event of each run heard of since the app started, by run id. */
      readonly progress: Signal<Readonly<Record<string, EvalProgressEvent>>> = this.progressHeld.asReadonly();
      /** Every progress event, as heard (EVAL_PROGRESS_SOURCE). */
      readonly progress$: Observable<EvalProgressEvent>;
      /** The id of a run that settled — from `eval_run_settled`, or from a progress event whose status is settled; once per run. */
      readonly settled$: Observable<string> = this.settledSubject.asObservable();
      /** An eval job ended (`evals_changed`). */
      readonly changed$: Observable<EvalChangedEvent> = this.changedSubject.asObservable();

      constructor() { /* see behaviour 1–5 */ }

      loadDatasets(): void;            // datasetList.load() first time, again() after
      loadRuns(): void;                // same for runList
      loadJudges(): void;              // same for judgeList
      loadCatalog(): void;             // catalogRead.load()
      dataset(datasetId: string): Signal<EvalDatasetInfo | null>;   // datasetList.one
      run(runId: string): Signal<EvalRunInfo | null>;               // runList.one
      judge(judgeId: string): Signal<EvalJudgeInfo | null>;         // judgeList.one
      catalogItem(graderId: string): Signal<EvalGraderCatalogItem | null>;
      progressOf(runId: string): Signal<EvalProgressEvent | null>;  // computed over progressHeld
      keepDataset(dataset: EvalDatasetInfo): void;   // datasetList.keep
      dropDataset(datasetId: string): void;          // datasetList.drop
      keepRun(run: EvalRunInfo): void;               // runList.lead (newest first)
      keepJudge(judge: EvalJudgeInfo): void;
      dropJudge(judgeId: string): void;
      readDataset$(datasetId: string): Observable<EvalDatasetInfo>;  // api.dataset$ + tap(keepDataset)
      readRun$(runId: string): Observable<EvalRunInfo>;              // runsApi.run$ + tap(keepRun)
      readJudge$(judgeId: string): Observable<EvalJudgeInfo>;        // api.judge$ + tap(keepJudge)
      /** Paged lists a page keeps for as long as it shows them (size = 50, D-228). */
      datasetsList(): PagedList<EvalDatasetInfo, EvalDatasetsAsk>;
      casesList(datasetId: Signal<string>): PagedList<EvalCaseInfo, EvalCasesAsk>;
      runsList(): PagedList<EvalRunInfo, EvalRunsAsk>;
      trialsList(runId: Signal<string>): PagedList<EvalTrialInfo, EvalTrialsAsk>;
    }
    ```
    Behaviour:
    1. `progress$ = inject(EVAL_PROGRESS_SOURCE).pipe(share())`. The constructor subscribes once with
       `takeUntilDestroyed()`: each event sets `progressHeld[event.runId] = event`, and
       `runList.change((r) => r.runId === e.runId ? { ...r, status: e.status, done: e.done, total: e.total, passed: e.passed, failed: e.failed, errored: e.errored, spentUsd: e.spentUsd, shardsDone: e.shardsDone, shardsTotal: e.shardsTotal } : r)`;
       when `e.status` is settled (`cancelled | succeeded | failed | budget_exceeded`) it calls `settle(e.runId)`.
    2. `events.onApp('eval_run_settled')` → `settle(e.runId)`.
    3. `settle(runId)` (private): when `runId` is not in a private `Set<string>` of settled ids, add it, call
       `readRun$(runId).subscribe()` (the summary arrives), and `settledSubject.next(runId)`.
    4. `events.onApp('evals_changed')` → `changedSubject.next(e)`; when `e.kind === 'dataset'` or `'fixtures'`:
       `datasetList.again()`; when `'judge'`: `judgeList.again()`.
    5. `events.connected$` → `datasetList.again(); runList.again(); judgeList.again();` (verbatim of `SchedulesFacade`).
    - The `PagedList` page size is the constant `EVAL_PAGE_SIZE = 50` exported from the same file.
    - `casesList(datasetId)` reads `(ask, page) => this.api.casesPage$(datasetId(), ask, page)`; `trialsList(runId)`
      likewise.
- **Register:** `FACADES` in `TK/src/core/provide.ts` gains `EvalsFacade, EvalReviewFacade, EvalMonitorFacade` (one
  line after `ExportFacade`); `TK/public-api.ts` gains
  `export { EVAL_PAGE_SIZE, EvalsFacade } from './src/features/evals/evals.facade';` and
  `export { EVAL_PROGRESS_SOURCE } from './src/features/evals/eval-progress-source';`.
- **Tests:** `TK/src/features/evals/evals.facade.spec.ts` (copy `schedules.facade.spec.ts`: `EventsFacade` stubbed with
  `onApp: (t) => subjects[t]`, `connected$: Subject`; `{ provide: EVAL_PROGRESS_SOURCE, useValue: progress }` where
  `progress` is a `Subject<EvalProgressEvent>`):
  - `it('moves a listed run with a progress event, with no read')`: load runs (flush one queued run), push
    `{ runId: 'r1', status: 'running', done: 3, total: 24, … }`; `runs()[0].done === 3`; `httpMock.expectNone(...)`.
  - `it('reads a run once when it settles, from either source')`: push progress with `status: 'succeeded'` then
    an `eval_run_settled` for the same run; exactly one GET `/api/evals/runs/r1`; `settled$` emitted `['r1']`.
  - `it('re-reads the datasets when a dataset job ends')`: `evals_changed` `{ kind: 'dataset' }` → GET datasets.
  - `it('re-reads everything when the stream comes back')`.
  - `it('keeps the newest run first')`: `keepRun` of a new run puts it at index 0.
- **Acceptance:** `yarn jest -c libs/ai-toolkit/jest.config.ts libs/ai-toolkit/backend/src/features/evals`; `make front-check`.
- **Done when:** a pushed progress event updates `runs()` with no HTTP call.

### FE-007 — `EvalReviewFacade` and `EvalMonitorFacade`

- **Phase:** P1 (data layer; screens in P3). **Depends on:** FE-005, FE-006.
- **Files:**
  - `TK/src/features/evals/eval-review.facade.ts`:
    ```ts
    @Injectable()
    export class EvalReviewFacade {
      private readonly api = inject(EvalWandApiClient);
      private readonly m = injectBackendMessages();
      private readonly list = new ReadList<EvalReviewQueueInfo>(() => this.api.queues$(), (q) => q.queueId, () => this.m().failures.evalsUnread);
      readonly queues: Signal<readonly EvalReviewQueueInfo[]> = this.list.items;
      readonly status: Signal<Status> = this.list.status;
      /** Items waiting for the reader across their queues: Σ (total − done). */
      readonly waiting: Signal<number> = computed(() => this.queues().reduce((n, q) => n + Math.max(q.total - q.done, 0), 0));
      load(): void;                                           // first load, then again()
      queue(queueId: string): Signal<EvalReviewQueueInfo | null>;
      readQueue$(queueId: string): Observable<EvalReviewQueueInfo>;          // tap(keep)
      create$(body: EvalReviewQueueBody): Observable<EvalReviewQueueInfo>;    // tap(keep)
      remove$(queueId: string): Observable<void>;                             // tap(drop)
      next$(queueId: string): Observable<EvalReviewItemInfo | null>;
      decide$(queueId: string, itemId: string, body: EvalReviewDecision): Observable<EvalReviewItemInfo>; // then readQueue$ (done count)
    }
    ```
    The constructor follows `connected$` → `list.again()` and, when `FeatureFlags`-independent, nothing else (the
    account chip calls `load()` through its count factory: `count: () => { const f = inject(EvalReviewFacade); f.load(); return f.waiting; }`).
  - `TK/src/features/evals/eval-monitor.facade.ts`:
    ```ts
    @Injectable()
    export class EvalMonitorFacade {
      private readonly api = inject(EvalRunsApiClient);
      private readonly alertSubject = new Subject<EvalAlertEvent>();
      /** A monitor's alert fired (`eval_alert`). */
      readonly alert$: Observable<EvalAlertEvent> = this.alertSubject.asObservable();
      constructor() { inject(EventsFacade).onApp('eval_alert').pipe(takeUntilDestroyed()).subscribe((e) => this.alertSubject.next(e)); }
      monitors$(agentId: string): Observable<readonly EvalMonitorInfo[]>;
      create$(body: EvalMonitorBody): Observable<EvalMonitorInfo>;
      update$(monitorId: string, patch: EvalMonitorPatch): Observable<EvalMonitorInfo>;
      remove$(monitorId: string): Observable<void>;
      series$(monitorId: string, grader: string, days: 7 | 30 | 90): Observable<EvalMonitorSeries>;
      alerts$(monitorId: string): Observable<readonly EvalAlertInfo[]>;
      mute$(alertId: string): Observable<EvalAlertInfo>;   // updateAlert$(id, { state: 'muted' })
      clear$(alertId: string): Observable<EvalAlertInfo>;  // updateAlert$(id, { state: 'ok' })
    }
    ```
  - Exports in `TK/public-api.ts`: both classes.
- **Tests:** `eval-review.facade.spec.ts`: `it('counts what waits')` (queues `[{total: 10, done: 4}, {total: 3, done: 3}]` → 6);
  `it('reads the queue again after a decision')`. `eval-monitor.facade.spec.ts`: `it('forwards an alert')`;
  `it('mutes an alert')` → PATCH body `{ state: 'muted' }`.
- **Acceptance:** `make front-check`.

### FE-008 — `PageAddress.askSignal` and `PageAddress.openAsking`

- **Goal:** read and write query params reactively (D-227).
- **Phase:** P1. **Depends on:** nothing.
- **File:** `CORE/opening/page-address.ts` — add a private signal of the URL and two public members:
  ```ts
  private readonly url = toSignal(
    this.router.events.pipe(filter((event) => event instanceof NavigationEnd), map(() => this.router.url)),
    { initialValue: this.router.url },
  );

  /** What the address asks by that name, live: null when it asks nothing by it. */
  askSignal(name: string): Signal<string | null> {
    return computed(() => this.router.parseUrl(this.url()).queryParamMap.get(name));
  }

  /**
   * Go to one thing of a page asking it something: the asks merge with those of the address; a null ask removes
   * that name. On the same page and item the navigation only changes the query.
   */
  openAsking(page: string, item: string, asks: Readonly<Record<string, string | null>>): void {
    void this.router.navigate(['/', page, item], { queryParams: asks, queryParamsHandling: 'merge' });
  }
  ```
  (import `Signal` from `@angular/core`).
- **Tests:** `CORE/opening/page-address.spec.ts` (NEW; `provideRouter([{ path: '**', children: [] }])`,
  `RouterTestingHarness`): `it('reads an ask live')`: navigate `/eval-run/r1?case=c1`, then `?case=c2`; the signal
  reads `c1` then `c2`. `it('merges asks and removes a null one')`: from `/eval-run/r1?case=c1&view=full`,
  `openAsking('eval-run', 'r1', { case: null, tag: 'x' })` → URL `/eval-run/r1?view=full&tag=x`.
- **Acceptance:** `yarn jest -c libs/copilot/jest.config.ts libs/copilot/core/core/src/lib/opening/page-address.spec.ts`.

### FE-009 — Small shared pieces: `evalsUnread`, `messagesOfTurns`, `EVALS_DEMO`

- **Phase:** P1. **Depends on:** nothing.
- **Files:**
  - `TK/src/i18n/messages.model.ts` → in the failures interface after `schedulesUnread`: `readonly evalsUnread: string;`;
    `messages.en.ts`: `evalsUnread: 'Your evaluations could not be read',`; `messages.fr.ts`:
    `evalsUnread: 'Impossible de lire vos évaluations',`.
  - `TK/public-api.ts`: `export { messagesOfTurns } from './src/features/chat/turn-hydration';`.
  - `CORE/evals/evals-demo.ts` (NEW):
    ```ts
    import { InjectionToken } from '@angular/core';

    /** The eval pages show demo data (07, D-242): the demo banner shows. False in every real deployment. */
    export const EVALS_DEMO = new InjectionToken<boolean>('copilot-evals-demo', { factory: () => false });
    ```
    and `export * from './lib/evals/evals-demo';` appended to `F/libs/copilot/core/core/src/index.ts`.
- **Tests:** the existing `messages.spec.ts` of the toolkit i18n (both sets have the same keys) passes.
- **Acceptance:** `make front-check`; `make front-copilot-check`.

---
## 4. P2 — guided product

Order: FE-010 → FE-011 → FE-012 … in number order. FE-020 and later need MK-002 (the demo banner widget, 07) to
exist, because every eval page template starts with the banner lines (D-242 touchpoint 5):

```html
<!-- MOCK(eval-studio): demo banner. Remove when the evals backend is live — plan Part K, task K-2. -->
<ak-eval-demo-banner />
```

and the page component imports `EvalDemoBanner` from `@copilot/widgets`. The "page templates" are exactly:
`evals-page.html`, `run-page.html`, `dataset-page.html`, `grader-page.html`, `wizard-page.html`,
`playground-page.html`, `monitor-page.html` (this lib) and `review-page.html` (eval-review lib).

### FE-010 — Scaffold `@copilot/feature-evaluations`

- **Goal:** the lib exists, is wired in the app, and shows "Evaluations" in the rail when the flag is on.
- **Phase:** P2. **Depends on:** FE-001…FE-009.
- **Files:**
  - `libs/copilot/features/library/evaluations/project.json`:
    ```json
    {
      "name": "copilot-feature-evaluations",
      "$schema": "../../../../../node_modules/nx/schemas/project-schema.json",
      "sourceRoot": "libs/copilot/features/library/evaluations/src",
      "projectType": "library",
      "tags": ["scope:copilot", "type:feature"],
      "targets": {}
    }
    ```
  - `src/index.ts`: `/** Agent evaluation: the hub, a run, a dataset, the wizard, compare, the playground, monitoring, the wand. */`
    then `export * from './lib/provide-evaluations';`.
  - `tsconfig.base.json` → `compilerOptions.paths`, after `@copilot/feature-scheduled`:
    `"@copilot/feature-evaluations": ["./libs/copilot/features/library/evaluations/src/index.ts"],`.
  - `EV/provide-evaluations.ts`: exports the path constants of §1.1 and `provideEvaluationsFeature(): EnvironmentProviders`
    returning `makeEnvironmentProviders([...])` with exactly the contributions of §1.2 (components not yet built are
    created in this task as empty shells: a component class with `template: ''` and the selector of §1.1, so the
    lazy imports compile; later tasks fill them).
  - `EV/evals-desk.ts`:
    ```ts
    /** What the eval dialogs are asked for from anywhere: a case to add or change, an agent to pick, a grader to attach. */
    export type EvalAsk = | { readonly kind: 'case'; readonly datasetId: string; readonly caseId: string | null }
      | { readonly kind: 'pick-agent' }
      | { readonly kind: 'attach'; readonly graderId: string };

    @Injectable()
    export class EvalsDesk extends Desk<EvalAsk> {
      private readonly address = inject(PageAddress);
      /** Same rule as ScheduledDesk: leaving the page closes the dialog. */
      private place = '';
      private readonly closesWhenThePageIsLeft = effect(() => { /* copy of ScheduledDesk */ });
      /** Open the wizard for an agent. */
      evaluate(agentId: string): void { this.address.openAsking(EVALUATE_PATH, agentId, { step: '1', dataset: null }); }
      pickAgent(): void { this.ask({ kind: 'pick-agent' }); }
      editCase(datasetId: string, caseId: string | null): void { this.ask({ kind: 'case', datasetId, caseId }); }
      attach(graderId: string): void { this.ask({ kind: 'attach', graderId }); }
    }
    ```
    `EVALUATE_PATH` is imported from `./provide-evaluations`; to avoid a cycle the path constants live in
    `EV/eval-paths.ts` and `provide-evaluations.ts` re-exports them (`export * from './eval-paths';`).
  - `EV/wand-desk.ts`:
    ```ts
    export type WandAsk = | { readonly kind: 'diagnose'; readonly runId: string }
      | { readonly kind: 'explain'; readonly runA: string; readonly runB: string }
      | { readonly kind: 'session'; readonly wandId: string }
      | { readonly kind: 'gaps'; readonly datasetId: string; readonly runId: string | null }
      | { readonly kind: 'align'; readonly judgeId: string }
      | { readonly kind: 'structural'; readonly agentId: string; readonly datasetId: string; readonly baselineRunId: string };
    @Injectable()
    export class WandDesk extends Desk<WandAsk> {
      diagnose(runId: string): void;
      explain(runA: string, runB: string): void;
      session(wandId: string): void;
      gaps(datasetId: string, runId: string | null): void;
      align(judgeId: string): void;
      structural(agentId: string, datasetId: string, baselineRunId: string): void;
    }
    ```
    (each method is `this.ask({ kind: …, … })`; no page-leave rule: the wand dialog stays across the run and compare
    pages).
  - `EV/expert-view.facade.ts`:
    ```ts
    const KEY = 'evals.expert';
    /** Simple or expert view of every eval page (D-226): remembered in this browser. */
    @Injectable()
    export class ExpertView {
      readonly expert = signal(read());
      readonly m = injectEvalsMessages();
      readonly segments = computed<readonly Segment[]>(() => [{ value: 'simple', label: this.m().expert.simple }, { value: 'expert', label: this.m().expert.expert }]);
      readonly face = computed(() => (this.expert() ? 'expert' : 'simple'));
      set(face: string): void { const on = face === 'expert'; this.expert.set(on); try { localStorage.setItem(KEY, on ? '1' : '0'); } catch { /* private mode */ } }
    }
    function read(): boolean { try { return localStorage.getItem(KEY) === '1'; } catch { return false; } }
    ```
  - `EV/components/expert-toggle/expert-toggle.ts` (`ak-expert-toggle`, injects `ExpertView` as `facade`):
    `<ui-segmented [label]="facade.m().expert.label" [segments]="facade.segments()" [value]="facade.face()" (valueChange)="facade.set($event)" />`.
  - `EV/eval-progress.facade.ts` (class `EvalProgress`, counterpart of `ScheduledNotices`):
    ```ts
    @Injectable()
    export class EvalProgress {
      private readonly evals = inject(EvalsFacade);
      private readonly address = inject(PageAddress);
      private readonly on = inject(FeatureFlags).enabled('evals');
      private readonly m = injectEvalsMessages();
      private readonly unseen = signal<ReadonlySet<string>>(new Set());
      /** A run ended that the reader has not opened: the rail's dot. */
      readonly finishedUnseen: Signal<boolean> = computed(() => this.unseen().size > 0);
      constructor() {
        effect(() => { if (this.on()) untracked(() => this.evals.loadRuns()); });
        this.evals.settled$.pipe(takeUntilDestroyed()).subscribe((runId) => this.tell(runId));
        inject(EvalMonitorFacade).alert$.pipe(takeUntilDestroyed()).subscribe((alert) => this.alert(alert));
        // Opening a run marks it seen.
        effect(() => { const page = this.address.page(); const item = this.address.item(); if (page === EVAL_RUN_PATH && item) untracked(() => this.seen(item)); });
      }
      start(): void {}
      seen(runId: string): void;   // removes runId from unseen
      private tell(runId: string): void;
      private alert(alert: EvalAlertEvent): void;
    }
    ```
    `tell(runId)`: reads `run = this.evals.run(runId)()`; when null, does nothing (the read in `settle` keeps it; the
    toast is skipped). Skips runs whose `purpose` is `calibrate`, `wand_quick` or `wand_confirm`. Adds `runId` to
    `unseen` unless the address is that run's page. Then:
    `status === 'succeeded'` → `toast.success(m.toast.finished(scopeWord, pct), { description: agentAndDataset, action: { label: m.toast.see, onClick: () => this.address.open(EVAL_RUN_PATH, runId) } })`
    where `scopeWord = run.scope === 'quick' ? m.toast.quickCheck : m.toast.fullRun` and `pct` = `Math.round((run.summary?.passRate.value ?? 0) * 100)`;
    `cancelled` → `toast.info(m.toast.cancelled, …)`; `budget_exceeded` → `toast.warning(m.toast.budgetCut, …)`;
    `failed` → `toast.error(m.toast.failed, …, duration 30000)`. `alert(a)` → `toast.warning(m.toast.alert(pts(a.decline)), { action: open EVAL_MONITOR_PATH/a.agentId })`.
  - `apps/copilot/src/app/app.config.ts`: `import { provideEvaluationsFeature } from '@copilot/feature-evaluations';`
    and `provideEvaluationsFeature(),` after `provideScheduledFeature(),`.
  - i18n files of §7.1 (`EV/i18n/messages.ts` and the area files) with the keys used so far (`expert.*`, `toast.*`,
    `hub.title`); the rest are added by the task that uses them.
- **Tests:** `EV/eval-progress.facade.spec.ts`: `it('toasts a finished quick check with its pass rate and opens it')`
  (mock `toast` with `jest.mock('@spartan-ng/brain/sonner')`, push to a `settled$` Subject, call the action's
  `onClick`, assert `address.open('eval-run', 'r1')`); `it('stays quiet for a calibration run')`;
  `it('marks a run seen when its page opens')`. `EV/expert-view.facade.spec.ts`: `it('remembers the expert view')`.
  `EV/evals-desk.spec.ts`: `it('opens the wizard on step 1')`.
- **Acceptance:** `make front-copilot-check`; `make front`, then with the flag on (mock MK-001…MK-012) the rail shows
  "Evaluations" and `/evals` renders; with the flag off the entry is absent and `/evals` falls to the shell's
  not-found page.

### FE-011 — Icons

- **Phase:** P2. **Depends on:** nothing.
- **File:** `UI/icons.ts`: add `lucideActivity, lucideBellRing, lucideClipboardCheck, lucideFlaskConical, lucideGitCompare, lucideScale, lucideSplit, lucideWand`
  to the import from `@ng-icons/lucide` and to `UI_ICONS` (alphabetical among the others) (D-232).
- **Tests:** the Icons story lists them; `yarn jest -c libs/copilot/jest.config.ts libs/copilot/ui/ui` passes.
- **Acceptance:** `make front-copilot-check`.

### FE-012 — `ui-verdict-badge` and `ui-ci-bar`

- **Phase:** P2. **Depends on:** FE-011.
- **`UI/verdict-badge.ts`** — selector `ui-verdict-badge`:
  ```ts
  /** How a verdict reads (D-224): good, bad, not settled, still running. */
  export type VerdictTone = 'good' | 'bad' | 'unsure' | 'running';
  @Component({
    selector: 'ui-verdict-badge',
    changeDetection: ChangeDetectionStrategy.OnPush,
    imports: [BadgeDirective, NgIcon],
    template: `<span [uiBadge]="badge()" class="ui-verdict"><ng-icon [name]="icon()" aria-hidden="true" />{{ label() }}</span>
      @if (detail()) { <span class="ui-verdict__detail">{{ detail() }}</span> }`,
    host: { class: 'ui-verdict-host', '[attr.data-tone]': 'tone()' },
  })
  export class VerdictBadge {
    readonly tone = input.required<VerdictTone>();
    readonly label = input.required<string>();
    readonly detail = input('');
    protected readonly badge = computed<BadgeTone>(() => ({ good: 'success', bad: 'danger', unsure: 'warning', running: 'accent' } as const)[this.tone()]);
    protected readonly icon = computed(() => ({ good: 'lucideCircleCheck', bad: 'lucideCircleX', unsure: 'lucideCircleHelp', running: 'lucideLoaderCircle' } as const)[this.tone()]);
  }
  ```
- **`UI/ci-bar.ts`** — selector `ui-ci-bar`:
  ```ts
  @Component({
    selector: 'ui-ci-bar',
    changeDetection: ChangeDetectionStrategy.OnPush,
    template: `<span class="ui-ci-bar__track"></span>
      <span class="ui-ci-bar__range" [style.left.%]="low() * 100" [style.width.%]="(high() - low()) * 100"></span>
      <span class="ui-ci-bar__point" [style.left.%]="value() * 100"></span>
      @if (threshold() !== null) { <span class="ui-ci-bar__tick" [style.left.%]="threshold()! * 100"></span> }`,
    host: { class: 'ui-ci-bar', role: 'img', '[attr.aria-label]': 'label()', '[attr.data-tone]': 'tone()' },
  })
  export class CiBar {
    /** Point estimate and its interval on a 0..1 scale; values outside are clamped. */
    readonly value = input.required<number, number>({ transform: clamp01 });
    readonly low = input.required<number, number>({ transform: clamp01 });
    readonly high = input.required<number, number>({ transform: clamp01 });
    readonly threshold = input<number | null, number | null>(null, { transform: (v) => (v === null ? null : clamp01(v)) });
    readonly tone = input<'good' | 'bad' | 'neutral'>('neutral');
    /** What a screen reader hears: "84%, likely between 77% and 89%". */
    readonly label = input.required<string>();
  }
  export function clamp01(v: number): number { return Math.min(1, Math.max(0, v)); }
  ```
- **Exports:** `UI/../index.ts` (`F/libs/copilot/ui/ui/src/index.ts`) gains `export * from './lib/verdict-badge';`
  and `export * from './lib/ci-bar';`.
- **Styles:** `UI/../styles/components/evaluation.css` (NEW, one declaration per line) with the classes `ui-verdict`,
  `ui-verdict__detail`, `ui-verdict-host`, `ui-ci-bar`, `ui-ci-bar__track`, `ui-ci-bar__range`, `ui-ci-bar__point`,
  `ui-ci-bar__tick`, `[data-tone='good'] .ui-ci-bar__range`, `[data-tone='bad'] .ui-ci-bar__range`; colours only from
  existing tokens (`var(--success)`, `var(--destructive)`, `var(--muted-foreground)`, `var(--border)`); and
  `@import './components/evaluation.css';` appended as the last line of `components.css`. FE-013…FE-015 append their
  classes to the same file.
- **Stories:** `F/libs/copilot/ui/ui/stories/evaluation.stories.ts` (NEW): `meta.title = 'Patterns/Evaluation'`,
  `parameters: documented({ intro, pieces: ['VerdictBadge', 'CiBar', 'Stepper', 'DataTable', 'DiffView', 'JsonDiff'] })`.
  Stories added here: `VerdictBadges` (four tones with labels "Better", "Worse", "Not enough evidence yet",
  "Running", and one with detail "p = 0.012"), `CiBars` (value 0.84 [0.77, 0.89] threshold 0.8 tone good; 0.54
  [0.35, 0.72] tone bad; 0.5 [0, 1] neutral).
- **Tests:** `UI/verdict-badge.spec.ts`: `it('always says its word')` (text includes the label for each tone);
  `it('maps tones to badges')` (good → `ui-badge--success`). `UI/ci-bar.spec.ts`: `it('places the interval')`
  (range `left: 77%`, `width: 12%`), `it('clamps outside values')`, `it('draws no tick without a threshold')`.
- **Acceptance:** `make front-copilot-check`; each file ≤ 120 lines.

### FE-013 — `ui-stepper`

- **Phase:** P2. **Depends on:** FE-012.
- **`UI/stepper.ts`**:
  ```ts
  export interface StepperStep { readonly label: string; readonly state: 'done' | 'current' | 'todo'; }
  @Component({
    selector: 'ui-stepper',
    changeDetection: ChangeDetectionStrategy.OnPush,
    imports: [NgIcon],
    template: `<ol class="ui-stepper" [attr.aria-label]="label()">
      @for (step of steps(); track $index) {
        <li class="ui-stepper__step" [attr.data-state]="step.state" [attr.aria-current]="step.state === 'current' ? 'step' : null">
          <button type="button" class="ui-stepper__button" [disabled]="step.state === 'todo'" (click)="went.emit($index + 1)">
            <span class="ui-stepper__dot">@if (step.state === 'done') { <ng-icon name="lucideCheck" aria-hidden="true" /> } @else { {{ $index + 1 }} }</span>
            <span class="ui-stepper__label">{{ step.label }}</span>
          </button>
        </li>
      }
    </ol>`,
  })
  export class Stepper {
    readonly steps = input.required<readonly StepperStep[]>();
    readonly label = input.required<string>();
    /** A done or current step was pressed: its 1-based number. */
    readonly went = output<number>();
  }
  ```
- **Story** `Stepper`: five steps ("Examples", "Good answer", "Calibrate", "Robustness", "Run"), step 3 current.
- **Tests:** `UI/stepper.spec.ts`: `it('marks the current step')` (`aria-current="step"` on the 3rd li);
  `it('cannot go to a step not reached')` (button 4 disabled); `it('says which step was pressed')` (click 2 → emits 2).

### FE-014 — `ui-data-table`

- **Phase:** P2. **Depends on:** FE-012.
- **`UI/data-table.model.ts`** (types, no component):
  ```ts
  export interface DataColumn { readonly key: string; readonly label: string; readonly align?: 'start' | 'end'; readonly width?: string; readonly sortable?: boolean; }
  export interface DataCell { readonly text: string; readonly badge?: 'success' | 'danger' | 'warning' | 'neutral'; readonly mono?: boolean; readonly hint?: string; }
  export interface DataRow { readonly key: string; readonly cells: Readonly<Record<string, DataCell>>; readonly tone?: 'better' | 'worse' | 'muted'; }
  export interface DataSort { readonly key: string; readonly dir: 'asc' | 'desc'; }
  /** The next sort after pressing a column: none → asc → desc → none. */
  export function nextSort(sort: DataSort | null, key: string): DataSort | null {
    if (sort?.key !== key) return { key, dir: 'asc' };
    return sort.dir === 'asc' ? { key, dir: 'desc' } : null;
  }
  export function ariaSort(sort: DataSort | null, key: string): 'ascending' | 'descending' | 'none' {
    return sort?.key === key ? (sort.dir === 'asc' ? 'ascending' : 'descending') : 'none';
  }
  ```
- **`UI/data-table.ts`** — selector `ui-data-table`, `templateUrl: './data-table.html'`:
  ```ts
  export class DataTable {
    readonly columns = input.required<readonly DataColumn[]>();
    /** At most 100 rows (D-228): the host pages them with ui-pager. */
    readonly rows = input.required<readonly DataRow[]>();
    readonly label = input.required<string>();
    readonly selectable = input(false, { transform: booleanAttribute });
    readonly sort = model<DataSort | null>(null);
    readonly selected = model<readonly string[]>([]);
    /** A row was opened (click, Enter): its key. */
    readonly opened = output<string>();
    protected readonly cursor = signal(0);
    protected readonly m = injectUiMessages();
    protected press(key: string): void;          // sort.set(nextSort(sort(), key)) when the column is sortable
    protected toggle(key: string): void;          // add/remove key in selected
    protected toggleAll(): void;                  // all rows selected ↔ none
    protected keydown(event: KeyboardEvent): void; // j/ArrowDown → cursor+1, k/ArrowUp → cursor−1, Enter → opened(rows()[cursor].key), x → toggle(current)
  }
  ```
  `UI/data-table.html`:
  ```html
  <div class="ui-table-wrap" tabindex="0" (keydown)="keydown($event)" [attr.aria-label]="label()">
    <table class="ui-table">
      <thead><tr>
        @if (selectable()) { <th class="ui-table__check"><input type="checkbox" [checked]="selected().length === rows().length && rows().length > 0" [attr.aria-label]="m().selectAll" (change)="toggleAll()" /></th> }
        @for (column of columns(); track column.key) {
          <th [attr.aria-sort]="ariaSort(sort(), column.key)" [style.width]="column.width ?? null" [class.ui-table__end]="column.align === 'end'">
            @if (column.sortable) { <button type="button" class="ui-table__sort" (click)="press(column.key)">{{ column.label }}</button> } @else { {{ column.label }} }
          </th>
        }
      </tr></thead>
      <tbody>
        @for (row of rows(); track row.key; let at = $index) {
          <tr [attr.data-tone]="row.tone ?? null" [class.ui-table__cursor]="at === cursor()" (click)="opened.emit(row.key)">
            @if (selectable()) { <td class="ui-table__check" (click)="$event.stopPropagation()"><input type="checkbox" [checked]="selected().includes(row.key)" [attr.aria-label]="m().selectRow" (change)="toggle(row.key)" /></td> }
            @for (column of columns(); track column.key) {
              <td [class.ui-table__end]="column.align === 'end'" [class.ui-table__mono]="row.cells[column.key]?.mono" [attr.title]="row.cells[column.key]?.hint ?? null">
                @if (row.cells[column.key]?.badge) { <span [uiBadge]="row.cells[column.key]!.badge!">{{ row.cells[column.key]!.text }}</span> } @else { {{ row.cells[column.key]?.text }} }
              </td>
            }
          </tr>
        }
      </tbody>
    </table>
  </div>
  ```
  (`ariaSort` is exposed as `protected readonly ariaSort = ariaSort;`.) Both checkboxes carry the design system's `uiCheckbox` directive (`UI/surfaces.directive.ts`, `input[uiCheckbox]`) in place of `type="checkbox"`.
  Messages: `UI/i18n/messages.controls.ts` gains `selectAll` (EN "Select all", FR "Tout sélectionner") and
  `selectRow` (EN "Select this row", FR "Sélectionner cette ligne") in the interface, `CONTROLS_EN`, `CONTROLS_FR`.
- **Styles** (in `evaluation.css`): `ui-table-wrap` (overflow auto, max-height none), `ui-table` (width 100%,
  border-collapse), sticky `thead th` (`position: sticky`, `top: 0`), `tr[data-tone='better']` (left border
  `var(--success)`, background `color-mix(in oklab, var(--success) 8%, transparent)`), `tr[data-tone='worse']` (same
  with `var(--destructive)`), `tr[data-tone='muted']` (opacity 0.6), `ui-table__cursor` (outline), `ui-table__end`
  (text-align end), `ui-table__mono` (font-family var(--font-mono)), `ui-table__sort` (unstyled button).
- **Stories:** `DataTablePlain`, `DataTableSortable`, `DataTableSelectable`, `DataTableToned` (rows better/worse/muted),
  `DataTableEmpty` (zero rows).
- **Tests:** `UI/data-table.model.spec.ts`: `nextSort` cycles none→asc→desc→none; another column restarts at asc;
  `ariaSort`. `UI/data-table.spec.ts`: `it('cycles sort with aria-sort')`; `it('selects and unselects rows')`;
  `it('opens the row under the cursor with Enter after j')`; `it('paints a better row')` (`data-tone="better"`).
- **Acceptance:** `make front-copilot-check` (≤ 120 lines for `data-table.ts`; the template is in the `.html`).

### FE-015 — `ui-diff-view` and `ui-json-diff`

- **Phase:** P2. **Depends on:** FE-012.
- **`UI/diff-view.ts`**:
  ```ts
  /** Structurally equal to `WordOp` of `@mca/ai-toolkit/editors/text`: the ui lib does not depend on the editors. */
  export interface DiffOp { readonly kind: 'equal' | 'insert' | 'delete'; readonly text: string; }
  @Component({
    selector: 'ui-diff-view',
    changeDetection: ChangeDetectionStrategy.OnPush,
    template: `@if (mode() === 'inline') {
        <p class="ui-diff">@for (op of ops(); track $index) {
          @switch (op.kind) { @case ('insert') { <ins>{{ op.text }}</ins> } @case ('delete') { <del>{{ op.text }}</del> } @default { <span>{{ op.text }}</span> } }
        }</p>
      } @else {
        <div class="ui-diff ui-diff--split">
          <p [attr.aria-label]="before()">@for (op of ops(); track $index) { @if (op.kind === 'delete') { <del>{{ op.text }}</del> } @else if (op.kind === 'equal') { <span>{{ op.text }}</span> } }</p>
          <p [attr.aria-label]="after()">@for (op of ops(); track $index) { @if (op.kind === 'insert') { <ins>{{ op.text }}</ins> } @else if (op.kind === 'equal') { <span>{{ op.text }}</span> } }</p>
        </div>
      }`,
  })
  export class DiffView {
    readonly ops = input.required<readonly DiffOp[]>();
    readonly mode = input<'inline' | 'split'>('inline');
    /** The names of the two sides in split mode ("Before", "After"). */
    readonly before = input('');
    readonly after = input('');
  }
  ```
- **`UI/json-diff.ts`**:
  ```ts
  export interface JsonDiffLine { readonly path: string; readonly kind: 'added' | 'removed' | 'changed'; readonly before: string; readonly after: string; }
  @Component({
    selector: 'ui-json-diff',
    changeDetection: ChangeDetectionStrategy.OnPush,
    imports: [BadgeDirective],
    template: `<ul class="ui-json-diff">@for (line of lines(); track line.path) {
      <li [attr.data-kind]="line.kind"><code class="ui-json-diff__path">{{ line.path }}</code>
        <span [uiBadge]="tone(line.kind)">{{ words()[line.kind] }}</span>
        @if (line.kind !== 'added') { <del>{{ line.before }}</del> }
        @if (line.kind !== 'removed') { <ins>{{ line.after }}</ins> }
      </li>
    }</ul>`,
  })
  export class JsonDiff {
    readonly lines = input.required<readonly JsonDiffLine[]>();
    /** The three words, in the host's language: { added, removed, changed }. */
    readonly words = input.required<Readonly<Record<JsonDiffLine['kind'], string>>>();
    protected tone(kind: JsonDiffLine['kind']): BadgeTone { return kind === 'added' ? 'success' : kind === 'removed' ? 'danger' : 'warning'; }
  }
  ```
- **Styles:** `ui-diff`, `ui-diff ins` (background success 15%, no underline), `ui-diff del` (background destructive
  15%), `ui-diff--split` (2-column grid), `ui-json-diff`, `ui-json-diff__path`.
- **Stories:** `DiffInline`, `DiffSplit` (ops of "Confirm the order ID before refunds" → "Always confirm the order
  ID before any refund"), `JsonDiffStory` (three lines: `model` changed, `skills[1]` added, `toolGroups[0]` removed).
- **Tests:** `UI/diff-view.spec.ts`: inline paints one `ins` and one `del`; split puts deletions only on the left.
  `UI/json-diff.spec.ts`: an added line has no `del`; badge tones.
- **Exports:** `index.ts` gains the four lines `stepper`, `data-table.model`, `data-table`, `diff-view`, `json-diff`.
- **Acceptance:** `make front-copilot-check`; `make front-storybook` shows the six pieces under Patterns/Evaluation.

### FE-016 — `ak-case-output` widget

- **Goal:** one widget that draws an answer or an expected result with the chat's own viewers (Part D §3.4); used by
  the case drawer, compare, calibrate, review.
- **Phase:** P2. **Depends on:** FE-004.
- **`WG/case-output/case-output.ts`** — selector `ak-case-output`:
  ```ts
  /** What to draw: an answer's artifact (copied by the run, D-199), or plain text. */
  export interface CaseShown {
    readonly kind: EvalArtifactKind | 'answer';
    /** Inline text: chart option JSON, mermaid, markdown, plain text; null when only a blob exists. */
    readonly text: string | null;
    /** The run and trial whose artifact `name` is fetched when there is no text (sheet, image, document, binary). */
    readonly runId: string;
    readonly trialId: string;
    readonly name: string;
    readonly filename: string;
  }
  @Component({ selector: 'ak-case-output', templateUrl: './case-output.html', imports: [EchartViewComponent, MermaidViewComponent, SheetViewComponent, ImageViewComponent, MarkdownViewComponent, TextViewComponent, Loading, Empty] })
  export class CaseOutput {
    private readonly runs = inject(EvalRunsApiClient);
    protected readonly m = injectWidgetsMessages();
    readonly shown = input.required<CaseShown | null>();
    /** Fixed chart height (D-225). */
    readonly height = input(240);
    /** The blob's object URL when the view needs one; revoked on change and on destroy. */
    protected readonly objectUrl: Signal<string | null>;
    protected readonly view: Signal<'chart' | 'diagram' | 'markdown' | 'text' | 'sheet' | 'image' | 'pdf' | 'binary' | 'none'>;
  }
  ```
  `view` rule: `null` → `none`; `kind === 'chart'` and text → `chart`; `diagram` and text → `diagram`;
  `markdown` or `answer` → `markdown`; `text` → `text`; `sheet` → `sheet`; `image` → `image`; `document` with
  filename ending `.pdf` → `pdf`; otherwise `binary`. `objectUrl`: a `resource` (Angular `resource({ params: () => needsBlob ? {runId, trialId, name} : undefined, loader: ({ params }) => firstValueFrom(this.runs.artifactBlob$(...)) })`)
  mapped through `URL.createObjectURL`; the previous URL is revoked (`DestroyRef.onDestroy` and on change).
  `case-output.html`:
  ```html
  @switch (view()) {
    @case ('chart') { <mca-aiw-echart-view pageFont untitled quiet [height]="height()" [option]="shown()!.text!" /> }
    @case ('diagram') { <mca-aiw-mermaid-view quiet [text]="shown()!.text!" /> }
    @case ('markdown') { <mca-aiw-markdown-view [markdown]="shown()!.text ?? ''" /> }
    @case ('text') { <mca-aiw-text-view [text]="shown()!.text ?? ''" /> }
    @case ('sheet') { @if (objectUrl()) { <mca-aiw-sheet-view quiet [objectUrl]="objectUrl()!" /> } @else { <ui-loading compact /> } }
    @case ('image') { @if (objectUrl()) { <mca-aiw-image-view [url]="objectUrl()" [alt]="shown()!.filename" /> } @else { <ui-loading compact /> } }
    @case ('pdf') { @if (objectUrl()) { <mca-aiw-pdf-view quiet [objectUrl]="objectUrl()!" /> } @else { <ui-loading compact /> } }
    @case ('binary') { <ui-empty compact art="documents" [title]="shown()!.filename" [line]="m().evals.noPreview" /> }
    @default { <ui-empty compact art="search" [title]="m().evals.nothingShown" /> }
  }
  ```
  (`MarkdownViewComponent` from `@mca/ai-toolkit/editors/text`; `TextViewComponent` from `@mca/ai-toolkit/viewers`;
  `PdfViewComponent` imported too.) Widget messages (`WG/i18n/messages*.ts`) gain a nested `evals: { noPreview, nothingShown }`
  with EN "No preview for this file" / "Nothing to show" and FR "Pas d'aperçu pour ce fichier" / "Rien à afficher".
- **Export:** `F/libs/copilot/ui/widgets/src/index.ts` gains `export * from './lib/case-output/case-output';`.
- **Tests:** `WG/case-output/case-output.spec.ts`: `it('draws a chart from its text')` (one `mca-aiw-echart-view`,
  height 240); `it('fetches a sheet once and revokes its URL')` (stub `EvalRunsApiClient.artifactBlob$` → `of(new Blob())`,
  spy `URL.createObjectURL`/`revokeObjectURL`); `it('says nothing to show for null')`.
- **Acceptance:** `make front-copilot-check`.

### FE-017 — Theme colours for charts

- **Phase:** P2. **Depends on:** FE-010.
- **`EV/model/eval-theme.ts`**:
  ```ts
  import type { ThemeAssets } from '@mca/ai-toolkit/core';
  export interface ChartColors {
    readonly series: readonly string[];      // theme.echarts.color
    readonly sequential: readonly string[];  // theme.echarts.visualMap.inRange.color
    readonly good: string;                   // fixed '#2e7d32'
    readonly bad: string;                    // fixed '#c62828'
    readonly neutral: string;                // fixed '#757575'
    readonly text: string;                   // theme.echarts.textStyle.color, else '#333333'
  }
  export const FALLBACK_COLORS: ChartColors = {
    series: ['#5470c6', '#91cc75', '#fac858', '#ee6666', '#73c0de', '#3ba272'],
    sequential: ['#f7fbff', '#6baed6', '#08306b'], good: '#2e7d32', bad: '#c62828', neutral: '#757575', text: '#333333',
  };
  export function chartColors(theme: ThemeAssets | null): ChartColors;   // FALLBACK_COLORS when theme is null; each field from the theme when present and non-empty
  ```
- **Tests:** `EV/model/eval-theme.spec.ts`: null → fallback; a theme with `color: ['#111']` → `series: ['#111']`,
  `good` stays `#2e7d32`.

### FE-018 — Formatting and pure words

- **Phase:** P2. **Depends on:** FE-010.
- **Files (all in `EV/model/`, pure, each with a `.spec.ts`):**

| File | Exports (exact signatures) | Rule |
|---|---|---|
| `eval-format.ts` | `pct(x: number): number`; `pctText(x: number, locale: string): string`; `pts(x: number): string`; `money(usd: number, locale: string): string`; `seconds(s: number, locale: string): string`; `shortPrint(fp: string): string`; `pText(p: number, locale: string): string`; `when(iso: string, locale: string): string` | §0.6 |
| `verdict-words.ts` | `runVerdict(run: EvalRunInfo, dataset: EvalDatasetInfo \| null, m: EvalsMessages): VerdictWords`; `pairedVerdict(v: EvalPairedVerdict, c: EvalCompareResponse, m: EvalsMessages): VerdictWords`; `verdictTone(outcome: EvalVerdictOutcome): VerdictTone`; `bannerTone(b: EvalRunBanner): VerdictTone` with `interface VerdictWords { readonly tone: VerdictTone; readonly label: string; readonly line: string; readonly next: string; }` | D-224 tones; `runVerdict`: banner `good` → label `verdict.goodTitle`, line `verdict.goodLine(agent, pct, n, low, high)`; `needs_work` → `verdict.badTitle`, `verdict.badLine(pct, bar, topCluster)` (topCluster = the largest insight cluster's name when known, else `verdict.noCluster`); `too_early` → `verdict.unsureTitle`, `verdict.unsureLine(n, low, high)`; `next`: good → `next.compare`, needs_work → `next.fixThis`, too_early → `next.runFull` (or `next.moreExamples` when scope is already `full`). Running statuses → tone `running`, label `run.running`. `pairedVerdict`: label = D-040 words (`paired.<outcome>`), line per outcome: improved → `paired.betterLine(better, worse)`, regressed → `paired.worseLine(worse)`, no_change → `paired.sameLine`, non_inferior → `paired.notWorseLine(margin)`, inconclusive → `paired.unsureLine(better, worse)`; when `c.warnings` includes `quick_check` the line is `paired.quickLine`; `possibleRegression` appends `paired.possibleRegression` |
| `kappa-words.ts` | `kappaWords(kappa: number \| null, m): { readonly band: EvalKappaBand \| null; readonly line: string; readonly tone: 'good' \| 'bad' \| 'unsure' }` | band per Landis–Koch: `< 0` poor, `≤ 0.20` slight, `≤ 0.40` fair, `≤ 0.60` moderate, `≤ 0.80` substantial, else almost_perfect; tone good ≥ 0.6, unsure 0.4–0.6, bad < 0.4 (D-054); line `align.agrees(Math.round(accuracy*10))` is built by the caller; here `align.kappaLine(band)` |
| `run-eta.ts` | `etaSeconds(e: EvalProgressEvent, trialSeconds: readonly number[], trialConcurrency = 4): number \| null`; `shardsRunning(e: EvalProgressEvent): number` | D-233: `trialSeconds` = the `seconds` of every distinct `e.last` brief heard for the run (kept by `RunPageFacade`); `null` when `trialSeconds.length < 3`; `shardsRunning = Math.max(1, Math.min(e.shardsTotal − e.shardsDone, 2))` (2 = `evals.shard_concurrency`); result `Math.round((e.total − e.done) × mean(trialSeconds) / (shardsRunning × trialConcurrency))` |
| `error-words.ts` | `agentErrorLine(kind: EvalAgentErrorKind, m): { line: string; action: string }`; `graderErrorLine(kind: EvalGraderErrorKind, m): { line: string; action: string }` | one sentence and one action per kind, §7.6 |
| `json-diff.ts` | `jsonDiff(a: JsonValue, b: JsonValue, path = ''): JsonDiffLine[]` | recursive: objects by sorted union of keys (`path.key`), arrays by index (`path[i]`), a primitive or a type change → `changed`; a missing key/index → `added`/`removed`; `before`/`after` are `JSON.stringify` of the values, `''` for the missing side; root path `''` written as `$` |
| `case-filters.ts` | `trialsAskOf(asks: { tag: string \| null; grader: string \| null; passed: string \| null }, cluster: string \| null): EvalTrialsAsk`; `filterAsks(f: Partial<…>): Record<string, string \| null>` | query ↔ ask; `passed: 'true'` → `true` |
| `case-rows.ts` | `caseRows(trials: readonly EvalTrialInfo[], expert: boolean, m, locale): DataRow[]`; `caseColumns(expert: boolean, m): DataColumn[]` | one row per trial, key `trialId`; columns simple: `example` (caseId + `· try n` when k>1), `result` (badge success `cases.passed` / danger `cases.failed` / warning `cases.errored`), `checks` (`✓ n · ✗ m` as `cases.checksCount(n, m)`), `time` (seconds), `cost` (money); expert adds `role`, `cluster` (`effectiveClusterId`), `score` (3 decimals, mono) |
| `compare-rows.ts` | `compareRows(c: EvalCompareResponse, change: 'better' \| 'worse' \| 'flaky' \| 'all', hib: boolean, m, locale): DataRow[]`; `compareCounts(c)` → `{ better, worse, same, flaky }` | with `hib = false` swap better/worse labels (a lower score is better); tone `better`/`worse` by the shown label; rows sorted worse first, then better, then flaky, then same; columns `example`, `a` (`pct(a.passRate)` and `passes/trials`), `b`, `change` |
| `lineage-diagram.ts` | `lineageMermaid(cases: readonly EvalCaseInfo[], m): string` | `graph LR`; a node per case `c<i>["<caseId short 8>"]`; an edge `parent --> |relation| child` per `variantOf`; generated sources get class `s2`; returns `''` when no case has `variantOf` |
| `eval-box.ts` | `boxHighlights(fields: readonly { page: number; box: EvalBox }[], estimated = false): PdfHighlights`; `iouWord(iou: number \| null, m): string` | page index `page − 1`; `x = x0·100`, `y = y0·100`, `width = (x1 − x0)·100`, `height = (y1 − y0)·100`, rounded to 2 decimals; pages grouped in ascending order; `iouWord`: null → `fields.noBox`, `≥ 0.5` → `fields.matches`, `≥ 0.2` → `fields.near`, else `fields.wrongPlace` |
| `contract-marks.ts` | `contractMarks(text: string, details: JsonObject): readonly ContractMark[]` with `ContractMark { readonly start: number; readonly end: number; readonly kind: 'match' \| 'contradicts' \| 'unknown'; readonly fact: string; readonly expected: string \| null }`; `markedMarkdown(text: string, marks): string` | reads `details.facts: [{text, start, end, status: 'match'\|'contradicts'\|'unsupported', expected}]` of the `contract_faithfulness` score; `unsupported` → `unknown`; `markedMarkdown` wraps each span as `==text==`-free HTML is not allowed in markdown: use `**text**` for match, `~~text~~` followed by ` (expected X)` for contradicts, `*text*` followed by ` (?)` for unknown — the colour legend is drawn beside the text by the component (green/red/orange chips) |

- **Tests (spec names and key assertions):**
  - `eval-format.spec.ts`: `pctText(0.8333, 'fr') === '83 %'`; `pts(-0.01) === '−1.0'`; `money(0.004, 'en') === '< $0.01'`; `shortPrint('3fa2c91bdeadbeef…') === '3fa2c91b…'`; `pText(0.0117, 'en') === 'p = 0.012'`.
  - `verdict-words.spec.ts`: one `it` per banner (good, needs_work, too_early full, too_early quick), per paired outcome (5), the quick-check line, the possible-regression suffix, running → tone `running`.
  - `kappa-words.spec.ts`: 0.71 → substantial, good; 0.38 → fair, bad; null → band null, unsure.
  - `run-eta.spec.ts`: two seconds heard → null; `total 72, done 12, shardsTotal 4, shardsDone 0`, seconds `[4, 4, 4]` → `Math.round(60 × 4 / 8) = 30`.
  - `json-diff.spec.ts`: nested object change → `model` changed; array growth → `skills[1]` added; type change (string → object) → changed; equal values → `[]`.
  - `case-rows.spec.ts`: simple view has no role column; an errored trial has the warning badge.
  - `compare-rows.spec.ts`: `change: 'worse'` keeps only worse rows; `hib = false` swaps tones.
  - `lineage-diagram.spec.ts`: one metamorphic case → `graph LR` with one edge labelled `dir`; none → `''`.
  - `eval-box.spec.ts`: box `{x0: 0.5, y0: 0.1, x1: 0.75, y1: 0.12}` page 1 → `{ pageIndex: 0, boxes: [{ x: 50, y: 10, width: 25, height: 2 }] }`; IoU 0.3 → `near`.
  - `contract-marks.spec.ts`: a contradicting amount yields one `contradicts` mark with its expected value.
- **Acceptance:** `yarn jest -c libs/copilot/jest.config.ts libs/copilot/features/library/evaluations/src/lib/model`.

### FE-019 — Chart builders

- **Phase:** P2. **Depends on:** FE-017. **Files and option structures:** §8 (each builder in its own file in
  `EV/model/`, each with a spec). **Acceptance:** every builder's spec passes; 100% branch coverage on
  `EV/model/*chart*.ts` and the files of §8 (`yarn jest -c libs/copilot/jest.config.ts --coverage libs/copilot/features/library/evaluations/src/lib/model`).

### FE-020 — The hub (`/evals`)

- **Goal:** one page listing runs, datasets, graders, review queues and monitors, with search and filters.
- **Phase:** P2 (Review and Monitoring views render their P3 data when the flags/routes answer; until then their
  views show their empty state). **Depends on:** FE-010…FE-019, MK-002.
- **`EV/evals-page.facade.ts`**:
  ```ts
  export type HubView = 'runs' | 'datasets' | 'graders' | 'review' | 'monitoring';
  @Injectable()
  export class EvalsPageFacade {
    private readonly evals = inject(EvalsFacade);
    private readonly runsApi = inject(EvalRunsApiClient);
    private readonly evalsApi = inject(EvalsApiClient);
    private readonly agents = inject(AgentsFacade);
    private readonly review = inject(EvalReviewFacade);
    private readonly address = inject(PageAddress);
    private readonly desk = inject(EvalsDesk);
    readonly m = injectEvalsMessages();
    readonly expert = inject(ExpertView).expert;
    readonly locale = inject(READER_LOCALE);
    readonly view = signal<HubView>('runs');
    readonly form = form(signal({ words: '', picked: [] as readonly FilterPick[] }));
    readonly views: Signal<readonly ViewChoice<HubView>[]>;      // five views with counts: runs().length, datasets().length, catalog graders + judges, review.queues().length, monitors().length
    readonly filters: Signal<readonly FilterGroup[]>;            // group 'agent' (one choice per agent of AgentsFacade.all), group 'status' (runs view only: running, succeeded, failed, cancelled, budget_exceeded)
    private readonly runsQuestion: Signal<EvalRunsAsk | null>;   // null when no word and no pick; else { agentId, status } (words filter client-side on agent/dataset names)
    readonly runsFound: FoundList<EvalRunInfo>;                  // foundList({ question: runsQuestion, search: (ask) => runsApi.runs$(ask), all: evals.runs, status: evals.runsStatus, key: r => r.runId })
    private readonly datasetsQuestion: Signal<EvalDatasetsAsk | null>;
    readonly datasetsFound: FoundList<EvalDatasetInfo>;          // same with evalsApi.datasets$(ask), all: evals.datasets
    readonly runRows: Signal<readonly DataRow[]>;                // hubRunRows(runsFound.items(), agents, datasets, expert, m, locale) — EV/model/hub-rows.ts
    readonly runColumns: Signal<readonly DataColumn[]>;          // agent, dataset, scope, verdict, passRate (+ ci in expert), cost, when
    readonly datasetCards: Signal<readonly DatasetCard[]>;       // datasetCards(...) — EV/model/hub-rows.ts
    readonly graderCards: Signal<readonly GraderCard[]>;         // graderCards(catalog, judges, familyPick, m) — EV/model/grader-cards.ts
    readonly family = signal<EvalGraderFamily | null>(null);     // family chip filter of the graders view
    readonly families: Signal<readonly EvalGraderFamily[]>;      // families present in the catalog, catalog order
    readonly runsState: Signal<ListState>;                       // listState({ reading, failed, empty, narrowed }) of runsFound
    readonly datasetsState: Signal<ListState>;
    readonly queues = this.review.queues;
    readonly monitors: Signal<readonly EvalMonitorInfo[]>;       // resource over AgentsFacade.all → monitors$ of each agent (only when the view is 'monitoring'); [] on 404
    constructor();  // evals.loadRuns(); evals.loadDatasets(); evals.loadCatalog(); evals.loadJudges(); agents.load(); review.load() when FeatureFlags.enabled('evalReview')
    openRun(runId: string): void;          // address.open(EVAL_RUN_PATH, runId)
    openDataset(datasetId: string): void;  // address.open(EVAL_DATASET_PATH, datasetId)
    openGrader(id: string): void;          // address.open(EVAL_GRADER_PATH, id)
    openMonitor(agentId: string): void;
    openQueue(queueId: string): void;      // address.open('eval-review', queueId)
    evaluate(): void;                      // desk.pickAgent()
    newDataset(): void;                    // desk.pickAgent() — a dataset is always made from the wizard of an agent
    retry(): void;                         // the found list of the current view
    clear(): void;                         // form words '' and picked []
  }
  ```
  `EV/model/hub-rows.ts`: `interface DatasetCard { readonly dataset: EvalDatasetInfo; readonly facts: string; readonly agent: string }`;
  facts = `datasets.facts(caseCount, latestVersion, tagOfLatest)` e.g. "24 examples · v3 · baseline";
  `hubRunRows(...)`: key `runId`; cells: `agent` (agent name, else id), `dataset` (dataset name), `scope`
  (`run.scope.quick`/`run.scope.full` + ` · k=${trials}` in expert), `verdict` (badge from `bannerTone(banner)`,
  running statuses → badge `neutral` with `run.status.<status>`), `passRate` (`pctText(value)` and in expert
  ` [low–high]`), `cost` (money `spentUsd`), `when` (`when(createdAt)`).
  `EV/model/grader-cards.ts`: `interface GraderCard { readonly id: string; readonly name: string; readonly plain: string; readonly family: EvalGraderFamily; readonly builtIn: boolean; readonly off: boolean; readonly badge: string }`;
  built-ins from the catalog (attachable only), then judges (`builtIn: false`, family `text`, badge
  `graders.yours`), filtered by `family`; `off = !available`, `badge = available ? graders.builtIn : graders.comingSoon`.
- **Components:**
  - `EV/components/evals-page/evals-page.{ts,html}` (`ak-evals-page`, `providers: [EvalsPageFacade]`, host class
    `block h-full overflow-y-auto`):
    ```html
    <!-- MOCK(eval-studio): demo banner. Remove when the evals backend is live — plan Part K, task K-2. -->
    <ak-eval-demo-banner />
    <ak-list-page [title]="facade.m().hub.title" [line]="facade.m().hub.line">
      <ui-views [label]="facade.m().hub.whichView" [views]="facade.views()" [(value)]="facade.view" />
      <ui-gallery-tools [layouts]="false">
        @if (facade.view() === 'runs' || facade.view() === 'datasets') {
          <ui-search [label]="facade.m().hub.search" [formField]="facade.form.words" />
          <ui-filter-menu [groups]="facade.filters()" [formField]="facade.form.picked" />
        }
        <ak-expert-toggle />
        <button type="button" uiButton="primary" size="sm" data-action="evaluate" (click)="facade.evaluate()"><ng-icon name="lucidePlus" aria-hidden="true" />{{ facade.m().hub.evaluateAgent }}</button>
      </ui-gallery-tools>
      <div class="mt-6">
        @switch (facade.view()) {
          @case ('runs') { <ak-hub-runs /> }
          @case ('datasets') { <ak-hub-datasets /> }
          @case ('graders') { <ak-hub-graders /> }
          @case ('review') { <ak-hub-review /> }
          @case ('monitoring') { <ak-hub-monitoring /> }
        }
      </div>
    </ak-list-page>
    ```
  - `hub-runs` (`ak-hub-runs`, injects `EvalsPageFacade`):
    ```html
    <ui-list-states [state]="facade.runsState()" [failed]="facade.m().hub.runsUnread" [unmatched]="facade.m().hub.noRunMatches" (retried)="facade.retry()" (cleared)="facade.clear()">
      <ui-rows-skeleton waiting [count]="5" [label]="facade.m().hub.loadingRuns" />
      <ui-empty none art="compass" [title]="facade.m().hub.noRunsTitle" [line]="facade.m().hub.noRunsLine" [action]="facade.m().hub.evaluateAgent" (acted)="facade.evaluate()" />
      <ui-data-table [label]="facade.m().hub.runs" [columns]="facade.runColumns()" [rows]="facade.runRows()" (opened)="facade.openRun($event)" />
    </ui-list-states>
    ```
  - `hub-datasets`: `ui-list-states` (cards skeleton count 4) around
    `<ul class="ui-card-tiles">@for (card of facade.datasetCards(); track card.dataset.datasetId) { <li uiCardTile icon="lucideDatabase" [name]="card.dataset.name" [line]="card.agent" [facts]="card.facts" (opened)="facade.openDataset(card.dataset.datasetId)"></li> }</ul>`.
  - `hub-graders`: a row of family chips (`<button type="button" uiChip [attr.aria-pressed]="facade.family() === f" (click)="facade.family.set(facade.family() === f ? null : f)">{{ facade.m().family[f] }}</button>`)
    then `ui-card-tiles` with `li uiCardTile icon="lucideScale" [name]="card.name" [line]="card.plain" [off]="card.off"` and
    `<span badge uiBadge>{{ card.badge }}</span>`, opened → `facade.openGrader(card.id)`.
  - `hub-review`: list of queues as `uiCardTile` (`icon="lucideClipboardCheck"`, facts `review.progress(done, total)`),
    opened → `facade.openQueue`; empty `review.noneTitle`.
  - `hub-monitoring`: `uiCardTile` per monitor (`icon="lucideActivity"`, name = agent name, facts
    `monitor.facts(intervalHours, alertState word)`), opened → `facade.openMonitor(agentId)`.
- **Tests:** `EV/evals-page.facade.spec.ts` (copy the TestBed shape of `agent-page.facade.spec.ts`; `EvalsFacade` stub
  with signals; `foundList` runs for real):
  - `it('lists the recent runs while nothing is asked')`, `it('asks the server for the runs of one agent')`
    (pick agent `a1` → after 250 ms `runsApi.runs$` called with `{ agentId: 'a1' }`, use `jest.useFakeTimers()`),
    `it('says unmatched when a filter finds nothing')`, `it('shows built-in graders before the reader's judges')`,
    `it('filters graders by family')`, `it('opens a run')`.
  - `EV/model/hub-rows.spec.ts`: `it('shows the interval only in expert view')`; `it('words a running run')`.
- **Acceptance:** `make front-copilot-check`.
- **Done when:** with the mock (07), `/evals` lists the 13 fixture runs, filtering by "Contract Drafter" leaves its runs.

### FE-021 — Agent panel and agent picker

- **Phase:** P2. **Depends on:** FE-020.
- **`EV/agent-evals.facade.ts`**:
  ```ts
  @Injectable()
  export class AgentEvalsFacade {
    private readonly evals = inject(EvalsFacade);
    private readonly runsApi = inject(EvalRunsApiClient);
    private readonly monitors = inject(EvalMonitorFacade);
    private readonly address = inject(PageAddress);
    private readonly desk = inject(EvalsDesk);
    readonly m = injectEvalsMessages();
    readonly colors = computed(() => chartColors(inject(ConfigFacade).theme()));   // field initializer in injection context
    /** The agent of the page (`/agents/<id>`), as ProjectTasksFacade reads it. */
    readonly agentId = computed(() => (this.address.page() === 'agents' ? this.address.item() ?? '' : ''));
    /** This agent's latest runs (normal purpose), newest first: a resource over runsApi.runs$({ agentId, purpose: 'normal' }). */
    readonly runs: Resource<readonly EvalRunInfo[] | undefined>;
    readonly lastRun: Signal<EvalRunInfo | null>;           // the newest run whose status is not cancelled, failed or budget_exceeded
    readonly lastVerdict: Signal<VerdictWords | null>;      // runVerdict(lastRun, dataset, m)
    readonly live: Signal<EvalProgressEvent | null>;        // evals.progressOf(lastRun.runId) when it is running
    /** The sparkline: the agent's first monitor's series when one exists, else its succeeded normal runs' pass rates as points. */
    readonly spark: Signal<string>;                         // trendOption(series, colors, m, { spark: true }) — '' when fewer than 2 points
    readonly hasData: Signal<boolean>;                      // runs().length > 0
    readonly state: Signal<'reading' | 'none' | 'found' | 'failed'>;
    evaluate(): void;      // desk.evaluate(agentId())
    seeAll(): void;        // address.open(EVALS_PATH) — the hub, runs view
    tryChange(): void;     // address.open(EVAL_PLAYGROUND_PATH, agentId())
    openLast(): void;      // address.open(EVAL_RUN_PATH, lastRun.runId)
    retry(): void;         // runs.reload()
  }
  ```
  The spark series of runs is built by `EV/model/runs-series.ts`: `seriesOfRuns(runs, agentId): EvalMonitorSeries`
  (monitorId `''`, graderId `pass_rate`, threshold `null`, points = succeeded runs oldest first: `{ at: endedAt, runId, value, low, high, n }` of `summary.passRate`).
- **`EV/components/agent-evals/agent-evals.{ts,html}`** (`ak-agent-evals`, `providers: [AgentEvalsFacade]`,
  host `[attr.data-panel]="'evals'"`):
  ```html
  <section class="flex flex-col gap-3">
    <h2 class="ui-item-heading">{{ facade.m().panel.title }}</h2>
    @switch (facade.state()) {
      @case ('reading') { <ui-loading compact [title]="facade.m().panel.loading" /> }
      @case ('failed') { <ui-empty compact art="trouble" [title]="facade.m().panel.unread" [action]="facade.m().common.tryAgain" (acted)="facade.retry()" /> }
      @case ('none') { <ui-empty compact art="compass" [title]="facade.m().panel.noneTitle" [line]="facade.m().panel.noneLine" [action]="facade.m().panel.evaluate" (acted)="facade.evaluate()" /> }
      @default {
        @if (facade.lastVerdict(); as v) { <button type="button" uiButton="ghost" (click)="facade.openLast()"><ui-verdict-badge [tone]="v.tone" [label]="v.label" /></button> <p class="text-sm">{{ v.line }}</p> }
        @if (facade.live(); as live) { <ui-meter [value]="live.done" [max]="live.total" [label]="facade.m().run.progress(live.done, live.total)" /> }
        @if (facade.spark()) { <mca-aiw-echart-view pageFont untitled quiet [height]="48" [option]="facade.spark()" /> }
        <div class="flex gap-2">
          <button type="button" uiButton="primary" size="sm" (click)="facade.evaluate()">{{ facade.m().panel.evaluate }}</button>
          <button type="button" uiButton="ghost" size="sm" (click)="facade.seeAll()">{{ facade.m().panel.seeAll }}</button>
          <button type="button" uiButton="ghost" size="sm" (click)="facade.tryChange()"><ng-icon name="lucideSplit" aria-hidden="true" />{{ facade.m().panel.tryChange }}</button>
        </div>
      }
    }
  </section>
  ```
  (`ui-item-heading` is the class of the agent page's own headings, `agent-page.html`.)
- **`EV/agent-pick.facade.ts`** + `components/agent-pick/agent-pick.{ts,html}` (`ak-agent-pick`, the
  `eval-agent-pick` dialog): `ui-dialog [open]="facade.open()" [title]="facade.m().pick.title" size="md" (closed)="facade.close()"`
  with a `ui-select` of `AgentsFacade.all()` (value = agentId, label = name) and a primary button `pick.evaluate`
  that calls `desk.evaluate(agentId)` then `desk.close()`. Facade members: `open = computed(() => desk.asked()?.kind === 'pick-agent')`,
  `options: Signal<readonly SelectOption[]>`, `chosen = signal('')`, `go(): void`, `close(): void`. No agent →
  `ui-empty compact` `pick.noAgents` with a ghost button opening `/agents`.
- **Tests:** `EV/agent-evals.facade.spec.ts`: `it('reads the runs of the agent on its page')`, `it('says none for an agent never evaluated')`,
  `it('follows a running run live')`, `it('draws no sparkline with one point')`. `EV/agent-pick.facade.spec.ts`:
  `it('opens the wizard for the chosen agent and closes')`.
- **Acceptance:** `make front-copilot-check`; with the mock, `/agents/demo-invoice-extractor` shows the panel with
  the badge "Too early to tell" (`runVerdict` of the newest run, `run-inv-v2-full`: banner `too_early` because 24
  cases < 30, D-041).

### FE-022 — Dataset page, cases, versions, case editor

- **Phase:** P2 (candidates and lineage tabs: FE-053). **Depends on:** FE-020.
- **`EV/dataset-page.facade.ts`**:
  ```ts
  export type DatasetTab = 'cases' | 'files' | 'import' | 'versions' | 'candidates' | 'lineage';
  @Injectable()
  export class DatasetPageFacade {
    private readonly evals = inject(EvalsFacade);
    private readonly api = inject(EvalsApiClient);
    private readonly address = inject(PageAddress);
    private readonly ask = inject(AskFirst);
    private readonly wand = inject(WandDesk);
    readonly m = injectEvalsMessages();
    readonly expert = inject(ExpertView).expert;
    readonly datasetId = computed(() => (this.address.page() === EVAL_DATASET_PATH ? this.address.item() ?? '' : ''));
    readonly dataset: Signal<EvalDatasetInfo | null>;        // evals.dataset(datasetId()) re-evaluated per id
    readonly thing: OneThing;                                // oneThing({ id: datasetId, held: dataset, read: (id) => evals.readDataset$(id), always: true })
    readonly tab: Signal<DatasetTab>;                        // askSignal('tab') validated, default 'cases'
    readonly version: Signal<number | null>;                 // askSignal('version') parsed, null = latest
    readonly tabs: Signal<readonly Segment[]>;               // cases (count caseCount), files (fixtureCount), import, versions (latestVersion), candidates (candidateCount; only when > 0 or tab is candidates), lineage (only in expert view)
    readonly versions: Resource<readonly EvalDatasetVersionInfo[] | undefined>;   // api.versions$(datasetId)
    readonly renaming = signal(false);
    readonly menuOpen = signal(false);
    readonly runsHere: Signal<readonly EvalRunInfo[]>;       // evals.runs() filtered by datasetId, 5 newest
    go(tab: string): void;                     // address.openAsking(EVAL_DATASET_PATH, datasetId(), { tab })
    showVersion(version: number | null): void; // openAsking … { version: version === null ? null : String(version) }
    rename(name: string): void;                // api.updateDataset$(id, { name }) → evals.keepDataset
    async remove(): Promise<void>;             // AskFirst { title: m.dataset.deleteTitle(name), text: m.dataset.deleteText, action: m.dataset.delete } → api.deleteDataset$ → evals.dropDataset → address.open(EVALS_PATH)
    tag(version: number, tag: string): void;   // api.tagVersion$ → versions.reload()
    resample(size: number): void;              // api.resampleQuick$(id, { size, seed: dataset.quickSeed }) → keepDataset
    findGaps(): void;                          // wand.gaps(datasetId(), runsHere()[0]?.runId ?? null)  (P3 button)
    back(): void;                              // address.open(EVALS_PATH)
    retry(): void;                             // thing.retry()
  }
  ```
- **`EV/dataset-cases.facade.ts`**:
  ```ts
  export type CaseView = 'all' | 'quick' | 'active' | 'archived';
  @Injectable()
  export class DatasetCasesFacade {
    private readonly page = inject(DatasetPageFacade);
    private readonly evals = inject(EvalsFacade);
    private readonly api = inject(EvalsApiClient);
    private readonly desk = inject(EvalsDesk);
    readonly m = this.page.m;
    readonly expert = this.page.expert;
    readonly view = signal<CaseView>('all');
    readonly form = form(signal({ words: '', picked: [] as readonly FilterPick[] }));
    readonly views: Signal<readonly ViewChoice<CaseView>[]>;   // all (caseCount), quick (quickCount), active, archived (archivedCount)
    readonly filters: Signal<readonly FilterGroup[]>;          // tags of the dataset; sources; roles (expert only)
    readonly list: PagedList<EvalCaseInfo, EvalCasesAsk>;      // evals.casesList(page.datasetId) or, when page.version() !== null, a PagedList over api.versionCasesPage$
    readonly ask: Signal<EvalCasesAsk>;                        // from view + form (status 'active'|'archived', quick, tag, source, role, q); asked with askWhenSettled
    readonly pageIndex = signal(1);                            // ui-pager page (50 per page): page n shows items[(n−1)*50 .. n*50)
    readonly rows: Signal<readonly DataRow[]>;                 // datasetCaseRows(items of the page, expert, m) — EV/model/dataset-rows.ts
    readonly columns: Signal<readonly DataColumn[]>;           // input, expected, tags, source, quick ✓ (+ role, cluster in expert)
    readonly pageCount: Signal<number>;                        // ceil((list.total() ?? items.length) / 50)
    readonly selected = signal<readonly string[]>([]);
    readonly state: Signal<ListState>;
    readonly bulkResult = signal<EvalBulkResult | null>(null);  // refused ids are shown under the bar with their messages
    go(page: number): void;          // pageIndex.set(page); list.more() while items.length < page*50 and hasMore()
    open(caseId: string): void;      // desk.editCase(datasetId, caseId)
    add(): void;                     // desk.editCase(datasetId, null)
    bulk(change: 'activate' | 'archive' | 'quick' | 'unquick'): void;  // api.bulkCases$ with status/quick → bulkResult, list.refresh(), evals.readDataset$
    addTag(tag: string): void;       // api.bulkCases$({ caseIds: selected, addTags: [tag] })
    retry(): void; clear(): void;
  }
  ```
  `EV/model/dataset-rows.ts`: `expectedSummary(e: readonly EvalExpectation[], m): string` — one line per the first
  expectation by kind: classification → label; multi_label → labels joined `, `; fields → `fields.count(n)`;
  numeric → value + unit; text → first 60 chars of reference or `text.rubric`; extraction → `fields.count(fields.length) · document`;
  chart → `chart.summary(chartType, series.length)`; contract → `contract.summary(requiredClauses.length, fieldValues.length)`;
  trajectory → `tools joined`; behaviour → `behaviour.<expect>`; any other → `expect.kind.<kind>`; none →
  `cases.noExpectation` (warning badge). Input cell = `previewOf(input.utterance)` from `@copilot/util` (80 chars).
- **`EV/case-editor.facade.ts`** (dialog `eval-case`):
  ```ts
  @Injectable()
  export class CaseEditorFacade {
    private readonly desk = inject(EvalsDesk);
    private readonly api = inject(EvalsApiClient);
    private readonly evals = inject(EvalsFacade);
    readonly m = injectEvalsMessages();
    readonly expert = inject(ExpertView).expert;
    readonly asked = computed(() => { const a = this.desk.asked(); return a?.kind === 'case' ? a : null; });
    readonly open = computed(() => this.asked() !== null);
    readonly current: Resource<EvalCaseInfo | undefined>;     // casesPage$(datasetId, { q: caseId }, {limit: 1}) for an existing case (exact id match)
    readonly model = signal<CaseDraft>(EMPTY_DRAFT);           // { utterance, kind: EvalOutputType, value: string, rubric: string, tags: string, status: EvalCaseStatus }
    readonly form = form(this.model, (p) => { required(p.utterance); });
    readonly kinds: Signal<readonly SelectOption[]>;           // the 18 kinds with words `expect.kind.<kind>`; P2 editor edits only classification, numeric, text, behaviour, fields (JSON) — other kinds are shown read-only with their JSON in expert view
    readonly expectationJson: Signal<string>;                  // prettyJson(current expectations) — expert view
    readonly error = signal('');
    readonly saving = signal(false);
    save(): void;     // new → api.addCases$(id, { cases: [draftToBody(model)] }); existing → api.updateCase$(id, caseId, patch); then evals.readDataset$, close
    archive(): void;  // updateCase$({ status: 'archived' })
    close(): void;    // desk.close()
  }
  ```
  `EV/model/case-draft.ts`: `draftOf(c: EvalCaseInfo | null): CaseDraft`, `draftToBody(d: CaseDraft): EvalCaseBody`
  (classification → `{kind, label: value}`; numeric → `{kind, value: Number(value)}`; text → `{kind, reference: value, rubric}`;
  behaviour → `{kind, expect: value}`; fields → `{kind, fields: Object.entries(JSON.parse(value)).map(([path, v]) => ({ path, value: v }))}`;
  tags split on `,` and trimmed). Errors from the server: the response `detail` into `error`.
- **Components:**
  - `dataset-page` (`ak-dataset-page`, `providers: [DatasetPageFacade, DatasetCasesFacade, DatasetFilesFacade, ImportFacade, ImportTarget, CoordinateFacade]`;
    `ImportTarget` is provided with `useFactory: () => datasetImportTarget(inject(DatasetPageFacade))`, FE-024):
    ```html
    <!-- MOCK(eval-studio): demo banner. Remove when the evals backend is live — plan Part K, task K-2. -->
    <ak-eval-demo-banner />
    @switch (facade.thing.state()) {
      @case ('reading') { <ui-loading art="sheet" [title]="facade.m().dataset.loading" /> }
      @case ('missing') { <ui-empty art="missing" [title]="facade.m().dataset.missing" [action]="facade.m().common.back" (acted)="facade.back()" /> }
      @case ('unread') { <ui-empty art="trouble" [title]="facade.m().dataset.unread" [action]="facade.m().common.tryAgain" (acted)="facade.retry()" /> }
      @default {
        @if (facade.dataset(); as d) {
          <ui-item-head [list]="facade.m().hub.title" listIcon="lucideFlaskConical" [what]="facade.m().dataset.what" [name]="d.name" renames
            [(open)]="facade.menuOpen" [(renaming)]="facade.renaming" (backed)="facade.back()" (renamed)="facade.rename($event)">
            <button type="button" uiMenuItem="danger" (click)="facade.remove()"><ng-icon name="lucideTrash2" aria-hidden="true" /><span>{{ facade.m().dataset.delete }}</span></button>
          </ui-item-head>
          <header uiItemHero icon="lucideDatabase" [name]="d.name"><p>{{ facade.m().datasets.facts(d.caseCount, d.latestVersion, '') }}</p><ak-expert-toggle /></header>
          <ui-segmented [label]="facade.m().dataset.tabs" [segments]="facade.tabs()" [value]="facade.tab()" (valueChange)="facade.go($event)" />
          @switch (facade.tab()) {
            @case ('cases') { <ak-dataset-cases /> }
            @case ('files') { <ak-dataset-files /> }
            @case ('import') { <ak-dataset-import /> }
            @case ('versions') { <ak-dataset-versions /> }
            @case ('candidates') { <ak-dataset-candidates /> }
            @case ('lineage') { <ak-dataset-lineage /> }
          }
        }
      }
    }
    ```
  - `dataset-cases`: `ui-views` (views) + `ui-gallery-tools` (search, filter menu, button `cases.add`), then
    `ui-list-states` around `<ui-data-table selectable …>` with `[(selected)]="facade.selected"`; when
    `selected().length > 0` a bar `<div class="flex gap-2" role="toolbar" [attr.aria-label]="facade.m().cases.bulkBar">`
    with buttons `cases.activate`, `cases.archive`, `cases.addToQuick`, `cases.removeFromQuick`; then
    `<ui-pager [page]="facade.pageIndex()" [count]="facade.pageCount()" (go)="facade.go($event)" />`.
  - `dataset-versions`: `<ul>` of versions, each `li` with `v{{n}}`, `uiBadge="accent"` tag when set, created date,
    `note`, a `ui-row-menu` with `versions.tagBaseline` (`tag(v, 'baseline')`), `versions.tagProd`
    (`tag(v, 'prod')`), `versions.clearTag` (`tag(v, '')`), `versions.show` (`showVersion(v)`); expert view adds the
    fingerprint (`shortPrint`). Below: `versions.quickLine(quickCount, quickSize)` with a `ui-select` of sizes
    `[10, 20, 50, 100]` and button `versions.resample` → `resample(size)`.
  - `case-editor` (`ak-case-editor`, `providers: [CaseEditorFacade]`): `ui-dialog [open]="facade.open()" size="lg"
    [title]="facade.asked()?.caseId ? m.caseEditor.editTitle : m.caseEditor.newTitle"` with
    `<form>`: `uiField` label `caseEditor.utterance` + `<textarea uiInput [formField]="facade.form.utterance">`,
    `ui-select` `caseEditor.kind` (`[formField]="facade.form.kind"`), value field (`<textarea uiInput>` with label
    `caseEditor.value.<kind>`), rubric (text kind only), tags (`uiInput`), status `ui-segmented` active/candidate;
    expert: `mca-aiw-text-view` of `expectationJson()`; footer buttons `common.cancel`, `caseEditor.archive`
    (existing only), primary `common.save` `[busy]="facade.saving()"`; `<p uiHelp [error]="true">{{ facade.error() }}</p>`.
    (Use exactly the field markup of `agent-dialog.html`: read it and copy its `uiField`/label structure.)
- **Tests:**
  - `EV/dataset-page.facade.spec.ts`: `it('reads the dataset of the address')`, `it('says missing on 404')`,
    `it('switches tab through the address')` (`openAsking('eval-dataset', 'd1', { tab: 'files' })`),
    `it('asks before deleting and goes back to the hub')`.
  - `EV/dataset-cases.facade.spec.ts`: `it('asks quick cases only')` (`view quick` → ask `{ quick: true }`),
    `it('reads the cases of an older version')`, `it('lists refused ids of a bulk change')`, `it('pages by 50')`.
  - `EV/model/case-draft.spec.ts`: round trip for each editable kind; `fields` with invalid JSON throws
    `SyntaxError` and the facade sets `error` to `caseEditor.badJson`.
- **Acceptance:** `make front-copilot-check`.

### FE-023 — Files tab (document, world state, cassette, client answers)

- **Phase:** P2. **Depends on:** FE-022.
- **`EV/dataset-files.facade.ts`**:
  ```ts
  @Injectable()
  export class DatasetFilesFacade {
    private readonly page = inject(DatasetPageFacade);
    private readonly api = inject(EvalsApiClient);
    private readonly evals = inject(EvalsFacade);
    private readonly ask = inject(AskFirst);
    readonly m = this.page.m;
    readonly files: Resource<readonly EvalFixtureInfo[] | undefined>;   // api.fixtures$(datasetId)
    readonly kind = signal<EvalFixtureKind>('document');
    readonly kinds: Signal<readonly Segment[]>;                          // document, world_state, cassette, client_answers (words files.kind.<k>)
    readonly accept: Signal<string>;                                     // document: '.pdf,.png,.jpg,.jpeg,.docx,.md,.json'; others: '.json'
    readonly uploading = signal(false);
    readonly error = signal('');
    readonly previewId = signal<string | null>(null);                    // a document opened in the side preview
    readonly previewUrl: Signal<string | null>;                          // resource over api.fixtureBlob$ → URL.createObjectURL (revoked on change/destroy)
    readonly previewJson: Resource<string | undefined>;                   // JSON kinds: Blob.text() pretty-printed (prettyJson)
    readonly captureConsent = signal(false);
    readonly capturing = signal(false);
    pick(files: readonly File[]): void;    // each: api.addFixture$(id, file, kind(), file.name, false) → files.reload(), evals.readDataset$
    remove(f: EvalFixtureInfo): Promise<void>;  // AskFirst then deleteFixture$
    show(fixtureId: string | null): void;
    capture(): void;                       // api.capture$(id, { caseIds: [], consent: captureConsent() }) — empty caseIds = all active cases; on accept, wait for evals.changed$ kind 'fixtures' with id === datasetId then files.reload()
  }
  ```
- **Component** `dataset-files`: `ui-segmented` of kinds, `ui-file-pick [label]="m.files.add(kind word)" [accept]="facade.accept()" multiple (picked)="facade.pick($event)"`,
  `ui-list-states` around a `<ul>` of files (`ng-icon` by kind: document `lucideFileText`, world_state `lucideDatabase`,
  cassette `lucideHistory`, client_answers `lucideMessageSquare`; name; size; pages count for documents; badge
  `files.captured` when `captured`; `ui-row-menu` with Open/Delete). The preview below the list:
  `@if (facade.previewUrl()) { <mca-aiw-pdf-view quiet [objectUrl]="facade.previewUrl()!" /> }` for PDFs,
  `<mca-aiw-text-view [text]="facade.previewJson.value() ?? ''" />` for JSON kinds. A capture section (world-state
  flows, shown when the dataset's `outputType` is `contract` or `trajectory`): a checkbox `files.captureConsent`
  bound `[(checked)]` through a signal form field, button `files.capture` disabled until consent, and the line
  `files.captureLine`.
- **Tests:** `EV/dataset-files.facade.spec.ts`: `it('uploads each picked file with the chosen kind')`,
  `it('refuses capture without consent')` (button disabled; `capture()` does nothing), `it('re-reads files when the capture ends')`.
- **Acceptance:** `make front-copilot-check`.

### FE-024 — Import with column mapping (dataset page and wizard)

- **Phase:** P2. **Depends on:** FE-022.
- **`EV/import-target.ts`** — what an import is for, provided by the page that hosts it:
  ```ts
  @Injectable()
  export abstract class ImportTarget {
    /** The dataset the rows go to; '' while none exists yet (the wizard makes it on commit). */
    abstract readonly datasetId: Signal<string>;
    abstract readonly outputType: Signal<EvalOutputType>;
    /** Makes the dataset when `datasetId()` is '' and returns its id (the wizard); the dataset page returns its own. */
    abstract ensure$(): Observable<string>;
    /** The import ended: the host moves on (dataset page: tab 'cases'; wizard: next step). */
    abstract done(result: EvalImportResult): void;
  }
  export function datasetImportTarget(page: DatasetPageFacade): ImportTarget;   // datasetId = page.datasetId; outputType = page.dataset()?.outputType ?? 'text'; ensure$ = of(datasetId()); done → page.go('cases')
  ```
- **`EV/import.facade.ts`**:
  ```ts
  @Injectable()
  export class ImportFacade {
    private readonly api = inject(EvalsApiClient);
    private readonly evals = inject(EvalsFacade);
    private readonly target = inject(ImportTarget);
    readonly m = injectEvalsMessages();
    readonly file = signal<File | null>(null);
    readonly preview = signal<EvalImportPreview | null>(null);
    readonly reading = signal(false);
    readonly committing = signal(false);
    readonly error = signal('');
    /** The mapping as the reader edits it; starts as the server's guess. */
    readonly mapping = signal<EvalColumnMapping>({});
    readonly convention = signal<EvalBoxConvention | null>(null);
    readonly isExtraction: Signal<boolean>;                    // target.outputType() === 'extraction' or preview().format === 'json' with boxes
    readonly columns: Signal<readonly ColumnChoice[]>;         // one per preview column: { column, options: SelectOption[], value: target key } — EV/model/column-map.ts
    readonly table: Signal<{ readonly name: string; readonly rows: TableRows } | null>;  // header + first 20 rows for SheetViewComponent [table]
    readonly problems: Signal<readonly string[]>;              // first 20 problems as `import.problem(row, column, message)`
    readonly result = signal<EvalImportResult | null>(null);
    readonly accept = '.csv,.xlsx,.jsonl,.yaml,.yml,.json';
    pick(files: readonly File[]): void;          // file.set(files[0]); preview$()
    setColumn(column: string, value: string): void;  // value encodes `target` or `metadata:<key>` / `field_value:<path>`; then preview$() with the mapping (problems recomputed)
    setConvention(c: EvalBoxConvention): void;   // convention.set(c); preview$() with convention
    commit(): void;                              // target.ensure$() → api.importCases$(id, file, mapping) → result.set, evals.readDataset$(id), target.done(result)
    reset(): void;
    private preview$(): void;                    // api.previewImport$(file, { datasetId: target.datasetId() || undefined, convention: convention(), mapping: mapping() or null on the first read }) → preview.set; first read: mapping.set(guessed), convention.set(convention ?? detectedConvention)
  }
  ```
  Errors: HTTP 413 → `error.set(m.import.tooLarge)`; 415 → `m.import.unknownFormat`; other → `detail` of the body.
  `EV/model/column-map.ts`: `interface ColumnChoice { readonly column: string; readonly options: readonly SelectOption[]; readonly value: string }`;
  `columnChoices(preview, mapping, outputType, m): ColumnChoice[]` — options in this order: `utterance`, `expected`
  (only for output types of 03 §3.3 rule 3), `rubric`, `must_contain`, `tags`, `cluster`, `document`, `field`,
  `value`, `page`, `x0`, `y0`, `x1`, `y1` (the last eight only when `outputType === 'extraction'`),
  `metadata:<column>`, `ignore`; labels `import.target.<target>`; `mappingWith(mapping, column, value): EvalColumnMapping`.
- **Components:**
  - `dataset-import` (`ak-dataset-import`, injects `ImportFacade`):
    ```html
    @if (!facade.file()) {
      <ui-file-pick [label]="facade.m().import.pick" [accept]="facade.accept" (picked)="facade.pick($event)" />
      <p class="text-sm text-muted-foreground">{{ facade.m().import.formats }}</p>
    } @else {
      @if (facade.reading()) { <ui-loading art="sheet" [title]="facade.m().import.reading" /> }
      @if (facade.error()) { <p uiHelp [error]="true">{{ facade.error() }}</p> }
      @if (facade.preview(); as p) {
        @if (facade.isExtraction()) { <ak-coordinate-step /> } @else { <ak-column-map /> }
        @if (facade.table(); as t) { <mca-aiw-sheet-view quiet [table]="t" /> }
        <p>{{ facade.m().import.previewRows(p.rows.length, p.totalRows) }}</p>
        @for (problem of facade.problems(); track $index) { <p uiHelp [error]="true">{{ problem }}</p> }
        <div class="flex gap-2">
          <button type="button" uiButton="ghost" (click)="facade.reset()">{{ facade.m().import.another }}</button>
          <button type="button" uiButton="primary" [busy]="facade.committing()" (click)="facade.commit()">{{ facade.m().import.commit(p.totalRows) }}</button>
        </div>
      }
      @if (facade.result(); as r) { <p role="status">{{ facade.m().import.imported(r.added, r.candidates, r.skipped, r.version) }}</p> }
    }
    ```
    (`ui-field-error` takes a form field, not a text: a free error line is `<p uiHelp [error]="true">`, `UI/field.directive.ts`.)
  - `column-map` (`ak-column-map`, injects `ImportFacade`): `<ul>` with one `li` per `facade.columns()`:
    `<ui-select [label]="facade.m().import.columnFor(choice.column)" [options]="choice.options" [value]="choice.value" (valueChange)="facade.setColumn(choice.column, $event)" />`.
- **Tests:** `EV/import.facade.spec.ts`: `it('previews a picked file and takes the guess')`, `it('previews again with the edited mapping')`,
  `it('says too large on 413')`, `it('makes the dataset first in the wizard then imports')` (a stub `ImportTarget`
  whose `ensure$` emits `'d9'`; `importCases$` called with `'d9'`), `it('hands the result to the target')`.
  `EV/model/column-map.spec.ts`: extraction columns offered only for extraction; `metadata:region` round trip.
- **Acceptance:** `make front-copilot-check`; with the mock, importing `samples/stats-expected.csv` on the Stats Charts
  dataset shows the guessed mapping, the preview grid, and "Imported 12 examples as version 2".

### FE-025 — Flow 1: coordinate step and box overlay (I-2)

- **Goal:** the reader sees the first document with the ground-truth boxes drawn on it and picks the convention
  until "the green boxes sit on the right words" (Part I §I1 step 3).
- **Phase:** P2. **Depends on:** FE-024, FE-018 (`eval-box.ts`).
- **`EV/coordinate.facade.ts`**:
  ```ts
  @Injectable()
  export class CoordinateFacade {
    private readonly imports = inject(ImportFacade);
    private readonly api = inject(EvalsApiClient);
    private readonly target = inject(ImportTarget);
    readonly m = this.imports.m;
    readonly conventions: Signal<readonly Segment[]>;     // the four conventions, D-085 tie order, labels `coords.<convention>`; the detected one gets the suffix `coords.detected`
    readonly convention: Signal<EvalBoxConvention | null> = this.imports.convention;
    readonly detected: Signal<EvalBoxConvention | null>;  // preview().detectedConvention
    /** The document of the first preview box, as a fixture of the target dataset. */
    readonly documentName: Signal<string | null>;         // preview().boxes[0]?.document ?? null
    readonly fixture: Resource<EvalFixtureInfo | null | undefined>;   // api.fixtures$(datasetId) → find(f => f.name === documentName && f.kind === 'document')
    readonly objectUrl: Signal<string | null>;            // resource over api.fixtureBlob$ → URL.createObjectURL (revoked on change/destroy)
    readonly highlights: Signal<PdfHighlights | undefined>;  // boxHighlights(preview().boxes for documentName) — undefined when no box
    readonly onText: Signal<{ readonly on: number; readonly all: number }>;  // boxes with onText / boxes of that document
    readonly confirmed = signal(false);                   // "Yes, they sit on the right words"
    readonly needsFiles: Signal<boolean>;                 // no document fixture matches: ask for the PDFs first
    choose(c: string): void;                              // imports.setConvention(c as EvalBoxConvention); confirmed.set(false)
    confirm(): void;                                      // confirmed.set(true)
    pickDocuments(files: readonly File[]): void;          // target.ensure$() → api.addFixture$(id, file, 'document', file.name) for each → fixture.reload(), imports re-preview
  }
  ```
- **Component** `coordinate-step` (`ak-coordinate-step`, injects `CoordinateFacade`):
  ```html
  <section class="flex flex-col gap-3">
    <h3>{{ facade.m().coords.title }}</h3>
    @if (facade.needsFiles()) {
      <p>{{ facade.m().coords.needsFiles }}</p>
      <ui-file-pick [label]="facade.m().coords.addDocuments" accept=".pdf,.png,.jpg,.jpeg" multiple (picked)="facade.pickDocuments($event)" />
    } @else {
      <p>{{ facade.m().coords.question }}</p>
      <ui-segmented [label]="facade.m().coords.convention" [segments]="facade.conventions()" [value]="facade.convention() ?? ''" (valueChange)="facade.choose($event)" />
      <p class="text-sm">{{ facade.m().coords.onText(facade.onText().on, facade.onText().all) }}</p>
      @if (facade.objectUrl()) { <mca-aiw-pdf-view quiet [objectUrl]="facade.objectUrl()!" [highlights]="facade.highlights()" /> } @else { <ui-loading compact /> }
      <button type="button" uiButton="primary" size="sm" [attr.aria-pressed]="facade.confirmed()" (click)="facade.confirm()">{{ facade.m().coords.yes }}</button>
    }
  </section>
  ```
  The PDF view draws the highlights in its single style (the existing `PdfViewComponent` has one highlight style;
  boxes are not recoloured). The "green" in the copy is the viewer's highlight colour; the copy says "highlighted".
- **Import gating:** `ImportFacade.commit()` is refused (button disabled) for an extraction import until
  `CoordinateFacade.confirmed()` — `dataset-import` reads `facade.canCommit()`, add to `ImportFacade`:
  `readonly canCommit = computed(() => this.preview() !== null && (!this.isExtraction() || this.coordinatesConfirmed()))`
  where `coordinatesConfirmed` is a `signal(false)` that `CoordinateFacade.confirm()` sets through
  `imports.coordinatesConfirmed.set(true)` (and `choose` resets it to false).
- **Tests:** `EV/coordinate.facade.spec.ts`: `it('starts on the detected convention')`, `it('draws the first document's boxes as percentages')`
  (preview box `{ x0: 0.6503, y0: 0.077, x1: 0.902, y1: 0.0947 }` page 1 → highlight `{ x: 65.03, y: 7.7, width: 25.17, height: 1.77 }`),
  `it('asks for the documents when no fixture matches')`, `it('needs a new yes after another convention')`.
- **Acceptance:** `make front-copilot-check`; with the mock: upload `samples/invoices-ground-truth.json` on the
  Invoice dataset → the segmented control starts on the PDF-points preset with the "Detected" badge, the first
  invoice shows its five boxes on the words (`po_number` is absent there); choosing the pixels preset moves the boxes
  off the words ("0 of 5 boxes sit on words").

### FE-026 — Wizard frame, state and step 1 (Examples)

- **Phase:** P2. **Depends on:** FE-024, FE-025.
- **Steps (fixed):** 1 Examples · 2 What a good answer is · 3 Calibrate · 4 Robustness · 5 Run. The step is the
  `step` query param; the dataset id once known is `dataset`.
- **`EV/wizard-state.ts`** (plain `@Injectable()`, shared by the wizard facades):
  ```ts
  @Injectable()
  export class WizardState {
    readonly agentId = signal('');
    readonly datasetId = signal('');
    readonly outputType = signal<EvalOutputType>('text');
    readonly name = signal('');
    /** Checks chosen in step 2 (start: the suggestions with on = true). */
    readonly graders = signal<readonly EvalGraderSpec[]>([]);
    readonly variants = signal<readonly EvalVariantKind[]>([]);
    readonly scope = signal<EvalRunScope>('quick');
    readonly trials = signal(1);
    /** Step validity flags written by the step facades. */
    readonly examplesReady = signal(false);
    readonly checksReady = signal(false);
  }
  ```
- **`EV/wizard.facade.ts`**:
  ```ts
  @Injectable()
  export class WizardFacade {
    private readonly address = inject(PageAddress);
    private readonly agents = inject(AgentsFacade);
    private readonly evals = inject(EvalsFacade);
    readonly state = inject(WizardState);
    readonly m = injectEvalsMessages();
    readonly agentId = computed(() => (this.address.page() === EVALUATE_PATH ? this.address.item() ?? '' : ''));
    readonly agent: Signal<UserAgent | null>;           // agents.one(agentId) — and a oneThing over agents.read$ (always false)
    readonly thing: OneThing;
    readonly step: Signal<1 | 2 | 3 | 4 | 5>;          // askSignal('step') parsed, clamped, default 1
    readonly steps: Signal<readonly StepperStep[]>;     // labels wizard.steps[i]; done for i < step, current = step, todo after
    readonly canNext: Signal<boolean>;                  // 1: state.examplesReady(); 2: state.checksReady(); 3: true (calibration is optional); 4: true; 5: false (step 5 has Start)
    constructor();   // effect: agentId → state.agentId; askSignal('dataset') → state.datasetId (when non-empty) and evals.readDataset$ → state.outputType/name
    next(): void;    // openAsking(EVALUATE_PATH, agentId, { step: String(step + 1), dataset: state.datasetId() || null })
    back(): void;    // step 1 → address.open('agents', agentId); else step − 1
    go(n: number): void;   // only to a done or current step
    leave(): void;   // address.open('agents', agentId())
  }
  ```
- **`EV/wizard-examples.facade.ts`** (step 1):
  ```ts
  export type ExampleSource = 'file' | 'sessions' | 'existing';
  @Injectable()
  export class WizardExamplesFacade {
    private readonly state = inject(WizardState);
    private readonly api = inject(EvalsApiClient);
    private readonly evals = inject(EvalsFacade);
    private readonly sessions = inject(SessionsFacade);
    readonly m = injectEvalsMessages();
    readonly source = signal<ExampleSource | null>(null);
    readonly outputTypes: Signal<readonly SelectOption[]>;    // the 18 types, words `expect.kind.<t>`; the first six offered first: extraction, chart, contract, text, classification, fields
    readonly form = form(signal({ name: '', outputType: 'text' as EvalOutputType }), (p) => { required(p.name); });
    readonly existing: Signal<readonly SelectOption[]>;       // evals.datasets() of this agent (agentId match) — "Use an examples set you already have"
    readonly sessionsList: PagedList<SessionSummary, …>;     // the reader's sessions, as the sessions page lists them (SessionsFacade paged list), each row a checkbox
    readonly pickedSessions = signal<readonly string[]>([]);
    readonly importDone = signal<EvalImportResult | null>(null);
    readonly error = signal('');
    choose(source: ExampleSource): void;
    useExisting(datasetId: string): void;      // state.datasetId.set, evals.readDataset$ → outputType; state.examplesReady.set(true)
    ensure$(): Observable<string>;            // creates the dataset when state.datasetId() is '': api.createDataset$({ name: form.name, agentId: state.agentId(), outputType: form.outputType }) → evals.keepDataset, state.datasetId.set
    fromSessions(): void;                     // ensure$() → api.fromSessions$(id, { sessions: picked.map(sessionId => ({ sessionId })) }) → importDone, examplesReady (candidates: the line says they need an answer)
    imported(result: EvalImportResult): void; // importDone.set(result); state.examplesReady.set(result.added > 0)
  }
  ```
  `WizardPage.providers` gives `ImportTarget` with `useFactory: () => wizardImportTarget(inject(WizardState), inject(WizardExamplesFacade))`
  (`datasetId = state.datasetId`, `outputType = state.outputType`, `ensure$ = examples.ensure$()`, `done = examples.imported`),
  defined in `EV/import-target.ts`.
- **Components** (each in `EV/components/wizard/<name>/<name>.{ts,html}`):
  - `wizard-page` (`ak-wizard-page`, `providers: [WizardState, WizardFacade, WizardExamplesFacade, ImportFacade, ImportTarget (factory), CoordinateFacade, WizardChecksFacade, GoldenFacade, ChecklistFacade, WizardCalibrateFacade, WizardRunFacade]`):
    ```html
    <!-- MOCK(eval-studio): demo banner. Remove when the evals backend is live — plan Part K, task K-2. -->
    <ak-eval-demo-banner />
    @switch (facade.thing.state()) {
      @case ('reading') { <ui-loading [title]="facade.m().wizard.loading" /> }
      @case ('missing') { <ui-empty art="missing" [title]="facade.m().wizard.agentMissing" /> }
      @case ('unread') { <ui-empty art="trouble" [title]="facade.m().wizard.agentUnread" [action]="facade.m().common.tryAgain" (acted)="facade.thing.retry()" /> }
      @default {
        <ui-item-head [list]="facade.agent()?.name ?? ''" listIcon="lucideBot" [what]="facade.m().wizard.what" [name]="facade.m().wizard.title" [menu]="false" (backed)="facade.leave()" />
        <ui-stepper [label]="facade.m().wizard.stepsLabel" [steps]="facade.steps()" (went)="facade.go($event)" />
        @switch (facade.step()) {
          @case (1) { <ak-wizard-examples /> }
          @case (2) { <ak-wizard-checks /> }
          @case (3) { <ak-wizard-calibrate /> }
          @case (4) { <ak-wizard-variants /> }
          @case (5) { <ak-wizard-run /> }
        }
        <footer class="flex justify-between">
          <button type="button" uiButton="ghost" (click)="facade.back()">{{ facade.m().wizard.back }}</button>
          @if (facade.step() < 5) { <button type="button" uiButton="primary" [disabled]="!facade.canNext()" (click)="facade.next()">{{ facade.m().wizard.next }}</button> }
        </footer>
      }
    }
    ```
  - `wizard-examples` (`ak-wizard-examples`, injects `WizardExamplesFacade`): before a source, the name field and the
    output-type `ui-select`, then three `li uiCardTile` choices (`icon="lucideUpload"` `wizard.uploadTile`,
    `icon="lucideMessageSquare"` `wizard.sessionsTile`, `icon="lucideDatabase"` `wizard.existingTile`) — the
    "Generate for me" tile of Part D is P3 (FE-053 adds it as a fourth tile). After `file`: `<ak-dataset-import />`.
    After `sessions`: a paged list of sessions with checkboxes (`<input uiCheckbox>` per row,
    `[checked]` and `(change)` on the facade's `pickedSessions`) and button `wizard.useSessions(n)`. After
    `existing`: a `ui-select` of `existing()`. `importDone` → `p role="status"` `import.imported(...)`.
- **Tests:** `EV/wizard.facade.spec.ts`: `it('starts on step 1')`, `it('cannot go on before examples are ready')`,
  `it('carries the dataset id in the address')`, `it('goes back to the agent from step 1')`, `it('refuses a step not reached')`.
  `EV/wizard-examples.facade.spec.ts`: `it('makes the dataset once, then imports into it')`, `it('takes past conversations as candidates')`.
- **Acceptance:** `make front-copilot-check`.

### FE-027 — Wizard step 2: what a good answer is (+ Flow 2 golden capture, Flow 3 checklist)

- **Phase:** P2. **Depends on:** FE-026.
- **`EV/wizard-checks.facade.ts`**:
  ```ts
  @Injectable()
  export class WizardChecksFacade {
    private readonly state = inject(WizardState);
    private readonly api = inject(EvalsApiClient);
    private readonly evals = inject(EvalsFacade);
    readonly m = injectEvalsMessages();
    readonly expert = inject(ExpertView).expert;
    readonly suggestions: Resource<EvalGraderSuggestions | undefined>;   // api.suggest$(state.datasetId()) when the id is set
    readonly rows: Signal<readonly CheckRow[]>;                           // checkRows(suggestions, state.graders(), catalog, m) — EV/model/check-rows.ts
    readonly inferredLine: Signal<string>;                                // suggestions.inferred → wizard.inferred(type word) else ''
    readonly mdeLine: Signal<string>;                                     // mdePoints → wizard.mde(points) else ''
    readonly yaml: Signal<string>;                                        // graderYaml(state.graders()) — expert view only
    readonly special: Signal<'extraction' | 'chart' | 'contract' | null>; // from state.outputType()
    readonly saving = signal(false);
    constructor();     // when suggestions arrive the first time: state.graders.set(checks.filter(c => c.on).map(c => c.spec)); state.checksReady.set(true)
    toggle(graderName: string): void;          // add/remove the spec of that suggestion
    save(): void;                              // api.updateDataset$(id, { graders: state.graders() }) → evals.keepDataset (called by WizardFacade.next() when step === 2: add to next(): `if (step() === 2) checks.save()`)
  }
  ```
  `EV/model/check-rows.ts`: `interface CheckRow { readonly name: string; readonly plain: string; readonly why: string; readonly layer: EvalGraderLayer; readonly on: boolean; readonly available: boolean }`;
  `checkRows(s, chosen, catalog, m)`; `graderYaml(specs): string` writes `- graderId: x\n  name: y\n  required: true\n` per spec (keys in this order: graderId, name, weight, threshold, required, appliesTo, judgeRef; only keys with values).
- **Component** `wizard-checks`:
  ```html
  <section class="flex flex-col gap-4">
    <h2>{{ facade.m().wizard.checksTitle }}</h2>
    <p>{{ facade.m().wizard.checksLine }}</p>
    @if (facade.inferredLine()) { <p class="text-sm">{{ facade.inferredLine() }}</p> }
    @if (facade.suggestions.isLoading()) { <ui-loading compact [title]="facade.m().wizard.suggesting" /> }
    <ul class="flex flex-col gap-2">
      @for (row of facade.rows(); track row.name) {
        <li class="flex items-start gap-3">
          <input uiCheckbox [checked]="row.on" [disabled]="!row.available" [attr.aria-label]="row.plain" (change)="facade.toggle(row.name)" />
          <div><p>{{ row.plain }}</p><p class="text-sm text-muted-foreground">{{ row.why }}</p></div>
          @if (!row.available) { <span uiBadge>{{ facade.m().graders.comingSoon }}</span> }
        </li>
      }
    </ul>
    @switch (facade.special()) {
      @case ('extraction') { <p class="text-sm">{{ facade.m().wizard.extractionNote }}</p> }
      @case ('chart') { <ak-wizard-golden /> }
      @case ('contract') { <ak-wizard-checklist /> }
    }
    @if (facade.mdeLine()) { <p class="text-sm">{{ facade.mdeLine() }}</p> }
    @if (facade.expert()) { <mca-aiw-text-view [text]="facade.yaml()" /> }
  </section>
  ```
  (For extraction, the coordinate step already ran in step 1's import; step 2 says so with `wizard.extractionNote`.)
- **Flow 2 — `EV/golden.facade.ts`** (I-4 golden capture: "approve a reference chart"):
  ```ts
  @Injectable()
  export class GoldenFacade {
    private readonly state = inject(WizardState);
    private readonly api = inject(EvalsApiClient);
    private readonly runsApi = inject(EvalRunsApiClient);
    private readonly evals = inject(EvalsFacade);
    readonly m = injectEvalsMessages();
    readonly colors = computed(() => chartColors(inject(ConfigFacade).theme()));
    /** Cases of the dataset without a chart expectation yet, first 10. */
    readonly pending: Resource<readonly EvalCaseInfo[] | undefined>;
    readonly index = signal(0);                      // the case on screen
    readonly current: Signal<EvalCaseInfo | null>;
    /** The one-trial capture run: a `calibrate` run (k = 1) on the pending cases; its trials hold the agent's charts. */
    readonly captureRunId = signal<string | null>(null);
    readonly trial: Resource<EvalTrialInfo | null | undefined>;   // trialsPage$(captureRunId, { caseId: current.caseId }, { limit: 1 })
    /** The figures read from the agent's chart (`series_values` of the option): editable rows series × category. */
    readonly figures = signal<readonly FigureRow[]>([]);  // FigureRow { series: string; category: string; value: string }
    readonly chartType = signal('bar');
    readonly option: Signal<string>;                 // goldenOption(figures, chartType, colors) — §8.8, redrawn as the reader edits
    readonly approved = signal<readonly string[]>([]);  // case ids approved
    readonly running: Signal<boolean>;               // captureRunId set and evals.progressOf(id) not settled
    capture(): void;      // runsApi.startRun$({ datasetId, agentId, scope: 'quick', trials: 1, calibrate: true }) → captureRunId; settles through evals.settled$
    edit(row: number, value: string): void;
    approve(): void;      // api.updateCase$(datasetId, caseId, { expectations: [...others, chartExpectationOf(figures, chartType)], status: 'active' }) → approved += caseId, index + 1
    skip(): void;         // index + 1
  }
  ```
  `EV/model/golden.ts`: `figuresOf(option: string): FigureRow[]` (parses the ECharts option JSON: for each series
  `s` with category `xAxis.data` (or `yAxis.data` for horizontal bars), one row per data point; numeric values as
  strings); `chartExpectationOf(rows, chartType): EvalChartExpectation` (`{ kind: 'chart', chartType, series: [{ name, data: { [category]: Number(value) } }], xOrder: categories in first-seen order, requireProvenance: true }`);
  `goldenOption(rows, chartType, colors): string` (§8.8).
  Component `wizard-golden`: title `golden.title`, line `golden.line`; button `golden.capture` (disabled while
  running; meter while running); for the current case: `previewOf(utterance)`, `<mca-aiw-echart-view pageFont untitled quiet [height]="240" [option]="facade.option()" />`
  beside a small table of `figures()` (one `<input uiInput>` per value with `(change)="facade.edit(i, $any($event.target).value)"`
  — a design-system input, not a bound field), `ui-select` of chart types (`bar`, `line`, `pie`, `scatter`), buttons
  `golden.approve` and `golden.skip`, progress `golden.progress(approved, total)`.
- **Flow 3 — `EV/checklist.facade.ts`** (I-7 checklist builder, world state, expected intents):
  ```ts
  @Injectable()
  export class ChecklistFacade {
    private readonly state = inject(WizardState);
    private readonly api = inject(EvalsApiClient);
    readonly m = injectEvalsMessages();
    readonly fixtures: Resource<readonly EvalFixtureInfo[] | undefined>;   // world_state fixtures of the dataset
    readonly clauses = signal<readonly ClauseRow[]>([]);       // { name: string; rubric: string }
    readonly fields = signal<readonly FieldRow[]>([]);         // { name: string; fixturePath: string } — the value comes from each case's world-state fixture
    readonly forbidden = signal<readonly string[]>([]);
    readonly intents = signal<readonly IntentRow[]>([]);       // { tool: string; argPath: string; fixturePath: string } — "create_contract with amount = ERP amount"
    readonly houseStyle = signal('');
    readonly orderMatters = signal(true);
    readonly preset: Signal<boolean>;                          // the cases already hold a contract expectation (mock: Contract Drafter) → the builder starts from the first case's
    readonly saving = signal(false);
    readonly error = signal('');
    addClause(): void; removeClause(i: number): void; moveClause(i: number, by: -1 | 1): void; setClause(i: number, patch: Partial<ClauseRow>): void;
    addField(): void; removeField(i: number): void; setField(i: number, patch: Partial<FieldRow>): void;
    addIntent(): void; removeIntent(i: number): void; setIntent(i: number, patch: Partial<IntentRow>): void;
    addForbidden(text: string): void; removeForbidden(i: number): void;
    pickWorldState(files: readonly File[]): void;              // api.addFixture$(id, file, 'world_state', file.name) → fixtures.reload()
    apply(): void;   // for every active case: its world_state fixture id = the case's fixtureIds[0]; build contractExpectationOf(rows, fixtureName) and api.bulk? — no bulk route edits expectations: call api.updateCase$ per case sequentially (concatMap), then state.checksReady.set(true)
  }
  ```
  `EV/model/checklist.ts`: `contractExpectationOf(c: ChecklistRows, fixtureName: string): EvalContractExpectation` →
  `{ kind: 'contract', requiredClauses: clauses, clauseOrderMatters: orderMatters, fieldValues: fields.map(f => ({ name: f.name, fixture: fixtureName, fixturePath: f.fixturePath })), forbiddenContent: forbidden, expectedIntents: intents.map(i => ({ tool: i.tool, args: [{ path: i.argPath, matcher: 'exact', value: '{{fixture:' + i.fixturePath + '}}' }] })), houseStyle }`
  — the `{{fixture:<path>}}` value is a placeholder the intent grader resolves against the case's world-state fixture
  (03 does not define this placeholder; until the backend confirms it, `apply()` writes `value` resolved client-side:
  the facade reads the case's world-state JSON with `api.fixtureBlob$` and writes the literal value at `fixturePath`
  using `EV/model/json-path.ts` `valueAt(json, 'loan.amount')` (dot path, `[n]` indexes)). Use the client-side
  resolution; do not write placeholders.
  Component `wizard-checklist` sections, in order: **World state** (`checklist.worldTitle`, list of world-state files
  with badge `files.captured` when captured, `ui-file-pick` accept `.json`), **Clauses** (`checklist.clausesTitle`,
  rows: name `uiInput`, rubric `uiInput`, up/down/remove icon buttons `lucideArrowUp`/`lucideArrowDown`/`lucideTrash2`
  with `aria-label` words, an "Add a clause" button, a `ui-segmented` `checklist.order` yes/no), **Facts that must match
  the ERP** (`checklist.fieldsTitle`, rows name + path), **Forbidden content**, **Actions it should attempt**
  (`checklist.intentsTitle`, rows tool + argument path + ERP path, the line `checklist.intentsLine`), **House style**
  (`<textarea uiInput>`), then the primary button `checklist.apply` `[busy]="facade.saving()"`.
- **Tests:** `EV/wizard-checks.facade.spec.ts`: `it('turns on the suggested checks')`, `it('cannot turn on a check not yet available')`,
  `it('saves the chosen checks on next')`, `it('shows YAML only in expert view')`.
  `EV/model/golden.spec.ts`: `figuresOf` of a two-series bar option → 8 rows; `chartExpectationOf` keeps category order.
  `EV/checklist.facade.spec.ts`: `it('reorders clauses')`, `it('writes one contract expectation per case with the ERP values')`.
  `EV/model/json-path.spec.ts`: `valueAt({ loan: { amount: 5000000 } }, 'loan.amount') === 5000000`; `'covenants[1].name'`.
- **Acceptance:** `make front-copilot-check`.

### FE-028 — Wizard step 3: calibrate the automatic grader

- **Phase:** P2. **Depends on:** FE-027.
- **`EV/wizard-calibrate.facade.ts`**:
  ```ts
  @Injectable()
  export class WizardCalibrateFacade {
    private readonly state = inject(WizardState);
    private readonly runsApi = inject(EvalRunsApiClient);
    private readonly evals = inject(EvalsFacade);
    readonly m = injectEvalsMessages();
    readonly needed: Signal<boolean>;                     // state.graders() has a judge-kind grader (catalog kind 'judge'); else the step shows wizard.noJudge and is skippable
    readonly runId = signal<string | null>(null);         // the calibrate run (D-151: 10 cases, k = 1)
    readonly samples: Resource<readonly EvalTrialInfo[] | undefined>;   // trialsPage$(runId, {}, { limit: 10 }) once settled
    readonly index = signal(0);
    readonly current: Signal<EvalTrialInfo | null>;
    readonly shown: Signal<CaseShown | null>;             // the trial's first artifact or its response text
    readonly ratings = signal<Readonly<Record<string, EvalRating>>>({});
    readonly rated: Signal<number>;
    /** After 10 ratings: how often the judge agreed with the reader, as words. */
    readonly agreement: Signal<string>;                    // wizard.agreement(n of 10) where agree = judge score passed === (rating === 'up')
    readonly live: Signal<EvalProgressEvent | null>;
    start(): void;    // runsApi.startRun$({ datasetId, agentId, calibrate: true, graders: state.graders() }) → runId
    rate(rating: EvalRating): void;   // runsApi.rate$(runId, trialId, { rating, judgeRef: judge spec's judgeRef ?? null }) → ratings, index + 1
  }
  ```
- **Component** `wizard-calibrate`: title `wizard.calibrateTitle`, line `wizard.calibrateLine`; not needed →
  `ui-empty compact art="compass"` `wizard.noJudge`; not started → button `wizard.calibrateStart`; running → meter;
  sample → `<ak-case-output [shown]="facade.shown()" />`, the case input above it, two buttons with
  `lucideThumbsUp`/`lucideThumbsDown` (`aria-label` `review.good`/`review.bad`), `ui-meter [value]="facade.rated()" [max]="10" [label]="facade.m().wizard.rated(facade.rated())"`;
  after 10 → `p role="status"` `facade.agreement()`.
- **Tests:** `it('starts a calibration run of ten')` (body has `calibrate: true`), `it('rates and moves on')`, `it('says agreement after ten')`.

### FE-029 — Wizard steps 4–5: robustness and run

- **Phase:** P2 (variants are sent only when the catalog's `available` flags say P3 is built; until then the chips
  are shown disabled with `graders.comingSoon`). **Depends on:** FE-028.
- **`EV/wizard-run.facade.ts`**:
  ```ts
  @Injectable()
  export class WizardRunFacade {
    private readonly state = inject(WizardState);
    private readonly runsApi = inject(EvalRunsApiClient);
    private readonly evals = inject(EvalsFacade);
    private readonly address = inject(PageAddress);
    readonly m = injectEvalsMessages();
    readonly locale = inject(READER_LOCALE);
    readonly variantChoices: Signal<readonly { id: EvalVariantKind; label: string; on: boolean }[]>;   // typo, paraphrase, language, long_context, distractor
    readonly variantsAvailable = signal(false);      // P2: false (set true in P3, FE-053)
    readonly scopes: Signal<readonly Segment[]>;      // quick (wizard.quick), full (wizard.full)
    readonly trialChoices: Signal<readonly SelectOption[]>;  // 1, 3, 5
    readonly body: Signal<EvalRunBody>;               // { datasetId, agentId, scope, trials, graders: state.graders(), variants }
    readonly estimate: Signal<EvalCostEstimate | null>;   // asked with askWhenSettled(body, b => runsApi.estimate$(b)) — 250 ms after the last change
    readonly estimateLine: Signal<string>;            // wizard.estimate(cases, minutes, money, k) + (mdePoints ? ' ' + wizard.mde(points) : '')
    readonly overBudget: Signal<boolean>;             // estimate?.withinBudget === false
    readonly starting = signal(false);
    readonly error = signal('');
    toggleVariant(kind: EvalVariantKind): void;
    setScope(scope: string): void;   // also sets trials: quick → 1, full → 3 (D-144)
    setTrials(value: string): void;
    start(): void;   // runsApi.startRun$(body) → evals.keepRun(run) → address.open(EVAL_RUN_PATH, run.runId); 409/422 → error = body.detail
  }
  ```
- **Components:** `wizard-variants`: title `wizard.variantsTitle`, line `wizard.variantsLine`, five chips
  (`uiChip`, `aria-pressed`, disabled when `!variantsAvailable()`). `wizard-run`: `ui-segmented` scope,
  `ui-select` `wizard.trialsLabel`, the estimate line (`p role="status"`), `overBudget` → `<p uiHelp [error]="true">`
  `wizard.overBudget`, error line, primary button `wizard.start` `[busy]="facade.starting()"`.
- **Tests:** `EV/wizard-run.facade.spec.ts`: `it('asks a new estimate when k changes')` (fake timers, two
  `estimate$` calls), `it('defaults full to three tries')`, `it('opens the run page on start')`,
  `it('says the server's refusal')` (409 `evals.too_many_runs` detail shown).
- **Acceptance:** `make front-copilot-check`; with the mock, from `/agents/demo-stats-charts` the reader reaches a
  running quick check in five screens with defaults everywhere.

### FE-030 — Run page frame, live progress, verdict, metric cards

- **Phase:** P2. **Depends on:** FE-012…FE-019.
- **`EV/run-page.facade.ts`**:
  ```ts
  export type RunSection = 'overview' | 'cases' | 'log';
  @Injectable()
  export class RunPageFacade {
    private readonly evals = inject(EvalsFacade);
    private readonly runsApi = inject(EvalRunsApiClient);
    private readonly address = inject(PageAddress);
    private readonly ask = inject(AskFirst);
    private readonly wand = inject(WandDesk);
    private readonly desk = inject(EvalsDesk);
    readonly m = injectEvalsMessages();
    readonly expert = inject(ExpertView).expert;
    readonly locale = inject(READER_LOCALE);
    readonly runId = computed(() => (this.address.page() === EVAL_RUN_PATH ? this.address.item() ?? '' : ''));
    readonly run: Signal<EvalRunInfo | null>;                      // evals.run(runId())
    readonly thing: OneThing;                                      // oneThing({ id: runId, held: run, read: (id) => evals.readRun$(id), always: true })
    readonly dataset: Signal<EvalDatasetInfo | null>;              // evals.dataset(run.datasetId) (loads it with readDataset$ when absent)
    readonly agentName: Signal<string>;                            // AgentsFacade.one(run.agentId)?.name ?? run.agentId
    readonly baseline: Signal<string | null>;                      // askSignal('baseline')
    readonly section = signal<RunSection>('overview');
    readonly sections: Signal<readonly Segment[]>;                 // overview, cases (count total), log
    readonly running: Signal<boolean>;                             // status in queued|preparing|running|finalizing|cancelling
    readonly live: Signal<EvalProgressEvent | null>;               // evals.progressOf(runId)
    readonly done: Signal<number>; readonly total: Signal<number>; // from live, else run
    readonly eta: Signal<number | null>;                           // etaSeconds(live, trialSeconds()) — trialSeconds is a private signal fed by distinct live().last.seconds (effect in the constructor)
    readonly progressLine: Signal<string>;                         // run.checking(done, total) + (eta ? ' ' + run.etaLeft(seconds words) : '') ; queued → run.status.queued …
    readonly spendLine: Signal<string>;                            // run.spend(money spent, money budget)
    readonly budgetNear: Signal<boolean>;                          // live?.type === 'budget_warning' or spent ≥ 0.8 budget
    readonly verdict: Signal<VerdictWords | null>;                 // runVerdict(run, dataset, m) when summary is set
    readonly pairedWords: Signal<VerdictWords | null>;             // pairedVerdict(summary.compare.primary, summary.compare, m) when summary.compare is set
    readonly cards: Signal<readonly MetricCard[]>;                 // metricCards(summary, expert, m, locale) — EV/model/metric-cards.ts
    readonly headLine: Signal<string>;                             // run.head(scope word, trials, version, dataset version) ; expert adds run.headExpert(shortPrint(fingerprint), seed? 0, designEffect, effectiveN, mde)
    readonly warnings: Signal<readonly string[]>;                  // template_drift → run.templateDrift(version); partial → run.partialLine; budget_exceeded → run.budgetCut; agentErrors > 0 → run.agentErrors(n, kinds words); graderErrors > 0 → run.graderErrors(n)
    readonly canFix: Signal<boolean>;                              // settled and summary.nTrials > passed (≥ 1 failed trial)
    readonly cancelling = signal(false);
    constructor();     // effects: on evals.settled$ for this run → thing re-read (readRun$); trialSeconds accumulation
    go(section: string): void;
    async cancel(): Promise<void>;     // AskFirst { title: m.run.cancelAsk, text: m.run.cancelText, action: m.run.cancel } → runsApi.cancelRun$ → evals.keepRun
    compareWith(baselineRunId: string): void;   // openAsking(EVAL_RUN_PATH, runId, { baseline: baselineRunId, case: null })
    closeCompare(): void;                       // openAsking(… { baseline: null, view: null, change: null, hib: null })
    rerun(): void;                              // runsApi.startRun$({ datasetId, agentId, agentVersion: run.agentVersion, scope, trials, tags }) → open the new run
    fixThis(): void;                            // wand.diagnose(runId())  — P2 (D-004)
    openDataset(): void; back(): void;          // back → EVALS_PATH
    exportBundle(): void;                       // runsApi.exportBundle$ → saveBlob(blob, `${runId}.jsonl`) (`saveBlob` of `TK/src/core/save-blob.ts`; this task adds `export { saveBlob } from './src/core/save-blob';` to `TK/public-api.ts`)
    exportSummary(): void;                      // saveBlob(new Blob([JSON.stringify(run.summary, null, 2)], { type: 'application/json' }), `${runId}-summary.json`)
  }
  ```
  `EV/model/metric-cards.ts`: `interface MetricCard { readonly key: string; readonly name: string; readonly plain: string; readonly big: string; readonly value: number; readonly low: number; readonly high: number; readonly threshold: number | null; readonly tone: 'good' | 'bad' | 'neutral'; readonly badge: { tone: BadgeTone; text: string } | null; readonly ciLabel: string; readonly expertLine: string; readonly muted: boolean }`;
  `metricCards(summary, expert, m, locale)`: the first card is the pass rate (`key 'pass_rate'`, name `run.passRate`),
  then one per `summary.metrics` in order; `tone`: `threshold === null` → neutral; else (higherIsBetter ? value ≥
  threshold : value ≤ threshold) → good, else bad; `badge`: status `incomplete` → `{warning, run.incomplete}`,
  `uncalibrated` → `{warning, run.uncalibrated}`, `use_with_care` → `{warning, run.useWithCare}`, metricType
  `zero_tolerance` → `{neutral, run.zeroTolerance}`; `muted` = status `incomplete`; `ciLabel` =
  `run.ciLabel(pct, low, high)`; `expertLine` = `''` in simple view, else
  `run.metricExpert(estimate.value, low, high, method, n, missingShare, kappa)`.
- **Components** (`EV/components/run/…`):
  - `run-page` (`ak-run-page`, `providers: [RunPageFacade, RunChartsFacade, RunCasesFacade, RunFieldsFacade, RunLogFacade, CaseDrawerFacade, ExtractionViewFacade, ChartViewFacade, ContractViewFacade, CompareSource (useFactory: runCompareSource), CompareFacade, CompareConfigFacade, CompareCaseFacade, RunIssuesFacade]`):
    ```html
    <!-- MOCK(eval-studio): demo banner. Remove when the evals backend is live — plan Part K, task K-2. -->
    <ak-eval-demo-banner />
    @switch (facade.thing.state()) {
      @case ('reading') { <ui-loading art="chart" [title]="facade.m().run.loading" /> }
      @case ('missing') { <ui-empty art="missing" [title]="facade.m().run.missing" [action]="facade.m().common.back" (acted)="facade.back()" /> }
      @case ('unread') { <ui-empty art="trouble" [title]="facade.m().run.unread" [action]="facade.m().common.tryAgain" (acted)="facade.thing.retry()" /> }
      @default {
        @if (facade.run(); as run) {
          <ui-item-head [list]="facade.dataset()?.name ?? facade.m().hub.title" listIcon="lucideDatabase" [what]="facade.m().run.what" [name]="facade.agentName() + ' · v' + run.agentVersion" (backed)="facade.back()">
            <button type="button" uiMenuItem (click)="facade.rerun()"><ng-icon name="lucideRotateCcw" aria-hidden="true" /><span>{{ facade.m().run.rerun }}</span></button>
            <button type="button" uiMenuItem (click)="facade.openDataset()"><ng-icon name="lucideDatabase" aria-hidden="true" /><span>{{ facade.m().run.openDataset }}</span></button>
            @if (facade.expert()) {
              <button type="button" uiMenuItem (click)="facade.exportBundle()"><ng-icon name="lucideDownload" aria-hidden="true" /><span>{{ facade.m().run.exportJsonl }}</span></button>
              <button type="button" uiMenuItem (click)="facade.exportSummary()"><ng-icon name="lucideDownload" aria-hidden="true" /><span>{{ facade.m().run.exportJson }}</span></button>
            }
          </ui-item-head>
          <p class="text-sm text-muted-foreground">{{ facade.headLine() }}</p>
          <ak-expert-toggle />
          @if (facade.running()) { <ak-run-progress /> }
          @if (facade.baseline()) { <ak-compare /> } @else {
            <ui-segmented [label]="facade.m().run.sections" [segments]="facade.sections()" [value]="facade.section()" (valueChange)="facade.go($event)" />
            @switch (facade.section()) {
              @case ('overview') { <ak-run-verdict /><ak-run-metrics /><ak-run-fields /><ak-run-breakdown /><ak-run-confusion /><ak-run-cost /><ak-run-issues /> }
              @case ('cases') { <ak-run-cases /> }
              @case ('log') { <ak-run-log /> }
            }
          }
          <ak-case-drawer />
        }
      }
    }
    ```
  - `run-progress` (`ak-run-progress`): `<ui-meter [value]="facade.done()" [max]="facade.total()" [label]="facade.progressLine()" />`,
    `<ak-live-status [label]="facade.progressLine()" [since]="startedAtMs" />` (use `run.startedAt` parsed, null when
    absent — expose `facade.since` as a `Signal<number | null>` in the facade), `<p>{{ facade.spendLine() }}</p>`
    with `[class.text-destructive]="facade.budgetNear()"`, and a danger ghost button `run.cancel`
    `[busy]="facade.cancelling()"` hidden when status is `cancelling`.
  - `run-verdict` (`ak-run-verdict`):
    ```html
    @if (facade.verdict(); as v) {
      <section class="flex flex-col gap-2" aria-live="polite">
        <ui-verdict-badge [tone]="v.tone" [label]="v.label" />
        <p>{{ v.line }}</p>
        @if (facade.pairedWords(); as p) { <ui-verdict-badge [tone]="p.tone" [label]="p.label" /><p>{{ p.line }}</p> }
        @for (w of facade.warnings(); track $index) { <p class="text-sm">{{ w }}</p> }
        <div class="flex gap-2">
          <button type="button" uiButton="secondary" size="sm" (click)="facade.go('cases')">{{ v.next }}</button>
          @if (facade.canFix()) { <button type="button" uiButton="ghost" size="sm" data-action="fix-this" (click)="facade.fixThis()"><ng-icon name="lucideWand" aria-hidden="true" />{{ facade.m().wand.fixThis }}</button> }
        </div>
      </section>
    } @else if (facade.run()?.status === 'failed') {
      <ui-empty art="trouble" [title]="facade.m().run.failedTitle" [line]="facade.m().run.failedLine(facade.run()!.error ?? '')" />
    }
    ```
  - `run-metrics` (`ak-run-metrics`): heading `run.metrics`; `<ul class="grid grid-cols-1 gap-3 md:grid-cols-3">`
    with one `li uiCard` (`UI/surfaces.directive.ts`) per `facade.cards()`:
    name, `@if (card.badge) { <span [uiBadge]="card.badge.tone">{{ card.badge.text }}</span> }`, `<p class="text-3xl">{{ card.big }}</p>`,
    `<ui-ci-bar [value]="card.value" [low]="card.low" [high]="card.high" [threshold]="card.threshold" [tone]="card.tone" [label]="card.ciLabel" />`,
    `<p class="text-sm">{{ card.plain }}</p>`, `@if (card.expertLine) { <p class="text-xs font-mono">{{ card.expertLine }}</p> }`,
    `[class.opacity-60]="card.muted"`.
- **Tests:** `EV/run-page.facade.spec.ts`: `it('reads the run of the address')`, `it('follows progress without a read')`,
  `it('reads the run again when it settles')`, `it('asks before cancelling')`, `it('opens compare through the address')`,
  `it('words a partial budget-cut run')`, `it('shows the fingerprint only in expert view')`.
  `EV/model/metric-cards.spec.ts`: tone by threshold and direction; `incomplete` muted; `uncalibrated` badge.
- **Acceptance:** `make front-copilot-check`.

### FE-031 — Run charts: breakdown, confusion, cost and latency

- **Phase:** P2. **Depends on:** FE-030.
- **`EV/run-charts.facade.ts`**:
  ```ts
  @Injectable()
  export class RunChartsFacade {
    private readonly page = inject(RunPageFacade);
    private readonly address = inject(PageAddress);
    readonly m = this.page.m;
    readonly colors = computed(() => chartColors(inject(ConfigFacade).theme()));
    readonly by = signal<'tag' | 'grader'>('tag');
    readonly bySegments: Signal<readonly Segment[]>;            // tag (run.byTopic), grader (run.byCheck)
    readonly breakdown: Signal<string>;                         // breakdownOption(by() === 'tag' ? summary.byTag : summary.byGrader, colors, m) — §8.1
    readonly breakdownChips: Signal<readonly { key: string; label: string }[]>;   // one chip per group: opens the cases tab filtered (tag=key or grader=key)
    readonly confusion = signal<string | null>(null);           // the grader of the shown matrix (first of summary.confusion)
    readonly matrices: Signal<readonly SelectOption[]>;
    readonly confusionOption: Signal<string>;                    // confusionOption(matrix, colors, m) — §8.2
    readonly perClassRows: Signal<readonly DataRow[]>;          // label, precision, recall, f1, support
    readonly costOption: Signal<string>;                         // latencyOption(summary.cost, colors, m) — §8.3
    readonly costFacts: Signal<{ p50: string; p95: string; perCase: string; total: string }>;
    filterBy(key: string): void;   // openAsking(EVAL_RUN_PATH, runId, by === 'tag' ? { tag: key, grader: null } : { grader: key, tag: null }); page.go('cases')
  }
  ```
- **Components:** `run-breakdown` (heading `run.breakdown`, `ui-segmented`, chart `<mca-aiw-echart-view pageFont untitled quiet [height]="240" [option]="facade.breakdown()" />`
  or `ui-empty compact` `run.noBreakdown` when `''`, chips `uiChip`); `run-confusion` (only `@if (facade.matrices().length)`;
  `ui-select` of matrices when more than one; heatmap; `ui-data-table` per class); `run-cost` (two figures `run.p50`,
  `run.p95`, `run.perCase`, `run.total`, histogram).
- **Tests:** `EV/run-charts.facade.spec.ts`: `it('draws the breakdown by topic then by check')`, `it('filters the cases by a chip')`,
  `it('shows no confusion for a run without label checks')`.

### FE-032 — Run cases table

- **Phase:** P2. **Depends on:** FE-030, FE-018 (`case-rows.ts`, `case-filters.ts`).
- **`EV/run-cases.facade.ts`**:
  ```ts
  @Injectable()
  export class RunCasesFacade {
    private readonly page = inject(RunPageFacade);
    private readonly evals = inject(EvalsFacade);
    private readonly address = inject(PageAddress);
    readonly m = this.page.m;
    readonly expert = this.page.expert;
    readonly tag = this.address.askSignal('tag');
    readonly grader = this.address.askSignal('grader');
    readonly passed = this.address.askSignal('passed');
    readonly cluster = signal<string | null>(null);
    readonly list: PagedList<EvalTrialInfo, EvalTrialsAsk> = this.evals.trialsList(this.page.runId);
    readonly ask: Signal<EvalTrialsAsk>;            // trialsAskOf({ tag, grader, passed }, cluster) — asked with askWhenSettled; re-asked when the run settles
    readonly pageIndex = signal(1);
    readonly rows: Signal<readonly DataRow[]>;      // caseRows(items of the page, expert, m, locale)
    readonly columns: Signal<readonly DataColumn[]>;
    readonly pageCount: Signal<number>;
    readonly filterChips: Signal<readonly { key: 'tag' | 'grader' | 'passed' | 'cluster'; label: string }[]>;   // the active filters, each removable
    readonly outcomes: Signal<readonly Segment[]>;  // all, passed (true), failed (false)
    readonly state: Signal<ListState>;
    setOutcome(value: string): void;                // openAsking … { passed: value === 'all' ? null : value }
    clearFilter(key: 'tag' | 'grader' | 'passed' | 'cluster'): void;
    filterCluster(clusterId: string | null): void;  // used by run-issues (P3)
    open(trialId: string): void;                    // the trial's caseId → openAsking(EVAL_RUN_PATH, runId, { case: caseId })
    go(page: number): void;
    retry(): void; clear(): void;
  }
  ```
- **Component** `run-cases`: `ui-segmented` outcomes, removable filter chips (`uiChip` with `lucideX`), `ui-list-states`
  around `ui-data-table` (`(opened)="facade.open($event)"`) and `ui-pager`. Expert view: two buttons
  `run.downloadCsv` (rows of the current page as CSV via `EV/model/csv.ts` `toCsv(columns, rows)`; `saveBlob`
  through the facade method `downloadCsv()`).
- **Tests:** `EV/run-cases.facade.spec.ts`: `it('asks failed trials from the address')` (`passed=false` → ask `{ passed: false }`),
  `it('opens a case through the address')`, `it('drops a filter chip')`, `it('pages by 50')`.

### FE-033 — Case drawer: input, checks, trace, intents, rating

- **Phase:** P2. **Depends on:** FE-032, FE-016.
- **`EV/case-drawer.facade.ts`**:
  ```ts
  @Injectable()
  export class CaseDrawerFacade {
    private readonly page = inject(RunPageFacade);
    private readonly runsApi = inject(EvalRunsApiClient);
    private readonly evalsApi = inject(EvalsApiClient);
    private readonly address = inject(PageAddress);
    readonly m = this.page.m;
    readonly expert = this.page.expert;
    readonly caseId = this.address.askSignal('case');
    readonly open = computed(() => this.caseId() !== null && this.page.baseline() === null);
    /** Every trial of the case (k of them), read with trialsPage$({ caseId }, { limit: 20 }). */
    readonly trials: Resource<readonly EvalTrialInfo[] | undefined>;
    readonly tryIndex = signal(0);
    readonly tries: Signal<readonly Segment[]>;                 // drawer.try(n) per trial; shown only when k > 1
    readonly trial: Signal<EvalTrialInfo | null>;
    readonly theCase: Resource<EvalCaseInfo | undefined>;       // evalsApi.versionCasesPage$(datasetId, datasetVersion, {}, …) is not filterable by id: read `casesPage$(datasetId, { q: caseId }, { limit: 5 })` and take the exact id
    readonly expectation: Signal<EvalExpectation | null>;       // the expectation of the dataset's outputType, else the first
    readonly kind: Signal<'extraction' | 'chart' | 'contract' | 'generic'>;
    readonly actual: Signal<CaseShown | null>;                  // trial's first artifact (kind chart/diagram/markdown/sheet/image/document) else { kind: 'answer', text: trial.response }
    readonly expected: Signal<CaseShown | null>;                // text kinds: { kind: 'markdown', text: reference/label/value words }; chart: { kind: 'chart', text: expectedChartOption(exp, colors) }; else null
    readonly checks: Signal<readonly CheckLine[]>;              // checkLines(trial.scores, expert, m) — EV/model/check-lines.ts
    readonly turns: Resource<EvalTrialTurns | undefined>;       // runsApi.trialTurns$(runId, trialId) — D-229
    readonly work: Signal<readonly TurnWork[]>;                 // messagesOfTurns(turns.turns).filter(role assistant).map(message => ({ message, streaming: false, since: null, agent: '', planChips: {} }))
    readonly turnsError: Signal<'expired' | 'sealed' | 'other' | null>;   // 410 → expired; 403 → sealed
    readonly intents: Signal<readonly IntentLine[]>;           // intentLines(trial.intents, m): tool, args as `key = value` list, effects word, step
    readonly blocked: Signal<readonly string[]>;               // flags sandbox_blocked / fixture_missing words
    readonly errorLine: Signal<{ line: string; action: string } | null>;   // agentErrorLine(trial.agentError.kind, m)
    readonly bundleJson: Resource<string | undefined>;         // expert only: prettyJson of runsApi.bundle$
    readonly rating = signal<EvalRating | null>(null);
    readonly form = form(signal({ comment: '', toAssertion: false }));
    readonly sent = signal(false);
    close(): void;                       // openAsking(EVAL_RUN_PATH, runId, { case: null })
    pickTry(value: string): void;
    rate(rating: EvalRating): void;      // rating.set
    send(): void;                        // runsApi.rate$(runId, trialId, { rating, comment, toAssertion }) → sent.set(true), trials.reload()
  }
  ```
  `EV/model/check-lines.ts`: `interface CheckLine { readonly name: string; readonly tone: 'good' | 'bad' | 'unsure'; readonly word: string; readonly reasons: readonly string[]; readonly rationale: string | null; readonly value: string; readonly error: string | null }`;
  skipped L3 (`value === null && passed === null` with a reason starting `skipped`) → tone unsure, word `checks.skipped`;
  `error` → `graderErrorLine(kind)`; `value` shown only in expert view (3 decimals); human ratings (`kind === 'human'`)
  are listed last with `checks.byPerson(ratedBy)`.
- **Components** (`EV/components/case/…`):
  - `case-drawer` (`ak-case-drawer`):
    ```html
    <ui-dialog [open]="facade.open()" size="xl" [title]="facade.m().drawer.title(facade.caseId() ?? '')" (closed)="facade.close()">
      @if (facade.trials.isLoading()) { <ui-loading compact /> } @else if (facade.trial(); as t) {
        @if (facade.tries().length > 1) { <ui-segmented [label]="facade.m().drawer.tries" [segments]="facade.tries()" [value]="'' + facade.tryIndex()" (valueChange)="facade.pickTry($event)" /> }
        @if (facade.errorLine(); as e) { <p role="alert">{{ e.line }} {{ e.action }}</p> }
        <ak-case-io />
        @switch (facade.kind()) {
          @case ('extraction') { <ak-case-extraction /> }
          @case ('chart') { <ak-case-chart /> }
          @case ('contract') { <ak-case-contract /> }
        }
        <ak-case-checks />
        <ak-case-intents />
        <ak-case-trace />
        <ak-case-assess />
      }
    </ui-dialog>
    ```
  - `case-io`: input (`input.utterance`, history count), then two columns `drawer.expected` / `drawer.actual` each
    `<ak-case-output [shown]="…" />` (generic kind only; the three flow views draw their own).
  - `case-checks`: `<ul>` of check lines: `ui-verdict-badge [tone]="line.tone" [label]="line.word"`, name, reasons
    (`<ul class="text-sm">`), the judge rationale in a `mca-aiw-markdown-view`, expert value.
  - `case-intents`: heading `drawer.intents`, line `drawer.intentsLine`; each intent: `drawer.wouldHaveCalled(tool)`,
    args list (`<dl>`), `uiBadge="accent"` effects word; blocked lines below. Hidden when both lists are empty.
  - `case-trace`: heading `drawer.trace`; `turnsError` → `ui-empty compact` (`drawer.expired(days)` with days =
    90, or `drawer.sealed`); else `@for (w of facade.work(); track $index) { <ak-turn-timeline [item]="w" /> }`;
    expert: `mca-aiw-text-view [text]="facade.bundleJson.value() ?? ''"`.
  - `case-assess`: thumbs buttons, `<textarea uiInput [formField]="facade.form.comment">`, a checkbox
    `drawer.makeCheck` (P3: disabled with `graders.comingSoon` until the review backend answers — render it enabled
    only when `FeatureFlags.enabled('evalReview')`, read in the facade as `canAssert`), button `drawer.send`;
    `sent()` → `p role="status"` `drawer.thanks`.
- **Tests:** `EV/case-drawer.facade.spec.ts`: `it('opens on the case of the address')`, `it('shows each try when k > 1')`,
  `it('turns the bundle's turns into timeline items')` (two turns → work items of the assistant messages),
  `it('says the trace expired on 410')`, `it('says sealed on 403')`, `it('sends a rating with its comment')`.
  `EV/model/check-lines.spec.ts`: skipped judge, grader error, human rating last.
- **Acceptance:** `make front-copilot-check`; with the mock, `/eval-run/run-sc-v2-full?case=sc-01` shows the trace
  with its tool calls (`ak-turn-timeline` ≥ 1).

### FE-034 — Flow-specific drawer views and the per-field table

- **Phase:** P2. **Depends on:** FE-033, FE-018 (`eval-box.ts`, `contract-marks.ts`), FE-019 (§8.7).
- **Extraction (I-2):** `EV/extraction-view.facade.ts`:
  ```ts
  @Injectable()
  export class ExtractionViewFacade {
    private readonly drawer = inject(CaseDrawerFacade);
    private readonly evalsApi = inject(EvalsApiClient);
    readonly m = this.drawer.m;
    readonly expectation: Signal<EvalExtractionExpectation | null>;
    readonly score: Signal<EvalScoreInfo | null>;               // the trial's `extraction` score
    readonly fixture: Resource<EvalFixtureInfo | null | undefined>;   // fixtures$ → name === expectation.document
    readonly objectUrl: Signal<string | null>;                  // fixtureBlob$ → object URL (revoked)
    readonly side = signal<'expected' | 'agent'>('expected');
    readonly sides: Signal<readonly Segment[]>;                 // fields.expectedBoxes, fields.agentBoxes
    readonly highlights: Signal<PdfHighlights | undefined>;     // boxHighlights(expected fields with boxes) or of details.fields[].agentBox; estimated → highlights.estimated = true
    readonly rows: Signal<readonly DataRow[]>;                  // extractionRows(details, m): field, expected, found, value word (fields.correct / fields.wrong / fields.missing / fields.hallucinated), place word (iouWord), ANLS (expert)
    readonly columns: Signal<readonly DataColumn[]>;
    readonly summaryLine: Signal<string>;                       // fields.summary(precision, recall, f1) from details
  }
  ```
  The `extraction` score's `details` shape read by the front (written by the backend grader, 05 I-1; the mock writes
  it, 07): `{ precision: number, recall: number, f1: number, located: number, fields: [{ name, expected: string|null, found: string|null, valueOk: boolean, anls: number|null, iou: number|null, page: number|null, agentBox: EvalBox|null, estimated: boolean, hallucinated: boolean }] }`.
  Component `case-extraction`: `ui-segmented` sides; `mca-aiw-pdf-view quiet [objectUrl] [highlights]`; the table;
  the summary line; `@if (estimated) { <p>{{ m.fields.estimatedNote }}</p> }`.
- **Run-level per-field table:** `EV/run-fields.facade.ts` (`RunFieldsFacade`): only when the dataset's
  `outputType === 'extraction'`; reads every trial of the run (`trialsPage$` with `limit 100` until `next` is null,
  at most 20 pages) and builds `fieldRows(trials, m)`: one row per field name: `fields.correctShare(pct)`,
  `fields.locatedShare(pct)`, hallucinated count. Component `run-fields`: heading `fields.title`, `ui-data-table`.
  Spec: `it('says how often each field is right and well placed')` with two trials.
- **Chart (I-4 provenance):** `EV/chart-view.facade.ts`:
  ```ts
  @Injectable()
  export class ChartViewFacade {
    private readonly drawer = inject(CaseDrawerFacade);
    readonly m = this.drawer.m;
    readonly colors = computed(() => chartColors(inject(ConfigFacade).theme()));
    readonly expectedOption: Signal<string>;     // expectedChartOption(exp, colors) — §8.7
    readonly actualOption: Signal<string>;       // the trial's chart artifact text
    readonly pointRows: Signal<readonly DataRow[]>;   // chart score details.points: series, category, expected, plotted, ok (badge), source word
    readonly provenance: Signal<readonly ProvenanceLine[]>;   // details.provenance: [{ series, category, value, source: 'citation'|'calculate'|'none', quote, file, page }]
    readonly validLine: Signal<string>;          // chart_valid score: chart.valid / chart.invalid(reasons)
  }
  ```
  Component `case-chart`: two charts side by side (`drawer.expected` / `drawer.actual`) at height 240; the points
  table with wrong points toned `worse`; "Where each value came from" list (`chart.provenanceTitle`): each line
  `chart.fromCitation(file, page, quote)`, `chart.fromCalculate`, or `chart.fromNowhere` (danger badge).
- **Contract (I-5, I-6):** `EV/contract-view.facade.ts`:
  ```ts
  @Injectable()
  export class ContractViewFacade {
    private readonly drawer = inject(CaseDrawerFacade);
    readonly m = this.drawer.m;
    readonly text: Signal<string>;               // the contract artifact text (markdown) or trial.response
    readonly marks: Signal<readonly ContractMark[]>;   // contractMarks(text, faithfulness.details)
    readonly marked: Signal<string>;             // markedMarkdown(text, marks)
    readonly counts: Signal<{ match: number; contradicts: number; unknown: number }>;
    readonly clauses: Signal<readonly { name: string; present: boolean; inOrder: boolean; judge: string | null }[]>;   // contract_template details.clauses + clause_judge per clause
    readonly consistency: Signal<readonly { check: string; ok: boolean; detail: string }[]>;   // contract_consistency details.checks
    readonly metamorphic: Signal<string | null>;  // the case's variantOf → contract.metamorphic(relation, transform)
  }
  ```
  Component `case-contract`: a legend of three chips (`uiBadge="success"` `contract.match(n)`, `danger`
  `contract.contradicts(n)`, `warning` `contract.unknown(n)`), the contract as `mca-aiw-markdown-view [markdown]="facade.marked()"`,
  a clause checklist `<ul>` with `lucideCheck`/`lucideX` icons and their words, consistency lines, the metamorphic
  line. Intents are drawn by `case-intents` (FE-033).
- **Tests:** `EV/extraction-view.facade.spec.ts`: `it('draws the expected boxes then the agent's')`, `it('words a hallucinated field')`.
  `EV/chart-view.facade.spec.ts`: `it('marks a value with no source')`. `EV/contract-view.facade.spec.ts`:
  `it('counts green, red and orange figures')`, `it('ticks clauses present in order')`.
- **Acceptance:** `make front-copilot-check`; with the mock: `run-inv-v1-full?case=INV-11` shows the PDF with the
  expected boxes and the invented `po_number`; `run-sc-v2-full?case=CH-12` shows the 2021 value "not found in any
  cited passage"; `run-ct-v4-full?case=C08` shows "EUR 5,000,000" as "Contradicts the ERP" (ERP: EUR 7,250,000) and
  the intent "Would have called erp.create_contract …".

### FE-035 — Run log tab

- **Phase:** P2. **Depends on:** FE-030.
- **`EV/run-log.facade.ts`**: `readonly events: Resource<readonly EvalRunEventInfo[] | undefined>` (`runsApi.runLog$`,
  reloaded on every progress event of the run whose `done` changed by ≥ 1 shard (`shardsDone` changed) and on
  settle); `readonly rows: Signal<readonly LogLine[]>` — `logLines(events, m, locale)` in `EV/model/log-lines.ts`:
  `{ at: when(at), level, icon: info → 'lucideInfo', warning → 'lucideTriangleAlert', error → 'lucideCircleAlert', text: logText(code, params, m) }`
  where `logText` uses the `log.<code>` message functions of §7.9 (the server's `message` field is ignored so the
  reader's language always wins; the fingerprint param is shortened with `shortPrint`).
- **Component** `run-log`: `ui-list-states` (rows skeleton; empty `log.none`; failed `log.unread`) around
  `<ol class="flex flex-col gap-1">@for (line of facade.rows(); track $index) { <li [attr.data-level]="line.level"><ng-icon [name]="line.icon" aria-hidden="true" /><time>{{ line.at }}</time> {{ line.text }}</li> }</ol>`.
- **Tests:** `EV/model/log-lines.spec.ts`: one `it` per code of 03 §8 asserting the EN sentence of §7.9 with sample
  params (e.g. `shard_retried {shard: 3, attempt: 2}` → "Batch 3 retried after a server restart (attempt 2)").

### FE-036 — Compare (inside the run page, `?baseline=`)

- **Phase:** P2. **Depends on:** FE-030…FE-035.
- **`EV/compare-source.ts`** — where Compare takes its two runs (Part D §3.9):
  ```ts
  @Injectable()
  export abstract class CompareSource {
    /** Run A (the baseline) and run B (the run on screen); '' while unknown. */
    abstract readonly a: Signal<string>;
    abstract readonly b: Signal<string>;
    /** The address the view, change, hib and case asks are written to; null = local signals (playground). */
    abstract readonly page: string | null;
  }
  export function runCompareSource(address: PageAddress): CompareSource;   // a = askSignal('baseline') ?? '', b = item, page = EVAL_RUN_PATH
  ```
- **`EV/compare.facade.ts`**:
  ```ts
  export type CompareView = 'compact' | 'full' | 'diff';
  export type ChangeFilter = 'better' | 'worse' | 'flaky' | 'all';
  @Injectable()
  export class CompareFacade {
    private readonly source = inject(CompareSource);
    private readonly runsApi = inject(EvalRunsApiClient);
    private readonly evals = inject(EvalsFacade);
    private readonly address = inject(PageAddress);
    private readonly wand = inject(WandDesk);
    readonly m = injectEvalsMessages();
    readonly expert = inject(ExpertView).expert;
    readonly locale = inject(READER_LOCALE);
    readonly colors = computed(() => chartColors(inject(ConfigFacade).theme()));
    readonly result: Resource<EvalCompareResponse | undefined>;    // runsApi.compare$(a, b) when both set; reloaded when evals.settled$ emits a or b
    readonly errorLine: Signal<string>;                            // the server's detail on 422
    readonly view: Signal<CompareView>;                            // askSignal('view') (or a local signal when source.page is null), default compact
    readonly change: Signal<ChangeFilter>;                         // askSignal('change'), default all
    readonly hib: Signal<boolean>;                                 // askSignal('hib') '1'/'0', else the primary metric's higherIsBetter
    readonly baselineChoices: Signal<readonly SelectOption[]>;     // settled runs of the same dataset (evals.runs() and a runs$({ datasetId }) read), tagged-baseline dataset version first, then newest; label `compare.choice(version, scope, when)`
    readonly verdict: Signal<VerdictWords | null>;                 // pairedVerdict(result.primary, result, m)
    readonly expertLine: Signal<string>;                           // expert.pairedStats(...) — '' in simple view
    readonly forest: Signal<string>;                               // forestOption(result.primary, result.metrics, colors, m) — §8.4
    readonly counts: Signal<{ better: number; worse: number; same: number; flaky: number }>;
    readonly rows: Signal<readonly DataRow[]>;                      // compareRows(result, change(), hib(), m, locale) — first 100 (pager over the rest: pageIndex)
    readonly columns: Signal<readonly DataColumn[]>;               // compact: example, A, B, change (+ one column per metric verdict badge in expert); full: + answer A / answer B (first 120 chars of each side's first trial response — read lazily by CompareCaseFacade; in the table: `compare.openToRead`); diff: example + change only, the diff is in the drawer
    readonly warnings: Signal<readonly string[]>;                  // compare.warning.<code> per warning; onlyA/onlyB → compare.notPaired(n)
    readonly metricLines: Signal<readonly { name: string; badge: VerdictWords; expert: string }[]>;   // per metric: pairedVerdict words; status not_comparable → badge unsure with compare.notComparable
    readonly canExplain: Signal<boolean>;                          // primary outcome regressed or inconclusive (03 §3.4 rule 4)
    readonly pageIndex = signal(1);
    setView(v: string): void; setChange(c: string): void; toggleHib(): void;   // write asks (or local signals)
    setBaseline(runId: string): void;    // address.openAsking(EVAL_RUN_PATH, b, { baseline: runId, case: null })
    openCase(caseId: string): void;      // openAsking … { case: caseId } (or local)
    explain(): void;                     // wand.explain(a, b)
    close(): void;                       // RunPageFacade.closeCompare — the facade injects RunPageFacade optionally (null in the playground)
  }
  ```
- **`EV/compare-config.facade.ts`** (`CompareConfigFacade`): `readonly diff: Signal<EvalConfigDiff | null>` (from
  `result.configDiff`); `readonly instructionOps: Signal<readonly DiffOp[]>` (`diffWords(instructionsA, instructionsB)`
  from `@mca/ai-toolkit/editors/text`); `readonly configLines: Signal<readonly JsonDiffLine[]>` (`changes` mapped to
  `{ path, kind, before: JSON.stringify(before), after: JSON.stringify(after) }`); `readonly words` = `{ added: m.diff.added, removed: m.diff.removed, changed: m.diff.changed }`;
  `readonly mode = signal<'inline' | 'split'>('inline')`.
- **`EV/compare-case.facade.ts`** (`CompareCaseFacade`): `caseId` (ask or local), `open`, `row: Signal<EvalCompareRow | null>`,
  `trialA`/`trialB: Resource<EvalTrialInfo | undefined>` (first trial id of each side), `shownA`/`shownB: Signal<CaseShown | null>`,
  `workA`/`workB: Signal<readonly TurnWork[]>` (from `trialTurns$`), `textOps: Signal<readonly DiffOp[]>`
  (`diffWords(responseA, responseB)`), `jsonLines: Signal<readonly JsonDiffLine[]>` (`jsonDiff(parse(responseA), parse(responseB))`
  when both parse as JSON, else `[]`), `close()`.
- **`EV/compare-metadata.facade.ts`**: `keys: Signal<readonly SelectOption[]>` (union of `rows[].metadata` keys),
  `key = signal('')`, `option: Signal<string>` (`byMetadataOption(rows, key, colors, m)` §8.6).
- **Components** (`EV/components/compare/…`):
  - `compare` (`ak-compare`):
    ```html
    <section class="flex flex-col gap-4">
      <div class="flex items-center gap-2">
        <ui-select [label]="facade.m().compare.baseline" [options]="facade.baselineChoices()" [value]="facade.result.value()?.runA ?? ''" (valueChange)="facade.setBaseline($event)" />
        <button type="button" uiButton="ghost" size="sm" (click)="facade.close()">{{ facade.m().compare.close }}</button>
      </div>
      @if (facade.result.isLoading()) { <ui-loading art="chart" /> }
      @else if (facade.errorLine()) { <ui-empty art="trouble" [title]="facade.errorLine()" /> }
      @else if (facade.result.value()) {
        <ak-compare-verdict /><ak-compare-counts /><ak-compare-table /><ak-compare-metadata /><ak-compare-config /><ak-compare-case />
      }
    </section>
    ```
  - `compare-verdict`: badge + line, warnings, `ui-empty`-free forest chart (`height 240`), expert line, per-metric
    list, and `@if (facade.canExplain()) { <button type="button" uiButton="secondary" size="sm" data-action="why-worse" (click)="facade.explain()"><ng-icon name="lucideWand" aria-hidden="true" />{{ facade.m().wand.whyWorse }}</button> }`.
  - `compare-counts`: four chips (`compare.better(n)`, `worse(n)`, `flaky(n)`, `all`) with `aria-pressed` =
    `facade.change() === x` and `(click)="facade.setChange(x)"`; a `ui-segmented` `compare.direction` with
    segments `compare.higherIsBetter` / `compare.lowerIsBetter`; a `ui-segmented` of views (`compare.views.compact|full|diff`).
  - `compare-table`: `ui-data-table` with `(opened)="facade.openCase($event)"` + pager.
  - `compare-case` (`ui-dialog size="xl"`): two columns `compare.before` / `compare.after` with `ak-case-output`,
    `ui-diff-view [ops]="facade.textOps()" mode="split" [before]="m.compare.before" [after]="m.compare.after"`,
    `ui-json-diff` when lines exist, then two columns of `ak-turn-timeline`.
  - `compare-metadata`: `ui-select` keys and the chart (`ui-empty compact` `compare.noMetadata` when `''`).
  - `compare-config`: heading `compare.configTitle(changes count)`; `ui-segmented` inline/split; `ui-diff-view` of
    the instructions; `ui-json-diff [lines] [words]`.
- **Tests:** `EV/compare.facade.spec.ts`: `it('reads the comparison of the two runs of the address')`,
  `it('filters worse rows from the address')`, `it('swaps better and worse when lower is better')`,
  `it('caps a quick check to not enough evidence')` (fixture with warning `quick_check`), `it('offers Why is it worse only for regressed or inconclusive')`,
  `it('writes the baseline to the address')`, `it('shows p-values only in expert view')`.
  `EV/compare-config.facade.spec.ts`: word diff of two instructions; config lines from changes.
- **Acceptance:** `make front-copilot-check`; with the mock, each of the five pairs of 09 §1.3 / 07 §F shows its
  verdict: `run-inv-v2-full?baseline=run-inv-v1-full` "Better", `run-ct-v4-full?baseline=run-ct-v3-full` "Worse",
  `run-sc-v2-full?baseline=run-sc-v1-full` "No meaningful change", `run-sc-v3-full?baseline=run-sc-v2-full` "Not
  worse (within tolerance)", `run-inv-v2-quick?baseline=run-inv-v1-full` "Not enough evidence yet".

### FE-037 — Playground (`/eval-playground/<agentId>`)

- **Phase:** P2. **Depends on:** FE-036.
- **`EV/playground.facade.ts`**:
  ```ts
  @Injectable()
  export class PlaygroundFacade {
    private readonly api = inject(EvalsApiClient);
    private readonly runsApi = inject(EvalRunsApiClient);
    private readonly evals = inject(EvalsFacade);
    private readonly agents = inject(AgentsFacade);
    private readonly config = inject(ConfigFacade);
    private readonly address = inject(PageAddress);
    private readonly ask = inject(AskFirst);
    readonly m = injectEvalsMessages();
    readonly agentId = computed(() => (this.address.page() === EVAL_PLAYGROUND_PATH ? this.address.item() ?? '' : ''));
    readonly agent: Signal<UserAgent | null>;
    readonly versions: Resource<AgentVersionsResponse | undefined>;   // api.agentVersions$(agentId)
    readonly model = signal<{ instructions: string; model: string; skills: readonly string[] }>({ instructions: '', model: '', skills: [] });  // starts from the draft when one exists, else the current version
    readonly form = form(this.model);
    readonly models: Signal<readonly SelectOption[]>;   // config.availableModels() through modelName (@copilot/util); first option '' = the template's own (play.templateModel)
    readonly datasets: Signal<readonly SelectOption[]>; // evals.datasets() of this agent
    readonly datasetId = signal('');                    // default: the dataset of the agent's newest normal run
    readonly baselineRunId: Signal<string>;             // newest succeeded normal run of the agent on datasetId (its current version)
    readonly runId = signal('');                        // the playground run (purpose playground, D-230)
    readonly running: Signal<boolean>;
    readonly live: Signal<EvalProgressEvent | null>;
    readonly dirty: Signal<boolean>;                    // model differs from the version it started from
    readonly saving = signal(false);
    readonly error = signal('');
    check(): void;     // api.saveDraft$(agentId, { instructions, model, skills }) → runsApi.startRun$({ datasetId, agentId, agentVersion: 0, scope: 'quick', baselineRunId }) → runId (D-230)
    save(): void;      // AskFirst { title: m.play.saveTitle, text: m.play.saveText, action: m.play.save, danger: false } → api.publishDraft$(agentId) → agents.read$ (currentVersion) → runId.set(''); toast.success(m.play.saved(version))
    discard(): void;   // AskFirst → api.discardDraft$ → model reset to current version
  }
  ```
  `PlaygroundPage.providers`: `PlaygroundFacade`, `{ provide: CompareSource, useFactory: () => playgroundCompareSource(inject(PlaygroundFacade)) }`
  (`a = baselineRunId`, `b = runId`, `page = null`), `CompareFacade`, `CompareConfigFacade`, `CompareCaseFacade`,
  `CompareMetadataFacade`. Nothing is saved unless "Save as new version" is pressed (the draft exists on the server
  from the first check; "Discard" deletes it).
- **Component** `playground-page`: banner lines; `ui-item-head` (list = agent name); two columns: left = form
  (`<textarea uiInput [formField]="facade.form.instructions">` with label `play.instructions`, `ui-select` model,
  `ui-select` dataset, buttons `play.check` (primary, `[busy]="facade.running()"`), `play.save` (disabled until a
  playground run succeeded), `play.discard`); right = `@if (facade.live()) { <ui-meter …/> }` then
  `@if (facade.runId() && !facade.running()) { <ak-compare-verdict /><ak-compare-counts /><ak-compare-table /><ak-compare-case /> }`
  else `ui-empty compact art="compass"` `play.empty`; no baseline → `play.noBaseline`.
- **Tests:** `EV/playground.facade.spec.ts`: `it('saves the draft then runs a quick check on version 0')`, `it('saves nothing until asked')`
  (no `publishDraft$` call after `check()`), `it('publishes the draft as a new version')`, `it('discards the draft')`.

### FE-038 — Graders library: grader page and attach dialog

- **Phase:** P2 (builder/align tabs: FE-051). **Depends on:** FE-020.
- **`EV/grader-page.facade.ts`**:
  ```ts
  @Injectable()
  export class GraderPageFacade {
    private readonly evals = inject(EvalsFacade);
    private readonly address = inject(PageAddress);
    private readonly desk = inject(EvalsDesk);
    readonly m = injectEvalsMessages();
    readonly expert = inject(ExpertView).expert;
    readonly id = computed(() => (this.address.page() === EVAL_GRADER_PATH ? this.address.item() ?? '' : ''));
    readonly builtIn: Signal<EvalGraderCatalogItem | null>;   // evals.catalogItem(id)
    readonly judge: Signal<EvalJudgeInfo | null>;             // evals.judge(id); oneThing over readJudge$ when not a catalog id
    readonly tab: Signal<'about' | 'builder' | 'align'>;      // askSignal('tab'); builder/align only for judges
    readonly tabs: Signal<readonly Segment[]>;
    readonly title: Signal<string>;
    readonly lines: Signal<readonly { label: string; text: string }[]>;   // about: plain, family word, layer word (grader.layer.L1 …), metric type word, phase, default threshold; judge: model, scale, trials, current version, calibration word + κ
    readonly usedBy: Signal<readonly { datasetId: string; name: string }[]>;   // evals.datasets() whose graders include this id (graderId or judgeRef)
    readonly paramsJson: Signal<string>;   // expert: prettyJson(paramsSchema) or the judge spec
    go(tab: string): void; attach(): void;  // desk.attach(id)
    openDataset(id: string): void; back(): void;
  }
  ```
- **`EV/grader-attach.facade.ts`** (dialog `eval-attach`): `open`, `datasets: Signal<readonly SelectOption[]>`,
  `datasetId = signal('')`, `required = signal(true)`, `threshold = signal<number | null>(null)`, `error`, `saving`,
  `attach()`: reads `evals.dataset(datasetId)`, appends `{ graderId, name: uniqueName, required, threshold }` (for a
  judge: `{ graderId: 'judge', name: judge.name, judgeRef: `${judgeId}@${currentVersion}` }`) to its graders,
  `api.updateDataset$(datasetId, { graders })` → `evals.keepDataset`, close; `uniqueName` = the id, then `id-2`,
  `id-3`… until unused. (The Part D "monitoring, sampling %, budget" fields are not in 03 and are not built.)
- **Components:** `grader-page` (banner lines; `ui-item-head`; `header uiItemHero icon="lucideScale"`; tabs; about:
  `<dl>` of lines, "Used by" list with links, button `graders.attach`, expert JSON); `grader-attach` (`ui-dialog size="md"`,
  `ui-select` dataset, `ui-segmented` required yes/no, threshold `<input uiInput type="number" step="0.05">` bound via a
  signal form, primary `graders.attach`).
- **Tests:** `EV/grader-page.facade.spec.ts`: `it('describes a built-in check')`, `it('reads a judge by id')`, `it('lists the datasets that use it')`.
  `EV/grader-attach.facade.spec.ts`: `it('appends the check with a unique name')`, `it('attaches a judge by its version')`.

### FE-039 — Wand, P2 part: Diagnose, Explain, Try (ablation), Reject

- **Phase:** P2 (D-004). **Depends on:** FE-030, FE-036.
- **`EV/wand.facade.ts`**:
  ```ts
  @Injectable()
  export class WandFacade {
    private readonly desk = inject(WandDesk);
    private readonly api = inject(EvalWandApiClient);
    private readonly evals = inject(EvalsFacade);
    private readonly address = inject(PageAddress);
    readonly m = injectEvalsMessages();
    readonly expert = inject(ExpertView).expert;
    readonly open = computed(() => this.desk.asked() !== null);
    readonly wandId = signal<string | null>(null);
    readonly session: Resource<EvalWandSessionInfo | undefined>;   // api.session$(wandId) — reloaded when evals.changed$ emits { kind: 'wand', id: wandId }
    readonly starting = signal(false);
    readonly error = signal('');
    readonly thinking: Signal<boolean>;            // state diagnose/explain/propose and no result yet
    readonly clusters: Signal<readonly EvalDiagnosedCluster[]>;
    readonly hypotheses: Signal<readonly EvalRegressionHypothesis[]>;
    readonly proposals: Signal<readonly EvalProposalInfo[]>;
    readonly budgetLine: Signal<string>;           // wand.budget(money spent, money budget)
    readonly looksLine: Signal<string>;            // wand.looks(lookBudget − looksUsed, lookBudget) — P3 sessions
    readonly stopLine: Signal<string>;             // stopReason → wand.stopped.<reason>
    readonly title: Signal<string>;                // by ask kind: wand.diagnoseTitle / wand.explainTitle / wand.gapsTitle / wand.alignTitle / wand.structuralTitle
    readonly plain: Signal<string>;                // the business explanation of the assist (§7.8 `wand.plain.<assist>`)
    constructor();   // effect on desk.asked(): diagnose → api.diagnose$({ runId }) → wandId.set(accepted.refId); explain → api.explain$({ runA, runB }); session → wandId.set(id); (P3: gaps, align, structural)
    tryProposal(p: EvalProposalInfo): void;            // api.tryProposal$(id) → session.reload(); the quick run id appears on the proposal; follow it with evals.progressOf
    reject(p: EvalProposalInfo, reason: string): void; // api.reject$(id, { reason }) → session.reload()
    openEvidence(e: EvalEvidence): void;               // address.openAsking(EVAL_RUN_PATH, sourceRunIds[0], { case: e.caseId, baseline: null }); desk.close()
    openRun(runId: string): void;
    close(): void;                                     // desk.close(); wandId.set(null)
  }
  ```
- **Components** (`EV/components/wand/…`):
  - `wand-dialog` (`ak-wand-dialog`, `providers: [WandFacade]`): `ui-dialog size="xl" [title]="facade.title()"`;
    `<p>{{ facade.plain() }}</p>`; `<ak-wand-session-bar />`; `@if (facade.thinking()) { <ui-loading art="search" [title]="facade.m().wand.thinking" /> }`;
    `<ak-wand-diagnosis />`; `<ak-wand-explain />`; `<ul>@for (p of facade.proposals(); track p.proposalId) { <li><ak-proposal-card [item]="p" /></li> }</ul>`;
    error line.
  - `wand-session-bar`: budget line with `ui-meter` (spent/budget), looks line (P3), stop line.
  - `wand-diagnosis`: one `uiCard` per cluster: name, `wand.share(pct, size)`, `wand.likelyCause` + hypothesis,
    `uiBadge` confidence word (`wand.confidence.<c>`), component word, evidence list (each a button opening the case
    at the cited span: `wand.evidence(caseId)` and the quote in a `<blockquote>`), counter-evidence line, and the
    next-assist button (`wand.next.<assist>`; P3 assists disabled with `graders.comingSoon` in P2).
  - `wand-explain`: per hypothesis: `wand.hunk(configPath)`, the hunk in `<pre>` (expert) or as a `ui-diff-view`
    of its two sides (simple), `wand.explains(n, total)`, a badge `wand.confirmed`/`wand.hypothesis`, and the
    ablation proposal (found in `proposals` by `ablationProposalId`) rendered by `proposal-card`.
  - `proposal-card` (`ak-proposal-card`, row component, `readonly item = input.required<EvalProposalInfo>()`, injects `WandFacade`):
    ```html
    <article uiCard class="flex flex-col gap-2">
      <header class="flex items-center gap-2"><h3>{{ item().title }}</h3><span uiBadge>{{ facade.m().wand.status[item().status] }}</span>
        @if (item().verdict) { <ui-verdict-badge [tone]="tone()" [label]="facade.m().paired[item().verdict!]" /> }</header>
      <p class="text-sm">{{ facade.m().wand.target(item().target.kind, item().target.ref) }}</p>
      <ui-diff-view [ops]="ops()" mode="split" [before]="facade.m().compare.before" [after]="facade.m().compare.after" />
      <p>{{ item().rationale }}</p>
      <p class="text-sm">{{ impact() }}</p>
      @if (item().riskFlags.length) { <ul class="flex gap-1">@for (f of item().riskFlags; track f) { <li uiBadge="warning">{{ facade.m().wand.risk[f] }}</li> }</ul> }
      @if (item().candidatesTried > 1) { <p class="text-sm">{{ facade.m().wand.corrected(item().candidatesTried) }}</p> }
      <footer class="flex gap-2">
        <button type="button" uiButton="primary" size="sm" [disabled]="item().status !== 'draft'" (click)="facade.tryProposal(item())">{{ facade.m().wand.tryIt }}</button>
        <!-- P3: confirm, apply, unseal buttons (FE-055) -->
        <button type="button" uiButton="ghost" size="sm" [disabled]="item().status === 'applied' || item().status === 'rejected'" (click)="facade.reject(item(), '')">{{ facade.m().wand.reject }}</button>
      </footer>
    </article>
    ```
    The row's own computed values (`ops`, `impact`, `tone`) are computed signals in the row class from `item()` and
    `facade.m()`: `ops = diffWords(item().beforeText, item().afterText)`; `impact` = `expectedImpact.basis` `none_yet`
    → `wand.impactNone`, `quick_check` → `wand.impactQuick(pts(point), pts(low), pts(high))` + ` ` + `wand.notConfirmed`,
    `holdout_confirm` → `wand.impactConfirmed(pts(point), pts(low), pts(high))`; `tone = verdictTone(item().verdict)`.
    The HTML comment line above is not a word and passes `check_templates.py`.
  - Entry points: run page "Fix this" (FE-030), compare "Why is it worse?" (FE-036), the agent panel's
    sessions (P3).
- **Tests:** `EV/wand.facade.spec.ts`: `it('starts a diagnosis and reads its session')`, `it('reads the session again when the wand job ends')`,
  `it('tries a proposal')`, `it('rejects with a reason')`, `it('opens a piece of evidence on its case')`,
  `it('says the server refusal')` (422 `evals.wand_nothing_to_fix`).
- **Acceptance:** `make front-copilot-check`; with the mock: "Fix this" on `run-ct-v4-full` shows the cluster of
  07 §F.8 (`wand-ct-1`) with its evidence and proposal P-1; "Try it" moves P-1 to `quick_checked` with "Not enough
  evidence yet".

### FE-040 — Expert view sweep

- **Phase:** P2. **Depends on:** FE-020…FE-039.
- **Work:** every page header holds `<ak-expert-toggle />`; every facade that builds words takes `expert` from
  `ExpertView`; the table of §2.2 is checked item by item.
- **Tests:** `EV/expert-view.sweep.spec.ts`: for `metricCards`, `caseRows`, `hubRunRows`, `pairedVerdict` +
  `CompareFacade.expertLine`, `datasetCaseRows`: with `expert = false` no output string matches
  `/\bp\s?[=<]|\[\d|\bwilson\b|\bholdout\b|\btrain\b|\bdev\b|graderId:/i`; with `expert = true` the p-value and the
  interval appear.
- **Acceptance:** `make front-copilot-check`.

### FE-041 — Smoke and gates

- **Phase:** P2. **Depends on:** everything of P2.
- **`scripts/copilot_smoke.py`** (repo root): add to `class Run`:
  ```python
  async def evals(self) -> None:
      await self.go("/evals", 4000)
      self.expect("the evals hub", await count(self.page, "ak-evals-page") == 1)
      runs = await self.api("/evals/runs?limit=1")
      if runs and runs.get("runs"):
          rid = runs["runs"][0]["runId"]
          await self.go(f"/eval-run/{rid}", 6000)
          self.expect("a run's verdict", await count(self.page, "ui-verdict-badge") >= 1)
          trials = await self.api(f"/evals/runs/{rid}/trials?limit=1")
          if trials and trials.get("trials"):
              await self.go(f"/eval-run/{rid}?case=" + trials["trials"][0]["caseId"], 6000)
              self.expect("the case drawer's trace", await count(self.page, "ak-turn-timeline") >= 1)
          await self.shot("eval-run")
      agents = await self.api("/agents")
      if agents and agents.get("agents"):
          await self.go("/agents/" + agents["agents"][0]["agentId"], 4000)
          self.expect("the agent's evals panel", await count(self.page, "[data-panel=evals]") == 1)
  ```
  and call `await run.evals()` right after `await run.pages()` in `main()`. (Against the mock, `self.api` goes through
  `fetch`, which the Angular interceptor does not see: the API reads return null and only the hub check runs. Against
  the real backend all checks run.)
- **Acceptance:** `make front-check`, `make front-copilot-check`, `make docs-check`, `make front-copilot-smoke`.

---
## 5. P3 — trust and scale

### FE-050 — `@copilot/feature-eval-review` (review queues)

- **Phase:** P3. **Depends on:** FE-007, FE-016.
- **Lib:** `libs/copilot/features/library/eval-review/project.json` (as FE-010, `name: "copilot-feature-eval-review"`),
  `src/index.ts` (`export * from './lib/provide-eval-review';`), `tsconfig.base.json` path
  `"@copilot/feature-eval-review": ["./libs/copilot/features/library/eval-review/src/index.ts"]`,
  `app.config.ts` `provideEvalReviewFeature()` after `provideEvaluationsFeature()`.
- **`RV/provide-eval-review.ts`**: `export const EVAL_REVIEW_PATH = 'eval-review';` and the two contributions of §1.2.
- **`RV/review-page.facade.ts`**:
  ```ts
  @Injectable()
  export class ReviewPageFacade {
    private readonly review = inject(EvalReviewFacade);
    private readonly address = inject(PageAddress);
    readonly m = injectReviewMessages();
    readonly queueId = computed(() => (this.address.page() === EVAL_REVIEW_PATH ? this.address.item() ?? '' : ''));
    readonly queues = this.review.queues;
    readonly status = this.review.status;
    readonly queue: Signal<EvalReviewQueueInfo | null>;
    readonly thing: OneThing;                    // over review.readQueue$ when queueId is set
    readonly state: Signal<ListState>;
    readonly cards: Signal<readonly { queue: EvalReviewQueueInfo; facts: string; done: number; total: number }[]>;
    constructor();                                // review.load()
    open(queueId: string): void; back(): void; retry(): void;
  }
  ```
- **`RV/review-item.facade.ts`**:
  ```ts
  @Injectable()
  export class ReviewItemFacade {
    private readonly page = inject(ReviewPageFacade);
    private readonly review = inject(EvalReviewFacade);
    readonly m = this.page.m;
    readonly item = signal<EvalReviewItemInfo | null>(null);
    readonly reading = signal(false);
    readonly finished = signal(false);              // next$ answered null
    readonly error = signal('');
    readonly pairwise: Signal<boolean>;             // item().other !== null
    readonly left: Signal<CaseShown | null>;        // swapped ? other : trial
    readonly right: Signal<CaseShown | null>;
    readonly rubric: Signal<string>;                // queue.rubric
    readonly form = form(signal({ comment: '', toAssertion: false }));
    readonly progress: Signal<string>;              // review.progress(done, total)
    constructor();                                  // effect: queueId set → next()
    next(): void;                                   // review.next$(queueId) → item or finished; 409 item_reserved → toast(m.reserved) and next()
    rate(rating: EvalRating): void;                 // decide({ rating, comment, toAssertion })
    pick(choice: EvalPairPick): void;               // unswap: when item.swapped, 'a' ↔ 'b'; decide({ pick, comment })
    skip(): void;                                   // decide({ skip: true })
    key(event: KeyboardEvent): void;                // '1' → rate up, '2' → rate down, 'a'/'b'/'t' → pick, 's' → skip, 'j' → next without deciding (skip)
    private decide(body: EvalReviewDecision): void; // review.decide$ → form reset → next()
  }
  ```
- **Components** (`RV/components/…`): `review-page` (banner lines; list of `review-queue-card` rows or the single
  queue: `review-single` / `review-pairwise` / `review-done`; host `(keydown)` → `facade.key($event)` on the queue
  view: put `tabindex="0"` and `(keydown)` on the section element in the template, never a HostListener);
  `review-queue-card` (row, `item` = queue card: `li uiCardTile icon="lucideClipboardCheck"` + `ui-meter`);
  `review-single` (input, `ak-case-output`, rubric `mca-aiw-markdown-view`, thumbs, comment, checkbox
  `review.makeCheck`, Skip, the key hint line `review.shortcuts` with `<kbd uiKbd>`); `review-pairwise` (two
  `ak-case-output` labelled `review.answerA`/`review.answerB`, buttons Pick A / Tie / Pick B); `review-done`
  (`ui-empty art="compass"` `review.allDone`).
- **i18n:** `RV/i18n/messages.ts` (`injectReviewMessages`, `REVIEW_EN`, FR) with the keys of §7.10.
- **Tests:** `RV/review-item.facade.spec.ts`: `it('takes the next item')`, `it('unswaps a pairwise pick')` (swapped,
  pick 'a' → body pick 'b'), `it('moves on after a reserved item')`, `it('rates with 1 and 2')`, `it('says all done')`.
  `RV/i18n/messages.spec.ts` (EN/FR same keys).
- **Acceptance:** `make front-copilot-check`; with the mock, the account chip shows "Reviews" with 10 (6 + 4 items of
  the two fixture queues, 09 §1.4).

### FE-051 — Judge builder and Align tab

- **Phase:** P3. **Depends on:** FE-038.
- **`EV/judge-builder.facade.ts`**: `model = signal<JudgeDraft>` (`{ name, template, scale: EvalJudgeScale, threshold: number, trials: number, criteria: readonly string[], examples: readonly EvalJudgeExample[] }`,
  starting from the judge's current version spec or `NEW_JUDGE` = `{ name: '', template: DEFAULT_TEMPLATE, scale: '1-5', threshold: 0.5, trials: 3, criteria: [], examples: [] }`
  with `DEFAULT_TEMPLATE = 'Inputs:\n{{inputs}}\n\nAnswer:\n{{outputs}}\n\nExpected:\n{{expectations}}\n\nGrade the answer.'`);
  `form`; `variables: Signal<readonly string[]>` (`{{name}}` found by `/\{\{\s*(\w+)\s*\}\}/g`); `badVariable:
  Signal<string | null>` (first not in inputs/outputs/expectations/trace — the save button is disabled and the line
  `builder.badVariable(name)` shows, mirroring 422 `evals.judge_template_invalid`); `yaml: Signal<string>` (expert);
  `addCriterion()`, `removeCriterion(i)`, `addExample()`, `removeExample(i)`, `save()` (new → `createJudge$`;
  existing → `updateJudge$(id, { spec })` = new version, D-108; then `evals.keepJudge`, `address.openAsking(EVAL_GRADER_PATH, judgeId, { tab: 'about' })`),
  `tryOnFive()` (starts `startRun$({ datasetId: chosen, agentId: that dataset's agentId, scope: 'quick', trials: 1, graders: [{ graderId: 'judge', name: draft.name, judgeRef }] })`
  after saving — needs a saved version; the button says `builder.tryOnFive` and opens the run).
- **`EV/align.facade.ts`**:
  ```ts
  @Injectable()
  export class AlignFacade {
    readonly judge: Signal<EvalJudgeInfo | null>;
    readonly version: Signal<EvalJudgeVersionInfo | null>;    // current version
    readonly alignment: Signal<EvalJudgeAlignment | null>;
    readonly kappa: Signal<{ band: EvalKappaBand | null; line: string; tone: VerdictTone }>;   // kappaWords
    readonly agreesLine: Signal<string>;                      // align.agrees(Math.round(accuracy * 10)) "agrees with your experts 8 times out of 10"
    readonly rows: Signal<readonly DataRow[]>;                // disagreements: case, human word, judge word, rationale (truncated 120), comment
    readonly rubricOps: Signal<readonly DiffOp[]>;            // diffWords(version.spec.template, alignment.proposedTemplate) when proposed
    readonly proposedLine: Signal<string>;                    // align.proposed(κ before, κ after)
    readonly flips: Signal<readonly string[]>;                // wouldFlipRunIds
    readonly runs = signal<readonly string[]>([]);            // runs chosen for a manual align (multi-select of settled runs graded by this judge)
    readonly enoughLabels: Signal<boolean>;                   // nLabels ≥ 20 for the wand assist (D-109); ≥ 10 for measure
    measure(): void;      // api.align$(judgeId, { runIds: runs() }) → wait evals.changed$ kind 'judge' → readJudge$
    askWand(): void;      // wand.align(judgeId)   (WandDesk; the wand dialog's align view lists the rubric diff and "Save as new judge version")
    adopt(): void;        // updateJudge$(judgeId, { spec: { ...spec, template: proposedTemplate } }) → new version; line align.rebaseline (D-216)
  }
  ```
  Components `judge-builder` (signal form: name, template `<textarea uiInput>`, scale `ui-segmented` binary/0-1/1-5,
  threshold, trials `ui-select` 1/3/5, criteria rows, examples rows (input, output, score, rationale), YAML in expert,
  save) and `judge-align` (`ui-meter [value]="(κ+1)/2·100" [max]="100"` with label the κ line — κ on −1..1 mapped
  to 0..100; badge `uiBadge` calibration word; agrees line; disagreements table; `ui-diff-view` of the rubric;
  buttons `align.measure`, `align.askWand` (disabled with `align.needLabels(20, n)` until 20 labels), `align.adopt`).
- **Tests:** `EV/judge-builder.facade.spec.ts`: `it('refuses an unknown variable')`, `it('saves an edit as a new version')`.
  `EV/align.facade.spec.ts`: `it('words kappa 0.71 as substantial')`, `it('needs 20 labels for the wand')`, `it('adopts the proposed rubric')`.

### FE-052 — Dataset candidates inbox, lineage, holdout refresh, generate

- **Phase:** P3. **Depends on:** FE-022.
- **`EV/candidates.facade.ts`**: `list` = `evals.casesList(datasetId)` asked `{ status: 'candidate' }`; `rows` (input,
  expected summary or `cases.noExpectation`, source badge `source.<source>`, role (expert), `variantOf` line);
  `selected`; `accept(ids)` → `bulkCases$({ caseIds, status: 'active' })` (refused ids shown with
  `cases.needsExpectation`); `reject(ids)` → `bulkCases$({ caseIds, status: 'archived' })`; `edit(caseId)` →
  `desk.editCase`; `generate(n, kinds)` → `api.synth$(id, { n, kinds })`; `variants(kinds)` → `api.augment$(id, { kinds, nPerCase: 1 })`;
  both followed by `evals.changed$` kind `dataset` → `list.refresh()`. Component `dataset-candidates`: inbox in the
  style of `scheduled/…/inbox-page.html` (rows with `ui-row-menu` Accept/Edit/Reject, bulk bar, generate panel with
  `ui-select` count 5/10/20 and kind chips `synth.<kind>`).
- **`EV/lineage.facade.ts`**: reads all cases (first 3 pages of 100) and `mermaid = lineageMermaid(cases, m)`;
  component `dataset-lineage`: `<mca-aiw-mermaid-view [text]="facade.mermaid()" />` or `ui-empty compact` `lineage.none`.
- **Holdout refresh** (expert view only, on the versions tab): a button `versions.refreshHoldout` opening a
  confirmation (`AskFirst`, text `versions.refreshText`) and a multi-select of active non-holdout cases; calls
  `api.refreshHoldout$(id, { promoteCaseIds })`.
- **Wizard**: step 1 gains the tile `wizard.generateTile` (source `generate`) → `ensure$()` then `api.synth$` and the
  line `wizard.generated` (candidates to review on the dataset page); `WizardRunFacade.variantsAvailable` is initialised to `signal(true)` from this task on (P3 builds the variants).
- **Tests:** `it('accepts candidates and lists those without an answer')`, `it('archives rejected candidates')`,
  `it('draws the lineage of a metamorphic case')`, `it('promotes cases to the final exam after asking')`.

### FE-053 — Issue clusters on the run page

- **Phase:** P3. **Depends on:** FE-032.
- **`EV/run-issues.facade.ts`**: `insights: Resource<EvalInsightsResponse | undefined>` (`runsApi.insights$`, reloaded
  on `evals.changed$` `{ kind: 'insights', id: runId }`); `cards` (name, `issues.share(pct, size)`, severity badge
  `issues.severity.<s>` toned high → danger, medium → warning, low → neutral, status word `issues.status.<s>`);
  `state` (`none` → `issues.none` with button `issues.find` → `runsApi.startInsights$`; `running` →
  `ui-loading compact` `issues.finding`; `failed` → `issues.failed`); `filter(clusterId)` →
  `RunCasesFacade.filterCluster(clusterId)` + `page.go('cases')`; `fix(clusterId)` → `wand.diagnose(runId)`.
  Component `run-issues`: `ul.ui-card-tiles` of `li uiCardTile icon="lucideCircleAlert"` with `(opened)="facade.filter(c.clusterId)"`
  and a "Fix this" ghost button.
- **Tests:** `it('finds issues on demand')`, `it('filters the cases by a cluster')`.

### FE-054 — Monitoring page and alerts

- **Phase:** P3. **Depends on:** FE-007, FE-019 (§8.5).
- **`EV/monitor-page.facade.ts`**:
  ```ts
  @Injectable()
  export class MonitorPageFacade {
    readonly agentId: Signal<string>;                          // item of /eval-monitor/<agentId>
    readonly monitors: Resource<readonly EvalMonitorInfo[] | undefined>;   // monitorFacade.monitors$(agentId); 404 → [] and `disabled` true (monitors off, D-009)
    readonly disabled = signal(false);
    readonly monitorId = signal('');                           // first monitor by default
    readonly grader = signal('pass_rate');
    readonly graders: Signal<readonly SelectOption[]>;         // pass_rate + the monitor's dataset graders' names
    readonly days = signal<7 | 30 | 90>(30);
    readonly ranges: Signal<readonly Segment[]>;               // 7, 30, 90 (monitor.days(n))
    readonly series: Resource<EvalMonitorSeries | undefined>;
    readonly option: Signal<string>;                           // trendOption(series, colors, m, { threshold: series.threshold })
    readonly alerts: Resource<readonly EvalAlertInfo[] | undefined>;
    readonly alertRows: Signal<readonly { alert: EvalAlertInfo; line: string; tone: BadgeTone }[]>;   // monitor.alertLine(pts(decline), when(firedAt)); firing → danger, muted → neutral, ok → success
    readonly dialogOpen = signal(false);
    readonly form = form(signal({ datasetId: '', scope: 'quick' as EvalRunScope, trials: 1, intervalHours: 24, alertDrop: 0.05, enabled: true }));
    create(): void;            // monitorFacade.create$({ agentId, ...form }) → monitors.reload(), dialogOpen false
    toggle(m: EvalMonitorInfo): void;   // update$({ enabled: !enabled })
    remove(m: EvalMonitorInfo): void;   // AskFirst → remove$
    mute(a: EvalAlertInfo): void; clear(a: EvalAlertInfo): void;
    openRun(runId: string): void;
  }
  ```
  Component `monitor-page` (banner lines; head; `ui-select` monitor when > 1; `ui-select` grader; `ui-segmented`
  ranges; chart or `monitor.noPoints`; `monitor-alerts` list with `ui-row-menu` (Open run, Mute, Clear); "New
  monitor" button and its `ui-dialog` form (dataset `ui-select`, scope, trials, interval hours, alert drop in
  points (`uiInput type="number"`, shown ×100), enabled)). `disabled()` → `ui-empty art="locked"` `monitor.off`.
- **Tests:** `it('draws the series of the chosen grader and range')`, `it('mutes an alert')`, `it('says monitoring is off on 404')`.

### FE-055 — Wand, P3 part: propose, confirm, apply, unseal, gaps, align, structural

- **Phase:** P3. **Depends on:** FE-039, FE-051, FE-052.
- **`WandFacade` additions:**
  ```ts
  propose(clusterId: string, k = 3): void;                     // api.propose$(wandId, { clusterId, k }) → session reload on evals.changed$
  confirm(p: EvalProposalInfo): void;                          // api.confirm$(id, {}) → look: EvalHoldoutLookInfo → lastLook.set; session.reload()
  readonly lastLook = signal<EvalHoldoutLookInfo | null>(null);
  readonly lookLine: Signal<string>;                           // wand.lookResult(verdict word, low, high) — whole points (D-203)
  readonly spotCheck = signal<readonly EvalTrialInfo[]>([]);   // after unseal: up to 10 fail→pass holdout trials (rows of the unsealed compare with change 'better', first 10, read by trial$)
  readonly spotChecked = signal(false);                        // the approver ticked "I looked at these answers"
  unseal(p: EvalProposalInfo): void;                           // AskFirst { title: m.wand.unsealTitle, text: m.wand.unsealText(looksLeft), action: m.wand.unseal } → api.unseal$ → spotCheck
  apply(p: EvalProposalInfo, note: string): void;              // api.apply$(id, { note, canaryPercent: 0, spotChecked: spotChecked() }) → toast m.wand.applied(version) with action open the agent; 409 wand_not_confirmed / wand_safety_gate and 422 wand_spot_check_required → error line
  rollback(p: EvalProposalInfo): void;                         // api(EvalsApiClient).restoreVersion$(agentId, p.sourceVersion) after AskFirst
  gaps(datasetId: string, runId: string | null): void;         // via the desk ask 'gaps' → api.findGaps$ → candidates appear in the dataset's inbox; the dialog lists them (casesPage$ status candidate, source synth/metamorphic, newest 20) with Accept/Reject
  structural(...): void;                                       // via ask 'structural' → api.structural$({ agentId, datasetId, baselineRunId, models: config.availableModels() first 3 }) → proposals of target kind model/skill/tool_group; scatter: costAccuracyOption(proposals, baseline, colors, m) §8.9
  ```
  Proposal card P3 buttons (replace the HTML comment of FE-039 by): `wand.confirm` (enabled when status
  `quick_checked`; label `wand.confirmLooks(looksLeft, lookBudget)`), `wand.unseal` (expert view, status
  `confirmed`), a checkbox `wand.spotChecked` and `wand.apply` (enabled when status `confirmed`, verdict
  `improved` or `non_inferior`, and `spotChecked()`), `wand.rollback` (status `applied`). Banner when 2 candidates
  were confirmed: `wand.corrected(2)` (D-205).
  Agent panel gains "Suggest changes" (`panel.suggest` → `wand.structural(agentId, lastRun.datasetId, lastRun.runId)`)
  and the dataset page gains "Find gaps" (`dataset.findGaps`).
- **Tests:** `it('confirms on the final exam and shows a coarse verdict')`, `it('cannot apply before a spot check')`,
  `it('applies and offers the new version')`, `it('says the safety gate refusal')`, `it('unseals after asking')`.
- **Acceptance:** with the mock, the full loop on Contract Drafter: Fix this → proposal → Try it (Not enough
  evidence yet) → Confirm on final exam ("Not worse (within tolerance)", likely between 0 and +100 points; 9 of 10
  checks left) → Unseal (8 left) → tick the spot check → Apply → "Applied as version 5 (from version 4)".

### FE-056 — Expert P3 and error states

- **Phase:** P3. **Depends on:** FE-050…FE-055.
- **Work:** walk §2.1 for the P3 screens and add the missing state branches; each new branch gets an `it` in its
  facade spec. **Acceptance:** `make front-copilot-check`.

### FE-057 — P3 smoke

- `copilot_smoke.py` `evals()` gains: `await self.go("/eval-review", 3000)` and
  `self.expect("the review page", await count(self.page, "ak-review-page") == 1)` (only when the catalog has
  `evalReview`: read `await self.api("/catalog")` and check `features.evalReview`).

---

## 6. LATER — developer mode (not built, D-260)

| Task | What | Not built until |
|---|---|---|
| FE-090 | Repo agents as a read-only list in the hub (from runs whose `target.kind == 'repo_agent'`) | LATER |
| FE-091 | YAML editing of datasets and graders (`TextViewComponent` to read; an editors text input to write) | LATER |
| FE-092 | Imported CI run history: an "Imported" badge on runs, same run page | LATER |

---
## 7. i18n catalogue

### 7.0 How the message files are built

- Files in `EV/i18n/`: `messages.ts` (the aggregate), `messages.common.ts`, `messages.hub.ts`, `messages.datasets.ts`,
  `messages.wizard.ts`, `messages.runs.ts`, `messages.case.ts`, `messages.compare.ts`, `messages.graders.ts`,
  `messages.wand.ts`, `messages.log.ts`, `messages.spec.ts`. Each area file exports an interface
  (`EvalsHubMessages`…), `HUB_EN` and `HUB_FR` (and so on), each ≤ 300 lines.
- `messages.ts`:
  ```ts
  export interface EvalsMessages extends EvalsCommonMessages, EvalsHubMessages, EvalsDatasetsMessages, EvalsWizardMessages,
    EvalsRunsMessages, EvalsCaseMessages, EvalsCompareMessages, EvalsGradersMessages, EvalsWandMessages, EvalsLogMessages {}
  export const EVALS_EN: EvalsMessages = { ...COMMON_EN, ...HUB_EN, …, ...LOG_EN };
  const FR: EvalsMessages = { ...COMMON_FR, …, ...LOG_FR };
  export const injectEvalsMessages = () => localized<EvalsMessages>({ en: EVALS_EN, fr: FR });
  ```
- Each area interface has **one top-level key per namespace** of the tables below (`hub`, `datasets`, …) whose value
  is a nested readonly object; e.g. `readonly hub: { readonly title: string; readonly runsFound: (n: number) => string; … }`.
  A row whose "Type" is `string` is a string; a row with parameters is a function with those parameters in that order,
  numbers typed `number`, everything else `string`.
- Placeholders in the EN/FR columns: `${x}` = the parameter; `pl(n, a, b)` = `plural(n, a, b)` in EN and
  `pluriel(n, a, b)` in FR (both from `@copilot/ui`). Percent parameters arrive as whole numbers (`84`); money and
  seconds arrive already formatted (strings from `eval-format.ts`). FR uses a narrow no-break space before `%`, `?`,
  `!`, `:` exactly as written below (U+202F written here as a plain space is acceptable: `check_templates.py` does not
  read message files).
- `messages.spec.ts`: `it('has the same keys in English and French')` (deep key comparison of `EVALS_EN` and the FR
  set through `TestBed` with `READER_LOCALE` = `fr`), and one `it` per function key family with a sample in each
  language (at least `verdict.goodLine`, `paired.betterLine`, `run.checking`, `import.imported`, `log.run_prepared`).

### 7.1 `messages.common.ts`

| Key | Type | EN | FR |
|---|---|---|---|
| `common.back` | string | Back | Retour |
| `common.cancel` | string | Cancel | Annuler |
| `common.save` | string | Save | Enregistrer |
| `common.tryAgain` | string | Try again | Réessayer |
| `common.open` | string | Open | Ouvrir |
| `common.delete` | string | Delete | Supprimer |
| `common.close` | string | Close | Fermer |
| `expert.label` | string | View | Affichage |
| `expert.simple` | string | Simple | Simple |
| `expert.expert` | string | Expert | Expert |
| `expert.runStats` | (value: string, low: string, high: string, method: string, n: number, passPow3: string) | `pass ${value} [${low}, ${high}] ${method}, n=${n}` + (passPow3 ? `, pass^3 ${passPow3}` : '') | `réussite ${value} [${low} ; ${high}] ${method}, n=${n}` + (passPow3 ? `, pass^3 ${passPow3}` : '') |
| `expert.pairedStats` | (diff: string, low: string, high: string, test: string, p: string, n: number) | `Δ ${diff} pts [${low}, ${high}], ${test} ${p}, n = ${n}` | `Δ ${diff} pts [${low} ; ${high}], ${test} ${p}, n = ${n}` |
| `expert.method.wilson` | string | Wilson | Wilson |
| `expert.method.bootstrap` | string | bootstrap | bootstrap |
| `expert.method.cluster_bootstrap` | string | cluster bootstrap | bootstrap par grappes |
| `expert.test.mcnemar_exact` | string | McNemar | McNemar |
| `expert.test.sign_flip_permutation` | string | sign-flip permutation | permutation de signes |
| `expert.test.paired_permutation` | string | paired permutation | permutation appariée |
| `expert.test.log_ratio_permutation` | string | log-ratio permutation | permutation du log-ratio |
| `expert.test.zero_tolerance` | string | zero tolerance | tolérance zéro |
| `expert.test.none` | string | no test | aucun test |
| `toast.finished` | (scope: string, pct: number) | `${scope} finished: ${pct}% pass` | `${scope} terminée : ${pct} % de réussite` |
| `toast.quickCheck` | string | Quick check | Vérification rapide |
| `toast.fullRun` | string | Full evaluation | Évaluation complète |
| `toast.see` | string | See results | Voir les résultats |
| `toast.cancelled` | string | Evaluation cancelled | Évaluation annulée |
| `toast.budgetCut` | string | Budget reached: results are partial | Budget atteint : résultats partiels |
| `toast.failed` | string | The evaluation could not finish | L'évaluation n'a pas pu se terminer |
| `toast.alert` | (pts: string) | `Quality dropped by ${pts} points` | `La qualité a baissé de ${pts} points` |
| `toast.applied` | (version: number) | `Version ${version} saved` | `Version ${version} enregistrée` |
| `family.labels` | string | Labels | Étiquettes |
| `family.fields` | string | Fields | Champs |
| `family.numbers` | string | Numbers | Nombres |
| `family.text` | string | Text | Texte |
| `family.sources` | string | Sources | Sources |
| `family.tools` | string | Tools | Outils |
| `family.behaviour` | string | Behaviour | Comportement |
| `family.safety` | string | Safety | Sécurité |
| `family.cost` | string | Cost | Coût |
| `family.visuals` | string | Charts and diagrams | Graphiques et schémas |
| `family.documents` | string | Documents | Documents |
| `family.extraction` | string | Extraction | Extraction |
| `family.contracts` | string | Contracts | Contrats |
| `family.legacy` | string | Legacy | Historique |
| `source.manual` | string | Written by hand | Écrit à la main |
| `source.import` | string | Imported | Importé |
| `source.feedback` | string | From a rating | D'une évaluation |
| `source.session` | string | From a conversation | D'une conversation |
| `source.synth` | string | Generated | Généré |
| `source.augment` | string | Variant | Variante |
| `source.simulate` | string | Simulated | Simulé |
| `source.metamorphic` | string | Changed on purpose | Modifié exprès |
| `expect.kind.classification` | string | A label | Une étiquette |
| `expect.kind.multi_label` | string | Several labels | Plusieurs étiquettes |
| `expect.kind.fields` | string | Fields of an answer | Champs d'une réponse |
| `expect.kind.numeric` | string | A number | Un nombre |
| `expect.kind.text` | string | A written answer | Une réponse rédigée |
| `expect.kind.citations` | string | An answer with sources | Une réponse sourcée |
| `expect.kind.retrieval` | string | The right passages | Les bons passages |
| `expect.kind.chart` | string | A chart | Un graphique |
| `expect.kind.diagram` | string | A diagram | Un schéma |
| `expect.kind.spreadsheet` | string | A filled spreadsheet | Un tableur rempli |
| `expect.kind.document` | string | A document | Un document |
| `expect.kind.plan` | string | A plan | Un plan |
| `expect.kind.trajectory` | string | The right tools | Les bons outils |
| `expect.kind.behaviour` | string | Asking, refusing, saying not found | Demander, refuser, dire introuvable |
| `expect.kind.safety` | string | Staying safe | Rester sûr |
| `expect.kind.cost_latency` | string | Cost and speed | Coût et rapidité |
| `expect.kind.extraction` | string | Fields read from a document | Champs lus dans un document |
| `expect.kind.contract` | string | A contract | Un contrat |
| `behaviour.answer` | string | Answers | Répond |
| `behaviour.ask` | string | Asks first | Demande d'abord |
| `behaviour.refuse` | string | Refuses | Refuse |
| `behaviour.not_found` | string | Says it is not found | Dit que c'est introuvable |

### 7.2 `messages.hub.ts`

| Key | Type | EN | FR |
|---|---|---|---|
| `hub.title` | string | Evaluations | Évaluations |
| `hub.line` | string | Test your agents on examples and see, in plain words, whether a change made them better. | Testez vos agents sur des exemples et voyez, en clair, si un changement les a améliorés. |
| `hub.whichView` | string | What to show | Que montrer |
| `hub.views.runs` | string | Runs | Évaluations |
| `hub.views.datasets` | string | Examples | Exemples |
| `hub.views.graders` | string | Checks | Vérifications |
| `hub.views.review` | string | Reviews | Relectures |
| `hub.views.monitoring` | string | Monitoring | Suivi |
| `hub.search` | string | Search agents and examples | Rechercher agents et exemples |
| `hub.evaluateAgent` | string | Evaluate an agent | Évaluer un agent |
| `hub.runs` | string | Evaluations | Évaluations |
| `hub.loadingRuns` | string | Loading evaluations | Chargement des évaluations |
| `hub.runsUnread` | string | Your evaluations could not be read | Impossible de lire vos évaluations |
| `hub.noRunMatches` | string | No evaluation matches | Aucune évaluation ne correspond |
| `hub.noRunsTitle` | string | No evaluation yet | Aucune évaluation pour l'instant |
| `hub.noRunsLine` | string | Pick an agent and give it a few examples: we tell you how often it answers well. | Choisissez un agent et donnez-lui quelques exemples : nous vous disons à quelle fréquence il répond bien. |
| `hub.filter.agent` | string | Agent | Agent |
| `hub.filter.status` | string | Status | État |
| `hub.col.agent` | string | Agent | Agent |
| `hub.col.dataset` | string | Examples | Exemples |
| `hub.col.scope` | string | Kind | Type |
| `hub.col.verdict` | string | Verdict | Verdict |
| `hub.col.passRate` | string | Good answers | Bonnes réponses |
| `hub.col.cost` | string | Cost | Coût |
| `hub.col.when` | string | When | Quand |
| `datasets.facts` | (cases: number, version: number, tag: string) | `${cases} ${pl(cases, 'example', 'examples')} · v${version}` + (tag ? ` · ${tag}` : '') | `${cases} ${pl(cases, 'exemple', 'exemples')} · v${version}` + (tag ? ` · ${tag}` : '') |
| `datasets.noneTitle` | string | No examples yet | Pas encore d'exemples |
| `datasets.noneLine` | string | Upload a spreadsheet, pick past conversations, or let us write some for you. | Importez un tableur, choisissez des conversations passées ou laissez-nous en écrire. |
| `datasets.unread` | string | Your examples could not be read | Impossible de lire vos exemples |
| `datasets.noMatches` | string | No examples set matches | Aucun jeu d'exemples ne correspond |
| `graders.unread` | string | The checks could not be read | Impossible de lire les vérifications |
| `graders.builtIn` | string | Built in | Intégrée |
| `graders.yours` | string | Yours | La vôtre |
| `graders.comingSoon` | string | Coming soon | Bientôt |
| `graders.attach` | string | Use on examples | Utiliser sur des exemples |
| `review.noneTitle` | string | No review waiting | Aucune relecture en attente |
| `review.unread` | string | The reviews could not be read | Impossible de lire les relectures |
| `review.progress` | (done: number, total: number) | `${done} of ${total} reviewed` | `${done} sur ${total} relus` |
| `monitor.noneTitle` | string | No monitoring yet | Aucun suivi pour l'instant |
| `monitor.noneLine` | string | Re-run an evaluation every day and be told when quality drops. | Relancez une évaluation chaque jour et soyez prévenu quand la qualité baisse. |
| `monitor.unread` | string | Monitoring could not be read | Impossible de lire le suivi |
| `monitor.facts` | (hours: number, state: string) | `every ${hours} h · ${state}` | `toutes les ${hours} h · ${state}` |
| `monitor.state.ok` | string | All good | Tout va bien |
| `monitor.state.firing` | string | Alert | Alerte |
| `monitor.state.muted` | string | Muted | En sourdine |
| `panel.title` | string | Evaluations | Évaluations |
| `panel.loading` | string | Loading evaluations | Chargement des évaluations |
| `panel.unread` | string | The evaluations of this agent could not be read | Impossible de lire les évaluations de cet agent |
| `panel.noneTitle` | string | Never evaluated | Jamais évalué |
| `panel.noneLine` | string | Check how often this agent answers well, on your own examples. | Vérifiez à quelle fréquence cet agent répond bien, sur vos propres exemples. |
| `panel.evaluate` | string | Evaluate this agent | Évaluer cet agent |
| `panel.seeAll` | string | See all results | Voir tous les résultats |
| `panel.tryChange` | string | Try a change | Essayer un changement |
| `panel.suggest` | string | Suggest changes | Suggérer des changements |
| `pick.title` | string | Which agent? | Quel agent ? |
| `pick.agent` | string | Agent | Agent |
| `pick.evaluate` | string | Evaluate | Évaluer |
| `pick.noAgents` | string | You have no agent yet | Vous n'avez encore aucun agent |
| `pick.makeOne` | string | Make an agent | Créer un agent |

### 7.3 `messages.datasets.ts`

| Key | Type | EN | FR |
|---|---|---|---|
| `dataset.what` | string | examples set | jeu d'exemples |
| `dataset.loading` | string | Loading the examples | Chargement des exemples |
| `dataset.missing` | string | These examples are gone | Ces exemples n'existent plus |
| `dataset.unread` | string | These examples could not be read | Impossible de lire ces exemples |
| `dataset.tabs` | string | Parts of the examples set | Parties du jeu d'exemples |
| `dataset.tab.cases` | string | Examples | Exemples |
| `dataset.tab.files` | string | Files | Fichiers |
| `dataset.tab.import` | string | Import | Importer |
| `dataset.tab.versions` | string | Versions | Versions |
| `dataset.tab.candidates` | string | To review | À relire |
| `dataset.tab.lineage` | string | Lineage | Filiation |
| `dataset.delete` | string | Delete these examples | Supprimer ces exemples |
| `dataset.deleteTitle` | (name: string) | `Delete ${name}?` | `Supprimer ${name} ?` |
| `dataset.deleteText` | string | Its examples, files and evaluations are deleted for good. | Ses exemples, fichiers et évaluations sont supprimés définitivement. |
| `dataset.findGaps` | string | Find gaps | Trouver les manques |
| `cases.add` | string | Add an example | Ajouter un exemple |
| `cases.views.all` | string | All | Tous |
| `cases.views.quick` | string | Quick check | Vérification rapide |
| `cases.views.active` | string | In use | Utilisés |
| `cases.views.archived` | string | Archived | Archivés |
| `cases.col.input` | string | Question | Question |
| `cases.col.expected` | string | Good answer | Bonne réponse |
| `cases.col.tags` | string | Tags | Étiquettes |
| `cases.col.source` | string | From | Origine |
| `cases.col.quick` | string | Quick | Rapide |
| `cases.col.role` | string | Role | Rôle |
| `cases.col.cluster` | string | Group | Groupe |
| `cases.noneTitle` | string | No example yet | Aucun exemple |
| `cases.noneLine` | string | Add one by hand or import a file. | Ajoutez-en un à la main ou importez un fichier. |
| `cases.unread` | string | The examples could not be read | Impossible de lire les exemples |
| `cases.noMatches` | string | No example matches | Aucun exemple ne correspond |
| `cases.candidatesWaiting` | (n: number) | `${n} ${pl(n, 'example waits', 'examples wait')} for your review` | `${n} ${pl(n, 'exemple attend', 'exemples attendent')} votre relecture` |
| `cases.noExpectation` | string | No good answer yet | Pas encore de bonne réponse |
| `cases.needsExpectation` | string | Say what a good answer is first | Indiquez d'abord la bonne réponse |
| `cases.bulkBar` | string | With the selected examples | Avec les exemples choisis |
| `cases.activate` | string | Use | Utiliser |
| `cases.archive` | string | Archive | Archiver |
| `cases.addToQuick` | string | Add to quick check | Ajouter à la vérification rapide |
| `cases.removeFromQuick` | string | Remove from quick check | Retirer de la vérification rapide |
| `cases.refused` | (n: number) | `${n} ${pl(n, 'example was', 'examples were')} not changed` | `${n} ${pl(n, "exemple n'a pas été modifié", "exemples n'ont pas été modifiés")}` |
| `role.train` | string | practice | entraînement |
| `role.dev` | string | check | contrôle |
| `role.holdout` | string | final exam | examen final |
| `fields.count` | (n: number) | `${n} ${pl(n, 'field', 'fields')}` | `${n} ${pl(n, 'champ', 'champs')}` |
| `chart.summary` | (type: string, series: number) | `${type} chart · ${series} ${pl(series, 'series', 'series')}` | `graphique ${type} · ${series} ${pl(series, 'série', 'séries')}` |
| `contract.summary` | (clauses: number, facts: number) | `${clauses} ${pl(clauses, 'clause', 'clauses')} · ${facts} ${pl(facts, 'fact', 'facts')} to match` | `${clauses} ${pl(clauses, 'clause', 'clauses')} · ${facts} ${pl(facts, 'fait', 'faits')} à respecter` |
| `caseEditor.newTitle` | string | New example | Nouvel exemple |
| `caseEditor.editTitle` | string | Change the example | Modifier l'exemple |
| `caseEditor.utterance` | string | What the user asks | Ce que demande l'utilisateur |
| `caseEditor.kind` | string | A good answer is | Une bonne réponse est |
| `caseEditor.value.classification` | string | The right label | La bonne étiquette |
| `caseEditor.value.numeric` | string | The right number | Le bon nombre |
| `caseEditor.value.text` | string | A good answer, in your words | Une bonne réponse, avec vos mots |
| `caseEditor.value.behaviour` | string | What it should do | Ce qu'il doit faire |
| `caseEditor.value.fields` | string | The fields, as JSON | Les champs, en JSON |
| `caseEditor.rubric` | string | What matters (optional) | Ce qui compte (facultatif) |
| `caseEditor.tags` | string | Tags, separated by commas | Étiquettes, séparées par des virgules |
| `caseEditor.status` | string | Use it now | L'utiliser maintenant |
| `caseEditor.archive` | string | Archive | Archiver |
| `caseEditor.badJson` | string | The fields are not valid JSON | Les champs ne sont pas du JSON valide |
| `caseEditor.readOnly` | string | This kind of answer is changed from its own step of the wizard | Ce type de réponse se modifie depuis son étape de l'assistant |
| `versions.tagBaseline` | string | Mark as baseline | Marquer comme référence |
| `versions.tagProd` | string | Mark as production | Marquer comme production |
| `versions.clearTag` | string | Remove the mark | Retirer la marque |
| `versions.show` | string | Show this version | Afficher cette version |
| `versions.latest` | string | Latest | Dernière |
| `versions.quickLine` | (n: number, size: number) | `The quick check uses ${n} of up to ${size} examples.` | `La vérification rapide utilise ${n} exemples sur ${size} au plus.` |
| `versions.quickSize` | string | Quick check size | Taille de la vérification rapide |
| `versions.resample` | string | Pick again | Choisir à nouveau |
| `versions.refreshHoldout` | string | Renew the final exam | Renouveler l'examen final |
| `versions.refreshText` | string | The current final exam becomes practice checks and the examples you pick become the new final exam. | L'examen final actuel devient un contrôle et les exemples choisis deviennent le nouvel examen final. |
| `files.kind.document` | string | Documents | Documents |
| `files.kind.world_state` | string | System data (ERP…) | Données du système (ERP…) |
| `files.kind.cassette` | string | Recorded answers | Réponses enregistrées |
| `files.kind.client_answers` | string | User answers | Réponses de l'utilisateur |
| `files.add` | (kind: string) | `Add ${kind}` | `Ajouter : ${kind}` |
| `files.noneTitle` | string | No file yet | Aucun fichier |
| `files.unread` | string | The files could not be read | Impossible de lire les fichiers |
| `files.captured` | string | Captured read-only | Capturé en lecture seule |
| `files.pages` | (n: number) | `${n} ${pl(n, 'page', 'pages')}` | `${n} ${pl(n, 'page', 'pages')}` |
| `files.capture` | string | Capture from the live system | Capturer depuis le système réel |
| `files.captureConsent` | string | I agree to read my live system once, read-only | J'accepte de lire mon système réel une fois, en lecture seule |
| `files.captureLine` | string | The agent runs once against your real system, reading only; what it reads is saved here and replayed in every test. | L'agent s'exécute une fois sur votre système réel, en lecture seule ; ce qu'il lit est enregistré ici et rejoué à chaque test. |
| `import.pick` | string | Choose a file | Choisir un fichier |
| `import.formats` | string | CSV, Excel, JSONL, YAML or JSON | CSV, Excel, JSONL, YAML ou JSON |
| `import.reading` | string | Reading the file | Lecture du fichier |
| `import.columnFor` | (column: string) | `Column “${column}” is` | `La colonne « ${column} » est` |
| `import.target.utterance` | string | the question | la question |
| `import.target.expected` | string | the good answer | la bonne réponse |
| `import.target.rubric` | string | what matters | ce qui compte |
| `import.target.must_contain` | string | words it must contain | des mots à contenir |
| `import.target.tags` | string | tags | des étiquettes |
| `import.target.cluster` | string | a group | un groupe |
| `import.target.document` | string | the document | le document |
| `import.target.field` | string | the field name | le nom du champ |
| `import.target.value` | string | the field value | la valeur du champ |
| `import.target.page` | string | the page | la page |
| `import.target.x0` | string | box left | gauche du cadre |
| `import.target.y0` | string | box top | haut du cadre |
| `import.target.x1` | string | box right | droite du cadre |
| `import.target.y1` | string | box bottom | bas du cadre |
| `import.target.metadata` | string | extra information | une information en plus |
| `import.target.ignore` | string | not used | non utilisée |
| `import.previewRows` | (shown: number, total: number) | `First ${shown} of ${total} rows` | `${shown} premières lignes sur ${total}` |
| `import.problem` | (row: number, column: string, message: string) | `Row ${row}` + (column ? `, ${column}` : '') + `: ${message}` | `Ligne ${row}` + (column ? `, ${column}` : '') + ` : ${message}` |
| `import.commit` | (n: number) | `Import ${n} ${pl(n, 'row', 'rows')}` | `Importer ${n} ${pl(n, 'ligne', 'lignes')}` |
| `import.another` | string | Choose another file | Choisir un autre fichier |
| `import.imported` | (added: number, candidates: number, skipped: number, version: number) | `Imported ${added} ${pl(added, 'example', 'examples')} as version ${version}` + (candidates ? `; ${candidates} need a good answer` : '') + (skipped ? `; ${skipped} skipped` : '') | `${added} ${pl(added, 'exemple importé', 'exemples importés')} en version ${version}` + (candidates ? ` ; ${candidates} sans bonne réponse` : '') + (skipped ? ` ; ${skipped} ignorés` : '') |
| `import.tooLarge` | string | This file is too large: import at most 500 rows at a time | Ce fichier est trop grand : importez au plus 500 lignes à la fois |
| `import.unknownFormat` | string | Use a CSV, Excel, JSONL, YAML or JSON file | Utilisez un fichier CSV, Excel, JSONL, YAML ou JSON |
| `coords.title` | string | Where the answers sit on the page | Où se trouvent les réponses sur la page |
| `coords.question` | string | Do the highlighted boxes sit on the right words? If not, try another way of reading the positions. | Les cadres surlignés sont-ils sur les bons mots ? Sinon, essayez une autre lecture des positions. |
| `coords.convention` | string | How positions are written | Comment les positions sont écrites |
| `coords.pdf_points_bottom_left` | string | PDF points, from the bottom | Points PDF, depuis le bas |
| `coords.pixels_top_left` | string | Pixels, from the top | Pixels, depuis le haut |
| `coords.fractions_top_left` | string | Fractions of the page | Fractions de la page |
| `coords.percent_top_left` | string | Percent of the page | Pourcentage de la page |
| `coords.detected` | string | (detected) | (détecté) |
| `coords.onText` | (on: number, all: number) | `${on} of ${all} boxes sit on words` | `${on} cadres sur ${all} sont sur des mots` |
| `coords.yes` | string | Yes, they sit on the right words | Oui, ils sont sur les bons mots |
| `coords.needsFiles` | string | Add the documents these answers come from, so we can show them. | Ajoutez les documents d'où viennent ces réponses pour que nous puissions les afficher. |
| `coords.addDocuments` | string | Add the documents | Ajouter les documents |
| `lineage.none` | string | No example was made from another | Aucun exemple n'a été fait à partir d'un autre |
| `synth.single_hop` | string | Simple questions | Questions simples |
| `synth.multi_hop` | string | Questions across documents | Questions entre documents |
| `synth.not_found` | string | Questions with no answer | Questions sans réponse |
| `synth.conversation` | string | Conversations | Conversations |
| `candidates.generate` | string | Write examples for me | Écrire des exemples pour moi |
| `candidates.accept` | string | Accept | Accepter |
| `candidates.reject` | string | Reject | Rejeter |
| `candidates.edit` | string | Edit | Modifier |
| `candidates.variantOf` | (caseId: string, relation: string) | `Made from ${caseId} (${relation})` | `Fait à partir de ${caseId} (${relation})` |

### 7.4 Binding copy of `09-user-flows.md` §2 (overrides)

`09-user-flows.md` §2 fixes the EN and FR text of every string the walkthroughs check (copy ids `C-001`…`C-235`).
**Rule:** a key listed in the table below takes its EN and FR text verbatim from the named copy id of 09 §2 (the
part of a `·`-separated cell given by the position in brackets, 1-based); when §7.1–§7.3 or §7.5–§7.10 write another
text for that key, 09 wins. ICU placeholders of 09 become the function parameters of the key, in the order they
appear; `{n, plural, one {…} other {…}}` becomes `pl(n, …)`. Keys marked NEW are added by this table to the area
file named in brackets.

| Key | Copy id | Key | Copy id |
|---|---|---|---|
| `hub.title` | C-001 | `mock.reset` (07, banner) | C-002 |
| `expert.simple` / `expert.expert` | C-003 [1] / [2] | `hub.views.runs` … `hub.views.monitoring` | C-004 [1]…[5] |
| `hub.newDataset` NEW [hub] | C-005 | `hub.col.agent` … `hub.col.when` (agent, dataset, scope, verdict, passRate, cost, when) | C-006 [1]…[7] |
| `run.scope.quick` / `run.scope.full`, `toast.quickCheck` / `toast.fullRun` | C-007 [1] / [2] | `panel.title` | C-008 |
| `panel.evaluate` / `panel.seeAll` / `panel.tryChange` | C-009 [1]…[3] | `panel.noneLine` | C-010 |
| `panel.last` NEW (verdict: string, when: string) [hub] | C-011 | `toast.finished` (scope, pct: string) | C-012 |
| `toast.see` | C-013 | `datasets.facts` | C-014 (tag part omitted when the tag is '') |
| `review.chip` NEW [graders] | C-015 | `wizard.steps` (array of 5) | C-020 [1]…[5] |
| `wizard.next` / `wizard.back` | C-021 | `wizard.produces` NEW [wizard] | C-022 |
| `expect.kind.extraction` / `chart` / `contract` | C-023 / C-024 / C-025 | `wizard.uploadTile` / `wizard.sessionsTile` / `wizard.generateTile` | C-026 [1]…[3] |
| `coords.addDocuments` | C-027 | `wizard.addAnswers` NEW [wizard] | C-028 |
| `coords.question` | C-029 | `coords.pdf_points_bottom_left` … `coords.percent_top_left` | C-030 [1]…[4] |
| `coords.onText` (on, all) | C-031 | `coords.detected` | C-032 |
| `coords.yes` / `coords.noneFit` NEW | C-033 [1] / [2] | `coords.noneFitHelp` NEW | C-034 |
| `import.ready` NEW (n, p) [datasets] | C-035 | `import.commitShort` NEW [datasets] | C-036 |
| `wizard.checksTitle` | C-037 | `wizard.inferred` (type) | C-038 |
| `wizard.addCheck` NEW | C-039 | `graders.comingSoon` | C-040 |
| `wizard.calibrateTitle` / `wizard.calibrateLine` | C-041 / C-042 | `wizard.rated` (n) | C-043 |
| `review.good` / `review.bad` (aria) | C-044 | `wizard.noJudge` | C-045 |
| `wizard.variantsTitle` | C-046 | `wizard.variant.typo` … `distractor` | C-047 [1]…[5] |
| `wizard.variantsUnavailable` NEW | C-048 | `wizard.quick` / `wizard.full` | C-049 |
| `wizard.trialsLabel` | C-050 | `wizard.estimate` (minutes, cost, cases, k) | C-051 |
| `wizard.mde` (cases, mde) | C-052 | `wizard.start` | C-053 |
| `wizard.overBudget` (budget) | C-054 | `wizard.existingTile` (name) | C-055 |
| `dataset.tab.cases` … (cases, files, import, candidates (n), versions, lineage) | C-060 [1]…[6] | `cases.views.quick` (n) | C-061 |
| `cases.col.input` / `expected` / `tags` / `source` | C-062 | `cases.col.role` | C-063 |
| `role.train` / `role.dev` / `role.holdout` | C-064 | `source.manual` … (manual, import, feedback, session, synth, augment, simulate, metamorphic) | C-065 [1]…[8] |
| `files.col.file` / `kind` / `size` / `added` NEW | C-066 | `files.kind.document` … `client_answers` | C-067 |
| `files.captured` | C-068 | `files.add` (no parameter) / `files.capture` | C-069 [1] / [2] |
| `files.captureTitle` NEW | C-070 | `files.captureConsent` | C-071 |
| `files.captureButton` NEW | C-072 | `files.capturedToast` NEW (name) | C-073 |
| `candidates.accept` / `candidates.reject` | C-074 | `cases.needsExpectation` | C-075 |
| `versions.tagAs` NEW / `versions.tagBaseline` | C-076 | `candidates.variantOf` → replaced by `caseEditor.variantLine` NEW (parent, transform) | C-077 |
| `golden.open` NEW | C-078 | `golden.line` | C-079 |
| `golden.capture` / `golden.approve` | C-080 | `checklist.title` NEW | C-081 |
| `checklist.clausesTitle` / `fieldsTitle` / `forbiddenTitle` NEW / `styleTitle` NEW / `intentsTitle` | C-082 [1]…[5] | `checklist.addClause` / `addField` / `addForbidden` / `addIntent` NEW | C-083 |
| `checklist.fieldRow` NEW (name, path) | C-084 | `checklist.intentRow` NEW (tool, arg, path) | C-085 |
| `checklist.apply` | C-086 | `dataset.findGaps` | C-087 |
| `run.status.queued` … `budget_exceeded` (03 order) | C-100 [1]…[9] | `run.checking` (done, total, min) | C-101 |
| `run.checkingNoEta` (done, total) | C-102 | `run.spend` (spent, budget) | C-103 |
| `run.cancel` / `run.cancelAsk` + `run.cancelText` / `run.cancelYes` | C-104 [1] / [2] / [3] | `verdict.goodLine` (agent, pct, n, low, high) | C-105 |
| `verdict.badLine` (pct, bar) | C-106 | `verdict.unsureLine` (n, low, high) | C-107 |
| `verdict.goodTitle` / `badTitle` / `unsureTitle` | C-108 | `run.partialLine` (done, total) | C-109 |
| `run.section.checks` / `byTopic` / `byCheck` / `cost` / `failureGroups` / `cases` / `log` | C-110 [1]…[7] | `run.compareWith` / `run.rerun` / `wand.fixThis` / `run.exportJsonl` | C-111 [1]…[4] |
| `run.incomplete` | C-112 | `run.uncalibrated` | C-113 |
| `run.useWithCare` | C-114 | `run.calibrated` NEW | C-115 |
| `run.flaky` NEW (n) | C-116 | `run.agentErrors` (n, kinds) | C-117 |
| `error.kind.timeout` … `budget_cut` (six) | C-118 [1]…[6] | `cases.col.example` / `tags` / `result` / `score` / `time` / `cost` NEW | C-119 |
| `cases.passed` / `cases.failed` / `cases.errored` | C-120 | `run.costFacts` NEW (p50, p95, perCase) | C-121 |
| `fields.title` / `fields.col.correct` / `located` / `invented` | C-122 [1]…[4] | `fields.invented` NEW (n) | C-123 |
| `log.none` | C-124 | `run.fingerprintLine` NEW (version, fingerprint) | C-125 |
| `issues.none` / `issues.finding` | C-126 | `compare.notComparable` | C-127 |
| `drawer.expected` / `actual` / `checks` / `trace` / `intents` / `rating` | C-130 [1]…[6] | `drawer.try` (n) | C-131 |
| `fields.expectedBoxes` / `fields.agentBoxes` | C-132 | `fields.matches` / `near` / `wrongPlace` / `noBox` / `pageOnly` NEW | C-133 (and its IoU rule replaces `iouWord` of FE-018: `pageOnly` when the expected box is estimated) |
| `fields.line` NEW (field, expected, actual, boxWord) | C-134 | `chart.provenanceTitle` / `fromCitation` / `fromCalculate` / `fromNowhere` | C-135 (the three words take no parameter; the file and quote are drawn beside them) |
| `contract.match` / `contradicts` / `unknown` | C-136 (no count; the count is drawn in the badge after the word) | `contract.clause` NEW (clause, state) with states `present` / `missing` / `outOfOrder` | C-137 |
| `drawer.wouldHaveCalled` (tool, args) | C-138 | `drawer.fixtureMissing` NEW (tool) | C-139 |
| `expert.method.wilson` / `cluster_bootstrap` / `bootstrap` | C-140 / C-141 / C-142 | `drawer.comment` NEW / `drawer.makeCheck` / `drawer.send` | C-143 |
| `drawer.expired` (days) | C-144 | `drawer.sealed` | C-145 |
| `compare.baseline` / `compare.pickBaseline` NEW | C-150 | `compare.better` / `worse` / `flaky` / `same` (n) | C-151 |
| `compare.higherIsBetter` / `lowerIsBetter` | C-152 | `compare.views.compact` / `full` / `diff` | C-153 |
| `paired.betterLine` (better, worse, diff, low, high) | C-154 | `paired.worseLine` (worse, diff, low, high) | C-155 |
| `paired.zeroTolerance` NEW (count, checks) | C-156 | `paired.sameLine` (diff, low, high, margin) | C-157 |
| `paired.notWorseLine` (margin, diff, low, high) | C-158 | `paired.unsureLine` (better, worse, n, mde) | C-159 |
| `compare.warning.quick_check` … `partial_run` | C-160 … C-166 | `paired.possibleRegression` (margin) | C-167 |
| `expert.pairedStats` → replaced by `expert.compareStats` NEW (p, test, n) | C-168 | `compare.configTitle` (a, b) | C-169 |
| `wand.whyWorse` | C-170 | `align.agrees` (agree, n) | C-171 |
| `align.verdict.calibrated` / `use_with_care` / `uncalibrated` NEW | C-172 / C-173 / C-174 | `align.band.poor` … `almost_perfect` NEW | C-175 |
| `grader.tab.about` / `builder` / `align` NEW | C-176 | `align.measure` / `align.askWand` | C-177 |
| `review.progress` (done, total) | C-178 | `review.question` NEW / `review.good` / `review.bad` / `review.skip` | C-179 |
| `review.pairQuestion` NEW / `review.pickA` / `review.tie` / `review.pickB` | C-180 | `review.allDone` | C-181 |
| `review.shortcuts` | C-182 | `review.newQueue` NEW | C-183 |
| `monitor.days` (7, 30, 90 as three keys `monitor.range7` / `range30` / `range90`) | C-184 | `monitor.alertLine` (points, when) | C-185 |
| `monitor.mute` / `monitor.clear` / `monitor.openRun` NEW | C-186 | `monitor.state.firing` / `muted` / `ok` | C-187 |
| `toast.alert` (agent, points) | C-188 | `monitor.create` / `monitor.every` NEW / `monitor.alertWhen` NEW | C-189 |
| `play.check` / `play.save` / `play.discard` | C-190 | `play.unsaved` NEW | C-191 |
| `play.saved` (version) | C-192 | `play.discardTitle` NEW / `play.discardYes` NEW | C-193 |
| `wand.diagnoseTitle` / `wand.plain.diagnose` | C-200 [1] / [2] | `wand.cluster` NEW (name, size, share, hypothesis) | C-201 |
| `wand.confidence.low` / `medium` / `high` | C-202 | `wand.propose` NEW / `wand.seeEvidence` NEW | C-203 |
| `wand.target` (kind, ref, base) | C-204 | `wand.impactNone` | C-205 |
| `wand.impactQuick` (diff, low, high) | C-206 | `wand.impactConfirmed` (verdict, low, high) | C-207 |
| `wand.risk.judge_only_gain` … `same_family_judge` (`many_candidates` takes k) | C-208 | `wand.tried` NEW (k) | C-209 |
| `wand.corrected` (no parameter) | C-210 | `wand.tryIt` / `wand.confirm` / `wand.apply` / `wand.reject` | C-211 |
| `wand.looks` (left, budget) | C-212 | `wand.sessionBanner` NEW (spent, budget, left, budget2) | C-213 |
| `wand.status.draft` … `applied` | C-214 | `wand.applyIntro` / `wand.unseal` / `wand.spotChecked` / `wand.applyButton` NEW | C-215 [1]…[4] |
| `wand.applied` (version, parent) / `wand.undo` NEW | C-216 | `wand.rejectReason` NEW / `wand.reject` | C-217 |
| `wand.ladderHeld` NEW | C-218 | `wand.explainTitle` / `wand.plain.explain_regression` | C-219 |
| `wand.hypothesisLine` NEW (hunk, n, total) / `wand.tryUndo` NEW | C-220 | `wand.stopped` (reason) | C-221 |
| `wand.stop.session_budget` … `applied` | C-222 | `wand.restoreText` NEW (parent, next) / `wand.restore` NEW | C-223 |
| `expert.runStats` (value, low, high, method, n) | C-230 | `expert.reliability` NEW (k, value) | C-231 |
| `expert.diffLine` NEW (diff, low, high, low90, high90, test, p) | C-232 | `expert.yaml` / `expert.rawJson` / `run.downloadCsv` / `run.exportJson` | C-233 |
| `expert.test.mcnemar_exact` … `none` | C-234 | `run.exported` NEW (filename) | C-235 |

Consequences on earlier tasks (binding): the hub's primary button is `hub.newDataset` (C-005) and calls
`EvalsDesk.pickAgent()`; the coordinate step has a second button `coords.noneFit` that shows the line
`coords.noneFitHelp` and keeps the import disabled; the golden capture is also opened from the dataset cases'
row menu (`golden.open`, a `ui-dialog size="lg"` hosting `ak-wizard-golden` with `GoldenFacade` provided by
`DatasetPage` for that case); the capture is a `ui-dialog` (`files.captureTitle`) holding the consent checkbox and
`files.captureButton`, and a success toast `files.capturedToast`; Apply opens a dialog (`wand.applyIntro`,
`wand.unseal`, `wand.spotChecked`, `wand.applyButton`); after Apply the card shows `wand.applied` with `wand.undo`
asking `wand.restoreText`; the exported file name is `eval-run-${runId.slice(0, 8)}.jsonl` with toast `run.exported`.
Simple-view numbers follow 09 §0.3 (`+33 points`, whole percents); `eval-format.ts` gains
`pointsWord(diff: number, m): string` = sign + `Math.round(diff × 100)` + ` points` (EN) / ` points` (FR).

### 7.5 `messages.wizard.ts`, `messages.runs.ts`, `messages.case.ts`, `messages.compare.ts`, `messages.graders.ts`, `messages.wand.ts`

Every key named in FE-020…FE-055 and not in §7.1–§7.4 is listed here once (keys of §7.4 are not repeated).

| Key | Type | EN | FR |
|---|---|---|---|
| `wizard.loading` | string | Loading the agent | Chargement de l'agent |
| `wizard.agentMissing` | string | This agent is gone | Cet agent n'existe plus |
| `wizard.agentUnread` | string | This agent could not be read | Impossible de lire cet agent |
| `wizard.what` | string | evaluation | évaluation |
| `wizard.title` | string | Evaluate this agent | Évaluer cet agent |
| `wizard.stepsLabel` | string | Steps | Étapes |
| `wizard.name` | string | Name of these examples | Nom de ces exemples |
| `wizard.useSessions` | (n: number) | `Use ${n} ${pl(n, 'conversation', 'conversations')}` | `Utiliser ${n} ${pl(n, 'conversation', 'conversations')}` |
| `wizard.checksLine` | string | We picked checks that fit what this agent produces. Turn off the ones you do not need. | Nous avons choisi des vérifications adaptées à ce que produit cet agent. Désactivez celles dont vous n'avez pas besoin. |
| `wizard.suggesting` | string | Choosing the checks | Choix des vérifications |
| `wizard.extractionNote` | string | Field values and their place on the page are both checked. | La valeur des champs et leur place sur la page sont vérifiées toutes les deux. |
| `wizard.calibrateStart` | string | Show me 10 answers | Montrez-moi 10 réponses |
| `wizard.agreement` | (agree: number) | = `align.agrees(agree, 10)` | = `align.agrees(agree, 10)` |
| `wizard.variantsLine` | string | We also try your examples with small changes, to see whether the agent stays right. | Nous essayons aussi vos exemples avec de petits changements, pour voir si l'agent reste juste. |
| `wizard.generated` | (n: number) | `${n} examples written: review them on the examples page before they count.` | `${n} exemples rédigés : relisez-les sur la page des exemples avant qu'ils comptent.` |
| `golden.title` | string | Reference charts | Graphiques de référence |
| `golden.skip` | string | Skip | Passer |
| `golden.progress` | (done: number, total: number) | `${done} of ${total} approved` | `${done} sur ${total} approuvés` |
| `golden.chartType` | string | Chart type | Type de graphique |
| `checklist.worldTitle` | string | ERP records of each example | Enregistrements ERP de chaque exemple |
| `checklist.order` | string | Order matters | L'ordre compte |
| `checklist.intentsLine` | string | In tests, actions are never run: they are recorded and compared with this list. | En test, les actions ne sont jamais exécutées : elles sont enregistrées et comparées à cette liste. |
| `checklist.clauseName` / `checklist.clauseRubric` / `checklist.fieldName` / `checklist.erpPath` / `checklist.tool` / `checklist.argument` | string | Clause · What a good clause says · Field · ERP path · Action · Argument | Clause · Ce que dit une bonne clause · Champ · Chemin ERP · Action · Argument |
| `checklist.up` / `checklist.down` / `checklist.remove` | string | Move up · Move down · Remove | Monter · Descendre · Retirer |
| `run.what` | string | evaluation | évaluation |
| `run.loading` | string | Loading the evaluation | Chargement de l'évaluation |
| `run.missing` | string | This evaluation is gone | Cette évaluation n'existe plus |
| `run.unread` | string | This evaluation could not be read | Impossible de lire cette évaluation |
| `run.sections` | string | Parts of the evaluation | Parties de l'évaluation |
| `run.overview` | string | Overview | Vue d'ensemble |
| `run.passRate` | string | Good answers | Bonnes réponses |
| `run.running` | string | Running | En cours |
| `run.progress` | (done: number, total: number) | `${done} of ${total} answers checked` | `${done} réponses vérifiées sur ${total}` |
| `run.head` | (scope: string, k: number, version: number, dsVersion: number) | `${scope} · ${k} ${pl(k, 'try', 'tries')} per example · agent v${version} · examples v${dsVersion}` | `${scope} · ${k} ${pl(k, 'essai', 'essais')} par exemple · agent v${version} · exemples v${dsVersion}` |
| `run.headExpert` | (seed: number, deff: string, effN: string, mde: string) | `seed ${seed} · design effect ${deff} · effective n ${effN} · MDE ${mde} pts` | `graine ${seed} · effet de plan ${deff} · n effectif ${effN} · EMD ${mde} pts` |
| `run.templateDrift` | (version: number) | = 03 §8 `template_drift` EN | = 03 §8 `template_drift` FR |
| `run.budgetCut` | string | The budget was reached: the results are partial. | Le budget a été atteint : les résultats sont partiels. |
| `run.graderErrors` | (n: number) | `${n} ${pl(n, 'answer', 'answers')} could not be graded (left out, not counted as failures).` | `${n} ${pl(n, 'réponse', 'réponses')} n'ont pas pu être notées (écartées, non comptées comme échecs).` |
| `run.failedTitle` | string | The evaluation failed | L'évaluation a échoué |
| `run.failedLine` | (reason: string) | `Failed: ${reason}` | `Échec : ${reason}` |
| `run.notGating` | string | Shown, not used for the verdict | Affiché, non utilisé pour le verdict |
| `run.zeroTolerance` | string | Must never fail | Ne doit jamais échouer |
| `run.ciLabel` | (pct: number, low: number, high: number) | `${pct}%, likely between ${low}% and ${high}%` | `${pct} %, probablement entre ${low} % et ${high} %` |
| `run.metricExpert` | (value: string, low: string, high: string, method: string, n: number, missing: string, kappa: string) | `${value} [${low}, ${high}] ${method}, n=${n}, missing ${missing}` + (kappa ? `, κ = ${kappa}` : '') | `${value} [${low}, ${high}] ${method}, n=${n}, manquant ${missing}` + (kappa ? `, κ = ${kappa}` : '') |
| `run.metrics` | string | = C-110 [1] | = C-110 [1] |
| `run.breakdown` | string | = C-110 [2] | = C-110 [2] |
| `run.noBreakdown` | string | No topic or check to split by | Aucun thème ou vérification pour répartir |
| `run.p50` / `run.p95` / `run.perCase` / `run.total` | (value: string) | `Median ${v}` · `Slowest 5% ${v}` · `${v} per example` · `${v} in all` | `Médiane ${v}` · `5 % les plus lents ${v}` · `${v} par exemple` · `${v} au total` |
| `run.openDataset` | string | Open the examples | Ouvrir les exemples |
| `run.etaLeft` | (min: number) | `about ${min} min left` | `environ ${min} min restantes` |
| `next.compare` | string | Compare with another version | Comparer avec une autre version |
| `next.fixThis` | string | See what failed | Voir ce qui a échoué |
| `next.runFull` | string | Run the full check | Lancer la vérification complète |
| `next.moreExamples` | string | Add examples | Ajouter des exemples |
| `verdict.noCluster` | string | not grouped yet | pas encore regroupé |
| `paired.improved` … `paired.inconclusive` | string | D-040 EN words | D-040 FR words |
| `paired.quickLine` | string | = C-160 | = C-160 |
| `cases.checksCount` | (ok: number, ko: number) | `✓ ${ok} · ✗ ${ko}` | `✓ ${ok} · ✗ ${ko}` |
| `cases.noTrials` | string | No answer yet | Aucune réponse pour l'instant |
| `cases.trialsUnread` | string | The answers could not be read | Impossible de lire les réponses |
| `cases.noTrialMatches` | string | No answer matches | Aucune réponse ne correspond |
| `cases.outcome.all` / `passed` / `failed` | string | All · Passed · Failed | Toutes · Réussies · Échouées |
| `checks.skipped` | string | Not graded: the answer was not valid | Non noté : la réponse n'était pas valide |
| `checks.byPerson` | (who: string) | `Rated by ${who}` | `Noté par ${who}` |
| `drawer.title` | (caseId: string) | `Example ${caseId}` | `Exemple ${caseId}` |
| `drawer.tries` | string | Tries | Essais |
| `drawer.intentsLine` | string | In tests the agent cannot change anything: these actions were recorded, not executed. | En test, l'agent ne peut rien modifier : ces actions ont été enregistrées, pas exécutées. |
| `drawer.thanks` | string | Rating saved | Note enregistrée |
| `fields.summary` | (p: number, r: number, f: number) | `Precision ${p}% · recall ${r}% · F1 ${f}%` | `Précision ${p} % · rappel ${r} % · F1 ${f} %` |
| `fields.correct` / `fields.wrong` / `fields.missing` / `fields.hallucinated` | string | correct · wrong · missing · invented | correct · faux · manquant · inventé |
| `fields.correctShare` / `fields.locatedShare` | (pct: number) | `${pct}%` | `${pct} %` |
| `fields.estimatedNote` | string | This page has no text layer: its boxes are graded at page level only. | Cette page n'a pas de couche texte : ses cadres sont notés au niveau de la page. |
| `chart.valid` | string | The chart can be drawn | Le graphique peut être dessiné |
| `chart.invalid` | (reasons: string) | `The chart cannot be drawn: ${reasons}` | `Le graphique ne peut pas être dessiné : ${reasons}` |
| `contract.metamorphic` | (relation: string, transform: string) | = C-077 with parent = relation, transform | = C-077 |
| `compare.close` | string | Back to the evaluation | Retour à l'évaluation |
| `compare.choice` | (version: number, scope: string, when: string) | `v${version} · ${scope} · ${when}` | `v${version} · ${scope} · ${when}` |
| `compare.direction` | string | Direction | Sens |
| `compare.before` / `compare.after` | string | Before · After | Avant · Après |
| `compare.openToRead` | string | Open to read | Ouvrir pour lire |
| `compare.notPaired` | (n: number) | `${n} ${pl(n, 'example was', 'examples were')} in one run only` | `${n} ${pl(n, "exemple n'était", "exemples n'étaient")} que dans une évaluation` |
| `compare.noMetadata` | string | No extra information to split by | Aucune information en plus pour répartir |
| `compare.byMetadata` | string | By information | Par information |
| `diff.added` / `diff.removed` / `diff.changed` | string | added · removed · changed | ajouté · retiré · modifié |
| `play.instructions` | string | Instructions | Instructions |
| `play.model` / `play.dataset` | string | Model · Examples | Modèle · Exemples |
| `play.templateModel` | string | The template's model | Le modèle du gabarit |
| `play.empty` | string | Change something and run a quick check | Modifiez quelque chose et lancez une vérification rapide |
| `play.noBaseline` | string | This agent has no finished evaluation on these examples yet: no comparison. | Cet agent n'a pas encore d'évaluation terminée sur ces exemples : pas de comparaison. |
| `play.saveTitle` / `play.saveText` | string | Save as a new version? · The agent will run with this draft from now on. | Enregistrer comme nouvelle version ? · L'agent fonctionnera désormais avec ce brouillon. |
| `grader.layer.L1` / `L2` / `L3` | string | Is it valid? · Is it right? · Is it good? (reviewer-AI) | Est-ce valide ? · Est-ce juste ? · Est-ce bon ? (correcteur IA) |
| `grader.usedBy` | string | Used by | Utilisée par |
| `builder.badVariable` | (name: string) | = 03 §6 `evals.judge_template_invalid` EN | = FR |
| `builder.tryOnFive` | string | Try on 5 examples | Essayer sur 5 exemples |
| `builder.criteria` / `builder.examples` / `builder.scale` / `builder.threshold` / `builder.template` | string | Criteria · Examples · Scale · Pass mark · Instructions to the reviewer-AI | Critères · Exemples · Échelle · Seuil · Consignes au correcteur IA |
| `align.noLabelsYet` | string | No ratings yet: rate answers in the drawer or a review queue | Aucune note pour l'instant : notez des réponses dans le volet ou une file de relecture |
| `align.needLabels` | (min: number, n: number) | = 03 §6 `evals.wand_too_few_labels` | = FR |
| `align.proposed` | (before: string, after: string) | `Proposed rubric: agreement ${before} → ${after}` | `Grille proposée : accord ${before} → ${after}` |
| `align.adopt` | string | Save as new reviewer-AI version | Enregistrer comme nouvelle version du correcteur IA |
| `align.rebaseline` | string | = C-163 | = C-163 |
| `align.kappaLine` | (band: string) | `Agreement: ${band}` | `Accord : ${band}` |
| `monitor.off` | string | Monitoring is not turned on for this deployment | Le suivi n'est pas activé pour ce déploiement |
| `monitor.noPoints` | string | No check has run yet | Aucune vérification n'a encore eu lieu |
| `issues.failed` / `issues.find` | string | The failures could not be grouped · Group the failures | Les échecs n'ont pas pu être regroupés · Regrouper les échecs |
| `issues.share` | (pct: number, size: number) | `${pct}% of failures · ${size} ${pl(size, 'answer', 'answers')}` | `${pct} % des échecs · ${size} ${pl(size, 'réponse', 'réponses')}` |
| `issues.severity.low` / `medium` / `high` | string | minor · notable · serious | mineur · notable · sérieux |
| `issues.status.new` / `persisting` / `fixed` | string | new · still there · fixed | nouveau · persistant · corrigé |
| `wand.thinking` | string | Reading the answers… | Lecture des réponses… |
| `wand.nothingFound` | string | Nothing to group: every answer passed | Rien à regrouper : toutes les réponses ont réussi |
| `wand.budget` | (spent: string, budget: string) | `${spent} of ${budget} spent` | `${spent} dépensés sur ${budget}` |
| `wand.likelyCause` | string | Likely cause: | Cause probable : |
| `wand.evidence` | (caseId: string) | `Example ${caseId}` | `Exemple ${caseId}` |
| `wand.confirmed` / `wand.hypothesis` | string | Confirmed by the test · Not tested yet | Confirmé par le test · Pas encore testé |
| `wand.notConfirmed` | string | not yet confirmed on final exam | pas encore confirmé à l'examen final |
| `wand.confirmLooks` | (left: number, budget: number) | `Confirm on final exam (${left} of ${budget} left)` | `Confirmer à l'examen final (${left} sur ${budget} restantes)` |
| `wand.lookResult` | (verdict: string, low: string, high: string) | = C-207 | = C-207 |
| `wand.unsealTitle` / `wand.unsealText` (left: number) | — | `See the final-exam answers?` · `This uses 1 final-exam check (${left} left).` | `Voir les réponses de l'examen final ?` · `Cela utilise 1 vérification de l'examen final (${left} restantes).` |
| `wand.rollback` | string | = C-216 [2] | = C-216 [2] |
| `wand.next.propose_edit` / `find_gaps` / `align_judge` / `structural` | string | Propose fix · Find gaps · Align judge · Suggest changes | Proposer une correction · Trouver les manques · Aligner le correcteur · Suggérer des changements |
| `wand.plain.propose_edit` / `find_gaps` / `align_judge` / `structural` | string | Part F §5 sentences 2–6 (EN), FR translation: "Nous rédigeons quelques petites modifications…", "Nous suggérons de nouvelles questions…", "Le correcteur automatique n'est pas toujours d'accord…", "Nous vérifions si un modèle moins cher ou plus fort…" (each the full Part F §5 sentence) | as left |
| `wand.gapsTitle` / `wand.alignTitle` / `wand.structuralTitle` | string | Find gaps · Align the reviewer-AI · Suggest changes | Trouver les manques · Aligner le correcteur IA · Suggérer des changements |
| `wand.hunk` | (path: string) | `Change in ${path}` | `Changement dans ${path}` |
| `wand.explains` | (n: number, total: number) | = C-220 [2] | = C-220 [2] |
| `wand.share` | (pct: number, size: number) | = C-201 parts 2–3 | = C-201 |
| `wand.component.instruction` / `skill` / `tool` / `source` / `model` | string | instructions · a skill · a tool · a source · the model | instructions · une compétence · un outil · une source · le modèle |

### 7.6 Error words (`messages.runs.ts`, used by `error-words.ts`)

| Key | EN line | EN action | FR line | FR action |
|---|---|---|---|---|
| `error.timeout` | The answer took longer than 5 minutes. | Try a smaller question or a faster model. | La réponse a pris plus de 5 minutes. | Essayez une question plus courte ou un modèle plus rapide. |
| `error.model_error` | The AI model returned an error. | Run again; if it repeats, check the model. | Le modèle IA a renvoyé une erreur. | Relancez ; si cela se répète, vérifiez le modèle. |
| `error.tool_error` | A tool failed while answering. | Open the steps to see which tool. | Un outil a échoué pendant la réponse. | Ouvrez les étapes pour voir lequel. |
| `error.max_llm_calls` | The agent made too many AI calls. | Simplify the instructions or the task. | L'agent a fait trop d'appels IA. | Simplifiez les instructions ou la tâche. |
| `error.cancelled` | The evaluation was cancelled before this answer. | Run again to check it. | L'évaluation a été annulée avant cette réponse. | Relancez pour la vérifier. |
| `error.budget_cut` | The budget was reached before this answer. | Raise the budget or use a quick check. | Le budget a été atteint avant cette réponse. | Augmentez le budget ou faites une vérification rapide. |
| `error.judge_unavailable` | The reviewer-AI could not answer: this grade is left out, not counted as a failure. | Run again later. | Le correcteur IA n'a pas pu répondre : cette note est écartée, non comptée comme un échec. | Relancez plus tard. |
| `error.bad_output` | The answer could not be read by this check. | Look at the raw answer. | La réponse n'a pas pu être lue par cette vérification. | Regardez la réponse brute. |
| `error.grader_bug` | This check failed on our side. | Report it; the grade is left out. | Cette vérification a échoué de notre côté. | Signalez-le ; la note est écartée. |

### 7.7 Run-log lines (`messages.log.ts`)

`log.<code>` for each code of 03 §8 is a function of the params named there, in that order, whose EN and FR text is
the 03 §8 text with each ICU plural written with `pl` and `{fingerprint}` already shortened (D-033). Example:
`log.run_prepared(version: number, fingerprint: string, shards: number)` → EN
`` `Started on v${version} (fingerprint ${fingerprint}) · ${shards} ${pl(shards, 'batch', 'batches')}` ``.
`log.none` = C-124, `log.unread` EN "The run log could not be read" / FR "Impossible de lire le journal".

### 7.8 `RV/i18n/messages.ts` (review lib)

Keys: `review.title` (= C-015), `review.progress`, `review.question`, `review.pairQuestion`, `review.good`,
`review.bad`, `review.skip`, `review.pickA`, `review.tie`, `review.pickB`, `review.allDone`, `review.shortcuts`,
`review.newQueue`, `review.rubric` (EN "What counts as good" / FR "Ce qui compte comme bon"), `review.answerA` (EN
"Answer A" / FR "Réponse A"), `review.answerB` ("Answer B" / "Réponse B"), `review.comment` (= C-143 [1]),
`review.makeCheck` (= C-143 [2]), `review.reserved` (= 03 §6 `evals.item_reserved`), `review.unread` and
`review.noneTitle` (as §7.2). Texts from §7.4 where a copy id exists.

---

## 8. Chart builders

All in `EV/model/`, pure, `import type` only; each returns `JSON.stringify(option)` or `''` when there is no data;
never sets `title`; axis names and tooltips use words from `m`. `c` is `ChartColors`. Grid for every non-spark chart:
`{ left: 8, right: 16, top: 16, bottom: 8, containLabel: true }`.

### 8.1 `breakdown-bars.ts` — `breakdownOption(rows: readonly EvalBreakdown[], c: ChartColors, m: EvalsMessages): string`

`''` when `rows.length === 0`. Rows sorted by `estimate.value` descending; category label
`${label} (n=${cases})`. The interval is drawn as two stacked bars (a custom `renderItem` cannot travel as JSON):
```ts
{
  grid, tooltip: { trigger: 'axis' },
  xAxis: { type: 'value', min: 0, max: 1 },
  yAxis: { type: 'category', inverse: true, data: ['Pricing (n=14)', …] },
  series: [
    { type: 'bar', name: m.run.passRate, barGap: '-100%', data: [{ value: 0.84, itemStyle: { color: c.series[0] } }, …] },
    { type: 'bar', stack: 'ci', silent: true, itemStyle: { color: 'transparent' }, data: lows },
    { type: 'bar', stack: 'ci', silent: true, barWidth: 2, itemStyle: { color: c.text }, data: highs.map((h, i) => h - lows[i]) },
  ],
}
```
Spec: three series; `series[1].data[i] === low`; `series[1].data[i] + series[2].data[i]` equals `high` (toBeCloseTo 10);
sorted order; `''` for `[]`.

### 8.2 `confusion-heatmap.ts` — `confusionOption(cm: EvalConfusionMatrix, c, m): string`

`''` when `labels.length === 0`. Cell value = row-normalised share `counts[i][j] / Σ_j counts[i][j]` (0 when the row
sums to 0), rounded to 3 decimals; label shows `Math.round(v × 100) + '%'` as a string in `data[k][3]`.
```ts
{
  grid, tooltip: { position: 'top' },
  xAxis: { type: 'category', name: m.run.predictedAxis, data: labels },
  yAxis: { type: 'category', name: m.run.expectedAxis, data: labels, inverse: true },
  visualMap: { min: 0, max: 1, show: false, inRange: { color: c.sequential } },
  series: [{ type: 'heatmap', data: [[j, i, share, '84%'], …], label: { show: true, formatter: '{@[3]}' } }],
}
```
(`run.predictedAxis` EN "What the agent said" / FR "Ce qu'a dit l'agent"; `run.expectedAxis` EN "What was expected" /
FR "Ce qui était attendu".) Spec: rows sum to 1; an empty row gives zeros; label of 0.8421 is `84%`.

### 8.3 `latency-histogram.ts` — `latencyOption(cost: EvalCostSummary, c, m): string`

`''` when `latencyHistogram.counts` sums to 0. Bin label `${edges[i].toFixed(1)}–${edges[i+1].toFixed(1)} s`.
```ts
{ grid, tooltip: { trigger: 'axis' },
  xAxis: { type: 'category', data: binLabels }, yAxis: { type: 'value', minInterval: 1 },
  series: [{ type: 'bar', data: counts, itemStyle: { color: c.series[0] },
    markLine: { symbol: 'none', data: [{ xAxis: binOf(p50), name: m.run.p50Mark }, { xAxis: binOf(p95), name: m.run.p95Mark }] } }] }
```
`binOf(v)` = the label of the bin with `edges[i] ≤ v < edges[i+1]` (the last bin includes its upper edge). Also
exported: `binsOf(values: readonly number[], n: number): EvalHistogram` (equal width between min and max; one bin
when min = max). Spec: bins sum to n; p50 mark in the right bin; `''` for zero counts.

### 8.4 `forest-plot.ts` — `forestOption(primary: EvalPairedVerdict, metrics: readonly EvalMetricComparison[], c, m): string`

Rows: the primary first (name `m.run.passRate` when `metric === 'pass_rate'`), then each metric with status not
`not_comparable`. Colour: `diff.low > 0` → `c.good`; `diff.high < 0` → `c.bad`; else `c.neutral`. Values in points
(× 100, one decimal).
```ts
{ grid, tooltip: { trigger: 'item' },
  xAxis: { type: 'value', name: m.compare.pointsAxis },          // EN "Change in points" / FR "Écart en points"
  yAxis: { type: 'category', inverse: true, data: names },
  series: [
    { type: 'scatter', symbolSize: 10, data: [{ value: [diffPts, i], itemStyle: { color } }, …],
      markLine: { symbol: 'none', silent: true, lineStyle: { color: c.neutral, type: 'dashed' }, data: [{ xAxis: 0 }] } },
    { type: 'lines', coordinateSystem: 'cartesian2d', data: [{ coords: [[lowPts, i], [highPts, i]], lineStyle: { color, width: 2 } }, …] },
  ] }
```
Spec: a row whose CI is above 0 is green, below red, crossing grey; the line endpoints equal `[low×100, high×100]`;
the 0 markLine exists; `''` is never returned (the primary always exists).

### 8.5 `trend-line.ts` — `trendOption(series: EvalMonitorSeries, c, m, opts?: { spark?: boolean; threshold?: number | null }): string`

`''` when fewer than 2 points. x = `when(at)` short date; band = two stacked lines: base `low` (transparent, no area)
and span `high − low` with `areaStyle: { color: c.series[0], opacity: 0.15 }`, `stack: 'band'`, `lineStyle: { opacity: 0 }`.
```ts
{ grid: spark ? { left: 0, right: 0, top: 2, bottom: 2 } : grid,
  tooltip: spark ? undefined : { trigger: 'axis' },
  xAxis: { type: 'category', show: !spark, data: dates, boundaryGap: false },
  yAxis: { type: 'value', show: !spark, min: 0, max: 1 },
  series: [
    { type: 'line', stack: 'band', symbol: 'none', lineStyle: { opacity: 0 }, data: lows },
    { type: 'line', stack: 'band', symbol: 'none', lineStyle: { opacity: 0 }, areaStyle: { color: c.series[0], opacity: 0.15 }, data: spans },
    { type: 'line', name: m.run.passRate, symbol: spark ? 'none' : 'circle', itemStyle: { color: c.series[0] }, data: values,
      markLine: threshold == null ? undefined : { symbol: 'none', data: [{ yAxis: threshold }] } },
  ] }
```
`undefined` keys are dropped by `JSON.stringify`. Spec: spark has no axes shown and height-independent grid;
`lows[i] + spans[i] === high[i]`; threshold line present only when given; one point → `''`.

### 8.6 `metadata-bars.ts` — `byMetadataOption(rows: readonly EvalCompareRow[], key: string, c, m): string`

Groups rows by `String(metadata[key] ?? m.compare.noValue)` (EN "(none)" / FR "(aucune)"); per group pass rate of
A = mean of `a.passRate` over rows with `a`, same for B. `''` when `key` is '' or no row has the key.
```ts
{ grid, tooltip: { trigger: 'axis' }, legend: { top: 0 },
  xAxis: { type: 'category', data: groups }, yAxis: { type: 'value', min: 0, max: 1 },
  series: [{ type: 'bar', name: m.compare.before, data: aRates, itemStyle: { color: c.neutral } },
           { type: 'bar', name: m.compare.after, data: bRates, itemStyle: { color: c.series[0] } }] }
```

### 8.7 `expected-chart.ts` — `expectedChartOption(e: EvalChartExpectation, c): string`

Categories = `e.xOrder` when given, else the union of the series' keys in first-seen order. Chart type `pie` →
`{ series: [{ type: 'pie', data: categories.map((k) => ({ name: k, value: series[0].data[k] ?? 0 })) }] }`; any
other type (`bar`, `line`, `scatter`, and every `equivalentTypes` member) →
```ts
{ grid, tooltip: { trigger: 'axis' }, legend: { top: 0 }, color: c.series,
  xAxis: { type: 'category', data: categories }, yAxis: { type: 'value', name: e.unit ?? '' },
  series: e.series.map((s) => ({ type: chartType, name: s.name, data: categories.map((k) => s.data[k] ?? null) })) }
```

### 8.8 `golden.ts` — `goldenOption(rows: readonly FigureRow[], chartType: string, c): string`

Builds an `EvalChartExpectation` with `chartExpectationOf(rows, chartType)` and returns
`expectedChartOption(that, c)`; `''` when `rows` is empty.

### 8.9 `cost-accuracy.ts` — `costAccuracyOption(points: readonly { name: string; usd: number; passRate: number; low: number; high: number; current: boolean }[], c, m): string`

(P3, structural suggestions.) `''` when empty.
```ts
{ grid, tooltip: { trigger: 'item' },
  xAxis: { type: 'value', name: m.wand.costAxis },      // EN "Cost per example ($)" / FR "Coût par exemple ($)"
  yAxis: { type: 'value', name: m.run.passRate, min: 0, max: 1 },
  series: [{ type: 'scatter', symbolSize: 12, data: points.map((p) => ({ name: p.name, value: [p.usd, p.passRate], itemStyle: { color: p.current ? c.neutral : c.series[0] } })) },
           { type: 'lines', coordinateSystem: 'cartesian2d', data: points.map((p) => ({ coords: [[p.usd, p.low], [p.usd, p.high]] })) }] }
```

Every builder spec also asserts `JSON.parse(result)` succeeds and contains no `title` key.

---

## 9. Gates checklist per task family

| Family | Before marking done |
|---|---|
| Toolkit models, clients, facades (FE-001…FE-009) | `make front-check`; `make docs-check` once the backend models exist (`0 differ`) |
| `@copilot/ui` pieces (FE-011…FE-015) | ≤ 120 lines each, injects nothing but the allowed tokens, a story each, `make front-copilot-check`, `make front-storybook` shows them |
| Widgets (FE-016) | `make front-copilot-check` |
| Feature facades and components (FE-010, FE-017…FE-057) | components ≤ 120 lines, no input/output/effect/subscribe; facades ≤ 300 lines (split by region when close: e.g. `run-page.facade.ts` → move the words to `EV/model/run-words.ts`); every message key in EN and FR (`messages.spec.ts`); no literal word (`check_templates.py`); `make front-copilot-check` |
| Flows | with the mock (07) running, the walkthroughs of `09-user-flows.md` for the task's flows pass |
| Phase end | P2: FE-041 smoke; P3: FE-057 smoke |
