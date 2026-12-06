# 01 — Overview

This file explains **why** Eval Studio exists, **what** it does in plain words, **what we copy** from the reference
tools and **what ships in which phase**. It contains no implementation rule that is not already fixed in
`00-decisions.md`; where this file and `00-decisions.md` differ, `00-decisions.md` wins (D-002). Statistics and
graders are specified in `02-science.md`; every wire name is in `03-data-contract.md`.

Contents:

- §1 Context and goal
- §2 Plain-language summary (for non-technical readers)
- §3 Feature benchmark: what we copy, and from whom
- §4 Where we go beyond the reference tools
- §5 Challenges to the original brief (from the literature)
- §6 Phase map: what each phase delivers, in user terms
- §7 The three reference flows
- §8 Glossary and further reading

---

## 1. Context and goal

### 1.1 Context

- Users build their own agents in the copilot UI (`/v1/agents`, table `user_agents`). Today they have no way to know
  whether an agent is good, or whether today's edit made it better or worse.
- The toolkit already has an in-process evaluation engine (`src/adk_agentic_toolkit/evals/`): YAML golden sets, tool,
  plan, draft and product checks, one LLM judge call per case, `--runs`, a `--models` comparison and retrieval metrics.
- That engine is developer-only: command line, files, no persistence, no statistics, no UI, and no versioning of UI
  agents. Its regression check compares two raw accuracies without any interval (see `02-science.md` §0).

### 1.2 Goal

**Eval Studio**: a business user can

1. bring examples (a spreadsheet, past conversations, thumbs-down feedback, or drafted examples they approve);
2. get a suggested evaluation pipeline (which checks to run, in plain words);
3. run it on any version of their agent, inside a sealed sandbox that can never touch real systems;
4. read a plain verdict they can trust, with its honest range;
5. compare two versions case by case and open the full trace of any answer;
6. get help improving the agent (the "magic wand"), with every change confirmed on a sealed final exam and applied
   only by a human.

The same engine later serves developers in the CLI, CI and pytest ("developer mode", **LATER**, D-006, D-260).

### 1.3 Fixed choices (from the user and `00-decisions.md`)

| Choice | Rule |
|---|---|
| First target | UI-created agents only (`user_agents` rows); repo agents are LATER (D-001, D-261). |
| Audience order | Business users first, then technical users, then data scientists. |
| Phases in scope | P1, P2, P3; developer mode is LATER and is not built (D-006). |
| UI | Reuse existing components and charts; exactly six new `@copilot/ui` pieces (D-223). |
| Science | Every statistical and grading choice is tied to a published source (`02-science.md` §12). |
| Output types | Every output type is evaluated, not only classification: 18 expectation kinds (D-082). |
| Isolation | Every trial runs in a sandbox Agent instance; writes become recorded intents (D-160 … D-172). |

---

## 2. Plain-language summary (for non-technical readers)

1. **You give examples.** A spreadsheet of questions with the answers you expect, real past conversations, answers
   your users disliked, or examples the system drafts for you to approve. Nothing drafted by an AI counts in your
   score until a person has approved it.
2. **The system proposes how to grade.** It looks at what your agent produces (a label, a figure, a chart, a memo, a
   filled questionnaire, a contract, fields read from a document) and proposes checks in plain words, for example
   "the figure must match within 0.5%", "the chart must show these three years", "every sentence must cite your
   document". Anything a computer can verify exactly is verified by code. Only matters of judgement go to a
   reviewer-AI, and that reviewer may decide a verdict only after it has been tested against your own ratings.
3. **It tests your agent in a sealed copy of its world.** The agent works on copies of your documents and on recorded
   answers from outside systems (an ERP, market data). If it tries to *do* something (send, submit, write to the ERP),
   the action is stopped and recorded, so you can check what it *would* have done.
4. **It runs your agent several times per example.** AI answers vary from one run to the next, even at the same
   settings, so we measure how stable it is instead of pretending it is stable.
5. **It reports an honest result.** "84% correct, likely between 76% and 90%". With 100 examples, you cannot know
   the score to the nearest point, and we say so. A run with fewer than 30 examples is labelled "too early to tell".
6. **It compares two versions fairly.** Both versions answer the *same* questions. We look at the questions where
   they disagree and give one of five verdicts: **Better**, **Worse**, **No meaningful change**, **Not worse (within
   tolerance)** or **Not enough evidence yet**, together with how many more examples would settle the question.
7. **Quick check versus full check.** A quick check (about 50 examples, each asked once) catches big breakages in
   minutes; it can say "Worse" but never "Better" or "No change". Only the full check (all your examples, each asked
   3 times) can certify small changes.
8. **Everything is recorded.** Which version, which settings, which examples, which grader version, every step the
   agent took and its cost. Any result can be reopened and explained later.
9. **The magic wand helps, you decide.** It groups failures by likely cause, drafts small edits to the instructions,
   tests them on practice questions, and confirms the best one on a sealed final exam. It never changes your agent
   by itself; you apply a change with one click, and you can undo it with one click.

---

## 3. Feature benchmark: what we copy, and from whom

The reference tools were studied from their public documentation, not by using their live UIs. "Phase" is when the
feature reaches users (§6). Sources are listed under the table.

| Feature | Copied from | How Eval Studio does it | Phase |
|---|---|---|---|
| Datasets with expectations, automatic versioning, version tags, pinning | LangSmith [L1], MLflow [M1], Phoenix [P1] | Immutable dataset versions; a run reads only its pinned version; one tag per version name (D-079, D-080). | P1 |
| Quick-check sample | LangSmith splits [L1] | A boolean `quick` on each case: a stratified sample of 50 active cases, kept stable across versions (D-076). Named free-form splits are **not** built. | P1 |
| Dataset from production feedback | LangSmith [L1], MLflow [M1] | Thumbs-down answers and chosen sessions become *candidate* cases that a person completes (D-072, D-092). | P2 |
| Synthetic test cases from documents (question mix, personas) | Ragas [R1], DeepEval [D1] | Generated cases are candidates, role `train`, reported apart from the headline until reviewed (D-060, D-075). | P3 |
| Conversation simulator (scenario, persona, expected outcome) | DeepEval [D2], MLflow [M1], τ-bench | Simulated conversations are generated cases with source `simulate`. | P3 |
| Experiments = agent version × dataset version | all five | Every run pins an agent version, a dataset version, a grader set, judge versions and a seed, summarised in one fingerprint (D-148). | P1 |
| Compare view: baseline, red/green rows, better/worse counters as filters, diff views, side-by-side traces | LangSmith [L2] | Per-case labels `better / worse / same / flaky` (D-042), config diff, side-by-side traces **plus a paired statistical verdict**. | P2 |
| Repetitions | LangSmith [L1] | `k` trials per case; reliability reported as pass^k (D-059). | P1 |
| Scorer types: code, LLM judge, human, pairwise | LangSmith [L1], MLflow [M2] | Grader kinds `code`, `judge`, `human`, `pairwise` in one registry (D-103). | P1 (code, judge) / P2 (human, pairwise) |
| Judge templates with `{{inputs}} {{outputs}} {{expectations}} {{trace}}` | MLflow `make_judge` [M2] | Injection-safe renderer; any other variable is refused (D-106). | P1 |
| Tool correctness, argument match, goal / plan / action | MLflow [M1], DeepEval [D1], BFCL | `trajectory`, `intents` and `plan_shape` graders (`02-science.md` §8.14–§8.15). | P1 |
| RAG metrics: faithfulness, citation precision and recall, context recall | Ragas [R1], DeepEval [D1], Phoenix [P1] | `citations` and `retrieval` graders. | P2 |
| Graders as reusable resources | LangSmith [L1], Phoenix [P1] | Built-in catalog plus the owner's judges (D-118). | P1 |
| Annotation queues (single and pairwise, rubric, progress) | LangSmith [L1], MLflow Review App [M3] | Human ratings are score rows (D-116); review queue screens. | P2 (ratings) / P3 (queues) |
| Judge alignment from human labels | MLflow `align()` / MemAlign [M2] | κ against human thumbs; a judge decides verdicts only when κ ≥ 0.6 (D-054, D-109). | P2 |
| Failure clustering ("issues") | MLflow Insights [M1], LangSmith [L1] | Failure groups named and ranked, marked new / persisting / fixed. | P3 |
| Online monitoring and alerts | MLflow [M1], LangSmith [L1], Phoenix [P1] | Scheduled re-runs compared with the previous one; opt-in (D-009, D-152). | P3 |
| Playground over a dataset | LangSmith [L1], Phoenix [P1] | An agent *draft version* run on the quick sample (D-230). | P2 |
| Red teaming and safety | DeepEval [D1] | `safety` grader over the existing guardrails; zero tolerance (D-110). | P2 |
| Tracing with per-step latency and tokens | MLflow [M1], Phoenix [P1] | A durable trace bundle per trial (D-194) shown with the existing turn timeline. | P1 (bundle) / P2 (screens) |
| CI gates, pytest-native tests | DeepEval [D1], MLflow [M1] | **LATER** (developer mode, D-260). | LATER |

Sources:

- [M0] MLflow, "Top 5 agent evaluation frameworks": https://mlflow.org/top-5-agent-evaluation-frameworks/
- [M1] MLflow GenAI evaluation and monitoring: https://mlflow.org/docs/latest/genai/eval-monitor/
- [M2] MLflow LLM judge workflow: https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/workflow/ and
  MemAlign: https://mlflow.org/blog/memalign/
- [M3] Databricks Review App: https://docs.databricks.com/aws/mlflow3/genai/human-feedback/concepts/review-app
- [L1] LangSmith evaluation concepts: https://docs.langchain.com/langsmith/evaluation-concepts
- [L2] LangSmith compare experiment results: https://docs.langchain.com/langsmith/compare-experiment-results
- [P1] Arize Phoenix datasets and experiments: https://arize.com/docs/phoenix/datasets-and-experiments/overview-datasets
- [R1] Ragas test-set generation: https://docs.ragas.io/en/stable/getstarted/rag_testset_generation/
- [D1] Confident AI / DeepEval documentation: https://documentation.confident-ai.com/docs
- [D2] DeepEval conversation simulator: https://deepeval.com/docs/conversation-simulator

---

## 4. Where we go beyond the reference tools

None of the five tools does all of the following; Eval Studio does each one by rule.

1. **Statistically sound verdicts.** Paired tests on the same cases (exact McNemar, sign-flip permutation), cluster
   bootstrap intervals for cases that share a source document, equivalence testing (TOST with a 90% interval), a
   minimum detectable effect, and an explicit "Not enough evidence yet" outcome (D-043 … D-058).
2. **A reproducible fingerprint** of agent version + dataset version + graders + judge versions + seed + scope
   (D-148). Two runs are "the same experiment" only when their fingerprints match.
3. **Judge calibration gates the verdict.** A reviewer-AI metric may decide a verdict only after its agreement with
   the team's own ratings reaches κ ≥ 0.6 (D-054).
4. **A sealed sandbox.** Writes become recorded intents, external reads are replayed from fixtures, and nothing a
   trial does reaches the app's data (D-160 … D-174).
5. **Honest headlines.** AI-generated cases never count in the headline until a person approved them (D-060).
6. **An improvement loop that cannot grade its own exam.** The wand sees practice cases only, confirms on a sealed
   holdout with a look budget, and reports gains with the Ladder rule (D-201 … D-205).
7. **A guided pipeline for non-developers**, including the three reference flows of §7.

---

## 5. Challenges to the original brief (from the literature)

Each challenge changed the design; the supporting papers are in `02-science.md` §12.

1. **"Almost deterministic history" means an immutable, complete record, not identical outputs.** Hosted LLMs are
   nondeterministic even at temperature 0 (Atil et al. 2024; Thinking Machines Lab 2025). We fingerprint everything,
   replay external data from cassettes, and measure the remaining variance (pass^k, σ²_w) instead of assuming it
   away.
2. **Not everything is classification.** There are 18 expectation kinds, each graded in layers: L1 validity, L2
   content, L3 judged (D-082, D-100).
3. **A judge is an instrument that must be calibrated.** LLM judges prefer the first answer, longer answers and
   their own style (Zheng et al. 2023; Panickssery et al. 2024). κ ≥ 0.6 is required before a judge metric can gate
   a verdict (D-054); pairwise judgements are asked in both orders (D-062).
4. **Small samples cannot prove "no regression".** A 50-case quick check can detect only drops of roughly 17 points
   at typical disagreement rates (`02-science.md` §4.11), so its verdict is capped (D-045).
5. **Augmentation is for robustness, not for inflating the sample size.** Synthetic cases are reported separately and
   approved by humans (D-060, D-073); generated data under-represents rare cases (Shumailov et al. 2024).
6. **Outcome-only scoring hides causes.** Trajectory and intent graders, trace bundles and failure clustering expose
   them.
7. **Production failures are the best source of test data.** Thumbs-down feedback feeds the candidate inbox (D-092).
8. **Cases that share a document are not independent.** Ten questions on one filing fail together; intervals are
   computed per cluster (D-078, Miller 2024).
9. **Optimising against the test set destroys it.** Once a wand edits prompts against the eval, the eval stops
   measuring generalisation; hence the train / dev / holdout roles, the look budget and the Ladder rule (Dwork et al.
   2015; Blum & Hardt 2015).
10. **Small-sample intervals from the normal approximation are too narrow.** Wilson intervals for proportions and
    bootstrap intervals for means are used instead (Brown, Cai & DasGupta 2001; Bowyer et al. 2025).

---

## 6. Phase map: what each phase delivers, in user terms

The exact task lists per phase are D-003 (P1), D-004 (P2), D-005 (P3) and D-006 (LATER). The clickable mock
(`07-mock-tasks.md`) shows every screen, including P3 screens, from P1 on; "phase" below is about the real backend
and the real feature code (note under D-005).

### P1 — Foundations

What a user can do at the end of P1:

- Every edit of a UI agent creates a numbered **agent version**; any version can be evaluated or restored.
- Datasets, cases and imports (CSV, XLSX, JSONL, YAML, JSON) exist through the API, with versioned snapshots.
- A run executes on any agent version inside the **sandbox**: writes become recorded intents, nothing reaches the
  real app.
- Runs are sharded, cancellable, budgeted, and survive a server restart without duplicate work.
- Code graders for labels, fields, numbers, text facts, trajectories, intents, plans, behaviour and cost/latency,
  plus the configurable LLM judge, work.
- Every run reports its pass rate with an honest range, reliability (pass^k) and the five-way verdict against a
  baseline; every trial writes a durable trace bundle.
- Developers keep the existing CLI and gain `--trials`, `--concurrency`, `--stats` and `eval-import` (D-262).
- The front end has the feature flag, the wire models, the API clients and the facade; the mock shows the screens.

### P2 — Guided product for business users

- Documents, world-state records, cassettes and client answers can be uploaded as **fixtures** (first task of P2).
- The **wizard**: create a dataset, import examples, accept suggested checks, calibrate a judge with about 10
  thumbs, then start a quick check.
- Graders for citations, retrieval, charts, diagrams, spreadsheets, documents (memo, deck, factsheet, free),
  safety, **extraction with bounding boxes** and **contracts from ERP data**.
- **Run detail** with live progress, the run log, the case drawer (expected versus actual with the same viewers as
  chat), **Compare** with the paired verdict, and the **playground** on a draft version.
- Human ratings, judge versions and alignment (κ), pairwise judging, cases from feedback and sessions, the graders
  library and the expert view.
- Ops: the dedicated eval worker, the egress allowlist, the operator dashboard and alerts, trace-bundle export,
  retention, and read-only **capture** of an external system into a cassette.
- Magic wand, read-only: **Diagnose** ("Fix this"), **Explain** ("Why is it worse?") with ablation drafts, and Reject.

### P3 — Trust and scale

- **Failure groups** (insights) and **monitors** with alerts (opt-in).
- **Review queues** for single and pairwise human review.
- The judge builder with alignment, the candidates inbox with lineage.
- Case generation: augmentation, synthetic goldens from documents, the conversation simulator, tool replay.
- **Draw-to-annotate** ground truth on a document page (extraction flow).
- The full **magic wand**: propose edits, find gaps, align judge, structural changes, confirm on the sealed
  holdout with a look budget, apply as a new version with lineage, unseal, and holdout refresh.

### LATER — Developer mode (not built)

Repo agents as run targets, the pytest plugin, `--gate=paired` in the CLI, repo agents in the UI, YAML editing of
datasets and graders, CI history import and the CI eval job (D-260).

---

## 7. The three reference flows

These flows are the acceptance walkthroughs of `09-user-flows.md`; their graders are specified in `02-science.md`
§8.19 and §8.20.

| Flow | Can a business user do it alone? | One-time help | Key pieces | Phase |
|---|---|---|---|---|
| Document extraction with bounding boxes | Yes; the coordinate step is guided | none | `extraction` grader, `geometry.py`, box overlay; draw-to-annotate in P3 | P2 (draw: P3) |
| PDF to charts | Yes | none | `chart_valid` and `chart` graders reusing the existing chart validator, golden capture, provenance from the trace bundle | P2 |
| ERP data to credit contracts | Yes, after setup | an administrator marks the ERP connector `effects = "read"` and may run capture once | replay MCP server or fixture-backed provider, `intents`, `contract_*` graders, `clause_judge` | P2 |

---

## 8. Glossary and further reading

- The plain-language glossary (English terms with their French equivalents) is `02-science.md` §11.
- The numbered reference list with links is `02-science.md` §12.
- Every binding rule is in `00-decisions.md`; every wire name is in `03-data-contract.md`.
