# Curriculum — Sports Outcome Prediction

**Mission:** learn Databricks end-to-end, classic machine learning, and data
cleaning/transformation by building models that predict game winners and score
margins — NFL first, then college basketball, then the NBA.

**Structure:** three cycles, one sport each. Every cycle runs the same pipeline
(get data → explore → clean → engineer features → model → evaluate → track → ship),
with the student doing more of the directing each cycle. Repetition with
increasing independence is the point.

**Session budget:** student has ~2–4 hrs/week. One lesson ≈ one 60–90 min session.

**Cert mapping:** lessons tagged `[CERT]` cover material on the *Databricks
Certified Machine Learning Associate* exam. The cert is optional; tags just keep
the door open.

---

## Cycle 1 — NFL (Modules 0–8, ~16 sessions)

Data source: **nflverse** (free, well-maintained NFL data: schedules, results,
team/player stats, play-by-play, downloadable as CSV/parquet — no API key needed).

### M0 — Setup & Orientation (2 lessons)

**M0 L1 — Tour of Databricks Free Edition**
- Objective: student can navigate the workspace and say what each major piece is for.
- Concepts: workspace, notebook, serverless compute, Unity Catalog (catalog → schema → table), Volumes, what "lakehouse" means, what Free Edition can/can't do.
- Deliverable: student creates and runs his first notebook cell (`print`, then a tiny SQL query on sample data).
- Quiz: match each Databricks area to what it's for; explain "lakehouse" in one sentence.

**M0 L2 — Wire up GitHub ↔ Databricks**
- Objective: this repo connected to Databricks as a Git folder; sync loop proven both directions.
- Concepts: what git/GitHub does for us (memory + backup), Git folders in Databricks, commit/push/pull loop.
- Deliverable: a test notebook committed here appears in Databricks and runs; **also test Databricks CLI + personal access token from the local machine and record the result in PROGRESS.md** (determines whether the AI can verify notebooks directly or the student runs everything).
- Quiz: walk through the loop — where code is written, how it reaches Databricks, how results come back.

### M1 — Getting the Data (2 lessons)

**M1 L1 — Land the raw data (bronze)**
- Objective: nflverse game results + team stats files (multiple seasons, ~2015–present) sitting in a Unity Catalog Volume.
- Concepts: files vs. tables, CSV vs. parquet, medallion architecture (bronze = raw, silver = clean, gold = ready-to-use), why you keep raw data untouched.
- Deliverable: raw files in a Volume; a notebook that lists and peeks at them.
- Sanity anchor: row counts per season ≈ number of real NFL games (267–285 incl. playoffs).
- Quiz: bronze/silver/gold in his own words; why not clean data in place?

**M1 L2 — Raw files → Delta tables** `[CERT]`
- Objective: bronze Delta tables registered in Unity Catalog, queryable by name.
- Concepts: what a Delta table is, schema (column names + types), why types matter (a date stored as text can't be sorted by time), table naming conventions.
- Deliverable: `nfl.bronze_games`, `nfl.bronze_team_stats` (or similar) tables.
- Sanity anchor: pick one team, one season — verify its win-loss record against the official record.
- Quiz: what's a schema; name two things Delta gives us over a loose CSV.

### M2 — SQL & Exploration (2 lessons)

**M2 L1 — SQL fundamentals on real games**
- Objective: student can read (not write) SELECT / WHERE / GROUP BY / ORDER BY and predict what a query returns before it runs.
- Concepts: rows/columns, filtering, aggregation, sorting; notebook `%sql` cells.
- Deliverable: notebook answering fun questions: biggest blowouts, best home teams, scoring by season.
- Quiz: shown 3 queries, predict each result in words before running.

**M2 L2 — Joins, windows, and the first real question**
- Objective: answer "do teams that run the ball more win more?" (the free-throw question, NFL edition) with a join + visualization.
- Concepts: joins (why data lives in separate tables), window functions (intuition only), correlation ≠ causation, notebook charts.
- Deliverable: a chart of rushing attempts vs. win rate, with a written interpretation — first entry in the "which stats matter" ledger the whole program keeps adding to.
- Quiz: explain the join we used and one wrong conclusion someone could draw from the chart.

### M3 — Cleaning & Transformation (2 lessons)

**M3 L1 — Find the dirt**
- Objective: a documented list of every data-quality problem in our bronze tables.
- Concepts: nulls, duplicates, inconsistent team codes (relocations/renames: OAK→LV, SD→LAC, STL→LA), type problems, outliers vs. errors (a 70-point game is real; a −3-point game is not).
- Deliverable: a data-quality audit notebook with counts of each problem found.
- Quiz: null vs. zero vs. missing row; why is a team-code mismatch silently dangerous in a join?

**M3 L2 — Build the silver layer** `[CERT]`
- Objective: one clean, deduplicated, consistently-coded **game-level table** (one row per game, both teams' stats, final scores) — the foundation everything downstream uses.
- Concepts: transformation pipelines, idempotency ("safe to re-run") in plain terms, documenting schema decisions.
- Deliverable: `nfl.silver_games` + a short schema doc (every column: name, type, meaning).
- Sanity anchor: total games per season exactly matches the official count after cleaning.
- Quiz: walk through the pipeline start to finish; what does idempotent mean and why do we care?

### M4 — Feature Engineering (3 lessons) — the heart of the program

**M4 L1 — What is a feature? Building the first ones**
- Objective: a gold table where each row = one upcoming game described ONLY by things knowable before kickoff.
- Concepts: features vs. raw stats, **data leakage** (the #1 concept in this entire curriculum — using the final score's ingredients to "predict" the final score), target variables (winner; margin).
- Deliverable: `nfl.gold_features` v1: season win % so far, points for/against so far, home/away.
- Quiz: 5 candidate features — which ones leak? (e.g., "QB passing yards in this game" = leak.)

**M4 L2 — Rolling form, rest, and matchup features**
- Objective: features with real predictive teeth.
- Concepts: rolling windows (last-5-games form), rest days / bye weeks, point differential (the single best simple predictor in most sports), why differential beats win %.
- Deliverable: gold table v2 with ~15–25 features; each documented in one line.
- Quiz: why does a 5-game rolling average need careful date handling to avoid leakage?

**M4 L3 — Which stats actually relate to winning?**
- Objective: the user's original question, answered systematically — a ranked correlation analysis of every stat vs. winning.
- Concepts: correlation strength, spurious correlation, why correlated features are still not guaranteed to help a model.
- Deliverable: the "which stats matter" ledger, NFL edition — a ranked chart + written narrative (a genuine portfolio artifact on its own).
- Quiz: interpret the top-3 and bottom-3 correlations; name one plausible spurious one.

### M5 — First Models (2 lessons)

**M5 L1 — Baselines before models**
- Objective: three dumb baselines every model must beat, or it's worthless.
- Concepts: **time-based train/test split** (train on past seasons, test on later ones — never shuffle time!), baseline thinking, accuracy.
- Deliverable: baselines scored on the test seasons: always-pick-home (~55%), pick-better-record, pick-better-point-differential.
- Quiz: why can't we split randomly? Why does 60% accuracy mean nothing without a baseline?

**M5 L2 — First real model: logistic regression** `[CERT]`
- Objective: a trained winner-prediction model, honestly compared to the baselines.
- Concepts: what a model *is* (a formula tuned on examples), logistic regression as "weighted evidence → probability", training vs. inference, overfitting (memorizing vs. learning), probability vs. hard prediction.
- Deliverable: trained model + test accuracy vs. baselines + its 5 most confident right and wrong predictions.
- Quiz: explain overfitting with a studying-for-the-test analogy; what does a 0.73 win probability mean?

### M6 — Better Models & Honest Evaluation (2 lessons)

**M6 L1 — Gradient-boosted trees + margin prediction** `[CERT]`
- Objective: a stronger classifier (winner) and a first regressor (margin).
- Concepts: decision trees (a flowchart of questions), boosting ("a committee where each member fixes the last one's mistakes"), classification vs. regression, MAE in points ("off by X points on average").
- Deliverable: XGBoost/LightGBM winner model + margin model, scored against M5 results.
- Quiz: classifier vs. regressor for our two targets; why do trees handle "rest days matter more in December" better than logistic regression?

**M6 L2 — Evaluation deep-dive & error analysis** `[CERT]`
- Objective: know *where* the model is smart and where it's blind.
- Concepts: calibration ("when it says 70%, does it win 70% of the time?"), feature importance ("which stats does the model actually lean on" — the ledger, model edition), error analysis (which kinds of games we get wrong), the Vegas-line reality check (what professional accuracy looks like).
- Deliverable: calibration chart, feature importance chart, one-page written error analysis.
- Quiz: model says 65% and loses — was it wrong? Read the calibration chart.

### M7 — MLflow & the ML Lifecycle (2 lessons) — core Databricks ML tooling

**M7 L1 — Experiment tracking** `[CERT]`
- Objective: every training run logged; experiments comparable side by side.
- Concepts: why tracking exists ("lab notebook for models"), runs, parameters, metrics, artifacts; comparing runs in the MLflow UI. Plus two cert-weighted tour stops: **AutoML** (run it on our gold table — "the button that does M5–M6 automatically; now you know exactly what it's automating") and **Feature Store** (what it is, why teams centralize features; conceptual + a quick look). *(Added 2026-07-02 after benchmarking vs. the official ML Associate exam guide — its largest section, 38%, covers Databricks ML tooling.)*
- Deliverable: M5/M6 training re-run with MLflow logging; a screenshot-worthy comparison view.
- Quiz: parameters vs. metrics; how would you find last month's best model without MLflow?

**M7 L2 — Model registry & the model's life after training** `[CERT]`
- Objective: best model registered, versioned, and loadable by name.
- Concepts: model registry, versions/aliases (champion vs. challenger), the deploy → monitor → retrain loop (why models go stale as rosters change).
- Deliverable: registered `nfl_winner_model` + a notebook that loads it by name and predicts a fresh slate of games.
- Quiz: model file on your laptop vs. registered model; why retrain each season?

### M8 — Capstone (2 lessons)

**M8 L1 — Predict real games**
- Objective: predictions for a real held-out slate (a full holdout season, or live weeks if in-season), with honest results.
- Concepts: holdout discipline (never touch the test slate during development), reporting results honestly (including the losses), what "good" means in context (vs. baselines and Vegas, not vs. 100%).
- Deliverable: a prediction log table + results write-up (accuracy vs. baselines, best/worst calls, margin MAE).
- Quiz: why can't we tweak the model after seeing holdout results and report the new number? What accuracy should impress a reader, and compared to what?

**M8 L2 — Portfolio polish**
- Objective: the repo presentable as a career artifact.
- Concepts: telling a data story (problem → data → pipeline → model → honest results), what a hiring manager looks for in a project repo, architecture diagrams as communication.
- Deliverable: README with the story, the "which stats matter" ledger featured, architecture sketch (bronze→silver→gold→model→registry), cleaned-up notebooks.
- Quiz: give the 60-second verbal walkthrough of the whole project (the interview version) — pipeline, model, result, and one honest limitation.
- Wrap-up: cycle retro → RETRO.md; decide cert push vs. Cycle 2; update the learning-curriculum skill with everything RETRO.md collected.

---

## Cycle 2 — College Basketball (~9 sessions, more independence)

Same pipeline, new sport, new wrinkles — and the student now *directs* while the
AI executes: at each step he says what should happen next before being told.
- Data: 360+ teams, KenPom-style public stats, kaggle March Madness datasets.
- New concepts: strength of schedule (Alabama's 25 wins ≠ a mid-major's 25), efficiency stats (per-possession, not per-game), huge team count effects, tournament vs. regular season.
- Free-throw question, CBB edition: do FT% and FT rate predict close-game wins?
- Capstone: **March Madness bracket** predicted by his model (timed to the season if possible).
- Detailed lesson list: written at cycle start (M8 wrap-up), applying RETRO.md lessons.

## Cycle 3 — NBA (~7 sessions, mostly student-directed)

- Data: richest of all (nba_api, basketball-reference, Kaggle).
- The original free-throws-vs-wins question, answered properly, full circle.
- New concepts: 82-game season dynamics, rest/back-to-backs/load management, possibly player-level features rolled up to team level.
- Capstone: cross-sport synthesis — one write-up comparing which *kinds* of stats predict winning in NFL vs. CBB vs. NBA, and why. The signature portfolio piece.

## Bonus Module — LLM Fine-Tuning (3–4 sessions, anytime after Cycle 1)

Separate skill, deliberately NOT part of the sports pipeline:
- B1: What fine-tuning actually is; when to fine-tune vs. prompt vs. RAG vs. classic ML (and why sports prediction was never a fine-tuning problem).
- B2: Prepare a small training dataset (fun, low-stakes — e.g., teaching a small model a style or format).
- B3: Run a fine-tune (small open model). Free Edition includes *limited* serverless GPU compute (capacity-dependent, verified 2026-07-02) — try it there first; fall back to a hosted service or provider fine-tuning API if quota-blocked.
- B4 (optional): where fine-tuning fits in the Databricks ecosystem (conceptual tour).

---

## Change log
- 2026-07-02 — v1 written (Cycle 1 fully specified; Cycles 2–3 outlined by design — details set at each cycle start using RETRO.md).
