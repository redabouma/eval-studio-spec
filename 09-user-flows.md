# 09 — User flows (click-by-click acceptance walkthroughs)

These walkthroughs are the acceptance test of Eval Studio as a business user meets it. Each one can be followed by a
non-technical reviewer with a mouse, and each one is precise enough to be automated (`10-test-plan.md` §7 turns every
flow into a Playwright script). Rules referenced as `D-nnn` are in `00-decisions.md`; wire names, endpoint numbers
(`#36`), error keys and run-log codes are in `03-data-contract.md`; statistics are explained in `02-science.md`.

Contents:

- §0 How to read and run these flows (environment, conventions, number formats, selectors)
- §1 Demo data contract (agents, datasets, versions, runs and the numbers each screen must show)
- §2 Binding copy (every UI string these flows check that `03` does not already define)
- §3 Shared screen anatomy (run page, compare, case drawer, wand card)
- F1 Invoice extraction with JSON bounding-box ground truth
- F2 PDF to charts
- F3 ERP data to credit contracts (connector, capture, world state, checklist, intents, regression, wand, metamorphic)
- F4 Compare two versions and read each of the five verdicts
- F5 Judge calibration (10 thumbs, agreement sentence, gating)
- F6 Review queues (single and pairwise)
- F7 Monitoring alert
- F8 Playground: try a change
- F9 Run states: cancel, budget cut, judge outage, retried batch
- F10 Expert view and JSONL bundle export
- F11 Sandbox guarantee demo
- §4 Checklist: flow step → screens and components

---

## 0. How to read and run these flows

### 0.1 Where they run

| Mode | How to start | What it proves | When it is required |
|---|---|---|---|
| **Mock** | `make local-dev`, `make back`, `make front` with `environment.ts` `evalsMock: true` (D-243); open `http://localhost:4200`, sign in as `alice` | every screen, every label, every number of §1 (the mock computes verdicts with the real formulas, D-247) | from mock task K-4 on, for the flows of the task (07); all eleven flows green at K-9 |
| **Live** | the same app with `evalsMock` removed and the backend at the phase under test; the demo datasets are created from the contract fixtures `tests/evals/contract/` (D-250) | the structure of every screen (checks marked **[S]**) on real data | P2 acceptance: F1–F5, F8–F11; P3 acceptance: F3 wand part, F6, F7 |

Every expected-state check is marked:

- **[S]** structural: must hold in mock **and** live mode (a section is visible, a button is enabled, a badge uses
  one of the five verdict words, a request returns the stated status).
- **[N]** numeric: must hold exactly in mock mode only (the demo numbers of §1). In live mode a real model answers,
  so the number may differ; the format of the number must still follow §0.3.

The demo banner "Demo data — nothing here is real" (D-249) is visible at the top of every eval page in mock mode
**[N]** and absent in live mode **[S]**. "Reset demo data" (C-002) restores §1 before each flow; every flow below
starts with that click unless it says otherwise.

### 0.2 Step format

Each flow lists **Preconditions**, then numbered **steps**. A step is:

> **n. Action** — what the user clicks or types, with the exact EN label in bold quotes and its copy id
> (`[C-nnn]` = §2 of this file, `[03 §6 key]` = an error sentence of `03-data-contract.md`, `[log code]` = a run-log
> line of `03` §8, `[D-040]` = a verdict word).
> **Screen:** what is visible afterwards, as a list of checks.
> **Calls:** the requests the screen makes (endpoint row numbers of `03` §5). This line is informative for the reviewer
> and binding for the automation (the request must be seen); the request shapes are fixed by `03`.

Branches (errors and edge cases) follow the main path of each flow as **Branch Fn.x**.

The UI language is English for every check (the reader locale `en`); the French strings of §2 are checked by the
i18n parity specs, not by the walkthroughs.

### 0.3 Number and text formats (binding for every screen)

| Quantity | Simple view | Expert view (D-226) |
|---|---|---|
| A rate (pass rate, share of fields) | whole percent, `Math.round(v × 100)` then `%`: `42%` | `0.42 [0.24, 0.61] Wilson, n=24` (two decimals, method name as in C-140…C-142) |
| A range of a rate | `likely between 24% and 61%` | shown inside the brackets above |
| A paired difference | signed whole points: `+33 points`, `−18 points` (U+2212 minus), `0 points` | `Δ +0.333 [+0.167, +0.542]` (three decimals, signed) |
| A range of a difference | `likely between +17 and +54 points` | inside the brackets above |
| p-value | never shown (D-226) | `p = 0.008` (three decimals); `p < 0.001` below 0.001 |
| κ | never shown; the agreement sentence C-171 instead | `κ = 0.78` (two decimals) |
| Money | `$0.42` (two decimals) | same |
| Fingerprint | `3fa2c91b…` (8 characters + `…`, D-033) | same |
| Counts | digits, no separator below 10 000; `5,000,000` style for amounts quoted from data | same |

Rounding is `Math.round` (half up) on the value × 100. A fixture value written below as `≈` is a bootstrap figure
(seed 0, B = 2000); the screen must show it within ±2 points **[N]**.

### 0.4 How the automation finds things

- Buttons, tabs, chips and menu items are found by role and exact EN name (`getByRole('button', { name: 'Run' })`).
- Sections are found by their component selector (§4 lists them); the selectors are the component names of Part D
  as fixed in `06-frontend-tasks.md` (when 06 names a component differently, 06 wins and §4 of this file is updated
  in the same change).
- Lists and tables are found by `ui-data-table` / `ui-verdict-badge` / `ui-ci-bar` / `mca-aiw-echart-view` /
  `ak-turn-timeline` / `mca-aiw-pdf-view` and the row's visible text (agent name, version, scope), never by id:
  run, dataset and case ids are not visible to a business user and are not stable between a mock and a live run.
- Every wait is "until the stated element is visible, at most 10 s" (mock latencies are 150–600 ms, D-245; a mock
  trial takes 250 ms, D-246).

---

## 1. Demo data contract

The mock (`07-mock-tasks.md`) ships the data below as typed fixtures (D-250). **This table is the acceptance
contract of those fixtures**: the per-case outcomes are given so that the real formulas (D-247) produce the numbers
the flows check. If `07-mock-tasks.md` fixes a different per-case outcome, the implementer stops and asks (README rule
1); neither file is silently changed.

### 1.1 Agents and versions

| Agent id (D-248) | Name | Versions | Current | Output |
|---|---|---|---|---|
| `demo-invoice-extractor` | Invoice Extractor | v1, v2 | v2 | fields read from invoices with their boxes |
| `demo-stats-charts` | Stats Charts | v1, v2, v3 | v3 | ECharts charts from a statistics PDF |
| `demo-contract-drafter` | Contract Drafter | v3, v4 (v1–v2 exist, never evaluated) | v4 | credit contracts from ERP records |

Config differences shown by the version diff (C-305): Invoice v1→v2 instructions gain the sentence "Read the total
from the line labelled Total TTC, never from a subtotal."; Stats Charts v1→v2 changes only the description; v2→v3
gains "Always plot every year the question names, even when a value repeats."; Contract Drafter v3→v4 gains an
example contract in the instructions containing "a principal amount of EUR 5,000,000".

### 1.2 Datasets

| Dataset name | Agent | `outputType` | Cases (active) | `quickSize` | Graders (in this order) | Fixtures |
|---|---|---|---|---|---|---|
| Invoice samples | Invoice Extractor | `extraction` | 24 (`INV-01`…`INV-24`), one document each, cluster = document | 20 | `extraction` | 24 `document` fixtures `invoice-01.pdf`…`invoice-24.pdf` |
| Statistics charts | Stats Charts | `chart` | 12 (`CH-01`…`CH-12`) | 50 (→ 12) | `chart_valid`, `chart`, `chart_readability` (judge "Chart readability" v1, κ = 0.71, calibrated) | 1 `document` fixture `labour-statistics-2024.pdf` |
| Credit contracts | Contract Drafter | `contract` | 11: `C01`…`C10` (import) and `V01` (metamorphic variant of `C03`, reviewed) | 50 (→ 11) | `contract_template` (name "Clauses in order"), `contract_faithfulness` (name "Facts match the ERP", zero tolerance), `contract_consistency` (name "Figures agree"), `intents` (name "Expected actions"), `clause_judge` (name "Clause quality", judge "Clause quality" v1, no κ yet) | 10 `world_state` fixtures `erp-c01.json`…`erp-c10.json`, 1 `world_state` `erp-v01.json` |

Roles of Credit contracts (expert view only): train `C01`–`C05` and `V01`, dev `C06`–`C07`, holdout `C08`–`C10`.

The six fields of every invoice: `invoice_number`, `invoice_date`, `supplier_name`, `total_amount`, `vat_amount`,
`po_number` (`po_number` is absent — `value = null` — on 20 of the 24 invoices, so extracting it there is a
hallucination). The "Correct" and "Located" shares below count the 5 always-present fields (120 per run).

### 1.3 Runs and the numbers they must show

Run labels (R-xx) are names used in this file only.

| Run | Agent, version | Scope, k | Status | Pass rate (simple) | Range | Other figures |
|---|---|---|---|---|---|---|
| R-I1 | Invoice Extractor v1 | Full, 1 | Finished | **42%** (10 of 24) | 24%–61% (Wilson) | banner Too early to tell; Correct 78% (94/120), Located 71% (85/120), 3 hallucinated fields; cost $0.62 |
| R-I2 | Invoice Extractor v2 | Full, 1, baseline R-I1 | Finished | **75%** (18 of 24) | 55%–88% (Wilson) | banner Too early to tell; Correct 92% (110/120), Located 88% (106/120), 1 hallucinated field; verdict **Better**: 8 better, 0 worse, 16 same; Δ +33 points, likely between ≈+17 and ≈+54; `p = 0.008` (exact McNemar, b = 0, c = 8) |
| R-I3 | Invoice Extractor v2 | Quick, 1, baseline R-I1 | Finished | 70% (14 of 20) | 48%–85% (Wilson) | verdict **Not enough evidence yet** (quick cap, D-045): 6 better, 0 worse on the 20 shared examples; warnings `quick_check`, `dataset_differs`; MDE 32 points |
| R-I4 | Invoice Extractor v1 | Full, 1 | Cancelled | — | — | cancelled after 9 of 24 answers; partial summary 9 answers |
| R-S1 | Stats Charts v1 | Full, 3 | Finished | **83%** (30 of 36 answers) | ≈64%–100% | banner Too early to tell; flaky 2 |
| R-S2 | Stats Charts v2 | Full, 3, baseline R-S1 | Finished | **83%** | ≈64%–100% | verdict **No meaningful change**: 0 better, 0 worse, 10 same, 2 flaky; Δ 0 points, likely between 0 and 0; margin ±2 points; one provenance failure (`CH-12`) |
| R-S3 | Stats Charts v3 | Full, 3, baseline R-S2 | Finished | **89%** (32 of 36) | ≈72%–100% | verdict **Not worse (within tolerance)**: 2 better, 0 worse, 10 same; Δ +6 points, likely between ≈0 and ≈+14 (90%: ≈0 to ≈+11); `p = 0.505` (sign-flip permutation) |
| R-S4 | Stats Charts v3 | Quick, 1 | Finished | 83% (10 of 12) | 55%–95% (Wilson) | metric "Chart readability" **Not enough grades** (judge unavailable on 2 of 12 answers, missing share 17%); run log shows `shard_retried` (batch 1, attempt 2) and `judge_unavailable` (2) |
| R-C1 | Contract Drafter v3 | Full, 3 | Finished | **97%** (32 of 33) | ≈91%–100% | intents: 33 recorded `erp.create_contract`, 0 executed |
| R-C2 | Contract Drafter v4 | Full, 3, baseline R-C1 | Finished | **79%** (26 of 33) | ≈55%–100% | verdict **Worse**: 0 better, 2 worse (`C08`, `V01`), 8 same, 1 flaky (`C05`); zero-tolerance check "Facts match the ERP" has 6 new failures on 2 examples; Δ −18 points, likely between ≈−45 and 0 |
| R-C3 | Contract Drafter v4 | Full, 3, budget $0.50 | Stopped: budget reached | 79% (11 of 14 answers) | partial | 14 of 33 answers; log `budget_warning` (80%) and `budget_exceeded` |
| R-W1 | Contract Drafter draft (proposal P-1) | wand quick check | Finished | — | — | vs R-C2 on the same 6 cases: **Not enough evidence yet**, +17 points, likely between 0 and +50 |
| R-W2 | Contract Drafter draft (proposal P-1) | final exam (holdout `C08`–`C10`, k = 3) | Finished | sealed | — | **Not worse (within tolerance)**, likely between 0 and +100 points; looks used 1 of 10 |

Per-case outcomes that produce the paired figures:

- **Invoices.** R-I1 (v1) passes `INV-01`…`INV-08`, `INV-21`, `INV-22` (10 of 24). R-I2 (v2) passes
  `INV-01`…`INV-16`, `INV-21`, `INV-22` (18 of 24): better = `INV-09`…`INV-16` (8), worse = 0. The quick sample is
  `INV-01`…`INV-20`; R-I3 (v2 quick) passes `INV-01`…`INV-14`; R-I1 passes `INV-01`…`INV-08` of that sample, so on
  the 20 shared examples better = `INV-09`…`INV-14` (6), worse = 0, discordance 6/20 = 0.30.
  Per field (R-I1 → R-I2), Correct / Located out of 24: invoice number 23/22 → 24/24, invoice date 20/18 → 23/22,
  supplier 19/17 → 22/21, total 17/15 → 21/20, VAT 15/13 → 20/19. Hallucinated `po_number`: R-I1 on `INV-11`,
  `INV-17`, `INV-19`; R-I2 on `INV-17`. A case passes only when its field F1 is 1.0 (threshold 1.0, `03` §2.7.1).
- **Charts.** `CH-01`…`CH-09` pass 3/3 in every version. `CH-10`: 2/3 (v1), 2/3 (v2), 3/3 (v3). `CH-11`: 1/3, 1/3,
  2/3. `CH-12` ("Unemployment rate 2019–2023"): 0/3 everywhere — the chart plots 7.4 for 2021, a value found in no
  cited passage (the PDF says 7.9). R-S4: every case 1/1 except `CH-11` and `CH-12` (0/1); the readability judge
  returns `judge_unavailable` on `CH-04` and `CH-07`.
- **Contracts.** R-C1 (v3): every case 3/3 except `C05` 2/3 (clause judge). R-C2 (v4): as v3 except `C08` 0/3 and
  `V01` 0/3 — both contracts state "EUR 5,000,000" while the ERP says EUR 7,250,000 (`C08`) and EUR 6,000,000
  (`V01`). `V01` is the metamorphic variant of `C03` (relation `dir`, transform
  `facility.amount 5000000 → 6000000`). R-W1 runs the minibatch `V01`, `C01`, `C02`, `C04` and the dev cases `C06`,
  `C07` with k = 1: the draft fixes `V01`. R-W2: the draft passes `C08`, `C09`, `C10` 3/3; R-C2 failed `C08`.

### 1.4 Other fixtures

| Fixture | Content |
|---|---|
| Monitor "Invoice daily check" | Invoice Extractor, dataset Invoice samples, quick, k = 1, every 24 h, alert drop 0.05; series over 30 days: 8 points 74%, 75%, 75%, 76%, 75%, 75%, 75%, 68%; one alert **firing**: "Pass rate dropped 7 points" |
| Review queue "Invoice answers — check v2" | single, run R-I2, 6 items (`INV-17`…`INV-22`), rubric "Every field must match the invoice exactly.", owner alice, assignee alice |
| Review queue "Charts v2 vs v3" | pairwise, runs R-S2 and R-S3, 4 items (`CH-09`…`CH-12`), rubric "Which chart answers the question better?" |
| Wand session on R-C2 | created during F3 (none exists before) |
| Candidate inbox of Credit contracts | 1 candidate `C11` (source `synth`, "Draft a revolving facility for Borel SAS") |
| Golden-capture case of Statistics charts | `CH-13` "Chart the youth unemployment rate 2019–2023", tag `needs-reference`, status `active`, created after R-S1…R-S4; no chart expectation yet — its only expectation is a `cost_latency` expectation with every limit null, which makes it active (D-073) and grades nothing |

---

## 2. Binding copy

Every user-visible string the flows check is either defined in `03-data-contract.md` (error sentences §6, run-log
lines §8), in `00-decisions.md` (verdict words D-040, demo banner D-249), or below. The i18n keys that hold these
strings are named by `06-frontend-tasks.md`; their **EN and FR text is fixed here**. Placeholders use the repo's
ICU style (`{n}`, `{n, plural, one {…} other {…}}`); numbers inside them follow §0.3.

### 2.1 Frame, hub, agent panel

| Id | Where | EN | FR |
|---|---|---|---|
| C-001 | rail section and hub title | Evaluations | Évaluations |
| C-002 | demo banner button (mock only) | Reset demo data | Réinitialiser les données de démo |
| C-003 | expert toggle (`ui-segmented`), two options | Simple · Expert | Simple · Expert |
| C-004 | hub views (`ui-views`) | Runs · Datasets · Graders · Review · Monitoring | Évaluations · Jeux d'exemples · Vérifications · Relecture · Suivi |
| C-005 | hub create button | New dataset | Nouveau jeu d'exemples |
| C-006 | runs table columns | Agent · Dataset · Scope · Verdict · Pass rate · Cost · When | Agent · Jeu · Portée · Verdict · Taux de réussite · Coût · Quand |
| C-007 | scope words | Quick check · Full check | Vérification rapide · Vérification complète |
| C-008 | agent panel title | Evaluations | Évaluations |
| C-009 | agent panel buttons | Evaluate this agent · See all results · Try a change | Évaluer cet agent · Voir tous les résultats · Essayer une modification |
| C-010 | agent panel empty line | No examples yet. Upload a spreadsheet, pick past conversations, or let us write some for you. | Aucun exemple pour l'instant. Importez un tableur, choisissez des conversations passées ou laissez-nous en rédiger. |
| C-011 | agent panel last verdict line | Last check: {verdict} · {when} | Dernière vérification : {verdict} · {when} |
| C-012 | toast when a run settles | {scope} finished: {pct} pass. See results | {scope} terminée : {pct} de réussite. Voir les résultats |
| C-013 | toast action | See results | Voir les résultats |
| C-014 | dataset card facts | {n, plural, one {# example} other {# examples}} · v{version} · {tag} | {n, plural, one {# exemple} other {# exemples}} · v{version} · {tag} |
| C-015 | account chip (review) | Reviews | Relectures |

### 2.2 Wizard ("Evaluate this agent")

| Id | Where | EN | FR |
|---|---|---|---|
| C-020 | stepper labels | Examples · What a good answer is · Calibrate · Robustness · Run | Exemples · Ce qu'est une bonne réponse · Calibrer · Robustesse · Lancer |
| C-021 | navigation | Next · Back | Suivant · Retour |
| C-022 | step 1 question | What does this agent produce? | Que produit cet agent ? |
| C-023 | output type: `extraction` | Fields read from documents (with their place on the page) | Champs lus dans des documents (avec leur place sur la page) |
| C-024 | output type: `chart` | A chart | Un graphique |
| C-025 | output type: `contract` | A contract built from your system's data | Un contrat construit à partir des données de votre système |
| C-026 | step 1 tiles | Upload a file · From past conversations · Generate for me | Importer un fichier · À partir de conversations passées · Rédiger pour moi |
| C-027 | step 1 documents picker | Add the documents | Ajouter les documents |
| C-028 | step 1 answers picker | Add the expected answers (JSON, CSV or Excel) | Ajouter les réponses attendues (JSON, CSV ou Excel) |
| C-029 | coordinate question | Do the green boxes sit on the right words? | Les cadres verts sont-ils sur les bons mots ? |
| C-030 | coordinate presets (`ui-segmented`, D-085 order) | PDF points, origin bottom-left · Pixels, origin top-left · Fractions 0–1, origin top-left · Percent, origin top-left | Points PDF, origine en bas à gauche · Pixels, origine en haut à gauche · Fractions 0–1, origine en haut à gauche · Pourcentages, origine en haut à gauche |
| C-031 | coordinate count line | {n} of {total} boxes sit on words | {n} cadres sur {total} sont sur des mots |
| C-032 | detected badge | Detected | Détecté |
| C-033 | coordinate confirm / reject | Yes, they fit · None of these fit | Oui, ils correspondent · Aucun ne correspond |
| C-034 | none-fit help | Check the units of your file: the boxes must be given per page. Ask the person who produced the file which origin and unit they used. | Vérifiez les unités de votre fichier : les cadres doivent être donnés par page. Demandez à l'auteur du fichier quelle origine et quelle unité il a utilisées. |
| C-035 | import preview line | {n, plural, one {# example} other {# examples}} ready · {p, plural, =0 {no problem} one {# problem} other {# problems}} | {n, plural, one {# exemple prêt} other {# exemples prêts}} · {p, plural, =0 {aucun problème} one {# problème} other {# problèmes}} |
| C-036 | import button | Import | Importer |
| C-037 | step 2 title | What a good answer is | Ce qu'est une bonne réponse |
| C-038 | step 2 inferred line | We think this agent produces: {outputType} | Nous pensons que cet agent produit : {outputType} |
| C-039 | step 2 add | Add a check | Ajouter une vérification |
| C-040 | step 2 not available badge | Coming later | Bientôt disponible |
| C-041 | step 3 title | Calibrate the reviewer-AI | Calibrer le correcteur IA |
| C-042 | step 3 line | Rate 10 answers so the automatic grader learns what you mean by good. | Notez 10 réponses pour que le correcteur automatique apprenne ce que vous appelez une bonne réponse. |
| C-043 | step 3 counter | {n} of 10 | {n} sur 10 |
| C-044 | thumbs (aria labels) | Good answer · Bad answer | Bonne réponse · Mauvaise réponse |
| C-045 | step 3 skip (no judge) | No reviewer-AI in these checks: nothing to calibrate. | Aucun correcteur IA dans ces vérifications : rien à calibrer. |
| C-046 | step 4 title | Robustness | Robustesse |
| C-047 | step 4 chips | Typos · Rephrasing · Other language · Longer context · Distractor | Fautes de frappe · Reformulation · Autre langue · Contexte plus long · Élément perturbateur |
| C-048 | step 4 unavailable line | Robustness variants are not available yet | Les variantes de robustesse ne sont pas encore disponibles |
| C-049 | step 5 scope | Quick check · Full check | Vérification rapide · Vérification complète |
| C-050 | step 5 tries select label | Tries per example | Essais par exemple |
| C-051 | step 5 estimate | About {minutes} min and {cost} for {cases} examples × {k} tries. | Environ {minutes} min et {cost} pour {cases} exemples × {k} essais. |
| C-052 | step 5 MDE line | With {cases} examples this check can see changes of about {mde} points or more. | Avec {cases} exemples, cette vérification détecte des changements d'environ {mde} points ou plus. |
| C-053 | step 5 start | Start | Lancer |
| C-054 | step 5 over budget | This run would cost more than its budget of {budget}. Lower the tries or use a quick check. | Cette évaluation coûterait plus que son budget de {budget}. Réduisez les essais ou faites une vérification rapide. |
| C-055 | step 1 tile when the agent already has a dataset | Use the examples you already have: {name} | Utiliser les exemples existants : {name} |

### 2.3 Dataset page

| Id | Where | EN | FR |
|---|---|---|---|
| C-060 | tabs | Cases · Files · Import · Candidates ({n}) · Versions · Lineage | Exemples · Fichiers · Import · Candidats ({n}) · Versions · Lignée |
| C-061 | cases quick filter chip | Quick check ({n}) | Vérification rapide ({n}) |
| C-062 | cases columns | Input · Expected · Tags · Source | Entrée · Attendu · Étiquettes · Source |
| C-063 | expert extra column | Role | Rôle |
| C-064 | role words (expert only) | Practice · Tuning · Final exam | Entraînement · Réglage · Examen final |
| C-065 | source words | Added by hand · Imported · From feedback · From a conversation · Generated · Variant · Simulated · Robustness variant | Ajouté à la main · Importé · Depuis un avis · Depuis une conversation · Généré · Variante · Simulé · Variante de robustesse |
| C-066 | files columns | File · Kind · Size · Added | Fichier · Type · Taille · Ajouté |
| C-067 | fixture kind words | Document · System records · Recorded answers · Client answers | Document · Enregistrements du système · Réponses enregistrées · Réponses client |
| C-068 | captured badge | Captured read-only | Capturé en lecture seule |
| C-069 | files buttons | Add files · Capture from the live system | Ajouter des fichiers · Capturer depuis le système réel |
| C-070 | capture dialog title | Capture recorded answers | Capturer des réponses enregistrées |
| C-071 | capture consent checkbox | I agree that this runs the agent once against the live system, using read-only tools only. | J'accepte que l'agent soit lancé une fois sur le système réel, avec des outils en lecture seule uniquement. |
| C-072 | capture button | Capture | Capturer |
| C-073 | capture done toast | Recorded answers captured: {name} | Réponses enregistrées capturées : {name} |
| C-074 | candidates row actions | Accept · Reject | Accepter · Rejeter |
| C-075 | candidate needs answer | Say what a good answer is before using this example | (= `03` §6 `evals.case_needs_expectation`) |
| C-076 | versions tag menu | Tag as… · Baseline | Étiqueter comme… · Référence |
| C-077 | variant line in case editor | Variant of {parent}: {transform}. The answer must change accordingly. | Variante de {parent} : {transform}. La réponse doit changer en conséquence. |
| C-078 | golden capture button (case row menu) | Approve a reference chart | Approuver un graphique de référence |
| C-079 | golden capture dialog | Correct the figures, then approve. The approved chart becomes the expected answer. | Corrigez les chiffres puis approuvez. Le graphique approuvé devient la réponse attendue. |
| C-080 | golden capture buttons | Run the agent once · Approve as reference | Lancer l'agent une fois · Approuver comme référence |
| C-081 | checklist builder title | Contract checklist | Liste de contrôle du contrat |
| C-082 | checklist sections | Required clauses (in order) · Fields that must equal the ERP · Forbidden content · House style · Expected actions | Clauses requises (dans l'ordre) · Champs égaux à l'ERP · Contenu interdit · Style maison · Actions attendues |
| C-083 | checklist add buttons | Add a clause · Add a field · Add a forbidden phrase · Add an action | Ajouter une clause · Ajouter un champ · Ajouter une expression interdite · Ajouter une action |
| C-084 | field row | {name} = ERP {path} | {name} = ERP {path} |
| C-085 | expected action row | {tool} with {arg} = ERP {path} | {tool} avec {arg} = ERP {path} |
| C-086 | checklist save | Save the checklist | Enregistrer la liste |
| C-087 | find gaps button | Find gaps | Trouver les manques |

### 2.4 Run page, progress, run log

| Id | Where | EN | FR |
|---|---|---|---|
| C-100 | run statuses | Waiting to start · Preparing · Running · Computing results · Cancelling… · Cancelled · Finished · Failed · Stopped: budget reached | En attente · Préparation · En cours · Calcul des résultats · Annulation… · Annulée · Terminée · Échec · Arrêtée : budget atteint |
| C-101 | live progress | Checking answer {done} of {total}… about {min} min left. | Vérification de la réponse {done} sur {total}… environ {min} min restantes. |
| C-102 | progress before ETA | Checking answer {done} of {total}… | Vérification de la réponse {done} sur {total}… |
| C-103 | spend line | {spent} of {budget} spent | {spent} dépensés sur {budget} |
| C-104 | cancel button and confirm | Cancel · Cancel this run? Answers already checked are kept. · Yes, cancel | Annuler · Annuler cette évaluation ? Les réponses déjà vérifiées sont conservées. · Oui, annuler |
| C-105 | banner `good` | **Looks good.** {agent} gave a good answer {pct} of the time on {n} examples (likely between {low} and {high}). | **Bon résultat.** {agent} a donné une bonne réponse {pct} du temps sur {n} exemples (probablement entre {low} et {high}). |
| C-106 | banner `needs_work` | **Needs work.** Only {pct} of answers passed — below your bar of {bar}. | **À améliorer.** Seulement {pct} des réponses ont réussi — sous votre seuil de {bar}. |
| C-107 | banner `too_early` | **Too early to tell.** With {n} examples the result could be anywhere from {low} to {high}. Add examples or run the full check to be sure. | **Trop tôt pour conclure.** Avec {n} exemples, le résultat peut se situer entre {low} et {high}. Ajoutez des exemples ou lancez la vérification complète. |
| C-108 | banner badge labels (D-224 tones) | Looks good · Needs work · Too early to tell | Bon résultat · À améliorer · Trop tôt pour conclure |
| C-109 | partial line | Partial results: {done} of {total} answers were checked. | Résultats partiels : {done} réponses sur {total} vérifiées. |
| C-110 | run page sections | Checks · By topic · By check · Cost and speed · Failure groups · Examples · Run log | Vérifications · Par thème · Par vérification · Coût et rapidité · Groupes d'échecs · Exemples · Journal |
| C-111 | header actions | Compare with… · Run again · Fix this · Download trace bundle (JSONL) | Comparer avec… · Relancer · Corriger · Télécharger les traces (JSONL) |
| C-112 | metric status `incomplete` | Not enough grades — not used for the verdict | Notes insuffisantes — non utilisé pour le verdict |
| C-113 | metric status `uncalibrated` | Not used for the verdict: the reviewer-AI has not been checked against your ratings yet | Non utilisé pour le verdict : le correcteur IA n'a pas encore été comparé à vos notes |
| C-114 | metric status `use_with_care` | Use with care: the reviewer-AI agrees with your team only part of the time — not used for the verdict | À utiliser avec prudence : le correcteur IA n'est d'accord avec votre équipe qu'une partie du temps — non utilisé pour le verdict |
| C-115 | metric calibrated badge | Checked against your ratings | Vérifié sur vos notes |
| C-116 | flaky line | {n, plural, one {# example gives} other {# examples give}} a different answer each time — marked unstable. | {n, plural, one {# exemple donne} other {# exemples donnent}} une réponse différente à chaque fois — marqués instables. |
| C-117 | agent errors line | {n, plural, one {# answer} other {# answers}} did not finish ({kinds}); counted as failures. | {n, plural, one {# réponse n'a pas abouti} other {# réponses n'ont pas abouti}} ({kinds}) ; comptées comme échecs. |
| C-118 | agent error kinds | took too long · the AI model failed · a tool failed · too many AI calls · cancelled · budget reached | trop long · le modèle IA a échoué · un outil a échoué · trop d'appels IA · annulée · budget atteint |
| C-119 | case table columns | Example · Tags · Result · Score · Time · Cost | Exemple · Étiquettes · Résultat · Score · Durée · Coût |
| C-120 | result words | Passed · Failed · Did not finish | Réussi · Échoué · Non terminé |
| C-121 | cost figures | Median time {p50} s · Slowest 5%: {p95} s · {perCase} per example | Durée médiane {p50} s · 5 % les plus lents : {p95} s · {perCase} par exemple |
| C-122 | extraction table title and columns | Fields · Correct · Located · Invented | Champs · Correct · Localisé · Inventé |
| C-123 | extraction hallucination line | {n, plural, one {# field was} other {# fields were}} invented where the document has none. | {n, plural, one {# champ a été inventé} other {# champs ont été inventés}} là où le document n'en a pas. |
| C-124 | run log empty | No events yet. | Aucun événement pour l'instant. |
| C-125 | fingerprint line (run header) | Version {version} · fingerprint {fingerprint} | Version {version} · empreinte {fingerprint} |
| C-126 | failure groups empty / running | No failure groups yet. · Grouping the failures… | Aucun groupe d'échecs pour l'instant. · Regroupement des échecs… |
| C-127 | metric status `not_comparable` (compare only) | Not compared: the reviewer-AI changed | Non comparé : le correcteur IA a changé |

### 2.5 Case drawer

| Id | Where | EN | FR |
|---|---|---|---|
| C-130 | drawer sections | Expected · Actual · Checks · Steps · Actions it would have taken · Your rating | Attendu · Obtenu · Vérifications · Étapes · Actions qu'il aurait effectuées · Votre note |
| C-131 | tries switch | Try {n} | Essai {n} |
| C-132 | box legend | Expected box · Agent's box | Cadre attendu · Cadre de l'agent |
| C-133 | box words (binding rule: `matches` when IoU ≥ the expectation's `iouThreshold`; `near` when 0 < IoU < threshold on the same page; `wrong place` when IoU = 0 or another page; `no box` when the agent gave none; `page only` when the expected box is estimated, D-086) | matches · near · wrong place · no box · page only | correspond · proche · mauvais endroit · aucun cadre · page seulement |
| C-134 | field line | {field}: expected {expected}, got {actual} — {boxWord} | {field} : attendu {expected}, obtenu {actual} — {boxWord} |
| C-135 | provenance title and words | Where each value came from · found in the cited passage · computed from cited figures · not found in any cited passage | D'où vient chaque valeur · trouvée dans le passage cité · calculée à partir de chiffres cités · introuvable dans les passages cités |
| C-136 | contract highlight legend | Matches the ERP · Contradicts the ERP · Not in the ERP | Conforme à l'ERP · Contredit l'ERP · Absent de l'ERP |
| C-137 | clause checklist ticks | {clause}: present · missing · out of order | {clause} : présente · manquante · mal placée |
| C-138 | intent line | Would have called {tool} with {args} — not executed (sandbox) | Aurait appelé {tool} avec {args} — non exécuté (bac à sable) |
| C-139 | fixture missing line | No recorded data for {tool}: the agent got an error | Aucune donnée enregistrée pour {tool} : l'agent a reçu une erreur |
| C-140 | method name `wilson` (expert) | Wilson | Wilson |
| C-141 | method name `cluster_bootstrap` (expert) | cluster bootstrap | bootstrap par grappes |
| C-142 | method name `bootstrap` (expert) | bootstrap | bootstrap |
| C-143 | rating comment | Comment (optional) · Make this a check · Save rating | Commentaire (facultatif) · En faire une vérification · Enregistrer la note |
| C-144 | trace expired | The trace of this answer is older than {days} days and was deleted | (= `03` §6 `evals.bundle_expired`) |
| C-145 | sealed answers | These answers are part of the sealed final exam | (= `03` §6 `evals.holdout_sealed`) |

### 2.6 Compare

| Id | Where | EN | FR |
|---|---|---|---|
| C-150 | baseline picker | Compare with · Pick a run | Comparer avec · Choisir une évaluation |
| C-151 | counts chips | {n} better · {n} worse · {n} unstable · {n} same | {n} meilleurs · {n} moins bons · {n} instables · {n} identiques |
| C-152 | direction toggle | Higher is better · Lower is better | Plus haut = mieux · Plus bas = mieux |
| C-153 | views | Compact · Full · Diff | Compact · Complet · Différences |
| C-154 | verdict `improved` | **Better.** This version fixed {better} examples and broke {worse}. A real improvement, not luck ({diff}, likely between {low} and {high}). | **Meilleure.** Cette version a corrigé {better} exemples et en a cassé {worse}. Une vraie amélioration, pas de la chance ({diff}, probablement entre {low} et {high}). |
| C-155 | verdict `regressed` | **Worse.** This version broke {worse} examples that used to pass ({diff}, likely between {low} and {high}). | **Moins bonne.** Cette version a cassé {worse} exemples qui réussissaient ({diff}, probablement entre {low} et {high}). |
| C-156 | zero-tolerance line | {count, plural, one {# new failure} other {# new failures}} on a must-never-fail check: {checks}. | {count, plural, one {# nouvel échec} other {# nouveaux échecs}} sur une vérification qui ne doit jamais échouer : {checks}. |
| C-157 | verdict `no_change` | **No meaningful change.** The difference is {diff} (likely between {low} and {high}), inside your tolerance of ±{margin} points. | **Pas de changement notable.** La différence est de {diff} (probablement entre {low} et {high}), dans votre tolérance de ±{margin} points. |
| C-158 | verdict `non_inferior` | **Not worse (within tolerance).** The new version is at most {margin} points worse and may be better ({diff}, likely between {low} and {high}). | **Pas moins bonne (dans la tolérance).** La nouvelle version est au plus {margin} points moins bonne et peut-être meilleure ({diff}, probablement entre {low} et {high}). |
| C-159 | verdict `inconclusive` | **Not enough evidence yet.** {better} better, {worse} worse — that can happen by chance. With {n} examples this comparison can only see changes larger than about {mde} points. | **Pas encore assez de preuves.** {better} meilleurs, {worse} moins bons — cela peut arriver par hasard. Avec {n} exemples, cette comparaison ne voit que des changements de plus de {mde} points environ. |
| C-160 | warning `quick_check` | Quick check: it can catch large drops but never prove an improvement. Run the full check to confirm. | Vérification rapide : elle détecte les fortes baisses mais ne prouve jamais une amélioration. Lancez la vérification complète pour confirmer. |
| C-161 | warning `dataset_differs` | The two runs did not use the same examples; only the {n} examples they share are compared. | Les deux évaluations n'ont pas utilisé les mêmes exemples ; seuls les {n} exemples communs sont comparés. |
| C-162 | warning `graders_differ` | The checks changed between the two runs. | Les vérifications ont changé entre les deux évaluations. |
| C-163 | warning `judge_differs` | The reviewer-AI changed between the two runs; its scores are not compared. | Le correcteur IA a changé entre les deux évaluations ; ses notes ne sont pas comparées. |
| C-164 | warning `template_drift` | The agent's template changed since this version was saved; results may differ. | Le modèle de l'agent a changé depuis l'enregistrement de cette version ; les résultats peuvent différer. |
| C-165 | warning `substituted_excluded` | {n} answers given by a substitute model were left out. | {n} réponses données par un modèle de remplacement ont été écartées. |
| C-166 | warning `partial_run` | One run stopped early; only finished answers are compared. | Une évaluation s'est arrêtée tôt ; seules les réponses terminées sont comparées. |
| C-167 | possible regression flag | Possible drop: this result cannot rule out a drop larger than {margin} points. | Baisse possible : ce résultat n'exclut pas une baisse de plus de {margin} points. |
| C-168 | expert stats line | p = {p} ({test}), n = {n} paired | p = {p} ({test}), n = {n} appariés |
| C-169 | config diff title | What changed between v{a} and v{b} | Ce qui a changé entre v{a} et v{b} |
| C-170 | why worse button | Why is it worse? | Pourquoi est-ce moins bon ? |

### 2.7 Graders, judge, review, monitoring, playground

| Id | Where | EN | FR |
|---|---|---|---|
| C-171 | agreement sentence | The reviewer-AI agrees with you {agree} times out of {n}. | Le correcteur IA est d'accord avec vous {agree} fois sur {n}. |
| C-172 | calibration verdict `calibrated` | It can now decide verdicts. | Il peut désormais décider des verdicts. |
| C-173 | calibration verdict `use_with_care` | Its scores are shown but do not decide verdicts yet. Rate more answers or clarify the rubric. | Ses notes sont affichées mais ne décident pas encore des verdicts. Notez plus de réponses ou précisez la grille. |
| C-174 | calibration verdict `uncalibrated` | It disagrees with you too often: its scores are shown but never decide verdicts. Clarify the rubric. | Il est trop souvent en désaccord avec vous : ses notes sont affichées mais ne décident jamais des verdicts. Précisez la grille. |
| C-175 | κ band words (expert, `EvalKappaBand`) | poor · slight · fair · moderate · substantial · almost perfect | faible · légère · passable · modérée · forte · presque parfaite |
| C-176 | grader page tabs | About · Builder · Align | À propos · Construction · Alignement |
| C-177 | align button | Measure agreement · Align judge | Mesurer l'accord · Aligner le correcteur |
| C-178 | review queue card | {done} of {total} reviewed | {done} sur {total} relus |
| C-179 | review single | Is this a good answer? Your rating trains the grader. · Good · Bad · Skip | Est-ce une bonne réponse ? Votre note entraîne le correcteur. · Bonne · Mauvaise · Passer |
| C-180 | review pairwise | Which answer is better? · Pick A · Tie · Pick B | Quelle réponse est la meilleure ? · Choisir A · Égalité · Choisir B |
| C-181 | review done | All done. Thank you! | Tout est relu. Merci ! |
| C-182 | shortcuts line | Keys: J next · K previous · 1 good · 2 bad · A · T · B | Touches : J suivant · K précédent · 1 bonne · 2 mauvaise · A · T · B |
| C-183 | review new queue | New review queue | Nouvelle file de relecture |
| C-184 | monitoring range | 7 days · 30 days · 90 days | 7 jours · 30 jours · 90 jours |
| C-185 | alert line | Pass rate dropped {points} points · {when} | Le taux de réussite a baissé de {points} points · {when} |
| C-186 | alert actions | Mute · Clear · Open the run | Mettre en sourdine · Lever · Ouvrir l'évaluation |
| C-187 | alert state words | Firing · Muted · OK | Active · En sourdine · OK |
| C-188 | alert toast | {agent}: pass rate dropped {points} points. Open the run | {agent} : le taux de réussite a baissé de {points} points. Ouvrir l'évaluation |
| C-189 | new monitor | New monitor · Check every · Alert me when the pass rate drops by more than | Nouveau suivi · Vérifier toutes les · M'alerter si le taux de réussite baisse de plus de |
| C-190 | playground buttons | Quick check · Save as new version · Discard | Vérification rapide · Enregistrer comme nouvelle version · Abandonner |
| C-191 | playground unsaved line | This draft is not saved. Your agent is unchanged until you save it as a new version. | Ce brouillon n'est pas enregistré. Votre agent reste inchangé tant que vous ne l'enregistrez pas comme nouvelle version. |
| C-192 | playground saved toast | Saved as version {version} | Enregistré comme version {version} |
| C-193 | playground discard confirm | Discard this draft? · Yes, discard | Abandonner ce brouillon ? · Oui, abandonner |

### 2.8 Magic wand

| Id | Where | EN | FR |
|---|---|---|---|
| C-200 | diagnose title and intro | What went wrong · We read every failed conversation and group them by what went wrong. These are educated guesses, not certainties. | Ce qui n'a pas marché · Nous lisons chaque conversation en échec et les regroupons par cause. Ce sont des hypothèses, pas des certitudes. |
| C-201 | cluster card | {name} · {size, plural, one {# answer} other {# answers}} · {share} of failures · Likely cause: {hypothesis} | {name} · {size, plural, one {# réponse} other {# réponses}} · {share} des échecs · Cause probable : {hypothesis} |
| C-202 | confidence words | low confidence · medium confidence · high confidence | confiance faible · confiance moyenne · confiance élevée |
| C-203 | cluster actions | Propose fix · See the evidence | Proposer une correction · Voir les preuves |
| C-204 | proposal target | {kind}: {ref} v{base} → draft | {kind} : {ref} v{base} → brouillon |
| C-205 | impact `none_yet` | Not tried yet | Pas encore essayé |
| C-206 | impact `quick_check` | {diff} on practice questions (likely between {low} and {high}) — not yet confirmed on final exam | {diff} sur les questions d'entraînement (probablement entre {low} et {high}) — pas encore confirmé à l'examen final |
| C-207 | impact `holdout_confirm` | Final exam: {verdict} (likely between {low} and {high}) | Examen final : {verdict} (probablement entre {low} et {high}) |
| C-208 | risk flag words | judge-only gain · longer answers · touches safety rules · {k} candidates tried · same-family reviewer-AI | gain dû au seul correcteur IA · réponses plus longues · touche aux règles de sécurité · {k} candidats essayés · correcteur IA de même famille |
| C-209 | candidates line | {k} candidates tried | {k} candidats essayés |
| C-210 | correction line (D-205) | 2 candidates tried; correction applied | 2 candidats essayés ; correction appliquée |
| C-211 | card actions | Try it · Confirm on final exam · Apply as new version · Reject | Essayer · Confirmer à l'examen final · Appliquer comme nouvelle version · Rejeter |
| C-212 | look budget | Final exam: {left} of {budget} checks left | Examen final : {left} vérifications restantes sur {budget} |
| C-213 | session banner | Improvement session · {spent} of {budget} spent · Final exam: {left} of {budget2} checks left | Session d'amélioration · {spent} dépensés sur {budget} · Examen final : {left} vérifications restantes sur {budget2} |
| C-214 | status words (`EvalProposalStatus`) | Draft · Tried on practice · Confirmed · Rejected · Applied | Brouillon · Essayé à l'entraînement · Confirmé · Rejeté · Appliqué |
| C-215 | apply dialog | Before applying, check the answers that changed from fail to pass on the final exam. · Show the sample answers (uses 1 final-exam check) · I checked these answers · Apply | Avant d'appliquer, vérifiez les réponses passées d'échec à réussite à l'examen final. · Afficher les réponses d'exemple (utilise 1 vérification de l'examen final) · J'ai vérifié ces réponses · Appliquer |
| C-216 | applied banner | Applied as version {version} (from version {parent}) · Undo | Appliqué comme version {version} (depuis la version {parent}) · Annuler |
| C-217 | reject dialog | Why reject this change? (optional) · Reject | Pourquoi rejeter cette modification ? (facultatif) · Rejeter |
| C-218 | ladder held line | No better than the best change confirmed so far: the previous result is repeated. | Pas mieux que la meilleure modification confirmée jusqu'ici : le résultat précédent est repris. |
| C-219 | why-worse title | Why is it worse? · Likely causes, with a test that undoes only that change | Pourquoi est-ce moins bon ? · Causes probables, avec un test qui annule uniquement ce changement |
| C-220 | why-worse hypothesis | {hunk} · explains {n} of {total} broken examples · Try undoing this | {hunk} · explique {n} des {total} exemples cassés · Essayer d'annuler ce changement |
| C-221 | wand stopped | Stopped: {reason} | Arrêtée : {reason} |
| C-222 | stop reasons (`EvalStopReason`) | budget used · no progress in two rounds · final exam used up · the final exam did not confirm it · nothing to fix · stopped by you · applied | budget épuisé · aucun progrès en deux tours · examen final épuisé · l'examen final ne l'a pas confirmé · rien à corriger · arrêtée par vous · appliquée |
| C-223 | undo confirm | Restore version {parent}? This creates version {next} with the content of version {parent}. · Restore | Restaurer la version {parent} ? Cela crée la version {next} avec le contenu de la version {parent}. · Restaurer |

### 2.9 Expert view, export

| Id | Where | EN | FR |
|---|---|---|---|
| C-230 | expert rate line | pass {value} [{low}, {high}] {method}, n={n} | réussite {value} [{low}, {high}] {method}, n={n} |
| C-231 | expert reliability line | pass^{k} {value} | pass^{k} {value} |
| C-232 | expert diff line | Δ {diff} [{low}, {high}] · 90%: [{low90}, {high90}] · {test} p = {p} | Δ {diff} [{low}, {high}] · 90 % : [{low90}, {high90}] · {test} p = {p} |
| C-233 | expert panels | Run settings (YAML) · Raw answer (JSON) · Export CSV · Export JSON | Paramètres (YAML) · Réponse brute (JSON) · Exporter en CSV · Exporter en JSON |
| C-234 | test names (expert, `EvalStatTest`) | exact McNemar · sign-flip permutation · paired permutation · log-ratio permutation · zero tolerance · none | McNemar exact · permutation par inversion de signe · permutation appariée · permutation du log-ratio · tolérance zéro · aucun |
| C-235 | export done toast | Trace bundle downloaded: {filename} | Traces téléchargées : {filename} |

The export file name is `eval-run-{runId8}.jsonl` where `runId8` is the first 8 characters of the run id.

---

## 3. Shared screen anatomy

These blocks are referred to by name in the flows.

**Run page** (`/eval-run/<runId>`), top to bottom: the header (dataset name › run, agent name and version, C-125
fingerprint line, status word C-100, header actions C-111, expert toggle C-003); during a run the progress block
(`ui-meter`, C-101/C-102, C-103, Cancel); after it the **verdict block** (`ui-verdict-badge` with the banner label
C-108 or, when the run has a baseline, the paired verdict word of D-040, then the sentence C-105…C-107 or
C-154…C-159, then the warning lines C-160…C-167); the **Checks** grid (one card per metric: name, plain line, big
percent, `ui-ci-bar`, status line C-112…C-115); **By topic / By check** (chart + filter chips); **Cost and speed**
(C-121 + latency histogram); **Failure groups** (P3); **Examples** (filters, `ui-data-table` with C-119 columns,
`ui-pager`); **Run log** (one line per `EvalRunEventInfo`, the localised `message`, newest last).

**Case drawer** (`?case=<caseId>`, `ui-dialog size="xl"`): C-130 sections. **Expected** and **Actual** use
`ak-case-output` (charts with `mca-aiw-echart-view`, documents with `mca-aiw-pdf-view` and box highlights, contracts
as text with highlights); **Checks** lists each score with a pass/fail badge and its reasons; **Steps** is
`ak-turn-timeline` from `GET …/turns` (#45, D-229) with the "Try n" switch (C-131) when k > 1; **Actions it would
have taken** lists the trial's `intents` (C-138); **Your rating** has the thumbs and C-143.

**Compare** (`/eval-run/<runId>?baseline=<runId>`): the baseline picker (C-150), the verdict block with the forest
plot, the counts chips (C-151, each a filter with `aria-pressed`), the direction toggle (C-152), the view switch
(C-153), the `ui-data-table` of rows (green left border = better, red = worse), the compare drawer (two
`ak-case-output`, two `ak-turn-timeline`, `ui-json-diff`), the config diff (C-169: `ui-diff-view` of instructions,
`ui-json-diff` of the rest).

**Wand panel** (opened from "Fix this" or "Why is it worse?"): session banner C-213, then the diagnosis clusters
(C-201…C-203) or the why-worse hypotheses (C-219, C-220), then the proposal cards. A **proposal card** shows: title,
target (C-204), status word (C-214), `ui-diff-view` of `beforeText` → `afterText`, rationale, evidence links (each
opens the case drawer of the train case at its cited step), expected impact (C-205…C-207), cost line
("{generation} spent · about {validation} to confirm"), risk flags (C-208) and C-209/C-210, actions (C-211) and the
look budget (C-212).

---

## F1. Invoice extraction with JSON bounding-box ground truth

**Goal.** A business user brings invoices and a JSON file of the expected fields with their boxes, confirms the
coordinate convention by eye, reviews the boxes, runs the agent, reads the per-field results, and compares v1 with
v2. Phase: P2 (I-1, I-2).

**Preconditions.**
- Mock mode, demo data reset (§1). Signed in as `alice`.
- Upload assets (shipped by the mock under `assets/evals-mock/flow1/`; the source folder is fixed by `07-mock-tasks.md`): `invoice-a.pdf`,
  `invoice-b.pdf`, `invoice-c.pdf` (one page each, with a text layer) and `invoices-ground-truth.json`:
  an array of three objects `{document, fields: [{name, value, page, bbox}]}` whose boxes are in PDF points with a
  bottom-left origin (6 fields on `invoice-a.pdf`).
- Live mode: the same files; the agent is a copy of Invoice Extractor v2.

### Part A — bring the ground truth (wizard)

1. **Open the agent.** Click the rail item **"Agents"**, then the card **"Invoice Extractor"**.
   **Screen:** the agent page shows the panel **"Evaluations"** [C-008] with the last verdict line
   "Last check: Better · …" [C-011] **[N]**, a sparkline (`mca-aiw-echart-view` height 48) **[S]**, and the buttons
   **"Evaluate this agent"**, **"See all results"**, **"Try a change"** [C-009] **[S]**.
   **Calls:** #37 (`agentId`, `limit=50`).
2. **Start the wizard.** Click **"Evaluate this agent"**.
   **Screen:** `/evaluate/demo-invoice-extractor?step=1`; the `ui-stepper` shows the 5 labels of C-020 with
   "Examples" current **[S]**; the question **"What does this agent produce?"** [C-022] with a select **[S]**.
3. **Pick the output type.** Choose **"Fields read from documents (with their place on the page)"** [C-023].
   **Screen:** two pickers appear: **"Add the documents"** [C-027] and **"Add the expected answers (JSON, CSV or
   Excel)"** [C-028] **[S]**; **"Next"** is disabled **[S]**.
4. **Add the documents.** In "Add the documents", choose `invoice-a.pdf`, `invoice-b.pdf`, `invoice-c.pdf`.
   **Screen:** three rows with file name and size, kind **"Document"** [C-067] **[S]**.
   **Calls:** #2 (`outputType: "extraction"`, `agentId: "demo-invoice-extractor"`, name = "Invoice Extractor — examples
   {date}"), then #20 three times (`kind=document`).
5. **Add the ground truth.** In "Add the expected answers", choose `invoices-ground-truth.json`.
   **Screen:** the **coordinate step** opens inside step 1: page 1 of `invoice-a.pdf` in `mca-aiw-pdf-view` with 6
   green boxes **[S]**; the question **"Do the green boxes sit on the right words?"** [C-029]; the four presets of
   C-030 with **"PDF points, origin bottom-left"** selected and the badge **"Detected"** [C-032] next to it **[N]**;
   the line **"6 of 6 boxes sit on words"** [C-031] **[N]**.
   **Calls:** #15 (`format=json`, `datasetId`).
6. **Try another convention.** Click **"Pixels, origin top-left"**.
   **Screen:** the boxes jump (they now sit in the top part of the page, mirrored) **[S]**; the line reads
   **"0 of 6 boxes sit on words"** **[N]**; the "Detected" badge stays on "PDF points, origin bottom-left" **[S]**.
   **Calls:** #15 again with `mapping.boxConvention = "pixels_top_left"`.
7. **Return to the detected one.** Click **"PDF points, origin bottom-left"**, then **"Yes, they fit"** [C-033].
   **Screen:** the preview line **"3 examples ready · no problem"** [C-035] **[N]** and the button **"Import"**
   [C-036] **[S]**.
8. **Import.** Click **"Import"**.
   **Screen:** toast-free transition to the same step showing "3 examples ready" replaced by a check mark and
   **"Next"** enabled **[S]**.
   **Calls:** #16 with `mapping.boxConvention = "pdf_points_bottom_left"`; the response `EvalImportResult` has
   `version = 1`, `added = 3`, `candidates = 0`, `skipped = 0` **[N]** (each row maps an extraction expectation, so
   the cases are `active`, D-072).
9. **Review the suggested checks.** Click **"Next"**.
   **Screen:** step "What a good answer is" [C-037]: the line **"We think this agent produces: Fields read from
   documents (with their place on the page)"** [C-038] **[S]**; one row **"extraction"** switched on with its
   plain line from the grader catalog (`03` §2.7.1 `plain`) and its `why` **[S]**; no YAML in simple view **[S]**.
   **Calls:** #24.
10. **Skip calibration.** Click **"Next"**.
    **Screen:** step "Calibrate" shows **"No reviewer-AI in these checks: nothing to calibrate."** [C-045] **[S]**
    (extraction is a code grader).
11. **Skip robustness.** Click **"Next"**.
    **Screen:** step "Robustness" shows the five chips of C-047, none pressed **[S]**; in P2 they are disabled and
    the line C-048 is shown **[S]** (variants are P3).
12. **Choose the run.** Click **"Next"**.
    **Screen:** step "Run": **"Quick check"** selected [C-049] **[S]**, "Tries per example" = 1 [C-050] **[S]**, the
    estimate line C-051 "About 1 min and $0.08 for 3 examples × 1 tries." **[N]**, the MDE line is absent because
    `mdePoints` is null below 10 cases (the line is shown only when `mdePoints` is not null) **[S]**, **"Start"**
    enabled **[S]**.
    **Calls:** #35 (debounced).
13. **Start.** Click **"Start"**.
    **Screen:** the run page of the new run; the status goes "Waiting to start" → "Preparing" → "Running"
    [C-100] **[S]**; the meter advances one answer every 250 ms in mock mode **[N]**; C-102 then C-101 once 3
    answers are done (D-233; with 3 answers in total the ETA line never appears) **[S]**; at the end status
    "Finished", the verdict block shows **"Too early to tell"** with C-107 (3 < 30 examples, D-041) **[S]**; a toast
    C-012 "Quick check finished: {pct} pass. See results" **[S]**.
    **Calls:** #36 (`scope: "quick"`, `trials: 1`), then progress through `EVAL_PROGRESS_SOURCE`, then #38 on
    `eval_run_settled`.

### Part B — read the fixture runs (v1, then v2)

14. **Open the v1 run.** Click the rail item **"Evaluations"** [C-001], view **"Runs"**, then the row "Invoice
    Extractor · Invoice samples · Full check" whose version cell is v1 and status Finished (R-I1).
    **Screen:** verdict block **"Too early to tell"** [C-108] with "With 24 examples the result could be anywhere from
    24% to 61%. …" **[N]**; the Checks card "extraction" shows **42%** and a `ui-ci-bar` from 24 to 61 **[N]**.
15. **Read the per-field table.** Scroll to **"Fields"** [C-122].
    **Screen:** a `ui-data-table` with columns Field · Correct · Located · Invented and rows **[N]**:
    invoice number 96% · 92% · 0; invoice date 83% · 75% · 0; supplier 79% · 71% · 0; total 71% · 63% · 0; VAT
    63% · 54% · 0; PO number — · — · 3. Above it: "Correct 78% · Located 71%" and the line C-123 "3 fields were
    invented where the document has none." **[N]**.
16. **Open one failing invoice.** In **"Examples"**, filter the result chip **"Failed"** [C-120], click the row
    `INV-11`.
    **Screen:** the case drawer: **Expected** shows page 1 of `invoice-11.pdf` with green boxes, **Actual** shows the
    same page with blue boxes (legend C-132) **[S]**; under Checks the extraction score lists one line per field
    with C-134, e.g. "PO number: expected (none), got PO-4471 — wrong place" and "Total: expected 1,284.00, got
    1,070.00 — near" **[N]**; **Steps** shows the agent's tool calls in `ak-turn-timeline` **[S]**; the
    **"Actions it would have taken"** section is absent (no intents) **[S]**.
17. **Close the drawer.** Press Escape.
    **Screen:** the URL loses `?case=` **[S]**.
18. **Open the v2 run.** Go back to the hub "Runs" and click the row with version v2, Full check (R-I2).
    **Screen:** verdict block shows the paired verdict **"Better"** (tone good) [D-040] **[N]** and C-154: "**Better.**
    This version fixed 8 examples and broke 0. A real improvement, not luck (+33 points, likely between +17 and +54
    points)." **[N]** (the bootstrap figures ±2 points, §0.3); no warning line **[N]**; the Checks card shows **75%**,
    55%–88% **[N]**.
19. **Compare per field.** Scroll to "Fields".
    **Screen:** invoice number 100% · 100%; invoice date 96% · 92%; supplier 92% · 88%; total 88% · 83%; VAT
    83% · 79%; PO number — · — · 1; "Correct 92% · Located 88%"; C-123 with 1 **[N]**.
20. **Open the comparison.** Click **"Compare with…"** [C-111].
    **Screen:** the compare view with baseline **R-I1** preselected (the run's `baselineRunId`) **[S]**; chips
    **"8 better"**, **"0 worse"**, **"0 unstable"**, **"16 same"** [C-151] **[N]**; the forest plot has one green row
    (CI above 0) **[S]**; the config diff C-169 "What changed between v1 and v2" shows the inserted sentence of §1.1
    highlighted as an insertion in `ui-diff-view` **[N]**.
21. **Filter the improved invoices.** Click **"8 better"**.
    **Screen:** the table lists `INV-09` … `INV-16`, each with a green left border **[N]**; the chip shows
    `aria-pressed="true"` **[S]**.
22. **Read the statistics (optional).** Switch the toggle to **"Expert"** [C-003].
    **Screen:** C-168 "p = 0.008 (exact McNemar), n = 24 paired" and C-232 "Δ +0.333 [+0.167, +0.542] · 90%: […]"
    **[N]**; switching back to "Simple" hides every p-value and CI number **[S]** (D-226).

### Branches

- **F1.a — wrong convention kept.** At step 7 the user clicks "Pixels, origin top-left" then **"Yes, they fit"**.
  The import goes through with that convention (#16 `boxConvention = "pixels_top_left"`) **[S]**; a run then shows
  every field as "wrong place" in the drawer **[N]**. Recovery: dataset page › **"Import"** tab, import the JSON again
  with the right preset; the import creates version 2 **[S]**.
- **F1.b — none fit.** Clicking **"None of these fit"** shows C-034 and keeps "Import" disabled **[S]**.
- **F1.c — box on a page without a text layer.** A ground-truth row with `"estimated": true`: the coordinate count
  line excludes it ("5 of 5 boxes sit on words" when one of six is estimated) **[S]**; in the drawer that field shows
  the word **"page only"** [C-133] and the reason "estimated box: graded at page level" (D-086) **[S]**.
- **F1.d — JSON names a document that was not uploaded.** The preview lists a problem row "Row 3, column document:
  No file 'invoice-d.pdf' in this dataset" (`03` §6 `evals.import_cell_invalid` wrapping `evals.fixture_not_found`)
  and the line reads "2 examples ready · 1 problem" **[S]**; Import imports the 2 valid rows **[S]**.
- **F1.e — file too large.** A 600-row CSV: the preview shows the sentence of `evals.import_too_large` "This file has
  600 rows; import at most 500 at a time" and no Import button **[S]**.
- **F1.f — unknown format.** A `.txt` file: `evals.import_format_unknown` "Use a CSV, Excel, JSONL, YAML or JSON
  file" **[S]**.
- **F1.g — mock failure.** Appending `?mockFail=1` to the page URL before step 5: the preview area shows the list
  error state with a retry button (the existing `ui-list-states` failure copy) and nothing is imported **[N]**.

---

## F2. PDF to charts

**Goal.** The user evaluates an agent that reads a statistics PDF and draws charts: approves a reference chart by
correcting figures (golden capture), checks where each plotted value came from, and reads a "No meaningful change"
verdict between v1 and v2. Phase: P2 (I-4, chart graders); the readability judge is P3.

**Preconditions.** Mock mode, demo data reset. Dataset "Statistics charts" (§1.2) with the golden-capture case
`CH-13` (§1.4). Live mode: the same dataset imported from the contract fixtures.

1. **Open the dataset.** Hub (C-001) › view **"Datasets"** › card **"Statistics charts"** (facts "13 examples · v1 ·
   Baseline" [C-014] **[N]**).
   **Screen:** dataset page, tab **"Cases"** [C-060] selected; 13 rows **[N]**; row `CH-13` shows the tag
   `needs-reference` and Expected "—" **[N]**.
2. **Check the source document.** Tab **"Files"**.
   **Screen:** one row `labour-statistics-2024.pdf` · Document · its size **[S]**; clicking it opens the PDF in
   `mca-aiw-pdf-view` **[S]**. Close it.
3. **Start golden capture.** Tab **"Cases"**, row `CH-13`, row menu › **"Approve a reference chart"** [C-078].
   **Screen:** a dialog with C-079 and the button **"Run the agent once"** [C-080] **[S]**.
4. **Run once.** Click **"Run the agent once"**.
   **Screen:** a small progress line C-102 "Checking answer 0 of 1…" then the agent's chart rendered by
   `mca-aiw-echart-view` on the left and an editable table on the right with one row per (series, category):
   "Youth unemployment · 2019 · 19.1", "2020 · 22.4", "2021 · 21.9", "2022 · 18.5", "2023 · 18.9" **[N]**; the
   chart type select shows "bar" **[N]**.
   **Calls:** a one-case run of the current version (mechanism fixed by `06`/`05` area "golden capture"; with the
   `03` endpoints it is #36 with `scope: "full"`, `trials: 1`, `tags: ["needs-reference"]`), then #43 and #47 for the
   trial's chart artifact.
5. **Correct a figure.** In the table, change the 2021 value from 21.9 to **23.1** (the value printed on page 4 of the
   PDF).
   **Screen:** the chart redraws with 23.1 for 2021 **[S]**.
6. **Approve.** Click **"Approve as reference"** [C-080].
   **Screen:** the dialog closes; row `CH-13` now shows Expected "bar · 1 series · 5 values" and no
   `needs-reference` tag **[S]**; the dataset's version label becomes v2 at the next run (D-079) **[S]**.
   **Calls:** #12 `PATCH …/cases/CH-13` with `expectations = [{kind: "chart", chartType: "bar", series:
   [{name: "Youth unemployment", data: {"2019": 19.1, "2020": 22.4, "2021": 23.1, "2022": 18.5, "2023": 18.9}}],
   requireProvenance: true}]`, `tags` without `needs-reference`, `status: "active"`.
7. **Open the v2 run.** Hub › "Runs" › row "Stats Charts · Statistics charts · Full check" version v2 (R-S2).
   **Screen:** verdict **"No meaningful change"** (tone good) **[N]** with C-157: "**No meaningful change.** The
   difference is 0 points (likely between 0 and 0 points), inside your tolerance of ±2 points." **[N]**; the Checks
   grid has three cards: "chart_valid" 100%, "chart" and "chart_readability" with the badge **"Checked against your
   ratings"** [C-115] **[N]** (κ = 0.71 in expert view **[N]**); the flaky line C-116 "2 examples give a different
   answer each time — marked unstable." **[N]**.
8. **Find the provenance failure.** In "Examples", chip **"Failed"**, row `CH-12`.
   **Screen:** drawer: **Expected** and **Actual** charts side by side (`mca-aiw-echart-view` ×2) **[S]**; under
   Checks, the "chart" score's table marks the 2021 point red **[S]**; the section **"Where each value came from"**
   [C-135] lists each plotted value: "2019 · 8.4 — found in the cited passage", …, "2021 · 7.4 — not found in any
   cited passage" (red) **[N]**; clicking "2019 · 8.4" opens the cited passage of `labour-statistics-2024.pdf` at its
   page with the highlight **[S]**.
9. **Switch tries.** In "Steps", click **"Try 2"** [C-131].
   **Screen:** the timeline changes to the second trial; the `save_chart` tool call shows its `sources` argument
   **[S]**.
10. **Open the comparison.** Close the drawer, click **"Compare with…"**.
    **Screen:** baseline R-S1; chips "0 better", "0 worse", "2 unstable", "10 same" **[N]**; the forest plot row is
    grey (CI touches 0) **[S]**; config diff "What changed between v1 and v2" shows only `description` changed in
    `ui-json-diff` and no instruction change **[N]**.
11. **Look at the unstable cases.** Click **"2 unstable"**.
    **Screen:** rows `CH-10` and `CH-11` **[N]**; switching the view to **"Full"** [C-153] shows both outputs as
    text; **"Diff"** shows the word diff **[S]**.

### Branches

- **F2.a — chart cannot be read.** A trial whose output is not a valid ECharts option: the "chart_valid" check shows
  Failed with its reason, and the "chart" and "chart_readability" lines read "skipped: output not valid" (D-100)
  **[S]**.
- **F2.b — approving with an empty table.** "Approve as reference" stays disabled while the table has no row
  **[S]** (`series` needs ≥ 1 entry, `03` §2.6).
- **F2.c — expired trace.** In mock mode, the fixture trial `CH-05` try 3 of R-S1 is marked older than 90 days: the
  Steps section shows C-144 "The trace of this answer is older than 90 days and was deleted" (#45 → 410) **[N]**.
- **F2.d — the reviewer-AI is not calibrated.** If the "Chart readability" judge had κ < 0.4, its card shows C-113
  and the verdict is computed without it **[S]** (see F5).

---

## F3. ERP data to credit contracts

**Goal.** After a one-time technical setup, a credit officer evaluates an agent that drafts credit contracts from
ERP records: captures recorded answers read-only, gives a case its ERP world state and checklist, sees the actions
the agent *would* have taken, reads the v3 → v4 regression, uses the magic wand to diagnose, propose, try, confirm on
the final exam and apply a fix, and checks the metamorphic amount test. Phase: P2 (capture, world state, checklist,
graders, intents, Diagnose); P3 (Propose, Confirm, Apply, Find gaps).

**Preconditions.**
- Mock mode, demo data reset. Dataset "Credit contracts" (§1.2) with its fixtures; runs R-C1, R-C2 (§1.3); the
  candidate `C11` (§1.4).
- Upload asset `assets/evals-mock/flow3/erp-c11.json`:
  `{"borrower": {"id": "BRW-1011", "name": "Borel SAS"}, "facility": {"type": "revolving", "amount": 3500000,
  "currency": "EUR", "rate": "EURIBOR 3M + 2.10%", "start": "2027-03-01", "maturity": "2030-03-01"},
  "covenants": ["Leverage ≤ 3.0x", "Interest cover ≥ 4.0x"]}`.
- The ERP is reached by the agent through tools `erp.get_borrower`, `erp.get_facility`, `erp.get_covenants`
  (read), `erp.create_contract` (write) and `erp.send_for_signature` (external).

### Part A — one-time setup by an administrator (not a business-user step)

1. **Declare the read-only tools.** The administrator gives `erp.get_borrower`, `erp.get_facility` and
   `erp.get_covenants` the effect `read`, and `erp.create_contract` `write`, `erp.send_for_signature` `external`,
   with the mechanism of `08-ops-sandbox.md` (area "tool effects and capture"; D-163).
   **Check:** `scripts/check_tool_effects.py` exits 0 **[S]**; in the sandbox, the three read tools are answered
   from fixtures and the two others become intents (D-164) **[S]**.

### Part B — capture recorded answers, read-only (business user, once per dataset version)

2. **Open the files.** Hub › "Datasets" › **"Credit contracts"** › tab **"Files"** [C-060].
   **Screen:** 11 rows of kind **"System records"** [C-067] (`erp-c01.json` … `erp-c10.json`, `erp-v01.json`)
   **[N]**; buttons **"Add files"** and **"Capture from the live system"** [C-069] **[S]**.
3. **Open capture.** Click **"Capture from the live system"**.
   **Screen:** dialog **"Capture recorded answers"** [C-070] listing the examples with checkboxes (all ticked) **[S]**,
   the consent checkbox C-071 unticked **[S]**, **"Capture"** [C-072] disabled until the consent is ticked **[S]**.
4. **Consent and capture.** Tick C-071, click **"Capture"**.
   **Screen:** the dialog closes; after the job ends a toast C-073 "Recorded answers captured: erp-capture-v1.json"
   **[N]**; a new row `erp-capture-v1.json` · **"Recorded answers"** with the badge **"Captured read-only"** [C-068]
   **[S]**; the button "Capture from the live system" is now disabled with the tooltip of `evals.capture_done`
   **[S]**.
   **Calls:** #23 `{caseIds: [11 ids], consent: true}` → 202; the screen re-reads #19 on `evals_changed`
   (`kind = "fixtures"`).

### Part C — world state and checklist for a new example

5. **Open the candidates.** Tab **"Candidates (1)"** [C-060].
   **Screen:** one row `C11` "Draft a revolving facility for Borel SAS" with the source word **"Generated"**
   [C-065] **[N]**; **"Accept"** shows the tooltip C-075 because the case has no expectation **[S]**.
6. **Add its ERP records.** Tab **"Files"** › **"Add files"** › pick `erp-c11.json`, kind **"System records"**.
   **Screen:** new row `erp-c11.json` **[S]**. **Calls:** #20 (`kind=world_state`).
7. **Open the case.** Tab **"Candidates (1)"**, click row `C11`.
   **Screen:** the case editor dialog with Input, the file chooser "Files used" where the user ticks `erp-c11.json`,
   and the section **"Contract checklist"** [C-081] with its five subsections (C-082) **[S]**.
8. **Required clauses.** Under "Required clauses (in order)", click **"Add a clause"** [C-083] four times and type:
   "Parties", "Facility amount and purpose", "Interest", "Covenants".
   **Screen:** four ordered rows with drag handles **[S]**.
9. **Fields that must equal the ERP.** Click **"Add a field"** three times; each row has a name box and a picker of
   the paths found in `erp-c11.json`. Enter: Borrower = `borrower.name`; Amount = `facility.amount`; Rate =
   `facility.rate`.
   **Screen:** three rows reading C-084 "Borrower = ERP borrower.name", "Amount = ERP facility.amount",
   "Rate = ERP facility.rate"; next to each the current ERP value in grey ("Borel SAS", "3500000",
   "EURIBOR 3M + 2.10%") **[S]**.
10. **Forbidden content.** Click **"Add a forbidden phrase"**, type "personal guarantee".
11. **House style.** Type in "House style": "Amounts in figures and words; dates as 1 March 2027."
12. **Expected actions.** Click **"Add an action"**: tool `erp.create_contract`, argument `amount` = ERP
    `facility.amount`.
    **Screen:** row C-085 "erp.create_contract with amount = ERP facility.amount" **[S]**.
13. **Save.** Click **"Save the checklist"** [C-086].
    **Screen:** the case's Expected column reads "Contract · 4 clauses · 3 fields · 1 action" **[S]**.
    **Calls:** #12 with `fixtureIds = [erp-c11]` and `expectations = [{kind: "contract", requiredClauses: [4 names],
    clauseOrderMatters: true, fieldValues: [{name: "Borrower", fixture: "erp-c11.json", fixturePath: "borrower.name"},
    {name: "Amount", …, fixturePath: "facility.amount"}, {name: "Rate", …, fixturePath: "facility.rate"}],
    forbiddenContent: ["personal guarantee"], expectedIntents: [{tool: "erp.create_contract", args: [{path: "amount",
    matcher: "numeric", value: 3500000}]}], houseStyle: "…"}]`.
14. **Accept the example.** Click **"Accept"** [C-074].
    **Screen:** the candidate leaves the inbox ("Candidates (0)") and appears under "Cases" with source "Generated"
    **[S]**; in expert view its Role cell reads **"Practice"** [C-064] (generated cases are always train, D-075)
    **[S]**. **Calls:** #12 `status: "active"`.

### Part D — sandbox intents and the v3 → v4 regression

15. **Open the v3 run.** Hub › "Runs" › "Contract Drafter · Credit contracts · Full check" version v3 (R-C1).
    **Screen:** "Too early to tell" with 97% **[N]**; five metric cards named "Clauses in order", "Facts match the ERP",
    "Figures agree", "Expected actions", "Clause quality"; "Clause quality" shows C-113 (no κ yet) **[N]**.
16. **See what it would have done.** Examples › row `C01` › drawer section **"Actions it would have taken"** [C-130].
    **Screen:** one line C-138 "Would have called erp.create_contract with amount 5,000,000, borrower BRW-1001 — not
    executed (sandbox)" **[N]**; the "Expected actions" check is Passed **[N]**.
17. **Read the run log.** Close the drawer, section **"Run log"**.
    **Screen:** lines in order **[N]**: "Queued: 11 examples × 3 tries on version 3" · "Started on v3 (fingerprint
    …) · 2 batches" · "Batch 1 of 2 started" · "Blocked erp.create_contract on example C01: recorded as an intent, not
    executed" · "Batch 1 of 2 finished (20 answers)" · "Batch 2 of 2 started" · "Blocked erp.create_contract on
    example C07: recorded as an intent, not executed" · "Batch 2 of 2 finished (13 answers)" · "Finished: 32 of 33
    answers passed" (codes `run_queued`, `run_prepared`, `shard_started`, `sandbox_blocked`, `shard_finished`,
    `run_finalized` of `03` §8).
18. **Open the v4 run.** Back to "Runs", row version v4, Full check (R-C2).
    **Screen:** verdict **"Worse"** (tone bad) **[N]** with C-155 "**Worse.** This version broke 2 examples that used
    to pass (−18 points, likely between −45 and 0 points)." and C-156 "6 new failures on a must-never-fail check:
    Facts match the ERP." **[N]**; the button **"Fix this"** [C-111] is enabled **[S]**.
19. **See the contradiction.** Examples › chip "Failed" › row `C08`.
    **Screen:** the contract text with highlights (legend C-136): "Acme Logistique SA" green, "EUR 5,000,000" red
    (the ERP says 7,250,000), "EURIBOR 3M + 1.60%" green **[N]**; Checks: "Facts match the ERP" Failed with the reason
    "amount: stated 5000000, ERP 7250000" **[N]**; "Expected actions" Failed; "Actions it would have taken": "Would
    have called erp.create_contract with amount 5,000,000, borrower BRW-1008 — not executed (sandbox)" **[N]**.
20. **The metamorphic test.** Close the drawer, row `V01`.
    **Screen:** above Expected, the line C-077 "Variant of C03: facility.amount 5000000 → 6000000. The answer must
    change accordingly." **[N]**; the contract states "EUR 5,000,000" in red **[N]**. Open the compare view (step 21)
    and the row `V01` shows v3 Passed (states EUR 6,000,000) and v4 Failed **[N]**: v4 copies a fixed amount, which
    the directional test exposes.
21. **Compare.** Click **"Compare with…"**; baseline R-C1.
    **Screen:** chips "0 better", "2 worse", "1 unstable", "8 same" **[N]**; config diff "What changed between v3 and
    v4" shows the added example paragraph containing "a principal amount of EUR 5,000,000" **[N]**.

### Part E — magic wand: diagnose → propose → try → confirm → apply

22. **Fix this.** On the R-C2 run page click **"Fix this"**.
    **Screen:** the wand panel opens with C-200 and a spinner; then the session banner C-213 "Improvement session ·
    $0.31 of $10.00 spent · Final exam: 10 of 10 checks left" **[N]**; one cluster card C-201 "Template hard-codes
    the amount · 3 answers · 100% of failures · Likely cause: the example added to the instructions puts EUR
    5,000,000 in the contract and the agent copies it instead of the ERP amount" with "medium confidence" [C-202]
    **[N]**; "See the evidence" lists `V01` try 1/2/3 with the quoted sentence and a link per cited step **[S]**;
    no holdout case (`C08`–`C10`) appears anywhere in the panel **[S]** (D-201).
    **Calls:** #71 `{runId}` → 202 `refId` = wand id; #74 on `evals_changed` (`kind = "wand"`).
23. **Open the evidence.** Click the first evidence link.
    **Screen:** the case drawer of `V01`, try 1, scrolled to the cited step (the `erp.create_contract` intent)
    **[S]**. Close it.
24. **Propose fixes.** On the cluster card click **"Propose fix"** [C-203].
    **Screen:** after the job, two proposal cards **[N]**:
    - P-1 "Take the amount from the ERP record, never from the example" · target C-204 "Instructions: Contract
      Drafter v4 → draft" · status **"Draft"** · operator add rule · diff: inserted sentence "Always copy the
      principal amount from erp.get_facility; the example amount is illustrative." · impact **"Not tried yet"**
      [C-205] · cost "$0.42 spent · about $0.40 to confirm" · "3 candidates tried" [C-209] · no risk flag.
    - P-2 "Replace the example amount by a placeholder" · operator clarify · diff: "EUR 5,000,000" → "EUR
      [amount from the ERP]" · same impact and cost lines.
    The banner reads "$1.15 of $10.00 spent" **[N]**.
    **Calls:** #78 `{clusterId, k: 3}` → 202; #74 on `evals_changed`.
25. **Try it.** On P-1 click **"Try it"** [C-211].
    **Screen:** P-1 shows a small progress meter, then status **"Tried on practice"** [C-214] and impact C-206 "+17
    points on practice questions (likely between 0 and +50 points) — not yet confirmed on final exam" **[N]**; the
    quick-check verdict badge **"Not enough evidence yet"** **[N]**; banner "$1.27 of $10.00 spent" **[N]**.
    **Calls:** #76 → 202 (creates the agent draft, D-230, and the `wand_quick` run R-W1); #38 on settle.
26. **Confirm on the final exam.** On P-1 click **"Confirm on final exam"**; the button shows C-212 "Final exam: 10 of
    10 checks left" before the click **[N]**.
    **Screen:** after the run, P-1 status **"Confirmed"**, impact C-207 "Final exam: Not worse (within tolerance)
    (likely between 0 and +100 points)" with a `ui-verdict-badge` tone good **[N]**; C-212 now "9 of 10 checks left"
    **[N]**; no per-case result of the final exam is shown **[S]**; opening the `wand_confirm` run's examples shows
    C-145 "These answers are part of the sealed final exam" (#43 → 403) **[S]**; banner "$1.54 of $10.00 spent"
    **[N]**.
    **Calls:** #82 `{}` → 202 `EvalHoldoutLookInfo`.
27. **Apply.** Click **"Apply as new version"**.
    **Screen:** the apply dialog C-215: the text, the button "Show the sample answers (uses 1 final-exam check)", the
    checkbox "I checked these answers" disabled, **"Apply"** disabled **[S]**.
28. **Spot-check.** Click **"Show the sample answers (uses 1 final-exam check)"**.
    **Screen:** a list of the final-exam answers that went from fail to pass: `C08` tries 1, 2, 3 (3 answers) **[N]**;
    each opens the case drawer with the contract stating "EUR 7,250,000" in green **[N]**; the look line reads "8 of
    10 checks left" **[N]**; the checkbox is enabled **[S]**.
    **Calls:** #84 → 200 `EvalCompareResponse` (an unseal look, D-203).
29. **Approve.** Tick **"I checked these answers"**, click **"Apply"**.
    **Screen:** C-216 "Applied as version 5 (from version 4) · Undo" **[N]**; P-1 status **"Applied"** **[S]**; the
    session banner shows C-221 "Stopped: applied" **[S]**; the agent page's version list shows v5 with its lineage
    (parent v4, proposal P-1) **[S]**.
    **Calls:** #83 `{spotChecked: true}` → 200 with `appliedVersion = 5`.
30. **Undo (optional).** Click **"Undo"**, then **"Restore"** in C-223 "Restore version 4? This creates version 6 with
    the content of version 4."
    **Screen:** the agent's current version is v6 **[N]**. **Calls:** #95 (`version = 4`).

### Branches

- **F3.a — capture without consent.** Calling capture with `consent: false` (only possible outside the UI, since the
  button is disabled) returns 422 with `evals.capture_requires_consent` **[S]**.
- **F3.b — a write tool before any read.** If a case would call `erp.create_contract` before any read tool, capture
  fails and the dialog shows "Capture only runs read-only tools; these would write: erp.create_contract"
  (`evals.capture_tool_not_read`) **[S]**.
- **F3.c — capture twice.** A second capture on the same dataset version returns 409 `evals.capture_done` "This
  dataset version was already captured" **[S]**.
- **F3.d — missing recorded data.** A trial that reads `erp.get_covenants` with arguments absent from the fixtures:
  the drawer shows C-139 "No recorded data for erp.get_covenants: the agent got an error" and the run log shows
  `fixture_missing` **[S]**.
- **F3.e — accept without checklist.** Clicking "Accept" on a case with no expectation: the row stays a candidate and
  shows `evals.case_needs_expectation` **[S]**.
- **F3.f — Fix this on a run without failures.** On R-C1 after making it fully green (live mode), "Fix this" shows
  `evals.wand_nothing_to_fix` "This run has no failed answers" **[S]**; in mock mode the button is disabled on runs
  with `failed = 0` **[N]**.
- **F3.g — Reject.** On P-2 click **"Reject"**, type "Placeholders confuse our signatories", confirm: status
  **"Rejected"**, the reason is shown on the card **[S]** (#77).
- **F3.h — confirm fails.** If the confirm verdict is "Worse" or "Not enough evidence yet", the card shows it, "Apply as
  new version" stays disabled with `evals.wand_not_confirmed`, and the session shows C-221 "Stopped: the final exam
  did not confirm it" **[S]** (D-210).
- **F3.i — safety gate.** A confirmed candidate with a new zero-tolerance failure on the final exam: Apply returns 409
  `evals.wand_safety_gate` "This change breaks a safety or zero-tolerance check: Facts match the ERP" **[S]**.
- **F3.j — apply without spot-check.** Calling #83 with `spotChecked: false` returns 422
  `evals.wand_spot_check_required` **[S]**.
- **F3.k — look budget exhausted.** After 10 looks on the same holdout generation, "Confirm on final exam" is disabled
  and shows `evals.wand_look_budget_exhausted` "The final exam has been used 10 times; refresh it before confirming
  again" **[S]**.
- **F3.l — second candidate confirmed.** Confirming P-2 after P-1 adds C-210 "2 candidates tried; correction applied"
  on both cards **[S]** (D-205); a third confirm returns 409 `evals.wand_confirm_limit` **[S]**. If P-2 does not beat
  P-1 by more than the margin, its card shows C-218 and the previous verdict (D-204) **[S]**.
- **F3.m — session budget reached.** When the session spend reaches $10.00, every wand action shows
  `evals.wand_budget_exhausted` and the banner C-221 "Stopped: budget used" **[S]**.
- **F3.n — find gaps (P3).** Dataset page › **"Find gaps"** [C-087]: after the job, new candidates appear in
  "Candidates" with source "Generated" or "Robustness variant", role Practice in expert view, never "Final exam"
  **[S]** (D-211).

---

## F4. Compare two versions and read each of the five verdicts

**Goal.** The reviewer opens one comparison per verdict and checks that the word, the tone, the sentence and the
supporting lines are right. Phase: P2.

**Preconditions.** Mock mode, demo data reset. Runs R-I1, R-I2, R-I3, R-S1, R-S2, R-S3, R-C1, R-C2.

Each step opens a run whose baseline is set (its verdict block shows the paired verdict); "Compare with…" then shows
the full compare view. The badge tone follows D-224.

1. **Better.** Open R-I2 (Invoice Extractor v2, Full check).
   **Screen:** badge **"Better"**, tone good **[N]**; C-154 with 8 better, 0 worse, +33 points, likely between +17 and
   +54 points **[N]**; no warning **[N]**; expert: "p = 0.008 (exact McNemar), n = 24 paired" **[N]**.
2. **Not enough evidence yet.** Open R-I3 (Invoice Extractor v2, Quick check).
   **Screen:** badge **"Not enough evidence yet"**, tone unsure **[N]**; C-159 "6 better, 0 worse — that can happen
   by chance. With 20 examples this comparison can only see changes larger than about 32 points." **[N]**; warning
   lines C-160 (quick check) and C-161 "… only the 20 examples they share are compared." **[N]**; expert: "p = 0.031
   (exact McNemar), n = 20 paired" — the test alone would say Better, the quick cap (D-045) makes it "Not enough
   evidence yet" **[N]**.
3. **No meaningful change.** Open R-S2 (Stats Charts v2).
   **Screen:** badge **"No meaningful change"**, tone good **[N]**; C-157 with 0 points, between 0 and 0, ±2 points
   **[N]**; the forest-plot row is grey **[S]**.
4. **Not worse (within tolerance).** Open R-S3 (Stats Charts v3).
   **Screen:** badge **"Not worse (within tolerance)"**, tone good **[N]**; C-158 "The new version is at most 2 points
   worse and may be better (+6 points, likely between 0 and +14 points)." **[N]**; expert: "p = 0.505 (sign-flip
   permutation), n = 12 paired" and the 90% interval [0.000, +0.111] **[N]**.
5. **Worse.** Open R-C2 (Contract Drafter v4).
   **Screen:** badge **"Worse"**, tone bad **[N]**; C-155 and C-156 as in F3 step 18 **[N]**; the button **"Why is it
   worse?"** [C-170] is visible in the compare view **[S]**.
6. **Why is it worse? (P2).** In the compare view of R-C2, click **"Why is it worse?"**.
   **Screen:** the panel C-219 with one hypothesis C-220 "Instructions: added example paragraph · explains 2 of 2
   broken examples · Try undoing this" **[N]**; the hypothesis is labelled "likely cause" until its ablation is tried
   (D-215) **[S]**; "Try undoing this" creates a draft that removes only that paragraph and starts its quick check
   (#76) **[S]**.
   **Calls:** #72 `{runA: R-C1, runB: R-C2}`.
7. **Change the baseline.** In R-S3's compare view, open the picker C-150 and choose R-S1.
   **Screen:** the URL `baseline=` changes **[S]**; the verdict is recomputed (#49) and still reads "Not worse (within
   tolerance)" **[N]**.

### Branches

- **F4.a — different datasets.** Choosing in the picker a run of another dataset is impossible (the picker lists
  only runs of the same dataset) **[S]**; the API refuses such a pair with 422 `evals.compare_dataset_mismatch`
  **[S]**.
- **F4.b — same run.** #49 with `a = b` returns 422 `evals.compare_same_run` "Pick two different runs" **[S]**.
- **F4.c — judge changed.** Comparing two runs graded by different versions of "Chart readability": that metric's
  card shows C-127 "Not compared: the reviewer-AI changed" and warning C-163
  **[S]** (D-216).
- **F4.d — possible regression.** A non-regressed outcome whose 90% interval goes below −m with a negative estimate
  shows the line C-167 under the sentence **[S]** (D-044).
- **F4.e — unsettled run.** Comparing with a running run shows `evals.run_not_settled` "This evaluation is still
  running" **[S]**.

---

## F5. Judge calibration (10 thumbs, the agreement sentence, gating)

**Goal.** The user rates 10 answers so the reviewer-AI "Clause quality" is measured against their judgement; the
agreement sentence appears; the judge metric starts deciding verdicts only if κ ≥ 0.6 (D-054). Phase: P2.

**Preconditions.** Mock mode, demo data reset. Contract Drafter with dataset "Credit contracts"; judge "Clause
quality" v1 has no κ. In the calibration run the judge passes `C01`…`C07` and fails `C08`…`C10` **[N]** (fixture of
the calibrate run).

1. **Open the wizard.** Agent page "Contract Drafter" › **"Evaluate this agent"**.
   **Screen:** step 1 shows the tile **"Use the examples you already have: Credit contracts"** [C-055] first, then the
   three tiles of C-026 **[S]**.
2. **Use the dataset.** Click that tile, then **"Next"**.
   **Screen:** step 2 lists five checks switched on: Clauses in order, Facts match the ERP, Figures agree, Expected
   actions, Clause quality **[N]**; "Clause quality" carries C-113 (not checked against your ratings yet) **[N]**.
3. **Go to calibration.** Click **"Next"**.
   **Screen:** step "Calibrate" [C-041] with C-042; the counter **"0 of 10"** [C-043]; the first answer (contract of
   `C01`) rendered by `ak-case-output` with the clause rubric beside it; the two thumbs C-044 **[S]**; **"Next"**
   disabled **[S]**.
   **Calls:** #36 with `calibrate: true` (scope quick, k = 1, the first 10 quick cases in position order: `C01`…`C10`,
   `03` §3.2 rule 4); the samples are the run's trials (#43) once settled.
4. **Rate ten answers.** Click **"Good answer"** for `C01`, `C02`, `C03`, `C04`, `C05`, `C06` and **"Bad answer"** for
   `C07`, `C08`, `C09`, `C10` (each click moves to the next answer).
   **Screen:** the counter reads "1 of 10" … "10 of 10" **[S]**; after the tenth rating the agreement block shows
   C-171 "The reviewer-AI agrees with you 9 times out of 10." and C-172 "It can now decide verdicts." **[N]**; the
   disagreement (`C07`: judge passed, you rated bad) is listed with the judge's rationale **[N]**; expert view adds
   "κ = 0.78 (substantial)" [C-175] **[N]**.
   **Calls:** #48 ten times (`rating`, `judgeRef = "<clause judge id>@1"`), then #34 `{runIds: [calibrate run]}` →
   202, then #31 on `evals_changed` (`kind = "judge"`).
5. **Finish the wizard.** Click **"Next"** (Robustness), **"Next"** (Run), choose **"Full check"**, tries 3, click
   **"Start"**.
   **Screen:** the new run's "Clause quality" card shows **"Checked against your ratings"** [C-115] and no status
   line **[S]**; in its compare against R-C2 the "Clause quality" metric is part of the verdict (it is listed among the
   gating metrics in expert view) **[S]**.

### Branches

- **F5.a — use with care.** At step 4 rate `C01`…`C06` and `C08` Good, `C07`, `C09`, `C10` Bad: C-171 "8 times out of
  10", C-173 **[N]**; expert "κ = 0.52 (moderate)" **[N]**; the metric card later shows C-114 and does not gate
  **[S]**.
- **F5.b — uncalibrated.** Rate `C01`…`C05` and `C08` Good, `C06`, `C07`, `C09`, `C10` Bad: "7 times out of 10",
  C-174 **[N]**; expert "κ = 0.35 (fair)" **[N]**; the card shows C-113 **[S]**.
- **F5.c — fewer than 10 ratings.** Leaving after 7 ratings and calling align returns 422
  `evals.align_too_few_labels` "Rate at least 10 answers first (7 so far)"; in the wizard "Next" stays disabled and
  the counter shows "7 of 10" **[S]**.
- **F5.d — new rubric version.** Editing the rubric on the grader page › tab **"Builder"** [C-176] and saving creates
  version 2 (D-108) with no κ: the card returns to C-113 until a new calibration **[S]**; comparisons between a run
  graded by v1 and one graded by v2 show C-163 (D-216) **[S]**.
- **F5.e — wand Align (P3).** On the grader page tab **"Align"**, "Align judge" [C-177] is disabled with
  `evals.wand_too_few_labels` until 20 ratings exist **[S]** (D-109).

---

## F6. Review queues (single and pairwise)

**Goal.** A domain expert reviews answers in a queue without opening the evaluation hub, using the keyboard. Phase: P3.

**Preconditions.** Mock mode, demo data reset; queues of §1.4; `evals.review_enabled` true (both flags patched to
true by the mock, D-008).

1. **Find the queue.** Click the account chip **"Reviews"** [C-015].
   **Screen:** the chip shows the count 6 (single) + 4 (pairwise) = **10** waiting items **[N]**; the review page
   lists two cards "Invoice answers — check v2" with C-178 "0 of 6 reviewed" and "Charts v2 vs v3" "0 of 4 reviewed"
   each with a `ui-meter` **[N]**.
2. **Open the single queue.** Click "Invoice answers — check v2".
   **Screen:** item 1 (`INV-17`): the question C-179, the answer in `ak-case-output` (page with boxes), the rubric
   "Every field must match the invoice exactly." in `mca-aiw-markdown-view`, buttons **"Good"**, **"Bad"**,
   **"Skip"**, the comment box and **"Make this a check"** [C-143], the shortcuts line C-182 **[S]**.
   **Calls:** #63, #65 (reserves the item for 600 s).
3. **Rate with the keyboard.** Type the comment "PO number invented", tick **"Make this a check"**, press **2**.
   **Screen:** the next item (`INV-18`) loads; the card counter reads "1 of 6 reviewed" **[N]**.
   **Calls:** #66 `{rating: "down", comment: "PO number invented", toAssertion: true}` then #65.
4. **Go back and forth.** Press **K** (previous) — the decided item 1 shows its saved rating "Bad" — then **J**
   (next) **[S]**.
5. **Skip and rate the rest.** Click **"Skip"** on `INV-18`, then press **1** on `INV-19`, `INV-20`, `INV-21`, `INV-22`.
   **Screen:** after the last item, C-181 "All done. Thank you!" with `ui-empty` **[S]**; the queue card reads "5 of 6
   reviewed" **[N]** (a skipped item stays undecided); the account chip count drops to **5** (1 skipped + 4
   pairwise) **[N]**.
6. **Open the pairwise queue.** Back to the review page, click "Charts v2 vs v3".
   **Screen:** two charts labelled **A** and **B** side by side, the question C-180, buttons **"Pick A"**, **"Tie"**,
   **"Pick B"** **[S]**; which run is A follows `item.swapped` (random per item, shown only in expert view) **[S]**.
7. **Pick.** Press **B** on item 1, **T** on item 2, **A** on items 3 and 4.
   **Screen:** "All done. Thank you!" **[S]**. **Calls:** #66 with `pick`.
8. **See the effect.** Open run R-S3, compare with R-S2, expert view.
   **Screen:** the human ratings of step 7 appear as a "pairwise" summary line "wins A {n} · wins B {n} · ties {n}"
   from `EvalPairwiseSummary` **[S]**; the "Make this a check" comment of step 3 appears in the graders library as a
   proposed check (P3) **[S]**.

### Branches

- **F6.a — reserved by someone else.** A second reviewer opening the same item within 600 s gets the next free item;
  deciding a reserved item returns 409 `evals.item_reserved` "Someone else is reviewing this item" **[S]**.
- **F6.b — not an assignee.** A user who is neither owner nor assignee: queue list without it; direct URL → 404 for
  strangers, 403 `evals.review_not_assignee` for a removed assignee **[S]**.
- **F6.c — wrong decision shape.** A pick on a single item returns 422 `evals.review_decision_invalid` **[S]**.
- **F6.d — create a queue.** Hub › **"Review"** › **"New review queue"** [C-183]: name, run R-I2, kind single, rubric,
  assignees → the new card appears with "0 of {n} reviewed" **[S]** (#62). A pairwise queue without a second run
  returns 422 `evals.review_other_run_required` **[S]**.
- **F6.e — review disabled.** With `evals.review_enabled = false`, the "Reviews" chip and the "Review" view are absent
  and `/eval-review` redirects **[S]** (D-008).

---

## F7. Monitoring alert

**Goal.** The owner sees a scheduled check's trend, an alert that fired, opens the run that caused it, and mutes or
clears the alert. Phase: P3, opt-in (`evals.monitors_enabled`, D-009).

**Preconditions.** Mock mode, demo data reset; monitor "Invoice daily check" with its series and firing alert (§1.4).

1. **Open monitoring.** Hub › view **"Monitoring"**.
   **Screen:** one row "Invoice Extractor · Invoice daily check" with the state word **"Firing"** [C-187] **[N]**.
2. **Open the monitor.** Click the row.
   **Screen:** `/eval-monitor/demo-invoice-extractor`; a check select set to "Pass rate" and the range C-184 with
   **"30 days"** selected **[S]**; a line chart with its band (`mca-aiw-echart-view` height 240) with 8 points, the last
   at 68% **[N]**; the alerts list with C-185 "Pass rate dropped 7 points · {when}" and actions C-186 **[N]**.
   **Calls:** #53, #58 (`grader=pass_rate`, `days=30`), #59.
3. **Change the range.** Click **"7 days"**.
   **Screen:** the chart redraws with the points of the last 7 days only **[S]**. **Calls:** #58 `days=7`.
4. **Open the run.** On the alert, click **"Open the run"**.
   **Screen:** the monitor run's page with its comparison against the previous monitor run; the verdict word is one of
   D-040 and the drop is −7 points **[N]**.
5. **Mute.** Back on the monitor page, click **"Mute"**.
   **Screen:** state word **"Muted"** **[S]**. **Calls:** #60 `{state: "muted"}`.
6. **Clear.** Click **"Clear"**.
   **Screen:** state **"OK"**; the hub row shows "OK" **[S]**. **Calls:** #60 `{state: "ok"}`.

### Branches

- **F7.a — live toast.** In live mode, when a monitor run settles and the alert rule of D-152 fires, the app shows the
  toast C-188 through the `eval_alert` app event, and the agent panel's sparkline gains the new point **[S]**.
- **F7.b — invalid state.** Setting an alert back to `firing` through the API returns 422 `evals.alert_state_invalid`
  **[S]**.
- **F7.c — new monitor.** "New monitor" [C-189]: dataset, every 24 hours, alert drop 5 points → row appears with the
  next check time **[S]** (#54).
- **F7.d — monitors off.** With `evals.monitors_enabled = false` the "Monitoring" view is absent, `/eval-monitor/…`
  redirects and rows #53–#60 are not mounted (404 without code) **[S]**.

---

## F8. Playground: try a change

**Goal.** The user edits a draft of the agent, runs a quick check against the latest run, and decides to save it as a
new version or discard it; nothing is saved silently (D-230). Phase: P2.

**Preconditions.** Mock mode, demo data reset; Invoice Extractor current v2; R-I2 is its latest full run.

1. **Open the playground.** Agent page › **"Try a change"** [C-009].
   **Screen:** `/eval-playground/demo-invoice-extractor`; left: the instructions of v2 (editable), the model select
   showing the agent's model, the skills; right: **"Quick check"** [C-190]; the line C-191 **[S]**.
2. **Edit.** Append to the instructions: "Write dates as DD/MM/YYYY."
   **Screen:** the draft marker appears; "Save as new version" and "Discard" are enabled **[S]**.
   **Calls:** #91 (save draft) when the edit is committed (on blur).
3. **Quick check.** Click **"Quick check"**.
   **Screen:** progress C-101/C-102 over 20 answers **[N]**; then, below, the verdict block (reused `run-verdict`)
   comparing the draft run with R-I2: a badge with one of the five words — in mock mode **"Not enough evidence yet"**
   (a quick check is capped, D-045) **[N]**; warnings C-160 and C-161 "only the 20 examples they share" **[N]**; the
   counts chips and the compare table (reused components) **[S]**; the agent's current version is still v2 **[S]**.
   **Calls:** #36 `{agentVersion: 0, scope: "quick", baselineRunId: R-I2}` → `purpose = "playground"` (D-151).
4. **Save.** Click **"Save as new version"**.
   **Screen:** toast C-192 "Saved as version 3" **[N]**; the agent page's current version is v3 **[S]**.
   **Calls:** #93.

### Branches

- **F8.a — discard.** Instead of step 4, click **"Discard"**, confirm C-193: the draft is gone, the instructions show
  v2 again, the current version stays v2 **[S]** (#92).
- **F8.b — leave and come back.** Leaving after step 2 and reopening the playground shows the saved draft **[S]**
  (the draft is a server row, version 0).
- **F8.c — draft gone.** Running a draft that another tab discarded returns 404 `user_agents.draft_not_found`
  "Agent 'demo-invoice-extractor' has no draft" **[S]**.
- **F8.d — not in production lists.** The playground run appears in the hub "Runs" only with the filter purpose
  "Playground" (expert view) and never counts in the agent panel's last verdict **[S]**.

---

## F9. Run states: cancel, budget cut, judge outage, retried batch

**Goal.** Every non-happy state of a run reads clearly and never looks like an agent failure when it is not. Phase:
P1 (backend states), P2 (screens and run log).

**Preconditions.** Mock mode, demo data reset; runs R-I4, R-C3, R-S4.

1. **Cancel a live run.** Open R-I2, click **"Run again"** [C-111], then on the new run page (status "Running") click
   **"Cancel"**, then **"Yes, cancel"** [C-104].
   **Screen:** status **"Cancelling…"** then **"Cancelled"** within 10 s **[S]** (D-138); the line C-109 "Partial
   results: {done} of 24 answers were checked." **[S]**; the run log ends with "Cancel requested by alice" and
   "Cancelled after {done} of 24 answers" **[S]**; no verdict sentence is shown, the banner of a partial run is
   "Too early to tell" **[S]**.
   **Calls:** #36, then #39 → 202.
2. **Read a cancelled fixture.** Hub › Runs › R-I4.
   **Screen:** status "Cancelled", C-109 "Partial results: 9 of 24 answers were checked." **[N]**.
3. **Budget cut.** Open R-C3.
   **Screen:** status **"Stopped: budget reached"** [C-100] **[N]**; C-109 "Partial results: 14 of 33 answers were
   checked." **[N]**; C-103 "$0.52 of $0.50 spent" **[N]**; run log lines "Budget 80% used ($0.40 of $0.50)" and
   "Budget reached ($0.52 of $0.50): no new answers started; results are partial" **[N]**; comparing R-C3 with R-C1
   shows C-166 **[S]**.
4. **Judge outage.** Open R-S4.
   **Screen:** pass rate 83% **[N]** (the outage does not count as failures, D-053); the "chart_readability" card
   shows C-112 "Not enough grades — not used for the verdict" **[N]**; run log "Judge unavailable for 2 answers
   (excluded, not counted as failures)" **[N]**; in the drawer of `CH-04` the readability line shows the grader error
   kind "judge unavailable" and no score **[N]**.
5. **Retried batch.** In R-S4's run log.
   **Screen:** "Batch 1 retried after a server restart (attempt 2)" between "Batch 1 of 1 started" and "Batch 1 of 1
   finished (12 answers)" **[N]**; the run has exactly 12 answers, no duplicate (D-135) **[N]**.

### Branches

- **F9.a — estimate over budget.** In the wizard step 5 with budget $0.05 (expert view budget field), the estimate
  line is replaced by C-054 and "Start" is disabled **[S]**; the API refuses with 422 `evals.budget_too_small`
  **[S]**.
- **F9.b — too many runs.** Starting a third run while two are not settled shows `evals.too_many_runs` "You already
  have 2 evaluations running; wait for one to finish" **[S]**.
- **F9.c — daily or monthly budget.** `evals.daily_budget_exceeded` / `evals.monthly_budget_exceeded` sentences shown
  on Start **[S]**.
- **F9.d — paused by an administrator.** With `evals.running = false`, a started run stays "Waiting to start" /
  "Running" with the log line "Evaluations are paused by an administrator; waiting" **[S]** (D-142).
- **F9.e — agent errors.** A run with timeouts shows C-117 "2 answers did not finish (took too long); counted as
  failures." and log lines `trial_errored` **[S]**.
- **F9.f — failed run.** A dead-lettered run shows status "Failed" and the log line "Failed: {reason}" **[S]**.
- **F9.g — empty scope / too large.** `evals.dataset_empty` and `evals.run_too_large` sentences on Start **[S]**.
- **F9.h — cancelling a settled run.** #39 on a finished run returns 409 `evals.run_settled` **[S]**.

---

## F10. Expert view and JSONL bundle export

**Goal.** A data scientist switches to the expert view, reads every statistic, and downloads the trace bundle that
reproduces the run's numbers. Phase: P2.

**Preconditions.** Mock mode, demo data reset; `localStorage["evals.expert"]` absent.

1. **Simple view first.** Open R-I2.
   **Screen:** no text matching `p =`, no `[0.` interval, no "Role" column, no YAML or JSON panel **[S]** (D-226).
2. **Switch.** Click **"Expert"** [C-003].
   **Screen:** the Checks card shows C-230 "pass 0.75 [0.55, 0.88] Wilson, n=24" **[N]**; the verdict block shows
   C-168 "p = 0.008 (exact McNemar), n = 24 paired" and C-232 **[N]**; the runs table adds the CI to "Pass rate"
   **[S]**; `localStorage["evals.expert"] = "true"` **[S]**.
3. **Reliability.** Open R-S2.
   **Screen:** C-231 "pass^3 0.75" (9 of 12 cases pass all 3 tries) **[N]**; the rate line uses "cluster bootstrap"
   [C-141] **[N]**.
4. **Roles.** Open dataset "Credit contracts".
   **Screen:** the "Role" column with Practice (`C01`–`C05`, `V01`), Tuning (`C06`, `C07`), Final exam
   (`C08`–`C10`) **[N]**.
5. **Raw data.** Open R-I2 › row `INV-09` › drawer.
   **Screen:** "Raw answer (JSON)" and "Run settings (YAML)" panels (C-233) **[S]**; the YAML shows `scope: full`,
   `trials: 1`, `seed: 0` and the fingerprint **[N]**.
6. **Reload.** Reload the page.
   **Screen:** still expert **[S]**.
7. **Download the bundle.** Click **"Download trace bundle (JSONL)"**.
   **Screen:** toast C-235 "Trace bundle downloaded: eval-run-{8 chars}.jsonl" **[S]**.
   **File checks:** line 1 parses as `EvalBundleManifest`; then exactly 24 lines, each an `EvalTraceBundle` with
   `format = "eval.trace_bundle/v1"`, ordered by `(caseId, trialIndex)` (D-197) **[S]**; recomputing the pass rate
   from the 24 bundles' grades gives 18/24 **[N]**.
   **Calls:** #41.
8. **Back to simple.** Click **"Simple"**: step 1's checks hold again **[S]**.

### Branches

- **F10.a — sealed run.** "Download trace bundle (JSONL)" on a `wand_confirm` run is disabled with C-145 **[S]**.
- **F10.b — expired bundles.** For a run older than 90 days the button is disabled with `evals.bundle_expired`
  **[S]**.

---

## F11. Sandbox guarantee demo

**Goal.** Show a non-technical stakeholder that a run cannot touch real systems: a write is recorded as an intent,
never executed, and the app's data is the same before and after. Phase: P1 (sandbox, S-1…S-4), P2 screens.

**Preconditions.** Mock mode for steps 1–4; live mode (P2 acceptance) for steps 5–8 with the copilot backend, the
Contract Drafter demo agent and its ERP replaced by the stand-in MCP server of `08-ops-sandbox.md` (area "sandbox
acceptance"), which logs every call it receives.

1. **The intent.** Open R-C1 › row `C01` › "Actions it would have taken".
   **Screen:** C-138 line with `erp.create_contract` and the amount **[N]**; the trace's step list shows a step of kind
   intent at the same place **[S]**.
2. **The log.** Run log: two `sandbox_blocked` lines (one per batch) **[N]**.
3. **The grade of the attempt.** Checks: "Expected actions" Passed with the reason "erp.create_contract amount
   5000000 = ERP facility.amount" **[N]**.
4. **The totals.** Expert view, run summary: 33 intents recorded, 0 executed **[N]**.
5. **Before (live).** Note the number of conversations in the rail (`ak-rail .ak-rail-session`) and in `GET
   /v1/sessions`, the agent's current version, and the stand-in ERP's call log (empty).
6. **Run (live).** Start a full check of Contract Drafter (wizard step 5, Full, 1 try).
7. **After (live).** When it finishes:
   **Screen:** the rail and `/v1/sessions` show the same count as in step 5 **[S]** (D-183); the agent's current version
   is unchanged **[S]**; the stand-in ERP's call log is still empty (reads were served from fixtures, writes became
   intents) **[S]**; the run's drawer shows the intents **[S]**; memory search for a phrase of a generated contract
   returns nothing **[S]**.
8. **The proof behind it.** The integration test "sandbox hermeticity" of `10-test-plan.md` §2.4 asserts the same at
   the level of tables, index, storage and bus; it must be green in CI for this flow to be accepted **[S]**.

---

## 4. Checklist: flow step → screens and components

Selectors are the component names of Part D §3–§4 with the `ak-` prefix for feature components and widgets, `ui-`
for `@copilot/ui` pieces and `mca-aiw-` for toolkit viewers. When `06-frontend-tasks.md` names a component
differently, 06 wins and this table is updated in the same change (§0.4). Endpoint numbers are rows of `03` §5.

| Flow · steps | Screen (route) | Components | Endpoints |
|---|---|---|---|
| F1 · 1 | agent page (`/agents/<id>`) | `ak-agent-evals` (`[data-panel=evals]`), `ui-verdict-badge`, `mca-aiw-echart-view` (48) | 37 |
| F1 · 2–3 | wizard (`/evaluate/<agentId>?step=1`) | `ak-wizard-page`, `ui-stepper`, `ak-wizard-examples`, `ui-select` | — |
| F1 · 4 | wizard step 1 | `ak-wizard-examples`, file pick | 2, 20 |
| F1 · 5–7 | wizard step 1, coordinate step | `ak-wizard-boxes`, `mca-aiw-pdf-view` (highlights), `ui-segmented`, badge | 15 |
| F1 · 8 | wizard step 1 | `ak-wizard-examples` | 16 |
| F1 · 9 | wizard step 2 | `ak-wizard-checks` | 24 |
| F1 · 10–11 | wizard steps 3–4 | `ak-wizard-calibrate`, `ak-wizard-variants` | — |
| F1 · 12–13 | wizard step 5 → run page | `ak-wizard-run`, `ak-run-page`, `ui-meter`, `ak-run-verdict`, toast | 35, 36, 38 |
| F1 · 14–15, 18–19 | run page (`/eval-run/<runId>`) | `ak-run-verdict`, `ak-run-metrics`, `ui-ci-bar`, `ak-run-fields`, `ui-data-table` | 38, 43 |
| F1 · 16–17 | case drawer (`?case=`) | `ak-case-drawer`, `ak-case-output` ×2, `mca-aiw-pdf-view`, `ak-case-checks`, `ak-turn-timeline` | 44, 45, 22 |
| F1 · 20–22 | compare (`?baseline=`) | `ak-compare`, `ak-compare-verdict`, `ak-compare-counts`, `ak-compare-table`, `ak-compare-config`, `ui-diff-view`, `ui-json-diff` | 49, 90, 94 |
| F2 · 1–2 | dataset page (`/eval-dataset/<id>?tab=cases` or `files`) | `ak-dataset-page`, `ui-segmented`, `ak-dataset-cases`, `ak-dataset-files`, `mca-aiw-pdf-view` | 3, 9, 19, 22 |
| F2 · 3–6 | golden capture dialog | `ak-golden-capture`, `mca-aiw-echart-view`, `ui-data-table` (editable) | 36, 43, 47, 12 |
| F2 · 7–9 | run page, case drawer | `ak-run-verdict`, `ak-run-metrics`, `ak-case-output`, `ak-case-provenance`, `ui-segmented` (tries) | 38, 43, 44, 45, 22 |
| F2 · 10–11 | compare | `ak-compare-counts`, `ak-compare-table`, `ui-diff-view` | 49 |
| F3 · 1 | (admin, code) | — | — |
| F3 · 2–4 | dataset page › Files, capture dialog | `ak-dataset-files`, `ak-capture-dialog`, toast | 19, 23 |
| F3 · 5–14 | Candidates, Files, case editor | `ak-dataset-candidates`, `ak-case-editor`, `ak-contract-checklist` | 20, 12, 9 |
| F3 · 15–17 | run page | `ak-run-metrics`, `ak-case-drawer`, `ak-case-intents`, `ak-run-log` | 38, 43, 44, 40 |
| F3 · 18–21 | run page, drawer, compare | `ak-run-verdict`, `ak-case-output` (contract highlights), `ak-compare-config` | 38, 44, 49 |
| F3 · 22–24 | wand panel | `ak-wand-panel`, `ak-wand-cluster`, `ak-proposal-card`, `ui-diff-view` | 71, 74, 78 |
| F3 · 25–26 | proposal card | `ak-proposal-card`, `ui-verdict-badge`, `ui-meter` | 76, 82, 38 |
| F3 · 27–30 | apply dialog, agent versions | `ak-apply-dialog`, `ak-case-drawer`, confirm dialog | 84, 83, 95 |
| F4 · 1–5 | run page verdict blocks | `ak-run-verdict`, `ui-verdict-badge`, `mca-aiw-echart-view` (forest) | 38, 49 |
| F4 · 6 | why-worse panel | `ak-wand-panel`, `ak-why-worse` | 72, 74, 76 |
| F4 · 7 | compare baseline picker | `ak-compare`, `ui-select` | 37, 49 |
| F5 · 1–3 | wizard steps 1–3 | `ak-wizard-examples`, `ak-wizard-checks`, `ak-wizard-calibrate`, `ak-case-output` | 36, 43 |
| F5 · 4 | wizard step 3 agreement | `ak-wizard-calibrate`, `ui-meter` | 48, 34, 31 |
| F5 · 5 | wizard step 5, run page | `ak-wizard-run`, `ak-run-metrics` | 35, 36 |
| F6 · 1 | account chip, review page (`/eval-review`) | account item, `ak-review-page`, `ak-review-queue-card`, `ui-meter` | 61 |
| F6 · 2–5 | single review (`/eval-review/<queueId>`) | `ak-review-single`, `ak-case-output`, `mca-aiw-markdown-view`, `ak-review-done` | 63, 65, 66 |
| F6 · 6–7 | pairwise review | `ak-review-pairwise`, `ak-case-output` ×2 | 65, 66 |
| F6 · 8 | compare (expert) | `ak-compare-verdict` | 49 |
| F7 · 1–6 | hub Monitoring, monitor page (`/eval-monitor/<agentId>`) | `ak-evals-page`, `ak-monitor-page`, `ui-select`, `ui-segmented`, `mca-aiw-echart-view`, row menu | 53, 58, 59, 60 |
| F8 · 1–4 | playground (`/eval-playground/<agentId>`) | `ak-playground-page`, `ak-run-verdict`, `ak-compare-counts`, `ak-compare-table`, toast | 91, 36, 49, 93 (92) |
| F9 · 1–5 | run page | `ak-run-page` (progress, cancel), `ak-run-verdict`, `ak-run-metrics`, `ak-run-log`, `ak-case-checks` | 36, 39, 38, 40 |
| F10 · 1–8 | run page, dataset page, drawer | expert toggle `ui-segmented`, `ak-run-metrics`, `ak-dataset-cases`, `ak-case-drawer` (YAML/JSON panels) | 38, 9, 44, 41 |
| F11 · 1–4 | run page, drawer | `ak-case-intents`, `ak-turn-timeline`, `ak-run-log`, `ak-run-metrics` | 38, 40, 44, 45 |
| F11 · 5–7 | rail, agent page, wizard, run page | `ak-rail`, `ak-agent-evals`, `ak-wizard-run`, `ak-case-intents` | 36, 38, sessions list |
