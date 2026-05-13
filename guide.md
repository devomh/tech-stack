# Documentation Creation Guide

This file records the prompts and intent that guided the transformation of [brief.md](brief.md) into the linked documentation set.

## Source Material

The source file, [brief.md](brief.md), contains rough notes about a mission and technical stack:

- Providing SQL and compute interfaces to internal and external customers.
- Working with PostgreSQL, SparkSQL, Databricks, Snowflake, Azure, AWS, and GPU or VM-based compute.
- Supporting distributed transformations, user-defined functions, ML models, sketches, audience creation, and dashboards.
- Operating around cluster capacity, seasonality, lookback windows, holiday readiness, and interactive sessions.
- Using supporting services such as MongoDB, Splunk, Elasticsearch, ZooKeeper, Java, Scala, Python, and AI agents.

The notes were intentionally treated as incomplete shorthand. Where a phrase was unclear, the documentation marked the interpretation explicitly instead of pretending certainty.

## Prompts That Guided The Work

### Initial Organization Prompt

> File `brief.md` contains notes about a mission and tech stack that I should prepare to tackle projects. Reorganize the ideas and elements in a coherent way such that I can have in short documents a brief introduction to the concepts, knowledge requirements, and recommendations in order to prepare quickly. Please include mermaid diagrams if appropriate in order to showcase workflows, sequences, workflows, relations. Use markdown and several linked documents. Prepare also a main outline document.

This prompt led to the first documentation structure:

- [README.md](README.md): main outline and navigation entry point.
- [Mission and Scope](docs/01-mission-and-scope.md)
- [Core Concepts](docs/02-core-concepts.md)
- [Knowledge Requirements](docs/03-knowledge-requirements.md)
- [Platforms and Workloads](docs/04-platforms-and-workloads.md)
- [Preparation Checklist](docs/05-preparation-checklist.md)

### Additional Notes Prompt

> There is additional info in `brief.md`. These are notes taken with no much detail, try to make sense of them and incorporate additional documents.

This prompt expanded the documentation beyond compute engines into the surrounding application and operations platform.

Added documents:

- [Application Architecture](docs/06-application-architecture.md)
- [AI-Assisted SQL And Agents](docs/07-ai-assisted-sql-and-agents.md)
- [Deep-Dive Study Priorities](docs/08-deep-dive-study-priorities.md)

Important interpretations from rough notes:

- "Metadata: Mongodb" was interpreted as MongoDB-backed metadata for datasets, schemas, jobs, users, sessions, or configuration.
- "logs: splunk" was interpreted as Splunk-based operational log analysis.
- "query: elastic search" was interpreted as Elasticsearch-backed search over metadata, query history, logs, or indexed records.
- "zookeeper for coordinating configs" was interpreted as ZooKeeper-based distributed coordination.
- "distributed conquer for num of sessions and interactive" was interpreted as distributed concurrency or control for interactive session counts.
- "java, scholar" was interpreted as Java and likely Scala, pending confirmation.

### Spark ML Prompt

> ML models have an annotation SPARK library. Give more details about SPARK capabilities to create, train, and deploy ml models.

This prompt added a focused Spark ML guide:

- [Spark ML Capabilities](docs/09-spark-ml-capabilities.md)

The Spark ML guide explains Spark MLlib and the DataFrame-based `spark.ml` API, including feature engineering, training, tuning, scoring, model persistence, deployment paths, CPU vs GPU considerations, and operational readiness.

### Guide Creation Prompt

> Create `guide.md` file containing the prompts that guided `brief.md` processing, document creation, and the ultimate goal behind the creation of this documentation.

This prompt created the current file.

## Consolidated Reusable Prompt

Use this improved prompt when processing rough technical notes into a structured documentation set:

> You are given a markdown file containing rough, incomplete notes about a mission, technical stack, workflows, tools, and preparation needs. Treat the notes as raw source material, not as polished requirements.
>
> Your task is to extract the main ideas, infer reasonable structure, and create a concise linked documentation set that helps someone prepare quickly to work on projects in this technical area.
>
> Preserve the original notes file unchanged. Create a main outline document and several short supporting markdown documents. Each document should focus on one clear purpose, such as mission and scope, core concepts, knowledge requirements, platform architecture, workflows, operational readiness, AI usage, ML capabilities, and preparation checklists.
>
> When notes are ambiguous, do not silently assume certainty. State the likely interpretation and mark it as something to confirm. Expand shorthand into useful explanations, but keep the documentation practical and preparation-oriented rather than encyclopedic.
>
> Include Mermaid diagrams where they clarify relationships, workflows, sequences, decision paths, or system architecture. Prefer diagrams that help the reader understand how users, applications, SQL interfaces, compute engines, data stores, operational tools, and outputs relate to each other.
>
> The final documentation should help the reader answer: What is the mission? What systems and tools are involved? What concepts must I understand? What workflows should I expect? What operational risks matter? What should I study first? What questions should I ask before starting implementation?
>
> Use clear markdown, relative links between documents, practical checklists, and concise explanations. Avoid over-expanding beyond the notes unless the expansion is necessary to make the notes actionable.

## Consolidated Intent

The intent of the documentation process is to turn unstructured meeting or interview notes into a practical preparation guide.

The output should:

- Preserve the raw notes for traceability.
- Convert fragments into a coherent mental model.
- Separate broad concepts from specific tools.
- Identify assumptions and unresolved terms.
- Build a navigation path from overview to deeper preparation.
- Help a reader ramp up quickly without needing the original speaker present.
- Highlight where deeper study is needed before implementation work.
- Support future iteration as more notes, architecture details, or project requirements become available.

## Processing Method

The documentation was created with the following approach:

1. Preserve [brief.md](brief.md) as the raw source of truth.
2. Extract themes from the notes rather than editing the notes directly.
3. Group themes into short, linked markdown documents.
4. Use Mermaid diagrams where they clarify relationships, workflows, sequences, or decision paths.
5. Add assumptions explicitly when a note was ambiguous.
6. Keep each document useful as a quick preparation reference.
7. Link documents from [README.md](README.md) so the full set can be navigated as a small guide.

## Ultimate Goal

The goal of this documentation is to help someone prepare quickly for projects involving a SQL and distributed compute platform.

The reader should be able to:

- Understand the mission: provide SQL and compute interfaces for internal and external customers.
- Learn the major concepts: SQL engines, distributed compute, lake data, UDFs, sketches, ML, audiences, sessions, and dashboards.
- Identify knowledge requirements before joining or starting project work.
- Understand how application services, metadata, logs, search, coordination, and dashboards support the compute platform.
- Prepare for operational concerns such as capacity, seasonality, holiday readiness, lookback windows, and cloud cost.
- Recognize where AI agents can help users generate SQL over complex schemas.
- Understand Spark MLlib's role in feature engineering, model training, tuning, scoring, and deployment-adjacent workflows.

The resulting documentation is not meant to be a complete textbook. It is a structured onboarding and preparation map built from rough notes, designed to show what to study, what questions to ask, and how the pieces of the technical stack relate to each other.
