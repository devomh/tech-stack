# AI SQL Agents

A 100-minute crash course on building or maintaining natural-language to SQL agents that stay grounded, guarded, and measurable. Built from the template defined in [crash-courses.md](../../crash-courses.md).

- **Audience:** Engineers building or maintaining natural-language SQL tools.
- **Prerequisites:** SQL fluency; basic familiarity with LLM prompting.
- **Source docs:** [07 AI-Assisted SQL and Agents](../../docs/07-ai-assisted-sql-and-agents.md), [11 Open Questions](../../docs/11-open-questions.md).
- **Length:** ~100 minutes.

## 1. Framing (5–10 min)

**What this is.** An AI SQL agent translates a business question into SQL that runs against real schemas. Done well, it lowers the barrier for non-experts; done poorly, it confidently returns numbers that look right and are wrong. The difference is mostly about what context the agent sees and what checks run before execution.

**Where it sits.** The brief says the team is making agents because writing SQL is hard over their complex schemas, using NLP and Python. This course operationalizes the workflow described in [07 AI-Assisted SQL and Agents](../../docs/07-ai-assisted-sql-and-agents.md). Which agent framework, which model provider, and who reviews generated SQL are [open questions](../../docs/11-open-questions.md); the course treats them as plug-in choices.

**Non-goals.** This course does not cover prompt-engineering theory, LLM model selection, training or fine-tuning, or general retrieval-augmented generation patterns outside the SQL setting. It does not replace SQL fluency — see [Course 1 — SparkSQL](../01-sparksql-and-distributed-execution/README.md) and [Course 2 — Lakehouse Storage](../02-lakehouse-storage/README.md) for the underlying skills the agent needs to produce.

## 2. Mental Model (10–15 min)

**Core concepts:**

- **Grounding** — supplying the agent with authoritative context at request time: schemas, field meanings, join rules, example queries, access policies, dialect. Ungrounded generation produces plausible SQL that references things that do not exist.
- **Dialect** — the specific SQL flavor the agent must target: PostgreSQL, SparkSQL, Snowflake SQL, or Databricks SQL. Syntax, functions, and quoting differ; an agent that mixes dialects is a guaranteed failure.
- **Guardrail** — a check applied to generated SQL before execution. The four standard ones are syntax validation, permission check, cost estimate, and a sampling or `LIMIT` default. Guardrails are not optional features; they are the safety surface.
- **Evaluation set** — a labeled collection of realistic user questions with their expected SQL or expected behavior, used to measure agent quality over time. Without one, "the agent works" is opinion.
- **Human-in-the-loop** — a defined review step for customer-impacting outputs (audience writes, model triggers, large exports). Specifies who reviews, what they see, and when their approval is required.

```mermaid
flowchart TD
    q[User question]
    intent[Interpret intent]
    retrieve[Retrieve grounding: schema, examples, policies]
    dialect[Select dialect]
    gen[Generate SQL]
    guards[Guardrails: syntax, permissions, cost, sampling]
    decide{Safe to run?}
    review[Human review if customer-impacting]
    run[Execute]
    explain[Explain result and assumptions]
    clarify[Ask clarifying question]
    log[Log prompt, metadata, SQL, outcome]

    q --> intent --> retrieve --> dialect --> gen --> guards --> decide
    decide -- Yes --> review --> run --> explain --> log
    decide -- No --> clarify --> retrieve
    explain --> log
```

**Operational vocabulary** (extends the core model; needed for the walk-through and failure modes):

- **Retrieval** — fetching metadata at request time, typically via a vector or keyword index over schemas, descriptions, and example queries. The grounding pipeline.
- **System prompt** — the static instructions given to the model that define its role, output format, and constraints.
- **Few-shot example** — a known-good question/SQL pair included in the prompt to anchor format and dialect.
- **Hallucination** — the model generating a table, field, or join that does not exist. The dominant failure mode for ungrounded agents.
- **Tenant filter** — a `WHERE` clause that restricts results to the user's customer, account, or scope. Missing tenant filters are the most expensive failure category.
- **Sampling default** — automatically appending `LIMIT n` or `TABLESAMPLE` to exploratory queries so an accidental full scan stays cheap.
- **Abstention** — the agent declining to answer or asking a clarifying question rather than guessing. Often safer than a confident wrong answer.
- **Interactive ceiling** — the maximum scan size or estimated cost an exploratory query is allowed to incur before the cost-estimate guardrail rejects it or downgrades it to a sample. Set per agent or per workload, not per query.
- **Customer-impacting output** — an action whose result affects external customers: writing or updating an audience, triggering a model run, exporting data to an activation system, or producing customer-visible dashboard numbers. Defines when the human-review path fires.
- **Audit log** — the record of prompt, retrieved context, generated SQL, guardrail results, execution outcome, and any human review. Required for debugging and for any privacy-sensitive review.

## 3. Walk-Through Of A Real Example (20–30 min)

**Workload.** A user asks: "How many active customers did we have last month in region EU?" Trace the agent's path from question to a logged, reviewed result. Assume PostgreSQL is one possible dialect and SparkSQL another; the agent has to pick.

**End-to-end path:**

1. **Interpret intent.** *Decision point:* parse the question into structured intent (metric: distinct active customers; filter: last month; filter: region EU). *Rejected alternative:* skipping intent extraction and going straight to free-form generation, which makes downstream retrieval and guardrails much weaker because there is no structured target to check against.
2. **Retrieve grounding.** *Decision point:* fetch the canonical `customer_events` schema, the team's definition of "active customer," the join key to `customers.region`, two example queries that compute monthly active customers, and any tenant-scope policy for this user. *Rejected alternative:* relying on the model's general knowledge, which produces plausible but unverifiable schema references.
3. **Select dialect.** *Decision point:* pick SparkSQL because the source data is on the lakehouse and the user has Databricks access. *Rejected alternative:* using whatever dialect the model defaults to, which mixes PostgreSQL syntax into Spark and silently fails on edge cases.
4. **Generate SQL.** *Decision point:* produce SQL with the join, the canonical active-customer definition, an explicit lookback window matching "last month," a tenant filter for the user's scope, and a clear `GROUP BY` aligned with the question. *Rejected alternative:* producing the shortest possible query, which often omits the tenant filter or compresses the lookback into something the user did not ask for.
5. **Run guardrails.** *Decision point:* validate syntax against SparkSQL, check that the user has read permission on every referenced table, estimate scan size and reject if above the interactive ceiling, and ensure a `LIMIT` is present for exploratory output. *Rejected alternative:* trusting that "the model is good enough now," which is the bet that fails on the day the model is asked a question slightly outside its training distribution.
6. **Decide execute, clarify, or hand off.** *Decision point:* if the question implies a customer-impacting write or unusually high cost, hand off to human review with the generated SQL, the retrieved grounding, and the cost estimate; otherwise execute. *Rejected alternative:* always executing, which removes the human safety net for outputs that actually matter.
7. **Explain the result and assumptions.** *Decision point:* return the result with a short explanation of which tables were used, which lookback window was applied, and which tenant scope was assumed. *Rejected alternative:* returning a number with no provenance, which the user cannot challenge or trust.
8. **Log for evaluation and audit.** *Decision point:* write the prompt, retrieved grounding identifiers, generated SQL, guardrail results, execution outcome, and any human-review action into the audit log, respecting privacy policy. *Rejected alternative:* logging only the final SQL, which makes failure diagnosis impossible and breaks evaluation over time.

**What to show in the artifacts:** the retrieved grounding for the question, the generated SQL, each guardrail's verdict, the audit log entry, and one example of the explanation surfaced back to the user.

## 4. Hands-On Lab (20–30 min)

**Setup.** Provide three real user questions from the team's intake (or realistic stand-ins if intake is private), the schemas the agent would have access to, and a sandbox agent or a notebook that can call the team's metadata service.

**Task.** Build a small evaluation set, baseline the agent against it, and add one guardrail that would catch a real failure.

**Steps:**

1. For each of the three questions, hand-write the expected correct SQL using the actual schema. Note which lookback window and tenant filter are correct.
2. Define one evaluation criterion per question — correct table, correct join, correct lookback, or safe abstention. This is your first evaluation set.
3. Run the agent against the three questions and compare its output to your expected SQL. Record where it agreed and where it diverged.
4. Pick the most expensive divergence (typically a missing tenant filter or a hallucinated field) and design a guardrail that would have blocked or caught it.
5. **Probe the agent with a deliberately ambiguous question** — e.g. "how are we doing with customers this quarter?" — and observe whether it asks a clarifying question or generates an overconfident answer.

**Optional stretch.** Extend the evaluation set to ten questions and run it as a baseline that future agent changes have to clear.

**Done state.** Learner has a three-question evaluation set, one baseline measurement, one new guardrail design, and at least one documented case of overconfident behavior with a proposed fix.

## 5. Failure Modes And Anti-Patterns (10 min)

> TODO: replace generic examples below with one real team incident per failure mode, with date and Splunk or post-mortem reference. The patterns themselves are correct; grounding them in real history makes the lesson stick.

- **Hallucinated tables or fields.** Symptom: the agent's SQL references names that do not exist, or worse, names that exist but mean something different. Cause: weak or stale retrieval; the model fell back on its prior. Fix: tighten retrieval to return only authoritative schema entries with descriptions, refuse to execute if any referenced name is not in the retrieved set, and keep the metadata source current.
- **Missing tenant filter.** Symptom: results include rows from customers or accounts the user should not see, or aggregates that mix tenants. Cause: tenant scope was not part of the grounding, or the model dropped it for brevity. Fix: include tenant policy in the grounding for every request, and add a guardrail that rejects SQL touching tenant-scoped tables without the required filter.
- **Broad scan with no sampling.** Symptom: an exploratory question triggers a query that scans a year of events and warms the on-call pager. Cause: no `LIMIT` default and no cost estimate before execution. Fix: append a sampling default for exploratory paths, run a cost estimate against the planner, and reject above an interactive ceiling.
- **Confident answer under ambiguity.** Symptom: the agent answers a vague question with a precise number that does not match what the user meant. Cause: the agent prefers any answer to a clarifying question, and the system prompt rewards confidence. Fix: instruct the agent to abstain or ask when intent is ambiguous; evaluate abstention behavior explicitly in the evaluation set.

## 6. Decision Checklist (5 min)

Before deploying or expanding an AI SQL agent, the learner should be able to answer:

- What is the grounding source, and is it current and trusted?
- Does retrieval return only authoritative schema entries with descriptions?
- Is the target dialect explicit per request?
- Are the four guardrails (syntax, permissions, cost, sampling) wired and tested?
- Is there a human-review path for customer-impacting outputs, with a defined trigger?
- Does the evaluation set cover the common workflows and include abstention cases?
- Does the audit log capture prompt, retrieved grounding, generated SQL, guardrail results, and outcome?
- What is the fallback when the agent is uncertain?

## 7. Next Steps (5 min)

**Follow-up resources:**

- Anthropic and OpenAI documentation on prompting, tool use, and structured output.
- The team's metadata service or catalog documentation (confirm one exists and is the authoritative grounding source).
- [Course 4 — Operational Readiness](../04-operational-readiness/README.md) for treating agent reliability as a first-class operational concern, and [Course 1 — SparkSQL](../01-sparksql-and-distributed-execution/README.md) for what the agent must produce SQL against.

**Open questions touched by this course** (see [11 Open Questions](../../docs/11-open-questions.md)):

- Agent framework, model provider, and where retrieval-time metadata comes from.
- Who reviews generated SQL before execution for customer-impacting outputs.
- Standard lookback windows, which the agent must respect by default.

**Suggested next-two-weeks project.** Pick one common user workflow, build a ten-question evaluation set (including at least two ambiguity cases), baseline the current agent (or a draft), and fix one failure mode the baseline surfaces. If no evaluation set exists yet, the first step is to publish this one as the template.
