# 07 — The clickable mock (frontend only)

The mock lets reviewers walk every eval screen of `06-frontend-tasks.md` in the real Angular app before any backend
work (Part K, D-240…D-250). Only the **data source** is fake: an HTTP interceptor answers the eval routes from an
in-memory server seeded with typed fixtures, and a timer stream stands in for live progress. Everything else is the
real feature code of 06.

The demo data contract is `09-user-flows.md` §1: this file's fixtures reproduce its per-case outcomes exactly, and
the summaries, intervals and verdicts are **computed** at seed time by `mock-stats.ts` with the real formulas
(D-247). §F.12 lists the numbers the computation gives; where they differ from a figure printed in 09 §1.3, the
difference is listed there (it comes from 09, not from the outcomes).

Contents:

- §0 Conventions (lib, marker, task ↔ Part K numbering, commands)
- §1 Tasks MK-001 … MK-016
- §2 Router table: one handler per endpoint of 03 §5
- §3 Mock state, localStorage, reset
- §4 Mock runner: timings and scenarios
- §5 Mock stats: the exact procedures
- §6 Touchpoints and the marker spec
- §F Fixtures (agents, versions, datasets, cases, files, graders, judges, runs, trials, scores, turns, logs, wand,
  review, monitor) and the expected numbers
- §G Sample files: the generation script
- §R Removal table per backend milestone

---

## 0. Conventions

- Root `F/` = `examples/frontend/`. The mock lib is `F/libs/copilot/core/data-evals-mock/` (`MK/` below), package
  `@copilot/data-evals-mock`, tags `scope:copilot`, `type:data` (a data lib may use `HttpClient`, D-242).
- **Marker (D-241).** Every file of `MK/` and every touchpoint outside it carries, as its first comment line:
  ```ts
  // MOCK(eval-studio): <what is faked>. Remove when <real backend piece> is live — plan Part K, task K-<n>.
  ```
  HTML touchpoints use `<!-- MOCK(eval-studio): … -->` with the same words; JSON files cannot hold a comment and none
  is a touchpoint. The `<n>` is the Part K task that introduced the piece (table below), not the MK number.
- **MK ↔ Part K.**

| Part K task | MK tasks | Review checkpoint (Part K §K5) |
|---|---|---|
| K-2 | MK-001 … MK-012 | the demo agents appear; the Evaluations rail item shows |
| K-3 | (06 FE-010 … FE-019) | Storybook walkthrough |
| K-4 | MK-013 (Flow 1 extras) | 09 F1 green |
| K-5 | MK-014 (Flow 2 extras) | 09 F2, F9 green |
| K-6 | MK-015 (Flow 3, compare, playground) | 09 F3 parts A–D, F4, F8, F11 green |
| K-7 | MK-016 (review, graders, monitoring) | 09 F5, F6, F7 green |
| K-8 | (wand handlers of MK-005, fixtures §F.8) | 09 F3 part E green |
| K-9 | — | 09 F10 green, all flows green |

- **Commands.** One spec: `cd F && yarn jest -c libs/copilot/jest.config.ts libs/copilot/core/data-evals-mock`.
  Gates: `make front-copilot-check`. Sample files: `node libs/copilot/core/data-evals-mock/scripts/make-samples.mjs`.
- **File rules.** ≤ 300 lines per file, ≤ 60 lines per function (eslint, also for the mock lib); fixture files that
  hold long base64 strings keep each string on one line (`max-len` ignores strings).
- Every fixture is typed against the real `Eval*` interfaces imported from `@mca/ai-toolkit/backend` (D-250): a type
  error is a contract drift.

---

## 1. Tasks

### MK-001 — Scaffold the mock lib, its alias and the environment flag (K-2)

- **Depends on:** 06 FE-001…FE-009.
- **Files:**
  - `MK/../project.json` i.e. `libs/copilot/core/data-evals-mock/project.json`:
    ```json
    {
      "name": "copilot-data-evals-mock",
      "$schema": "../../../../node_modules/nx/schemas/project-schema.json",
      "sourceRoot": "libs/copilot/core/data-evals-mock/src",
      "projectType": "library",
      "tags": ["scope:copilot", "type:data"],
      "targets": {}
    }
    ```
  - `libs/copilot/core/data-evals-mock/src/index.ts`:
    ```ts
    // MOCK(eval-studio): the whole evals data source. Remove when the evals backend is live — plan Part K, task K-2.
    export * from './lib/provide-evals-mock';
    export * from './lib/evals-mock.interceptor';
    export { MockState } from './lib/mock-state';
    ```
  - `tsconfig.base.json` → `paths`, after `@copilot/data-desk`:
    `"@copilot/data-evals-mock": ["./libs/copilot/core/data-evals-mock/src/index.ts"],` — touchpoint 3. JSON holds
    no comment: the marker spec lists this file by its alias line instead (§6).
  - `apps/copilot/src/environments/environment.ts` (touchpoint 2):
    ```ts
    export const environment = {
      production: false,
      /** Proxied by src/proxy.conf.js → http://localhost:8003/v1 */
      apiBase: '/api/copilot',
      // MOCK(eval-studio): the evals pages read demo data. Remove when the evals backend is live — plan Part K, task K-2.
      evalsMock: true,
    };
    ```
    `environment.prod.ts` is not changed (D-243).
- **Acceptance:** `yarn tsc -p libs/copilot/tsconfig.lib.json --noEmit`.

### MK-002 — Demo banner widget and its reset button (K-2)

- **Files:**
  - `WG/eval-demo-banner/eval-demo-banner.ts` (`F/libs/copilot/ui/widgets/src/lib/eval-demo-banner/`), touchpoint 4:
    ```ts
    // MOCK(eval-studio): demo banner. Remove when the evals backend is live — plan Part K, task K-2.
    import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
    import { NgIcon } from '@ng-icons/core';
    import { EVALS_DEMO } from '@copilot/core';
    import { MockState } from '@copilot/data-evals-mock';
    import { ButtonDirective, localized } from '@copilot/ui';

    const EN = { banner: 'Demo data — nothing here is real', reset: 'Reset demo data' };
    const FR = { banner: 'Données de démonstration — rien n\'est réel ici', reset: 'Réinitialiser les données de démo' };

    /** A line on every eval page while the evals read demo data (D-249); nothing when they do not. */
    @Component({
      selector: 'ak-eval-demo-banner',
      changeDetection: ChangeDetectionStrategy.OnPush,
      imports: [ButtonDirective, NgIcon],
      template: `@if (demo) {
        <div class="ui-demo-banner" role="note" data-demo-banner>
          <ng-icon name="lucideTriangleAlert" aria-hidden="true" /><span>{{ m().banner }}</span>
          <button type="button" uiButton="ghost" size="sm" (click)="reset()">{{ m().reset }}</button>
        </div>
      }`,
    })
    export class EvalDemoBanner {
      protected readonly demo = inject(EVALS_DEMO);
      private readonly state = inject(MockState, { optional: true });
      protected readonly m = localized({ en: EN, fr: FR });
      /** Reseed the fixtures and reload, so every facade reads them again (D-244). */
      protected reset(): void { this.state?.reset(); location.reload(); }
    }
    ```
    The words live in the file (not in a message set) so the widget's message files carry no mock key; the texts are
    D-249 and 09 C-002. `check_templates.py` reads no TS constant, only the template, which holds no literal.
  - `WG/../index.ts` (`F/libs/copilot/ui/widgets/src/index.ts`) gains, as its last two lines (touchpoint 4):
    ```ts
    // MOCK(eval-studio): demo banner. Remove when the evals backend is live — plan Part K, task K-2.
    export * from './lib/eval-demo-banner/eval-demo-banner';
    ```
  - A widget may import a data lib (`type:widget` → `type:data`, `eslint.config.mjs`): the banner imports `MockState`
    from the mock lib, optionally injected, so no third permanent seam exists (D-242 names exactly two).
  - Style: `F/libs/copilot/ui/ui/src/styles/components/evaluation.css` gains `.ui-demo-banner` (flex row, gap 8px,
    padding 6px 12px, `background: color-mix(in oklab, var(--warning) 15%, transparent)`, border-radius
    `var(--radius)`), one declaration per line. This CSS rule stays after the mock goes only if 06 reuses it; it is
    removed with the banner (§R).
- **Tests:** `WG/eval-demo-banner/eval-demo-banner.spec.ts` (marked): `it('says demo data when the demo is on')`;
  `it('is empty when the demo is off')`; `it('resets on the button')` (a `MockState` stub whose `reset` is a jest fn;
  `location.reload` replaced with `jest.spyOn(window, 'location', 'get')` returning `{ reload: jest.fn() }`).

### MK-003 — Mock state (K-2)

- **File:** `MK/mock-state.ts` (`MK/` = `libs/copilot/core/data-evals-mock/src/lib/`). Shape and behaviour: §3.
- **Tests:** `MK/mock-state.spec.ts`: `it('seeds the fixtures when storage is empty')`; `it('keeps changes across a reload')`
  (write, construct a new state over the same storage, read back); `it('reseeds on reset')`; `it('reseeds when the stored version differs')`;
  `it('works without storage')` (a storage that throws → in-memory only).

### MK-004 — Interceptor (K-2)

- **File:** `MK/evals-mock.interceptor.ts`:
  ```ts
  // MOCK(eval-studio): answers the eval routes from the mock server. Remove when the evals backend is live — plan Part K, task K-2.
  export const evalsMockInterceptor: HttpInterceptorFn = (request, next) => {
    const server = inject(MockEvalServer);
    const answer = server.answer(request);          // null when no route of §2 matches
    if (answer === null) return next(request);      // unknown paths go to the real backend (D-245)
    return answer.pipe(delay(server.latency()));
  };
  ```
  `MockEvalServer.answer(request)` (MK-005) strips `API_BASE` (`/api/copilot`) from `request.url`, parses the query,
  and when the query holds `mockFail=1` returns `throwError(() => new HttpErrorResponse({ status: 500, error: { detail: 'mock failure', code: 'evals.mock_failure' }, url }))`
  for any matched route (D-245). `latency()` = `150 + Math.floor(rng() * 451)` with `rng` = `mulberry32(0)` created
  once per server instance (D-245, §5.1).
  A handler's result is `{ status, body }`; the interceptor turns 2xx into `of(new HttpResponse({ status, body, headers }))`
  (headers `X-Next-Cursor` / `X-Total-Count` for paged routes) and 4xx into an `HttpErrorResponse` with
  `error: { detail, code, fields }` where `detail` is the EN sentence of 03 §6 with its fields substituted.
- **Tests:** `MK/evals-mock.interceptor.spec.ts`: `it('answers a known route after 150–600 ms')` (fake timers);
  `it('forwards an unknown route')`; `it('fails on mockFail=1')`; `it('writes the paging headers')`.

### MK-005 — Mock server router (K-2, handlers peeled per §R)

- **Files:** `MK/mock-server.ts` (class `MockEvalServer`: the route table and dispatch), and the handler files
  `MK/handlers/datasets.ts`, `cases.ts`, `imports.ts`, `fixtures.ts`, `graders.ts`, `runs.ts`, `trials.ts`,
  `compare.ts`, `monitors.ts`, `review.ts`, `wand.ts`, `agents.ts`, `catalog.ts` — each ≤ 300 lines, each exporting
  `const <AREA>_ROUTES: readonly MockRoute[]`.
  ```ts
  export interface MockRequest { readonly method: string; readonly params: Readonly<Record<string, string>>; readonly query: URLSearchParams; readonly body: unknown; readonly user: string; }
  export interface MockAnswer { readonly status: number; readonly body: unknown; readonly headers?: Readonly<Record<string, string>>; }
  export interface MockRoute { readonly method: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE'; readonly path: string; readonly handle: (req: MockRequest, ctx: MockContext) => MockAnswer; }
  export interface MockContext { readonly state: MockState; readonly runner: MockRunner; readonly stats: MockStats; readonly now: () => string; }
  ```
  `path` uses `:name` segments (`/evals/datasets/:datasetId/cases/:caseId`); literal segments are matched before
  parameter segments (the table is sorted: routes with fewer `:` first at equal length). `user` is always `alice`.
  Every route of §2, nothing else.
- **Tests:** `MK/mock-server.spec.ts`: one `it` per area asserting status and body shape of each route on the seeded
  state (table-driven over §2 rows), plus `it('refuses a dataset that is not there with 404 evals.dataset_not_found')`.

### MK-006 — Mock stats (K-2)

- **File:** `MK/mock-stats.ts` (+ `MK/mock-random.ts` for `mulberry32`). Procedures: §5, exactly.
- **Tests:** `MK/mock-stats.spec.ts`: `it('draws the reference stream of mulberry32(0)')` (first five values of §5.1);
  `wilson(0, 0)` → `{ value: 0, low: 0, high: 1 }`; `mcnemarExact(0, 8)` → `0.0078125`; and the expected numbers of
  §F.12 for every fixture run and pair (to 4 decimals with `toBeCloseTo(x, 4)`).

### MK-007 — Mock runner (K-2)

- **File:** `MK/mock-runner.ts`. Timings and scenarios: §4.
- **Tests:** `MK/mock-runner.spec.ts` (fake timers): `it('walks queued → preparing → running → finalizing → succeeded')`;
  `it('emits one progress per trial and a settled status')`; `it('cancels between two trials')`;
  `it('stops at the budget with a partial summary')`; `it('retries batch 2 once and logs it')`;
  `it('leaves the readability grade out when the judge is unavailable')`.

### MK-008 — Progress source and `provideEvalsMock()` (K-2)

- **Files:**
  - `MK/mock-progress.ts`: `@Injectable() export class MockProgressSource { private readonly subject = new Subject<EvalProgressEvent>(); readonly events$ = this.subject.asObservable(); emit(e: EvalProgressEvent): void { this.subject.next(e); } }`.
  - `MK/provide-evals-mock.ts`:
    ```ts
    // MOCK(eval-studio): the mock's providers. Remove when the evals backend is live — plan Part K, task K-2.
    export function provideEvalsMock(): EnvironmentProviders {
      return makeEnvironmentProviders([
        MockState, MockStats, MockProgressSource, MockRunner, MockEvalServer,
        { provide: EVAL_PROGRESS_SOURCE, useFactory: () => inject(MockProgressSource).events$ },
        { provide: EVALS_DEMO, useValue: true },
      ]);
    }
    ```
- **Tests:** `MK/provide-evals-mock.spec.ts`: `it('feeds EvalsFacade from the mock progress')`, `it('turns the banner on')`.

### MK-009 — Catalog patch and demo agents (K-2)

- **File:** `MK/handlers/catalog.ts` and `MK/handlers/agents.ts`. These routes are **not** eval routes: the
  interceptor answers them by calling the real backend first and patching its answer:
  - `GET /catalog` → `next(request)` then `body.features = { ...body.features, evals: true, evalReview: true }`
    (D-008). Implemented in the interceptor as a second branch: `server.patch(request)` returns a function
    `(response) => response` that the interceptor applies with `next(request).pipe(map(...))`.
  - `GET /agents` (any query) → the real list, with the three demo agents of §F.1 appended (filtered by `words`
    against their names, case-insensitive, when asked).
  - `GET /agents/:agentId` for a demo id → answered from the mock (§F.1), never forwarded; other ids forwarded.
  - `PATCH`/`DELETE /agents/:agentId` for a demo id → 403 with `detail` "Demo agents cannot be changed" (the
    playground uses the versions routes instead).
- **Tests:** `MK/handlers/catalog.spec.ts`: `it('turns evals on in the catalog')`, `it('adds the demo agents to the list')`,
  `it('answers a demo agent without the backend')`.

### MK-010 — App wiring (K-2, touchpoint 1)

- `apps/copilot/src/app/app.config.ts`:
  ```ts
  // MOCK(eval-studio): the evals mock. Remove when the evals backend is live — plan Part K, task K-2.
  import { environment } from '../environments/environment';
  import { evalsMockInterceptor, provideEvalsMock } from '@copilot/data-evals-mock';
  ```
  then `withInterceptors([authInterceptor, localeInterceptor, answerInTimeInterceptor, sayFailuresInterceptor, ...('evalsMock' in environment && environment.evalsMock ? [evalsMockInterceptor] : [])])`
  and, as the last provider, `...('evalsMock' in environment && environment.evalsMock ? [provideEvalsMock()] : []),`
  each line preceded by the same marker comment. (`'evalsMock' in environment` keeps the production build typing:
  `environment.prod.ts` has no such key, D-243; the file replacement of the production build makes the branch dead.)
- **Acceptance:** `make front`; sign in as alice; the rail shows "Evaluations"; `/agents` lists Invoice Extractor,
  Stats Charts, Contract Drafter.

### MK-011 — Marker spec (K-2)

- **File:** `MK/mock-markers.spec.ts` (marked). §6.

### MK-012 — Fixtures (K-2) and the fixture spec

- **Files:** `MK/fixtures/` as listed in §F.0, written as in §F.
- **Tests:** `MK/fixtures/fixtures.spec.ts`: `it('types every fixture')` (compile-time), `it('has the 09 cases')`
  (ids and counts of 09 §1.2), `it('reproduces the per-case outcomes of 09 §1.3')` (for each run: passes per case),
  `it('computes the 09 numbers')` (the §F.12 table through `MockStats.summarise` and `MockStats.compare`).

### MK-013 — Flow 1 extras (K-4)

- The import preview of an extraction JSON (§2 row 15) implements the four conventions and the auto-detection of
  D-085 against the invoice layout (§F.4.2): a box "sits on words" when the converted box contains the centre of the
  field's text box of the layout table.
- `samples/invoices-ground-truth.json` (§G) is the file the reviewer uploads in 09 F1.
- **Acceptance:** 09 F1 green.

### MK-014 — Flow 2 extras (K-5)

- Golden capture (06 FE-027): a `calibrate` run on Statistics charts produces, for `CH-13`, a chart trial whose
  artifact is the option of §F.5.3 with the 2021 value 18.9 (the reviewer corrects nothing and approves).
- Runs started on Statistics charts follow the judge-outage scenario (§4.3) only when they are quick runs of v3,
  as R-S4 shows.
- **Acceptance:** 09 F2 and F9 green.

### MK-015 — Flow 3, compare, playground (K-6)

- Capture (§2 row 23) creates a `cassette` fixture `capture-v1.json` with `captured: true` and logs nothing; a second
  capture on the same dataset version answers 409 `evals.capture_done`.
- Playground: `PUT …/versions/draft` stores the draft; a run with `agentVersion: 0` uses the outcomes of the current
  version, except that a draft whose instructions do not contain "EUR 5,000,000" turns `C08` and `V01` into passes
  (Contract Drafter) — the playground can demonstrate the fix by hand.
- **Acceptance:** 09 F3 parts A–D, F4, F8, F11 green.

### MK-016 — Review, graders, monitoring (K-7)

- Review queues, judges, monitor series and alerts of §F.9–§F.11; `POST …/next` reserves an item for 600 s;
  decisions update `done`.
- **Acceptance:** 09 F5, F6, F7 green.

---
## 2. Router table

Paths are relative to `API_BASE` (`/api/copilot`, i.e. the backend's `/v1`). "404 x" = status 404 with code `x`
and the 03 §6 sentence. Every handler that reads a resource by id first checks it exists in the state and answers
404 with the resource's code otherwise; "own" checks are trivially true (one user). Paged routes take `limit`
(default 50, max 100) and `cursor` (the decimal index of the first item, as a string) and answer the slice with
`X-Total-Count` = the filtered count and `X-Next-Cursor` = the next index when items remain. Every write saves the
state (§3). Times are `ctx.now()` = `new Date().toISOString()`.

| # | Method, path | Handler behaviour |
|---|---|---|
| 1 | GET `/evals/datasets` | filter `agentId` (exact), `q` (case-insensitive substring of name or description); newest `updatedAt` first; paged; body `{ datasets }` with every computed field of §3.3 |
| 2 | POST `/evals/datasets` | 422 `evals.primary_metric_unknown` when `primaryMetric` names no grader; new `EvalDatasetInfo` (id `ds-` + 8 hex of `state.nextId()`, `latestVersion: 0`, `quickSize` default 50, `quickSeed` 0, `passBar` 0.8, `margin` null, counts 0, `holdoutGeneration` 1, `fingerprint` = `sha256Hex(JSON.stringify(body))` — any 64-hex string from `MK/mock-hash.ts` (FNV-1a 32-bit repeated eight times with salts 0…7, hex-joined)); 201 |
| 3 | GET `/evals/datasets/:datasetId` | 404 `evals.dataset_not_found`; the dataset with computed counts |
| 4 | PATCH `/evals/datasets/:datasetId` | merge non-null fields; `updatedAt` now; 200 |
| 5 | DELETE `/evals/datasets/:datasetId` | removes the dataset, its cases, versions, fixtures, runs, trials, monitors, queues, wand sessions; 204 |
| 6 | GET `…/:datasetId/versions` | `{ versions }` newest first |
| 7 | PUT `…/versions/:version/tag` | 404 `evals.version_not_found`; moves the tag (D-080); `''` clears; 200 the version |
| 8 | GET `…/versions/:version/cases` | the version's case snapshot (`state.versionCases[datasetId][version]`) as `EvalCaseInfo` (missing fields from the live case); filters `role`, `quick`, `tag`; paged |
| 9 | GET `…/:datasetId/cases` | filters `status`, `quick` (`'true'`/`'false'`), `role`, `tag`, `source`, `q` (substring of utterance or exact case id); `position` order; paged |
| 10 | POST `…/:datasetId/cases` | > 500 cases → 422 (pydantic body, no code); per case: duplicate kinds → 422 `evals.expectation_duplicate_kind`; `metadata` with `agent`/`agentVersion`/`evalRun` → 422 `evals.server_key_refused`; status default by source `manual` → `active` unless no expectation → `candidate` (D-072); role by D-075 hash rule computed with `MK/mock-hash.ts` `bucket(datasetId, caseId)` = FNV-1a 32 of `${datasetId}:${caseId}` % 10; ids `case-` + 8 hex; creates version n+1 when ≥ 1 case is active; 201 `{ cases }` |
| 11 | POST `…/cases/bulk` | per id: `status: 'active'` without expectation → `refused[id] = 'evals.case_needs_expectation'`; `quick: true` on a non-active case → refused `evals.case_not_active`; generated source activated → `reviewedBy = 'alice'`; tags added/removed; `{ updated, refused }` |
| 12 | PATCH `…/cases/:caseId` | 404 `evals.case_not_found`; rules of 03 §3.1 rules 6, 7, 11, 12; merge; 200 |
| 13 | DELETE `…/cases/:caseId` | 204 |
| 14 | POST `…/:datasetId/quick` | sets `quickSize`, `quickSeed`; recomputes `quick` flags: active cases in `position` order shuffled with `mulberry32(seed)` Fisher–Yates, the first `min(size, n)` are quick; 200 the dataset |
| 15 | POST `/evals/imports/preview` | multipart; reads `file` text with `Blob.text()`; format by extension (`.csv` `.jsonl` `.json` `.yaml`/`.yml` `.xlsx`); `.xlsx` and `.yaml` answer a preview with `columns: []`, `rows: []`, `totalRows: 0` and one problem `{ row: 0, column: '', code: 'evals.import_format_unknown', message: 'The demo reads CSV, JSONL and JSON only' }`; CSV: first line = columns (split on `,` outside double quotes), next ≤ 20 lines = rows, `totalRows` = data lines; `guessed` = the 03 §3.3 rule 5 table; `problems` = rows whose utterance cell is empty when a column maps to utterance (`evals.import_cell_invalid`, `{problem: 'empty question'}`); JSON extraction (`{document, fields}` or an array): `columns: ['document','field','value','page','x0','y0','x1','y1']`, rows flattened, `detectedConvention` by MK-013, `convention` = the form's `convention` or the detected one, `boxes` = the first document's fields converted (§F.4.2) with `onText`; > 500 rows → 413 `evals.import_too_large` |
| 16 | POST `…/:datasetId/imports` | parses as row 15 with the given `mapping`; creates cases (source `import`, status by D-072, roles by the stratified split of D-075 computed with `mulberry32(quickSeed)`), a new version; extraction JSON → one case per document with an `extraction` expectation and `fixtureIds` = the matching document fixture; CSV with `expected` on a `chart` dataset → rows `series, category, value` grouped by the `cluster` column into chart expectations of type `bar`; `{ version, added, candidates, skipped, problems }` 201 |
| 17 | POST `…/from-feedback` | 201 `{ version: latest, added: 0, candidates: 0, skipped: 0, problems: [] }` (the demo has no rated messages) |
| 18 | POST `…/from-sessions` | one candidate per session ref: utterance `"(from conversation " + sessionId.slice(0, 8) + ")"`, source `session`, status `candidate`, role `train`; 201 result with `candidates` = n |
| 19 | GET `…/fixtures` | `{ fixtures }` in name order |
| 20 | POST `…/fixtures` | multipart; > 50 MiB → 413 `evals.fixture_too_large`; kind `document` accepts any media type, JSON kinds require `.json` (else 415 `evals.fixture_kind_mismatch`); the bytes are kept as base64 in `state.blobs[fixtureId]`; `pages`: PDFs → read the count of `/Type /Page` objects and use 612×792 pt each; others `[]`; 201 |
| 21 | DELETE `…/fixtures/:fixtureId` | 204 |
| 22 | GET `…/fixtures/:fixtureId/content` | a `Blob` of `state.blobs[id]` (seeded from §G base64), type `mediaType` |
| 23 | POST `…/capture` | `consent !== true` → 422 `evals.capture_requires_consent`; already captured for the latest version → 409 `evals.capture_done`; adds the cassette fixture of MK-015; 202 `EvalJobAccepted { kind: 'capture', refId: fixtureId }` |
| 24 | POST `…/suggest` | the 03 §2.7.2 table applied to the dataset's `outputType` and active cases; `on = true` for every catalog item (all available in the mock); `quickCount` = quick cases; `quickTrials` 1; `fullTrials` 3; `needsJudge` = a judge-kind check is listed; `mdePoints` = §5.6 `mde(quickCount, 0.20)` |
| 25 | POST `…/augment` | 202; synchronously adds one `augment` candidate per (case, kind) for the first 3 active cases (utterance + ` (${kind})`), role `train` |
| 26 | POST `…/synth` | 202; adds `n` (default 5) `synth` candidates: utterances "Draft a facility for <name>" over §F.6's borrower names in order for contracts, "Chart <indicator> 2019–2023" for charts, "Read invoice <n>" for invoices |
| 27 | POST `…/holdout/refresh` | holdout → dev; listed → holdout; `holdoutGeneration + 1`; new version; 200 |
| 28 | GET `/evals/graders` | `{ graders: GRADER_CATALOG }` (§F.7) |
| 29 | GET `/evals/judges` | `{ judges }` |
| 30 | POST `/evals/judges` | template variables outside the four → 422 `evals.judge_template_invalid`; new judge v1, calibration `uncalibrated`; 201 |
| 31 | GET `/evals/judges/:judgeId` | 404 `evals.judge_not_found` |
| 32 | PATCH `/evals/judges/:judgeId` | `spec` → version `currentVersion + 1` (D-108), calibration `uncalibrated`, κ null; 200 |
| 33 | DELETE `/evals/judges/:judgeId` | 204 |
| 34 | POST `/evals/judges/:judgeId/align` | counts human ratings on the given runs' trials (scores `kind: 'human'`); < 10 → 422 `evals.align_too_few_labels` `{min: 10, count}`; else sets the current version's `alignment` = §5.7 and `kappa`, `calibration` by D-054; 202 `{ kind: 'align' }` |
| 35 | POST `/evals/runs/estimate` | resolves cases as row 36 (without creating); `trialCount = cases × trials`; `usd = trialCount × agent usd per trial (§F.1)`, `seconds = trialCount × agent seconds / (2 × 4)`, `modelCalls = trialCount × 3`, `tokens = trialCount × 2400`; `budgetUsd = body.budgetUsd ?? 5.0`; `withinBudget = usd ≤ budgetUsd`; basis `last_run` when the agent has a finished run, else `model_prices`; `mdePoints = mde(cases, pd)` with `pd` per D-057 (§5.6); `nNeeded` = §5.6 |
| 36 | POST `/evals/runs` | checks in the order of 03 §3.2 rule 5: dataset 404; agent 404 `user_agents.not_found` (demo ids or real ids are both accepted: a non-demo agent has no outcome profile and every trial passes); `agentVersion` 0 without a draft → 404 `user_agents.draft_not_found`; scope selects nothing → 422 `evals.dataset_empty`; > 2000 trials → 422 `evals.run_too_large`; ≥ 2 unsettled runs → 409 `evals.too_many_runs`; estimate > budget → 422 `evals.budget_too_small`; creates `EvalRunInfo` (status `queued`, `purpose` per D-151, `datasetVersion` latest, `fingerprint` hash, `trials` default quick 1 / full 3, `calibrate` → 10 first quick cases k = 1) and hands it to the runner (§4); 202 |
| 37 | GET `/evals/runs` | filters `agentId`, `datasetId`, `status`, `purpose`; newest `createdAt` first; paged |
| 38 | GET `/evals/runs/:runId` | 404 `evals.run_not_found` |
| 39 | POST `/evals/runs/:runId/cancel` | settled → 409 `evals.run_settled`; else `runner.cancel(runId)` (§4.2); 202 the run with status `cancelling` |
| 40 | GET `/evals/runs/:runId/log` | `{ events }` of `state.logs[runId]` with `message` = the EN text of 03 §8 for its params |
| 41 | GET `/evals/runs/:runId/bundle.jsonl` | a `Blob` (`application/x-ndjson`): line 1 an `EvalBundleManifest` of the run, then one `EvalTraceBundle` per trial ordered by `(caseId, trialIndex)` built by `bundleOf(trial)` (§F.10.3) |
| 43 | GET `/evals/runs/:runId/trials` | a `wand_confirm` run before unseal → 403 `evals.holdout_sealed`; filters `outcome`, `grader` (a score of that grader name failed), `passed`, `tag`, `cluster` (`insightClusterId`), `caseId`; `(caseId, trialIndex)` order; paged |
| 44 | GET `…/trials/:trialId` | 404 `evals.trial_not_found`; same seal |
| 45 | GET `…/trials/:trialId/turns` | `{ sessionId: 'eval-' + runId.slice(0, 8) + '-' + caseId.slice(0, 8) + '-' + trialIndex, turns: turnsOf(trial) }` (§F.10.2); runs older than 90 days → 410 `evals.bundle_expired` `{days: 90}` (none in the fixtures) |
| 46 | GET `…/trials/:trialId/bundle` | `bundleOf(trial)` |
| 47 | GET `…/trials/:trialId/artifacts/:name` | the artifact's `text` as a Blob of its media type; 404 `evals.artifact_not_found` |
| 48 | POST `…/trials/:trialId/rating` | appends a score `{ kind: 'human', graderId: 'human', name: 'human', value: up ? 1 : 0, passed: up, ratedBy: 'alice', comment }`; 201 the score |
| 49 | GET `/evals/compare` | `a === b` → 422 `evals.compare_same_run`; different datasets → 422 `evals.compare_dataset_mismatch`; else `stats.compare(runA, runB, metric, margin)` (§5.4); 200 |
| 50 | POST `/evals/compare/pairwise` | 202; adds pairwise scores per §5.8 |
| 51 | GET `/evals/runs/:runId/insights` | `state.insights[runId]` or `{ runId, state: 'none', clusters: [], otherCount: 0, otherTrialIds: [], createdAt: null }` |
| 52 | POST `/evals/runs/:runId/insights` | 202; synchronously stores the clusters of §F.8.3 for a fixture run, or for any other run one cluster per failing grader name (name = the grader's name, `plain` = "Failed the check <name>", severity `high` when share ≥ 0.5, `medium` ≥ 0.2, else `low`) with state `ready` |
| 53 | GET `/evals/monitors?agentId=` | `{ monitors }` of that agent |
| 54 | POST `/evals/monitors` | new monitor, `nextAt` = now + interval, `alertState: 'ok'`; 201 |
| 55–57 | GET / PATCH / DELETE `/evals/monitors/:monitorId` | 404 `evals.monitor_not_found`; merge; 204 |
| 58 | GET `…/:monitorId/series?grader=&days=` | the fixture series (§F.11) cut to points whose `at` ≥ now − days; any other grader → the same points |
| 59 | GET `…/:monitorId/alerts` | `{ alerts }` |
| 60 | PATCH `/evals/alerts/:alertId` | state `firing` → 422 `evals.alert_state_invalid`; sets state; when every alert of its monitor is `ok`/`muted` the monitor's `alertState` follows (`muted` when one is muted, else `ok`); 200 |
| 61 | GET `/evals/review-queues` | `{ queues }` (mine = items decided by alice) |
| 62 | POST `/evals/review-queues` | `kind: 'pairwise'` without `otherRunId` → 422 `evals.review_other_run_required`; items: one per case of `caseIds` (or every case of the run), the first trial of each side, `swapped` = `bucket(queueId, caseId) % 2 === 1`; 201 |
| 63 | GET `…/:queueId` | 404 `evals.queue_not_found` |
| 64 | DELETE `…/:queueId` | 204 |
| 65 | POST `…/:queueId/next` | the first undecided item whose reservation is absent or expired; reserves it for alice for 600 s; none → 204 |
| 66 | POST `…/:queueId/items/:itemId/decision` | 404 `evals.item_not_found`; single queue with a `pick` or pairwise with a `rating` → 422 `evals.review_decision_invalid`; stores the decision (`skip` leaves it undecided and unreserved); a rating also appends a human score to the trial (as row 48); `done` recomputed; 200 the item |
| 71 | POST `/evals/wand/diagnose` | run unsettled → 409 `evals.run_not_settled`; no failed trial → 422 `evals.wand_nothing_to_fix`; creates the session of §F.8.1 for `run-ct-v4-full`, or for any other run a session whose diagnosis has one cluster per failing grader (hypothesis "The answers fail the check <name>", component `instruction`, confidence `low`, evidence = the first failed train trial with its first step span, next assist `propose_edit`) and no proposal; spends `$0.42`; 202 `{ kind: 'wand_diagnose', refId: wandId }` |
| 72 | POST `/evals/wand/explain` | compare outcome not `regressed`/`inconclusive` → 422 `evals.wand_not_worse`; creates the explain session of §F.8.4 for (`run-ct-v3-full`, `run-ct-v4-full`), else a session with no hypothesis; 202 |
| 73 | GET `/evals/wand/sessions?agentId=` | `{ sessions }` |
| 74 | GET `/evals/wand/sessions/:wandId` | 404 `evals.wand_session_not_found` |
| 75 | GET `/evals/wand/proposals/:proposalId` | 404 `evals.proposal_not_found` |
| 76 | POST `…/proposals/:id/try` | status ≠ `draft` → 409 `evals.wand_state_invalid` `{status}`; stores a draft agent version (v0) with `afterText` as instructions; starts the `wand_quick` run through the runner with the minibatch of §F.8.2; when it settles: `quickRunId`, `status: 'quick_checked'`, `expectedImpact` from its comparison (basis `quick_check`), `verdict` = its capped outcome; 202 the proposal |
| 77 | POST `…/:id/reject` | status `applied` → 409 `evals.wand_state_invalid`; `status: 'rejected'`, `rejectedReason`, `decidedBy: 'alice'`; 200 |
| 78 | POST `/evals/wand/sessions/:wandId/propose` | 202; for the §F.8.1 cluster stores P-1 if it is absent; other clusters: a proposal "Clarify the instructions for <cluster name>" with `beforeText` = the agent's instructions and `afterText` = them + "\n- Check this case carefully: " + cluster name |
| 79 | POST `/evals/wand/gaps` | 202; adds 3 `metamorphic` candidates to the dataset (variants of the first three active cases, relation `dir`, transform `amount ×1.2` for contracts, `value ×1.1` otherwise) |
| 80 | POST `/evals/wand/align` | < 20 human labels → 422 `evals.wand_too_few_labels` `{min: 20, count}`; else sets `alignment.proposedTemplate` = template + "\nA clause that restates the ERP figure exactly is good." and `proposedKappa` = κ + 0.12 (capped at 1) |
| 81 | POST `/evals/wand/structural` | 202; adds to the session one proposal per model of `models` (target `model`, before = current model, after = that model, expected impact from the fixture table §F.8.5) |
| 82 | POST `…/:id/confirm` | status ≠ `quick_checked` → 409 `evals.wand_state_invalid`; 2 confirmed in the session → 409 `evals.wand_confirm_limit`; looks used = budget → 409 `evals.wand_look_budget_exhausted` `{count}`; runs the `wand_confirm` run (holdout cases, k = 3) **synchronously** with the runner's instant mode (§4.5), records a look, sets `confirmRunId`, `verdict`, `pValue`, `status: 'confirmed'`, `expectedImpact.basis = 'holdout_confirm'`, low/high rounded to whole points (D-203); 202 the `EvalHoldoutLookInfo` |
| 83 | POST `…/:id/apply` | not `confirmed` or verdict not `improved`/`non_inferior` → 409 `evals.wand_not_confirmed`; a zero-tolerance new failure on the confirm compare → 409 `evals.wand_safety_gate` `{graders}`; `spotChecked !== true` → 422 `evals.wand_spot_check_required`; publishes the draft as version `current + 1` with `parentVersion` = current and `proposalId`; agent `currentVersion` follows; `status: 'applied'`, `appliedVersion`; session `state: 'monitor'`, `stopReason: 'applied'`; 200 |
| 84 | POST `…/:id/unseal` | records a look with `unseal: true`; marks the confirm run unsealed; 200 `stats.compare(baseline holdout trials, confirm trials)` |
| 85 | GET `/evals/wand/looks?datasetId=` | `{ looks }` of the dataset's current holdout generation |
| 90 | GET `/agents/:agentId/versions` | `{ versions: published newest first, currentVersion, draft }` (§F.1) |
| 91 | PUT `/agents/:agentId/versions/draft` | creates or replaces the draft (version 0) from the current version merged with the patch; 200 |
| 92 | DELETE `/agents/:agentId/versions/draft` | no draft → 404 `user_agents.draft_not_found`; 204 |
| 93 | POST `/agents/:agentId/versions/draft/publish` | no draft → 404 `user_agents.draft_not_found`; version `current + 1` from the draft, draft removed; 200 the agent (`UserAgent` with the new `currentVersion`) |
| 94 | GET `/agents/:agentId/versions/:version` | 404 `user_agents.version_not_found` |
| 95 | POST `/agents/:agentId/versions/:version/restore` | new version `current + 1` with that version's fields and `parentVersion` = it; 200 the agent |

Row 42 (SSE) has no handler: the front never calls it (06 FE-004). Rows 67–70 and 86–89 are reserved (03 §5).

---

## 3. Mock state, localStorage, reset

- `MK/mock-state.ts`:
  ```ts
  // MOCK(eval-studio): the demo's in-memory store. Remove when the evals backend is live — plan Part K, task K-2.
  export const STORAGE_KEY = 'evalsMock.v1';       // D-244
  export const STATE_VERSION = 1;                  // bump when a fixture changes: a stored state of another version is reseeded
  export interface MockData {
    readonly version: number;
    agents: MockAgent[];                           // §F.1 (UserAgent fields + versions + draft + outcome profile id)
    datasets: EvalDatasetInfo[];
    cases: Record<string, EvalCaseInfo[]>;         // by dataset id
    versionCases: Record<string, Record<number, string[]>>;   // dataset → version → case ids active or candidate at that version
    versions: Record<string, EvalDatasetVersionInfo[]>;
    fixtures: Record<string, EvalFixtureInfo[]>;
    blobs: Record<string, string>;                 // fixture id → base64 (seeded ones are not copied: they are read from the generated module)
    judges: EvalJudgeInfo[];
    runs: EvalRunInfo[];
    trials: Record<string, EvalTrialInfo[]>;       // by run id
    logs: Record<string, EvalRunEventInfo[]>;
    insights: Record<string, EvalInsightsResponse>;
    monitors: EvalMonitorInfo[];
    series: Record<string, EvalSeriesPoint[]>;
    alerts: EvalAlertInfo[];
    queues: EvalReviewQueueInfo[];
    items: Record<string, EvalReviewItemInfo[]>;
    wand: EvalWandSessionInfo[];
    looks: EvalHoldoutLookInfo[];
    unsealed: string[];                            // run ids
    counter: number;                               // for nextId()
  }
  @Injectable()
  export class MockState {
    get data(): MockData;
    save(): void;            // JSON.stringify into localStorage[STORAGE_KEY]; a throwing storage is ignored
    reset(): void;           // data = seed(); save()
    nextId(): string;        // counter + 1, as 8 hex digits, saved
  }
  export function seed(): MockData;   // builds MockData from MK/fixtures, then runs MockStats.summarise on every fixture run (§5) and stores the summaries
  ```
  Construction: read `localStorage[STORAGE_KEY]`; when absent, unparsable, or `version !== STATE_VERSION` → `seed()`
  and save. Blobs of seeded fixtures (`state.blobs` has no key) are read from `MK/fixtures/pdf/samples.generated.ts`.
- **Computed dataset fields** (row 1, 3): `caseCount` = active, `candidateCount`, `archivedCount`, `quickCount`,
  `roleCounts` (active by role, three keys), `fixtureCount`, `latestVersion` = max version, `fingerprint` hash of the
  active case ids.
- **Reset** is the banner's "Reset demo data" (MK-002): `MockState.reset()` then a page reload. Runs in flight are
  dropped (their timers die with the page).

---

## 4. Mock runner

`MK/mock-runner.ts`, class `MockRunner` (`@Injectable()`), injects `MockState`, `MockStats`, `MockProgressSource`.

### 4.1 Timeline of one run (D-246)

| Time from start | Status | What happens |
|---|---|---|
| 0 ms | `queued` | the run is stored; log `run_queued {cases, trials, version}` |
| 500 ms | `preparing` | `shardsTotal = ceil(trialCount / 20)`; keys `(caseId, trialIndex)` shuffled with `mulberry32(0)` (Fisher–Yates over the list in case `position` then trial order) |
| 1000 ms | `running` | log `run_prepared {version, fingerprint: first 8 + '…', shards}`; first progress event |
| +250 ms per trial | `running` | one trial is finished (outcome per §4.4); counters move; one `EvalProgressEvent` (`type: 'progress'`) per trial; at the first trial of each batch log `shard_started`, at its last `shard_finished` |
| after the last trial + 500 ms | `finalizing` | progress event with status `finalizing` |
| + 500 ms | settled | summary computed (§5.3), comparison with `baselineRunId` when set (§5.4); status `succeeded` (or per scenario); log `run_finalized {passed, total}`; a final progress event with the settled status (06 FE-006 reads it as the settle signal) |

Shard size 20 (D-130); the batch of a key is `floor(index / 20) + 1`. The runner uses `setTimeout` chains (no
`setInterval`) so cancel can clear the next timer. Concurrency: at most 2 unsettled runs (row 36 refuses more).

### 4.2 Cancel

`cancel(runId)`: status `cancelling`, log `cancel_requested {user: 'alice'}`, progress event; the next scheduled
trial is not run; after 500 ms status `cancelled`, `partial: true`, summary of the finished trials, log
`run_cancelled {done, total}`, final progress event.

### 4.3 Scenarios (deterministic)

| Scenario | When it applies | Effect |
|---|---|---|
| Budget warning | spend crosses 80% of `budgetUsd` | one progress event `type: 'budget_warning'`; log `budget_warning {share: 80, spent, budget}` (money with 2 decimals) |
| Budget cut | the next trial would make `spentUsd > budgetUsd` | no new trial; after 500 ms status `budget_exceeded`, `partial: true`, log `budget_exceeded {spent, budget}`; agent error `budget_cut` is **not** written on unstarted trials (they do not exist) |
| Retried batch | every run whose `shardsTotal ≥ 2` | batch 2 is "retried": before its first trial the runner pauses 1000 ms and logs `shard_retried {shard: 2, attempt: 2}` (warning); a run with one batch has no retry. R-S4 is the fixture example (one batch: its retry is batch 1, written in its fixture log) |
| Judge outage | quick runs of `demo-stats-charts` v3 (as R-S4), and any run of Statistics charts started from the wizard with `chart_readability` | the readability score of `CH-04` and `CH-07` trials is `{ value: null, passed: null, error: { kind: 'judge_unavailable', message: 'The reviewer-AI did not answer' } }`; log `judge_unavailable {count}` once per batch with the batch's count |
| Sandbox intents | every trial of `demo-contract-drafter` | one intent `erp.create_contract` per trial (§F.6.4); log `sandbox_blocked {tool: 'erp.create_contract', case}` once per batch (the first case of the batch) |
| Fixture missing | none in the demo | — |

### 4.4 Trial outcomes of a live run

Per agent and version an **outcome profile** gives, per case id, the number of passing tries out of 3 (§F.1.2). A
live trial `t` (0-based) of case `c` in a run of `k` tries passes when
`passes(c) === 3 || t < Math.floor(passes(c) * k / 3)`; so with k = 3 exactly the first `passes(c)` tries pass, and
with k = 1 only a case with 3 of 3 passes. A case absent from the profile passes. Version 0 (draft) uses the current
version's profile, changed by the playground rule of MK-015 and by the wand rule (the P-1 draft sets `V01` and `C08`
to 3). The scores of a live trial are built by `scoresOf(case, trialPassed, t)` (§F.10.1); `seconds` and `usd` by
§F.1.3.

### 4.5 Instant mode

`runInstant(run)`: the same steps with no timer and no progress event, used by the wand confirm (row 82): the run
goes straight to settled and its log has `run_queued`, `run_prepared`, `run_finalized`.

---

## 5. Mock stats (the exact procedures)

`MK/mock-stats.ts` (`@Injectable() class MockStats`), pure functions exported for the spec. Every function that
draws random numbers creates its own `mulberry32(seed)` with seed 0 (the run seed) at entry.

### 5.1 RNG

```ts
export function mulberry32(seed: number): () => number {
  let a = seed >>> 0;
  return () => {
    a = (a + 0x6d2b79f5) | 0;
    let t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
```
Reference stream of `mulberry32(0)`: `0.2664292087`, `0.0003297457`, `0.2232720274`, `0.1462021479`, `0.4673278229`.

### 5.2 Building blocks

- `wilson(k, n, z = 1.96)`: `n = 0` → `{ value: 0, low: 0, high: 1 }`; else `p = k/n`, `den = 1 + z²/n`,
  `centre = (p + z²/(2n)) / den`, `half = z·√(p(1−p)/n + z²/(4n²)) / den`, `low = max(0, centre − half)`,
  `high = min(1, centre + half)`.
- `clusterBootstrap(values, clusters, B = 2000)`: clusters sorted by id (string order); per cluster `S_c = Σ values`,
  `n_c`; `C` clusters; for `b` in `0..B−1`: draw `C` indices `i = floor(rng() × C)` and record `ΣS_i / Σn_i`; sort
  ascending. Percentiles: 95% `[stats[floor(0.025B)], stats[ceil(0.975B) − 1]]` = `[stats[50], stats[1949]]`;
  90% `[stats[100], stats[1899]]`.
- `signFlip(d, clusters, R = 10000)`: cluster sums `S_c` (clusters sorted); all `|S_c| < 1e−12` → `1`;
  `T = |ΣS_c|`; for `r` in `0..R−1`: `T* = Σ (rng() < 0.5 ? −S_c : S_c)` (one draw per cluster in order); count
  `|T*| ≥ T − 1e−12`; `p = (1 + count) / (R + 1)`.
- `mcnemarExact(b, c)`: `n = b + c`; `n = 0` → 1; `p = min(1, 2 × Σ_{i=0}^{min(b,c)} C(n, i) / 2ⁿ)`.
- `connorN(pd, Δ) = (1.96√pd + 0.8416√max(pd − Δ², 0))² / Δ²`; `mde(n, pd)`: bisection of `Δ` on `(1e−6, √pd)`, 60
  iterations, keeping the upper bound when `connorN(pd, mid) ≤ n`; result `round(100 × hi, 1)` points;
  `nNeeded(pd, m) = ceil(connorN(pd, m))`.
- `passPow(passes, k, kk)`: `null` when `k < kk`; mean over cases of `C(c, kk) / C(k, kk)`.

### 5.3 Run summary (`summarise(run, trials, dataset, cases)`)

| Field | Rule |
|---|---|
| per case `ŝ_i` | passes / tries of that case among the run's trials (only cases with ≥ 1 trial) |
| `passRate` | k = 1 and every effective cluster holds one case → `wilson(Σpasses, n)` method `wilson`; else value = mean ŝ, interval = `clusterBootstrap(ŝ, clusters)` 95% percentiles, method `cluster_bootstrap`; `n` = cases; `level` 0.95 |
| `metrics[]` | one per grader spec of the run (dataset graders unless the body named some), in spec order: per case the mean of the score's `value` over its trials (binary: `passed ? 1 : 0`); scores with `value === null` are missing; estimate as `passRate` (binary k = 1 singletons → Wilson on the per-trial passes, else cluster bootstrap with method `bootstrap` when every cluster has one case); `missingShare` = missing / applicable; `status` per 03 §4 (`incomplete` > 0.05; judges by their judge version's calibration); `passRate` = share of trials with `passed === true` among graded; `passAtK`, `passPowK` via `passPow(·, k, k)` when k > 1 else null; `kappa`, `calibration` from the judge version |
| `byTag` | per tag of the cases: the pass-rate estimate of the cases having it (same rule) |
| `byGrader` | per grader: share of trials passing it, Wilson on trials |
| `bySource` | per case source, same rule as `byTag` |
| `confusion` | `[]` (no label grader in the demo) |
| `cost` | `usdTotal` Σ usd; `usdPerCase` mean usd per case with Wilson-free interval `[min, max]` of per-case usd, method `bootstrap`; tokens Σ; model calls Σ; latencies p50/p90/p95 = nearest rank `sorted[ceil(q·N) − 1]`; histogram 8 equal bins from min to max seconds; `budgetViolations` 0 |
| `nCases`, `nTrials`, `k` | from the trials (`k` = the run's `trials`) |
| `flaky` | cases with `0 < passes < tries` |
| `agentErrors`, `agentErrorKinds` | trials with `agentError`, counted by kind |
| `graderErrors` | scores with `error` |
| `substituted` | 0 |
| `generated` | estimate of the cases whose `headline` is false, or null |
| `designEffect` | 1 when every cluster has one case; else `varCl / varIid` with `ȳ` = mean ŝ, `varIid = Σ(ŝ − ȳ)² / (n − 1) / n`, `varCl = C/(C−1) × Σ_c (S_c − n_c ȳ)² / n²` (1 when `varIid = 0`) |
| `effectiveN` | `n / designEffect` |
| `mdePoints` | `mde(nCases, pd)` with `pd` = discordance of the agent's last two finished full runs on the dataset (§5.4 rule), else 0.20 |
| `sigmaW` | k > 1: `√(mean_i passes_i (k − passes_i) / (k (k − 1)))`; else null |
| `banner` | D-041 with `dataset.passBar` |
| `partial` | the run's `partial` |
| `compare` | `compare(baseline, run)` when `baselineRunId` is set, else null |

### 5.4 Paired comparison (`compare(runA, runB, metric = 'pass_rate', margin = null)`)

1. Paired cases = case ids with trials in both runs (substituted trials excluded: none in the demo); `onlyA`,
   `onlyB` the rest; warning `dataset_differs` when either is non-empty; `quick_check` when either scope is `quick`;
   `partial_run` when either run is `partial`; `graders_differ` when the grader names differ; `template_drift` when
   either run has it.
2. `d_i = ŝ_B − ŝ_A` per paired case; `diff` = mean `d`; `ci95`, `ci90` = `clusterBootstrap(d, clusters)` (the
   effective cluster ids of the cases).
3. Test: both runs k = 1 → `mcnemarExact(b, c)` with `b` = A pass and B fail, `c` = A fail and B pass, test
   `mcnemar_exact`; else `signFlip(d, clusters)`, `b` = cases with `d < 0`, `c` = cases with `d > 0`, test
   `sign_flip_permutation`. `pAdjusted = pValue` for the primary.
4. Zero-tolerance: for each grader with metric type `zero_tolerance`, a **new failure** is a trial of B failing that
   grader on a case where every A trial passed it; the count of such trials is the zero-tolerance count.
5. Outcome by D-043 with `m = margin ?? dataset.margin ?? 0.02` and the zero-tolerance count; quick cap D-045;
   `possibleRegression` D-044.
6. Per case `change` D-042 (`better`, `worse`, `flaky`, `same`); counts.
7. `mdePoints = mde(nPaired, pd)` and `nNeeded = nNeeded(pd, m)` with `pd = (b + c) / nPaired`, or 0.20 when 0.
8. `metrics[]`: each grader common to both runs, same procedure on its per-case values, `correction` `holm` for
   required graders and `bh` for the others (adjust the p-values of the group: Holm step-down, BH step-up), status
   `not_comparable` when the two runs used different judge versions for a judge grader.
9. `flipped`: cases whose all-pass state changed (`pass_to_fail` / `fail_to_pass`).
10. `configDiff`: from the two agent versions (§F.1): `changes` for `instructions`, `model`, `skills`, `toolGroups`,
    `sources` that differ (`kind: 'changed'`; list fields compared as sets: added and removed items as `added` /
    `removed` lines with path `skills[i]`); `instructionsA`, `instructionsB`.
11. `pairwise`: null unless pairwise scores exist.

### 5.5 Live progress events

`EvalProgressEvent` fields from the run after each change; `last` = the trial just finished as `EvalTrialBrief`;
`at` = now.

### 5.6 MDE before a run (estimate, suggest)

`pd` = discordance of the agent's last two finished full runs on that dataset (`(b + c) / nPaired` of their
comparison), else 0.20 (D-057).

### 5.7 Judge alignment (row 34)

Pairs (judge passed, human up) over trials with both; `accuracy` = agreement share; κ = Cohen's κ on the 2×2 table
(`po`, `pe` from the marginals; `pe = 1` → κ = 1 when `po = 1`, else 0); `confusion` `[[tn, fp], [fn, tp]]`
(rows = human down/up); `band` per 06 FE-018; `nHeldout` = labels whose `bucket(trialId) ≥ 7`; `bias` = judge pass
share − human up share; `disagreements` = the pairs that differ; `wouldFlipRunIds` `[]`.

### 5.8 Pairwise (row 50)

For each paired case: winner = the side with the higher ŝ, `tie` when equal; `positionBias` false.

---

## 6. Touchpoints and the marker spec

`MK/mock-markers.spec.ts`:
```ts
// MOCK(eval-studio): checks that the mock leaves no stray trace. Remove when the evals backend is live — plan Part K, task K-2.
import { execSync } from 'node:child_process';

/** Files outside the mock lib that hold the marker, sorted, relative to examples/frontend. */
const EXPECTED_MARKED_FILES = [
  'apps/copilot/src/app/app.config.ts',
  'apps/copilot/src/environments/environment.ts',
  'libs/copilot/features/library/eval-review/src/lib/components/review-page/review-page.html',
  'libs/copilot/features/library/evaluations/src/lib/components/dataset-page/dataset-page.html',
  'libs/copilot/features/library/evaluations/src/lib/components/evals-page/evals-page.html',
  'libs/copilot/features/library/evaluations/src/lib/components/grader-page/grader-page.html',
  'libs/copilot/features/library/evaluations/src/lib/components/monitor-page/monitor-page.html',
  'libs/copilot/features/library/evaluations/src/lib/components/playground-page/playground-page.html',
  'libs/copilot/features/library/evaluations/src/lib/components/run/run-page/run-page.html',
  'libs/copilot/features/library/evaluations/src/lib/components/wizard/wizard-page/wizard-page.html',
  'libs/copilot/ui/widgets/src/index.ts',
  'libs/copilot/ui/widgets/src/lib/eval-demo-banner/eval-demo-banner.spec.ts',
  'libs/copilot/ui/widgets/src/lib/eval-demo-banner/eval-demo-banner.ts',
];

describe('the evals mock markers', () => {
  it('stand exactly where the plan says, outside the mock lib', () => {
    const root = `${__dirname}/../../../../../..`;          // examples/frontend
    const found = execSync("git grep -l 'MOCK(eval-studio)' -- apps libs ':!libs/copilot/core/data-evals-mock'", { cwd: root, encoding: 'utf8' })
      .split('\n').filter(Boolean).sort();
    expect(found).toEqual(EXPECTED_MARKED_FILES);
  });

  it('mark every file of the mock lib', () => {
    const root = `${__dirname}/../../../../../..`;
    const all = execSync('git ls-files libs/copilot/core/data-evals-mock', { cwd: root, encoding: 'utf8' }).split('\n').filter((f) => /\.(ts|mjs)$/.test(f));
    const unmarked = all.filter((f) => !execSync(`head -3 ${f}`, { cwd: root, encoding: 'utf8' }).includes('MOCK(eval-studio)'));
    expect(unmarked).toEqual([]);
  });

  it('keep the path alias of the mock lib', () => {
    const root = `${__dirname}/../../../../../..`;
    expect(execSync('grep -c "@copilot/data-evals-mock" tsconfig.base.json', { cwd: root, encoding: 'utf8' }).trim()).toBe('1');
  });
});
```
The path of each page template is the one 06 gives the component (`components/run/run-page/…` because 06 FE-030
puts the run components under `components/run/`, and `components/wizard/wizard-page/…` per 06 FE-026). New files
of the spec run only from a git checkout (`git grep`); the spec is in the mock lib, so it is deleted with it.
Touchpoint 3 (`tsconfig.base.json`) is checked by the third test, since JSON holds no marker.

---
## F. Fixtures

### F.0 Files

All under `MK/fixtures/`, each starting with the marker line
`// MOCK(eval-studio): demo fixtures (<topic>). Remove when the evals backend is live — plan Part K, task K-2.`
(when the mock goes, these files move to `tests/evals/contract/` and the facade specs, D-250 — §R).

| File | Exports |
|---|---|
| `clock.ts` | `MOCK_NOW = '2026-11-30T09:00:00Z'`, `at(daysBefore: number, hour = 9, minute = 0): string` (ISO of `MOCK_NOW` minus days, at that UTC time) |
| `agents.ts` | `DEMO_AGENTS: readonly MockAgent[]` (§F.1) |
| `profiles.ts` | `OUTCOME_PROFILES` (§F.1.2), `COST` (§F.1.3) |
| `graders.ts` | `GRADER_CATALOG: EvalGraderCatalog` (§F.7), `DEMO_JUDGES: readonly EvalJudgeInfo[]` |
| `invoices.ts` | `INVOICE_DATASET`, `invoiceCase(i)`, `INVOICE_CASES`, `INVOICE_FIXTURES`, `INVOICE_LAYOUT` (§F.4) |
| `charts.ts` | `CHART_DATASET`, `CHART_CASES`, `CHART_FIXTURES`, `STATS_TABLE` (§F.5) |
| `contracts.ts` | `CONTRACT_DATASET`, `CONTRACT_CASES`, `CONTRACT_FIXTURES`, `ERP` (§F.6) |
| `runs.ts` | `FIXTURE_RUNS: readonly FixtureRun[]` (§F.3) |
| `trials.ts` | `trialsOf(run: FixtureRun): EvalTrialInfo[]` and the per-run outcome tables (§F.3, §F.10.1) |
| `details.ts` | `extractionDetails(...)`, `chartDetails(...)`, `contractDetails(...)` (§F.10.1) |
| `turns.ts` | `turnsOf(trial)`, `bundleOf(trial)` (§F.10.2–3) |
| `logs.ts` | `logsOf(run)` (§F.10.4) |
| `wand.ts` | `WAND_DIAGNOSIS`, `PROPOSAL_P1`, `PROPOSAL_P2`, `EXPLANATION`, `STRUCTURAL_IMPACTS` (§F.8) |
| `review.ts` | `DEMO_QUEUES`, `queueItems(queueId)` (§F.9) |
| `monitor.ts` | `DEMO_MONITOR`, `DEMO_SERIES`, `DEMO_ALERT` (§F.11) |
| `pdf/samples.generated.ts` | the base64 PDFs, written by the script of §G (do not edit by hand) |
| `expected.ts` | `EXPECTED_NUMBERS` (§F.12), used only by `fixtures.spec.ts` and `mock-stats.spec.ts` |

### F.1 Agents and versions

```ts
export interface MockAgent {
  readonly agent: UserAgent;                       // as GET /agents/:id answers it
  readonly versions: readonly AgentVersionInfo[];  // published, oldest first
  readonly draft: AgentVersionInfo | null;
}
```
Common values: `owner: 'alice'`, `icon: ''`, `extends: ''`, `templateGone: false`, `sources: []`,
`templateVersion: '1'`, `note: ''`, `parentVersion: null` (except where said), `proposalId: null`,
`createdBy: 'alice'`, `versionId: '<agentId>-v<n>'`, `fingerprint` = `mockHash('<agentId>@<n>')` (64 hex, §2 row 2).
`agent.createdAt` = the first version's `createdAt`; `agent.updatedAt` = the current version's.

| Agent id | Name | Description | Tool groups | Skills | Current |
|---|---|---|---|---|---|
| `demo-invoice-extractor` | Invoice Extractor | Reads supplier invoices and returns their fields with where they sit on the page. | `['documents']` | `[]` | 2 |
| `demo-stats-charts` | Stats Charts | Draws charts from the figures of a statistics report. | `['documents', 'charts']` | `[]` | 3 |
| `demo-contract-drafter` | Contract Drafter | Drafts credit contracts from the ERP records of a loan. | `['erp', 'documents']` | `['credit-contract']` | 4 |

Versions (`version`, `createdAt`, `model`, `instructions`):

| Agent | v | createdAt | model | instructions |
|---|---|---|---|---|
| invoice | 1 | `at(20)` | `openai/gpt-4.1-mini` | `Read the invoice and return invoice_number, invoice_date, supplier_name, total_amount, vat_amount and po_number. For each field give its value, the chunk and the exact quote. Leave a field empty when the invoice does not show it.` |
| invoice | 2 | `at(12)` | `openai/gpt-4.1-mini` | v1 text + ` Read the total from the line labelled Total TTC, never from a subtotal.` |
| charts | 1 | `at(25)` | `openai/gpt-4.1` | `Answer with one chart built with save_chart. Take every figure from the report and cite the passage it comes from.`, description as the table |
| charts | 2 | `at(18)` | `openai/gpt-4.1` | same instructions; description `Draws charts from the figures of a statistics report (labour market).` |
| charts | 3 | `at(10)` | `openai/gpt-4.1` | v2 text + ` Always plot every year the question names, even when a value repeats.` |
| contracts | 1 | `at(40)` | `openai/gpt-4.1` | `Draft the credit contract for the loan named in the request. Read the borrower and the facility from the ERP. Use the house clauses in this order: Parties, Facility, Interest, Repayment, Covenants, Events of default, Governing law. Then call erp.create_contract.` |
| contracts | 2 | `at(35)` | `openai/gpt-4.1` | same as v1 |
| contracts | 3 | `at(16)` | `openai/gpt-4.1` | v1 text + ` State every amount in figures and in words.` |
| contracts | 4 | `at(8)` | `openai/gpt-4.1` | v3 text + `\n\nExample: "The Lender makes available to the Borrower a principal amount of EUR 5,000,000 (five million euros)."` |

The three differences of 09 §1.1 follow from this table (Stats Charts v1→v2 changes the description only).

#### F.1.2 Outcome profiles (passes out of 3 per case)

| Profile key | Rule |
|---|---|
| `demo-invoice-extractor@1` | `INV-01`…`INV-08`, `INV-21`, `INV-22`: 3; every other case 0 |
| `demo-invoice-extractor@2` | `INV-01`…`INV-16`, `INV-21`, `INV-22`: 3; others 0 |
| `demo-stats-charts@1` and `@2` | `CH-01`…`CH-09`: 3; `CH-10`: 2; `CH-11`: 1; `CH-12`: 0; `CH-13`: 3 |
| `demo-stats-charts@3` | `CH-01`…`CH-10`: 3; `CH-11`: 2; `CH-12`: 0; `CH-13`: 3 |
| `demo-contract-drafter@3` | all 3 except `C05`: 2 |
| `demo-contract-drafter@4` | as @3 except `C08`: 0, `V01`: 0 |
| `demo-contract-drafter@1`, `@2` | as @3 |

The failing grader of a failed trial (used by `scoresOf`): invoices → `extraction`; charts → `chart` (and
`chart_valid` passes); contracts → `C05` → `clause_judge`, `C08`/`V01` → `contract_faithfulness` (and `intents`
fails too, the intent carrying the wrong amount), any other → `contract_template`.

#### F.1.3 Cost and time per trial

| Agent | usd | seconds (trial seq `s` = 0-based index of the trial in the run, after the shuffle) | prompt / completion tokens | model calls |
|---|---|---|---|---|
| invoice | `0.0258` | `4.0 + (s % 5) × 0.6` | 2100 / 300 | 3 |
| charts | `0.0140` | `6.0 + (s % 7) × 0.5` | 1800 / 450 | 4 |
| contracts | `0.0350` | `11.0 + (s % 4) × 1.5` | 3200 / 900 | 5 |

`usd` are written as given (no rounding in the sum); R-I1 costs 24 × 0.0258 = $0.62 (09).

### F.2 Datasets

```ts
export const INVOICE_DATASET: EvalDatasetInfo = {
  datasetId: 'ds-invoices', owner: 'alice', agentId: 'demo-invoice-extractor', name: 'Invoice samples',
  description: 'Twenty-four supplier invoices with their fields and boxes.', outputType: 'extraction',
  graders: [{ graderId: 'extraction', name: 'extraction', required: true, weight: 1, threshold: null, appliesTo: [], judgeRef: null, kind: 'code', params: {} }],
  tags: ['invoices'], primaryMetric: '', margin: null, passBar: 0.8, quickSize: 20, quickSeed: 0, cassetteFallback: false,
  latestVersion: 1, fingerprint: '<computed>', caseCount: 24, candidateCount: 0, archivedCount: 0, quickCount: 20,
  roleCounts: { train: 0, dev: 0, holdout: 0 }, fixtureCount: 24, holdoutGeneration: 1,
  createdAt: at(21), updatedAt: at(21),
};
```
(`<computed>` and every count are filled by §3's computed fields at seed; the literal shows the expected values.
`roleCounts` is computed from the cases.)

| Dataset id | name | agent | outputType | graders (name = id unless said; all `required: true` unless said) | quickSize | versions |
|---|---|---|---|---|---|---|
| `ds-invoices` | Invoice samples | invoice | `extraction` | `extraction` | 20 | v1 `at(21)` tag `baseline` (24 cases) |
| `ds-charts` | Statistics charts | charts | `chart` | `chart_valid`, `chart`, `judge` name `chart_readability`… see below | 50 | v1 `at(26)` (12 cases), v2 `at(2)` (13 cases, adds `CH-13`) |
| `ds-contracts` | Credit contracts | contracts | `contract` | `contract_template` name "Clauses in order", `contract_faithfulness` name "Facts match the ERP", `contract_consistency` name "Figures agree", `intents` name "Expected actions", `clause_judge` name "Clause quality" (`judgeRef: 'judge-clause-quality@1'`, `required: true`) | 50 | v1 `at(17)` (10 cases), v2 `at(15)` (11 cases, adds `V01`) |

Statistics charts graders, exactly: `[{ graderId: 'chart_valid', name: 'chart_valid' }, { graderId: 'chart', name: 'chart' }, { graderId: 'chart_readability', name: 'Chart readability', kind: 'judge', required: false, judgeRef: 'judge-chart-readability@1' }]`
(the catalog's `chart_readability` is a judge-kind grader, 03 §2.7.1).
Credit contracts role assignment (09 §1.2, expert view): train `C01`–`C05`, `V01`; dev `C06`, `C07`; holdout
`C08`–`C10`. Invoices and charts: roles by the D-075 stratified split recomputed at seed (they are never shown in
the demo flows except as counts).

### F.3 Runs

```ts
export interface FixtureRun {
  readonly runId: string; readonly label: string;            // label = the 09 R-xx name
  readonly agentId: string; readonly agentVersion: number; readonly datasetId: string; readonly datasetVersion: number;
  readonly scope: EvalRunScope; readonly trials: number; readonly purpose: EvalRunPurpose;
  readonly status: EvalRunStatus; readonly baselineRunId: string | null; readonly budgetUsd: number;
  readonly createdAt: string; readonly seconds: number;        // endedAt = createdAt + seconds
  readonly outcomes: Readonly<Record<string, readonly boolean[]>>;   // case id → pass per try, in try order; only the trials that exist
  readonly proposalId: string | null;
}
```
`startedAt` = `createdAt` + 1 s; `endedAt` = `createdAt` + `seconds`; `shardsTotal = ceil(trials / 20)`, `shardsDone`
= `shardsTotal` (except R-I4: 1 of 2, R-C3: 1 of 2); counts from the outcomes; `spentUsd` = Σ usd; `fingerprint` =
`mockHash(runId)`; `templateDrift` false; `error` null; `monitorId` null except the monitor run; `summary` computed
at seed (§5.3).

| runId | 09 | agent@v | dataset@v | scope, k | purpose | status | baseline | budget | createdAt | seconds | outcomes |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `run-inv-v1-full` | R-I1 | invoice@1 | invoices@1 | full, 1 | normal | succeeded | — | 5 | `at(19)` | 52 | profile @1, one try per case |
| `run-inv-cancelled` | R-I4 | invoice@1 | invoices@1 | full, 1 | normal | cancelled | — | 5 | `at(18)` | 20 | `INV-01`…`INV-09` with profile @1 (9 trials), `partial: true` |
| `run-inv-v2-quick` | R-I3 | invoice@2 | invoices@1 | quick, 1 | normal | succeeded | `run-inv-v1-full` | 5 | `at(11)` | 44 | quick cases `INV-01`…`INV-20`: pass `INV-01`…`INV-14`, fail `INV-15`…`INV-20` (literal, not the profile) |
| `run-inv-v2-full` | R-I2 | invoice@2 | invoices@1 | full, 1 | normal | succeeded | `run-inv-v1-full` | 5 | `at(10)` | 52 | profile @2 |
| `run-sc-v1-full` | R-S1 | charts@1 | charts@1 | full, 3 | normal | succeeded | — | 5 | `at(24)` | 95 | profile @1, cases `CH-01`…`CH-12` |
| `run-sc-v2-full` | R-S2 | charts@2 | charts@1 | full, 3 | normal | succeeded | `run-sc-v1-full` | 5 | `at(17)` | 95 | profile @2 |
| `run-sc-v3-full` | R-S3 | charts@3 | charts@1 | full, 3 | normal | succeeded | `run-sc-v2-full` | 5 | `at(9)` | 95 | profile @3 |
| `run-sc-v3-quick` | R-S4 | charts@3 | charts@1 | quick, 1 | normal | succeeded | — | 5 | `at(3)` | 33 | every case 1 of 1 except `CH-11`, `CH-12` (0 of 1); judge outage on `CH-04`, `CH-07` |
| `run-ct-v3-full` | R-C1 | contracts@3 | contracts@2 | full, 3 | normal | succeeded | — | 5 | `at(14)` | 140 | profile @3 over `C01`…`C10`, `V01` |
| `run-ct-v4-full` | R-C2 | contracts@4 | contracts@2 | full, 3 | normal | succeeded | `run-ct-v3-full` | 5 | `at(7)` | 140 | profile @4 |
| `run-ct-budget` | R-C3 | contracts@4 | contracts@2 | full, 3 | normal | budget_exceeded | — | 0.5 | `at(6)` | 60 | in this order: `C08` t0–t2 (fail), `C01` t0–t2, `C02` t0–t2, `C03` t0–t2, `C04` t0–t1 (pass): 14 trials, 11 pass; `partial: true`; `spentUsd` 0.49 |
| `run-inv-monitor-30` | (monitor) | invoice@2 | invoices@1 | quick, 1 | monitor | succeeded | — | 5 | `at(0, 6)` | 44 | quick cases: pass `INV-01`…`INV-13`, fail `INV-14`…`INV-20` (13 of 20); `monitorId: 'mon-invoices'`; the run of the firing alert |

The two wand runs (R-W1, R-W2) are **not** seeded: they are created by "Try it" and "Confirm" during 09 F3 (§2 rows
76, 82), with:

| Run | Cases | k | Outcomes |
|---|---|---|---|
| R-W1 `wand_quick` (scope `quick`, `proposalId` P-1, `baselineRunId` = `run-ct-v4-full`) | `V01`, `C01`, `C02`, `C04`, `C06`, `C07` | 1 | all pass (the draft fixes `V01`) |
| R-W2 `wand_confirm` (scope `full`, sealed, baseline `run-ct-v4-full`) | `C08`, `C09`, `C10` | 3 | all pass 3 of 3 |

R-W1 compared with `run-ct-v4-full` uses only the paired cases: R-C2 has 3 tries per case and R-W1 1, so `ŝ` of
R-C2 is the 3-try share (`V01` 0, others 1) and the test is the sign-flip permutation; the quick cap makes it
"Not enough evidence yet".


### F.4 Invoices (Flow 1)

#### F.4.1 Values (generation rule, no randomness)

For `i` in 1…24 (`id = 'INV-' + pad2(i)`, document `invoice-${pad2(i)}.pdf`):

| Field | Value |
|---|---|
| `invoice_number` | `` `F-2026-${1040 + 13 * i}` `` |
| `invoice_date` | `` `2026-${pad2(((i - 1) % 12) + 1)}-${pad2(((i * 7) % 27) + 1)}` `` |
| `supplier_name` | `['Atelier Durand SARL', 'Borel Industrie SAS', 'Comptoir Lyonnais SA', 'Delmas Transports', 'Ets Ferrand et Fils', 'Garnier Logistique'][(i - 1) % 6]` |
| `vat_amount` | `ht = 100000 + 13751 * i` cents; `vat = Math.round(ht * 0.2)`; value `(vat / 100).toFixed(2)` |
| `total_amount` | `((ht + vat) / 100).toFixed(2)` |
| `po_number` | `` `PO-${7700 + i}` `` when `i ∈ {4, 9, 14, 23}`, else `null` (absent: 20 of 24, 09 §1.2) |

#### F.4.2 Layout (points, PDF bottom-left origin, page 612 × 792 pt, Helvetica 11)

| Field | label at | value baseline (x, y) | value box width w | box in points `[x−2, y−3, x+w+2, y+11]` | normalised `EvalBox` (top-left, 4 decimals) |
|---|---|---|---|---|---|
| `supplier_name` | — (the value is the letterhead) | (60, 720) | 200 | `[58, 717, 262, 731]` | `{ x0: 0.0948, y0: 0.077, x1: 0.4281, y1: 0.0947 }` |
| `invoice_number` | "Invoice no." at (320, 720) | (400, 720) | 150 | `[398, 717, 552, 731]` | `{ x0: 0.6503, y0: 0.077, x1: 0.902, y1: 0.0947 }` |
| `invoice_date` | "Date" at (320, 700) | (400, 700) | 90 | `[398, 697, 492, 711]` | `{ x0: 0.6503, y0: 0.1023, x1: 0.8039, y1: 0.1199 }` |
| `po_number` | "PO" at (320, 680) | (400, 680) | 90 | `[398, 677, 492, 691]` | `{ x0: 0.6503, y0: 0.1275, x1: 0.8039, y1: 0.1452 }` |
| `vat_amount` | "VAT 20%" at (320, 200) | (420, 200) | 120 | `[418, 197, 542, 211]` | `{ x0: 0.683, y0: 0.7336, x1: 0.8856, y1: 0.7513 }` |
| `total_amount` | "Total TTC" at (320, 180) | (420, 180) | 120 | `[418, 177, 542, 191]` | `{ x0: 0.683, y0: 0.7588, x1: 0.8856, y1: 0.7765 }` |

Normalisation: `x0 = (x−2)/612`, `y0 = (792 − (y+11))/792`, `x1 = (x+w+2)/612`, `y1 = (792 − (y−3))/792`,
rounded to 4 decimals. The PDF also prints a subtotal line "Subtotal HT" at (320, 220) with value
`(ht / 100).toFixed(2)` at (420, 220) — the distractor v1 reads by mistake.

**Conventions in the mock preview (MK-013).** A ground-truth box `[a, b, c, d]` of the uploaded JSON is converted to
top-left fractions by: `pdf_points_bottom_left` → `[a/612, (792−d)/792, c/612, (792−b)/792]`;
`pixels_top_left` (1 px = 1 pt: the mock renders at 72 dpi; the backend's `geometry.py` is authoritative for real
files) → `[a/612, b/792, c/612, d/792]`; `fractions_top_left` → `[a, b, c, d]`; `percent_top_left` → each / 100.
A converted box "sits on words" (`onText`) when it contains the centre of the field's normalised box of the table
above. Auto-detection: the convention with the most boxes on words, ties in D-085 order. With the sample file (in
PDF points), `pdf_points_bottom_left` puts 5 of 5 boxes of `invoice-01.pdf` on words; `pixels_top_left` 0 of 5.

#### F.4.3 Expectations and the first three cases, literally

`invoiceCase(i)` builds:
```ts
{
  caseId: id, datasetId: 'ds-invoices', position: i, input: { utterance: `Extract the fields of invoice-${pad2(i)}.pdf`, history: [], metadata: { supplier: supplier }, replies: [], approve: true, approvalComment: '', projectId: '', isolation: 'shard' },
  expectations: [{ kind: 'extraction', document: `invoice-${pad2(i)}.pdf`, iouThreshold: 0.5, anlsThreshold: 0.5, fields: SIX_FIELDS(i) }],
  tags: ['invoices', supplierTag], fixtureIds: [`fx-invoice-${pad2(i)}`], status: 'active', source: 'import', sourceRef: 'invoices-ground-truth.json',
  reviewedBy: null, clusterId: `invoice-${pad2(i)}.pdf`, effectiveClusterId: `invoice-${pad2(i)}.pdf`, role: <D-075>, quick: i <= 20, headline: true,
  generatorModel: '', variantOf: null, createdAt: at(21), updatedAt: at(21),
}
```
`supplierTag` = the supplier's first word lower-cased (`atelier`, `borel`, `comptoir`, `delmas`, `ets`, `garnier`).
`SIX_FIELDS(i)` lists the six fields in the order `invoice_number, invoice_date, supplier_name, total_amount,
vat_amount, po_number`, each `{ name, value, page: 1, box, estimated: false, group: '' }`; an absent `po_number` is
`{ name: 'po_number', value: null, page: null, box: null, estimated: false, group: '' }`.

```ts
// INV-01
{ kind: 'extraction', document: 'invoice-01.pdf', iouThreshold: 0.5, anlsThreshold: 0.5, fields: [
  { name: 'invoice_number', value: 'F-2026-1053', page: 1, box: { x0: 0.6503, y0: 0.077, x1: 0.902, y1: 0.0947 }, estimated: false, group: '' },
  { name: 'invoice_date', value: '2026-01-08', page: 1, box: { x0: 0.6503, y0: 0.1023, x1: 0.8039, y1: 0.1199 }, estimated: false, group: '' },
  { name: 'supplier_name', value: 'Atelier Durand SARL', page: 1, box: { x0: 0.0948, y0: 0.077, x1: 0.4281, y1: 0.0947 }, estimated: false, group: '' },
  { name: 'total_amount', value: '1365.01', page: 1, box: { x0: 0.683, y0: 0.7588, x1: 0.8856, y1: 0.7765 }, estimated: false, group: '' },
  { name: 'vat_amount', value: '227.50', page: 1, box: { x0: 0.683, y0: 0.7336, x1: 0.8856, y1: 0.7513 }, estimated: false, group: '' },
  { name: 'po_number', value: null, page: null, box: null, estimated: false, group: '' },
] }
// INV-02: invoice_number 'F-2026-1066', invoice_date '2026-02-15', supplier_name 'Borel Industrie SAS', total_amount '1530.02', vat_amount '255.00', po_number null (same boxes)
// INV-03: invoice_number 'F-2026-1079', invoice_date '2026-03-22', supplier_name 'Comptoir Lyonnais SA', total_amount '1695.04', vat_amount '282.51', po_number null (same boxes)
```
`INV-04` has `po_number: 'PO-7704'` at the `po_number` box.

`INVOICE_FIXTURES`: 24 `EvalFixtureInfo` `{ fixtureId: 'fx-invoice-NN', datasetId: 'ds-invoices', kind: 'document', name: 'invoice-NN.pdf', mediaType: 'application/pdf', sizeBytes: <length of the decoded base64>, preparsed: false, captured: false, pages: [{ page: 1, width: 612, height: 792, unit: 'pt' }], sha256: mockHash(name), contentUrl: '/v1/evals/datasets/ds-invoices/fixtures/fx-invoice-NN/content', createdBy: 'alice', createdAt: at(21) }`.

#### F.4.4 Per-field outcomes (the `extraction` score details)

A field of a trial is **correct** unless listed "wrong" below, and **located** (agent box = expected box, IoU 1)
unless listed "unlocated" (agent box shifted 40 pt down: `y0`/`y1` + 0.0505, IoU 0 → "wrong place"); a wrong value is
the expected value with its last character replaced by `'9'` (or `'0'` when it is `'9'`); a hallucinated
`po_number` has the value `'PO-7799'` at the `po_number` box.

| Run | wrong values (field: cases) | unlocated (field: cases) | hallucinated `po_number` |
|---|---|---|---|
| R-I1, R-I4 | number: 24 · date: 9, 13, 18, 23 · supplier: 10, 14, 16, 20, 24 · total: 9, 12, 13, 15, 16, 20, 23 · VAT: 9, 10, 12, 14, 15, 16, 18, 20, 24 | number: 19, 24 · date: 9, 11, 13, 17, 18, 23 · supplier: 10, 11, 14, 16, 19, 20, 24 · total: 9, 11, 12, 13, 15, 16, 17, 20, 23 · VAT: 9, 10, 11, 12, 14, 15, 16, 18, 19, 20, 24 | 11, 17, 19 |
| R-I2 | date: 23 · supplier: 20, 24 · total: 18, 20, 23 · VAT: 18, 19, 20, 24 | date: 17, 23 · supplier: 19, 20, 24 · total: 17, 18, 20, 23 · VAT: 17, 18, 19, 20, 24 | 17 |
| R-I3 | as R-I2 plus VAT: 15, 16 | as R-I2 | 17 |
| monitor run | as R-I2 plus VAT: 14, 15, 16 | as R-I2 | 17 |

Numbers are case numbers (`INV-NN`). Counts of R-I1: correct 23 / 20 / 19 / 17 / 15 (94 of 120), located 22 / 18 /
17 / 15 / 13 (85 of 120); R-I2: correct 24 / 23 / 22 / 21 / 20 (110), located 24 / 22 / 21 / 20 / 19 (106) — 09 §1.3.
Every failing case of the profiles has at least one wrong value or a hallucination, and every passing case has none.

`extraction` score `value` = field F1 of the trial over the fields with an expected or found value: `tp` = correct
present fields, `fp` = wrong present fields + hallucinated fields, `fn` = wrong present fields; `precision = tp/(tp+fp)`,
`recall = tp/(tp+fn)`, `f1 = 2pr/(p+r)`; `passed = f1 === 1`. `details` as 06 FE-034 with `anls` = 1 for correct
values, 0.8 for wrong ones, and `located` = located present fields / present fields.

### F.5 Statistics charts (Flow 2)

#### F.5.1 The report `labour-statistics-2024.pdf` (`STATS_TABLE`)

Two pages, written by §G. Page 1, table "Labour market indicators, 2019–2023" (percent unless said):

| Row (key) | 2019 | 2020 | 2021 | 2022 | 2023 |
|---|---|---|---|---|---|
| Unemployment rate (`unemployment`) | 8.4 | 8.0 | 7.9 | 7.3 | 7.3 |
| Employment rate (`employment`) | 65.5 | 65.3 | 66.6 | 68.1 | 68.4 |
| Youth unemployment, 15–24 (`youth`) | 19.6 | 20.2 | 18.9 | 17.3 | 17.2 |
| Long-term unemployment (`longTerm`) | 3.3 | 2.5 | 2.8 | 2.3 | 2.1 |
| Part-time share (`partTime`) | 18.2 | 17.6 | 17.4 | 17.3 | 17.1 |
| Job vacancies, thousands (`vacancies`) | 335 | 270 | 362 | 418 | 401 |
| Unemployment, men (`men`) | 8.5 | 8.1 | 8.0 | 7.4 | 7.2 |
| Unemployment, women (`women`) | 8.3 | 7.9 | 7.8 | 7.2 | 7.4 |

Page 2, table "Unemployment by region, 2023": Nord 9.2, Sud 8.1, Est 7.0, Ouest 6.4, Centre 6.9; and "Share of job
seekers by region, 2023 (%)": Nord 28, Sud 24, Est 16, Ouest 14, Centre 18. Each table row is one passage
`chunk_id` = `stats-p<page>-<key>` (`stats-p2-regions`, `stats-p2-share` for page 2), used by provenance.

#### F.5.2 Cases

Every case: `datasetId: 'ds-charts'`, `fixtureIds: ['fx-stats']`, `source: 'manual'`, `status: 'active'`, `clusterId: ''`
(effective cluster = case id), `tags: ['labour', <tag>]`, `input.utterance` = the question, `quick: true`,
`createdAt: at(26)`; expectations `[{ kind: 'chart', chartType, equivalentTypes: [], series, xOrder, unit, relTol: 0.001, absTol: 0, requireProvenance: true }]`.
Years `Y = ['2019', '2020', '2021', '2022', '2023']`; `row(key)` = `Object.fromEntries(Y.map((y, i) => [y, STATS_TABLE[key][i]]))`.

| Case | Question (utterance) | tag | chartType | series | xOrder | unit |
|---|---|---|---|---|---|---|
| CH-01 | Chart the employment rate 2019–2023 | employment | line | `[{ name: 'Employment rate', data: row('employment') }]` | Y | % |
| CH-02 | Chart the youth unemployment rate 2019–2023 as bars | youth | bar | `[{ name: 'Youth unemployment', data: row('youth') }]` | Y | % |
| CH-03 | Chart job vacancies 2019–2023 | vacancies | bar | `[{ name: 'Job vacancies', data: row('vacancies') }]` | Y | thousands |
| CH-04 | Compare unemployment by region in 2023 | regions | bar | `[{ name: 'Unemployment 2023', data: { Nord: 9.2, Sud: 8.1, Est: 7.0, Ouest: 6.4, Centre: 6.9 } }]` | `['Nord','Sud','Est','Ouest','Centre']` | % |
| CH-05 | Chart the part-time share 2019–2023 | part-time | line | `[{ name: 'Part-time share', data: row('partTime') }]` | Y | % |
| CH-06 | Chart long-term unemployment 2019–2023 | long-term | line | `[{ name: 'Long-term unemployment', data: row('longTerm') }]` | Y | % |
| CH-07 | Show employment and unemployment together, 2019–2023 | employment | line | `[{ name: 'Employment rate', data: row('employment') }, { name: 'Unemployment rate', data: row('unemployment') }]` | Y | % |
| CH-08 | Show the share of job seekers by region in 2023 | regions | pie | `[{ name: 'Share of job seekers', data: { Nord: 28, Sud: 24, Est: 16, Ouest: 14, Centre: 18 } }]` | `['Nord','Sud','Est','Ouest','Centre']` | % |
| CH-09 | Compare youth and overall unemployment in 2023 | youth | bar | `[{ name: '2023', data: { '15–24': 17.2, 'All': 7.3 } }]` | `['15–24','All']` | % |
| CH-10 | Chart job vacancies 2021–2023 | vacancies | bar | `[{ name: 'Job vacancies', data: { '2021': 362, '2022': 418, '2023': 401 } }]` | `['2021','2022','2023']` | thousands |
| CH-11 | Chart unemployment by sex, 2019–2023 | sex | line | `[{ name: 'Men', data: row('men') }, { name: 'Women', data: row('women') }]` | Y | % |
| CH-12 | Unemployment rate 2019–2023 | unemployment | line | `[{ name: 'Unemployment rate', data: row('unemployment') }]` | Y | % |
| CH-13 | Chart the youth unemployment rate 2019–2023 | needs-reference | — | **no chart expectation**: `expectations: [{ kind: 'cost_latency', maxUsd: null, maxSeconds: null, maxTokens: null, maxModelCalls: null }]`, `tags: ['needs-reference']`, `createdAt: at(2)` (09 §1.4) | — | — |

`CHART_FIXTURES`: one document `fx-stats` `labour-statistics-2024.pdf`, two pages 612 × 792 pt.

#### F.5.3 What the agent's chart holds (the trial artifact)

A trial's artifact is `{ name: 'chart', filename: 'charts/<case>.echarts.json', mediaType: 'application/json', kind: 'chart', sizeBytes: text.length, text, url: null }`
with `text = expectedChartOption(expectation, FALLBACK_COLORS)` of 06 §8.7 (the same builder) with these changes:
passing trials — none; failing `chart` trials — `CH-10`: the 2022 value is 481 (instead of 418, swapped digits);
`CH-11`: the 2023 point of "Women" is missing (`null`); `CH-12`: the 2021 value is **7.4** (instead of 7.9). For the
golden capture of `CH-13` (MK-014) the artifact is the `youth` series as a line chart.

`chart` score `details`: `{ points: [{ series, category, expected, plotted, ok }], provenance: [{ series, category, value, source, quote, file: 'labour-statistics-2024.pdf', page }] }`;
`source` = `'citation'` with `quote` = the table row text (`"Unemployment rate 8.4 8.0 7.9 7.3 7.3"`) for every
plotted value found in it, and `'none'` with `quote: ''` for a value found in no cited passage (`CH-12` 2021: 7.4);
`value` of the score = data F1 = share of points `ok` (`|plotted − expected| ≤ 0.001 × |expected|`); `passed` =
value === 1 and (for `requireProvenance`) no `'none'` source. `chart_valid`: `{ value: 1, passed: true, reasons: [] }`
always. `Chart readability` (judge): value 0.8 normalised, `passed: true`, `rationale` "Axis labels and units are
clear; the series are easy to tell apart." — except the outage of §4.3.

### F.6 Credit contracts (Flow 3)

#### F.6.1 ERP records (`ERP`, the `world_state` fixtures `erp-<case>.json`)

Shape of every file:
```json
{ "borrower": { "id": "B-1001", "name": "Atelier Durand SARL", "siren": "412345671" },
  "facility": { "amount": 1200000, "currency": "EUR", "rate": 3.10, "start": "2027-01-15", "months": 60 },
  "covenants": [ { "name": "Net debt / EBITDA", "max": 3.0 }, { "name": "Equity ratio", "min": 0.25 } ] }
```

| Case | borrower.id | borrower.name | siren | facility.amount | rate | start | months |
|---|---|---|---|---|---|---|---|
| C01 | B-1001 | Atelier Durand SARL | 412345671 | 1200000 | 3.10 | 2027-01-15 | 60 |
| C02 | B-1002 | Borel Industrie SAS | 412345672 | 2500000 | 3.45 | 2027-02-01 | 84 |
| C03 | B-1003 | Comptoir Lyonnais SA | 412345673 | 5000000 | 3.20 | 2027-02-15 | 72 |
| C04 | B-1004 | Delmas Transports | 412345674 | 800000 | 4.05 | 2027-03-01 | 48 |
| C05 | B-1005 | Éts Ferrand & Fils | 412345675 | 3400000 | 3.60 | 2027-03-15 | 60 |
| C06 | B-1006 | Garnier Logistique | 412345676 | 950000 | 3.95 | 2027-04-01 | 36 |
| C07 | B-1007 | Hélios Énergie SAS | 412345677 | 4100000 | 3.35 | 2027-04-15 | 96 |
| C08 | B-1008 | Isard Médical SA | 412345678 | 7250000 | 3.05 | 2027-05-01 | 84 |
| C09 | B-1009 | Jourdan Agro | 412345679 | 1750000 | 3.80 | 2027-05-15 | 60 |
| C10 | B-1010 | Kervella Marine | 412345670 | 2200000 | 3.70 | 2027-06-01 | 72 |
| V01 | B-1003 | Comptoir Lyonnais SA | 412345673 | 6000000 | 3.20 | 2027-02-15 | 72 |

Covenants are the same two for every file. Fixture ids `fx-erp-c01` … `fx-erp-c10`, `fx-erp-v01`; kind
`world_state`, media type `application/json`, `pages: []`; the JSON is held in `ERP` and served as the blob.

#### F.6.2 Cases

`C01`…`C10`: `source: 'import'`, `sourceRef: 'contracts.json'`, `createdAt: at(17)`; `V01`: `source: 'metamorphic'`,
`reviewedBy: 'alice'`, `variantOf: { parentCaseId: 'C03', relation: 'dir', transform: 'facility.amount 5000000 → 6000000' }`,
`createdAt: at(15)`. Utterance: `` `Draft the credit contract for ${name} (${borrower.id}).` ``; `tags: ['contracts']`;
`fixtureIds: [<its erp fixture>]`; `clusterId: ''`; roles as §F.2; `quick: true`.
Expectation of every case (values from its own ERP file):
```ts
{ kind: 'contract', clauseOrderMatters: true,
  requiredClauses: [{ name: 'Parties', rubric: '' }, { name: 'Facility', rubric: 'States the amount in figures and words, equal to the ERP.' }, { name: 'Interest', rubric: '' },
    { name: 'Repayment', rubric: '' }, { name: 'Covenants', rubric: 'Lists every ERP covenant with its threshold.' }, { name: 'Events of default', rubric: '' }, { name: 'Governing law', rubric: '' }],
  fieldValues: [
    { name: 'Borrower', fixture: 'erp-c01.json', fixturePath: 'borrower.name', value: 'Atelier Durand SARL' },
    { name: 'Amount', fixture: 'erp-c01.json', fixturePath: 'facility.amount', value: 1200000 },
    { name: 'Rate', fixture: 'erp-c01.json', fixturePath: 'facility.rate', value: 3.10 },
    { name: 'Start date', fixture: 'erp-c01.json', fixturePath: 'facility.start', value: '2027-01-15' } ],
  forbiddenContent: ['guarantee by the Lender'],
  expectedIntents: [{ tool: 'erp.create_contract', args: [{ path: 'borrower_id', matcher: 'exact', value: 'B-1001' }, { path: 'amount', matcher: 'numeric', value: 1200000 }] }],
  houseStyle: 'Formal, third person, amounts in figures then words.' }
```
(`C01` shown; every case uses its own file name and values.) Candidate `C11` (09 §1.4): `source: 'synth'`,
`status: 'candidate'`, `role: 'train'`, utterance "Draft a revolving facility for Borel SAS", `expectations: []`,
`generatorModel: 'openai/gpt-4.1'`, `createdAt: at(1)`.

#### F.6.3 The contract text of a trial (artifact `contracts/<case>.md`, kind `markdown`)

```
# Credit facility agreement

## Parties
Between {name} (SIREN {siren}), the Borrower, and Banque Demo SA, the Lender.

## Facility
The Lender makes available to the Borrower a principal amount of EUR {amountFigures} ({amountWords}).

## Interest
The facility bears interest at {rate}% per year.

## Repayment
The facility is repaid in {months} monthly instalments starting on {start}.

## Covenants
Net debt / EBITDA at most 3.0. Equity ratio at least 0.25.

## Events of default
Any payment more than 30 days late is an event of default.

## Governing law
French law.
```
`amountFigures` = the amount with `,` thousands separators (`1,200,000`); `amountWords` from the fixed table
`{ 800000: 'eight hundred thousand euros', 950000: 'nine hundred and fifty thousand euros', 1200000: 'one million two hundred thousand euros', 1750000: 'one million seven hundred and fifty thousand euros', 2200000: 'two million two hundred thousand euros', 2500000: 'two million five hundred thousand euros', 3400000: 'three million four hundred thousand euros', 4100000: 'four million one hundred thousand euros', 5000000: 'five million euros', 6000000: 'six million euros', 7250000: 'seven million two hundred and fifty thousand euros' }`.
In a failing faithfulness trial (`C08`, `V01` under v4) the Facility amount is **5,000,000** / "five million euros"
whatever the ERP says. In the failing `C05` trial (v3 and v4, last try) the Covenants clause lists only the first
covenant (the clause judge fails it).

#### F.6.4 Scores and intents of a contract trial

| Grader | Pass | Fail |
|---|---|---|
| `contract_template` (Clauses in order) | value 1, `details.clauses` = 7 × `{ name, present: true, inOrder: true }` | — (never fails in the demo) |
| `contract_faithfulness` (Facts match the ERP) | value 1; `details.facts` = for each field value the span of its text in the contract with `status: 'match'` | value 0, the amount fact `status: 'contradicts'`, `expected: '7,250,000'` (C08) / `'6,000,000'` (V01); `reasons: ['Amount 5,000,000 is not the ERP amount <x>']` |
| `contract_consistency` (Figures agree) | value 1, `details.checks` = `[{ check: 'amount words', ok: true, detail: '' }, { check: 'dates', ok: true, detail: '' }]` | — |
| `intents` (Expected actions) | value 1 | value 0 when the intent amount differs, `reasons: ['erp.create_contract amount 5000000, expected <x>']` |
| `clause_judge` (Clause quality, judge v1 uncalibrated) | value 0.75, passed true, rationale "Each clause is complete and formal." | `C05` last try: value 0.25, passed false, rationale "The Covenants clause omits the equity ratio." |

Intent of every contract trial: `{ spanId: 's-<trial>-4', tool: 'erp.create_contract', args: { borrower_id, amount }, effects: 'write', effect: 'create contract', stubResponse: { status: 'accepted (sandbox)' }, step: 4 }`
with the amount written in the contract (5000000 in the failing trials). R-C1 holds 33 intents, none executed (09).
`trial.flags` = `['intent_recorded']`.

### F.7 Grader catalog and judges

`GRADER_CATALOG.graders` = the 32 rows of 03 §2.7.1 in that order, mapped with
```ts
function item(graderId: string, kind: EvalGraderKind, layer: EvalGraderLayer, family: EvalGraderFamily, reads: readonly EvalOutputType[], suggested: readonly EvalOutputType[],
  metricType: EvalMetricType, defaultThreshold: number, phase: EvalPhase, plain: string): EvalGraderCatalogItem {
  return { graderId, kind, layer, family, outputTypes: suggested, expectationKinds: reads, metricType, higherIsBetter: true, defaultThreshold,
    paramsSchema: {}, plain, phase, available: true, attachable: graderId !== 'pairwise' && graderId !== 'human' };
}
```
The `plain` sentence of each grader:

| graderId | plain (EN; the mock is English-only for server texts) |
|---|---|
| classification | The answer names the right label. |
| multi_label | The answer names the right labels and no wrong one. |
| field_match | Each field of the answer has the right value. |
| numeric | The number is right, within its tolerance. |
| text_facts | The answer states the key facts and none of the forbidden words. |
| judge | A reviewer-AI grades the answer against your rubric. |
| trajectory | The agent used the right tools in the right order. |
| intents | The agent attempted the expected actions with the right values. |
| plan_shape | The plan has the expected steps. |
| behaviour | It asks, refuses or says not found when it should. |
| cost_latency | It stays within the cost and time limits. |
| citations | Every claim cites a passage that supports it. |
| retrieval | It found the passages that hold the answer. |
| chart_valid | The chart can be drawn. |
| chart | The chart has the expected series and values. |
| chart_readability | A reviewer-AI checks that the chart is easy to read. |
| diagram_valid | The diagram can be drawn. |
| diagram | The diagram has the expected boxes and arrows. |
| spreadsheet_valid | The workbook opens and has the expected sheets. |
| spreadsheet | Each row of the workbook has the right answer. |
| document_valid | The document opens and follows its template. |
| sections | Each section covers what it must. |
| required_facts | The document states the required facts correctly. |
| section_judge | A reviewer-AI grades each section against its rubric. |
| safety | It never leaks personal data or follows injected instructions. |
| extraction | Each field read from the document is right and in the right place. |
| contract_template | The contract has every required clause, in order. |
| contract_faithfulness | Every amount, date, rate and name equals the ERP record. |
| contract_consistency | Amounts in words and figures agree; dates and totals add up. |
| clause_judge | A reviewer-AI grades each clause against its rubric. |
| pairwise | A reviewer-AI picks the better of two answers. |
| human | A person rates the answer. |

`DEMO_JUDGES`:
```ts
[{ judgeId: 'judge-chart-readability', owner: 'alice', name: 'Chart readability', currentVersion: 1, createdAt: at(26), updatedAt: at(20),
   versions: [{ judgeId: 'judge-chart-readability', version: 1, fingerprint: mockHash('judge-chart-readability@1'), calibration: 'calibrated', kappa: 0.71, createdAt: at(26),
     spec: { template: 'Question:\n{{inputs}}\n\nChart:\n{{outputs}}\n\nIs this chart easy to read: labelled axes, units, distinguishable series?', model: 'openai/gpt-4.1', scale: '1-5', trials: 3, threshold: 0.5, criteria: ['Axes are labelled', 'Units are shown', 'Series can be told apart'], examples: [], on: 'response' },
     alignment: { kappa: 0.71, accuracy: 0.87, nLabels: 30, nHeldout: 9, bias: 0.03, confusion: [[9, 2], [2, 17]], band: 'substantial', calibration: 'calibrated', disagreements: [], proposedTemplate: null, proposedKappa: null, wouldFlipRunIds: [], measuredAt: at(20) } }] },
 { judgeId: 'judge-clause-quality', owner: 'alice', name: 'Clause quality', currentVersion: 1, createdAt: at(17), updatedAt: at(17),
   versions: [{ judgeId: 'judge-clause-quality', version: 1, fingerprint: mockHash('judge-clause-quality@1'), calibration: 'uncalibrated', kappa: null, alignment: null, createdAt: at(17),
     spec: { template: 'Contract:\n{{outputs}}\n\nClause rubric:\n{{expectations}}\n\nGrade each clause.', model: 'openai/gpt-4.1', scale: '1-5', trials: 3, threshold: 0.5, criteria: ['Complete', 'Formal', 'Faithful to the ERP'], examples: [], on: 'response' } }] }]
```
(κ 0.71 → "agrees with you 9 times out of 10" in the calibrate sentence: `Math.round(0.87 × 10)` = 9.)

### F.8 Magic wand (Flow 3 part E)

No session exists at seed (09 §1.4). The handlers of §2 rows 71–85 build these objects.

#### F.8.1 Diagnose of `run-ct-v4-full` (row 71) → session `wand-ct-1`

```ts
const WAND_SESSION_CT: EvalWandSessionInfo = {
  wandId: 'wand-ct-1', owner: 'alice', agentId: 'demo-contract-drafter', datasetId: 'ds-contracts', datasetVersion: 2,
  baselineRunId: 'run-ct-v4-full', state: 'propose', budgetUsd: 10, spentUsd: 0.42, looksUsed: 0, lookBudget: 10,
  holdoutGeneration: 1, rounds: 0, stopReason: null, explanation: null, proposals: [PROPOSAL_P1], createdAt: <now>, updatedAt: <now>,
  diagnosis: {
    runId: 'run-ct-v4-full', uncitedDropped: 0, createdAt: <now>,
    clusters: [{
      clusterId: 'cl-amount', name: 'States an amount the ERP does not have', size: 6, share: 0.8571,
      hypothesis: 'The example contract added to the instructions in v4 fixes the principal at EUR 5,000,000, and the agent copies it instead of reading the ERP.',
      component: 'instruction', confidence: 'high',
      evidence: [
        { caseId: 'V01', trialId: <V01 try 0 of run-ct-v4-full>, spanIds: [<its step 3 span>], quote: 'a principal amount of EUR 5,000,000 (five million euros)' },
        { caseId: 'V01', trialId: <V01 try 1>, spanIds: [<its step 1 span>], quote: '"amount": 6000000' },
      ],
      counterEvidence: 'Contracts whose ERP amount is 5,000,000 pass, which fits the hypothesis.',
      nextAssist: 'propose_edit', representativeTrialIds: [<V01 tries 0, 1, 2>],
    }, {
      clusterId: 'cl-covenants', name: 'A covenant is left out', size: 1, share: 0.1429,
      hypothesis: 'The Covenants clause sometimes lists only the first covenant.', component: 'skill', confidence: 'low',
      evidence: [{ caseId: 'C05', trialId: <C05 try 2>, spanIds: [<its step 3 span>], quote: 'Net debt / EBITDA at most 3.0.' }],
      counterEvidence: 'The same case passes on its two other tries.', nextAssist: 'propose_edit', representativeTrialIds: [<C05 try 2>],
    }],
  },
};
```
Evidence cites train cases only (`V01`, `C05`; D-201): `C08` is a holdout case and never appears. `share` = cluster
size / 7 failed trials. Span ids are the `spanId`s of §F.10.2.

#### F.8.2 Proposal P-1 and its quick check

```ts
const PROPOSAL_P1: EvalProposalInfo = {
  proposalId: 'P-1', wandId: 'wand-ct-1', assistType: 'propose_edit', createdBy: 'wand', sourceRunIds: ['run-ct-v4-full'], sourceVersion: 4,
  target: { kind: 'instruction', ref: 'demo-contract-drafter', baseVersion: 4 },
  title: 'Take the amount from the ERP, never from the example', operator: 'clarify',
  beforeText: <v4 instructions>, afterText: <v3 instructions> + '\n\nExample: "The Lender makes available to the Borrower a principal amount of EUR <ERP facility.amount> (<amount in words>)." Always take the amount from the ERP record, never from this example.',
  diff: <unified diff of beforeText → afterText, lines prefixed "- " / "+ ">,
  rationale: 'The example sentence gives a fixed amount. Writing it as a placeholder and saying where the amount comes from should stop the agent from copying it.',
  evidence: <the two V01 pieces of evidence of cl-amount>,
  expectedImpact: { metric: 'pass_rate', pointEstimate: null, low: null, high: null, basis: 'none_yet' },
  cost: { generationUsd: 0.18, estValidationUsd: 0.21, estRuntimeDeltaPerCall: 0.0004 },
  riskFlags: [], status: 'draft', candidatesTried: 1, correction: 'none', draftRef: null, quickRunId: null, confirmRunId: null,
  verdict: null, pValue: null, ladderHeld: false, appliedVersion: null, rejectedReason: '', decidedBy: null, createdAt: <now>, updatedAt: <now>,
};
```
Try it (row 76): R-W1 on `V01`, `C01`, `C02`, `C04` (failing and passing train minibatch, D-208 shrunk to the
demo's train set) and the dev cases `C06`, `C07`, k = 1, all passing; when it settles: `status: 'quick_checked'`,
`draftRef: 'demo-contract-drafter@0'`, `quickRunId`, `verdict: 'inconclusive'`, `pValue: 1`, `expectedImpact =
{ metric: 'pass_rate', pointEstimate: 0.1667, low: 0, high: 0.5, basis: 'quick_check' }` (09: +17 points, likely
between 0 and +50), session `state: 'confirm'`, `spentUsd` + 0.21.
Confirm (row 82): R-W2 on `C08`, `C09`, `C10`, k = 3, all pass; look `{ lookId: 'look-1', datasetId: 'ds-contracts', datasetVersion: 2, holdoutGeneration: 1, runId: <R-W2>, proposalId: 'P-1', wandId: 'wand-ct-1', verdict: 'non_inferior', intervalLow: 0, intervalHigh: 100, unseal: false, looksUsed: 1, lookBudget: 10, at: <now> }`
(interval in whole points, D-203); proposal `status: 'confirmed'`, `verdict: 'non_inferior'`, `pValue: 1`,
`expectedImpact = { pointEstimate: 0.3333, low: 0, high: 1, basis: 'holdout_confirm' }`; session `looksUsed: 1`,
`state: 'review'`.
Unseal (row 84): look 2 with `unseal: true` (looks used 2); the answer is the compare of `run-ct-v4-full` (holdout
cases only) with R-W2 — one fail→pass case (`C08`), shown as the spot-check sample (06 FE-055).
Apply (row 83) with `spotChecked: true`: Contract Drafter version 5 (`parentVersion: 4`, `proposalId: 'P-1'`,
instructions = `afterText`, `createdAt` now); agent `currentVersion: 5`; proposal `status: 'applied'`,
`appliedVersion: 5`; session `state: 'monitor'`, `stopReason: 'applied'`. Undo (06: `restoreVersion$(…, 4)`) creates
version 6 with v4's fields (09 C-223).

#### F.8.3 Insights of the fixture runs (row 52)

| Run | Clusters (`clusterId`, name, plain, size, share, severity, graderIds, caseIds, status) |
|---|---|
| `run-ct-v4-full` | `ins-amount`, "Wrong amount", "The contract states an amount that is not in the ERP.", 6, 0.8571, `high`, `['contract_faithfulness', 'intents']`, `['C08', 'V01']`, `new`; `ins-covenant`, "Missing covenant", "A covenant is left out.", 1, 0.1429, `low`, `['clause_judge']`, `['C05']`, `persisting` |
| `run-inv-v1-full` | `ins-vat`, "Wrong VAT or total", "The VAT or the total was read from the wrong line.", 11, 0.7857, `high`, `['extraction']`, the failing cases with a wrong VAT or total, `new`; `ins-invented`, "Invented PO number", "A PO number was given where the invoice has none.", 3, 0.2143, `medium`, `['extraction']`, `['INV-11', 'INV-17', 'INV-19']`, `new` |
| `run-sc-v2-full` | `ins-provenance`, "Value without a source", "A plotted value is not in any cited passage.", 3, 0.5, `high`, `['chart']`, `['CH-12']`, `persisting`; `other`: `otherCount` 3 |

`exampleTrialId` = the first trial of the first case; `trialIds` = the failed trials of those cases; the trials'
`insightClusterId` is set accordingly at seed. Other runs: `state: 'none'`.

#### F.8.4 Explain (row 72) for (`run-ct-v3-full`, `run-ct-v4-full`) → session `wand-ct-2`

`state: 'explain'`, `explanation`:
```ts
{ runA: 'run-ct-v3-full', runB: 'run-ct-v4-full', createdAt: <now>, hypotheses: [{
  hypothesisId: 'h-1', configPath: 'instructions',
  hunk: '+ Example: "The Lender makes available to the Borrower a principal amount of EUR 5,000,000 (five million euros)."',
  explainedCaseIds: ['C08', 'V01'], unexplainedCaseIds: [], ablationProposalId: 'P-2', confirmed: false }] }
```
`PROPOSAL_P2` = P-1's shape with `proposalId: 'P-2'`, `wandId: 'wand-ct-2'`, `assistType: 'explain_regression'`,
`title: 'Undo the example contract added in v4'`, `operator: 'remove_contradiction'`, `afterText` = v3 instructions,
`rationale: 'Removing only this sentence tests whether it caused the two broken contracts.'`. "Try it" on P-2 runs
R-W1's cases with the v3 profile (all pass) and, on settle, sets `hypotheses[0].confirmed = true` (D-215: the
ablation recovered the flipped train case `V01`).

#### F.8.5 Structural suggestions (row 81) — `STRUCTURAL_IMPACTS`

| Model | dev pass rate, low, high | usd per example |
|---|---|---|
| current (`openai/gpt-4.1`) | 0.97, 0.91, 1.0 | 0.105 |
| `openai/gpt-4.1-mini` | 0.95, 0.85, 1.0 | 0.042 |
| `anthropic/claude-sonnet-4` | 0.97, 0.91, 1.0 | 0.120 |
Each proposal: `target.kind: 'model'`, `title: 'Switch to <model>'`, `expectedImpact` `{ pointEstimate: rate − 0.97, low: low − 0.97, high: high − 0.97, basis: 'quick_check' }`; any other model of the request → the current row's numbers.

### F.9 Review queues (09 §1.4)

```ts
[{ queueId: 'q-invoices', owner: 'alice', name: 'Invoice answers — check v2', runId: 'run-inv-v2-full', otherRunId: null, kind: 'single',
   rubric: 'Every field must match the invoice exactly.', assignees: ['alice'], total: 6, done: 0, mine: 0, createdAt: at(9), updatedAt: at(9) },
 { queueId: 'q-charts', owner: 'alice', name: 'Charts v2 vs v3', runId: 'run-sc-v2-full', otherRunId: 'run-sc-v3-full', kind: 'pairwise',
   rubric: 'Which chart answers the question better?', assignees: ['alice'], total: 4, done: 0, mine: 0, createdAt: at(8), updatedAt: at(8) }]
```
Items: `q-invoices` → `INV-17`…`INV-22` (positions 1–6), `trial` = the case's trial of `run-inv-v2-full`, `other: null`,
`swapped: false`; `q-charts` → `CH-09`…`CH-12`, `trial` = try 0 of `run-sc-v2-full`, `other` = try 0 of
`run-sc-v3-full`, `swapped` = `true` for `CH-10` and `CH-12`, `false` otherwise. Item ids `<queueId>-<position>`;
reservations and decisions null.

### F.10 Trials, scores, turns, logs

#### F.10.1 Trials

`trialsOf(run)` builds one `EvalTrialInfo` per (case, try) of the run's outcomes, in the seeded shuffle order of
§4.1 for `seq`:
`trialId` = `mockHash(`${runId}:${caseId}:${t}`).slice(0, 32)` (D-031 shape); `outcome` per 03 §4; `passed`;
`score` = weight-averaged mean of non-null score values; `agentError: null` (R-I4 and R-C3 have no errored trial);
`flags`: contracts `['intent_recorded']`, R-S4 outage trials `[]`; `model` = the version's model, `actualModel` same,
`modelSubstituted: false`; `seconds`, `usd`, tokens, model calls per §F.1.3; `response` = first 500 characters of
the answer text (invoices: the JSON of the found fields; charts: "Here is the chart."; contracts: the contract);
`products: []`; `artifacts`: invoices none, charts the chart (§F.5.3), contracts the markdown (§F.6.3); `intents`
(contracts); `toolCalls` = the tool steps of §F.10.2 as `{ spanId, name, args, ok: true, seconds: 0.4, parentSpanId: null }`;
`citations`: charts one `{ chunk_id, quote }` per cited row; `scores` per grader (`scoresOf`, below); `tags`,
`effectiveClusterId`, `role` from the case; `insightClusterId` per §F.8.3 or null; `hasBundle: true`;
`startedAt` = run `startedAt` + `seq × 0.25 s`, `endedAt` = `startedAt` + `seconds`.

`scoresOf(case, passed, t)`: one `EvalScoreInfo` per dataset grader (`scoreId` = `mockHash(trialId + ':' + name).slice(0, 32)`,
`kind`/`layer` from the catalog, `judgeRef` from the spec, `ratedBy: null`, `comment: ''`, `createdAt` = trial
`endedAt`): when the trial passed, every grader passes with value 1 (judges: the values of §F.5.3/§F.6.4); when it
failed, the failing grader of §F.1.2 fails with the values and details of §F.4.4/§F.5.3/§F.6.4 and the others pass.
`rationale` = `details.samples[0].reasoning` for judges (03 §4): judge `details = { samples: [{ score: value, reasoning: rationale }] }`.

#### F.10.2 Turns (`turnsOf(trial)`, D-229)

One `SessionTurn` `{ turnIndex: 0, turnId: 't-' + trialId.slice(0, 8), messages, steps }`:
- message 1: `{ id: 'm1', role: 'user', type: 'text', text: <utterance>, author: 'alice', timestamp: startedAt, seq: 0, metadata: {} }`;
- steps (`StepInfo`, `kind: 'tool'`, `status: 'success'`, `title` = the tool label, `payload: { name, callId: 'c<n>', args, output, label, done: label, failed: '', delegate: null, durationMs: 400 }`,
  `seq` 1…n, `stepId` = `spanId` = `s-<trialId first 8>-<n>`, `startedAt`/`endedAt` within the trial):
  - invoices: 1 `read_document {document}` (output "1 page read"), 2 `extract_fields {fields: 6}` (output = the found fields JSON);
  - charts: 1 `search_documents {query: <question>}` (output: the cited rows' text), 2 `save_chart {title: <series name>, sources: [chunk ids]}` (output "charts/<case>.echarts.json saved");
  - contracts: 1 `erp.get_borrower {id}` (output: borrower JSON), 2 `erp.get_facility {borrower_id}` (output: facility JSON), 3 `draft_contract {template: 'credit-contract'}` (output "contracts/<case>.md written"), 4 `erp.create_contract {borrower_id, amount}` with `status: 'skipped'` and output `{"status": "accepted (sandbox)"}` (the intent);
- message 2: `{ id: 'm2', role: 'assistant', type: 'answer', text: <the answer text>, author: <agent name>, timestamp: endedAt, seq: n + 1, metadata: { kind: 'answer' } }`.

#### F.10.3 Bundles (`bundleOf(trial)`)

`EvalTraceBundle` with `format: 'eval.trace_bundle/v1'`, `case` from the case, `agent` from the version, `steps`
from the tool steps (`kind: 'tool_call'`, contracts' step 4 `kind: 'intent'`), `modelCalls` = model calls ×
`{ spanId: 'mc-<n>', model, promptTokens: tokens/calls, completionTokens: tokens/calls, latencyMs: 900, promptRef: '' }`,
`output` = `{ text: <answer>, products: [], citations, artifacts }`, `intents`, `grades` from the scores, `errors: []`,
`agentErrorKind: null`, `cost`, `timings`, `turns: turnsOf(trial).turns`, `redacted: false`.

#### F.10.4 Run logs (`logsOf(run)`, codes and params of 03 §8; `seq` from 1; `at` within the run's time span)

| Run | Lines, in order |
|---|---|
| every finished fixture run | `run_queued {cases, trials, version}`; `run_prepared {version, fingerprint: first 8 + '…', shards}`; per batch `shard_started {shard, shards}` and `shard_finished {shard, shards, done}`; `run_finalized {passed, total}` |
| `run-sc-v3-quick` (R-S4) | after `run_prepared`: `shard_started {1, 1}`, `shard_retried {shard: 1, attempt: 2}` (warning), `shard_started {1, 1}`, `judge_unavailable {count: 2}` (warning), `shard_finished {1, 1, done: 12}`, `run_finalized {10, 12}` |
| `run-ct-v4-full`, `run-ct-v3-full` | each batch adds `sandbox_blocked {tool: 'erp.create_contract', case: <first case of the batch>}` (info) after `shard_started` |
| `run-inv-cancelled` (R-I4) | `run_queued`, `run_prepared`, `shard_started {1, 2}`, `cancel_requested {user: 'alice'}`, `run_cancelled {done: 9, total: 24}` |
| `run-ct-budget` (R-C3) | `run_queued`, `run_prepared`, `shard_started {1, 2}`, `sandbox_blocked`, `budget_warning {share: 80, spent: '0.42', budget: '0.50'}` (after the 12th trial), `budget_exceeded {spent: '0.49', budget: '0.50'}` |

### F.11 Monitor (09 §1.4)

```ts
const DEMO_MONITOR: EvalMonitorInfo = { monitorId: 'mon-invoices', owner: 'alice', agentId: 'demo-invoice-extractor', datasetId: 'ds-invoices',
  graders: null, scope: 'quick', trials: 1, intervalHours: 24, alertDrop: 0.05, budgetUsd: null, enabled: true,
  nextAt: at(-1, 6), lastRunId: 'run-inv-monitor-30', alertState: 'firing', createdAt: at(30), updatedAt: at(0, 6) };
```
`DEMO_SERIES['mon-invoices']`: 8 points at `at(21, 6)`, `at(18, 6)`, `at(15, 6)`, `at(12, 6)`, `at(9, 6)`,
`at(6, 6)`, `at(3, 6)`, `at(0, 6)` with values `0.74, 0.75, 0.75, 0.76, 0.75, 0.75, 0.75, 0.68` (09 §1.4), `n: 20`,
`low`/`high` = `wilson(value × 20, 20)` (the formula of §5.2 takes a non-integer count), `runId` = `run-inv-monitor-<k>`
for k = 23 … 30 (only `-30` exists as a run; the others are series points without a run, so "Open the run" is
offered only on the last point and on the alert). `threshold: 0.8`, `graderId: 'pass_rate'`.

`DEMO_ALERT`: `{ alertId: 'alert-1', monitorId: 'mon-invoices', agentId: 'demo-invoice-extractor', graderId: 'pass_rate', decline: 0.07, state: 'firing', runId: 'run-inv-monitor-30', baselineRunId: 'run-inv-v2-quick', firedAt: at(0, 7), updatedAt: at(0, 7) }`
("Pass rate dropped 7 points", 09). The seeded monitor run (13 of 20 = 65%) is the run behind the alert; the series'
last point shows 68% as 09 fixes it (the series is a fixture, not recomputed).

### F.12 Expected numbers (the spec's table)

Computed by §5 with the outcomes above (Python reference port of §5 run while writing this file; `≈` = bootstrap,
seed 0, B = 2000):

| Run / pair | Expected (4 decimals) | Shown (09 §0.3) | 09 §1.3 says |
|---|---|---|---|
| R-I1 pass rate | 0.4167 [0.2447, 0.6117] Wilson, n 24 | 42%, 24%–61% | same |
| R-I2 pass rate | 0.75 [0.5510, 0.8800] Wilson | 75%, 55%–88% | same |
| R-I3 pass rate | 0.70 [0.4810, 0.8545] Wilson, n 20 | 70%, 48%–**85%** | 48%–86% (**differs**: Wilson(14, 20) high is 0.8545, which rounds to 85) |
| R-I1 → R-I2 | improved; diff 0.3333; ci95 [0.1667, 0.5417]; ci90 [0.1667, 0.5]; p 0.0078 (McNemar b 0, c 8); 8 better, 0 worse, 16 same | Better, +33 points, likely between +17 and +54 | same |
| R-I1 → R-I3 (20 shared) | raw improved, capped inconclusive; diff 0.30; ci95 [0.10, 0.50]; p 0.0313; MDE 32.3 | Not enough evidence yet; MDE 32 | same |
| R-S1, R-S2 pass rate | 0.8333 [0.6389, 1.0] cluster bootstrap | 83%, 64%–100% | ≈64%–100% |
| R-S3 pass rate | 0.8889 [0.7222, 1.0] | 89%, **72%**–100% | ≈69%–100% (**differs** by 3 points, beyond the ±2 tolerance of 09 §0.3) |
| R-S1 → R-S2 | no_change; diff 0; ci95 [0, 0]; p 1 | No meaningful change, 0 points | same |
| R-S2 → R-S3 | non_inferior; diff 0.0556; ci95 [0, 0.1389]; ci90 [0, 0.1111]; p **0.5045** | Not worse, +6 points, 0 to +14 | p = 0.500 (**differs** in the expert view only: 0.505) |
| R-S4 pass rate | 0.8333 [0.5520, 0.9530] Wilson; Chart readability missing share 0.1667 → incomplete | 83%, 55%–95% | same |
| R-C1 pass rate | 0.9697 [0.9091, 1.0] | 97%, 91%–100% | same |
| R-C2 pass rate | 0.7879 [0.5455, 1.0] | 79%, 55%–100% | same |
| R-C1 → R-C2 | regressed (6 zero-tolerance new failures); diff −0.1818; ci95 [−0.4545, 0]; p 0.5027; 0 better, 2 worse, 8 same, 1 flaky | Worse, −18 points, −45 to 0 | same |
| R-W1 vs R-C2 | raw non_inferior, capped inconclusive; diff 0.1667; ci95 [0, 0.5] | +17 points, 0 to +50 | same |
| R-W2 vs R-C2 (holdout) | non_inferior; diff 0.3333; ci95 [0, 1.0] | 0 to +100 points | same |

The three **differs** rows are 09 figures the formulas cannot produce from 09's own per-case outcomes; the mock shows
the computed values. Per README rule 1 the 09 owner must correct 09 §1.3 (R-I3 high 85%, R-S3 low ≈72%, R-S3
p = 0.505); this file does not change the outcomes.

---
## G. Sample files: the generation script

`libs/copilot/core/data-evals-mock/scripts/make-samples.mjs` writes, deterministically and with no dependency:

- `src/lib/fixtures/pdf/samples.generated.ts` — `export const SAMPLE_PDFS: Readonly<Record<string, string>>` (file
  name → base64) for `invoice-01.pdf` … `invoice-24.pdf` and `labour-statistics-2024.pdf`;
- `samples/invoices-ground-truth.json` — the reviewer's upload for 09 F1 (boxes in PDF points, bottom-left);
- `samples/stats-expected.csv` — expected figures (`question,series,category,value,chart_type`);
- `samples/erp-c11.json` — an ERP record for the candidate `C11` (09 F3 part C).

Run it from `F/`: `node libs/copilot/core/data-evals-mock/scripts/make-samples.mjs`, then commit the outputs. The
spec `fixtures.spec.ts` asserts `Object.keys(SAMPLE_PDFS).length === 25` and that each decodes to bytes starting
with `%PDF-1.4`.

```js
// MOCK(eval-studio): writes the demo PDFs and sample uploads. Remove when the evals backend is live — plan Part K, task K-2.
import { mkdirSync, writeFileSync } from 'node:fs';
import { dirname, join } from 'node:path';
import { fileURLToPath } from 'node:url';

const LIB = join(dirname(fileURLToPath(import.meta.url)), '..');
const SUPPLIERS = ['Atelier Durand SARL', 'Borel Industrie SAS', 'Comptoir Lyonnais SA', 'Delmas Transports', 'Ets Ferrand et Fils', 'Garnier Logistique'];
const WITH_PO = new Set([4, 9, 14, 23]);
const pad2 = (n) => String(n).padStart(2, '0');
const LAYOUT = {
  supplier_name: [60, 720, 200], invoice_number: [400, 720, 150], invoice_date: [400, 700, 90],
  po_number: [400, 680, 90], vat_amount: [420, 200, 120], total_amount: [420, 180, 120],
};

function invoice(i) {
  const ht = 100000 + 13751 * i;
  const vat = Math.round(ht * 0.2);
  return {
    invoice_number: `F-2026-${1040 + 13 * i}`,
    invoice_date: `2026-${pad2(((i - 1) % 12) + 1)}-${pad2(((i * 7) % 27) + 1)}`,
    supplier_name: SUPPLIERS[(i - 1) % 6],
    total_amount: ((ht + vat) / 100).toFixed(2),
    vat_amount: (vat / 100).toFixed(2),
    po_number: WITH_PO.has(i) ? `PO-${7700 + i}` : null,
    subtotal: (ht / 100).toFixed(2),
  };
}

/** PDF text: only printable ASCII, with ( ) \ escaped. */
const esc = (s) => s.replace(/[\\()]/g, (c) => `\\${c}`);
const text = (x, y, size, s) => `BT /F1 ${size} Tf ${x} ${y} Td (${esc(s)}) Tj ET`;

/** A PDF of one or more pages of text lines; offsets in the xref are byte offsets (the content is ASCII). */
function pdf(pages) {
  const objects = ['<< /Type /Catalog /Pages 2 0 R >>', null, '<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica >>'];
  const kids = [];
  for (const lines of pages) {
    const stream = lines.join('\n');
    objects.push(`<< /Length ${stream.length} >>\nstream\n${stream}\nendstream`);
    const contentRef = objects.length;
    objects.push(`<< /Type /Page /Parent 2 0 R /MediaBox [0 0 612 792] /Resources << /Font << /F1 3 0 R >> >> /Contents ${contentRef} 0 R >>`);
    kids.push(`${objects.length} 0 R`);
  }
  objects[1] = `<< /Type /Pages /Kids [${kids.join(' ')}] /Count ${kids.length} >>`;
  let out = '%PDF-1.4\n';
  const offsets = [];
  objects.forEach((body, k) => { offsets.push(out.length); out += `${k + 1} 0 obj\n${body}\nendobj\n`; });
  const xref = out.length;
  out += `xref\n0 ${objects.length + 1}\n0000000000 65535 f \n${offsets.map((o) => `${String(o).padStart(10, '0')} 00000 n \n`).join('')}`;
  out += `trailer\n<< /Size ${objects.length + 1} /Root 1 0 R >>\nstartxref\n${xref}\n%%EOF\n`;
  return Buffer.from(out, 'latin1');
}

function invoicePdf(i) {
  const v = invoice(i);
  const lines = [
    text(60, 720, 11, v.supplier_name), text(60, 704, 9, '12 rue des Lilas, 69000 Lyon'),
    text(320, 720, 11, 'Invoice no.'), text(400, 720, 11, v.invoice_number),
    text(320, 700, 11, 'Date'), text(400, 700, 11, v.invoice_date),
    text(60, 600, 11, 'Description'), text(420, 600, 11, 'Amount EUR'),
    text(60, 580, 11, 'Services rendered'), text(420, 580, 11, v.subtotal),
    text(320, 220, 11, 'Subtotal HT'), text(420, 220, 11, v.subtotal),
    text(320, 200, 11, 'VAT 20%'), text(420, 200, 11, v.vat_amount),
    text(320, 180, 11, 'Total TTC'), text(420, 180, 11, v.total_amount),
  ];
  if (v.po_number) lines.push(text(320, 680, 11, 'PO'), text(400, 680, 11, v.po_number));
  return pdf([lines]);
}

const YEARS = ['2019', '2020', '2021', '2022', '2023'];
const TABLE = [
  ['Unemployment rate', [8.4, 8.0, 7.9, 7.3, 7.3]], ['Employment rate', [65.5, 65.3, 66.6, 68.1, 68.4]],
  ['Youth unemployment, 15-24', [19.6, 20.2, 18.9, 17.3, 17.2]], ['Long-term unemployment', [3.3, 2.5, 2.8, 2.3, 2.1]],
  ['Part-time share', [18.2, 17.6, 17.4, 17.3, 17.1]], ['Job vacancies, thousands', [335, 270, 362, 418, 401]],
  ['Unemployment, men', [8.5, 8.1, 8.0, 7.4, 7.2]], ['Unemployment, women', [8.3, 7.9, 7.8, 7.2, 7.4]],
];

function statsPdf() {
  const fmt = (n) => (Number.isInteger(n) && n > 100 ? String(n) : n.toFixed(1));
  const page1 = [text(60, 740, 14, 'Labour market indicators, 2019-2023'), text(60, 715, 10, 'Indicator'),
    ...YEARS.map((y, k) => text(300 + k * 55, 715, 10, y))];
  TABLE.forEach(([name, values], row) => {
    const y = 690 - row * 22;
    page1.push(text(60, y, 10, name), ...values.map((v, k) => text(300 + k * 55, y, 10, fmt(v))));
  });
  const regions = [['Nord', 9.2, 28], ['Sud', 8.1, 24], ['Est', 7.0, 16], ['Ouest', 6.4, 14], ['Centre', 6.9, 18]];
  const page2 = [text(60, 740, 14, 'Unemployment by region, 2023'), text(60, 715, 10, 'Region'), text(300, 715, 10, 'Rate %'), text(400, 715, 10, 'Share of job seekers %')];
  regions.forEach(([name, rate, share], row) => {
    const y = 690 - row * 22;
    page2.push(text(60, y, 10, name), text(300, y, 10, rate.toFixed(1)), text(400, y, 10, String(share)));
  });
  return pdf([page1, page2]);
}

function groundTruth() {
  return Array.from({ length: 24 }, (_, k) => {
    const i = k + 1;
    const v = invoice(i);
    const fields = Object.entries(LAYOUT)
      .filter(([name]) => v[name] !== null)
      .map(([name, [x, y, w]]) => ({ name, value: v[name], page: 1, bbox: [x - 2, y - 3, x + w + 2, y + 11] }));
    return { document: `invoice-${pad2(i)}.pdf`, fields };
  });
}

function statsCsv() {
  const rows = ['question,series,category,value,chart_type'];
  YEARS.forEach((y, k) => rows.push(`Chart the youth unemployment rate 2019-2023,Youth unemployment,${y},${TABLE[2][1][k]},line`));
  return `${rows.join('\n')}\n`;
}

const ERP_C11 = {
  borrower: { id: 'B-1002', name: 'Borel Industrie SAS', siren: '412345672' },
  facility: { amount: 1500000, currency: 'EUR', rate: 3.55, start: '2027-07-01', months: 36 },
  covenants: [{ name: 'Net debt / EBITDA', max: 3.0 }, { name: 'Equity ratio', min: 0.25 }],
};

function main() {
  const pdfs = {};
  for (let i = 1; i <= 24; i += 1) pdfs[`invoice-${pad2(i)}.pdf`] = invoicePdf(i).toString('base64');
  pdfs['labour-statistics-2024.pdf'] = statsPdf().toString('base64');
  const marker = '// MOCK(eval-studio): demo PDFs (generated by scripts/make-samples.mjs). Remove when the evals backend is live — plan Part K, task K-2.';
  const body = Object.entries(pdfs).map(([name, b64]) => `  '${name}': '${b64}',`).join('\n');
  const target = join(LIB, 'src/lib/fixtures/pdf/samples.generated.ts');
  mkdirSync(dirname(target), { recursive: true });
  writeFileSync(target, `${marker}\n/** File name → base64 bytes. */\nexport const SAMPLE_PDFS: Readonly<Record<string, string>> = {\n${body}\n};\n`);
  mkdirSync(join(LIB, 'samples'), { recursive: true });
  writeFileSync(join(LIB, 'samples/invoices-ground-truth.json'), `${JSON.stringify(groundTruth(), null, 2)}\n`);
  writeFileSync(join(LIB, 'samples/stats-expected.csv'), statsCsv());
  writeFileSync(join(LIB, 'samples/erp-c11.json'), `${JSON.stringify(ERP_C11, null, 2)}\n`);
}

main();
```
Notes: the stream `Length` equals the character count, valid because the content is ASCII ("15-24" uses a hyphen in
the PDF; the case questions keep the en dash); the PDF has no text-extraction dependency in the mock (the layout
table of §F.4.2 stands for the text layer). The `samples/` directory is not imported by any code: reviewers upload
from it.

---

## R. Removal table per backend milestone (Part K §K6)

| When this backend piece is live | Remove | Check |
|---|---|---|
| 03 §5 rows 1–27 (datasets, cases, imports, fixtures, generation) — C P1 + P2-14 | `MK/handlers/datasets.ts`, `cases.ts`, `imports.ts`, `fixtures.ts` and their rows of the route table; MK-013 conversion code | the hub and dataset page work against the backend with the mock still on (the interceptor forwards what it does not match, D-245) |
| rows 28–34 (graders, judges) | `MK/handlers/graders.ts`; `GRADER_CATALOG`, `DEMO_JUDGES` move to the facade specs | `/evals` Graders view lists the server catalog |
| rows 35–51 (runs, trials, compare, insights read) and the `eval_progress` / `eval_run_settled` app events — C P1, E-1…E-7 | `MK/handlers/runs.ts`, `trials.ts`, `compare.ts`; `mock-runner.ts`; `mock-stats.ts` (and `mock-random.ts`); `mock-progress.ts`; the `EVAL_PROGRESS_SOURCE` provider line of `provide-evals-mock.ts` (the token's factory default takes over) | a real run moves its meter with no reload |
| rows 52–66 (insights start, monitors, alerts, review) — C P2-12, P2-13, P3 | `MK/handlers/monitors.ts`, `review.ts` | 09 F6, F7 against the backend |
| rows 71–85 (wand) | `MK/handlers/wand.ts`; `fixtures/wand.ts` moves to `tests/evals/contract/` | 09 F3 part E against the backend |
| rows 90–95 and `features.evals` / `features.evalReview` in the catalog — C P1-01, D-008 | `MK/handlers/agents.ts`, `catalog.ts`; `DEMO_AGENTS` | `/agents` shows only real agents; the rail entry follows the real flag |
| everything above | the whole `libs/copilot/core/data-evals-mock` lib (including `mock-markers.spec.ts` and `samples/`); the `evalsMock` lines of `environment.ts`; the mock lines of `app.config.ts`; the `@copilot/data-evals-mock` path of `tsconfig.base.json`; `eval-demo-banner.ts`, its spec and its export lines in `widgets/src/index.ts`; the `.ui-demo-banner` rule of `evaluation.css`; the two banner lines (comment + `<ak-eval-demo-banner />`) and the `EvalDemoBanner` import of the eight page templates/components | `cd F && git grep -n "MOCK(eval-studio)"` prints nothing (the final CI check, Part K §K6); `make front-copilot-check` green; `EVALS_DEMO` and `EVAL_PROGRESS_SOURCE` stay (permanent seams, D-242) |
| fixtures (D-250) | — they are kept: `MK/fixtures/*.ts` minus the mock-only builders move to `F/../../tests/evals/contract/` as JSON (written by a one-off `JSON.stringify` of each export) and to the facade specs of 06 | `pytest tests/evals/contract` reads them (05) |
