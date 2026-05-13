# Spark ML Capabilities

The brief annotates ML models with "SPARK LIBRARY." The likely meaning is Spark MLlib, specifically the DataFrame-based `spark.ml` API. See [Open Questions](11-open-questions.md) to confirm before assuming.

This doc is preparation-oriented. For an enumeration of every supported algorithm, read the Spark MLlib documentation directly.

## Where Spark Fits

Spark is strongest for:

- Distributed feature engineering over large lake or warehouse datasets.
- Training classical ML models at scale (logistic regression, tree ensembles, ALS, k-means, and similar).
- Reproducible pipelines that combine SQL feature work and modeling in one environment.
- Batch scoring large customer or event populations.

Spark is usually **not** the full deployment platform on its own. Online serving, registry, approvals, and monitoring typically live in Databricks, MLflow, a cloud ML platform, or internal application services.

For deep learning, Spark is rarely the first choice unless paired with a GPU-aware framework and platform support.

## Core Concepts

| Concept | Meaning |
| --- | --- |
| DataFrame | Distributed table-like data structure |
| Transformer | Converts one DataFrame into another (e.g. fitted model, encoder) |
| Estimator | Learns from data and produces a Transformer |
| Pipeline | Ordered chain of Transformers and Estimators |
| Evaluator | Computes a model quality metric |
| Tuning | Searches parameter combinations (CrossValidator, TrainValidationSplit) |
| Persistence | Saves a fitted pipeline or model to storage |

See [Glossary](12-glossary.md) for shorter definitions of these and related terms.

## End-To-End Workflow

```mermaid
flowchart LR
    source[(Lake or Warehouse Data)]
    sql[SparkSQL feature queries]
    prep[Clean and join DataFrames]
    features[Feature transformers]
    split[Train, validation, test split]
    train[Fit estimator]
    tune[Tuning and evaluation]
    persist[Persist pipeline]
    score[Batch or streaming scoring]
    publish[Tables, audiences, dashboards, APIs]

    source --> sql --> prep --> features --> split --> train --> tune --> persist --> score --> publish
```

## Preparation Questions

Before starting a Spark ML project, get clear answers to:

- What is the label, and when is it known relative to the prediction time?
- Which records are eligible for training?
- What lookback window is allowed for features?
- Are features computed as of prediction time, with no leakage?
- Can the same feature logic run for training and scoring?
- What metric defines success: AUC, RMSE, F1, lift, or a business metric?
- How is class imbalance handled?
- What is the train/validation/test split strategy, and is it time-aware?
- Where is the trained model stored, versioned, and registered?
- Where does the scored output go: table, audience, dashboard, or API?

## CPU Versus GPU

Core Spark MLlib runs on CPU. GPU is justified only when the workload uses a GPU-aware framework, a GPU-accelerated Spark integration, or libraries explicitly designed for GPU. Don't assume GPU helps just because the task is ML — start from the algorithm and bottleneck.

## Operational Risks

- Shuffle-heavy joins during feature engineering.
- Skewed customer or event keys.
- Very wide feature vectors driving memory pressure.
- Large hyperparameter grids multiplying training cost.
- Training competing with interactive workloads on the same cluster.
- Different feature logic at training and scoring time.
- Unversioned model artifacts.

See [Operational Readiness](10-operational-readiness.md) for the broader operations checklist.

## Readiness Checklist

- Confirmed whether the model uses Spark MLlib, a Python ML library, or a deep learning framework.
- Label, features, entity grain, and prediction time defined.
- Training, validation, and test split strategy agreed.
- Feature data size and training runtime estimated.
- Output destination decided (table, audience, dashboard, API).
- Model artifacts, parameters, data snapshot, and feature logic versioned.
- Monitoring planned for job success, score distribution, freshness, and quality.

## Further Reading

- Spark MLlib documentation for the full algorithm and transformer list.
- MLflow documentation if used for tracking and registry.
- Databricks ML documentation if the platform is Databricks.
