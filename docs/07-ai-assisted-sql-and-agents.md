# AI-Assisted SQL And Agents

The notes say the team is making agents because writing SQL is difficult over their datasets, fields, and complex schemas. This likely means AI is being used to translate natural language into SQL or workflow steps, with Python used for agent logic, orchestration, evaluation, or notebooks.

## Problem

Users may know the business question but not:

- Which datasets contain the answer.
- Which fields should be used.
- How tables join.
- Which filters and lookback windows are correct.
- Which SQL dialect applies.
- Which performance constraints matter.

An AI SQL agent can help, but only if it is grounded in the actual metadata and validated before execution.

## Agent Workflow

```mermaid
flowchart TD
    question[User question]
    intent[Interpret intent]
    context[Retrieve schema, metadata, examples, policies]
    plan[Create query plan]
    sql[Generate SQL]
    validate[Validate syntax, permissions, cost, and safety]
    execute{Execute?}
    run[Run query or job]
    explain[Explain result and assumptions]
    revise[Ask clarification or revise]

    question --> intent
    intent --> context
    context --> plan
    plan --> sql
    sql --> validate
    validate --> execute
    execute -- Yes --> run
    execute -- No --> revise
    run --> explain
    revise --> context
```

## Required Context For SQL Generation

The agent needs more than table names. It should retrieve:

- Dataset descriptions.
- Field names, types, and business meanings.
- Join keys and relationship rules.
- Common filters and lookback windows.
- Row-level or column-level access rules.
- SQL dialect: PostgreSQL, SparkSQL, Snowflake SQL, or Databricks SQL.
- Example queries that are known to be correct.
- Cost or runtime limits for interactive use.

## Guardrails

AI-generated SQL should be checked before execution.

Recommended checks:

- Syntax validation for the target SQL dialect.
- Permission checks before exposing or querying customer data.
- Limit or sampling defaults for exploratory queries.
- Cost estimation where possible.
- Protection against broad scans over large lookback windows.
- Human approval for customer-impacting writes, audience creation, or model outputs.
- Output explanation that states assumptions and selected filters.

## Python Role

Python may be used for:

- Agent orchestration.
- Metadata retrieval.
- Prompt construction.
- SQL validation.
- Evaluation test sets.
- Notebook experiments.
- ML model workflows.

Python should usually call platform APIs or libraries rather than bypassing established access control and audit paths.

## Evaluation

Measure the agent against realistic questions.

Useful evaluation dimensions:

- Correct table selection.
- Correct fields and joins.
- Correct lookback window.
- Correct SQL dialect.
- Valid permissions.
- Acceptable runtime and cost.
- Clear explanation of assumptions.
- Safe behavior when the question is ambiguous.

## Failure Modes

Watch for:

- Hallucinated table or field names.
- Wrong join path.
- Missing tenant, customer, or privacy filters.
- Excessively broad time windows.
- SQL that works syntactically but answers the wrong question.
- Overconfidence when metadata is incomplete.
- Hidden cost from large scans or shuffles.

## Agent Readiness Checklist

- Metadata source is current and trusted.
- Example queries exist for common workflows.
- SQL validation is wired to the right dialect.
- Permissions are checked before execution.
- Logs capture prompt inputs, selected metadata, generated SQL, and outcomes according to privacy rules.
- Users can inspect and correct generated SQL.
- The system has a fallback path when the agent is uncertain.

