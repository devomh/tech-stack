# Spark MLlib Pipelines

A 100-minute crash course on building Spark MLlib pipelines that train, score, and version cleanly at lakehouse scale. Built from the template defined in [crash-courses.md](../../crash-courses.md).

- **Audience:** Engineers and analysts building ML models against lake or warehouse data.
- **Prerequisites:** Comfortable with SparkSQL or DataFrames; basic ML literacy.
- **Source docs:** [09 Spark ML Capabilities](../../docs/09-spark-ml-capabilities.md), [11 Open Questions](../../docs/11-open-questions.md).
- **Length:** ~100 minutes.

## 1. Framing (5–10 min)

**What this is.** Most ML failures in this stack are not algorithm choices. They are leakage between time periods, drift between training-time and scoring-time feature logic, and unversioned artifacts that nobody can reproduce. Spark MLlib's pipeline abstraction exists to keep those failure modes addressable.

**Where it sits.** The brief annotates ML models with "SPARK LIBRARY" — interpreted as Spark MLlib, specifically the DataFrame-based `spark.ml` API (see [09 Spark ML Capabilities](../../docs/09-spark-ml-capabilities.md) and [11 Open Questions](../../docs/11-open-questions.md) to confirm). This course operationalizes the pipeline workflow.

**Non-goals.** This course does not cover ML theory, algorithm selection beyond a working default, deep learning, or online serving. It assumes feature data already lives on the lakehouse (see [Course 2](../02-lakehouse-storage/README.md)) and that SparkSQL is available for feature work (see [Course 1](../01-sparksql-and-distributed-execution/README.md)).

## 2. Mental Model (10–15 min)

**Core concepts:**

- **DataFrame** — distributed table-like input and output for every stage in MLlib. Both feature data and predictions are DataFrames.
- **Transformer** — a stage that converts one DataFrame into another deterministically. Examples: a fitted scaler, a vector assembler, a fitted model producing a prediction column.
- **Estimator** — a stage that learns from a DataFrame and produces a Transformer. Examples: `LogisticRegression`, `RandomForestClassifier`, `StandardScaler` before fitting.
- **Pipeline** — an ordered chain of Transformers and Estimators. Fitting a Pipeline turns each Estimator into a Transformer, yielding a PipelineModel that can be applied identically at training, evaluation, and scoring time.
- **Evaluator** — a stage that computes a quality metric (AUC, RMSE, F1, accuracy) on a DataFrame of predictions and labels. Tuning uses Evaluators to compare candidate models.

```mermaid
flowchart LR
    data[(Feature DataFrame)]
    pipe[Pipeline: Transformers + Estimator]
    fit[Fit on training split]
    model[PipelineModel]
    val[Validation + Evaluator]
    tune[Tuning loop]
    test[Test set evaluation]
    persist[Persist + register]
    score[Batch scoring uses same PipelineModel]

    data --> pipe --> fit --> model
    model --> val --> tune --> model
    model --> test
    model --> persist --> score
    data --> score
```

**Operational vocabulary** (extends the core model; needed for the walk-through and failure modes):

- **Vector assembler** — the Transformer that concatenates many feature columns into a single vector column that estimators consume.
- **Label** — the column the model is trying to predict.
- **Prediction time** — the moment the model is being asked to predict; features must be known *as of* this point and not later.
- **Leakage** — features or splits that allow information from the prediction time or after to enter training. The single most common silent failure.
- **Time-aware split** — train/validation/test sets divided by time rather than at random, so the order matches the prediction setting.
- **As-of join** — joining a feature source to a label or snapshot table such that only feature rows dated *at or before* the snapshot's prediction time are used. The mechanical safeguard against feature leakage.
- **Hyperparameter** — a parameter set before fitting (tree depth, regularization, learning rate). Tuning searches these.
- **CrossValidator / TrainValidationSplit** — MLlib helpers for tuning. CrossValidator does k folds; TrainValidationSplit does one. Both cost training compute per candidate.
- **Feature parity** — the guarantee that the feature logic used at training time is the same code path that runs at scoring time. Usually enforced by reusing the same Pipeline.
- **Model registry** — a versioned store of fitted Pipelines, parameters, and metadata. MLflow is the typical default in the stack.
- **Calibration** — the alignment between a model's predicted probability and the actual observed rate. A well-calibrated model that predicts 0.3 churn rate produces a population that churns about 30% of the time. Drives threshold selection for downstream decisions.
- **Batch scoring** — applying a saved PipelineModel to a large input DataFrame on a schedule.

## 3. Walk-Through Of A Real Example (20–30 min)

**Workload.** Train a churn-propensity model that, for each active customer, predicts the probability of churn in the next 30 days. The score feeds an audience job (see [Course 4](../04-operational-readiness/README.md)) and a dashboard aggregate. Source data is `customer_events` on the lakehouse.

**End-to-end path:**

1. **Define label and prediction time.** *Decision point:* the label is "churned within 30 days of the feature snapshot," computed using events strictly after the snapshot date. *Rejected alternative:* defining the label as "ever churned," which makes the label time-independent and creates label leakage the first time you compute it.
2. **Build the feature DataFrame.** *Decision point:* aggregate the last 90 days of events as of each snapshot date with explicit as-of joins; eligibility filter applied at snapshot time, not at training time. *Rejected alternative:* joining the latest event aggregates onto historical labels, which silently mixes future events into past features.
3. **Assemble features and split.** *Decision point:* `VectorAssembler` concatenates columns into a feature vector; the split is time-aware — train on older snapshots, validate on a recent one, test on the most recent. *Rejected alternative:* random split, which lets training rows come from after test rows in real time and inflates every metric.
4. **Build the Pipeline.** *Decision point:* a single Pipeline with the assembler, any scalers or encoders, and a gradient-boosted-trees estimator. The same Pipeline will fit, evaluate, and score. *Rejected alternative:* manual stages outside a Pipeline so feature logic ends up duplicated between training and the scoring job — the canonical feature-parity failure.
5. **Tune with CrossValidator.** *Decision point:* a small grid over the two or three hyperparameters that matter for this estimator, time-aware folds, AUC as the Evaluator metric, cluster sized to the multiplied training cost. *Rejected alternative:* a wide grid with random k-fold cross-validation, which both multiplies cost and creates leakage across folds.
6. **Evaluate on the held-out test set.** *Decision point:* report AUC plus a calibration check at the threshold the audience job will actually use, and verify behavior on the most recent slice of data. *Rejected alternative:* reporting validation AUC only, which says nothing about whether the threshold the downstream job uses is well-calibrated.
7. **Persist, register, and schedule batch scoring.** *Decision point:* save the full PipelineModel (including feature stages), register it in the model registry with the parameter set and the data snapshot identifier, and schedule a batch scoring job that loads this PipelineModel. *Rejected alternative:* saving the estimator alone and reimplementing feature logic in the scoring job, which guarantees drift the day either side changes.

**What to show in the artifacts:** the label definition with the snapshot rule, one row of the feature DataFrame with its snapshot date, the Pipeline code, the time-aware split boundaries, the tuning grid, the Evaluator metric on validation and test, and the registry entry for the persisted PipelineModel.

## 4. Hands-On Lab (20–30 min)

**Setup.** Provide a teaching DataFrame with customer events spanning at least six months and a churn label column computed on a separate date. A notebook with skeleton code is fine.

**Task.** Build a minimal end-to-end Spark MLlib pipeline, then deliberately break the split to see what leakage looks like.

**Steps:**

1. Define the label and the snapshot date convention. Write a one-line statement that says when features are known.
2. Build the feature DataFrame with as-of aggregation. Spot-check one customer's row against raw events to confirm no event after the snapshot was used.
3. Build a Pipeline with `VectorAssembler`, one scaler if relevant, and an estimator. Fit on the training split and score the validation split.
4. **Deliberate-fail step.** Replace the time-aware split with a random split. Refit and re-evaluate; record the AUC delta. The random split should look better than the time-aware one — that gap is leakage, not skill.
5. Run a small CrossValidator over two or three hyperparameters using time-aware folds. Compare to the unturned baseline.
6. Persist the PipelineModel, then in a fresh notebook load it and score a small new DataFrame using only the loaded artifact — no copy-pasted feature code.

**Optional stretch.** Add an `Evaluator`-driven calibration plot and pick a threshold by business cost, not by the default 0.5.

**Done state.** Learner has a runnable end-to-end Pipeline, a measured leakage gap between random and time-aware splits, and a successful "load and score" run in a separate notebook with no duplicated feature code.

## 5. Failure Modes And Anti-Patterns (10 min)

> TODO: replace generic examples below with one real team incident per failure mode, with date and Splunk or post-mortem reference. The patterns themselves are correct; grounding them in real history makes the lesson stick.

- **Leakage.** Symptom: validation and test metrics look great; production performance is mediocre or worsens over time. Cause: features or labels were built using data from at or after the prediction time, or splits crossed time boundaries. Fix: define a snapshot date per training row, build features strictly as-of that date, use a time-aware split, and verify by spot-checking one row end-to-end.
- **Feature drift between training and scoring.** Symptom: the model performs well in training and degrades the first day of scoring, or quality silently drifts over weeks. Cause: training uses one feature code path and scoring uses a separately maintained one. Fix: encapsulate every feature stage in the Pipeline, save the full PipelineModel (not the estimator alone), and let the scoring job load that artifact.
- **Tuning grid explosion.** Symptom: tuning jobs run for hours, cost more than the rest of the workflow combined, and only marginally improve the metric. Cause: a wide grid combined with cross-validation multiplies training cost without much information gain. Fix: tune two or three parameters that matter for the chosen estimator, prefer TrainValidationSplit when data is large, use time-aware folds, and size the cluster to the multiplied cost in advance.
- **Unversioned artifacts.** Symptom: a model performs differently after a re-train and the team cannot tell whether code, data, or parameters changed. Cause: the PipelineModel, the hyperparameters, and the data snapshot were not versioned together. Fix: register every model in the registry with its parameter set, training-data snapshot identifier, and code commit; require the scoring job to log the version it loaded.

## 6. Decision Checklist (5 min)

Before training, scheduling, or shipping a Spark MLlib model, the learner should be able to answer:

- What is the label, and what is the snapshot date that defines when features are known?
- Are all features computed strictly as-of the snapshot date, with no leakage?
- Is the train/validation/test split time-aware?
- Is feature logic encapsulated in a Pipeline that both training and scoring use?
- Does the tuning grid match the cluster budget and use time-aware folds?
- Does the chosen metric match the business decision the score will drive (AUC, calibration, lift)?
- Are the PipelineModel, parameters, and data snapshot identifier versioned together?
- Is there a monitoring plan for job success, score distribution, freshness, and drift?

## 7. Next Steps (5 min)

**Follow-up resources:**

- Spark MLlib documentation for available Transformers, Estimators, and Evaluators.
- MLflow documentation if the team uses it as the model registry (confirm).
- [Course 1 — SparkSQL](../01-sparksql-and-distributed-execution/README.md) for feature engineering at scale, and [Course 2 — Lakehouse Storage](../02-lakehouse-storage/README.md) for the feature table layout the pipeline reads.

**Open questions touched by this course** (see [11 Open Questions](../../docs/11-open-questions.md)):

- Whether ML work uses Spark MLlib, Databricks ML, MLflow, or Python ML libraries — and the policy when both are in scope.
- GPU usage and whether deep learning frameworks are on the roadmap.
- The customer-data scope that constrains feature selection and label construction.

**Suggested next-two-weeks project.** Pick one existing model (or build a small new one), produce a PipelineModel with feature parity between training and scoring, and bring at least one quality property — no leakage, time-aware split, versioned artifact, monitored score distribution — up to standard. If no model exists yet, the first step is to publish this pipeline as the template.
